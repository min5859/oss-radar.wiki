# Weekly OSS Radar - 2026-12-24

> Auto-generated on 2026-12-24 05:02 KST

---

## 1. [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev)

> UI motion agent, a library of 43+ crafted transitions, a skill that fits your workflow.

- **Stars**: 7,852
- **Language**: HTML
- **Topics**: design, motion, motionskill, product, skill, ui-design, ux, ux-design
- **License**: NOASSERTION

### 한줄 요약
Transitions.dev는 복사해서 바로 쓸 수 있는 UI 모션용 CSS 트랜지션 라이브러리입니다. AI 코딩 에이전트용 skill, CLI, 실시간 보정 도구(Refine)도 함께 제공합니다.

### 주요 기능
- **재사용 CSS 트랜지션**: 카드 리사이즈, 숫자 pop-in, 모달, 드롭다운, 성공 체크, 에러 shake 등이 있습니다. README 표에는 12개가 나오고, 설명 문구에는 "43+"와 "eighteen"이 함께 나옵니다. 문서 간 수치가 서로 다릅니다.
- **독립형 스니펫**: `:root` CSS 변수와 `t-*` 네임스페이스 클래스를 쓰고, `prefers-reduced-motion` 대응이 들어 있습니다.
- **CLI**: `npx transitions-dev add card-resize`처럼 설치합니다. 무료 항목은 계정 없이 쓰고, Pro 항목은 브라우저 device flow 로그인 후 받습니다.
- **에이전트 skill**: `npx skills add Jakubantalik/transitions.dev`로 Cursor, Claude Code, Codex 등에 설치합니다. UI가 AI로 생성되는 듯한 효과(`transitions-ui-generation`)도 포함합니다.
- **Refine**: `npx transitions-refine live`로 실행 중인 앱에 타임라인과 패널을 주입합니다. 에이전트가 기존 모션을 토큰에 맞게 정렬하거나 대체해 줍니다.

### 사용 시나리오
- 프론트엔드 개발자가 모달, 드롭다운 같은 컴포넌트에 완성도 높은 모션을 빠르게 적용할 때
- AI가 만든 밋밋한 UI 모션을 일관된 모션 토큰으로 다듬을 때
- 로딩 구간에 "에이전트가 UI를 생성하는 중" 연출을 넣을 때

### 기술 스택
- 언어: HTML, CSS, 바닐라 JS (저장소 언어는 HTML로 집계됨)
- 도구: Node 기반 npm 패키지 `transitions-dev`(CLI)와 `transitions-refine`
- 구조: `index.html`의 템플릿에서 `build/extract.mjs`로 skill 파일을 자동 생성하므로 데모와 스니펫이 항상 일치합니다. 프레임워크 의존성이 없는 런타임을 씁니다.

### 주목 이유
- Star가 7,852개로 매우 빠르게 늘고 있습니다.
- "에이전트 skill"로 디자인 지식을 배포하는 흐름이 AI 코딩 도구 생태계에서 뜨고 있습니다. 이 프로젝트는 그 흐름의 대표 사례입니다.
- 모션 디자인이라는 틈새 영역을 CLI, skill, 라이브 도구로 묶어 제공합니다.

### 실용성 평가
- 무료 트랜지션은 복붙이나 CLI로 즉시 쓸 수 있고 진입 장벽이 낮습니다.
- 라이선스가 `NOASSERTION`이고 커스텀 조건이 있습니다. 상업적 사용은 가능하지만, 경쟁 라이브러리로 재배포하는 것은 금지됩니다. CLI, agent, Refine만 MIT입니다.
- 일부 트랜지션은 Pro(유료·로그인)입니다.
- README의 개수 표기가 일관되지 않아, 도입 전에 실제 제공 목록을 `npx transitions-dev list`로 확인해야 합니다.

---

## 2. [stencil-hq/tern](https://github.com/stencil-hq/tern)

> ⌥ Terminal with the workspace wired in. Built by Stencil Labs.

- **Stars**: 3,010
- **Language**: Rust
- **Topics**: ai-agents, cross-platform, developer-tools, gpu-rendering, remote-terminal, rust, terminal, terminal-emulator, terminal-multiplexer
- **License**: MIT

### 한줄 요약
Tern은 Stencil Labs가 순수 Rust로 만든 네이티브 멀티플렉싱 터미널입니다. 웹뷰나 Chromium 없이 자체 UI 스택(retained DOM, CSS 엔진, GPU 렌더러)으로 동작하며, 세션이 창이 닫혀도 유지됩니다.

