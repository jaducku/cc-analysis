# Claude Code 엔트리포인트 및 부트 라이프사이클

## 개요

Claude Code CLI는 **3단계 부트 아키텍처**를 사용한다. 모듈 평가 시점의 병렬 프리페치, Commander.js `preAction` 훅을 통한 초기화, 그리고 인터랙티브 REPL 또는 헤드리스 출력 모드로의 분기가 순차적으로 실행된다. 이 문서는 `cli.tsx`의 `main()` 호출부터 첫 번째 사용자 입력 대기까지의 전체 부트 과정을 분석한다.

---

## 아키텍처 개념도

```mermaid
flowchart TB
    subgraph Phase1["Phase 1: 모듈 평가 (Module Evaluation)"]
        A["cli.tsx: main()"] --> B["fast-path 체크<br/>(--version, --bridge, --daemon 등)"]
        B -->|일반 경로| C["main.tsx import"]
        C --> D["profileCheckpoint('main_tsx_entry')"]
        D --> E["startMdmRawRead()<br/>MDM 서브프로세스 발사"]
        E --> F["startKeychainPrefetch()<br/>macOS 키체인 병렬 읽기"]
        F --> G["나머지 import 구문 평가<br/>(~135ms)"]
        G --> H["profileCheckpoint('main_tsx_imports_loaded')"]
    end

    subgraph Phase2["Phase 2: preAction 훅"]
        H --> I["ensureMdmSettingsLoaded()<br/>+ ensureKeychainPrefetchCompleted()"]
        I --> J["init() 실행<br/>(메모이제이션, 1회 실행)"]
        J --> K["runMigrations()"]
        K --> L["loadRemoteManagedSettings()<br/>+ loadPolicyLimits()"]
    end

    subgraph Phase3["Phase 3: Action 핸들러"]
        L --> M{"-p / --print?"}
        M -->|Yes| N["setup() → runHeadless()"]
        M -->|No| O["setup() → createRoot()<br/>→ showSetupScreens()<br/>→ launchRepl()"]
        O --> P["startDeferredPrefetches()"]
    end

    style Phase1 fill:#1a1a2e,color:#e0e0e0,stroke:#4a4a8a
    style Phase2 fill:#16213e,color:#e0e0e0,stroke:#4a6a8a
    style Phase3 fill:#0f3460,color:#e0e0e0,stroke:#4a8aaa
```

---

## Phase 1: 모듈 평가 (Module Evaluation)

### 1.1 엔트리포인트: `cli.tsx`

프로세스 시작 시 `cli.tsx`의 최상위 `main()` 함수가 호출된다. 이 함수는 **fast-path 분기**를 통해 무거운 모듈 로딩 없이 빠르게 처리할 수 있는 명령을 먼저 처리한다.

```typescript
// src/entrypoints/cli.tsx

// 환경 변수 사전 설정 (모듈 평가 시점 부작용)
process.env.COREPACK_ENABLE_AUTO_PIN = '0';

if (process.env.CLAUDE_CODE_REMOTE === 'true') {
  const existing = process.env.NODE_OPTIONS || '';
  process.env.NODE_OPTIONS = existing
    ? `${existing} --max-old-space-size=8192`
    : '--max-old-space-size=8192';
}

async function main(): Promise<void> {
  const args = process.argv.slice(2);

  // Fast-path: --version은 모듈 로딩 없이 즉시 반환
  if (args.length === 1 && (args[0] === '--version' || args[0] === '-v')) {
    console.log(`${MACRO.VERSION} (Claude Code)`);
    return;
  }

  // 프로파일러 시작
  const { profileCheckpoint } = await import('../utils/startupProfiler.js');
  profileCheckpoint('cli_entry');

  // Fast-path 분기들: bridge, daemon, bg sessions, templates 등
  if (feature('BRIDGE_MODE') && args[0] === 'remote-control') { /* ... */ }
  if (feature('DAEMON') && args[0] === 'daemon') { /* ... */ }
  if (feature('BG_SESSIONS') && (args[0] === 'ps' || /* ... */)) { /* ... */ }

  // 일반 경로: 전체 CLI 로딩
  const { startCapturingEarlyInput } = await import('../utils/earlyInput.js');
  startCapturingEarlyInput();
  profileCheckpoint('cli_before_main_import');

  const { main: cliMain } = await import('../main.js');
  profileCheckpoint('cli_after_main_import');
  await cliMain();
}

void main();
```

**핵심 설계 원칙**: `cli.tsx`의 모든 import는 동적(`await import()`)이다. fast-path 명령(`--version`, `--dump-system-prompt`, `--daemon-worker` 등)은 `main.tsx`의 무거운 모듈 트리를 로드하지 않고 즉시 반환한다.

### 1.2 병렬 프리페치 (Parallel Prefetch)

`main.tsx`가 import되면, 모듈 최상위 레벨에서 세 가지 비동기 작업이 **import 구문 평가와 병렬로** 발사된다.

```typescript
// src/main.tsx (최상위 레벨 부작용)

// 1. 프로파일러 체크포인트
import { profileCheckpoint } from './utils/startupProfiler.js';
profileCheckpoint('main_tsx_entry');

// 2. MDM 서브프로세스 병렬 발사
import { startMdmRawRead } from './utils/settings/mdm/rawRead.js';
startMdmRawRead();

// 3. macOS 키체인 병렬 읽기 발사
import { ensureKeychainPrefetchCompleted, startKeychainPrefetch }
  from './utils/secureStorage/keychainPrefetch.js';
startKeychainPrefetch();

// ... 나머지 ~50개의 import 구문 (~135ms) ...

profileCheckpoint('main_tsx_imports_loaded');
```

#### 1.2.1 MDM Raw Read (`startMdmRawRead`)

