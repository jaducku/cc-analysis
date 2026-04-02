# Codex 분석 인덱스

## 범위

- 이 문서는 [README.md](/Users/zpro/02_dev/02_oss/my-cc/README.md)와 `src/`만을 근거로 작성한다.
- 기존 `docs/` 아래의 다른 분석 문서는 근거로 사용하지 않는다.
- 추론이 들어가는 부분은 "해석" 또는 "가설"로 표시한다.

## 작업 가설

현재 코드베이스는 단순한 CLI보다 `stateful conversation kernel + capability registry + policy layer + extension surfaces`를 가진 "Agent OS"로 보는 편이 더 정확하다.

즉, 핵심 질문은 "어떤 기능이 있나?"보다 아래에 가깝다.

- 한 세션은 어떻게 부트되는가
- 한 턴은 어떻게 해석되고 실행되는가
- 명령, 스킬, 툴, MCP가 어떤 방식으로 조합되는가
- 권한과 정책은 어디서 실제로 강제되는가
- REPL/UI와 엔진의 경계는 어디인가

## 현재 상태

- [README.md](/Users/zpro/02_dev/02_oss/my-cc/README.md)와 `src/`만을 근거로 한 1차 순차 분석은 완료했다.
- `docs/codex/`의 각 문서는 실행 모델별 baseline 설명을 채운 상태다.
- 남은 항목은 [99-open-questions.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/99-open-questions.md)에 모아 둔 source-limited 가설과 후속 검증 포인트다.

## 권장 읽기 순서

1. [01-agent-os-model.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/01-agent-os-model.md)
2. [02-boot-and-session-start.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/02-boot-and-session-start.md)
3. [03-turn-lifecycle.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/03-turn-lifecycle.md)
4. [04-state-repl-and-ui-loop.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/04-state-repl-and-ui-loop.md)
5. [05-commands-skills-and-invocation.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/05-commands-skills-and-invocation.md)
6. [06-tools-and-tool-execution.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/06-tools-and-tool-execution.md)
7. [07-permissions-sandbox-and-policy.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/07-permissions-sandbox-and-policy.md)
8. [08-context-memory-and-prompt-construction.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/08-context-memory-and-prompt-construction.md)
9. [09-mcp-plugins-and-extension-model.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/09-mcp-plugins-and-extension-model.md)
10. [10-agents-swarm-remote-and-bridge.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/10-agents-swarm-remote-and-bridge.md)
11. [11-performance-cost-and-compaction.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/11-performance-cost-and-compaction.md)
12. [12-feature-flags-build-modes.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/12-feature-flags-build-modes.md)
13. [90-codebase-map.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/90-codebase-map.md)
14. [99-open-questions.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/99-open-questions.md)

## 문서 맵

- [01-agent-os-model.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/01-agent-os-model.md)
  상태: 1차 분석 완료
  질문: 왜 이 프로젝트를 Agent OS로 보는가?
- [02-boot-and-session-start.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/02-boot-and-session-start.md)
  상태: 1차 분석 완료
  질문: 프로세스 시작부터 세션 준비까지 어떤 단계가 있는가?
- [03-turn-lifecycle.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/03-turn-lifecycle.md)
  상태: 1차 분석 완료
  질문: 사용자 입력 한 턴은 어떻게 처리되는가?
- [04-state-repl-and-ui-loop.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/04-state-repl-and-ui-loop.md)
  상태: 1차 분석 완료
  질문: AppState, REPL, Ink/React는 어떤 책임을 가지는가?
- [05-commands-skills-and-invocation.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/05-commands-skills-and-invocation.md)
  상태: 1차 분석 완료
  질문: slash command, prompt command, skill은 어떻게 구분되는가?
- [06-tools-and-tool-execution.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/06-tools-and-tool-execution.md)
  상태: 1차 분석 완료
  질문: tool pool과 tool execution은 어떤 레이어에서 조립되는가?
- [07-permissions-sandbox-and-policy.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/07-permissions-sandbox-and-policy.md)
  상태: 1차 분석 완료
  질문: permission, sandbox, policy는 어디서 강제되는가?
- [08-context-memory-and-prompt-construction.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/08-context-memory-and-prompt-construction.md)
  상태: 1차 분석 완료
  질문: 시스템/유저 컨텍스트와 메모리는 어떻게 프롬프트에 반영되는가?
- [09-mcp-plugins-and-extension-model.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/09-mcp-plugins-and-extension-model.md)
  상태: 1차 분석 완료
  질문: MCP, plugin, bundled skill은 같은 확장 모델의 어떤 변형인가?
- [10-agents-swarm-remote-and-bridge.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/10-agents-swarm-remote-and-bridge.md)
  상태: 1차 분석 완료
  질문: subagent, team/swarm, remote, bridge는 어떤 운영 모델을 구성하는가?
- [11-performance-cost-and-compaction.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/11-performance-cost-and-compaction.md)
  상태: 1차 분석 완료
  질문: 이 코드베이스는 무엇을 최적화하는가?
- [12-feature-flags-build-modes.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/12-feature-flags-build-modes.md)
  상태: 1차 분석 완료
  질문: 기능 플래그와 빌드 모드는 아키텍처를 어떻게 바꾸는가?
- [90-codebase-map.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/90-codebase-map.md)
  상태: 1차 분석 완료
  질문: `src/`를 어떤 지도 위에서 읽어야 하는가?
- [99-open-questions.md](/Users/zpro/02_dev/02_oss/my-cc/docs/codex/99-open-questions.md)
  상태: 후속 검증 항목 정리 완료
  질문: 아직 확인되지 않은 핵심 가설은 무엇인가?

## 현재 핵심 파일

- [src/entrypoints/cli.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/entrypoints/cli.tsx)
- [src/main.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/main.tsx)
- [src/interactiveHelpers.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/interactiveHelpers.tsx)
- [src/screens/REPL.tsx](/Users/zpro/02_dev/02_oss/my-cc/src/screens/REPL.tsx)
- [src/QueryEngine.ts](/Users/zpro/02_dev/02_oss/my-cc/src/QueryEngine.ts)
- [src/query.ts](/Users/zpro/02_dev/02_oss/my-cc/src/query.ts)
- [src/commands.ts](/Users/zpro/02_dev/02_oss/my-cc/src/commands.ts)
- [src/tools.ts](/Users/zpro/02_dev/02_oss/my-cc/src/tools.ts)
- [src/Tool.ts](/Users/zpro/02_dev/02_oss/my-cc/src/Tool.ts)
- [src/context.ts](/Users/zpro/02_dev/02_oss/my-cc/src/context.ts)
