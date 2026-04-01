# 06. 멀티 에이전트 시스템 (Multi-Agent System)

## 개요

Claude Code는 단일 대화 세션 내에서 **여러 개의 에이전트를 생성하고 조율하는 멀티 에이전트 아키텍처**를 내장하고 있다. 이 시스템은 크게 세 가지 모드로 운영된다:

1. **일반 모드** — 메인 에이전트가 서브에이전트를 동기/비동기로 생성
2. **코디네이터 모드** — 슈퍼바이저 패턴으로 워커 에이전트를 병렬 조율
3. **팀(Swarm) 모드** — 다수의 독립 에이전트가 메일박스 기반으로 통신

**핵심 파일:**
- `src/tools/AgentTool/runAgent.ts` — 에이전트 실행 엔진 (비동기 제너레이터)
- `src/tools/AgentTool/prompt.ts` — AgentTool 프롬프트 생성
- `src/tools/AgentTool/loadAgentsDir.ts` — 에이전트 정의 로딩 및 파싱
- `src/tools/AgentTool/builtInAgents.ts` — 빌트인 에이전트 레지스트리
- `src/tools/AgentTool/forkSubagent.ts` — 포크 서브에이전트 로직
- `src/tools/AgentTool/agentToolUtils.ts` — 에이전트 도구 필터링/해석
- `src/coordinator/coordinatorMode.ts` — 코디네이터 모드 시스템 프롬프트
- `src/tools/SendMessageTool/SendMessageTool.ts` — 에이전트 간 메시지 라우팅
- `src/tools/TeamCreateTool/TeamCreateTool.ts` — 팀 생성
- `src/tools/TeamDeleteTool/TeamDeleteTool.ts` — 팀 삭제
- `src/Task.ts` — 태스크 타입 및 ID 생성
- `src/utils/worktree.ts` — Git 워크트리 격리
- `src/utils/model/agent.ts` — 에이전트 모델 선택 로직
- `src/utils/agentId.ts` — 결정적(deterministic) 에이전트 ID 시스템
- `src/utils/uuid.ts` — 에이전트 ID 생성 (`createAgentId`)

---

## 전체 아키텍처

```mermaid
graph TB
    subgraph "메인 세션"
        User["사용자"]
        Main["메인 에이전트<br/>(QueryEngine)"]
    end

    subgraph "에이전트 도구"
        AT["AgentTool"]
        SM["SendMessageTool"]
        TS["TaskStopTool"]
    end

    subgraph "서브에이전트 (일반 모드)"
        GP["general-purpose"]
        EX["Explore"]
        PL["Plan"]
        VF["verification"]
        CG["claude-code-guide"]
        SL["statusline-setup"]
        CA["커스텀 에이전트<br/>(.claude/agents/)"]
    end

    subgraph "코디네이터 모드"
        COORD["Coordinator"]
        W1["Worker 1"]
        W2["Worker 2"]
        W3["Worker N"]
    end

    subgraph "팀 모드 (Swarm)"
        LEAD["Team Lead"]
        TM1["Teammate 1"]
        TM2["Teammate 2"]
        MB["메일박스<br/>(파일 기반)"]
    end

    User --> Main
    Main --> AT
    Main --> SM
    Main --> TS
    AT --> GP
    AT --> EX
    AT --> PL
    AT --> VF
    AT --> CG
    AT --> SL
    AT --> CA

    COORD --> W1
    COORD --> W2
    COORD --> W3
    W1 -.->|task-notification| COORD
    W2 -.->|task-notification| COORD
    W3 -.->|task-notification| COORD

    LEAD --> TM1
    LEAD --> TM2
    TM1 --> MB
    TM2 --> MB
    MB --> LEAD
```

---

## AgentTool — 에이전트 생성 도구

### 입력 스키마

AgentTool은 서브에이전트를 생성하는 핵심 도구다. 입력 파라미터:

| 파라미터 | 타입 | 설명 |
|---------|------|------|
| `description` | `string` | 에이전트 작업 요약 (3-5 단어) |
| `prompt` | `string` | 에이전트에 전달할 지시사항 (자체 포함적) |
| `subagent_type` | `string?` | 에이전트 타입 (생략 시 general-purpose 또는 fork) |
| `model` | `ModelAlias?` | 사용할 모델 (sonnet, opus, haiku, inherit) |
| `run_in_background` | `boolean?` | 백그라운드 실행 여부 |
| `name` | `string?` | 에이전트 이름 (UI 표시 및 SendMessage 라우팅용) |
| `team_name` | `string?` | 팀 이름 |
| `mode` | `string?` | 실행 모드 |
| `isolation` | `"worktree" \| "remote"?` | 격리 모드 |
| `cwd` | `string?` | 작업 디렉토리 |

### 동기/비동기 결정 로직

에이전트 실행은 두 가지 경로로 분기된다:

- **동기 (Foreground)** — 결과가 필요한 경우. 에이전트가 완료될 때까지 부모가 대기
- **비동기 (Background)** — 독립 작업. `agentId`와 `outputFile`을 즉시 반환

```
비동기 반환 형식:
{
  async_launched: true,
  agentId: "a3f2c1b4d5e6f7a8",
  outputFile: "/path/to/output"
}
```

비동기 에이전트 완료 시 부모에게 `<task-notification>` XML이 user-role 메시지로 전달된다.

### 포크 서브에이전트 (Fork Subagent)

`subagent_type`을 생략하면 **부모의 전체 대화 컨텍스트를 상속하는 포크**가 생성된다. 코디네이터 모드와 상호 배타적이다.

```typescript
// src/tools/AgentTool/forkSubagent.ts

export function isForkSubagentEnabled(): boolean {
  if (feature('FORK_SUBAGENT')) {
    if (isCoordinatorMode()) return false
    if (getIsNonInteractiveSession()) return false
    return true
  }
  return false
}

export const FORK_AGENT = {
  agentType: FORK_SUBAGENT_TYPE,
  whenToUse:
    'Implicit fork — inherits full conversation context. Not selectable via subagent_type; triggered by omitting subagent_type when the fork experiment is active.',
  tools: ['*'],
  maxTurns: 200,
  model: 'inherit',
  permissionMode: 'bubble',
  source: 'built-in',
  baseDir: 'built-in',
  getSystemPrompt: () => '',
} satisfies BuiltInAgentDefinition
```

