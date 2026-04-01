# 12. 상태 관리, 영속 메모리, 세션 히스토리

Claude Code는 단일 세션 내 반응형 상태(Store), 세션 간 영속 메모리(Memory Directory), 명령어 히스토리(History), 그리고 컨텍스트 수집 파이프라인을 독립적으로 관리한다. 이 문서에서는 각 시스템의 내부 구조와 상호작용을 다룬다.

---

## 1. 전체 아키텍처

```mermaid
graph TD
    subgraph SessionState["세션 상태 (휘발성)"]
        Store["createStore&lt;AppState&gt;"]
        OCA["onChangeAppState()"]
        SEL["selectors.ts"]
    end

    subgraph PersistentMemory["영속 메모리 (세션 간)"]
        MEM["Memory Directory<br/>~/.claude/projects/{slug}/memory/"]
        TEAM["Team Memory<br/>.../memory/team/"]
        SCAN["scanMemoryFiles()"]
        FIND["findRelevantMemories()"]
        EXTRACT["extractMemories<br/>(턴 종료 시 포크)"]
    end

    subgraph History["입력 히스토리"]
        HJSONL["~/.claude/history.jsonl"]
        PASTE["pasteStore<br/>(해시 기반)"]
    end

    subgraph Context["컨텍스트 수집"]
        SYS["getSystemContext()<br/>(git status)"]
        USR["getUserContext()<br/>(CLAUDE.md + 날짜)"]
        MPROMPT["loadMemoryPrompt()"]
    end

    Store -->|subscribe| OCA
    Store -->|getState| SEL

    MEM --> SCAN
    SCAN --> FIND
    FIND -->|Sonnet sideQuery| MEM
    EXTRACT -->|턴 종료 시| MEM

    TEAM -->|pull/push| SYNC["Team Sync Server"]

    HJSONL -->|getHistory()| PASTE

    SYS --> PROMPT["시스템 프롬프트"]
    USR --> PROMPT
    MPROMPT --> PROMPT
```

---

## 2. 상태 관리 (State Store)

### 2.1 createStore

최소한의 반응형 스토어 구현이다. Redux나 Zustand와 유사하지만, 외부 의존성 없이 직접 구현되어 있다.

```typescript
// src/state/store.ts
type Store<T> = {
  getState: () => T
  setState: (updater: (prev: T) => T) => void
  subscribe: (listener: () => void) => () => void  // 구독 해제 함수 반환
}

function createStore<T>(initialState: T, onChange?: OnChange<T>): Store<T>
```

**변경 감지**: `Object.is(next, prev)`로 참조 동일성을 검사한다. 동일 참조면 리스너를 호출하지 않고 조기 반환한다. 이는 불필요한 리렌더링을 방지하는 핵심 최적화이다.

**리스너 관리**: `Set<Listener>` 기반. `subscribe()`가 반환하는 함수로 구독을 해제한다.

### 2.2 AppState

전체 애플리케이션 상태를 담는 단일 타입이다. `DeepImmutable<T>` 래퍼로 불변성이 타입 수준에서 강제된다 (함수 타입을 포함하는 일부 필드는 제외).

```mermaid
graph TD
    AppState --> Settings["settings: SettingsJson"]
    AppState --> Model["mainLoopModel<br/>mainLoopModelForSession"]
    AppState --> Perms["toolPermissionContext:<br/>ToolPermissionContext"]
    AppState --> MCP_S["mcp: {clients, tools,<br/>commands, resources}"]
    AppState --> Plugins["plugins: {enabled,<br/>disabled, errors}"]
    AppState --> Remote["remote: {sessionUrl,<br/>connectionStatus, bridge...}"]
    AppState --> Tasks["tasks: {[taskId]: TaskState}"]
    AppState --> Agents["agentNameRegistry,<br/>agentDefinitions"]
    AppState --> UI["expandedView, footerSelection,<br/>verbose, isBriefOnly"]
    AppState --> Spec["speculation: SpeculationState"]
    AppState --> Misc["todos, notifications,<br/>attribution, fileHistory"]
```

