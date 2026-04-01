# 03. QueryEngine: 대화 수명주기와 쿼리 실행 엔진

## 개요

QueryEngine은 Claude Code의 핵심 런타임 엔진으로, 사용자 메시지 수신부터 모델 응답, 도구 실행, 컨텍스트 윈도우 관리까지 전체 대화 수명주기를 관장한다. 하나의 세션에 하나의 QueryEngine 인스턴스가 생성되며, `submitMessage()` 호출마다 동일 대화 내에서 새로운 턴(turn)을 시작한다.

핵심 아키텍처는 세 개의 계층으로 구성된다:

1. **QueryEngine** (`QueryEngine.ts`) -- 세션 상태 관리, SDK 메시지 변환, 사용량 추적
2. **query / queryLoop** (`query.ts`) -- 도구 호출 루프, 컨텍스트 압축, 에러 복구
3. **queryModelWithStreaming** (`services/api/claude.ts`) -- API 통신, 스트리밍 파싱, 재시도 로직

---

## 1. QueryEngine 클래스 구조

### 1.1 핵심 상태

```typescript
export class QueryEngine {
  private config: QueryEngineConfig
  private mutableMessages: Message[]
  private abortController: AbortController
  private permissionDenials: SDKPermissionDenial[]
  private totalUsage: NonNullableUsage
  private hasHandledOrphanedPermission = false
  private readFileState: FileStateCache
  private discoveredSkillNames = new Set<string>()
  private loadedNestedMemoryPaths = new Set<string>()
}
```

| 필드 | 설명 |
|------|------|
| `mutableMessages` | 대화 전체 히스토리. 턴 간 유지되며 도구 결과, 어시스턴트 응답이 순차적으로 push된다 |
| `abortController` | 사용자 인터럽트(ESC) 시 스트리밍과 도구 실행을 중단하는 시그널 |
| `permissionDenials` | 거부된 도구 사용 시도를 SDK 리포팅용으로 누적 |
| `totalUsage` | 세션 전체의 input/output/cache 토큰 사용량 |
| `readFileState` | 이미 읽은 파일의 캐시 상태. 메모리 어태치먼트 중복 방지에 사용 |
| `discoveredSkillNames` | 턴 단위로 초기화되는 스킬 디스커버리 추적 |

### 1.2 QueryEngineConfig

```typescript
export type QueryEngineConfig = {
  cwd: string
  tools: Tools
  commands: Command[]
  mcpClients: MCPServerConnection[]
  agents: AgentDefinition[]
  canUseTool: CanUseToolFn
  getAppState: () => AppState
  setAppState: (f: (prev: AppState) => AppState) => void
  initialMessages?: Message[]
  readFileCache: FileStateCache
  customSystemPrompt?: string
  appendSystemPrompt?: string
  userSpecifiedModel?: string
  fallbackModel?: string
  thinkingConfig?: ThinkingConfig
  maxTurns?: number
  maxBudgetUsd?: number
  taskBudget?: { total: number }
  jsonSchema?: Record<string, unknown>
  verbose?: boolean
  replayUserMessages?: boolean
  handleElicitation?: ToolUseContext['handleElicitation']
  includePartialMessages?: boolean
  setSDKStatus?: (status: SDKStatus) => void
  abortController?: AbortController
  orphanedPermission?: OrphanedPermission
  snipReplay?: (
    yieldedSystemMsg: Message,
    store: Message[],
  ) => { messages: Message[]; executed: boolean } | undefined
}
```

`maxTurns`와 `maxBudgetUsd`는 에이전트 루프의 안전 가드레일이다. `taskBudget`은 API의 `output_config.task_budget`으로 전달되어 서버 측에서도 긴 에이전틱 루프의 총 예산을 제한한다.

---

## 2. 전체 쿼리 흐름

### 2.1 흐름 다이어그램