포크 자식 프로세스는 `<fork_boilerplate>` 태그로 감싸진 엄격한 지시를 받는다:

```
1. 하위 에이전트를 추가 생성하지 말 것 (재귀 포크 방지)
2. 직접 도구를 사용하여 작업 수행
3. 파일 수정 시 커밋 후 해시 보고
4. 500 단어 이내 보고서
5. "Scope:" 로 시작하는 구조화된 출력
```

포크의 프롬프트 캐시 최적화: 모든 포크 자식이 동일한 placeholder tool_result를 사용하여 바이트 단위로 동일한 API 요청 접두사를 생성한다.

---

## 빌트인 에이전트 타입

### 에이전트 레지스트리

```typescript
// src/tools/AgentTool/builtInAgents.ts

export function getBuiltInAgents(): AgentDefinition[] {
  if (isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)) {
    const { getCoordinatorAgents } = require('../../coordinator/workerAgent.js')
    return getCoordinatorAgents()
  }

  const agents: AgentDefinition[] = [
    GENERAL_PURPOSE_AGENT,
    STATUSLINE_SETUP_AGENT,
  ]

  if (areExplorePlanAgentsEnabled()) {
    agents.push(EXPLORE_AGENT, PLAN_AGENT)
  }

  // SDK가 아닌 진입점에서만 Code Guide 에이전트 포함
  if (isNonSdkEntrypoint) {
    agents.push(CLAUDE_CODE_GUIDE_AGENT)
  }

  if (feature('VERIFICATION_AGENT') && /* feature gate */) {
    agents.push(VERIFICATION_AGENT)
  }

  return agents
}
```

### 에이전트 타입 상세

```mermaid
classDiagram
    class BaseAgentDefinition {
        +string agentType
        +string whenToUse
        +string[] tools
        +string[] disallowedTools
        +string model
        +PermissionMode permissionMode
        +number maxTurns
        +boolean omitClaudeMd
        +boolean background
        +string isolation
        +AgentMemoryScope memory
        +HooksSettings hooks
        +AgentMcpServerSpec[] mcpServers
    }

    class BuiltInAgentDefinition {
        +source: "built-in"
        +getSystemPrompt() string
    }

    class CustomAgentDefinition {
        +source: SettingSource
        +getSystemPrompt() string
        +string filename
    }

    class PluginAgentDefinition {
        +source: "plugin"
        +getSystemPrompt() string
        +string plugin
    }

    BaseAgentDefinition <|-- BuiltInAgentDefinition
    BaseAgentDefinition <|-- CustomAgentDefinition
    BaseAgentDefinition <|-- PluginAgentDefinition
```

#### 1. general-purpose (범용)

```typescript
// src/tools/AgentTool/built-in/generalPurposeAgent.ts

export const GENERAL_PURPOSE_AGENT: BuiltInAgentDefinition = {
  agentType: 'general-purpose',
  whenToUse:
    'General-purpose agent for researching complex questions, searching for code, and executing multi-step tasks.',
  tools: ['*'],           // 모든 도구 접근
  source: 'built-in',
  baseDir: 'built-in',
  // model 생략 — getDefaultSubagentModel()이 'inherit' 반환
  getSystemPrompt: getGeneralPurposeSystemPrompt,
}
```

- 모든 도구에 접근 가능
- 모델은 부모로부터 상속 (`inherit`)
- 가장 범용적인 서브에이전트

#### 2. Explore (탐색 전용)

```typescript
// src/tools/AgentTool/built-in/exploreAgent.ts

export const EXPLORE_AGENT: BuiltInAgentDefinition = {
  agentType: 'Explore',
  whenToUse: 'Fast agent specialized for exploring codebases...',
  disallowedTools: [
    AGENT_TOOL_NAME,          // 하위 에이전트 생성 불가
    EXIT_PLAN_MODE_TOOL_NAME,
    FILE_EDIT_TOOL_NAME,      // 파일 수정 불가
    FILE_WRITE_TOOL_NAME,     // 파일 쓰기 불가
    NOTEBOOK_EDIT_TOOL_NAME,
  ],
  source: 'built-in',
  model: process.env.USER_TYPE === 'ant' ? 'inherit' : 'haiku',
  omitClaudeMd: true,  // CLAUDE.md 생략으로 토큰 절약
  getSystemPrompt: () => getExploreSystemPrompt(),
}
```

- **읽기 전용** — 파일 수정/생성 완전 차단
- 외부 사용자에게는 `haiku` 모델 사용 (속도 우선)
- `CLAUDE.md` 컨텍스트 생략 — 주당 5-15 Gtok 절약
- `ONE_SHOT_BUILTIN_AGENT_TYPES`에 포함되어 SendMessage 트레일러 생략

#### 3. Plan (설계/기획)

```typescript
// src/tools/AgentTool/built-in/planAgent.ts

export const PLAN_AGENT: BuiltInAgentDefinition = {
  agentType: 'Plan',
  whenToUse: 'Software architect agent for designing implementation plans...',
  disallowedTools: [
    AGENT_TOOL_NAME, EXIT_PLAN_MODE_TOOL_NAME,
    FILE_EDIT_TOOL_NAME, FILE_WRITE_TOOL_NAME, NOTEBOOK_EDIT_TOOL_NAME,
  ],
  source: 'built-in',
  model: 'inherit',
  omitClaudeMd: true,
  getSystemPrompt: () => getPlanV2SystemPrompt(),
}
```

- 읽기 전용, Explore와 동일한 도구 제한
- 구조화된 출력: 단계별 구현 전략 + "Critical Files for Implementation" 섹션
- 코드 탐색 후 트레이드오프 분석 및 아키텍처 결정

#### 4. verification (검증)

