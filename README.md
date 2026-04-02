# Claude Code — 유출 소스 코드 분석 (2026-03-31)

> **2026년 3월 31일, Anthropic의 Claude Code CLI 전체 소스 코드가 npm 레지스트리의 `.map` 파일을 통해 유출되었다.**

---

## 유출 경위

[Chaofan Shou (@Fried_rice)](https://x.com/Fried_rice)가 최초 발견 후 공개:

> **"Claude code source code has been leaked via a map file in their npm registry!"**
>
> — [@Fried_rice, 2026년 3월 31일](https://x.com/Fried_rice/status/2038894956459290963)

npm 패키지에 포함된 소스맵 파일이 Anthropic R2 스토리지 버킷의 비난독화 TypeScript 소스를 참조하고 있었으며, zip 아카이브 형태로 다운로드 가능했다.

---

## 프로젝트 개요

Claude Code는 Anthropic의 공식 CLI 도구로, 터미널에서 Claude와 직접 상호작용하여 소프트웨어 엔지니어링 작업을 수행한다 — 파일 편집, 명령 실행, 코드 검색, Git 워크플로우 관리 등.

이 저장소에는 유출된 `src/` 디렉토리와 이를 체계적으로 분석한 **15개의 기술 문서**가 포함되어 있다.

| 항목 | 값 |
|---|---|
| **유출일** | 2026-03-31 |
| **언어** | TypeScript (strict) |
| **런타임** | [Bun](https://bun.sh) |
| **터미널 UI** | [React](https://react.dev) + [Ink](https://github.com/vadimdemedes/ink) |
| **규모** | 1,902개 파일 · 301개 디렉토리 · 512,685 라인 |

---

## 기술 스택

| 카테고리 | 기술 |
|---|---|
| 런타임 | [Bun](https://bun.sh) |
| 언어 | TypeScript (strict) |
| 터미널 UI | [React](https://react.dev) + [Ink](https://github.com/vadimdemedes/ink) (React for CLI) |
| CLI 파싱 | [Commander.js](https://github.com/tj/commander.js) (extra-typings) |
| 스키마 검증 | [Zod v4](https://zod.dev) |
| 코드 검색 | [ripgrep](https://github.com/BurntSushi/ripgrep) (GrepTool) |
| 프로토콜 | [MCP SDK](https://modelcontextprotocol.io), LSP |
| API | [Anthropic SDK](https://docs.anthropic.com) |
| 텔레메트리 | OpenTelemetry + gRPC |
| 피처 플래그 | GrowthBook |
| 인증 | OAuth 2.0 (PKCE), JWT, macOS Keychain |
| 빌드 | `bun:bundle` (Feature Flag 기반 Dead Code Elimination) |

---

## 전체 아키텍처

```mermaid
flowchart TB
    subgraph CLI["CLI 계층"]
        MAIN["main.tsx<br/>Commander.js 진입점"]
        CMDS["commands/<br/>100+ 슬래시 명령어"]
        SKILLS["skills/<br/>스킬 시스템"]
    end

    subgraph CORE["코어 런타임"]
        QE["QueryEngine.ts<br/>LLM 쿼리 엔진"]
        QUERY["query.ts<br/>도구 실행 루프"]
        TOOLS["tools/<br/>50+ 도구 구현"]
        PERM["hooks/toolPermission/<br/>권한 시스템"]
    end

    subgraph AGENT["에이전트 시스템"]
        AT["AgentTool<br/>서브에이전트 스폰"]
        COORD["coordinator/<br/>멀티에이전트 오케스트레이션"]
        TEAM["TeamCreate/Delete<br/>스웜 관리"]
        TASK["tasks/<br/>태스크 추적"]
    end

    subgraph UI["UI 계층"]
        COMP["components/<br/>389개 Ink 컴포넌트"]
        INK["ink/<br/>커스텀 React 렌더러"]
        SCREEN["screens/<br/>REPL, Doctor"]
    end

    subgraph SVC["서비스 계층"]
        API["services/api/<br/>Anthropic API 클라이언트"]
        MCP["services/mcp/<br/>MCP 프로토콜"]
        LSP["services/lsp/<br/>LSP 매니저"]
        COMPACT["services/compact/<br/>대화 압축"]
        OAUTH["services/oauth/<br/>OAuth 2.0"]
        ANALYTICS["services/analytics/<br/>GrowthBook"]
    end

    subgraph INFRA["인프라"]
        BRIDGE["bridge/<br/>IDE 통합 브릿지"]
        STATE["state/<br/>AppState 스토어"]
        MEM["memdir/<br/>영속 메모리"]
        UTILS["utils/<br/>564개 유틸리티"]
    end

    MAIN --> QE
    MAIN --> CMDS
    CMDS --> SKILLS
    QE --> QUERY
    QUERY --> TOOLS
    TOOLS --> PERM
    TOOLS --> AT
    AT --> COORD
    AT --> TEAM
    COORD --> TASK
    QE --> API
    API --> MCP
    API --> LSP
    QE --> COMPACT
    MAIN --> OAUTH
    MAIN --> ANALYTICS
    MAIN --> UI
    UI --> INK
    BRIDGE --> QE
    QE --> STATE
    QE --> MEM
```

---

## 요청-응답 생명주기

```mermaid
sequenceDiagram
    participant U as 사용자
    participant R as REPL
    participant Q as QueryEngine
    participant A as Anthropic API
    participant T as Tool System
    participant P as Permission

    U->>R: 프롬프트 입력
    R->>Q: submitMessage
    Q->>A: 스트리밍 API 호출
    A-->>Q: content_block_delta (텍스트)
    A-->>Q: content_block_delta (tool_use)
    Q->>P: checkPermissions
    P-->>Q: allow / deny / ask
    Q->>T: tool.call
    T-->>Q: ToolResult
    Q->>A: tool_result 포함 재호출
    A-->>Q: 최종 응답
    Q-->>R: 메시지 스트림
    R-->>U: 터미널 출력
```

---

## 디렉토리 구조

```
src/
├── main.tsx                  # 진입점 (Commander.js CLI 파서 + React/Ink 초기화)
├── QueryEngine.ts            # LLM 쿼리 엔진 (API 호출, 스트리밍, 재시도)
├── Tool.ts                   # 도구 타입 정의 (제네릭 인터페이스)
├── commands.ts               # 명령어 레지스트리 (100+ 슬래시 명령어)
├── tools.ts                  # 도구 레지스트리 (50+ 도구)
├── query.ts                  # 도구 실행 루프 (에이전틱 실행)
├── context.ts                # 시스템/사용자 컨텍스트 수집
├── cost-tracker.ts           # 토큰 비용 추적
├── setup.ts                  # 세션별 초기화
│
├── commands/                 # 슬래시 명령어 구현 (~100개)
│   ├── commit/               #   git 커밋
│   ├── review/               #   코드 리뷰
│   ├── compact/              #   컨텍스트 압축
│   ├── doctor/               #   설치 진단
│   ├── config/               #   설정 관리
│   ├── login/, logout/       #   인증
│   └── ...
│
├── tools/                    # 에이전트 도구 구현 (~50개)
│   ├── BashTool/             #   셸 명령 실행
│   ├── FileReadTool/         #   파일 읽기
│   ├── FileEditTool/         #   파일 편집
│   ├── FileWriteTool/        #   파일 생성
│   ├── GlobTool/             #   파일 패턴 검색
│   ├── GrepTool/             #   ripgrep 콘텐츠 검색
│   ├── AgentTool/            #   서브에이전트 스폰
│   ├── WebFetchTool/         #   URL 콘텐츠 가져오기
│   ├── SkillTool/            #   스킬 실행
│   ├── MCPTool/              #   MCP 서버 도구
│   ├── SendMessageTool/      #   에이전트 간 통신
│   ├── TeamCreateTool/       #   팀 에이전트 관리
│   └── ...
│
├── components/               # Ink UI 컴포넌트 (~389개)
│   ├── design-system/        #   테마, 다이얼로그, 탭
│   ├── Message*.tsx          #   메시지 표시
│   ├── Markdown.tsx          #   터미널 마크다운 렌더링
│   └── ...
│
├── services/                 # 외부 서비스 연동
│   ├── api/                  #   Anthropic API 클라이언트 (Bedrock/Vertex/Foundry 지원)
│   ├── mcp/                  #   MCP 프로토콜 (6가지 트랜스포트)
│   ├── lsp/                  #   LSP 매니저
│   ├── oauth/                #   OAuth 2.0 (PKCE)
│   ├── compact/              #   대화 압축 (Forked Agent 패턴)
│   ├── analytics/            #   GrowthBook 피처 플래그
│   ├── extractMemories/      #   자동 메모리 추출
│   └── teamMemorySync/       #   팀 메모리 동기화
│
├── hooks/                    # React 훅 + 권한 시스템
│   └── toolPermission/       #   6개 권한 모드, 4-Way 승인 레이스
│
├── bridge/                   # IDE 통합 브릿지
│   ├── bridgeMain.ts         #   멀티세션 서버 (최대 32개)
│   ├── replBridge.ts         #   REPL 세션 브릿지
│   ├── remoteBridgeCore.ts   #   환경 없는 직접 연결 (CCR v2)
│   └── ...
│
├── coordinator/              # 멀티에이전트 오케스트레이터
├── plugins/                  # 플러그인 시스템
├── skills/                   # 스킬 시스템 (17+ 번들 스킬)
├── state/                    # 반응형 상태 관리 (AppState)
├── memdir/                   # 영속 메모리 (4가지 타입)
├── ink/                      # 커스텀 Ink 렌더러 (Yoga 레이아웃)
├── screens/                  # 전체 화면 UI (REPL, Doctor)
├── vim/                      # Vim 모드 에뮬레이션
├── voice/                    # 음성 입력 (Feature-flagged)
├── remote/                   # 원격 세션
├── server/                   # 서버 모드
├── tasks/                    # 태스크 관리 (파일 잠금 기반)
├── keybindings/              # 키바인딩 설정
├── schemas/                  # 설정 스키마 (Zod)
├── migrations/               # 설정 마이그레이션 (11개)
├── entrypoints/              # 초기화 로직
├── cli/                      # CLI 전송 계층 (SSE, WebSocket, Hybrid)
├── buddy/                    # 컴패니언 스프라이트 (이스터 에그)
├── native-ts/                # 네이티브 TS 구현 (파일 인덱스, diff)
├── constants/                # 상수 정의
├── types/                    # TypeScript 타입
├── utils/                    # 유틸리티 (564개 파일, 180K 라인)
├── outputStyles/             # 출력 스타일링
├── upstreamproxy/            # 프록시 설정
└── context/                  # 컨텍스트 수집
```

### 모듈별 규모

| 모듈 | 파일 수 | 라인 수 | 역할 |
|---|---|---|---|
| `utils/` | 564 | 180,472 | 유틸리티 (인증, 설정, Git, Bash, 텔레메트리 등) |
| `components/` | 389 | 81,546 | Ink UI 컴포넌트 (메시지, 마크다운, 다이얼로그) |
| `tools/` | 184 | 50,828 | 에이전트 도구 구현 (Bash, File, Grep, Agent 등) |
| `services/` | 130 | 53,680 | 외부 서비스 (API, MCP, LSP, OAuth, 압축) |
| `commands/` | 207 | 26,449 | 슬래시 명령어 (commit, review, config 등) |
| `hooks/` | 104 | 19,204 | React 훅 + 도구 권한 시스템 |
| `ink/` | 96 | 19,842 | 커스텀 Ink 렌더러 (Yoga, 더블 버퍼링) |
| `bridge/` | 31 | 12,613 | IDE 통합 (VS Code, JetBrains) |
| `cli/` | 19 | 12,353 | 전송 계층 (SSE, WebSocket, Hybrid) |
| `skills/` | 20 | 4,066 | 스킬 시스템 (번들 + 사용자 정의) |
| `tasks/` | 12 | 3,286 | 태스크 관리 (파일 잠금, 동시 접근) |
| `constants/` | 21 | 2,648 | 프롬프트, 도구 제한, 베타 상수 |
| `types/` | 11 | 3,446 | 메시지, ID, 플러그인 타입 |
| `state/` | 6 | 1,190 | 반응형 상태 스토어 (AppState) |
| `memdir/` | 8 | 1,736 | 영속 메모리 (스캔, 관련성 선택) |
| `vim/` | 5 | 1,513 | Vim 상태 머신 (연산자, 모션) |
| `native-ts/` | 4 | 4,081 | 퍼지 파일 검색, 구문 강조 diff |
| `entrypoints/` | 8 | 4,051 | 초기화 (init, 텔레메트리, 설정) |
| `screens/` | 3 | 5,977 | REPL, Doctor, 세션 복원 |
| `coordinator/` | 1 | 369 | 멀티에이전트 오케스트레이터 |
| `buddy/` | 6 | 1,298 | 컴패니언 스프라이트 (18종) |

---

## 핵심 시스템 요약

### 1. 쿼리 엔진 (`QueryEngine.ts`)

LLM API 호출의 핵심. 스트리밍 응답 처리, 도구 호출 루프, 재시도 로직, 토큰 비용 추적을 담당한다.

- **스트리밍**: `message_start` → `content_block_delta` → `message_stop` 이벤트 파이프라인
- **도구 루프**: `StreamingToolExecutor`가 동시성-안전 도구는 병렬, 비안전 도구는 직렬 실행
- **재시도**: 429/529 에러 시 지수 백오프, Opus에서 3회 연속 529 → Sonnet 폴백
- **컨텍스트 관리**: 자동 압축, 히스토리 스니핑, 마이크로압축의 6단계 파이프라인

### 2. 도구 시스템 (`tools/`)

50개 이상의 도구를 통합하는 제네릭 `Tool<Input, Output, P>` 인터페이스.

- **실행 흐름**: PreToolUse 훅 → 입력 검증 → 권한 판정 → `tool.call()` → 결과 매핑 → PostToolUse 훅
- **권한 모델**: 6개 모드 (default, plan, auto, acceptEdits, bypassPermissions, dontAsk)
- **지연 로딩**: `ToolSearchTool`이 게이트웨이, 키워드 검색으로 필요한 도구만 로드
- **결과 영속화**: 대형 결과는 디스크에 저장, 미리보기만 모델에 전달

### 3. 멀티에이전트 (`AgentTool`, `coordinator/`)

서브에이전트 스폰, 팀 스웜, 코디네이터 패턴을 지원하는 멀티에이전트 시스템.

- **에이전트 타입**: general-purpose, Explore, Plan, Verify + 커스텀 (`.claude/agents/`)
- **코디네이터**: Research → Synthesis → Implementation → Verification 4단계 워크플로우
- **팀 시스템**: `TeamCreateTool`로 스웜 생성, `SendMessageTool`로 에이전트 간 통신
- **격리**: Git worktree로 에이전트별 코드 격리, 변경 없으면 자동 정리

### 4. 권한 & 보안 (`hooks/toolPermission/`)

모든 도구 호출에 대한 다계층 권한 검사.

- **4-Way 레이스**: 터미널 UI · Bridge(CCR) · 채널(MCP) · 훅+분류기가 동시에 경쟁, `claim()`으로 원자적 결정
- **OAuth 2.0 PKCE**: localhost 콜백 서버, 상태 파라미터 CSRF 방어
- **JWT**: 만료 5분 전 선제 갱신, 세대 카운터로 고아 타이머 방지
- **키체인**: 30초 TTL 캐시, 시작 시 프리페치로 65ms 절약

### 5. IDE 브릿지 (`bridge/`)

VS Code, JetBrains 등 IDE 확장과의 양방향 통신 계층.

- **2가지 아키텍처**: 환경 기반(폴링) vs 환경 없는(직접 JWT 교환, CCR v2)
- **트랜스포트**: v1 = WebSocket, v2 = SSE(읽기) + HTTP POST(쓰기)
- **동시 세션**: 최대 32개, 3가지 스폰 모드 (single-session, worktree, same-dir)
- **에코 중복 제거**: `BoundedUUIDSet` 링 버퍼로 O(1) 메모리 중복 방지

### 6. 서비스 계층 (`services/`)

외부 시스템과의 모든 통합을 관리.

- **API 클라이언트**: 4개 프로바이더 (Anthropic 1P, Bedrock, Vertex, Foundry) 자동 감지
- **MCP**: 6가지 트랜스포트 (stdio, sse, http, ws, sdk, claudeai-proxy), OAuth/XAA 인증
- **대화 압축**: Forked Agent 패턴으로 부모 프롬프트 캐시 공유, 시간 기반 마이크로압축
- **메모리 추출**: 턴 종료 시 Forked Agent가 자동으로 메모리 파일 생성

---

## 주요 설계 패턴

| 패턴 | 적용 위치 | 해결하는 문제 |
|---|---|---|
| **병렬 프리페치** | main.tsx (MDM, 키체인) | 시작 시간 ~65ms 절약 |
| **지연 로딩** | OTel (~400KB), highlight.js (~50MB) | 불필요한 모듈 로딩 방지 |
| **Feature Flag DCE** | `bun:bundle` `feature()` | 빌드 타임 데드 코드 제거 |
| **직렬 배치 업로더** | HybridTransport | Firestore 동시 쓰기 충돌 방지 |
| **Forked Agent** | compact, extractMemories | 프롬프트 캐시 공유하며 백그라운드 작업 |
| **4-Way 레이스** | toolPermission | 다중 소스 권한 승인의 원자성 보장 |
| **BoundedUUIDSet** | bridge 메시징 | O(1) 메모리 메시지 중복 제거 |
| **비동기 청킹** | native-ts/file-index | 270K+ 파일 인덱싱 시 이벤트 루프 차단 방지 |
| **Vim 상태 머신** | vim/ | 순수 함수형 커맨드 파싱 |

---

## 빌드 타임 Feature Flags

`bun:bundle`의 `feature()` API로 빌드 시 데드 코드를 완전히 제거한다:

```typescript
import { feature } from 'bun:bundle'

// VOICE_MODE가 false면 이 코드 블록 전체가 빌드에서 제거됨
const voiceCommand = feature('VOICE_MODE')
  ? require('./commands/voice/index.js').default
  : null
```

| 플래그 | 용도 |
|---|---|
| `PROACTIVE` / `KAIROS` | 선제적 제안, 어시스턴트 모드 |
| `BRIDGE_MODE` | IDE 원격 제어 브릿지 |
| `VOICE_MODE` | 음성 입출력 |
| `COORDINATOR_MODE` | 멀티에이전트 코디네이터 |
| `AGENT_SWARMS` | 팀 에이전트 스웜 |
| `WORKFLOW_SCRIPTS` | 워크플로우 스크립트 실행 |
| `HISTORY_SNIP` | 히스토리 스니핑 |
| `CONTEXT_COLLAPSE` | 점진적 컨텍스트 압축 |
| `UDS_INBOX` | Unix 도메인 소켓 메시징 |
| `TORCH` | (내부 실험) |

---

## 상세 분석 문서

`docs/claude/` 디렉토리에 15개의 상세 기술 분석 문서가 포함되어 있다. 각 문서는 소스 코드에서 직접 추출한 코드 스니펫과 Mermaid 다이어그램을 포함하며, `src/` 디렉토리 없이도 독립적으로 읽을 수 있다.

| 문서 | 내용 |
|---|---|
| [00-overview.md](docs/claude/00-overview.md) | 프로젝트 개요, 규모, 기술 스택, 디렉토리 구조 |
| [01-architecture.md](docs/claude/01-architecture.md) | 전체 아키텍처, 5계층 구조, 모듈 의존관계, 데이터 흐름 |
| [02-entrypoint-lifecycle.md](docs/claude/02-entrypoint-lifecycle.md) | main.tsx 부팅 시퀀스, 3단계 초기화, 병렬 프리페치 |
| [03-query-engine.md](docs/claude/03-query-engine.md) | QueryEngine 심층 분석, 스트리밍, 도구 루프, 재시도 전략 |
| [04-tool-system.md](docs/claude/04-tool-system.md) | Tool 인터페이스, 50+ 도구, 실행 라이프사이클, 권한 모델 |
| [05-command-system.md](docs/claude/05-command-system.md) | 100+ 슬래시 명령어, 등록/디스패치, Feature Flag 게이팅 |
| [06-agent-system.md](docs/claude/06-agent-system.md) | 멀티에이전트, 코디네이터, 팀 스웜, Git worktree 격리 |
| [07-permission-security.md](docs/claude/07-permission-security.md) | 6개 권한 모드, 4-Way 레이스, OAuth PKCE, JWT, 키체인 |
| [08-bridge-ide.md](docs/claude/08-bridge-ide.md) | IDE 브릿지, 2개 트랜스포트, 세션 관리, 상태 머신 |
| [09-service-layer.md](docs/claude/09-service-layer.md) | API 클라이언트, MCP, LSP, 대화 압축, 피처 플래그 |
| [10-ui-system.md](docs/claude/10-ui-system.md) | React/Ink 렌더러, 마크다운, Vim 모드, 테마, 컴패니언 |
| [11-plugin-skill.md](docs/claude/11-plugin-skill.md) | 플러그인 레지스트리, 스킬 정의/실행, 확장 시스템 |
| [12-state-memory.md](docs/claude/12-state-memory.md) | AppState, 영속 메모리, 팀 동기화, 세션 히스토리 |
| [13-design-patterns.md](docs/claude/13-design-patterns.md) | 15개 설계 패턴, 성능 최적화, 동시성 전략 |
| [14-file-index.md](docs/claude/14-file-index.md) | 1,902개 파일 색인, Top 20 대형 파일, Feature Flag별 파일 |

---

## 관련 프로젝트

1. [claude_agent_teams_ui](https://github.com/777genius/claude_agent_teams_ui) — 에이전트 팀 UI. 칸반 보드에서 에이전트들이 자율적으로 작업하고, 서로 코드 리뷰.
2. [claude-notifications-go](https://github.com/777genius/claude-notifications-go) — Claude Code 크로스플랫폼 알림 플러그인. 6가지 알림 타입, 클릭 포커스, 1줄 설치.

---

## 면책 조항

이 저장소는 2026년 3월 31일 Anthropic npm 레지스트리에서 유출된 소스 코드를 아카이브한다. 모든 원본 소스 코드는 [Anthropic](https://www.anthropic.com)의 자산이다. 문의: [nichxbt](https://www.x.com/nichxbt)
