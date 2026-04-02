# Turn Lifecycle

## 이 문서가 답하는 질문

- 사용자가 프롬프트를 제출하면 어떤 경로를 타는가?
- slash command, plain prompt, queued command는 어디서 갈라지는가?
- query loop와 tool loop는 어떻게 연결되는가?

## 핵심 결론

한 턴은 대략 아래 파이프라인으로 흐른다.

1. REPL 입력 수집
2. `onSubmit`에서 immediate/remote/special case 분기
3. `handlePromptSubmit`에서 query guard 예약
4. `processUserInput`에서 입력 해석과 message 생성
5. interactive 경로는 `onQuery`, headless 경로는 `QueryEngine.submitMessage()`에서 turn prelude를 구성
6. 두 경로 모두 최종적으로 `query()`에 들어가 모델 호출과 streaming loop를 실행
7. tool use가 나오면 `runTools()`로 permission check + tool execution
8. tool result를 다시 메시지로 넣고 loop 지속
9. terminal state에서 turn 종료

즉 "입력 처리"와 "질의 실행"은 분리되어 있으며, 그 사이를 메시지 배열이 잇는 구조다. 중요한 건 실제 turn machine은 [src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)에 있고, [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts)는 그 앞뒤에 headless conversation state와 SDK 메시지 계층을 덧씌운 wrapper라는 점이다. 더 좁히면 공통 커널은 `processUserInput(...) -> query(...) -> runTools(...)`이고, divergence는 그 앞단의 context assembly와 뒤단의 event projection에서 시작된다.

## 관련 핵심 파일

- [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)
- [src/utils/handlePromptSubmit.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/handlePromptSubmit.ts)
- [src/utils/processUserInput/processUserInput.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/processUserInput/processUserInput.ts)
- [src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)
- [src/services/tools/toolOrchestration.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/tools/toolOrchestration.ts)
- [src/services/tools/toolExecution.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/tools/toolExecution.ts)
- [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts)

## 1. REPL의 onSubmit는 단순 submit handler가 아니다

[src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)의 `onSubmit`은 먼저 여러 특수 경로를 처리한다.

- immediate local-jsx slash command
- speculation accept
- remote mode message forwarding
- 일반 interactive submit

즉 사용자가 Enter를 눌렀다고 해서 바로 모델 질의로 가지 않는다.

## 2. handlePromptSubmit는 "입력 해석 orchestration" 계층이다

[src/utils/handlePromptSubmit.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/handlePromptSubmit.ts)는 다음을 담당한다.

- `QueryGuard.reserve()`로 동시 턴 실행 차단
- queued command batch 처리
- pasted content 정리
- exit / immediate command 예외 처리
- `processUserInput(...)` 호출
- 결과로 나온 `newMessages`를 `onQuery(...)`로 전달

중요한 점은 여기서 아직 모델 호출이 일어나지 않을 수 있다는 것이다. local-only slash command는 `shouldQuery = false`로 끝날 수 있다.

## 3. processUserInput는 입력을 "메시지"로 번역한다

[src/utils/processUserInput/processUserInput.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/processUserInput/processUserInput.ts)는 입력을 해석해서 아래를 만든다.

- 사용자 메시지
- attachment 메시지
- system/progress 메시지
- `shouldQuery`
- turn-local allowed tools
- model override
- effort override

또한 이 단계에서 다음이 처리된다.

- slash command parsing
- image block resize/normalization
- pasted content expansion
- user prompt submit hooks

해석:
이 파일은 "문자열 입력 처리"가 아니라 "turn intent normalization" 레이어다.

## 4. onQuery는 REPL과 shared turn machine의 경계다

[src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)의 `onQuery` / `onQueryImpl`은 다음을 담당한다.

- concurrent query guard 진입
- 새 메시지를 transcript state에 append
- allowedTools를 store에 반영
- `ToolUseContext` 생성
- `getSystemPrompt()`, `getUserContext()`, `getSystemContext()` 로딩
- `buildEffectiveSystemPrompt(...)` 호출
- `query(...)` async generator 순회
- streaming event를 `onQueryEvent`로 UI에 반영

이 시점에서 REPL은 단순 렌더러를 넘어서 turn coordinator 역할을 한다.

## 5. query.ts는 실제 turn loop다

[src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)의 `query()` / `queryLoop()`는 turn 전체를 순환시킨다.

여기에는 다음이 포함된다.

- 메시지/API payload 정규화
- context append/prepend
- token budget 추적
- stop hook 처리
- auto/reactive compaction
- tool use summary 생성
- max output tokens recovery

즉 이 파일은 단순 API wrapper가 아니라 "모델-툴-메시지 순환 루프"다. interactive REPL과 headless SDK가 실제로 공유하는 핵심은 이 레이어다.

## 6. tool use가 나오면 runTools가 툴 레이어로 넘어간다

[src/services/tools/toolOrchestration.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/tools/toolOrchestration.ts)는 tool call들을 batch로 나눈다.

- concurrency-safe tool은 병렬 batch
- 나머지는 직렬 batch

핵심은 "모든 tool call을 같은 방식으로 실행하지 않는다"는 점이다. 읽기 전용 성격의 tool은 병렬 최적화가 들어간다.

