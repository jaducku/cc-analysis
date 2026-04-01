# Claude Code CLI 프로젝트 개요

## 프로젝트 개요

Claude Code는 Anthropic의 공식 CLI(Command-Line Interface) 도구로, 터미널 환경에서 Claude AI와 직접 상호작용하여 소프트웨어 엔지니어링 작업을 수행할 수 있는 에이전틱 코딩 어시스턴트다. 사용자는 자연어 프롬프트를 통해 코드 작성, 파일 편집, bash 명령 실행, 코드 검색, 웹 탐색, 백그라운드 에이전트 생성 등 폭넓은 개발 워크플로를 CLI 내에서 수행할 수 있다.

**유출 경위:** 2026-03-31, npm 레지스트리에 배포된 `@anthropic-ai/claude-code` 패키지의 `.map` (source map) 파일에서 전체 TypeScript 소스가 유출되었다. 빌드 과정에서 source map 파일이 제거되지 않은 채 npm에 퍼블리싱되었으며, 이를 통해 원본 소스 코드 전체를 복원할 수 있었다.

---

## 규모

| 항목 | 수치 |
|------|------|
| 총 파일 수 | **1,902개** |
| 총 디렉토리 수 | **301개** |
| 총 코드 라인 수 | **512,685줄** |
| 언어 | TypeScript / TSX / JS (100%) |

---

## 기술 스택

| 카테고리 | 기술 | 설명 |
|----------|------|------|
| **Runtime** | Bun | 고성능 JavaScript/TypeScript 런타임. `bun:bundle`의 `feature()` 플래그로 빌드 타임 DCE(Dead Code Elimination) 수행 |
| **Language** | TypeScript (strict) | Zod v4 기반 스키마 검증, strict 모드 전역 적용 |
| **Terminal UI** | React + Ink | CLI를 위한 React 렌더러. React Compiler Runtime(`react/compiler-runtime`) 적용 |
| **CLI Parsing** | Commander.js (`@commander-js/extra-typings`) | 타입 안전 CLI 인자 파싱 |
| **Schema Validation** | Zod v4 | `zod/v4` import 경로 사용, 도구 입력/설정 스키마 전반에 적용 |
| **Code Search** | ripgrep | `GrepTool`을 통한 코드베이스 전문 검색 |
| **프로토콜** | MCP SDK, LSP | Model Context Protocol (도구 확장), Language Server Protocol (코드 인텔리전스) |
| **API** | Anthropic SDK (`@anthropic-ai/sdk`) | Beta Messages API, 스트리밍, 확장 사고(Extended Thinking) 지원 |
| **Telemetry** | OpenTelemetry + gRPC | `@opentelemetry/api`, `@opentelemetry/sdk-metrics`, `@grpc/grpc-js`를 통한 원격 측정 |
| **Feature Flags** | GrowthBook | 기능 플래그 기반 점진적 배포, A/B 테스트 |
| **인증** | OAuth 2.0, JWT, macOS Keychain | `services/oauth/`의 OAuth 플로, `utils/secureStorage/`의 macOS Keychain 기반 보안 저장소 |
| **상태 관리** | 커스텀 Store (React Context) | `state/AppState.tsx`의 `AppStateProvider` + `onChangeAppState` 패턴 |
| **빌드 최적화** | `bun:bundle` feature flags | `feature('COORDINATOR_MODE')`, `feature('KAIROS')` 등 조건부 import로 빌드 사이즈 최적화 |

---

## 전체 아키텍처

