# Weekly OSS Radar - 2026-10-09

> Auto-generated on 2026-10-09 05:02 KST

---

## 1. [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale)

> Open-source Rust agent engine and terminal client for Codewhale, with provider choice, tools, approvals and receipts.

- **Stars**: 41,082
- **Language**: Rust
- **Topics**: agent-orchestration, ai-agent, cli, codewhale, coding-agent, developer-tools, local-first, mcp, multi-agent, multi-model, open-source, rust, terminal, tui
- **License**: MIT

### 한줄 요약
Codewhale은 터미널에서 프로젝트를 읽고 파일 수정, 명령 실행, 결과 검증까지 수행하는 Rust 기반 오픈소스 코딩 에이전트 엔진 겸 TUI 클라이언트입니다. 어떤 모델이든 선택해 쓸 수 있습니다.

### 주요 기능
- **모델 비종속**: Anthropic, OpenAI, DeepSeek, Google 등 40개 이상의 내장 provider 경로를 지원합니다. OpenAI 호환 엔드포인트와 Ollama, vLLM, SGLang 로컬 모델도 쓸 수 있습니다.
- **통제 및 안전**: Plan/Work/Operate 모드와 Ask/Auto-Review/Full Access 승인 posture를 제공합니다. `/undo`, `/restore`, `/receipts`로 변경 내역을 복구하고 추적합니다.
- **장기 작업 지원**: `/goal`, sub-agent, 에이전트 팀(Fleet), 체크인 가능한 workflow를 지원합니다.
- **확장성**: MCP 서버, skills, plugins, hooks를 지원하고 Claude Code 플러그인도 로드합니다. Computer Use 플러그인도 포함됩니다.
- **다양한 실행 방식**: TUI, `codewhale exec`(헤드리스/CI), `codewhale web`, `codewhale review --pr N`(PR 리뷰), 로컬 Runtime API를 제공합니다.

### 사용 시나리오
- 터미널에서 "실패하는 테스트를 고치고 변경점을 설명해줘"처럼 구체적인 작업을 맡깁니다.
- CI에서 `codewhale exec`로 자동 수정하거나 PR 자동 리뷰를 수행합니다.
- 사내 보안 요구로 Ollama 같은 로컬 모델만 쓰는 환경에서 코딩 에이전트로 활용합니다.
- 여러 sub-agent에 작업을 분담하는 대규모 리팩터링에 씁니다.

### 기술 스택
- 언어는 Rust(MIT 라이선스)이며 crates.io(`codewhale-cli`), npm, winget, Docker, Nix 등으로 배포됩니다.
- 모든 클라이언트(TUI, web, API, VS Code 확장)가 동일한 로컬 Codewhale Engine을 구동하는 구조입니다.
- macOS는 Seatbelt, Linux는 bubblewrap(선택)으로 OS 샌드박스를 적용합니다.
- `/preview-request`로 전송 전 마스킹된 요청을 확인할 수 있습니다.

### 주목 이유
Stars가 41,082개로 매우 높습니다. 코딩 에이전트 시장이 Claude Code, Codex 등 특정 벤더 CLI 중심으로 형성된 가운데, 벤더 종속 없는 오픈소스 대안이라는 점이 주목받고 있습니다. `deepseek-tui`에서 출발해 provider 중립으로 확장되었고, multi-agent, MCP, local-first 같은 최신 트렌드를 두루 담고 있습니다. 한국어를 포함한 18개 언어 README도 제공합니다.

### 실용성 평가
설치가 `curl` 한 줄로 끝나고 체크섬 검증 바이너리를 제공해 바로 써볼 수 있습니다. 문서가 풍부하고 CI 뱃지, Discord 커뮤니티도 활성화되어 있습니다. 다만 다음 사항에 주의해야 합니다.
- 네이티브 데스크톱 앱은 아직 개발 중입니다.
- Linux 샌드박스는 기본값이 아니라 옵트인입니다.
- 사용 통계 텔레메트리가 기본 켜져 있어, 끄려면 `codewhale config set telemetry false`를 실행해야 합니다.
- Full Access 모드는 권한이 넓으므로 신중히 써야 합니다.
- 설치 경로가 여러 개이면 PATH 충돌이 생길 수 있으니 하나만 선택해 쓰는 것이 좋습니다.

---

## 2. [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)

> Open source repository of plugins primarily intended for knowledge workers to use in Claude Cowork

- **Stars**: 27,427
- **Language**: Python
- **License**: Apache-2.0

### 한줄 요약
Claude Cowork(및 Claude Code)에서 직무별 전문가처럼 동작하도록 만드는 skills, 슬래시 명령어, 커넥터를 묶어 제공하는 Anthropic의 오픈소스 플러그인 모음(Apache-2.0, ★27,427)입니다.

