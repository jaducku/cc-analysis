# MCP, Plugins, And Extension Model

## 이 문서가 답하는 질문

- MCP와 plugin은 어떤 수준에서 같은 확장 모델인가?
- built-in capability와 external capability는 어디서 합쳐지는가?
- interactive와 headless에서 MCP 연결 전략은 어떻게 다른가?

## 핵심 결론

이 프로젝트에서 plugin과 MCP는 경쟁하는 두 확장 시스템이 아니다. 둘은 역할이 다르다.

- plugin은 배포/구성 단위다
- MCP는 런타임 capability 공급 프로토콜이다

plugin은 commands, skills, hooks, agents, MCP server config를 묶어 공급할 수 있고, MCP는 실제 연결 후 tools, prompts, resources, skills를 공급한다. 둘은 결국 `commands`, `tools`, `resources`, `clients` 레벨에서 합류한다.

## 관련 핵심 파일

- [src/services/mcp/client.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/mcp/client.ts)
- [src/services/mcp/config.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/mcp/config.ts)
- [src/services/mcp/useManageMCPConnections.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/mcp/useManageMCPConnections.ts)
- [src/utils/plugins/pluginLoader.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/plugins/pluginLoader.ts)
- [src/utils/plugins/loadPluginCommands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/plugins/loadPluginCommands.ts)
- [src/utils/plugins/mcpPluginIntegration.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/plugins/mcpPluginIntegration.ts)
- [src/plugins/builtinPlugins.ts](/Users/zpro/02_dev/02_oss/my-cc/src/plugins/builtinPlugins.ts)
- [src/plugins/bundled/index.ts](/Users/zpro/02_dev/02_oss/my-cc/src/plugins/bundled/index.ts)
- [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)
- [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)
- [src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts)
- [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)

## 1. 확장 단위는 최소 네 종류가 있다

소스 기준으로 보면 확장 surface는 다음처럼 나뉜다.

- bundled skills
  바이너리에 내장되어 startup 시 등록
- built-in plugins
  `/plugin`에서 enable/disable 가능한 내장 plugin registry
- external/session plugins
  marketplace나 inline plugin dir에서 로드
- MCP servers
  런타임 연결 후 tools/prompts/resources를 제공

중요한 점:
이들은 서로 배타적이지 않다. 예를 들어 plugin은 자기 안에 MCP server config를 넣어 다시 MCP capability를 공급할 수 있다.

## 2. bundled skill과 built-in plugin은 같은 것이 아니다

[src/skills/bundled/index.ts](/Users/zpro/02_dev/02_oss/my-cc/src/skills/bundled/index.ts)는 startup 시 `registerBundledSkill(...)`를 호출해 내장 skill을 등록한다.

반면 [src/plugins/bundled/index.ts](/Users/zpro/02_dev/02_oss/my-cc/src/plugins/bundled/index.ts)는 built-in plugin registry 초기화용 scaffold다.

현재 체크한 소스 기준으로는:

- bundled skill은 다수 등록됨
- built-in plugin registry는 존재하지만 실제 등록된 built-in plugin은 없다

즉 "내장 기능"도 두 단계로 나뉜다.

- 항상 포함되는 내장 skill
- 사용자 토글이 가능한 내장 plugin

## 3. plugin은 파일 묶음이 아니라 capability bundle이다

[src/utils/plugins/pluginLoader.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/plugins/pluginLoader.ts)는 plugin을 다음 요소를 가진 번들로 취급한다.

- manifest
- commands
- skills
- hooks
- agents
- MCP servers

발견 우선순위는 대략 다음과 같다.

1. marketplace-based plugins
2. session-only / inline plugins

즉 plugin은 "slash command 추가"에 그치지 않고, 여러 capability plane을 동시에 확장할 수 있는 배포 단위다.

## 4. plugin command/skill은 markdown를 Command로 변환한다

[src/utils/plugins/loadPluginCommands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/plugins/loadPluginCommands.ts)는 plugin 내부 markdown를 읽어 `Command`로 바꾼다.

- `commands/` 아래 파일은 plugin command
- `skills/` 아래 `SKILL.md`는 plugin skill
- inline metadata/content도 command로 변환 가능

즉 plugin이 공급하는 첫 번째 extension surface는 command plane이다.

## 5. plugin은 MCP server도 공급할 수 있다

[src/utils/plugins/mcpPluginIntegration.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/plugins/mcpPluginIntegration.ts)의 `loadPluginMcpServers(...)`는 plugin manifest 안의 MCP 정의를 해석한다.

지원 범주는 다음과 같다.

- `.mcp.json`
- manifest의 inline MCP config
- 외부 JSON 파일 경로
- MCPB package

그리고 `getPluginMcpServers(...)`는:

- plugin enable 상태 확인
- user config 치환
- env var 확장
- plugin scope 부여

를 거쳐 최종 MCP server config record를 만든다.

해석:
plugin은 자신이 직접 tool을 구현하지 않아도, MCP server를 번들링해 런타임 capability를 간접 공급할 수 있다.

## 6. MCP config merge는 services/mcp/config.ts가 담당한다

[src/services/mcp/config.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/mcp/config.ts)의 `getClaudeCodeMcpConfigs()`와 `getAllMcpConfigs()`가 실제 합류 지점이다.

주요 역할은 다음과 같다.