```mermaid
sequenceDiagram
    participant User as 사용자/SDK
    participant QE as QueryEngine
    participant Q as query
    participant QL as queryLoop
    participant API as claude.ts
    participant STE as StreamingToolExecutor

    User->>QE: submitMessage(prompt)
    QE->>QE: processUserInput() -- 슬래시 커맨드 처리
    QE->>QE: mutableMessages.push(userMessages)
    QE->>QE: recordTranscript() -- 트랜스크립트 저장
    QE->>Q: query({ messages, systemPrompt, ... })
    Q->>QL: queryLoop(params)

    loop 도구 호출 루프 (while true)
        QL->>QL: snipCompact / microcompact / contextCollapse
        QL->>QL: autoCompactIfNeeded()
        QL->>QL: calculateTokenWarningState() -- 블로킹 한계 체크
        QL->>API: queryModelWithStreaming()
        API-->>QL: stream events (message_start, content_block_*, message_delta, message_stop)
        QL->>STE: addTool(block) -- 스트리밍 중 도구 큐잉
        STE-->>QL: 완료된 도구 결과 yield
        QL->>QL: getRemainingResults() -- 나머지 도구 결과 수집
        QL->>QL: getAttachmentMessages() -- 메모리/스킬/큐 어태치먼트
        alt needsFollowUp (도구 호출 존재)
            QL->>QL: messages = [...messages, ...assistant, ...toolResults]
            QL->>QL: continue (다음 반복)
        else 완료
            QL->>QL: handleStopHooks()
            QL-->>Q: return { reason: 'completed' }
        end
    end

    Q-->>QE: yield 메시지들
    QE->>QE: totalUsage 누적, 트랜스크립트 기록
    QE-->>User: yield SDKMessage (result)
```

### 2.2 submitMessage() 상세

`submitMessage()`는 `AsyncGenerator<SDKMessage>`를 반환한다. 주요 단계:

1. **설정 초기화**: `discoveredSkillNames` 초기화, CWD 설정, 시스템 프롬프트 조립
2. **canUseTool 래핑**: 도구 사용 거부를 `permissionDenials`에 기록하는 래퍼 생성
3. **processUserInput()**: 입력 텍스트를 메시지로 변환. 슬래시 커맨드 감지 및 처리
4. **mutableMessages.push()**: 새 메시지를 대화 히스토리에 추가
5. **recordTranscript()**: 디스크에 트랜스크립트 저장 (--resume 지원)
6. **query() 호출**: 핵심 쿼리 루프 진입
7. **스트림 이벤트 처리**: `stream_event`에서 usage 추적, `message_stop`에서 `totalUsage` 누적
8. **결과 yield**: `type: 'result'` 메시지로 최종 결과 반환

슬래시 커맨드(`/compact`, `/clear` 등)가 감지되면 `shouldQuery === false`가 되어 API 호출 없이 로컬에서 처리 후 결과를 반환한다.

### 2.3 사용량 추적

스트림 이벤트에서 토큰 사용량을 실시간으로 추적한다:

```typescript
// submitMessage() 내부의 스트림 이벤트 처리
case 'stream_event':
  if (message.event.type === 'message_start') {
    currentMessageUsage = EMPTY_USAGE
    currentMessageUsage = updateUsage(
      currentMessageUsage,
      message.event.message.usage,
    )
  }
  if (message.event.type === 'message_delta') {
    currentMessageUsage = updateUsage(
      currentMessageUsage,
      message.event.usage,
    )
  }
  if (message.event.type === 'message_stop') {
    this.totalUsage = accumulateUsage(
      this.totalUsage,
      currentMessageUsage,
    )
  }
  break
```

`updateUsage()`는 개별 메시지의 usage를 최신 값으로 갱신하고, `accumulateUsage()`는 세션 전체 누적 합산을 수행한다:

```typescript
export function accumulateUsage(
  totalUsage: Readonly<NonNullableUsage>,
  messageUsage: Readonly<NonNullableUsage>,
): NonNullableUsage {
  return {
    input_tokens: totalUsage.input_tokens + messageUsage.input_tokens,
    cache_creation_input_tokens:
      totalUsage.cache_creation_input_tokens +
      messageUsage.cache_creation_input_tokens,
    cache_read_input_tokens:
      totalUsage.cache_read_input_tokens + messageUsage.cache_read_input_tokens,
    output_tokens: totalUsage.output_tokens + messageUsage.output_tokens,
    server_tool_use: {
      web_search_requests:
        totalUsage.server_tool_use.web_search_requests +
        messageUsage.server_tool_use.web_search_requests,
    },
  }
}
```

---

## 3. 쿼리 루프 (queryLoop)

### 3.1 루프 상태

`queryLoop`은 `while (true)` 루프로 도구 호출이 있을 때마다 반복된다. 반복 간 상태는 `State` 객체로 관리된다:

```typescript
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState | undefined
  maxOutputTokensRecoveryCount: number
  hasAttemptedReactiveCompact: boolean
  maxOutputTokensOverride: number | undefined
  pendingToolUseSummary: Promise<ToolUseSummaryMessage | null> | undefined
  stopHookActive: boolean | undefined
  turnCount: number
  transition: Continue | undefined
}
```