엔터프라이즈 MDM(Mobile Device Management) 설정을 읽기 위해 플랫폼별 서브프로세스를 발사한다.

```typescript
// src/utils/settings/mdm/rawRead.ts

export function startMdmRawRead(): void {
  if (rawReadPromise) return;
  rawReadPromise = fireRawRead();
}

export function fireRawRead(): Promise<RawReadResult> {
  return (async (): Promise<RawReadResult> => {
    if (process.platform === 'darwin') {
      // macOS: plutil로 plist 파일 읽기 (MDM 프로필 경로별 병렬)
      const plistPaths = getMacOSPlistPaths();
      const allResults = await Promise.all(
        plistPaths.map(async ({ path, label }) => {
          if (!existsSync(path)) {
            return { stdout: '', label, ok: false };
          }
          const { stdout, code } = await execFilePromise(PLUTIL_PATH, [
            ...PLUTIL_ARGS_PREFIX, path,
          ]);
          return { stdout, label, ok: code === 0 && !!stdout };
        }),
      );
      const winner = allResults.find(r => r.ok);
      return { plistStdouts: winner ? [{ stdout: winner.stdout, label: winner.label }] : [], /* ... */ };
    }

    if (process.platform === 'win32') {
      // Windows: reg query로 HKLM + HKCU 병렬 읽기
      const [hklm, hkcu] = await Promise.all([
        execFilePromise('reg', ['query', WINDOWS_REGISTRY_KEY_PATH_HKLM, '/v', WINDOWS_REGISTRY_VALUE_NAME]),
        execFilePromise('reg', ['query', WINDOWS_REGISTRY_KEY_PATH_HKCU, '/v', WINDOWS_REGISTRY_VALUE_NAME]),
      ]);
      return { /* ... */ };
    }

    // Linux: MDM 해당 없음
    return { plistStdouts: null, hklmStdout: null, hkcuStdout: null };
  })();
}
```

**타이밍**: 서브프로세스는 import 평가 시작과 동시에 spawn되어, 나머지 ~135ms의 import 평가 동안 병렬 실행된다. `preAction` 훅에서 `ensureMdmSettingsLoaded()`를 await할 때는 이미 완료되어 있으므로 사실상 비용이 0이다.

#### 1.2.2 키체인 프리페치 (`startKeychainPrefetch`)

macOS에서 OAuth 토큰과 레거시 API 키를 키체인에서 병렬로 읽는다.

```typescript
// src/utils/secureStorage/keychainPrefetch.ts

export function startKeychainPrefetch(): void {
  if (process.platform !== 'darwin' || prefetchPromise || isBareMode()) return;

  // 두 개의 security 명령을 동시에 발사
  const oauthSpawn = spawnSecurity(
    getMacOsKeychainStorageServiceName(CREDENTIALS_SERVICE_SUFFIX),  // OAuth 토큰
  );
  const legacySpawn = spawnSecurity(
    getMacOsKeychainStorageServiceName(),  // 레거시 API 키
  );

  prefetchPromise = Promise.all([oauthSpawn, legacySpawn]).then(
    ([oauth, legacy]) => {
      if (!oauth.timedOut) primeKeychainCacheFromPrefetch(oauth.stdout);
      if (!legacy.timedOut) legacyApiKeyPrefetch = { stdout: legacy.stdout };
    },
  );
}

function spawnSecurity(serviceName: string): Promise<SpawnResult> {
  return new Promise(resolve => {
    execFile(
      'security',
      ['find-generic-password', '-a', getUsername(), '-w', '-s', serviceName],
      { encoding: 'utf-8', timeout: KEYCHAIN_PREFETCH_TIMEOUT_MS },
      (err, stdout) => {
        resolve({
          stdout: err ? null : stdout?.trim() || null,
          timedOut: Boolean(err && 'killed' in err && err.killed),
        });
      },
    );
  });
}
```

**절감 효과**: `isRemoteManagedSettingsEligible()`이 두 키체인 항목을 **순차적**으로 동기 읽기하면 ~65ms가 소요된다. 병렬 프리페치로 이를 import 시간과 겹쳐 0ms로 줄인다.

### 1.3 병렬 프리페치 타이밍 다이어그램

```mermaid
sequenceDiagram
    participant CLI as cli.tsx
    participant Main as main.tsx
    participant MDM as MDM subprocess
    participant KC as Keychain subprocess
    participant Imports as Import 평가

    CLI->>Main: import('../main.js')
    activate Main
    Main->>Main: profileCheckpoint('main_tsx_entry')
    Main->>MDM: startMdmRawRead() [spawn plutil/reg]
    activate MDM
    Main->>KC: startKeychainPrefetch() [spawn security x2]
    activate KC
    Main->>Imports: 나머지 import 구문 평가 시작
    activate Imports

    Note over MDM,Imports: ~135ms 병렬 실행 구간

    MDM-->>Main: MDM 결과 ready
    deactivate MDM
    KC-->>Main: 키체인 결과 ready
    deactivate KC
    Imports-->>Main: imports_loaded
    deactivate Imports
    deactivate Main
```

---

## Phase 2: preAction 훅

Commander.js의 `preAction` 훅은 명령 실행 직전에 호출된다. `--help` 출력 시에는 실행되지 않아 불필요한 초기화를 회피한다.

### 2.1 preAction 실행 흐름

