# Context, Memory, And Prompt Construction

## 이 문서가 답하는 질문

- git 상태, `CLAUDE.md`, 메모리 파일은 어떤 방식으로 컨텍스트가 되는가?
- system prompt와 append prompt는 어떤 우선순위를 가지는가?
- coordinator/agent/proactive 모드가 시스템 프롬프트를 어떻게 바꾸는가?

## 핵심 결론

이 프로젝트의 prompt construction은 한 함수에서 끝나지 않는다. 최소 네 층이 있다.

1. 기본 system prompt 조립
2. 세션 캐시형 user/system context 수집
3. mode-aware effective system prompt 선택
4. 턴별 attachment와 memory 주입

즉 "프롬프트"는 하나의 문자열이 아니라, 캐시 가능한 prefix와 턴별로 달라지는 주변 컨텍스트가 분리된 구조다.

## 관련 핵심 파일

- [src/context.ts](/Users/zpro/02_dev/02_oss/my-cc/src/context.ts)
- [src/utils/queryContext.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/queryContext.ts)
- [src/utils/systemPrompt.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/systemPrompt.ts)
- [src/constants/prompts.ts](/Users/zpro/02_dev/02_oss/my-cc/src/constants/prompts.ts)
- [src/utils/api.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/api.ts)
- [src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)
- [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts)
- [src/utils/attachments.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/attachments.ts)
- [src/memdir/memdir.ts](/Users/zpro/02_dev/02_oss/my-cc/src/memdir/memdir.ts)

## 1. context.ts는 세션 캐시형 prefix context를 만든다

[src/context.ts](/Users/zpro/02_dev/02_oss/my-cc/src/context.ts)는 두 종류의 컨텍스트를 memoize한다.

- `getSystemContext()`
  git status snapshot, branch, recent commits, cache breaker injection
- `getUserContext()`
  `CLAUDE.md` 계열 메모리와 현재 날짜

중요한 점:

- 둘 다 "대화 동안 캐시"되는 prefix context다
- `getUserContext()`는 `CLAUDE_CODE_DISABLE_CLAUDE_MDS`, `--bare`, `--add-dir`을 반영한다
- `getSystemContext()`는 git status를 매 턴 다시 읽지 않는다

해석:
이 계층은 "현재 턴에 무슨 말을 했는가"가 아니라 "이 세션이 어떤 환경 위에서 시작됐는가"를 담는다.

## 2. 기본 system prompt는 constants/prompts.ts에서 조립된다

[src/constants/prompts.ts](/Users/zpro/02_dev/02_oss/my-cc/src/constants/prompts.ts)의 `getSystemPrompt(...)`는 거대한 단일 문자열이 아니라 섹션 배열을 만든다.

대표 섹션은 다음과 같다.

- intro / system / doing tasks / actions
- tools usage
- tone and style
- environment info
- language / output style
- memory prompt
- MCP instructions
- scratchpad / function-result-clearing / summarize-tool-results

이 함수는 다음 입력에 의해 달라진다.

- 현재 tool pool
- main model
- 추가 working directories
- 연결된 MCP clients
- settings의 language / output style
- proactive/kairos feature state

즉 기본 system prompt도 정적 상수가 아니라 capability-aware prompt assembler다.

## 3. system prompt는 캐시 경계를 의식하고 설계돼 있다

