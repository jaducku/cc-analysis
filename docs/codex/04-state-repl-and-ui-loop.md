# State, REPL, And UI Loop

## 이 문서가 답하는 질문

- REPL은 어디까지 UI이고 어디부터 coordinator인가?
- `AppState`와 `bootstrap/state`는 어떤 관계인가?
- Ink/React는 어떤 상태를 직접 소유하고, 어떤 상태는 전역 bootstrap 상태에 두는가?

## 핵심 결론

이 프로젝트의 인터랙티브 표면은 전형적인 "React UI + 단일 store" 구조가 아니다. 상태는 최소 네 층으로 나뉜다.

1. React binding 계층
2. UI-agnostic `AppState` store
3. REPL local state와 ref
4. `bootstrap/state`의 process-global session state

이 중 REPL은 단순 렌더러가 아니라 네 층을 중재하는 coordinator다. `AppState`는 React 안에서만 쓰이는 상태 타입이 아니라 interactive와 headless가 공유하는 session control surface이고, `bootstrap/state`는 렌더링과 무관한 process-wide ledger다. 다만 `AppState`의 모든 값이 같은 방식으로 외부화되지는 않는다. permission mode는 session metadata/SDK stream으로 외부화되고, main model은 일부가 bootstrap/state와 이중 보관되며, UI preference는 global config로 persist된다.

## 관련 핵심 파일

- [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)
- [src/state/AppState.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/state/AppState.tsx)
- [src/state/AppStateStore.ts](/Users/zpro/02_dev/02_oss/my-cc/src/state/AppStateStore.ts)
- [src/state/store.ts](/Users/zpro/02_dev/02_oss/my-cc/src/state/store.ts)
- [src/state/onChangeAppState.ts](/Users/zpro/02_dev/02_oss/my-cc/src/state/onChangeAppState.ts)
- [src/bootstrap/state.ts](/Users/zpro/02_dev/02_oss/my-cc/src/bootstrap/state.ts)
- [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)
- [src/hooks/useMainLoopModel.ts](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useMainLoopModel.ts)
- [src/utils/sessionState.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/sessionState.ts)
- [src/hooks/useMergedTools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useMergedTools.ts)
- [src/hooks/useMergedCommands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useMergedCommands.ts)
- [src/utils/toolPool.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/toolPool.ts)

## 1. `createStore()` 자체는 React와 무관하다

[src/state/store.ts](/Users/zpro/02_dev/02_oss/my-cc/src/state/store.ts)의 `createStore()`는 매우 얇은 custom external store다.

- `getState`
- `setState`
- `subscribe`

만 제공한다. Zustand나 Redux 같은 외부 상태 라이브러리 대신, 최소 기능 store를 직접 만든 구조다.

중요한 점은 이 구현이 React를 전혀 모른다는 것이다. `createStore()`는 UI 라이브러리와 독립적인 generic state container다.

## 2. `AppStateProvider`는 store 위에 얹힌 React adapter다

[src/state/AppState.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/state/AppState.tsx)는 이 store를 React context에 넣고, `useSyncExternalStore` 기반 selector hook을 제공한다.

여기서 추가로 보이는 역할은 다음과 같다.

- nested provider 금지
- mount 시 bypass-permissions 상태 보정
- settings change watcher를 구독해 store에 반영
- `MailboxProvider`, `VoiceProvider` 같은 session-scoped context와 함께 묶기

즉 `AppState.tsx`는 상태 저장소 그 자체라기보다 store를 React 수명주기와 연결하는 adapter layer다.

## 3. 같은 `AppState` schema가 headless 경로에서도 재사용된다

[src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)를 보면 print/headless 경로도 `createStore(headlessInitialState, onChangeAppState)`를 직접 만든다.

이 점이 중요하다.

- interactive 경로는 `AppStateProvider` + hook으로 store를 읽는다
- headless 경로는 같은 store를 React 없이 직접 읽고 쓴다
- 두 경로 모두 `onChangeAppState`를 공유한다