```typescript
// src/main.tsx (run() 함수 내부)

program.hook('preAction', async thisCommand => {
  profileCheckpoint('preAction_start');

  // 1. Phase 1에서 발사한 비동기 서브프로세스 완료 대기 (거의 즉시)
  await Promise.all([
    ensureMdmSettingsLoaded(),
    ensureKeychainPrefetchCompleted()
  ]);
  profileCheckpoint('preAction_after_mdm');

  // 2. init() 실행 (메모이제이션됨, 최초 1회만 실행)
  await init();
  profileCheckpoint('preAction_after_init');

  // 3. 터미널 타이틀 설정
  if (!isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_TERMINAL_TITLE)) {
    process.title = 'claude';
  }

  // 4. 분석 싱크 초기화 (서브커맨드에서도 logEvent 가능)
  const { initSinks } = await import('./utils/sinks.js');
  initSinks();
  profileCheckpoint('preAction_after_sinks');

  // 5. --plugin-dir 처리
  const pluginDir = thisCommand.getOptionValue('pluginDir');
  if (Array.isArray(pluginDir) && pluginDir.length > 0) {
    setInlinePlugins(pluginDir);
    clearPluginCache('preAction: --plugin-dir inline plugins');
  }

  // 6. 마이그레이션 실행
  runMigrations();
  profileCheckpoint('preAction_after_migrations');

  // 7. 원격 관리 설정 + 정책 로딩 (비차단)
  void loadRemoteManagedSettings();
  void loadPolicyLimits();
  profileCheckpoint('preAction_after_remote_settings');

  // 8. 설정 동기화 (비차단)
  if (feature('UPLOAD_USER_SETTINGS')) {
    void import('./services/settingsSync/index.js')
      .then(m => m.uploadUserSettingsInBackground());
  }
  profileCheckpoint('preAction_after_settings_sync');
});
```

### 2.2 `init()` 함수 상세

`init()`은 `lodash-es/memoize`로 래핑되어 프로세스 생명주기 동안 정확히 1회만 실행된다.

```typescript
// src/entrypoints/init.ts

export const init = memoize(async (): Promise<void> => {
  profileCheckpoint('init_function_start');

  // ---- 설정 시스템 활성화 ----
  enableConfigs();
  profileCheckpoint('init_configs_enabled');

  // ---- 안전한 환경 변수만 사전 적용 ----
  // 신뢰 대화 이전: LD_PRELOAD, PATH 등 위험한 변수 제외
  applySafeConfigEnvironmentVariables();

  // ---- TLS 인증서 설정 (첫 TLS 연결 전에 반드시 실행) ----
  applyExtraCACertsFromConfig();
  profileCheckpoint('init_safe_env_vars_applied');

  // ---- 정상 종료 핸들러 등록 ----
  setupGracefulShutdown();
  profileCheckpoint('init_after_graceful_shutdown');

  // ---- 분석 + GrowthBook 초기화 (비동기, fire-and-forget) ----
  void Promise.all([
    import('../services/analytics/firstPartyEventLogger.js'),
    import('../services/analytics/growthbook.js'),
  ]).then(([fp, gb]) => {
    fp.initialize1PEventLogging();
    gb.onGrowthBookRefresh(() => {
      void fp.reinitialize1PEventLoggingIfConfigChanged();
    });
  });
  profileCheckpoint('init_after_1p_event_logging');

  // ---- OAuth 계정 정보 채우기 (비동기) ----
  void populateOAuthAccountInfoIfNeeded();

  // ---- JetBrains IDE 감지 (비동기 캐시 사전 채우기) ----
  void initJetBrainsDetection();

  // ---- GitHub 저장소 감지 (비동기) ----
  void detectCurrentRepository();

  // ---- 원격 관리 설정 로딩 프로미스 초기화 ----
  if (isEligibleForRemoteManagedSettings()) {
    initializeRemoteManagedSettingsLoadingPromise();
  }
  if (isPolicyLimitsEligible()) {
    initializePolicyLimitsLoadingPromise();
  }
  profileCheckpoint('init_after_remote_settings_check');

  // ---- 최초 시작 시간 기록 ----
  recordFirstStartTime();

  // ---- mTLS 전역 설정 ----
  configureGlobalMTLS();

  // ---- HTTP 프록시 에이전트 전역 설정 ----
  configureGlobalAgents();
  profileCheckpoint('init_network_configured');

  // ---- API 프리커넥트 (TCP+TLS 워밍) ----
  preconnectAnthropicApi();

  // ---- CCR 업스트림 프록시 (원격 환경 전용) ----
  if (isEnvTruthy(process.env.CLAUDE_CODE_REMOTE)) {
    const { initUpstreamProxy, getUpstreamProxyEnv } =
      await import('../upstreamproxy/upstreamproxy.js');
    const { registerUpstreamProxyEnvFn } =
      await import('../utils/subprocessEnv.js');
    registerUpstreamProxyEnvFn(getUpstreamProxyEnv);
    await initUpstreamProxy();
  }

  // ---- Windows git-bash 설정 ----
  setShellIfWindows();

  // ---- 클린업 핸들러 등록 (LSP, 팀 리소스) ----
  registerCleanup(shutdownLspServerManager);
  registerCleanup(async () => {
    const { cleanupSessionTeams } = await import('../utils/swarm/teamHelpers.js');
    await cleanupSessionTeams();
  });

  // ---- 스크래치패드 디렉토리 ----
  if (isScratchpadEnabled()) {
    await ensureScratchpadDir();
  }

  profileCheckpoint('init_function_end');
});
```

### 2.3 API 프리커넥트

`init()` 내부에서 CA 인증서와 프록시 설정이 완료된 후, Anthropic API로 TCP+TLS 핸드셰이크를 미리 수행한다.