### 주요 기능
- **11개 직무별 플러그인**: productivity, sales, customer-support, product-management, marketing, legal, finance, data, enterprise-search, bio-research, cowork-plugin-management.
- **Skills**: 도메인 지식과 모범 사례, 단계별 워크플로를 담아 관련 상황에서 Claude가 자동으로 활용합니다.
- **슬래시 명령어**: `/sales:call-prep`, `/data:write-query`, `/finance:reconciliation`처럼 명시적으로 실행합니다.
- **MCP 커넥터**: Slack, Notion, Jira, HubSpot, Snowflake, BigQuery, PubMed 등 외부 도구와 연결합니다.
- **커스터마이징**: `.mcp.json` 수정과 회사 용어·프로세스 주입으로 조직에 맞게 조정할 수 있습니다.

### 사용 시나리오
영업팀은 고객 미팅 전 `/sales:call-prep`으로 리서치를 하고, 법무팀은 NDA 분류와 계약 검토를 합니다. 재무팀은 계정 조정과 분개 준비, 데이터팀은 SQL 작성과 대시보드 구축에 씁니다. 조직은 사내 도구와 규칙을 반영한 플러그인을 만들어 팀 전체의 업무 품질을 맞출 수 있습니다.

### 기술 스택
GitHub 언어 표기는 Python이지만, README에 따르면 모든 구성요소는 마크다운과 JSON 파일 기반이며 코드, 인프라, 빌드 과정이 필요 없습니다. 플러그인 구조는 `.claude-plugin/plugin.json`(매니페스트), `.mcp.json`(도구 연결), `commands/`, `skills/`로 구성됩니다. 외부 연동은 MCP(Model Context Protocol) 서버를 사용합니다.

### 주목 이유
Anthropic이 직접 공개한 공식 레포이고, 비개발자용 에이전트 제품인 Claude Cowork와 함께 나왔습니다. 코딩 중심이던 AI 에이전트가 일반 업무 자동화로 확장되는 흐름을 보여 줍니다. 또 skills, 플러그인 마켓플레이스, MCP가 에이전트 확장의 표준 방식으로 자리 잡는 추세와 맞물려 27,000개 이상의 star를 받았습니다.

### 실용성 평가
Claude Code에서는 `claude plugin marketplace add anthropics/knowledge-work-plugins`로 바로 설치할 수 있고, Cowork에서는 claude.com/plugins에서 설치합니다. 다만 README가 "일반적인 출발점"이라고 밝히듯 기본 상태로는 범용적이므로, 자사 도구와 프로세스에 맞춘 수정이 필요합니다. 커넥터 중 상당수는 유료 SaaS 계정이 필요하고, Claude 구독과 플랫폼에도 의존합니다. 법률·재무 같은 민감 업무는 결과물을 사람이 검토해야 합니다.

---

## 3. [EpicGames/raddebugger](https://github.com/EpicGames/raddebugger)

> A native, user-mode, multi-process, graphical debugger.

- **Stars**: 8,072
- **Language**: C
- **License**: MIT

### 한줄 요약
EpicGames/raddebugger는 Epic Games가 공개한 C 기반의 네이티브·user-mode·멀티프로세스 그래픽 디버거로, 자체 디버그 정보 포맷(RDI)과 고성능 RAD Linker를 함께 제공하는 프로젝트입니다.

### 주요 기능
- 로컬 Windows x64 환경에서 PDB 기반 멀티프로세스 디버깅 (현재 ALPHA)
- RDI(RAD Debug Info) 포맷: PDB를 온디맨드로 RDI로 변환하며, 향후 DWARF도 지원 예정
- RAD Linker: MSVC와 명령줄 호환되는 x64 PE/COFF 고성능 링커. 수 GB급 디버그 정보 프로젝트에서 링크 시간이 약 50% 단축되고, `/rad_large_pages` 사용 시 추가로 약 25% 단축
- `radbin` 유틸리티로 디버그 정보를 RDI로 변환하거나 텍스트로 덤프
- 자체 표현식 컴파일러(`eval`)와 시각화 엔진을 갖춘 워치 기능

### 사용 시나리오
- 대형 C/C++ 게임·엔진 프로젝트의 컴파일-디버그 반복 주기 단축
- 기존 디버거가 느리거나 불안정한 거대 실행 파일 디버깅
- 32비트 테이블 오버플로로 PDB가 깨지는 초대형 바이너리의 링크 및 디버깅
- 디버거·링커·디버그 정보 포맷을 연구하거나 코드를 학습하려는 경우

