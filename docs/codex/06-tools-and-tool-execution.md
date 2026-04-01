# Tools And Tool Execution

## 이 문서가 답하는 질문

- built-in tool pool은 어떻게 계산되는가?
- MCP tool은 built-in tool과 어디서 합쳐지는가?
- tool execution에서 concurrency, progress, result storage는 어떻게 다뤄지는가?

## 핵심 결론

이 코드베이스에서 tool은 개별 구현 파일들의 집합이 아니라, `Tool` 인터페이스와 여러 조립 단계를 거쳐 세션별로 노출되는 capability plane이다.

실제 흐름은 다음과 같다.

1. `Tool.ts`가 tool contract를 정의
2. `tools.ts`가 built-in candidate와 first-pass assembled pool을 만든다
3. REPL/headless host가 startup snapshot, live MCP state, mode-specific filter를 다시 얹어 최종 tool pool을 만든다
4. subagent는 부모 pool을 그대로 상속하지 않고 자기 permission mode로 다시 조립한다
5. query loop에서 tool use가 발생하면 orchestration 계층이 실행 배치를 나눈다
6. 개별 tool call은 permission, hooks, telemetry, result rendering을 거쳐 메시지로 환원된다

즉 "tool 목록"은 한 번 계산되는 배열이 아니라, built-in registry -> MCP projection -> host overlay -> agent-specific filter를 거치는 다단계 산출물이다.

## 관련 핵심 파일

- [src/Tool.ts](/Users/zpro/02_dev/02_oss/my-cc/src/Tool.ts)
- [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)
- [src/hooks/useMergedTools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useMergedTools.ts)
- [src/hooks/useMergedClients.ts](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useMergedClients.ts)
- [src/utils/toolPool.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/toolPool.ts)
- [src/services/mcp/client.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/mcp/client.ts)
- [src/services/tools/toolOrchestration.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/tools/toolOrchestration.ts)
- [src/services/tools/toolExecution.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/tools/toolExecution.ts)
- [src/cli/print.ts](/Users/zpro/02_dev/02_oss/my-cc/src/cli/print.ts)
- [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)
- [src/tools/AgentTool/agentToolUtils.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools/AgentTool/agentToolUtils.ts)
- [src/tools/BashTool/BashTool.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/tools/BashTool/BashTool.tsx)
- [src/tools/BashTool/shouldUseSandbox.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools/BashTool/shouldUseSandbox.ts)

## 1. Tool.ts는 단순 타입 파일이 아니다

[src/Tool.ts](/Users/zpro/02_dev/02_oss/my-cc/src/Tool.ts)는 tool 시스템의 contract를 정의한다.

중요한 구성요소는 다음과 같다.

- `ToolPermissionContext`
- `ToolUseContext`
- `Tool` 인터페이스
- `ToolResult`, `ToolProgress`
- `buildTool(...)`

특히 `Tool` 인터페이스는 단순 `call()`만 요구하지 않는다.

- `description`
- `isConcurrencySafe`
- `isReadOnly`
- `checkPermissions`
- `prompt`
- `renderToolUseMessage`
- `renderToolResultMessage`
- `toAutoClassifierInput`

등이 같이 들어 있다.

해석:
tool은 실행 함수라기보다 "모델 노출 + 권한 + UI 렌더 + 실행 의미론"을 함께 가진 capability object다.

## 2. buildTool은 안전한 기본값을 강제한다

[src/Tool.ts](/Users/zpro/02_dev/02_oss/my-cc/src/Tool.ts)의 `buildTool(...)`은 몇 가지 디폴트를 채운다.

- `isEnabled` 기본 `true`
- `isConcurrencySafe` 기본 `false`
- `isReadOnly` 기본 `false`
- `isDestructive` 기본 `false`
- `checkPermissions` 기본 `allow`
- `toAutoClassifierInput` 기본 `''`

중요한 점은 동시성 안전성과 읽기 전용 판정이 기본적으로 fail-closed라는 것이다.

