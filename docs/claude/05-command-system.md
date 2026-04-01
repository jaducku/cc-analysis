# 05. 슬래시 명령어 시스템 (Command System)

## 개요

Claude Code는 `/` 접두사로 호출되는 **100개 이상의 슬래시 명령어**를 지원한다. 명령어 시스템은 세 가지 타입을 기반으로, 빌트인·스킬·플러그인·MCP 등 다양한 소스에서 동적으로 로드되며, Feature Flag과 환경별 필터링으로 적절한 명령어만 노출한다.

**핵심 파일:**
- `src/commands.ts` (754 lines) — 명령어 레지스트리, 등록/필터링 로직
- `src/types/command.ts` (216 lines) — 명령어 타입 정의
- `src/commands/` (207 files) — 개별 명령어 구현
- `src/utils/slashCommandParsing.ts` (60 lines) — 파싱 유틸리티

---

## 명령어 타입 체계

```mermaid
classDiagram
    class CommandBase {
        +string name
        +string[] aliases
        +string description
        +isEnabled() bool
        +bool isHidden
        +bool isMcp
        +string argumentHint
        +string whenToUse
        +CommandAvailability[] availability
        +bool disableModelInvocation
        +bool userInvocable
        +string loadedFrom
        +bool immediate
        +bool isSensitive
    }

    class PromptCommand {
        +type: "prompt"
        +getPromptForCommand() ContentBlockParam[]
        +string[] allowedTools
        +context: "inline" | "fork"
        +string agent
    }

    class LocalCommand {
        +type: "local"
        +load() Module
        +call(args, context) string
    }

    class LocalJSXCommand {
        +type: "local-jsx"
        +load() Module
        +call(args, context) ReactElement
    }

    CommandBase <|-- PromptCommand
    CommandBase <|-- LocalCommand
    CommandBase <|-- LocalJSXCommand
```

### 세 가지 명령어 타입

| 타입 | 실행 방식 | 예시 |
|---|---|---|
| **PromptCommand** | 프롬프트를 생성하여 모델에 전달 → 모델이 추론 수행 | `/commit`, `/review` |
| **LocalCommand** | JS 함수를 동기/비동기 실행, 텍스트 반환 | `/compact`, `/advisor` |
| **LocalJSXCommand** | Ink 컴포넌트를 렌더링하여 인터랙티브 UI 표시 | `/config`, `/doctor`, `/model` |

### CommandBase 주요 속성

```typescript
type CommandBase = {
  name: string
  aliases?: string[]
  description: string
  isEnabled?: () => boolean          // Feature-flag/조건부 활성화
  isHidden?: boolean                 // 도움말에서 숨김
  isMcp?: boolean                    // MCP 서버 제공 명령어
  argumentHint?: string              // 인자 힌트 (예: "<message>")
  availability?: CommandAvailability[] // ['claude-ai'] | ['console'] 등
  disableModelInvocation?: boolean   // 모델이 직접 호출 불가
  userInvocable?: boolean            // 사용자 직접 호출 가능
  loadedFrom?: 'commands_DEPRECATED' | 'skills' | 'plugin' | 'managed' | 'bundled' | 'mcp'
  immediate?: boolean                // 실행 중인 쿼리 도중 즉시 실행
  isSensitive?: boolean              // 민감 명령어
}
```

---

## 명령어 등록 메커니즘

### 다층 로딩 전략

```mermaid
flowchart TD
    subgraph "정적 로딩 (빌드 타임)"
        A[빌트인 명령어 ~80개] --> B[COMMANDS 함수<br/>memoized]
        FF[Feature Flag<br/>bun:bundle] -->|조건부 require| B
    end

    subgraph "동적 로딩 (런타임)"
        C[스킬 디렉토리<br/>.claude/skills/]
        D[플러그인 스킬]
        E[번들 스킬]
        F[MCP 명령어]
        G[워크플로우 명령어]
    end

    B --> H[loadAllCommands<br/>memoized, Promise.all]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H

    H --> I[getCommands]
    I -->|availability 필터| J[meetsAvailabilityRequirement]
    I -->|feature 필터| K[isCommandEnabled]
    I -->|remote 필터| L[filterCommandsForRemoteMode]

    J --> M[최종 명령어 목록]
    K --> M
    L --> M
```