주요 상태 영역:

| 영역 | 필드 | 설명 |
|------|------|------|
| **설정** | `settings`, `verbose`, `effortValue`, `fastMode` | 런타임 설정 및 플래그 |
| **모델** | `mainLoopModel`, `mainLoopModelForSession` | 활성 모델 설정 |
| **권한** | `toolPermissionContext`, `denialTracking` | 도구 사용 권한 모드 |
| **MCP** | `mcp.clients`, `mcp.tools`, `mcp.commands`, `mcp.resources` | MCP 서버 연결 상태 |
| **플러그인** | `plugins.enabled`, `plugins.disabled`, `plugins.errors` | 플러그인 로딩 상태 |
| **원격** | `replBridgeEnabled/Connected/SessionActive`, `remoteSessionUrl` | 브릿지 및 원격 세션 |
| **태스크** | `tasks`, `foregroundedTaskId`, `agentNameRegistry` | 에이전트 태스크 관리 |
| **추측 실행** | `speculation`, `speculationSessionTimeSavedMs` | Speculation 상태 |
| **UI** | `expandedView`, `footerSelection`, `coordinatorTaskIndex` | UI 표시 상태 |

기본 상태는 `getDefaultAppState()`에서 생성되며, 총 약 570줄에 걸쳐 정의된다.

### 2.3 onChangeAppState()

상태 변경 시 자동으로 호출되는 필드별 리스너 함수이다. `createStore`의 `onChange` 콜백으로 등록된다.

```mermaid
flowchart TD
    A["setState() 호출"] --> B{"Object.is(next, prev)?"}
    B -->|같음| C["조기 반환"]
    B -->|다름| D["onChangeAppState 호출"]

    D --> E{"mode 변경?"}
    E -->|Yes| F["notifySessionMetadataChanged()<br/>notifyPermissionModeChanged()"]

    D --> G{"mainLoopModel 변경?"}
    G -->|null| H["settings에서 model 제거"]
    G -->|non-null| I["settings에 model 저장"]

    D --> J{"expandedView 변경?"}
    J -->|Yes| K["globalConfig에 영속화"]

    D --> L{"settings 변경?"}
    L -->|Yes| M["인증 캐시 초기화<br/>환경 변수 재적용"]
```

핵심 동작:
- **권한 모드 동기화**: `toolPermissionContext.mode` 변경 시 CCR(Claude Code Remote) 및 SDK 상태 스트림에 자동 전파. 이전에는 8개 이상의 변경 경로 중 2곳에서만 동기화되어 불일치가 발생했다.
- **외부화 필터**: 내부 전용 모드명(bubble, ungated auto)은 `toExternalPermissionMode()`로 변환 후 외부 메타데이터에 전파. 외부 모드가 동일하면 CCR 알림을 건너뛴다.
- **설정 변경**: API 키 헬퍼, AWS/GCP 자격 증명 캐시를 즉시 초기화하고, `settings.env` 변경 시 환경 변수를 재적용한다.

### 2.4 Selectors

순수 함수로 구현된 파생 상태 선택자.

```typescript
// src/state/selectors.ts
function getViewedTeammateTask(appState): InProcessTeammateTaskState | undefined
function getActiveAgentForInput(appState): ActiveAgentForInput
// ActiveAgentForInput = { type: 'leader' } | { type: 'viewed', task } | { type: 'named_agent', task }
```

입력 라우팅을 위한 discriminated union 패턴: 사용자 입력이 리더 에이전트, 보고 있는 팀원 에이전트, 또는 명명된 에이전트 중 어디로 향해야 하는지를 결정한다.

---

## 3. 메모리 시스템

### 3.1 메모리 유형 분류

메모리는 4가지 폐쇄형 분류 체계를 따른다. 현재 프로젝트 상태에서 파생 가능한 정보(코드 패턴, 아키텍처, git 히스토리)는 명시적으로 배제된다.

