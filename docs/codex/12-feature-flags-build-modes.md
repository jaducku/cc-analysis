# Feature Flags And Build Modes

## 이 문서가 답하는 질문

- `feature()` 플래그는 어떤 하위 아키텍처를 켜고 끄는가?
- external build와 내부 빌드는 어떤 식으로 다르게 보이는가?
- 문서화할 때 "항상 존재하는 구조"와 "조건부 구조"를 어떻게 분리해야 하는가?

## 핵심 결론

이 코드베이스에는 "하나의 아키텍처"가 있다고 보기 어렵다. 구조를 바꾸는 조건이 최소 세 층으로 나뉘어 있기 때문이다.

1. Bun `feature()` 기반 build-time dead code elimination
2. internal/ant vs external build flavor 분기
3. GrowthBook, env, settings 기반 runtime gate

따라서 이 프로젝트를 문서화할 때는 기능 존재 여부를 항상 세 번 물어야 한다.

- 코드가 번들에 포함되는가
- 어떤 배포 flavor에서만 보이는가
- 포함된 뒤에도 실제로 runtime에서 켜지는가

여기에 하나를 더 붙여야 한다.

- external build에도 코드가 남아 있지만 기본값으로 dormant인가

## 관련 핵심 파일

- [README.md](/Users/zpro/02_dev/02_oss/my-cc/README.md)
- [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)
- [src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts)
- [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)
- [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)
- [src/constants/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/constants/tools.ts)
- [src/setup.ts](/Users/zpro/02_dev/02_oss/my-cc/src/setup.ts)
- [src/voice/voiceModeEnabled.ts](/Users/zpro/02_dev/02_oss/my-cc/src/voice/voiceModeEnabled.ts)

## 1. feature flag는 이 저장소에서 사소한 토글이 아니다

[README.md](/Users/zpro/02_dev/02_oss/my-cc/README.md)는 Bun의 `feature()`를 이용해 inactive code를 build time에 완전히 제거한다고 명시한다.

예시로 나온 플래그도 무겁다.

- `PROACTIVE`
- `KAIROS`
- `BRIDGE_MODE`
- `DAEMON`
- `VOICE_MODE`
- `AGENT_TRIGGERS`
- `MONITOR_TOOL`

즉 이 저장소의 feature flag는 버튼 하나 숨기기보다 "하위 서브시스템 전체를 번들에 넣을지 말지"를 결정하는 topology selector다.

## 2. `feature()`는 bundle-time dead code elimination 수단이다

[src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx), [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts), [src/setup.ts](/Users/zpro/02_dev/02_oss/my-cc/src/setup.ts)를 보면 공통 패턴이 반복된다.

- `feature('X') ? require(...) : null`
- feature gate 안쪽에서만 문자열과 import를 노출
- "dead code elimination"을 위한 전용 주석과 import 배치 제약

예를 들면 `tools.ts`는 `SleepTool`, cron tools, `MonitorTool`, `WebBrowserTool`, `WorkflowTool`, `ListPeersTool` 등을 모두 feature gate 뒤에 둔다. `main.tsx`도 direct connect, KAIROS assistant, SSH remote, bridge mode 같은 큰 분기를 조건부 import로 감싼다.

해석:
여기서 `feature()`는 runtime `if`가 아니라, 번들에 서브시스템이 아예 존재하지 않게 만드는 컴파일 경계다.

## 3. internal/ant와 external은 두 번째 아키텍처 분기다

`feature()`와 별개로 [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)와 [src/constants/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/constants/tools.ts)에는 internal/ant 전용 분기가 또 있다.

대표 예시는 다음과 같다.

- external build에서는 일부 subagent/remote capability가 축소된다
- `REPLTool`, `SuggestBackgroundPRTool`, `ConfigTool`, `TungstenTool` 등은 ant 전용이다
- `AgentTool`의 `isolation: remote`는 ant build에서만 보인다
- `CACHED_MICROCOMPACT`, `REACTIVE_COMPACT` 같은 일부 context 관리 기능도 ant 전용 주석과 함께 등장한다

해석:
이 프로젝트에는 "same source, different product flavor"가 강하게 존재한다. 따라서 external 기준으로 읽은 구조와 internal 기준으로 읽은 구조가 다를 수밖에 없다.