```typescript
// src/utils/apiPreconnect.ts

export function preconnectAnthropicApi(): void {
  if (fired) return;
  fired = true;

  // 클라우드 제공자(Bedrock/Vertex/Foundry)는 별도 엔드포인트 사용 → skip
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK) || /* ... */) return;

  // 프록시/mTLS/Unix 소켓은 SDK의 커스텀 dispatcher 사용 → 전역 풀 미공유
  if (process.env.HTTPS_PROXY || process.env.ANTHROPIC_UNIX_SOCKET || /* ... */) return;

  const baseUrl = process.env.ANTHROPIC_BASE_URL || getOauthConfig().BASE_API_URL;

  // HEAD 요청: 응답 본문 없음 → keep-alive 풀에 즉시 반환
  void fetch(baseUrl, {
    method: 'HEAD',
    signal: AbortSignal.timeout(10_000),
  }).catch(() => {});
}
```

**효과**: TCP+TLS 핸드셰이크 ~100-200ms를 action 핸들러의 setup/commands/MCP 로딩 시간과 겹친다. Bun의 fetch는 전역 keep-alive 커넥션 풀을 공유하므로, 실제 API 요청이 이미 워밍된 연결을 재사용한다.

### 2.4 마이그레이션 시스템

```typescript
// src/main.tsx

const CURRENT_MIGRATION_VERSION = 11;

function runMigrations(): void {
  if (getGlobalConfig().migrationVersion !== CURRENT_MIGRATION_VERSION) {
    migrateAutoUpdatesToSettings();
    migrateBypassPermissionsAcceptedToSettings();
    migrateEnableAllProjectMcpServersToSettings();
    resetProToOpusDefault();
    migrateSonnet1mToSonnet45();
    migrateLegacyOpusToCurrent();
    migrateSonnet45ToSonnet46();
    migrateOpusToOpus1m();
    migrateReplBridgeEnabledToRemoteControlAtStartup();
    // feature 플래그 게이트
    if (feature('TRANSCRIPT_CLASSIFIER')) {
      resetAutoModeOptInForDefaultOffer();
    }
    // 버전 저장 (중복 실행 방지)
    saveGlobalConfig(prev => ({
      ...prev,
      migrationVersion: CURRENT_MIGRATION_VERSION,
    }));
  }
  // 비동기 마이그레이션 (fire-and-forget)
  migrateChangelogFromConfig().catch(() => {});
}
```

마이그레이션은 `migrationVersion` 번호로 게이트되어, 동일 버전에서는 스킵된다. 새 모델 출시 시 모델 문자열 마이그레이션이 추가된다.

---

## Phase 3: Action 핸들러

Commander.js의 `.action()` 콜백은 기본 명령의 실행 본체이다. 인터랙티브 모드와 헤드리스(`-p`/`--print`) 모드로 분기한다.

### 3.1 공통 초기화

```mermaid
flowchart TB
    A["action 핸들러 시작"] --> B["--bare 모드 설정"]
    B --> C["옵션 파싱<br/>(debug, print, model, effort 등)"]
    C --> D["initializeToolPermissionContext()"]
    D --> E["MCP 설정 로딩 시작 (비차단)"]
    E --> F["setup() + getCommands() 병렬 실행"]
    F --> G{인터랙티브?}
    G -->|Yes| H["createRoot() → showSetupScreens()"]
    G -->|No| I["applyConfigEnvironmentVariables()<br/>→ runHeadless()"]
    H --> J["launchRepl()"]
```

### 3.2 `setup()` 함수

`setup()`은 세션별 초기화를 수행한다. `init()`이 프로세스 전역 설정이라면, `setup()`은 현재 세션의 cwd, 훅, 워크트리 등을 설정한다.

```typescript
// src/setup.ts

export async function setup(
  cwd: string,
  permissionMode: PermissionMode,
  allowDangerouslySkipPermissions: boolean,
  worktreeEnabled: boolean,
  worktreeName: string | undefined,
  tmuxEnabled: boolean,
  customSessionId?: string | null,
  worktreePRNumber?: number,
  messagingSocketPath?: string,
): Promise<void> {

  // ---- Node.js 버전 체크 (< 18 거부) ----
  const nodeVersion = process.version.match(/^v(\d+)\./)?.[1];
  if (!nodeVersion || parseInt(nodeVersion) < 18) {
    console.error(chalk.bold.red(
      'Error: Claude Code requires Node.js version 18 or higher.',
    ));
    process.exit(1);
  }

  // ---- 커스텀 세션 ID 설정 ----
  if (customSessionId) {
    switchSession(asSessionId(customSessionId));
  }

  // ---- UDS 메시징 서버 시작 (Mac/Linux) ----
  if (!isBareMode() || messagingSocketPath !== undefined) {
    if (feature('UDS_INBOX')) {
      const m = await import('./utils/udsMessaging.js');
      await m.startUdsMessaging(
        messagingSocketPath ?? m.getDefaultUdsSocketPath(),
        { isExplicit: messagingSocketPath !== undefined },
      );
    }
  }

  // ---- 팀메이트 모드 스냅샷 ----
  if (!isBareMode() && isAgentSwarmsEnabled()) {
    const { captureTeammateModeSnapshot } = await import(
      './utils/swarm/backends/teammateModeSnapshot.js'
    );
    captureTeammateModeSnapshot();
  }

  // ---- 터미널 백업 복원 (인터랙티브 전용) ----
  if (!getIsNonInteractiveSession()) {
    // iTerm2 + Terminal.app 설정 백업 복원 체크
    // (이전 세션에서 중단된 설정 변경 감지 및 복원)
  }

  // ---- cwd 설정 (이후 코드의 기준점) ----
  setCwd(cwd);

  // ---- 훅 설정 스냅샷 캡처 ----
  captureHooksConfigSnapshot();  // setCwd() 이후 실행 필수

  // ---- FileChanged 훅 워처 초기화 ----
  initializeFileChangedWatcher(cwd);

  // ---- 워크트리 생성 (--worktree 옵션) ----
  if (worktreeEnabled) {
    // git 저장소 검증 → 워크트리 생성 → cwd 변경 → 훅 스냅샷 갱신
  }

  // ---- 백그라운드 작업 ----
  if (!isBareMode()) {
    initSessionMemory();          // 동기 — 훅 등록, 게이트 체크는 지연
    if (feature('CONTEXT_COLLAPSE')) {
      initContextCollapse();
    }
  }
  void lockCurrentVersion();      // 현재 버전 삭제 방지 잠금

  // ---- 프리페치 ----
  if (!skipPluginPrefetch) {
    void getCommands(getProjectRoot());
  }
  void import('./utils/plugins/loadPluginHooks.js').then(m => {
    if (!skipPluginPrefetch) {
      void m.loadPluginHooks();
      m.setupPluginHookHotReload();
    }
  });

  // ---- 내부 전용 기능 (--bare가 아닌 경우) ----
  if (!isBareMode()) {
    // 커밋 어트리뷰션 훅 등록 (setImmediate로 지연)
    // 세션 파일 접근 분석 훅 등록
    // 팀 메모리 동기화 워처 시작
  }

  // ---- 분석 싱크 초기화 + tengu_started 비콘 ----
  initSinks();
  logEvent('tengu_started', {});

  // ---- API 키 헬퍼 프리페치 ----
  void prefetchApiKeyFromApiKeyHelperIfSafe(getIsNonInteractiveSession());

  // ---- 릴리스 노트 + 최근 활동 프리페치 ----
  if (!isBareMode()) {
    const { hasReleaseNotes } = await checkForReleaseNotes(/* ... */);
    if (hasReleaseNotes) {
      await getRecentActivity();
    }
  }

  // ---- 권한 모드 검증 ----
  if (permissionMode === 'bypassPermissions' || allowDangerouslySkipPermissions) {
    // root 실행 체크, 샌드박스 환경 검증, 인터넷 접근 체크
  }

  // ---- 이전 세션 통계 로깅 ----
  const projectConfig = getCurrentProjectConfig();
  if (projectConfig.lastCost !== undefined) {
    logEvent('tengu_exit', { /* 이전 세션 메트릭 */ });
  }
}
```