`transition` 필드는 이전 반복이 왜 계속되었는지를 기록한다: `'next_turn'`, `'reactive_compact_retry'`, `'max_output_tokens_recovery'`, `'collapse_drain_retry'`, `'stop_hook_blocking'`, `'token_budget_continuation'` 등.

### 3.2 반복 단계

각 반복의 실행 순서:

```mermaid
flowchart TD
    A[반복 시작] --> B[applyToolResultBudget - 도구 결과 크기 제한]
    B --> C[snipCompactIfNeeded - 히스토리 스니핑]
    C --> D[microcompact - 마이크로 압축]
    D --> E[contextCollapse - 컨텍스트 접기]
    E --> F[autoCompactIfNeeded - 자동 압축]
    F --> G{블로킹 한계 도달?}
    G -->|예| H[PROMPT_TOO_LONG 에러 반환]
    G -->|아니오| I[queryModelWithStreaming - API 호출]
    I --> J[스트림 이벤트 처리 + 도구 큐잉]
    J --> K{needsFollowUp?}
    K -->|아니오| L{에러 복구 필요?}
    L -->|413 PTL| M[reactiveCompact / contextCollapse drain]
    L -->|max_output_tokens| N[복구 메시지 주입 최대 3회]
    L -->|아니오| O[handleStopHooks]
    O --> P{stopHook 블로킹?}
    P -->|예| Q[블로킹 에러 주입 후 continue]
    P -->|아니오| R[return completed]
    K -->|예| S[도구 결과 수집]
    S --> T[어태치먼트 메시지 수집]
    T --> U{maxTurns 초과?}
    U -->|예| V[max_turns_reached 반환]
    U -->|아니오| W["state = { messages: [...msg, ...assistant, ...toolResults] }"]
    W --> A
```

### 3.3 도구 결과의 메시지 구성

도구 실행 결과는 `tool_result` 블록으로 포장되어 `UserMessage`로 변환된 후 다음 반복의 `messages` 배열에 포함된다:

```typescript
// 루프 끝에서 다음 반복을 위한 상태 구성
const next: State = {
  messages: [...messagesForQuery, ...assistantMessages, ...toolResults],
  toolUseContext: toolUseContextWithQueryTracking,
  autoCompactTracking: tracking,
  turnCount: nextTurnCount,
  // ...
  transition: { reason: 'next_turn' },
}
state = next
```

이 구조가 Claude API의 대화 프로토콜과 정합한다: `user → assistant(tool_use) → user(tool_result) → assistant → ...`

---

## 4. API 통신 계층

### 4.1 queryModelWithStreaming

최상위 API 호출 함수. VCR(녹화/재생) 래퍼를 통해 `queryModel()`을 실행한다:

```typescript
export async function* queryModelWithStreaming({
  messages, systemPrompt, thinkingConfig, tools, signal, options,
}: { ... }): AsyncGenerator<
  StreamEvent | AssistantMessage | SystemAPIErrorMessage,
  void
> {
  return yield* withStreamingVCR(messages, async function* () {
    yield* queryModel(messages, systemPrompt, thinkingConfig, tools, signal, options)
  })
}
```

### 4.2 스트리밍 이벤트 처리

`queryModel()` 내부에서 Anthropic SDK의 raw stream을 소비한다. 주요 이벤트 타입:

| 이벤트 | 설명 |
|--------|------|
| `message_start` | 새 메시지 시작. usage 초기화 |
| `content_block_start` | 콘텐츠 블록 시작. tool_use, text, thinking 등 타입별 초기화 |
| `content_block_delta` | 증분 데이터. text_delta, input_json_delta, thinking_delta 등 |
| `content_block_stop` | 블록 완료. AssistantMessage로 변환하여 yield |
| `message_delta` | 메시지 수준 usage 업데이트, stop_reason 수신 |
| `message_stop` | 메시지 완료. 최종 usage 로깅 |

스트림 처리 중 핵심 패턴:

```typescript
for await (const part of stream) {
  resetStreamIdleTimer()  // idle watchdog 갱신

  switch (part.type) {
    case 'message_start': {
      partialMessage = part.message
      ttftMs = Date.now() - start
      usage = updateUsage(usage, part.message?.usage)
      break
    }
    case 'content_block_start':
      // 타입별로 contentBlocks[part.index] 초기화
      break
    case 'content_block_delta': {
      // input_json_delta: 도구 입력 JSON 문자열 누적
      // text_delta: 텍스트 누적
      // thinking_delta: 사고 과정 누적
      break
    }
    case 'content_block_stop':
      // 완성된 블록으로 AssistantMessage 생성 → yield
      break
    case 'message_delta':
      usage = updateUsage(usage, part.usage)
      stopReason = part.delta.stop_reason
      break
    case 'message_stop':
      // 최종 로깅 및 정리
      break
  }
}
```

### 4.3 스트리밍 안전 장치

- **Idle Watchdog**: `STREAM_IDLE_TIMEOUT_MS` (기본 90초) 동안 청크가 없으면 스트림 강제 종료
- **Stall 감지**: 30초 이상 간격의 청크를 감지하여 로깅
- **Non-streaming Fallback**: 스트리밍 실패 시 단일 요청으로 폴백 (타임아웃: 원격 120초, 로컬 300초)

---

## 5. 도구 실행 시스템

### 5.1 StreamingToolExecutor

모델이 스트리밍하는 동안 도구를 즉시 실행하여 레이턴시를 줄이는 핵심 컴포넌트다.

```typescript
type ToolStatus = 'queued' | 'executing' | 'completed' | 'yielded'

type TrackedTool = {
  id: string
  block: ToolUseBlock
  assistantMessage: AssistantMessage
  status: ToolStatus
  isConcurrencySafe: boolean
  promise?: Promise<void>
  results?: Message[]
  pendingProgress: Message[]
  contextModifiers?: Array<(context: ToolUseContext) => ToolUseContext>
}
```

#### 동시성 제어 규칙

```typescript
private canExecuteTool(isConcurrencySafe: boolean): boolean {
  const executingTools = this.tools.filter(t => t.status === 'executing')
  return (
    executingTools.length === 0 ||
    (isConcurrencySafe && executingTools.every(t => t.isConcurrencySafe))
  )
}
```

- **동시 실행 안전한 도구** (읽기 전용: Read, Grep, Glob 등): 서로 병렬 실행 가능
- **동시 실행 안전하지 않은 도구** (쓰기: Edit, Bash 등): 단독 실행. 다른 모든 도구 완료 후 시작

```mermaid
flowchart LR
    A[tool_use 블록 수신] --> B{isConcurrencySafe?}
    B -->|예| C{실행 중인 도구가<br/>모두 concurrency safe?}
    C -->|예| D[즉시 병렬 실행]
    C -->|아니오| E[큐에서 대기]
    B -->|아니오| F{실행 중인<br/>도구 없음?}
    F -->|예| G[단독 실행]
    F -->|아니오| E
```

#### 에러 전파

하나의 Bash 도구가 에러를 발생시키면 `siblingAbortController`를 통해 형제 프로세스를 즉시 중단한다. 부모의 `abortController`는 영향받지 않아 쿼리 루프 자체는 계속된다.

```typescript
private getAbortReason(tool: TrackedTool):
  'sibling_error' | 'user_interrupted' | 'streaming_fallback' | null {
  if (this.discarded) return 'streaming_fallback'
  if (this.hasErrored) return 'sibling_error'
  if (this.toolUseContext.abortController.signal.aborted) {
    if (this.toolUseContext.abortController.signal.reason === 'interrupt') {
      return this.getToolInterruptBehavior(tool) === 'cancel'
        ? 'user_interrupted'
        : null
    }
    return 'user_interrupted'
  }
  return null
}
```

### 5.2 runTools (비스트리밍 경로)

`StreamingToolExecutor`가 비활성화된 경우의 폴백 경로다. 도구 호출을 파티션으로 분할하여 concurrency-safe 그룹은 병렬로, 나머지는 순차적으로 실행한다:

```typescript
export async function* runTools(
  toolUseMessages: ToolUseBlock[],
  assistantMessages: AssistantMessage[],
  canUseTool: CanUseToolFn,
  toolUseContext: ToolUseContext,
): AsyncGenerator<MessageUpdate, void> {
  let currentContext = toolUseContext
  for (const { isConcurrencySafe, blocks } of partitionToolCalls(
    toolUseMessages, currentContext,
  )) {
    if (isConcurrencySafe) {
      // 병렬 실행
      for await (const update of runToolsConcurrently(
        blocks, assistantMessages, canUseTool, currentContext,
      )) { yield { message: update.message } }
    } else {
      // 순차 실행
      for (const block of blocks) {
        yield* runSingleTool(block, assistantMessages, canUseTool, currentContext)
      }
    }
  }
}
```