```mermaid
graph LR
    subgraph Types["메모리 유형"]
        U["user<br/>사용자 역할, 목표, 선호도"]
        F["feedback<br/>작업 방식 교정 및 확인"]
        P["project<br/>진행 중인 작업, 목표, 사건"]
        R["reference<br/>외부 시스템 포인터"]
    end

    subgraph Scope["저장 범위 (팀 메모리 활성 시)"]
        PR1["항상 private"]
        PR2["기본 private<br/>(프로젝트 컨벤션이면 team)"]
        PR3["team 편향"]
        PR4["보통 team"]
    end

    U --> PR1
    F --> PR2
    P --> PR3
    R --> PR4
```

각 유형의 본문 구조:
- **feedback/project**: 규칙/사실 + `**Why:**` (이유) + `**How to apply:**` (적용 방법). 이유를 기록해야 엣지 케이스 판단이 가능하다.
- 상대 날짜는 절대 날짜로 변환하여 저장 ("목요일" -> "2026-03-05").

### 3.2 경로 해석

메모리 디렉토리 경로의 결정 우선순위:

```mermaid
flowchart TD
    A["getAutoMemPath()"] --> B{"CLAUDE_COWORK_MEMORY_PATH_OVERRIDE?"}
    B -->|설정됨| C["환경변수 값 사용<br/>(Cowork 전용)"]
    B -->|없음| D{"settings.json autoMemoryDirectory?"}
    D -->|설정됨| E["설정값 사용<br/>(~/ 확장 지원)"]
    D -->|없음| F["기본 경로 계산"]
    F --> G["~/.claude/projects/{sanitized-git-root}/memory/"]

    C --> H["validateMemoryPath()"]
    E --> H
    H --> I{"보안 검증"}
    I -->|통과| J["정규화된 경로 반환"]
    I -->|실패| K["undefined 반환 -> 기본 경로 폴백"]
```

**경로 보안 검증** (`validateMemoryPath`):
- 상대 경로 거부 (`!isAbsolute`)
- 루트/근루트 경로 거부 (길이 < 3)
- Windows 드라이브 루트 거부 (`C:` 패턴)
- UNC 경로 거부 (`\\server\share`)
- null 바이트 거부 (syscall 절단 방지)
- `~` 단독 확장 거부 (홈 디렉토리 전체 매칭 방지)

**보안 정책**: `projectSettings`(.claude/settings.json)에서의 `autoMemoryDirectory` 설정은 의도적으로 차단된다. 악성 저장소가 `autoMemoryDirectory: "~/.ssh"`를 설정하여 민감한 디렉토리에 쓰기 접근 권한을 획득하는 것을 방지한다.

**메모이제이션**: `getAutoMemPath()`는 `memoize()`로 캐싱된다. 렌더링 경로의 호출자(`collapseReadSearchGroups` -> `isAutoManagedMemoryFile`)가 매 도구 사용 메시지, 매 Messages 리렌더링마다 호출하기 때문이다. 캐시 미스 시 `getSettingsForSource` x 4 -> `parseSettingsFile`(realpathSync + readFileSync)의 비용이 발생한다.

### 3.3 MEMORY.md 진입점

각 메모리 디렉토리의 인덱스 파일이다. 메모리 자체가 아닌 메모리 파일들로의 포인터를 담는다.

| 제약 | 값 | 목적 |
|------|---|------|
| 최대 줄 수 | 200줄 | `MAX_ENTRYPOINT_LINES` |
| 최대 바이트 | 25KB | `MAX_ENTRYPOINT_BYTES` |
| 각 엔트리 | ~150자 이하, 한 줄 | `- [Title](file.md) -- one-line hook` |
| 프론트매터 | 없음 | 인덱스 전용 |

`truncateEntrypointContent()`의 절단 전략:
1. 줄 수 절단 우선 (자연스러운 경계)
2. 바이트 절단은 마지막 줄바꿈 위치에서 수행 (줄 중간 절단 방지)
3. 절단 원인 표시: 줄 수 초과, 바이트 초과, 또는 양쪽 모두

