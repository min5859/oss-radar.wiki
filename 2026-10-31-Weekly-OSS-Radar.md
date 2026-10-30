# Weekly OSS Radar - 2026-10-31

> Auto-generated on 2026-10-31 05:02 KST

---

## 1. [johnste/finicky](https://github.com/johnste/finicky)

> A macOS app for customizing which browser to start

- **Stars**: 5,230
- **Language**: Go
- **Topics**: browser, go, handler, macos, menu, productivity, typescript, url
- **License**: MIT

### 한줄 요약
Finicky는 URL마다 열릴 브라우저를 규칙으로 지정해 주는 macOS 앱입니다. 기본 브라우저로 등록해 두면 URL에 맞는 브라우저가 자동으로 열립니다.

### 주요 기능
- URL 패턴(와일드카드, 정규식, 커스텀 함수)에 따라 URL을 원하는 브라우저나 앱으로 라우팅합니다.
- URL을 열기 전에 rewrite할 수 있습니다. 예를 들어 HTTPS를 강제하거나 추적 파라미터를 제거하고, `x.com`을 `xcancel.com`으로 바꿀 수 있습니다.
- `~/.finicky.js` 또는 TypeScript 설정 파일로 규칙을 작성합니다.
- 여러 브라우저와 앱을 하나의 설정으로 관리합니다.
- Chrome과 Firefox 확장으로 "open with Finicky" 기능과 alt-클릭 열기를 지원합니다.

### 사용 시나리오
- 업무용 링크(LinkedIn, Google Meet)는 Chrome 업무 프로필에서, 개인용 링크(Reddit, Bluesky)는 Firefox에서 엽니다.
- 메신저나 메일에서 클릭한 링크를 용도별 브라우저로 자동 분배합니다.
- 트래킹 파라미터를 제거하거나 특정 사이트를 대체 프런트엔드로 우회합니다.

### 기술 스택
- 레포 언어는 Go이고, 설정 계층은 JavaScript/TypeScript입니다. v4에서 재작성되었습니다.
- 토픽은 browser, handler, macos, menu, productivity, typescript, url입니다.
- 라이선스는 MIT이고, 설치는 `brew install --cask finicky` 또는 GitHub releases로 합니다.
- 소스 빌드는 wiki에 문서화되어 있습니다.

### 주목 이유
- Stars는 5,230개입니다.
- v4(마일스톤 기반 릴리스)가 진행되면서 설정 문법이 새로 바뀌었고, Finicky 3에서의 마이그레이션 문서가 제공됩니다.
- 여러 브라우저와 프로필을 나눠 쓰는 워크플로가 늘면서 브라우저 라우팅 수요가 커지고 있습니다.
- 브라우저 확장 지원과 Browserosaurus 같은 도구와의 병행 사용도 관심을 받는 이유로 볼 수 있습니다.

### 실용성 평가
- macOS 전용이며, 설정 파일을 직접 작성해야 하므로 개발자에게 적합합니다.
- 설치가 간단해서 바로 쓸 수 있고, 예제 설정과 wiki 문서가 충실합니다.
- 오랜 기간 운영된 프로젝트라 성숙도는 높은 편입니다.
- v4는 릴리스가 아직 진행 중이므로 v3 설정과 호환되지 않을 수 있습니다. 업그레이드 전에 마이그레이션 가이드를 확인해야 합니다.
- 기본 브라우저 권한을 허용해야 합니다.
- GUI 선택 방식을 선호한다면 Browserosaurus와 함께 쓰는 것을 고려해 볼 만합니다.

---

## 2. [Nanako0129/sepia](https://github.com/Nanako0129/sepia)

> De-AI writing skill for any Agent Skills-compatible agent (77+ via the Skills CLI), with native plugins for Claude Code, Codex, Grok Build, and Antigravity. Narrative-architecture repair for fiction, venue-matched rules for professional prose. Based on StoryScope (arXiv:2604.03136).

- **Stars**: 3,559
- **Language**: Python
- **Topics**: agent-skills, ai-writing, antigravity, claude-code, codex, developer-tools, fiction, grok, humanizer, llm, prompt-engineering, writing-tools
- **License**: MIT

### 한줄 요약
sepia는 AI가 쓴 글의 흔적을 단어 선택이 아니라 서사 구조 수준에서 제거해 주는, 어떤 Agent Skills 호환 에이전트에서도 쓸 수 있는 De-AI 글쓰기 스킬입니다(MIT, Python, star 3,559).

