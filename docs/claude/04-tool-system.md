# 04. Tool System - Claude Code 내부 도구 시스템 분석

## 개요

Claude Code의 Tool 시스템은 LLM이 외부 세계와 상호작용하는 핵심 인터페이스다. 파일 읽기/쓰기, 셸 명령 실행, 웹 검색, 서브에이전트 생성 등 모든 "행동"이 Tool을 통해 이루어진다. 이 문서는 Tool 타입 정의, 등록/조립 과정, 실행 라이프사이클, 권한 모델, 지연 로딩, 결과 영속화까지 전체 아키텍처를 분석한다.

**핵심 파일 구조:**

| 파일 | 역할 |
|------|------|
| `src/Tool.ts` (~800줄) | Tool 제네릭 타입, ToolDef, buildTool, ToolUseContext |
| `src/tools.ts` (~390줄) | 도구 등록, 필터링, 조립(assembleToolPool) |
| `src/services/tools/toolExecution.ts` (~1700줄) | 실행 라이프사이클 전체 |
| `src/services/tools/toolOrchestration.ts` (~190줄) | 동시성 배치/직렬 실행 |
| `src/services/tools/toolHooks.ts` (~650줄) | Pre/Post 훅 실행 |
| `src/utils/permissions/permissions.ts` (~1500줄) | 권한 판정 로직 |
| `src/utils/toolResultStorage.ts` | 대용량 결과 디스크 영속화 |
| `src/constants/toolLimits.ts` | 결과 크기 제한 상수 |

---

## 1. Tool 타입 시스템

### 1.1 Tool 제네릭 타입

`Tool<Input, Output, P>`는 Claude Code에서 모든 도구가 구현해야 하는 인터페이스다. 세 개의 타입 파라미터를 가진다:

- `Input extends AnyObject` -- Zod 스키마로 정의된 입력 타입
- `Output` -- 도구 실행 결과 타입
- `P extends ToolProgressData` -- 진행률 보고 데이터 타입

```typescript
export type Tool<
  Input extends AnyObject = AnyObject,
  Output = unknown,
  P extends ToolProgressData = ToolProgressData,
> = {
  readonly name: string
  aliases?: string[]
  searchHint?: string
  readonly inputSchema: Input
  readonly inputJSONSchema?: ToolInputJSONSchema
  outputSchema?: z.ZodType<unknown>
  maxResultSizeChars: number
  readonly shouldDefer?: boolean
  readonly alwaysLoad?: boolean
  readonly strict?: boolean
  isMcp?: boolean

  // 핵심 메서드
  call(args, context, canUseTool, parentMessage, onProgress?): Promise<ToolResult<Output>>
  checkPermissions(input, context): Promise<PermissionResult>
  validateInput?(input, context): Promise<ValidationResult>
  isEnabled(): boolean
  isConcurrencySafe(input): boolean
  isReadOnly(input): boolean
  isDestructive?(input): boolean
  prompt(options): Promise<string>

  // 렌더링 메서드
  renderToolUseMessage(input, options): React.ReactNode
  renderToolResultMessage?(content, progressMessages, options): React.ReactNode
  renderToolUseProgressMessage?(progressMessages, options): React.ReactNode
  renderToolUseRejectedMessage?(input, options): React.ReactNode
  renderToolUseErrorMessage?(result, options): React.ReactNode
  renderGroupedToolUse?(toolUses, options): React.ReactNode | null
  mapToolResultToToolResultBlockParam(content, toolUseID): ToolResultBlockParam

  // 유틸리티 메서드
  userFacingName(input): string
  getActivityDescription?(input): string | null
  toAutoClassifierInput(input): unknown
  backfillObservableInput?(input): void
  preparePermissionMatcher?(input): Promise<(pattern: string) => boolean>
  interruptBehavior?(): 'cancel' | 'block'
  isSearchOrReadCommand?(input): { isSearch: boolean; isRead: boolean; isList?: boolean }
  // ... 40+ 메서드
}
```

### 1.2 ToolResult 구조

도구의 `call()` 메서드가 반환하는 결과 타입:

```typescript
export type ToolResult<T> = {
  data: T                    // 실제 결과 데이터
  newMessages?: (            // 추가 메시지 (시스템/사용자/어시스턴트)
    | UserMessage
    | AssistantMessage
    | AttachmentMessage
    | SystemMessage
  )[]
  contextModifier?: (context: ToolUseContext) => ToolUseContext  // 컨텍스트 변경
  mcpMeta?: {                // MCP 프로토콜 메타데이터
    _meta?: Record<string, unknown>
    structuredContent?: Record<string, unknown>
  }
}
```

`contextModifier`는 동시성-안전하지 않은 도구에서만 적용된다. 도구 실행 후 `ToolUseContext`를 변경하여 후속 도구 호출에 영향을 줄 수 있다.

### 1.3 buildTool 빌더 패턴

모든 도구는 `buildTool()` 함수를 통해 생성된다. 이 함수는 안전한 기본값을 제공하여 모든 도구가 일관된 인터페이스를 갖도록 보장한다:

```typescript
const TOOL_DEFAULTS = {
  isEnabled: () => true,
  isConcurrencySafe: (_input?: unknown) => false,  // 보수적 기본값: 안전하지 않음
  isReadOnly: (_input?: unknown) => false,          // 보수적 기본값: 쓰기 가정
  isDestructive: (_input?: unknown) => false,
  checkPermissions: (input, _ctx?) =>
    Promise.resolve({ behavior: 'allow', updatedInput: input }),
  toAutoClassifierInput: (_input?: unknown) => '',
  userFacingName: (_input?: unknown) => '',
}

export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
  return {
    ...TOOL_DEFAULTS,
    userFacingName: () => def.name,
    ...def,
  } as BuiltTool<D>
}
```

