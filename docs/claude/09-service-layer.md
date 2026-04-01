# 09. 서비스 레이어 (Service Layer)

## 개요

Claude Code의 서비스 레이어는 `src/services/` 디렉토리에 위치하며, CLI 전체의 외부 통신과 상태 관리를 담당하는 중간 계층이다. API 호출, MCP 프로토콜, LSP 통합, 대화 압축, 토큰 추정, 피처 플래그, 분석, 인증, 메모리 추출, 정책 관리, 플러그인 시스템까지 **11개의 주요 서비스**를 포함한다.

**핵심 설계 원칙:**
- 모든 외부 통신은 서비스를 통해 추상화된다
- Fail-open 전략: 보조 서비스 실패가 핵심 기능을 차단하지 않는다
- 지연 초기화(lazy init): 필요한 시점에만 비용이 발생한다
- 프로바이더 투명성: 상위 계층은 Anthropic 1P/Bedrock/Vertex/Foundry를 구분하지 않는다

**서비스 디렉토리 구조:**
```
src/services/
  api/            # API 클라이언트 및 스트리밍 (20 files)
  mcp/            # MCP 클라이언트 및 연결 관리 (23 files)
  lsp/            # LSP 서버 관리 (7 files)
  compact/        # 대화 압축 (11 files)
  analytics/      # 분석 및 피처 플래그 (growthbook.ts 외)
  oauth/          # OAuth 인증 (5 files)
  extractMemories/  # 메모리 추출 (2 files)
  policyLimits/   # 정책 제한 (2 files)
  remoteManagedSettings/ # 원격 설정 (5 files)
  plugins/        # 플러그인 관리 (3 files)
  tokenEstimation.ts  # 토큰 추정
```

---

## 서비스 아키텍처 전체 구조

```mermaid
graph TB
    subgraph "Application Layer"
        REPL[REPL / QueryEngine]
        SDK[Agent SDK]
    end

    subgraph "Service Layer"
        API[API Client]
        MCP[MCP Service]
        LSP[LSP Service]
        COMPACT[Compaction Service]
        TOKEN[Token Estimation]
        GB[Feature Flags<br/>GrowthBook]
        ANALYTICS[Analytics]
        OAUTH[OAuth Service]
        MEMORY[Memory Extraction]
        POLICY[Policy Limits]
        REMOTE[Remote Settings]
        PLUGIN[Plugin System]
    end

    subgraph "External Systems"
        ANTHROPIC[Anthropic API]
        BEDROCK[AWS Bedrock]
        VERTEX[GCP Vertex AI]
        FOUNDRY[Azure Foundry]
        MCP_SERVERS[MCP Servers]
        LSP_SERVERS[LSP Servers]
        DD[Datadog]
        GB_API[GrowthBook API]
    end

    REPL --> API
    REPL --> MCP
    REPL --> LSP
    REPL --> COMPACT
    REPL --> TOKEN
    SDK --> API

    API --> ANTHROPIC
    API --> BEDROCK
    API --> VERTEX
    API --> FOUNDRY
    MCP --> MCP_SERVERS
    LSP --> LSP_SERVERS
    ANALYTICS --> DD
    GB --> GB_API
    OAUTH --> ANTHROPIC

    COMPACT --> API
    MEMORY --> API
    TOKEN --> API
    POLICY --> ANTHROPIC
    REMOTE --> ANTHROPIC
```

---

## 1. API 클라이언트 서비스 (api/)

### 1.1 멀티 프로바이더 아키텍처

Claude Code는 단일 `getAnthropicClient()` 팩토리를 통해 4개 프로바이더를 투명하게 지원한다. 환경 변수 기반으로 프로바이더를 감지하며, 상위 계층은 항상 `Anthropic` 타입으로 클라이언트를 받는다.

```typescript
// src/services/api/client.ts
export async function getAnthropicClient({
  apiKey,
  maxRetries,
  model,
  fetchOverride,
  source,
}: {
  apiKey?: string
  maxRetries: number
  model?: string
  fetchOverride?: ClientOptions['fetch']
  source?: string
}): Promise<Anthropic> {
  // ... 공통 헤더 설정 ...
  const defaultHeaders: { [key: string]: string } = {
    'x-app': 'cli',
    'User-Agent': getUserAgent(),
    'X-Claude-Code-Session-Id': getSessionId(),
    ...customHeaders,
    ...(containerId ? { 'x-claude-remote-container-id': containerId } : {}),
    ...(remoteSessionId
      ? { 'x-claude-remote-session-id': remoteSessionId }
      : {}),
    ...(clientApp ? { 'x-client-app': clientApp } : {}),
  }

  // OAuth 토큰 갱신 확인
  await checkAndRefreshOAuthTokenIfNeeded()

  // 프로바이더별 분기
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK)) {
    const { AnthropicBedrock } = await import('@anthropic-ai/bedrock-sdk')
    // ... Bedrock 설정 ...
    return new AnthropicBedrock(bedrockArgs) as unknown as Anthropic
  }
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_FOUNDRY)) {
    const { AnthropicFoundry } = await import('@anthropic-ai/foundry-sdk')
    // ... Foundry 설정 ...
    return new AnthropicFoundry(foundryArgs) as unknown as Anthropic
  }
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX)) {
    const [{ AnthropicVertex }, { GoogleAuth }] = await Promise.all([
      import('@anthropic-ai/vertex-sdk'),
      import('google-auth-library'),
    ])
    // ... Vertex 설정 ...
    return new AnthropicVertex(vertexArgs) as unknown as Anthropic
  }

  // 1P Anthropic Direct API
  return new Anthropic(clientConfig)
}
```

**프로바이더별 인증 방식:**

| 프로바이더 | 환경 변수 | 인증 방식 |
|-----------|----------|----------|
| Anthropic 1P | `ANTHROPIC_API_KEY` | API Key 또는 OAuth Bearer Token |
| AWS Bedrock | `CLAUDE_CODE_USE_BEDROCK` | AWS STS 자격 증명, Bearer Token, skipAuth |
| GCP Vertex | `CLAUDE_CODE_USE_VERTEX` | GoogleAuth (서비스 계정, ADC, gcloud) |
| Azure Foundry | `CLAUDE_CODE_USE_FOUNDRY` | Foundry API Key 또는 Azure AD DefaultCredential |

### 1.2 요청 추적 및 커스텀 헤더

모든 API 요청에 클라이언트 요청 ID가 주입된다. 타임아웃 시 서버 요청 ID가 없어도 서버 로그와 상관 분석이 가능하다.

