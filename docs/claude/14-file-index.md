# 14. 파일 색인 (File Index)

> Claude Code 전체 소스 코드의 파일 색인. `src/` 디렉토리에 접근하지 않고도 코드베이스를 탐색할 수 있도록 작성된 참조 문서.

---

## 파일 색인 개요

### 전체 규모

| 항목 | 수치 |
|------|------|
| 총 파일 수 | 1,902 |
| 총 라인 수 | 512,685 |
| 최상위 디렉토리 수 | 35 |
| 최상위 루트 파일 수 | 18 |

### 파일 유형별 분류

| 확장자 | 파일 수 | 비율 |
|--------|---------|------|
| `.ts` | 1,332 | 70.0% |
| `.tsx` | 552 | 29.0% |
| `.js` | 18 | 1.0% |

### 디렉토리별 규모 (라인 수 내림차순)

| 디렉토리 | 파일 수 | 라인 수 | 비율 |
|-----------|---------|---------|------|
| `utils/` | 564 | 180,472 | 35.2% |
| `components/` | 389 | 81,546 | 15.9% |
| `services/` | 130 | 53,680 | 10.5% |
| `tools/` | 184 | 50,828 | 9.9% |
| `commands/` | 207 | 26,449 | 5.2% |
| `ink/` | 96 | 19,842 | 3.9% |
| `hooks/` | 104 | 19,204 | 3.7% |
| `bridge/` | 31 | 12,613 | 2.5% |
| `cli/` | 19 | 12,353 | 2.4% |
| `screens/` | 3 | 5,977 | 1.2% |
| `native-ts/` | 4 | 4,081 | 0.8% |
| `skills/` | 20 | 4,066 | 0.8% |
| `entrypoints/` | 8 | 4,051 | 0.8% |
| `types/` | 11 | 3,446 | 0.7% |
| `tasks/` | 12 | 3,286 | 0.6% |
| `keybindings/` | 14 | 3,159 | 0.6% |
| `constants/` | 21 | 2,648 | 0.5% |
| `bootstrap/` | 1 | 1,758 | 0.3% |
| `memdir/` | 8 | 1,736 | 0.3% |
| `vim/` | 5 | 1,513 | 0.3% |
| `buddy/` | 6 | 1,298 | 0.3% |
| `state/` | 6 | 1,190 | 0.2% |
| `remote/` | 4 | 1,127 | 0.2% |
| `context/` | 9 | 1,004 | 0.2% |
| `upstreamproxy/` | 2 | 740 | 0.1% |
| `query/` | 4 | 652 | 0.1% |
| `migrations/` | 11 | 603 | 0.1% |
| `coordinator/` | 1 | 369 | 0.1% |
| `server/` | 3 | 358 | 0.1% |
| `schemas/` | 1 | 222 | <0.1% |
| `plugins/` | 2 | 182 | <0.1% |
| `outputStyles/` | 1 | 98 | <0.1% |
| `assistant/` | 1 | 87 | <0.1% |
| `voice/` | 1 | 54 | <0.1% |
| `moreright/` | 1 | 25 | <0.1% |
| 루트 파일 | 18 | 11,968 | 2.3% |

---

## 최상위 파일 (Root Files)

`src/` 디렉토리 루트에 위치한 파일들로, 애플리케이션의 핵심 진입점과 코어 모듈을 정의한다.

| 파일 | 라인수 | 역할 | 상세 문서 |
|------|--------|------|-----------|
| `main.tsx` | 4,683 | 애플리케이션 메인 컴포넌트. React 기반 REPL 전체 구성, 세션 초기화, 메시지 루프 통합 | [02-entrypoint-lifecycle](02-entrypoint-lifecycle.md) |
| `query.ts` | 1,729 | API 쿼리 실행 핵심 로직. Claude API 호출, 스트리밍 응답 처리, 도구 호출 루프 | [03-query-engine](03-query-engine.md) |
| `QueryEngine.ts` | 1,295 | 쿼리 엔진 클래스. 대화 턴 관리, 컨텍스트 조립, API 호출 오케스트레이션 | [03-query-engine](03-query-engine.md) |
| `Tool.ts` | 792 | 도구(Tool) 기본 클래스 및 인터페이스 정의. 모든 도구의 공통 구조 | [04-tool-system](04-tool-system.md) |
| `commands.ts` | 754 | 슬래시 명령어 레지스트리. 모든 `/command` 등록 및 라우팅 | [05-command-system](05-command-system.md) |
| `setup.ts` | 477 | 애플리케이션 초기 설정. 환경 변수, 인증, 설정 파일 로딩 | [02-entrypoint-lifecycle](02-entrypoint-lifecycle.md) |
| `history.ts` | 464 | 대화 히스토리 관리. 세션 저장/복원, 히스토리 네비게이션 | [12-state-memory](12-state-memory.md) |
| `tools.ts` | 389 | 도구 레지스트리. 모든 내장 도구 등록 및 검색 | [04-tool-system](04-tool-system.md) |
| `interactiveHelpers.tsx` | 365 | 인터랙티브 UI 헬퍼. 다이얼로그, 확인 프롬프트, 선택 메뉴 | [10-ui-system](10-ui-system.md) |
| `cost-tracker.ts` | 323 | 토큰 비용 추적. API 호출당 비용 계산 및 누적 | [09-service-layer](09-service-layer.md) |
| `context.ts` | 189 | 시스템 프롬프트 컨텍스트 조립. CLAUDE.md, 프로젝트 정보 등 수집 | [03-query-engine](03-query-engine.md) |
| `dialogLaunchers.tsx` | 132 | 다이얼로그 런처 유틸리티. 설정, MCP, 권한 등 다이얼로그 트리거 | [10-ui-system](10-ui-system.md) |
| `Task.ts` | 125 | 태스크 기본 인터페이스. 백그라운드 태스크, 에이전트 태스크 공통 타입 | [06-agent-system](06-agent-system.md) |
| `ink.ts` | 85 | Ink 프레임워크 re-export. 커스텀 Ink 라이브러리 진입점 | [10-ui-system](10-ui-system.md) |
| `projectOnboardingState.ts` | 83 | 프로젝트 온보딩 상태 관리. 첫 실행 감지 및 초기화 가이드 | - |
| `tasks.ts` | 39 | 태스크 레지스트리 유틸리티. 백그라운드 태스크 목록 관리 | - |
| `replLauncher.tsx` | 22 | REPL 런처. Ink 앱 마운트 및 REPL 화면 시작 | [02-entrypoint-lifecycle](02-entrypoint-lifecycle.md) |
| `costHook.ts` | 22 | 비용 추적 React 훅. 컴포넌트에서 비용 데이터 접근 | - |

---

## 디렉토리별 색인

### utils/ (564파일, 180,472라인)

코드베이스의 35%를 차지하는 최대 디렉토리. 순수 유틸리티 함수부터 복잡한 서브시스템(플러그인 로더, bash 파서, 권한 시스템)까지 포함한다.

#### utils/ 루트 파일 (주요)

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/messages.ts` | 5,512 | 메시지 포맷팅, 변환, 필터링. 대화 메시지 전체 처리 파이프라인 |
| `utils/sessionStorage.ts` | 5,105 | 세션 데이터 영속화. 파일 기반 세션 저장소, 잠금, 복구 |
| `utils/hooks.ts` | 5,022 | 공유 React 훅 모음. useAsync, useDebounce 등 범용 훅 |
| `utils/attachments.ts` | 3,997 | 파일 첨부 처리. 이미지/PDF/코드 파일 읽기, 리사이즈, base64 변환 |
| `utils/auth.ts` | 2,002 | 인증 유틸리티. OAuth, API 키, 세션 토큰 관리 |
| `utils/config.ts` | 1,817 | 설정 파일 로딩/파싱. settings.json, 환경 변수 통합 |
| `utils/Cursor.ts` | 1,530 | 텍스트 커서 관리. 입력 필드 커서 위치, 선택 영역 추적 |
| `utils/worktree.ts` | 1,519 | Git worktree 관리. 생성, 전환, 정리 |
| `utils/ide.ts` | 1,494 | IDE 통합 유틸리티. VS Code, JetBrains 등과의 연동 |
| `utils/claudemd.ts` | 1,479 | CLAUDE.md 파일 파싱 및 로딩. 프로젝트별 지시사항 처리 |
| `utils/analyzeContext.ts` | 1,382 | 컨텍스트 분석. 프로젝트 언어, 프레임워크, 구조 자동 감지 |
| `utils/teleport.tsx` | 1,225 | 세션 텔레포트. 다른 머신으로 세션 이전 |
| `utils/teammateMailbox.ts` | 1,183 | 팀원 메일박스. 멀티 에이전트간 메시지 교환 |
| `utils/fileHistory.ts` | 1,115 | 파일 변경 히스토리 추적. 도구가 수정한 파일의 diff 관리 |
| `utils/collapseReadSearch.ts` | 1,109 | Read/Search 결과 축소. 긴 도구 출력을 요약으로 치환 |
| `utils/stats.ts` | 1,061 | 세션 통계. 토큰 사용량, 도구 호출 횟수, 시간 추적 |
| `utils/toolResultStorage.ts` | 1,040 | 도구 결과 저장소. 대형 결과의 디스크 오프로딩 |
| `utils/commitAttribution.ts` | 961 | 커밋 기여 추적. Co-Authored-By 메타데이터 관리 |
| `utils/git.ts` | 926 | Git 유틸리티. status, diff, log 등 기본 git 연산 |
| `utils/imageResizer.ts` | 880 | 이미지 리사이즈. 첨부 이미지 크기 최적화 |
| `utils/tasks.ts` | 862 | 태스크 관리 유틸리티. 백그라운드 태스크 상태 추적 |
| `utils/words.ts` | 800 | 텍스트 처리. 단어 분할, 줄바꿈, 텍스트 측정 |
| `utils/sessionStoragePortable.ts` | 793 | 포터블 세션 저장소. 크로스 플랫폼 세션 직렬화 |
| `utils/fsOperations.ts` | 770 | 파일시스템 연산. 안전한 읽기/쓰기/삭제, 원자적 파일 연산 |
| `utils/toolSearch.ts` | 756 | 도구 검색 엔진. 지연 로딩 도구의 키워드/의미 검색 |
| `utils/api.ts` | 718 | API 유틸리티. HTTP 요청 헬퍼, 헤더 구성 |
| `utils/forkedAgent.ts` | 689 | 포크된 에이전트 관리. 서브 에이전트 프로세스 생성 |
| `utils/ripgrep.ts` | 679 | ripgrep 래퍼. rg 바이너리 호출, 결과 파싱 |
| `utils/theme.ts` | 639 | 터미널 테마 관리. 색상 팔레트, 다크/라이트 모드 |
| `utils/doctorDiagnostic.ts` | 625 | 진단 도구. 환경 상태 검사, 문제 감지 |
| `utils/handlePromptSubmit.ts` | 610 | 프롬프트 제출 처리. 사용자 입력 전처리 후 쿼리 엔진 전달 |
| `utils/cleanup.ts` | 602 | 리소스 정리. 프로세스 종료 시 임시 파일, 소켓 정리 |
| `utils/markdownConfigLoader.ts` | 600 | 마크다운 설정 로더. CLAUDE.md 계층적 로딩 |
| `utils/conversationRecovery.ts` | 597 | 대화 복구. 크래시/네트워크 오류 후 세션 복원 |
| `utils/file.ts` | 584 | 파일 유틸리티. 경로 해석, MIME 감지, 바이너리 판별 |
| `utils/cronScheduler.ts` | 565 | 크론 스케줄러. 예약된 원격 에이전트 태스크 관리 |
| `utils/autoUpdater.ts` | 561 | 자동 업데이트. 새 버전 확인 및 업데이트 실행 |
| `utils/queryHelpers.ts` | 552 | 쿼리 헬퍼. 메시지 조립, 토큰 예산, 캐시 힌트 |
| `utils/sessionRestore.ts` | 551 | 세션 복원. 이전 세션에서 대화 이어서 시작 |
| `utils/messageQueueManager.ts` | 547 | 메시지 큐 관리. 비동기 메시지 전달 및 순서 보장 |

#### utils/plugins/ (44파일, 20,521라인)

플러그인 시스템의 핵심 구현. 로딩, 마켓플레이스, 검증, MCP 통합.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/plugins/pluginLoader.ts` | 3,302 | 플러그인 로더. 설치/로딩/초기화 전체 파이프라인 |
| `utils/plugins/marketplaceManager.ts` | 2,643 | 마켓플레이스 관리자. 플러그인 검색, 설치, 업데이트 |
| `utils/plugins/schemas.ts` | 1,681 | 플러그인 스키마 정의. manifest.json 유효성 검사 |
| `utils/plugins/installedPluginsManager.ts` | 1,268 | 설치된 플러그인 관리. 활성화/비활성화, 버전 추적 |
| `utils/plugins/mcpbHandler.ts` | 968 | MCP 번들 핸들러. 플러그인 MCP 서버 관리 |
| `utils/plugins/loadPluginCommands.ts` | 946 | 플러그인 명령어 로딩. 플러그인이 등록한 슬래시 명령어 통합 |
| `utils/plugins/validatePlugin.ts` | 903 | 플러그인 유효성 검사. 보안 검증, 스키마 호환성 확인 |
| `utils/plugins/mcpPluginIntegration.ts` | 634 | MCP 플러그인 통합. MCP 서버를 플러그인으로 래핑 |
| `utils/plugins/pluginInstallationHelpers.ts` | 595 | 설치 헬퍼. npm/git/local 소스별 설치 로직 |
| `utils/plugins/marketplaceHelpers.ts` | 592 | 마켓플레이스 헬퍼. API 호출, 캐싱, 검색 필터 |