**설계 원칙:** 기본값은 "fail-closed"를 따른다. `isConcurrencySafe`는 기본 `false`(안전하지 않다고 가정), `isReadOnly`는 기본 `false`(쓰기를 한다고 가정). 보안에 관련된 속성은 보수적 방향으로 기본값이 설정된다.

### 1.4 ToolUseContext

모든 도구 호출에 전달되는 컨텍스트 객체:

```typescript
export type ToolUseContext = {
  options: {
    commands: Command[]
    debug: boolean
    mainLoopModel: string
    tools: Tools
    verbose: boolean
    thinkingConfig: ThinkingConfig
    mcpClients: MCPServerConnection[]
    mcpResources: Record<string, ServerResource[]>
    isNonInteractiveSession: boolean
    agentDefinitions: AgentDefinitionsResult
    maxBudgetUsd?: number
    refreshTools?: () => Tools
  }
  abortController: AbortController
  readFileState: FileStateCache
  getAppState(): AppState
  setAppState(f: (prev: AppState) => AppState): void
  messages: Message[]
  toolUseId?: string
  agentId?: AgentId          // 서브에이전트에서만 설정
  agentType?: string
  contentReplacementState?: ContentReplacementState
  // ... 30+ 필드
}
```

---

## 2. 도구 등록 및 조립

### 2.1 getAllBaseTools() -- 전체 도구 목록

`src/tools.ts`의 `getAllBaseTools()`는 현재 환경에서 사용 가능한 모든 내장 도구의 정적 목록을 반환한다. 환경 변수와 피처 플래그에 따라 조건부로 포함되는 도구가 있다:

```typescript
export function getAllBaseTools(): Tools {
  return [
    AgentTool,
    TaskOutputTool,
    BashTool,
    // 임베디드 검색 도구가 없는 경우에만 포함
    ...(hasEmbeddedSearchTools() ? [] : [GlobTool, GrepTool]),
    ExitPlanModeV2Tool,
    FileReadTool,
    FileEditTool,
    FileWriteTool,
    NotebookEditTool,
    WebFetchTool,
    TodoWriteTool,
    WebSearchTool,
    TaskStopTool,
    AskUserQuestionTool,
    SkillTool,
    EnterPlanModeTool,
    // ant-only 도구
    ...(process.env.USER_TYPE === 'ant' ? [ConfigTool, TungstenTool] : []),
    // 피처 플래그 기반 도구
    ...(isTodoV2Enabled() ? [TaskCreateTool, TaskGetTool, TaskUpdateTool, TaskListTool] : []),
    ...(isWorktreeModeEnabled() ? [EnterWorktreeTool, ExitWorktreeTool] : []),
    ...(isAgentSwarmsEnabled() ? [getTeamCreateTool(), getTeamDeleteTool()] : []),
    SendMessageTool,
    BriefTool,
    ListMcpResourcesTool,
    ReadMcpResourceTool,
    ...(isToolSearchEnabledOptimistic() ? [ToolSearchTool] : []),
    // ... 기타 조건부 도구
  ]
}
```

### 2.2 getTools() -- 권한 필터링

`getTools()`는 `getAllBaseTools()`에서 deny 규칙과 활성화 상태를 기준으로 필터링한다:

```typescript
export const getTools = (permissionContext: ToolPermissionContext): Tools => {
  // Simple 모드: Bash, Read, Edit만
  if (isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)) {
    const simpleTools: Tool[] = [BashTool, FileReadTool, FileEditTool]
    return filterToolsByDenyRules(simpleTools, permissionContext)
  }

  const tools = getAllBaseTools().filter(tool => !specialTools.has(tool.name))
  let allowedTools = filterToolsByDenyRules(tools, permissionContext)

  // REPL 모드: 원시 도구를 숨기고 REPL이 대신 처리
  if (isReplModeEnabled()) {
    const replEnabled = allowedTools.some(tool => toolMatchesName(tool, REPL_TOOL_NAME))
    if (replEnabled) {
      allowedTools = allowedTools.filter(tool => !REPL_ONLY_TOOLS.has(tool.name))
    }
  }

  const isEnabled = allowedTools.map(_ => _.isEnabled())
  return allowedTools.filter((_, i) => isEnabled[i])
}
```

### 2.3 assembleToolPool() -- 최종 도구 풀 조립

내장 도구와 MCP 도구를 결합하는 최종 조립 함수. 프롬프트 캐시 안정성을 위해 정렬 순서를 보장한다:

```typescript
export function assembleToolPool(
  permissionContext: ToolPermissionContext,
  mcpTools: Tools,
): Tools {
  const builtInTools = getTools(permissionContext)
  const allowedMcpTools = filterToolsByDenyRules(mcpTools, permissionContext)

  // 내장 도구와 MCP 도구를 각각 이름순 정렬 후 결합
  // 내장 도구가 연속 접두사로 유지되어 캐시 키 안정성 보장
  const byName = (a: Tool, b: Tool) => a.name.localeCompare(b.name)
  return uniqBy(
    [...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)),
    'name',   // 이름 충돌 시 내장 도구가 우선
  )
}
```