---

## 6. 재시도 로직 (withRetry)

### 6.1 구조

```typescript
export async function* withRetry<T>(
  getClient: () => Promise<Anthropic>,
  operation: (client: Anthropic, attempt: number, context: RetryContext) => Promise<T>,
  options: RetryOptions,
): AsyncGenerator<SystemAPIErrorMessage, T> {
  const maxRetries = getMaxRetries(options)  // 기본값: 10
  let consecutive529Errors = options.initialConsecutive529Errors ?? 0

  for (let attempt = 1; attempt <= maxRetries + 1; attempt++) {
    try {
      return await operation(client, attempt, retryContext)
    } catch (error) {
      // 에러 분류 및 재시도 결정
    }
  }
}
```

### 6.2 에러 분류

| HTTP 상태 | 동작 | 설명 |
|-----------|------|------|
| 408, 409 | 재시도 | 요청 타임아웃, 충돌 |
| 429 | 재시도 + fast mode 폴백 | 요율 제한 |
| 529 | 재시도 (최대 3회) + 모델 폴백 | 서버 과부하 |
| 5xx | 재시도 | 서버 에러 |
| 400 | 재시도 불가 (컨텍스트 오버플로우 제외) | 잘못된 요청 |
| 401, 403 | 토큰 갱신 후 재시도 | 인증 실패 |
| 422 | 재시도 불가 | 처리 불가 |

### 6.3 Fast Mode 폴백

429/529 발생 시 fast mode 처리:

```typescript
if (wasFastModeActive && error instanceof APIError &&
    (error.status === 429 || is529Error(error))) {
  const retryAfterMs = getRetryAfterMs(error)
  if (retryAfterMs !== null && retryAfterMs < SHORT_RETRY_THRESHOLD_MS) {
    // 짧은 대기: fast mode 유지하며 재시도 (캐시 보존)
    await sleep(retryAfterMs, options.signal, { abortError })
    continue
  }
  // 긴 대기: 쿨다운 진입 (표준 속도 모델로 전환)
  triggerFastModeCooldown(Date.now() + cooldownMs, cooldownReason)
  retryContext.fastMode = false
  continue
}
```

### 6.4 연속 529 에러 시 모델 폴백

3회 이상 연속 529 에러 발생 시 폴백 모델로 전환한다:

```typescript
if (is529Error(error)) {
  consecutive529Errors++
  if (consecutive529Errors >= MAX_529_RETRIES) {  // MAX_529_RETRIES = 3
    if (options.fallbackModel) {
      throw new FallbackTriggeredError(options.model, options.fallbackModel)
    }
  }
}
```

`FallbackTriggeredError`는 `queryLoop`에서 캐치되어 모델을 전환하고, 어시스턴트 메시지를 초기화한 뒤 동일 요청을 재시도한다.

### 6.5 Persistent Retry (무인 세션)

`CLAUDE_CODE_UNATTENDED_RETRY` 환경변수가 활성화된 무인 세션에서는 429/529를 무한 재시도한다:

```typescript
const persistent = isPersistentRetryEnabled() && isTransientCapacityError(error)
if (attempt > maxRetries && !persistent) {
  throw new CannotRetryError(error, retryContext)
}
```

최대 백오프는 5분, 리셋 캡은 6시간이며, 30초마다 하트비트를 yield하여 호스트 환경이 세션을 idle로 판정하지 않도록 한다.

### 6.6 지수 백오프와 지터

기본 딜레이 500ms에서 시작하여 지수적으로 증가하며, 지터를 추가하여 thundering herd 문제를 방지한다.

---

## 7. Thinking 모드

### 7.1 ThinkingConfig 타입

```typescript
export type ThinkingConfig =
  | { type: 'adaptive' }
  | { type: 'enabled'; budgetTokens: number }
  | { type: 'disabled' }
```

### 7.2 모드 결정 로직

API 요청 파라미터 구성 시:

```typescript
if (hasThinking && modelSupportsThinking(options.model)) {
  if (!isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING) &&
      modelSupportsAdaptiveThinking(options.model)) {
    // adaptive thinking 지원 모델: 예산 없이 adaptive 사용
    thinking = { type: 'adaptive' }
  } else {
    // adaptive 미지원: 모델별 기본 예산 또는 사용자 지정 예산
    let thinkingBudget = getMaxThinkingTokensForModel(options.model)
    if (thinkingConfig.type === 'enabled' && thinkingConfig.budgetTokens !== undefined) {
      thinkingBudget = thinkingConfig.budgetTokens
    }
    thinkingBudget = Math.min(maxOutputTokens - 1, thinkingBudget)
    thinking = { budget_tokens: thinkingBudget, type: 'enabled' }
  }
}
```

