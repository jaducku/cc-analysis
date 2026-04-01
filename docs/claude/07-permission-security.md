# 07. Claude Code 권한 및 보안 시스템

## 목차

1. [개요](#1-개요)
2. [권한 모드 시스템](#2-권한-모드-시스템)
3. [권한 규칙 엔진](#3-권한-규칙-엔진)
4. [4-Way 권한 승인 레이스](#4-4-way-권한-승인-레이스)
5. [OAuth 2.0 PKCE 인증](#5-oauth-20-pkce-인증)
6. [JWT 토큰 관리](#6-jwt-토큰-관리)
7. [신뢰 디바이스(Trusted Device)](#7-신뢰-디바이스trusted-device)
8. [키체인 통합 (macOS)](#8-키체인-통합-macos)
9. [조직 정책 제한(Policy Limits)](#9-조직-정책-제한policy-limits)
10. [원격 관리 설정(Remote Managed Settings)](#10-원격-관리-설정remote-managed-settings)
11. [API 키 관리](#11-api-키-관리)
12. [Bash Classifier 시스템](#12-bash-classifier-시스템)
13. [보안 설계 원칙](#13-보안-설계-원칙)

---

## 1. 개요

Claude Code의 보안 시스템은 **다층 방어(Defense in Depth)** 아키텍처를 기반으로 한다. 도구 실행 전 권한 확인, OAuth 기반 인증, 키체인 통합, 조직 정책 적용, AI 분류기를 통한 자동 승인까지 여러 계층이 협력하여 사용자의 시스템을 보호한다.

핵심 설계 철학:

- **Fail-open**: 네트워크 장애 시 기능을 차단하지 않고 계속 동작한다 (예외: `allow_product_feedback`는 fail-closed).
- **Atomic claim**: 동시에 여러 승인 경로가 경합할 때 단 하나만 승리한다.
- **최소 권한**: 기본 모드에서 모든 도구 사용에 대해 사용자 확인을 요구한다.

---

## 2. 권한 모드 시스템

### 2.1 모드 정의

Claude Code는 6개의 권한 모드를 지원한다. 이 중 5개는 외부에 공개되고, 1개(`auto`)는 내부 전용이다.

```typescript
// src/types/permissions.ts

export const EXTERNAL_PERMISSION_MODES = [
  'acceptEdits',
  'bypassPermissions',
  'default',
  'dontAsk',
  'plan',
] as const

export type ExternalPermissionMode = (typeof EXTERNAL_PERMISSION_MODES)[number]

// 내부 전용 모드 포함
export type InternalPermissionMode = ExternalPermissionMode | 'auto' | 'bubble'
export type PermissionMode = InternalPermissionMode

// 런타임 검증 셋: auto 모드는 TRANSCRIPT_CLASSIFIER 기능 플래그가 켜진 빌드에서만 포함
export const INTERNAL_PERMISSION_MODES = [
  ...EXTERNAL_PERMISSION_MODES,
  ...(feature('TRANSCRIPT_CLASSIFIER') ? (['auto'] as const) : ([] as const)),
] as const satisfies readonly PermissionMode[]
```

### 2.2 각 모드 동작

| 모드 | 설명 | 도구 실행 시 동작 |
|------|------|-----------------|
| `default` | 기본 모드 | 모든 도구 사용에 대해 사용자에게 대화형 프롬프트 표시 |
| `plan` | 계획 검토 모드 | 실행 전 일시 정지하여 사용자가 계획을 검토 |
| `auto` | AI 분류기 자동 승인 (ANT 내부 전용) | 분류기가 안전하다고 판단한 명령을 자동 승인 |
| `acceptEdits` | 편집 자동 수락 | 파일 편집 제안을 자동으로 수락 |
| `bypassPermissions` | 모든 검사 우회 (위험) | 모든 권한 검사를 건너뜀 |
| `dontAsk` | 도구 사용 자동 거부 | 모든 도구 사용 요청을 자동으로 거부 |

### 2.3 모드별 권한 판정 흐름

```mermaid
flowchart TD
    A[도구 실행 요청] --> B{bypassPermissions?}
    B -->|Yes| C[즉시 허용]
    B -->|No| D{deny 규칙 매칭?}
    D -->|Yes| E[거부]
    D -->|No| F{ask 규칙 매칭?}
    F -->|Yes| G[사용자 프롬프트]
    F -->|No| H{allow 규칙 매칭?}
    H -->|Yes| C
    H -->|No| I{모드 판정}
    I -->|default| G
    I -->|plan| G
    I -->|acceptEdits| J{파일 편집?}
    J -->|Yes, CWD 내| C
    J -->|No 또는 CWD 밖| G
    I -->|dontAsk| E
    I -->|auto| K{분류기 판정}
    K -->|안전| C
    K -->|위험| G
    K -->|불가| L{fallback 모드}
```

### 2.4 `dontAsk` 모드 변환

`dontAsk` 모드는 권한 판정의 최종 단계에서 `ask`를 `deny`로 변환한다. 이를 통해 규칙에 의한 명시적 허용은 유지하면서, 사용자 확인이 필요한 모든 도구 사용을 차단한다.

```typescript
// src/utils/permissions/permissions.ts (hasPermissionsToUseTool 함수 내부)

if (result.behavior === 'ask') {
    const appState = context.getAppState()

    if (appState.toolPermissionContext.mode === 'dontAsk') {
      return {
        behavior: 'deny',
        decisionReason: {
          type: 'mode',
          mode: 'dontAsk',
        },
        message: DONT_ASK_REJECT_MESSAGE(tool.name),
      }
    }
}
```

---

## 3. 권한 규칙 엔진

### 3.1 규칙 구조

권한 규칙은 3가지 행동(`allow`, `deny`, `ask`)과 다양한 출처(source)를 조합한다.

```typescript
// src/types/permissions.ts

export type PermissionBehavior = 'allow' | 'deny' | 'ask'

export type PermissionRuleSource =
  | 'userSettings'      // ~/.claude/settings.json
  | 'projectSettings'   // .claude/settings.json (프로젝트)
  | 'localSettings'     // .claude/settings.local.json
  | 'flagSettings'      // CLI 플래그로 전달된 설정
  | 'policySettings'    // 원격 관리 정책
  | 'cliArg'            // --permission-mode 등 CLI 인자
  | 'command'           // /permissions 명령
  | 'session'           // 세션 중 설정

export type PermissionRuleValue = {
  toolName: string       // "Bash", "mcp__server1__tool1" 등
  ruleContent?: string   // "prefix:git *", "path:/home/*" 등
}

export type PermissionRule = {
  source: PermissionRuleSource
  ruleBehavior: PermissionBehavior
  ruleValue: PermissionRuleValue
}
```

### 3.2 규칙 매칭 우선순위

규칙 평가는 다음 순서로 이루어진다:

1. **Deny 규칙** (최우선): 도구 전체 또는 특정 내용에 대한 거부
2. **Ask 규칙**: 샌드박스 내 자동 허용 가능 여부 확인 후 프롬프트
3. **Allow 규칙**: 도구 전체 또는 특정 패턴에 대한 허용
4. **모드 기반 판정**: 위 규칙에 매칭되지 않을 때 현재 모드에 따라 결정

```typescript
// src/utils/permissions/permissions.ts

async function hasPermissionsToUseToolInner(
  tool: Tool,
  input: { [key: string]: unknown },
  context: ToolUseContext,
): Promise<PermissionDecision> {
  // 1a. 도구 전체 deny 규칙
  const denyRule = getDenyRuleForTool(appState.toolPermissionContext, tool)
  if (denyRule) {
    return {
      behavior: 'deny',
      decisionReason: { type: 'rule', rule: denyRule },
      message: `Permission to use ${tool.name} has been denied.`,
    }
  }

  // 1b. 도구 전체 ask 규칙
  const askRule = getAskRuleForTool(appState.toolPermissionContext, tool)
  // ...

  // 2. 도구 전체 allow 규칙
  const allowRule = toolAlwaysAllowedRule(appState.toolPermissionContext, tool)
  // ...

  // 3. 도구별 checkPermissions 호출 (세부 규칙 확인)
  // 4. 모드 기반 기본 판정
}
```

### 3.3 MCP 도구 권한 매칭

MCP 도구는 `mcp__서버명__도구명` 형식의 정규화된 이름을 사용한다. 서버 레벨 와일드카드도 지원된다.

```typescript
// 규칙 "mcp__server1"은 해당 서버의 모든 도구에 매칭
// 규칙 "mcp__server1__*"도 동일하게 동작

function toolMatchesRule(
  tool: Pick<Tool, 'name' | 'mcpInfo'>,
  rule: PermissionRule,
): boolean {
  const ruleInfo = mcpInfoFromString(rule.ruleValue.toolName)
  const toolInfo = mcpInfoFromString(nameForRuleMatch)

  return (
    ruleInfo !== null &&
    toolInfo !== null &&
    (ruleInfo.toolName === undefined || ruleInfo.toolName === '*') &&
    ruleInfo.serverName === toolInfo.serverName
  )
}
```

### 3.4 관리형 권한 규칙 제한

엔터프라이즈 환경에서는 `allowManagedPermissionRulesOnly` 설정을 통해 관리 정책의 규칙만 적용하도록 제한할 수 있다.

```typescript
// src/utils/permissions/permissionsLoader.ts

export function shouldAllowManagedPermissionRulesOnly(): boolean {
  return (
    getSettingsForSource('policySettings')?.allowManagedPermissionRulesOnly ===
    true
  )
}

export function shouldShowAlwaysAllowOptions(): boolean {
  return !shouldAllowManagedPermissionRulesOnly()
}
```

---

## 4. 4-Way 권한 승인 레이스

도구 실행에 대한 사용자 확인이 필요할 때(`ask` 판정), 4개의 독립적인 승인 경로가 동시에 경합한다. 먼저 응답하는 쪽이 원자적(atomic) `claim()` 호출을 통해 결과를 확정한다.

### 4.1 4개 경로

```mermaid
flowchart LR
    A[권한 요청 ask] --> B[4-Way Race]
    B --> C[터미널 UI<br/>로컬 대화형 프롬프트]
    B --> D[Bridge<br/>CCR/claude.ai 웹 UI]
    B --> E[Channels<br/>Telegram/iMessage/Discord<br/>via MCP]
    B --> F[자동화<br/>Permission Hooks +<br/>Bash Classifier]
    C --> G{claim}
    D --> G
    E --> G
    F --> G
    G -->|첫 번째만| H[결과 확정]
```

### 4.2 원자적 claim 메커니즘

`createResolveOnce`를 통해 생성된 `claim()` 함수는 정확히 한 번만 성공한다. 이후 호출은 모두 `false`를 반환하여 무시된다.

```typescript
// src/hooks/toolPermission/handlers/interactiveHandler.ts

function handleInteractivePermission(
  params: InteractivePermissionParams,
  resolve: (decision: PermissionDecision) => void,
): void {
  const { resolve: resolveOnce, isResolved, claim } = createResolveOnce(resolve)
  let userInteracted = false

  // 확인 큐에 항목 추가 (터미널 UI 경로)
  ctx.pushToQueue({
    // ...
    onAbort() {
      if (!claim()) return  // 다른 경로가 이미 승리
      // ...abort 처리
    },
    async onAllow(updatedInput, permissionUpdates, feedback?, contentBlocks?) {
      if (!claim()) return  // 원자적 확인 후 await
      // ...허용 처리
    },
    onReject(feedback?, contentBlocks?) {
      if (!claim()) return
      // ...거부 처리
    },
    async recheckPermission() {
      if (isResolved()) return
      const freshResult = await hasPermissionsToUseTool(/*...*/)
      if (freshResult.behavior === 'allow') {
        if (!claim()) return  // 비동기 사이 다른 경로 승리 가능
        // ...규칙 변경에 의한 허용
      }
    },
  })
```

### 4.3 Bridge 경로 (CCR/Web UI)

Bridge가 연결되어 있으면 권한 요청을 CCR(claude.ai)로 전송하고 응답을 구독한다.

```typescript
  // Race 4: Bridge permission response from CCR (claude.ai)
  if (bridgeCallbacks && bridgeRequestId) {
    bridgeCallbacks.sendRequest(
      bridgeRequestId,
      ctx.tool.name,
      displayInput,
      ctx.toolUseID,
      description,
      result.suggestions,
      result.blockedPath,
    )

    const unsubscribe = bridgeCallbacks.onResponse(
      bridgeRequestId,
      response => {
        if (!claim()) return // 로컬/훅/분류기가 이미 응답
        // ...Bridge 응답 처리
        if (response.behavior === 'allow') {
          resolveOnce(ctx.buildAllow(response.updatedInput ?? displayInput))
        } else {
          resolveOnce(ctx.cancelAndAbort(response.message))
        }
      },
    )
  }
```

### 4.4 Channel 경로 (Telegram/iMessage/Discord)

MCP 프로토콜을 통해 연결된 채널 클라이언트로 권한 요청을 전파한다.

```typescript
  // Channel 권한 릴레이 - Bridge와 병렬로 레이싱
  if ((feature('KAIROS') || feature('KAIROS_CHANNELS')) && channelCallbacks) {
    const channelRequestId = shortRequestId(ctx.toolUseID)
    const channelClients = filterPermissionRelayClients(
      ctx.toolUseContext.getAppState().mcp.clients,
      name => findChannelEntry(name, allowedChannels) !== undefined,
    )

    // 구조화된 요청 전송 - 서버가 플랫폼별 포맷팅 담당
    const params: ChannelPermissionRequestParams = {
      request_id: channelRequestId,
      tool_name: ctx.tool.name,
      description,
      input_preview: truncateForPreview(displayInput),
    }

    for (const client of channelClients) {
      if (client.type !== 'connected') continue
      void client.client.notification({
        method: CHANNEL_PERMISSION_REQUEST_METHOD,
        params,
      }).catch(e => {
        logForDebugging(
          `Channel permission_request failed for ${client.name}: ${errorMessage(e)}`,
          { level: 'error' },
        )
      })
    }
  }
```

### 4.5 Permission Hooks 경로

비동기적으로 `PermissionRequest` 훅을 실행하여 프로그래밍 방식의 승인/거부를 수행한다.

```typescript
  // 자동화 검사가 대화 전에 완료되지 않은 경우에만 실행
  if (!awaitAutomatedChecksBeforeDialog) {
    void (async () => {
      if (isResolved()) return
      const hookDecision = await ctx.runHooks(
        currentAppState.toolPermissionContext.mode,
        result.suggestions,
        result.updatedInput,
        permissionPromptStartTimeMs,
      )
      if (!hookDecision || !claim()) return
      if (bridgeCallbacks && bridgeRequestId) {
        bridgeCallbacks.cancelRequest(bridgeRequestId)
      }
      channelUnsubscribe?.()
      ctx.removeFromQueue()
      resolveOnce(hookDecision)
    })()
  }
```

### 4.6 Bash Classifier 경로

Bash 명령에 대한 AI 분류기가 비동기적으로 안전성을 판별한다.

```typescript
  // Bash classifier 비동기 실행
  if (feature('BASH_CLASSIFIER') && result.pendingClassifierCheck
      && ctx.tool.name === BASH_TOOL_NAME) {
    setClassifierChecking(ctx.toolUseID)
    void executeAsyncClassifierCheck(
      result.pendingClassifierCheck,
      ctx.toolUseContext.abortController.signal,
      ctx.toolUseContext.options.isNonInteractiveSession,
      {
        shouldContinue: () => !isResolved() && !userInteracted,
        onComplete: () => {
          clearClassifierChecking(ctx.toolUseID)
          clearClassifierIndicator()
        },
        onAllow: decisionReason => {
          if (!claim()) return  // 다른 경로 이미 승리
          // ...분류기 승인 체크마크 표시
          resolveOnce(ctx.buildAllow(ctx.input, { decisionReason }))
          // 체크마크를 3초(포커스)~1초(비포커스) 유지 후 제거
        },
      },
    )
  }
```

### 4.7 사용자 상호작용 그레이스 기간

사용자가 권한 대화에서 키 입력을 시작하면 분류기의 자동 승인이 비활성화된다. 단, 처음 200ms 동안의 우발적 키 입력은 무시한다.

```typescript
    onUserInteraction() {
      const GRACE_PERIOD_MS = 200
      if (Date.now() - permissionPromptStartTimeMs < GRACE_PERIOD_MS) {
        return
      }
      userInteracted = true
      clearClassifierChecking(ctx.toolUseID)
      clearClassifierIndicator()
    },
```

---

## 5. OAuth 2.0 PKCE 인증

### 5.1 PKCE 암호학

Claude Code는 OAuth 2.0 Authorization Code Flow with PKCE (Proof Key for Code Exchange)를 사용한다. 이는 네이티브 앱에서 client_secret 없이 안전한 토큰 교환을 가능하게 한다.

```typescript
// src/services/oauth/crypto.ts

import { createHash, randomBytes } from 'crypto'

function base64URLEncode(buffer: Buffer): string {
  return buffer
    .toString('base64')
    .replace(/\+/g, '-')
    .replace(/\//g, '_')
    .replace(/=/g, '')
}

// 256비트 랜덤 code_verifier 생성
export function generateCodeVerifier(): string {
  return base64URLEncode(randomBytes(32))
}

// SHA-256 해시로 code_challenge 생성
export function generateCodeChallenge(verifier: string): string {
  const hash = createHash('sha256')
  hash.update(verifier)
  return base64URLEncode(hash.digest())
}

// CSRF 방지용 state 파라미터
export function generateState(): string {
  return base64URLEncode(randomBytes(32))
}
```

### 5.2 OAuth 흐름

```mermaid
sequenceDiagram
    participant U as 사용자
    participant CC as Claude Code CLI
    participant LS as Localhost 서버
    participant B as 브라우저
    participant AS as Authorization Server

    CC->>CC: code_verifier 생성 (256비트)
    CC->>CC: code_challenge = SHA256(verifier)
    CC->>CC: state 생성 (CSRF 보호)
    CC->>LS: 랜덤 포트에 콜백 서버 시작
    LS-->>CC: 포트 번호 반환
    CC->>B: 인증 URL 열기
    Note over B,AS: code_challenge, state,<br/>redirect_uri=localhost:port/callback,<br/>scope=user:profile user:inference...
    B->>AS: 사용자 로그인 + 동의
    AS->>LS: 302 리다이렉트<br/>code=AUTH_CODE&state=STATE
    LS->>LS: state 검증 (CSRF 방지)
    LS-->>CC: authorization code 전달
    CC->>AS: POST /v1/oauth/token<br/>code + code_verifier + client_id
    AS-->>CC: access_token + refresh_token + expires_in
    CC->>CC: 키체인에 토큰 저장
    CC->>LS: 성공 페이지로 리다이렉트
    LS->>B: 302 → success URL
```

### 5.3 인증 URL 구성

```typescript
// src/services/oauth/client.ts

export function buildAuthUrl({
  codeChallenge, state, port, isManual, loginWithClaudeAi,
  inferenceOnly, orgUUID, loginHint, loginMethod,
}: { /* ... */ }): string {
  const authUrlBase = loginWithClaudeAi
    ? getOauthConfig().CLAUDE_AI_AUTHORIZE_URL   // claude.com/cai/oauth/authorize
    : getOauthConfig().CONSOLE_AUTHORIZE_URL     // platform.claude.com/oauth/authorize

  const authUrl = new URL(authUrlBase)
  authUrl.searchParams.append('client_id', getOauthConfig().CLIENT_ID)
  authUrl.searchParams.append('response_type', 'code')
  authUrl.searchParams.append('redirect_uri',
    isManual
      ? getOauthConfig().MANUAL_REDIRECT_URL
      : `http://localhost:${port}/callback`,
  )
  authUrl.searchParams.append('scope', scopesToUse.join(' '))
  authUrl.searchParams.append('code_challenge', codeChallenge)
  authUrl.searchParams.append('code_challenge_method', 'S256')
  authUrl.searchParams.append('state', state)
  return authUrl.toString()
}
```

### 5.4 OAuth 스코프

```typescript
// src/constants/oauth.ts

// Claude.ai 스코프 - Claude.ai 구독자용 (Pro/Max/Team/Enterprise)
export const CLAUDE_AI_OAUTH_SCOPES = [
  'user:profile',              // 사용자 프로필 조회
  'user:inference',            // 추론 API 접근
  'user:sessions:claude_code', // Claude Code 세션 관리
  'user:mcp_servers',          // MCP 서버 접근
  'user:file_upload',          // 파일 업로드
] as const

// Console 스코프 - API 키 생성용
export const CONSOLE_OAUTH_SCOPES = [
  'org:create_api_key',
  'user:profile',
] as const

// 로그인 시 모든 스코프를 요청하여 Console → Claude.ai 리다이렉트 처리
export const ALL_OAUTH_SCOPES = Array.from(
  new Set([...CONSOLE_OAUTH_SCOPES, ...CLAUDE_AI_OAUTH_SCOPES]),
)
```

### 5.5 Localhost 콜백 서버

`AuthCodeListener`는 OS가 할당한 랜덤 포트에서 단일 요청을 수신하는 임시 HTTP 서버이다.

```typescript
// src/services/oauth/auth-code-listener.ts

export class AuthCodeListener {
  private localServer: Server
  private expectedState: string | null = null  // CSRF 보호용

  async start(port?: number): Promise<number> {
    return new Promise((resolve, reject) => {
      // 0번 포트 = OS가 사용 가능한 포트 자동 할당
      this.localServer.listen(port ?? 0, 'localhost', () => {
        const address = this.localServer.address() as AddressInfo
        this.port = address.port
        resolve(this.port)
      })
    })
  }

  private validateAndRespond(
    authCode: string | undefined,
    state: string | undefined,
    res: ServerResponse,
  ): void {
    if (!authCode) {
      res.writeHead(400)
      res.end('Authorization code not found')
      this.reject(new Error('No authorization code received'))
      return
    }
    // state 파라미터가 일치하지 않으면 CSRF 공격 의심 → 거부
    if (state !== this.expectedState) {
      res.writeHead(400)
      res.end('Invalid state parameter')
      this.reject(new Error('Invalid state parameter'))
      return
    }
    this.pendingResponse = res  // 성공 리다이렉트용으로 저장
    this.resolve(authCode)
  }
}
```

### 5.6 토큰 교환

```typescript
// src/services/oauth/client.ts

export async function exchangeCodeForTokens(
  authorizationCode: string,
  state: string,
  codeVerifier: string,
  port: number,
  useManualRedirect: boolean = false,
  expiresIn?: number,
): Promise<OAuthTokenExchangeResponse> {
  const requestBody: Record<string, string | number> = {
    grant_type: 'authorization_code',
    code: authorizationCode,
    redirect_uri: useManualRedirect
      ? getOauthConfig().MANUAL_REDIRECT_URL
      : `http://localhost:${port}/callback`,
    client_id: getOauthConfig().CLIENT_ID,
    code_verifier: codeVerifier,  // PKCE: 원본 verifier로 검증
    state,
  }

  const response = await axios.post(getOauthConfig().TOKEN_URL, requestBody, {
    headers: { 'Content-Type': 'application/json' },
    timeout: 15000,
  })
  return response.data
}
```

### 5.7 OAuth 설정 환경

Claude Code는 3가지 OAuth 환경(prod/staging/local)과 사용자 정의 URL을 지원한다.

```typescript
// src/constants/oauth.ts

const PROD_OAUTH_CONFIG = {
  BASE_API_URL: 'https://api.anthropic.com',
  CONSOLE_AUTHORIZE_URL: 'https://platform.claude.com/oauth/authorize',
  CLAUDE_AI_AUTHORIZE_URL: 'https://claude.com/cai/oauth/authorize',
  TOKEN_URL: 'https://platform.claude.com/v1/oauth/token',
  CLIENT_ID: '9d1c250a-e61b-44d9-88ed-5944d1962f5e',
  // ...
} as const

// 사용자 정의 URL은 허용된 FedStart 엔드포인트만 가능
const ALLOWED_OAUTH_BASE_URLS = [
  'https://beacon.claude-ai.staging.ant.dev',
  'https://claude.fedstart.com',
  'https://claude-staging.fedstart.com',
]
```

---

## 6. JWT 토큰 관리

### 6.1 JWT 디코딩

Bridge 세션 토큰은 JWT 형식이다. 서명 검증 없이 payload를 디코딩하여 만료 시각을 추출한다. `sk-ant-si-` 접두사(session-ingress 토큰)도 처리한다.

```typescript
// src/bridge/jwtUtils.ts

export function decodeJwtPayload(token: string): unknown | null {
  // sk-ant-si- 접두사 제거 (session-ingress 토큰)
  const jwt = token.startsWith('sk-ant-si-')
    ? token.slice('sk-ant-si-'.length)
    : token
  const parts = jwt.split('.')
  if (parts.length !== 3 || !parts[1]) return null
  try {
    return jsonParse(Buffer.from(parts[1], 'base64url').toString('utf8'))
  } catch {
    return null
  }
}

export function decodeJwtExpiry(token: string): number | null {
  const payload = decodeJwtPayload(token)
  if (payload !== null && typeof payload === 'object'
      && 'exp' in payload && typeof payload.exp === 'number') {
    return payload.exp
  }
  return null
}
```

### 6.2 토큰 갱신 스케줄러

장기 실행 세션에서 토큰 만료를 방지하기 위한 선제적 갱신 스케줄러이다.

```typescript
// src/bridge/jwtUtils.ts

/** 만료 5분 전에 갱신 요청 */
const TOKEN_REFRESH_BUFFER_MS = 5 * 60 * 1000

/** 만료 시각을 알 수 없을 때 30분 간격으로 갱신 */
const FALLBACK_REFRESH_INTERVAL_MS = 30 * 60 * 1000

/** 연속 실패 3회 후 갱신 포기 */
const MAX_REFRESH_FAILURES = 3

/** getAccessToken이 undefined를 반환할 때 재시도 간격 */
const REFRESH_RETRY_DELAY_MS = 60_000
```

### 6.3 세대 카운터(Generation Counter)

갱신 스케줄러는 세션별 세대 카운터를 사용하여 고아 타이머(orphaned timer) 문제를 방지한다. `schedule()` 또는 `cancel()`이 호출될 때마다 세대가 증가하며, 진행 중인 비동기 `doRefresh()`가 현재 세대와 다르면 결과를 무시한다.

```typescript
export function createTokenRefreshScheduler({ getAccessToken, onRefresh, label }) {
  const timers = new Map<string, ReturnType<typeof setTimeout>>()
  const failureCounts = new Map<string, number>()
  const generations = new Map<string, number>()

  function nextGeneration(sessionId: string): number {
    const gen = (generations.get(sessionId) ?? 0) + 1
    generations.set(sessionId, gen)
    return gen
  }

  function schedule(sessionId: string, token: string): void {
    const expiry = decodeJwtExpiry(token)
    if (!expiry) return  // JWT가 아닌 토큰은 기존 타이머 유지

    const existing = timers.get(sessionId)
    if (existing) clearTimeout(existing)

    const gen = nextGeneration(sessionId)  // 세대 증가 → 진행 중인 갱신 무효화
    const delayMs = expiry * 1000 - Date.now() - refreshBufferMs
    if (delayMs <= 0) {
      void doRefresh(sessionId, gen)  // 이미 만료 임박 → 즉시 갱신
      return
    }
    const timer = setTimeout(doRefresh, delayMs, sessionId, gen)
    timers.set(sessionId, timer)
  }

  async function doRefresh(sessionId: string, gen: number): Promise<void> {
    let oauthToken = await getAccessToken()

    // 대기 중 세대가 변경되었으면 고아 타이머 방지를 위해 중단
    if (generations.get(sessionId) !== gen) return

    if (!oauthToken) {
      const failures = (failureCounts.get(sessionId) ?? 0) + 1
      failureCounts.set(sessionId, failures)
      if (failures < MAX_REFRESH_FAILURES) {
        // 재시도 스케줄
        const retryTimer = setTimeout(doRefresh, REFRESH_RETRY_DELAY_MS, sessionId, gen)
        timers.set(sessionId, retryTimer)
      }
      return
    }

    failureCounts.delete(sessionId)
    onRefresh(sessionId, oauthToken)

    // 후속 갱신 스케줄 (장기 세션 보호)
    const timer = setTimeout(doRefresh, FALLBACK_REFRESH_INTERVAL_MS, sessionId, gen)
    timers.set(sessionId, timer)
  }
}
```

---

## 7. 신뢰 디바이스(Trusted Device)

### 7.1 개요

신뢰 디바이스 시스템은 Bridge 세션(CCR v2)의 보안 등급을 ELEVATED로 상승시키기 위해 사용된다. CLI 측에서 `X-Trusted-Device-Token` 헤더를 전송하고, 서버 측에서 검증한다.

### 7.2 등록 프로세스

로그인 후 **10분 이내**에만 등록할 수 있다 (서버의 `account_session.created_at < 10min` 게이트).

```typescript
// src/bridge/trustedDevice.ts

export async function enrollTrustedDevice(): Promise<void> {
  // GrowthBook 게이트 확인 (비동기, 갱신 후 값 사용)
  if (!(await checkGate_CACHED_OR_BLOCKING(TRUSTED_DEVICE_GATE))) return

  // 환경 변수 우선: CLAUDE_TRUSTED_DEVICE_TOKEN이 있으면 등록 건너뜀
  if (process.env.CLAUDE_TRUSTED_DEVICE_TOKEN) return

  const accessToken = getClaudeAIOAuthTokens()?.accessToken
  if (!accessToken) return

  const response = await axios.post<{ device_token?: string; device_id?: string }>(
    `${baseUrl}/api/auth/trusted_devices`,
    { display_name: `Claude Code on ${hostname()} · ${process.platform}` },
    {
      headers: {
        Authorization: `Bearer ${accessToken}`,
        'Content-Type': 'application/json',
      },
      timeout: 10_000,
      validateStatus: s => s < 500,
    },
  )

  const token = response.data?.device_token
  // 키체인에 저장
  const storageData = secureStorage.read()
  storageData.trustedDeviceToken = token
  secureStorage.update(storageData)
  readStoredToken.cache?.clear?.()
}
```

### 7.3 토큰 읽기 및 캐싱

토큰 읽기는 memoize되어 매 API 호출마다 키체인 접근을 방지한다. GrowthBook 게이트는 실시간으로 확인하여 게이트 전환 즉시 반영된다.

```typescript
// 메모이즈 - secureStorage.read()는 macOS security 서브프로세스 (~500ms)
const readStoredToken = memoize((): string | undefined => {
  const envToken = process.env.CLAUDE_TRUSTED_DEVICE_TOKEN
  if (envToken) return envToken
  return getSecureStorage().read()?.trustedDeviceToken
})

export function getTrustedDeviceToken(): string | undefined {
  if (!isGateEnabled()) return undefined  // 게이트는 실시간 확인
  return readStoredToken()                // 저장소 읽기는 캐시
}
```

### 7.4 디바이스 토큰 속성

| 속성 | 값 |
|------|-----|
| 표시 이름 | `"Claude Code on {hostname} · {platform}"` |
| HTTP 헤더 | `X-Trusted-Device-Token` |
| 만료 | 90일 롤링 (서버 관리) |
| 저장소 | macOS Keychain / plaintext fallback |
| 등록 가능 시간 | 로그인 후 10분 이내 |

---

## 8. 키체인 통합 (macOS)

### 8.1 아키텍처

macOS에서는 `security` CLI 도구를 통해 키체인에 접근한다. 다른 플랫폼에서는 plaintext 저장소를 사용한다.

```typescript
// src/utils/secureStorage/index.ts

export function getSecureStorage(): SecureStorage {
  if (process.platform === 'darwin') {
    return createFallbackStorage(macOsKeychainStorage, plainTextStorage)
  }
  // TODO: Linux용 libsecret 지원 추가 예정
  return plainTextStorage
}
```

### 8.2 서비스 이름

키체인 서비스 이름은 설정 디렉토리에 따라 결정된다. 기본이 아닌 `CLAUDE_CONFIG_DIR`을 사용하는 경우 SHA-256 해시가 추가된다.

```typescript
// src/utils/secureStorage/macOsKeychainHelpers.ts

export const CREDENTIALS_SERVICE_SUFFIX = '-credentials'

export function getMacOsKeychainStorageServiceName(
  serviceSuffix: string = '',
): string {
  const configDir = getClaudeConfigHomeDir()
  const isDefaultDir = !process.env.CLAUDE_CONFIG_DIR

  // 기본 디렉토리: "Claude Code-credentials"
  // 사용자 지정: "Claude Code-credentials-{sha256_hash_8자}"
  const dirHash = isDefaultDir
    ? ''
    : `-${createHash('sha256').update(configDir).digest('hex').substring(0, 8)}`
  return `Claude Code${getOauthConfig().OAUTH_FILE_SUFFIX}${serviceSuffix}${dirHash}`
}
```

**서비스 이름 예시:**
- 기본: `Claude Code-credentials`
- staging: `Claude Code-staging-oauth-credentials`
- 사용자 정의 디렉토리: `Claude Code-credentials-a1b2c3d4`

### 8.3 캐시 메커니즘

키체인 읽기는 동기 `security` 서브프로세스 생성(약 500ms)을 요구하므로 30초 TTL 캐시를 사용한다. 세대 카운터와 동시 읽기 중복 제거를 포함한다.

```typescript
// src/utils/secureStorage/macOsKeychainHelpers.ts

export const KEYCHAIN_CACHE_TTL_MS = 30_000  // 30초

export const keychainCacheState: {
  cache: { data: SecureStorageData | null; cachedAt: number }
  generation: number          // 무효화마다 증가
  readInFlight: Promise<SecureStorageData | null> | null  // 동시 읽기 중복 제거
} = {
  cache: { data: null, cachedAt: 0 },
  generation: 0,
  readInFlight: null,
}

export function clearKeychainCache(): void {
  keychainCacheState.cache = { data: null, cachedAt: 0 }
  keychainCacheState.generation++       // 진행 중인 readAsync 무효화
  keychainCacheState.readInFlight = null // stale in-flight 조인 방지
}
```

### 8.4 쓰기 보안

CrowdStrike 등의 프로세스 모니터를 우회하기 위해 `security -i` (stdin 입력)를 사용한다. stdin 버퍼 한계(4096바이트)를 초과하면 argv 방식으로 폴백하되, hex 인코딩으로 평문 노출을 방지한다.

```typescript
// src/utils/secureStorage/macOsKeychainStorage.ts

const SECURITY_STDIN_LINE_LIMIT = 4096 - 64  // 안전 여유 64바이트

update(data: SecureStorageData): { success: boolean; warning?: string } {
  const hexValue = Buffer.from(jsonString, 'utf-8').toString('hex')

  // stdin 방식 우선: 프로세스 모니터가 페이로드를 볼 수 없음
  const command = `add-generic-password -U -a "${username}" -s "${storageServiceName}" -X "${hexValue}"\n`

  let result
  if (command.length <= SECURITY_STDIN_LINE_LIMIT) {
    result = execaSync('security', ['-i'], {
      input: command,
      stdio: ['pipe', 'pipe', 'pipe'],
      reject: false,
    })
  } else {
    // stdin 한계 초과 시 argv 폴백
    result = execaSync('security', [
      'add-generic-password', '-U', '-a', username,
      '-s', storageServiceName, '-X', hexValue,
    ], { stdio: ['ignore', 'pipe', 'pipe'], reject: false })
  }
}
```

### 8.5 Stale-While-Error 패턴

키체인 읽기 실패 시 이전 캐시 값을 유지하여 일시적 오류로 인한 "Not logged in" 표시를 방지한다.

```typescript
// macOsKeychainStorage.ts - read() 내부

// Stale-while-error: 이전 값이 있고 갱신이 실패한 경우,
// null을 캐시하는 대신 stale 값을 계속 제공
if (prev.data !== null) {
  logForDebugging('[keychain] read failed; serving stale cache', {
    level: 'warn',
  })
  keychainCacheState.cache = { data: prev.data, cachedAt: Date.now() }
  return prev.data
}
```

### 8.6 시작 시 프리페치

키체인 읽기 2회(OAuth 토큰 + 레거시 API 키)를 `main.tsx` 임포트와 병렬로 실행하여 약 65ms의 시작 시간을 절약한다.

```typescript
// src/utils/secureStorage/keychainPrefetch.ts

export function startKeychainPrefetch(): void {
  if (process.platform !== 'darwin' || prefetchPromise || isBareMode()) return

  // 두 서브프로세스를 병렬 실행 (main.tsx 임포트와도 병렬)
  const oauthSpawn = spawnSecurity(
    getMacOsKeychainStorageServiceName(CREDENTIALS_SERVICE_SUFFIX),
  )
  const legacySpawn = spawnSecurity(getMacOsKeychainStorageServiceName())

  prefetchPromise = Promise.all([oauthSpawn, legacySpawn]).then(
    ([oauth, legacy]) => {
      // 타임아웃된 프리페치는 프라이밍하지 않음 → 동기 읽기가 재시도
      if (!oauth.timedOut) primeKeychainCacheFromPrefetch(oauth.stdout)
      if (!legacy.timedOut) legacyApiKeyPrefetch = { stdout: legacy.stdout }
    },
  )
}
```

### 8.7 저장 데이터 구조

키체인에 저장되는 JSON 구조:

| 필드 | 설명 |
|------|------|
| `accessToken` | OAuth access token |
| `refreshToken` | OAuth refresh token |
| `expiresAt` | 토큰 만료 시각 (Unix ms) |
| `scopes` | 허용된 OAuth 스코프 배열 |
| `subscriptionType` | 구독 유형 (pro/max/team/enterprise) |
| `trustedDeviceToken` | 신뢰 디바이스 토큰 |

---

## 9. 조직 정책 제한(Policy Limits)

### 9.1 개요

조직 관리자가 API를 통해 CLI 기능을 제한하는 정책을 설정할 수 있다. ETag 기반 캐싱, 파일 캐시, 백그라운드 폴링을 사용한다.

```typescript
// src/services/policyLimits/index.ts

const CACHE_FILENAME = 'policy-limits.json'     // ~/.claude/policy-limits.json
const FETCH_TIMEOUT_MS = 10000                   // 10초
const DEFAULT_MAX_RETRIES = 5
const POLLING_INTERVAL_MS = 60 * 60 * 1000       // 1시간 폴링
const LOADING_PROMISE_TIMEOUT_MS = 30000          // 30초 데드락 방지
```

### 9.2 적격성

| 사용자 유형 | 적격 여부 |
|------------|----------|
| Console (API 키) | 모두 적격 |
| OAuth (Claude.ai) Team | 적격 |
| OAuth (Claude.ai) Enterprise/C4E | 적격 |
| OAuth (Claude.ai) 개인 | 비적격 |

### 9.3 Fail-Open 원칙

API 호출 실패 시 기능을 차단하지 않고 정상 동작을 계속한다. 단, `allow_product_feedback`는 보안상 fail-closed로 동작한다.

---

## 10. 원격 관리 설정(Remote Managed Settings)

### 10.1 개요

엔터프라이즈 고객을 위한 원격 설정 관리 시스템. 체크섬 기반 검증으로 네트워크 트래픽을 최소화하고, 실패 시 우아하게 퇴화(graceful degradation)한다.

```typescript
// src/services/remoteManagedSettings/index.ts

const SETTINGS_TIMEOUT_MS = 10000          // 10초
const DEFAULT_MAX_RETRIES = 5
const POLLING_INTERVAL_MS = 60 * 60 * 1000 // 1시간 폴링
```

### 10.2 체크섬 기반 캐싱

서버의 Python 구현(`json.dumps(sort_keys=True, separators=(",", ":"))`)과 동일한 방식으로 체크섬을 계산하여 변경 사항만 전송한다.

```typescript
// src/services/remoteManagedSettings/index.ts

export function computeChecksumFromSettings(settings: SettingsJson): string {
  const sorted = sortKeysDeep(settings)
  const normalized = jsonStringify(sorted)  // 구분자 사이 공백 없음
  const hash = createHash('sha256').update(normalized).digest('hex')
  return `sha256:${hash}`
}
```

### 10.3 보안 게이트

원격 설정에 위험한 변경(예: `apiKeyHelper`, `bypassPermissions`)이 포함된 경우, 적용 전에 사용자에게 블로킹 다이얼로그를 표시한다.

```typescript
// src/services/remoteManagedSettings/securityCheck.tsx

export async function checkManagedSettingsSecurity(
  cachedSettings: SettingsJson | null,
  newSettings: SettingsJson | null,
): Promise<SecurityCheckResult> {
  // 위험한 설정이 없으면 확인 불필요
  if (!newSettings || !hasDangerousSettings(extractDangerousSettings(newSettings))) {
    return 'no_check_needed'
  }

  // 위험한 설정이 변경되지 않았으면 확인 불필요
  if (!hasDangerousSettingsChanged(cachedSettings, newSettings)) {
    return 'no_check_needed'
  }

  // 비대화형 모드에서는 확인 건너뜀
  if (!getIsInteractive()) {
    return 'no_check_needed'
  }

  // 블로킹 다이얼로그 표시
  return new Promise<SecurityCheckResult>(resolve => {
    // ManagedSettingsSecurityDialog 렌더링
    // onAccept → 'approved', onReject → 'rejected'
  })
}

export function handleSecurityCheckResult(result: SecurityCheckResult): boolean {
  if (result === 'rejected') {
    gracefulShutdownSync(1)  // 거부 시 프로세스 종료
    return false
  }
  return true
}
```

### 10.4 인증 헤더

원격 설정 요청은 API 키 또는 OAuth 토큰 중 사용 가능한 것을 사용한다.

```typescript
function getRemoteSettingsAuthHeaders() {
  // 1. API 키 우선 (Console 사용자)
  const { key: apiKey } = getAnthropicApiKeyWithSource({
    skipRetrievingKeyFromApiKeyHelper: true,  // 순환 의존성 방지
  })
  if (apiKey) {
    return { headers: { 'x-api-key': apiKey } }
  }

  // 2. OAuth 토큰 폴백 (Claude.ai 사용자)
  const oauthTokens = getClaudeAIOAuthTokens()
  if (oauthTokens?.accessToken) {
    return {
      headers: {
        Authorization: `Bearer ${oauthTokens.accessToken}`,
        'anthropic-beta': OAUTH_BETA_HEADER,
      },
    }
  }

  return { headers: {}, error: 'No authentication available' }
}
```

### 10.5 Hot-Reload

`settingsChangeDetector`가 설정 파일 변경을 감지하면 즉시 새 설정을 적용한다. 이를 통해 원격 설정 업데이트가 프로세스 재시작 없이 반영된다.

---

## 11. API 키 관리

### 11.1 인증 소스 우선순위

API 키는 다음 우선순위로 결정된다:

```
1. ANTHROPIC_API_KEY 환경 변수 (승인된 경우)
2. 파일 디스크립터 (CLAUDE_CODE_API_KEY_FILE_DESCRIPTOR)
3. apiKeyHelper 설정 (외부 스크립트)
4. 키체인/설정 파일의 /login 관리 키
```

```typescript
// src/utils/auth.ts

export function getAnthropicApiKeyWithSource(opts = {}): { key: null | string; source: ApiKeySource } {
  // --bare 모드: ANTHROPIC_API_KEY 또는 --settings의 apiKeyHelper만 사용
  if (isBareMode()) {
    if (process.env.ANTHROPIC_API_KEY) {
      return { key: process.env.ANTHROPIC_API_KEY, source: 'ANTHROPIC_API_KEY' }
    }
    if (getConfiguredApiKeyHelper()) {
      return { key: getApiKeyFromApiKeyHelperCached(), source: 'apiKeyHelper' }
    }
    return { key: null, source: 'none' }
  }

  // ANTHROPIC_API_KEY가 승인 목록에 있으면 사용
  if (apiKeyEnv && getGlobalConfig().customApiKeyResponses?.approved
      ?.includes(normalizeApiKeyForConfig(apiKeyEnv))) {
    return { key: apiKeyEnv, source: 'ANTHROPIC_API_KEY' }
  }

  // 파일 디스크립터에서 키 확인
  const apiKeyFromFd = getApiKeyFromFileDescriptor()
  if (apiKeyFromFd) return { key: apiKeyFromFd, source: 'ANTHROPIC_API_KEY' }

  // apiKeyHelper (외부 스크립트)
  const apiKeyHelperCommand = getConfiguredApiKeyHelper()
  if (apiKeyHelperCommand) {
    return { key: getApiKeyFromApiKeyHelperCached(), source: 'apiKeyHelper' }
  }

  // 키체인/설정 파일
  return getApiKeyFromConfigOrMacOSKeychain() ?? { key: null, source: 'none' }
}
```

### 11.2 OAuth 토큰 소스 우선순위

```typescript
// src/utils/auth.ts

export function getAuthTokenSource() {
  // --bare: apiKeyHelper만
  if (isBareMode()) { /* ... */ }

  // 환경 변수 (관리형 컨텍스트 제외)
  if (process.env.ANTHROPIC_AUTH_TOKEN && !isManagedOAuthContext())
    return { source: 'ANTHROPIC_AUTH_TOKEN', hasToken: true }

  // CCR/Desktop에서 주입한 OAuth 토큰
  if (process.env.CLAUDE_CODE_OAUTH_TOKEN)
    return { source: 'CLAUDE_CODE_OAUTH_TOKEN', hasToken: true }

  // 파일 디스크립터의 OAuth 토큰
  const oauthTokenFromFd = getOAuthTokenFromFileDescriptor()
  if (oauthTokenFromFd) return { source: '...', hasToken: true }

  // apiKeyHelper
  const apiKeyHelper = getConfiguredApiKeyHelper()
  if (apiKeyHelper && !isManagedOAuthContext())
    return { source: 'apiKeyHelper', hasToken: true }

  // 키체인의 OAuth 토큰
  const oauthTokens = getClaudeAIOAuthTokens()
  if (shouldUseClaudeAIAuth(oauthTokens?.scopes) && oauthTokens?.accessToken)
    return { source: 'claude.ai', hasToken: true }

  return { source: 'none', hasToken: false }
}
```

### 11.3 관리형 OAuth 컨텍스트

CCR과 Claude Desktop은 OAuth를 통해 CLI를 실행한다. 이때 사용자의 `~/.claude/settings.json`에 있는 API 키 설정은 무시된다.

```typescript
function isManagedOAuthContext(): boolean {
  return (
    isEnvTruthy(process.env.CLAUDE_CODE_REMOTE) ||
    process.env.CLAUDE_CODE_ENTRYPOINT === 'claude-desktop'
  )
}
```

### 11.4 apiKeyHelper

외부 스크립트를 통해 API 키를 동적으로 가져오는 메커니즘. SWR(Stale-While-Revalidate) 캐싱으로 논블로킹 갱신을 지원한다.

```typescript
// src/utils/auth.ts

/** 기본 TTL: 5분 */
const DEFAULT_API_KEY_HELPER_TTL = 5 * 60 * 1000

// 에포크 기반 캐시: 에포크가 변경되면 진행 중인 실행을 무효화
let _apiKeyHelperCache: { value: string; timestamp: number } | null = null
let _apiKeyHelperInflight: { promise: Promise<string | null>; startedAt: number | null } | null = null
let _apiKeyHelperEpoch = 0

export async function getApiKeyFromApiKeyHelper(
  isNonInteractiveSession: boolean,
): Promise<string | null> {
  if (!getConfiguredApiKeyHelper()) return null
  const ttl = calculateApiKeyHelperTTL()
  if (_apiKeyHelperCache) {
    if (Date.now() - _apiKeyHelperCache.timestamp < ttl) {
      return _apiKeyHelperCache.value  // 캐시 히트
    }
    // Stale — 현재 값 즉시 반환, 백그라운드 갱신
    if (!_apiKeyHelperInflight) {
      _apiKeyHelperInflight = {
        promise: _runAndCache(isNonInteractiveSession, false, _apiKeyHelperEpoch),
        startedAt: null,
      }
    }
    return _apiKeyHelperCache.value
  }
  // Cold 캐시 — 동시 호출 중복 제거
  if (_apiKeyHelperInflight) return _apiKeyHelperInflight.promise
  _apiKeyHelperInflight = {
    promise: _runAndCache(isNonInteractiveSession, true, _apiKeyHelperEpoch),
    startedAt: Date.now(),
  }
  return _apiKeyHelperInflight.promise
}
```

### 11.5 프로젝트 설정의 apiKeyHelper 보안

프로젝트 설정(`.claude/settings.json`)에서 온 `apiKeyHelper`는 workspace 신뢰 확인 전에는 실행되지 않는다.

```typescript
async function _executeApiKeyHelper(isNonInteractiveSession: boolean): Promise<string | null> {
  if (isApiKeyHelperFromProjectOrLocalSettings()) {
    const hasTrust = checkHasTrustDialogAccepted()
    if (!hasTrust && !isNonInteractiveSession) {
      logAntError('apiKeyHelper invoked before trust check', error)
      return null  // 신뢰 확인 전 실행 차단
    }
  }

  const result = await execa(apiKeyHelper, {
    shell: true,
    timeout: 10 * 60 * 1000,  // 10분 타임아웃
    reject: false,
  })
  return result.stdout?.trim() || null
}
```

### 11.6 다중 프로바이더 지원

| 프로바이더 | 인증 방식 | 환경 변수 |
|-----------|----------|----------|
| Anthropic (1P) | API Key / OAuth | `ANTHROPIC_API_KEY` |
| AWS Bedrock | STS (AssumeRole) | `CLAUDE_CODE_USE_BEDROCK` |
| Google Vertex | GoogleAuth | `CLAUDE_CODE_USE_VERTEX` |
| Azure Foundry | Azure AD | `CLAUDE_CODE_USE_FOUNDRY` |

3P 프로바이더가 활성화되면 Anthropic OAuth 인증이 자동으로 비활성화된다:

```typescript
export function isAnthropicAuthEnabled(): boolean {
  if (isBareMode()) return false

  const is3P =
    isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK) ||
    isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX) ||
    isEnvTruthy(process.env.CLAUDE_CODE_USE_FOUNDRY)

  const shouldDisableAuth =
    is3P ||
    (hasExternalAuthToken && !isManagedOAuthContext()) ||
    (hasExternalApiKey && !isManagedOAuthContext())

  return !shouldDisableAuth
}
```

---

## 12. Bash Classifier 시스템

### 12.1 개요

AI 분류기가 Bash 명령의 안전성을 실시간으로 판별하여 안전한 명령을 자동 승인한다. 두 가지 분류기가 있다:

- **bash classifier**: 특정 Bash 명령의 안전성을 규칙 기반으로 판별
- **auto-mode classifier**: 전체 대화 컨텍스트를 고려한 AI 기반 판별 (TRANSCRIPT_CLASSIFIER)

### 12.2 분류기 결과 타입

```typescript
// src/types/permissions.ts

export type ClassifierResult = {
  matches: boolean
  matchedDescription?: string
  confidence: 'high' | 'medium' | 'low'
  reason: string
}

export type YoloClassifierResult = {
  thinking?: string
  shouldBlock: boolean
  reason: string
  unavailable?: boolean
  transcriptTooLong?: boolean  // 컨텍스트 윈도우 초과 시
  model: string
  usage?: ClassifierUsage
  durationMs?: number
  stage?: 'fast' | 'thinking'  // 2단계 XML 분류기의 단계
  // ... stage1/stage2 세부 사항
}
```

### 12.3 안전한 도구 화이트리스트

`auto` 모드에서 분류기를 호출하지 않고 즉시 허용하는 도구 목록:

```typescript
// src/utils/permissions/classifierDecision.ts

const SAFE_YOLO_ALLOWLISTED_TOOLS = new Set([
  // 읽기 전용 파일 작업
  FILE_READ_TOOL_NAME,
  // 검색 / 읽기 전용
  GREP_TOOL_NAME, GLOB_TOOL_NAME, LSP_TOOL_NAME, TOOL_SEARCH_TOOL_NAME,
  LIST_MCP_RESOURCES_TOOL_NAME,
  // 작업 관리 (메타데이터만)
  TODO_WRITE_TOOL_NAME, TASK_CREATE_TOOL_NAME, TASK_GET_TOOL_NAME,
  // 플랜 모드 / UI
  ASK_USER_QUESTION_TOOL_NAME, ENTER_PLAN_MODE_TOOL_NAME,
  // Swarm 조정 (내부 메일박스/팀 상태만)
  TEAM_CREATE_TOOL_NAME, SEND_MESSAGE_TOOL_NAME,
  // 기타 안전
  SLEEP_TOOL_NAME,
  // ...
])

export function isAutoModeAllowlistedTool(toolName: string): boolean {
  return SAFE_YOLO_ALLOWLISTED_TOOLS.has(toolName)
}
```

### 12.4 분류기 승인 추적

분류기의 자동 승인 결과를 UI에 표시하기 위해 전역 Map으로 추적한다.

```typescript
// src/utils/classifierApprovals.ts

type ClassifierApproval = {
  classifier: 'bash' | 'auto-mode'
  matchedRule?: string
  reason?: string
}

const CLASSIFIER_APPROVALS = new Map<string, ClassifierApproval>()
const CLASSIFIER_CHECKING = new Set<string>()

export function setClassifierApproval(toolUseID: string, matchedRule: string): void {
  CLASSIFIER_APPROVALS.set(toolUseID, { classifier: 'bash', matchedRule })
}

export function setYoloClassifierApproval(toolUseID: string, reason: string): void {
  CLASSIFIER_APPROVALS.set(toolUseID, { classifier: 'auto-mode', reason })
}
```

### 12.5 2단계 분류기 (Stage)

TRANSCRIPT_CLASSIFIER는 2단계로 동작한다:

1. **fast** 단계: 빠른 규칙 기반 판정
2. **thinking** 단계: 확장 사고(extended thinking)를 사용한 심층 판정

각 단계의 토큰 사용량, 소요 시간, 요청 ID가 별도로 추적된다.

### 12.6 연속 거부 추적

`auto` 모드에서 분류기가 연속으로 명령을 거부하면, 대화형 프롬프트로 폴백한다.

```typescript
// src/utils/permissions/denialTracking.ts (참조됨)

export function shouldFallbackToPrompting(state: DenialTrackingState): boolean
export function recordDenial(state: DenialTrackingState): DenialTrackingState
export function recordSuccess(state: DenialTrackingState): DenialTrackingState
```

---

## 13. 보안 설계 원칙

### 13.1 핵심 원칙 요약

| 원칙 | 구현 |
|------|------|
| **최소 권한** | `default` 모드에서 모든 도구에 사용자 확인 요구 |
| **방어 심층** | 규칙 → 모드 → 분류기 → 훅의 다중 계층 |
| **원자성** | `claim()` 함수를 통한 레이스 조건 방지 |
| **Fail-Open** | 네트워크 장애 시 기능 계속 동작 |
| **Stale-While-Error** | 키체인 읽기 실패 시 이전 값 유지 |
| **세대 카운터** | 고아 타이머와 stale 비동기 결과 방지 |
| **SWR 캐싱** | apiKeyHelper, 키체인, 정책 제한의 논블로킹 갱신 |
| **보안 게이트** | 위험한 원격 설정 변경 시 사용자 확인 |

### 13.2 위협 모델별 방어

| 위협 | 방어 메커니즘 |
|------|-------------|
| CSRF 공격 | OAuth state 파라미터 검증 |
| 토큰 도청 | PKCE (code_verifier → code_challenge), hex 인코딩된 키체인 쓰기 |
| 프로세스 모니터링 | `security -i` (stdin) 우선 사용 |
| Stale 토큰 | 만료 5분 전 선제적 갱신, SWR 패턴 |
| 악성 프로젝트 설정 | apiKeyHelper의 workspace 신뢰 확인 |
| 조직 정책 위반 | 원격 관리 설정 + allowManagedPermissionRulesOnly |
| 위험한 명령 실행 | 다층 분류기 + 대화형 프롬프트 |
| 고아 타이머 | 세대 카운터 기반 무효화 |
| 크로스-프로세스 Staleness | 30초 TTL 캐시 + 명시적 무효화 |

### 13.3 환경 변수 참조

| 변수 | 용도 |
|------|------|
| `ANTHROPIC_API_KEY` | 직접 API 키 |
| `ANTHROPIC_AUTH_TOKEN` | Bearer 토큰 |
| `CLAUDE_CODE_OAUTH_TOKEN` | CCR/Desktop 주입 OAuth |
| `CLAUDE_CODE_USE_BEDROCK` | AWS Bedrock 활성화 |
| `CLAUDE_CODE_USE_VERTEX` | Google Vertex 활성화 |
| `CLAUDE_CODE_USE_FOUNDRY` | Azure Foundry 활성화 |
| `CLAUDE_TRUSTED_DEVICE_TOKEN` | 테스트/엔터프라이즈용 디바이스 토큰 |
| `CLAUDE_CODE_API_KEY_HELPER_TTL_MS` | apiKeyHelper 캐시 TTL |
| `CLAUDE_CODE_CUSTOM_OAUTH_URL` | FedStart OAuth URL 오버라이드 |
| `CLAUDE_CODE_OAUTH_CLIENT_ID` | OAuth Client ID 오버라이드 |
| `CLAUDE_CONFIG_DIR` | 설정 디렉토리 오버라이드 |

---

## 부록: 전체 권한 판정 흐름 다이어그램

```mermaid
flowchart TD
    START[도구 실행 요청] --> ABORT{중단 신호?}
    ABORT -->|Yes| THROW[AbortError]
    ABORT -->|No| DENY_RULE{1a. deny 규칙?}
    DENY_RULE -->|Yes| DENIED[거부]
    DENY_RULE -->|No| ASK_RULE{1b. ask 규칙?}
    ASK_RULE -->|Yes, sandbox 가능| SANDBOX_ALLOW[샌드박스 자동 허용]
    ASK_RULE -->|Yes, sandbox 불가| ASK_PROMPT[ask 판정]
    ASK_RULE -->|No| BYPASS{1c. bypassPermissions?}
    BYPASS -->|Yes| ALLOWED[허용]
    BYPASS -->|No| ALWAYS_ALLOW{2. allow 규칙?}
    ALWAYS_ALLOW -->|Yes| ALLOWED
    ALWAYS_ALLOW -->|No| TOOL_CHECK{3. 도구별 checkPermissions}
    TOOL_CHECK -->|allow| ALLOWED
    TOOL_CHECK -->|deny| DENIED
    TOOL_CHECK -->|ask| MODE_CHECK{모드 판정}
    MODE_CHECK -->|dontAsk| DENIED
    MODE_CHECK -->|auto| CLASSIFIER{분류기 판정}
    CLASSIFIER -->|안전| ALLOWED
    CLASSIFIER -->|위험/불가| RACE[4-Way Race]
    MODE_CHECK -->|default/plan| RACE
    RACE --> TERMINAL[터미널 UI]
    RACE --> BRIDGE[Bridge CCR]
    RACE --> CHANNEL[Channels]
    RACE --> HOOKS[Hooks + Classifier]
    TERMINAL --> CLAIM{claim}
    BRIDGE --> CLAIM
    CHANNEL --> CLAIM
    HOOKS --> CLAIM
    CLAIM -->|첫 번째| FINAL[최종 결과]
```