```typescript
// src/services/api/client.ts
export const CLIENT_REQUEST_ID_HEADER = 'x-client-request-id'

function buildFetch(
  fetchOverride: ClientOptions['fetch'],
  source: string | undefined,
): ClientOptions['fetch'] {
  const inner = fetchOverride ?? globalThis.fetch
  const injectClientRequestId =
    getAPIProvider() === 'firstParty' && isFirstPartyAnthropicBaseUrl()
  return (input, init) => {
    const headers = new Headers(init?.headers)
    if (injectClientRequestId && !headers.has(CLIENT_REQUEST_ID_HEADER)) {
      headers.set(CLIENT_REQUEST_ID_HEADER, randomUUID())
    }
    // ... 디버그 로깅 ...
    return inner(input, { ...init, headers })
  }
}
```

`ANTHROPIC_CUSTOM_HEADERS` 환경 변수로 추가 헤더를 주입할 수 있다. curl 스타일(`Name: Value`, 줄바꿈 구분)로 파싱된다.

### 1.3 재시도 전략 (withRetry)

`withRetry`는 `AsyncGenerator` 패턴으로 구현되어, 재시도 대기 중에도 UI에 상태 메시지를 `yield`할 수 있다.

```typescript
// src/services/api/withRetry.ts
export async function* withRetry<T>(
  getClient: () => Promise<Anthropic>,
  operation: (client: Anthropic, attempt: number, context: RetryContext) => Promise<T>,
  options: RetryOptions,
): AsyncGenerator<SystemAPIErrorMessage, T> {
  // ...
  for (let attempt = 1; attempt <= maxRetries + 1; attempt++) {
    try {
      return await operation(client, attempt, retryContext)
    } catch (error) {
      // 429/529 처리, fast mode 폴백, 인증 갱신...
      if (error instanceof APIError) {
        yield createSystemAPIErrorMessage(error, delayMs, attempt, maxRetries)
      }
      await sleep(delayMs, options.signal, { abortError })
    }
  }
}
```

**재시도 의사결정 흐름:**

```mermaid
flowchart TD
    ERR[API Error 발생] --> MOCK{Mock 에러?}
    MOCK -->|Yes| FAIL[재시도 안함]
    MOCK -->|No| FAST{Fast Mode<br/>활성?}
    FAST -->|Yes| SHORT{retry-after<br/>&lt; 20초?}
    SHORT -->|Yes| RETRY_FAST[Fast Mode 유지<br/>재시도]
    SHORT -->|No| COOLDOWN[Fast Mode<br/>쿨다운 전환]
    FAST -->|No| S529{529 에러?}
    S529 -->|Yes| FG{Foreground<br/>소스?}
    FG -->|No| DROP[즉시 포기<br/>증폭 방지]
    FG -->|Yes| COUNT{"연속 529<br/>≥ 3회?"}
    COUNT -->|Yes| FALLBACK[Fallback 모델<br/>전환]
    COUNT -->|No| RETRY[지수 백오프<br/>재시도]
    S529 -->|No| AUTH{401/403<br/>인증 에러?}
    AUTH -->|Yes| REFRESH[토큰 갱신<br/>클라이언트 재생성]
    AUTH -->|No| RETRY
```

**핵심 상수:**
- `DEFAULT_MAX_RETRIES = 10`
- `BASE_DELAY_MS = 500` (지수 백오프 기본)
- `MAX_529_RETRIES = 3` (fallback 트리거)
- `SHORT_RETRY_THRESHOLD_MS = 20_000` (fast mode 경계)
- `PERSISTENT_MAX_BACKOFF_MS = 5 * 60 * 1000` (무인 세션)

**Persistent Retry 모드:** `CLAUDE_CODE_UNATTENDED_RETRY` 환경 변수 활성 시, 429/529 에러를 무제한 재시도한다. 30초마다 heartbeat yield로 호스트의 idle 감지를 방지한다.

### 1.4 부트스트랩 API

세션 시작 시 `/api/claude_cli/bootstrap`을 호출하여 클라이언트 데이터와 추가 모델 옵션을 가져온다. 결과는 디스크에 캐시되며, 변경이 없으면 쓰기를 건너뛴다.

```typescript
// src/services/api/bootstrap.ts
export async function fetchBootstrapData(): Promise<void> {
  const response = await fetchBootstrapAPI()
  if (!response) return

  const config = getGlobalConfig()
  if (
    isEqual(config.clientDataCache, clientData) &&
    isEqual(config.additionalModelOptionsCache, additionalModelOptions)
  ) {
    return // 캐시 동일 - 쓰기 생략
  }

  saveGlobalConfig(current => ({
    ...current,
    clientDataCache: clientData,
    additionalModelOptionsCache: additionalModelOptions,
  }))
}
```

---

## 2. MCP 서비스 (mcp/)

### 2.1 아키텍처 개요

MCP(Model Context Protocol) 서비스는 **23개 파일**로 구성된 전체 MCP 클라이언트 스펙 구현이다. 6가지 트랜스포트, 5가지 연결 상태, OAuth/PKCE/XAA 인증, 세션 만료 감지 및 재연결을 지원한다.

```mermaid
graph LR
    subgraph "MCP Client Layer"
        CM[Connection Manager<br/>MCPConnectionManager.tsx]
        CLIENT[MCP Client<br/>client.ts]
        AUTH[Auth Provider<br/>auth.ts]
        CONFIG[Config Loader<br/>config.ts]
    end

    subgraph "Transport Layer"
        STDIO[StdioClientTransport]
        SSE[SSEClientTransport]
        HTTP[StreamableHTTPClientTransport]
        WS[WebSocketTransport]
        SDK_T[SdkControlClientTransport<br/>In-Process]
        PROXY[ClaudeAI Proxy]
    end

    subgraph "Protocol Layer"
        NORM[Name Normalization]
        ELICIT[Elicitation Handler]
        CHANNEL[Channel Permissions]
        XAA[XAA / Cross-App Access]
    end

    CM --> CLIENT
    CLIENT --> STDIO
    CLIENT --> SSE
    CLIENT --> HTTP
    CLIENT --> WS
    CLIENT --> SDK_T
    CLIENT --> PROXY
    CLIENT --> AUTH
    CLIENT --> NORM
    CLIENT --> ELICIT
    CONFIG --> CM
    AUTH --> XAA
    CM --> CHANNEL
```