### 7.3 Thinking 블록 규칙

소스 코드의 주석에 명시된 세 가지 규칙:

1. thinking 또는 redacted_thinking 블록이 포함된 메시지는 `max_thinking_length > 0`인 쿼리의 일부여야 한다
2. thinking 블록이 메시지의 마지막 블록이 될 수 없다
3. thinking 블록은 어시스턴트 궤적(trajectory) 동안 보존되어야 한다 -- 단일 턴이거나, tool_use를 포함하면 후속 tool_result와 다음 어시스턴트 메시지까지

---

## 8. 토큰 카운팅과 비용

### 8.1 비용 계산

```typescript
export function calculateUSDCost(resolvedModel: string, usage: Usage): number {
  const modelCosts = getModelCosts(resolvedModel, usage)
  return tokensToUSDCost(modelCosts, usage)
}
```

모델별로 input/output/cache_read/cache_creation 토큰의 MTok당 단가가 정의되어 있다. `cost-tracker.ts`에서 세션 전체 비용을 추적하며, 최종 결과에 `total_cost_usd`로 포함된다.

### 8.2 예산 강제

- **maxBudgetUsd**: USD 기반 총 비용 한도
- **maxTurns**: 턴 횟수 한도. 초과 시 `max_turns_reached` 어태치먼트를 yield하고 종료
- **taskBudget**: API의 `output_config.task_budget`으로 전달. 압축 후에는 남은 예산(`remaining`)을 계산하여 전달

```typescript
if (maxTurns && nextTurnCount > maxTurns) {
  yield createAttachmentMessage({
    type: 'max_turns_reached',
    maxTurns,
    turnCount: nextTurnCount,
  })
  return { reason: 'max_turns', turnCount: nextTurnCount }
}
```

---

## 9. 모델 선택

### 9.1 런타임 모델 결정

```typescript
export function getRuntimeMainLoopModel(params: {
  permissionMode: PermissionMode
  mainLoopModel: string
  exceeds200kTokens?: boolean
}): ModelName {
  const { permissionMode, mainLoopModel, exceeds200kTokens = false } = params

  // opusplan 설정: plan 모드에서 200K 이하일 때 Opus 사용
  if (getUserSpecifiedModelSetting() === 'opusplan' &&
      permissionMode === 'plan' && !exceeds200kTokens) {
    return getDefaultOpusModel()
  }
  // ...
}
```

### 9.2 모드별 동작

| 모드 | 설명 |
|------|------|
| auto | 기본값. Sonnet 계열 모델 |
| fast | Haiku 계열. 간단한 작업에 최적화 |
| plan | Plan 모드에서 모델 선택 로직 변경 |
| balanced | 균형 잡힌 성능/비용 |

### 9.3 연속 529 시 폴백

`queryLoop`에서 `FallbackTriggeredError` 캐치 시:

```typescript
} catch (innerError) {
  if (innerError instanceof FallbackTriggeredError && fallbackModel) {
    currentModel = fallbackModel
    attemptWithFallback = true

    // 이전 시도의 메시지 초기화
    assistantMessages.length = 0
    toolResults.length = 0
    toolUseBlocks.length = 0
    needsFollowUp = false

    // StreamingToolExecutor 폐기 및 재생성
    if (streamingToolExecutor) {
      streamingToolExecutor.discard()
      streamingToolExecutor = new StreamingToolExecutor(
        toolUseContext.options.tools, canUseTool, toolUseContext,
      )
    }

    toolUseContext.options.mainLoopModel = fallbackModel

    yield createSystemMessage(
      `Switched to ${renderModelName(innerError.fallbackModel)} due to high demand for ${renderModelName(innerError.originalModel)}`,
      'warning',
    )
    continue
  }
}
```

---

## 10. 컨텍스트 윈도우 관리

### 10.1 토큰 경고 상태