### 기술 스택
- 언어: C (MSVC 또는 Clang/GCC로 빌드)
- 레이어 기반 아키텍처로, 네임스페이스 접두어(`RD_`, `CTRL_` 등)를 쓰는 비순환 의존 구조
- 렌더링은 Windows에서 D3D11, 폰트는 DirectWrite를 사용하고, Linux 빌드는 FreeType/X11/GL/EGL에 의존
- Metadesk 기반 메타프로그램(`metagen`)으로 코드와 테이블 생성
- 즉시 모드 UI와 비동기 캐시 계층(`artifact_cache`, `dbg_info`)
- 라이선스는 MIT입니다.

### 주목 이유
Star가 8,072개로 많고, Epic Games(RAD Game Tools 계열)가 개발한 점이 눈에 띕니다. 디버거 시장이 사실상 Visual Studio 중심인 상황에서, 빠른 대안 도구를 찾는 수요가 커지는 흐름과 맞닿아 있습니다. 로드맵에 Linux 네이티브 디버깅과 DWARF 지원이 있어 관심이 이어지고 있습니다. 이 로드맵은 README 기준입니다.

### 실용성 평가
Windows x64 로컬 디버깅은 지금도 쓸 수 있지만, 공식적으로 ALPHA 단계라 안정성 이슈가 있을 수 있습니다. Linux 디버깅과 DWARF 변환은 아직 진행 중이고, 원격 디버깅도 미지원입니다. 링커에는 `/opt:ref`와 LTO가 없습니다. Windows의 large pages는 메모리 단편화로 재부팅이 필요할 수 있어, Docker나 VM에서만 쓰기를 권장합니다. 사전 빌드 바이너리가 릴리스로 제공되어 시도하기는 쉽습니다.

---

## 4. [storytold/artcraft](https://github.com/storytold/artcraft)

> ArtCraft is an intentional crafting engine for artists, designers, and filmmakers

- **Stars**: 7,299
- **Language**: Rust
- **Topics**: 3d-graphics, ai, aivideo, filmmaking, imagegeneration
- **License**: NOASSERTION

### 한줄 요약
ArtCraft는 2D 합성과 3D 장면 구성을 결합해 AI 이미지·영상 생성을 "프롬프팅"이 아닌 "크래프팅"으로 제어하게 해 주는, 아티스트용 Rust 기반 데스크톱 IDE입니다(★7,299).

### 주요 기능
- **3D 장면 구성**: Image to 3D Mesh, Character Posing, Scene Blocking with Kitbashing으로 생성 전에 카메라와 오브젝트 배치를 확정합니다.
- **2D/3D 이미지 합성**: 레이어, 배경 제거, 드로잉, 마스크 인페인팅을 지원합니다.
- **Image to Location / Character Identity Transfer**: 일관된 배경과 캐릭터 정체성을 유지한 채 여러 샷을 기획합니다.
- **멀티 모델 지원**: ArtCraft 카탈로그 62개 모델(이미지 16, 영상 25, 음악·사운드 5, 3D 메시 11, 월드/Gaussian splat 5)을 제공합니다. 여기에 Grok, Midjourney, Sora, World Labs(Marble) 연동도 포함됩니다.
- **빠른 프롬프트 모드**: Text to Image, 프롬프트 기반 편집, Image to Video를 지원합니다.

### 사용 시나리오
- 영화·영상 프리비즈에서 같은 공간에 배우(캐릭터)를 배치하고 여러 샷을 계획하는 경우
- 컨셉 아티스트가 3D 포즈와 카메라 앵글로 구도를 잡은 뒤 Nano Banana Pro 등으로 최종 이미지를 생성하는 경우
- 광고·콘텐츠 제작에서 캐릭터 일관성이 필요한 AI 영상 제작

### 기술 스택
- 언어는 Rust이고, 데스크톱 앱(Windows/macOS 안정 릴리스, Linux는 소스 빌드)으로 배포됩니다.
- 백엔드 서비스(artcraft-services)가 모델 카탈로그를 구성하며, 외부 모델 API를 provider 방식으로 통합하는 구조입니다.
- 3D 렌더링과 Gaussian splat 월드를 지원합니다.
- 토픽: 3d-graphics, ai, aivideo, filmmaking, imagegeneration.

### 주목 이유
Seedance 2.0, Veo 3.1, Kling, GPT Image 2 계열 등 최신 생성 모델이 빠르게 늘어나는 가운데, 프롬프트만으로는 구도·캐릭터·카메라를 정밀하게 제어하기 어렵다는 불만이 커지고 있습니다. ArtCraft는 이 문제를 3D 블로킹과 합성 도구로 풀어, 워크플로 중심 AI 창작 도구라는 트렌드와 맞아떨어집니다. 데모 영상과 Discord 커뮤니티도 활발해 star가 7천 개를 넘었습니다.