### 2.2 트랜스포트 타입과 설정 스키마

```typescript
// src/services/mcp/types.ts
export const TransportSchema = lazySchema(() =>
  z.enum(['stdio', 'sse', 'sse-ide', 'http', 'ws', 'sdk']),
)

// stdio: 로컬 프로세스 (command + args + env)
export const McpStdioServerConfigSchema = lazySchema(() =>
  z.object({
    type: z.literal('stdio').optional(),
    command: z.string().min(1, 'Command cannot be empty'),
    args: z.array(z.string()).default([]),
    env: z.record(z.string(), z.string()).optional(),
  }),
)

// SSE: Server-Sent Events (원격)
export const McpSSEServerConfigSchema = lazySchema(() =>
  z.object({
    type: z.literal('sse'),
    url: z.string(),
    headers: z.record(z.string(), z.string()).optional(),
    headersHelper: z.string().optional(),
    oauth: McpOAuthConfigSchema().optional(),
  }),
)

// HTTP: Streamable HTTP (원격)
export const McpHTTPServerConfigSchema = lazySchema(() =>
  z.object({
    type: z.literal('http'),
    url: z.string(),
    headers: z.record(z.string(), z.string()).optional(),
    headersHelper: z.string().optional(),
    oauth: McpOAuthConfigSchema().optional(),
  }),
)

// WebSocket: 양방향 통신
export const McpWebSocketServerConfigSchema = lazySchema(() =>
  z.object({
    type: z.literal('ws'),
    url: z.string(),
    headers: z.record(z.string(), z.string()).optional(),
    headersHelper: z.string().optional(),
  }),
)

// SDK: 인프로세스 트랜스포트
export const McpSdkServerConfigSchema = lazySchema(() =>
  z.object({
    type: z.literal('sdk'),
    name: z.string(),
  }),
)

// Claude.ai 프록시
export const McpClaudeAIProxyServerConfigSchema = lazySchema(() =>
  z.object({
    type: z.literal('claudeai-proxy'),
    url: z.string(),
    id: z.string(),
  }),
)
```

### 2.3 연결 상태 머신

```mermaid
stateDiagram-v2
    [*] --> Pending : 초기 연결 시도
    Pending --> Connected : 연결 성공
    Pending --> Failed : 연결 실패
    Pending --> NeedsAuth : OAuth 필요
    Pending --> Disabled : 비활성화 설정

    Connected --> Failed : 런타임 에러
    Connected --> NeedsAuth : 401 세션 만료
    Connected --> Pending : 재연결 시도

    NeedsAuth --> Pending : 인증 완료
    NeedsAuth --> Failed : 인증 실패

    Failed --> Pending : 수동 재연결
    Disabled --> Pending : 활성화
```

```typescript
// src/services/mcp/types.ts - 연결 상태 타입
export type ConnectedMCPServer = {
  client: Client
  name: string
  type: 'connected'
  capabilities: ServerCapabilities
  serverInfo?: { name: string; version: string }
  instructions?: string
  config: ScopedMcpServerConfig
  cleanup: () => Promise<void>
}

export type FailedMCPServer = {
  name: string
  type: 'failed'
  config: ScopedMcpServerConfig
  error?: string
}

export type NeedsAuthMCPServer = {
  name: string
  type: 'needs-auth'
  config: ScopedMcpServerConfig
}

export type PendingMCPServer = {
  name: string
  type: 'pending'
  config: ScopedMcpServerConfig
  reconnectAttempt?: number
  maxReconnectAttempts?: number
}

export type DisabledMCPServer = {
  name: string
  type: 'disabled'
  config: ScopedMcpServerConfig
}

export type MCPServerConnection =
  | ConnectedMCPServer
  | FailedMCPServer
  | NeedsAuthMCPServer
  | PendingMCPServer
  | DisabledMCPServer
```

### 2.4 세션 만료 감지

HTTP 404 + JSON-RPC 코드 `-32001`의 조합으로 세션 만료를 감지한다. 일반적인 404(잘못된 URL 등)와 구분하기 위해 두 신호를 모두 확인한다.

```typescript
// src/services/mcp/client.ts
export function isMcpSessionExpiredError(error: Error): boolean {
  const httpStatus =
    'code' in error ? (error as Error & { code?: number }).code : undefined
  if (httpStatus !== 404) {
    return false
  }
  return (
    error.message.includes('"code":-32001') ||
    error.message.includes('"code": -32001')
  )
}
```

### 2.5 도구명 정규화

API 패턴 `^[a-zA-Z0-9_-]{1,64}$`에 맞지 않는 문자를 밑줄로 대체한다. claude.ai 서버의 경우 연속 밑줄과 선행/후행 밑줄도 추가 정리하여 `__` 구분자와의 충돌을 방지한다.

```typescript
// src/services/mcp/normalization.ts
const CLAUDEAI_SERVER_PREFIX = 'claude.ai '

export function normalizeNameForMCP(name: string): string {
  let normalized = name.replace(/[^a-zA-Z0-9_-]/g, '_')
  if (name.startsWith(CLAUDEAI_SERVER_PREFIX)) {
    normalized = normalized.replace(/_+/g, '_').replace(/^_|_$/g, '')
  }
  return normalized
}
```

### 2.6 OAuth 및 XAA (Cross-App Access)

MCP 서버의 OAuth 인증은 PKCE와 브라우저 기반 콜백 방식을 사용한다. XAA는 브라우저 없이 토큰을 획득하는 엔터프라이즈 인증 방식이다.

```typescript
// src/services/mcp/xaa.ts - Cross-App Access 체인
// 1. RFC 8693 Token Exchange (IdP): id_token -> ID-JAG
// 2. RFC 7523 JWT Bearer Grant (AS): ID-JAG -> access_token

const TOKEN_EXCHANGE_GRANT = 'urn:ietf:params:oauth:grant-type:token-exchange'
const JWT_BEARER_GRANT = 'urn:ietf:params:oauth:grant-type:jwt-bearer'
const ID_JAG_TOKEN_TYPE = 'urn:ietf:params:oauth:token-type:id-jag'
const ID_TOKEN_TYPE = 'urn:ietf:params:oauth:token-type:id_token'
```

**XAA 인증 흐름:**

