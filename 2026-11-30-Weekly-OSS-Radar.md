# Weekly OSS Radar - 2026-11-30

> Auto-generated on 2026-11-30 05:02 KST

---

## 1. [oh-my-mermaid/oh-my-mermaid](https://github.com/oh-my-mermaid/oh-my-mermaid)

> Turn complex codebases into clear, navigable architecture diagrams with Claude Code.

- **Stars**: 3,405
- **Language**: TypeScript
- **Topics**: ai, architecture, claude-code, claude-code-skill, cli, codebase-visualization, developer-tools, diagrams, documentation, mermaid
- **License**: MIT

### 한줄 요약
oh-my-mermaid(`omm`)는 Claude Code 같은 AI 코딩 도구가 코드베이스를 분석해 탐색 가능한 Mermaid 아키텍처 다이어그램과 문서를 `.omm/` 디렉터리에 자동 생성해 주는 TypeScript CLI입니다.

### 주요 기능
- `/omm-scan` 스킬로 코드베이스를 분석해 구조, 데이터 흐름, 외부 연동 등 여러 **perspective**(관점)별 다이어그램을 생성합니다.
- 복잡한 노드는 재귀적으로 하위 요소로 분석하며, 파일시스템 계층이 곧 트리 구조입니다.
- `omm view`로 인터랙티브 뷰어를 열고, `omm export`로 Markdown/Mermaid로 내보냅니다.
- 요소마다 `description`, `diagram`, `context`, `constraint`, `concern`, `todo`, `note`의 최대 7개 필드를 가집니다.
- `omm login && omm link && omm push`로 ohmymermaid.com 클라우드에 저장하고 팀과 공유합니다.

### 사용 시나리오
신규 팀원 온보딩, 낯선 레거시 코드 파악, AI가 대량 생성한 코드의 구조 이해에 쓸 수 있습니다. `.omm/`을 Git에 커밋하면 팀원과 각자의 AI 어시스턴트가 같은 아키텍처 이해를 공유합니다. 기능 추가나 리팩터링 후 재스캔하면 문서가 코드와 어긋나는 것을 막을 수 있습니다.

### 기술 스택
TypeScript 기반 npm 패키지(`npm install -g oh-my-mermaid`)이며 라이선스는 MIT입니다. 출력은 Mermaid(`.mmd`)와 Markdown 파일입니다. 분석은 AI 도구가 수행하고 omm은 스킬 등록, 뷰어, 내보내기를 맡는 구조입니다. Claude Code, Codex, Cursor, OpenClaw, Antigravity, Gemini CLI를 지원하며, 프로젝트별 `.omm/viewer.css`로 뷰어 스타일을 바꿀 수 있습니다.

### 주목 이유
"AI는 코드를 몇 초 만에 쓰지만 사람은 이해하는 데 몇 시간이 걸린다"는 문제의식이 바이브 코딩 시대의 이해 격차(comprehension gap)와 맞닿아 있습니다. Claude Code 스킬 생태계와 멀티 AI 도구 지원이 맞물려 3,405 stars를 얻었습니다. 한국어를 포함한 5개 언어 README와 `omm config language` 설정도 확산에 도움이 됩니다.

### 실용성 평가
설치가 `npm install -g oh-my-mermaid && omm setup` 한 줄이고 워크플로가 단순해 바로 써볼 수 있습니다. 다만 다음 점에 주의해야 합니다.
- 결과 품질은 사용하는 AI 모델의 분석 능력에 좌우됩니다.
- 대형 레포는 재귀 분석에 토큰과 시간이 많이 들 수 있습니다.
- 클라우드 push 시 코드 구조 정보가 외부로 나가므로 보안 정책 확인이 필요합니다.
- 로드맵 문서가 따로 있어 아직 발전 중인 프로젝트로 보입니다.

---

## 2. [iwe-org/iwe](https://github.com/iwe-org/iwe)

> Markdown knowledge graph — LSP for your editor, CLI + MCP memory for your AI agents