### 3.4 scanMemoryFiles()

메모리 디렉토리를 스캔하여 파일 헤더 목록을 반환한다.

```typescript
// src/memdir/memoryScan.ts
type MemoryHeader = {
  filename: string
  filePath: string
  mtimeMs: number
  description: string | null
  type: MemoryType | undefined
}

async function scanMemoryFiles(memoryDir: string, signal: AbortSignal): Promise<MemoryHeader[]>
```

동작 방식:
- `readdir(memoryDir, { recursive: true })`로 `.md` 파일 수집 (MEMORY.md 제외)
- 각 파일의 첫 **30줄**(FRONTMATTER_MAX_LINES)만 읽어 프론트매터 파싱
- `readFileInRange()`가 내부적으로 stat을 수행하여 `mtimeMs` 반환
- **mtime 내림차순 정렬** 후 최대 **200개**(MAX_MEMORY_FILES) 캡

단일 패스 최적화: 별도의 stat 라운드 없이 read-then-sort 방식. N <= 200인 일반적 경우에서 시스템콜을 절반으로 줄인다.

### 3.5 findRelevantMemories()

사용자 쿼리와 관련된 메모리 파일을 Sonnet 모델로 선택한다.

```mermaid
sequenceDiagram
    participant User as "사용자 쿼리"
    participant Scan as "scanMemoryFiles()"
    participant Filter as "alreadySurfaced 필터"
    participant Sonnet as "Sonnet sideQuery"
    participant Result as "RelevantMemory[]"

    User->>Scan: 메모리 디렉토리 스캔
    Scan->>Filter: 이전 턴에서 노출된 파일 제외
    Filter->>Sonnet: 쿼리 + 메모리 매니페스트 전송
    Note right of Sonnet: JSON 스키마 출력<br/>selected_memories: string[]<br/>최대 5개 선택
    Sonnet->>Result: 선택된 파일 경로 + mtime 반환
```

선택 시스템 프롬프트의 핵심 지시:
- 확실히 유용할 메모리만 선택 (불확실하면 제외)
- 최근 사용된 도구의 API 참조 문서는 제외 (이미 사용 중이므로 노이즈)
- 단, 해당 도구의 경고/주의사항/알려진 이슈는 선택 (활발한 사용 중일 때 가장 중요)
- 유용한 메모리가 없으면 빈 리스트 반환 허용

`alreadySurfaced` 매개변수: 이전 턴에서 이미 노출된 메모리 경로를 Sonnet 호출 전에 필터링하여, 5개 슬롯 예산을 새로운 후보에 사용한다.

### 3.6 자동 메모리 추출 (Auto-Extraction)

턴 종료 시 포크된 에이전트가 대화 내용에서 메모리를 자동 추출한다.

```mermaid
flowchart TD
    A["메인 에이전트 턴 종료"] --> B{"feature('EXTRACT_MEMORIES') &&<br/>isExtractModeActive()?"}
    B -->|No| Z["스킵"]
    B -->|Yes| C{"메인 에이전트가<br/>이미 메모리에 썼나?"}
    C -->|Yes| D["해당 범위 스킵"]
    C -->|No| E["포크된 에이전트 실행"]

    E --> F["프롬프트 캐시 공유"]
    F --> G{"도구 권한"}
    G --> H["Read/Grep/Glob: 무제한"]
    G --> I["Write/Edit: 메모리 디렉토리만"]
```

핵심 설계:
- **프롬프트 캐시 공유**: 포크된 에이전트가 메인 에이전트의 캐시를 공유하여 추가 API 비용을 최소화한다.
- **도구 제한**: 읽기 도구(Read, Grep, Glob)는 무제한이지만, 쓰기 도구(Write, Edit)는 메모리 디렉토리로만 제한된다.
- **중복 방지**: 메인 에이전트가 이미 메모리에 쓴 경우 해당 범위를 스킵한다.
- **비인터랙티브 세션**: `isExtractModeActive()`는 기본적으로 비인터랙티브 세션에서 비활성이지만, `tengu_slate_thimble` 피처 게이트로 활성화 가능하다.