```mermaid
sequenceDiagram
    participant CC as Claude Code
    participant IdP as Identity Provider
    participant AS as Authorization Server
    participant MCP as MCP Server

    CC->>IdP: 1. ID Token 요청 (OIDC)
    IdP-->>CC: id_token
    CC->>AS: 2. Token Exchange (RFC 8693)<br/>id_token -> ID-JAG
    AS-->>CC: ID-JAG (identity assertion)
    CC->>AS: 3. JWT Bearer Grant (RFC 7523)<br/>ID-JAG -> access_token
    AS-->>CC: access_token
    CC->>MCP: 4. API 요청 (Bearer access_token)
    MCP-->>CC: 응답
```

**설정 스키마:**
```typescript
// OAuth 설정
const McpOAuthConfigSchema = lazySchema(() =>
  z.object({
    clientId: z.string().optional(),
    callbackPort: z.number().int().positive().optional(),
    authServerMetadataUrl: z.string().url()
      .startsWith('https://', {
        message: 'authServerMetadataUrl must use https://',
      }).optional(),
    xaa: McpXaaConfigSchema().optional(), // boolean flag
  }),
)
```

### 2.7 설정 스코프

MCP 서버 설정은 7가지 스코프에서 로드되어 병합된다:

```typescript
export const ConfigScopeSchema = lazySchema(() =>
  z.enum([
    'local',       // .claude/settings.local.json
    'user',        // ~/.claude/settings.json
    'project',     // .claude/settings.json
    'dynamic',     // 런타임 동적 설정
    'enterprise',  // 엔터프라이즈 관리 설정
    'claudeai',    // Claude.ai 프록시
    'managed',     // 원격 관리 설정
  ]),
)
```

---

## 3. LSP 서비스 (lsp/)

### 3.1 아키텍처

LSP(Language Server Protocol) 서비스는 플러그인을 통해 설정된 언어 서버를 관리한다. 파일 확장자 기반 라우팅, lazy 시작, 파일 동기화, 진단 집계를 수행한다.

```typescript
// src/services/lsp/LSPServerManager.ts
export type LSPServerManager = {
  initialize(): Promise<void>
  shutdown(): Promise<void>
  getServerForFile(filePath: string): LSPServerInstance | undefined
  ensureServerStarted(filePath: string): Promise<LSPServerInstance | undefined>
  sendRequest<T>(filePath: string, method: string, params: unknown): Promise<T | undefined>
  getAllServers(): Map<string, LSPServerInstance>
  // 파일 동기화 인터페이스
  openFile(filePath: string, content: string): Promise<void>
  changeFile(filePath: string, content: string): Promise<void>
  saveFile(filePath: string): Promise<void>
  closeFile(filePath: string): Promise<void>
  isFileOpen(filePath: string): boolean
}
```

### 3.2 확장자 기반 라우팅과 Lazy 시작

서버 매니저는 초기화 시 `extensionToLanguage` 맵을 구축하지만, 실제 LSP 프로세스는 해당 확장자 파일에 처음 접근할 때 시작된다.

```typescript
// src/services/lsp/LSPServerManager.ts
export function createLSPServerManager(): LSPServerManager {
  const servers: Map<string, LSPServerInstance> = new Map()
  const extensionMap: Map<string, string[]> = new Map()
  const openedFiles: Map<string, string> = new Map()

  async function initialize(): Promise<void> {
    const result = await getAllLspServers()
    const serverConfigs = result.servers

    for (const [serverName, config] of Object.entries(serverConfigs)) {
      // 확장자 -> 서버 매핑 구축
      const fileExtensions = Object.keys(config.extensionToLanguage)
      for (const ext of fileExtensions) {
        const normalized = ext.toLowerCase()
        if (!extensionMap.has(normalized)) {
          extensionMap.set(normalized, [])
        }
        extensionMap.get(normalized)!.push(serverName)
      }

      const instance = createLSPServerInstance(serverName, config)
      servers.set(serverName, instance)
    }
  }

  async function ensureServerStarted(filePath: string) {
    const server = getServerForFile(filePath)
    if (!server) return undefined

    // lazy 시작: stopped 또는 error 상태일 때만 시작
    if (server.state === 'stopped' || server.state === 'error') {
      await server.start()
    }
    return server
  }
  // ...
}
```

### 3.3 LSP 클라이언트 통신

`vscode-jsonrpc`를 사용하여 stdio 기반 JSON-RPC 통신을 수행한다.

```typescript
// src/services/lsp/LSPClient.ts
export function createLSPClient(
  serverName: string,
  onCrash?: (error: Error) => void,
): LSPClient {
  let process: ChildProcess | undefined
  let connection: MessageConnection | undefined
  let capabilities: ServerCapabilities | undefined
  let isInitialized = false

  // Lazy 핸들러: 연결 전에 등록된 핸들러는 큐에 보관
  const pendingHandlers: Array<{
    method: string
    handler: (params: unknown) => void
  }> = []

  return {
    async start(command, args, options) {
      // spawn -> StreamMessageReader/Writer -> createMessageConnection
    },
    async initialize(params: InitializeParams) {
      // initialize 핸드셰이크
    },
    // ...
  }
}
```

### 3.4 진단 레지스트리

LSP 서버에서 수신한 `textDocument/publishDiagnostics` 알림을 수집하여, 다음 쿼리 시 대화에 첨부한다. LRU 캐시 기반 중복 제거, 파일당 10개/전체 30개 상한을 적용한다.

```typescript
// src/services/lsp/LSPDiagnosticRegistry.ts
const MAX_DIAGNOSTICS_PER_FILE = 10
const MAX_TOTAL_DIAGNOSTICS = 30
const MAX_DELIVERED_FILES = 500

const pendingDiagnostics = new Map<string, PendingLSPDiagnostic>()
const deliveredDiagnostics = new LRUCache<string, Set<string>>({
  max: MAX_DELIVERED_FILES,
})
```

---

## 4. 대화 압축 서비스 (compact/)

### 4.1 압축 아키텍처

대화 압축은 컨텍스트 윈도우 한계에 도달하면 이전 메시지를 요약하여 대체하는 메커니즘이다. **Forked Agent 패턴**을 사용하여 부모 대화의 프롬프트 캐시를 재활용한다.