#### utils/bash/ (23파일, 12,306라인)

Bash 명령어 파싱 및 분석 서브시스템.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/bash/bashParser.ts` | 4,436 | Bash 파서. 쉘 명령어 토크나이징 및 AST 생성 |
| `utils/bash/ast.ts` | 2,679 | AST 노드 정의 및 트리 조작 유틸리티 |
| `utils/bash/commands.ts` | 1,339 | 명령어 분류. 안전/위험 명령어 판별, 화이트리스트 |
| `utils/bash/heredoc.ts` | 733 | Heredoc 파싱. `<<EOF` 구문 처리 |
| `utils/bash/ShellSnapshot.ts` | 582 | 쉘 상태 스냅샷. 환경 변수, 작업 디렉토리 캡처 |

#### utils/permissions/ (24파일, 9,409라인)

권한 시스템 유틸리티. 도구 실행 승인/거부 판단 로직.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/permissions/filesystem.ts` | 1,777 | 파일시스템 권한. 경로 기반 읽기/쓰기 권한 판단 |
| `utils/permissions/permissionSetup.ts` | 1,532 | 권한 초기 설정. 기본 규칙, 프로젝트별 오버라이드 |
| `utils/permissions/yoloClassifier.ts` | 1,495 | YOLO 모드 분류기. 자동 승인 가능한 명령어 판별 |
| `utils/permissions/permissions.ts` | 1,486 | 권한 코어 로직. 규칙 평가, 캐싱, 사용자 프롬프트 |

#### utils/swarm/ (22파일, 7,548라인)

멀티 에이전트(Swarm) 서브시스템.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/swarm/inProcessRunner.ts` | 1,552 | 인프로세스 러너. 동일 프로세스 내 서브 에이전트 실행 |
| `utils/swarm/permissionSync.ts` | 928 | 권한 동기화. 메인/서브 에이전트 간 권한 상태 공유 |
| `utils/swarm/backends/TmuxBackend.ts` | 764 | Tmux 백엔드. tmux 세션 기반 멀티 에이전트 관리 |
| `utils/swarm/teamHelpers.ts` | 683 | 팀 헬퍼. 에이전트 팀 구성, 역할 배분, 통신 |

#### utils/settings/ (19파일, 4,562라인)

설정 관리 서브시스템.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/settings/types.ts` | 1,148 | 설정 타입 정의. 모든 설정 키의 TypeScript 타입 |
| `utils/settings/settings.ts` | 1,015 | 설정 읽기/쓰기. 계층적 설정 병합 (기본값 < 전역 < 프로젝트) |

#### utils/telemetry/ (9파일, 4,044라인)

텔레메트리 및 성능 추적.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/telemetry/perfettoTracing.ts` | 1,120 | Perfetto 트레이싱. 크롬 호환 성능 프로파일 생성 |
| `utils/telemetry/sessionTracing.ts` | 927 | 세션 트레이싱. 대화 턴별 성능 데이터 기록 |
| `utils/telemetry/instrumentation.ts` | 825 | 계측 유틸리티. 함수 래핑, 자동 타이밍 측정 |

#### utils/shell/ (10파일, 3,069라인)

쉘 실행 유틸리티.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/shell/readOnlyCommandValidation.ts` | 1,893 | 읽기전용 명령어 검증. Plan 모드에서 허용 가능한 명령어 판별 |

#### utils/nativeInstaller/ (5파일, 3,018라인)

네이티브 설치 관리.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/nativeInstaller/installer.ts` | 1,708 | 네이티브 인스톨러. 바이너리 설치, PATH 설정, 심링크 |

#### utils/model/ (16파일, 2,710라인)

모델 관련 유틸리티.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/model/model.ts` | 618 | 모델 정보. 사용 가능한 모델 목록, 토큰 한도, 가격 |

#### utils/claudeInChrome/ (3파일, 2,337라인)

Chrome 확장 기능 연동.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| 서브디렉토리 전체 | 2,337 | Chrome 브라우저 통합. MCP 서버로서의 Chrome 세션 관리 |

#### utils/powershell/ (3파일, 2,305라인)

PowerShell 파서. Windows 환경 지원.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/powershell/parser.ts` | 1,804 | PowerShell 명령어 파서. Windows 쉘 구문 분석 |

#### utils/computerUse/ (15파일, 2,161라인)

컴퓨터 사용(Computer Use) 기능.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/computerUse/executor.ts` | 658 | 컴퓨터 사용 실행기. 스크린샷, 마우스, 키보드 제어 |

#### utils/processUserInput/ (4파일, 1,765라인)

