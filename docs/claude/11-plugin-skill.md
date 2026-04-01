# 11. 플러그인 및 스킬 확장 시스템

Claude Code의 기능 확장은 **플러그인(Plugin)** 시스템과 **스킬(Skill)** 시스템의 이중 구조로 구현되어 있다. 플러그인은 MCP 서버, 훅(Hook), 스킬을 하나의 단위로 묶어 배포하는 상위 컨테이너이고, 스킬은 모델에 주입되는 프롬프트 명령(Prompt Command)의 단위이다.

---

## 1. 전체 아키텍처

```mermaid
graph TD
    subgraph PluginLayer["플러그인 계층"]
        BPR["Built-in Plugin Registry<br/>(Map&lt;string, BuiltinPluginDefinition&gt;)"]
        LP["LoadedPlugin[]<br/>(enabled / disabled)"]
        MPL["Marketplace Plugin Loader"]
    end

    subgraph SkillLayer["스킬 계층"]
        BS["Bundled Skills<br/>(bundledSkills.ts)"]
        FS["File-based Skills<br/>(.claude/skills/)"]
        MS["MCP Skills<br/>(mcpSkillBuilders.ts)"]
        BPS["Built-in Plugin Skills"]
    end

    subgraph CommandRegistry["명령 레지스트리"]
        CMD["Command[]<br/>(type: 'prompt')"]
    end

    subgraph Runtime["런타임"]
        ST["Skill Tool<br/>(모델이 호출)"]
        SLASH["슬래시 커맨드<br/>(사용자가 입력)"]
    end

    BPR -->|getBuiltinPluginSkillCommands| BPS
    BPS --> CMD
    BS -->|getBundledSkills| CMD
    FS -->|loadSkillsFromSkillsDir| CMD
    MS -->|getMCPSkillBuilders| CMD
    MPL --> LP
    LP -->|skills/hooks/mcp| CMD

    CMD --> ST
    CMD --> SLASH
```

---

## 2. 플러그인 시스템

### 2.1 BuiltinPluginDefinition

CLI에 내장되어 배포되는 플러그인의 정의 타입이다. `/plugin` UI에서 사용자가 켜고 끌 수 있으며, 설정은 `settings.json`의 `enabledPlugins`에 영속화된다.

```typescript
// src/types/plugin.ts
type BuiltinPluginDefinition = {
  name: string
  description: string
  version?: string
  skills?: BundledSkillDefinition[]
  hooks?: HooksSettings
  mcpServers?: Record<string, McpServerConfig>
  isAvailable?: () => boolean     // 시스템 가용성 검사
  defaultEnabled?: boolean         // 기본 활성 여부 (기본값: true)
}
```

핵심 필드:
- **skills**: 이 플러그인이 제공하는 스킬 배열. 각각 `BundledSkillDefinition` 형태.
- **hooks**: 훅 설정(HooksSettings). 파일 변경, Bash 실행 등 이벤트에 반응.
- **mcpServers**: MCP 서버 설정. 플러그인이 자체 MCP 서버를 함께 번들링 가능.
- **isAvailable**: 런타임 조건 판단 함수. false를 반환하면 플러그인 자체가 UI에서 숨겨진다.

### 2.2 레지스트리 패턴

내장 플러그인은 `Map<string, BuiltinPluginDefinition>` 기반의 전역 레지스트리에서 관리된다.

```typescript
// src/plugins/builtinPlugins.ts
const BUILTIN_PLUGINS: Map<string, BuiltinPluginDefinition> = new Map()

function registerBuiltinPlugin(definition: BuiltinPluginDefinition): void
function getBuiltinPlugins(): { enabled: LoadedPlugin[], disabled: LoadedPlugin[] }
function getBuiltinPluginSkillCommands(): Command[]
```

**플러그인 ID 컨벤션**: `{name}@builtin` 형식. 마켓플레이스 플러그인(`{name}@{marketplace}`)과 구분된다.

**활성 상태 결정 우선순위**:
1. `settings.enabledPlugins[pluginId]` (사용자 명시 설정)
2. `definition.defaultEnabled` (플러그인 기본값)
3. `true` (최종 폴백)

### 2.3 LoadedPlugin

