# Claude Code 아키텍처 종합 문서

> 이 문서는 Claude Code CLI 애플리케이션의 전체 아키텍처, 모듈 구조, 데이터 흐름, 핵심 추상화를 정의하는 참조 문서이다.

---

## 전체 아키텍처 개요

Claude Code는 **Bun 런타임** 위에서 동작하는 대화형 AI 코딩 어시스턴트로, React/Ink 기반 터미널 UI, 스트리밍 API 클라이언트, 플러그형 도구 시스템, MCP(Model Context Protocol) 통합을 핵심으로 한다.

시스템은 크게 7개의 주요 영역으로 구성된다:

1. **CLI 진입점 & 명령 파싱** -- Commander.js 기반 CLI 파서, 옵션 처리, 세션 초기화
2. **코어 런타임** -- QueryEngine, query.ts (API 호출 루프), 도구 실행 오케스트레이션
3. **도구 시스템** -- 40개 이상의 내장 도구, MCP 도구, 권한 시스템
4. **UI 계층** -- React/Ink 기반 터미널 렌더링, 컴포넌트, 화면
5. **서비스 계층** -- API 클라이언트, MCP, LSP, OAuth, 분석, 컴팩션
6. **에이전트 시스템** -- AgentTool, 코디네이터, 태스크 관리, 멀티에이전트 스웜
7. **인프라** -- 브릿지(IDE 연동), 상태 관리, 메모리, 설정, 플러그인

```mermaid
graph TB
    subgraph "CLI 진입점"
        MAIN["main.tsx<br/>Commander.js 파서"]
        INIT["entrypoints/init.ts<br/>초기화 & 텔레메트리"]
        CLI_ENTRY["entrypoints/cli.tsx<br/>CLI 진입점"]
    end

    subgraph "UI 계층"
        REPL_SCREEN["screens/REPL.tsx"]
        APP["components/App.tsx"]
        INK["ink.ts → ink/root.js<br/>React/Ink 렌더러"]
        COMPONENTS["components/<br/>200+ UI 컴포넌트"]
        HOOKS_UI["hooks/<br/>80+ React 훅"]
    end

    subgraph "코어 런타임"
        QE["QueryEngine.ts<br/>세션 & 턴 관리"]
        QUERY["query.ts<br/>API 호출 루프"]
        TOOL_EXEC["services/tools/<br/>StreamingToolExecutor<br/>toolOrchestration"]
    end

    subgraph "도구 시스템"
        TOOL_DEF["Tool.ts<br/>도구 인터페이스"]
        TOOLS_REG["tools.ts<br/>도구 레지스트리"]
        TOOL_IMPL["tools/<br/>40+ 내장 도구"]
        PERM["hooks/toolPermission/<br/>권한 핸들러"]
    end

    subgraph "서비스 계층"
        API["services/api/claude.ts<br/>Anthropic API 클라이언트"]
        MCP_SVC["services/mcp/<br/>MCP 클라이언트 & 관리"]
        LSP_SVC["services/lsp/<br/>LSP 서버 관리"]
        COMPACT["services/compact/<br/>컨텍스트 컴팩션"]
        ANALYTICS["services/analytics/<br/>GrowthBook & 텔레메트리"]
        OAUTH["services/oauth/<br/>OAuth 인증"]
        EXTRACT["services/extractMemories/<br/>자동 메모리 추출"]
    end

    subgraph "에이전트 시스템"
        AGENT["tools/AgentTool/<br/>서브에이전트 생성"]
        COORD["coordinator/<br/>코디네이터 모드"]
        TASKS["tasks/<br/>태스크 유형 관리"]
        SKILL["tools/SkillTool/<br/>스킬 실행"]
    end

    subgraph "인프라"
        BRIDGE["bridge/<br/>IDE 브릿지"]
        STATE["state/<br/>AppState 스토어"]
        MEMDIR["memdir/<br/>메모리 시스템"]
        CMD["commands.ts + commands/<br/>슬래시 명령"]
        PLUGINS["plugins/ & skills/<br/>플러그인 & 스킬"]
        BOOTSTRAP["bootstrap/state.ts<br/>전역 상태"]
        CONFIG["utils/settings/<br/>설정 관리"]
    end

    %% 진입점 흐름
    MAIN -->|"옵션 파싱"| INIT
    MAIN -->|"launchRepl()"| APP
    CLI_ENTRY -->|"SDK 모드"| QE

    %% UI 흐름
    APP --> REPL_SCREEN
    REPL_SCREEN --> QE
    APP --> INK
    REPL_SCREEN --> COMPONENTS
    REPL_SCREEN --> HOOKS_UI

    %% 코어 루프
    QE -->|"submitMessage()"| QUERY
    QUERY -->|"queryModelWithStreaming()"| API
    QUERY -->|"runTools()"| TOOL_EXEC
    TOOL_EXEC --> TOOL_IMPL
    TOOL_EXEC --> PERM

    %% 도구 시스템
    TOOLS_REG --> TOOL_DEF
    TOOL_IMPL --> TOOL_DEF
    AGENT --> QE
    SKILL --> CMD

    %% 서비스 연결
    QE --> COMPACT
    QE --> EXTRACT
    QE --> MEMDIR
    MCP_SVC --> TOOL_IMPL
    LSP_SVC --> TOOL_IMPL

    %% 인프라
    BRIDGE -->|"WebSocket"| REPL_SCREEN
    STATE --> QE
    STATE --> REPL_SCREEN
    BOOTSTRAP --> STATE
    CONFIG --> STATE
    PLUGINS --> CMD
    PLUGINS --> MCP_SVC

    %% 분석
    ANALYTICS --> MAIN
    ANALYTICS --> QE
    OAUTH --> API
```