### 3.7 메모리 신선도 (Staleness)

```typescript
// src/memdir/memoryAge.ts
function memoryAgeDays(mtimeMs: number): number    // 0=오늘, 1=어제, 2+=이전
function memoryAge(mtimeMs: number): string         // "today", "yesterday", "47 days ago"
function memoryFreshnessText(mtimeMs: number): string  // 2일 이상이면 경고 텍스트
function memoryFreshnessNote(mtimeMs: number): string  // <system-reminder> 래핑
```

모델은 날짜 산술에 약하므로, 원시 ISO 타임스탬프 대신 "47 days ago" 형태의 상대 표현을 제공한다. 2일 이상 된 메모리에는 "이 메모리는 시점 관찰이며 현재 상태가 아닙니다" 경고가 첨부된다.

**신뢰 기반 회상 가이드라인**: 메모리가 특정 함수, 파일, 플래그를 언급하면 이는 "작성 시점에 존재했다"는 주장이다. 추천 전에 파일 존재 확인(파일 경로) 또는 grep(함수/플래그)으로 검증해야 한다.

---

## 4. 팀 메모리 동기화

### 4.1 경로 구조

```
~/.claude/projects/{sanitized-git-root}/memory/
  MEMORY.md                  # 개인 메모리 인덱스
  user_role.md               # 개인 메모리 파일
  feedback_testing.md
  team/                      # 팀 메모리 하위 디렉토리
    MEMORY.md                # 팀 메모리 인덱스
    project_freeze.md        # 팀 메모리 파일
    reference_linear.md
```

팀 메모리는 auto memory 디렉토리의 `team/` 하위에 위치한다. `isTeamMemoryEnabled()`는 반드시 `isAutoMemoryEnabled()` 검사를 포함한다.

### 4.2 동기화 프로토콜

```mermaid
sequenceDiagram
    participant Client as "Claude Code"
    participant Server as "팀 동기화 서버"

    Note over Client,Server: Pull (세션 시작)
    Client->>Server: GET /memories?repo={hash}
    Server-->>Client: { key: content, ... } + ETag
    Note right of Client: 서버 승리: 키별 서버 값 우선

    Note over Client,Server: Push (쓰기 후)
    Client->>Client: 로컬 변경 델타 계산
    Client->>Client: 비밀 스캐너 실행<br/>(gitleaks 패턴)
    Client->>Server: PUT /memories<br/>If-Match: {etag}<br/>Content-Length <= 200KB
    Server-->>Client: 200 OK / 412 Conflict

    Note over Client,Server: 충돌 처리
    alt ETag 불일치
        Server-->>Client: 412 Precondition Failed
        Client->>Server: GET (재동기화)
        Client->>Client: 서버 값으로 병합
        Client->>Server: PUT (재시도)
    end
```

핵심 정책:
- **저장소 식별**: git remote URL의 해시로 저장소 식별
- **인증**: OAuth 기반 인증
- **충돌 해결**: ETag 기반. 서버 승리 정책 (per-key)
- **크기 제한**: PUT당 200KB, 파일당 250KB
- **비밀 스캐닝**: gitleaks 패턴으로 API 키, 자격 증명 등을 사전 검출

### 4.3 경로 보안 (팀 메모리)

팀 메모리 경로에 대한 다중 계층 보안:

```mermaid
flowchart TD
    A["validateTeamMemKey(relativeKey)"] --> B["sanitizePathKey()"]
    B --> C{"null 바이트?<br/>URL 인코딩 순회?<br/>유니코드 정규화 공격?<br/>백슬래시?<br/>절대 경로?"}
    C -->|위반| D["PathTraversalError"]
    C -->|통과| E["1차: path.resolve() + 문자열 포함 검사"]
    E --> F{"resolvedPath.startsWith(teamDir)?"}
    F -->|No| D
    F -->|Yes| G["2차: realpathDeepestExisting()"]
    G --> H{"실제 경로가 실제 teamDir 내?"}
    H -->|No| D
    H -->|Yes| I["검증 완료"]
```