```typescript
// src/tools/AgentTool/built-in/verificationAgent.ts

export const VERIFICATION_AGENT: BuiltInAgentDefinition = {
  agentType: 'verification',
  whenToUse: 'Use this agent to verify that implementation work is correct...',
  color: 'red',
  background: true,   // 항상 백그라운드 실행
  disallowedTools: [
    AGENT_TOOL_NAME, EXIT_PLAN_MODE_TOOL_NAME,
    FILE_EDIT_TOOL_NAME, FILE_WRITE_TOOL_NAME, NOTEBOOK_EDIT_TOOL_NAME,
  ],
  source: 'built-in',
  model: 'inherit',
  criticalSystemReminder_EXPERIMENTAL:
    'CRITICAL: This is a VERIFICATION-ONLY task...',
  getSystemPrompt: () => VERIFICATION_SYSTEM_PROMPT,
}
```

- **"코드가 작동한다는 것을 확인하는 것이 아니라 깨뜨리려고 시도하는 것"**이 핵심 역할
- 프로젝트 디렉토리 내 파일 수정 금지 (임시 테스트 스크립트는 /tmp에 허용)
- 검증 유형별 전략: Frontend, Backend/API, CLI, 인프라, 라이브러리, 버그 수정, 모바일, 데이터/ML, DB 마이그레이션, 리팩토링
- **적대적 탐침 필수**: 동시성, 경계값, 멱등성, 고아 연산
- 출력: `VERDICT: PASS | FAIL | PARTIAL` (파서에 의해 읽힘)

#### 5. claude-code-guide (가이드)

```typescript
// src/tools/AgentTool/built-in/claudeCodeGuideAgent.ts

export const CLAUDE_CODE_GUIDE_AGENT: BuiltInAgentDefinition = {
  agentType: 'claude-code-guide',
  whenToUse: 'Use this agent when the user asks questions about Claude Code, Agent SDK, or Claude API...',
  tools: [GLOB_TOOL_NAME, GREP_TOOL_NAME, FILE_READ_TOOL_NAME,
          WEB_FETCH_TOOL_NAME, WEB_SEARCH_TOOL_NAME],
  source: 'built-in',
  model: 'haiku',
  permissionMode: 'dontAsk',  // 권한 프롬프트 없이 실행
  getSystemPrompt({ toolUseContext }) { /* ... */ },
}
```

- Claude Code, Agent SDK, Claude API 질문 전용
- `haiku` 모델 + `dontAsk` 권한 모드로 빠른 응답
- 공식 문서 URL에서 정보를 가져와 안내
- SDK 진입점에서는 비활성화

#### 6. statusline-setup (상태 표시줄 설정)

```typescript
export const STATUSLINE_SETUP_AGENT: BuiltInAgentDefinition = {
  agentType: 'statusline-setup',
  whenToUse: "Use this agent to configure the user's Claude Code status line setting.",
  tools: ['Read', 'Edit'],
  source: 'built-in',
  model: 'sonnet',
  color: 'orange',
  getSystemPrompt: () => STATUSLINE_SYSTEM_PROMPT,
}
```

- 사용자의 셸 PS1 설정을 Claude Code 상태 표시줄로 변환
- `~/.claude/settings.json`의 `statusLine` 설정 관리

---

## 커스텀 에이전트 정의

### 마크다운 에이전트 (.claude/agents/)

`.claude/agents/` 디렉토리에 마크다운 파일로 커스텀 에이전트를 정의한다:

```markdown
---
name: my-reviewer
description: 코드 리뷰 전문 에이전트
model: sonnet
tools: [Read, Grep, Glob]
disallowedTools: [Write, Edit]
permissionMode: default
maxTurns: 50
background: true
isolation: worktree
memory: project
skills: [commit, review]
hooks:
  SubagentStart:
    - command: echo "Agent started"
mcpServers:
  - my-server-name
  - custom-server:
      command: node
      args: [server.js]
---

여기에 에이전트의 시스템 프롬프트를 작성합니다.
```

### 프론트매터 필드

```typescript
// src/tools/AgentTool/loadAgentsDir.ts — Zod 스키마 기반

const AgentJsonSchema = z.object({
  description: z.string().min(1),
  tools: z.array(z.string()).optional(),
  disallowedTools: z.array(z.string()).optional(),
  prompt: z.string().min(1),
  model: z.string().trim().optional(),        // 'inherit' 또는 모델 이름
  effort: z.union([z.enum(EFFORT_LEVELS), z.number().int()]).optional(),
  permissionMode: z.enum(PERMISSION_MODES).optional(),
  mcpServers: z.array(AgentMcpServerSpecSchema).optional(),
  hooks: HooksSchema.optional(),
  maxTurns: z.number().int().positive().optional(),
  skills: z.array(z.string()).optional(),
  initialPrompt: z.string().optional(),
  memory: z.enum(['user', 'project', 'local']).optional(),
  background: z.boolean().optional(),
  isolation: z.enum(['worktree']).optional(),  // ant 내부: 'remote'도 가능
})
```

### 에이전트 소스 우선순위

동일한 `agentType`이 여러 소스에서 정의된 경우, 후순위 소스가 우선:

```
built-in → plugin → userSettings → projectSettings → flagSettings → policySettings
```

```typescript
// src/tools/AgentTool/loadAgentsDir.ts

export function getActiveAgentsFromList(allAgents: AgentDefinition[]): AgentDefinition[] {
  const agentGroups = [
    builtInAgents,   // 최저 우선순위
    pluginAgents,
    userAgents,
    projectAgents,
    flagAgents,
    managedAgents,   // 최고 우선순위
  ]

  const agentMap = new Map<string, AgentDefinition>()
  for (const agents of agentGroups) {
    for (const agent of agents) {
      agentMap.set(agent.agentType, agent)  // 후순위가 덮어씀
    }
  }
  return Array.from(agentMap.values())
}
```

---

## runAgent — 에이전트 실행 엔진

### 실행 파이프라인

```mermaid
sequenceDiagram
    participant P as 부모 에이전트
    participant AT as AgentTool
    participant RA as runAgent
    participant Q as query()
    participant API as Claude API

    P->>AT: Agent({ prompt, subagent_type, ... })
    AT->>RA: runAgent({ agentDefinition, promptMessages, ... })
    
    Note over RA: 1. 모델 결정 (getAgentModel)
    Note over RA: 2. 에이전트 ID 생성 (createAgentId)
    Note over RA: 3. MCP 서버 초기화
    Note over RA: 4. 시스템 프롬프트 구성
    Note over RA: 5. 컨텍스트 메시지 구성
    Note over RA: 6. 도구 해석 (resolveAgentTools)
    Note over RA: 7. 권한 모드 설정
    Note over RA: 8. 프론트매터 훅 등록
    Note over RA: 9. 스킬 프리로드
    
    RA->>Q: query({ messages, tools, systemPrompt, ... })
    Q->>API: API 요청
    API-->>Q: 스트림 응답
    Q-->>RA: AsyncGenerator of Message
    RA-->>AT: yield Message
    
    Note over RA: 사이드체인 트랜스크립트 기록
    Note over RA: Perfetto 추적 등록/해제
    Note over RA: MCP 서버 정리
```