해석:
`AppState`는 "React 전용 상태"가 아니라, React가 interactive 경로에서 소비하는 session state schema다.

## 4. AppStateStore는 renderable state를 넘어 session control surface를 품고 있다

[src/state/AppStateStore.ts](/Users/zpro/02_dev/02_oss/my-cc/src/state/AppStateStore.ts)의 `AppState`는 상당히 크다. 범주를 나누면 다음과 같다.

- UI/뷰 상태
  `expandedView`, `footerSelection`, `viewSelectionMode`, notification queue
- capability 상태
  `mcp`, `plugins`, `agentDefinitions`
- transcript 주변 상태
  `tasks`, `todos`, `fileHistory`, `attribution`
- permission 관련 상태
  `toolPermissionContext`, `denialTracking`, worker permission queues
- runtime mode 상태
  `kairosEnabled`, `fastMode`, `effortValue`, `isUltraplanMode`
- bridge/remote 상태
  `remoteConnectionStatus`, `replBridge*`

즉 `AppState`는 순수 UI state가 아니라 "사용자 조작으로 바뀌고, 화면과 동기화되어야 하는 session control surface"에 가깝다.

## 5. `onChangeAppState`는 범용 mirror bus가 아니라 선택된 outward sync choke point다

[src/state/onChangeAppState.ts](/Users/zpro/02_dev/02_oss/my-cc/src/state/onChangeAppState.ts)는 `AppState` 변경 중 일부를 외부 시스템으로 반영한다. 하지만 이것을 "AppState 전체를 bootstrap/state로 미러링하는 버스"로 읽으면 과장이다.

대표적인 outward sync는 다음과 같다.

- `toolPermissionContext.mode` 변화 시 CCR external metadata와 SDK status stream에 통지
- `mainLoopModel` 변화 시 settings 저장 + bootstrap의 `mainLoopModelOverride` 갱신
- `expandedView`, `verbose`, `tungstenPanelVisible` 같은 UI 설정의 글로벌 저장
- settings 변경 시 auth/cache/env 재적용

해석:
`AppState`는 내부 렌더용 사본이 아니라, 사용자가 바꾸는 세션 제어값의 주요 surface다. 다만 `onChangeAppState`가 하는 일은 선택된 필드의 outward sync뿐이다. permission mode는 `sessionState.ts` 경유 외부 metadata 채널로 나가고, `mainLoopModel`만 bootstrap/state의 global read path와 연결된다. 임의의 `AppState` 필드가 자동으로 bootstrap/state에 복제되는 구조는 아니다.

## 6. bootstrap/state는 process-global session ledger다

[src/bootstrap/state.ts](/Users/zpro/02_dev/02_oss/my-cc/src/bootstrap/state.ts)는 매우 많은 getter/setter를 제공한다.

대표 범주는 다음과 같다.

- cwd / originalCwd / projectRoot
- sessionId / parentSessionId
- total cost / duration / token counters
- telemetry provider / tracer / counters
- global flags
  `isInteractive`, `clientType`, `sessionSource`, `sdkBetas`, `isRemoteMode`
- session-level latches
  `sessionTrustAccepted`, `sessionPersistenceDisabled`, `hasExitedPlanMode`
- cached prompt-related state
  `cachedClaudeMdContent`, prompt cache latches, last request IDs

해석:
이 파일은 React 수명주기 밖에서도 살아야 하는 세션 전역 메타데이터 저장소다. 카운터, telemetry, trust, cwd, prompt-cache latch처럼 "렌더링이 소유할 이유가 없는 상태"가 여기에 남아 있다.

## 7. `mainLoopModel` 계층은 세 가지 ownership 패턴을 동시에 보여준다

[src/hooks/useMainLoopModel.ts](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useMainLoopModel.ts)는 UI가 `AppState.mainLoopModel`과 `mainLoopModelForSession`을 읽어 실제 모델명을 계산하게 한다.

