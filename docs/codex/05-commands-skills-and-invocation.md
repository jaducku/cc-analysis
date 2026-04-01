# Commands, Skills, And Invocation

## 이 문서가 답하는 질문

- builtin command와 prompt command는 어떻게 다른가?
- skill, bundled skill, plugin skill, dynamic skill은 어떻게 합쳐지는가?
- 모델이 직접 invoke 가능한 command 집합은 어떻게 계산되는가?

## 핵심 결론

이 프로젝트에서 `command`는 단일 종류가 아니다. [src/types/command.ts](/Users/zpro/02_dev/02_oss/my-cc/src/types/command.ts)는 command를 크게 세 종류로 나눈다.

- `prompt`
- `local`
- `local-jsx`

이 중 Agent OS 관점에서 가장 중요한 것은 `prompt command`다. skill, plugin skill, MCP prompt, workflow command 상당수가 결국 이 타입으로 수렴한다. 즉 이 프로젝트의 "명령 시스템"은 단순 slash command 모음이 아니라, 로컬 UI 명령과 모델 확장용 프롬프트 단위를 함께 담는 invocation plane이다.

## 관련 핵심 파일

- [src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts)
- [src/types/command.ts](/Users/zpro/02_dev/02_oss/my-cc/src/types/command.ts)
- [src/skills/loadSkillsDir.ts](/Users/zpro/02_dev/02_oss/my-cc/src/skills/loadSkillsDir.ts)
- [src/skills/bundledSkills.ts](/Users/zpro/02_dev/02_oss/my-cc/src/skills/bundledSkills.ts)
- [src/plugins/builtinPlugins.ts](/Users/zpro/02_dev/02_oss/my-cc/src/plugins/builtinPlugins.ts)
- [src/utils/plugins/loadPluginCommands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/plugins/loadPluginCommands.ts)
- [src/utils/processUserInput/processUserInput.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/processUserInput/processUserInput.ts)
- [src/utils/processUserInput/processSlashCommand.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/utils/processUserInput/processSlashCommand.tsx)

## 1. Command는 세 가지 실행 모델을 가진다

[src/types/command.ts](/Users/zpro/02_dev/02_oss/my-cc/src/types/command.ts)를 기준으로 보면:

- `prompt`
  텍스트/콘텐츠 블록을 만들어 모델 컨텍스트에 주입한다.
- `local`
  로컬 코드가 즉시 실행되고 텍스트 결과를 돌려준다.
- `local-jsx`
  Ink/React UI를 띄우는 대화형 명령이다.

해석:
`/command`라는 동일한 표면 아래에 "모델에게 지시를 확장하는 명령"과 "로컬 UI/로직을 실행하는 명령"이 공존한다.

## 2. builtin registry도 정적 상수가 아니라 지연 조립된다

[src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts)의 `COMMANDS()`는 함수로 선언되어 있다. 이유는 명확하다.

- config를 module init 시점이 아니라 runtime에 읽기 위해
- feature flag와 auth 상태를 호출 시점에 반영하기 위해
- 무거운 커맨드를 lazy shim으로 미루기 위해

또한 `INTERNAL_ONLY_COMMANDS`와 feature-gated `require(...)`가 섞여 있어, builtin command 집합 자체도 빌드 모드와 feature flag의 함수다.

## 3. getCommands()는 단일 디렉터리를 읽지 않고 다중 소스를 합친다

[src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts)의 `loadAllCommands(cwd)`는 아래 순서로 command를 합친다.

1. bundled skills
2. enabled built-in plugin skills
3. skill dir commands
4. workflow commands
5. plugin commands
6. plugin skills
7. builtin commands

그 다음 `getCommands(cwd)`가:

- availability 필터
- `isEnabled()` 필터
- dynamic skill 삽입

을 적용해 최종 결과를 만든다.

중요한 점:
dynamic skill은 단순 append가 아니라 "plugin/skill 계층 뒤, builtin command 앞"에 삽입된다. 즉 이 코드는 builtin command를 확장 surface보다 더 안쪽 계층으로 취급한다.

## 4. skill source는 여러 종류지만 최종 shape는 거의 같다

이 코드베이스에서 skill은 로딩 경로별로 나뉜다.

- `loadedFrom: 'skills'`
  `.claude/skills`와 유사한 디렉터리에서 읽은 skill
- `loadedFrom: 'commands_DEPRECATED'`
  레거시 `/commands/` 기반 markdown
- `loadedFrom: 'bundled'`
  바이너리에 내장되어 startup 시 등록된 skill
- `loadedFrom: 'plugin'`
  plugin이 제공한 skill
- `loadedFrom: 'mcp'`
  MCP resource에서 유도된 skill

하지만 대부분은 결국 `PromptCommand`로 환원된다. 즉 source는 다양하지만 invocation contract는 거의 하나다.

## 5. createSkillCommand는 markdown/frontmatter를 실행 의미론으로 바꾼다

[src/skills/loadSkillsDir.ts](/Users/zpro/02_dev/02_oss/my-cc/src/skills/loadSkillsDir.ts)의 `parseSkillFrontmatterFields(...)`와 `createSkillCommand(...)`를 보면, skill markdown는 단순 문서가 아니다.

frontmatter는 아래 의미를 만든다.

- `allowed-tools`
- `arguments`
- `when_to_use`
- `model`
- `effort`
- `disable-model-invocation`
- `user-invocable`
- `hooks`
- `context: fork`
- `agent`
- `paths`

특히 `getPromptForCommand(...)`는 런타임에 다음을 수행한다.

- base directory prefix 주입
- 인자 치환
- `${CLAUDE_SKILL_DIR}` / `${CLAUDE_SESSION_ID}` 치환
- inline shell execution
- `allowedTools`를 permission context에 임시 주입

