# 13. 설계 패턴과 성능 최적화

Claude Code 코드베이스에서 반복적으로 사용되는 설계 패턴과 성능 최적화 기법을 분석한다. 각 패턴은 실제 코드 스니펫과 함께 동작 원리, 적용 맥락, 트레이드오프를 설명한다.

---

## 목차

1. [지연 로딩 (Lazy Loading)](#1-지연-로딩-lazy-loading)
2. [병렬 프리페치 (Parallel Prefetch)](#2-병렬-프리페치-parallel-prefetch)
3. [피처 플래그와 데드 코드 제거](#3-피처-플래그와-데드-코드-제거)
4. [트랜스포트 추상화](#4-트랜스포트-추상화)
5. [동시성 패턴](#5-동시성-패턴)
6. [캐싱 전략](#6-캐싱-전략)
7. [React/Ink 패턴](#7-reactink-패턴)
8. [에러 처리](#8-에러-처리)
9. [비동기 청킹 (Async Chunking)](#9-비동기-청킹-async-chunking)
10. [비용 추적](#10-비용-추적)
11. [Vim 상태 머신](#11-vim-상태-머신)
12. [Cron 스케줄러](#12-cron-스케줄러)

---

## 1. 지연 로딩 (Lazy Loading)

### 1.1 lazySchema -- Zod 스키마 지연 구성

모듈 초기화 시점에 Zod 스키마를 구성하면, 해당 모듈을 import하는 모든 진입점이 스키마 비용을 지불한다. `lazySchema<T>()`는 nullish coalescing assignment(`??=`)를 이용해 **첫 접근 시점까지 스키마 생성을 지연**한다.

```typescript
// src/utils/lazySchema.ts
export function lazySchema<T>(factory: () => T): () => T {
  let cached: T | undefined
  return () => (cached ??= factory())
}
```

사용 측에서는 스키마를 함수 호출로 접근한다:

```typescript
// src/utils/cronJitterConfig.ts
const cronJitterConfigSchema = lazySchema(() =>
  z.object({
    recurringFrac: z.number().min(0).max(1),
    recurringCapMs: z.number().int().min(0).max(HALF_HOUR_MS),
    oneShotMaxMs: z.number().int().min(0).max(HALF_HOUR_MS),
    // ...
  }).refine(c => c.oneShotFloorMs <= c.oneShotMaxMs),
)

// 사용 시 -- 첫 호출에서만 스키마 빌드 발생
const parsed = cronJitterConfigSchema().safeParse(raw)
```

**핵심**: 코드베이스 전체에 걸쳐 97개 파일에서 `lazySchema`를 사용하며, 도구 정의(Tool), MCP 타입, 설정 스키마, 서비스 타입 등에 광범위하게 적용되어 있다. 모듈 평가 시점의 CPU 비용을 실제 사용 시점으로 분산시키는 핵심 패턴이다.

### 1.2 highlight.js 지연 로딩

highlight.js는 약 50MB, 190개 이상의 언어를 포함하며, 동기 import 시 100-200ms의 비용이 발생한다. 공유 Promise 패턴으로 한 번만 로딩하고, 여러 소비자가 같은 Promise를 재사용한다:

```typescript
// src/utils/cliHighlight.ts
let cliHighlightPromise: Promise<CliHighlight | null> | undefined

async function loadCliHighlight(): Promise<CliHighlight | null> {
  try {
    const cliHighlight = await import('cli-highlight')
    // cache hit -- cli-highlight가 이미 highlight.js를 로드했으므로
    // 두 번째 import()는 모듈 캐시 적중 -- 추가 바이트 없음
    const highlightJs = await import('highlight.js')
    loadedGetLanguage = highlightJs.getLanguage
    return {
      highlight: cliHighlight.highlight,
      supportsLanguage: cliHighlight.supportsLanguage,
    }
  } catch {
    return null
  }
}

export function getCliHighlightPromise(): Promise<CliHighlight | null> {
  cliHighlightPromise ??= loadCliHighlight()
  return cliHighlightPromise
}
```

### 1.3 동적 import()을 통한 무거운 모듈 지연 로딩

OpenTelemetry(약 400KB)와 gRPC(약 700KB) 같은 대형 의존성은 실제로 필요할 때까지 import하지 않는다:

```typescript
// src/entrypoints/init.ts (주석에서)
// initializeTelemetry는 setMeterState()에서 import()로 지연 로딩됨
// ~400KB의 OpenTelemetry + protobuf 모듈을 텔레메트리 초기화 시점까지 유예
// gRPC exporter (~700KB via @grpc/grpc-js)는 instrumentation.ts 내에서
// 추가 지연 로딩
```

### 1.4 커맨드 시스템의 load 패턴

슬래시 커맨드는 `load: () => import()` 패턴으로 정의되어, 사용자가 실제로 해당 커맨드를 실행할 때만 모듈을 로딩한다:

```typescript
// src/commands/session/index.ts
export default {
  load: () => import('./session.js'),
  // ...
}

// src/commands/config/index.ts
export default {
  load: () => import('./config.js'),
  // ...
}
```

이 패턴은 20개 이상의 커맨드에 일관되게 적용되어, 시작 시 모든 커맨드 모듈을 로딩하는 비용을 제거한다.

---

## 2. 병렬 프리페치 (Parallel Prefetch)

### 2.1 모듈 평가 시점 병렬 실행

`main.tsx`는 가장 상단에서 부수효과(side-effect)를 의도적으로 실행하여, 후속 import 문의 모듈 평가 시간(약 135ms)과 서브프로세스 실행을 겹친다:

```typescript
// src/main.tsx (최상단)
// 1. profileCheckpoint -- 무거운 모듈 평가 전 진입점 기록
// 2. startMdmRawRead -- MDM 서브프로세스(plutil/reg query) 실행
//    나머지 ~135ms의 import와 병렬 실행
// 3. startKeychainPrefetch -- macOS 키체인 읽기 2건을 병렬 실행
//    (applySafeConfigEnvironmentVariables()에서 순차 실행 시 ~65ms)

import { profileCheckpoint } from './utils/startupProfiler.js';
profileCheckpoint('main_tsx_entry');

import { startMdmRawRead } from './utils/settings/mdm/rawRead.js';
startMdmRawRead();

import { startKeychainPrefetch } from './utils/secureStorage/keychainPrefetch.js';
startKeychainPrefetch();
```

```mermaid
gantt
    title main.tsx 시작 시 병렬 프리페치 타임라인
    dateFormat X
    axisFormat %Lms

    section 서브프로세스
    MDM plutil/reg query      :a1, 0, 65
    키체인 OAuth 읽기         :a2, 0, 32
    키체인 레거시 API 읽기    :a3, 0, 33

    section 메인 스레드
    모듈 평가 (~135ms)        :b1, 0, 135
    init() 실행               :b2, 135, 200

    section 네트워크
    TCP/TLS 프리커넥트        :c1, 155, 255
```

### 2.2 키체인 프리페치 상세

macOS에서 OAuth 토큰과 레거시 API 키를 순차로 읽으면 매 시작마다 약 65ms가 소요된다. 키체인 프리페치는 `security` CLI를 `execFile`로 두 건 동시에 발사하고, 모듈 평가 시간에 겹쳐 사실상 무비용으로 만든다:

```typescript
// src/utils/secureStorage/keychainPrefetch.ts
export function startKeychainPrefetch(): void {
  if (process.platform !== 'darwin' || prefetchPromise || isBareMode()) return

  // 두 서브프로세스를 즉시 발사 -- non-blocking
  // 서로 병렬이고 main.tsx imports와도 병렬
  const oauthSpawn = spawnSecurity(
    getMacOsKeychainStorageServiceName(CREDENTIALS_SERVICE_SUFFIX),
  )
  const legacySpawn = spawnSecurity(getMacOsKeychainStorageServiceName())

  prefetchPromise = Promise.all([oauthSpawn, legacySpawn]).then(
    ([oauth, legacy]) => {
      // 타임아웃 시 프라임하지 않음 -- 동기 경로가 재시도
      if (!oauth.timedOut) primeKeychainCacheFromPrefetch(oauth.stdout)
      if (!legacy.timedOut) legacyApiKeyPrefetch = { stdout: legacy.stdout }
    },
  )
}
```

### 2.3 API 프리커넥트

TCP+TLS 핸드셰이크(약 100-200ms)를 첫 API 호출 전에 미리 수행한다. Bun의 `fetch`는 전역 keep-alive 커넥션 풀을 공유하므로, 프리커넥트가 워밍한 커넥션을 실제 API 요청이 재사용한다:

```typescript
// src/utils/apiPreconnect.ts
export function preconnectAnthropicApi(): void {
  if (fired) return
  fired = true

  // 클라우드 프로바이더 사용 시 스킵 -- 다른 엔드포인트/인증
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK) || /* ... */) return

  // 프록시/mTLS/Unix -- SDK의 커스텀 디스패처가 이 풀을 재사용하지 않음
  if (process.env.HTTPS_PROXY || /* ... */) return

  const baseUrl =
    process.env.ANTHROPIC_BASE_URL || getOauthConfig().BASE_API_URL

  // HEAD 요청 -- 응답 바디 없음 -- keep-alive 풀에 즉시 반환
  // 10초 타임아웃: 느린 네트워크에서 프로세스 hang 방지
  void fetch(baseUrl, {
    method: 'HEAD',
    signal: AbortSignal.timeout(10_000),
  }).catch(() => {})
}
```

**주의사항**: `init.ts`에서 `applyExtraCACertsFromConfig()` + `configureGlobalAgents()` **이후에** 호출한다. 이전의 `cli.tsx` 호출 위치에서는 settings.json의 `ANTHROPIC_BASE_URL`/프록시/mTLS가 아직 적용되지 않아 잘못된 풀을 워밍하거나 BoringSSL의 인증서 저장소를 잠그는 문제가 있었다.

---

## 3. 피처 플래그와 데드 코드 제거

### 3.1 빌드 타임 피처 플래그

`bun:bundle` 모듈의 `feature()` 함수는 빌드 시점에 불리언 상수로 대체된다. 번들러가 이를 기반으로 데드 코드를 제거하므로, 비활성 피처의 코드가 최종 번들에 포함되지 않는다:

```typescript
// src/screens/REPL.tsx
import { feature } from 'bun:bundle';

// 빌드 타임에 feature('VOICE_MODE')가 false면 전체 require가 제거됨
const useVoiceIntegration = feature('VOICE_MODE')
  ? require('../hooks/useVoiceIntegration.js').useVoiceIntegration
  : () => ({});

const VoiceKeybindingHandler = feature('VOICE_MODE')
  ? require('../hooks/useVoiceIntegration.js').VoiceKeybindingHandler
  : () => null;

// COORDINATOR_MODE, PROACTIVE, KAIROS도 동일 패턴
const proactiveModule = feature('PROACTIVE') || feature('KAIROS')
  ? require('../proactive/index.js')
  : null;
```

**알려진 피처 플래그**: `COORDINATOR_MODE`, `KAIROS`, `BRIDGE_MODE`, `VOICE_MODE`, `PROACTIVE` 등 15개 이상이 존재한다.

### 3.2 런타임 환경 감지

번들 여부와 런타임 환경을 감지하여 Bun 전용 API를 조건부로 사용한다:

```typescript
// 런타임 감지 패턴
process.versions.bun    // Bun 런타임 여부
Bun.embeddedFiles       // Bun 번들에 임베드된 파일 접근
```

---

## 4. 트랜스포트 추상화

### 4.1 HybridTransport 아키텍처

`HybridTransport`는 WebSocket으로 읽기, HTTP POST로 쓰기를 수행하는 하이브리드 트랜스포트다. 쓰기 경로는 `SerialBatchEventUploader`에 위임하여 직렬화, 배칭, 재시도, 역압(backpressure)을 처리한다.

```mermaid
flowchart TD
    A["write(stream_event)"] -->|"100ms 타이머"| B["streamEventBuffer"]
    B --> C["uploader.enqueue()"]
    D["write(other)"] -->|"즉시 플러시"| C
    E["writeBatch()"] --> C

    C --> F{"SerialBatchEventUploader"}
    F -->|"직렬, 배치, 재시도"| G["postOnce()"]
    G -->|"성공"| H["완료"]
    G -->|"429/5xx"| I["지수 백오프 + 지터"]
    I --> G
    G -->|"4xx (비-429)"| J["영구 실패 -- 드롭"]

    style F fill:#f9f,stroke:#333,stroke-width:2px
```

**스트림 이벤트 배칭**: `stream_event` 메시지는 100ms 동안 버퍼에 축적한 후 한 번에 전송한다. 고빈도 콘텐츠 델타의 POST 횟수를 줄인다:

```typescript
// src/cli/transports/HybridTransport.ts
override async write(message: StdoutMessage): Promise<void> {
  if (message.type === 'stream_event') {
    // 지연: stream_event를 잠시 모았다가 enqueue
    this.streamEventBuffer.push(message)
    if (!this.streamEventTimer) {
      this.streamEventTimer = setTimeout(
        () => this.flushStreamEvents(),
        BATCH_FLUSH_INTERVAL_MS, // 100ms
      )
    }
    return
  }
  // 즉시: 버퍼된 stream_event 플러시(순서 보장) 후 이 이벤트
  await this.uploader.enqueue([...this.takeStreamEvents(), message])
  return this.uploader.flush()
}
```

### 4.2 직렬화가 필요한 이유

> Bridge 모드는 `void transport.write()`로 쓰기를 발사한다(fire-and-forget). 직렬화 없이는 **동시 POST -> 동시 Firestore 쓰기 -> 충돌 -> 재시도 폭풍 -> 온콜 호출**이 발생한다.

이것이 `HybridTransport`가 `SerialBatchEventUploader`를 사용하는 핵심 이유다: 동시에 최대 1개의 POST만 진행(in-flight)되도록 보장한다.

---

## 5. 동시성 패턴

### 5.1 SerialBatchEventUploader

직렬 순서 보장 + 배칭 + 재시도 + 역압을 결합한 이벤트 업로더:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Draining: enqueue()/flush()
    Draining --> Draining: 배치 전송 성공, 더 있음
    Draining --> Idle: 큐 비었음
    Draining --> Backoff: 전송 실패
    Backoff --> Draining: 백오프 완료
    Draining --> Closed: close()
    Idle --> Closed: close()

    note right of Draining
        동시에 최대 1개의 POST만 진행
        maxBatchSize 단위로 배치
        maxBatchBytes로 바이트 제한
    end note

    note right of Backoff
        지수 백오프: baseDelay * 2^(failures-1)
        429 Retry-After 헤더 존중
        지터로 thundering herd 방지
    end note
```

핵심 설계 결정:

```typescript
// src/cli/transports/SerialBatchEventUploader.ts

// 역압: 큐가 maxQueueSize에 도달하면 enqueue()가 블록됨
async enqueue(events: T | T[]): Promise<void> {
  while (
    this.pending.length + items.length > this.config.maxQueueSize &&
    !this.closed
  ) {
    await new Promise<void>(resolve => {
      this.backpressureResolvers.push(resolve)
    })
  }
  // ...
}

// 실패 시 배치를 앞에 재삽입: concat (단일 할당)
// unshift(...batch)는 pending 항목을 batch.length만큼 시프트하므로 비효율적
this.pending = batch.concat(this.pending)

// Retry-After 지터: 같은 rate limit을 공유하는 많은 세션이
// 동일한 Retry-After를 받을 때 thundering herd 방지
private retryDelay(failures: number, retryAfterMs?: number): number {
  const jitter = Math.random() * this.config.jitterMs
  if (retryAfterMs !== undefined) {
    const clamped = Math.max(
      this.config.baseDelayMs,
      Math.min(retryAfterMs, this.config.maxDelayMs),
    )
    return clamped + jitter
  }
  const exponential = Math.min(
    this.config.baseDelayMs * 2 ** (failures - 1),
    this.config.maxDelayMs,
  )
  return exponential + jitter
}
```

### 5.2 BoundedUUIDSet -- 링 버퍼 중복 제거

FIFO 기반 바운디드 집합으로, 메모리 사용량을 O(capacity)로 일정하게 유지하면서 에코 필터링과 경합 조건 중복 제거를 수행한다:

```typescript
// src/bridge/bridgeMessaging.ts
export class BoundedUUIDSet {
  private readonly capacity: number
  private readonly ring: (string | undefined)[]
  private readonly set = new Set<string>()
  private writeIdx = 0

  constructor(capacity: number) {
    this.capacity = capacity
    this.ring = new Array<string | undefined>(capacity)
  }

  add(uuid: string): void {
    if (this.set.has(uuid)) return
    // 현재 쓰기 위치의 항목 퇴거 (있으면)
    const evicted = this.ring[this.writeIdx]
    if (evicted !== undefined) {
      this.set.delete(evicted)
    }
    this.ring[this.writeIdx] = uuid
    this.set.add(uuid)
    this.writeIdx = (this.writeIdx + 1) % this.capacity
  }

  has(uuid: string): boolean {
    return this.set.has(uuid)
  }
}
```

**설계 의도**: 메시지는 시간순으로 추가되므로, 퇴거되는 항목은 항상 가장 오래된 것이다. 외부 순서(lastWrittenIndexRef)가 주 중복 제거 수단이고, 이 집합은 에코 필터링과 경합 조건 중복 제거를 위한 보조 안전장치다.

### 5.3 FlushGate -- 초기 히스토리 플러시 직렬화

브릿지 세션 시작 시 히스토리를 서버로 플러시하는 동안, 새 메시지가 히스토리와 인터리브되지 않도록 게이트를 건다:

```typescript
// src/bridge/flushGate.ts
export class FlushGate<T> {
  private _active = false
  private _pending: T[] = []

  /** 플러시 진행 중 마킹. enqueue()가 큐잉 시작. */
  start(): void { this._active = true }

  /** 플러시 종료. 큐잉된 항목 반환 -- 호출자가 전송 책임. */
  end(): T[] {
    this._active = false
    return this._pending.splice(0)
  }

  /** 플러시 활성 시 큐잉하고 true 반환. 비활성 시 false (직접 전송). */
  enqueue(...items: T[]): boolean {
    if (!this._active) return false
    this._pending.push(...items)
    return true
  }

  /** 트랜스포트 교체 시: active만 해제, 항목은 유지 */
  deactivate(): void { this._active = false }
}
```

```mermaid
sequenceDiagram
    participant B as Bridge
    participant G as FlushGate
    participant T as Transport

    B->>G: start()
    Note over G: active = true

    B->>T: POST 히스토리 메시지
    Note over B: 플러시 진행 중...

    B->>G: enqueue(새 메시지)
    Note over G: _pending에 큐잉

    T-->>B: POST 완료
    B->>G: end()
    Note over G: active = false
    G-->>B: 큐잉된 항목 반환

    B->>T: 큐잉된 항목 전송
```

### 5.4 CapacityWake -- 다중 시그널 abort 병합

브릿지 폴 루프가 "용량 초과" 상태에서 슬립하되, 셧다운 시그널이나 용량 해제 시 조기에 깨어나야 한다. 두 개의 AbortSignal을 하나로 병합한다:

```typescript
// src/bridge/capacityWake.ts
export function createCapacityWake(outerSignal: AbortSignal): CapacityWake {
  let wakeController = new AbortController()

  function wake(): void {
    wakeController.abort()
    wakeController = new AbortController()  // 새 컨트롤러 준비
  }

  function signal(): CapacitySignal {
    const merged = new AbortController()
    const abort = (): void => merged.abort()
    if (outerSignal.aborted || wakeController.signal.aborted) {
      merged.abort()
      return { signal: merged.signal, cleanup: () => {} }
    }
    outerSignal.addEventListener('abort', abort, { once: true })
    const capSig = wakeController.signal
    capSig.addEventListener('abort', abort, { once: true })
    return {
      signal: merged.signal,
      cleanup: () => {
        outerSignal.removeEventListener('abort', abort)
        capSig.removeEventListener('abort', abort)
      },
    }
  }

  return { signal, wake }
}
```

**cleanup 함수의 필요성**: 슬립이 정상적으로(abort 없이) 해소되면, 리스너를 제거하지 않으면 outerSignal에 리스너가 무한히 누적된다.

---

## 6. 캐싱 전략

### 6.1 메모이제이션 패턴

`init()` 함수는 lodash `memoize`로 감싸서 중복 호출을 방지한다:

```typescript
// src/entrypoints/init.ts
export const init = memoize(async (): Promise<void> => {
  // 초기화 로직...
})
```

커맨드 시스템도 유사하게 `COMMANDS()`, `loadAllCommands()` 결과를 캐싱한다.

### 6.2 플러그인 캐시 협조

플러그인 시스템은 중앙 집중식 캐시 무효화 패턴을 사용한다. `clearAllPluginCaches()`가 모든 관련 캐시를 한꺼번에 초기화한다:

```typescript
// src/utils/plugins/cacheUtils.ts
export function clearAllPluginCaches(): void {
  clearPluginCache()
  clearPluginCommandCache()
  clearPluginAgentCache()
  clearPluginHookCache()
  // 제거된 플러그인의 훅을 정리하여 즉시 발동 중지
  pruneRemovedPluginHooks().catch(e => logError(e))
  clearPluginOptionsCache()
  clearPluginOutputStyleCache()
  clearAllOutputStylesCache()
}
```

### 6.3 고아 플러그인 정리 -- 7일 유예 기간

플러그인이 제거되거나 업데이트되면, 이전 버전 디렉토리를 즉시 삭제하지 않고 `.orphaned_at` 마커 파일을 생성한다. **7일이 경과한 후에야** 실제 삭제를 수행한다:

```typescript
// src/utils/plugins/cacheUtils.ts
const ORPHANED_AT_FILENAME = '.orphaned_at'
const CLEANUP_AGE_MS = 7 * 24 * 60 * 60 * 1000 // 7일

// Pass 1: 설치된 버전의 .orphaned_at 제거 (재설치 처리)
// Pass 2: 미설치 버전:
//   - .orphaned_at 없음 -> 생성 (하위 호환)
//   - .orphaned_at 있고 7일 경과 -> 삭제
```

**7일 유예의 이유**: 동시 세션이 이전 버전을 아직 사용 중일 수 있다. 즉시 삭제하면 실행 중인 세션이 깨진다.

### 6.4 마크다운 토큰 캐시

virtual-scroll 리마운트 시 `marked.lexer` 호출 비용(메시지당 약 3ms)을 피하기 위해 모듈 레벨 캐시를 유지한다:

```typescript
// src/components/Markdown.tsx
const TOKEN_CACHE_MAX = 500;
const tokenCache = new Map<string, Token[]>();

// 마크다운 문법이 없으면 lexer 호출 자체를 스킵
const MD_SYNTAX_RE = /[#*`|[>\-_~]|\n\n|^\d+\. |\n\d+\. /;
function hasMarkdownSyntax(s: string): boolean {
  // 처음 500자만 검사 -- 마크다운 구문은 보통 앞쪽에 위치
  return MD_SYNTAX_RE.test(s.length > 500 ? s.slice(0, 500) : s);
}

function cachedLexer(content: string): Token[] {
  // 패스트 패스: 마크다운 구문 없음 -> 단일 paragraph 토큰
  // marked.lexer의 전체 GFM 파싱 (~3ms) 스킵
  if (!hasMarkdownSyntax(content)) {
    return [{ type: 'paragraph', raw: content, text: content, tokens: [/*...*/] }];
  }
  // 해시 기반 키 -- 전체 content 문자열 보유 방지 (RSS 회귀 방지)
  const key = hashContent(content);
  // ...캐시 조회/저장 로직
}
```

---

## 7. React/Ink 패턴

### 7.1 useDeferredHookMessages -- 즉시 렌더, 비동기 해결

REPL이 SessionStart 훅 실행(약 500ms)을 기다리지 않고 즉시 렌더링할 수 있도록, 훅 메시지를 비동기로 주입한다:

```typescript
// src/hooks/useDeferredHookMessages.ts
export function useDeferredHookMessages(
  pendingHookMessages: Promise<HookResultMessage[]> | undefined,
  setMessages: (action: React.SetStateAction<Message[]>) => void,
): () => Promise<void> {
  const pendingRef = useRef(pendingHookMessages ?? null)
  const resolvedRef = useRef(!pendingHookMessages)

  useEffect(() => {
    const promise = pendingRef.current
    if (!promise) return
    let cancelled = false
    promise.then(msgs => {
      if (cancelled) return
      resolvedRef.current = true
      pendingRef.current = null
      if (msgs.length > 0) {
        setMessages(prev => [...msgs, ...prev])  // 앞에 삽입
      }
    })
    return () => { cancelled = true }
  }, [setMessages])

  // onSubmit이 첫 API 요청 전에 호출하는 콜백:
  // 모델이 훅 컨텍스트를 항상 볼 수 있도록 보장
  return useCallback(async () => {
    if (resolvedRef.current || !pendingRef.current) return
    const msgs = await pendingRef.current
    if (resolvedRef.current) return
    resolvedRef.current = true
    pendingRef.current = null
    if (msgs.length > 0) {
      setMessages(prev => [...msgs, ...prev])
    }
  }, [setMessages])
}
```

```mermaid
sequenceDiagram
    participant U as "사용자"
    participant R as "REPL 렌더러"
    participant H as "SessionStart 훅"

    R->>R: 즉시 렌더 (빈 상태)
    U->>R: 입력 시작
    H-->>R: 훅 메시지 해결 (~500ms 후)
    R->>R: setMessages(prev => [...msgs, ...prev])

    Note over R: 또는 사용자가 먼저 제출 시:
    U->>R: onSubmit
    R->>H: await pendingRef.current
    H-->>R: 훅 메시지
    R->>R: API 요청에 포함
```

### 7.2 Virtual Scroll과 마크다운 캐시 연계

virtual-scroll은 화면에 보이지 않는 메시지 컴포넌트를 언마운트하고, 스크롤하면 다시 마운트한다. `useMemo`는 언마운트-리마운트 사이에 살아남지 못하므로, 모듈 레벨 `tokenCache`(6.4절 참조)가 반복 파싱을 방지한다.

### 7.3 React.memo와 Suspense

`Ansi` 컴포넌트 등 비용이 높은 컴포넌트에 `React.memo()`를 적용하고, highlight.js 같은 비동기 자원은 `Suspense` + `use()`로 처리한다.

---

## 8. 에러 처리

### 8.1 TelemetrySafeError -- 긴 이름 규약

텔레메트리에 로깅해도 안전한 에러임을 **클래스 이름 자체로** 확인 강제한다:

```typescript
// src/utils/errors.ts
export class TelemetrySafeError_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS extends Error {
  readonly telemetryMessage: string

  constructor(message: string, telemetryMessage?: string) {
    super(message)
    this.name = 'TelemetrySafeError'
    this.telemetryMessage = telemetryMessage ?? message
  }
}

// 사용 예:
throw new TelemetrySafeError_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS(
  `MCP tool timed out after ${ms}ms`,  // 사용자/로그용 전체 메시지
  'MCP tool timed out'                  // 텔레메트리용 (경로 없음)
)
```

긴 이름이 의도적이다: 개발자가 `new TelemetrySafe...`를 타이핑할 때, 메시지에 파일 경로/코드 스니펫/URL이 없는지 확인하도록 강제하는 UX다.

### 8.2 이중 instanceof/name 검사

미니파이된 빌드에서 클래스 이름이 `nJT` 같은 것으로 변환된다. SDK의 `APIUserAbortError`는 `this.name`을 설정하지 않으므로, 문자열 매칭이 프로덕션에서 조용히 실패한다:

```typescript
// src/utils/errors.ts
export function isAbortError(e: unknown): boolean {
  return (
    e instanceof AbortError ||             // 우리 클래스
    e instanceof APIUserAbortError ||       // SDK 클래스 (instanceof로)
    (e instanceof Error && e.name === 'AbortError')  // DOMException 등
  )
}
```

### 8.3 Fail-Open 기본값

정책(policy), 원격 설정(remote settings) 등 외부 의존성이 실패할 때 **차단하지 않고 허용하는** 것이 기본 행동이다:

```typescript
// src/services/policyLimits/index.ts
// 정책이 알 수 없거나, 사용 불가이거나, 명시적으로 허용된 경우 true 반환 (fail open)
return true // fail open

// src/services/remoteManagedSettings/index.ts
// 캐시 없음 -- fail open, 원격 설정 없이 계속
```

이는 의도적인 트레이드오프다: 외부 서비스 장애가 사용자의 로컬 개발 경험을 차단하지 않도록 한다.

---

## 9. 비동기 청킹 (Async Chunking)

### 9.1 파일 인덱스 -- 4ms 단위 양보

270,000개 이상의 파일을 인덱싱할 때, 이벤트 루프를 차단하지 않도록 시간 기반 청킹으로 양보한다:

```typescript
// src/native-ts/file-index/index.ts
const CHUNK_MS = 4

loadFromFileListAsync(fileList: string[]): {
  queryable: Promise<void>  // 첫 청크 인덱싱 후 해결 -- 부분 결과 검색 가능
  done: Promise<void>       // 전체 인덱스 빌드 완료
}

private async buildAsync(fileList: string[], markQueryable: () => void) {
  // ...
  for (let i = 0; i < paths.length; i++) {
    this.indexPath(i)
    // 매 256회마다 시간 체크 (performance.now() 호출 비용 분산)
    if ((i & 0xff) === 0xff && performance.now() - chunkStart > CHUNK_MS) {
      this.readyCount = i + 1  // 검색 가능 범위 갱신
      if (firstChunk) {
        markQueryable()         // 첫 청크 준비 완료 신호
        firstChunk = false
      }
      await yieldToEventLoop()
      chunkStart = performance.now()
    }
  }
}
```

**시간 기반 vs 카운트 기반**: 카운트 기반(예: 매 5000개)은 M-시리즈에서 약 2ms이지만 구형 Windows 하드웨어에서 15ms 이상이 될 수 있다. 시간 기반은 느린 머신에서 더 작은 청크를 자동으로 선택하여 반응성을 유지한다.

### 9.2 문자 비트맵 최적화 -- O(1) 거부

각 경로에 대해 a-z 문자의 존재를 26비트 정수에 인코딩한다. 쿼리 문자의 비트맵과 AND 연산으로 **한 번의 비트 연산**으로 매칭 불가능한 경로를 거부한다:

```typescript
// 인덱싱 시: 경로에 포함된 소문자 a-z를 비트맵에 기록
private indexPath(i: number): void {
  const lp = this.paths[i]!.toLowerCase()
  let bits = 0
  for (let j = 0; j < lp.length; j++) {
    const c = lp.charCodeAt(j)
    if (c >= 97 && c <= 122) bits |= 1 << (c - 97)
  }
  this.charBits[i] = bits
}

// 검색 시: O(1) 비트맵 거부
for (let i = 0; i < readyCount; i++) {
  // 경로가 쿼리의 모든 문자를 포함해야 함
  if ((charBits[i]! & needleBitmap) !== needleBitmap) continue
  // ... 상세 매칭 진행
}
```

"test" 같은 넓은 쿼리에서도 약 10%의 무비용 필터링을, 드문 문자 조합에서는 90% 이상의 거부율을 달성한다.

### 9.3 Top-K 알고리즘

전체 결과를 정렬(O(n log n))하는 대신, 크기 `limit`의 정렬된 배열을 유지하며 이진 탐색으로 삽입한다:

```typescript
// Top-k: 상위 limit개 매치의 정렬 오름차순 배열 유지
// 전체 매치의 O(n log n) 정렬 대신 limit개만 필요할 때 사용
const topK: { path: string; fuzzScore: number }[] = []
let threshold = -Infinity

// ...매치 발견 시:
if (topK.length < limit) {
  topK.push({ path, fuzzScore: score })
  if (topK.length === limit) {
    topK.sort((a, b) => a.fuzzScore - b.fuzzScore)
    threshold = topK[0]!.fuzzScore
  }
} else if (score > threshold) {
  // 이진 탐색으로 삽입 위치 결정
  let lo = 0, hi = topK.length
  while (lo < hi) {
    const mid = (lo + hi) >> 1
    if (topK[mid]!.fuzzScore < score) lo = mid + 1
    else hi = mid
  }
  topK.splice(lo, 0, { path, fuzzScore: score })
  topK.shift()  // 최소값 제거
  threshold = topK[0]!.fuzzScore
}
```

---

## 10. 비용 추적

### 10.1 세션 범위 프로젝트 설정 저장

비용 상태는 프로젝트 설정 파일에 세션 ID와 함께 저장된다. 동일 세션 재개 시에만 복원된다:

```typescript
// src/cost-tracker.ts
type StoredCostState = {
  totalCostUSD: number
  totalAPIDuration: number
  totalAPIDurationWithoutRetries: number
  totalToolDuration: number
  totalLinesAdded: number
  totalLinesRemoved: number
  lastDuration: number | undefined
  modelUsage: { [modelName: string]: ModelUsage } | undefined
}

export function getStoredSessionCosts(sessionId: string): StoredCostState | undefined {
  const projectConfig = getCurrentProjectConfig()
  // 같은 세션이 마지막으로 저장한 경우에만 반환
  if (projectConfig.lastSessionId !== sessionId) return undefined
  // ...
}
```

### 10.2 프로세스 종료 시 자동 저장

React 훅이 `process.on('exit')` 리스너를 등록하여, 프로세스 종료 직전에 비용을 출력하고 저장한다:

```typescript
// src/costHook.ts
export function useCostSummary(
  getFpsMetrics?: () => FpsMetrics | undefined,
): void {
  useEffect(() => {
    const f = () => {
      if (hasConsoleBillingAccess()) {
        process.stdout.write('\n' + formatTotalCost() + '\n')
      }
      saveCurrentSessionCosts(getFpsMetrics?.())
    }
    process.on('exit', f)
    return () => { process.off('exit', f) }
  }, [])
}
```

---

## 11. Vim 상태 머신

### 11.1 순수 함수적 접근

Vim 모드는 **순수 함수**로 구현된다: `(state, key) -> (newState, action)`. 상태 변이가 없으므로 테스트와 dot-repeat이 단순해진다.

```mermaid
stateDiagram-v2
    state "NORMAL 모드" as N {
        [*] --> idle
        idle --> count: [1-9]
        idle --> operator: [d/c/y]
        idle --> find: [fFtT]
        idle --> g: [g]
        idle --> replace: [r]
        idle --> indent: [><]

        operator --> operatorCount: [0-9]
        operator --> operatorFind: [fFtT]
        operator --> operatorTextObj: [ia]
        operator --> operatorG: [g]
        operator --> idle: [motion] → execute

        count --> idle: [motion] → execute
        count --> operator: [d/c/y]
    }

    state "INSERT 모드" as I {
        insert_idle: insertedText 추적
    }

    N --> I: i/I/a/A/o/O/c...
    I --> N: Esc
```

### 11.2 CommandState 판별 유니언

TypeScript의 판별 유니언(discriminated union)으로 각 상태가 정확히 어떤 입력을 기다리는지 타입 시스템이 보장한다:

```typescript
// src/vim/types.ts
export type CommandState =
  | { type: 'idle' }
  | { type: 'count'; digits: string }
  | { type: 'operator'; op: Operator; count: number }
  | { type: 'operatorCount'; op: Operator; count: number; digits: string }
  | { type: 'operatorFind'; op: Operator; count: number; find: FindType }
  | { type: 'operatorTextObj'; op: Operator; count: number; scope: TextObjScope }
  | { type: 'find'; find: FindType; count: number }
  | { type: 'g'; count: number }
  | { type: 'operatorG'; op: Operator; count: number }
  | { type: 'replace'; count: number }
  | { type: 'indent'; dir: '>' | '<'; count: number }
```

### 11.3 전이 함수 구조

메인 `transition()` 함수가 현재 상태 타입에 따라 디스패치하고, 각 상태별 전이 함수가 입력을 처리한다:

```typescript
// src/vim/transitions.ts
export function transition(
  state: CommandState,
  input: string,
  ctx: TransitionContext,
): TransitionResult {
  switch (state.type) {
    case 'idle':         return fromIdle(input, ctx)
    case 'count':        return fromCount(state, input, ctx)
    case 'operator':     return fromOperator(state, input, ctx)
    case 'operatorCount':return fromOperatorCount(state, input, ctx)
    // ... 모든 상태 타입에 대해 exhaustive
  }
}

// 전이 결과: 새 상태, 실행할 액션, 또는 둘 다
export type TransitionResult = {
  next?: CommandState     // 새 상태 (없으면 idle로)
  execute?: () => void    // 실행할 동작
}
```

### 11.4 PersistentState -- dot-repeat

커맨드 간에 생존하는 "메모리"로, dot-repeat(`.`)과 레지스터(`p`) 등을 지원한다:

```typescript
// src/vim/types.ts
export type PersistentState = {
  lastChange: RecordedChange | null   // dot-repeat용
  lastFind: { type: FindType; char: string } | null  // ;/, 반복용
  register: string                     // 붙여넣기 내용
  registerIsLinewise: boolean
}

export type RecordedChange =
  | { type: 'insert'; text: string }
  | { type: 'operator'; op: Operator; motion: string; count: number }
  | { type: 'operatorTextObj'; op: Operator; objType: string; scope: TextObjScope; count: number }
  | { type: 'replace'; char: string; count: number }
  | { type: 'x'; count: number }
  // ...
```

---

## 12. Cron 스케줄러

### 12.1 파일 기반 영속 태스크

`.claude/scheduled_tasks.json`에 태스크를 저장하고, chokidar로 파일 변경을 감시한다. 1초 간격 `setInterval`로 발동 시점을 체크한다.

```mermaid
flowchart TD
    A[start] --> B{dir 지정?}
    B -->|예| E[enable 즉시]
    B -->|아니오| C{enabled?}
    C -->|예| E
    C -->|아니오| D[enablePoll 1초 간격]
    D -->|enabled 됨| E

    E --> F[스케줄러 락 획득 시도]
    F -->|성공| G[load + chokidar + checkTimer]
    F -->|실패| H[lockProbeTimer 5초 간격]
    H -->|락 획득| G

    G --> I{check 매 1초}
    I --> J{태스크 발동 시점?}
    J -->|예, 일회성| K[onFire + 파일에서 삭제]
    J -->|예, 반복| L[onFire + lastFiredAt 갱신 + 재스케줄]
    J -->|아니오| I
```

### 12.2 락 파일 기반 단일 세션 소유권

같은 프로젝트 디렉토리에서 여러 Claude 세션이 실행될 때, 하나의 세션만 스케줄러를 구동하도록 락을 사용한다:

```typescript
// src/utils/cronTasksLock.ts
// O_EXCL ('wx') 플래그로 원자적 test-and-set
async function tryCreateExclusive(lock: SchedulerLock, dir?: string): Promise<boolean> {
  try {
    await writeFile(path, body, { flag: 'wx' })  // 원자적 생성
    return true
  } catch (e: unknown) {
    if (getErrnoCode(e) === 'EEXIST') return false
    // ENOENT -> .claude/ 생성 후 재시도 1회
    // ...
  }
}

// 소유권 판정 흐름:
// 1. 새 락 파일 원자적 생성 시도
// 2. 이미 존재하면 기존 락 읽기
//    - 우리 세션 -> true (멱등적 재획득, PID만 갱신)
//    - 다른 세션, PID 살아있음 -> false
//    - PID 죽음/손상 -> unlink 후 재시도 1회
// 3. 두 세션이 동시에 복구 경합 -> 하나만 create 성공
```

### 12.3 지터로 Thundering Herd 방지

모든 클라이언트가 정각(:00)에 동시 발동하는 것을 방지하기 위해 jitter를 적용한다. GrowthBook을 통해 실시간으로 지터 설정을 조정할 수 있다:

```typescript
// src/utils/cronJitterConfig.ts
// 60초마다 GrowthBook에서 설정 리프레시
// 동기 캐시 읽기이므로 비용 거의 없음
const JITTER_CONFIG_REFRESH_MS = 60 * 1000

export function getCronJitterConfig(): CronJitterConfig {
  const raw = getFeatureValue_CACHED_WITH_REFRESH<unknown>(
    'tengu_kairos_cron_config',
    DEFAULT_CRON_JITTER_CONFIG,
    JITTER_CONFIG_REFRESH_MS,
  )
  // Zod 검증 실패 시 전체 객체 폴백 (부분 신뢰하지 않음)
  const parsed = cronJitterConfigSchema().safeParse(raw)
  return parsed.success ? parsed.data : DEFAULT_CRON_JITTER_CONFIG
}
```

**운영 관점**: GrowthBook 설정 변경 시 클라이언트 재시작 없이 1분 이내에 fleet 전체에 반영된다. `:00` 부하 급증 시 지터 윈도우를 넓히는 인시던트 레버로 활용한다.

### 12.4 노화된 반복 태스크 정리

반복 태스크가 `recurringMaxAgeMs`(기본 7일)보다 오래되면, 마지막으로 한 번 발동 후 삭제한다. 영구(permanent) 태스크는 노화되지 않는다:

```typescript
// src/utils/cronScheduler.ts
export function isRecurringTaskAged(
  t: CronTask,
  nowMs: number,
  maxAgeMs: number,
): boolean {
  if (maxAgeMs === 0) return false  // 무제한
  return Boolean(t.recurring && !t.permanent && nowMs - t.createdAt >= maxAgeMs)
}
```

---

## 패턴 요약

| 패턴 | 핵심 기법 | 해결하는 문제 |
|------|----------|--------------|
| `lazySchema` | `??=` 지연 초기화 | 모듈 평가 시점 CPU 비용 |
| 병렬 프리페치 | `execFile` + `Promise.all` | macOS 키체인/MDM 순차 블로킹 |
| API 프리커넥트 | fire-and-forget HEAD | TCP/TLS 핸드셰이크 지연 |
| `bun:bundle` feature() | 빌드 타임 상수 대체 | 비활성 피처의 번들 크기 |
| HybridTransport | WS 읽기 + HTTP POST 쓰기 | Firestore 동시 쓰기 충돌 |
| SerialBatchEventUploader | 직렬 + 배치 + 백오프 + 역압 | 네트워크 안정성 + 메모리 제한 |
| BoundedUUIDSet | 링 버퍼 + Set | O(1) 메모리의 중복 제거 |
| FlushGate | 상태 머신 게이트 | 히스토리 인터리빙 방지 |
| CapacityWake | AbortSignal 병합 | 다중 웨이크업 조건 |
| TelemetrySafeError | 긴 클래스명 UX | 텔레메트리 PII 유출 |
| 이중 instanceof | instanceof + name 검사 | 미니파이드 빌드 호환 |
| 비트맵 필터링 | 26비트 정수 AND | O(1) 퍼지 검색 전처리 |
| Top-K | 정렬 배열 + 이진 삽입 | O(n log k) vs O(n log n) |
| Vim 상태 머신 | 판별 유니언 + 순수 함수 | 테스트 가능한 키 처리 |
| Cron 스케줄러 | 락 파일 + 지터 + 노화 | 다중 세션 안전 + 부하 분산 |
