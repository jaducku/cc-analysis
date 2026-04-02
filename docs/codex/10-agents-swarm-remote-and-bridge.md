# Agents, Swarm, Remote, And Bridge

## 이 문서가 답하는 질문

- subagent/team/swarm은 어떤 운영 모델을 구현하는가?
- remote session과 bridge mode는 어떤 문제를 해결하는가?
- main thread agent와 teammate worker는 어떤 점이 다른가?

## 핵심 결론

이 코드베이스에서 "agent"는 단일 query loop의 별칭이 아니다. 최소 다섯 가지 실행 토폴로지가 공존한다.

1. 현재 REPL을 소유한 main-thread agent
2. 같은 프로세스 안에서 fork된 subagent
3. 팀 문맥과 별도 backend를 가진 teammate/swarm worker
4. 실행 위치가 네트워크 너머로 이동한 remote session
5. 여러 child session을 수용하고 relaying하는 bridge host

즉 이 프로젝트의 Agent OS 해석은 "에이전트를 어떻게 하나 더 띄우는가"보다 "같은 제어면을 다른 실행 토폴로지에 어떻게 투영하는가"에 가깝다. `AgentTool`, `runAgent`, swarm backend, `RemoteSessionManager`, bridge 계층이 모두 이 문제를 서로 다른 층에서 풀고 있다.

## 관련 핵심 파일

- [src/tools/AgentTool/AgentTool.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/tools/AgentTool/AgentTool.tsx)
- [src/tools/AgentTool/runAgent.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools/AgentTool/runAgent.ts)
- [src/tools/shared/spawnMultiAgent.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools/shared/spawnMultiAgent.ts)
- [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)
- [src/bridge/bridgeMain.ts](/Users/zpro/02_dev/02_oss/my-cc/src/bridge/bridgeMain.ts)
- [src/bridge/sessionRunner.ts](/Users/zpro/02_dev/02_oss/my-cc/src/bridge/sessionRunner.ts)
- [src/remote/RemoteSessionManager.ts](/Users/zpro/02_dev/02_oss/my-cc/src/remote/RemoteSessionManager.ts)

## 1. AgentTool은 "subagent 실행기"보다 넓은 위임 표면이다

[src/tools/AgentTool/AgentTool.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/tools/AgentTool/AgentTool.tsx)를 보면 `AgentTool`의 입력은 단순 `prompt`만 받지 않는다.

- `description`
- `prompt`
- `subagent_type`
- model override
- `run_in_background`
- `name`, `team_name`, `mode`
- `isolation`
- `cwd`

특히 `isolation`은 외부 빌드에서는 `worktree`만, internal/ant 빌드에서는 `worktree | remote`를 허용한다. 즉 AgentTool은 항상 같은 의미의 "작업 위임"을 나타내지만, 실제 실행 표면은 build flavor와 feature gate에 따라 달라진다.

해석:
AgentTool은 "새 프로세스를 띄우는 도구"가 아니라, 로컬 fork, background agent, teammate, remote agent를 하나의 capability 이름 아래 묶는 universal delegation surface다.

## 2. runAgent는 subagent용 경량 query kernel이다

[src/tools/AgentTool/runAgent.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools/AgentTool/runAgent.ts)는 child agent가 실제로 어떤 상태를 상속하고 어떤 상태를 잘라내는지 보여준다.

핵심 동작은 다음과 같다.

- parent 메시지/컨텍스트를 clone 또는 fork
- `getUserContext()`와 `getSystemContext()`를 다시 조립
- read-only 성격의 agent에서는 `claudeMd`, `gitStatus`를 생략 가능
- permission mode override 허용
- frontmatter skill preload
- parent MCP에 더해 agent-specific MCP를 additive하게 연결
- subagent용 system prompt 생성
- sidechain transcript와 metadata 기록
- 완료 시 agent 전용 MCP, hooks cleanup 수행

즉 subagent는 parent의 완전한 복제본이 아니다. 같은 Agent OS control plane 안에서 제한된 context, policy, capability를 가진 scoped runtime이다.

## 3. background agent는 단순 async task가 아니라 로컬 작업 런타임이다

[src/tools/AgentTool/AgentTool.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/tools/AgentTool/AgentTool.tsx)에는 `async_launched` 상태와 local agent task 등록 흐름이 존재한다.

- foreground agent는 즉시 결과를 돌려준다
- background agent는 task registry에 등록된다
- progress tracker와 notification queue를 통해 상태를 노출한다
- output file 경로를 반환해 나중에 결과를 읽게 한다

