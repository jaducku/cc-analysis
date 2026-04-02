# Permissions, Sandbox, And Policy

## 이 문서가 답하는 질문

- `ToolPermissionContext`는 어떤 불변 조건을 가지는가?
- allow/deny/ask, auto/plan/bypass는 어디서 실제로 강제되는가?
- trust, sandbox, org policy는 어떤 순서로 적용되는가?

## 핵심 결론

이 프로젝트의 permission system은 단일 "허용 여부 함수"가 아니다. live하게 변하는 policy object와 여러 decision surface가 겹친 control plane이다. 최소 다섯 층이 엮인다.

1. trust boundary
2. 초기 `ToolPermissionContext` 조립
3. 런타임 permission update와 persistence
4. mode transition state machine
5. tool-specific permission + sandbox policy

실제 tool 실행 시에는 `permissions.ts`가 이 층들을 순차적으로 평가하고, `useCanUseTool.tsx`가 그 결과를 interactive prompt, coordinator flow, async-agent fallback과 연결한다. 중요한 점은 permission context가 startup 시점에 한 번 만들어지고 끝나는 snapshot이 아니라, REPL, permission prompt, session restore, sandbox approval을 거치며 계속 변하는 세션 정책 객체라는 점이다.

## 관련 핵심 파일

- [src/Tool.ts](/Users/zpro/02_dev/02_oss/my-cc/src/Tool.ts)
- [src/hooks/useCanUseTool.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useCanUseTool.tsx)
- [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)
- [src/components/permissions/ExitPlanModePermissionRequest/ExitPlanModePermissionRequest.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/components/permissions/ExitPlanModePermissionRequest/ExitPlanModePermissionRequest.tsx)
- [src/utils/permissions/PermissionUpdate.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/permissions/PermissionUpdate.ts)
- [src/utils/permissions/PermissionPromptToolResultSchema.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/permissions/PermissionPromptToolResultSchema.ts)
- [src/utils/permissions/permissionSetup.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/permissions/permissionSetup.ts)
- [src/utils/permissions/permissions.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/permissions/permissions.ts)
- [src/utils/sandbox/sandbox-adapter.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/sandbox/sandbox-adapter.ts)
- [src/tools/BashTool/shouldUseSandbox.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools/BashTool/shouldUseSandbox.ts)
- [src/interactiveHelpers.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/interactiveHelpers.tsx)

## 1. trust는 permission보다 앞선 상위 경계다

[src/interactiveHelpers.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/interactiveHelpers.tsx)의 `showSetupScreens()`는 trust dialog를 permission mode보다 상위의 경계로 취급한다.

이 단계가 끝나기 전에는 다음이 완전히 열리지 않는다.

- full env vars 적용
- MCP approval
- CLAUDE.md external include 승인
- telemetry after trust
- LSP manager

해석:
trust는 특정 tool call의 승인 여부가 아니라 "이 세션에서 로컬 환경을 실행/참조해도 되는가"를 정하는 precondition이다.

## 2. ToolPermissionContext는 live session policy object다

[src/Tool.ts](/Users/zpro/02_dev/02_oss/my-cc/src/Tool.ts)의 `ToolPermissionContext`는 아래를 포함한다.

- `mode`
- `additionalWorkingDirectories`
- `alwaysAllowRules`
- `alwaysDenyRules`
- `alwaysAskRules`
- `isBypassPermissionsModeAvailable`
- `isAutoModeAvailable`
- `strippedDangerousRules`
- `shouldAvoidPermissionPrompts`
- `awaitAutomatedChecksBeforeDialog`
- `prePlanMode`

해석:
이 구조는 단순 "현재 모드"가 아니라, 세션 전체의 permission policy object다. 특히 `strippedDangerousRules`, `prePlanMode`, `shouldAvoidPermissionPrompts`처럼 과거 상태와 실행 환경까지 들고 있으므로, 이것은 정적 설정 구조체보다 runtime control surface에 가깝다.

## 3. permissionSetup.ts는 초기 컨텍스트를 조립한다

[src/utils/permissions/permissionSetup.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/permissions/permissionSetup.ts)의 `initializeToolPermissionContext(...)`는 초기 컨텍스트를 만든다.

여기서 하는 일은 다음과 같다.