**캐시 안정성 설계:** 서버의 `claude_code_system_cache_policy`는 마지막 내장 도구 이후에 전역 캐시 중단점을 둔다. 단순 정렬(flat sort)은 MCP 도구를 내장 도구 사이에 끼워넣어 모든 하위 캐시 키를 무효화할 수 있으므로, 내장 도구와 MCP 도구를 분리된 파티션으로 정렬한다.

### 2.4 전체 도구 목록

| 카테고리 | 도구 이름 | maxResultSizeChars | shouldDefer | 설명 |
|---------|----------|-------------------|-------------|------|
| **셸 실행** | BashTool | 30,000 | No | 셸 명령 실행, 샌드박싱, 백그라운드 태스크 |
| | PowerShellTool | - | No | Windows PowerShell 실행 (조건부) |
| **파일 조작** | FileReadTool | Infinity | No | 파일 읽기, 이미지/PDF 지원, 페이지네이션 |
| | FileEditTool | 100,000 | No | old_string/new_string 기반 편집, 충돌 감지 |
| | FileWriteTool | 100,000 | No | 파일 생성/덮어쓰기 |
| | NotebookEditTool | 100,000 | Yes | Jupyter 노트북 편집 |
| **검색** | GlobTool | 100,000 | No | 파일 패턴 매칭 (glob) |
| | GrepTool | 20,000 | No | ripgrep 기반 내용 검색, 3가지 출력 모드 |
| **에이전트** | AgentTool | 100,000 | No | 서브에이전트 생성 (fork, teammate, remote) |
| | TaskOutputTool | - | Yes | 태스크 출력 조회 |
| | TaskStopTool | 100,000 | Yes | 태스크 중지 |
| | SendMessageTool | - | Yes | 에이전트 간 메시지 전송 |
| | TeamCreateTool | 100,000 | Yes | 에이전트 팀 생성 |
| | TeamDeleteTool | - | Yes | 에이전트 팀 삭제 |
| **웹** | WebFetchTool | 100,000 | Yes | URL 페치, HTML-to-Markdown 변환 |
| | WebSearchTool | 100,000 | No | 웹 검색 |
| **계획** | EnterPlanModeTool | - | Yes | 계획 모드 진입 |
| | ExitPlanModeV2Tool | 100,000 | Yes | 계획 모드 종료 |
| **메타** | ToolSearchTool | 100,000 | No (절대) | 지연 도구 스키마 검색/로딩 |
| | SkillTool | 100,000 | No | 스킬 실행 |
| | BriefTool | 100,000 | No | 간결 모드 도구 |
| **사용자 상호작용** | AskUserQuestionTool | 100,000 | Yes | 사용자에게 질문 |
| **MCP** | MCPTool | 100,000 | Yes (항상) | MCP 서버 도구 (동적) |
| | ListMcpResourcesTool | - | Yes | MCP 리소스 목록 |
| | ReadMcpResourceTool | - | Yes | MCP 리소스 읽기 |
| **태스크 관리** | TaskCreateTool | 100,000 | Yes | 태스크 생성 |
| | TaskGetTool | 100,000 | Yes | 태스크 조회 |
| | TaskUpdateTool | 100,000 | Yes | 태스크 업데이트 |
| | TaskListTool | 100,000 | Yes | 태스크 목록 |
| | TodoWriteTool | - | Yes | Todo 항목 관리 |
| **설정** | ConfigTool | 100,000 | Yes | 설정 변경 (ant-only) |
| **Worktree** | EnterWorktreeTool | - | Yes | Git worktree 진입 |
| | ExitWorktreeTool | - | Yes | Git worktree 종료 |
| **기타** | LSPTool | 100,000 | Yes | Language Server Protocol |
| | TungstenTool | - | No | 내부 도구 (ant-only) |

---

## 3. 실행 라이프사이클

### 3.1 실행 흐름 다이어그램

```mermaid
flowchart TD
    A[모델이 tool_use 블록 생성] --> B[runTools: 배치 파티셔닝]
    B --> C{isConcurrencySafe?}
    C -->|Yes| D[runToolsConcurrently<br/>최대 10개 병렬]
    C -->|No| E[runToolsSerially<br/>순차 실행]

    D --> F[runToolUse]
    E --> F

    F --> G{도구 존재?}
    G -->|No| G1[에러: No such tool available]
    G -->|Yes| H{중단됨?}
    H -->|Yes| H1[취소 메시지 반환]
    H -->|No| I[checkPermissionsAndCallTool]

    I --> J[1. Zod 입력 검증<br/>inputSchema.safeParse]
    J -->|실패| J1[InputValidationError<br/>+ 스키마 미전송 힌트]
    J -->|성공| K[2. validateInput<br/>도구별 검증 로직]
    K -->|실패| K1[검증 에러 반환]
    K -->|성공| L[3. backfillObservableInput<br/>관찰용 입력 보정]

    L --> M[4. PreToolUse 훅 실행]
    M --> M1{훅 결과}
    M1 -->|중지| M2[도구 실행 중단]
    M1 -->|권한 결정| M3[hookPermissionResult 저장]
    M1 -->|입력 수정| M4[processedInput 갱신]
    M1 -->|계속| N[5. 권한 판정]

    N --> N1[resolveHookPermissionDecision]
    N1 --> N2{훅이 결정?}
    N2 -->|Yes| N3[훅 결정 사용]
    N2 -->|No| N4[checkRuleBasedPermissions<br/>+ canUseTool]

    N3 --> O{behavior?}
    N4 --> O

    O -->|deny| O1[에러 메시지 + PostToolUseFailure 훅]
    O -->|ask| O2[사용자 프롬프트 / auto 분류기]
    O -->|allow| P[6. tool.call 실행]

    P --> Q{성공?}
    Q -->|Yes| R[7. mapToolResultToToolResultBlockParam]
    Q -->|No| S[formatError<br/>+ PostToolUseFailure 훅]

    R --> T[8. processToolResultBlock<br/>대용량 결과 디스크 저장]
    T --> U[9. PostToolUse 훅 실행]
    U --> V[결과 메시지 반환]

    S --> S1[is_error tool_result 반환]

    style A fill:#e1f5fe
    style P fill:#c8e6c9
    style O1 fill:#ffcdd2
    style S1 fill:#ffcdd2
    style V fill:#c8e6c9
```