---

## 계층 구조 (Layered Architecture)

Claude Code는 명확한 5-계층 아키텍처를 따른다. 각 계층은 아래 계층에만 의존하며, 계층 간 순환 의존성을 적극적으로 회피한다.

```mermaid
graph TB
    subgraph "Layer 1: CLI 계층"
        direction LR
        L1A["main.tsx<br/>Commander.js 옵션 파싱"]
        L1B["entrypoints/<br/>init.ts, cli.tsx, mcp.ts"]
        L1C["commands.ts<br/>명령 레지스트리"]
        L1D["commands/<br/>60+ 슬래시 명령"]
    end

    subgraph "Layer 2: UI 계층"
        direction LR
        L2A["components/<br/>200+ React 컴포넌트"]
        L2B["screens/<br/>REPL, Doctor, Resume"]
        L2C["ink.ts / ink/<br/>Ink 렌더러 래퍼"]
        L2D["hooks/<br/>80+ React 훅"]
    end

    subgraph "Layer 3: 코어 런타임"
        direction LR
        L3A["QueryEngine.ts<br/>세션 수명주기"]
        L3B["query.ts<br/>API 호출 + 도구 루프"]
        L3C["Tool.ts<br/>도구 타입 정의"]
        L3D["tools.ts<br/>도구 어셈블리"]
        L3E["tools/<br/>40+ 도구 구현"]
    end

    subgraph "Layer 4: 서비스 계층"
        direction LR
        L4A["services/api/<br/>Anthropic API"]
        L4B["services/mcp/<br/>MCP 프로토콜"]
        L4C["services/lsp/<br/>LSP 프로토콜"]
        L4D["services/compact/<br/>컨텍스트 압축"]
        L4E["services/analytics/<br/>분석 & 피처플래그"]
        L4F["services/oauth/<br/>인증"]
        L4G["services/tools/<br/>도구 오케스트레이션"]
    end

    subgraph "Layer 5: 인프라 계층"
        direction LR
        L5A["bridge/<br/>IDE 브릿지"]
        L5B["state/<br/>AppState 스토어"]
        L5C["bootstrap/state.ts<br/>전역 싱글턴"]
        L5D["utils/<br/>200+ 유틸리티"]
        L5E["memdir/<br/>메모리 관리"]
        L5F["types/<br/>공유 타입"]
    end

    L1A --> L2A
    L1A --> L2B
    L2A --> L3A
    L2B --> L3A
    L2D --> L3A
    L3A --> L4A
    L3B --> L4A
    L3B --> L4D
    L3B --> L4G
    L3E --> L4B
    L3E --> L4C
    L4A --> L5C
    L4B --> L5D
    L4E --> L5C
    L5B --> L5C

    style L1A fill:#4a9eff,color:#fff
    style L1B fill:#4a9eff,color:#fff
    style L1C fill:#4a9eff,color:#fff
    style L1D fill:#4a9eff,color:#fff
    style L2A fill:#50c878,color:#fff
    style L2B fill:#50c878,color:#fff
    style L2C fill:#50c878,color:#fff
    style L2D fill:#50c878,color:#fff
    style L3A fill:#ff6b6b,color:#fff
    style L3B fill:#ff6b6b,color:#fff
    style L3C fill:#ff6b6b,color:#fff
    style L3D fill:#ff6b6b,color:#fff
    style L3E fill:#ff6b6b,color:#fff
    style L4A fill:#ffa726,color:#fff
    style L4B fill:#ffa726,color:#fff
    style L4C fill:#ffa726,color:#fff
    style L4D fill:#ffa726,color:#fff
    style L4E fill:#ffa726,color:#fff
    style L4F fill:#ffa726,color:#fff
    style L4G fill:#ffa726,color:#fff
    style L5A fill:#ab47bc,color:#fff
    style L5B fill:#ab47bc,color:#fff
    style L5C fill:#ab47bc,color:#fff
    style L5D fill:#ab47bc,color:#fff
    style L5E fill:#ab47bc,color:#fff
    style L5F fill:#ab47bc,color:#fff
```

### 계층 간 규칙

| 규칙 | 설명 |
|------|------|
| **하향 의존성** | 상위 계층은 하위 계층만 임포트 가능 |
| **순환 회피** | `lazy require`, `feature()` 게이트, 타입-온리 임포트로 순환 차단 |
| **bootstrap 격리** | `bootstrap/state.ts`는 최소 의존성만 허용 (커스텀 린트 룰 `bootstrap-isolation`) |
| **DCE (Dead Code Elimination)** | `feature('FLAG')` + `require()`로 빌드 시 불필요 코드 제거 |