- CLI tool list 파싱
- base tool preset 처리
- symlinked working directory를 추가 작업 디렉터리로 반영
- bypass mode availability 판정
- auto mode availability 및 gate 판정
- disk settings에서 permission rule 로드
- overly broad shell rule 감지
- auto mode에서 dangerous rule 감지
- `applyPermissionRulesToPermissionContext(...)`로 규칙 주입
- `--add-dir`와 settings의 additionalDirectories 검증 후 적용

즉 초기 permission context는 CLI, settings, filesystem 현실, feature gate를 합친 결과물이다.

## 4. permission update는 in-memory mutation과 persistence로 나뉜다

[src/utils/permissions/PermissionUpdate.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/permissions/PermissionUpdate.ts)는 permission 변경을 두 단계로 분리한다.

- `applyPermissionUpdate(...)`, `applyPermissionUpdates(...)`는 메모리 안의 context만 바꾼다.
- `persistPermissionUpdate(...)`, `persistPermissionUpdates(...)`는 저장 가능한 destination일 때만 디스크에 기록한다.

여기서 중요한 제약은 destination마다 성격이 다르다는 점이다.

- `userSettings`, `projectSettings`, `localSettings`는 persistence 가능
- `session`, `cliArg`는 runtime-only
- `policySettings`, `flagSettings`, `command`는 사실상 읽기 전용 source에 가깝다

해석:
permission 변경은 "규칙을 추가했다" 한 문장으로 끝나지 않는다. 메모리의 live context를 바꾸는 것과, 재시작 후에도 남을 설정을 바꾸는 것은 분리되어 있다.

추가로 [src/utils/permissions/permissions.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/permissions/permissions.ts)의 `syncPermissionRulesFromDisk(...)`는 초기 setup의 additive 적용과 다르게 replacement 성격을 가진다. 즉 startup에서는 규칙을 context에 누적 주입하고, settings 재동기화 때는 해당 source의 기존 규칙을 비운 뒤 새 디스크 상태로 갈아끼운다.

## 5. mode는 초기화 때와 런타임 전환 때 모두 검증된다

### 초기 결정

`initialPermissionModeFromCLI(...)`는 다음을 고려해 mode를 정한다.

- CLI flag
- settings defaultMode
- bypass disable gate
- auto mode circuit breaker
- CCR 제약

### 런타임 전환

`transitionPermissionMode(...)`와 `prepareContextForPlanMode(...)`는 plan/auto/bypass 전환 시 side effect를 묶어서 처리한다.

- plan mode 진입/이탈
- auto mode active flag on/off
- dangerous rule strip / restore
- `prePlanMode` 저장

해석:
mode는 enum 하나가 아니라 side effect를 가진 state machine이다.

## 6. dangerous permissions는 auto mode 진입 시 제거된다

`permissionSetup.ts`는 auto mode에서 classifier를 우회할 수 있는 규칙을 dangerous로 본다.

대표 예시는 다음과 같다.

- `Bash(*)`
- `Bash(python:*)`
- `PowerShell(iex:*)`
- `Agent(*)`

이 규칙들은 `stripDangerousPermissionsForAutoMode(...)`에서 제거되고, auto mode를 빠져나오면 `restoreDangerousPermissions(...)`로 되돌린다.

해석:
auto mode는 단순히 prompt 방식만 바꾸는 것이 아니라 permission context 자체를 변형한다.

## 7. permissions.ts는 실제 허용 판단 파이프라인이다

[src/utils/permissions/permissions.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/permissions/permissions.ts)의 `hasPermissionsToUseToolInner(...)`를 기준으로 보면, 평가 순서는 대략 이렇다.

1. tool-level deny rule
2. tool-level ask rule
3. tool-specific `checkPermissions(...)`
4. tool implementation deny
5. requiresUserInteraction / content-specific ask / safetyCheck 보호
6. bypassPermissions mode 허용
7. tool-level allow rule 허용
8. 나머지를 `ask`로 변환

이 순서가 중요하다. bypass mode보다 먼저 적용되는 deny/ask/safety check가 존재한다.

## 8. bypassPermissions도 모든 것을 무시하지는 않는다

`hasPermissionsToUseToolInner(...)`를 보면 bypassPermissions는 step 2a에 있다. 즉 그 전에 걸리는 것들은 여전히 유효하다.

예를 들면 다음은 bypass-immune 성격을 가진다.

- tool-level deny
- content-specific ask rule
- safety check
- user interaction required tool

해석:
이 구조는 bypass mode를 "완전 무시 모드"가 아니라 "나중 단계 prompt를 생략하는 모드"로 만든다.

## 9. auto mode는 prompt 대신 classifier를 끼워 넣는다