### 3.3 setup()과 getCommands() 병렬화

`setup()`은 주로 UDS 소켓 바인딩(~20ms)에 시간을 쓰고, `getCommands()`는 디스크 I/O가 주된 비용이므로 서로 경합하지 않는다. 이를 병렬로 실행하여 시간을 절감한다.

```typescript
// src/main.tsx (action 핸들러 내부)

// 번들된 스킬/플러그인 등록 (순수 메모리 배열 push, <1ms)
// getCommands() 시작 전에 등록해야 함 (memoize 캐시에 비어있는 리스트 방지)
initBuiltinPlugins();
initBundledSkills();

const setupPromise = setup(preSetupCwd, permissionMode, /* ... */);
const commandsPromise = worktreeEnabled ? null : getCommands(preSetupCwd);
const agentDefsPromise = worktreeEnabled ? null : getAgentDefinitionsWithOverrides(preSetupCwd);

// 에러 서프레스 (setupPromise await 중 reject 방지)
commandsPromise?.catch(() => {});
agentDefsPromise?.catch(() => {});

await setupPromise;
// setup 완료 후 commands/agents 합류
const [commands, agentDefinitionsResult] = await Promise.all([
  commandsPromise ?? getCommands(currentCwd),
  agentDefsPromise ?? getAgentDefinitionsWithOverrides(currentCwd),
]);
```

**`--worktree` 예외**: `--worktree` 사용 시 `setup()`이 `process.chdir()`를 호출하므로, commands/agents 로딩은 setup 완료 후에 시작한다.

### 3.4 인터랙티브 모드: REPL 렌더링

```mermaid
sequenceDiagram
    participant Action as Action 핸들러
    participant Ink as Ink/React
    participant Setup as 셋업 스크린
    participant REPL as REPL

    Action->>Ink: createRoot(renderOptions)
    Action->>Action: logEvent('tengu_timer', { event: 'startup' })
    Action->>Setup: showSetupScreens(root, ...)
    Note over Setup: 신뢰 대화 / 온보딩<br/>/ OAuth 로그인
    Setup-->>Action: onboardingShown
    Action->>Action: initializeTelemetryAfterTrust()
    Action->>Action: MCP 프리페치 + 세션 시작 훅 await
    Action->>REPL: launchRepl(root, appProps, replProps, renderAndRun)
    REPL->>REPL: startDeferredPrefetches()
    Note over REPL: 사용자 입력 대기 시작
```

```typescript
// src/replLauncher.tsx

export async function launchRepl(
  root: Root,
  appProps: AppWrapperProps,
  replProps: REPLProps,
  renderAndRun: (root: Root, element: React.ReactNode) => Promise<void>,
): Promise<void> {
  const { App } = await import('./components/App.js');
  const { REPL } = await import('./screens/REPL.js');
  await renderAndRun(
    root,
    <App {...appProps}>
      <REPL {...replProps} />
    </App>,
  );
}
```

### 3.5 헤드리스 모드: `runHeadless()`

`-p`/`--print` 모드에서는 Ink 렌더러 없이 직접 `print.ts`의 `runHeadless()`를 호출한다.

```typescript
// src/main.tsx (isNonInteractiveSession 분기)

// 신뢰 대화 생략 → 전체 환경 변수 즉시 적용
applyConfigEnvironmentVariables();

// 텔레메트리 초기화
initializeTelemetryAfterTrust();

// 세션 시작 훅 (비차단, MCP 연결과 병렬)
const sessionStartHooksPromise = processSessionStartHooks('startup');

// 지연 프리페치 시작
startDeferredPrefetches();

// print.ts 동적 import 후 실행
const { runHeadless } = await import('src/cli/print.js');
void runHeadless(inputPrompt, () => headlessStore.getState(), /* ... */);
```