실행 시점에 로드된 플러그인의 런타임 표현이다.

```typescript
// src/types/plugin.ts
type LoadedPlugin = {
  name: string
  manifest: PluginManifest
  path: string                // builtin의 경우 'builtin' sentinel
  source: string              // e.g. "my-plugin@builtin"
  repository: string
  enabled?: boolean
  isBuiltin?: boolean
  sha?: string                // Git commit SHA (마켓플레이스 플러그인)
  commandsPath?: string
  commandsPaths?: string[]    // 매니페스트의 추가 명령 경로
  commandsMetadata?: Record<string, CommandMetadata>
  agentsPath?: string
  agentsPaths?: string[]
  skillsPath?: string
  skillsPaths?: string[]
  outputStylesPath?: string
  outputStylesPaths?: string[]
  hooksConfig?: HooksSettings
  mcpServers?: Record<string, McpServerConfig>
  lspServers?: Record<string, LspServerConfig>
  settings?: Record<string, unknown>
}
```

### 2.4 에러 타입 시스템

플러그인 로딩 과정의 에러는 discriminated union으로 타입 안전하게 처리된다. 현재 정의된 에러 타입은 25종 이상이다.

```mermaid
graph LR
    subgraph ErrorTypes["PluginError 타입들"]
        GIT["git-auth-failed<br/>git-timeout"]
        NET["network-error"]
        MAN["manifest-parse-error<br/>manifest-validation-error"]
        MCP_E["mcp-config-invalid<br/>mcp-server-suppressed-duplicate"]
        LSP_E["lsp-config-invalid<br/>lsp-server-start-failed<br/>lsp-server-crashed<br/>lsp-request-timeout<br/>lsp-request-failed"]
        MCPB["mcpb-download-failed<br/>mcpb-extract-failed<br/>mcpb-invalid-manifest"]
        MARKET["marketplace-not-found<br/>marketplace-load-failed<br/>marketplace-blocked-by-policy"]
        PLUGIN["plugin-not-found<br/>plugin-cache-miss<br/>dependency-unsatisfied"]
        COMP["component-load-failed<br/>hook-load-failed<br/>path-not-found"]
        GEN["generic-error"]
    end
```

각 에러 타입은 컨텍스트 필드(source, plugin, path 등)를 포함하며, `getPluginErrorMessage()` 헬퍼가 사람이 읽을 수 있는 메시지를 생성한다.

### 2.5 초기화 흐름

```mermaid
sequenceDiagram
    participant Main as main.tsx
    participant BPI as "initBuiltinPlugins()"
    participant BPR as "BUILTIN_PLUGINS Map"
    participant BSI as "initBundledSkills()"
    participant BSR as "bundledSkills[]"

    Main->>BPI: CLI 시작 시 호출
    BPI->>BPR: registerBuiltinPlugin() 호출들
    Note right of BPR: 현재 구현체는 비어 있음<br/>(향후 마이그레이션용 스캐폴딩)

    Main->>BSI: CLI 시작 시 호출
    BSI->>BSR: registerBundledSkill() 호출들
    Note right of BSR: updateConfig, keybindings,<br/>verify, debug, remember,<br/>simplify, batch, stuck 등
```

---

## 3. 스킬 시스템

### 3.1 BundledSkillDefinition

CLI에 컴파일 타임에 포함되는 번들 스킬의 정의 타입이다.

```typescript
// src/skills/bundledSkills.ts
type BundledSkillDefinition = {
  name: string
  description: string
  aliases?: string[]
  whenToUse?: string
  argumentHint?: string
  allowedTools?: string[]
  model?: string
  disableModelInvocation?: boolean
  userInvocable?: boolean
  isEnabled?: () => boolean
  hooks?: HooksSettings
  context?: 'inline' | 'fork'    // inline: 현재 대화에서 실행 / fork: 별도 컨텍스트
  agent?: string
  files?: Record<string, string>  // 디스크 추출 참조 파일
  getPromptForCommand: (args: string, context: ToolUseContext) => Promise<ContentBlockParam[]>
}
```