```mermaid
flowchart TD
    START[자동/수동 압축 트리거] --> PRE_HOOK[PreCompact 훅 실행]
    PRE_HOOK --> STRIP_IMG[이미지/문서 블록 제거]
    STRIP_IMG --> STRIP_ATT[재주입될 첨부 제거]
    STRIP_ATT --> FORK[Forked Agent 생성<br/>부모 캐시 공유]
    FORK --> STREAM[요약 스트리밍]
    STREAM --> PTL{prompt_too_long?}
    PTL -->|Yes| TRUNCATE[Head 그룹 제거<br/>최대 3회 재시도]
    TRUNCATE --> STREAM
    PTL -->|No| BOUNDARY[Compact Boundary 마커 생성]
    BOUNDARY --> RESTORE[파일 상태 복원<br/>최대 5파일, 50K 토큰]
    RESTORE --> POST_HOOK[PostCompact 훅 실행]
    POST_HOOK --> CLEANUP[캐시/상태 정리]
    CLEANUP --> DONE[압축 완료]
```

### 4.2 자동 압축 트리거

```typescript
// src/services/compact/autoCompact.ts
export const AUTOCOMPACT_BUFFER_TOKENS = 13_000
export const WARNING_THRESHOLD_BUFFER_TOKENS = 20_000
export const MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3

export function getEffectiveContextWindowSize(model: string): number {
  const reservedTokensForSummary = Math.min(
    getMaxOutputTokensForModel(model),
    MAX_OUTPUT_TOKENS_FOR_SUMMARY, // 20,000
  )
  let contextWindow = getContextWindowForModel(model, getSdkBetas())
  return contextWindow - reservedTokensForSummary
}

export function getAutoCompactThreshold(model: string): number {
  return getEffectiveContextWindowSize(model) - AUTOCOMPACT_BUFFER_TOKENS
}
```

**안전장치:** 연속 자동 압축 실패가 3회(`MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES`)에 도달하면 회로 차단기가 작동하여 더 이상 재시도하지 않는다. BQ 분석에 따르면 1,279개 세션에서 50회 이상 연속 실패가 발생하여, 하루 약 25만 건의 API 호출이 낭비되고 있었다.

### 4.3 압축 핵심 로직

```typescript
// src/services/compact/compact.ts
export const POST_COMPACT_MAX_FILES_TO_RESTORE = 5
export const POST_COMPACT_TOKEN_BUDGET = 50_000
export const POST_COMPACT_MAX_TOKENS_PER_FILE = 5_000
export const POST_COMPACT_MAX_TOKENS_PER_SKILL = 5_000
export const POST_COMPACT_SKILLS_TOKEN_BUDGET = 25_000

export async function compactConversation(
  messages: Message[],
  context: ToolUseContext,
  cacheSafeParams: CacheSafeParams,
  suppressFollowUpQuestions: boolean,
  customInstructions?: string,
  isAutoCompact: boolean = false,
  recompactionInfo?: RecompactionInfo,
): Promise<CompactionResult> {
  // 1. PreCompact 훅 실행
  const hookResult = await executePreCompactHooks(...)

  // 2. Forked Agent로 요약 생성 (프롬프트 캐시 공유 = true by default)
  const promptCacheSharingEnabled = getFeatureValue_CACHED_MAY_BE_STALE(
    'tengu_compact_cache_prefix', true)

  // 3. PTL(Prompt Too Long) 재시도 루프
  let ptlAttempts = 0
  for (;;) {
    summaryResponse = await streamCompactSummary({...})
    summary = getAssistantMessageText(summaryResponse)
    if (!summary?.startsWith(PROMPT_TOO_LONG_ERROR_MESSAGE)) break

    ptlAttempts++
    const truncated = ptlAttempts <= MAX_PTL_RETRIES
      ? truncateHeadForPTLRetry(messagesToSummarize, summaryResponse)
      : null
    if (!truncated) throw new Error(ERROR_MESSAGE_PROMPT_TOO_LONG)
    messagesToSummarize = truncated
  }

  // 4. 결과 조립
  return {
    boundaryMarker,
    summaryMessages,
    attachments,
    hookResults,
    messagesToKeep,
    preCompactTokenCount,
    postCompactTokenCount,
  }
}
```

### 4.4 이미지 제거

압축 전 사용자 메시지에서 이미지/문서 블록을 텍스트 마커로 대체한다. 이미지는 요약에 불필요하며, 압축 API 호출 자체가 prompt-too-long에 도달하는 원인이 된다.

```typescript
// src/services/compact/compact.ts
export function stripImagesFromMessages(messages: Message[]): Message[] {
  return messages.map(message => {
    if (message.type !== 'user') return message
    // image -> [image], document -> [document] 으로 대체
    // tool_result 내부의 이미지/문서도 처리
  })
}
```

### 4.5 PTL 점진적 절삭 (Progressive Truncation)

압축 요청 자체가 prompt-too-long에 도달하면, 가장 오래된 API 라운드 그룹부터 제거하고 최대 3회 재시도한다.

```typescript
// src/services/compact/compact.ts
const MAX_PTL_RETRIES = 3

export function truncateHeadForPTLRetry(
  messages: Message[],
  ptlResponse: AssistantMessage,
): Message[] | null {
  const groups = groupMessagesByApiRound(input)
  if (groups.length < 2) return null

  const tokenGap = getPromptTooLongTokenGap(ptlResponse)
  let dropCount: number
  if (tokenGap !== undefined) {
    // 토큰 갭만큼 그룹 제거
    let acc = 0
    dropCount = 0
    for (const g of groups) {
      acc += roughTokenCountEstimationForMessages(g)
      dropCount++
      if (acc >= tokenGap) break
    }
  } else {
    // 갭 알 수 없으면 20% 제거
    dropCount = Math.max(1, Math.floor(groups.length * 0.2))
  }

  dropCount = Math.min(dropCount, groups.length - 1) // 최소 1그룹 보존
  const sliced = groups.slice(dropCount).flat()

  // assistant-first 시퀀스 방지 (API 제약: 첫 메시지는 user여야 함)
  if (sliced[0]?.type === 'assistant') {
    return [
      createUserMessage({ content: PTL_RETRY_MARKER, isMeta: true }),
      ...sliced,
    ]
  }
  return sliced
}
```

### 4.6 시간 기반 마이크로압축

서버 프롬프트 캐시의 TTL(1시간)이 만료되었을 가능성이 높으면, API 호출 전에 오래된 tool_result를 제거하여 전송량을 줄인다.

```typescript
// src/services/compact/timeBasedMCConfig.ts
export type TimeBasedMCConfig = {
  enabled: boolean
  gapThresholdMinutes: number  // 60 = 서버 캐시 TTL 만료 보장
  keepRecent: number           // 최근 5개 tool_result 보존
}

const TIME_BASED_MC_CONFIG_DEFAULTS: TimeBasedMCConfig = {
  enabled: false,
  gapThresholdMinutes: 60,
  keepRecent: 5,
}
```