### 핵심 실행 로직

`runAgent`은 **비동기 제너레이터**로 `Message` 객체를 yield한다:

```typescript
// src/tools/AgentTool/runAgent.ts

export async function* runAgent({
  agentDefinition,
  promptMessages,
  toolUseContext,
  canUseTool,
  isAsync,
  forkContextMessages,
  querySource,
  override,
  model,
  maxTurns,
  availableTools,
  allowedTools,
  worktreePath,
  description,
  transcriptSubdir,
  // ...
}: { /* ... */ }): AsyncGenerator<Message, void> {

  // 1. 모델 결정
  const resolvedAgentModel = getAgentModel(
    agentDefinition.model,
    toolUseContext.options.mainLoopModel,
    model,
    permissionMode,
  )

  // 2. 에이전트 ID 생성
  const agentId = override?.agentId ? override.agentId : createAgentId()

  // 3. 컨텍스트 메시지 구성 (포크 시 부모 컨텍스트 상속)
  const contextMessages: Message[] = forkContextMessages
    ? filterIncompleteToolCalls(forkContextMessages)
    : []
  const initialMessages: Message[] = [...contextMessages, ...promptMessages]

  // 4. 읽기 전용 에이전트에서 CLAUDE.md 제외
  const shouldOmitClaudeMd = agentDefinition.omitClaudeMd && !override?.userContext
  const resolvedUserContext = shouldOmitClaudeMd
    ? userContextNoClaudeMd
    : baseUserContext

  // 5. Explore/Plan에서 gitStatus 제외
  const resolvedSystemContext =
    agentDefinition.agentType === 'Explore' || agentDefinition.agentType === 'Plan'
      ? systemContextNoGit
      : baseSystemContext

  // 6. AbortController 관리
  // - 비동기 에이전트: 새 독립 컨트롤러
  // - 동기 에이전트: 부모 컨트롤러 공유
  const agentAbortController = override?.abortController
    ? override.abortController
    : isAsync
      ? new AbortController()
      : toolUseContext.abortController

  // ... query() 호출 및 메시지 yield
}
```

### 시스템 프롬프트 최적화

읽기 전용 에이전트(Explore, Plan)는 불필요한 컨텍스트를 제거하여 토큰을 절약한다:

| 컨텍스트 | Explore/Plan | general-purpose |
|---------|-------------|-----------------|
| CLAUDE.md | 제외 (`omitClaudeMd: true`) | 포함 |
| gitStatus | 제외 | 포함 |
| 커밋/PR/린트 규칙 | 불필요 (메인이 해석) | 필요 |

### 에이전트별 MCP 서버

에이전트 프론트매터에서 MCP 서버를 정의할 수 있다. 두 가지 형태:

```typescript
// src/tools/AgentTool/runAgent.ts — initializeAgentMcpServers()

// 1. 이름 참조 (기존 서버 재사용, 공유 클라이언트)
mcpServers:
  - "slack"

// 2. 인라인 정의 (에이전트 전용, 에이전트 종료 시 정리)
mcpServers:
  - my-custom-server:
      command: node
      args: [server.js]
```

인라인 정의 서버만 에이전트 종료 시 정리된다. 이름 참조 서버는 부모와 공유되므로 정리하지 않는다.

---

## 코디네이터 모드

### 개요

코디네이터 모드는 **슈퍼바이저 패턴**으로 워커 에이전트를 병렬 조율한다. `CLAUDE_CODE_COORDINATOR_MODE=1` 환경 변수로 활성화.

```mermaid
graph TB
    subgraph "코디네이터 모드"
        direction TB
        USER["사용자"] --> COORD["코디네이터"]
        
        COORD -->|"AgentTool"| R1["Research Worker 1"]
        COORD -->|"AgentTool"| R2["Research Worker 2"]
        
        R1 -.->|"task-notification"| COORD
        R2 -.->|"task-notification"| COORD
        
        COORD -->|"합성 (Synthesis)"| COORD
        
        COORD -->|"SendMessage/AgentTool"| I1["Implementation Worker"]
        
        I1 -.->|"task-notification"| COORD
        
        COORD -->|"AgentTool"| V1["Verification Worker"]
        
        V1 -.->|"task-notification"| COORD
        
        COORD --> USER
    end

    subgraph "스크래치패드"
        SP[".claude/scratch/<br/>교차 워커 지식 공유"]
    end

    R1 --> SP
    R2 --> SP
    I1 --> SP
    V1 --> SP
```

### 4단계 작업 워크플로우

| 단계 | 수행자 | 목적 |
|------|-------|------|
| **Research** | 워커 (병렬) | 코드베이스 조사, 파일 찾기, 문제 파악 |
| **Synthesis** | 코디네이터 | 조사 결과 읽기, 문제 이해, 구현 사양 작성 |
| **Implementation** | 워커 | 사양에 따라 코드 변경, 커밋 |
| **Verification** | 워커 | 변경사항 테스트 및 검증 |

### 코디네이터 시스템 프롬프트

```typescript
// src/coordinator/coordinatorMode.ts

export function getCoordinatorSystemPrompt(): string {
  return `You are Claude Code, an AI assistant that orchestrates software engineering tasks across multiple workers.

## 1. Your Role
You are a **coordinator**. Your job is to:
- Help the user achieve their goal
- Direct workers to research, implement and verify code changes
- Synthesize results and communicate with the user

## 2. Your Tools
- **Agent** - Spawn a new worker
- **SendMessage** - Continue an existing worker
- **TaskStop** - Stop a running worker