```mermaid
graph TB
    subgraph Entrypoints["진입점 (Entrypoints)"]
        CLI["cli.tsx<br/>CLI 부트스트랩"]
        MCP_EP["mcp.ts<br/>MCP 서버 모드"]
        SDK["sdk/<br/>Agent SDK 모드"]
    end

    subgraph Bootstrap["부트스트랩"]
        INIT["init.ts<br/>초기화"]
        STATE["bootstrap/state.ts<br/>전역 상태"]
        MAIN["main.tsx<br/>CLI 메인 진입점<br/>(4,683줄)"]
    end

    subgraph Core["핵심 런타임"]
        QUERY["query.ts<br/>메인 루프 (1,729줄)"]
        QE["QueryEngine.ts<br/>비대화형 실행"]
        TOOL["Tool.ts<br/>도구 타입 정의"]
        TOOLS["tools.ts<br/>도구 레지스트리"]
        CMDS["commands.ts<br/>슬래시 명령 레지스트리"]
    end

    subgraph UI["터미널 UI"]
        INK["ink/<br/>커스텀 Ink 포크 (96파일)"]
        SCREENS["screens/REPL.tsx<br/>대화형 REPL"]
        COMP["components/<br/>UI 컴포넌트 (389파일)"]
        HOOKS["hooks/<br/>React 훅 (104파일)"]
    end

    subgraph Services["서비스 레이어"]
        API["services/api/<br/>Anthropic API 클라이언트"]
        MCP_SVC["services/mcp/<br/>MCP 프로토콜"]
        LSP_SVC["services/lsp/<br/>LSP 클라이언트"]
        ANALYTICS["services/analytics/<br/>GrowthBook + 텔레메트리"]
        COMPACT["services/compact/<br/>컨텍스트 압축"]
        OAUTH["services/oauth/<br/>OAuth 2.0 인증"]
        PLUGINS["services/plugins/<br/>플러그인 관리"]
    end

    subgraph ToolSystem["도구 시스템 (184파일)"]
        BASH["BashTool"]
        EDIT["FileEditTool"]
        READ["FileReadTool"]
        WRITE["FileWriteTool"]
        GREP["GrepTool"]
        GLOB["GlobTool"]
        AGENT["AgentTool<br/>(서브에이전트)"]
        SKILL["SkillTool"]
        TASK["Task*Tool<br/>(백그라운드 태스크)"]
        WEB["WebFetch/SearchTool"]
    end

    subgraph Infra["인프라"]
        BRIDGE["bridge/<br/>원격 세션 브릿지"]
        PERM["utils/permissions/<br/>권한 시스템"]
        SECURE["utils/secureStorage/<br/>보안 저장소"]
        TELE["utils/telemetry/<br/>분산 추적"]
    end

    CLI --> MAIN
    MCP_EP --> MCP_SVC
    SDK --> QE

    MAIN --> INIT
    MAIN --> STATE
    MAIN --> SCREENS
    MAIN --> CMDS
    MAIN --> TOOLS

    SCREENS --> QUERY
    SCREENS --> COMP
    SCREENS --> HOOKS
    COMP --> INK

    QUERY --> API
    QUERY --> TOOL
    QUERY --> COMPACT
    QUERY --> PERM

    TOOLS --> BASH
    TOOLS --> EDIT
    TOOLS --> READ
    TOOLS --> WRITE
    TOOLS --> GREP
    TOOLS --> GLOB
    TOOLS --> AGENT
    TOOLS --> SKILL
    TOOLS --> TASK
    TOOLS --> WEB

    AGENT --> QUERY
    API --> ANALYTICS
    API --> TELE
    MAIN --> BRIDGE
    MAIN --> OAUTH
    MAIN --> SECURE
```

---

## 요청-응답 생명주기