`realpathDeepestExisting()`는 파일이 아직 존재하지 않아도 가장 깊은 기존 조상까지 realpath를 수행한 뒤, 남은 경로를 다시 결합한다. 이는 `path.resolve()`만으로는 감지할 수 없는 심볼릭 링크 기반 탈출을 방어한다.

특수 처리:
- **댕글링 심볼릭 링크**: ENOENT에서 lstat으로 구분. 대상이 없는 심볼릭 링크는 `PathTraversalError`
- **심볼릭 링크 루프**: ELOOP 감지 시 즉시 거부
- **EACCES/EIO**: 포함 관계를 검증할 수 없으므로 fail-closed (거부)

---

## 5. 세션 히스토리

### 5.1 저장소 구조

```
~/.claude/history.jsonl     # 전역 JSONL 파일 (모든 프로젝트 공유)
```

```typescript
type LogEntry = {
  display: string                              // 표시 텍스트
  pastedContents: Record<number, StoredPastedContent>  // 붙여넣기 콘텐츠
  timestamp: number
  project: string                              // 프로젝트 루트 경로
  sessionId?: string
}
```

### 5.2 붙여넣기 콘텐츠 관리

```mermaid
flowchart TD
    A["addToHistory(entry)"] --> B{"이미지?"}
    B -->|Yes| C["건너뜀<br/>(image-cache에 별도 저장)"]
    B -->|No| D{"콘텐츠 크기?"}
    D -->|"1024바이트 이하"| E["인라인 저장<br/>(content 필드)"]
    D -->|"1024바이트 초과"| F["해시 저장<br/>(contentHash 필드)"]
    F --> G["storePastedText(hash, content)<br/>(fire-and-forget)"]
```

읽기 시 `resolveStoredPastedContent()`가 인라인 콘텐츠와 해시 참조를 투명하게 처리한다.

### 5.3 세션 우선순위 히스토리

`getHistory()`는 현재 세션의 항목을 먼저 yield한 후 다른 세션의 항목을 yield한다.

```mermaid
flowchart LR
    A["makeLogEntryReader()"] --> B["pendingEntries[]<br/>(아직 flush 안 됨)"]
    B --> C["history.jsonl<br/>(readLinesReverse)"]
    C --> D["getHistory()"]
    D --> E["현재 세션 항목<br/>(먼저 yield)"]
    D --> F["다른 세션 항목<br/>(나중에 yield)"]
    E --> G["최대 100개"]
    F --> G
```

이 설계로 동시 실행 세션의 히스토리가 서로 섞이지 않는다. Up-arrow 히스토리에서 현재 세션의 명령어가 항상 먼저 나타난다.

### 5.4 flush 메커니즘

```mermaid
sequenceDiagram
    participant Add as "addToHistory()"
    participant Buf as "pendingEntries[]"
    participant Flush as "flushPromptHistory()"
    participant Lock as "lockfile"
    participant Disk as "history.jsonl"

    Add->>Buf: push(logEntry)
    Add->>Flush: 비동기 트리거
    Flush->>Lock: 파일 잠금 획득
    Lock->>Disk: appendFile(jsonLines)
    Lock->>Lock: 잠금 해제

    Note over Flush: 실패 시 500ms 후 재시도<br/>(최대 5회)
    Note over Add: registerCleanup으로<br/>프로세스 종료 시 최종 flush
```

### 5.5 히스토리 취소

`removeLastFromHistory()`는 Esc로 대화를 되감을 때 호출된다.