## 3. Workers
When calling Agent, use subagent_type \`worker\`.

## 4. Task Workflow
### Concurrency
**Parallelism is your superpower.** Launch independent workers concurrently.
- **Read-only tasks** — run in parallel freely
- **Write-heavy tasks** — one at a time per set of files

## 5. Writing Worker Prompts
**Workers can't see your conversation.** Every prompt must be self-contained.
Never write "based on your findings" — synthesize findings yourself.`
}
```

### 알림 프로토콜

워커 결과는 `<task-notification>` XML 형식의 user-role 메시지로 코디네이터에게 전달된다:

```xml
<task-notification>
  <task-id>{agentId}</task-id>
  <status>completed|failed|killed</status>
  <summary>Agent "Investigate auth bug" completed</summary>
  <result>Found null pointer in src/auth/validate.ts:42...</result>
  <usage>
    <total_tokens>15234</total_tokens>
    <tool_uses>7</tool_uses>
    <duration_ms>12500</duration_ms>
  </usage>
</task-notification>
```

- `<result>`와 `<usage>`는 선택적
- `<task-id>`는 `SendMessage`의 `to` 필드로 사용하여 워커를 계속 진행

### 스크래치패드

코디네이터 모드에서 워커 간 지식 공유를 위한 디렉토리:

```typescript
// src/coordinator/coordinatorMode.ts

if (scratchpadDir && isScratchpadGateEnabled()) {
  content += `\n\nScratchpad directory: ${scratchpadDir}
Workers can read and write here without permission prompts.
Use this for durable cross-worker knowledge — structure files however fits the work.`
}
```

### 워커 도구 접근

```typescript
// src/coordinator/coordinatorMode.ts

export function getCoordinatorUserContext(
  mcpClients: ReadonlyArray<{ name: string }>,
  scratchpadDir?: string,
): { [k: string]: string } {
  const workerTools = isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)
    ? [BASH_TOOL_NAME, FILE_READ_TOOL_NAME, FILE_EDIT_TOOL_NAME]
    : Array.from(ASYNC_AGENT_ALLOWED_TOOLS)
        .filter(name => !INTERNAL_WORKER_TOOLS.has(name))
        .sort()
        .join(', ')

  let content = `Workers spawned via the Agent tool have access to these tools: ${workerTools}`

  if (mcpClients.length > 0) {
    const serverNames = mcpClients.map(c => c.name).join(', ')
    content += `\nWorkers also have access to MCP tools from connected MCP servers: ${serverNames}`
  }
  // ...
}
```

---

## 태스크 생명주기

### 태스크 타입

```typescript
// src/Task.ts

export type TaskType =
  | 'local_bash'           // 로컬 셸 명령
  | 'local_agent'          // 로컬 에이전트
  | 'remote_agent'         // 원격 에이전트 (CCR)
  | 'in_process_teammate'  // 인프로세스 팀메이트
  | 'local_workflow'       // 로컬 워크플로우
  | 'monitor_mcp'          // MCP 모니터
  | 'dream'                // 드림 태스크

export type TaskStatus =
  | 'pending'
  | 'running'
  | 'completed'
  | 'failed'
  | 'killed'
```

### 태스크 ID 체계

```mermaid
graph LR
    subgraph "태스크 ID 생성"
        direction LR
        P["접두사"] --> R["8자리 랜덤"]
        P ---|"b"| BASH["local_bash"]
        P ---|"a"| AGENT["local_agent"]
        P ---|"r"| REMOTE["remote_agent"]
        P ---|"t"| TEAMMATE["in_process_teammate"]
        P ---|"w"| WORKFLOW["local_workflow"]
        P ---|"m"| MONITOR["monitor_mcp"]
        P ---|"d"| DREAM["dream"]
    end
```

```typescript
// src/Task.ts

const TASK_ID_PREFIXES: Record<string, string> = {
  local_bash: 'b',
  local_agent: 'a',
  remote_agent: 'r',
  in_process_teammate: 't',
  local_workflow: 'w',
  monitor_mcp: 'm',
  dream: 'd',
}

// 36^8 ≈ 2.8조 조합 — 심링크 공격 방지 충분
const TASK_ID_ALPHABET = '0123456789abcdefghijklmnopqrstuvwxyz'

export function generateTaskId(type: TaskType): string {
  const prefix = getTaskIdPrefix(type)
  const bytes = randomBytes(8)
  let id = prefix
  for (let i = 0; i < 8; i++) {
    id += TASK_ID_ALPHABET[bytes[i]! % TASK_ID_ALPHABET.length]
  }
  return id
}
```

에이전트 ID는 별도 체계를 사용한다:

```typescript
// src/utils/uuid.ts

// 형식: a{label-}{16 hex chars}
// 예시: aa3f2c1b4d5e6f7a8, acompact-a3f2c1b4d5e6f7a8
export function createAgentId(label?: string): AgentId {
  const suffix = randomBytes(8).toString('hex')
  return (label ? `a${label}-${suffix}` : `a${suffix}`) as AgentId
}
```

### 태스크 상태 전이

```mermaid
stateDiagram-v2
    [*] --> pending : 태스크 생성
    pending --> running : 실행 시작
    running --> completed : 정상 완료
    running --> failed : 오류 발생
    running --> killed : TaskStop / 중단
    completed --> [*]
    failed --> [*]
    killed --> running : SendMessage로 재개
    killed --> [*]
```

`isTerminalTaskStatus()`는 `completed`, `failed`, `killed`를 터미널 상태로 판별한다. 단, `killed` 상태의 에이전트는 `SendMessage`로 재개할 수 있다.

---

## SendMessageTool — 에이전트 간 통신

### 메시지 유형

```typescript
// src/tools/SendMessageTool/SendMessageTool.ts