- **Stars**: 1,854
- **Language**: Rust
- **Topics**: ai-agents, ai-memory, cli, helix, knowledge-graph, knowledge-management, language-server, local-first, lsp, markdown, mcp, neovim, note-taking, notes, okf, pkm, productivity, rust, zed
- **License**: Apache-2.0

### 한줄 요약
IWE는 Markdown 파일 폴더를 지식 그래프로 바꿔, 에디터에서는 LSP로, AI 에이전트에서는 CLI와 MCP 서버로 다룰 수 있게 해 주는 Rust 기반 로컬 우선 도구입니다(Apache-2.0, 1,854 stars).

### 주요 기능
- **포함 링크 기반 계층 구조**: 한 줄짜리 링크로 상위·하위 주제를 표현합니다. 한 노트가 여러 부모에 속할 수 있고, 검색할 때 부모 문맥도 함께 가져올 수 있습니다.
- **LSP 에디터 기능**: 정의 이동, 백링크, 자동완성, hover 미리보기, inlay hint, 포맷을 지원합니다. Neovim, Helix, VS Code, Zed에서 쓸 수 있습니다.
- **리팩터링**: rename, extract, inline, delete를 하면 모든 링크 참조가 함께 갱신됩니다.
- **CLI/MCP**: `find`, `retrieve`, `tree`, `update`, `schema` 명령을 제공하고, `iwec`가 MCP 서버 역할을 합니다.
- **검증된 쓰기**: 문서 타입별 스키마로 frontmatter와 구조를 검증합니다. 수정 가능한 범위를 선언하면 불일치 시 쓰기 전에 중단됩니다.

### 사용 시나리오
개인 노트나 프로젝트 문서에서 "Q1에 승인된 결정 전체"나 "특정 하위 트리의 draft"처럼 DB식 질의를 하고 싶을 때 씁니다. Claude Code, Codex, Cursor 같은 에이전트에 장기 메모리 저장소로 연결하는 용도도 있습니다. Dev Workspace 같은 템플릿으로 코딩 에이전트가 관리하는 프로젝트 지식베이스를 만들 수도 있습니다.

### 기술 스택
- 언어는 Rust이고, 크레이트는 `iwe`(CLI), `iwes`(LSP), `iwec`(MCP) 세 개입니다.
- DB, 클라우드, 계정이 필요 없고 일반 `.md` 파일만 사용합니다.
- 노트 2만 개의 그래프를 노트북에서 1초 안에 빌드한다고 합니다.
- 설치는 brew, npm, cargo로 할 수 있습니다.
- macOS용 네이티브 SwiftUI 앱(iWe for Mac)이 있고, 같은 Rust 엔진을 씁니다.

### 주목 이유
"AI 에이전트 메모리"와 MCP 생태계가 커지는 흐름에 맞습니다. 벡터 유사도 대신 구조 기반 검색을 내세우고, 자체 AI 없이 이미 쓰는 에이전트와 함께 동작합니다. Claude Code 플러그인, Mac 앱, 워크스페이스 템플릿 등 사용 진입로도 빠르게 늘고 있습니다.

### 실용성 평가
`brew install` 후 `iwe init`만 하면 바로 시작할 수 있고, 문서와 에디터 플러그인도 갖춰져 있어 실사용 가능성이 높습니다. 다만 공식 지원 통합 경로는 CLI와 MCP뿐입니다. 포함 링크 규칙을 익혀야 하고, README에서도 marksman, Obsidian 등과 비교해 약한 부분이 있다고 밝힙니다. Mac 앱은 macOS 15 이상만 지원합니다. 스키마와 MCP 설정은 직접 구성해야 하므로 도입 초기에는 약간의 학습 비용이 듭니다.

---

## 3. [eval-exec/neomacs](https://github.com/eval-exec/neomacs)

> NEO Emacs (WIP): GPU powered Emacs written in Rust with a modern display engine. Aiming for modern design & multi-threaded Elisp, 10x performance, zero-pause concurrent GC and 100% Emacs compatibility.

- **Stars**: 1,841
- **Language**: Rust
- **Topics**: editor, elisp, emacs, lambda, lisp, neomacs, neovim, productivity, rust, terminal, vim, wgpu, winit
- **License**: GPL-3.0