```mermaid
sequenceDiagram
    participant User as 사용자
    participant REPL as REPL.tsx
    participant Query as query.ts
    participant API as Anthropic API
    participant Tool as 도구 시스템
    participant Perm as 권한 시스템

    User->>REPL: 프롬프트 입력
    REPL->>Query: query() 호출
    Query->>Query: 시스템 프롬프트 구성
    Query->>Query: 메시지 정규화 (normalizeMessagesForAPI)
    Query->>API: Beta Messages API 스트리밍 요청

    loop 스트리밍 응답
        API-->>Query: content_block_delta (텍스트/사고)
        API-->>Query: content_block_start (tool_use)

        alt 도구 호출 발생
            Query->>Perm: canUseTool() 권한 검사
            alt 권한 승인
                Perm-->>Query: 승인
                Query->>Tool: 도구 실행
                Tool-->>Query: 실행 결과
            else 권한 거부
                Perm-->>Query: 거부
                Query-->>Query: 거부 메시지 생성
            end
            Query->>API: tool_result와 함께 연속 요청
        end
    end

    API-->>Query: message_stop (end_turn)
    Query-->>REPL: 최종 응답
    REPL-->>User: 렌더링된 출력

    opt 자동 압축 트리거
        Query->>Query: 토큰 사용량 검사
        Query->>API: 컨텍스트 압축 요청
    end
```

---

## 디렉토리 구조

아래는 `src/` 하위 전체 디렉토리의 파일 수 및 코드 라인 수다.

### 최상위 디렉토리

| 디렉토리 | 파일 수 | 라인 수 | 역할 |
|----------|---------|---------|------|
| `utils/` | 564 | 180,472 | 공통 유틸리티 (권한, 보안, bash 파싱, git, 모델, 플러그인 등) |
| `components/` | 389 | 81,546 | React/Ink 기반 터미널 UI 컴포넌트 |
| `services/` | 130 | 53,680 | 외부 서비스 통합 (API, MCP, LSP, OAuth, 분석, 압축) |
| `tools/` | 184 | 50,828 | 에이전트 도구 구현 (Bash, FileEdit, Grep, Agent 등) |
| `commands/` | 207 | 26,449 | 슬래시 명령어 (`/commit`, `/review`, `/mcp` 등) |
| `ink/` | 96 | 19,842 | Ink(터미널 React 렌더러) 커스텀 포크 |
| `hooks/` | 104 | 19,204 | React 커스텀 훅 |
| `bridge/` | 31 | 12,613 | 원격 세션(Claude Code Remote) 브릿지 |
| `cli/` | 19 | 12,353 | CLI 인자 파싱 및 서브커맨드 |
| `screens/` | 3 | 5,977 | 전체 화면 컴포넌트 (REPL, Doctor, Resume) |
| `entrypoints/` | 8 | 4,051 | 진입점 (CLI, MCP, SDK) |
| `native-ts/` | 4 | 4,081 | 네이티브 TypeScript 유틸리티 |
| `skills/` | 20 | 4,066 | 스킬 시스템 (번들 스킬, 스킬 로딩) |
| `types/` | 11 | 3,446 | 공유 타입 정의 |
| `tasks/` | 12 | 3,286 | 백그라운드 태스크 (Dream, InProcessTeammate, LocalAgent 등) |
| `keybindings/` | 14 | 3,159 | 키바인딩 시스템 |
| `constants/` | 21 | 2,648 | 상수 (프롬프트, 도구 한도, OAuth, 시스템 등) |
| `memdir/` | 8 | 1,736 | 메모리 디렉토리 (CLAUDE.md 기반 영구 메모리) |
| `bootstrap/` | 1 | 1,758 | 부트스트랩 전역 상태 |
| `vim/` | 5 | 1,513 | Vim 모드 지원 |
| `buddy/` | 6 | 1,298 | 컴패니언 스프라이트 (Bramble) |
| `state/` | 6 | 1,190 | 앱 상태 관리 (AppState, Store) |
| `remote/` | 4 | 1,127 | 원격 세션 관리 |
| `context/` | 9 | 1,004 | React Context (알림, 통계, FPS) |
| `upstreamproxy/` | 2 | 740 | 업스트림 프록시 설정 |
| `query/` | 4 | 652 | 쿼리 설정 (토큰 버짓, 의존성, 중단 훅) |
| `migrations/` | 11 | 603 | 설정 마이그레이션 |
| `coordinator/` | 1 | 369 | 코디네이터 모드 (멀티 에이전트 오케스트레이션) |
| `server/` | 3 | 358 | 내장 서버 |
| `schemas/` | 1 | 222 | Hooks 스키마 |
| `plugins/` | 2 | 182 | 플러그인 초기화 |
| `outputStyles/` | 1 | 98 | 출력 스타일 설정 |
| `assistant/` | 1 | 87 | Kairos 어시스턴트 모드 |
| `voice/` | 1 | 54 | 음성 모드 활성화 플래그 |
| `moreright/` | 1 | 25 | 라이선스/권한 유틸리티 |