### 주요 기능
- **3단계 교정 프로토콜**: 서사 구조(주제 설명 중단, 인과 사슬 완화, 실제 사물 언급) → 담화 흐름 → 표면 문체 순으로 고칩니다.
- **4가지 작업 모드**: write(작성), review(진단만), refactor(최소 수정), recreate(전면 재작성)를 지원하며, Hemingway 보이스용 `/sepia-hemingway`도 있습니다.
- **문서 유형별 규칙**: 릴리스 노트, PR 답변, 포스트모템, 티켓, 기술 문서, 장문 저널리즘에 각각 맞는 규칙을 적용합니다.
- **모델별 지문 진단**: 30개 항목 루브릭으로 Claude, GPT, Gemini, DeepSeek, Kimi의 특징을 진단합니다.
- **보이스·페르소나 합성**: Hemingway, 대만 저널리즘, Nyaneko 같은 프로필을 opt-in으로 얹을 수 있습니다.

### 사용 시나리오
AI로 초안을 쓴 소설의 구조적 티를 줄이거나, 릴리스 노트와 PR 답변, 포스트모템을 사람이 쓴 듯 다듬을 때 씁니다. 중국어(번체·간체) 글 교정이나 브랜드·작가 고유 보이스 유지에도 활용할 수 있습니다.

### 기술 스택
핵심은 하나의 표준 `SKILL.md`와 `references/` 마크다운 문서입니다. 플랫폼별 포크 없이 Claude Code, Codex, Grok Build, Antigravity, QwenPaw용 플러그인 패키징을 제공하고, Skills CLI(`npx skills add Nanako0129/sepia -g`)로 77개 이상의 에이전트에 설치할 수 있습니다. 보조 스크립트(`check_persona.py`)와 behavioral eval, version consistency CI도 갖추고 있습니다.

### 주목 이유
StoryScope(arXiv:2604.03136) 연구에 따르면 서사 구조 특징만으로 AI 소설을 macro-F1 93.2%로 탐지할 수 있고, 사람이 문체를 고쳐도 탐지율은 95.5%에서 93.9%로만 떨어집니다. sepia는 이 결과를 근거로 기존 humanizer가 놓친 층위를 다룹니다. 여기에 에이전트 스킬 생태계 확산과 멀티 플랫폼 지원이 겹치며 주목받고 있습니다.

### 실용성 평가
설치가 한 줄이고 MIT 라이선스라 바로 써볼 수 있습니다. 근거 연구를 `research/`에 공개한 점도 강점입니다. 다만 다음 점은 주의해야 합니다.
- 5개 네이티브 플랫폼 외의 에이전트에서는 실제 동작이 검증되지 않았습니다.
- "검증됨"은 설치 성공 수준을 뜻하며, 동작 검증까지 포함하지 않습니다.
- 음성 합성 인터페이스는 실험적이며 근거도 단일 사례입니다.
- 탐지 회피 목적의 사용은 윤리적으로 신중해야 합니다.

---

## 3. [expo/skills](https://github.com/expo/skills)

> A collection of AI agent skills for working with Expo projects and Expo Application Services

- **Stars**: 3,849
- **Language**: Shell
- **License**: MIT

### 한줄 요약
`expo/skills`는 Expo 팀이 공식 제공하는 AI 에이전트용 skill 모음으로, Expo 앱의 개발·배포·업그레이드·디버깅 작업을 에이전트가 올바르게 수행하도록 돕습니다.

### 주요 기능
- **Framework skill 15종**: `expo-router`, `expo-animation`, `expo-ui`, `expo-module`, `expo-upgrade` 등 오픈소스 Expo SDK·React Native 작업 가이드를 제공합니다.
- **EAS 서비스 skill 7종**: `eas-app-stores`, `eas-hosting`, `eas-workflows`, `eas-update`, `eas-observe` 등 유료 Expo Application Services 기반 작업을 다룹니다.
- **진입점 `expo-overview`**: 요청이 모호할 때 적절한 skill로 라우팅합니다.
- **Experimental skill**: 예를 들어 `expo-migrate-module`은 Swift Modules API 1.0을 2.0 매크로 API로 마이그레이션합니다.
- **Expo MCP 서버 연동**: 최신 문서 조회, `npx expo install`, EAS 빌드 실행·모니터링, 시뮬레이터 스크린샷 기능을 지원합니다.

### 사용 시나리오
- Expo Router로 탭·모달·애니메이션이 있는 화면을 만들 때
- PR마다 프리뷰 빌드를 만드는 EAS Workflow를 작성할 때
- 최신 Expo SDK로 업그레이드하고 의존성 충돌을 해결할 때
- EAS Update 롤아웃의 상태와 크래시율을 점검할 때
- 기존 웹 앱(Next.js, Vite 등)을 네이티브 앱으로 이식할 때

### 기술 스택
- 언어: 레포 언어는 Shell로 분류됩니다. 실제 콘텐츠는 `SKILL.md` 마크다운 문서 중심입니다.
- 배포 방식: Claude Code·Codex는 플러그인 마켓플레이스로, 그 외 에이전트는 `npx skills@latest add expo/skills --skill '*'`(skills CLI)로 설치합니다.
- 설계: Expo 문서, Expo CLI, EAS CLI를 source of truth로 두고 skill은 이를 적용하는 방법만 안내합니다.
- 피드백은 `@expo/agent-cli`로 제출합니다.