### 한줄 요약
NEO Emacs(Neomacs)는 GNU Emacs의 약 30만 줄 C 코어를 Rust로 재구현하고 디스플레이 엔진을 wgpu 기반 GPU 렌더링으로 바꾼 하드 포크 프로젝트입니다. 기존 `init.el`과 패키지와의 100% 호환을 목표로 합니다.

### 주요 기능
- **GPU 디스플레이 엔진**: wgpu(Vulkan·Metal·DX12·GL)로 렌더링합니다. 약 50,000줄의 `xdisp.c`를 약 4,000줄의 Rust로 대체했습니다.
- **버퍼 내 리치 미디어**: 인라인 4K 비디오(GStreamer + VA-API, DMA-BUF zero-copy), GPU 디코딩 이미지, WPE WebKit 브라우저, Alacritty 기반 터미널을 지원합니다.
- **애니메이션**: 커서 8종, 스크롤 21종, 버퍼 전환 10종을 Elisp로 설정할 수 있고, WGSL 셰이더까지 해킹할 수 있습니다.
- **순수 Rust 코어**: Elisp 평가기, 바이트코드 VM, GC(기본 세대별 GEN1), portable dump를 구현했습니다.
- **GUI/TTY 겸용과 헤드리스 데몬**: `neomacs -nw`와 데몬 모드를 지원합니다.

### 사용 시나리오
Doom Emacs 같은 기존 설정을 유지하면서 부드러운 애니메이션과 GPU 렌더링을 쓰고 싶을 때 적합합니다. 에디터 안에서 영상, 이미지, 웹, 터미널을 함께 보는 워크플로나 Emacs 내부 구조 실험에도 쓸 수 있습니다. Docker 이미지(`evalexec/neomacs`)로 배치·터미널 환경에도 배포할 수 있습니다.

### 기술 스택
Rust 기반이고 wgpu, winit, cosmic-text를 사용합니다. 스레드는 Emacs 스레드(Elisp 런타임·에디터 상태)와 렌더 스레드(GPU) 두 개로 나뉩니다. Lisp 트리는 `emacs-31.1`과 동기화되어 있고, GNU Emacs를 테스트 오라클로 삼아 동작을 대조합니다. 라이선스는 GPL-3.0이며 빌드는 `cargo xtask fresh-build --release`와 Nix 개발 셸을 지원합니다.

### 주목 이유
Neovide의 애니메이션에서 영감을 받았습니다. 최근 "Rust로 다시 쓰는 핵심 도구"와 GPU 가속 에디터 흐름 속에서 Emacs 재작성이라는 야심 찬 시도로 관심을 받고 있습니다. 현재 star는 1,841개이고 v0.0.2x대 릴리스가 이어지고 있습니다. deb·rpm·AppImage·Homebrew·Gentoo overlay 등 배포 채널도 빠르게 늘었습니다. 목표로 내세운 멀티스레드 Elisp와 zero-pause GC도 화제가 되는 요인입니다.

### 실용성 평가
README가 직접 WIP임을 밝히고 있습니다. GNU Emacs 호환성은 약 95% 수준이고, macOS·Windows는 실험적이며, 멀티스레드 Elisp와 성능 목표(10x)는 아직 연구·프로파일링 단계입니다. 일상 주 에디터로 쓰기에는 이르고, 호환성 테스트나 기능 체험용으로 설치해 보기 좋습니다. 사용할 때는 GNU Emacs를 롤백용으로 함께 설치해 두는 것이 안전하고, 설정 호환 문제는 이슈로 제보하는 것이 좋습니다.

---

## 4. [FriesI23/mhabit](https://github.com/FriesI23/mhabit)

> Open-source Flutter habit tracker with smart scoring, WebDAV sync, local-first storage, privacy-focused design, and support for Android, iOS, Windows, macOS, and Linux.

- **Stars**: 1,724
- **Language**: Dart
- **Topics**: android, cross-platform, dart, flutter, goal-tracking, habit-tracker, habit-tracking, ios, linux, local-first, macos, material3, micro-habit, offline-first, open-source, privacy-focused, productivity, self-improvement, webdav, windows
- **License**: Apache-2.0