`hasPermissionsToUseTool(...)`는 `ask` 결과에 대해 auto mode일 경우 classifier 흐름을 탄다.

주요 단계는 다음과 같다.

- acceptEdits fast-path 시도
- safe-tool allowlist fast-path 시도
- classifier API 호출
- denial tracking 업데이트
- classifier unavailable / transcript too long / denial limit 처리

즉 auto mode는 prompt의 반대말이 아니라, ask decision 이후의 "대체 의사결정기"다.

## 10. headless/async agent는 prompt 대신 hook 또는 auto-deny를 쓴다

`shouldAvoidPermissionPrompts`가 켜져 있으면 `runPermissionRequestHooksForHeadlessAgent(...)`가 먼저 실행되고, 그마저 결정이 없으면 auto-deny로 떨어진다.

여기서 hook이 `updatedPermissions`를 함께 반환하면, 시스템은 그 결과를 즉시 in-memory context에 적용하고, persistence 가능한 destination은 디스크에도 기록한다.

해석:
interactive path와 headless path는 같은 permission pipeline을 공유하지만, 마지막 decision surface가 다르다.

## 11. useCanUseTool.tsx는 permission decision을 UI와 연결한다

[src/hooks/useCanUseTool.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useCanUseTool.tsx)는 `hasPermissionsToUseTool(...)` 결과를 받아 다음을 분기한다.

- 바로 allow
- config deny
- coordinator pre-check
- swarm worker forwarding
- speculative classifier result 사용
- interactive permission dialog 표시

특히 `awaitAutomatedChecksBeforeDialog`가 켜져 있으면 이 hook은 단순 dialog host가 아니라, coordinator와 classifier의 선행 결정을 기다린 뒤 마지막에만 사용자 프롬프트를 띄우는 dispatcher가 된다.

즉 permission evaluation과 permission interaction은 분리되어 있지만, 이 hook에서 다시 합쳐진다.

## 12. REPL과 permission prompt surface는 context를 런타임에 계속 갱신한다

[src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)의 `setToolPermissionContext(...)`는 새 context를 AppState에 기록한 뒤, 대기 중인 permission queue를 전부 다시 검사한다.

이 점이 중요하다.

- permission update는 future call에만 영향을 주는 것이 아니다
- 이미 대기 중이던 tool request도, context가 바뀌면 즉시 재판정될 수 있다
- `preserveMode` 옵션은 worker 쪽에서 임시 변형한 context가 coordinator의 canonical mode까지 덮어쓰지 않게 한다

즉 permission context는 "설정 화면에서만 바뀌는 값"이 아니라, REPL event loop 안에서 살아 움직이는 상태다.

런타임 mutation이 실제로 발생하는 표면은 여러 군데다.

- permission dialog allow 결과가 `updatedPermissions`를 포함할 때
- permission prompt tool result가 session/local/user/project destination을 함께 반환할 때
- web fetch sandbox permission을 승인할 때
- 세션 복원 메시지에서 mode와 allowed prompts를 다시 주입할 때

[src/utils/permissions/PermissionPromptToolResultSchema.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/permissions/PermissionPromptToolResultSchema.ts)는 prompt tool 결과를 받아 `applyPermissionUpdates(...)`와 `persistPermissionUpdates(...)`를 같이 호출한다. [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)의 sandbox approval path도 같은 패턴을 따른다. 먼저 AppState의 live context를 바꾸고, 그 뒤 필요한 destination에 기록하며, 마지막에는 `SandboxManager.refreshConfig()`까지 호출해 실제 실행기 설정을 갱신한다.

## 13. worker는 canonical context를 직접 바꾸지 않고 overlay를 얹을 수 있다

[src/tools/AgentTool/runAgent.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools/AgentTool/runAgent.ts)의 `agentGetAppState()`는 parent의 `toolPermissionContext`를 그대로 mutate하지 않고, 읽을 때만 변형된 context를 돌려준다.

대표 overlay는 다음과 같다.

- agent definition의 `permissionMode`
- `shouldAvoidPermissionPrompts`
- `awaitAutomatedChecksBeforeDialog`
- agent-scoped `allowedTools`

중요한 점은 이 값들이 parent coordinator의 canonical `AppState.toolPermissionContext`에 자동으로 write-back되지 않는다는 것이다. 그래서 [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)의 `setToolPermissionContext(...)`는 `preserveMode` 옵션을 따로 둔다. worker가 transformed context를 들고 permission-rule update를 요청해도 coordinator의 실제 mode까지 덮어쓰지 않게 하려는 장치다.