사용자 입력 전처리.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/processUserInput/processSlashCommand.tsx` | 921 | 슬래시 명령어 처리. `/` 접두사 입력 파싱 및 라우팅 |
| `utils/processUserInput/processUserInput.ts` | 605 | 사용자 입력 처리. 텍스트/파일/URL 입력 분류 및 변환 |

#### utils/suggestions/ (5파일, 1,213라인)

명령어/파일 자동완성 제안.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `utils/suggestions/commandSuggestions.ts` | 567 | 명령어 자동완성. 슬래시 명령어 퍼지 매칭 |

---

### components/ (389파일, 81,546라인)

React/Ink 기반 UI 컴포넌트. 터미널 UI의 모든 시각적 요소를 포함한다.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `components/PromptInput/PromptInput.tsx` | 2,338 | 프롬프트 입력 필드. 멀티라인 편집, 자동완성, 히스토리 네비게이션 |
| `components/Settings/Config.tsx` | 1,821 | 설정 UI. 전체 설정 메뉴 렌더링 및 편집 |
| `components/LogSelector.tsx` | 1,574 | 로그 선택기. 세션 로그 탐색 및 필터링 |
| `components/Stats.tsx` | 1,227 | 통계 표시. 토큰 사용량, 비용, 도구 호출 통계 |
| `components/permissions/rules/PermissionRuleList.tsx` | 1,178 | 권한 규칙 목록. 권한 규칙 CRUD UI |
| `components/mcp/ElicitationDialog.tsx` | 1,168 | MCP 정보 요청 다이얼로그. MCP 서버의 사용자 입력 요청 처리 |
| `components/VirtualMessageList.tsx` | 1,081 | 가상 스크롤 메시지 목록. 대규모 대화의 효율적 렌더링 |
| `components/ScrollKeybindingHandler.tsx` | 1,011 | 스크롤 키바인딩. PageUp/Down, 마우스 휠 등 스크롤 입력 처리 |
| `components/tasks/RemoteSessionDetailDialog.tsx` | 903 | 원격 세션 상세. 원격 에이전트 태스크 상태/로그 표시 |
| `components/Messages.tsx` | 833 | 메시지 목록 컨테이너. 대화 메시지 순차 렌더링 |
| `components/MessageSelector.tsx` | 830 | 메시지 선택기. 대화 메시지 선택 및 복사 |
| `components/messages/SystemTextMessage.tsx` | 826 | 시스템 텍스트 메시지. 시스템 알림, 오류 등 표시 |
| `components/agents/AgentsMenu.tsx` | 799 | 에이전트 메뉴. 에이전트 생성/편집/삭제 UI |
| `components/permissions/ExitPlanModePermissionRequest/ExitPlanModePermissionRequest.tsx` | 767 | 플랜 모드 종료 권한 요청. 계획에서 실행으로 전환 확인 |
| `components/teams/TeamsDialog.tsx` | 714 | 팀 다이얼로그. 멀티 에이전트 팀 구성 UI |
| `components/CustomSelect/select.tsx` | 689 | 커스텀 셀렉트 컴포넌트. 터미널 기반 드롭다운 메뉴 |
| `components/tasks/BackgroundTasksDialog.tsx` | 651 | 백그라운드 태스크 목록. 실행 중인 모든 태스크 표시 |
| `components/mcp/MCPRemoteServerMenu.tsx` | 648 | MCP 원격 서버 메뉴. MCP 서버 연결/관리 UI |
| `components/permissions/AskUserQuestionPermissionRequest/AskUserQuestionPermissionRequest.tsx` | 644 | 사용자 질문 권한 요청. 에이전트의 사용자 질문 승인 UI |
| `components/FullscreenLayout.tsx` | 636 | 전체화면 레이아웃. 다이얼로그 및 오버레이 레이아웃 |
| `components/ConsoleOAuthFlow.tsx` | 630 | OAuth 인증 플로우 UI. 브라우저 기반 인증 과정 표시 |
| `components/Message.tsx` | 626 | 단일 메시지 렌더러. 사용자/어시스턴트/시스템 메시지 분기 |
| `components/Feedback.tsx` | 591 | 피드백 UI. 사용자 피드백 수집 |
| `components/hooks/HooksConfigMenu.tsx` | 577 | 훅 설정 메뉴. 커스텀 훅 생성/편집 UI |
| `components/Spinner.tsx` | 561 | 스피너 컴포넌트. 로딩 애니메이션, 동작 동사 표시 |
| `components/agents/ToolSelector.tsx` | 561 | 도구 선택기. 에이전트에 할당할 도구 선택 UI |
| `components/LogoV2/LogoV2.tsx` | 542 | 로고 v2. ASCII 아트 로고 렌더링 |
| `components/messages/AttachmentMessage.tsx` | 535 | 첨부 파일 메시지. 이미지/파일 첨부 표시 |
| `components/PromptInput/PromptInputFooterLeftSide.tsx` | 516 | 프롬프트 입력 하단 왼쪽. 모드 표시, 모델 정보 |
| `components/mcp/MCPListPanel.tsx` | 503 | MCP 서버 목록 패널. 연결된 MCP 서버 표시 |
| `components/ContextVisualization.tsx` | 488 | 컨텍스트 시각화. 현재 컨텍스트 윈도우 사용 현황 |
| `components/StructuredDiff/Fallback.tsx` | 486 | 구조화된 diff 폴백. diff 렌더링 실패 시 대체 표시 |
| `components/messages/CollapsedReadSearchContent.tsx` | 483 | 축소된 Read/Search 결과. 긴 결과의 접기/펼치기 |
| `components/permissions/BashPermissionRequest/BashPermissionRequest.tsx` | 481 | Bash 권한 요청. 쉘 명령어 실행 승인 UI |
| `components/grove/Grove.tsx` | 462 | Grove 컴포넌트. 프로젝트 트리 시각화 |
| `components/ModelPicker.tsx` | 447 | 모델 선택기. 사용 가능한 모델 선택 드롭다운 |
| `components/permissions/ComputerUseApproval/ComputerUseApproval.tsx` | 440 | 컴퓨터 사용 승인. 스크린 캡처/입력 권한 요청 |
| `components/agents/AgentsList.tsx` | 439 | 에이전트 목록. 구성된 에이전트 목록 표시 |
| `components/memory/MemoryFileSelector.tsx` | 437 | 메모리 파일 선택기. CLAUDE.md 파일 선택/편집 |
| `components/LogoV2/WelcomeV2.tsx` | 432 | 웰컴 화면 v2. 첫 실행 안내, 온보딩 정보 |
| `components/tasks/BackgroundTaskStatus.tsx` | 428 | 백그라운드 태스크 상태. 개별 태스크 진행률 표시 |
| `components/diff/DiffDialog.tsx` | 382 | Diff 다이얼로그. 파일 변경 사항 비교 전체화면 |
| `components/TaskListV2.tsx` | 377 | 태스크 목록 v2. 개선된 백그라운드 태스크 UI |
| `components/ThemePicker.tsx` | 332 | 테마 선택기. 터미널 색상 테마 변경 |
| `components/StatusLine.tsx` | 323 | 상태줄. 하단 상태바 (모델, 비용, 토큰 등) |
| `components/MarkdownTable.tsx` | 321 | 마크다운 테이블 렌더러. 표 형식 데이터 터미널 렌더링 |
| `components/GlobalSearchDialog.tsx` | 342 | 글로벌 검색. 대화 내 텍스트 검색 |
| `components/BridgeDialog.tsx` | 400 | 브릿지 다이얼로그. IDE 연결 설정 |

---

### services/ (130파일, 53,680라인)

백엔드 서비스 계층. API 통신, MCP, 분석, 압축, 음성 등 핵심 서비스를 구현한다.

#### services/api/ (API 통신)

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `services/api/claude.ts` | 3,419 | Claude API 클라이언트. 메시지 전송, 스트리밍, 에러 처리 |
| `services/api/errors.ts` | 1,207 | API 에러 처리. 에러 분류, 재시도 판단, 사용자 메시지 생성 |
| `services/api/withRetry.ts` | 822 | 재시도 로직. 지수 백오프, 레이트 리밋 대기 |
| `services/api/logging.ts` | 788 | API 로깅. 요청/응답 로깅, 디버그 정보 기록 |
| `services/api/filesApi.ts` | 748 | 파일 API. 첨부 파일 업로드/다운로드 |
| `services/api/promptCacheBreakDetection.ts` | 727 | 프롬프트 캐시 브레이크 감지. 캐시 효율성 모니터링 |
| `services/api/sessionIngress.ts` | 514 | 세션 수신. 원격 세션 메시지 수신 처리 |
| `services/api/client.ts` | 389 | HTTP 클라이언트. Fetch 래퍼, 헤더, 인증 |
| `services/api/grove.ts` | 357 | Grove API. 프로젝트 구조 데이터 서비스 |

#### services/mcp/ (MCP 클라이언트)

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `services/mcp/client.ts` | 3,348 | MCP 클라이언트. 서버 연결, 도구 호출, 리소스 접근 |
| `services/mcp/auth.ts` | 2,465 | MCP 인증. OAuth2, API 키, 토큰 갱신 |
| `services/mcp/config.ts` | 1,578 | MCP 설정. 서버 설정 로딩, 환경별 구성 |
| `services/mcp/useManageMCPConnections.ts` | 1,141 | MCP 연결 관리 훅. 연결 상태 추적, 자동 재연결 |
| `services/mcp/utils.ts` | 575 | MCP 유틸리티. 프로토콜 헬퍼, 메시지 변환 |
| `services/mcp/xaa.ts` | 511 | XAA 통합. 크로스 어카운트 인증 |
| `services/mcp/xaaIdpLogin.ts` | 487 | XAA IdP 로그인. ID 제공자 인증 플로우 |
| `services/mcp/elicitationHandler.ts` | 313 | 정보 요청 핸들러. MCP 서버의 사용자 입력 요청 처리 |
| `services/mcp/channelNotification.ts` | 316 | 채널 알림. MCP 채널 상태 변경 알림 |

#### services/compact/ (압축 서비스)

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `services/compact/compact.ts` | 1,705 | 대화 압축 코어. 긴 대화를 요약으로 치환 |
| `services/compact/sessionMemoryCompact.ts` | 630 | 세션 메모리 압축. 세션 레벨 메모리 최적화 |
| `services/compact/microCompact.ts` | 530 | 마이크로 압축. 개별 메시지 레벨 압축 |
| `services/compact/autoCompact.ts` | 351 | 자동 압축. 컨텍스트 윈도우 한도 도달 시 자동 트리거 |
| `services/compact/prompt.ts` | 374 | 압축 프롬프트. 요약 생성용 시스템 프롬프트 |

#### services/analytics/ (분석 서비스)

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `services/analytics/growthbook.ts` | 1,155 | GrowthBook 통합. Feature flag 관리, A/B 테스트 |
| `services/analytics/metadata.ts` | 973 | 분석 메타데이터. 세션/사용자 속성 수집 |
| `services/analytics/firstPartyEventLoggingExporter.ts` | 806 | 이벤트 내보내기. 퍼스트 파티 이벤트 전송 |
| `services/analytics/firstPartyEventLogger.ts` | 449 | 이벤트 로거. 구조화된 이벤트 기록 |

#### services/ 기타 주요 파일

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `services/tools/toolExecution.ts` | 1,745 | 도구 실행 엔진. 도구 호출 오케스트레이션, 결과 수집 |
| `services/teamMemorySync/index.ts` | 1,256 | 팀 메모리 동기화. 멀티 에이전트 간 공유 메모리 |
| `services/plugins/pluginOperations.ts` | 1,088 | 플러그인 연산. 설치/제거/업데이트 실행 |
| `services/PromptSuggestion/speculation.ts` | 991 | 프롬프트 추측. 다음 사용자 입력 예측 |
| `services/mockRateLimits.ts` | 882 | 레이트 리밋 모킹. 테스트/개발용 레이트 리밋 시뮬레이션 |
| `services/tips/tipRegistry.ts` | 686 | 팁 레지스트리. 상황별 사용 팁 관리 |
| `services/policyLimits/index.ts` | 663 | 정책 제한. 조직 레벨 사용 정책 적용 |
| `services/remoteManagedSettings/index.ts` | 638 | 원격 관리 설정. 서버 측 설정 동기화 |
| `services/tools/toolHooks.ts` | 650 | 도구 훅. 도구 실행 전후 커스텀 훅 실행 |
| `services/tools/StreamingToolExecutor.ts` | 530 | 스트리밍 도구 실행기. 실시간 결과 스트리밍 |
| `services/extractMemories/extractMemories.ts` | 615 | 메모리 추출. 대화에서 기억할 정보 자동 추출 |
| `services/settingsSync/index.ts` | 581 | 설정 동기화. 디바이스 간 설정 동기화 |
| `services/oauth/client.ts` | 566 | OAuth 클라이언트. 인증 플로우, 토큰 관리 |
| `services/voiceStreamSTT.ts` | 544 | 음성 STT 스트리밍. 실시간 음성 인식 |
| `services/voice.ts` | 525 | 음성 서비스. 음성 입력 관리 |
| `services/lsp/LSPServerInstance.ts` | 511 | LSP 서버 인스턴스. Language Server Protocol 서버 관리 |
| `services/lsp/LSPClient.ts` | 447 | LSP 클라이언트. 언어 서버 통신 |
| `services/lsp/LSPServerManager.ts` | 420 | LSP 서버 매니저. 복수 언어 서버 수명주기 관리 |
| `services/lsp/LSPDiagnosticRegistry.ts` | 386 | LSP 진단 레지스트리. 코드 진단 결과 집계 |
| `services/SessionMemory/sessionMemory.ts` | 495 | 세션 메모리. 세션 내 학습 정보 저장 |
| `services/tokenEstimation.ts` | 495 | 토큰 추정. 메시지 토큰 수 사전 추정 |
| `services/claudeAiLimits.ts` | 515 | Claude AI 사용량 제한. 계정별 사용량 추적 |
| `services/vcr.ts` | 406 | VCR (녹화/재생). 세션 녹화 및 재생 |
| `services/diagnosticTracking.ts` | 397 | 진단 추적. 도구 실행 후 코드 진단 변화 추적 |
| `services/autoDream/autoDream.ts` | 324 | 자동 드림. 유휴 시 백그라운드 컨텍스트 사전 분석 |

---

### tools/ (184파일, 50,828라인)

모든 내장 도구의 구현. 각 도구는 개별 디렉토리에 Tool 클래스, UI 컴포넌트, 프롬프트, 유틸리티를 포함한다.

#### BashTool/ (쉘 실행 도구)

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `tools/BashTool/bashPermissions.ts` | 2,621 | Bash 권한 판단. 명령어별 권한 레벨 결정 |
| `tools/BashTool/bashSecurity.ts` | 2,592 | Bash 보안. 위험 명령어 감지, 샌드박스 강제 |
| `tools/BashTool/readOnlyValidation.ts` | 1,990 | 읽기전용 검증. Plan 모드에서의 명령어 허용 판단 |
| `tools/BashTool/pathValidation.ts` | 1,303 | 경로 검증. 파일시스템 접근 경로 안전성 확인 |
| `tools/BashTool/BashTool.tsx` | 1,143 | Bash 도구 본체. 명령어 실행, 타임아웃, 출력 캡처 |
| `tools/BashTool/sedValidation.ts` | 684 | sed 검증. sed 명령어 구문 분석 및 안전성 확인 |
| `tools/BashTool/prompt.ts` | 369 | Bash 시스템 프롬프트. 도구 사용 가이드라인 |
| `tools/BashTool/sedEditParser.ts` | 322 | sed 편집 파서. sed 명령어에서 파일 편집 추출 |
| `tools/BashTool/bashCommandHelpers.ts` | 265 | Bash 명령어 헬퍼. 명령어 분류, 위험도 평가 |
| `tools/BashTool/utils.ts` | 223 | Bash 유틸리티. 출력 정리, 인코딩 처리 |
| `tools/BashTool/UI.tsx` | 184 | Bash UI. 명령어 실행 결과 렌더링 |
| `tools/BashTool/shouldUseSandbox.ts` | 153 | 샌드박스 판단. 명령어의 샌드박스 실행 여부 결정 |

#### AgentTool/ (서브 에이전트 도구)

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `tools/AgentTool/AgentTool.tsx` | 1,397 | 에이전트 도구 본체. 서브 에이전트 생성 및 실행 |
| `tools/AgentTool/runAgent.ts` | 973 | 에이전트 실행. 서브 에이전트 쿼리 루프 관리 |
| `tools/AgentTool/UI.tsx` | 871 | 에이전트 UI. 서브 에이전트 상태 및 출력 표시 |
| `tools/AgentTool/loadAgentsDir.ts` | 755 | 에이전트 디렉토리 로딩. .claude/agents/ 파일 파싱 |
| `tools/AgentTool/agentToolUtils.ts` | 686 | 에이전트 유틸리티. 에이전트 설정 해석, 도구 필터링 |
| `tools/AgentTool/prompt.ts` | 287 | 에이전트 프롬프트. 서브 에이전트용 시스템 프롬프트 |
| `tools/AgentTool/resumeAgent.ts` | 265 | 에이전트 재개. 중단된 서브 에이전트 세션 복원 |
| `tools/AgentTool/forkSubagent.ts` | 210 | 서브 에이전트 포크. 별도 프로세스로 에이전트 분리 |

#### PowerShellTool/ (Windows 쉘 도구)

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `tools/PowerShellTool/pathValidation.ts` | 2,049 | PowerShell 경로 검증 |
| `tools/PowerShellTool/readOnlyValidation.ts` | 1,823 | PowerShell 읽기전용 검증 |
| `tools/PowerShellTool/powershellPermissions.ts` | 1,648 | PowerShell 권한 판단 |
| `tools/PowerShellTool/powershellSecurity.ts` | 1,090 | PowerShell 보안 검증 |
| `tools/PowerShellTool/PowerShellTool.tsx` | 1,000 | PowerShell 도구 본체 |

#### 파일 조작 도구

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `tools/FileReadTool/FileReadTool.ts` | 1,183 | 파일 읽기 도구. 텍스트/이미지/PDF 파일 읽기 |
| `tools/FileEditTool/FileEditTool.ts` | 625 | 파일 편집 도구. 문자열 치환 기반 파일 수정 |
| `tools/FileEditTool/utils.ts` | 775 | 편집 유틸리티. diff 생성, 편집 적용, 충돌 해결 |
| `tools/FileWriteTool/FileWriteTool.ts` | 434 | 파일 쓰기 도구. 새 파일 생성 또는 전체 덮어쓰기 |
| `tools/GrepTool/GrepTool.ts` | 577 | Grep 도구. ripgrep 기반 코드 검색 |
| `tools/GlobTool/GlobTool.ts` | 198 | Glob 도구. 파일 패턴 매칭 |

#### 기타 주요 도구

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `tools/SkillTool/SkillTool.ts` | 1,108 | 스킬 도구. 슬래시 명령어 기반 스킬 실행 |
| `tools/shared/spawnMultiAgent.ts` | 1,093 | 멀티 에이전트 생성. 병렬 에이전트 프로세스 관리 |
| `tools/SendMessageTool/SendMessageTool.ts` | 917 | 메시지 전송. 팀원 에이전트에게 메시지 전달 |
| `tools/LSPTool/LSPTool.ts` | 860 | LSP 도구. 코드 정의/참조/진단 조회 |
| `tools/MCPTool/classifyForCollapse.ts` | 604 | MCP 결과 축소 분류. MCP 도구 결과 요약 판단 |
| `tools/TaskOutputTool/TaskOutputTool.tsx` | 583 | 태스크 출력 도구. 백그라운드 태스크 결과 조회 |
| `tools/WebFetchTool/utils.ts` | 530 | 웹 페치 유틸리티. URL 콘텐츠 추출, HTML->텍스트 변환 |
| `tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` | 493 | 플랜 모드 종료 v2. 계획->실행 전환 도구 |
| `tools/NotebookEditTool/NotebookEditTool.ts` | 490 | 노트북 편집 도구. Jupyter 노트북 셀 편집 |
| `tools/ToolSearchTool/ToolSearchTool.ts` | 471 | 도구 검색 도구. 지연 로딩 도구 키워드 검색 |
| `tools/ConfigTool/ConfigTool.ts` | 467 | 설정 도구. settings.json 프로그래밍 방식 편집 |
| `tools/WebSearchTool/WebSearchTool.ts` | 435 | 웹 검색 도구. 웹 검색 API 호출 |
| `tools/TaskUpdateTool/TaskUpdateTool.ts` | 406 | 태스크 업데이트 도구. 백그라운드 태스크 상태 갱신 |
| `tools/WebFetchTool/WebFetchTool.ts` | 318 | 웹 페치 도구. URL에서 콘텐츠 가져오기 |
| `tools/ExitWorktreeTool/ExitWorktreeTool.ts` | 329 | Worktree 종료 도구. git worktree 세션 정리 |
| `tools/AskUserQuestionTool/AskUserQuestionTool.tsx` | 265 | 사용자 질문 도구. 에이전트가 사용자에게 질문 |
| `tools/TeamCreateTool/TeamCreateTool.ts` | 240 | 팀 생성 도구. 멀티 에이전트 팀 구성 |
| `tools/McpAuthTool/McpAuthTool.ts` | 215 | MCP 인증 도구. MCP 서버 인증 플로우 |
| `tools/BriefTool/BriefTool.ts` | 204 | 브리프 도구. 작업 요약 생성 및 공유 |
| `tools/RemoteTriggerTool/RemoteTriggerTool.ts` | 161 | 원격 트리거 도구. 원격 에이전트 실행 트리거 |
| `tools/ReadMcpResourceTool/ReadMcpResourceTool.ts` | 158 | MCP 리소스 읽기. MCP 서버의 리소스 접근 |
| `tools/ScheduleCronTool/CronCreateTool.ts` | 157 | 크론 생성 도구. 예약 에이전트 태스크 등록 |
| `tools/SyntheticOutputTool/SyntheticOutputTool.ts` | 163 | 합성 출력 도구. 프로그래밍 방식 출력 생성 |

---

### commands/ (207파일, 26,449라인)

슬래시 명령어(`/command`) 구현. 사용자가 직접 호출하는 모든 인터랙티브 명령어를 포함한다.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `commands/insights.ts` | 3,200 | `/insights` 명령어. 세션 분석, 토큰 사용 패턴, 비용 인사이트 |
| `commands/plugin/ManagePlugins.tsx` | 2,214 | 플러그인 관리 UI. 설치/제거/설정 인터페이스 |
| `commands/plugin/PluginSettings.tsx` | 1,071 | 플러그인 설정 UI. 개별 플러그인 옵션 편집 |
| `commands/plugin/ManageMarketplaces.tsx` | 837 | 마켓플레이스 관리. 마켓플레이스 소스 추가/제거 |
| `commands/plugin/BrowseMarketplace.tsx` | 801 | 마켓플레이스 탐색. 플러그인 검색 및 설치 |
| `commands/plugin/DiscoverPlugins.tsx` | 780 | 플러그인 발견. 추천 플러그인 표시 |
| `commands/ide/ide.tsx` | 645 | `/ide` 명령어. IDE 통합 설정 및 연결 |
| `commands/install-github-app/install-github-app.tsx` | 586 | GitHub App 설치. CI/CD 통합 설정 |
| `commands/plugin/UnifiedInstalledCell.tsx` | 564 | 설치된 플러그인 셀. 통합 플러그인 목록 항목 |
| `commands/thinkback/thinkback.tsx` | 553 | `/thinkback` 명령어. 모델의 사고 과정 재생 |
| `commands/terminalSetup/terminalSetup.tsx` | 530 | 터미널 설정. 쉘 프로파일, 키바인딩 설정 |
| `commands/bridge/bridge.tsx` | 508 | `/bridge` 명령어. IDE 브릿지 연결 관리 |
| `commands/ultraplan.tsx` | 470 | `/ultraplan` 명령어. 대규모 계획 수립 |
| `commands/copy/copy.tsx` | 370 | `/copy` 명령어. 대화/코드 클립보드 복사 |
| `commands/context/context-noninteractive.ts` | 325 | 컨텍스트 비대화형 모드. 프로그래밍 방식 컨텍스트 조회 |
| `commands/install-github-app/setupGitHubActions.ts` | 325 | GitHub Actions 설정. 워크플로우 파일 생성 |
| `commands/review/reviewRemote.ts` | 316 | 원격 리뷰. PR 원격 코드 리뷰 |
| `commands/install.tsx` | 299 | `/install` 명령어. 네이티브 바이너리 설치 |
| `commands/model/model.tsx` | 296 | `/model` 명령어. 모델 전환 |
| `commands/branch/branch.ts` | 296 | `/branch` 명령어. Git 브랜치 관리 |
| `commands/compact/compact.ts` | 287 | `/compact` 명령어. 수동 대화 압축 |
| `commands/chrome/chrome.tsx` | 284 | `/chrome` 명령어. Chrome 브라우저 연결 |
| `commands/mcp/addCommand.ts` | 280 | MCP 서버 추가 명령어 |
| `commands/resume/resume.tsx` | 274 | `/resume` 명령어. 이전 세션 재개 |
| `commands/mobile/mobile.tsx` | 273 | `/mobile` 명령어. 모바일 디바이스 연결 |
| `commands/fast/fast.tsx` | 268 | `/fast` 명령어. Fast 모드 토글 |
| `commands/init-verifiers.ts` | 262 | 검증기 초기화. 커밋 전 자동 검증 설정 |
| `commands/init.ts` | 256 | `/init` 명령어. 프로젝트 초기화 |
| `commands/clear/conversation.ts` | 251 | `/clear` 명령어. 대화 초기화 |
| `commands/security-review.ts` | 243 | 보안 리뷰. 코드 보안 검사 |
| `commands/commit-push-pr.ts` | 158 | 커밋/푸시/PR 명령어. Git 워크플로우 자동화 |
| `commands/voice/voice.ts` | 150 | `/voice` 명령어. 음성 모드 토글 |
| `commands/session/session.tsx` | 139 | `/session` 명령어. 세션 관리 |
| `commands/plan/plan.tsx` | 121 | `/plan` 명령어. Plan 모드 전환 |
| `commands/effort/effort.tsx` | 182 | `/effort` 명령어. 추론 노력 수준 조절 |

---

### hooks/ (104파일, 19,204라인)

React 커스텀 훅. UI 상태 관리 및 사이드 이펙트 처리.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `hooks/useTypeahead.tsx` | 1,384 | 타입어헤드 자동완성. 입력 필드 실시간 제안 |
| `hooks/useVoice.ts` | 1,144 | 음성 입력 훅. 마이크 접근, 음성 인식 상태 관리 |
| `hooks/useInboxPoller.ts` | 969 | 인박스 폴러. 팀원 메시지 수신 폴링 |
| `hooks/fileSuggestions.ts` | 811 | 파일 제안. 파일 경로 자동완성 |
| `hooks/useReplBridge.tsx` | 722 | REPL 브릿지 훅. IDE 브릿지 연결 상태 관리 |
| `hooks/useVirtualScroll.ts` | 721 | 가상 스크롤 훅. 대규모 목록 효율적 렌더링 |
| `hooks/useVoiceIntegration.tsx` | 676 | 음성 통합 훅. 음성 모드 전체 워크플로우 관리 |
| `hooks/useRemoteSession.ts` | 605 | 원격 세션 훅. 원격 에이전트 세션 관리 |
| `hooks/toolPermission/handlers/interactiveHandler.ts` | 536 | 인터랙티브 권한 핸들러. 사용자 승인 프롬프트 관리 |
| `hooks/useTextInput.ts` | 529 | 텍스트 입력 훅. 커서, 선택, IME 처리 |
| `hooks/toolPermission/PermissionContext.ts` | 388 | 권한 컨텍스트. 도구 실행 권한 상태 관리 |
| `hooks/useDiffInIDE.ts` | 379 | IDE diff 훅. IDE에서 파일 변경 사항 표시 |
| `hooks/useSearchInput.ts` | 364 | 검색 입력 훅. 검색 필드 상태 관리 |
| `hooks/useSwarmPermissionPoller.ts` | 330 | Swarm 권한 폴러. 멀티 에이전트 권한 상태 폴링 |
| `hooks/useVimInput.ts` | 316 | Vim 입력 훅. Vim 모드 키 입력 처리 |
| `hooks/useManagePlugins.ts` | 304 | 플러그인 관리 훅. 플러그인 상태 관리 |
| `hooks/useHistorySearch.ts` | 303 | 히스토리 검색 훅. 대화 히스토리 검색 |
| `hooks/usePasteHandler.ts` | 285 | 붙여넣기 핸들러. 클립보드 콘텐츠 처리 |
| `hooks/useCancelRequest.ts` | 276 | 요청 취소 훅. Escape 키 등으로 진행 중인 API 호출 취소 |
| `hooks/useBackgroundTaskNavigation.ts` | 251 | 백그라운드 태스크 네비게이션. 태스크 간 전환 |
| `hooks/useGlobalKeybindings.tsx` | 248 | 글로벌 키바인딩 훅. 전역 키보드 단축키 등록 |

---

### ink/ (96파일, 19,842라인)

커스텀 Ink(터미널 UI) 프레임워크. React 기반 터미널 렌더링 엔진의 커스텀 포크.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `ink/ink.tsx` | 1,722 | Ink 메인 모듈. 터미널 앱 마운트, 렌더링 루프 |
| `ink/screen.ts` | 1,486 | 스크린 관리. 터미널 화면 버퍼, 크기 추적 |
| `ink/render-node-to-output.ts` | 1,462 | 노드->출력 변환. React 트리를 ANSI 문자열로 변환 |
| `ink/selection.ts` | 917 | 텍스트 선택. 마우스/키보드 기반 텍스트 선택 |
| `ink/parse-keypress.ts` | 801 | 키 입력 파서. raw 터미널 입력을 키 이벤트로 변환 |
| `ink/output.ts` | 797 | 출력 관리. ANSI 이스케이프 시퀀스 생성 |
| `ink/log-update.ts` | 773 | 로그 업데이트. 터미널 출력 덮어쓰기 (re-render) |
| `ink/styles.ts` | 771 | 스타일 시스템. Box/Text 컴포넌트 스타일 속성 |
| `ink/components/App.tsx` | 657 | App 래퍼 컴포넌트. 최상위 Ink 앱 컨테이너 |
| `ink/reconciler.ts` | 512 | React 리컨실러. 커스텀 React 호스트 설정 |
| `ink/termio/osc.ts` | 493 | OSC 시퀀스. Operating System Command 처리 |
| `ink/dom.ts` | 484 | 가상 DOM. 터미널용 DOM 노드 구현 |
| `ink/termio/parser.ts` | 394 | 터미널 I/O 파서. ANSI 이스케이프 시퀀스 파싱 |
| `ink/termio/tokenize.ts` | 319 | 토크나이저. 터미널 출력 스트림 토크나이징 |
| `ink/termio/csi.ts` | 319 | CSI 시퀀스. Control Sequence Introducer 처리 |
| `ink/termio/sgr.ts` | 308 | SGR 시퀀스. Select Graphic Rendition (색상/스타일) |
| `ink/layout/yoga.ts` | 308 | Yoga 레이아웃 바인딩. Flexbox 레이아웃 엔진 연동 |
| `ink/Ansi.tsx` | 291 | ANSI 컴포넌트. ANSI 이스케이프가 포함된 텍스트 렌더링 |
| `ink/components/Text.tsx` | 253 | Text 컴포넌트. 텍스트 렌더링, 색상, 굵기 |
| `ink/terminal.ts` | 248 | 터미널 추상화. stdin/stdout 관리 |
| `ink/components/ScrollBox.tsx` | 236 | ScrollBox 컴포넌트. 스크롤 가능 콘텐츠 영역 |
| `ink/render-to-screen.ts` | 231 | 화면 렌더링. 최종 ANSI 출력을 터미널에 출력 |
| `ink/render-border.ts` | 231 | 테두리 렌더링. Box 컴포넌트 테두리 드로잉 |
| `ink/colorize.ts` | 231 | 색상화. 텍스트에 ANSI 색상 적용 |
| `ink/components/Box.tsx` | 213 | Box 컴포넌트. Flexbox 기반 레이아웃 컨테이너 |
| `ink/components/Button.tsx` | 191 | Button 컴포넌트. 클릭 가능한 터미널 버튼 |

---

### bridge/ (31파일, 12,613라인)

IDE 브릿지 시스템. VS Code, JetBrains 등 IDE와의 양방향 통신.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `bridge/bridgeMain.ts` | 2,999 | 브릿지 메인 루프. IDE 연결 수명주기, 명령어 라우팅 |
| `bridge/replBridge.ts` | 2,406 | REPL 브릿지. 대화형 세션의 IDE 연동 핵심 |
| `bridge/remoteBridgeCore.ts` | 1,008 | 원격 브릿지 코어. 원격 IDE 연결 프로토콜 |
| `bridge/initReplBridge.ts` | 569 | REPL 브릿지 초기화. 연결 설정 및 핸드셰이크 |
| `bridge/sessionRunner.ts` | 550 | 세션 러너. 브릿지를 통한 세션 실행 관리 |
| `bridge/bridgeApi.ts` | 539 | 브릿지 API. IDE에 노출하는 API 엔드포인트 |
| `bridge/bridgeUI.ts` | 530 | 브릿지 UI. IDE 측 UI 상태 동기화 |
| `bridge/bridgeMessaging.ts` | 461 | 브릿지 메시징. JSON-RPC 기반 양방향 통신 |
| `bridge/createSession.ts` | 384 | 세션 생성. 브릿지를 통한 새 세션 시작 |
| `bridge/replBridgeTransport.ts` | 370 | 전송 계층. WebSocket/stdin 기반 메시지 전달 |
| `bridge/types.ts` | 262 | 브릿지 타입 정의 |
| `bridge/jwtUtils.ts` | 256 | JWT 유틸리티. 인증 토큰 생성/검증 |
| `bridge/trustedDevice.ts` | 210 | 신뢰 디바이스. 디바이스 인증 및 신뢰 관리 |
| `bridge/bridgePointer.ts` | 210 | 브릿지 포인터. 연결 대상 브릿지 서버 탐색 |
| `bridge/bridgeEnabled.ts` | 202 | 브릿지 활성화 판단. Feature flag 및 설정 확인 |

---

### cli/ (19파일, 12,353라인)

CLI 출력 및 비대화형 인터페이스. SDK/API 모드에서의 입출력 처리.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `cli/print.ts` | 5,594 | CLI 출력 포매터. JSON/텍스트/스트리밍 출력, 메시지 직렬화 |
| `cli/transports/ccrClient.ts` | 998 | CCR 클라이언트. Claude Code Remote 서버 통신 |
| `cli/handlers/plugins.ts` | 878 | CLI 플러그인 핸들러. 비대화형 플러그인 명령어 |
| `cli/structuredIO.ts` | 859 | 구조화 I/O. NDJSON 기반 구조화 입출력 |
| `cli/transports/WebSocketTransport.ts` | 800 | WebSocket 전송. WS 기반 원격 통신 |
| `cli/transports/SSETransport.ts` | 711 | SSE 전송. Server-Sent Events 기반 통신 |
| `cli/update.ts` | 422 | CLI 업데이트. 자동 업데이트 확인 및 실행 |
| `cli/handlers/mcp.tsx` | 361 | CLI MCP 핸들러. 비대화형 MCP 명령어 |
| `cli/handlers/auth.ts` | 330 | CLI 인증 핸들러. 로그인/로그아웃 CLI 처리 |
| `cli/transports/HybridTransport.ts` | 282 | 하이브리드 전송. SSE+WS 자동 전환 |
| `cli/transports/SerialBatchEventUploader.ts` | 275 | 배치 이벤트 업로더. 이벤트 일괄 전송 |
| `cli/remoteIO.ts` | 255 | 원격 I/O. 원격 세션 입출력 |
| `cli/handlers/autoMode.ts` | 170 | 자동 모드 핸들러. 비대화형 자동 실행 |

---

### screens/ (3파일, 5,977라인)

최상위 화면 컴포넌트. 전체 UI의 루트 레이아웃.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `screens/REPL.tsx` | 5,005 | REPL 화면. 메인 대화형 인터페이스 전체 레이아웃 및 상태 관리 |
| `screens/Doctor.tsx` | 574 | Doctor 화면. 환경 진단 결과 표시 |
| `screens/ResumeConversation.tsx` | 398 | 대화 재개 화면. 이전 세션 선택 및 재개 |

---

### native-ts/ (4파일, 4,081라인)

네이티브 TypeScript 구현. 성능이 중요한 모듈의 순수 TS 구현.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `native-ts/yoga-layout/index.ts` | 2,578 | Yoga 레이아웃 엔진. Flexbox 레이아웃 계산 (WASM 대체) |
| `native-ts/yoga-layout/enums.ts` | 134 | Yoga 열거형. 레이아웃 속성 상수 |
| `native-ts/color-diff/index.ts` | 999 | 색상 차이 계산. 터미널 256색 팔레트 매핑 |
| `native-ts/file-index/index.ts` | 370 | 파일 인덱서. 프로젝트 파일 목록 빠른 검색 |

---

### skills/ (20파일, 4,066라인)

스킬 시스템. 슬래시 명령어로 호출되는 재사용 가능한 프롬프트 번들.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `skills/loadSkillsDir.ts` | 1,086 | 스킬 디렉토리 로더. .claude/skills/ 파일 파싱 및 로딩 |
| `skills/bundledSkills.ts` | 220 | 번들 스킬 레지스트리. 내장 스킬 등록 |
| `skills/bundled/updateConfig.ts` | 475 | 설정 업데이트 스킬. settings.json 편집 가이드 |
| `skills/bundled/scheduleRemoteAgents.ts` | 447 | 원격 에이전트 예약 스킬. 크론 기반 에이전트 예약 |
| `skills/bundled/keybindings.ts` | 339 | 키바인딩 스킬. keybindings.json 커스터마이즈 가이드 |
| `skills/bundled/loremIpsum.ts` | 282 | 테스트용 더미 텍스트 생성 |
| `skills/bundled/skillify.ts` | 197 | 스킬화. 기존 프롬프트를 스킬로 변환 |
| `skills/bundled/claudeApi.ts` | 196 | Claude API 스킬. API 사용 가이드 |
| `skills/bundled/batch.ts` | 124 | 배치 처리 스킬 |
| `skills/mcpSkillBuilders.ts` | 44 | MCP 스킬 빌더. MCP 서버 기반 스킬 생성 |

---

### entrypoints/ (8파일, 4,051라인)

애플리케이션 진입점. CLI, SDK, MCP 서버 각각의 시작 지점.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `entrypoints/sdk/coreSchemas.ts` | 1,889 | SDK 코어 스키마. JSON-RPC 메시지 스키마 (Zod) |
| `entrypoints/sdk/controlSchemas.ts` | 663 | SDK 제어 스키마. 세션 제어 메시지 스키마 |
| `entrypoints/agentSdkTypes.ts` | 443 | Agent SDK 타입. 에이전트 SDK 인터페이스 정의 |
| `entrypoints/init.ts` | 340 | 초기화 진입점. 환경 설정, 마이그레이션, 플래그 로딩 |
| `entrypoints/cli.tsx` | 302 | CLI 진입점. 커맨드라인 인자 파싱, 모드 분기 |
| `entrypoints/mcp.ts` | 196 | MCP 서버 진입점. Claude Code를 MCP 서버로 실행 |
| `entrypoints/sandboxTypes.ts` | 156 | 샌드박스 타입. 격리 실행 환경 인터페이스 |
| `entrypoints/sdk/coreTypes.ts` | 62 | SDK 코어 타입. 기본 타입 정의 |

---

### types/ (11파일, 3,446라인)

공유 타입 정의.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `types/generated/events_mono/claude_code/v1/claude_code_internal_event.ts` | 865 | 내부 이벤트 타입. 텔레메트리 이벤트 스키마 (자동생성) |
| `types/permissions.ts` | 441 | 권한 타입. 도구 실행 권한 인터페이스 |
| `types/textInputTypes.ts` | 387 | 텍스트 입력 타입. 에디터 상태, 커서, 선택 영역 |
| `types/plugin.ts` | 363 | 플러그인 타입. 플러그인 manifest, 상태, API |
| `types/logs.ts` | 330 | 로그 타입. 세션 로그 메시지 구조 |
| `types/hooks.ts` | 290 | 훅 타입. 커스텀 훅 설정, 트리거 조건 |
| `types/command.ts` | 216 | 명령어 타입. 슬래시 명령어 인터페이스 |

---

### tasks/ (12파일, 3,286라인)

백그라운드 태스크 구현. 에이전트, 쉘, 원격 세션 등 비동기 태스크.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `tasks/RemoteAgentTask/RemoteAgentTask.tsx` | 855 | 원격 에이전트 태스크. 원격 서버에서 실행되는 에이전트 |
| `tasks/LocalAgentTask/LocalAgentTask.tsx` | 682 | 로컬 에이전트 태스크. 로컬 서브 에이전트 실행 |
| `tasks/LocalShellTask/LocalShellTask.tsx` | 522 | 로컬 쉘 태스크. 백그라운드 쉘 프로세스 관리 |
| `tasks/LocalMainSessionTask.ts` | 479 | 로컬 메인 세션 태스크. 메인 대화 세션 태스크 래퍼 |
| `tasks/DreamTask/DreamTask.ts` | 157 | 드림 태스크. 유휴 시 백그라운드 분석 태스크 |
| `tasks/InProcessTeammateTask/InProcessTeammateTask.tsx` | 125 | 인프로세스 팀원 태스크. 동일 프로세스 내 팀원 에이전트 |
| `tasks/stopTask.ts` | 100 | 태스크 중지. 실행 중인 태스크 안전한 종료 |

---

### keybindings/ (14파일, 3,159라인)

키보드 단축키 시스템. 커스텀 키바인딩 로딩, 파싱, 매칭.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `keybindings/validate.ts` | 498 | 키바인딩 유효성 검사. 충돌 감지, 스키마 검증 |
| `keybindings/loadUserBindings.ts` | 472 | 사용자 키바인딩 로딩. keybindings.json 파싱 |
| `keybindings/defaultBindings.ts` | 340 | 기본 키바인딩. 기본 단축키 정의 |
| `keybindings/KeybindingProviderSetup.tsx` | 307 | 키바인딩 프로바이더. React 컨텍스트를 통한 키바인딩 제공 |
| `keybindings/resolver.ts` | 244 | 키바인딩 리졸버. 키 입력에서 액션으로 매핑 |
| `keybindings/KeybindingContext.tsx` | 242 | 키바인딩 컨텍스트. 키바인딩 상태 공유 |
| `keybindings/schema.ts` | 236 | 키바인딩 스키마. keybindings.json 파일 스키마 |
| `keybindings/parser.ts` | 203 | 키바인딩 파서. "ctrl+shift+a" 등 문자열 파싱 |
| `keybindings/useKeybinding.ts` | 196 | 키바인딩 훅. 컴포넌트에서 키바인딩 등록 |

---

### constants/ (21파일, 2,648라인)

애플리케이션 상수. 시스템 프롬프트, 도구 제한, OAuth 설정 등.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `constants/prompts.ts` | 914 | 시스템 프롬프트 상수. 기본 시스템 프롬프트 텍스트 |
| `constants/oauth.ts` | 234 | OAuth 상수. 클라이언트 ID, 리디렉트 URI 등 |
| `constants/outputStyles.ts` | 216 | 출력 스타일 상수. 텍스트/JSON/스트리밍 출력 포맷 |
| `constants/spinnerVerbs.ts` | 204 | 스피너 동작 동사. "Thinking...", "Writing..." 등 |
| `constants/files.ts` | 156 | 파일 상수. 설정 파일 경로, 디렉토리 이름 |
| `constants/github-app.ts` | 144 | GitHub App 상수. GitHub 앱 설정 |
| `constants/tools.ts` | 112 | 도구 상수. 도구 이름, 제한 값 |
| `constants/system.ts` | 95 | 시스템 상수. 플랫폼, 버전, Feature flag 이름 |
| `constants/apiLimits.ts` | 94 | API 제한 상수. 토큰 한도, 요청 크기 제한 |
| `constants/betas.ts` | 52 | 베타 기능 상수. 베타 API 헤더 |

---

### bootstrap/ (1파일, 1,758라인)

애플리케이션 부트스트랩. 최초 로딩 시 전체 상태 초기화.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `bootstrap/state.ts` | 1,758 | 부트스트랩 상태. 초기 앱 상태 구성, 설정 로딩, 마이그레이션 실행 |

---

### memdir/ (8파일, 1,736라인)

메모리 디렉토리 시스템. CLAUDE.md 기반 프로젝트 메모리 관리.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `memdir/memdir.ts` | 507 | 메모리 디렉토리 코어. CLAUDE.md 읽기/쓰기, 계층 구조 |
| `memdir/teamMemPaths.ts` | 292 | 팀 메모리 경로. 팀 공유 메모리 파일 경로 해석 |
| `memdir/paths.ts` | 278 | 메모리 경로. ~/.claude/, 프로젝트별 경로 해석 |
| `memdir/memoryTypes.ts` | 271 | 메모리 타입. 사용자/프로젝트/팀 메모리 타입 정의 |
| `memdir/findRelevantMemories.ts` | 141 | 관련 메모리 검색. 현재 컨텍스트에 적절한 메모리 필터링 |
| `memdir/teamMemPrompts.ts` | 100 | 팀 메모리 프롬프트. 팀 메모리 관련 시스템 프롬프트 |

---

### vim/ (5파일, 1,513라인)

Vim 모드 구현. 터미널 입력 필드의 Vim 키바인딩.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `vim/operators.ts` | 556 | Vim 연산자. d, c, y 등 연산자 구현 |
| `vim/transitions.ts` | 490 | Vim 상태 전환. Normal/Insert/Visual 모드 전환 |
| `vim/types.ts` | 199 | Vim 타입. 모드, 레지스터, 상태 타입 |
| `vim/textObjects.ts` | 186 | Vim 텍스트 오브젝트. iw, aw, i", a" 등 |
| `vim/motions.ts` | 82 | Vim 모션. w, b, e, $, ^ 등 커서 이동 |

---

### buddy/ (6파일, 1,298라인)

컴패니언 캐릭터 시스템. 터미널 내 드래곤 캐릭터 애니메이션.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `buddy/sprites.ts` | 514 | 스프라이트 데이터. 캐릭터 ASCII 아트 프레임 |
| `buddy/CompanionSprite.tsx` | 370 | 컴패니언 스프라이트 컴포넌트. 캐릭터 렌더링 및 애니메이션 |
| `buddy/types.ts` | 148 | 버디 타입. 상태, 감정, 애니메이션 타입 |
| `buddy/companion.ts` | 133 | 컴패니언 로직. 캐릭터 반응, 상태 전환 |
| `buddy/useBuddyNotification.tsx` | 97 | 버디 알림 훅. 캐릭터 말풍선 알림 |
| `buddy/prompt.ts` | 36 | 버디 프롬프트. 캐릭터 성격 시스템 프롬프트 |

---

### state/ (6파일, 1,190라인)

글로벌 애플리케이션 상태 관리.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `state/AppStateStore.ts` | 569 | 앱 상태 스토어. 중앙 상태 저장소, 상태 변경 이벤트 |
| `state/AppState.tsx` | 199 | 앱 상태 React 컨텍스트. 상태를 React 트리에 제공 |
| `state/onChangeAppState.ts` | 171 | 상태 변경 핸들러. 상태 변경 시 사이드 이펙트 실행 |
| `state/teammateViewHelpers.ts` | 141 | 팀원 뷰 헬퍼. 멀티 에이전트 UI 상태 |
| `state/selectors.ts` | 76 | 상태 셀렉터. 파생 상태 계산 |
| `state/store.ts` | 34 | 스토어 팩토리. 상태 스토어 인스턴스 생성 |

---

### remote/ (4파일, 1,127라인)

원격 세션 관리. 원격 에이전트 세션 연결 및 통신.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `remote/SessionsWebSocket.ts` | 404 | 세션 WebSocket. 원격 세션 실시간 통신 |
| `remote/RemoteSessionManager.ts` | 343 | 원격 세션 매니저. 복수 원격 세션 수명주기 관리 |
| `remote/sdkMessageAdapter.ts` | 302 | SDK 메시지 어댑터. SDK 프로토콜과 내부 메시지 변환 |
| `remote/remotePermissionBridge.ts` | 78 | 원격 권한 브릿지. 원격 세션의 권한 요청 중계 |

---

### context/ (9파일, 1,004라인)

React 컨텍스트 정의. 전역 상태를 컴포넌트 트리에 제공.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `context/notifications.tsx` | 239 | 알림 컨텍스트. 터미널 알림 상태 관리 |
| `context/stats.tsx` | 219 | 통계 컨텍스트. 토큰/비용 통계 제공 |
| `context/overlayContext.tsx` | 150 | 오버레이 컨텍스트. 다이얼로그/모달 상태 |
| `context/promptOverlayContext.tsx` | 124 | 프롬프트 오버레이 컨텍스트. 프롬프트 영역 오버레이 |
| `context/voice.tsx` | 87 | 음성 컨텍스트. 음성 모드 상태 |
| `context/QueuedMessageContext.tsx` | 62 | 큐 메시지 컨텍스트. 대기 중인 메시지 관리 |
| `context/modalContext.tsx` | 57 | 모달 컨텍스트. 모달 다이얼로그 상태 |

---

### upstreamproxy/ (2파일, 740라인)

업스트림 프록시. 기업 환경의 HTTP 프록시 지원.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `upstreamproxy/relay.ts` | 455 | 프록시 릴레이. CONNECT 터널, HTTP 프록시 중계 |
| `upstreamproxy/upstreamproxy.ts` | 285 | 프록시 설정. 프록시 URL 감지, 인증 헤더 구성 |

---

### query/ (4파일, 652라인)

쿼리 엔진 보조 모듈.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `query/stopHooks.ts` | 473 | 정지 훅. 대화 턴 완료/중단 후 실행되는 후처리 |
| `query/tokenBudget.ts` | 93 | 토큰 예산. 컨텍스트 윈도우 토큰 할당 계산 |
| `query/config.ts` | 46 | 쿼리 설정. 쿼리 엔진 런타임 설정 |
| `query/deps.ts` | 40 | 쿼리 의존성. 쿼리 엔진 의존성 주입 |

---

### migrations/ (11파일, 603라인)

데이터 마이그레이션. 버전 간 설정/데이터 포맷 변환.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `migrations/migrateEnableAllProjectMcpServersToSettings.ts` | 118 | MCP 서버 설정 마이그레이션 |
| `migrations/migrateSonnet45ToSonnet46.ts` | 67 | Sonnet 4.5->4.6 모델 마이그레이션 |
| `migrations/migrateAutoUpdatesToSettings.ts` | 61 | 자동 업데이트 설정 마이그레이션 |
| `migrations/migrateLegacyOpusToCurrent.ts` | 57 | 레거시 Opus 모델 마이그레이션 |
| `migrations/resetProToOpusDefault.ts` | 51 | Pro 플랜 기본 모델 리셋 |
| `migrations/migrateSonnet1mToSonnet45.ts` | 48 | Sonnet 1M->4.5 모델 마이그레이션 |
| `migrations/migrateFennecToOpus.ts` | 45 | Fennec->Opus 모델 마이그레이션 |
| `migrations/migrateOpusToOpus1m.ts` | 43 | Opus->Opus 1M 모델 마이그레이션 |

---

### coordinator/ (1파일, 369라인)

코디네이터 모드. 복수 에이전트를 조율하는 상위 에이전트.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `coordinator/coordinatorMode.ts` | 369 | 코디네이터 모드. 태스크 분배, 에이전트 조율 로직 |

---

### server/ (3파일, 358라인)

Direct Connect 서버. 외부 클라이언트에서 직접 연결할 수 있는 서버.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `server/directConnectManager.ts` | 213 | Direct Connect 매니저. 서버 시작/중지, 연결 관리 |
| `server/createDirectConnectSession.ts` | 88 | Direct Connect 세션 생성 |
| `server/types.ts` | 57 | 서버 타입 정의 |

---

### schemas/ (1파일, 222라인)

Zod 스키마 정의.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `schemas/hooks.ts` | 222 | 훅 스키마. 커스텀 훅 설정 파일 Zod 스키마 |

---

### plugins/ (2파일, 182라인)

내장 플러그인 레지스트리.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `plugins/builtinPlugins.ts` | 159 | 내장 플러그인. 기본 제공 플러그인 정의 |
| `plugins/bundled/index.ts` | 23 | 번들 플러그인 인덱스 |

---

### outputStyles/ (1파일, 98라인)

출력 스타일 시스템.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `outputStyles/loadOutputStylesDir.ts` | 98 | 출력 스타일 디렉토리 로더. 커스텀 출력 포맷 로딩 |

---

### assistant/ (1파일, 87라인)

어시스턴트 세션 히스토리.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `assistant/sessionHistory.ts` | 87 | 세션 히스토리. 어시스턴트 응답 히스토리 관리 |

---

### voice/ (1파일, 54라인)

음성 모드 기능 게이트.

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `voice/voiceModeEnabled.ts` | 54 | 음성 모드 활성화 판단. Feature flag 확인 |

---

### moreright/ (1파일, 25라인)

More Right 기능 (추가 우측 패널).

| 파일 경로 | 라인수 | 역할 |
|-----------|--------|------|
| `moreright/useMoreRight.tsx` | 25 | More Right 훅. 우측 패널 표시 상태 관리 |

---

## 대형 파일 Top 20

라인 수 기준 상위 20개 파일. 코드베이스에서 가장 복잡하고 중요한 모듈.

| 순위 | 파일 | 라인수 | 역할 |
|------|------|--------|------|
| 1 | `cli/print.ts` | 5,594 | CLI 출력 포매터. 모든 출력 형식의 직렬화 |
| 2 | `utils/messages.ts` | 5,512 | 메시지 처리 파이프라인. 모든 대화 메시지 변환 |
| 3 | `utils/sessionStorage.ts` | 5,105 | 세션 영속화. 파일 기반 세션 저장/복구 |
| 4 | `utils/hooks.ts` | 5,022 | 공유 React 훅 모음 |
| 5 | `screens/REPL.tsx` | 5,005 | REPL 메인 화면. 전체 대화 UI 루트 |
| 6 | `main.tsx` | 4,683 | 애플리케이션 메인 컴포넌트 |
| 7 | `utils/bash/bashParser.ts` | 4,436 | Bash 명령어 파서 |
| 8 | `utils/attachments.ts` | 3,997 | 파일 첨부 처리 시스템 |
| 9 | `services/api/claude.ts` | 3,419 | Claude API 클라이언트 |
| 10 | `services/mcp/client.ts` | 3,348 | MCP 프로토콜 클라이언트 |
| 11 | `utils/plugins/pluginLoader.ts` | 3,302 | 플러그인 로딩 시스템 |
| 12 | `commands/insights.ts` | 3,200 | 세션 인사이트 분석 명령어 |
| 13 | `bridge/bridgeMain.ts` | 2,999 | IDE 브릿지 메인 루프 |
| 14 | `utils/bash/ast.ts` | 2,679 | Bash AST 노드 및 트리 조작 |
| 15 | `utils/plugins/marketplaceManager.ts` | 2,643 | 플러그인 마켓플레이스 관리 |
| 16 | `tools/BashTool/bashPermissions.ts` | 2,621 | Bash 도구 권한 판단 |
| 17 | `tools/BashTool/bashSecurity.ts` | 2,592 | Bash 도구 보안 검증 |
| 18 | `native-ts/yoga-layout/index.ts` | 2,578 | Yoga Flexbox 레이아웃 엔진 |
| 19 | `services/mcp/auth.ts` | 2,465 | MCP 인증 (OAuth2) |
| 20 | `bridge/replBridge.ts` | 2,406 | REPL 브릿지 (IDE 연동 핵심) |

---

## Feature Flag별 조건부 파일

GrowthBook 기반 feature flag에 의해 조건부로 활성화되는 기능들. `getFeatureValue_CACHED_MAY_BE_STALE()` 또는 `isGateEnabled()` 호출을 통해 런타임에 동작이 결정된다.

아래는 feature flag를 참조하는 주요 파일 목록이며, flag가 비활성 상태일 경우 해당 코드 경로가 실행되지 않는다.

### 음성 (Voice)

| 파일 | 역할 |
|------|------|
| `voice/voiceModeEnabled.ts` | 음성 모드 기능 게이트. flag 비활성 시 음성 입력 전체 비활성화 |
| `services/voiceStreamSTT.ts` | 음성 STT 스트리밍. 음성 인식 엔진 초기화 |
| `hooks/useVoice.ts` | 음성 입력 훅 |

### 원격 에이전트 / 텔레포트

| 파일 | 역할 |
|------|------|
| `utils/teleport.tsx` | 세션 텔레포트. 다른 머신으로 세션 이전 |
| `utils/teleport/gitBundle.ts` | 텔레포트용 git 번들 생성 |
| `utils/background/remote/remoteSession.ts` | 원격 세션 백그라운드 실행 |
| `utils/background/remote/preconditions.ts` | 원격 세션 사전조건 검사 |
| `tools/RemoteTriggerTool/RemoteTriggerTool.ts` | 원격 에이전트 트리거 도구 |
| `skills/bundled/scheduleRemoteAgents.ts` | 원격 에이전트 예약 스킬 |

### 멀티 에이전트 (Swarm)

| 파일 | 역할 |
|------|------|
| `utils/agentSwarmsEnabled.ts` | 에이전트 Swarm 기능 게이트 |
| `tools/AgentTool/AgentTool.tsx` | 에이전트 도구 (Swarm 모드 분기) |
| `tools/AgentTool/runAgent.ts` | 에이전트 실행 (팀 모드 분기) |
| `tools/AgentTool/builtInAgents.ts` | 내장 에이전트 (flag별 활성화) |
| `coordinator/coordinatorMode.ts` | 코디네이터 모드 활성화 |

### IDE 브릿지

| 파일 | 역할 |
|------|------|
| `bridge/bridgeEnabled.ts` | 브릿지 활성화 판단 |
| `bridge/initReplBridge.ts` | 브릿지 초기화 (flag 확인 후 시작) |
| `bridge/pollConfig.ts` | 브릿지 폴링 설정 |
| `bridge/pollConfigDefaults.ts` | 브릿지 폴링 기본값 |
| `bridge/trustedDevice.ts` | 신뢰 디바이스 인증 |

### 플러그인 / 마켓플레이스

| 파일 | 역할 |
|------|------|
| `utils/plugins/marketplaceManager.ts` | 마켓플레이스 기능 게이트 |
| `utils/plugins/officialMarketplaceStartupCheck.ts` | 공식 마켓플레이스 시작 시 검사 |
| `utils/plugins/hintRecommendation.ts` | 플러그인 추천 표시 |

### MCP (Model Context Protocol)

| 파일 | 역할 |
|------|------|
| `utils/mcpValidation.ts` | MCP 유효성 검사 (flag별 검증 수준 조절) |
| `utils/mcpInstructionsDelta.ts` | MCP 지시사항 변경 감지 |
| `services/mcp/vscodeSdkMcp.ts` | VS Code SDK MCP 통합 |
| `services/mcp/channelPermissions.ts` | MCP 채널 권한 |
| `services/mcp/channelAllowlist.ts` | MCP 채널 허용 목록 |

### 압축 (Compact)

| 파일 | 역할 |
|------|------|
| `services/compact/compact.ts` | 대화 압축 (flag별 알고리즘 선택) |
| `services/compact/autoCompact.ts` | 자동 압축 트리거 조건 |
| `services/compact/sessionMemoryCompact.ts` | 세션 메모리 압축 |
| `services/compact/timeBasedMCConfig.ts` | 시간 기반 마이크로 압축 설정 |

### 메모리 / 학습

| 파일 | 역할 |
|------|------|
| `services/extractMemories/extractMemories.ts` | 메모리 자동 추출 (flag별 활성화) |
| `services/SessionMemory/sessionMemory.ts` | 세션 메모리 시스템 |
| `services/autoDream/autoDream.ts` | 자동 드림 (유휴 시 백그라운드 분석) |
| `services/autoDream/config.ts` | 드림 설정 (flag 기반 활성화) |
| `memdir/memdir.ts` | 메모리 디렉토리 (팀 메모리 flag) |
| `memdir/teamMemPaths.ts` | 팀 메모리 경로 (flag별 활성화) |

### 도구 동작 조건부 변경

| 파일 | 역할 |
|------|------|
| `tools/BashTool/bashPermissions.ts` | Bash 권한 (flag별 보안 수준) |
| `tools/BashTool/shouldUseSandbox.ts` | 샌드박스 사용 여부 |
| `tools/FileReadTool/FileReadTool.ts` | 파일 읽기 (flag별 제한) |
| `tools/FileReadTool/limits.ts` | 파일 읽기 제한 설정 |
| `tools/FileEditTool/FileEditTool.ts` | 파일 편집 (flag별 동작) |
| `tools/FileWriteTool/FileWriteTool.ts` | 파일 쓰기 (flag별 동작) |
| `tools/WebSearchTool/WebSearchTool.ts` | 웹 검색 (flag별 활성화) |
| `tools/TodoWriteTool/TodoWriteTool.ts` | TODO 쓰기 (flag별 활성화) |
| `tools/TaskUpdateTool/TaskUpdateTool.ts` | 태스크 업데이트 (flag별 활성화) |
| `tools/BriefTool/BriefTool.ts` | 브리프 도구 (flag별 활성화) |

### 분석 / 텔레메트리

| 파일 | 역할 |
|------|------|
| `services/analytics/growthbook.ts` | GrowthBook 클라이언트 (feature flag 엔진 자체) |
| `services/analytics/sinkKillswitch.ts` | 분석 킬스위치 (flag로 텔레메트리 비활성화) |
| `services/analytics/firstPartyEventLoggingExporter.ts` | 이벤트 내보내기 (flag별 대상) |
| `utils/telemetry/sessionTracing.ts` | 세션 트레이싱 (flag별 상세 수준) |
| `utils/telemetry/betaSessionTracing.ts` | 베타 세션 트레이싱 |

### 기타 조건부 기능

| 파일 | 역할 |
|------|------|
| `utils/permissions/yoloClassifier.ts` | YOLO 모드 분류기 (flag별 임계값) |
| `utils/permissions/permissionSetup.ts` | 권한 설정 (flag별 기본 규칙) |
| `utils/fastMode.ts` | Fast 모드 (flag별 활성화) |
| `utils/effort.ts` | 추론 노력 수준 (flag별 기본값) |
| `utils/planModeV2.ts` | Plan 모드 v2 (flag별 활성화) |
| `utils/claudemd.ts` | CLAUDE.md 처리 (flag별 동작) |
| `utils/model/antModels.ts` | Anthropic 모델 목록 (flag별 모델 노출) |
| `utils/imagePaste.ts` | 이미지 붙여넣기 (flag별 활성화) |
| `utils/deepLink/registerProtocol.ts` | 딥링크 프로토콜 등록 |
| `utils/claudeInChrome/setup.ts` | Chrome 통합 설정 |
| `utils/nativeInstaller/pidLock.ts` | PID 잠금 (flag별 동작) |
| `services/tips/tipRegistry.ts` | 팁 표시 (flag별 팁 노출) |
| `services/settingsSync/index.ts` | 설정 동기화 (flag별 활성화) |
| `services/PromptSuggestion/promptSuggestion.ts` | 프롬프트 제안 (flag별 활성화) |
| `query.ts` | 쿼리 실행 (flag별 동작 분기) |
| `screens/REPL.tsx` | REPL 화면 (flag별 UI 분기) |
| `main.tsx` | 메인 컴포넌트 (flag별 기능 활성화) |