즉 skill은 "설명 텍스트"가 아니라, frontmatter와 runtime substitution을 거쳐 동작하는 executable prompt template이다.

## 6. plugin command도 사실상 같은 prompt command contract를 쓴다

[src/utils/plugins/loadPluginCommands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/plugins/loadPluginCommands.ts)의 `createPluginCommand(...)`는 skill loader와 매우 비슷한 일을 한다.

- markdown/frontmatter 파싱
- `allowedTools`, `model`, `effort`, `disableModelInvocation`, `userInvocable` 반영
- `${CLAUDE_PLUGIN_ROOT}`, `${CLAUDE_PLUGIN_DATA}`, `${user_config.X}` 치환
- skill mode일 때 `${CLAUDE_SKILL_DIR}` 치환
- prompt 본문 안의 shell execution 수행

해석:
plugin command와 local skill은 source만 다를 뿐, 모델 입장에서는 거의 동일한 invocation primitive다.

## 7. MCP skill만은 신뢰 경계 때문에 별도 취급된다

[src/skills/loadSkillsDir.ts](/Users/zpro/02_dev/02_oss/my-cc/src/skills/loadSkillsDir.ts)의 `createSkillCommand(...)`에는 중요한 예외가 있다.

- `loadedFrom !== 'mcp'`일 때만 inline shell execution 허용

즉 MCP skill은 remote/untrusted source로 간주되며, 로컬 skill과 같은 prompt shape를 쓰더라도 execution privilege는 낮다.

## 8. dynamic skill은 세션 중에 늦게 등장할 수 있다

[src/skills/loadSkillsDir.ts](/Users/zpro/02_dev/02_oss/my-cc/src/skills/loadSkillsDir.ts)의 dynamic skill 계층은 정적 로딩과 별개다.

- `addSkillDirectories(...)`
  파일 작업 중 발견된 skill dir를 세션 중 로드
- `activateConditionalSkillsForPaths(...)`
  `paths` frontmatter가 특정 파일 경로와 매치될 때 skill 활성화
- `getDynamicSkills()`
  현재 세션에서 새로 활성화된 skill projection

이 계층 때문에 skill 집합은 startup 시점에 닫히지 않는다.

## 9. SkillTool용 projection과 slash-command용 projection은 다르다

[src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts)는 command 집합을 그대로 재사용하지 않고, 목적별 projection을 만든다.

### `getSkillToolCommands(cwd)`

모델이 `SkillTool`을 통해 invoke할 수 있는 prompt commands를 모은다.

- `type === 'prompt'`
- `disableModelInvocation !== true`
- `source !== 'builtin'`
- 설명 또는 `whenToUse`가 충분한 항목만 노출

즉 "모델 호출 가능 capability 목록"이다.

### `getSlashCommandToolSkills(cwd)`

system init이나 skill 목록 UI에 가까운 projection이다.

- `loadedFrom === 'skills' | 'plugin' | 'bundled'`
- 또는 `disableModelInvocation`인 항목

즉 모든 prompt command가 아니라 "specialized skill surface"를 따로 뽑아낸다.

### `getMcpSkillCommands(mcpCommands)`

MCP에서 온 command 중 `loadedFrom === 'mcp'`인 model-invocable prompt만 따로 뽑는다.

해석:
이 프로젝트에서 "skill"은 단일 타입이 아니라, 어떤 화면/툴/초기화 메시지에 보여줄지를 기준으로 여러 번 projection된다.

## 10. 실제 invocation은 processUserInput -> processSlashCommand에서 갈라진다

[src/utils/processUserInput/processUserInput.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/processUserInput/processUserInput.ts)는 slash command 여부를 판별한 뒤 [src/utils/processUserInput/processSlashCommand.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/utils/processUserInput/processSlashCommand.tsx)로 넘긴다.

여기서 실제 분기는 command type 기준이다.

- `local-jsx`
  UI를 띄우고 `onDone` callback으로 결과를 회수
- `local`
  로컬 함수를 실행하고 stdout/stderr 성격의 메시지로 환원
- `prompt`
  command prompt를 user/attachment message로 바꿔 query loop로 보냄

또한 `prompt` command는 `context === 'fork'`일 경우 sub-agent로 실행될 수 있다. 즉 slash command는 단순 문자열 치환이 아니라, 필요하면 독립 agent execution까지 트리거한다.

## 11. userInvocable과 disableModelInvocation은 서로 다른 축이다

두 플래그는 자주 같이 언급되지만 의미가 다르다.

- `userInvocable === false`
  사용자가 `/skill`로 직접 호출할 수 없다
- `disableModelInvocation === true`
  모델이 SkillTool 같은 경로로 자동 호출하지 못한다

따라서 어떤 skill은:

- 사용자만 호출 가능할 수도 있고
- 모델만 호출 가능할 수도 있고
- 둘 다 가능할 수도 있다

이 차이를 이해하지 못하면 slash command surface와 model capability surface를 혼동하게 된다.

## 12. 요약

이 프로젝트의 command/skill 시스템은 이렇게 정리하는 편이 맞다.

- `Command`는 `prompt/local/local-jsx`의 공통 실행 인터페이스다.
- skill은 별도 타입이 아니라, 주로 `prompt command`의 특정 source/metadata 조합이다.
- `getCommands()`는 builtin, workflow, skill dir, plugin, dynamic skill을 합치는 assembler다.
- `createSkillCommand()`와 `createPluginCommand()`가 markdown를 실행 가능한 prompt unit으로 바꾼다.
- projection마다 노출 집합이 다르므로 "어떤 skill이 있나?"는 항상 surface를 같이 말해야 한다.