여기서 역할은 셋으로 갈린다.

- `AppState.mainLoopModel`
  사용자 기본 선택이다. interactive 초기 state는 [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)에서 `initialMainLoopModel`로 seed된다.
- `AppState.mainLoopModelForSession`
  세션 한정 override다. `useMainLoopModel()`에서 `mainLoopModel`보다 우선하며, `onChangeAppState`가 settings나 bootstrap/state로 persist하지 않는다.
- `bootstrap/state.mainLoopModelOverride`
  non-React code가 즉시 읽는 전역 override다. `onChangeAppState`는 `mainLoopModel` 변화만 여기에 반영한다.

즉 ownership은 대략 이렇게 보인다.

- UI와 사용자 기본 선택의 source: `AppState.mainLoopModel`
- React 내부의 세션 우선 override: `AppState.mainLoopModelForSession`
- React 밖 utility가 읽는 즉시값: `bootstrap/state.mainLoopModelOverride`

이 구조는 "renderable choice"와 "global read path"를 분리한 결과에 가깝다. 동시에 `mainLoopModelForSession`이 bootstrap/state에 mirror되지 않는다는 점은, 모든 모델 관련 상태가 이중 보관되는 것도 아니라는 뜻이다.

## 8. 실제 패턴은 둘이 아니라 최소 네 가지다

관찰상 이 코드베이스의 상태 ownership은 다음 네 패턴으로 나뉜다.

### AppState only

- UI가 구독해야 하는 것
- REPL 렌더링에 직접 영향을 주는 것
- headless/interactive 모두에서 세션 제어값으로 다뤄지지만 외부화가 필요 없는 것
- `setAppState(prev => ...)`로 비교적 빈번하게 갱신되는 것

예:

- `mainLoopModelForSession`
- footer selection, view selection, 대부분의 local view state

### AppState -> external metadata/config

- 세션 외부 surface가 알아야 하지만 bootstrap/state getter를 둘 필요는 없는 것

예:

- `toolPermissionContext.mode` -> `sessionState.ts`의 metadata/status listener
- `expandedView`, `verbose`, `tungstenPanelVisible` -> global config

### AppState + bootstrap/state dual-home

- UI도 읽고 React 밖 코드도 즉시 읽어야 하는 것

예:

- `mainLoopModel` -> `AppState.mainLoopModel` + `bootstrap/state.mainLoopModelOverride`

### bootstrap/state only

- React 밖에서도 접근해야 하는 것
- headless/SDK/telemetry/hook/system code가 공통으로 읽는 것
- 세션 메타데이터나 카운터처럼 글로벌한 것

예:

- cost/token counter
- cwd/project/session identity
- prompt cache latch와 telemetry 상태

즉 `AppState`는 render-aware session control surface, `bootstrap/state`는 process-wide session ledger라는 큰 틀은 맞다. 다만 실제 동작은 "둘 중 어디 소유냐"보다 "외부화가 필요한가, React 밖 즉시 read가 필요한가"라는 기준으로 더 잘 설명된다.

## 9. REPL은 이 둘을 연결하는 coordinator다

[src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)는 단순히 `useAppState()`만 쓰지 않는다.

- `useAppState` / `useSetAppState` / `useAppStateStore`
- `bootstrap/state`의 getter/setter
- 로컬 `useState`
- 로컬 `useRef`

를 모두 사용한다.

중요한 예시는 `messages`다.

## 10. transcript는 React state보다 ref가 더 강한 source of truth다

REPL은 `messages`를 `useState`로 들고 있지만, 동시에 `messagesRef`를 유지한다. 그리고 `setMessages`를 감싸서 `messagesRef.current`를 즉시 갱신한다.

해석:
여기서는 React state가 진짜 저장소가 아니라 "렌더 projection"이고, ref가 동기 읽기 가능한 현재값 저장소 역할을 한다.

이 패턴을 쓰는 이유는 명확하다.

