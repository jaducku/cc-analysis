# Agent OS 모델

## 이 문서가 답하는 질문

- 왜 이 프로젝트를 단순 CLI가 아니라 "Agent OS"로 보는가?
- 코드베이스를 읽을 때 어떤 계층 모델이 가장 설명력이 높은가?

## 핵심 결론

이 코드베이스의 본질은 "명령 실행기"가 아니라 "대화형 에이전트 런타임"이다. 사용자는 터미널에서 상호작용하지만, 내부적으로는 다음이 결합되어 있다.

- 세션을 유지하는 대화 커널
- 모델이 사용할 수 있는 capability registry
- 권한/정책/신뢰 경계
- UI/REPL, headless SDK, remote/bridge 같은 여러 실행 표면
- MCP, plugin, skill, subagent 같은 확장 메커니즘

따라서 디렉터리 구조만 따라가면 전체가 잘 안 보이고, "런타임 조합" 기준으로 봐야 한다.

## 관련 핵심 파일

- [src/entrypoints/cli.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/entrypoints/cli.tsx)
- [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)
- [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)
- [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts)
- [src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)
- [src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts)
- [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)
- [src/Tool.ts](/Users/zpro/02_dev/02_oss/my-cc/src/Tool.ts)

## 제안하는 계층 모델

### 1. Boot / Session Setup Layer

프로세스 시작, 설정 활성화, trust dialog, 원격 설정, 정책, MCP config, startup prefetch를 담당한다.

- 진입점은 [src/entrypoints/cli.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/entrypoints/cli.tsx), [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx), [src/entrypoints/init.ts](/Users/zpro/02_dev/02_oss/my-cc/src/entrypoints/init.ts)다.
- 이 레이어는 "세션을 실행 가능한 상태로 만든다".

### 2. Interaction Surface Layer

사용자나 외부 시스템이 세션에 접근하는 표면이다.

- 인터랙티브 TUI: [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)
- 헤드리스/SDK: [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts), `print` 경로
- remote/bridge: `src/bridge/`, `src/remote/`

같은 엔진을 여러 입력/출력 표면이 공유하는 구조에 가깝다.

### 3. Conversation Kernel

실제 한 턴의 질의, 스트리밍, tool loop, compaction, token/cost 흐름을 책임진다.

- 공통 turn machine의 중심은 [src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)
- 헤드리스 conversation wrapper는 [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts)

해석:
`query.ts`는 interactive와 headless가 공유하는 turn kernel이고, `QueryEngine`은 headless/SDK 표면에서 그 앞뒤의 session state, transcript persistence, SDK message 변환을 감싸는 shell에 가깝다. REPL은 아직 이 shell을 재사용하지 않고 자체 orchestration을 갖고 있다. 다만 [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts)와 [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)의 주석을 보면, 장기적으로 host interface를 더 수렴시키려는 흔적은 분명하다. 반면 REPL은 scrollback/UI side effect를 유지해야 하고, `QueryEngine`은 headless bounded-memory host로서 compact 이후 과거 메시지를 적극 절단하므로, host shell 전체가 하나로 합쳐질지는 아직 불확실하다.

### 4. Capability Plane

모델이나 사용자가 호출 가능한 능력의 집합이다.

- slash command registry: [src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts)
- built-in tool registry: [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)
- tool type system: [src/Tool.ts](/Users/zpro/02_dev/02_oss/my-cc/src/Tool.ts)

중요한 점은 이 집합이 정적이지 않다는 것이다.

- built-in commands
- skill dir commands
- bundled skills
- plugin commands
- dynamic skills
- MCP tools/resources

가 런타임에 합성된다.

### 5. Control Plane

권한, 신뢰, 정책, 안전 규칙을 강제하는 레이어다.

- permission context
- allow/deny/ask rules
- auto/plan/bypass modes
- trust dialog
- sandbox
- org policy

이 레이어가 중요한 이유는 capability의 노출 자체를 바꾼다는 점이다. 즉 "호출 시 거절"만이 아니라 "모델이 애초에 못 보게 함"도 포함된다.

### 6. Extension Plane

외부 기능과 운영 모드를 늘리는 레이어다.

- MCP
- plugins
- skills
- swarm / subagent
- remote / bridge

이 프로젝트의 확장성은 부가 기능이 아니라 아키텍처 중심에 가깝다.

## 왜 CLI보다 Agent OS에 가까운가

### 상태를 오래 유지한다

- 세션 메시지
- file state cache
- permission context
- app state
- cost / token metrics
- MCP connection state

가 한 번의 명령으로 사라지지 않고 세션 단위로 유지된다.

### capability가 동적으로 조립된다

[src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts)와 [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)는 단순 export 목록이 아니라 런타임 capability assembler에 가깝다.

### trust/policy가 1급 개념이다

[src/interactiveHelpers.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/interactiveHelpers.tsx)의 trust dialog 흐름은 "사용자 입력 받기 전에 보여주는 안내창"이 아니라 실행 환경을 열어줄지 결정하는 보안 경계다.

### UI가 엔진에 종속되지 않고 엔진과 상호작용한다

[src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)는 단순 렌더러가 아니라 입력 해석, query orchestration, tool permission UI, MCP/remote 상태와 직접 연결된다.

## 코드 읽기 원칙

- `commands/`, `tools/`, `services/`를 분리해서만 읽지 말고 "한 턴이 지나가는 경로"로 읽는다.
- `feature()`가 많으므로 "항상 존재하는 아키텍처"와 "빌드/플래그에 따라 나타나는 아키텍처"를 구분한다.
- 인터랙티브 경로와 헤드리스 경로가 어느 정도 공유되고 어디서 갈라지는지 계속 추적한다.

## 다음 문서 연결

- 부트 경로: [02-boot-and-session-start.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/02-boot-and-session-start.md)
- 턴 실행 경로: [03-turn-lifecycle.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/03-turn-lifecycle.md)
- 코드베이스 지도: [90-codebase-map.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/90-codebase-map.md)