[src/constants/prompts.ts](/Users/zpro/02_dev/02_oss/my-cc/src/constants/prompts.ts)의 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY`와 [src/utils/api.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/api.ts)의 `splitSysPromptPrefix(...)`는 중요한 설계 의도를 보여준다.

- boundary 이전 블록은 `global` cache scope 가능
- boundary 이후 블록은 session/dynamic content로 취급
- MCP instructions처럼 변동이 잦은 항목은 dynamic 쪽으로 밀어낸다

해석:
이 프로젝트는 프롬프트를 "정확한 지시문"으로만 보지 않고, API cache hit를 관리해야 하는 runtime asset으로 취급한다.

## 4. buildEffectiveSystemPrompt가 최종 우선순위를 정한다

[src/utils/systemPrompt.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/systemPrompt.ts)의 `buildEffectiveSystemPrompt(...)`는 최종 선택 우선순위를 가진다.

1. `overrideSystemPrompt`
2. coordinator mode system prompt
3. main-thread agent system prompt
4. `customSystemPrompt`
5. default system prompt
6. `appendSystemPrompt`는 끝에 항상 추가

세부 규칙도 있다.

- proactive mode에서는 agent prompt가 default를 대체하지 않고 append된다
- built-in agent는 `toolUseContext`를 받는 system prompt generator를 쓸 수 있다
- coordinator mode는 일반 default prompt를 통째로 바꾼다

즉 "system prompt"는 한 변수로 끝나는 게 아니라, 운영 모드에 따라 계층적으로 선택된다.

## 5. QueryEngine과 REPL은 prompt parts를 조금 다르게 조립한다

[src/utils/queryContext.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/queryContext.ts)의 `fetchSystemPromptParts(...)`는 다음 세 조각을 반환한다.

- `defaultSystemPrompt`
- `userContext`
- `systemContext`

[src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts)는 이 결과 위에:

- coordinator user context
- memory mechanics prompt
- appendSystemPrompt

를 얹어서 headless용 최종 prompt를 만든다.

여기에는 중요한 nuance가 있다.

- headless `QueryEngine`은 `customSystemPrompt`가 주어지면 `getSystemPrompt()`와 `getSystemContext()`를 건너뛴다
- interactive REPL 경로는 `getSystemContext()`를 계속 가져오고, 나중에 `buildEffectiveSystemPrompt()`에서 prompt body만 교체한다

즉 custom prompt 처리조차 interactive/headless에서 완전히 동일하지 않다.

## 6. query()는 prefix context를 API 직전에 합친다

[src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)는 query loop 내부에서 [src/utils/api.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/api.ts)의 두 함수를 사용한다.

- `prependUserContext(messages, userContext)`
- `appendSystemContext(systemPrompt, systemContext)`

구조는 다음과 같다.

- userContext는 `isMeta` user message로 transcript 앞쪽에 prepend
- systemContext는 systemPrompt 배열 뒤에 text block으로 append

즉 user/system context는 둘 다 prefix지만, API에 실리는 모양은 서로 다르다.

## 7. attachment는 prefix 바깥의 턴별 context layer다

[src/utils/attachments.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/attachments.ts)는 baseline context와 별개로, 현재 턴에만 필요한 주변 정보를 attachment message로 만든다.

대표 예시는 다음과 같다.

- at-mention 파일/디렉터리
- IDE selection / opened file
- MCP resource mention
- agent mention
- queued command / task notification
- auto mode / date change / output style attachment
- deferred tools delta
- MCP instructions delta

해석:
이 프로젝트는 모든 컨텍스트를 system prompt에 우겨 넣지 않는다. prefix cache를 깨지 않기 위해, 변동성이 높은 정보는 attachment layer로 분리한다.

## 8. 메모리도 한 종류가 아니다

### `CLAUDE.md` 계열 메모리

[src/context.ts](/Users/zpro/02_dev/02_oss/my-cc/src/context.ts)의 `getUserContext()`가 세션 prefix로 넣는다.

### typed memory / `MEMORY.md`

[src/memdir/memdir.ts](/Users/zpro/02_dev/02_oss/my-cc/src/memdir/memdir.ts)의 `loadMemoryPrompt()`와 관련 로직이 담당한다.

- memory directory 사용 규칙을 system prompt에 넣음
- `MEMORY.md` entrypoint는 line/byte cap으로 잘라 넣음
- memory directory 존재 보장을 위한 side effect도 포함

### relevant memory surfacing

[src/utils/attachments.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/attachments.ts)의 `startRelevantMemoryPrefetch(...)`와 `filterDuplicateMemoryAttachments(...)`는 최근 user prompt를 보고 관련 메모리를 비동기 prefetch한 뒤 attachment로 넣는다.

즉 메모리는:

- 세션 시작 시 항상 붙는 baseline memory
- 작업 중 관련성에 따라 늦게 붙는 surfaced memory

의 두 층으로 운영된다.

## 9. nested memory attachment는 파일 경로 기반으로 늦게 주입된다

[src/utils/attachments.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/attachments.ts)의 `getNestedMemoryAttachmentsForFile(...)`는 파일 경로를 따라 조건부 memory rule을 찾는다.

처리 순서는 다음과 같다.

1. managed/user conditional rules
2. CWD에서 target까지의 nested directories
3. root에서 CWD까지의 conditional rules

그리고 이미 읽은 memory는 `loadedNestedMemoryPaths`와 `readFileState`로 dedupe한다.

해석:
메모리 시스템은 단순 전역 문서 로딩이 아니라, 파일 접근 자체를 trigger로 삼는 path-sensitive instruction system이다.

## 10. MCP instructions도 prefix에서 attachment로 이동할 수 있다

[src/constants/prompts.ts](/Users/zpro/02_dev/02_oss/my-cc/src/constants/prompts.ts)는 `isMcpInstructionsDeltaEnabled()`가 꺼져 있으면 MCP server instructions를 system prompt에 넣는다. 반대로 켜져 있으면 [src/utils/attachments.ts](/Users/zpro/02_dev/02_oss/my-cc/src/utils/attachments.ts)의 `getMcpInstructionsDeltaAttachment(...)`가 턴별 delta attachment로 처리한다.

이 설계는 late MCP connect가 prompt cache를 깨는 문제를 줄이기 위한 것이다.

## 11. 요약

이 코드베이스의 context/prompt 계층은 아래처럼 보는 것이 정확하다.

- `context.ts`: 세션 캐시형 user/system context
- `constants/prompts.ts`: capability-aware default system prompt assembler
- `systemPrompt.ts`: mode-aware effective prompt selector
- `query.ts` / `utils/api.ts`: API 직전 prefix 결합
- `attachments.ts`: 턴별 동적 context 주입
- `memdir.ts`: typed memory 운영 규칙과 memory prompt

즉 프롬프트는 하나의 문자열이 아니라, 캐시 가능한 prefix와 지연 주입되는 context attachments의 조합이다.