---

## 모듈 의존관계 그래프

### 핵심 모듈 간 의존관계

```mermaid
graph LR
    subgraph "진입점"
        main["main.tsx"]
        replLauncher["replLauncher.tsx"]
    end

    subgraph "코어"
        QE["QueryEngine.ts"]
        query["query.ts"]
        Tool["Tool.ts"]
        tools["tools.ts"]
        commands["commands.ts"]
    end

    subgraph "도구"
        AgentTool["AgentTool"]
        BashTool["BashTool"]
        FileEditTool["FileEditTool"]
        SkillTool["SkillTool"]
        MCPTool["MCPTool"]
        ToolSearchTool["ToolSearchTool"]
    end

    subgraph "서비스"
        api_claude["api/claude.ts"]
        mcp_client["mcp/client.ts"]
        lsp_manager["lsp/manager.ts"]
        compact_auto["compact/autoCompact.ts"]
        analytics_gb["analytics/growthbook.ts"]
        tools_orch["tools/toolOrchestration.ts"]
        tools_exec["tools/StreamingToolExecutor.ts"]
        extractMem["extractMemories/"]
    end

    subgraph "상태"
        AppState["state/AppState.tsx"]
        store["state/store.ts"]
        AppStateStore["state/AppStateStore.ts"]
        bootstrap["bootstrap/state.ts"]
    end

    subgraph "인프라"
        bridge_main["bridge/bridgeMain.ts"]
        bridge_repl["bridge/replBridge.ts"]
        memdir["memdir/memdir.ts"]
        context["context.ts"]
    end

    %% main.tsx 의존성
    main --> commands
    main --> tools
    main --> replLauncher
    main --> analytics_gb
    main --> mcp_client
    main --> context

    %% replLauncher 의존성
    replLauncher --> AppState

    %% QueryEngine 의존성
    QE --> query
    QE --> Tool
    QE --> api_claude
    QE --> compact_auto
    QE --> memdir
    QE --> extractMem
    QE --> bootstrap

    %% query.ts 의존성
    query --> api_claude
    query --> tools_orch
    query --> tools_exec
    query --> compact_auto

    %% 도구 의존성
    tools --> AgentTool
    tools --> BashTool
    tools --> FileEditTool
    tools --> SkillTool
    tools --> MCPTool
    tools --> ToolSearchTool
    AgentTool --> QE
    SkillTool --> commands

    %% 서비스 의존성
    api_claude --> bootstrap
    mcp_client --> Tool
    tools_orch --> Tool
    tools_exec --> Tool

    %% 상태 의존성
    AppState --> store
    AppState --> AppStateStore
    AppStateStore --> bootstrap
```

### 순환 의존성 회피 전략

이 코드베이스는 순환 의존성이 발생하기 쉬운 구조 때문에 세 가지 핵심 패턴을 사용한다:

**1. Lazy require 패턴**

모듈 로드 시점이 아닌 함수 호출 시점에 `require()`를 사용하여 순환을 끊는다:

```typescript
// tools.ts -- TeamCreateTool이 tools.ts에 다시 의존하므로 lazy require 사용
const getTeamCreateTool = () =>
  require('./tools/TeamCreateTool/TeamCreateTool.js')
    .TeamCreateTool as typeof import('./tools/TeamCreateTool/TeamCreateTool.js').TeamCreateTool

// main.tsx -- teammate.ts -> AppState.tsx -> ... -> main.tsx 순환 방지
const getTeammateUtils = () =>
  require('./utils/teammate.js') as typeof import('./utils/teammate.js')
```

**2. feature() 게이트를 통한 조건부 임포트 (DCE)**

`bun:bundle`의 `feature()` 함수로 빌드 타임에 코드 경로를 제거한다. 이는 순환 방지와 번들 크기 최적화를 동시에 달성한다:

```typescript
// query.ts -- HISTORY_SNIP 기능이 비활성화되면 해당 모듈이 아예 번들에 포함되지 않음
const snipModule = feature('HISTORY_SNIP')
  ? (require('./services/compact/snipCompact.js') as typeof import('./services/compact/snipCompact.js'))
  : null

// tools.ts -- 코디네이터 모드 전용 모듈
const coordinatorModeModule = feature('COORDINATOR_MODE')
  ? (require('./coordinator/coordinatorMode.js') as typeof import('./coordinator/coordinatorMode.js'))
  : null
```

**3. 타입 분리를 통한 순환 차단**

`Tool.ts`는 권한/도구 진행 타입을 `types/permissions.ts`, `types/tools.ts`에서 임포트하여 순환을 피한다:

```typescript
// Tool.ts -- 순환을 끊기 위해 중앙화된 타입 위치에서 임포트
import type { PermissionMode, PermissionResult } from './types/permissions.js'
import type { AgentToolProgress, BashProgress, ToolProgressData } from './types/tools.js'
```

---

## 데이터 흐름

### 1. 사용자 입력에서 응답까지 (메인 대화 루프)