- functional updater를 큐잉한 직후에도 최신 transcript를 읽어야 함
- query loop, speculation, backgrounding, permission UI가 같은 턴 안에서 즉시 최신 메시지를 봐야 함

즉 REPL은 React 스케줄링 지연을 피하기 위해 메시지에 한해 "eager state mirror"를 쓴다.

## 11. `getToolUseContext()`는 REPL의 핵심 경계 함수다

[src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)의 `getToolUseContext(...)`는 REPL 내부 상태를 엔진/툴 계층이 이해하는 형태로 번역한다.

여기서 하는 일은 다음과 같다.

- `store.getState()`를 직접 읽어 closure-captured snapshot 대신 최신 상태 사용
- `computeTools()`로 최신 MCP/toolPermissionContext를 반영한 툴 목록 계산
- `commands`, `tools`, `mcpClients`, `mcpResources`, `thinkingConfig` 등을 `ToolUseContext.options`로 구성
- `getAppState`, `setAppState`, `setMessages`, `appendSystemMessage`, notification callback 등 UI-연결 함수를 주입

해석:
`ToolUseContext`는 엔진과 UI 사이의 adapter object다.

## 12. `store.getState()` 직독이 반복되는 이유는 freshness를 React 렌더와 분리하려는 것이다

REPL 안에는 `getToolUseContext()`, remote bridge callback, notification 처리 등에서 `store.getState()`를 직접 읽는 코드가 반복된다.

이 패턴이 뜻하는 바는 분명하다.

- `useAppState()`는 렌더 시점 snapshot을 준다
- long-lived callback은 closure에 묶이면 stale해질 수 있다
- 그래서 REPL은 callback 경계에서 store를 직접 읽어 최신 session control state를 확보한다

해석:
이 구조는 REPL이 React component이면서 동시에 장수명 conversation loop host라는 사실의 부산물이다.

## 13. useMergedTools / useMergedCommands는 REPL-capability projection이다

[src/hooks/useMergedTools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useMergedTools.ts)는 `assembleToolPool()`과 `mergeAndFilterTools()`를 이용해 REPL에서 보일 최종 tool pool을 만든다.

[src/hooks/useMergedCommands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useMergedCommands.ts)는 초기 command와 MCP command를 dedupe merge한다.

즉 REPL은 단지 props로 받은 commands/tools를 표시하는 것이 아니라, 현재 store 상태를 반영한 capability projection을 계속 재계산한다.

## 14. REPL은 renderer라기보다 session shell이다

REPL이 수행하는 책임을 모으면 다음과 같다.

- transcript 상태 관리
- query orchestration
- tool permission dialog host
- MCP 상태 반영
- background session 전환
- notification / overlays / input mode 조정

이 정도면 일반적인 UI component보다 "interactive session shell"이라고 보는 편이 맞다.

## 15. 현재 구조의 장단점

### 장점

- React 렌더링과 process-global 메타데이터를 분리할 수 있다
- interactive와 headless가 같은 `AppState` schema를 공유할 수 있다
- non-React code는 bootstrap/global getter로 즉시값을 읽을 수 있다
- 메시지 transcript의 동기 일관성을 ref로 확보한다

### 단점

- source of truth가 단일하지 않다
- 일부 개념은 AppState와 bootstrap state에 이중 보관되고, 일부는 external metadata로만 빠지므로 ownership 추론이 어렵다
- REPL의 책임이 매우 커져 테스트와 추론 난도가 올라간다

## 요약

이 인터랙티브 계층을 이해할 때는 다음 문장으로 정리하면 된다.

- `AppState`는 React 전용 타입이 아니라 render-aware session control surface다.
- `bootstrap/state`는 process-wide session ledger다.
- `onChangeAppState`는 범용 mirror bus가 아니라 선택된 outward sync choke point다.
- REPL은 둘 사이를 조정하는 coordinator이자 shell이다.
- transcript만큼은 React state보다 `messagesRef`가 더 직접적인 현재값 저장소처럼 쓰인다.