```typescript
export function calculateTokenWarningState(
  tokenUsage: number,
  model: string,
): {
  percentLeft: number
  isAboveWarningThreshold: boolean
  isAboveErrorThreshold: boolean
  isAboveAutoCompactThreshold: boolean
  isAtBlockingLimit: boolean
} {
  const autoCompactThreshold = getAutoCompactThreshold(model)
  const threshold = isAutoCompactEnabled()
    ? autoCompactThreshold
    : getEffectiveContextWindowSize(model)

  const percentLeft = Math.max(0,
    Math.round(((threshold - tokenUsage) / threshold) * 100))

  const warningThreshold = threshold - WARNING_THRESHOLD_BUFFER_TOKENS
  const errorThreshold = threshold - ERROR_THRESHOLD_BUFFER_TOKENS
  // ...
}
```

### 10.2 압축 전략 계층

`queryLoop`에서 매 반복마다 다단계 압축 파이프라인이 실행된다:

```mermaid
flowchart TD
    A[메시지 배열] --> B["1. applyToolResultBudget()<br/>도구 결과 크기 제한"]
    B --> C["2. snipCompactIfNeeded()<br/>히스토리 스니핑"]
    C --> D["3. microcompact()<br/>마이크로 압축"]
    D --> E["4. contextCollapse<br/>컨텍스트 접기"]
    E --> F["5. autoCompactIfNeeded()<br/>자동 압축"]
    F --> G[API 호출]
    G --> H{413 에러?}
    H -->|예| I["6. contextCollapse.recoverFromOverflow()<br/>접기 드레인"]
    I --> J{복구 성공?}
    J -->|아니오| K["7. tryReactiveCompact()<br/>반응형 압축"]
    J -->|예| L[재시도]
    K --> M{복구 성공?}
    M -->|예| L
    M -->|아니오| N[에러 표면화]
```

#### 각 전략의 역할

| 전략 | 설명 | 타이밍 |
|------|------|--------|
| **Tool Result Budget** | 개별 도구 결과의 문자 수를 제한하여 대형 출력 관리 | API 호출 전 |
| **Snip Compact** | 오래된 히스토리 구간을 잘라내기 | API 호출 전 |
| **Microcompact** | 이전 턴의 도구 결과를 요약/축소 | API 호출 전 |
| **Context Collapse** | 대화 구간을 접어서 요약으로 대체 | API 호출 전 |
| **Auto Compact** | 토큰 임계값 초과 시 전체 대화를 요약 | API 호출 전 |
| **Reactive Compact** | 413 에러 수신 후 긴급 압축 | API 호출 후 (에러 복구) |

### 10.3 자동 압축 후 상태 관리

압축 성공 시 tracking 상태가 초기화되고, 압축된 메시지로 계속한다:

```typescript
if (compactionResult) {
  // task_budget: 압축 전 컨텍스트 윈도우 캡처
  if (params.taskBudget) {
    const preCompactContext = finalContextTokensFromLastResponse(messagesForQuery)
    taskBudgetRemaining = Math.max(0,
      (taskBudgetRemaining ?? params.taskBudget.total) - preCompactContext)
  }

  tracking = {
    compacted: true,
    turnId: deps.uuid(),
    turnCounter: 0,
    consecutiveFailures: 0,
  }

  const postCompactMessages = buildPostCompactMessages(compactionResult)
  for (const message of postCompactMessages) {
    yield message
  }
  messagesForQuery = postCompactMessages
}
```

### 10.4 max_output_tokens 복구

모델 출력이 토큰 한도에 도달하면 최대 3회까지 자동 복구를 시도한다:

```typescript
const MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3

if (isWithheldMaxOutputTokens(lastMessage)) {
  // 1단계: 8K 기본값 → 64K로 에스컬레이션 (1회)
  if (capEnabled && maxOutputTokensOverride === undefined) {
    state = { ...state, maxOutputTokensOverride: ESCALATED_MAX_TOKENS,
      transition: { reason: 'max_output_tokens_escalate' } }
    continue
  }

  // 2단계: 복구 메시지 주입 (최대 3회)
  if (maxOutputTokensRecoveryCount < MAX_OUTPUT_TOKENS_RECOVERY_LIMIT) {
    const recoveryMessage = createUserMessage({
      content: `Output token limit hit. Resume directly — no apology, no recap...`,
      isMeta: true,
    })
    state = {
      messages: [...messagesForQuery, ...assistantMessages, recoveryMessage],
      maxOutputTokensRecoveryCount: maxOutputTokensRecoveryCount + 1,
      transition: { reason: 'max_output_tokens_recovery', attempt: ... },
      // ...
    }
    continue
  }

  // 소진: 위드헬드된 에러 표면화
  yield lastMessage
}
```

---

## 11. 에러 복구 요약