---

## 지연 프리페치 (Deferred Prefetches)

REPL 렌더링 후(인터랙티브) 또는 `runHeadless()` 직전(헤드리스)에 실행되는 백그라운드 프리페치이다. 첫 번째 API 호출 전에 캐시를 미리 채우되, 첫 렌더링을 차단하지 않는다.

```typescript
// src/main.tsx

export function startDeferredPrefetches(): void {
  // --bare 또는 CLAUDE_CODE_EXIT_AFTER_FIRST_RENDER 시 전부 skip
  if (isEnvTruthy(process.env.CLAUDE_CODE_EXIT_AFTER_FIRST_RENDER) || isBareMode()) {
    return;
  }

  // ---- 프로세스 spawn 프리페치 (사용자가 타이핑하는 동안 실행) ----
  void initUser();                           // 사용자 정보 캐시
  void getUserContext();                     // CLAUDE.md 디렉토리 워크
  prefetchSystemContextIfSafe();             // git status/log/branch (신뢰 확인 후)
  void getRelevantTips();                    // 관련 팁 프리페치

  // ---- 클라우드 인증 프리페치 ----
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK)) {
    void prefetchAwsCredentialsAndBedRockInfoIfSafe();
  }
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX)) {
    void prefetchGcpCredentialsIfSafe();
  }

  // ---- 파일 카운트 (rg 사용) ----
  void countFilesRoundedRg(getCwd(), AbortSignal.timeout(3000), []);

  // ---- 분석 및 기능 플래그 ----
  void initializeAnalyticsGates();
  void prefetchOfficialMcpUrls();
  void refreshModelCapabilities();

  // ---- 파일 변경 감지기 ----
  void settingsChangeDetector.initialize();
  if (!isBareMode()) {
    void skillChangeDetector.initialize();
  }
}
```

### 시스템 컨텍스트 프리페치 안전 게이트

```typescript
function prefetchSystemContextIfSafe(): void {
  const isNonInteractiveSession = getIsNonInteractiveSession();

  // -p 모드: 신뢰가 암시됨, 즉시 프리페치
  if (isNonInteractiveSession) {
    void getSystemContext();
    return;
  }

  // 인터랙티브: 신뢰 대화 승인 여부 확인 후에만 프리페치
  // (git 명령이 hooks/config를 통해 임의 코드 실행 가능)
  const hasTrust = checkHasTrustDialogAccepted();
  if (hasTrust) {
    void getSystemContext();
  }
  // 신뢰 미확인 시: 프리페치 안 함 (나중에 신뢰 확인 후 실행)
}
```

---

## 피처 플래그 시스템 (`bun:bundle`)

Claude Code는 빌드 타임에 `feature()` 함수로 피처 플래그를 평가하여 **데드 코드 제거(DCE)**를 수행한다.

```typescript
import { feature } from 'bun:bundle';

// 빌드 타임에 false로 평가되면 전체 블록이 제거됨
if (feature('COORDINATOR_MODE')) {
  const coordinatorModeModule = require('./coordinator/coordinatorMode.js');
}

// 조건부 명령 등록
const voiceCommand = feature('VOICE_MODE')
  ? require('./commands/voice/index.js').default
  : null;

const bridge = feature('BRIDGE_MODE')
  ? require('./commands/bridge/index.js').default
  : null;
```

**주요 피처 플래그 목록**:

| 플래그 | 설명 |
|--------|------|
| `COORDINATOR_MODE` | 코디네이터 모드 (에이전트 위임) |
| `KAIROS` | 어시스턴트 모드 (상시 대기) |
| `BRIDGE_MODE` | 원격 제어 (모바일/웹 클라이언트) |
| `VOICE_MODE` | 음성 입력 모드 |
| `UDS_INBOX` | Unix Domain Socket 메시징 |
| `BG_SESSIONS` | 백그라운드 세션 (`claude ps/logs/attach/kill`) |
| `COMMIT_ATTRIBUTION` | 커밋 어트리뷰션 추적 |
| `TEAMMEM` | 팀 메모리 동기화 |
| `CONTEXT_COLLAPSE` | 컨텍스트 축소 최적화 |
| `DUMP_SYSTEM_PROMPT` | 시스템 프롬프트 덤프 (내부 전용) |
| `SSH_REMOTE` | SSH를 통한 원격 세션 |
| `DIRECT_CONNECT` | `cc://` URL 직접 연결 |
| `KAIROS_CHANNELS` | 채널 알림 시스템 |
| `WORKFLOW_SCRIPTS` | 워크플로우 스크립트 |
| `MCP_SKILLS` | MCP 기반 스킬 |
| `ABLATION_BASELINE` | 하네스 과학 실험 베이스라인 |

---

## Commander.js 명령 등록

`run()` 함수 내에서 Commander.js 프로그램이 생성되고 100개 이상의 옵션이 등록된다.

```typescript
// src/main.tsx (run() 함수)

const program = new CommanderCommand()
  .configureHelp(createSortedHelpConfig())
  .enablePositionalOptions();

program
  .name('claude')
  .description('Claude Code - starts an interactive session by default')
  .argument('[prompt]', 'Your prompt', String)
  .helpOption('-h, --help', 'Display help for command')
  .option('-d, --debug [filter]', 'Enable debug mode')
  .option('-p, --print', 'Print response and exit')
  .option('--bare', 'Minimal mode')
  .option('--model <model>', 'Model for the current session')
  .option('--permission-mode <mode>', 'Permission mode')
  .option('-c, --continue', 'Continue most recent conversation')
  .option('-r, --resume [value]', 'Resume by session ID')
  .option('--mcp-config <configs...>', 'Load MCP servers')
  .option('--dangerously-skip-permissions', 'Bypass all permission checks')
  // ... 100+ 옵션 ...
  .action(async (prompt, options) => {
    // Phase 3 action 핸들러 (상세 내용은 위 섹션 참조)
  });
```