```mermaid
sequenceDiagram
    participant User as 사용자 (터미널)
    participant REPL as REPL 화면
    participant QE as QueryEngine
    participant Query as query.ts
    participant API as api/claude.ts
    participant Anthropic as Anthropic API
    participant ToolOrch as toolOrchestration
    participant Tool as 도구 구현
    participant Perm as 권한 시스템

    User->>REPL: 텍스트 입력 + Enter
    REPL->>QE: submitMessage(userMessage)

    Note over QE: processUserInput():<br/>슬래시 명령 확인,<br/>파일 첨부 처리,<br/>메모리 프롬프트 로드

    QE->>Query: query(messages, tools, context)

    loop API 호출 루프
        Query->>API: queryModelWithStreaming(params)
        API->>Anthropic: POST /v1/messages (streaming)
        Anthropic-->>API: SSE 스트림 (text_delta, tool_use)
        API-->>Query: AsyncGenerator&lt;StreamEvent&gt;

        Note over Query: 스트리밍 응답 처리:<br/>텍스트 블록 → UI 렌더링<br/>tool_use 블록 → 도구 실행

        alt 도구 호출이 있는 경우
            Query->>ToolOrch: runTools(toolUseBlocks)

            loop 각 도구에 대해
                ToolOrch->>Perm: hasPermissionsToUseTool()
                Perm-->>ToolOrch: allow / deny / ask

                alt 권한 허용
                    ToolOrch->>Tool: tool.call(input, context)
                    Tool-->>ToolOrch: ToolResult
                else 사용자 승인 필요
                    ToolOrch->>REPL: 권한 다이얼로그
                    REPL->>User: "허용하시겠습니까?"
                    User->>REPL: 승인/거부
                    REPL->>ToolOrch: 결과
                end
            end

            ToolOrch-->>Query: tool_result 메시지들
            Note over Query: 다음 API 호출로 계속
        else 최종 응답 (도구 호출 없음)
            Query-->>QE: 완료 (usage, messages)
        end
    end

    Note over QE: 후처리:<br/>extractMemories(),<br/>stopHooks,<br/>세션 저장

    QE-->>REPL: 응답 완료
    REPL-->>User: 렌더링된 응답
```

### 2. IDE 브릿지 연동 흐름

```mermaid
sequenceDiagram
    participant IDE as IDE (VS Code / JetBrains)
    participant Bridge as bridge/replBridge.ts
    participant CCR as Claude.ai (CCR)
    participant REPL as REPL 화면
    participant QE as QueryEngine

    Note over Bridge: 세션 시작 시<br/>브릿지 환경 등록

    IDE->>CCR: WebSocket 연결
    CCR->>Bridge: 인그레스 메시지 (사용자 프롬프트)
    Bridge->>Bridge: handleIngressMessage()<br/>메시지 검증

    Bridge->>REPL: 메시지 주입
    REPL->>QE: submitMessage()

    loop 스트리밍 응답
        QE-->>REPL: StreamEvent
        REPL-->>Bridge: 이벤트 포워딩
        Bridge-->>CCR: 응답 스트림
        CCR-->>IDE: 실시간 UI 업데이트
    end

    Note over Bridge: replBridgeTransport:<br/>V1 (polling) / V2 (WebSocket)<br/>HybridTransport 지원
```

### 3. 스킬/플러그인 실행 흐름

```mermaid
sequenceDiagram
    participant User as 사용자
    participant Model as Claude 모델
    participant SkillTool as SkillTool
    participant SkillDir as skills/loadSkillsDir.ts
    participant Frontmatter as frontmatterParser
    participant QE as QueryEngine (fork)

    User->>Model: "프로젝트 분석해줘"
    Model->>SkillTool: Skill(name="analyze")

    SkillTool->>SkillDir: 스킬 검색
    Note over SkillDir: 검색 경로:<br/>1. .claude/skills/ (프로젝트)<br/>2. ~/.claude/skills/ (사용자)<br/>3. 번들 스킬<br/>4. 플러그인 스킬

    SkillDir-->>SkillTool: PromptCommand

    SkillTool->>Frontmatter: 프론트매터 파싱
    Note over Frontmatter: ---<br/>description: ...<br/>allowed_tools: [Bash, Read]<br/>context: fork<br/>agent: general-purpose<br/>---

    alt context: 'inline'
        SkillTool-->>Model: 프롬프트 내용을 현재 대화에 주입
    else context: 'fork'
        SkillTool->>QE: runForkedAgent()
        QE-->>SkillTool: 에이전트 결과
        SkillTool-->>Model: 결과 반환
    end
```

---

## 핵심 추상화

### 1. Tool 인터페이스 (범용 확장 포인트)

`Tool.ts`에 정의된 `Tool` 타입은 시스템의 가장 중요한 추상화이다. 모든 기능 확장(Bash 실행, 파일 편집, MCP, LSP, 에이전트 생성)은 이 인터페이스를 통해 통합된다.