## 7. runToolUse는 permission + execution + telemetry의 결합 지점이다

[src/services/tools/toolExecution.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/tools/toolExecution.ts)는 개별 tool call을 실행한다.

여기서는 대략 다음이 일어난다.

- tool lookup
- permission decision
- hook 실행
- telemetry/span 시작
- 실제 tool call
- progress / result message 생성
- error normalization

즉 permission은 tool 밖에서만 처리되지 않고, execution orchestration 자체에 깊게 결합되어 있다.

## 8. permission check는 UI와 연결된다

[src/hooks/useCanUseTool.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useCanUseTool.tsx)는 `hasPermissionsToUseTool(...)` 결과에 따라 아래를 분기한다.

- config 기반 allow
- config 기반 deny
- ask -> interactive dialog / coordinator / swarm worker 처리

따라서 permission decision은 순수 함수가 아니라 UI queue, bridge callback, classifier state와 연결된 흐름이다.

## 9. QueryEngine은 shared loop 위에 얹힌 headless conversation wrapper다

[src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts)는 conversation-scoped state를 유지하면서 `submitMessage()`를 제공한다.

- mutable messages
- read file cache
- cumulative usage
- permission denials

하지만 내부 구조를 보면 이것은 `query()`의 대체 구현이라기보다, headless/SDK 표면에 필요한 prelude와 postlude를 감싼 wrapper에 가깝다.

- `fetchSystemPromptParts(...)`로 prompt prefix를 직접 조립한다
- `processUserInput(...)`를 직접 호출해 slash command와 attachment를 처리한다
- `allowedTools`를 `AppState.toolPermissionContext.alwaysAllowRules.command`에 반영한다
- transcript persistence와 replay message를 관리한다
- 그 다음 실제 모델-툴 루프는 `query({ querySource: 'sdk' })`로 위임한다
- `ask()`는 다시 `QueryEngine`의 one-shot convenience wrapper다

해석:
REPL 경로는 `REPL -> query()`, headless 경로는 `print.ts -> ask() -> QueryEngine.submitMessage() -> query()`의 모양이다. 둘은 별개 엔진 둘이 아니라, shared turn machine 하나와 서로 다른 orchestration shell 둘로 보는 편이 더 정확하다.

## 10. 현재 수렴 상태는 "공통 커널 + 분리된 host"에 가깝다

코드 주석만 봐도 수렴 의도는 드러난다.

- [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts)는 `QueryEngine`을 "future phase에서 REPL도 사용할 수 있는 standalone class"로 설명한다.
- [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)의 `getToolUseContext()` 주석도 freshness를 React render cycle과 분리해 "future headless conversation loop"에 대비한다고 적는다.

하지만 현재는 host 책임이 꽤 다르다.

- REPL host
  live `store.getState()`를 기준으로 tool/MCP freshness를 유지하고, permission dialog, prompt queue, spinner, notification, API metrics 같은 UI side effect를 직접 가진다.
- headless host
  transcript persistence, replay ack, SDK status/system message, read-file cache seed/merge, system init message를 직접 관리한다.

여기에 더 중요한 비대칭이 있다.

- REPL은 compact boundary 이후에도 fullscreen scrollback을 위해 이전 메시지 구간을 일정 범위 유지한다.
- `QueryEngine`은 snip replay와 compact boundary 처리 시 `mutableMessages`를 잘라 장기 headless 세션의 메모리 사용을 직접 제한한다.

즉 둘의 차이는 "아직 리팩터링이 덜 됐다"만이 아니라, UI scrollback host와 headless bounded-memory host라는 제품 표면 차이에서도 나온다.

따라서 현재 구조를 가장 정확히 표현하면 "커널은 이미 공유되고, host interface는 일부 수렴 중이지만, persistence/presentation 경계 때문에 host shell 자체는 당분간 분리될 가능성이 높다"이다.

## 11. 이 구조가 시사하는 것

### 메시지가 핵심 인터페이스다

각 계층은 함수 호출보다 message list를 매개로 연결되는 경우가 많다.

### UI와 엔진이 느슨하게 분리되어 있지 않다

REPL은 입력기이면서 coordinator이고, permission dialog host이며, streaming event consumer다.

반대로 headless path는 `QueryEngine`이 그 역할을 일부 가져간다. 즉 REPL과 QueryEngine은 둘 다 엔진이 아니라, shared loop 앞뒤를 감싸는 서로 다른 host 성격을 가진다.

### turn 처리와 session 처리가 섞여 있다

한 턴의 로직 중간에도 session-wide state가 갱신된다.

- app state
- permission context
- cost/usage
- MCP state

## 요약

한 턴을 추적할 때는 아래 경로를 기본 축으로 잡으면 된다.

`interactive: REPL onSubmit -> handlePromptSubmit -> processUserInput -> onQuery -> query() -> runTools() -> message append -> turn 종료`

`headless: print.ts -> ask() -> QueryEngine.submitMessage() -> processUserInput -> query() -> runTools() -> SDKMessage yield`

이 둘 가운데 진짜 공통 커널에 가장 가까운 것은 [src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)다.
