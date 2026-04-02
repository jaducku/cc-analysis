# Performance, Cost, And Compaction

## 이 문서가 답하는 질문

- startup에서 무엇을 병렬화하고 무엇을 지연 로딩하는가?
- cost/token 관리는 어느 레이어에 붙어 있는가?
- compact, microcompact, reactive compact는 어떤 목적과 경계를 가지는가?

## 핵심 결론

이 코드베이스가 최적화하는 대상은 단순 "빠른 응답" 하나가 아니다. 최소 네 가지가 동시에 보인다.

1. 첫 렌더와 첫 턴까지의 체감 지연
2. prompt cache hit 가능성
3. 긴 세션에서의 context survivability
4. 비용과 사용량의 지속적 가시성

그래서 startup prefetch, cache-safe prompt 조립, session memory compact, microcompact, autocompact, reactive recovery, cost tracking이 각각 따로 존재하는 것이 아니라 하나의 운영 전략으로 묶여 있다.

특히 compact 계층은 "요약 기능 하나"가 아니다. 이 checkout 기준으로 보이는 선택 규칙은 대략 이렇다.

1. API 직전에는 `tool result budget -> snip -> microcompact -> context collapse -> autocompact` 순서로 압력을 줄인다
2. autocompact와 수동 `/compact`는 모두 session memory compaction을 먼저 시도한다
3. prompt-too-long/media-size 오류가 실제로 터진 뒤에는 reactive recovery가 별도 fallback으로 개입한다
4. 어떤 단계가 성공했는지에 따라 boundary message, cache break detection, 후처리 방식이 달라진다

## 관련 핵심 파일

- [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)
- [src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)
- [src/services/compact/autoCompact.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/compact/autoCompact.ts)
- [src/services/compact/compact.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/compact/compact.ts)
- [src/services/compact/microCompact.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/compact/microCompact.ts)
- [src/services/compact/sessionMemoryCompact.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/compact/sessionMemoryCompact.ts)
- [src/commands/compact/compact.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands/compact/compact.ts)
- [src/cost-tracker.ts](/Users/zpro/02_dev/02_oss/my-cc/src/cost-tracker.ts)
- [src/bootstrap/state.ts](/Users/zpro/02_dev/02_oss/my-cc/src/bootstrap/state.ts)

## 1. startup 최적화의 기준은 "첫 렌더를 막지 않는 것"이다

[src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)의 `startDeferredPrefetches()`는 이름 그대로 첫 렌더 전에 꼭 필요하지 않은 작업을 뒤로 미룬다.

여기서 지연되는 작업은 다음과 같다.

- `initUser()`
- `getUserContext()`
- trust가 허용할 때만의 `getSystemContext()`
- tips, file count, model capabilities
- cloud credential prefetch
- analytics gates 초기화
- official MCP URL prefetch
- settings/skill change detector 시작

코드 주석도 명확하다. 이 작업들은 기능적으로는 유용하지만, 첫 렌더 직전에 child process spawn과 event-loop contention을 늘려 startup 체감을 망칠 수 있다.

## 2. `--bare`와 headless 모드는 성능 전략이 다르다

같은 [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx) 안에서도 모드별 전략이 갈린다.

- `--bare`는 background prefetch 자체를 거의 전부 끈다
- interactive REPL은 사용자가 타이핑하는 시간에 cache-warm 작업을 숨긴다
- headless/print path는 반대로 `getSystemContext()`, `getUserContext()`, `ensureModelStringsInitialized()`를 일찍 시작해서 나중의 `await`와 겹치게 한다

해석:
이 코드베이스는 "prefetch를 많이 한다"가 아니라, 사용자가 무엇을 기다리고 있는지에 따라 prefetch 위치를 다르게 잡는다.

## 3. query loop 앞단에도 경량 압축 단계가 있다

[src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)를 보면 모델 호출 직전 순서가 꽤 정교하다.

대략적인 순서는 다음과 같다.

1. aggregate tool result budget 적용
2. `snip` 적용
3. `microcompact` 적용
4. context collapse projection
5. `autocompact` 여부 판단
6. 그 뒤에 실제 모델 호출

즉 "compact"는 `/compact` 같은 수동 요약 기능만 뜻하지 않는다. query loop 앞단에서 context pressure를 단계적으로 줄이는 여러 방어선이 있다.

추가로 이 순서는 임의가 아니다.

- `snip`이 먼저 돌고, 그 결과로 줄어든 토큰 수는 `snipTokensFreed`로 autocompact threshold 계산에 반영된다
- `microcompact`는 autocompact보다 먼저 돌지만, cached path에서는 로컬 메시지를 바꾸지 않고 API layer용 cache edit만 준비한다
- context collapse는 autocompact보다 먼저 돌며, collapse만으로 임계치 아래로 내려가면 full compact를 피하려는 의도가 주석에 명시돼 있다

## 4. microcompact는 항상 실행되는 요약이 아니라 선택형 pruning 계층이다

[src/services/compact/microCompact.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/compact/microCompact.ts)는 compaction의 가장 가벼운 층이다.