반면 worker가 자기 세션의 canonical context를 직접 갖는 경우도 있다. [src/utils/swarm/teammateInit.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/swarm/teammateInit.ts)는 teammate session startup에서 team-wide allowed path를 그 세션의 `AppState.toolPermissionContext`에 바로 적용한다.

해석:

- 현재 세션의 canonical source of truth는 그 세션의 `AppState.toolPermissionContext`
- subagent overlay는 `getAppState()` 위에 얹힌 execution-local view
- persisted settings는 future session을 위한 backing store
- session metadata는 full context가 아니라 mode 같은 외부 표시용 subset

즉 "permission context의 source of truth"는 한 점이 아니라 계층화돼 있지만, 최소한 coordinator와 subagent 사이에서는 overlay와 canonical state가 일부러 분리되어 있다.

## 14. external session metadata와 internal mode 표현은 일부러 다를 수 있다

[src/components/permissions/ExitPlanModePermissionRequest/ExitPlanModePermissionRequest.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/components/permissions/ExitPlanModePermissionRequest/ExitPlanModePermissionRequest.tsx)의 `buildPermissionUpdates(...)`는 mode를 session update로 외부화할 때 `toExternalPermissionMode(...)`를 거친다. 이 경로에서는 internal `auto`가 external `default`로 serialize될 수 있다.

[src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)의 세션 복원 경로가 다시 internal mode를 `auto`로 덮어쓰고 dangerous rule strip을 재적용하는 이유가 여기에 있다.

해석:
permission mode는 "한 값이 어디서나 같은 문자열로 보존된다"는 단순 모델이 아니다. 세션 저장용 표현과 런타임 execution용 표현이 다를 수 있다.

## 15. sandbox는 별도 control plane이 아니라 permission과 교차한다

[src/utils/sandbox/sandbox-adapter.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/sandbox/sandbox-adapter.ts)는 Claude Code 설정을 sandbox-runtime 설정으로 변환한다.

여기에는 다음이 포함된다.

- network allow/deny domains
- filesystem allowRead / allowWrite / denyRead / denyWrite
- settings 파일과 `.claude/skills` 보호
- policySettings 기반 managed-only 제한

즉 sandbox는 하위 실행기이지만, 상위 설정/정책 시스템과 직접 연결된다.

## 16. BashTool은 sandbox 결합 지점을 보여준다

[src/tools/BashTool/shouldUseSandbox.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools/BashTool/shouldUseSandbox.ts)는 sandbox 사용 여부를 결정한다.

- sandbox global enable 여부
- explicit override
- excluded commands

[src/tools/BashTool/BashTool.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/tools/BashTool/BashTool.tsx)는 이 판단을 실제 실행과 표시 모두에 사용한다.

- `userFacingName`에서 `SandboxedBash` 표시
- `checkPermissions`에서 bash-specific permission 흐름 사용
- 실행 후 sandbox violation annotation 추가

해석:
sandbox는 shell tool에 대해 "권한 판단", "실행 환경", "결과 표시"를 동시에 바꾸는 교차 계층이다.

## 17. rule은 tool visibility에도 영향을 준다

[src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)의 `filterToolsByDenyRules(...)`는 MCP 서버 prefix rule까지 반영해서 tool 자체를 prompt에 노출하지 않게 할 수 있다.

즉 permission은 call-time gate일 뿐 아니라 exposure-time gate이기도 하다.

## 18. 정리

이 프로젝트의 permission system은 아래 순서로 이해하면 된다.

1. trust로 세션 실행 가능 여부를 정함
2. `permissionSetup.ts`가 초기 permission context를 조립
3. `PermissionUpdate.ts` 계층이 live context mutation과 persistence를 분리
4. mode transition이 context를 계속 변형
5. coordinator canonical context와 worker overlay를 구분해서 봐야 함
6. `permissions.ts`가 실제 allow/deny/ask/classifier 흐름을 평가
7. `useCanUseTool.tsx`와 REPL이 그 결과를 UI/coordinator/headless surface와 연결
8. sandbox는 특히 BashTool에서 permission과 실행을 동시에 규정

즉 permission, policy, sandbox는 분리된 세 기능이 아니라 하나의 control plane을 구성한다. 그 중심은 static config가 아니라, 세션 동안 계속 갱신되는 `ToolPermissionContext`다.