### 한줄 요약
**Table Habit(FriesI23/mhabit)**은 계정 없이 오프라인에서도 동작하고 WebDAV로 기기 간 동기화하는, Flutter 기반 무료 오픈소스 습관 트래커입니다.

### 주요 기능
- **스마트 스코어링**: 단순 연속 달성(streak)이 아니라 꾸준함을 점수화합니다. "하는 습관"과 "하지 않는 습관"에 별도 모델을 적용하고, 성장 곡선 차트로 보여 줍니다.
- **WebDAV 동기화**: Nextcloud, Koofr, 자체 호스팅 서버를 지원합니다. 벤더 종속이 없고 데이터는 사용자가 직접 소유합니다.
- **깊은 커스터마이징**: 습관별 색상, 접이식 그룹, 드래그 앤 드롭 정렬, Material 3 및 Dynamic Color 테마를 제공합니다.
- **데이터 이동성**: JSON 가져오기/내보내기와 Loop Habit Tracker 마이그레이션을 지원합니다.
- **글로벌 지원**: Weblate 커뮤니티 번역으로 18개 이상 언어를 지원하며, RTL(아랍어, 히브리어, 페르시아어)도 됩니다.

### 사용 시나리오
- 광고나 텔레메트리 없이 개인 습관을 기록하고 싶은 프라이버시 중시 사용자에게 맞습니다.
- Nextcloud를 운영하는 사람이 스마트폰과 PC에서 같은 습관 데이터를 쓰는 경우에 적합합니다.
- Loop Habit Tracker 사용자가 크로스플랫폼, 특히 iOS와 데스크톱으로 옮겨 가려는 경우에도 쓸 수 있습니다.
- 작은 습관(micro habit)을 장기간 추적하며 성장 추이를 분석하려는 경우에 유용합니다.

### 기술 스택
- **Flutter 3.47.9 / Dart**, SQLite(로컬 저장), Provider(상태 관리)를 사용합니다.
- local-first, offline-first 구조입니다.
- 직접 개발한 Simple WebDAV Client와 Simple Heatmap Calendar 패키지를 활용합니다.
- 지원 플랫폼은 Android, iOS, macOS, Windows, Linux입니다. 배포 채널은 Google Play, App Store, F-Droid, Flathub, Microsoft Store, Homebrew, Scoop입니다.
- 라이선스는 Apache-2.0입니다.

### 주목 이유
- 현재 **Stars 1,724개**이고, GitHub Trending 일간 4위와 Trendshift Dart 부문 일간 1위에 올랐습니다. HelloGitHub에도 소개되었습니다.
- 클라우드 종속 앱에 대한 피로감, 프라이버시, 셀프호스팅, local-first 트렌드와 맞아떨어집니다.
- iOS 홈 화면 위젯(베타)이 추가되었고, 대부분의 주요 앱스토어에 배포되어 접근성이 높습니다.

### 실용성 평가
- 스토어와 패키지 매니저로 바로 설치할 수 있고, 앱스토어 정식 배포와 CI, 다국어 지원을 갖춰 성숙도가 높습니다.
- 주의점은 세 가지입니다.
  - 1인 인디 프로젝트라 장기 유지보수 위험이 있습니다.
  - iOS 위젯은 아직 베타입니다.
  - WebDAV 서버를 직접 준비해야 합니다.
- 습관 관리를 위한 프라이버시 중심 대안으로 바로 써 볼 만합니다.

---

## 5. [zephyr4123/snug](https://github.com/zephyr4123/snug)

> 让远程 Mac 在任意设备上获得原生级体验。支持 UU远程、CrossDesk 与向日葵（官方适配版）的显示与触控增强：手机、平板、电脑各有专属屏幕，画面铺满、字号随屏，原生触屏手势，App 资源库。Make your remote Mac native on any device: display and touch enhancements for UU Remote, CrossDesk and Sunlogin (official port), with a dedicated screen for every phone, tablet and computer, native touch gestures and an App Library.