### 3.2 배치 파티셔닝

`toolOrchestration.ts`의 `partitionToolCalls()`는 모델이 한 턴에 요청한 여러 도구 호출을 배치로 분할한다:

```typescript
function partitionToolCalls(
  toolUseMessages: ToolUseBlock[],
  toolUseContext: ToolUseContext,
): Batch[] {
  return toolUseMessages.reduce((acc: Batch[], toolUse) => {
    const tool = findToolByName(toolUseContext.options.tools, toolUse.name)
    const parsedInput = tool?.inputSchema.safeParse(toolUse.input)
    const isConcurrencySafe = parsedInput?.success
      ? (() => {
          try {
            return Boolean(tool?.isConcurrencySafe(parsedInput.data))
          } catch {
            return false  // 파싱 실패 시 보수적으로 안전하지 않다고 판단
          }
        })()
      : false

    // 연속된 동시성-안전 도구는 같은 배치로 묶음
    if (isConcurrencySafe && acc[acc.length - 1]?.isConcurrencySafe) {
      acc[acc.length - 1]!.blocks.push(toolUse)
    } else {
      acc.push({ isConcurrencySafe, blocks: [toolUse] })
    }
    return acc
  }, [])
}
```

**파티셔닝 규칙:**
- `isConcurrencySafe === true`인 연속 도구 호출은 하나의 배치로 묶여 병렬 실행된다
- `isConcurrencySafe === false`인 도구는 단일 도구 배치로 직렬 실행된다
- 병렬 실행의 최대 동시성은 `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` (기본값: 10)

### 3.3 단계별 상세

#### 단계 1: Zod 입력 검증

```typescript
const parsedInput = tool.inputSchema.safeParse(input)
if (!parsedInput.success) {
  let errorContent = formatZodValidationError(tool.name, parsedInput.error)
  // 지연 도구의 스키마가 전송되지 않은 경우 힌트 추가
  const schemaHint = buildSchemaNotSentHint(tool, messages, tools)
  if (schemaHint) errorContent += schemaHint
  // InputValidationError 반환
}
```

지연 로딩된 도구의 스키마가 모델에 전송되지 않은 상태에서 호출되면, 타입이 맞지 않는 입력이 생성된다 (예: 배열을 문자열로 전송). `buildSchemaNotSentHint()`는 모델에게 `ToolSearch`를 먼저 호출하도록 안내하는 힌트를 추가한다.

#### 단계 2: 도구별 입력 검증

```typescript
const isValidCall = await tool.validateInput?.(parsedInput.data, toolUseContext)
if (isValidCall?.result === false) {
  // 도구별 검증 실패 처리
}
```

#### 단계 3: 관찰용 입력 보정 (backfillObservableInput)

```typescript
let callInput = processedInput
const backfilledClone = tool.backfillObservableInput && typeof processedInput === 'object'
  ? ({ ...processedInput } as typeof processedInput)
  : null
if (backfilledClone) {
  tool.backfillObservableInput!(backfilledClone as Record<string, unknown>)
  processedInput = backfilledClone
}
```

`backfillObservableInput`은 얕은 복사본에만 적용된다. 원본 입력(`callInput`)은 변경하지 않아 `tool.call()`에 전달되는 값이 보존된다. 이는 트랜스크립트/VCR 픽스처 해시의 안정성을 위한 설계다.

#### 단계 4: PreToolUse 훅 실행

```typescript
for await (const result of runPreToolUseHooks(toolUseContext, tool, processedInput, ...)) {
  switch (result.type) {
    case 'message':           // 진행률 또는 첨부 메시지
    case 'hookPermissionResult': // 훅이 권한 결정
    case 'hookUpdatedInput':     // 훅이 입력 수정
    case 'preventContinuation':  // 실행 중단 요청
    case 'stopReason':           // 중단 사유
    case 'additionalContext':    // 추가 컨텍스트
    case 'stop':                 // 즉시 중단
  }
}
```

#### 단계 5: 권한 판정

```typescript
const resolved = await resolveHookPermissionDecision(
  hookPermissionResult,  // PreToolUse 훅의 결정 (있는 경우)
  tool,
  processedInput,
  toolUseContext,
  canUseTool,            // 사용자 상호작용 포함 권한 확인
  assistantMessage,
  toolUseID,
)
```

#### 단계 6: tool.call() 실행