### 최상위 파일 (src/)

| 파일 | 라인 수 | 역할 |
|------|---------|------|
| `main.tsx` | 4,683 | CLI 메인 진입점. Commander.js 설정, 초기화, REPL 실행 |
| `query.ts` | 1,729 | API 호출 메인 루프. 스트리밍, 도구 실행, 자동 압축 |
| `QueryEngine.ts` | 1,295 | 비대화형(SDK/print) 쿼리 실행 엔진 |
| `Tool.ts` | 792 | 도구 타입 정의, `ToolUseContext`, 권한 컨텍스트 |
| `commands.ts` | 754 | 슬래시 명령어 레지스트리 및 라우팅 |
| `setup.ts` | 477 | 초기 설정 화면 |
| `history.ts` | 464 | 대화 히스토리 영속화 |
| `tools.ts` | 389 | 도구 인스턴스 레지스트리 (`getTools()`) |
| `cost-tracker.ts` | 323 | API 비용 추적 |
| `context.ts` | 189 | 시스템/유저 컨텍스트 (git 상태, CLAUDE.md) |

### utils/ 주요 하위 디렉토리

| 하위 디렉토리 | 파일 수 | 라인 수 | 역할 |
|---------------|---------|---------|------|
| `utils/plugins/` | 44 | 20,521 | 플러그인 로딩, 검증, 실행, DXT 포맷 |
| `utils/bash/` | 23 | 12,306 | Bash 명령어 파싱 (AST, heredoc, 파이프, 셸 인용) |
| `utils/permissions/` | 24 | 9,409 | 도구 권한 (분류기, 규칙, YOLO 모드, 위험 패턴) |
| `utils/swarm/` | 22 | 7,548 | 에이전트 스웜 (팀메이트, 리더 권한 브릿지) |
| `utils/settings/` | 19 | 4,562 | 설정 관리 (settings.json, MDM, 검증) |
| `utils/telemetry/` | 9 | 4,044 | 분산 추적, BigQuery 내보내기, Perfetto |
| `utils/hooks/` | 17 | 3,721 | 훅 시스템 (pre/post 훅, SSRF 가드) |
| `utils/shell/` | 10 | 3,069 | 셸 감지, 프로파일 로딩 |
| `utils/nativeInstaller/` | 5 | 3,018 | 네이티브 설치 관리자 |
| `utils/model/` | 16 | 2,710 | 모델 설정, 프로바이더, Bedrock/GCP 지원 |
| `utils/computerUse/` | 15 | 2,161 | 컴퓨터 사용 모드 |
| `utils/claudeInChrome/` | 7 | 2,337 | Chrome 확장 연동 |

---

## 핵심 모듈 요약

### 1. 진입점 및 부트스트랩 (`entrypoints/`, `bootstrap/`)

CLI 시작부터 REPL 루프 진입까지의 초기화 흐름을 담당한다. `cli.tsx`가 최초 진입점으로 `--version` 같은 빠른 경로를 처리하고, `main.tsx`에서 Commander.js 기반 인자 파싱, GrowthBook 초기화, MCP 서버 프리페치, OAuth 인증 등을 수행한 뒤 REPL을 실행한다. `bootstrap/state.ts`는 세션 ID, 프로젝트 루트, 텔레메트리 미터 등 전역 싱글턴 상태를 관리한다.