- **Stars**: 1,593
- **Language**: Swift
- **Topics**: android, crossdesk, gestures, ipad, iphone, macos, macos-app, menubar-app, multi-monitor, productivity, remote-control, remote-desktop, sunlogin, swift, swiftui, tablet, uu-remote, virtual-display, window-management
- **License**: MIT

### 한줄 요약
Snug는 원격 Mac을 휴대폰·태블릿·PC 어디서든 네이티브처럼 쓸 수 있게, 기기마다 전용 가상 화면과 터치 제스처를 제공하는 macOS 메뉴바 앱입니다. UU远程, CrossDesk, Sunlogin(向日葵)을 지원합니다.

### 주요 기능
- **기기별 전용 가상 화면**: 폰, 태블릿, PC마다 비율이 맞는 화면을 최대 4개까지 만듭니다. 검은 여백 없이 화면이 꽉 차고 글자 크기도 화면에 맞게 커집니다.
- **네이티브 터치 제스처**: 한 손가락 스크롤(관성 포함), 길게 누른 채 드래그로 텍스트 선택, 길게 눌렀다 떼면 우클릭 메뉴가 열립니다.
- **App 라이브러리**: iPhone의 App 보관함처럼 Mac의 앱과 창을 검색, 실행, 전환, 종료합니다. 병음 초성 검색도 됩니다.
- **해상도 조절·스크린샷**: 비율은 유지한 채 해상도를 조정합니다. 스크린샷은 창 원본을 클립보드에 저장합니다.
- **기기 라이브러리**: 휴대폰 785종과 태블릿 46종, Mac 13종이 내장돼 있습니다.

### 사용 시나리오
- 외출 중 iPhone이나 iPad로 집이나 사무실 Mac의 터미널에서 Claude Code나 Codex 작업을 이어갑니다.
- 모니터 없는 Mac mini나 Mac Studio를 원격으로 쓸 때 컨트롤러 해상도에 맞는 데스크톱을 얻습니다.
- 키보드나 트랙패드 없이 태블릿 터치만으로 Mac을 조작합니다.

### 기술 스택
- **언어**: Swift 6, SwiftUI. macOS 14 이상에서 동작하고 Apple Silicon과 Intel을 모두 지원합니다.
- **구조**: `SnugCore`(순수 로직), `SnugSystem`(시스템 API), `Snug`(UI)의 3계층입니다. 원격 툴 연동은 `Sources/Remotes`의 어댑터로 분리돼 있어 교체할 수 있습니다.
- **핵심 기술**: `CGVirtualDisplay` 가상 디스플레이와 접근성(Accessibility) API를 사용합니다. 라이선스는 MIT입니다.

### 주목 이유
UU远程가 2026년 12월 1일부터 다중 화면과 가상 화면 기능을 VIP 전용으로 전환합니다. 그 시점을 앞두고 대안으로 관심이 커졌습니다. 향일규(Sunlogin) 공식 포트와 CrossDesk 지원이 추가됐고, Windows 커뮤니티 포트도 3종 나와 있습니다. 현재 star는 1,593개입니다. 원래 UUyc-companion 프로젝트에서 이어진 포크로, 2.0부터 휴대폰 화면 중심으로 재설계했습니다.

### 실용성 평가
공증(notarize)된 DMG로 바로 설치할 수 있고 자동 업데이트도 지원합니다. 데이터 수집은 없고, 업데이트 확인 때만 서버에 연결합니다. 다만 몇 가지 주의할 점이 있습니다.
- macOS 비공개 API에 의존하므로 OS 메이저 업데이트 후 동작하지 않을 수 있습니다.
- 원격 툴과 무관한 비공식 프로젝트라서, 원격 툴이 업데이트되면 일부 기능이 영향을 받을 수 있습니다.
- UU远程는 한 번에 한 기기만 제어할 수 있고, Mac 쪽에는 화면이 최대 5개까지만 표시됩니다.
- CrossDesk는 시작할 때만 디스플레이를 인식하므로, 화면을 추가하면 CrossDesk를 재시작해야 합니다.

---