## 4. runtime gate는 build 후의 마지막 제어층이다

코드가 번들에 포함되어도, 실제로 켜지는지는 또 다르다.

[src/voice/voiceModeEnabled.ts](/Users/zpro/02_dev/02_oss/my-cc/src/voice/voiceModeEnabled.ts)는 좋은 예다.

- 먼저 `feature('VOICE_MODE')`로 코드 포함 여부를 결정한다
- 그 다음 GrowthBook kill-switch를 본다
- 마지막으로 실제 OAuth auth가 있는지 확인한다

즉 voice mode는 "코드가 있다"와 "메뉴에 보여도 된다"와 "실제로 동작한다"가 서로 다른 층에서 결정된다.

이 패턴은 다른 곳에도 반복된다.

- GrowthBook gate로 staged rollout
- env var로 강제 override
- settings 값으로 최종 활성화 여부 결정

bridge 계층은 이 3중 구조를 가장 노골적으로 보여 준다. [src/bridge/bridgeEnabled.ts](/Users/zpro/02_dev/02_oss/my-cc/src/bridge/bridgeEnabled.ts)의 `isBridgeEnabled()`는 먼저 `feature('BRIDGE_MODE')`가 켜져 있어야 하고, 그 다음 claude.ai subscriber/auth 조건을 통과해야 하며, 마지막으로 GrowthBook gate를 통과해야 한다.

## 5. DCE를 의식한 코딩 규칙 자체가 존재한다

[src/voice/voiceModeEnabled.ts](/Users/zpro/02_dev/02_oss/my-cc/src/voice/voiceModeEnabled.ts)는 negative pattern보다 positive ternary가 문자열 제거에 유리하다고 직접 설명한다. [src/setup.ts](/Users/zpro/02_dev/02_oss/my-cc/src/setup.ts)와 [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)도 conditional import와 top-level env check에 대한 전용 주석을 달고 있다.

즉 이 저장소에서는 "코드를 어떻게 쓰느냐"가 단순 스타일 문제가 아니다. 잘못 쓰면 번들에서 제거되어야 할 문자열과 모듈이 외부 빌드에 남을 수 있다.

해석:
feature gating은 설계 원칙일 뿐 아니라 coding discipline까지 강제하는 build system constraint다.

## 6. command와 tool registry도 조건부로 조립된다

[src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts)와 [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)는 정적인 레지스트리가 아니다.

- 어떤 command가 존재하는지
- 어떤 tool이 prompt에 노출되는지
- internal-only command가 포함되는지
- REPL/bridge/agent/swarm 관련 도구가 살아 있는지

가 feature와 build flavor에 따라 달라진다.

즉 "slash command 목록"이나 "tool 목록"은 문서에 고정값으로 적기 어렵고, 항상 어느 빌드를 기준으로 하는지 명시해야 한다.

## 7. 모든 분산/오케스트레이션 기능이 feature() 뒤에 있는 것은 아니다

중요한 예외가 있다. 일부 구조는 external build에도 컴파일되지만 runtime opt-in이 꺼져 있어 dormant 상태로 남는다.

[src/utils/agentSwarmsEnabled.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/agentSwarmsEnabled.ts)를 보면 teammate/swarm 계층은 `feature()`가 아니라 다음 조합으로 켜진다.

- ant build에서는 항상 활성
- external build에서는 `--agent-teams` 또는 env opt-in 필요
- 그래도 GrowthBook killswitch를 통과해야 함

그리고 [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)는 `AgentTool`을 base tool에 항상 넣고, `TeamCreateTool` / `TeamDeleteTool`도 `isAgentSwarmsEnabled()`가 true이면 external build에서도 살아날 수 있게 둔다.

해석:

- "distributed 기능"이라고 해서 모두 compile-time stripped 되는 것은 아니다.
- 일부는 external bundle 안에 남겨 둔 채 runtime에서만 봉인된다.
- 따라서 feature-gated 구조와 runtime-dormant 구조를 같은 bucket으로 문서화하면 안 된다.

## 8. external build에도 남는 최소 core는 꽤 두껍다

현재 소스 기준으로 external build에서 문서의 기준축으로 삼아도 되는 최소 core는 다음에 가깝다.