**서브커맨드 등록**: `mcp`, `plugin`, `auth` 등의 서브커맨드는 별도로 등록되며, 각각 독립적인 action 핸들러를 가진다. 이들도 `preAction` 훅의 혜택을 받아 `init()` + `initSinks()`가 자동으로 실행된다.

---

## `--bare` 모드

`--bare` 플래그는 스크립팅/자동화를 위한 최소 모드이다. `CLAUDE_CODE_SIMPLE=1`을 설정하여 다음을 모두 건너뛴다:

| 건너뛰는 항목 | 이유 |
|---------------|------|
| 훅 실행 | 스크립트 호출에서 불필요 |
| LSP 서버 | 인터랙티브 전용 |
| 플러그인 동기화 | 다음 인터랙티브 세션에서 처리 |
| 커밋 어트리뷰션 | 스크립트가 코드 커밋하지 않음 |
| 자동 메모리 | CLAUDE.md 자동 탐색 불필요 |
| 백그라운드 프리페치 전부 | 사용자 타이핑 윈도우 없음 |
| 키체인 읽기 | API 키는 `ANTHROPIC_API_KEY`나 `--settings`로 제공 |
| CLAUDE.md 자동 탐색 | `--add-dir`로 명시적 제공 |
| 릴리스 노트 | 인터랙티브 UI 전용 |
| 팀 메모리 워처 | 백그라운드 작업 불필요 |

---

## 부트 타임라인 체크포인트

`profileCheckpoint()` 호출은 `CLAUDE_CODE_PROFILE_STARTUP=1` 설정 시 상세 보고서를 생성하고, 샘플링된 세션에서는 Statsig에 자동 전송된다.

```typescript
// src/utils/startupProfiler.ts

// 샘플링: 100% 내부 사용자, 0.5% 외부 사용자
const STATSIG_SAMPLE_RATE = 0.005;
const STATSIG_LOGGING_SAMPLED =
  process.env.USER_TYPE === 'ant' || Math.random() < STATSIG_SAMPLE_RATE;

// 위상별 정의 (Statsig 로깅용)
const PHASE_DEFINITIONS = {
  import_time: ['cli_entry', 'main_tsx_imports_loaded'],
  init_time:   ['init_function_start', 'init_function_end'],
  settings_time: ['eagerLoadSettings_start', 'eagerLoadSettings_end'],
  total_time:  ['cli_entry', 'main_after_run'],
} as const;
```

### 전체 체크포인트 순서표

| 순서 | 체크포인트 | 위치 | 설명 |
|------|-----------|------|------|
| 1 | `profiler_initialized` | startupProfiler.ts | 프로파일러 모듈 평가 |
| 2 | `cli_entry` | cli.tsx | CLI 진입 |
| 3 | `cli_before_main_import` | cli.tsx | main.tsx import 직전 |
| 4 | `main_tsx_entry` | main.tsx | main.tsx 모듈 평가 시작 |
| 5 | `main_tsx_imports_loaded` | main.tsx | 모든 import 완료 |
| 6 | `cli_after_main_import` | cli.tsx | main.tsx import 완료 |
| 7 | `main_function_start` | main.tsx | `main()` 함수 진입 |
| 8 | `main_warning_handler_initialized` | main.tsx | 경고 핸들러 설정 |
| 9 | `main_client_type_determined` | main.tsx | 클라이언트 타입 결정 |
| 10 | `eagerLoadSettings_start` | main.tsx | 설정 사전 로딩 시작 |
| 11 | `eagerLoadSettings_end` | main.tsx | 설정 사전 로딩 완료 |
| 12 | `main_before_run` | main.tsx | `run()` 호출 직전 |
| 13 | `run_function_start` | main.tsx | `run()` 함수 진입 |
| 14 | `run_commander_initialized` | main.tsx | Commander 프로그램 생성 |
| 15 | `preAction_start` | main.tsx | preAction 훅 시작 |
| 16 | `preAction_after_mdm` | main.tsx | MDM/키체인 await 완료 |
| 17 | `init_function_start` | init.ts | `init()` 시작 |
| 18 | `init_configs_enabled` | init.ts | 설정 시스템 활성화 |
| 19 | `init_safe_env_vars_applied` | init.ts | 안전 환경 변수 적용 |
| 20 | `init_after_graceful_shutdown` | init.ts | 종료 핸들러 등록 |
| 21 | `init_after_1p_event_logging` | init.ts | 1P 이벤트 로깅 초기화 |
| 22 | `init_after_oauth_populate` | init.ts | OAuth 정보 채우기 |
| 23 | `init_after_jetbrains_detection` | init.ts | JetBrains 감지 시작 |
| 24 | `init_after_remote_settings_check` | init.ts | 원격 설정 체크 |
| 25 | `init_network_configured` | init.ts | mTLS + 프록시 설정 완료 |
| 26 | `init_function_end` | init.ts | `init()` 완료 |
| 27 | `preAction_after_init` | main.tsx | init 이후 |
| 28 | `preAction_after_sinks` | main.tsx | 분석 싱크 초기화 |
| 29 | `preAction_after_migrations` | main.tsx | 마이그레이션 완료 |
| 30 | `preAction_after_remote_settings` | main.tsx | 원격 설정 로딩 시작 |
| 31 | `preAction_after_settings_sync` | main.tsx | 설정 동기화 시작 |
| 32 | `action_handler_start` | main.tsx | action 핸들러 진입 |
| 33 | `action_after_input_prompt` | main.tsx | 입력 프롬프트 처리 |
| 34 | `action_tools_loaded` | main.tsx | 도구 목록 로딩 |
| 35 | `action_before_setup` | main.tsx | setup() 호출 직전 |
| 36 | `setup_before_prefetch` | setup.ts | setup 프리페치 시작 |
| 37 | `setup_after_prefetch` | setup.ts | setup 프리페치 완료 |
| 38 | `action_after_setup` | main.tsx | setup() 완료 |
| 39 | `action_commands_loaded` | main.tsx | commands/agents 로딩 완료 |
| 40 | `action_mcp_configs_loaded` | main.tsx | MCP 설정 resolve |
| 41 | `action_after_plugins_init` | main.tsx | 플러그인 버전 초기화 |
| 42 | `main_after_run` | main.tsx | 전체 실행 완료 |

