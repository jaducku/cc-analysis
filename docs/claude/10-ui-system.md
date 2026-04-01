# Claude Code UI 시스템 기술 문서

## 목차

1. [개요](#1-개요)
2. [컴포넌트 계층 구조](#2-컴포넌트-계층-구조)
3. [Ink 렌더링 엔진](#3-ink-렌더링-엔진)
4. [화면 버퍼와 셀 패킹](#4-화면-버퍼와-셀-패킹)
5. [메시지 표시 시스템](#5-메시지-표시-시스템)
6. [마크다운 렌더링](#6-마크다운-렌더링)
7. [입력 처리 시스템](#7-입력-처리-시스템)
8. [Vim 에뮬레이션](#8-vim-에뮬레이션)
9. [테마 시스템](#9-테마-시스템)
10. [주요 훅(Hooks)](#10-주요-훅hooks)
11. [도구 호출 표시](#11-도구-호출-표시)
12. [컴패니언 스프라이트 시스템](#12-컴패니언-스프라이트-시스템)
13. [가상 스크롤](#13-가상-스크롤)

---

## 1. 개요

Claude Code의 UI는 터미널 기반의 React 애플리케이션으로, Ink 프레임워크의 포크/재구현체 위에 구축되어 있다. 브라우저 DOM 대신 터미널의 2D 문자 그리드를 렌더링 대상으로 사용하며, Yoga 레이아웃 엔진(flexbox)을 통해 박스 모델 레이아웃을 계산한다.

핵심 아키텍처 특성:

- **React Reconciler 기반**: `react-reconciler`를 사용해 React 트리를 커스텀 DOM 노드(`DOMElement`)로 변환
- **더블 버퍼링**: `frontFrame`/`backFrame` 두 개의 프레임 버퍼로 깜빡임 없는 렌더링
- **ANSI 차분 출력**: 이전 프레임과 현재 프레임의 차이만 터미널에 출력
- **~60fps 프레임 제한**: `FRAME_INTERVAL_MS = 16`으로 렌더 스로틀링

---

## 2. 컴포넌트 계층 구조

4개의 계층으로 구분된다.

```mermaid
graph TD
    subgraph "Layer 4: Screens"
        REPL["REPL"]
        Doctor["Doctor"]
        Resume["ResumeConversation"]
    end

    subgraph "Layer 3: Business Logic"
        Messages["Messages"]
        Markdown["Markdown"]
        TextInput["BaseTextInput"]
        ToolUseLoader["ToolUseLoader"]
        VML["VirtualMessageList"]
        FSL["FullscreenLayout"]
        MsgRow["MessageRow"]
        Message["Message"]
    end

    subgraph "Layer 2: Design System"
        ThemedBox["ThemedBox"]
        ThemedText["ThemedText"]
        Dialog["Dialog"]
        Pane["Pane"]
        Tabs["Tabs"]
        FuzzyPicker["FuzzyPicker"]
        Divider["Divider"]
        ProgressBar["ProgressBar"]
        ThemeProvider["ThemeProvider"]
    end

    subgraph "Layer 1: Ink Components"
        Box["Box"]
        Text["Text"]
        Button["Button"]
        Link["Link"]
        ScrollBox["ScrollBox"]
        AltScreen["AlternateScreen"]
        Ansi["Ansi / RawAnsi"]
        Spacer["Spacer"]
    end

    REPL --> FSL --> ScrollBox
    REPL --> Messages --> VML --> MsgRow --> Message
    Message --> Markdown
    Message --> ToolUseLoader
    TextInput --> Box & Text
    ThemedBox --> Box
    ThemedText --> Text
    Dialog --> Pane
    Pane --> ThemedBox
    ThemeProvider --> ThemedBox & ThemedText
```

### Layer 1: Ink 기본 컴포넌트

터미널 렌더링의 원자적 빌딩 블록이다.

| 컴포넌트 | 역할 |
|---|---|
| `Box` | `<div style="display: flex">`와 동일. flexbox 레이아웃 컨테이너 |
| `Text` | 텍스트 렌더링. 색상, 볼드, 이탤릭, 밑줄 등 SGR 스타일 지원 |
| `ScrollBox` | `overflow: scroll` Box. 가상 뷰포트 컬링, stickyScroll, 명령형 API |
| `AlternateScreen` | 터미널 대체 화면 버퍼 활성화. 마우스 트래킹 포함 |
| `Link` | OSC 8 하이퍼링크 |
| `Button` | 포커스 가능한 인터랙티브 요소 |
| `Ansi`/`RawAnsi` | 사전 포맷된 ANSI 문자열을 그대로 출력 |

### Layer 2: 디자인 시스템

테마를 인식하는 래퍼 컴포넌트들이다.

```typescript
// ThemedBox: 테마 키를 색상 값으로 자동 해석
type ThemedColorProps = {
  readonly borderColor?: keyof Theme | Color;
  readonly backgroundColor?: keyof Theme | Color;
  // ...
};

// resolveColor: 테마 키인지 원시 색상값인지 판별
function resolveColor(
  color: keyof Theme | Color | undefined,
  theme: Theme,
): Color | undefined {
  if (!color) return undefined;
  if (color.startsWith('rgb(') || color.startsWith('#') ||
      color.startsWith('ansi256(') || color.startsWith('ansi:')) {
    return color as Color;
  }
  return theme[color as keyof Theme] as Color;
}
```

`Dialog`는 `Pane` 위에 구축되며, 확인/취소 키바인딩(`Enter`/`Esc`)과 `Ctrl+C/D` 종료 처리를 내장한다.

### Layer 3: 비즈니스 로직 컴포넌트

Claude Code 고유의 기능을 구현하는 컴포넌트들이다. `Messages`, `VirtualMessageList`, `Markdown`, `BaseTextInput`, `ToolUseLoader` 등이 포함된다.

### Layer 4: 스크린

최상위 화면 컴포넌트로 `REPL` (메인 대화 인터페이스), `Doctor` (진단), `ResumeConversation` (세션 복원)이 있다. `REPL`이 핵심이며, `FullscreenLayout` 안에 `ScrollBox` + `Messages` + `PromptInput`을 배치한다.

---

## 3. Ink 렌더링 엔진

Ink의 렌더링은 파이프라인 구조로 동작한다.

```mermaid
flowchart LR
    A["React Tree<br/>(JSX)"] -->|reconciler| B["DOM Tree<br/>(DOMElement)"]
    B -->|Yoga| C["Layout Tree<br/>(position/size)"]
    C -->|renderNodeToOutput| D["Output Buffer<br/>(write/blit ops)"]
    D -->|output.get()| E["Screen Buffer<br/>(2D char grid)"]
    E -->|LogUpdate.render()| F["Patch[]<br/>(ANSI diff)"]
    F -->|optimize()| G["Optimized Patches"]
    G -->|writeDiffToTerminal| H["Terminal<br/>(stdout)"]
```

### 3.1 Reconciler

`react-reconciler`를 사용해 React 엘리먼트를 커스텀 DOM 노드로 변환한다. 노드 타입은 다음과 같다:

```typescript
type ElementNames =
  | 'ink-root'    // 루트 노드
  | 'ink-box'     // Box 컴포넌트
  | 'ink-text'    // Text 컴포넌트
  | 'ink-virtual-text'  // 인라인 텍스트
  | 'ink-link'    // Link 컴포넌트
  | 'ink-progress'      // 프로그레스
  | 'ink-raw-ansi'      // Raw ANSI 출력
```

`DOMElement`는 스크롤 상태, dirty 플래그, 이벤트 핸들러 등의 내부 속성을 포함한다:

```typescript
type DOMElement = {
  nodeName: ElementNames;
  attributes: Record<string, DOMNodeAttribute>;
  childNodes: DOMNode[];
  dirty: boolean;
  isHidden?: boolean;
  // 스크롤 상태
  scrollTop?: number;
  pendingScrollDelta?: number;
  scrollHeight?: number;
  scrollViewportHeight?: number;
  stickyScroll?: boolean;
  // 이벤트 핸들러 (별도 저장하여 dirty 마킹 방지)
  _eventHandlers?: Record<string, unknown>;
  // ...
};
```

### 3.2 Renderer

`createRenderer()`는 DOM 트리를 Screen 버퍼로 변환하는 함수를 반환한다:

```typescript
export default function createRenderer(
  node: DOMElement,
  stylePool: StylePool,
): Renderer {
  let output: Output | undefined;
  return options => {
    const { frontFrame, backFrame, isTTY, terminalWidth, terminalRows } = options;
    // Yoga 레이아웃 유효성 검사
    const computedHeight = node.yogaNode?.getComputedHeight();
    if (!node.yogaNode || !Number.isFinite(computedHeight)) {
      return { screen: createScreen(terminalWidth, 0, ...), ... };
    }

    // Alt-screen: 높이를 terminalRows로 클램프
    const height = options.altScreen ? terminalRows : yogaHeight;

    // Output 재사용 (charCache 유지)
    if (output) output.reset(width, height, screen);
    else output = new Output({ width, height, stylePool, screen });

    // DOM -> Screen 변환
    renderNodeToOutput(node, output, {
      prevScreen: options.prevFrameContaminated ? undefined : prevScreen,
    });

    return {
      screen: output.get(),
      viewport: { width: terminalWidth, height: terminalRows },
      cursor: { x: 0, y: screen.height, visible: !isTTY || screen.height === 0 },
    };
  };
}
```

### 3.3 프레임 시스템

더블 버퍼링으로 깜빡임을 방지한다:

```typescript
type Frame = {
  readonly screen: Screen;
  readonly viewport: Size;
  readonly cursor: Cursor;
  readonly scrollHint?: ScrollHint | null;  // DECSTBM 최적화
  readonly scrollDrainPending?: boolean;     // 추가 프레임 필요 여부
};

type FrameEvent = {
  durationMs: number;
  phases?: {
    renderer: number;   // DOM -> Yoga -> Screen
    diff: number;       // Screen diff -> Patch[]
    optimize: number;   // 패치 병합/중복 제거
    write: number;      // ANSI 직렬화 -> stdout
    patches: number;    // 최적화 전 패치 수
    yoga: number;       // Yoga calculateLayout 시간
    commit: number;     // React reconcile 시간
    yogaVisited: number;
    yogaMeasured: number;
    yogaCacheHits: number;
    yogaLive: number;   // 활성 Yoga 노드 수 (증가 = 누수)
  };
};
```

### 3.4 차분 출력 (LogUpdate)

Screen 버퍼 간의 차이를 `Patch[]`로 변환한다:

```typescript
type Patch =
  | { type: 'stdout'; content: string }
  | { type: 'clear'; count: number }
  | { type: 'clearTerminal'; reason: FlickerReason }
  | { type: 'cursorHide' }
  | { type: 'cursorShow' }
  | { type: 'cursorMove'; x: number; y: number }
  | { type: 'styleStr'; str: string }  // StylePool.transition() 캐시
  | { type: 'hyperlink'; uri: string }
  // ...
```

`SYNC_OUTPUT`가 지원되면 전체 프레임을 하나의 터미널 업데이트로 감싸 찢김(tearing)을 방지한다. 스크롤 최적화로 `DECSTBM` (하드웨어 스크롤)을 활용한다:

```typescript
type ScrollHint = {
  top: number;     // 0-indexed 포함 시작 행
  bottom: number;  // 0-indexed 포함 끝 행
  delta: number;   // > 0 = 위로 스크롤 (scrollTop 증가)
};
```

### 3.5 화면 갱신 판단

```typescript
function shouldClearScreen(prevFrame: Frame, frame: Frame): FlickerReason | undefined {
  // 1. 터미널 크기 변경 -> 'resize'
  if (frame.viewport.height !== prevFrame.viewport.height ||
      frame.viewport.width !== prevFrame.viewport.width) {
    return 'resize';
  }
  // 2. 현재/이전 프레임이 뷰포트 초과 -> 'offscreen'
  if (frame.screen.height >= frame.viewport.height ||
      prevFrame.screen.height >= prevFrame.viewport.height) {
    return 'offscreen';
  }
  return undefined;
}
```

---

## 4. 화면 버퍼와 셀 패킹

### 4.1 Screen 구조

Screen은 2D 문자 그리드로, 각 셀이 문자 + 스타일 + 하이퍼링크 정보를 담는다. 메모리 효율을 위해 `Int32Array`에 패킹한다.

```
각 셀 = 2 x Int32 (8바이트)
  word0: charId        (32비트 전체)
  word1: styleId[31:17] | hyperlinkId[16:2] | width[1:0]
```

```typescript
const STYLE_SHIFT = 17;
const HYPERLINK_SHIFT = 2;
const HYPERLINK_MASK = 0x7fff;  // 15비트
const WIDTH_MASK = 3;           // 2비트

function packWord1(styleId: number, hyperlinkId: number, width: number): number {
  return (styleId << STYLE_SHIFT) | (hyperlinkId << HYPERLINK_SHIFT) | width;
}
```

### 4.2 풀 인터닝

문자열과 스타일의 중복을 제거하기 위해 세 가지 풀을 사용한다:

**CharPool** - 문자열 인터닝:

```typescript
class CharPool {
  private strings: string[] = [' ', ''];  // 0 = 공백, 1 = 빈 문자열 (스페이서)
  private ascii: Int32Array;  // ASCII 빠른 경로: charCode -> index

  intern(char: string): number {
    // ASCII 빠른 경로: Map.get 대신 배열 직접 참조
    if (char.length === 1) {
      const code = char.charCodeAt(0);
      if (code < 128) {
        const cached = this.ascii[code]!;
        if (cached !== -1) return cached;
        // 새 항목 등록
      }
    }
    // 비 ASCII: Map 경유
    const existing = this.stringMap.get(char);
    if (existing !== undefined) return existing;
    // ...
  }
}
```

**StylePool** - ANSI 스타일 인터닝:

```typescript
class StylePool {
  // styleId의 비트 0: 공백 문자에서도 시각적 효과가 있는지 표시
  // (배경색, inverse, 밑줄 등). 렌더러가 보이지 않는 공백을
  // 비트마스크 한 번으로 건너뛸 수 있다.
  intern(styles: AnsiCode[]): number {
    const rawId = this.styles.length;
    return (rawId << 1) | (hasVisibleSpaceEffect(styles) ? 1 : 0);
  }

  // 스타일 전환 문자열 캐싱: (fromId, toId) -> ANSI 문자열
  transition(fromId: number, toId: number): string {
    if (fromId === toId) return '';
    const key = fromId * 0x100000 + toId;
    let str = this.transitionCache.get(key);
    if (str === undefined) {
      str = ansiCodesToString(diffAnsiCodes(this.get(fromId), this.get(toId)));
      this.transitionCache.set(key, str);
    }
    return str;
  }
}
```

**HyperlinkPool** - 하이퍼링크 URL 인터닝 (index 0 = 하이퍼링크 없음).

### 4.3 셀 너비 분류

더블 와이드 문자(CJK, 이모지 등) 처리:

```typescript
const enum CellWidth {
  Narrow = 0,      // 일반 문자, 너비 1
  Wide = 1,        // 와이드 문자, 너비 2 (실제 문자 포함)
  SpacerTail = 2,  // 와이드 문자의 두 번째 열 (렌더링 안 함)
  SpacerHead = 3,  // 소프트 래핑에서 와이드 문자가 다음 줄로 넘어갈 때
}
```

---

## 5. 메시지 표시 시스템

### 5.1 메시지 렌더링 파이프라인

```mermaid
flowchart TD
    Messages["Messages<br/>(메시지 배열 관리)"]
    --> VML["VirtualMessageList<br/>(가상 스크롤)"]
    --> MsgRow["MessageRow<br/>(레이아웃/마진)"]
    --> Msg["Message<br/>(타입 디스패치)"]

    Msg --> ATM["AssistantTextMessage"]
    Msg --> AThink["AssistantThinkingMessage"]
    Msg --> ATU["AssistantToolUseMessage"]
    Msg --> UTM["UserTextMessage"]
    Msg --> UTR["UserToolResultMessage"]
    Msg --> STM["SystemTextMessage"]
    Msg --> Group["GroupedToolUseContent"]
    Msg --> Attach["AttachmentMessage"]
    Msg --> Compact["CompactBoundaryMessage"]
    Msg --> Advisor["AdvisorMessage"]

    UTR --> Success["UserToolSuccessMessage"]
    UTR --> Error["UserToolErrorMessage"]
    UTR --> Reject["UserToolRejectMessage"]
    UTR --> Cancel["UserToolCanceledMessage"]
```

### 5.2 Messages 컴포넌트

`Messages`는 메시지 배열을 정규화하고, 그룹화/접기 변환을 적용한 뒤 `VirtualMessageList`에 전달한다:

```typescript
// 메시지 전처리 파이프라인
const normalized = normalizeMessages(rawMessages);
const reordered = reorderMessagesInUI(normalized);
const grouped = applyGrouping(reordered);
const collapsed = collapseReadSearchGroups(grouped);
const withHooks = collapseHookSummaries(collapsed);
const withBash = collapseBackgroundBashNotifications(withHooks);
```

`LogoHeader`는 `React.memo`로 래핑되어 있다. 이는 의도적인 성능 최적화이다 -- 긴 세션(~2800 메시지)에서 `LogoHeader`가 매 렌더마다 dirty가 되면, `renderChildren`의 `seenDirtyChild` 캐스케이드가 모든 후속 `MessageRow`의 blit을 비활성화해 프레임당 150K+ 쓰기가 발생하고 CPU 100%를 차지한다.

### 5.3 Message 타입 디스패처

`Message` 컴포넌트는 메시지의 `role`과 content block의 `type`에 따라 적절한 하위 컴포넌트로 디스패치한다:

| content block 타입 | 컴포넌트 |
|---|---|
| `text` (assistant) | `AssistantTextMessage` |
| `thinking` | `AssistantThinkingMessage` |
| `tool_use` | `AssistantToolUseMessage` |
| `text` (user) | `UserTextMessage` |
| `tool_result` | `UserToolResultMessage` |
| `text` (system) | `SystemTextMessage` |
| `image` | `UserImageMessage` |

---

## 6. 마크다운 렌더링

### 6.1 토큰 캐싱

`marked.lexer`는 메시지당 약 3ms가 소요되는 비용이 큰 연산이다. 가상 스크롤에서 언마운트/리마운트가 빈번하므로 모듈 수준의 LRU 캐시로 중복 파싱을 방지한다:

```typescript
const TOKEN_CACHE_MAX = 500;
const tokenCache = new Map<string, Token[]>();

function cachedLexer(content: string): Token[] {
  // 빠른 경로: 마크다운 문법이 없으면 바로 paragraph 토큰 반환
  if (!hasMarkdownSyntax(content)) {
    return [{
      type: 'paragraph',
      raw: content,
      text: content,
      tokens: [{ type: 'text', raw: content, text: content }],
    } as Token];
  }

  const key = hashContent(content);
  const hit = tokenCache.get(key);
  if (hit) {
    // MRU 승격 (없으면 FIFO 축출 - 스크롤 시 현재 보고 있는 항목이 축출됨)
    tokenCache.delete(key);
    tokenCache.set(key, hit);
    return hit;
  }

  const tokens = marked.lexer(content);
  if (tokenCache.size >= TOKEN_CACHE_MAX) {
    const first = tokenCache.keys().next().value;
    if (first !== undefined) tokenCache.delete(first);
  }
  tokenCache.set(key, tokens);
  return tokens;
}
```

### 6.2 마크다운 문법 빠른 판별

처음 500자만 검사해서 마크다운 문법이 없으면 전체 파서를 건너뛴다:

```typescript
const MD_SYNTAX_RE = /[#*`|[>\-_~]|\n\n|^\d+\. |\n\d+\. /;

function hasMarkdownSyntax(s: string): boolean {
  return MD_SYNTAX_RE.test(s.length > 500 ? s.slice(0, 500) : s);
}
```

### 6.3 하이브리드 렌더링

마크다운은 하이브리드 방식으로 렌더링된다:

- **테이블**: React 컴포넌트(`MarkdownTable`)로 렌더링, flexbox 레이아웃 사용. 터미널 너비에 맞춰 자동 열 너비 계산, 래핑이 `MAX_ROW_LINES`(4줄)를 초과하면 수직(key-value) 포맷으로 전환
- **기타 모든 토큰**: `formatToken()`으로 ANSI 문자열로 변환 후 `<Ansi>` 컴포넌트에 전달

### 6.4 구문 강조

`cli-highlight`를 통한 구문 강조. 비동기로 로드되며 `Suspense`로 래핑:

```typescript
const HighlightedCode = memo(function HighlightedCode({ code, filePath, width, dim }) {
  const [theme] = useTheme();
  const ColorFile = expectColorFile(); // 비동기 로드 결과
  if (!ColorFile) return null;         // 아직 로드 안 됨

  // ColorFile 인스턴스가 파일 경로 기반으로 언어 감지 + 하이라이팅 수행
  const colorFile = new ColorFile(code, filePath);
  // ...
});
```

---

## 7. 입력 처리 시스템

### 7.1 입력 흐름

```mermaid
flowchart TD
    STDIN["stdin (raw mode)"]
    --> Parser["parse-keypress<br/>(ANSI 시퀀스 파싱)"]
    --> Emitter["EventEmitter<br/>(InputEvent 발행)"]

    Emitter -->|"일반 입력"| useInput["useInput hook"]
    Emitter -->|"터미널 응답"| Querier["TerminalQuerier<br/>(DECRQM, OSC 11 등)"]
    Emitter -->|"마우스 이벤트"| HitTest["hit-test<br/>(클릭/드래그)"]

    useInput --> Paste{"붙여넣기<br/>감지?"}
    Paste -->|"Yes"| PasteHandler["usePasteHandler<br/>(축적 + 타임아웃)"]
    Paste -->|"No"| VimCheck{"Vim 모드?"}

    VimCheck -->|"Yes"| VimInput["useVimInput<br/>(상태 머신)"]
    VimCheck -->|"No"| TextInput["useTextInput<br/>(일반 입력)"]

    PasteHandler --> ImageCheck{"이미지<br/>경로?"}
    ImageCheck -->|"Yes"| ImagePaste["클립보드 이미지<br/>base64 변환"]
    ImageCheck -->|"No"| TextPaste["텍스트 붙여넣기"]
```

### 7.2 useInput 훅

Ink의 핵심 입력 훅. `useLayoutEffect`로 raw mode를 동기적으로 활성화한다:

```typescript
const useInput = (inputHandler: Handler, options: Options = {}) => {
  const { setRawMode, internal_eventEmitter } = useStdin();

  // useLayoutEffect: React의 commit 단계에서 동기적으로 raw mode 활성화
  // useEffect를 쓰면 다음 이벤트 루프 틱까지 cooked 모드로 남아
  // 키 입력이 에코되고 커서가 보인다
  useLayoutEffect(() => {
    if (options.isActive === false) return;
    setRawMode(true);
    return () => setRawMode(false);
  }, [options.isActive, setRawMode]);

  // 이벤트 리스너 등록
  useEffect(() => {
    if (options.isActive === false) return;
    const handler = (input: string, key: Key, event: InputEvent) => {
      inputHandler(input, key, event);
    };
    internal_eventEmitter.on('input', handler);
    return () => { internal_eventEmitter.off('input', handler); };
  }, [options.isActive]);
};
```

### 7.3 BaseTextInput

`BaseTextInput`은 렌더링과 기본 입력을 처리하는 기반 컴포넌트이다:

```typescript
function BaseTextInput({
  inputState,
  children,
  terminalFocus,
  invert,
  ...props
}: BaseTextInputComponentProps) {
  const { onInput, renderedValue, cursorLine, cursorColumn } = inputState;

  // 커서 위치 선언 (IME 입력을 위한 물리적 커서 배치)
  const cursorRef = useDeclaredCursor({
    line: cursorLine,
    column: cursorColumn,
    active: Boolean(props.focus && props.showCursor && terminalFocus),
  });

  // 붙여넣기 감지 래퍼
  const { wrappedOnInput, isPasting } = usePasteHandler({
    onPaste: props.onPaste,
    onInput: (input, key) => {
      if (isPasting && key.return) return; // 붙여넣기 중 Enter 무시
      onInput(input, key);
    },
    onImagePaste: props.onImagePaste,
  });
  // ...
}
```

### 7.4 붙여넣기 감지

텍스트가 한 번에 여러 문자 도착하면 붙여넣기로 판단한다:

```typescript
const PASTE_THRESHOLD = 800; // 이 글자 수 이상이면 붙여넣기로 간주
const PASTE_COMPLETION_TIMEOUT_MS = 100;

// 청크 축적 -> 타임아웃 후 onPaste 콜백 호출
// 이미지 경로 감지 시 클립보드에서 이미지 읽어 base64 변환
```

---

## 8. Vim 에뮬레이션

### 8.1 상태 머신

Vim 입력 처리는 타입 안전한 상태 머신으로 구현되어 있다:

```
                              VimState
   ┌──────────────────────────────┬──────────────────────────────────────┐
   │  INSERT                      │  NORMAL                              │
   │  (insertedText 추적)          │  (CommandState 머신)                  │
   │                              │                                      │
   │                              │  idle ──┬─[d/c/y]──> operator        │
   │                              │         ├─[1-9]────> count           │
   │                              │         ├─[fFtT]───> find            │
   │                              │         ├─[g]──────> g               │
   │                              │         ├─[r]──────> replace         │
   │                              │         └─[><]─────> indent          │
   │                              │                                      │
   │                              │  operator ─┬─[motion]──> execute     │
   │                              │            ├─[0-9]────> operatorCount│
   │                              │            ├─[ia]─────> textObj      │
   │                              │            └─[fFtT]───> operatorFind │
   └──────────────────────────────┴──────────────────────────────────────┘
```

```typescript
type VimState =
  | { mode: 'INSERT'; insertedText: string }
  | { mode: 'NORMAL'; command: CommandState };

type CommandState =
  | { type: 'idle' }
  | { type: 'count'; digits: string }
  | { type: 'operator'; op: Operator; count: number }
  | { type: 'operatorCount'; op: Operator; count: number; digits: string }
  | { type: 'operatorFind'; op: Operator; count: number; find: FindType }
  | { type: 'operatorTextObj'; op: Operator; count: number; scope: TextObjScope }
  | { type: 'find'; find: FindType; count: number }
  | { type: 'g'; count: number }
  | { type: 'replace'; count: number }
  | { type: 'indent'; dir: '>' | '<'; count: number };
```

### 8.2 지원 기능

**연산자 (Operators)**:

```typescript
const OPERATORS = { d: 'delete', c: 'change', y: 'yank' } as const;
```

**모션 (Motions)**:

```typescript
const SIMPLE_MOTIONS = new Set([
  'h', 'l', 'j', 'k',     // 기본 이동
  'w', 'b', 'e',           // 단어 이동
  'W', 'B', 'E',           // WORD 이동
  '0', '^', '$',           // 줄 위치
]);

function applySingleMotion(key: string, cursor: Cursor): Cursor {
  switch (key) {
    case 'h': return cursor.left();
    case 'l': return cursor.right();
    case 'j': return cursor.downLogicalLine();
    case 'k': return cursor.upLogicalLine();
    case 'w': return cursor.nextVimWord();
    case 'b': return cursor.prevVimWord();
    case 'e': return cursor.endOfVimWord();
    case '0': return cursor.startOfLogicalLine();
    case '^': return cursor.firstNonBlankInLogicalLine();
    case '$': return cursor.endOfLogicalLine();
    case 'gj': return cursor.down();   // 시각적 줄 이동
    case 'gk': return cursor.up();
    // ...
  }
}
```

**텍스트 오브젝트**:

```typescript
const TEXT_OBJ_TYPES = new Set([
  'w', 'W',       // word/WORD
  '"', "'", '`',  // 따옴표
  '(', ')', 'b',  // 괄호
  '[', ']',       // 대괄호
  '{', '}', 'B',  // 중괄호
  '<', '>',       // 꺾쇠
]);
```

**영속 상태 (Persistent State)** - 명령 간 유지되는 메모리:

```typescript
type PersistentState = {
  lastChange: RecordedChange | null;  // dot-repeat용
  lastFind: { type: FindType; char: string } | null;  // ;/, 반복
  register: string;                   // 레지스터 (yank/paste)
  registerIsLinewise: boolean;
};
```

**기록된 변경 (RecordedChange)** - dot-repeat(`.)` 재생에 필요한 모든 정보:

```typescript
type RecordedChange =
  | { type: 'insert'; text: string }
  | { type: 'operator'; op: Operator; motion: string; count: number }
  | { type: 'operatorTextObj'; op: Operator; objType: string; scope: TextObjScope; count: number }
  | { type: 'operatorFind'; op: Operator; find: FindType; char: string; count: number }
  | { type: 'replace'; char: string; count: number }
  | { type: 'x'; count: number }
  | { type: 'toggleCase'; count: number }
  | { type: 'indent'; dir: '>' | '<'; count: number }
  | { type: 'openLine'; direction: 'above' | 'below' }
  | { type: 'join'; count: number };
```

### 8.3 모드 전환

```typescript
function useVimInput(props: UseVimInputProps): VimInputState {
  const [mode, setMode] = useState<VimMode>('INSERT');

  const switchToInsertMode = useCallback((offset?: number) => {
    if (offset !== undefined) textInput.setOffset(offset);
    vimStateRef.current = { mode: 'INSERT', insertedText: '' };
    setMode('INSERT');
    onModeChange?.('INSERT');
  }, [textInput, onModeChange]);

  const switchToNormalMode = useCallback(() => {
    const current = vimStateRef.current;
    // Insert 모드에서 입력한 텍스트를 dot-repeat용으로 기록
    if (current.mode === 'INSERT' && current.insertedText) {
      persistentRef.current.lastChange = {
        type: 'insert',
        text: current.insertedText,
      };
    }
    // Vim 동작: Insert 모드 종료 시 커서를 1칸 왼쪽으로
    const offset = textInput.offset;
    if (offset > 0 && props.value[offset - 1] !== '\n') {
      textInput.setOffset(offset - 1);
    }
    vimStateRef.current = { mode: 'NORMAL', command: { type: 'idle' } };
    setMode('NORMAL');
    onModeChange?.('NORMAL');
  }, [onModeChange, textInput, props.value]);
  // ...
}
```

---

## 9. 테마 시스템

### 9.1 테마 구조

6개의 테마 변형을 지원한다:

```typescript
const THEME_NAMES = [
  'dark', 'light',
  'light-daltonized', 'dark-daltonized',  // 색각 이상 대응
  'light-ansi', 'dark-ansi',              // 16색 ANSI 전용
] as const;

type ThemeSetting = 'auto' | ThemeName;
```

테마는 80개 이상의 시맨틱 색상 토큰으로 구성된다:

```typescript
type Theme = {
  // 브랜드
  claude: string;
  claudeShimmer: string;
  // 의미론적
  text: string;
  inverseText: string;
  inactive: string;
  success: string;
  error: string;
  warning: string;
  // Diff
  diffAdded: string;
  diffRemoved: string;
  diffAddedWord: string;
  diffRemovedWord: string;
  // UI 전용
  userMessageBackground: string;
  selectionBg: string;
  bashMessageBackgroundColor: string;
  // ...80+ 토큰
};
```

### 9.2 라이트 테마 (RGB 기반)

사용자의 커스텀 터미널 ANSI 색상 정의에 영향받지 않도록 명시적 RGB 값을 사용한다:

```typescript
const lightTheme: Theme = {
  claude: 'rgb(215,119,87)',       // Claude 오렌지
  permission: 'rgb(87,105,247)',   // 미디엄 블루
  text: 'rgb(0,0,0)',              // 검정
  success: 'rgb(44,122,57)',       // 초록
  error: 'rgb(171,43,63)',         // 빨강
  selectionBg: 'rgb(180, 213, 255)', // macOS 선택 블루
  // ...
};
```

### 9.3 ANSI 테마 (16색 전용)

트루 컬러를 지원하지 않는 터미널을 위한 16색 테마:

```typescript
const darkAnsiTheme: Theme = {
  claude: 'ansi:redBright',
  permission: 'ansi:blueBright',
  text: 'ansi:whiteBright',
  success: 'ansi:greenBright',
  error: 'ansi:redBright',
  selectionBg: 'ansi:blueBright',
  // ...
};
```

### 9.4 ThemeProvider와 자동 감지

`ThemeProvider`는 React Context로 현재 테마를 제공한다:

```typescript
function ThemeProvider({ children, initialState, onThemeSave }: Props) {
  const [themeSetting, setThemeSetting] = useState(initialState ?? defaultInitialTheme);
  const [systemTheme, setSystemTheme] = useState<SystemTheme>(() =>
    themeSetting === 'auto' ? getSystemThemeName() : 'dark',
  );

  // 'auto' 모드: OSC 11로 터미널 배경색을 쿼리하여 dark/light 판별
  useEffect(() => {
    if (activeSetting !== 'auto' || !internal_querier) return;
    const cleanup = watchSystemTheme(internal_querier, setSystemTheme);
    return cleanup;
  }, [activeSetting, internal_querier]);
  // ...
}
```

자동 테마 감지 우선순위:

1. **OSC 11 쿼리** (비동기): 터미널의 실제 배경색을 RGB로 받아 밝기 계산
2. **`$COLORFGBG` 환경변수** (동기, 폴백): 일부 터미널이 시작 시 설정
3. **기본값**: `'dark'`

이 방식은 OS 설정이 아닌 터미널의 실제 상태를 기반으로 판단하므로, 밝은 OS에서 어두운 터미널을 쓰는 경우도 올바르게 처리한다.

### 9.5 터미널 쿼리 시스템

테마 감지에 사용되는 `TerminalQuerier`는 타임아웃 없이 동작한다:

```typescript
// 모든 쿼리 배치를 DA1 센티널(CSI c)로 종결
// DA1은 VT100 이후 모든 터미널이 응답 -> 범용 센티널
// 쿼리 응답이 DA1보다 먼저 오면 지원, DA1이 먼저 오면 미지원

const [sync, grapheme] = await Promise.all([
  querier.send(decrqm(2026)),   // synchronized output
  querier.send(decrqm(2027)),   // grapheme cluster
  querier.flush(),              // DA1 센티널 전송
]);
```

---

## 10. 주요 훅(Hooks)

### 10.1 Ink 레벨 훅

| 훅 | 용도 |
|---|---|
| `useInput` | 키보드 입력 핸들링 (raw mode 자동 관리) |
| `useStdin` | stdin 접근 (raw mode, 이벤트 이미터) |
| `useTerminalSize` | 터미널 크기 구독 (TerminalSizeContext) |
| `useTerminalFocus` | 터미널 포커스 상태 (OSC focus events) |
| `useAnimationFrame` | 동기화된 애니메이션 (공유 Clock, 오프스크린 일시정지) |
| `useSearchHighlight` | 화면 공간 검색 하이라이트 (SGR 7 오버레이) |
| `useDeclaredCursor` | 물리 커서 위치 선언 (IME, 스크린 리더 지원) |
| `useTabStatus` | 터미널 탭 상태 표시 (iTerm2 등) |

### 10.2 useAnimationFrame 상세

공유 Clock에 기반한 애니메이션 훅. 뷰포트에 보이지 않으면 자동으로 일시정지된다:

```typescript
function useAnimationFrame(
  intervalMs: number | null = 16,
): [ref: (element: DOMElement | null) => void, time: number] {
  const clock = useContext(ClockContext);
  const [viewportRef, { isVisible }] = useTerminalViewport();
  const [time, setTime] = useState(() => clock?.now() ?? 0);

  const active = isVisible && intervalMs !== null;

  useEffect(() => {
    if (!clock || !active) return;
    let lastUpdate = clock.now();
    const onChange = (): void => {
      const now = clock.now();
      if (now - lastUpdate >= intervalMs!) {
        lastUpdate = now;
        setTime(now);
      }
    };
    // keepAlive: true -- 보이는 애니메이션이 Clock을 구동
    return clock.subscribe(onChange, true);
  }, [clock, intervalMs, active]);

  return [viewportRef, time];
}
```

### 10.3 useDeclaredCursor 상세

터미널 커서를 텍스트 입력의 캐럿에 배치하여 CJK IME 입력과 접근성 도구를 지원한다:

```typescript
function useDeclaredCursor({
  line, column, active,
}: { line: number; column: number; active: boolean }) {
  const setCursorDeclaration = useContext(CursorDeclarationContext);
  const nodeRef = useRef<DOMElement | null>(null);

  // active일 때 무조건 설정, inactive일 때 조건부 해제
  // (현재 선언된 노드가 자신인 경우에만)
  useLayoutEffect(() => {
    const node = nodeRef.current;
    if (active && node) {
      setCursorDeclaration({ relativeX: column, relativeY: line, node });
    } else {
      setCursorDeclaration(null, node);  // 노드 ID 체크로 다른 인스턴스 보호
    }
  });
  // ...
}
```

### 10.4 앱 레벨 훅

| 훅 | 용도 |
|---|---|
| `useVirtualScroll` | 가상화된 메시지 목록 (마운트 범위 관리) |
| `useSearchInput` | 대화록 검색 (/ 트리거, n/N 탐색) |
| `useVimInput` | Vim 모드 입력 상태 머신 |
| `usePasteHandler` | 붙여넣기 감지 + 이미지 처리 |
| `useGlobalKeybindings` | 전역 키바인딩 (Ctrl+T 할일, Ctrl+O 대화록 등) |
| `useArrowKeyHistory` | 화살표 키 히스토리 탐색 |
| `useBlink` | 블링킹 애니메이션 (ToolUseLoader용) |
| `useCopyOnSelect` | 마우스 선택 시 클립보드 복사 |
| `useExitOnCtrlCD` | Ctrl+C/D 두 번 누르면 종료 |

---

## 11. 도구 호출 표시

### 11.1 도구 실행 중 표시

`AssistantToolUseMessage` -> `ToolUseLoader`로 진행 중인 도구 호출을 표시한다.

```typescript
function ToolUseLoader({ isError, isUnresolved, shouldAnimate }: Props) {
  const [ref, isBlinking] = useBlink(shouldAnimate);
  const color = isUnresolved ? undefined : isError ? 'error' : 'success';

  return (
    <Box ref={ref} minWidth={2}>
      <Text color={color} dimColor={isUnresolved}>
        {!shouldAnimate || isBlinking || isError || !isUnresolved
          ? BLACK_CIRCLE  // ●
          : ' '}
      </Text>
    </Box>
  );
}
```

`useBlink`는 `useAnimationFrame`을 기반으로 깜빡이는 점(●)을 표시한다. 상태에 따른 시각적 구분:

| 상태 | 색상 | 동작 |
|---|---|---|
| 실행 중 (unresolved) | dim | 깜빡임 |
| 성공 | success (초록) | 고정 ● |
| 오류 | error (빨강) | 고정 ● |

**주의사항**: `<dim>` 바로 뒤에 `<bold>`가 오면 chalk의 SGR 22m 충돌로 인해 bold가 dim으로 렌더링되는 버그가 있다. 이 때문에 ToolUseLoader와 AssistantToolUseMessage의 코드가 리팩토링에 민감하다.

### 11.2 도구 결과 표시

`UserToolResultMessage`는 결과 타입에 따라 분기한다:

```
UserToolResultMessage
  ├── 취소됨 (CANCEL_MESSAGE)    -> UserToolCanceledMessage
  ├── 거부됨 (REJECT_MESSAGE)    -> UserToolRejectMessage
  ├── 오류 (is_error: true)      -> UserToolErrorMessage
  └── 성공                        -> UserToolSuccessMessage
```

### 11.3 파일 편집 Diff 표시

`FileEditToolDiff`는 `Suspense` 내에서 비동기적으로 diff 데이터를 로드하고 `StructuredDiffList`로 렌더링한다:

```typescript
function FileEditToolDiff(props) {
  const [dataPromise] = useState(() => loadDiffData(props.file_path, props.edits));
  return (
    <Suspense fallback={<DiffFrame placeholder={true} />}>
      <DiffBody promise={dataPromise} file_path={props.file_path} />
    </Suspense>
  );
}
```

---

## 12. 컴패니언 스프라이트 시스템

### 12.1 개요

`buddy/` 모듈은 사용자 입력란 옆에 표시되는 작은 캐릭터 시스템이다. 사용자 ID로부터 결정론적으로 생성되며, 대기 애니메이션과 말풍선을 표시한다.

### 12.2 결정론적 생성

사용자 ID에서 시드된 PRNG(Mulberry32)를 사용해 모든 특성을 결정론적으로 생성한다:

```typescript
// Mulberry32 PRNG
function mulberry32(seed: number): () => number {
  let a = seed >>> 0;
  return function () {
    a |= 0;
    a = (a + 0x6d2b79f5) | 0;
    let t = Math.imul(a ^ (a >>> 15), 1 | a);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

function hashString(s: string): number {
  // Bun 환경: Bun.hash 사용
  // 기타: FNV-1a 해시
  let h = 2166136261;
  for (let i = 0; i < s.length; i++) {
    h ^= s.charCodeAt(i);
    h = Math.imul(h, 16777619);
  }
  return h >>> 0;
}

const SALT = 'friend-2026-401';
```

### 12.3 종(Species)과 특성

18종의 캐릭터를 지원한다:

```typescript
const SPECIES = [
  'duck', 'goose', 'blob', 'cat', 'dragon', 'octopus',
  'owl', 'penguin', 'turtle', 'snail', 'ghost', 'axolotl',
  'capybara', 'cactus', 'robot', 'rabbit', 'mushroom', 'chonk',
] as const;

const EYES = ['·', '✦', '×', '◉', '@', '°'] as const;

const HATS = [
  'none', 'crown', 'tophat', 'propeller',
  'halo', 'wizard', 'beanie', 'tinyduck',
] as const;
```

### 12.4 희귀도 시스템

가중치 기반 희귀도 롤:

```typescript
const RARITY_WEIGHTS = {
  common: 60,     // ★
  uncommon: 25,   // ★★
  rare: 10,       // ★★★
  epic: 4,        // ★★★★
  legendary: 1,   // ★★★★★
};

// 희귀도에 따른 스탯 최소값
const RARITY_FLOOR = {
  common: 5, uncommon: 15, rare: 25, epic: 35, legendary: 50,
};

// 희귀도별 테마 색상 매핑
const RARITY_COLORS = {
  common: 'inactive',
  uncommon: 'success',
  rare: 'permission',
  epic: 'autoAccept',
  legendary: 'warning',
};
```

### 12.5 스탯 시스템

5가지 성격 스탯. 하나의 피크 스탯과 하나의 덤프 스탯, 나머지는 랜덤:

```typescript
const STAT_NAMES = ['DEBUGGING', 'PATIENCE', 'CHAOS', 'WISDOM', 'SNARK'] as const;

function rollStats(rng: () => number, rarity: Rarity): Record<StatName, number> {
  const floor = RARITY_FLOOR[rarity];
  const peak = pick(rng, STAT_NAMES);
  let dump = pick(rng, STAT_NAMES);
  while (dump === peak) dump = pick(rng, STAT_NAMES);

  const stats = {} as Record<StatName, number>;
  for (const name of STAT_NAMES) {
    if (name === peak) {
      stats[name] = Math.min(100, floor + 50 + Math.floor(rng() * 30));
    } else if (name === dump) {
      stats[name] = Math.max(1, floor - 10 + Math.floor(rng() * 15));
    } else {
      stats[name] = floor + Math.floor(rng() * 40);
    }
  }
  return stats;
}
```

### 12.6 스프라이트 렌더링

각 종은 5줄 x 12칸 ASCII 아트로, 3프레임의 대기 애니메이션을 가진다:

```
프레임 0 (기본):         프레임 1 (미동):        프레임 2 (동작):
                                    
    __                   __                  __
  <(· )___             <(· )___            <(· )___
   (  ._>               (  ._>              (  .__>
    `--´                 `--´~               `--´
```

`{E}` 플레이스홀더가 눈 문자로 치환된다. 0번 줄은 모자 슬롯이다.

### 12.7 대기 애니메이션

500ms 틱 간격. 대부분 0번 프레임(정지), 간헐적 미동/눈 깜빡임:

```typescript
const TICK_MS = 500;
const IDLE_SEQUENCE = [0, 0, 0, 0, 1, 0, 0, 0, -1, 0, 0, 2, 0, 0, 0];
// -1 = 0번 프레임에서 눈 깜빡임
```

### 12.8 말풍선

```typescript
const BUBBLE_SHOW = 20;   // 틱 -> ~10초 (500ms * 20)
const FADE_WINDOW = 6;    // 마지막 ~3초 동안 dim 처리
const PET_BURST_MS = 2500; // /buddy pet 후 하트 떠오르는 시간
```

말풍선은 `SpeechBubble` 컴포넌트로 렌더링되며, 30자 너비로 자동 줄바꿈, 라운드 테두리 스타일이다. 페이드 시 `dimColor`와 `inactive` 색상으로 전환된다.

### 12.9 하트 애니메이션

`/buddy pet` 실행 시 하트가 위로 떠올라 흩어지는 5틱 시퀀스:

```typescript
const PET_HEARTS = [
  '   ♥    ♥   ',
  '  ♥  ♥   ♥  ',
  ' ♥   ♥  ♥   ',
  '♥  ♥      ♥ ',
  '·    ·   ·  ',
];
```

### 12.10 데이터 영속화

컴패니언의 결정론적 부분(`CompanionBones`)은 매번 `hash(userId)`에서 재생성된다. 모델이 생성한 영혼(`CompanionSoul`: 이름, 성격)만 config에 저장된다:

```typescript
// 저장되는 것
type StoredCompanion = CompanionSoul & { hatchedAt: number };
// = { name: string; personality: string; hatchedAt: number }

// Bones는 저장하지 않음 -> 종 이름 변경 시 깨지지 않고,
// 사용자가 legendary로 수동 편집하는 것을 방지
```

---

## 13. 가상 스크롤

### 13.1 구조

긴 대화에서 모든 메시지를 렌더링하면 성능이 급격히 저하된다. `useVirtualScroll` 훅이 뷰포트 기반으로 마운트할 메시지 범위를 계산한다.

### 13.2 핵심 상수

```typescript
const DEFAULT_ESTIMATE = 3;      // 미측정 항목의 추정 높이 (의도적으로 낮게)
const OVERSCAN_ROWS = 80;        // 뷰포트 위아래 추가 렌더 영역
const COLD_START_COUNT = 30;     // ScrollBox 레이아웃 전 초기 항목 수
const SCROLL_QUANTUM = 40;       // scrollTop 양자화 (= OVERSCAN / 2)
const PESSIMISTIC_HEIGHT = 1;    // 미측정 항목의 최악 높이
const MAX_MOUNTED_ITEMS = 300;   // 최대 마운트 항목 수
const SLIDE_STEP = 25;           // 한 커밋당 최대 새 마운트 항목 수
```

### 13.3 설계 결정

- **추정 높이를 의도적으로 낮게**: 과대추정하면 빈 공간(스페이서)이 보임. 과소추정은 약간의 추가 마운트뿐
- **스크롤 양자화**: 모든 wheel tick마다 React 커밋을 트리거하면 CPU 스파이크. `SCROLL_QUANTUM`(40행) 단위로 양자화하여 마운트 범위가 실제로 바뀔 때만 React 리렌더
- **슬라이딩 범위**: 한 번에 많은 항목을 마운트하면 동기 블록 발생(~1.5ms/항목 x 194항목 = ~290ms). `SLIDE_STEP`(25)으로 제한하고 여러 커밋에 걸쳐 점진적으로 확장
- **렌더 타임 클램프**: `scrollClampMin/Max`로 React의 비동기 리렌더를 기다리는 동안 마운트된 콘텐츠 경계를 벗어나지 않도록 함

### 13.4 높이 캐시

터미널 크기 변경 시 모든 높이를 초기화하는 대신 `oldCols/newCols` 비율로 스케일링한다. 초기화하면 비관적 높이(1)로 인해 ~190항목을 마운트하게 되고, 각각 `marked.lexer` + 구문 강조 = ~3ms -> 첫 리사이즈에서 ~600ms 동기 블록이 발생한다.

---

## 부록: 파일 구조 참조

```
src/
├── ink/                          # Ink 렌더링 엔진 (포크)
│   ├── screen.ts                 # 2D 셀 그리드, 풀 인터닝
│   ├── renderer.ts               # DOM -> Screen 변환
│   ├── frame.ts                  # 프레임 타입, shouldClearScreen
│   ├── log-update.ts             # Screen 차분 -> Patch[]
│   ├── optimizer.ts              # 패치 병합/최적화
│   ├── render-node-to-output.ts  # DOM 트리 순회 -> Output 명령
│   ├── output.ts                 # write/blit/clip 명령 수집
│   ├── reconciler.ts             # React reconciler 구현
│   ├── dom.ts                    # DOMElement 타입/조작
│   ├── ink.tsx                   # Ink 인스턴스 (프레임 루프, 선택, 마우스)
│   ├── terminal-querier.ts       # 터미널 기능 탐지
│   ├── components/               # Box, Text, ScrollBox, AlternateScreen 등
│   ├── hooks/                    # useInput, useAnimationFrame 등
│   ├── events/                   # 이벤트 시스템
│   ├── layout/                   # Yoga 래퍼
│   └── termio/                   # ANSI/CSI/OSC/SGR 시퀀스
├── components/
│   ├── design-system/            # ThemedBox, Dialog, Pane, Tabs 등
│   ├── messages/                 # 메시지 타입별 컴포넌트
│   ├── Messages.tsx              # 메시지 목록 관리
│   ├── Message.tsx               # 메시지 타입 디스패처
│   ├── Markdown.tsx              # 마크다운 렌더링
│   ├── BaseTextInput.tsx         # 텍스트 입력 기반
│   ├── ToolUseLoader.tsx         # 도구 호출 로더
│   ├── VirtualMessageList.tsx    # 가상 스크롤 목록
│   └── FullscreenLayout.tsx      # 전체화면 레이아웃
├── hooks/
│   ├── useVirtualScroll.ts       # 가상 스크롤 로직
│   ├── useVimInput.ts            # Vim 에뮬레이션
│   ├── usePasteHandler.ts        # 붙여넣기 감지
│   ├── useGlobalKeybindings.tsx  # 전역 키바인딩
│   └── useSearchInput.ts         # 검색 입력
├── vim/
│   ├── types.ts                  # 상태 머신 타입
│   ├── motions.ts                # 모션 해석
│   ├── operators.ts              # 연산자 실행
│   ├── textObjects.ts            # 텍스트 오브젝트
│   └── transitions.ts            # 상태 전이
├── buddy/
│   ├── companion.ts              # 컴패니언 생성 (PRNG)
│   ├── sprites.ts                # ASCII 스프라이트
│   ├── types.ts                  # 타입 정의
│   ├── CompanionSprite.tsx       # 스프라이트 렌더링 컴포넌트
│   └── useBuddyNotification.tsx  # 알림
├── screens/
│   ├── REPL.tsx                  # 메인 대화 화면
│   ├── Doctor.tsx                # 진단 화면
│   └── ResumeConversation.tsx    # 세션 복원
└── utils/
    ├── theme.ts                  # 테마 정의 (색상 팔레트)
    └── systemTheme.ts            # OS/터미널 테마 감지
```
