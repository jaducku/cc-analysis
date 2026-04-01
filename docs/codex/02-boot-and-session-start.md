# Boot And Session Start

## 이 문서가 답하는 질문

- 프로세스는 어떻게 시작되는가?
- 인터랙티브 세션이 "질의 가능한 상태"가 되기 전까지 어떤 단계가 있는가?
- trust, policy, MCP, startup prefetch는 어디에서 묶이는가?

## 핵심 결론

부트 경로는 단순히 `main()`에서 REPL을 띄우는 흐름이 아니다. 이 프로젝트는 다음 순서로 세션을 준비한다.

1. 초경량 CLI fast-path 판단
2. `main.tsx`의 초기 side effect와 설정/환경 부트스트랩
3. 권한 모드, MCP config, tool permission context, 모델 설정 조립
4. 인터랙티브인 경우 trust/setup screens 통과
5. trust 이후에만 실행 가능한 기능 초기화
6. hooks, MCP prefetch, background prefetch 시작
7. REPL 또는 headless runner로 진입

## 관련 핵심 파일

- [src/entrypoints/cli.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/entrypoints/cli.tsx)
- [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)
- [src/entrypoints/init.ts](/Users/zpro/02_dev/02_oss/my-cc/src/entrypoints/init.ts)
- [src/interactiveHelpers.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/interactiveHelpers.tsx)

## 1. CLI entrypoint는 fast-path dispatcher다

[src/entrypoints/cli.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/entrypoints/cli.tsx)는 전체 앱을 바로 로드하지 않는다.

- `--version`
- `--dump-system-prompt`
- bridge/daemon/bg/templates/environment-runner

같은 경로를 초기에 분기해 무거운 모듈 로딩을 피한다.

해석:
이 파일의 역할은 "CLI parser"보다 "bootstrap router"에 가깝다.

## 2. main.tsx는 초기에 side effect를 발사한다

[src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx) 맨 앞에서는 일반적인 import보다 먼저 startup 최적화용 side effect가 실행된다.

- startup profile checkpoint
- MDM raw read 시작
- macOS keychain prefetch 시작

이 단계는 이후 무거운 import와 I/O를 겹치게 해서 startup latency를 줄이려는 의도가 분명하다.

## 3. init()는 "안전한 초기화"를 담당한다

[src/entrypoints/init.ts](/Users/zpro/02_dev/02_oss/my-cc/src/entrypoints/init.ts)의 `init()`은 다음을 담당한다.

- config enable
- safe env vars 적용
- graceful shutdown setup
- 1P event logging 지연 초기화
- OAuth account info 보정
- JetBrains / repo detection 비동기 warm-up
- remote managed settings / policy limits loading promise 준비
- mTLS / proxy agent 설정
- Anthropic API preconnect
- scratchpad dir 초기화

여기서 중요한 점은 신뢰 경계 이전이라 "safe env"만 적용한다는 것이다. 전체 env 적용은 trust 이후로 미뤄진다.

## 4. main.tsx는 실제 세션 구성을 담당한다

`main.tsx` 본문은 매우 많은 CLI 옵션을 파싱하고, 세션 구성을 확정한다.

- permission mode 결정
- `--system-prompt`, `--append-system-prompt` 처리
- dynamic MCP config 파싱과 정책 필터링
- Claude in Chrome / Computer Use MCP 같은 부가 capability 삽입
- allowed/disallowed/base tool 처리
- `initializeToolPermissionContext()` 호출
- MCP config loading promise 시작
- tools 계산

즉, `main.tsx`는 "실행할 명령"만 정하는 것이 아니라 "이 세션의 운영 환경"을 만든다.

## 5. trust/setup screen은 부트 경로의 핵심 보안 경계다

[src/interactiveHelpers.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/interactiveHelpers.tsx)의 `showSetupScreens()`는 다음을 순차적으로 다룬다.

- onboarding
- trust dialog
- trust 이후 GrowthBook 재초기화
- system context prefetch
- `mcp.json` approval
- `CLAUDE.md` external includes approval
- full env vars 적용
- telemetry after trust
- grove / custom API key / dangerous mode / auto mode opt-in

핵심 해석:
이 단계는 단순 onboarding이 아니라 "로컬 작업 디렉터리와 외부 설정을 신뢰할지"를 판단하는 gate다.

## 6. trust 이후에만 열리는 기능들

`main.tsx`는 trust 이후에 다음을 진행한다.

- LSP manager 초기화
- settings validation dialog
- quota / bootstrap / fast mode / passes prefetch
- MCP resource prefetch
- session start hooks

이 배치는 임의 코드 실행 가능성이 있는 기능이나 외부 통신을 trust 경계 뒤로 밀어두기 위한 것으로 보인다.

## 7. 인터랙티브와 헤드리스는 여기서 갈라진다

### 인터랙티브

- Ink root 생성
- setup screens 실행
- `launchRepl(...)`

### 헤드리스

- `print` 경로용 headless store 구성
- MCP를 headless store에 연결
- `runHeadless(...)`

해석:
두 경로는 capability와 session config를 상당 부분 공유하지만, UI orchestration과 MCP connection 전략은 다르다.

## 8. launchRepl 시점의 의미

`launchRepl(...)`이 호출될 때쯤이면 세션은 이미 아래를 확보한 상태다.

- tool permission context
- 초기 model / prompt / settings 상태
- MCP config
- trust verdict
- background prefetch 상태
- 초기 hook 메시지 또는 pending hook promise

즉 REPL은 "빈 화면"이 아니라 "준비된 세션 shell" 위에서 뜬다.

## 정리

부트 경로를 읽을 때 중요한 것은 UI보다 신뢰 경계와 런타임 조립 순서다.

- `cli.tsx`: fast-path routing
- `init.ts`: 안전한 초기화
- `main.tsx`: 세션 구성과 모드 조립
- `interactiveHelpers.tsx`: trust/setup gating
- 이후에야 REPL/headless 실행

## 다음 문서 연결

- 전체 모델: [01-agent-os-model.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/01-agent-os-model.md)
- 턴 실행: [03-turn-lifecycle.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/03-turn-lifecycle.md)