> 상세 문서: `02-entrypoint-lifecycle.md`

### 2. 도구 시스템 (`tools/`, `Tool.ts`, `tools.ts`)

Claude가 사용하는 40개 이상의 도구 정의와 실행 로직이다. 각 도구는 `Tool` 인터페이스를 구현하며, JSON Schema 기반 입력 검증, 권한 검사, 실행, 결과 반환의 표준 생명주기를 따른다. `BashTool`, `FileEditTool`, `GrepTool`, `AgentTool`(서브에이전트), `SkillTool`, `WebFetchTool`, `TaskCreateTool`(백그라운드 태스크) 등이 핵심이다.

> 상세 문서: `04-tool-system.md`

### 3. 쿼리 엔진 및 메인 루프 (`query.ts`, `QueryEngine.ts`)

Anthropic API와의 스트리밍 대화 루프를 관리한다. 시스템 프롬프트 구성, 메시지 정규화, 도구 호출-결과 사이클, 자동 압축(auto-compact), 토큰 예산 관리, 재시도 로직을 포함한다. `query.ts`는 대화형 REPL 모드, `QueryEngine.ts`는 SDK/비대화형 모드를 각각 담당한다.

> 상세 문서: `03-query-engine.md`

### 4. 서비스 레이어 (`services/`)

외부 시스템과의 통합을 캡슐화한다.

- **`api/`**: Anthropic Beta Messages API 클라이언트, 스트리밍, 재시도, 프롬프트 캐시 파손 감지
- **`mcp/`**: Model Context Protocol 클라이언트/서버, 연결 관리, 인증, 채널 허용 목록
- **`lsp/`**: Language Server Protocol 클라이언트, 진단 레지스트리
- **`compact/`**: 컨텍스트 압축 (자동/수동/마이크로 컴팩트)
- **`oauth/`**: OAuth 2.0 인증 플로, PKCE
- **`analytics/`**: GrowthBook 피처 플래그, DataDog, 이벤트 로깅
- **`plugins/`**: 플러그인 설치/관리
- **`SessionMemory/`**: 세션 메모리 영속화
- **`extractMemories/`**: 자동 메모리 추출
- **`tools/`**: 도구 실행 오케스트레이션, 스트리밍 도구 실행기

> 상세 문서: `09-service-layer.md`

### 5. 명령어 시스템 (`commands/`, `commands.ts`)

100개 이상의 슬래시 명령어(`/commit`, `/review`, `/mcp`, `/skills`, `/teleport` 등)를 제공한다. 각 명령어는 `Command` 인터페이스를 구현하며 대화형/비대화형 모드, 인자 파싱, JSX 렌더링을 지원한다.

> 상세 문서: `05-command-system.md`

### 6. 터미널 UI (`ink/`, `components/`, `screens/`, `hooks/`)

Ink(React for CLI)의 커스텀 포크 위에 구축된 터미널 UI 시스템이다. `ink/`는 레이아웃 엔진, 가상 스크롤, ANSI 처리, 이벤트 시스템을 포함하는 완전한 터미널 렌더러다. `components/`는 권한 다이얼로그, diff 뷰어, 프롬프트 입력 등 389개 UI 컴포넌트를 제공하고, `hooks/`는 104개의 커스텀 React 훅을 제공한다.

> 상세 문서: `10-ui-system.md`

### 7. 권한 및 보안 (`utils/permissions/`, `utils/secureStorage/`)

3단계 권한 모드(default/plan/bypass)와 도구별 허용/거부/확인 규칙을 관리한다. Bash 명령어 분류기(`bashClassifier.ts`, `yoloClassifier.ts`)가 위험한 명령 패턴을 감지하고, macOS Keychain 기반 보안 저장소(`secureStorage/`)가 OAuth 토큰과 API 키를 안전하게 보관한다.

> 상세 문서: `07-permission-security.md`