해석:
background agent는 "나중에 끝날 수도 있는 함수 호출"이 아니라, main thread 바깥에서 계속 진행되는 local runtime이다. 이 점에서 task subsystem과 agent subsystem이 겹친다.

## 4. teammate/swarm은 backend-pluggable multi-agent runtime이다

[src/tools/shared/spawnMultiAgent.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools/shared/spawnMultiAgent.ts)는 teammate 생성이 ad-hoc shell spawn이 아니라 별도 orchestration 계층임을 보여준다.

여기서 중요한 점은 다음과 같다.

- tmux backend와 in-process backend를 감지하고 선택한다
- parent 세션의 permission mode를 전파한다
- `--model`, `--settings`, `--plugin-dir`, `--chrome` 같은 상위 CLI 문맥을 전파한다
- teammate model은 `inherit`을 포함해 leader 모델과 결합해서 해석한다
- task registry, mailbox, team file, pane layout 같은 보조 상태를 같이 관리한다

즉 swarm은 단순히 agent 여러 개를 띄우는 기능이 아니라, "팀 문맥을 가진 다중 작업자 환경"을 backend abstraction 위에서 제공하는 런타임이다.

여기서 transport 자체도 backend별로 다르다.

- pane backend
  teammate 프로세스를 pane에 띄우고, 초기 prompt와 후속 메시지는 mailbox 파일로 전달한다.
- in-process backend
  같은 Node.js 프로세스 안에서 task를 등록하고 AsyncLocalStorage 기반 context로 격리한다.

즉 swarm의 핵심 추상화는 네트워크 transport가 아니라 "teammate executor/backend"다.

## 5. main thread agent와 teammate는 권한과 도구 경계도 다르다

[src/constants/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/constants/tools.ts)를 보면 subagent와 teammate에 허용되는 도구 집합이 분리돼 있다.

- 일반 agent는 `AgentTool`, `TaskOutputTool`, `TaskStopTool` 등 재귀/메인스레드 결합 도구가 금지된다
- async agent는 별도 allowlist를 쓴다
- in-process teammate는 `TaskCreate`, `TaskGet`, `SendMessage` 같은 팀 협업용 도구를 추가로 허용받는다
- coordinator mode는 다시 더 좁은 tool subset만 남긴다

해석:
이 구조에서 "에이전트 종류"는 프롬프트 성격만이 아니라 tool boundary와 control boundary를 함께 뜻한다.

## 6. remote session은 UI 위치와 실행 위치를 분리한다

[src/remote/RemoteSessionManager.ts](/Users/zpro/02_dev/02_oss/my-cc/src/remote/RemoteSessionManager.ts)는 remote session이 단순 message forwarding이 아님을 보여준다.

이 매니저는 최소 세 가지를 동시에 처리한다.

- WebSocket으로 remote SDK stream 구독
- HTTP POST로 사용자 이벤트 전송
- `can_use_tool` permission request/response 왕복

즉 remote mode에서도 중요한 control-plane 의미론은 유지된다.

- remote 쪽이 tool permission을 요청한다
- local controller가 승인/거절을 결정한다
- 그 결과를 단순화된 permission response로 다시 remote에 돌려준다

해석:
remote session은 "원격 셸 접속"이 아니라, agent execution plane을 네트워크 너머로 옮기면서도 local control plane을 유지하려는 구조다. 중요한 점은 [src/remote/RemoteSessionManager.ts](/Users/zpro/02_dev/02_oss/my-cc/src/remote/RemoteSessionManager.ts)가 세션을 직접 실행하지 않는다는 것이다. 이 객체는 remote worker의 host가 아니라, local viewer/controller 쪽의 session manager다.

## 7. bridge는 세션 host이자 protocol relay다

[src/bridge/bridgeMain.ts](/Users/zpro/02_dev/02_oss/my-cc/src/bridge/bridgeMain.ts)와 [src/bridge/sessionRunner.ts](/Users/zpro/02_dev/02_oss/my-cc/src/bridge/sessionRunner.ts)를 같이 보면 bridge mode의 역할이 더 분명해진다.

bridge는 다음 상태를 직접 관리한다.

- active session map
- work id와 ingress token
- heartbeat와 reconnect
- session title과 timeout
- worktree 생성/정리
- 여러 child CC session spawn

`sessionRunner.ts`는 child Claude Code 프로세스를 실제로 띄우고, NDJSON stream에서 activity를 추출하며, child가 보낸 per-tool permission request를 bridge/server 쪽으로 다시 relay한다. 이때 child 환경에는 `CLAUDE_CODE_ENVIRONMENT_KIND=bridge`가 주입된다.