```typescript
const result = await tool.call(
  callInput,
  { ...toolUseContext, toolUseId: toolUseID, userModified: permissionDecision.userModified ?? false },
  canUseTool,
  assistantMessage,
  progress => onToolProgress({ toolUseID: progress.toolUseID, data: progress.data }),
)
```

#### 단계 7-8: 결과 매핑 및 영속화

```typescript
const mappedToolResultBlock = tool.mapToolResultToToolResultBlockParam(result.data, toolUseID)

// 대용량 결과 처리
const toolResultBlock = await processPreMappedToolResultBlock(
  mappedToolResultBlock,
  tool.name,
  tool.maxResultSizeChars,  // 도구별 임계값
)
```

#### 단계 9: PostToolUse 훅 실행

```typescript
for await (const hookResult of runPostToolUseHooks(
  toolUseContext, tool, toolUseID, messageId, processedInput, toolOutput, ...
)) {
  if ('updatedMCPToolOutput' in hookResult) {
    // MCP 도구의 출력을 훅이 수정
    if (isMcpTool(tool)) toolOutput = hookResult.updatedMCPToolOutput
  } else {
    resultingMessages.push(hookResult)
  }
}
```

### 3.4 에러 처리 흐름

실행 중 에러가 발생하면:

```typescript
try {
  const result = await tool.call(...)
} catch (error) {
  // 1. 에러 분류
  const errorClass = classifyToolError(error)

  // 2. 에러 포맷팅
  const errorMessage = formatError(error)

  // 3. PostToolUseFailure 훅 실행
  for await (const msg of runPostToolUseFailureHooks(
    toolUseContext, tool, toolUseID, messageId,
    processedInput, errorMessage, isInterrupt, ...
  )) { ... }

  // 4. is_error tool_result 반환
  return [{
    message: createUserMessage({
      content: [{ type: 'tool_result', content: `<tool_use_error>...</tool_use_error>`, is_error: true, tool_use_id: toolUseID }],
      toolUseResult: `Error: ${errorMessage}`,
    }),
  }]
}
```

에러 분류기 `classifyToolError()`는 텔레메트리 안전 문자열을 추출한다:
- `TelemetrySafeError`: `telemetryMessage` 사용
- Node.js fs 에러: ENOENT, EACCES 등 에러 코드
- 알려진 에러 타입: 안정적인 `.name` 속성
- 기본: "Error" (축소된 3글자 식별자보다 유용)

---

## 4. 권한 모델

### 4.1 권한 모드

```typescript
export type ExternalPermissionMode =
  | 'acceptEdits'      // 편집 도구 자동 허용
  | 'bypassPermissions' // 모든 권한 우회
  | 'default'           // 기본: 위험한 작업은 사용자에게 확인
  | 'dontAsk'           // 확인 대신 거부
  | 'plan'              // 계획 모드: 읽기 전용만 허용

export type InternalPermissionMode =
  | ExternalPermissionMode
  | 'auto'              // AI 분류기가 권한 판정
  | 'bubble'            // 상위로 권한 위임
```

### 4.2 권한 동작 (Behavior)

```typescript
export type PermissionBehavior = 'allow' | 'deny' | 'ask'

export type PermissionResult =
  | PermissionAllowDecision   // { behavior: 'allow', updatedInput }
  | PermissionAskDecision     // { behavior: 'ask', message, suggestions? }
  | PermissionDenyDecision    // { behavior: 'deny', message }
  | { behavior: 'passthrough', message }  // MCP 도구용: 상위 판정에 위임
```

### 4.3 권한 규칙 시스템

권한 규칙은 여러 소스에서 정의되며, 계층적으로 적용된다:

```typescript
type PermissionRuleSource =
  | 'userSettings'     // ~/.claude/settings.json
  | 'projectSettings'  // .claude/settings.json
  | 'localSettings'    // .claude/settings.local.json
  | 'flagSettings'     // GrowthBook 피처 플래그
  | 'policySettings'   // 조직 정책
  | 'cliArg'           // CLI 인자 (--allowedTools)
  | 'command'          // /allowed-tools 명령
  | 'session'          // 세션 중 사용자 승인

type PermissionRuleValue = {
  toolName: string       // 예: "Bash", "mcp__server1"
  ruleContent?: string   // 예: "git *", "prefix:npm *"
}
```

### 4.4 권한 판정 우선순위

권한 판정은 다음 순서로 처리된다. 먼저 매칭되는 규칙이 최종 결정을 내린다:

```
1. Deny 규칙 확인
   - alwaysDenyRules에 도구가 있으면 즉시 deny
   - MCP 서버 수준 deny: "mcp__server1" 규칙이 해당 서버의 모든 도구를 deny

2. PreToolUse 훅 실행
   - 훅이 allow/deny를 반환하면 해당 결정 사용
   - 훅이 passthrough이면 다음 단계로

3. 도구별 checkPermissions()
   - 각 도구의 자체 권한 로직 실행
   - BashTool: 복합 명령어 파싱, 서브커맨드별 개별 권한 확인

4. Ask 규칙 확인
   - alwaysAskRules에 매칭되면 사용자 확인 필요

5. Allow 규칙 확인
   - alwaysAllowRules에 매칭되면 허용

6. 모드별 처리
   - dontAsk: ask를 deny로 변환
   - auto: AI 분류기로 판정
     - acceptEdits 모드에서 허용될 작업이면 빠른 경로로 허용
     - 안전 목록 도구면 분류기 건너뛰고 허용
     - 그 외 분류기 실행
   - default: 사용자에게 프롬프트

7. 사용자 프롬프트 (interactive)
   - 허용/거부/항상 허용/항상 거부 선택
```