```typescript
export type Tool<
  Input extends AnyObject = AnyObject,
  Output = unknown,
  P extends ToolProgressData = ToolProgressData,
> = {
  readonly name: string
  readonly inputSchema: Input

  // -- 핵심 실행 메서드
  call(
    args: z.infer<Input>,
    context: ToolUseContext,
    canUseTool: CanUseToolFn,
    parentMessage: AssistantMessage,
    onProgress?: ToolCallProgress<P>,
  ): Promise<ToolResult<Output>>

  // -- 권한 & 검증
  checkPermissions(input, context): Promise<PermissionResult>
  validateInput?(input, context): Promise<ValidationResult>

  // -- 동시성 제어
  isConcurrencySafe(input): boolean  // true면 다른 안전한 도구와 병렬 실행
  isReadOnly(input): boolean
  isDestructive?(input): boolean

  // -- UI 렌더링 (6개의 렌더 메서드)
  renderToolUseMessage(input, options): React.ReactNode
  renderToolResultMessage?(content, progress, options): React.ReactNode
  renderToolUseProgressMessage?(progress, options): React.ReactNode
  renderToolUseRejectedMessage?(input, options): React.ReactNode
  renderToolUseErrorMessage?(result, options): React.ReactNode
  renderGroupedToolUse?(toolUses, options): React.ReactNode | null

  // -- 모델 인터페이스
  description(input, options): Promise<string>
  prompt(options): Promise<string>
  mapToolResultToToolResultBlockParam(content, toolUseID): ToolResultBlockParam

  // -- 메타데이터
  isEnabled(): boolean
  readonly shouldDefer?: boolean     // ToolSearch를 통한 지연 로딩
  readonly alwaysLoad?: boolean      // 항상 프롬프트에 포함
  maxResultSizeChars: number         // 결과 크기 제한 (초과 시 디스크 저장)
}
```

`buildTool()` 함수가 안전한 기본값을 제공하므로, 새 도구 정의 시 모든 메서드를 구현할 필요가 없다:

```typescript
export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
  return {
    ...TOOL_DEFAULTS,           // isEnabled: true, isConcurrencySafe: false, ...
    userFacingName: () => def.name,
    ...def,                     // 사용자 정의가 기본값을 오버라이드
  } as BuiltTool<D>
}
```

### 2. Command 인터페이스 (사용자 대면 액션)

슬래시 명령 시스템은 4가지 커맨드 타입으로 구성된다:

```typescript
// types/command.ts에서 정의

// 1. PromptCommand -- 모델에 프롬프트를 주입하는 명령 (/commit, /review, 스킬)
type PromptCommand = {
  type: 'prompt'
  progressMessage: string
  source: SettingSource | 'builtin' | 'mcp' | 'plugin' | 'bundled'
  context?: 'inline' | 'fork'   // fork면 서브에이전트로 실행
  hooks?: HooksSettings          // 스킬 전용 훅
  getPromptForCommand(args, context): Promise<ContentBlockParam[]>
}

// 2. LocalCommand -- 로컬에서 실행되는 명령 (/clear, /compact)
type LocalCommand = {
  type: 'local'
  supportsNonInteractive: boolean
  load: () => Promise<LocalCommandModule>  // 지연 로딩
}

// 3. LocalJSXCommand -- JSX UI를 렌더링하는 명령 (/config, /mcp, /theme)
type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<LocalJSXCommandModule>
}

// 4. CommandBase -- 모든 명령의 공통 필드
type CommandBase = {
  name: string
  description: string
  isEnabled?: () => boolean
  aliases?: string[]
  availability?: 'all' | '1p' | '3p' | 'claudeai'
}
```

명령 소스는 다양하다:
- **내장 (builtin)** -- `commands/` 디렉토리의 60개 이상 명령
- **스킬** -- `.claude/skills/` 마크다운 파일에서 로드
- **플러그인** -- 설치된 플러그인이 제공하는 명령
- **MCP** -- MCP 서버의 프롬프트에서 생성된 명령
- **번들** -- `skills/bundled/` 내장 스킬

### 3. Message 타입 (대화 상태)

대화 기록은 `Message` 유니온 타입으로 관리된다. 각 메시지는 `uuid`로 고유 식별되며, 타입 구분자로 분류된다:

```
Message = UserMessage           -- 사용자 입력 또는 tool_result
        | AssistantMessage      -- 모델 응답 (텍스트, tool_use)
        | SystemMessage         -- 시스템 알림 (컴팩션 경계, 오류)
        | AttachmentMessage     -- CLAUDE.md, 메모리 등 컨텍스트 첨부
        | ProgressMessage       -- 도구 실행 중 진행률
        | ToolUseSummaryMessage -- 도구 사용 요약
        | TombstoneMessage      -- 삭제된 메시지의 자리 표시자
```

`normalizeMessagesForAPI()`가 UI 전용 메시지를 필터링하고 API 호환 형태로 변환한다.

### 4. AppState (반응형 상태 관리)

`state/store.ts`에 구현된 미니멀 상태 관리 시스템이다. React의 `useSyncExternalStore`와 호환되는 구독 기반 스토어:

```typescript
// state/store.ts -- 34줄짜리 미니멀 스토어
export type Store<T> = {
  getState: () => T
  setState: (updater: (prev: T) => T) => void
  subscribe: (listener: Listener) => () => void
}

export function createStore<T>(
  initialState: T,
  onChange?: OnChange<T>,
): Store<T> {
  let state = initialState
  const listeners = new Set<Listener>()
  return {
    getState: () => state,
    setState: (updater) => {
      const prev = state
      const next = updater(prev)
      if (Object.is(next, prev)) return  // 참조 동일성 체크
      state = next
      onChange?.({ newState: next, oldState: prev })
      for (const listener of listeners) listener()
    },
    subscribe: (listener) => {
      listeners.add(listener)
      return () => listeners.delete(listener)
    },
  }
}
```