핵심 특징은 다음과 같다.

- compact 대상이 제한돼 있다
  `Read`, shell 계열, `Grep`, `Glob`, `WebSearch`, `WebFetch`, file edit/write 등
- 대화 전체를 요약하지 않는다
- 오래된 tool result content만 비우거나 cache edits로 삭제한다
- `[Old tool result content cleared]` 같은 명시적 표식을 남긴다
- pinned cache edits를 유지해 이후 요청의 cache 안정성을 해치지 않으려 한다

하지만 selection rule을 보면 더 중요하다.

- 먼저 time-based trigger를 본다
- 이 trigger가 발동하면 cached microcompact는 아예 건너뛴다
- cached microcompact는 supported model + main-thread querySource일 때만 돈다
- 이 조건이 맞지 않으면 legacy path 없이 그냥 no-op으로 돌아간다

해석:
microcompact의 목적은 "맥락을 새로 설명하는 것"이 아니라 "비싼 tool output을 얇게 만들어 cache와 컨텍스트를 살리는 것"이다. 그리고 이 계층은 모든 상황에서 동작하는 기본 경로가 아니라, main-thread/warm-cache에 특화된 선택형 경로다.

## 5. time-based microcompact는 warm-cache 가정을 버릴 때 쓰는 경량 fallback이다

`microCompact.ts`의 `maybeTimeBasedMicrocompact(...)`는 마지막 assistant message 이후 gap이 충분히 길면, 오래된 compactable tool result를 직접 비워 버린다.

이 경로의 의미는 명확하다.

- gap이 길면 서버 cache가 이미 식었다고 본다
- 이 경우 cache edit로 prefix를 보존할 이점이 작다
- 따라서 최근 N개만 남기고 나머지 tool result content를 직접 지운다
- 그리고 cached microcompact state를 reset해 다음 turn의 stale delete 시도를 막는다

해석:
time-based microcompact는 "오래 쉬었다가 다시 돌아온 세션"에 대한 cache-cold optimization이다.

## 6. session memory compaction은 full compact보다 먼저 시도되는 별도 경로다

[src/services/compact/autoCompact.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/compact/autoCompact.ts)와 [src/commands/compact/compact.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands/compact/compact.ts)를 같이 보면, autocompact와 수동 `/compact` 모두 `trySessionMemoryCompaction(...)`을 먼저 시도한다.

[src/services/compact/sessionMemoryCompact.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/compact/sessionMemoryCompact.ts)의 역할은 다음과 같다.

- session memory feature가 켜져 있어야 함
- 실제 session memory 내용이 비어 있지 않아야 함
- `lastSummarizedMessageId`와 최소/최대 token, 최소 text-block message 수를 바탕으로 keep range 계산
- 기존 transcript를 요약 API로 다시 보내지 않고 session memory 내용을 compact summary로 사용
- auto path에서는 post-compact token이 threshold 아래인지도 검증

해석:
session memory compaction은 "요약 API를 다시 치는 full compact"보다 싸고 빠른 우선 경로다. 가능할 때는 conversation을 session memory 기반 summary + 최근 tail로 재구성한다.

## 7. full compact는 단순 요약이 아니라 재구성 과정이다

[src/services/compact/compact.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/compact/compact.ts)의 `compactConversation(...)`은 훨씬 무겁다.

이 단계에서는 다음이 같이 일어난다.

- 이미지와 문서 block 제거
- 어차피 다시 주입될 attachment 제거
- API round 기준 메시지 그룹화
- compact 요청 자체가 prompt-too-long일 때 오래된 그룹을 버리고 재시도
- pre/post compact hook 실행
- post-compact 메시지 재구성
- 일부 파일, skill, delta attachment 복원

특히 `POST_COMPACT_MAX_FILES_TO_RESTORE`, `POST_COMPACT_TOKEN_BUDGET`, `POST_COMPACT_MAX_TOKENS_PER_SKILL` 같은 상수는 compact 이후에도 "무엇을 얼마나 다시 붙일 것인가"를 정교하게 제어하고 있음을 보여준다.

즉 full compact는 conversation을 버리는 기능이 아니라, transcript를 더 작은 형태로 재조립하는 recovery procedure다.

## 8. autocompact는 threshold 판정기이자 compaction dispatcher다

[src/services/compact/autoCompact.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/compact/autoCompact.ts)를 보면 autocompact는 단순 "토큰이 많아지면 compact"가 아니다.

주요 규칙은 다음과 같다.

- effective context window에서 summary 출력 여유분을 먼저 뺀다
- `AUTOCOMPACT_BUFFER_TOKENS` 같은 버퍼를 둔다
- `session_memory`, `compact` 같은 query source에서는 재귀를 막는다
- reactive-only mode, context collapse mode에서는 proactive autocompact를 억제한다
- 연속 실패 3회 후 circuit breaker를 걸어 더 이상 API를 두드리지 않는다

그리고 실제 실행 경로도 두 단계다.

- 먼저 `trySessionMemoryCompaction(...)`
- 그게 안 되면 `compactConversation(...)`