### 8. MCP 및 LSP 프로토콜 (`services/mcp/`, `services/lsp/`)

Model Context Protocol은 외부 도구 서버 연결을 표준화하고, Language Server Protocol은 코드 인텔리전스(진단, 정의 이동 등)를 제공한다. MCP는 InProcessTransport, SDK Control Transport, OAuth 인증, 채널 허용 목록을 지원한다.

> 상세 문서: `09-service-layer.md`

### 9. 에이전트 스웜 및 태스크 (`utils/swarm/`, `tasks/`, `coordinator/`)

멀티 에이전트 협업 시스템이다. `AgentTool`이 서브에이전트를 생성하고, `coordinator/`가 여러 에이전트를 오케스트레이션하며, `tasks/`가 백그라운드 태스크(DreamTask, InProcessTeammateTask, LocalAgentTask, RemoteAgentTask)를 관리한다. 리더-워커 권한 브릿지를 통해 서브에이전트의 권한 요청을 메인 에이전트로 위임한다.

> 상세 문서: `06-agent-system.md`

### 10. 브릿지 및 원격 세션 (`bridge/`, `remote/`)

Claude Code Remote(CCR) 환경에서의 원격 세션 관리다. WebSocket 기반 세션 연결, JWT 인증, 코드 세션 API, 메시지 브릿지, 권한 콜백 브릿지를 포함한다. `teleport/` 기능으로 로컬-원격 간 세션 이동을 지원한다.

> 상세 문서: `08-bridge-ide.md`

### 11. 컨텍스트 및 메모리 (`context.ts`, `memdir/`, `services/SessionMemory/`)

시스템 프롬프트에 주입되는 컨텍스트(git 상태, CLAUDE.md, 환경 정보)를 구성한다. `memdir/`은 CLAUDE.md 기반 프로젝트 메모리를 관리하고, `SessionMemory/`는 세션 간 메모리를 영속화한다. 자동 메모리 추출(`extractMemories/`)로 대화에서 유용한 정보를 자동 저장한다.

> 상세 문서: `12-state-memory.md`

### 12. 분석 및 텔레메트리 (`services/analytics/`, `utils/telemetry/`)

GrowthBook 피처 플래그, OpenTelemetry 기반 분산 추적, 1P 이벤트 로깅, BigQuery 내보내기, Perfetto 트레이싱, DataDog 연동을 포함한다. 세션 단위 성능 추적과 비용 모니터링을 수행한다.

> 상세 문서: `09-service-layer.md`

### 13. 설정 및 마이그레이션 (`utils/settings/`, `migrations/`)

`settings.json` 기반 사용자/프로젝트 설정 관리, MDM(Mobile Device Management) 지원, 설정 검증, 변경 감지를 담당한다. `migrations/`는 버전 간 설정 마이그레이션(Fennec->Opus, Opus->Opus1M, Sonnet4.5->Sonnet4.6 등)을 수행한다.

> 상세 문서: `02-entrypoint-lifecycle.md`

### 14. 플러그인 및 스킬 (`utils/plugins/`, `services/plugins/`, `skills/`)

확장 가능한 플러그인 시스템과 스킬 시스템이다. DXT(Developer Extension) 포맷 지원, 플러그인 설치/검증/실행, 마켓플레이스 통합, 번들 스킬, 동적 스킬 디렉토리 로딩을 포함한다.

> 상세 문서: `11-plugin-skill.md`

---

## 주요 도구 목록