### 등록 코드 패턴

```typescript
// commands.ts — 빌트인 명령어 수집 (memoized)
const COMMANDS = memoize((): Command[] => [
  addDir,
  advisor,
  agents,
  branch,
  // ... ~80개 빌트인 명령어 ...
  
  // Feature-flag 조건부 포함
  ...(proactive ? [proactive] : []),
  ...(voiceCommand ? [voiceCommand] : []),
  
  // 3P 서비스 여부에 따른 조건부 포함
  ...(!isUsing3PServices() ? [logout, login()] : []),
  
  // ANT 내부 전용
  ...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
    ? INTERNAL_ONLY_COMMANDS
    : []),
])

// 동적 소스 병합 (비동기, memoized)
const loadAllCommands = memoize(async (cwd: string): Promise<Command[]> => {
  const [
    { skillDirCommands, pluginSkills, bundledSkills, builtinPluginSkills },
    pluginCommands,
    workflowCommands,
  ] = await Promise.all([
    getSkills(cwd),
    getPluginCommands(),
    getWorkflowCommands ? getWorkflowCommands(cwd) : Promise.resolve([]),
  ])

  return [
    ...bundledSkills,
    ...builtinPluginSkills,
    ...skillDirCommands,
    ...workflowCommands,
    ...pluginCommands,
    ...pluginSkills,
    ...COMMANDS(),
  ]
})
```

**우선순위:** 번들 스킬 → 빌트인 플러그인 스킬 → 사용자 스킬 → 워크플로우 → 플러그인 → 빌트인 명령어

---

## 명령어 파싱 및 디스패치

### 파싱 흐름

```typescript
// utils/slashCommandParsing.ts
export function parseSlashCommand(input: string): ParsedSlashCommand | null {
  // "/command-name arg1 arg2" → { commandName, args, isMcp }
  // "/mcp-tool (MCP) arg1"   → { commandName, args, isMcp: true }
}
```

### 디스패치 흐름

```mermaid
sequenceDiagram
    participant U as 사용자 입력
    participant P as parseSlashCommand
    participant F as findCommand
    participant E as 실행 엔진

    U->>P: "/commit -m fix bug"
    P->>F: { commandName: "commit", args: "-m fix bug" }
    F->>F: 이름/별칭으로 매칭

    alt PromptCommand
        F->>E: getPromptForCommand(args)
        E->>E: 프롬프트 생성 → 모델 추론
    else LocalCommand
        F->>E: load() → module.call(args, context)
        E-->>U: 텍스트 결과
    else LocalJSXCommand
        F->>E: load() → JSX 렌더링
        E-->>U: Ink UI 컴포넌트
    end
```

**Immediate 명령어:** `immediate: true`로 설정된 명령어(예: `/model`)는 모델 추론 도중에도 즉시 실행된다.

---

## 전체 명령어 목록

### Git & 코드 리뷰 (9개)

| 명령어 | 타입 | 설명 |
|---|---|---|
| `/commit` | prompt | Git 커밋 생성 (안전 가드레일 포함) |
| `/review` | prompt | 로컬 PR 코드 리뷰 |
| `/ultrareview` | local-jsx | 원격 포괄적 버그 탐색 (~10-20분) |
| `/security-review` | prompt | 보안 감사 |
| `/branch` | local | Git 브랜치 관리 |
| `/diff` | local | 파일 변경사항 표시 |
| `/rewind` | local | 최근 변경 되돌리기 |
| `/commit-push-pr` | prompt | 올인원 PR 워크플로우 (ANT 전용) |
| `/subscribe-pr` | local | GitHub PR 웹훅 (Feature-flagged) |

### 세션 & 컨텍스트 (11개)

| 명령어 | 타입 | 설명 |
|---|---|---|
| `/compact` | local | 대화 히스토리 요약/압축 |
| `/context` | local-jsx | 활성 컨텍스트 파일 표시 |
| `/resume` | local-jsx | 이전 세션 복원 |
| `/session` | local | 원격 세션 QR 코드 |
| `/plan` | local | 플랜 모드 토글/조회 |
| `/clear` | local | 대화 초기화 |
| `/cost` | local | 토큰 비용 표시 |
| `/summary` | prompt | 대화 요약 |
| `/copy` | local-jsx | 마지막 메시지 복사 |
| `/reset-limits` | local | 사용량 제한 초기화 |
| `/share` | local | 세션 공유 |