### 주요 기능
- **세션 영속성**: 세션 데몬이 pane을 관리하므로 창을 닫거나 재부팅해도 디렉터리, 화면, 스크롤백이 복원됩니다. `tern remote serve`는 QUIC 기반으로 원격 서버에서 같은 기능을 제공합니다.
- **멀티 디바이스**: macOS, Windows, Linux, iPhone, iPad, Android, 브라우저(WebAssembly/WebGPU)가 한 세션에 붙어 동기화됩니다.
- **네이티브 렌더링**: Mermaid, TeX 수식, diff를 그립니다. 73개 command lens가 `git`, `cargo`, `docker`, `kubectl` 출력을 표와 트리로 바꿉니다. kitty 프로토콜과 tmux control mode도 지원합니다.
- **13개 내장 block**: git 클라이언트, 브라우저, Jupyter, SQLite 뷰어, 칸반, 에디터(LSP, Vim 모드), Claude Code, Codex, Copilot 등 에이전트 채팅.
- **확장성**: Luau 플러그인과 Rust, Python, Go, TypeScript SDK를 제공합니다.

### 사용 시나리오
원격 서버 작업을 끊김 없이 이어가고 싶을 때 씁니다. 데스크톱에서 하던 작업을 폰이나 브라우저로 이어받는 것도 가능합니다. AI 에이전트(omp, Claude Code 등)를 돌리면서 diff, 문서, 노트북을 터미널 옆에서 바로 확인하는 개발 워크플로에도 맞습니다. tmux와 별도 GUI 도구를 대체하려는 경우도 해당합니다.

### 기술 스택
언어는 Rust(nightly 고정)이고 라이선스는 MIT입니다. GPU 백엔드는 Metal, Direct3D 11, Vulkan, OpenGL, WebGPU 5종입니다. 자체 crate로 `stencil-ui`, `stencil-layout`, `stencil-css`, `stencil-text`, `stencil-gfx`를 두었고 플러그인은 Luau 샌드박스 VM에서 돌립니다. 원격 연결은 QUIC과 post-quantum 키를 씁니다. UI는 43개 언어를 지원합니다.

### 주목 이유
Electron 기반 도구에 대한 피로감과 AI 에이전트용 터미널 수요가 맞물렸습니다. 벤치마크(2026-12)에서 Ghostty와 비교해 8개 입력 중 6개에서 처리량이 높고 피크 메모리는 8개 모두 낮았다고 합니다. UI 벤치마크에서는 Electron, GPUI, Rune보다 프레임당 CPU 시간이 적었다고 합니다. 현재 Star는 3,010개입니다.

### 실용성 평가
`curl` 한 줄로 설치하고 자동 업데이트도 지원하며 7개 플랫폼 빌드가 있어 바로 써 볼 수 있습니다. 다만 기능 범위가 매우 넓고 자체 UI 스택이라 안정성과 접근성은 장기간 검증이 더 필요합니다. 벤치마크는 제작자가 직접 공개한 결과입니다. Ghostty는 총 CPU 시간이 6개 입력에서 더 낮았습니다. 소스 빌드에는 nightly 툴체인이 필요하고, 원격 연결은 Stencil relay에 의존합니다. 도입 전에 이 점을 확인하세요.

---

## 3. [manuelernestog/weektodo](https://github.com/manuelernestog/weektodo)

> WeekToDo is a Free and Open Source Minimalist Weekly Planner and To Do list App focused on privacy.  Available for Windows, Mac, Linux or online.

- **Stars**: 2,211
- **Language**: Vue
- **Topics**: calendar, linux, macos, productivity, task-manager, tasks, taskscheduler, to-do-list, todo-app, todo-list, weekly-planner, windows
- **License**: GPL-3.0

### 한줄 요약
WeekToDo는 프라이버시를 중시하는 무료 오픈소스 미니멀 주간 플래너 겸 To-Do 앱입니다. Windows, macOS, Linux 데스크톱 앱과 웹 버전을 모두 제공합니다.

### 주요 기능
- 주 단위 보드에서 커스텀 To-Do 리스트를 관리하고, Drag and Drop으로 작업을 옮깁니다.
- Sub-tasks, Markdown, 작업 색상, 작업 시간, 반복 작업(Recurring Tasks)을 지원합니다.
- 알림과 리마인더를 제공하며, 월간 캘린더 뷰(읽기 전용)에서 해당 주로 빠르게 이동할 수 있습니다.
- Light/Dark 모드, 다국어 UI, 사용자 정의 가능한 인터페이스를 갖췄습니다.
- 데이터는 Local Storage에 저장해 외부 서버로 보내지 않습니다.

### 사용 시나리오
개인 일정과 할 일을 주 단위로 정리하려는 사람에게 맞습니다. 클라우드 계정 없이 로컬에서 작업을 관리하고 싶은 프라이버시 중시 사용자, 프로젝트별 리스트로 업무와 개인 일정을 나누려는 직장인과 학생도 쓸 수 있습니다. 설치 없이 웹에서 바로 써 보거나 snap으로 Linux에 설치할 수도 있습니다.

