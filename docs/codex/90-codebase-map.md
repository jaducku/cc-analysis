# Codebase Map

## 범위

- 이 맵은 `src/`만 기준으로 만든다.
- 수치는 현재 `rg --files src` 결과를 바탕으로 한 대략적 분포다.

## 상위 디렉터리 체감 비중

대략 아래 순서로 무게가 크다.

- `utils/` 약 564개 파일
- `components/` 약 389개 파일
- `commands/` 약 207개 파일
- `tools/` 약 184개 파일
- `services/` 약 130개 파일
- `hooks/` 약 104개 파일
- `ink/` 약 96개 파일

해석:
이 프로젝트는 특정 "도메인 폴더" 하나가 중심이 아니라, 얇은 핵심 위에 많은 보조 계층이 둘러싼 구조다.

## 읽기 우선순위 기준

### 1. 진입점과 오케스트레이터

- [src/entrypoints/cli.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/entrypoints/cli.tsx)
- [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)
- [src/interactiveHelpers.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/interactiveHelpers.tsx)
- [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)

### 2. 대화 커널

- [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts)
- [src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)

### 3. capability registry

- [src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts)
- [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)
- [src/Tool.ts](/Users/zpro/02_dev/02_oss/my-cc/src/Tool.ts)

### 4. 정책과 컨텍스트

- [src/context.ts](/Users/zpro/02_dev/02_oss/my-cc/src/context.ts)
- `src/utils/permissions/`
- `src/hooks/toolPermission/`

### 5. 확장 표면

- `src/services/mcp/`
- `src/utils/plugins/`
- `src/skills/`
- `src/bridge/`
- `src/remote/`

## 폴더를 이렇게 읽으면 좋다

### `commands/`

사용자가 `/`로 직접 호출하는 기능들이다. 하지만 실제 등록과 조합은 [src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts)에서 이루어진다.

### `tools/`

모델이 호출하는 built-in tool 구현들이다. 실제 노출 집합은 [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)에서 permission/mode 조건까지 반영해 계산된다.

### `services/`

외부 API, MCP, compact, analytics, oauth, LSP 같은 infra/service 계층이다. "비즈니스 로직"보다 운영 시스템이 많이 들어 있다.

### `hooks/`

React hook도 있지만, 단순 UI 편의보다 세션/권한/IDE/MCP/notification orchestration 성격의 훅이 많다.

### `components/`

UI 컴포넌트 집합이다. 다만 permission request, prompt input, messages 등 핵심 상호작용 부품이 여기에 모여 있어 단순 presentational layer라고 보기 어렵다.

### `ink/`

이 프로젝트가 직접 관리하는 터미널 렌더링/이벤트/레이아웃 기반 계층으로 보인다. 일반적인 라이브러리 wrapper 이상이다.

## feature flag 분포에서 보이는 것

관찰된 빈도가 큰 플래그는 다음과 같다.

- `KAIROS`
- `TRANSCRIPT_CLASSIFIER`
- `TEAMMEM`
- `VOICE_MODE`
- `BASH_CLASSIFIER`
- `PROACTIVE`
- `COORDINATOR_MODE`
- `BRIDGE_MODE`

해석:
이 코드베이스는 하나의 제품이라기보다 여러 운영 모드가 겹쳐 있는 platform codebase에 가깝다.

## 실전 읽기 경로

추천 경로는 아래다.

1. `entrypoints/cli.tsx`
2. `main.tsx`
3. `interactiveHelpers.tsx`
4. `screens/REPL.tsx`
5. `query.ts`
6. `services/tools/*`
7. `commands.ts` / `tools.ts`
8. `context.ts` / permissions / MCP / plugins

이 순서는 "무엇이 먼저 실행되는가"를 기준으로 한 것이다.