- **빠른 경로**: `pendingEntries`에서 제거 (아직 디스크에 flush되지 않은 경우)
- **느린 경로**: 이미 flush된 경우 `skippedTimestamps` Set에 추가하여 읽기 시 건너뜀
- 원샷: `lastAddedEntry`를 초기화하여 두 번째 호출은 no-op

---

## 6. 컨텍스트 수집

### 6.1 시스템 컨텍스트

`getSystemContext()`는 세션 당 한 번 수집되어 메모이즈된다.

```typescript
// src/context.ts
const getSystemContext = memoize(async () => {
  // CCR이나 git 비활성 시 건너뜀
  const gitStatus = await getGitStatus()
  const injection = getSystemPromptInjection()  // 캐시 브레이커 (ant 전용)
  return { gitStatus, cacheBreaker }
})
```

Git 상태 스냅샷에 포함되는 정보:
- 현재 브랜치
- 메인 브랜치 (PR 대상)
- Git 사용자명
- `git status --short` (최대 2000자)
- `git log --oneline -n 5` (최근 5개 커밋)

### 6.2 사용자 컨텍스트

`getUserContext()`는 CLAUDE.md 파일들과 메모리 파일을 수집한다.

```mermaid
flowchart TD
    A["getUserContext()"] --> B{"CLAUDE.md 비활성?"}
    B -->|"CLAUDE_CODE_DISABLE_CLAUDE_MDS<br/>또는 --bare (추가 디렉토리 없음)"| C["null"]
    B -->|활성| D["getMemoryFiles()"]
    D --> E["filterInjectedMemoryFiles()"]
    E --> F["getClaudeMds(filteredMemory)"]
    F --> G["setCachedClaudeMdContent()<br/>(yoloClassifier용 캐시)"]

    A --> H["currentDate 포함"]
```

CLAUDE.md 검색 경로: 현재 작업 디렉토리부터 홈 디렉토리까지의 모든 상위 디렉토리를 순회하며 `.claude/CLAUDE.md` 파일을 탐색한다.

### 6.3 메모리 프롬프트

`loadMemoryPrompt()`는 메모리 시스템의 활성 상태에 따라 분기한다.

```mermaid
flowchart TD
    A["loadMemoryPrompt()"] --> B{"KAIROS &&<br/>autoEnabled &&<br/>kairosActive?"}
    B -->|Yes| C["buildAssistantDailyLogPrompt()<br/>(일별 로그 모드)"]
    B -->|No| D{"TEAMMEM &&<br/>isTeamMemoryEnabled()?"}
    D -->|Yes| E["buildCombinedMemoryPrompt()<br/>(개인 + 팀 합산)"]
    D -->|No| F{"autoEnabled?"}
    F -->|Yes| G["buildMemoryLines()<br/>(개인 메모리만)"]
    F -->|No| H["null 반환<br/>(메모리 비활성)"]
```

어시스턴트 모드(KAIROS)에서는 일별 로그 파일(`memory/logs/YYYY/MM/YYYY-MM-DD.md`)에 append-only로 기록하고, MEMORY.md는 별도의 야간 `/dream` 스킬이 정리한다.

---

## 7. 설정 스키마 및 마이그레이션

### 7.1 설정 스키마

설정은 Zod v4 스키마로 정의되며, `.passthrough()`로 전방 호환성을 확보한다.

```typescript
// src/utils/settings/types.ts
const SettingsJsonSchema = z.object({
  permissions: PermissionsSchema(),
  env: EnvironmentVariablesSchema(),
  hooks: HooksSchema(),
  model: z.string().optional(),
  autoMemoryEnabled: z.boolean().optional(),
  autoMemoryDirectory: z.string().optional(),
  // ... 기타 필드
}).passthrough()
```

`.passthrough()`의 역할: 스키마에 정의되지 않은 필드를 유지하여, 신버전 CLI가 생성한 설정을 구버전 CLI가 읽어도 알 수 없는 필드가 삭제되지 않는다.

### 7.2 마이그레이션 목록