### 4.7 압축 후 정리 (PostCompactCleanup)

압축 후 무효화된 캐시와 추적 상태를 정리한다. 서브에이전트의 압축이 메인 스레드의 모듈 수준 상태를 오염시키지 않도록, `querySource` 기반으로 정리 범위를 제한한다.

```typescript
// src/services/compact/postCompactCleanup.ts
export function runPostCompactCleanup(querySource?: QuerySource): void {
  const isMainThreadCompact =
    querySource === undefined ||
    querySource.startsWith('repl_main_thread') ||
    querySource === 'sdk'

  resetMicrocompactState()
  if (isMainThreadCompact) {
    resetContextCollapse()     // 서브에이전트에서는 건드리지 않음
    getUserContext.cache.clear?.()
    resetGetMemoryFilesCache('compact')
  }
  clearSystemPromptSections()
  clearClassifierApprovals()
  clearSpeculativeChecks()
  clearBetaTracingState()
  clearSessionMessagesCache()
}
```

---

## 5. 토큰 추정 서비스

### 5.1 추정 전략 계층

토큰 수 추정은 정확도와 비용의 균형에 따라 3단계 전략을 사용한다.

```mermaid
flowchart LR
    A[API 기반<br/>countTokens] -->|실패| B[Haiku 폴백<br/>실제 요청] -->|실패| C[러프 추정<br/>bytes/token]
```

**1단계 - API 기반 (`countTokensWithAPI`):**
```typescript
// src/services/tokenEstimation.ts
export async function countMessagesTokensWithAPI(
  messages: Anthropic.Beta.Messages.BetaMessageParam[],
  tools: Anthropic.Beta.Messages.BetaToolUnion[],
): Promise<number | null> {
  const model = getMainLoopModel()
  const betas = getModelBetas(model)
  const containsThinking = hasThinkingBlocks(messages)

  if (getAPIProvider() === 'bedrock') {
    return countTokensWithBedrock({ model, messages, tools, betas, containsThinking })
  }

  const anthropic = await getAnthropicClient({ maxRetries: 1, model, source: 'count_tokens' })
  const response = await anthropic.beta.messages.countTokens({
    model: normalizeModelStringForAPI(model),
    messages,
    tools,
    ...(containsThinking && {
      thinking: { type: 'enabled', budget_tokens: 1024 },
    }),
  })
  return response.input_tokens
}
```

**2단계 - Haiku 폴백 (`countTokensViaHaikuFallback`):**
```typescript
// 실제 API 요청(max_tokens: 1)으로 usage.input_tokens를 얻음
// Vertex global 또는 Bedrock+thinking: Sonnet 사용
// 그 외: Haiku 사용 (비용 절감)
const model =
  isVertexGlobalEndpoint || isBedrockWithThinking || isVertexWithThinking
    ? getDefaultSonnetModel()
    : getSmallFastModel()
```

**3단계 - 러프 추정 (`roughTokenCountEstimation`):**
```typescript
export function roughTokenCountEstimation(
  content: string,
  bytesPerToken: number = 4,
): number {
  return Math.round(content.length / bytesPerToken)
}

// JSON 파일은 단일 문자 토큰({, }, :, ,, ")이 많아 비율이 다름
export function bytesPerTokenForFileType(fileExtension: string): number {
  switch (fileExtension) {
    case 'json': case 'jsonl': case 'jsonc':
      return 2
    default:
      return 4
  }
}
```

### 5.2 Bedrock 토큰 카운팅

Bedrock SDK에는 `countTokens` 메서드가 없으므로, AWS `CountTokensCommand`를 직접 사용한다. SDK는 동적 임포트로 지연 로드된다(~279KB).

```typescript
// src/services/tokenEstimation.ts
async function countTokensWithBedrock({ model, messages, tools, betas, containsThinking }) {
  const client = await createBedrockRuntimeClient()
  const modelId = isFoundationModel(model)
    ? model
    : await getInferenceProfileBackingModel(model)

  const { CountTokensCommand } = await import('@aws-sdk/client-bedrock-runtime')
  const response = await client.send(new CountTokensCommand({
    modelId,
    input: {
      invokeModel: {
        body: new TextEncoder().encode(jsonStringify(requestBody)),
      },
    },
  }))
  return response.inputTokens ?? null
}
```

---

## 6. 피처 플래그 서비스 (analytics/growthbook.ts)

### 6.1 GrowthBook 통합

원격 평가(remote eval) 기반 피처 플래그 시스템으로, 오프라인 디스크 캐시와 실험 노출 추적을 지원한다.

```typescript
// src/services/analytics/growthbook.ts
export type GrowthBookUserAttributes = {
  id: string
  sessionId: string
  deviceID: string
  platform: 'win32' | 'darwin' | 'linux'
  apiBaseUrlHost?: string
  organizationUUID?: string
  accountUUID?: string
  userType?: string
  subscriptionType?: string
  rateLimitTier?: string
  firstTokenTime?: number
  email?: string
  appVersion?: string
  github?: GitHubActionsMetadata
}
```

### 6.2 환경 변수 오버라이드 (ant 전용)

```typescript
// CLAUDE_INTERNAL_FC_OVERRIDES='{"my_feature": true, "my_config": {"key": "val"}}'
function getEnvOverrides(): Record<string, unknown> | null {
  if (!envOverridesParsed) {
    envOverridesParsed = true
    if (process.env.USER_TYPE === 'ant') {
      const raw = process.env.CLAUDE_INTERNAL_FC_OVERRIDES
      if (raw) {
        envOverrides = JSON.parse(raw) as Record<string, unknown>
      }
    }
  }
  return envOverrides
}
```

### 6.3 Refresh 리스너와 Catch-up Fire

GrowthBook 값이 갱신되면 등록된 리스너에 통지한다. 리스너 등록 시점에 이미 초기화가 완료되었다면, 다음 마이크로태스크에서 한 번 "catch-up" 실행한다. 이는 GB 네트워크 응답이 REPL mount보다 빨리 도착하는 레이스 조건을 처리한다.

```typescript
// src/services/analytics/growthbook.ts
export function onGrowthBookRefresh(
  listener: GrowthBookRefreshListener,
): () => void {
  let subscribed = true
  const unsubscribe = refreshed.subscribe(() => callSafe(listener))
  if (remoteEvalFeatureValues.size > 0) {
    queueMicrotask(() => {
      if (subscribed && remoteEvalFeatureValues.size > 0) {
        callSafe(listener)  // catch-up fire
      }
    })
  }
  return () => {
    subscribed = false
    unsubscribe()
  }
}
```