### 기술 스택
- 언어와 프레임워크: Vue 3.x(저장소 주 언어는 Vue)
- 데스크톱 패키징: Electron
- 빌드와 실행: Node.js(v16 권장), Yarn, Docker(`docker-compose up`)로 개발 환경 구성
- 구조: 브라우저 Local Storage 기반의 클라이언트 중심 구조이며, 웹 버전과 Electron 네이티브 버전이 같은 코드를 공유합니다.
- 라이선스: GPL-3.0

### 주목 이유
GitHub star는 2,211개입니다. 생산성 도구에서 SaaS 대신 로컬 우선(local-first)·프라이버시 중심의 오픈소스를 찾는 흐름과 맞물려 있습니다. 교차 플랫폼 지원과 미니멀한 UI가 장점입니다. 후원자도 확보해 개발이 꾸준히 이어지는 편입니다.

### 실용성 평가
데스크톱 설치 파일, snap, 웹 버전이 이미 있어 바로 쓸 수 있고, 기능 범위도 개인용 주간 플래너로는 충분합니다. 다만 README 로드맵 기준으로 기기 간 Sync, 모바일 버전, Workspaces, Themes는 아직 구현 전입니다. 데이터가 로컬에만 저장되므로 여러 기기를 쓰거나 팀 협업이 필요하면 맞지 않습니다. 백업도 직접 챙겨야 합니다. 월간 캘린더 뷰가 읽기 전용이라는 점과 GPL-3.0 라이선스 조건도 확인해야 합니다.

---

## 4. [DayuanJiang/PecoFence](https://github.com/DayuanJiang/PecoFence)

> A free, open-source Stardock Fences alternative for Windows 11 and 10. Glass fences, live folders, tabs, Peek. Rust, a few MB of RAM at rest, 11 languages, portable.

- **Stars**: 1,954
- **Language**: Rust
- **Topics**: desktop, desktop-organizer, direct2d, fences, productivity, rust, windows, windows-11
- **License**: Apache-2.0

### 한줄 요약
PecoFence는 Windows 10/11용 무료 오픈소스 Stardock Fences 대체 도구입니다. 바탕화면 아이콘을 유리 질감의 패널(fence)로 정리하고, 내장 CLI로 AI 에이전트가 설정을 제어할 수 있습니다.

### 주요 기능
- **AI + CLI**: `pecofence-cli`를 통해 Claude Code, Codex, Cursor 같은 에이전트가 테마, 투명도, fence 레이아웃, 정렬 규칙을 직접 설정합니다. `describe`로 JSON Schema 기반 명령 카탈로그를 제공합니다.
- **자동 정렬 규칙과 Smart fence**: 확장자, 이름, 크기, 시간 기준으로 새 파일을 자동 분류합니다. 저장된 검색 결과를 실시간으로 보여주는 fence도 있습니다(예: 최근 7일 다운로드).
- **탭, Peek, 검색**: 여러 fence를 탭으로 묶을 수 있습니다. `Ctrl+Alt+Space`로 Peek를 열어 즉시 검색하고, Everything 연동으로 PC 전체를 검색합니다.
- **가상 데스크톱별 fence, Live folder, 플러그인 스토어**: 메모, 시계, 날씨, 할 일 등을 설치할 수 있습니다. Liquid Glass와 Fluent 테마도 지원합니다.
- **복구 수단**: 레이아웃 스냅샷, 일일 백업, 설정 import/export, Ctrl+Z 되돌리기를 제공합니다.

### 사용 시나리오
프로젝트별로 파일을 fence와 탭으로 분리해 두면 작업 전환이 쉽습니다. PDF나 다운로드 파일이 쌓이는 바탕화면에는 규칙을 걸어 자동 정리할 수 있습니다. 에이전트에게 "PDF를 Docs fence에 모으고 다크 모드로 바꿔줘"처럼 자연어로 지시하는 사용 방식도 가능합니다. 열기/저장 대화상자에서는 탐색기에서 열어 둔 폴더로 바로 이동할 수 있습니다.

### 기술 스택
- **Rust** 네이티브 앱이며 Direct2D로 렌더링합니다.
- 유휴 시 메모리 사용량은 약 2~5MB입니다.
- 설정 패널은 **WebView2**로 구현했고, 필요할 때만 로드합니다.
- 설정은 `%APPDATA%\PecoFence\config.json`에 저장합니다. `--portable` 옵션을 쓰면 실행 파일 옆 `config` 폴더에 저장합니다.
- 11개 언어를 지원하고 라이선스는 Apache-2.0입니다.