| 에러 유형 | 복구 전략 | 최대 시도 |
|-----------|-----------|-----------|
| 429 Rate Limit | 지수 백오프 + fast mode 폴백 | maxRetries (10) |
| 529 Overloaded | 3회 후 모델 폴백 | 3 (+ 폴백 모델) |
| 413 Prompt Too Long | contextCollapse drain → reactiveCompact | 각 1회 |
| max_output_tokens | 64K 에스컬레이션 → 복구 메시지 주입 | 1 + 3 |
| 401/403 Auth | 토큰 갱신 후 재시도 | maxRetries 이내 |
| ECONNRESET/EPIPE | keep-alive 비활성화 후 재시도 | maxRetries 이내 |
| 스트리밍 idle | watchdog 타임아웃 → 스트림 종료 | 1회 |

---

## 12. 부가 기능

### 12.1 스트리밍 폴백 시 Tombstone 처리

스트리밍 중 폴백이 발생하면 이전 시도의 불완전한 메시지를 tombstone으로 제거한다:

```typescript
if (streamingFallbackOccured) {
  for (const msg of assistantMessages) {
    yield { type: 'tombstone' as const, message: msg }
  }
  assistantMessages.length = 0
  toolResults.length = 0
  toolUseBlocks.length = 0
  needsFollowUp = false

  if (streamingToolExecutor) {
    streamingToolExecutor.discard()
    streamingToolExecutor = new StreamingToolExecutor(
      toolUseContext.options.tools, canUseTool, toolUseContext,
    )
  }
}
```

### 12.2 Post-Sampling Hooks

모델 응답 완료 후 비동기로 실행된다 (쿼리 루프를 블로킹하지 않음):

```typescript
if (assistantMessages.length > 0) {
  void executePostSamplingHooks(
    [...messagesForQuery, ...assistantMessages],
    systemPrompt, userContext, systemContext,
    toolUseContext, querySource,
  )
}
```

### 12.3 Tool Use Summary

도구 배치 완료 후 Haiku 모델로 요약을 비동기 생성한다. 다음 반복에서 API 응답과 병렬로 resolve되어 레이턴시를 숨긴다:

```typescript
nextPendingToolUseSummary = generateToolUseSummary({
  tools: toolInfoForSummary,
  signal: toolUseContext.abortController.signal,
  isNonInteractiveSession: toolUseContext.options.isNonInteractiveSession,
  lastAssistantText,
}).then(summary => summary ? createToolUseSummaryMessage(summary, toolUseIds) : null)
  .catch(() => null)
```

### 12.4 트랜스크립트 영속성

세션 재개(`--resume`)를 지원하기 위해 모든 메시지를 디스크에 기록한다:

- 사용자 메시지: API 호출 **전**에 즉시 기록 (프로세스 종료 시에도 재개 가능)
- 어시스턴트 메시지: fire-and-forget (스트리밍 블로킹 방지)
- 압축 경계: await 후 기록 (보존 세그먼트 무결성 보장)

```typescript
if (persistSession && messagesFromUserInput.length > 0) {
  const transcriptPromise = recordTranscript(messages)
  if (isBareMode()) {
    void transcriptPromise  // 스크립트 모드: 비블로킹
  } else {
    await transcriptPromise  // 대화형 모드: 블로킹
  }
}
```

---

## 13. 핵심 파일 경로

| 파일 | 역할 |
|------|------|
| `src/QueryEngine.ts` | QueryEngine 클래스, SDK 메시지 변환, 세션 상태 |
| `src/query.ts` | queryLoop, 도구 호출 루프, 에러 복구, 컨텍스트 관리 |
| `src/services/api/claude.ts` | API 통신, 스트리밍 파싱, 요청 파라미터 구성 |
| `src/services/api/withRetry.ts` | 재시도 로직, 지수 백오프, 모델 폴백 |
| `src/services/tools/StreamingToolExecutor.ts` | 스트리밍 중 도구 병렬/순차 실행 |
| `src/services/tools/toolOrchestration.ts` | 비스트리밍 도구 실행 오케스트레이션 |
| `src/services/compact/autoCompact.ts` | 자동 압축, 토큰 경고 상태 계산 |
| `src/utils/thinking.ts` | ThinkingConfig 타입 정의 |
| `src/utils/modelCost.ts` | 모델별 토큰 비용 계산 |
| `src/cost-tracker.ts` | 세션 비용 추적 |
| `src/utils/model/model.ts` | 모델 선택 로직 |