### 설정 & 인증 (14개)

| 명령어 | 타입 | 설명 |
|---|---|---|
| `/config` | local-jsx | 설정 패널 (인터랙티브 UI) |
| `/model` | local-jsx | AI 모델 선택 (immediate 지원) |
| `/login` | local-jsx | 로그인/계정 전환 |
| `/logout` | local-jsx | 로그아웃 |
| `/keybindings` | local | 키보드 단축키 설정 |
| `/theme` | local-jsx | 터미널 테마 변경 |
| `/color` | local-jsx | 에이전트 표시 색상 |
| `/vim` | local | Vim 모드 토글 |
| `/effort` | local | 노력 수준 설정 |
| `/tag` | local | 세션 태그 관리 |
| `/permissions` | local-jsx | 도구 권한 관리 |
| `/privacy-settings` | local | 프라이버시 설정 |
| `/output-style` | local | 출력 포맷 변경 |
| `/remote-env` | local | 원격 환경 설정 |

### 확장 & 통합 (6개)

| 명령어 | 타입 | 설명 |
|---|---|---|
| `/ide` | local | IDE 확장 설치 |
| `/install-github-app` | local | GitHub 통합 |
| `/install-slack-app` | local | Slack 통합 |
| `/plugin` | local-jsx | 플러그인 관리 |
| `/reload-plugins` | local | 플러그인 재로드 |
| `/mcp` | local-jsx | MCP 서버 관리 |

### 도움말 & 정보 (6개)

| 명령어 | 타입 | 설명 |
|---|---|---|
| `/help` | local | 명령어/도움말 표시 |
| `/skills` | local-jsx | 사용 가능한 스킬 목록 |
| `/status` | local | Claude Code 상태 |
| `/usage` | local-jsx | 사용량 정보 |
| `/feedback` | local | 피드백 전송 |
| `/version` | local | 버전 표시 |

### 개발 도구 (10개)

| 명령어 | 타입 | 설명 |
|---|---|---|
| `/doctor` | local-jsx | 설치 진단 |
| `/init` | local-jsx | CLAUDE.md 및 스킬 초기 설정 |
| `/tasks` | local-jsx | 태스크 관리 |
| `/memory` | local-jsx | 영속 메모리 관리 |
| `/files` | local | 컨텍스트 파일 추적 |
| `/add-dir` | local-jsx | 디렉토리 컨텍스트 추가 |
| `/hooks` | local-jsx | 실행 훅 관리 |
| `/stats` | local | 세션 통계 |
| `/heapdump` | local | 메모리 진단 |
| `/debug-tool-call` | local | 도구 호출 디버그 |

### Feature-Flagged 명령어

| Feature Flag | 명령어 | 용도 |
|---|---|---|
| `PROACTIVE` / `KAIROS` | `/proactive` | 선제적 제안 |
| `KAIROS_BRIEF` | `/brief` | 간략 모드 |
| `BRIDGE_MODE` | `/bridge` | 원격 제어 브릿지 |
| `VOICE_MODE` | `/voice` | 음성 입출력 |
| `WORKFLOW_SCRIPTS` | `/workflows` | 워크플로우 실행 |
| `TORCH` | `/torch` | (내부 실험) |
| `UDS_INBOX` | `/peers` | 피어 협업 |
| `FORK_SUBAGENT` | `/fork` | 서브 에이전트 포크 |
| `BUDDY` | `/buddy` | 코드 버디 |
| `ULTRAPLAN` | `/ultraplan` | 고급 플래닝 |

---

## 도구 접근 제어

PromptCommand는 `allowedTools`로 모델이 사용할 수 있는 도구를 제한할 수 있다:

```typescript
// commit 명령어 — Git 도구만 허용
const ALLOWED_TOOLS = [
  'Bash(git add:*)',
  'Bash(git status:*)',
  'Bash(git commit:*)',
  'Bash(git log:*)',
  'Bash(git diff:*)',
]

const commit: Command = {
  type: 'prompt',
  name: 'commit',
  allowedTools: ALLOWED_TOOLS,
  async getPromptForCommand(_args, context) {
    const promptContent = getPromptContent()
    return [{ type: 'text', text: promptContent }]
  },
}
```

---

## 환경별 필터링

### 필터링 계층

```mermaid
flowchart LR
    A[전체 명령어] --> B{availability 체크}
    B -->|claude-ai| C[OAuth 사용자만]
    B -->|console| D[API Key 사용자만]
    B -->|없음| E[모든 사용자]

    C --> F{isEnabled 체크}
    D --> F
    E --> F

    F -->|true| G{환경 필터}
    F -->|false| X[제외]

    G -->|Remote 모드| H[REMOTE_SAFE_COMMANDS<br/>20개만 허용]
    G -->|Bridge 모드| I[BRIDGE_SAFE_COMMANDS<br/>6개만 허용]
    G -->|일반 모드| J[전체 허용]
```

### 3P 서비스 분기

```typescript
// Bedrock/Vertex 사용자는 login/logout 불필요
...(!isUsing3PServices() ? [logout, login()] : [])
```

### Remote/Bridge 모드 안전 명령어

Remote 모드에서는 20개의 안전한 명령어만 허용되며, Bridge 모드에서는 6개로 더 제한된다. LocalJSX 타입은 Bridge를 통해 기본적으로 차단된다.

---

## 지연 로딩 패턴

대부분의 명령어는 `load: () => import()`으로 **실행 시점까지 모듈 로딩을 지연**한다:

```typescript
// 호출될 때까지 doctor.ts를 로드하지 않음
const doctor: Command = {
  name: 'doctor',
  type: 'local-jsx',
  load: () => import('./doctor.js'),
}

// 동적 설명 — getter로 현재 상태 반영
export default {
  type: 'local-jsx',
  name: 'model',
  get description() {
    return `Set the AI model (currently ${renderModelName(getMainLoopModel())})`
  },
  get immediate() {
    return shouldInferenceConfigCommandBeImmediate()
  },
  load: () => import('./model.js'),
} satisfies Command

// 팩토리 함수 — 호출 시점의 상태로 설명 결정
export default () => ({
  type: 'local-jsx',
  name: 'login',
  description: hasAnthropicApiKeyAuth()
    ? 'Switch Anthropic accounts'
    : 'Sign in with your Anthropic account',
  load: () => import('./login.js'),
}) satisfies Command
```

---

## 명령어-스킬 연동

```mermaid
flowchart TD
    A[사용자: /skill-name] --> B[parseSlashCommand]
    B --> C{명령어 타입?}
    C -->|prompt + userInvocable| D[SkillTool]
    D --> E[getPromptForCommand 실행]
    E --> F[프롬프트 → 모델 추론]
    F --> G[도구 호출 루프]

    C -->|local / local-jsx| H[직접 실행]

    I[getSkillToolCommands] --> J[모델이 호출 가능한<br/>prompt 명령어 필터링]
    J -->|type=prompt<br/>!disableModelInvocation<br/>has description| K[SkillTool에 등록]
```

스킬은 `.claude/skills/` 디렉토리, 플러그인, 번들, MCP 등 다양한 소스에서 로드되며, `PromptCommand` 타입이면서 `disableModelInvocation`이 아닌 것만 모델이 직접 호출할 수 있다.

---

## 핵심 설계 원칙

1. **Memoized 등록**: `COMMANDS()`와 `loadAllCommands()`는 모두 memoized — 반복 호출 시 재계산 없음
2. **빌드 타임 제거**: `feature()` (bun:bundle)로 사용하지 않는 명령어는 빌드 시 완전히 제거
3. **다중 소스 통합**: 빌트인 + 스킬 + 플러그인 + MCP + 워크플로우를 단일 파이프라인으로 통합
4. **타입 안전**: `satisfies Command`로 모든 명령어가 타입 체크를 통과
5. **지연 로딩**: 무거운 의존성은 명령어 실행 시점까지 `import()` 지연
6. **환경 적응**: 환경(Remote, Bridge, 3P, ANT)에 따라 자동으로 적절한 명령어만 노출