해석:
autocompact는 "자동 요약"보다 "장기 세션 보호 정책"에 가깝다. threshold 판정, recursion guard, session-memory fast path, full compact fallback, failure circuit breaker가 한 모듈에 모여 있다.

## 9. reactive compact는 proactive가 아니라 error-driven recovery로 배치된다

[src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)는 streaming 중 recoverable error를 바로 내보내지 않고 withheld 처리한다. 이후 turn 종료 직전에 recovery 여부를 다시 판단한다.

이 흐름에서 보이는 규칙은 다음과 같다.

- prompt-too-long은 먼저 context collapse drain을 시도한다
- 그래도 안 되면 reactive compact를 한 번 시도한다
- media-size 오류는 collapse를 건너뛰고 바로 reactive compact로 간다
- 같은 turn에서 `hasAttemptedReactiveCompact`로 재시도 루프를 막는다
- 수동 `/compact`도 reactive-only mode일 때는 이 경로로 라우팅될 수 있다

해석:
reactive compact는 autocompact의 또 다른 이름이 아니라, "실패가 난 뒤" 개입하는 error-recovery subsystem이다.

## 10. 일부 feature-gated compaction 구현은 현재 checkout에 없다

현재 워크스페이스의 `src/services/compact/`를 보면 `autoCompact`, `compact`, `microCompact`, `sessionMemoryCompact` 같은 핵심 파일은 존재하지만, `reactiveCompact`, `snipCompact`, `cachedMicrocompact`, `snipProjection` 구현 파일은 보이지 않는다. 반면 [src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts), [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts), [src/services/api/claude.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/api/claude.ts), [src/services/compact/microCompact.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/compact/microCompact.ts)는 이들을 실제 import 대상으로 계속 참조한다.

이 점은 중요하다.

- 단순 주석/죽은 문자열이 아니라 실제 import 경로가 남아 있다
- 현재 워크스페이스에는 대응 파일이 없다
- 따라서 "feature gate가 있으니 파일이 없어도 된다"만으로는 설명이 완결되지 않는다

따라서 이 checkout만 기준으로 확정 가능한 것은 다음 정도다.

- `reactiveCompact`는 prompt-too-long / media-size recovery와 `/compact` reactive-only mode를 담당한다
- `snip`은 query loop 초반에 microcompact보다 먼저 적용된다
- cached microcompact는 API-layer cache edit 경로를 가진다

즉 selection order와 integration point는 추적 가능하지만, 이들 내부 알고리즘의 세부는 현재 워크스페이스만으로는 완전히 확정할 수 없다. 현재 정보만 놓고 보면 가장 그럴듯한 설명은 "이 워크스페이스가 compaction adjunct module 일부를 포함하지 않는 부분 스냅샷이거나, 해당 모듈이 다른 내부 소스 층으로 분리돼 있다"는 쪽이다. 따라서 이 부분은 아키텍처 결론보다 source-availability 제한으로 취급하는 편이 안전하다.

## 11. cost tracking은 UI 장식이 아니라 세션 상태의 일부다

[src/cost-tracker.ts](/Users/zpro/02_dev/02_oss/my-cc/src/cost-tracker.ts)는 비용 추적이 단순 출력 포맷터가 아님을 보여준다.

이 모듈은 다음을 수행한다.

- bootstrap state에 누적된 비용/토큰/시간/웹검색 사용량을 읽고 갱신
- 세션 resume 시 이전 비용 상태 복원
- 세션 전환 전 현재 비용 상태를 project config에 저장
- canonical model 기준으로 usage를 다시 합산해 출력
- line added/removed까지 함께 관리

해석:
이 프로젝트의 "비용"은 단순 telemetry가 아니라 세션 연속성의 일부다.

## 12. cache 안정성이 1급 설계 목표로 보인다

여러 파일을 합쳐보면 cache 안정성을 위한 장치가 반복된다.

- `main.tsx`의 prefetch는 cache warm 성격이 강하다
- `query.ts`는 compact boundary와 cache edit를 조심스럽게 다룬다
- `microCompact.ts`는 pinned cache edits를 유지한다
- `compact.ts`는 post-compact delta attachment를 제한적으로만 복원한다
- `autoCompact.ts`는 prompt cache break detection과 연동된다

해석:
이 코드베이스는 "토큰 수를 줄이는 것"만이 아니라 "같은 prefix를 오래 유지해 캐시를 계속 먹게 하는 것"도 강하게 최적화한다.

## 13. 무엇을 최적화하는가

정리하면 이 프로젝트의 성능/운영 목표는 아래처럼 읽는 편이 맞다.

- startup: first render와 first turn responsiveness
- runtime: API 호출 전 context pressure 완화
- long session: compact를 통한 survivability
- observability: 비용, 토큰, 코드 변경량의 누적 가시성
- cache economics: 가능한 한 prefix/cache 안정성 유지

즉 performance와 cost는 별개의 주제가 아니라, 긴 대화형 세션을 경제적으로 유지하기 위한 하나의 운영 층이다.