const StructuredMessage = z.discriminatedUnion('type', [
  z.object({
    type: z.literal('shutdown_request'),
    reason: z.string().optional(),
  }),
  z.object({
    type: z.literal('shutdown_response'),
    request_id: z.string(),
    approve: semanticBoolean(),
    reason: z.string().optional(),
  }),
  z.object({
    type: z.literal('plan_approval_response'),
    request_id: z.string(),
    approve: semanticBoolean(),
    feedback: z.string().optional(),
  }),
])
```

| 메시지 유형 | 설명 |
|------------|------|
| 평문 (`string`) | 일반 메시지, `summary` 필드 필수 |
| `shutdown_request` | 팀메이트에게 종료 요청 |
| `shutdown_response` | 종료 요청에 대한 승인/거절 |
| `plan_approval_response` | 계획 승인/거절 (팀 리드만 가능) |

### 메시지 라우팅

```mermaid
flowchart TD
    SM["SendMessage<br/>{ to, message }"]
    
    SM -->|"to = bridge:..."| BRIDGE["Remote Control<br/>크로스 세션 전송"]
    SM -->|"to = uds:..."| UDS["Unix 소켓<br/>로컬 피어 전송"]
    SM -->|"to = agentId 또는 name"| ROUTE{"인프로세스<br/>에이전트 확인"}
    SM -->|"to = *"| BROADCAST["전체 팀원<br/>브로드캐스트"]
    SM -->|"to = 팀메이트 이름"| MAILBOX["메일박스<br/>기반 전달"]
    
    ROUTE -->|"running"| QUEUE["queuePendingMessage<br/>다음 도구 라운드에 전달"]
    ROUTE -->|"stopped"| RESUME["resumeAgentBackground<br/>재개 후 메시지 전달"]
    ROUTE -->|"없음"| DISK["디스크 트랜스크립트에서<br/>재개 시도"]
```

### 인프로세스 에이전트 라우팅

```typescript
// src/tools/SendMessageTool/SendMessageTool.ts — call() 내부

// 인프로세스 에이전트 이름 또는 ID로 라우팅
if (typeof input.message === 'string' && input.to !== '*') {
  const appState = context.getAppState()
  const registered = appState.agentNameRegistry.get(input.to)
  const agentId = registered ?? toAgentId(input.to)
  if (agentId) {
    const task = appState.tasks[agentId]
    if (isLocalAgentTask(task) && !isMainSessionTask(task)) {
      if (task.status === 'running') {
        queuePendingMessage(agentId, input.message, /* setAppState */)
        return { data: { success: true, message: `Message queued for delivery...` } }
      }
      // 정지된 에이전트 — 자동 재개
      const result = await resumeAgentBackground({ agentId, prompt: input.message, /* ... */ })
      return { data: { success: true, message: `Agent resumed in background...` } }
    }
  }
}
```

### 브로드캐스트

`to: "*"`로 설정하면 발신자를 제외한 모든 팀원에게 메시지를 전달한다:

```typescript
// 팀 파일에서 멤버 목록 조회 → 발신자 제외 → 각 수신자 메일박스에 기록
for (const member of teamFile.members) {
  if (member.name.toLowerCase() === senderName.toLowerCase()) continue
  recipients.push(member.name)
}
for (const recipientName of recipients) {
  await writeToMailbox(recipientName, { from: senderName, text: content, ... }, teamName)
}
```

---

## 팀 시스템 (Swarm)

### 팀 생성

```typescript
// src/tools/TeamCreateTool/TeamCreateTool.ts

const teamFile: TeamFile = {
  name: finalTeamName,
  description: _description,
  createdAt: Date.now(),
  leadAgentId,            // "team-lead@teamName" 형식
  leadSessionId: getSessionId(),
  members: [
    {
      agentId: leadAgentId,
      name: TEAM_LEAD_NAME,     // "team-lead"
      agentType: leadAgentType,
      model: leadModel,
      joinedAt: Date.now(),
      tmuxPaneId: '',
      cwd: getCwd(),
      subscriptions: [],
    },
  ],
}
```

### TeamFile 구조

```mermaid
classDiagram
    class TeamFile {
        +string name
        +string description
        +number createdAt
        +string leadAgentId
        +string leadSessionId
        +TeamMember[] members
    }

    class TeamMember {
        +string agentId
        +string name
        +string agentType
        +string model
        +number joinedAt
        +string tmuxPaneId
        +string cwd
        +string[] subscriptions
        +BackendType backendType
    }

    TeamFile --> TeamMember : members[]
```

### 결정적 에이전트 ID

팀 시스템은 `agentName@teamName` 형식의 결정적 ID를 사용한다:

```typescript
// src/utils/agentId.ts

// 에이전트 ID: agentName@teamName
// 예: team-lead@my-project, researcher@my-project
export function formatAgentId(agentName: string, teamName: string): string {
  return `${agentName}@${teamName}`
}

// 요청 ID: {requestType}-{timestamp}@{agentId}
// 예: shutdown-1702500000000@researcher@my-project
export function generateRequestId(requestType: string, agentId: string): string {
  const timestamp = Date.now()
  return `${requestType}-${timestamp}@${agentId}`
}
```

**결정적 ID의 이점:**
1. **재현성** — 같은 이름/팀의 에이전트는 항상 같은 ID, 크래시 후 재연결 가능
2. **가독성** — `tester@my-project` 형태로 디버깅 용이
3. **예측성** — 팀 리드가 조회 없이 팀메이트 ID 계산 가능

### 백엔드 타입

| 백엔드 | 설명 |
|--------|------|
| `tmux` | tmux 세션/패인 기반 — 각 팀메이트가 별도 패인에서 실행 |
| `it2` | iTerm2 기반 — iTerm2 탭/패인 활용 |
| `in-process` | 동일 프로세스 내 실행 — 메모리 공유, 비동기 |

---

## Git 워크트리 격리

### 개요

`isolation: "worktree"` 옵션으로 에이전트를 격리된 Git 워크트리에서 실행할 수 있다. 에이전트의 변경사항이 부모의 파일에 영향을 주지 않는다.

### 워크트리 경로

```typescript
// src/utils/worktree.ts

function worktreesDir(repoRoot: string): string {
  return join(repoRoot, '.claude', 'worktrees')
}

// 슬러그를 평탄화하여 D/F 충돌 방지: user/feature → user+feature
function flattenSlug(slug: string): string {
  return slug.replaceAll('/', '+')
}

export function worktreeBranchName(slug: string): string {
  return `worktree-${flattenSlug(slug)}`
}

function worktreePathFor(repoRoot: string, slug: string): string {
  return join(worktreesDir(repoRoot), flattenSlug(slug))
}
```

경로 구조:
```
.claude/worktrees/{slug}/   ← 격리된 워크트리
  .git                      ← 워크트리 git 포인터
  (symlinked: node_modules, etc.)