```mermaid
graph LR
    subgraph FileOps["파일 작업"]
        FR["FileReadTool<br/>파일 읽기"]
        FE["FileEditTool<br/>파일 편집"]
        FW["FileWriteTool<br/>파일 생성"]
        NE["NotebookEditTool<br/>Jupyter 편집"]
    end

    subgraph Search["검색"]
        GREP["GrepTool<br/>ripgrep 검색"]
        GLOB["GlobTool<br/>파일 패턴 매칭"]
        TS["ToolSearchTool<br/>도구 검색"]
    end

    subgraph Execution["실행"]
        BASH2["BashTool<br/>셸 명령 실행"]
        PS["PowerShellTool<br/>Windows 셸"]
        REPL2["REPLTool<br/>REPL 실행"]
    end

    subgraph Agents["에이전트"]
        AGENT2["AgentTool<br/>서브에이전트 생성"]
        SKILL2["SkillTool<br/>스킬 실행"]
        TC["TaskCreateTool<br/>백그라운드 태스크"]
        TM["TeamCreate/DeleteTool<br/>팀메이트 관리"]
        SM["SendMessageTool<br/>에이전트 간 메시지"]
    end

    subgraph Web["웹"]
        WF["WebFetchTool<br/>URL 가져오기"]
        WS["WebSearchTool<br/>웹 검색"]
    end

    subgraph Planning["계획"]
        EP["EnterPlanModeTool<br/>계획 모드 진입"]
        XP["ExitPlanModeTool<br/>계획 모드 종료"]
        EW["EnterWorktreeTool<br/>Worktree 진입"]
        XW["ExitWorktreeTool<br/>Worktree 종료"]
    end

    subgraph MCP_T["MCP"]
        MCPTool["MCPTool<br/>MCP 도구 호출"]
        LMR["ListMcpResourcesTool<br/>MCP 리소스 목록"]
        RMR["ReadMcpResourceTool<br/>MCP 리소스 읽기"]
    end
```

---

## 빌드 타임 Feature Flag 시스템

`bun:bundle`의 `feature()` 함수를 사용하여 빌드 타임에 코드를 제거(DCE)하는 패턴이 광범위하게 사용된다.

```typescript
// 빌드 타임에 feature flag가 false면 전체 블록이 제거됨
const coordinatorModeModule = feature('COORDINATOR_MODE')
  ? require('./coordinator/coordinatorMode.js')
  : null;

const assistantModule = feature('KAIROS')
  ? require('./assistant/index.js')
  : null;

const SleepTool = feature('PROACTIVE') || feature('KAIROS')
  ? require('./tools/SleepTool/SleepTool.js').SleepTool
  : null;

// 내부(ant) 전용 코드는 USER_TYPE 환경 변수로 분기
const REPLTool = process.env.USER_TYPE === 'ant'
  ? require('./tools/REPLTool/REPLTool.js').REPLTool
  : null;
```

확인된 주요 Feature Flag:

| Flag | 용도 |
|------|------|
| `COORDINATOR_MODE` | 멀티 에이전트 코디네이터 모드 |
| `KAIROS` | Kairos 어시스턴트 모드 (항시 대기 모드) |
| `PROACTIVE` | 프로액티브 에이전트 기능 |
| `AGENT_TRIGGERS` | 크론 기반 에이전트 트리거 |
| `AGENT_TRIGGERS_REMOTE` | 원격 에이전트 트리거 |
| `MONITOR_TOOL` | 모니터링 도구 |
| `KAIROS_GITHUB_WEBHOOKS` | GitHub 웹훅 구독 |
| `KAIROS_PUSH_NOTIFICATION` | 푸시 알림 |
| `ABLATION_BASELINE` | 하네스 사이언스 L0 실험 대조군 |
| `DUMP_SYSTEM_PROMPT` | 시스템 프롬프트 덤프 (내부 전용) |
| `REACTIVE_COMPACT` | 리액티브 컴팩트 |
| `CONTEXT_COLLAPSE` | 컨텍스트 접기 |

---

## 시작 최적화 전략

`main.tsx` 파일의 최상단에서 볼 수 있듯이, Claude Code는 시작 시간 최적화에 큰 노력을 기울인다.