## 3. tools.ts는 built-in tool assembler다

[src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)는 단순 export 리스트가 아니다.

### `getAllBaseTools()`

환경과 feature flag를 반영한 built-in tool 후보 전체를 만든다.

- core tools
- optional tools
- agent/swarm tools
- worktree tools
- REPL/PowerShell/MCP helper tools

### `getTools(permissionContext)`

여기서 실제 built-in tool 노출 집합이 정해진다.

- simple mode 예외 처리
- deny rule 기반 제거
- REPL mode에서 primitive tool 숨김
- `isEnabled()` 결과 반영

즉 모델이 보는 built-in tools는 static list가 아니라 `permissionContext + runtime mode`의 함수다.

여기서 한 가지 미묘한 점이 있다. `getAllBaseTools()`에는 `ListMcpResourcesTool`, `ReadMcpResourceTool` 같은 MCP helper도 들어 있지만, `getTools()`는 이를 special tool로 제외한다. 이 helper들은 "항상 있는 built-in tool"이 아니라, 실제로 resource-capable MCP server가 붙었을 때 MCP projection 단계에서 다시 들어온다.

## 4. MCP tool merge는 별도 단계다

[src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)의 `assembleToolPool(...)`은 built-in tools와 MCP tools를 합친다.

여기서 중요한 규칙은 다음과 같다.

- built-in tools 먼저 계산
- MCP tools에도 deny rule 적용
- built-in / MCP를 partition-sort해서 prompt cache 안정성 유지
- 이름 기준 dedupe

중요한 해석:
`assembleToolPool(...)`은 "공통 1차 조립기"이지, 최종 host-visible tool list 전체는 아니다.

이 함수가 하는 일은 다음 두 가지다.

- built-in side를 `getTools(permissionContext)`로 계산
- live `appState.mcp.tools` 쪽만 deny-filter와 dedupe를 거쳐 붙임

즉 startup snapshot, SDK-only tool, dynamic MCP tool, coordinator/agent filter는 이 단계 바깥에서 한 번 더 처리된다.

## 5. REPL은 startup snapshot과 live MCP state를 둘 다 가진다

[src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)는 interactive startup에서 prefetch한 MCP tool들을 `initialTools` prop으로 [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)에 넘긴다. REPL 쪽에서는 다음 두 층이 공존한다.

- `initialTools`
  startup 시점의 MCP snapshot
- `appState.mcp.tools`
  `useManageMCPConnections`가 비동기로 갱신하는 live MCP state

[src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)의 흐름은 대략 이렇다.

- `localTools = getTools(toolPermissionContext)`
- `combinedInitialTools = [...localTools, ...initialTools]`
- `useMergedTools(combinedInitialTools, mcp.tools, toolPermissionContext)`
- 필요하면 `resolveAgentTools(mainThreadAgentDefinition, mergedTools, false, true)`

[src/hooks/useMergedTools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useMergedTools.ts)는 내부에서 `assembleToolPool(...)`을 호출하고, [src/utils/toolPool.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/toolPool.ts)의 `mergeAndFilterTools(...)`가 `initialTools`를 우선 순위에 두고 다시 dedupe한다.

해석:
REPL의 tool pool은 "현재 AppState만 읽어 계산한 결과"가 아니다. startup 때 이미 잡은 MCP snapshot과, 렌더 이후 계속 들어오는 live MCP state를 겹쳐서 본다.

## 6. turn 실행 직전에는 memoized tool list도 다시 계산된다

REPL은 렌더 시점의 `tools`만 믿지 않는다. [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)의 `getToolUseContext()` 안 `computeTools()`는 `store.getState()`를 다시 읽어 아래를 재실행한다.

- `assembleToolPool(state.toolPermissionContext, state.mcp.tools)`
- `mergeAndFilterTools(combinedInitialTools, assembled, state.toolPermissionContext.mode)`
- 필요 시 `resolveAgentTools(...)`

