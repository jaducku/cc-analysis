# Open Questions

## 현재 열린 질문

### 1. REPL orchestration은 장기적으로 `QueryEngine` 쪽으로 수렴할 것인가, 아니면 의도적으로 이원화된 구조인가?

현재까지 추적한 바로는 공통 turn machine은 [src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)에 있고, [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts)는 headless/SDK용 conversation wrapper다. `QueryEngine`과 REPL의 주석 모두 future convergence를 암시하지만, 실제 구현은 아직 다르다. REPL은 live MCP/tool freshness와 interactive permission/UI side effect를 직접 들고 있고, headless host는 transcript persistence와 SDK projection을 직접 가진다. 남은 질문은 이 차이를 host adapter 수준으로 흡수할 계획인지, 아니면 의도적으로 두 orchestration shell을 유지할 것인지다.

### 2. 어떤 필드는 의도적으로 dual-home이고, 어떤 필드는 externalize-only인가?

현재까지의 해석으로는 `AppState`가 render-aware session control surface이고 `bootstrap/state`가 process-wide ledger에 가깝다. 다만 패턴은 하나가 아니다. `mainLoopModel`은 bootstrap/state의 `mainLoopModelOverride`와 연결되지만, permission mode는 bootstrap/state가 아니라 `sessionState.ts`의 external metadata/status 채널로만 외부화된다. 남은 질문은 어떤 필드들이 장기적으로 dual-home으로 유지될지, 그리고 `mainLoopModelForSession`처럼 AppState only인 override가 의도된 경계인지다.

### 3. permission context의 source of truth는 coordinator, worker, session metadata 중 어디에 놓여 있는가?

초기화, mode transition, prompt 결과, sandbox approval, 세션 복원 경로까지는 추적했다. 남은 질문은 worker가 임시로 변형한 context와 coordinator의 canonical context가 어디까지 동기화되어야 하는지, 그리고 externalized mode 표현과 internal execution mode의 분리가 장기 설계인지 여부다.

### 4. MCP는 capability plane인가 control plane인가?

표면적으로는 확장 capability지만, 실제로는 trust, approval, enterprise policy, pending state와 깊게 얽혀 있다.

### 5. compact 계층은 장기적으로 하나의 전략으로 수렴하는 중인가, 아니면 의도적으로 여러 경로를 병렬 유지하는가?

selection rule 자체는 많이 좁혀졌다. 남은 질문은 session memory compaction, context collapse, reactive compact, legacy full compact가 점진적으로 한 체계로 수렴하는 중인지, 아니면 서로 다른 failure mode를 담당하는 병렬 계층으로 유지될 것인지다.

### 6. REPL은 어디까지 coordinator이고 어디부터 renderer인가?

[src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)가 너무 많은 책임을 가진다. 상태 관리, permission host, streaming consumer, prompt submitter, MCP orchestration이 모두 엮여 있다.

### 7. feature flag가 꺼진 external build에서 "본질적 아키텍처"는 어디까지 남는가?

현재 관찰상 많은 서브시스템이 조건부다. 따라서 문서화할 때 "핵심 구조"와 "실험/내부 운영 구조"를 분리해야 한다.

### 8. 왜 일부 feature-gated compaction 구현이 현재 checkout에 보이지 않는가?

[src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)와 compact 계층 코드는 `reactiveCompact`, `snipCompact`, `cachedMicrocompact` 경로를 계속 참조한다. 하지만 현재 `src/services/compact/` 디렉터리에는 대응 구현 파일이 없다. internal-only 분리, 생성 산출물, 브랜치 차이 중 무엇인지 확인이 필요하다.

## 다음 조사 우선순위

1. REPL host와 QueryEngine host의 수렴 여부
2. dual-home field와 externalize-only field의 경계
3. worker-local permission overlay와 coordinator ownership
4. bridge/remote/swarm 비교
5. MCP가 capability plane에서 control plane으로 넘어오는 정확한 경계