### 주목 이유
AI 코딩 에이전트가 확산되면서 프레임워크 공식 팀이 직접 skill과 MCP를 내놓는 흐름이 뚜렷합니다. 이 레포는 Cursor, Copilot, Windsurf, Gemini 등 다양한 에이전트를 지원하고, 현재 Star 3,849개를 기록했습니다. 무료와 유료 영역을 구분해 둔 구성도 눈에 띕니다.

### 실용성 평가
- MIT 라이선스이고 공식 프로젝트라 신뢰도가 높습니다. 설치 명령 한 줄로 바로 쓸 수 있습니다.
- 플러그인 마켓플레이스를 통해 업데이트가 관리됩니다.
- EAS 관련 skill은 유료 플랜 비용이 발생할 수 있으니 각 skill 첫머리의 비용 안내를 확인해야 합니다.
- Experimental skill은 API 변경이나 폐기 가능성이 있습니다.
- skill은 지침일 뿐이라 실제 동작은 사용하는 에이전트의 성능에 좌우됩니다.

---

## 4. [eli64s/readme-ai](https://github.com/eli64s/readme-ai)

> README file generator, powered by AI.

- **Stars**: 3,005
- **Language**: Python
- **Topics**: agents, ai, ai-agents, ai-documentation, anthropic, badge-generator, cli, developer-tools, devtools, documentation, documentation-generator, gemini, gpt, markdown, markdown-generator, python, readme, readme-generator, readme-md-generator, readme-template
- **License**: MIT

### 한줄 요약
`readme-ai`는 GitHub URL이나 로컬 경로만 주면 LLM(OpenAI, Anthropic, Gemini, Ollama)으로 구조화된 README.md를 자동 생성하는 Python CLI 도구입니다. (MIT 라이선스, 약 3,005 stars)

### 주요 기능
- **멀티 LLM 지원**: `OpenAI`, `Anthropic`, `Google Gemini`, `Ollama`를 `--api` 옵션 하나로 전환할 수 있습니다.
- **오프라인 모드**: `--api offline`으로 LLM API 없이도 README를 생성합니다.
- **스타일 커스터마이징**: 헤더(classic, modern, compact, console, banner), 배지 스타일과 색상, 로고, 내비게이션, 이모지 테마를 지정할 수 있습니다.
- **코드베이스 분석**: 프로젝트 구조 트리, 핵심 모듈 요약, 의존성과 설치·사용법·테스트 안내를 자동으로 만듭니다. `.readmeaiignore`로 분석 대상 파일을 필터링합니다.
- **다양한 저장소 지원**: 로컬 파일시스템, GitHub, GitLab, Bitbucket을 지원합니다.

### 사용 시나리오
- 문서가 부실한 사이드 프로젝트나 사내 레포에 README 초안을 빠르게 만들 때
- 여러 레포의 문서 형식을 일관되게 맞추고 싶을 때
- 외부 API 전송이 어려운 환경에서 Ollama나 오프라인 모드로 문서를 만들 때
- Docker나 `uv tool install`로 CI·로컬 환경에 쉽게 도입할 때

### 기술 스택
- **언어**: Python 3.10 이상 (3.10~3.13에서 nox로 테스트)
- **설치**: pip, pipx, uv, Docker(`zeroxeli/readme-ai`)
- **개발·테스트**: pytest, nox, Poetry
- **구조**: 파서가 의존성을 추출하고, 순수 Python 트리 생성기와 `prompts.toml` 프롬프트 템플릿을 거쳐 섹션별로 LLM을 호출합니다. Anthropic과 Gemini 클라이언트는 extras(`readmeai[anthropic]`)로 설치합니다.

### 주목 이유
AI 에이전트와 문서 자동화가 개발자 도구의 주요 흐름이 되면서 README 생성기에 관심이 커지고 있습니다. 토픽에도 `ai-agents`, `anthropic`, `gemini`가 포함되어 있습니다. 최근에는 HyperWeave로 렌더링한 SVG 지표와 star 차트를 README에 넣는 등 에이전트용 아티팩트 실험도 하고 있습니다. 다만 README에는 이번 주 급등한 구체적 계기가 나와 있지 않아, 위 내용은 토픽과 README 내용에 근거한 추정입니다.

