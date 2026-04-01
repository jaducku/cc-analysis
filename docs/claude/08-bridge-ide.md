# Claude Code IDE Bridge 시스템 기술 문서

## 목차

1. [개요](#1-개요)
2. [아키텍처 개관](#2-아키텍처-개관)
3. [두 가지 전송 아키텍처](#3-두-가지-전송-아키텍처)
4. [메시지 프로토콜](#4-메시지-프로토콜)
5. [세션 수명주기](#5-세션-수명주기)
6. [전송 계층 (Transport Layers)](#6-전송-계층-transport-layers)
7. [권한 위임 (Permission Delegation)](#7-권한-위임-permission-delegation)
8. [동시 세션 처리](#8-동시-세션-처리)
9. [상태 머신 (State Machines)](#9-상태-머신-state-machines)
10. [백오프 및 폴링 전략](#10-백오프-및-폴링-전략)
11. [핵심 패턴들](#11-핵심-패턴들)
12. [디버그 및 장애 주입](#12-디버그-및-장애-주입)
13. [세션 ID 호환성 계층](#13-세션-id-호환성-계층)
14. [파일 구조 가이드](#14-파일-구조-가이드)

---

## 1. 개요

Claude Code IDE Bridge는 CLI 기반의 Claude Code 인스턴스를 claude.ai 웹 인터페이스 및 IDE 확장 프로그램과 양방향으로 연결하는 시스템이다. 사용자는 로컬 터미널에서 실행 중인 Claude Code 세션을 웹 브라우저나 IDE에서 원격으로 제어할 수 있다.

이 시스템은 "Remote Control"이라는 기능명으로 노출되며, 핵심 설계 목표는 다음과 같다:

- 로컬 CLI 세션과 원격 인터페이스 간의 실시간 메시지 동기화
- 웹/IDE에서의 권한 승인/거부 흐름 지원
- 네트워크 단절 시 자동 복구
- 다중 세션 동시 처리 (최대 32개)

---

## 2. 아키텍처 개관

```mermaid
graph TB
    subgraph "사용자 인터페이스"
        WEB[claude.ai 웹]
        IDE[IDE 확장 프로그램]
    end

    subgraph "서버"
        ENV_API[Environments API]
        CCR[CCR v2 /worker/* 엔드포인트]
        SI[Session Ingress]
    end

    subgraph "로컬 CLI"
        REPL[REPL Bridge<br/>replBridge.ts]
        REMOTE[Env-less Bridge<br/>remoteBridgeCore.ts]
        MAIN[Spawn Bridge<br/>bridgeMain.ts]
    end

    WEB --> ENV_API
    WEB --> CCR
    IDE --> ENV_API
    IDE --> CCR

    REPL -->|"폴링 + 세션 관리"| ENV_API
    REPL -->|"v1: WebSocket"| SI
    REPL -->|"v2: SSE + HTTP POST"| CCR

    REMOTE -->|"직접 OAuth→JWT"| CCR
    REMOTE -.->|"Environments API 우회"| ENV_API

    MAIN -->|"폴링 + 다중 세션"| ENV_API
    MAIN -->|"자식 프로세스 스폰"| REPL
```

Bridge 시스템은 세 가지 주요 진입점을 가진다:

| 파일 | 역할 | 특징 |
|------|------|------|
| `replBridge.ts` | 단일 세션, 인-프로세스 | Environments API 폴링, 직접 메시지 처리 |
| `bridgeMain.ts` | 다중 세션, 프로세스 스폰 | 자식 프로세스로 세션 위임, 최대 32개 |
| `remoteBridgeCore.ts` | Env-less, 인-프로세스 | Environments API 우회, 직접 JWT 교환 |

---

## 3. 두 가지 전송 아키텍처

### 3.1 Environment 기반 아키텍처 (replBridge.ts + bridgeMain.ts)

Environments API를 통한 전통적인 폴링 기반 워크플로우이다.

```mermaid
sequenceDiagram
    participant CLI as Claude Code CLI
    participant API as Environments API
    participant CCR as CCR 서버
    participant WEB as claude.ai

    CLI->>API: POST /v1/environments/bridge<br/>(registerBridgeEnvironment)
    API-->>CLI: {environment_id, environment_secret}

    CLI->>API: POST /v1/sessions<br/>(createBridgeSession)
    API-->>CLI: session_id

    loop 폴링 루프
        CLI->>API: POST /v1/environments/{id}/work/poll
        API-->>CLI: null (작업 없음) 또는 WorkResponse
    end

    WEB->>API: 사용자가 메시지 입력
    API-->>CLI: WorkResponse {secret, data}

    CLI->>CLI: decodeWorkSecret(base64url)
    CLI->>API: POST /v1/environments/{id}/work/{workId}/ack

    alt v1 전송
        CLI->>CCR: WebSocket 연결 (wss://...session_ingress/ws/{sessionId})
    else v2 전송
        CLI->>CCR: POST /worker/register
        CLI->>CCR: SSE GET /worker/events/stream
        CLI->>CCR: POST /worker/events (메시지 전송)
    end
```

핵심 플로우:

1. **환경 등록**: `registerBridgeEnvironment`를 호출하여 `environment_id`와 `environment_secret`을 받는다
2. **세션 생성**: `POST /v1/sessions`로 세션을 생성한다
3. **작업 폴링**: `pollForWork`로 반복적으로 서버에 작업이 있는지 확인한다
4. **작업 수신**: 사용자가 웹에서 메시지를 보내면 `WorkResponse`가 반환된다
5. **시크릿 디코딩**: base64url로 인코딩된 시크릿에서 JWT와 연결 정보를 추출한다
6. **전송 연결**: v1(WebSocket) 또는 v2(SSE+HTTP) 프로토콜로 연결한다

`BridgeCoreParams` 타입이 이 모든 의존성을 명시적 매개변수로 받는다:

```typescript
export type BridgeCoreParams = {
  dir: string
  machineName: string
  branch: string
  gitRepoUrl: string | null
  title: string
  baseUrl: string
  sessionIngressUrl: string
  workerType: string
  getAccessToken: () => string | undefined
  createSession: (opts: {
    environmentId: string
    title: string
    gitRepoUrl: string | null
    branch: string
    signal: AbortSignal
  }) => Promise<string | null>
  archiveSession: (sessionId: string) => Promise<void>
  toSDKMessages?: (messages: Message[]) => SDKMessage[]
  onAuth401?: (staleAccessToken: string) => Promise<boolean>
  getPollIntervalConfig?: () => PollIntervalConfig
  initialHistoryCap?: number
  initialMessages?: Message[]
  previouslyFlushedUUIDs?: Set<string>
  onInboundMessage?: (msg: SDKMessage) => void
  onPermissionResponse?: (response: SDKControlResponse) => void
  onInterrupt?: () => void
  onSetModel?: (model: string | undefined) => void
  onSetMaxThinkingTokens?: (maxTokens: number | null) => void
  onSetPermissionMode?: (
    mode: PermissionMode,
  ) => { ok: true } | { ok: false; error: string }
  onStateChange?: (state: BridgeState, detail?: string) => void
  onUserMessage?: (text: string, sessionId: string) => boolean
  perpetual?: boolean
  initialSSESequenceNum?: number
}
```

### 3.2 Environment-less 아키텍처 (remoteBridgeCore.ts)

Environments API 폴링 계층을 완전히 우회하는 경량 경로이다. GrowthBook `tengu_bridge_repl_v2` 플래그로 게이팅된다.

```mermaid
sequenceDiagram
    participant CLI as Claude Code CLI
    participant API as Sessions API
    participant CCR as CCR v2

    CLI->>API: POST /v1/code/sessions (OAuth, env_id 없음)
    API-->>CLI: session_id

    CLI->>API: POST /v1/code/sessions/{id}/bridge (OAuth)
    API-->>CLI: {worker_jwt, expires_in, api_base_url, worker_epoch}

    CLI->>CCR: createV2ReplTransport(worker_jwt, epoch)
    Note over CLI,CCR: SSE(읽기) + CCRClient(쓰기)

    CLI->>CLI: createTokenRefreshScheduler<br/>(만료 5분 전 갱신)

    loop JWT 갱신 주기
        CLI->>API: POST /v1/code/sessions/{id}/bridge (재호출)
        API-->>CLI: {새 worker_jwt, 새 epoch}
        CLI->>CLI: rebuildTransport(새 자격증명)
    end
```

Env-less 경로의 핵심 차별점:

- **register/poll/ack/stop/heartbeat/deregister 없음** -- 환경 수명주기 자체가 존재하지 않는다
- `/bridge` 호출이 곧 등록이다 -- 각 호출마다 epoch가 증가한다
- 별도의 `/worker/register` 없이 `/bridge` 응답의 `worker_epoch`을 직접 사용한다
- REPL 전용이며, 데몬/프린트 모드는 여전히 Environment 기반 경로를 사용한다

```typescript
export async function initEnvLessBridgeCore(
  params: EnvLessBridgeParams,
): Promise<ReplBridgeHandle | null> {
  // 1. 세션 생성 (POST /v1/code/sessions, env_id 없음)
  const createdSessionId = await withRetry(
    () => createCodeSession(baseUrl, accessToken, title, cfg.http_timeout_ms, tags),
    'createCodeSession', cfg,
  )

  // 2. Bridge 자격증명 조회 (POST /bridge -> worker_jwt, expires_in, api_base_url)
  const credentials = await withRetry(
    () => fetchRemoteCredentials(sessionId, baseUrl, accessToken, cfg.http_timeout_ms),
    'fetchRemoteCredentials', cfg,
  )

  // 3. v2 전송 구축 (SSETransport + CCRClient)
  const sessionUrl = buildCCRv2SdkUrl(credentials.api_base_url, sessionId)
  transport = await createV2ReplTransport({
    sessionUrl,
    ingressToken: credentials.worker_jwt,
    sessionId,
    epoch: credentials.worker_epoch,
    heartbeatIntervalMs: cfg.heartbeat_interval_ms,
    getAuthToken: () => credentials.worker_jwt,
    outboundOnly,
  })

  // 4. JWT 갱신 스케줄러
  const refresh = createTokenRefreshScheduler({
    refreshBufferMs: cfg.token_refresh_buffer_ms,
    onRefresh: (sid, oauthToken) => {
      // /bridge 재호출 -> 새 JWT + 새 epoch -> 전송 재구축
    },
  })
  refresh.scheduleFromExpiresIn(sessionId, credentials.expires_in)
  // ...
}
```

---

## 4. 메시지 프로토콜

Bridge의 메시지 프로토콜은 **discriminated union** 패턴을 사용하며, 세 가지 주요 메시지 카테고리로 구성된다.

### 4.1 SDKMessage (대화 메시지)

`type` 필드로 구분되는 유니온 타입이다:

| type | 설명 |
|------|------|
| `user` | 사용자 입력 메시지 |
| `assistant` | AI 응답 메시지 |
| `system` (subtype: `local_command`) | 슬래시 명령어 시스템 이벤트 |
| `result` | 세션 완료/종료 결과 |

메시지 적격성 판별은 `isEligibleBridgeMessage`에서 수행한다. 가상(virtual) 메시지, 도구 결과, 진행 상황 등 내부 REPL 통신은 브릿지로 전달되지 않는다:

```typescript
export function isEligibleBridgeMessage(m: Message): boolean {
  // 가상 메시지 (REPL 내부 호출)는 표시 전용 -- 브릿지/SDK 소비자는
  // 작업을 요약하는 REPL tool_use/result를 본다.
  if ((m.type === 'user' || m.type === 'assistant') && m.isVirtual) {
    return false
  }
  return (
    m.type === 'user' ||
    m.type === 'assistant' ||
    (m.type === 'system' && m.subtype === 'local_command')
  )
}
```

### 4.2 SDKControlRequest (제어 요청)

서버에서 CLI로 보내는 제어 명령이다. `request.subtype`으로 구분한다:

| subtype | 설명 |
|---------|------|
| `initialize` | 세션 초기화 (capabilities 응답 필요) |
| `interrupt` | 현재 작업 중단 |
| `set_model` | 모델 변경 |
| `set_permission_mode` | 권한 모드 변경 (auto, bypassPermissions 등) |
| `set_max_thinking_tokens` | 최대 사고 토큰 수 설정 |
| `can_use_tool` | 도구 사용 권한 요청 (Permission Delegation) |

타입 가드 함수:

```typescript
export function isSDKControlRequest(value: unknown): value is SDKControlRequest {
  return (
    value !== null &&
    typeof value === 'object' &&
    'type' in value &&
    value.type === 'control_request' &&
    'request_id' in value &&
    'request' in value
  )
}
```

### 4.3 SDKControlResponse (제어 응답)

제어 요청에 대한 응답이다. `response.subtype`이 `success` 또는 `error`이다:

```typescript
export function isSDKControlResponse(value: unknown): value is SDKControlResponse {
  return (
    value !== null &&
    typeof value === 'object' &&
    'type' in value &&
    value.type === 'control_response' &&
    'response' in value
  )
}
```

### 4.4 메시지 라우팅

인그레스 메시지 처리 함수 `handleIngressMessage`가 모든 수신 메시지를 분류하고 라우팅한다:

```mermaid
flowchart TD
    MSG[수신 메시지] --> PARSE[JSON 파싱 + 키 정규화]
    PARSE --> CR{control_response?}
    CR -->|예| PERM[onPermissionResponse 콜백]
    CR -->|아니오| CQ{control_request?}
    CQ -->|예| CTRL[handleServerControlRequest]
    CQ -->|아니오| SDK{SDKMessage?}
    SDK -->|아니오| DROP[무시]
    SDK -->|예| ECHO{에코 체크<br/>recentPostedUUIDs}
    ECHO -->|에코| DROP
    ECHO -->|아니오| DEDUP{재전달 체크<br/>recentInboundUUIDs}
    DEDUP -->|중복| DROP
    DEDUP -->|아니오| USER{type === 'user'?}
    USER -->|예| FWD[onInboundMessage 콜백]
    USER -->|아니오| DROP
```

```typescript
export function handleIngressMessage(
  data: string,
  recentPostedUUIDs: BoundedUUIDSet,
  recentInboundUUIDs: BoundedUUIDSet,
  onInboundMessage: ((msg: SDKMessage) => void | Promise<void>) | undefined,
  onPermissionResponse?: ((response: SDKControlResponse) => void) | undefined,
  onControlRequest?: ((request: SDKControlRequest) => void) | undefined,
): void {
  try {
    const parsed: unknown = normalizeControlMessageKeys(jsonParse(data))

    if (isSDKControlResponse(parsed)) {
      onPermissionResponse?.(parsed)
      return
    }

    if (isSDKControlRequest(parsed)) {
      onControlRequest?.(parsed)
      return
    }

    if (!isSDKMessage(parsed)) return

    const uuid =
      'uuid' in parsed && typeof parsed.uuid === 'string' ? parsed.uuid : undefined

    // 에코 필터링: 우리가 보낸 메시지가 되돌아온 경우
    if (uuid && recentPostedUUIDs.has(uuid)) return

    // 재전달 중복 제거: 이미 전달한 인바운드 프롬프트
    if (uuid && recentInboundUUIDs.has(uuid)) return

    if (parsed.type === 'user') {
      if (uuid) recentInboundUUIDs.add(uuid)
      void onInboundMessage?.(parsed)
    }
  } catch (err) {
    // 파싱 실패 로깅
  }
}
```

---

## 5. 세션 수명주기

### 5.1 Environment 기반 세션 수명주기

```mermaid
stateDiagram-v2
    [*] --> 환경등록: registerBridgeEnvironment
    환경등록 --> 세션생성: createBridgeSession
    세션생성 --> 폴링시작: pollForWork 루프 시작

    state poll_loop {
        폴링시작 --> 대기중: null 응답, 작업 없음
        대기중 --> 폴링시작: 2초 후 재시도
        폴링시작 --> 작업수신: WorkResponse
    }

    작업수신 --> 시크릿디코드: decodeWorkSecret
    시크릿디코드 --> URL구성: buildSdkUrl 또는 buildCCRv2SdkUrl
    URL구성 --> 전송연결: v1 또는 v2
    전송연결 --> 작업확인: acknowledgeWork
    작업확인 --> 활성: 메시지 송수신

    활성 --> 정상종료: close code 1000
    활성 --> 비정상종료: 네트워크 오류
    비정상종료 --> 환경재연결: reconnectEnvironmentWithSession
    환경재연결 --> 폴링시작: 성공
    환경재연결 --> 해제: 재시도 한도 초과, 3회

    정상종료 --> 해제: teardown
    해제 --> [*]
```

### 5.2 Env-less 세션 수명주기

```mermaid
stateDiagram-v2
    [*] --> 세션생성: POST /v1/code/sessions
    세션생성 --> JWT조회: POST sessions/id/bridge
    JWT조회 --> 전송구축: createV2ReplTransport

    전송구축 --> 활성: SSE + CCRClient 연결

    활성 --> JWT만료: 401 수신 또는 선제적 갱신
    JWT만료 --> JWT재조회: POST /bridge 재호출
    JWT재조회 --> 전송재구축: rebuildTransport
    전송재구축 --> 활성

    활성 --> 해제: teardown
    해제 --> [*]
```

### 5.3 Work Secret 구조

폴링으로 수신한 `WorkResponse`의 `secret` 필드는 base64url 인코딩된 JSON이다:

```typescript
export type WorkSecret = {
  version: number                    // 항상 1
  session_ingress_token: string      // JWT (세션 인그레스 인증용)
  api_base_url: string               // 서버 API 기본 URL
  sources: Array<{
    type: string
    git_info?: { type: string; repo: string; ref?: string; token?: string }
  }>
  auth: Array<{ type: string; token: string }>
  claude_code_args?: Record<string, string> | null
  mcp_config?: unknown | null
  environment_variables?: Record<string, string> | null
  use_code_sessions?: boolean         // 서버 측 CCR v2 선택자
}
```

디코딩 로직:

```typescript
export function decodeWorkSecret(secret: string): WorkSecret {
  const json = Buffer.from(secret, 'base64url').toString('utf-8')
  const parsed: unknown = jsonParse(json)
  if (
    !parsed || typeof parsed !== 'object' ||
    !('version' in parsed) || parsed.version !== 1
  ) {
    throw new Error(`Unsupported work secret version: ...`)
  }
  // session_ingress_token, api_base_url 유효성 검증
  return parsed as WorkSecret
}
```

### 5.4 SDK URL 구성

v1과 v2 경로에서 서로 다른 URL 형식을 사용한다:

```typescript
// v1: WebSocket URL
export function buildSdkUrl(apiBaseUrl: string, sessionId: string): string {
  const isLocalhost = apiBaseUrl.includes('localhost') || apiBaseUrl.includes('127.0.0.1')
  const protocol = isLocalhost ? 'ws' : 'wss'
  const version = isLocalhost ? 'v2' : 'v1'
  const host = apiBaseUrl.replace(/^https?:\/\//, '').replace(/\/+$/, '')
  return `${protocol}://${host}/${version}/session_ingress/ws/${sessionId}`
}

// v2: HTTP URL (SSE + CCR 엔드포인트)
export function buildCCRv2SdkUrl(apiBaseUrl: string, sessionId: string): string {
  const base = apiBaseUrl.replace(/\/+$/, '')
  return `${base}/v1/code/sessions/${sessionId}`
}
```

### 5.5 환경 재연결 전략

네트워크 단절 시 두 가지 전략을 순차적으로 시도한다:

**전략 1 -- 제자리 재연결 (Reconnect-in-place)**
- 기존 `environmentId`로 `registerBridgeEnvironment` 재시도
- 서버가 같은 ID를 반환하면 `reconnectSession`으로 기존 세션 재큐잉
- 기존 URL 유지, 이력 재전송 불필요

**전략 2 -- 새 세션 생성 (Fresh session fallback)**
- 서버가 다른 ID를 반환하면 (원본 환경 TTL 만료) 기존 세션 아카이브
- 새 세션을 현재 등록된 환경에 생성
- `previouslyFlushedUUIDs` 초기화하여 이력 재전송

재연결 시도 횟수는 `MAX_ENVIRONMENT_RECREATIONS = 3`으로 제한된다.

---

## 6. 전송 계층 (Transport Layers)

### 6.1 ReplBridgeTransport 추상화

v1과 v2 전송 프로토콜을 통합하는 인터페이스:

```typescript
export type ReplBridgeTransport = {
  write(message: StdoutMessage): Promise<void>
  writeBatch(messages: StdoutMessage[]): Promise<void>
  close(): void
  isConnectedStatus(): boolean
  getStateLabel(): string
  setOnData(callback: (data: string) => void): void
  setOnClose(callback: (closeCode?: number) => void): void
  setOnConnect(callback: () => void): void
  connect(): void
  getLastSequenceNum(): number      // SSE 시퀀스 고수위선 (v1은 항상 0)
  readonly droppedBatchCount: number // 삭제된 배치 수 (v2는 항상 0)
  reportState(state: SessionState): void
  reportMetadata(metadata: Record<string, unknown>): void
  reportDelivery(eventId: string, status: 'processing' | 'processed'): void
  flush(): Promise<void>
}
```

### 6.2 v1 전송: HybridTransport (WebSocket)

양방향 WebSocket 기반의 단순한 구조:

```
읽기: WebSocket ← 서버
쓰기: WebSocket → 서버 (또는 HTTP POST → Session Ingress)
```

```typescript
export function createV1ReplTransport(hybrid: HybridTransport): ReplBridgeTransport {
  return {
    write: msg => hybrid.write(msg),
    writeBatch: msgs => hybrid.writeBatch(msgs),
    close: () => hybrid.close(),
    isConnectedStatus: () => hybrid.isConnectedStatus(),
    getStateLabel: () => hybrid.getStateLabel(),
    setOnData: cb => hybrid.setOnData(cb),
    setOnClose: cb => hybrid.setOnClose(cb),
    setOnConnect: cb => hybrid.setOnConnect(cb),
    connect: () => void hybrid.connect(),
    getLastSequenceNum: () => 0,        // v1은 SSE 시퀀스를 사용하지 않음
    get droppedBatchCount() { return hybrid.droppedBatchCount },
    reportState: () => {},               // v1에서는 no-op
    reportMetadata: () => {},
    reportDelivery: () => {},
    flush: () => Promise.resolve(),
  }
}
```

v1에서 인증은 **OAuth** 토큰을 선호한다. 표준 OAuth 갱신 흐름으로 만료를 처리하므로 별도의 JWT 갱신 스케줄러가 필요 없다.

### 6.3 v2 전송: SSETransport + CCRClient

읽기와 쓰기를 분리한 구조:

```mermaid
graph LR
    subgraph "v2 전송"
        SSE[SSETransport<br/>GET /worker/events/stream<br/>읽기 전용]
        CCR[CCRClient<br/>POST /worker/events<br/>쓰기 전용]
    end

    SRV["서버"] -->|"SSE 이벤트 스트림"| SSE
    CCR -->|"HTTP POST 배치"| SRV
    CCR -->|"PUT /worker 상태/하트비트"| SRV
    CCR -->|"POST /worker/events/id/delivery"| SRV
```

v2에서 인증은 **JWT**를 요구한다. `register_worker.go`가 JWT의 `session_id` 클레임을 검증하며, OAuth 토큰은 이 클레임을 포함하지 않으므로 사용할 수 없다.

```typescript
export async function createV2ReplTransport(opts: {
  sessionUrl: string
  ingressToken: string
  sessionId: string
  initialSequenceNum?: number
  epoch?: number
  heartbeatIntervalMs?: number
  heartbeatJitterFraction?: number
  outboundOnly?: boolean
  getAuthToken?: () => string | undefined
}): Promise<ReplBridgeTransport> {
  const { sessionUrl, ingressToken, sessionId, initialSequenceNum, getAuthToken } = opts

  // 인스턴스별 인증 헤더 빌더 (다중 세션 안전)
  let getAuthHeaders: (() => Record<string, string>) | undefined
  if (getAuthToken) {
    getAuthHeaders = (): Record<string, string> => {
      const token = getAuthToken()
      if (!token) return {}
      return { Authorization: `Bearer ${token}` }
    }
  } else {
    updateSessionIngressAuthToken(ingressToken)
  }

  // epoch: /bridge 응답에서 왔으면 그대로, 아니면 registerWorker 호출
  const epoch = opts.epoch ?? (await registerWorker(sessionUrl, ingressToken))

  const sseUrl = new URL(sessionUrl)
  sseUrl.pathname = sseUrl.pathname.replace(/\/$/, '') + '/worker/events/stream'

  const sse = new SSETransport(sseUrl, {}, sessionId, undefined, initialSequenceNum, getAuthHeaders)
  const ccr = new CCRClient(sse, new URL(sessionUrl), {
    getAuthHeaders,
    heartbeatIntervalMs: opts.heartbeatIntervalMs,
    heartbeatJitterFraction: opts.heartbeatJitterFraction,
    onEpochMismatch: () => {
      // 409 Conflict: epoch 불일치 -> 자원 정리 후 예외 발생
      ccr.close()
      sse.close()
      onCloseCb?.(4090)
      throw new Error('epoch superseded')
    },
  })

  // 즉시 delivery ACK: 'received' + 'processed' 동시 전송
  // 재연결 시 phantom 프롬프트 증식 방지
  sse.setOnEvent(event => {
    ccr.reportDelivery(event.event_id, 'received')
    ccr.reportDelivery(event.event_id, 'processed')
  })

  return {
    write(msg) { return ccr.writeEvent(msg) },
    async writeBatch(msgs) {
      for (const m of msgs) {
        if (closed) break
        await ccr.writeEvent(m)
      }
    },
    connect() {
      if (!opts.outboundOnly) void sse.connect()
      void ccr.initialize(epoch).then(
        () => { ccrInitialized = true; onConnectCb?.() },
        (err) => { ccr.close(); sse.close(); onCloseCb?.(4091) },
      )
    },
    // ... 나머지 인터페이스 구현
  }
}
```

### 6.4 Epoch 불일치 복구

서버의 worker epoch와 클라이언트의 epoch가 일치하지 않으면 409 Conflict가 발생한다:

```
클라이언트 epoch=5, 서버 epoch=6 (다른 /bridge 호출이 epoch를 증가시킴)
→ 409 Conflict
→ onEpochMismatch: CCRClient 종료 + SSE 종료 + onClose(4090)
→ 폴링 루프가 깨어남 → 서버가 작업 재디스패치 → 새 전송 구축
```

종료 코드 정리:

| 코드 | 의미 |
|------|------|
| 1000 | 정상 종료 |
| 1002 | 프로토콜 오류 |
| 4001 | 서버 거부 |
| 4090 | CCR epoch 불일치 |
| 4091 | CCR 초기화 실패 |
| 4092 | SSE 재연결 예산 소진 |

### 6.5 시퀀스 번호 캐리오버

전송 교체 시 SSE 시퀀스 번호를 이전하여 서버가 전체 이력을 재전송하는 것을 방지한다:

```typescript
// 전송 교체 전
const seq = transport.getLastSequenceNum()
if (seq > lastTransportSequenceNum) {
  lastTransportSequenceNum = seq
}
transport.close()

// 새 전송 생성 시 이전 시퀀스 전달
transport = await createV2ReplTransport({
  sessionUrl,
  ingressToken: fresh.worker_jwt,
  sessionId,
  initialSequenceNum: lastTransportSequenceNum, // 여기
  epoch: fresh.worker_epoch,
  // ...
})
```

새 세션 생성 시에는 시퀀스 번호를 0으로 리셋한다. 이전 세션의 시퀀스 번호를 새 스트림에 적용하면 이벤트가 무음으로 삭제되기 때문이다.

---

## 7. 권한 위임 (Permission Delegation)

```mermaid
sequenceDiagram
    participant 자식 as Claude Code (자식/REPL)
    participant 브릿지 as Bridge
    participant 서버 as 서버
    participant 사용자 as 웹/IDE 사용자

    자식->>브릿지: control_request (can_use_tool)
    브릿지->>서버: 전송 (SSE/WS)
    서버->>사용자: 도구 사용 권한 프롬프트

    사용자->>서버: 승인/거부
    서버->>브릿지: control_response
    브릿지->>자식: control_response

    Note over 브릿지: reportState('running')<br/>requires_action 상태 해제
```

서버에서 `control_request`를 보내면 Bridge는 ~10-14초 내에 응답해야 한다. 응답하지 않으면 서버가 WebSocket을 종료한다:

```typescript
export function handleServerControlRequest(
  request: SDKControlRequest,
  handlers: ServerControlRequestHandlers,
): void {
  const { transport, sessionId, outboundOnly, onInterrupt, onSetModel,
          onSetMaxThinkingTokens, onSetPermissionMode } = handlers

  // outbound-only 모드: 변경 요청에 에러 응답 (initialize 제외)
  if (outboundOnly && request.request.subtype !== 'initialize') {
    response = {
      type: 'control_response',
      response: {
        subtype: 'error',
        request_id: request.request_id,
        error: 'This session is outbound-only. Enable Remote Control locally to allow inbound control.',
      },
    }
    void transport.write(event)
    return
  }

  switch (request.request.subtype) {
    case 'initialize':
      // 최소 capabilities로 응답 -- REPL이 직접 처리
      response = {
        type: 'control_response',
        response: {
          subtype: 'success',
          request_id: request.request_id,
          response: {
            commands: [], output_style: 'normal',
            available_output_styles: ['normal'],
            models: [], account: {}, pid: process.pid,
          },
        },
      }
      break

    case 'set_model':
      onSetModel?.(request.request.model)
      // success 응답
      break

    case 'set_permission_mode': {
      const verdict = onSetPermissionMode?.(request.request.mode) ?? {
        ok: false,
        error: 'set_permission_mode is not supported in this context',
      }
      // verdict.ok에 따라 success 또는 error 응답
      break
    }

    case 'interrupt':
      onInterrupt?.()
      // success 응답
      break

    default:
      // 알 수 없는 subtype: error 응답
      break
  }

  const event = { ...response, session_id: sessionId }
  void transport.write(event)
}
```

---

## 8. 동시 세션 처리

`bridgeMain.ts`는 다중 세션을 관리하는 독립 실행형 Bridge 서버이다 (`claude remote-control` 명령).

### 8.1 세션 관리 구조

```typescript
// bridgeMain.ts의 핵심 상태
const activeSessions = new Map<string, SessionHandle>()
const sessionStartTimes = new Map<string, number>()
const sessionWorkIds = new Map<string, string>()
const sessionCompatIds = new Map<string, string>()
const sessionIngressTokens = new Map<string, string>()
const sessionTimers = new Map<string, ReturnType<typeof setTimeout>>()
const completedWorkIds = new Set<string>()
const sessionWorktrees = new Map<string, { worktreePath: string; ... }>()
const timedOutSessions = new Set<string>()
const titledSessions = new Set<string>()
```

### 8.2 스폰 모드

세 가지 스폰 모드가 있으며 `SpawnMode` 타입으로 정의된다:

```typescript
export type SpawnMode = 'single-session' | 'worktree' | 'same-dir'
```

| 모드 | 설명 | 수명주기 |
|------|------|---------|
| `single-session` | 하나의 세션, 종료 시 브릿지도 종료 | 결합 |
| `worktree` | 세션마다 격리된 git worktree | 영속적 서버 |
| `same-dir` | 모든 세션이 동일 디렉토리 공유 | 영속적 서버 |

기본 최대 세션 수는 `SPAWN_SESSIONS_DEFAULT = 32`이며, GrowthBook `tengu_ccr_bridge_multi_session` 게이트로 활성화된다.

### 8.3 작업 수신 및 세션 스폰

```mermaid
flowchart TD
    POLL[pollForWork] --> WORK{작업 있음?}
    WORK -->|아니오| SLEEP[용량에 따라 대기]
    SLEEP --> POLL

    WORK -->|예| COMPLETED{이미 완료?}
    COMPLETED -->|예| SKIP[건너뛰기]
    SKIP --> POLL

    COMPLETED -->|아니오| DECODE[decodeWorkSecret]
    DECODE --> TYPE{work.data.type}

    TYPE -->|healthcheck| ACK1[ack + 로그]
    TYPE -->|session| EXISTING{기존 세션?}

    EXISTING -->|예| UPDATE[토큰 갱신]
    UPDATE --> POLL

    EXISTING -->|아니오| CAPACITY{용량 초과?}
    CAPACITY -->|예| WAIT[대기]
    WAIT --> POLL

    CAPACITY -->|아니오| ACK2[acknowledgeWork]
    ACK2 --> V2{use_code_sessions?}

    V2 -->|예| REG[registerWorker + buildCCRv2SdkUrl]
    V2 -->|아니오| WS[buildSdkUrl]

    REG --> WORKTREE{worktree 모드?}
    WS --> WORKTREE

    WORKTREE -->|예| WT[createAgentWorktree]
    WORKTREE -->|아니오| SPAWN

    WT --> SPAWN[spawner.spawn]
    SPAWN --> TRACK[activeSessions에 등록]
```

### 8.4 세션 완료 처리

세션 종료 시 수명주기 결정:

```typescript
// bridgeMain.ts 내부
function onSessionDone(sessionId, startTime, handle) {
  return (rawStatus) => {
    // 정리: activeSessions, timers, worktrees 등에서 제거
    activeSessions.delete(sessionId)
    capacityWake.wake()  // 용량 개방 신호

    if (status !== 'interrupted' && workId) {
      trackCleanup(stopWorkWithRetry(api, environmentId, workId, logger))
      completedWorkIds.add(workId)
    }

    // worktree 정리
    const wt = sessionWorktrees.get(sessionId)
    if (wt) {
      trackCleanup(removeAgentWorktree(wt.worktreePath, wt.worktreeBranch, wt.gitRoot))
    }

    // 수명주기 결정
    if (config.spawnMode !== 'single-session') {
      // 다중 세션: 세션 아카이브 후 계속 실행
      trackCleanup(api.archiveSession(compatId))
    } else {
      // 단일 세션: 폴링 루프 종료
      controller.abort()
      return
    }
  }
}
```

---

## 9. 상태 머신 (State Machines)

### 9.1 Bridge 상태

```mermaid
stateDiagram-v2
    [*] --> ready: 초기화 완료

    ready --> connected: 전송 연결됨 - onConnect
    connected --> reconnecting: 연결 끊김 - onClose/401
    reconnecting --> connected: 재연결 성공
    reconnecting --> failed: 재연결 한도 초과 또는 JWT 갱신 실패

    connected --> failed: 세션 종료 1000 또는 치명적 오류
    ready --> failed: 등록 실패 또는 세션 생성 실패

    failed --> [*]
```

```typescript
export type BridgeState = 'ready' | 'connected' | 'reconnecting' | 'failed'
```

### 9.2 FlushGate 상태 머신

히스토리 플러시 중 메시지 순서를 보장하는 게이트:

```mermaid
stateDiagram-v2
    [*] --> 비활성: 초기 상태

    비활성 --> 활성: start
    note right of 활성: enqueue true, 항목이 큐에 저장됨

    활성 --> 비활성: end, 큐 항목 반환
    note right of 비활성: enqueue false, 직접 전송

    활성 --> 비활성: drop, 큐 항목 폐기
    note left of 비활성: 전송 영구 종료 시

    활성 --> 비활성: deactivate, 항목 유지
    note right of 비활성: 전송 교체 시, 새 전송이 drain
```

```typescript
export class FlushGate<T> {
  private _active = false
  private _pending: T[] = []

  get active(): boolean { return this._active }
  get pendingCount(): number { return this._pending.length }

  start(): void { this._active = true }

  end(): T[] {
    this._active = false
    return this._pending.splice(0)
  }

  enqueue(...items: T[]): boolean {
    if (!this._active) return false
    this._pending.push(...items)
    return true
  }

  drop(): number {
    this._active = false
    const count = this._pending.length
    this._pending.length = 0
    return count
  }

  deactivate(): void {
    this._active = false
  }
}
```

`FlushGate`의 세 가지 종료 경로:
- `end()`: 정상 완료. 큐 항목을 반환하여 드레인
- `drop()`: 전송 영구 종료. 큐 항목 폐기
- `deactivate()`: 전송 교체. 항목 유지, 새 전송의 플러시가 드레인

---

## 10. 백오프 및 폴링 전략

### 10.1 폴링 간격 설정

```typescript
export type PollIntervalConfig = {
  poll_interval_ms_not_at_capacity: number    // 기본값: 2000 (2초)
  poll_interval_ms_at_capacity: number        // 기본값: 600000 (10분)
  non_exclusive_heartbeat_interval_ms: number // 기본값: 0 (비활성)
  multisession_poll_interval_ms_not_at_capacity: number
  multisession_poll_interval_ms_partial_capacity: number
  multisession_poll_interval_ms_at_capacity: number
  reclaim_older_than_ms: number               // 기본값: 5000
  session_keepalive_interval_v2_ms: number    // 기본값: 120000 (2분)
}
```

GrowthBook `tengu_bridge_poll_interval_config` 플래그를 통해 실시간 조정 가능하다.

### 10.2 폴링 루프 로직

```mermaid
flowchart TD
    START[루프 시작] --> POLL[pollForWork]

    POLL --> WORK{작업 있음?}
    WORK -->|예| PROCESS[작업 처리]
    PROCESS --> START

    WORK -->|아니오| CAP{용량 초과?}

    CAP -->|예| HB{하트비트 활성?}
    HB -->|예| HBL[하트비트 루프<br/>60초마다 heartbeatWork]
    HBL --> HBEXIT{종료 이유}
    HBEXIT -->|"auth_failed/fatal"| SLEEP2[지연 후 재폴링]
    HBEXIT -->|"capacity_changed"| START
    HBEXIT -->|"poll_due"| START
    HB -->|아니오| CAPRECHECK{at_capacity_ms > 0?}
    CAPRECHECK -->|예| CAPSLEEP[10분 대기<br/>capacityWake로 조기 깨움]
    CAPRECHECK -->|아니오| START
    CAPSLEEP --> START

    CAP -->|아니오| PARTIALSLEEP[부분 용량 / 유휴 대기<br/>2초]
    PARTIALSLEEP --> START

    SLEEP2 --> START
```

### 10.3 연결 백오프 (bridgeMain.ts)

```typescript
const DEFAULT_BACKOFF: BackoffConfig = {
  connInitialMs: 2_000,      // 연결 오류 초기 지연
  connCapMs: 120_000,        // 연결 오류 최대 지연 (2분)
  connGiveUpMs: 600_000,     // 연결 오류 포기 시점 (10분)
  generalInitialMs: 500,     // 일반 오류 초기 지연
  generalCapMs: 30_000,      // 일반 오류 최대 지연
  generalGiveUpMs: 600_000,  // 일반 오류 포기 시점 (10분)
}
```

### 10.4 수면 감지 (Sleep Detection)

노트북이 절전 모드에서 깨어났을 때를 감지하여 백오프를 리셋한다:

```typescript
function pollSleepDetectionThresholdMs(backoff: BackoffConfig): number {
  // 최대 백오프 상한의 2배: 정상 백오프 지연이 잘못된 수면 감지를 트리거하지 않도록
  return backoff.connCapMs * 2
}
```

`time_since_last_poll > threshold`이면 시스템이 절전 모드에서 깨어난 것으로 판단하고 백오프 카운터를 리셋한다.

### 10.5 CapacityWake 프리미티브

용량이 확보되었을 때 대기 중인 폴링 루프를 조기에 깨우는 메커니즘:

```typescript
export type CapacityWake = {
  signal(): CapacitySignal  // 외부 시그널 또는 용량 해제 시 abort
  wake(): void              // 현재 대기 즉시 중단
}

export function createCapacityWake(outerSignal: AbortSignal): CapacityWake {
  let wakeController = new AbortController()

  function wake(): void {
    wakeController.abort()
    wakeController = new AbortController()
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

두 개의 AbortSignal (외부 루프 종료 + 용량 해제)을 병합하여 어느 쪽이든 먼저 발생하면 sleep을 깨운다. 세션 완료, 전송 손실 시 `wake()`가 호출되어 즉시 새 작업을 수용할 수 있다.

---

## 11. 핵심 패턴들

### 11.1 BoundedUUIDSet (링 버퍼 중복 제거)

고정 용량의 환형 버퍼 기반 UUID 집합이다. O(1) 메모리로 에코 필터링과 재전달 중복 제거를 수행한다:

```typescript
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
    // 현재 쓰기 위치의 기존 항목을 퇴출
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

  clear(): void {
    this.set.clear()
    this.ring.fill(undefined)
    this.writeIdx = 0
  }
}
```

두 가지 인스턴스가 사용된다:
- `recentPostedUUIDs` (용량: 2000) -- 우리가 보낸 메시지의 에코 필터링
- `recentInboundUUIDs` (용량: 2000) -- 서버 재전달 중복 제거

메시지는 시간순으로 추가되므로, 퇴출되는 항목은 항상 가장 오래된 것이다. 후크의 `lastWrittenIndexRef`가 1차 중복 제거이고, 이 집합은 2차 안전망이다.

### 11.2 Generation Counter (오래된 비동기 처리 방지)

v2 전송에서 비동기 handshake 경합을 감지한다:

```typescript
let v2Generation = 0

// onWorkReceived에서:
v2Generation++
const myGen = v2Generation

// registerWorker() 완료 후:
if (myGen !== v2Generation) {
  // 이 handshake 사이에 다른 onWorkReceived가 발생 -- 이 전송은 무효
  return
}
```

두 번의 `onWorkReceived`가 경합하면 둘 다 `registerWorker()`를 호출하여 서버 epoch를 증가시킨다. `transport !== null` 검사만으로는 어느 것이 올바른지 판별할 수 없다. generation counter가 전송 상태와 무관하게 오래된 해결을 감지한다.

### 11.3 세션 ID 리태깅 (cse_* <-> session_*)

CCR v2 호환성 계층에서는 동일한 UUID에 대해 서로 다른 접두사를 사용한다:

```typescript
// cse_* -> session_* (v1 호환 API용)
export function toCompatSessionId(id: string): string {
  if (!id.startsWith('cse_')) return id
  if (_isCseShimEnabled && !_isCseShimEnabled()) return id
  return 'session_' + id.slice('cse_'.length)
}

// session_* -> cse_* (인프라 계층 호출용)
export function toInfraSessionId(id: string): string {
  if (!id.startsWith('session_')) return id
  return 'cse_' + id.slice('session_'.length)
}
```

| 계층 | 사용하는 ID 형식 | 예시 |
|------|-----------------|------|
| 작업 폴링 (인프라) | `cse_*` | `cse_abc123` |
| 세션 관리 API (호환) | `session_*` | `session_abc123` |
| Worker 엔드포인트 | `cse_*` | `cse_abc123` |
| 아카이브/타이틀 API | `session_*` | `session_abc123` |

`sameSessionId` 함수로 접두사와 무관하게 UUID를 비교한다:

```typescript
export function sameSessionId(a: string, b: string): boolean {
  if (a === b) return true
  const aBody = a.slice(a.lastIndexOf('_') + 1)
  const bBody = b.slice(b.lastIndexOf('_') + 1)
  return aBody.length >= 4 && aBody === bBody
}
```

### 11.4 Result 메시지 (세션 아카이브 트리거)

서버가 세션 아카이브를 트리거하려면 WS 종료 전에 `result` 이벤트를 받아야 한다:

```typescript
export function makeResultMessage(sessionId: string): SDKResultSuccess {
  return {
    type: 'result',
    subtype: 'success',
    duration_ms: 0,
    duration_api_ms: 0,
    is_error: false,
    num_turns: 0,
    result: '',
    stop_reason: null,
    total_cost_usd: 0,
    usage: { ...EMPTY_USAGE },
    modelUsage: {},
    permission_denials: [],
    session_id: sessionId,
    uuid: randomUUID(),
  }
}
```

teardown 시 result 메시지를 보낸 **후에** 아카이브를 호출한다. `transport.write()`가 enqueue만 완료하면 즉시 반환하므로, 아카이브 호출의 지연(100-500ms) 동안 실제 POST가 완료된다.

---

## 12. 디버그 및 장애 주입

### 12.1 BridgeDebugHandle

`USER_TYPE === 'ant'`일 때만 활성화되는 디버그 인터페이스이다. `/bridge-kick` 슬래시 명령으로 접근한다:

```typescript
export type BridgeDebugHandle = {
  /** 전송의 영구 종료 핸들러를 직접 호출 */
  fireClose: (code: number) => void
  /** reconnectEnvironmentWithSession() 호출 */
  forceReconnect: () => void
  /** 다음 N번의 API 호출에 장애 주입 */
  injectFault: (fault: BridgeFault) => void
  /** 용량 초과 sleep 중단 (장애 주입이 즉시 발동되도록) */
  wakePollLoop: () => void
  /** env/session ID 정보 */
  describe: () => string
}
```

### 12.2 장애 주입 시스템

실제 운영 환경에서 관찰된 장애 모드를 재현한다 (BQ 2026-03-12, 7일 윈도우 기준):

| 장애 모드 | 빈도 | 설명 |
|-----------|------|------|
| poll 404 `not_found_error` | 147K 세션/주 | 비활성 onEnvironmentLost 게이트 |
| `ws_closed` 1002/1006 | 22K 세션/주 | 종료 후 좀비 폴링 |
| register 일시적 실패 | 잔여 | doReconnect 중 네트워크 블립 |

```typescript
type BridgeFault = {
  method: 'pollForWork' | 'registerBridgeEnvironment' | 'reconnectSession' | 'heartbeatWork'
  kind: 'fatal' | 'transient'  // fatal -> BridgeFatalError, transient -> axios 거부
  status: number
  errorType?: string
  count: number                  // 남은 주입 횟수
}

export function wrapApiForFaultInjection(api: BridgeApiClient): BridgeApiClient {
  function consume(method: BridgeFault['method']): BridgeFault | null {
    const idx = faultQueue.findIndex(f => f.method === method)
    if (idx === -1) return null
    const fault = faultQueue[idx]!
    fault.count--
    if (fault.count <= 0) faultQueue.splice(idx, 1)
    return fault
  }

  function throwFault(fault: BridgeFault, context: string): never {
    if (fault.kind === 'fatal') {
      throw new BridgeFatalError(`[injected] ${context} ${fault.status}`, fault.status, fault.errorType)
    }
    throw new Error(`[injected transient] ${context} ${fault.status}`)
  }

  return {
    ...api,
    async pollForWork(envId, secret, signal, reclaimMs) {
      const f = consume('pollForWork')
      if (f) throwFault(f, 'Poll')
      return api.pollForWork(envId, secret, signal, reclaimMs)
    },
    async registerBridgeEnvironment(config) {
      const f = consume('registerBridgeEnvironment')
      if (f) throwFault(f, 'Registration')
      return api.registerBridgeEnvironment(config)
    },
    async reconnectSession(envId, sessionId) {
      const f = consume('reconnectSession')
      if (f) throwFault(f, 'ReconnectSession')
      return api.reconnectSession(envId, sessionId)
    },
    async heartbeatWork(envId, workId, token) {
      const f = consume('heartbeatWork')
      if (f) throwFault(f, 'Heartbeat')
      return api.heartbeatWork(envId, workId, token)
    },
  }
}
```

외부 빌드에서는 `wrapApiForFaultInjection`이 호출되지 않으므로 오버헤드가 0이다.

### 12.3 SIGUSR2 핸들러

`USER_TYPE === 'ant'`이고 macOS/Linux에서 `SIGUSR2`를 수신하면 `reconnectEnvironmentWithSession()`을 강제 호출한다. 폴링의 ~30초 대기 없이 즉시 디버그 로그에서 복구 과정을 관찰할 수 있다.

### 12.4 시크릿 비밀 삭제

로그에서 민감한 정보(JWT, 시크릿)는 자동으로 삭제된다. `logForDebugging`은 토큰 값을 직접 포함하지 않으며, 디버그 핸들의 `describe()`도 ID 수준의 정보만 노출한다.

---

## 13. 세션 ID 호환성 계층

CCR v2의 호환성 계층은 한 UUID에 대해 두 가지 "의상(costume)"을 사용한다:

```mermaid
graph LR
    subgraph "v1 호환 계층"
        SESSION["session_abc123"]
    end

    subgraph "인프라 계층"
        CSE["cse_abc123"]
    end

    subgraph "기저 UUID"
        UUID["abc123"]
    end

    SESSION ---|toInfraSessionId| CSE
    CSE ---|toCompatSessionId| SESSION
    SESSION ---|sameSessionId| CSE
    UUID --> SESSION
    UUID --> CSE
```

이 계층이 필요한 이유:
- `createBridgeSession` (v1 API)은 `session_*`를 반환 (`compat/convert.go:41`)
- 작업 폴링 (인프라)은 `cse_*`를 반환 (`container_manager.go:129`)
- Worker 엔드포인트는 `cse_*`를 기대
- 세션 아카이브/타이틀 API는 `session_*`를 기대 (`TagSession` 검증)

GrowthBook `tengu_bridge_repl_v2_cse_shim_enabled` 킬 스위치로 shim을 비활성화할 수 있다. `setCseShimGate()`를 통해 SDK 번들에서 GrowthBook 의존성 없이 게이트를 주입한다.

---

## 14. 파일 구조 가이드

### 14.1 핵심 파일

| 파일 | 줄 수 (대략) | 역할 |
|------|-------------|------|
| `replBridge.ts` | ~1400 | 단일 세션 인-프로세스 브릿지 코어 (`initBridgeCore`) |
| `remoteBridgeCore.ts` | ~750 | Env-less 브릿지 코어 (`initEnvLessBridgeCore`) |
| `bridgeMain.ts` | ~1300 | 다중 세션 스폰 브릿지 (`runBridgeLoop`) |
| `bridgeMessaging.ts` | ~460 | 공유 메시지 처리: 타입 가드, 라우팅, 중복 제거 |
| `replBridgeTransport.ts` | ~370 | v1/v2 전송 추상화 및 어댑터 |
| `bridgeApi.ts` | ~300+ | Environments API 클라이언트 |
| `bridgeDebug.ts` | ~136 | 장애 주입 (ant 전용) |

### 14.2 보조 파일

| 파일 | 역할 |
|------|------|
| `initReplBridge.ts` | REPL 래퍼: 부트스트랩 상태 → `initBridgeCore` 위임 |
| `workSecret.ts` | 시크릿 디코딩, URL 구성, worker 등록 |
| `sessionIdCompat.ts` | `cse_*` <-> `session_*` 태그 변환 |
| `flushGate.ts` | 히스토리 플러시 중 메시지 순서 보장 |
| `capacityWake.ts` | 다중 신호 AbortSignal 병합 |
| `pollConfigDefaults.ts` | 폴링 간격 기본값 |
| `bridgeConfig.ts` | OAuth 토큰/URL 조회 |
| `bridgeEnabled.ts` | GrowthBook 게이트 체크 |
| `envLessBridgeConfig.ts` | Env-less 경로 설정 |
| `bridgePointer.ts` | 크래시 복구 포인터 (디스크 PID 파일) |
| `jwtUtils.ts` | JWT 만료 전 선제적 갱신 스케줄러 |
| `types.ts` | 공유 타입 정의 |

### 14.3 번들 격리 원칙

코드가 의존성 주입 패턴을 광범위하게 사용하는 이유는 **번들 크기 최적화**이다:

- `initBridgeCore`가 `createSession`, `archiveSession`, `toSDKMessages`를 콜백으로 받는다
- 직접 import하면 `commands.ts` → React 컴포넌트 트리 전체(~1300 모듈)가 번들에 포함된다
- 데몬 호출자(Agent SDK)는 이러한 무거운 의존성 없이 경량 버전을 주입한다
- `sessionIdCompat.ts`의 `setCseShimGate()`도 같은 이유로 GrowthBook 직접 import를 피한다

---

*이 문서는 Claude Code 소스 코드 분석을 기반으로 작성되었으며, `src/bridge/` 디렉토리의 코드를 기준으로 한다.*