또한 [src/bridge/bridgeMain.ts](/Users/zpro/02_dev/02_oss/my-cc/src/bridge/bridgeMain.ts)를 보면 bridge는 단순 relay 이상이다.

- 서버 work poll / ack / reconnect를 직접 수행한다
- CCR v2 worker register와 ingress token refresh를 관리한다
- 세션별 worktree 생성과 정리를 담당한다
- child stdin으로 token refresh와 control message를 밀어 넣는다
- session archive와 environment deregister까지 책임진다

해석:
bridge는 "원격 REPL 화면 전송"이 아니라, 원격 작업을 수용하는 worker host이자 protocol adapter다. `remote`가 local controller 쪽 manager라면, `bridge`는 remote worker 쪽 supervisor에 가깝다.

## 8. swarm, remote, bridge는 control plane의 배치가 서로 다르다

셋 다 분산 실행처럼 보이지만, 실제 배치는 크게 다르다.

### swarm

- session ownership: leader와 teammate가 모두 로컬에 있다
- execution host: pane backend 또는 in-process backend
- transport: mailbox, tmux/iTerm pane command, AppState task registry
- permission control: 각 teammate가 자기 세션 context를 가지되, leader의 mode/CLI flags를 상속한다

### remote

- session ownership: 원격 세션이 실행을 소유하고 로컬은 controller/viewer다
- execution host: remote worker 또는 원격 CCR session
- transport: WebSocket 수신 + HTTP POST 송신 + control response
- permission control: remote가 request를 올리고 local controller가 최종 승인한다

### bridge

- session ownership: bridge daemon이 child session들을 실제로 host한다
- execution host: bridge가 spawn한 child Claude Code process
- transport: server work queue + SDK URL + child stdout NDJSON + child stdin control
- permission control: child의 per-tool request를 bridge가 상위 서버/클라이언트로 relay한다

즉 셋의 차이는 "로컬이냐 원격이냐"보다 누가 세션 lifecycle을 소유하는가에 있다.

- swarm: local team runtime
- remote: local controller attached to foreign runtime
- bridge: local daemon acting as remote runtime host

## 9. main.tsx는 이 토폴로지들을 런타임 모드로 노출한다

[src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)를 보면 remote, assistant, ssh, bridge 관련 분기가 매우 초기에 나타난다.

- `--remote`, `--teleport`는 CCR 세션 create/resume 흐름으로 들어간다
- remote TUI gate가 꺼져 있으면 세션 정보만 출력하고 끝난다
- assistant attach flow는 viewer/controller 성격의 remote config를 만든다
- REPL AppState에는 bridge 연결, outbound-only, session active, session URL 같은 상태가 별도로 있다

즉 분산/원격 관련 기능은 REPL 바깥의 부가 기능이 아니라, startup 단계에서 세션 모드를 바꾸는 1급 런타임 분기다.

## 10. 이 프로젝트의 agent 토폴로지는 이렇게 구분하면 읽기 쉽다

- main-thread agent: 현재 REPL과 AppState를 소유하는 기본 세션
- subagent: parent 문맥을 일부 상속하지만 독립 query loop를 가진 child runtime
- background agent: local task registry에 등록되는 장수명 child runtime
- teammate/swarm worker: 팀 문맥과 별도 backend를 가진 협업 worker
- remote session: 실행은 원격, 제어는 로컬에 남는 분리형 세션
- bridge: 여러 remote/child session을 수용하고 relaying하는 host

이 구분이 필요한 이유는 각 토폴로지가 서로 다른 tool allowlist, permission surface, persistence 방식, session ownership을 갖기 때문이다.

## 11. 요약

이 프로젝트에서 agent는 하나의 객체가 아니라 여러 실행 토폴로지의 공통 인터페이스다.

- `AgentTool`은 위임 진입점
- `runAgent`는 scoped subagent kernel
- `spawnMultiAgent`는 swarm backend adapter
- `RemoteSessionManager`는 local controller 쪽 remote-session manager
- bridge 계층은 child session host + relay

특히 분산 실행 계층은 아래처럼 구분해야 혼동이 줄어든다.

- swarm은 backend-pluggable local multi-agent runtime
- remote는 execution plane을 원격에 두고 control plane을 로컬에 남기는 attach model
- bridge는 execution plane 자체를 수용하는 daemon host

즉 이 코드베이스를 Agent OS로 읽으려면 "질의 루프가 하나 더 돈다"가 아니라 "동일한 control plane이 여러 실행 위치와 수명 모델 위에서 재사용된다"는 관점이 필요하다.