### 실용성 평가
- **장점**: 설치와 실행이 간단하고 provider가 다양하며 예제 갤러리가 풍부해 바로 써볼 수 있습니다.
- **주의점**:
  - 아직 1.0 이전 단계입니다. 로드맵에 VSCode 확장과 GitHub Actions 연동이 미완료로 남아 있습니다.
  - 기본 모델이 `gpt-3.5-turbo`로 오래되었습니다. 예시에 나온 `claude-3-5-sonnet`, `gemini-1.5` 모델명도 최신이 아닐 수 있어 직접 지정하는 것이 좋습니다.
  - gpt-4 이상 모델은 비용을 확인해야 합니다.
  - LLM이 생성한 내용에 사실 오류가 있을 수 있어 사람의 검수가 필요합니다.
  - Streamlit 웹앱은 최신 기능을 반영하지 못할 수 있으므로 CLI 사용을 권장합니다.

---

## 5. [OmniNull/OmniWM](https://github.com/OmniNull/OmniWM)

> Free, open-source tiling window manager for Apple Silicon Macs, with Niri-style scrolling containers and Hyprland-style Dwindle BSP.

- **Stars**: 3,485
- **Language**: Swift
- **Topics**: aerospace, desktop-environment, dwindle-layout, hyprland, mac, macos, niri, paperwm, productivity, swift, tiling, tiling-window-manager, window-management, window-manager, workspace-manager
- **License**: GPL-2.0

### 한줄 요약
OmniWM은 Apple Silicon Mac(macOS 26 이상)용 무료 오픈소스 타일링 윈도우 매니저입니다. Niri 스타일 스크롤 컨테이너와 Hyprland 스타일 Dwindle BSP 레이아웃을 워크스페이스별로 고를 수 있습니다.

### 주요 기능
- **두 가지 레이아웃**: Niri 방식의 방향 인식 스크롤 컨테이너와 Hyprland 방식의 Dwindle BSP를 워크스페이스마다 선택합니다. 탭 컨테이너와 타일 그룹도 지원합니다.
- **멀티 모니터 라우팅**과 디스플레이 주사율(60/120/144Hz)에 맞춘 애니메이션을 제공합니다.
- **통합 커맨드 팔레트**: 창, 앱 메뉴, 클립보드 기록, 앱, 파일을 한곳에서 검색합니다. 미리보기가 있는 창 전환기와 Overview도 있습니다.
- **로컬 IPC와 `omniwmctl` CLI**로 자동화와 스크립팅을 할 수 있습니다. IPC는 기본적으로 꺼져 있습니다.
- **부가 기능**: Ghostty 기반 퀘이크 터미널, 스크래치패드, 상태바 아이콘 숨김(Ice와 유사), Keep Awake(Caffeine과 유사)를 포함합니다.

### 사용 시나리오
다중 모니터 환경에서 창을 키보드로 빠르게 배치하고 이동하려는 개발자와 파워 유저에게 맞습니다. 좁은 화면에서는 스크롤 컨테이너로, 넓은 화면에서는 BSP 분할로 쓸 수 있습니다. `omniwmctl`로 워크스페이스 전환이나 창 규칙을 스크립트화해 작업 환경을 자동화할 수도 있습니다.

### 기술 스택
- 언어는 **Swift**이고 라이선스는 **GPL-2.0**입니다.
- 공개 macOS 프레임워크와 일부 Apple 비공개 API를 함께 사용합니다. SIP를 끌 필요는 없습니다.
- 선택 기능으로 Luau 기반 OmniShell 위젯 시스템이 있습니다.
- Homebrew cask(`brew install --cask omniwm`), nixpkgs, Home Manager 모듈로 설치할 수 있습니다.

### 주목 이유
GitHub star는 **3,485개**이고 Trendshift의 주간·월간 Swift 랭킹에 올랐습니다. AeroSpace 같은 기존 macOS 타일링 WM의 대안입니다. Niri와 Hyprland에서 인기를 얻은 레이아웃 방식을 macOS에 들여왔고, 커맨드 팔레트와 메뉴바 관리까지 한 앱에 담았다는 점이 관심을 끈 것으로 보입니다. 여러 기업과 대학 소속 기여자가 참여하는 활발한 커뮤니티도 신뢰 요인입니다.

### 실용성 평가
Developer ID 서명과 Apple 공증을 거친 릴리스를 Homebrew로 바로 설치할 수 있습니다. 데일리 canary 빌드도 제공합니다. 다만 몇 가지 제약이 있습니다.
- Apple Silicon과 macOS 26 이상이 필수입니다.
- Accessibility와 Input Monitoring 권한이 필요합니다.
- "Displays have separate Spaces" 설정을 켜야 합니다.
- Dwindle 재시작 시 전체화면 상태와 선택 창은 복원되지 않습니다.
- 스크래치패드 멤버십은 프로세스가 유지되는 동안만 보존됩니다.
- Hidden Bar는 macOS 27 이상이 필요합니다.
- 일부 기능은 아직 `main` 빌드에만 있습니다.

Apple 비공개 API에 의존하므로 macOS 업데이트 때 호환성 문제가 생길 수 있습니다.

---
