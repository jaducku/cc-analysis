# Open Questions

## 현재 열린 질문

### 1. REPL과 `QueryEngine`은 어디까지 수렴할 수 있고, 어디서부터는 제품 표면 차이로 남는가?

현재까지 추적한 바로는 공통 turn machine은 [src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)에 있고, [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts)는 headless/SDK용 conversation wrapper다. `QueryEngine`과 REPL의 주석 모두 future convergence를 암시하지만, 실제 구현은 아직 다르다. REPL은 live MCP/tool freshness와 interactive permission/UI side effect, fullscreen scrollback을 직접 들고 있고, headless host는 transcript persistence, SDK projection, compact 이후 bounded-memory truncation을 직접 가진다. 남은 질문은 이 차이 중 얼마까지를 host adapter 수준으로 공통화할 수 있고, 얼마부터는 UI host와 headless host의 의도적 차이로 남겨야 하는지다.

### 2. dual-home의 예외 규칙은 얼마나 좁은가?

이 질문은 많이 줄었다. 현재까지의 소스 근거상 ownership rule은 대체로 다음과 같다. UI가 구독하는 canonical session control은 `AppState`, process-global ledger는 `bootstrap/state`, 외부 surface가 projection만 필요할 때는 metadata/config externalization이다. `mainLoopModel`은 dual-home이지만, permission mode는 externalize-only이고 `mainLoopModelForSession`은 AppState only다. 남은 질문은 `mainLoopModel`처럼 non-React synchronous getter path 때문에 dual-home이 필요한 필드가 앞으로 더 있는지, 아니면 이것이 의도적으로 매우 좁은 예외인지다.

### 3. permission context의 source of truth는 coordinator, worker, session metadata 중 어디에 놓여 있는가?

초기화, mode transition, prompt 결과, sandbox approval, 세션 복원 경로까지는 추적했다. 현재까지는 "현재 세션의 canonical source는 `AppState.toolPermissionContext`"라는 해석이 가장 강하다. 다만 `runAgent.ts`는 worker-local overlay를 `getAppState()` 위에만 얹고, session metadata는 mode 같은 subset만 외부화한다. 남은 질문은 이런 overlay/canonical 분리가 장기 설계인지, 그리고 coordinator와 worker 사이에서 어떤 update만 write-back되어야 하는지다.

### 4. MCP는 어디까지 capability translation이고 어디부터 governance/control substrate인가?

지금까지 추적한 바로는 `client.ts`는 명확히 translation plane이다. 반면 trust screen 이후의 `.mcp.json` approval, `config.ts`의 policy-aware merge, channel gate, permission relay, deny rule 기반 exposure filtering은 control plane 성격이 강하다. 남은 질문은 이 분리가 장기적으로 더 명확해질지, 아니면 MCP를 의도적으로 capability plane과 governance plane이 겹치는 하위 시스템으로 유지할 것인지다.

### 5. compact 계층은 장기적으로 하나의 전략으로 수렴하는 중인가, 아니면 의도적으로 여러 경로를 병렬 유지하는가?

selection rule 자체는 많이 좁혀졌다. 남은 질문은 session memory compaction, context collapse, reactive compact, legacy full compact가 점진적으로 한 체계로 수렴하는 중인지, 아니면 서로 다른 failure mode를 담당하는 병렬 계층으로 유지될 것인지다.

### 6. REPL local state와 AppState의 경계는 장기적으로 어디까지 유지될까?

[src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)는 coordinator라는 점은 거의 분명해졌다. 남은 질문은 그 안에서도 `messagesRef` 같은 REPL-local eager mirror와 AppState store 경계가 장기 설계인지다. 특히 transcript/current-value 계층이 앞으로도 REPL local ref에 남을지, 아니면 공통 host adapter로 더 끌어올려질지가 아직 완전히 닫히지 않았다.

### 7. feature flag가 꺼진 external build에서 "본질적 아키텍처"는 어디까지 남는가?

이 질문은 조금 좁혀졌다. local CLI host, turn kernel, permission core, base tools, MCP 기본 계층은 external에도 남는 쪽으로 보인다. 반면 bridge/kairos/voice처럼 compile-time으로 제거될 수 있는 층과, swarm처럼 external에도 코드가 남지만 runtime opt-in이 필요한 층이 섞여 있다. 남은 질문은 어떤 dormant subsystem을 "핵심 아키텍처의 일부"로 문서화할지에 대한 기준이다.

### 8. 누락된 compaction 부속 모듈은 내부 분리인가, 아니면 현재 워크스페이스가 부분 스냅샷인가?

[src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts), [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts), [src/services/api/claude.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/api/claude.ts), [src/services/compact/microCompact.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/compact/microCompact.ts)는 `reactiveCompact`, `snipCompact`, `cachedMicrocompact`, `snipProjection`을 실제 import 대상으로 계속 참조한다. 하지만 현재 워크스페이스의 `src/services/compact/`에는 대응 파일이 없다. 남은 질문은 이 불일치를 ant-only/internal source split로 봐야 하는지, 아니면 현재 워크스페이스 자체가 compaction adjunct 일부를 생략한 부분 스냅샷인지다.

## 다음 조사 우선순위

1. REPL host와 QueryEngine host의 수렴 여부
2. dual-home field와 externalize-only field의 경계
3. worker-local permission overlay와 coordinator ownership
4. MCP capability translation과 governance/control substrate의 경계
5. feature flag가 꺼진 external build에서 남는 최소 distributed/runtime core