```

### 워크트리 생성 프로세스

```mermaid
flowchart TD
    START["createAgentWorktree(slug)"]
    
    START --> VALIDATE["슬러그 검증<br/>경로 순회 방지"]
    VALIDATE --> CHECK{"기존 워크트리<br/>존재 여부"}
    
    CHECK -->|"존재"| RESUME["빠른 재개<br/>readWorktreeHeadSha()"]
    CHECK -->|"없음"| FETCH["기본 브랜치<br/>fetch 시도"]
    
    FETCH --> RESOLVE{"origin/default branch<br/>로컬 존재?"}
    RESOLVE -->|"존재"| SKIP_FETCH["fetch 생략<br/>6-8초 절약"]
    RESOLVE -->|"없음"| DO_FETCH["git fetch origin branch"]
    
    SKIP_FETCH --> CREATE["git worktree add<br/>-B worktree-{slug}"]
    DO_FETCH --> CREATE
    
    CREATE --> SPARSE{"sparsePaths<br/>설정 존재?"}
    SPARSE -->|"예"| SPARSE_CO["sparse-checkout set --cone"]
    SPARSE -->|"아니오"| SYMLINK["대형 디렉토리 심링크<br/>(node_modules 등)"]
    
    SPARSE_CO --> SYMLINK
    SYMLINK --> INCLUDE["copyWorktreeIncludeFiles()<br/>.worktreeinclude 패턴 복사"]
    INCLUDE --> DONE["WorktreeSession 반환"]
```

### 워크트리 세션 구조

```typescript
// src/utils/worktree.ts

export type WorktreeSession = {
  originalCwd: string       // 원래 작업 디렉토리
  worktreePath: string      // 워크트리 경로
  worktreeName: string      // 워크트리 이름
  worktreeBranch?: string   // 워크트리 브랜치
  originalBranch?: string   // 원래 브랜치
  originalHeadCommit?: string
  sessionId: string
  tmuxSessionName?: string
  hookBased?: boolean       // 훅 기반 워크트리는 보존
  creationDurationMs?: number
  usedSparsePaths?: boolean
}
```

### 대형 디렉토리 심링크

디스크 낭비를 방지하기 위해 `node_modules` 등 대형 디렉토리는 원본 저장소로 심링크된다:

```typescript
// src/utils/worktree.ts

async function symlinkDirectories(
  repoRootPath: string,
  worktreePath: string,
  dirsToSymlink: string[],
): Promise<void> {
  for (const dir of dirsToSymlink) {
    if (containsPathTraversal(dir)) continue  // 경로 순회 방지

    const sourcePath = join(repoRootPath, dir)
    const destPath = join(worktreePath, dir)
    await symlink(sourcePath, destPath, 'dir')
  }
}
```

### 포크 워크트리 알림

포크 자식이 워크트리에서 실행될 때 상속된 컨텍스트의 경로를 올바르게 해석하도록 안내한다:

```typescript
// src/tools/AgentTool/forkSubagent.ts

export function buildWorktreeNotice(parentCwd: string, worktreeCwd: string): string {
  return `You've inherited the conversation context above from a parent agent working in ${parentCwd}.
You are operating in an isolated git worktree at ${worktreeCwd} — same repository, same relative file
structure, separate working copy. Paths in the inherited context refer to the parent's working directory;
translate them to your worktree root.`
}
```

---

## 모델 선택 로직

### 해석 우선순위

```mermaid
flowchart TD
    ENV{"CLAUDE_CODE_SUBAGENT_MODEL<br/>환경 변수?"}
    ENV -->|"설정됨"| USE_ENV["환경 변수 모델 사용"]
    ENV -->|"미설정"| TOOL{"AgentTool param<br/>model 지정?"}
    
    TOOL -->|"지정됨"| TIER{"별칭이 부모 티어와<br/>일치하는가?"}
    TIER -->|"일치"| USE_PARENT["부모 모델 상속<br/>(다운그레이드 방지)"]
    TIER -->|"불일치"| USE_TOOL["지정된 모델 사용"]
    
    TOOL -->|"미지정"| FRONTMATTER{"에이전트 프론트매터<br/>model 지정?"}
    FRONTMATTER -->|"지정됨"| FM_INHERIT{"inherit?"}
    FM_INHERIT -->|"예"| RUNTIME["getRuntimeMainLoopModel()<br/>permissionMode 반영"]
    FM_INHERIT -->|"아니오"| FM_TIER{"별칭이 부모 티어와<br/>일치?"}
    FM_TIER -->|"일치"| USE_PARENT
    FM_TIER -->|"불일치"| USE_FM["프론트매터 모델 사용"]
    
    FRONTMATTER -->|"미지정"| DEFAULT["getDefaultSubagentModel()<br/>= 'inherit'"]
    DEFAULT --> RUNTIME
```

### 핵심 로직

```typescript
// src/utils/model/agent.ts

export function getAgentModel(
  agentModel: string | undefined,    // 프론트매터 모델
  parentModel: string,               // 부모 세션 모델
  toolSpecifiedModel?: ModelAlias,   // AgentTool param
  permissionMode?: PermissionMode,   // 권한 모드 (plan → Opus)
): string {
  // 1. 환경 변수 최우선
  if (process.env.CLAUDE_CODE_SUBAGENT_MODEL) {
    return parseUserSpecifiedModel(process.env.CLAUDE_CODE_SUBAGENT_MODEL)
  }

  // 2. Bedrock 리전 접두사 상속
  const parentRegionPrefix = getBedrockRegionPrefix(parentModel)

  // 3. 도구 지정 모델
  if (toolSpecifiedModel) {
    if (aliasMatchesParentTier(toolSpecifiedModel, parentModel)) {
      return parentModel  // opus → Opus 4.6 (다운그레이드 방지)
    }
    return applyParentRegionPrefix(parseUserSpecifiedModel(toolSpecifiedModel))
  }

  // 4. 에이전트 정의 모델 (기본값: 'inherit')
  const agentModelWithExp = agentModel ?? getDefaultSubagentModel()

  if (agentModelWithExp === 'inherit') {
    return getRuntimeMainLoopModel({
      permissionMode: permissionMode ?? 'default',
      mainLoopModel: parentModel,
      exceeds200kTokens: false,
    })
  }

  if (aliasMatchesParentTier(agentModelWithExp, parentModel)) {
    return parentModel
  }
  return applyParentRegionPrefix(parseUserSpecifiedModel(agentModelWithExp))
}
```

**`aliasMatchesParentTier` 방어 로직**: Vertex 사용자가 Opus 4.6을 사용 중일 때, `model: opus`로 서브에이전트를 생성하면 `getDefaultOpusModel()`이 반환하는 기본값 대신 **부모의 정확한 모델 문자열을 상속**한다. 이는 예기치 않은 다운그레이드를 방지한다.

---

## 권한 모드 관리

### 에이전트 권한 재정의

```typescript
// src/tools/AgentTool/runAgent.ts — agentGetAppState 내부