### 4.5 BashTool 복합 명령어 보안

BashTool은 복합 명령어(파이프, &&, ;)를 개별 서브커맨드로 파싱하여 각각에 대해 권한을 확인한다:

```
사용자가 "git push && rm -rf /" 실행 시:
  - "git push" → allow (규칙에 의해)
  - "rm -rf /" → ask (위험한 명령)
  → 전체 결과: ask (가장 엄격한 결과 채택)
```

### 4.6 Speculative Classifier Check

BashTool의 경우 권한 확인과 병렬로 분류기 검사를 미리 시작한다:

```typescript
if (tool.name === BASH_TOOL_NAME && parsedInput.data && 'command' in parsedInput.data) {
  startSpeculativeClassifierCheck(
    (parsedInput.data as BashToolInput).command,
    appState.toolPermissionContext,
    toolUseContext.abortController.signal,
    toolUseContext.options.isNonInteractiveSession,
  )
}
```

이는 PreToolUse 훅, deny/ask 분류기, 권한 대화상자 설정과 병렬로 실행되어 지연시간을 줄인다.

---

## 5. 지연 도구 로딩 (Deferred Tool Loading)

### 5.1 개념

도구 수가 많아지면(내장 44+ MCP 동적) 모든 도구의 스키마를 초기 프롬프트에 포함하면 토큰 비용이 크다. 지연 로딩은 자주 사용하지 않는 도구의 스키마를 초기에 포함하지 않고, 모델이 필요할 때 `ToolSearchTool`을 통해 로딩하는 메커니즘이다.

### 5.2 지연 대상 판정

```typescript
export function isDeferredTool(tool: Tool): boolean {
  // 1. alwaysLoad === true이면 절대 지연하지 않음
  if (tool.alwaysLoad === true) return false

  // 2. MCP 도구는 항상 지연
  if (tool.isMcp === true) return true

  // 3. ToolSearch 자체는 절대 지연하지 않음
  if (tool.name === TOOL_SEARCH_TOOL_NAME) return false

  // 4. 특수 도구 예외 (Brief, AgentTool 등)
  // ...

  // 5. shouldDefer 플래그 확인
  return tool.shouldDefer === true
}
```

지연되는 도구는 모델에 이름만 전달되고 (`defer_loading: true`), 전체 스키마는 `ToolSearchTool` 호출 시에만 반환된다.

### 5.3 ToolSearchTool 검색 메커니즘

#### 직접 선택 모드

```
쿼리: "select:Read,Edit,Grep"
→ 정확한 이름으로 도구를 찾아 스키마 반환
```

#### 키워드 검색 모드

```
쿼리: "notebook jupyter"
→ 키워드 기반 점수 매기기로 최대 max_results개 반환
```

#### 필수 키워드 모드

```
쿼리: "+slack send"
→ "slack"이 이름에 포함된 도구 중 "send" 관련성 순으로 정렬
```

### 5.4 검색 점수 체계

```typescript
async function searchToolsWithKeywords(query, deferredTools, tools, maxResults) {
  // 각 도구에 대해 점수 계산
  for (const term of allScoringTerms) {
    // 도구 이름 파트와 정확히 일치: +10 (MCP는 +12)
    if (parsed.parts.includes(term)) score += parsed.isMcp ? 12 : 10

    // 도구 이름 파트의 부분 일치: +5 (MCP는 +6)
    else if (parsed.parts.some(part => part.includes(term))) score += parsed.isMcp ? 6 : 5

    // 전체 이름 포함 (폴백): +3
    if (parsed.full.includes(term) && score === 0) score += 3

    // searchHint 일치: +4 (큐레이트된 키워드)
    if (hintNormalized && pattern.test(hintNormalized)) score += 4

    // 설명(description) 일치: +2 (단어 경계 기준)
    if (pattern.test(descNormalized)) score += 2
  }
}
```

**searchHint 예시:** NotebookEditTool의 `searchHint: "jupyter"`는 모델이 "jupyter"로 검색할 때 이 도구를 찾을 수 있게 한다.

### 5.5 스키마 미전송 감지

지연 도구가 스키마 없이 호출되면 Zod 검증이 실패한다 (예: 배열 파라미터가 문자열로 전달). 이때 `buildSchemaNotSentHint()`가 모델에게 안내한다:

```typescript
export function buildSchemaNotSentHint(tool, messages, tools): string | null {
  if (!isToolSearchEnabledOptimistic()) return null
  if (!isToolSearchToolAvailable(tools)) return null
  if (!isDeferredTool(tool)) return null
  const discovered = extractDiscoveredToolNames(messages)
  if (discovered.has(tool.name)) return null
  return `This tool's schema was not sent to the API...
    Load the tool first: call ${TOOL_SEARCH_TOOL_NAME} with query "select:${tool.name}", then retry.`
}
```

---

## 6. 진행률 보고 (Progress Reporting)

### 6.1 타입별 진행률 데이터

각 도구는 자체 진행률 타입을 정의한다:

```typescript
// BashTool 진행률
type BashProgress = {
  type: 'bash_progress'
  output: string
  exitCode?: number
  // ...
}

// AgentTool 진행률
type AgentToolProgress = {
  type: 'agent_progress'
  // 서브에이전트 상태 정보
}

// MCP 도구 진행률
type MCPProgress = {
  type: 'mcp_progress'
  // MCP 프로토콜 진행률
}

// REPL 도구 진행률
type REPLToolProgress = {
  type: 'repl_progress'
  // ...
}
```