---

## 전체 부트 시퀀스 다이어그램

```mermaid
sequenceDiagram
    participant Process as Node/Bun 프로세스
    participant CLI as cli.tsx
    participant Main as main.tsx
    participant Init as init.ts
    participant Setup as setup.ts
    participant REPL as REPL/Print

    Process->>CLI: void main()
    CLI->>CLI: fast-path 체크 (--version 등)
    CLI->>CLI: startCapturingEarlyInput()
    CLI->>Main: import('../main.js')

    Note over Main: === Phase 1: 모듈 평가 ===
    Main->>Main: profileCheckpoint('main_tsx_entry')
    Main->>Main: startMdmRawRead() [subprocess spawn]
    Main->>Main: startKeychainPrefetch() [subprocess x2]
    Main->>Main: ~50 import 구문 평가 (~135ms)
    Main->>Main: profileCheckpoint('main_tsx_imports_loaded')

    CLI->>Main: cliMain()
    Main->>Main: main() 함수 진입
    Main->>Main: initializeWarningHandler()
    Main->>Main: eagerLoadSettings()
    Main->>Main: run()

    Note over Main: === Phase 2: preAction 훅 ===
    Main->>Main: program.hook('preAction')
    Main->>Main: await ensureMdmSettingsLoaded()
    Main->>Main: await ensureKeychainPrefetchCompleted()
    Main->>Init: await init()
    Init->>Init: enableConfigs()
    Init->>Init: applySafeConfigEnvironmentVariables()
    Init->>Init: applyExtraCACertsFromConfig()
    Init->>Init: setupGracefulShutdown()
    Init->>Init: void 1P event logging + GrowthBook
    Init->>Init: void OAuth / JetBrains / GitHub detect
    Init->>Init: configureGlobalMTLS()
    Init->>Init: configureGlobalAgents()
    Init->>Init: preconnectAnthropicApi() [HEAD request]
    Init-->>Main: init() 완료
    Main->>Main: initSinks()
    Main->>Main: runMigrations()
    Main->>Main: void loadRemoteManagedSettings()
    Main->>Main: void loadPolicyLimits()

    Note over Main: === Phase 3: Action 핸들러 ===
    Main->>Main: 옵션 파싱 + 검증
    Main->>Main: initializeToolPermissionContext()
    Main->>Main: initBuiltinPlugins() + initBundledSkills()

    par setup과 commands 병렬
        Main->>Setup: setup(cwd, ...)
        Setup->>Setup: Node.js 버전 체크
        Setup->>Setup: UDS 메시징 서버 시작
        Setup->>Setup: setCwd() + captureHooksConfigSnapshot()
        Setup->>Setup: initializeFileChangedWatcher()
        Setup->>Setup: initSinks() + logEvent('tengu_started')
    and
        Main->>Main: getCommands(preSetupCwd)
        Main->>Main: getAgentDefinitionsWithOverrides()
    end

    alt 인터랙티브 모드
        Main->>Main: createRoot()
        Main->>Main: showSetupScreens() [신뢰/온보딩]
        Main->>Main: MCP 프리페치 + 훅 await
        Main->>REPL: launchRepl()
        REPL->>REPL: startDeferredPrefetches()
        Note over REPL: initUser, getUserContext,<br/>prefetchSystemContextIfSafe,<br/>getRelevantTips, countFilesRoundedRg,<br/>AWS/GCP credential prefetch
    else 헤드리스 (-p) 모드
        Main->>Main: applyConfigEnvironmentVariables()
        Main->>Main: initializeTelemetryAfterTrust()
        Main->>Main: startDeferredPrefetches()
        Main->>REPL: runHeadless()
    end
```

---

## 요약

1. **Phase 1 (모듈 평가)**: MDM 서브프로세스와 키체인 읽기가 import 평가와 병렬 실행되어 ~135ms의 데드 타임을 활용한다.

2. **Phase 2 (preAction)**: `init()`이 메모이제이션되어 1회만 실행되며, 설정 시스템 활성화 → TLS/프록시 구성 → API 프리커넥트 → 마이그레이션 → 원격 설정 로딩 순으로 진행된다. `--help` 출력 시에는 전혀 실행되지 않는다.

3. **Phase 3 (Action)**: `setup()`과 `getCommands()`가 병렬 실행된 후, 인터랙티브 모드에서는 Ink 기반 신뢰 대화와 REPL이, 헤드리스 모드에서는 `runHeadless()`가 실행된다. REPL 렌더링 후에 지연 프리페치가 시작되어 사용자가 타이핑하는 동안 캐시를 채운다.

4. **`--bare` 모드**: 훅, LSP, 플러그인 동기화, 백그라운드 프리페치를 모두 건너뛰어 최소한의 오버헤드로 스크립팅을 지원한다.