### 실용성 평가
- 설치형 빌드(getartcraft.com, GitHub releases)가 있어 바로 사용해 볼 수 있습니다.
- 다만 라이선스가 NOASSERTION이라 상업적 이용과 재배포 조건을 LICENSE.md에서 직접 확인해야 합니다.
- 일부 모델은 비활성(†)이거나 제한(‡) 상태입니다.
- 모델 생성에는 외부 서비스와 크레딧이 필요할 가능성이 높습니다.
- Kling, Google, Runway, Luma 연동은 아직 계획 단계입니다.
- 미리보기가 "coming soon"인 기능도 있어 성숙도는 초중반으로 보는 것이 안전합니다.

---

## 5. [Gaurav-Gosain/tuios](https://github.com/Gaurav-Gosain/tuios)

> A terminal window manager that knows what your agents are doing. Tiling panes, workspaces, sessions that survive restarts, and one Inbox for every coding agent.

- **Stars**: 5,042
- **Language**: Go
- **Topics**: ai-agents, bubbletea, charm, claude-code, cli, codex, coding-agents, developer-tools, go, golang, multiplexer, pty, ssh, terminal, terminal-emulator, terminal-multiplexer, tiling-window-manager, tmux-alternative, tui, window-manager
- **License**: MIT

### 한줄 요약
TUIOS는 Go로 만든 터미널 멀티플렉서 겸 윈도우 매니저입니다. BSP 타일링과 데몬 기반 영속 세션을 제공하고, 여러 코딩 에이전트의 상태를 하나의 Inbox에서 관리합니다. (Star 5,042, MIT, 최신 v0.9.1)

### 주요 기능
- **타일링·워크스페이스**: BSP, master-stack, niri 스타일 스크롤링 레이아웃을 지원합니다. 워크스페이스는 9개이고, vim 스타일 모달 UI와 Ctrl+P 커맨드 팔레트를 제공합니다.
- **영속 세션**: 데몬 모드로 detach/attach가 가능하고, 재시작이나 재부팅 후에도 구조와 작업 디렉터리를 복원합니다. ssh로 다른 머신의 세션에도 접속할 수 있습니다.
- **에이전트 상태·Inbox**: 19개 harness(Claude Code, Codex, Gemini CLI, opencode 등)와 연동하고 24개 에이전트 CLI를 감지합니다. 승인 요청, 질문, 오류를 Inbox(Prefix+i)에서 한 번에 처리합니다.
- **에이전트 협업**: `tuios fan`으로 git worktree별 병렬 에이전트를 실행하고, 에이전트 간 메시징, MCP 서버, tmux shim을 제공합니다.
- **그래픽·자동화**: Kitty 그래픽과 sixel, Tape 스크립팅, 훅, 스크린샷 기능이 있습니다.

### 사용 시나리오
Claude Code나 Codex 같은 에이전트 여러 개를 동시에 돌리면서, 누가 입력을 기다리는지 놓치지 않고 처리하고 싶을 때 쓸 수 있습니다. 원격 빌드 서버의 에이전트를 로컬에서 관리하거나, tmux를 대체해 SSH 세션을 유지하는 용도로도 적합합니다. Claude Code agent teams처럼 tmux를 구동하는 도구도 shim으로 연결할 수 있습니다.

### 기술 스택
Go 1.26.6 이상, Charm 스택(Bubble Tea v2, Lipgloss v2)을 사용합니다. Model-View-Update 구조이고, 이벤트 기반 렌더링으로 유휴 시 CPU 사용이 거의 없습니다. 자체 VT 에뮬레이터(선택적으로 libghostty-vt 빌드)를 쓰고, Kitty 이미지 ID를 재사용해 깜빡임 없이 렌더링합니다. SSH 서버 모드와 WebAssembly 데모도 있습니다.

### 주목 이유
AI 코딩 에이전트를 병렬로 운용하는 일이 늘면서 "에이전트 오케스트레이션용 터미널"이 새 트렌드가 됐습니다. TUIOS는 tmux의 대안이라는 위치에 에이전트 상태 인식, Inbox, 멀티 머신 기능을 더했습니다. Terminal Trove의 Tool of the Week에도 선정됐습니다.

### 실용성 평가
Homebrew, AUR, Nix, Docker, 설치 스크립트 등 설치 경로가 다양하고, 문서와 웹 튜토리얼(tuios.dev/learn)이 충실해 바로 써 볼 수 있습니다. 다만 버전이 0.9.x여서 1.0 이전이고, 기능 범위가 매우 넓어 학습 비용이 큽니다. sixel과 OSC 66은 실험적이고, 전체 기능을 쓰려면 true color와 Kitty 그래픽을 지원하는 터미널(Ghostty, Kitty, WezTerm)이 필요합니다.

---