### 6.4 실험 노출 로깅

피처 접근 시 실험 데이터를 기록하고, 중복 노출은 `loggedExposures` Set으로 방지한다. 초기화 전에 접근된 피처는 `pendingExposures`에 보관하여 초기화 완료 후 일괄 로깅한다.

```typescript
// 핵심 상태
const experimentDataByFeature = new Map<string, StoredExperimentData>()
const remoteEvalFeatureValues = new Map<string, unknown>()
const pendingExposures = new Set<string>()
const loggedExposures = new Set<string>()
```

---

## 7. 분석 서비스 (analytics/)

### 7.1 이벤트 큐와 Lazy Sink

분석 모듈은 **import cycle을 방지하기 위해 의존성이 없는** 진입점으로 설계되었다. 이벤트는 큐에 쌓이다가 앱 초기화 시 `attachAnalyticsSink()`로 싱크가 연결되면 배출된다.

```typescript
// src/services/analytics/index.ts
type QueuedEvent = {
  eventName: string
  metadata: LogEventMetadata
  async: boolean
}

export type AnalyticsSink = {
  logEvent: (eventName: string, metadata: LogEventMetadata) => void
  logEventAsync: (eventName: string, metadata: LogEventMetadata) => Promise<void>
}

// 싱크 연결 전 이벤트는 큐에 보관
```

### 7.2 PII 태그 메타데이터와 프로토 필드 분리

민감한 데이터는 `_PROTO_*` 접두사 키로 전송되어, 1P exporter만 접근 가능한 PII 태그 컬럼에 저장된다. `stripProtoFields`가 Datadog 등 일반 접근 스토리지로의 유출을 방지한다.

```typescript
// src/services/analytics/index.ts
export type AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS = never
export type AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED = never

export function stripProtoFields<V>(
  metadata: Record<string, V>,
): Record<string, V> {
  let result: Record<string, V> | undefined
  for (const key in metadata) {
    if (key.startsWith('_PROTO_')) {
      if (result === undefined) {
        result = { ...metadata }
      }
      delete result[key]
    }
  }
  return result ?? metadata
}
```

---

## 8. OAuth 서비스 (oauth/)

### 8.1 인증 흐름

OAuth 서비스는 PKCE 기반 인증 코드 교환, 토큰 갱신, 프로필 조회를 담당한다.

```typescript
// src/services/oauth/client.ts
export function buildAuthUrl({
  codeChallenge,
  state,
  port,
  isManual,
  loginWithClaudeAi,
  inferenceOnly,
  orgUUID,
  loginHint,
  loginMethod,
}: {...}): string {
  const authUrlBase = loginWithClaudeAi
    ? getOauthConfig().CLAUDE_AI_AUTHORIZE_URL
    : getOauthConfig().CONSOLE_AUTHORIZE_URL

  const authUrl = new URL(authUrlBase)
  authUrl.searchParams.append('code', 'true')
  authUrl.searchParams.append('client_id', getOauthConfig().CLIENT_ID)
  authUrl.searchParams.append('response_type', 'code')
  authUrl.searchParams.append('redirect_uri',
    isManual
      ? getOauthConfig().MANUAL_REDIRECT_URL
      : `http://localhost:${port}/callback`)
  // ...
}
```

### 8.2 Claude.ai vs Console 인증

`CLAUDE_AI_INFERENCE_SCOPE` 스코프의 존재 여부로 Claude.ai 인증과 Console 인증을 구분한다:

```typescript
export function shouldUseClaudeAIAuth(scopes: string[] | undefined): boolean {
  return Boolean(scopes?.includes(CLAUDE_AI_INFERENCE_SCOPE))
}
```

---

## 9. 메모리 추출 서비스 (extractMemories/)

### 9.1 설계

메모리 추출은 각 쿼리 루프 종료 시(모델이 tool call 없이 최종 응답을 생성할 때) **Forked Agent 패턴**으로 백그라운드에서 실행된다. 부모 대화의 프롬프트 캐시를 공유하므로 추가 비용이 최소화된다.

```typescript
// src/services/extractMemories/extractMemories.ts
/**
 * Uses the forked agent pattern (runForkedAgent) - a perfect fork
 * of the main conversation that shares the parent's prompt cache.
 */
```

### 9.2 도구 권한 모델

Forked Agent에게 부여되는 도구 권한은 엄격하게 제한된다:

| 도구 | 권한 | 제한 |
|------|------|------|
| Read, Grep, Glob | 무제한 허용 | - |
| Bash | 읽기 전용 명령만 | - |
| Write, Edit | 허용 | auto-memory 디렉토리만 |
| REPL | 허용 | 내부적으로 primitive 도구에 동일 권한 적용 |
| 그 외 | 거부 | - |

```typescript
// src/services/extractMemories/extractMemories.ts
export function createAutoMemCanUseTool(memoryDir: string): CanUseToolFn {
  return async (tool: Tool, input: Record<string, unknown>) => {
    // REPL 허용 - REPL VM이 내부적으로 이 canUseTool을 재호출
    // Read/Grep/Glob: 무제한
    // Bash: 읽기 전용 명령만
    // Write/Edit: memoryDir 경로만
  }
}
```

### 9.3 메인 에이전트와의 상호 배제

메인 에이전트가 이미 메모리 파일을 직접 작성했다면(auto-memory 경로에 Write/Edit 도구 사용), Forked Agent 추출은 중복이므로 건너뛴다:

```typescript
function hasMemoryWritesSince(
  messages: Message[],
  sinceUuid: string | undefined,
): boolean {
  // assistant 메시지에서 Write/Edit tool_use 블록 검사
  // 대상 파일이 isAutoMemPath()이면 true 반환
}
```

### 9.4 Auto-only vs Combined 모드

- **Auto-only:** 개인 자동 메모리 디렉토리(`~/.claude/projects/<path>/memory/`)만 대상
- **Combined:** 개인 메모리 + 팀 메모리 디렉토리 모두 대상 (TEAMMEM 피처 플래그)

---

## 10. 정책 제한 및 원격 설정

### 10.1 정책 제한 서비스 (policyLimits/)

조직 수준 정책을 API에서 가져와 CLI 기능을 제한한다. **Fail-open** 전략을 따른다.

```typescript
// src/services/policyLimits/index.ts
const CACHE_FILENAME = 'policy-limits.json'
const FETCH_TIMEOUT_MS = 10000
const DEFAULT_MAX_RETRIES = 5
const POLLING_INTERVAL_MS = 60 * 60 * 1000 // 1시간