- enterprise/user/project/local/plugin/claude.ai scope merge
- allowlist/denylist policy 적용
- disabled server 제외
- plugin MCP와 수동 MCP의 content-based dedupe
- claude.ai connector와 manual/plugin server의 dedupe

중요한 precedence는 대략 이렇다.

- enterprise config가 있으면 사실상 독점
- 일반 경로에서는 `plugin < user < project < local`
- claude.ai connectors는 별도 fetch 후 가장 낮은 우선순위로 병합

즉 확장 모델은 "누가 먼저 등록했나"보다 "어느 scope에서 왔나"가 더 중요하다.

## 7. MCP client.ts는 연결된 server를 capability로 변환한다

[src/services/mcp/client.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/mcp/client.ts)는 연결 그 자체보다 "연결 결과를 로컬 capability model로 투영"하는 곳이다.

연결 후 가져오는 것은 다음과 같다.

- `tools/list` -> `Tool[]`
- `prompts/list` -> `Command[]`
- `resources/list` -> `ServerResource[]`
- `skill://` resource 기반 MCP skills

그리고 이를:

- `MCPTool`
- MCP prompt command
- `ListMcpResourcesTool` / `ReadMcpResourceTool`
- auth tool

같은 로컬 타입으로 변환한다.

해석:
MCP는 외부 프로토콜이지만, 런타임에 들어오면 결국 이 프로젝트의 자체 `Tool`/`Command`/`Resource` 모델로 번역된다.

## 8. MCP tool과 MCP prompt는 서로 다른 확장 surface다

[src/services/mcp/client.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/mcp/client.ts)를 보면 같은 MCP server에서도 여러 종류의 capability가 나온다.

- tool -> `Tool`
- prompt -> `Command`
- resource -> resource list + read-resource tool
- skill resource -> additional prompt command

즉 MCP는 "tool protocol"이 아니라, 이 프로젝트 입장에서는 commands/tools/resources를 동시에 공급하는 multi-surface extension protocol이다.

## 9. interactive는 incremental MCP, headless는 turn-1 availability를 우선한다

### interactive REPL

[src/services/mcp/useManageMCPConnections.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/mcp/useManageMCPConnections.ts)는 서버별 상태를 비동기적으로 AppState에 밀어 넣는다.

- pending -> connected/failed/needs-auth 상태 전이
- per-server tool/command/resource 업데이트
- reconnect와 notification 처리
- batched state flush

[src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)는 이 `mcp` store를 `useMergedTools()` / `useMergedCommands()`로 읽어 capability plane을 재계산한다. 다만 실제 구조는 한 겹 더 있다.

- startup prefetch 결과는 `initialTools`, `initialMcpClients` prop으로 먼저 들어온다
- render 이후에는 `appState.mcp.tools`, `appState.mcp.clients`가 live state로 갱신된다
- turn 직전 `getToolUseContext()`는 render 시점 closure 대신 `store.getState()`를 다시 읽어 fresh tool pool과 fresh client set을 재구성한다

즉 interactive는 "REPL을 먼저 띄우고 MCP는 나중에 붙는다"는 전략이다.

### headless / print / SDK

[src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)는 print-mode 경로에서 `getMcpToolsCommandsAndResources(...)`를 호출해 headless store를 먼저 채운다.

- regular MCP는 await
- claude.ai connectors는 bounded wait
- 각 서버 결과를 `headlessStore.mcp`에 incremental push

그리고 [src/cli/print.ts](/Users/zpro/02_dev/02_oss/my-cc/src/cli/print.ts)의 `buildAllTools(...)`는 `appState.mcp.tools` 외에도 `sdkTools`, `dynamicMcpState.tools`를 합쳐 headless host 전용 최종 tool pool을 만든다.

즉 headless는 "첫 턴에 MCP capability가 보이도록 가능한 한 미리 연결한다"는 전략에 더 가깝다.

## 10. 최종 합류 지점은 commands/tools/resources projection이다

확장 요소가 실제 사용자/모델에게 보이는 지점은 셋이다.

- command plane
  [src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts), [src/hooks/useMergedCommands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useMergedCommands.ts)
- tool plane
  [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts), [src/hooks/useMergedTools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/hooks/useMergedTools.ts)
- resource/attachment plane
  [src/services/mcp/client.ts](/Users/zpro/02_dev/02_oss/my-cc/src/services/mcp/client.ts), [src/utils/attachments.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/attachments.ts)

따라서 plugin과 MCP의 차이는 "둘 중 어느 것이 더 확장 시스템인가"가 아니라, 어느 plane에서 capability를 공급하느냐의 차이다.

## 11. 요약

이 코드베이스의 확장 모델은 다음처럼 정리할 수 있다.

- plugin은 배포 단위이고, commands/skills/hooks/agents/MCP config를 묶는다.
- MCP는 런타임 capability 공급자이고, tools/prompts/resources/skills를 제공한다.
- `services/mcp/config.ts`가 policy와 precedence를 반영해 MCP 구성을 합친다.
- `services/mcp/client.ts`가 외부 capability를 내부 `Tool`/`Command`/`Resource` 모델로 번역한다.
- interactive는 async incremental connection, headless는 turn-1 capability availability를 우선한다.

즉 Agent OS 관점에서 plugin은 package manager 쪽에 가깝고, MCP는 device driver / external service adapter 쪽에 가깝다.