`AppState`는 `DeepImmutable<>` 래퍼로 불변성을 타입 레벨에서 보장한다. 주요 슬라이스:

| 슬라이스 | 설명 |
|----------|------|
| `settings` | 사용자 설정 (SettingsJson) |
| `toolPermissionContext` | 현재 권한 모드 및 규칙 |
| `mcp` | MCP 클라이언트, 도구, 명령, 리소스 |
| `plugins` | 활성/비활성 플러그인, 명령 |
| `tasks` | 진행 중인 에이전트 태스크 (TaskState) |
| `agentDefinitions` | 로드된 에이전트 정의 |
| `fileHistory` | 파일 변경 이력 (되돌리기용) |
| `todos` | 에이전트별 할 일 목록 |
| `sessionHooks` | 세션 후크 상태 |

### 5. ToolUseContext (실행 컨텍스트 스레딩)

모든 도구 호출에 전달되는 컨텍스트 객체로, 실행에 필요한 모든 의존성을 담는다:

```typescript
export type ToolUseContext = {
  // 설정 & 런타임 옵션
  options: {
    commands: Command[]
    tools: Tools
    mainLoopModel: string
    mcpClients: MCPServerConnection[]
    mcpResources: Record<string, ServerResource[]>
    agentDefinitions: AgentDefinitionsResult
    isNonInteractiveSession: boolean
    thinkingConfig: ThinkingConfig
    maxBudgetUsd?: number
  }

  // 상태 접근
  getAppState(): AppState
  setAppState(f: (prev: AppState) => AppState): void

  // 생명주기 제어
  abortController: AbortController
  messages: Message[]

  // UI 연동
  setToolJSX?: SetToolJSXFn
  addNotification?: (notif: Notification) => void
  setStreamMode?: (mode: SpinnerMode) => void

  // 파일 상태 캐시 (읽기 도구의 변경 감지)
  readFileState: FileStateCache

  // 에이전트 스레딩
  agentId?: AgentId
  agentType?: string
  queryTracking?: QueryChainTracking

  // 결과 관리
  contentReplacementState?: ContentReplacementState
  setInProgressToolUseIDs: (f: (prev: Set<string>) => Set<string>) => void
  setResponseLength: (f: (prev: number) => number) => void

  // 메모리 & 히스토리
  updateFileHistoryState: (updater) => void
  updateAttributionState: (updater) => void
}
```

서브에이전트는 `createSubagentContext()`로 부모 컨텍스트에서 파생된 자체 `ToolUseContext`를 받는다. `setAppState`가 no-op이 되어 부모 상태와 격리된다.

---

## 확장 지점

### MCP 서버 (도구, 리소스, 프롬프트)

MCP(Model Context Protocol) 서버는 외부 도구, 리소스, 프롬프트를 제공하는 표준화된 인터페이스이다.

```mermaid
graph LR
    subgraph "Claude Code"
        MCPClient["services/mcp/client.ts<br/>getMcpToolsCommandsAndResources()"]
        MCPConn["MCPConnectionManager.tsx"]
        MCPTool["tools/MCPTool/"]
        ListRes["tools/ListMcpResourcesTool/"]
        ReadRes["tools/ReadMcpResourceTool/"]
    end

    subgraph "MCP 서버들"
        FS["파일시스템 서버"]
        DB["데이터베이스 서버"]
        GH["GitHub 서버"]
        Custom["커스텀 서버"]
    end

    MCPConn -->|"stdio/SSE/StreamableHTTP"| FS
    MCPConn -->|"stdio/SSE/StreamableHTTP"| DB
    MCPConn -->|"stdio/SSE/StreamableHTTP"| GH
    MCPConn -->|"stdio/SSE/StreamableHTTP"| Custom

    MCPClient --> MCPTool
    MCPClient --> ListRes
    MCPClient --> ReadRes
```

설정 방법 (`settings.json`):

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path"]
    },
    "remote-server": {
      "url": "https://mcp.example.com/sse"
    }
  }
}
```

MCP 도구는 자동으로 `mcp__서버명__도구명` 형태로 등록된다. `_meta['anthropic/alwaysLoad']`로 지연 로딩을 비활성화할 수 있다.

### 플러그인 시스템

플러그인은 스킬, 훅, MCP 서버, LSP 서버를 번들할 수 있는 패키지이다.

```
~/.claude/plugins/
  my-plugin/
    manifest.json        # 플러그인 메타데이터
    skills/              # 추가 슬래시 명령 (마크다운)
    mcp-servers/         # MCP 서버 설정
    hooks/               # 커스텀 훅