### 주목 이유
Stars는 **1,954개**입니다. 유료인 Stardock Fences의 무료 대안이라는 점과, 데스크톱 설정을 AI 에이전트 CLI로 제어한다는 점이 요즘 "agent-ready" 도구 흐름과 맞아 관심을 받는 것으로 보입니다. 가벼운 Rust 구현도 장점입니다. Microsoft Store, winget, 포터블 ZIP, 설치 프로그램 등 배포 채널이 다양하고 SignPath 코드 서명도 적용했습니다.

### 실용성 평가
Microsoft Store나 winget으로 바로 설치할 수 있어 즉시 쓸 수 있습니다. 기능이 풍부하고 문서화도 잘 되어 있습니다. 다만 주의할 점이 있습니다.
- Windows 전용입니다(Windows 10 1809 이상, Windows 11 22H2 이상).
- ZIP과 설치 프로그램은 서명되지 않아 SmartScreen 경고가 뜰 수 있습니다.
- 설정 화면에는 WebView2 런타임이 필요합니다.
- 업데이트 확인과 사용 통계 전송이 기본값이며, Settings에서 끌 수 있습니다.
- 프로젝트가 비교적 새롭고 1인 메인테이너 체제입니다.

---

## 5. [MoizIbnYousaf/ai-agent-skills](https://github.com/MoizIbnYousaf/ai-agent-skills)

> Universal skill installer and package manager for AI coding agents. One command, 12+ runtimes. npx ai-agent-skills

- **Stars**: 1,177
- **Language**: JavaScript
- **Topics**: agent-skills, ai-agents, claude-code, cli, codex, cursor, developer-tools, mcp, productivity
- **License**: MIT

### 한줄 요약
`ai-agent-skills`는 Claude Code, Codex, Cursor 등 12개 이상의 AI 코딩 에이전트용 스킬을 `npx` 명령 하나로 설치하고 관리하는 패키지 매니저 겸 큐레이션 라이브러리입니다.

### 주요 기능
- `npx ai-agent-skills`를 실행하면 터미널에서 책장(bookcase) 형태의 TUI 브라우저가 열립니다. 키보드와 마우스로 검색, 열람, 설치를 할 수 있습니다.
- `install`, `uninstall`, `sync`, `check`, `doctor` 등의 명령으로 스킬을 관리합니다. `--agent` 옵션으로 cursor, codex, copilot, gemini, goose, opencode 등을 대상으로 지정할 수 있습니다. `--dry-run`과 `--list`도 지원합니다.
- 225개 스킬을 6개 선반(Frontend, Backend, Mobile, Workflow, Agent Engineering, Marketing)과 10개 컬렉션으로 분류해 제공합니다.
- `init-library`, `add`, `build-docs`로 팀 전용 스킬 라이브러리를 만들어 GitHub에 배포할 수 있습니다.
- 모든 명령이 `--format json`을 지원하고, MCP 서버(`mcp`)로 에이전트가 브라우저를 읽기 전용으로 탐색할 수 있습니다.

### 사용 시나리오
- 새 프로젝트에서 `frontend-design`, `mcp-builder`, `pdf` 같은 검증된 스킬을 빠르게 갖추고 싶을 때 씁니다.
- 팀의 표준 스킬 세트를 GitHub 저장소로 관리하고 구성원이 같은 명령으로 설치하게 할 때 씁니다.
- `anthropics/skills`, `openai/skills` 같은 외부 저장소의 스킬을 설치 전에 목록으로 확인하고 선택적으로 설치할 때 씁니다.

### 기술 스택
- 언어는 JavaScript(Node.js 22 이상 필요)이고, npm으로 배포하며 라이선스는 MIT입니다.
- 스킬 225개 중 18개는 저장소에 사본으로 포함되어 오프라인 설치가 됩니다. 나머지 207개는 원저자 저장소에서 설치하므로 항상 최신 버전을 받습니다. 주간 점검으로 원본 저장소가 아직 있는지 확인합니다.
- 소스는 `cursor/plugins`(58개), `marketing-cli`(51개), `mattpocock/skills`(30개) 등 30여 개 저장소입니다.

### 주목 이유
Agent Skills 생태계가 커지면서 에이전트마다 스킬 경로와 형식이 달라 관리가 번거로워졌습니다. 이 프로젝트는 설치 방식을 하나로 통일합니다. Cursor의 pstack, Emil Kowalski, Matt Pocock 등 유명 개발자의 세트를 함께 제공한다는 점도 관심을 끌었습니다. 현재 star는 1,177개입니다.

### 실용성 평가
설치가 간단하고 문서가 잘 갖춰져 있어 바로 쓸 수 있습니다. 다만 저자가 밝힌 대로 개인 취향에 따른 선별이며 보안 검증을 거친 목록이 아닙니다. 스킬은 에이전트가 따르는 지시문이므로 설치 전에 내용을 직접 읽어야 합니다. 스킬 대부분이 외부 저장소 소유라서 원본이 바뀌거나 사라질 수 있습니다. 또 Node 22 이상이 필요합니다.

---