그리고 `mcpClients`도 [src/hooks/useMergedClients.ts](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useMergedClients.ts)의 memoized 결과를 그대로 쓰지 않고 `mergeClients(initialMcpClients, s.mcp.clients)`로 fresh read한다.

이 구조가 필요한 이유는 명확하다.

- MCP 연결은 REPL 렌더 이후에도 계속 진행된다
- render closure가 잡은 `tools` / `mcpClients`는 turn 시작 시점에는 이미 stale할 수 있다
- 따라서 "표시용 memoized pool"과 "실행 직전 recompute된 pool"이 둘 다 존재한다

해석:
실제 source of truth는 `useMergedTools()`의 반환값 하나가 아니라, turn 직전의 fresh recomputation에 더 가깝다.

## 7. headless / print는 다른 host overlay를 가진다

[src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)의 print 경로는 먼저 `getTools(toolPermissionContext)`로 built-in tool을 만들고, coordinator mode와 structured output 같은 headless 전용 조정을 적용한다.

그 다음 [src/cli/print.ts](/Users/zpro/02_dev/02_oss/my-cc/src/cli/print.ts)의 `buildAllTools(appState)`가 최종 pool을 다시 만든다.

- `assembleToolPool(appState.toolPermissionContext, appState.mcp.tools)`
- `mergeAndFilterTools([...tools, ...sdkTools, ...dynamicMcpState.tools], assembled, mode)`
- `permissionPromptToolName`이 있으면 그 tool은 숨김
- init JSON schema가 있으면 synthetic output tool을 추가

즉 headless host는 REPL과 달리 다음 공급원을 함께 가진다.

- startup built-in tool 집합
- SDK 주입 tool
- 런타임에 추가된 dynamic MCP server의 tool
- 현재 headless store의 `appState.mcp.tools`

해석:
tool assembly는 interactive와 headless가 공통 함수를 공유하지만, host-specific overlay는 분명히 다르다.

## 8. coordinator mode는 tool pool 자체를 바꾼다

[src/utils/toolPool.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/toolPool.ts)의 `applyCoordinatorToolFilter(...)`는 coordinator mode에서 허용되는 tool subset만 남긴다.

이 필터는 REPL 쪽 `mergeAndFilterTools(...)`와 headless 쪽 [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx) 초기 tool setup에서 모두 반영된다.

해석:
tool pool은 단순한 보이기/숨기기가 아니라, 운영 모드별 capability boundary다.

## 9. subagent는 부모 tool pool을 그대로 상속하지 않는다

[src/tools/AgentTool/AgentTool.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/tools/AgentTool/AgentTool.tsx)는 worker의 tool pool을 부모에게서 그대로 복사하지 않는다.

- worker용 `permissionContext.mode`를 별도로 만든다
- `assembleToolPool(workerPermissionContext, appState.mcp.tools)`로 다시 조립한다
- 그 뒤 [src/tools/AgentTool/agentToolUtils.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools/AgentTool/agentToolUtils.ts)의 `resolveAgentTools(...)`가 agent definition의 `tools` / `disallowedTools`를 반영한다

특히 `resolveAgentTools(..., isMainThread = true)`는 main thread에는 sub-agent용 필터를 생략하고, worker 쪽에서만 `filterToolsForAgent(...)`를 적용한다.

해석:
subagent의 capability boundary는 "부모가 현재 보고 있는 tool list"가 아니라, "현재 MCP 상태 + worker permission mode + agent spec"의 함수다.

## 10. MCP projection은 tool helper를 조건부로 주입한다

[src/services/mcp/client.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/mcp/client.ts)의 `getMcpToolsCommandsAndResources(...)`는 server가 resources를 지원할 때만 `ListMcpResourcesTool`과 `ReadMcpResourceTool`을 붙인다.