```

관련 코드:
- `plugins/builtinPlugins.ts` -- 내장 플러그인 초기화
- `services/plugins/` -- 설치/관리
- `utils/plugins/loadPluginCommands.ts` -- 플러그인 명령 로드

### 커스텀 에이전트 (.claude/agents/)

프로젝트별 에이전트를 마크다운 파일로 정의할 수 있다:

```
.claude/agents/
  reviewer.md            # 코드 리뷰 전문 에이전트
  security-auditor.md    # 보안 감사 에이전트
```

`tools/AgentTool/loadAgentsDir.ts`가 에이전트 정의를 로드한다. 에이전트는 자체 도구 풀, 시스템 프롬프트, 권한 모드를 가질 수 있다.

### 스킬 (.claude/skills/)

스킬은 재사용 가능한 프롬프트 명령이다. 프론트매터로 메타데이터를 정의한다:

```markdown
---
description: 코드 리뷰 수행
allowed_tools:
  - Bash
  - Read
  - Grep
context: fork
agent: general-purpose
---

다음 파일들의 코드 리뷰를 수행하세요:
$ARGUMENTS
```

스킬 검색 경로:
1. `.claude/skills/` (프로젝트 루트)
2. `~/.claude/skills/` (사용자 전역)
3. `skills/bundled/` (내장 번들)
4. 플러그인 제공 스킬

### 훅 (settings.json hooks)

라이프사이클 훅으로 도구 실행 전후에 커스텀 로직을 실행할 수 있다:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Bash 실행 전 검사'"
          }
        ]
      }
    ],
    "PostToolUse": [...],
    "Notification": [...],
    "Stop": [...]
  }
}
```

훅 실행 경로:
- `utils/hooks/postSamplingHooks.ts` -- 샘플링 후 훅 실행
- `utils/hooks/sessionHooks.ts` -- 세션 훅 상태 관리
- `utils/hooks.ts` -- Stop 훅 실행

---

## 크로스커팅 관심사

### 피처 플래그 (bun:bundle)

`bun:bundle`의 `feature()` 함수는 빌드 타임 상수를 제공한다. 비활성 피처의 코드 경로는 번들에서 완전히 제거된다 (Dead Code Elimination):

```typescript
import { feature } from 'bun:bundle'

// 빌드 시 COORDINATOR_MODE가 false면 이 블록 전체가 제거됨
const coordinatorModeModule = feature('COORDINATOR_MODE')
  ? require('./coordinator/coordinatorMode.js')
  : null

// 런타임 코드에서 null 체크로 안전하게 사용
if (coordinatorModeModule?.isCoordinatorMode()) { ... }
```

주요 피처 플래그:

| 플래그 | 설명 |
|--------|------|
| `COORDINATOR_MODE` | 멀티에이전트 코디네이터 |
| `KAIROS` | 어시스턴트 모드 |
| `BRIDGE_MODE` | IDE 브릿지 |
| `VOICE_MODE` | 음성 입력 |
| `HISTORY_SNIP` | 히스토리 스닙 컴팩션 |
| `PROACTIVE` | 프로액티브 제안 |
| `REACTIVE_COMPACT` | 반응형 컴팩션 |
| `EXPERIMENTAL_SKILL_SEARCH` | 스킬 검색 |
| `BG_SESSIONS` | 백그라운드 세션 |
| `AGENT_TRIGGERS` | 에이전트 트리거/크론 |
| `WORKFLOW_SCRIPTS` | 워크플로 스크립트 |
| `TERMINAL_PANEL` | 터미널 패널 (Tungsten) |
| `WEB_BROWSER_TOOL` | 웹 브라우저 도구 |

런타임 피처 플래그는 GrowthBook(`services/analytics/growthbook.ts`)을 통해 관리된다:

```typescript
import { checkGate_CACHED_OR_BLOCKING } from './services/analytics/growthbook.js'
import { getFeatureValue_CACHED_MAY_BE_STALE } from './services/analytics/growthbook.js'
```

### 텔레메트리 (OpenTelemetry)

텔레메트리는 지연 로딩으로 초기화된다 (~400KB의 OTel + protobuf 모듈 지연 로드):

```mermaid
graph LR
    subgraph "수집"
        Events["logEvent()"]
        Metrics["bootstrap/state.ts<br/>Meter / Counter"]
        Traces["betaSessionTracing"]
    end

    subgraph "내보내기"
        OTel["OpenTelemetry SDK"]
        DD["Datadog exporter"]
        FP["1P Event Logger"]
    end

    subgraph "분석"
        GB["GrowthBook<br/>피처 플래그 & A/B 테스트"]
        Sink["analytics/sink.ts<br/>이벤트 싱크"]
    end

    Events --> Sink
    Sink --> FP
    Metrics --> OTel
    OTel --> DD
    Traces --> OTel
    GB --> Events
```

주요 계측 포인트:
- `services/analytics/index.ts` -- `logEvent()` 중앙 이벤트 로깅
- `bootstrap/state.ts` -- `setMeter()`, `getSessionCounter()` OTel 메트릭
- `services/analytics/datadog.ts` -- Datadog 연동
- `services/analytics/firstPartyEventLogger.ts` -- 자사 이벤트 로깅

### 에러 처리 패턴

시스템 전반에 걸쳐 일관된 에러 처리 전략을 사용한다:

**1. API 에러 분류 및 재시도**