### 6.2 진행률 보고 흐름

```typescript
// tool.call() 내부에서 onProgress 콜백 호출
const result = await tool.call(
  callInput,
  toolUseContext,
  canUseTool,
  assistantMessage,
  progress => {
    onToolProgress({
      toolUseID: progress.toolUseID,
      data: progress.data,
    })
  },
)
```

### 6.3 진행률 임계값

진행률은 불필요한 UI 업데이트를 방지하기 위해 일정 시간이 지난 후에만 표시된다:

```typescript
// BashTool, AgentTool, PowerShellTool 모두 동일
const PROGRESS_THRESHOLD_MS = 2000  // 2초 후 진행률 표시
```

---

## 7. 결과 영속화 (Result Persistence)

### 7.1 개요

대용량 도구 결과는 디스크에 저장되고, 모델에는 미리보기만 전달된다. 이는 컨텍스트 윈도우 소모를 방지한다.

### 7.2 크기 제한 체계

```typescript
// 전역 기본값
export const DEFAULT_MAX_RESULT_SIZE_CHARS = 50_000

// 단일 결과 최대 토큰
export const MAX_TOOL_RESULT_TOKENS = 100_000

// 바이트 당 토큰 추정
export const BYTES_PER_TOKEN = 4

// 단일 결과 최대 바이트
export const MAX_TOOL_RESULT_BYTES = MAX_TOOL_RESULT_TOKENS * BYTES_PER_TOKEN  // 400KB

// 단일 메시지(병렬 결과 합산) 최대 문자
export const MAX_TOOL_RESULTS_PER_MESSAGE_CHARS = 200_000
```

### 7.3 도구별 임계값

각 도구는 `maxResultSizeChars`를 선언한다. 실제 임계값은 `getPersistenceThreshold()`로 결정된다:

```typescript
export function getPersistenceThreshold(
  toolName: string,
  declaredMaxResultSizeChars: number,
): number {
  // Infinity는 영속화 대상 아님 (FileReadTool: 순환 읽기 방지)
  if (!Number.isFinite(declaredMaxResultSizeChars)) {
    return declaredMaxResultSizeChars
  }
  // GrowthBook 오버라이드 확인
  const overrides = getFeatureValue_CACHED_MAY_BE_STALE(PERSIST_THRESHOLD_OVERRIDE_FLAG, {})
  const override = overrides?.[toolName]
  if (typeof override === 'number' && Number.isFinite(override) && override > 0) {
    return override
  }
  // 도구 선언값과 전역 기본값 중 작은 것
  return Math.min(declaredMaxResultSizeChars, DEFAULT_MAX_RESULT_SIZE_CHARS)
}
```

| 도구 | 선언된 maxResultSizeChars | 실효 임계값 |
|------|-------------------------|-----------|
| BashTool | 30,000 | 30,000 |
| GrepTool | 20,000 | 20,000 |
| FileReadTool | Infinity | 영속화 안 함 |
| WebFetchTool | 100,000 | 50,000 (전역 상한) |
| MCPTool | 100,000 | 50,000 (전역 상한) |
| AgentTool | 100,000 | 50,000 (전역 상한) |
| 대부분의 도구 | 100,000 | 50,000 (전역 상한) |

### 7.4 영속화 형식

결과가 임계값을 초과하면:
1. 세션 디렉토리 (`{projectDir}/{sessionId}/tool-results/`)에 파일로 저장
2. 모델에는 `<persisted-output>` 태그로 감싼 미리보기 + 파일 경로 전달
3. 메시지 단위 예산(`MAX_TOOL_RESULTS_PER_MESSAGE_CHARS = 200,000`)도 적용되어, 병렬 도구 결과의 합산이 예산을 초과하면 가장 큰 결과부터 영속화

---

## 8. 주요 도구 구현 상세

### 8.1 BashTool

가장 복잡한 도구 (160KB+). 주요 기능:

- **셸 실행:** 사용자의 셸 환경에서 명령어 실행
- **샌드박싱:** macOS Seatbelt(`sandbox-exec`), Linux 네임스페이스 기반 격리
- **백그라운드 태스크:** 장시간 명령을 백그라운드로 이동
- **sed 미리보기:** sed 명령을 FileEdit로 변환하여 diff 표시 (`_simulatedSedEdit`)
- **복합 명령어 파싱:** 파이프, `&&`, `;` 등을 개별 서브커맨드로 분석하여 각각 권한 확인
- **출력 제한:** `maxResultSizeChars = 30,000`

### 8.2 FileEditTool

- **old_string/new_string 패턴:** 정확한 문자열 매칭으로 편집
- **충돌 감지:** 파일 상태 캐시를 통해 외부 변경 감지
- **팀 메모리 비밀 검사:** 편집 내용에 시크릿이 포함되었는지 확인
- **replace_all 옵션:** 모든 일치 항목 일괄 교체

### 8.3 AgentTool

가장 큰 도구 (233KB). 서브에이전트 생성 모드:

- **fork:** 부모의 컨텍스트를 공유하는 가벼운 서브에이전트
- **teammate:** 독립적인 동시 실행 에이전트
- **remote:** 원격 실행 에이전트

### 8.4 ToolSearchTool

지연 로딩 시스템의 게이트웨이. 주요 특성:

- `shouldDefer: false` -- 자기 자신은 절대 지연되지 않음
- 키워드 검색, 직접 선택, MCP 접두사 검색 지원
- 도구 설명 메모이제이션으로 반복 검색 최적화
- 결과는 `<functions>` 블록으로 반환되어 모델이 즉시 도구를 호출 가능

---

## 9. MCP 도구 통합

### 9.1 개요

MCP(Model Context Protocol) 도구는 외부 서버에서 동적으로 제공되는 도구다. `MCPTool` 템플릿이 각 MCP 서버의 도구마다 복제(clone)되어 내장 도구와 동일한 인터페이스로 동작한다.

### 9.2 이름 규칙

MCP 도구 이름은 `mcp__{serverName}__{toolName}` 형식이다:
- `mcp__claude_ai_Slack__send_message`
- `mcp__memory__create_entities`

### 9.3 권한 처리

- MCP 도구는 항상 지연 로딩 대상 (`isMcp === true → isDeferredTool() === true`)
- `alwaysLoad: true`로 지연 로딩을 회피할 수 있음 (`_meta['anthropic/alwaysLoad']`)
- 서버 수준 deny 규칙: `mcp__server1`이 deny 목록에 있으면 해당 서버의 모든 도구가 차단
- PostToolUse 훅이 MCP 도구의 출력을 수정할 수 있음 (`updatedMCPToolOutput`)

### 9.4 서버 연결 유형

```typescript
export type McpServerType =
  | 'stdio'          // 표준 입출력
  | 'sse'            // Server-Sent Events
  | 'http'           // HTTP
  | 'ws'             // WebSocket
  | 'sdk'            // SDK 내장
  | 'sse-ide'        // IDE SSE
  | 'ws-ide'         // IDE WebSocket
  | 'claudeai-proxy' // Claude.ai 프록시
```

---

## 10. 훅 시스템과의 통합

### 10.1 도구 실행 훅 이벤트

| 이벤트 | 시점 | 가능한 동작 |
|--------|------|-----------|
| `PreToolUse` | 도구 실행 전 | 허용/거부/입력 수정/중단/추가 컨텍스트 |
| `PostToolUse` | 성공적 실행 후 | 출력 수정(MCP)/추가 컨텍스트/실행 중단 |
| `PostToolUseFailure` | 실행 실패 후 | 추가 컨텍스트/차단 에러 |
| `PermissionRequest` | 권한 확인 시 | 허용/거부 (헤드리스 에이전트용) |
| `PermissionDenied` | 권한 거부 후 | 재시도 허용 (auto 모드 분류기 거부 시) |

### 10.2 훅 타이밍

```typescript
export const HOOK_TIMING_DISPLAY_THRESHOLD_MS = 500   // 훅 소요시간 표시 임계값
const SLOW_PHASE_LOG_THRESHOLD_MS = 2000              // 느린 단계 로그 경고 임계값
```

500ms 이상 소요된 훅은 인라인 타이밍 요약이 표시되고, 2000ms 이상은 디버그 로그에 경고가 기록된다.

---

## 11. 렌더링 시스템

각 도구는 다양한 UI 상태에 대한 렌더링 메서드를 제공한다:

| 메서드 | 용도 |
|--------|------|
| `renderToolUseMessage` | 도구 호출 표시 (입력이 스트리밍 중일 수 있음) |
| `renderToolResultMessage` | 도구 결과 표시 |
| `renderToolUseProgressMessage` | 실행 중 진행률 표시 |
| `renderToolUseRejectedMessage` | 권한 거부 시 표시 |
| `renderToolUseErrorMessage` | 에러 발생 시 표시 |
| `renderToolUseQueuedMessage` | 대기 중 표시 |
| `renderGroupedToolUse` | 병렬 도구 그룹 표시 (non-verbose) |
| `renderToolUseTag` | 도구 호출 옆 태그 (타임아웃, 모델명 등) |

**condensed 스타일:** 검색/읽기 작업(`isSearchOrReadCommand`)은 축소된 표시로 접을 수 있다. `isResultTruncated()`가 `true`를 반환하면 클릭으로 확장할 수 있는 어포던스가 제공된다.

**트랜스크립트 검색:** `extractSearchText()`는 트랜스크립트 모드에서 검색 인덱싱용 텍스트를 반환한다. 이 텍스트는 실제 렌더링된 텍스트와 일치해야 한다 (팬텀 텍스트 금지).

---

## 12. 설계 원칙 요약

1. **Fail-Closed 기본값:** 모든 보안 관련 속성은 보수적 기본값 (`isConcurrencySafe: false`, `isReadOnly: false`)
2. **계층적 권한:** Deny > Hook > Ask > Allow > Mode 순서로 가장 엄격한 결과 채택
3. **캐시 안정성:** 도구 정렬이 프롬프트 캐시 키에 영향을 미치므로, 내장/MCP 도구를 분리 파티션으로 정렬
4. **지연 로딩:** 토큰 절약을 위해 자주 사용하지 않는 도구는 이름만 노출하고 필요시 스키마 로딩
5. **결과 영속화:** 대용량 결과를 디스크에 저장하여 컨텍스트 윈도우 보호
6. **Backfill 분리:** 관찰용 입력과 실행용 입력을 분리하여 트랜스크립트 안정성 보장
7. **Speculative 실행:** BashTool 분류기 검사를 훅/권한과 병렬로 미리 시작하여 지연 최소화