- [src/entrypoints/cli.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/entrypoints/cli.tsx), [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)의 local CLI/session host
- [src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)의 turn kernel
- permission mode와 rule surface를 정의하는 [src/types/permissions.ts](/Users/zpro/02_dev/02_oss/my-cc/src/types/permissions.ts)
- [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)의 base tool registry
- MCP resource/tool projection을 포함한 기본 MCP 계층

특히 base tool set에는 `AgentTool`, file tools, bash, web fetch/search, MCP resource tools가 포함된다. 즉 external build의 본질은 "단일-shot CLI"가 아니라 여전히 local agent host다.

반대로 다음은 "핵심 아키텍처"로 적을 때 주의를 줘야 한다.

- build에서 아예 제거될 수 있는 voice/bridge/kairos류
- ant flavor에서만 보이는 internal surfaces
- external에도 코드가 남지만 opt-in 없이는 dormant인 swarm/teammate 경로

## 9. permission surface 자체도 build에 따라 달라진다

[src/types/permissions.ts](/Users/zpro/02_dev/02_oss/my-cc/src/types/permissions.ts)는 `INTERNAL_PERMISSION_MODES`에 `auto`를 넣을지 여부를 `feature('TRANSCRIPT_CLASSIFIER')`로 결정한다.

즉 build flag는 UI 노출만 바꾸는 것이 아니다.

- 허용 가능한 permission mode enum
- 설정 파일의 유효 값
- 세션 복원 시 받아들일 수 있는 상태 공간

자체가 줄거나 늘어난다.

## 10. high-impact feature family는 따로 분류해 두는 게 좋다

현재 소스에서 영향력이 큰 플래그 묶음은 대략 아래처럼 보인다.

- agent/runtime family: `KAIROS`, `PROACTIVE`, `AGENT_TRIGGERS`
- distributed family: `BRIDGE_MODE`, `SSH_REMOTE`, `DIRECT_CONNECT`
- orchestration family: `COORDINATOR_MODE`, swarm/in-process teammate 관련 분기
- context family: `CONTEXT_COLLAPSE`, `HISTORY_SNIP`, `CACHED_MICROCOMPACT`, `REACTIVE_COMPACT`
- UI/input family: `VOICE_MODE`, `TERMINAL_PANEL`, `WEB_BROWSER_TOOL`

이 분류는 해석이다. 다만 문서화할 때 이런 family 단위로 묶어두면 "왜 특정 파일에 조건부 import가 이렇게 많은가"를 설명하기 쉬워진다.

## 11. 문서화할 때는 네 종류로 나눠 적는 편이 안전하다

이 저장소의 기능을 설명할 때는 각 항목을 아래 셋 중 하나로 표시하는 것이 좋다.

- 항상 존재: external 기준으로도 항상 포함되는 구조
- compile-time 조건부 존재: 특정 feature/build flavor에서만 번들에 포함되는 구조
- runtime 조건부 존재: external에도 코드가 남지만 opt-in/gate가 있어야 살아나는 구조
- 항상 포함되지만 runtime dormant: 코드와 import는 있으나 기본값으로 비활성인 구조

이 구분이 없으면 문서가 쉽게 두 가지 오류를 만든다.

- external 사용자에게 internal-only 기능을 기본 구조처럼 설명하는 오류
- runtime-only dormant 기능을 compile-time 미포함 기능처럼 설명하는 오류
- 반대로 소스에는 clearly 존재하는 feature-gated 구조를 "없는 것"처럼 설명하는 오류

## 12. 요약

이 프로젝트의 feature flag와 build mode는 주변부 옵션이 아니라 아키텍처를 실제로 바꾸는 층이다.

- `feature()`는 번들 포함 여부를 결정한다
- internal/ant 분기는 제품 flavor를 나눈다
- GrowthBook/env/settings는 runtime 활성화를 결정한다
- external build에도 local host, turn kernel, permission core, base tools, MCP 기본 계층은 남는다
- 일부 distributed/orchestration 계층은 compile-time 제거가 아니라 runtime dormant 상태로 남는다

따라서 이 코드베이스를 읽을 때 "무슨 기능이 있나"보다 먼저 "어떤 빌드와 어떤 gate 조합에서 그 기능이 존재하나"를 묻는 편이 정확하다.