이때 helper tool은 connection batch 안에서 한 번만 추가된다. 하지만 interactive startup에서는 local MCP prefetch와 claude.ai prefetch를 따로 돌리므로, [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)가 둘을 합칠 때 다시 `uniqBy(..., 'name')`를 해야 한다.

해석:
MCP merge는 "외부 tool을 append"하는 단순 단계가 아니라, helper injection과 cross-batch dedupe까지 포함한 projection 단계다.

## 11. tool execution은 orchestration 레이어를 거친다

[src/services/tools/toolOrchestration.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/tools/toolOrchestration.ts)의 `runTools(...)`는 tool use block을 바로 실행하지 않는다.

먼저 `partitionToolCalls(...)`로 batch를 나눈다.

- `isConcurrencySafe === true`인 연속 tool call은 병렬 batch
- 그 외는 직렬 batch

이 배치 방식은 tool 구현이 선언한 concurrency metadata를 실제 실행 정책에 반영하는 구조다.

## 12. runToolUse는 tool call lifecycle의 중심이다

[src/services/tools/toolExecution.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/tools/toolExecution.ts)는 개별 tool use를 처리한다.

여기서 결합되는 관심사는 다음과 같다.

- tool lookup
- permission/hook 결과 반영
- telemetry/span 기록
- progress message 생성
- tool result block 생성
- 에러 분류와 안전한 메시지화

즉 execution layer는 pure runtime executor가 아니라 control plane과 observability plane이 겹쳐진 지점이다.

## 13. progress는 1급 개념이다

`ToolProgress`, `ProgressMessage`, `renderToolUseProgressMessage`가 별도로 존재하고, orchestration 계층은 `setInProgressToolUseIDs`도 관리한다.

해석:
tool 시스템은 "요청-응답"보다 "스트리밍 작업"을 기본 단위로 설계된 흔적이 강하다.

## 14. 결과는 메시지로 다시 환원된다

tool call 결과는 궁극적으로 message/tombstone/tool_result block 형태로 query loop에 다시 들어간다. 즉 tool 시스템은 독립 서브시스템이 아니라 transcript-driven conversation machine의 일부다.

이 점은 BashTool에서 특히 잘 보인다.

## 15. BashTool은 tool 시스템의 축약판이다

[src/tools/BashTool/BashTool.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/tools/BashTool/BashTool.tsx)를 보면 tool 하나 안에 아래가 모두 들어 있다.

- input validation
- permission check 위임
- sandbox 사용 여부
- progress streaming
- background task 처리
- output persistence
- result-to-message 변환

즉 BashTool은 tool contract가 얼마나 넓은지 보여주는 대표 사례다.

## 16. sandbox는 tool 내부와 permission 레이어 사이에 걸쳐 있다

[src/tools/BashTool/shouldUseSandbox.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools/BashTool/shouldUseSandbox.ts)는 sandbox 사용 여부를 결정한다.

- sandbox globally enabled 여부
- explicit override
- excluded command

를 본다.

해석:
sandbox는 permission 시스템 바깥의 독립 기능이 아니라, BashTool의 실행 정책과 permission rule 해석에 모두 걸친 교차 관심사다.

## 17. 요약

이 프로젝트의 tool 시스템은 아래처럼 이해하면 된다.

- `Tool.ts`: capability contract
- `tools.ts`: built-in registry + 1차 assembled pool
- `assembleToolPool`: built-in + live MCP의 공통 조립
- `useMergedTools` / `mergeAndFilterTools`: host overlay와 coordinator filter
- `getToolUseContext` / `buildAllTools`: turn 직전 fresh recompute
- `resolveAgentTools`: main-thread / worker agent restriction
- `runTools`: concurrency-aware batch orchestration
- `runToolUse`: permission/hook/telemetry를 포함한 개별 실행
- tool 결과는 다시 transcript로 귀환

즉 tool은 "함수 호출 API"가 아니라 "conversation-integrated capability unit"이고, tool pool은 단일 배열이 아니라 host와 mode에 따라 계속 재조립되는 capability surface다.