핵심 설계 결정:
- **context**: `'inline'`은 현재 대화 스트림에서 프롬프트를 주입하고, `'fork'`은 독립된 에이전트 컨텍스트에서 실행한다.
- **files**: 런타임에 디스크에 추출되는 참조 파일. 모델이 Read/Grep으로 접근할 수 있다.
- **contentLength**: 번들 스킬은 항상 `0`. 프론트매터만으로 토큰 비용을 추정하고, 전체 콘텐츠는 호출 시점에만 로드된다.

### 3.2 번들 스킬 목록

`initBundledSkills()` 에서 등록하는 스킬들:

| 스킬 이름 | 기능 | 피처 게이트 |
|-----------|------|-------------|
| `updateConfig` | settings.json 설정 변경 | 없음 |
| `keybindings` | 키바인딩 커스터마이징 | 없음 |
| `verify` | 코드 검증 | 없음 |
| `debug` | 디버깅 지원 | 없음 |
| `loremIpsum` | 테스트용 텍스트 생성 | 없음 |
| `skillify` | 스킬 생성 도우미 | 없음 |
| `remember` | 메모리 저장 | 없음 |
| `simplify` | 코드 리뷰/단순화 | 없음 |
| `batch` | 배치 실행 | 없음 |
| `stuck` | 막힘 해결 가이드 | 없음 |
| `dream` | 어시스턴트 모드 야간 정리 | `KAIROS` / `KAIROS_DREAM` |
| `hunter` | 리뷰 아티팩트 | `REVIEW_ARTIFACT` |
| `loop` | 반복 실행 | `AGENT_TRIGGERS` |
| `scheduleRemoteAgents` | 원격 에이전트 스케줄링 | `AGENT_TRIGGERS_REMOTE` |
| `claudeApi` | Claude API 앱 빌드 | `BUILDING_CLAUDE_APPS` |
| `claudeInChrome` | Chrome 연동 | `shouldAutoEnableClaudeInChrome()` |
| `runSkillGenerator` | 스킬 생성기 | `RUN_SKILL_GENERATOR` |

피처 게이트가 걸린 스킬은 `feature()` 매크로로 조건부 로드된다. 빌드 시점에 데드 코드 제거(tree-shaking)가 적용되므로, `require()` 동적 임포트를 사용한다.

### 3.3 파일 추출 메커니즘

번들 스킬이 `files` 필드를 가질 경우, 첫 호출 시 디스크에 추출된다.

```mermaid
sequenceDiagram
    participant Model as 모델
    participant Skill as getPromptForCommand
    participant Extract as extractBundledSkillFiles
    participant FS as 파일 시스템

    Model->>Skill: 스킬 호출
    Skill->>Skill: extractionPromise 존재 확인
    alt 첫 호출
        Skill->>Extract: extractBundledSkillFiles()
        Extract->>FS: mkdir(parent, mode: 0o700)
        Extract->>FS: open(path, O_WRONLY|O_CREAT|O_EXCL|O_NOFOLLOW, 0o600)
        Extract->>FS: writeFile(content)
        Extract-->>Skill: extractedDir 반환
        Skill->>Skill: extractionPromise에 메모이즈
    else 이후 호출
        Skill->>Skill: 기존 extractionPromise await
    end
    Skill-->>Model: "Base directory: {dir}" + 프롬프트
```

보안 설계:
- **O_NOFOLLOW**: 심볼릭 링크 추적 방지 (최종 컴포넌트만 보호)
- **O_EXCL**: 기존 파일 덮어쓰기 방지. EEXIST 시 unlink+retry하지 않음 (unlink이 중간 심볼릭 링크를 따라갈 수 있으므로)
- **0o600/0o700 모드**: 소유자 전용 접근. umask=0 환경에서도 보호
- **프로세스별 nonce**: `getBundledSkillsRoot()`가 예측 불가능한 서브디렉토리를 생성하여, 사전 생성된 심볼릭 링크/디렉토리로부터 1차 방어
- **경로 순회 방지**: `resolveSkillFilePath()`가 `..` 세그먼트, 절대 경로를 거부

### 3.4 파일 기반 스킬 (.claude/skills/)

디렉토리 구조 기반으로 로드되는 사용자 정의 스킬이다.

```
.claude/skills/
  my-skill/
    SKILL.md          # 프론트매터 + 마크다운 프롬프트
    helper.sh         # 참조 파일 (선택)
```