// 세션 캐시 + 파일 캐시 + 백그라운드 폴링
let sessionCache: PolicyLimitsResponse['restrictions'] | null = null
```

**적격성:**
- Console 사용자 (API key): 전체 적격
- OAuth 사용자 (Claude.ai): Team 및 Enterprise/C4E 구독자만 적격
- API 실패 시 제한 없이 계속 (fail-open)

### 10.2 원격 관리 설정 (remoteManagedSettings/)

엔터프라이즈 고객의 원격 관리 설정을 가져온다. 체크섬 기반 검증으로 네트워크 트래픽을 최소화하고, 보안 게이트 검사를 수행한다.

```typescript
// src/services/remoteManagedSettings/index.ts
const SETTINGS_TIMEOUT_MS = 10000
const DEFAULT_MAX_RETRIES = 5
const POLLING_INTERVAL_MS = 60 * 60 * 1000

// 보안 게이트: 새 설정이 기존 설정보다 더 제한적인지 검증
import { checkManagedSettingsSecurity, handleSecurityCheckResult } from './securityCheck.jsx'
```

**공통 패턴 (두 서비스 모두):**
1. ETag/체크섬 기반 캐싱
2. 파일 캐시 (JSON)
3. 백그라운드 폴링 (1시간)
4. 재시도 (지수 백오프, 최대 5회)
5. Fail-open (essential-traffic 예외)
6. 세션 레벨 인메모리 캐시

---

## 11. 플러그인 시스템 (plugins/)

### 11.1 설치/제거/활성화

플러그인 조작은 순수 라이브러리 함수로 제공되어 CLI 명령어와 UI 모두에서 사용된다.

```typescript
// src/services/plugins/pluginOperations.ts
export const VALID_INSTALLABLE_SCOPES = ['user', 'project', 'local'] as const
export type InstallableScope = (typeof VALID_INSTALLABLE_SCOPES)[number]

// 설치 가능 스코프 (managed 제외)
export function assertInstallableScope(scope: string): asserts scope is InstallableScope {
  if (!VALID_INSTALLABLE_SCOPES.includes(scope as InstallableScope)) {
    throw new Error(`Invalid scope "${scope}". Must be one of: ${VALID_INSTALLABLE_SCOPES.join(', ')}`)
  }
}
```

### 11.2 역방향 의존성 경고

플러그인 제거/비활성화 시 해당 플러그인에 의존하는 다른 플러그인을 감지하여 경고한다:

```typescript
import {
  findReverseDependents,
  formatReverseDependentsSuffix,
} from '../../utils/plugins/dependencyResolver.js'

export type PluginOperationResult = {
  success: boolean
  message: string
  pluginId?: string
  pluginName?: string
  scope?: PluginScope
  reverseDependents?: string[]  // 역방향 의존 플러그인 목록
}
```

### 11.3 스코프 우선순위

플러그인 검색 시 가장 구체적인 스코프가 우선한다: `local > project > user`

```typescript
function findPluginInSettings(plugin: string): {
  pluginId: string
  scope: InstallableScope
} | null {
  const searchOrder: InstallableScope[] = ['local', 'project', 'user']
  for (const scope of searchOrder) {
    const enabledPlugins = getSettingsForSource(
      scopeToSettingSource(scope))?.enabledPlugins
    // ... 검색 ...
  }
}
```

---

## 서비스 간 상호작용 패턴

### Forked Agent 패턴

압축(compact)과 메모리 추출(extractMemories) 모두 동일한 Forked Agent 패턴을 사용한다:

```mermaid
sequenceDiagram
    participant Main as 메인 대화
    participant Fork as Forked Agent
    participant API as Anthropic API
    participant Cache as Prompt Cache

    Main->>Fork: runForkedAgent(cacheSafeParams)
    Note over Fork: 부모의 메시지 + 도구를<br/>그대로 사용 (캐시 키 보존)
    Fork->>API: messages.create (스트리밍)
    API->>Cache: 캐시 히트 (prefix 일치)
    Cache-->>API: 캐시된 prefix
    API-->>Fork: 스트리밍 응답
    Fork-->>Main: 결과 반환
```

**캐시 공유의 핵심:** 도구 목록은 캐시 키의 일부이므로, Forked Agent가 부모와 다른 도구를 사용하면 캐시 미스가 발생한다. 이 때문에 메모리 추출의 `canUseTool`은 도구를 목록에서 제거하는 대신, 실행 시점에 거부하는 전략을 사용한다.

### Fail-open 패턴

보조 서비스(정책 제한, 원격 설정, 부트스트랩, 분석)는 모두 fail-open 전략을 따른다:

```
가져오기 시도 -> 성공: 데이터 적용
                -> 실패: 기존 캐시 사용 또는 제한 없이 진행
                -> 타임아웃: essential-traffic 여부 확인 후 결정
```

---

## 환경 변수 참조

| 변수 | 서비스 | 용도 |
|------|--------|------|
| `ANTHROPIC_API_KEY` | API | 1P 인증 |
| `CLAUDE_CODE_USE_BEDROCK` | API | Bedrock 프로바이더 활성화 |
| `CLAUDE_CODE_USE_VERTEX` | API | Vertex 프로바이더 활성화 |
| `CLAUDE_CODE_USE_FOUNDRY` | API | Foundry 프로바이더 활성화 |
| `ANTHROPIC_CUSTOM_HEADERS` | API | 커스텀 헤더 주입 |
| `API_TIMEOUT_MS` | API | 요청 타임아웃 (기본 600초) |
| `CLAUDE_CODE_MAX_RETRIES` | API | 최대 재시도 횟수 |
| `CLAUDE_CODE_UNATTENDED_RETRY` | API | 무인 세션 무제한 재시도 |
| `CLAUDE_CODE_ADDITIONAL_PROTECTION` | API | 추가 보호 헤더 |
| `MCP_TOOL_TIMEOUT` | MCP | MCP 도구 호출 타임아웃 |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Compact | 자동 압축 윈도우 오버라이드 |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | Compact | 자동 압축 임계값 퍼센트 |
| `CLAUDE_INTERNAL_FC_OVERRIDES` | GrowthBook | 피처 플래그 오버라이드 (ant 전용) |