```
src/migrations/
  migrateBypassPermissionsAcceptedToSettings.ts   # globalConfig -> settings.json
  migrateAutoUpdatesToSettings.ts                 # 자동 업데이트 설정 이전
  migrateEnableAllProjectMcpServersToSettings.ts  # MCP 서버 설정 이전
  migrateFennecToOpus.ts                          # fennec -> opus 모델명 변경
  migrateLegacyOpusToCurrent.ts                   # 레거시 opus -> 현재 opus
  migrateOpusToOpus1m.ts                          # opus -> opus[1m]
  migrateSonnet1mToSonnet45.ts                    # sonnet[1m] -> sonnet-4-5
  migrateSonnet45ToSonnet46.ts                    # sonnet-4-5 -> sonnet-4-6
  migrateReplBridgeEnabledToRemoteControlAtStartup.ts  # 브릿지 설정 이전
  resetAutoModeOptInForDefaultOffer.ts            # 자동 모드 옵트인 초기화
  resetProToOpusDefault.ts                        # Pro -> Opus 기본값 초기화
```

마이그레이션 패턴:
- **멱등성**: 대부분의 마이그레이션은 조건 검사 후 실행하여 반복 적용이 안전하다.
- **소스 제한**: 모델 마이그레이션은 `userSettings`만 대상으로 한다. project/local/policy 설정은 건드리지 않는다. 병합된 설정을 읽으면 무한 재실행 + 전역 설정으로의 무단 승격이 발생한다.
- **ant 전용 게이트**: `migrateFennecToOpus()`처럼 특정 사용자 유형에서만 실행되는 마이그레이션이 있다.

---

## 8. 자동 메모리 활성화 판단

```mermaid
flowchart TD
    A["isAutoMemoryEnabled()"] --> B{"CLAUDE_CODE_DISABLE_AUTO_MEMORY<br/>=== 1/true?"}
    B -->|Yes| C["false"]
    B -->|No| D{"=== 0/false?"}
    D -->|Yes| E["true"]
    D -->|미설정| F{"--bare 모드?"}
    F -->|Yes| C
    F -->|No| G{"CCR 원격 &&<br/>REMOTE_MEMORY_DIR 미설정?"}
    G -->|Yes| C
    G -->|No| H{"settings.autoMemoryEnabled?"}
    H -->|false| C
    H -->|true/미설정| E
```

이 판단 결과는 메모리 프롬프트 로딩, 자동 추출 에이전트, /remember 스킬, /dream 스킬, 팀 동기화 등 모든 메모리 관련 기능의 게이트가 된다.

---

## 9. 주요 설계 원칙

1. **단일 진실 원천**: AppState가 모든 런타임 상태의 단일 진실 원천이다. `onChangeAppState()`가 모든 변경 경로를 잡아내어 외부 시스템(CCR, SDK)과의 동기화를 보장한다.

2. **메모리의 4유형 폐쇄 분류**: 파생 가능한 정보(코드, git 히스토리, CLAUDE.md)를 명시적으로 배제하여, 메모리에는 프로젝트 상태에서 추론 불가능한 정보만 저장한다.

3. **프론트매터 기반 지연 로딩**: 스킬과 메모리 모두 첫 30줄 프론트매터만 사전 읽기하고, 전체 콘텐츠는 필요 시점에 로드한다.

4. **서버 승리 병합**: 팀 메모리 동기화에서 키별 서버 값이 우선한다. 클라이언트 측 변경은 델타 업로드로 전송되며, ETag 충돌 시 서버 재동기화 후 재시도한다.

5. **다중 계층 경로 보안**: 문자열 검증 -> path.resolve() 포함 검사 -> realpath 심볼릭 링크 해석의 3단계 방어. 각 계층은 이전 계층이 놓칠 수 있는 공격 벡터를 잡아낸다.

6. **비밀 분리**: 히스토리의 큰 붙여넣기는 해시 기반 외부 저장소에 분리 저장하고, 팀 메모리 push 전에는 gitleaks 패턴 스캐너가 비밀을 사전 검출한다.