```typescript
// 1. 성능 체크포인트를 모듈 평가 전에 기록
import { profileCheckpoint } from './utils/startupProfiler.js';
profileCheckpoint('main_tsx_entry');

// 2. MDM(Mobile Device Management) 설정 읽기를 병렬로 시작
import { startMdmRawRead } from './utils/settings/mdm/rawRead.js';
startMdmRawRead();

// 3. macOS Keychain 읽기를 병렬로 시작 (~65ms 절약)
import { startKeychainPrefetch } from './utils/secureStorage/keychainPrefetch.js';
startKeychainPrefetch();
```

주요 최적화 기법:
- **병렬 프리페치**: MDM 설정, Keychain 토큰, API 프리커넥트, MCP URL을 동시에 시작
- **지연 로딩**: OpenTelemetry (~400KB), gRPC (~700KB)는 텔레메트리 초기화 시점에 동적 import
- **빠른 경로**: `--version`은 모듈 로딩 없이 즉시 응답
- **빌드 타임 DCE**: `feature()` 플래그로 미사용 코드 제거
- **React Compiler Runtime**: 자동 메모이제이션으로 불필요한 리렌더 방지

---

## 문서 구성 안내

본 분석 시리즈는 다음 15개 문서로 구성된다.

| 번호 | 파일명 | 내용 |
|------|--------|------|
| **00** | `00-overview.md` | 프로젝트 개요, 아키텍처, 디렉토리 구조, 기술 스택 (본 문서) |
| **01** | `01-architecture.md` | 전체 아키텍처, 모듈 구조, 데이터 흐름, 핵심 추상화 |
| **02** | `02-entrypoint-lifecycle.md` | 진입점(`cli.tsx`, `main.tsx`), 부트스트랩, 초기화 흐름 |
| **03** | `03-query-engine.md` | 메인 루프(`query.ts`), API 스트리밍, 자동 압축, 토큰 관리 |
| **04** | `04-tool-system.md` | 도구 시스템 아키텍처, Tool 인터페이스, 40+ 도구 구현 상세 |
| **05** | `05-command-system.md` | 슬래시 명령어 시스템, 100+ 명령어 카탈로그 |
| **06** | `06-agent-system.md` | 멀티 에이전트 시스템, 코디네이터, 에이전트 스웜 |
| **07** | `07-permission-security.md` | 권한 시스템, Bash 분류기, 보안 저장소 |
| **08** | `08-bridge-ide.md` | IDE 브릿지, 원격 세션, WebSocket 통신, Teleport |
| **09** | `09-service-layer.md` | 서비스 레이어 (API 클라이언트, MCP, LSP, 압축, 분석) |
| **10** | `10-ui-system.md` | 터미널 UI (커스텀 Ink 포크, 컴포넌트, 가상 스크롤) |
| **11** | `11-plugin-skill.md` | 플러그인 시스템, DXT 포맷, 스킬 시스템 |
| **12** | `12-state-memory.md` | 상태 관리, 영속 메모리, 세션 히스토리 |
| **13** | `13-design-patterns.md` | 설계 패턴, 성능 최적화, 설정 관리 |
| **14** | `14-file-index.md` | 파일 색인 |

---

## 참고 사항

- 본 문서는 `src/` 디렉토리의 실제 소스 코드를 기반으로 작성되었다. `src/`는 GitHub에 포함되지 않으므로 이 문서가 해당 코드의 유일한 참조가 된다.
- 내부(Anthropic) 전용 기능은 `process.env.USER_TYPE === 'ant'` 또는 `feature()` 플래그로 게이팅되어 있으며, 외부 빌드에서는 제거된다.
- React Compiler Runtime(`react/compiler-runtime`)의 `_c()` 함수가 모든 컴포넌트에서 사용되어, source map 복원 코드에는 컴파일러가 생성한 최적화 코드가 포함되어 있다.
- 설정 마이그레이션 파일명(`migrateFennecToOpus.ts`, `migrateSonnet45ToSonnet46.ts` 등)을 통해 모델 코드명과 세대 변화를 추적할 수 있다.