```
services/api/errors.ts        -- categorizeRetryableAPIError()
services/api/withRetry.ts     -- FallbackTriggeredError, 재시도 로직
query.ts                      -- max_output_tokens 복구 루프 (최대 3회)
                              -- prompt_too_long 자동 컴팩션
```

**2. 도구 실행 에러 격리**

- `StreamingToolExecutor`: 개별 도구 에러가 다른 도구 실행을 중단시킴 (siblingAbortController)
- `toolOrchestration.ts`: 동시 실행 도구의 에러를 결과에 포함하여 모델에 전달
- `query.ts`: API 에러 시 `createAssistantAPIErrorMessage()`로 대화 기록에 기록

**3. 전역 에러 경계**

- `components/SentryErrorBoundary.ts` -- React 에러 경계
- `utils/gracefulShutdown.ts` -- 프로세스 종료 시 정리 작업
- `utils/cleanupRegistry.ts` -- 정리 콜백 등록

### 보안 경계

```mermaid
graph TB
    subgraph "권한 계층"
        UserInput["사용자 입력"]
        HookPre["PreToolUse 훅"]
        Classifier["Auto-mode 분류기"]
        PermCheck["hasPermissionsToUseTool()"]
        ToolPerm["tool.checkPermissions()"]
        Dialog["사용자 승인 다이얼로그"]
    end

    subgraph "권한 모드"
        Default["default: 매번 묻기"]
        Plan["plan: 읽기만 자동 허용"]
        AutoMode["auto: 분류기 기반 자동 허용"]
        Bypass["bypassPermissions: 전체 자동 허용"]
    end

    subgraph "규칙 소스"
        Settings["settings.json<br/>(alwaysAllow / alwaysDeny)"]
        User["사용자 세션 결정"]
        Policy["원격 관리 정책"]
    end

    UserInput --> HookPre
    HookPre --> PermCheck
    PermCheck --> Classifier
    PermCheck --> ToolPerm
    ToolPerm --> Dialog

    Settings --> PermCheck
    User --> PermCheck
    Policy --> PermCheck

    Default --> PermCheck
    Plan --> PermCheck
    AutoMode --> Classifier
    Bypass --> PermCheck
```

권한 결정 흐름 (`hooks/useCanUseTool.tsx`):
1. `hasPermissionsToUseTool()` -- 정적 규칙 확인 (allow/deny 목록)
2. 자동 모드: `peekSpeculativeClassifierCheck()` -- 분류기 사전 결과 확인
3. 대화형: `handleInteractivePermission()` -- 사용자에게 승인 요청
4. 코디네이터: `handleCoordinatorPermission()` -- 코디네이터 위임
5. 스웜 워커: `handleSwarmWorkerPermission()` -- 자동 처리

파일 시스템 보안:
- `utils/permissions/filesystem.ts` -- 작업 디렉토리 범위 제한
- `readFileState` (FileStateCache) -- 도구 간 파일 변경 감지
- `maxResultSizeChars` -- 도구 결과 크기 제한 (초과 시 디스크 저장)

---

## 부록: 주요 파일 참조

| 파일/디렉토리 | 역할 |
|---------------|------|
| `main.tsx` | CLI 진입점, Commander.js 옵션 파싱, 세션 초기화 |
| `QueryEngine.ts` | 대화 세션 수명주기, 턴 관리, SDK/headless 경로 |
| `query.ts` | API 호출 루프, 스트리밍 처리, 도구 실행, 컴팩션 |
| `Tool.ts` | Tool 타입 정의, buildTool(), ToolUseContext |
| `tools.ts` | 도구 레지스트리, getAllBaseTools(), assembleToolPool() |
| `commands.ts` | 명령 레지스트리, getCommands() |
| `state/store.ts` | 미니멀 상태 스토어 (34줄) |
| `state/AppStateStore.ts` | AppState 타입 정의 |
| `state/AppState.tsx` | React 컨텍스트 프로바이더 |
| `bootstrap/state.ts` | 전역 싱글턴 상태 (비용, 텔레메트리, 세션ID) |
| `services/api/claude.ts` | Anthropic API 클라이언트 |
| `services/mcp/client.ts` | MCP 도구/명령/리소스 수집 |
| `services/compact/autoCompact.ts` | 자동 컨텍스트 컴팩션 |
| `services/tools/StreamingToolExecutor.ts` | 스트리밍 도구 동시 실행 |
| `services/tools/toolOrchestration.ts` | 도구 실행 오케스트레이션 |
| `services/extractMemories/extractMemories.ts` | 자동 메모리 추출 |
| `bridge/bridgeMain.ts` | 독립 브릿지 모드 메인 |
| `bridge/replBridge.ts` | REPL 내장 브릿지 |
| `hooks/useCanUseTool.tsx` | 도구 권한 결정 훅 |
| `memdir/memdir.ts` | MEMORY.md 프롬프트 빌드 |
| `context.ts` | 시스템/사용자 컨텍스트 구성 |
| `skills/loadSkillsDir.ts` | 스킬 디렉토리 스캔 & 로드 |
| `coordinator/coordinatorMode.ts` | 코디네이터 모드 로직 |