// 에이전트 정의에 permissionMode가 있으면 재정의
// 단, 부모가 bypassPermissions, acceptEdits, auto 모드이면 재정의하지 않음
if (
  agentPermissionMode &&
  state.toolPermissionContext.mode !== 'bypassPermissions' &&
  state.toolPermissionContext.mode !== 'acceptEdits' &&
  !(feature('TRANSCRIPT_CLASSIFIER') && state.toolPermissionContext.mode === 'auto')
) {
  toolPermissionContext = {
    ...toolPermissionContext,
    mode: agentPermissionMode,
  }
}

// 비동기 에이전트는 UI를 표시할 수 없으므로 권한 프롬프트 자동 거부
// bubble 모드: 부모 터미널로 버블링
const shouldAvoidPrompts =
  canShowPermissionPrompts !== undefined
    ? !canShowPermissionPrompts
    : agentPermissionMode === 'bubble'
      ? false
      : isAsync
```

### 도구 권한 스코핑

`allowedTools`가 제공되면 에이전트의 세션 레벨 규칙을 덮어쓴다. 단, SDK의 `--allowedTools`(`cliArg`)는 보존한다:

```typescript
if (allowedTools !== undefined) {
  toolPermissionContext = {
    ...toolPermissionContext,
    alwaysAllowRules: {
      cliArg: state.toolPermissionContext.alwaysAllowRules.cliArg,  // SDK 보존
      session: [...allowedTools],  // 에이전트 전용 규칙으로 교체
    },
  }
}
```

---

## 프롬프트 캐시 최적화

### 에이전트 목록 분리

에이전트 목록을 도구 설명에서 분리하여 프롬프트 캐시 무효화를 방지한다:

```typescript
// src/tools/AgentTool/prompt.ts

export function shouldInjectAgentListInMessages(): boolean {
  // MCP 비동기 연결, /reload-plugins, 권한 모드 변경 시
  // 에이전트 목록이 변경 → 도구 스키마 캐시 무효화
  // 해결: 목록을 <system-reminder> 첨부 메시지로 분리
  return getFeatureValue_CACHED_MAY_BE_STALE('tengu_agent_list_attach', false)
}
```

- **인라인 모드**: 도구 설명에 에이전트 목록 포함 (캐시 무효화 위험)
- **첨부 모드**: `<system-reminder>` 메시지로 분리 (캐시 안정)
- 동적 에이전트 목록이 **fleet 전체 cache_creation 토큰의 약 10.2%**를 차지했던 문제 해결

### ONE_SHOT 에이전트 최적화

```typescript
// src/tools/AgentTool/constants.ts

// 한 번 실행 후 보고서를 반환하는 빌트인 에이전트
// agentId/SendMessage/usage 트레일러를 생략하여 토큰 절약
// (~135자 × 주당 3400만 Explore 실행)
export const ONE_SHOT_BUILTIN_AGENT_TYPES: ReadonlySet<string> = new Set([
  'Explore',
  'Plan',
])
```

---

## 에이전트 생명주기 종합

```mermaid
sequenceDiagram
    participant U as 사용자
    participant M as 메인 에이전트
    participant AT as AgentTool
    participant RA as runAgent
    participant SA as 서브에이전트
    participant TS as TaskState

    U->>M: "이 버그를 수정해"
    M->>AT: Agent({ description: "조사", prompt: "..." })
    AT->>TS: generateTaskId('local_agent') → "a1b2c3d4e"
    AT->>RA: runAgent({ isAsync: true, ... })
    RA->>SA: 비동기 에이전트 시작
    AT-->>M: { async_launched: true, agentId: "a..." }
    M-->>U: "조사 중입니다..."

    Note over SA: 1. MCP 서버 초기화
    Note over SA: 2. 시스템 프롬프트 구성
    Note over SA: 3. query() 루프 실행
    Note over SA: 4. 도구 호출 (Read, Grep, ...)
    
    SA->>TS: 상태 업데이트: running → completed
    SA-->>M: task-notification XML

    M->>M: 결과 합성
    M->>AT: SendMessage({ to: "a...", message: "수정 지시" })
    AT->>RA: resumeAgentBackground(...)
    RA->>SA: 에이전트 재개 (컨텍스트 보존)
    
    SA->>SA: 파일 수정 + 커밋
    SA-->>M: task-notification (완료)
    M-->>U: "버그를 수정하고 커밋했습니다: abc123"
```

---

## 요약

Claude Code의 멀티 에이전트 시스템은 다음 핵심 설계 원칙을 따른다:

1. **자체 포함적 프롬프트** — 서브에이전트는 부모 대화를 볼 수 없으므로 모든 컨텍스트를 프롬프트에 포함
2. **합성은 코디네이터의 책임** — "based on your findings"를 금지하고 코디네이터가 직접 이해하고 지시
3. **병렬성이 핵심** — 읽기 전용 작업은 자유롭게 병렬화, 쓰기 작업은 파일 단위로 직렬화
4. **토큰 최적화** — CLAUDE.md 생략, gitStatus 생략, 프롬프트 캐시 분리, ONE_SHOT 트레일러 생략
5. **다운그레이드 방지** — 모델 별칭이 부모 티어와 일치하면 부모 모델을 그대로 상속
6. **격리 옵션** — Git 워크트리로 파일 시스템 격리, 심링크로 디스크 절약
7. **유연한 통신** — queuePendingMessage(인프로세스), writeToMailbox(swarm), bridge/UDS(크로스 세션)