로딩 소스와 우선순위:

| SettingSource | 경로 | 비고 |
|---------------|------|------|
| `policySettings` | `{managedFilePath}/.claude/skills/` | 엔터프라이즈 정책 |
| `userSettings` | `~/.claude/skills/` | 사용자 전역 |
| `projectSettings` | `.claude/skills/` | 프로젝트 로컬 |
| `plugin` | 플러그인 내부 | 플러그인이 제공 |

### 3.5 프론트매터 파싱

`parseSkillFrontmatterFields()`가 YAML 프론트매터에서 추출하는 필드:

```yaml
---
name: 표시 이름                    # 선택
description: 스킬 설명             # 선택 (없으면 본문에서 추출)
allowed-tools:                     # 허용 도구 목록
  - Bash
  - Read
argument-hint: "<파일경로>"        # 인자 힌트
arguments: [file, mode]            # 명명된 인자
when_to_use: "코드 리뷰 시"       # 자동 선택 기준
model: sonnet                      # 사용할 모델
disable-model-invocation: false    # 모델 호출 비활성화
user-invocable: true               # 사용자 직접 호출 가능 여부
context: fork                      # 실행 컨텍스트 (inline/fork)
agent: my-agent                    # 에이전트 이름
effort: high                       # 노력 수준
hooks:                             # 스킬별 훅 설정
  pre-tool-use: ...
shell: bash                        # 인라인 셸 명령 실행 셸
paths: src/**                      # 매칭 경로 패턴
---
```

### 3.6 스킬에서 Command로의 매핑

모든 스킬(번들, 파일 기반, MCP, 플러그인)은 최종적으로 `Command` 타입으로 변환되어 통합 레지스트리에 등록된다.

```typescript
type Command = {
  type: 'prompt'
  name: string
  description: string
  source: 'bundled' | 'skills' | 'plugin' | 'managed' | 'mcp'
  loadedFrom: LoadedFrom    // 원본 출처
  contentLength: number      // 프론트매터 기준 토큰 추정
  allowedTools: string[]
  model?: string
  context?: 'inline' | 'fork'
  hooks?: HooksSettings
  skillRoot?: string         // 스킬 디렉토리 경로
  getPromptForCommand: (args: string, ctx: ToolUseContext) => Promise<ContentBlockParam[]>
  // ... 기타 필드
}
```

**토큰 카운팅 전략**: `estimateSkillFrontmatterTokens()`는 name, description, whenToUse만으로 토큰 수를 추정한다. 전체 마크다운 콘텐츠는 실제 호출 시에만 로드되어 컨텍스트 윈도우 사전 예산 산정에 사용된다.

### 3.7 MCP 스킬 빌더

MCP 서버에서 제공하는 스킬은 순환 의존성을 방지하기 위해 별도의 레지스트리(`mcpSkillBuilders.ts`)를 통해 연결된다.

```typescript
// src/skills/mcpSkillBuilders.ts
type MCPSkillBuilders = {
  createSkillCommand: typeof createSkillCommand
  parseSkillFrontmatterFields: typeof parseSkillFrontmatterFields
}

function registerMCPSkillBuilders(b: MCPSkillBuilders): void
function getMCPSkillBuilders(): MCPSkillBuilders
```

**의존성 그래프 관리**: `loadSkillsDir.ts`는 거의 모든 모듈을 전이적으로 참조하므로, MCP 클라이언트(`client.ts`)에서 직접 import하면 순환이 발생한다. write-once 레지스트리 패턴으로 이를 회피한다. `loadSkillsDir.ts`의 모듈 초기화 시점에 빌더를 등록하며, 이는 MCP 서버 연결 전에 완료된다.

### 3.8 스킬 프롬프트 실행 파이프라인

스킬이 호출될 때 `getPromptForCommand` 내부에서 수행되는 처리:

```mermaid
flowchart TD
    A["스킬 호출<br/>(args, toolUseContext)"] --> B{"files 필드 존재?"}
    B -->|Yes| C["extractBundledSkillFiles<br/>(메모이즈된 Promise)"]
    C --> D["Base directory 프리픽스 추가"]
    B -->|No| E["마크다운 콘텐츠 로드"]
    D --> E

    E --> F["substituteArguments()<br/>(${1}, ${file} 등 치환)"]
    F --> G["${CLAUDE_SKILL_DIR} 치환"]
    G --> H["${CLAUDE_SESSION_ID} 치환"]
    H --> I{"loadedFrom === 'mcp'?"}
    I -->|Yes| J["셸 명령 실행 건너뜀<br/>(보안: 원격 비신뢰 소스)"]
    I -->|No| K["executeShellCommandsInPrompt()<br/>(!`...` 인라인 셸 실행)"]
    J --> L["ContentBlockParam[] 반환"]
    K --> L
```

보안 정책: MCP 스킬은 원격 비신뢰 소스이므로, 인라인 셸 명령(`!`...`` / ````! ... ````)의 실행이 명시적으로 차단된다.

---

## 4. AppState 내 플러그인 상태

```typescript
// src/state/AppStateStore.ts (AppState 내부)
plugins: {
  enabled: LoadedPlugin[]
  disabled: LoadedPlugin[]
  commands: Command[]
  errors: PluginError[]
  installationStatus: {
    marketplaces: Array<{ name, status, error? }>
    plugins: Array<{ id, name, status, error? }>
  }
  needsRefresh: boolean    // 디스크 상태 변경 시 true
}
```

`needsRefresh` 플래그는 백그라운드 reconcile, `/plugin` 메뉴 설치, 외부 settings 편집 등으로 디스크 상태가 변경되었을 때 설정된다. 인터랙티브 모드에서는 사용자가 `/reload-plugins`로 소비하고, 헤드리스 모드에서는 자동 소비된다.

---

## 5. 플러그인-스킬 통합 흐름

```mermaid
flowchart LR
    subgraph Startup["시작 시점"]
        A1["initBuiltinPlugins()"] --> A2["BUILTIN_PLUGINS Map"]
        B1["initBundledSkills()"] --> B2["bundledSkills[]"]
        C1["loadSkillsFromSkillsDir()"] --> C2["파일 기반 스킬"]
        D1["MCP 연결"] --> D2["MCP 스킬"]
    end

    subgraph Registry["Command 레지스트리"]
        A2 -->|getBuiltinPluginSkillCommands| E["통합 Command[]"]
        B2 -->|getBundledSkills| E
        C2 --> E
        D2 --> E
    end

    subgraph Usage["사용 시점"]
        E --> F1["Skill Tool<br/>(모델이 자동 선택)"]
        E --> F2["슬래시 커맨드<br/>(사용자 직접 입력)"]
        E --> F3["whenToUse 기반<br/>자동 제안"]
    end
```

---

## 6. 주요 설계 원칙

1. **source 구분**: `Command.source` 필드는 `'bundled'`, `'skills'`, `'plugin'`, `'managed'`, `'mcp'` 중 하나이다. 내장 플러그인의 스킬도 `'bundled'`로 표시하여 Skill Tool 목록, 분석 로깅, 프롬프트 절단 면제 로직과 호환성을 유지한다. 사용자 토글 여부는 `LoadedPlugin.isBuiltin`에서 별도 추적한다.

2. **지연 로딩**: 스킬 콘텐츠(마크다운 본문)는 프론트매터만 사전 파싱하고, 실제 호출 시점까지 전체 로드를 지연한다. 이는 컨텍스트 윈도우의 사전 예산 산정을 가능하게 한다.

3. **피처 게이트 패턴**: `feature()` (bun:bundle)을 `if` 조건에서 직접 사용하고, 내부에서 `require()` 동적 임포트를 수행한다. 이 패턴은 빌드 시 tree-shaking이 정확히 작동하기 위한 필수 조건이다.

4. **순환 방지**: MCP 스킬 빌더는 write-once 레지스트리로 의존성 그래프의 순환을 끊는다. `loadSkillsDir.ts`가 전이적으로 거의 모든 모듈을 참조하므로, 리터럴 동적 import도 dependency-cruiser 순환 위반을 유발한다.

5. **보안 계층화**: 파일 추출은 프로세스별 nonce 디렉토리 + O_NOFOLLOW + O_EXCL + 소유자 전용 모드의 다중 방어. MCP 스킬은 인라인 셸 실행이 차단된다.
