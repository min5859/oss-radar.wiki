# Weekly OSS Radar - 2026-12-03

> Auto-generated on 2026-12-03 05:02 KST

---

## 1. [eyaltoledano/claude-task-master](https://github.com/eyaltoledano/claude-task-master)

> An AI-powered task-management system you can drop into Cursor, Lovable, Windsurf, Roo, and others.

- **Stars**: 28,597
- **Language**: JavaScript
- **Topics**: ai, cursor, cursor-ai, cursorai, lovable, lovable-dev, roocode, task-manager, tasks, tasks-list, windsurf, windsurf-ai
- **License**: NOASSERTION

### 한줄 요약
`claude-task-master`(Taskmaster)는 PRD를 작업 목록으로 분해하고 의존성과 진행 상태를 관리해, Cursor·Windsurf·Roo·Lovable 같은 AI 에디터에서 AI 주도 개발을 돕는 작업 관리 시스템입니다.

### 주요 기능
- **PRD 파싱**: `parse-prd`로 요구사항 문서를 구조화된 작업과 하위 작업으로 자동 생성합니다.
- **작업 흐름 관리**: `next`, `show`, `expand`, `move` 명령으로 다음 작업 추천, 작업 확장, 태그(workstream) 간 이동을 지원합니다.
- **멀티 모델 지원**: main, research, fallback 모델을 따로 지정할 수 있습니다. Anthropic, OpenAI, Gemini, Perplexity, xAI, OpenRouter, Claude Code CLI, Codex CLI를 지원합니다.
- **MCP 서버**: 에디터 안에서 바로 쓸 수 있습니다. `TASK_MASTER_TOOLS`로 `all`(36개, 약 21,000 토큰), `standard`(15개), `core`(7개, 약 5,000 토큰) 모드를 골라 컨텍스트 사용량을 줄일 수 있습니다.
- **research 명령**: 프로젝트 컨텍스트를 반영해 최신 정보를 조사합니다.

### 사용 시나리오
신규 프로젝트에서 PRD(`.taskmaster/docs/prd.txt`)를 쓰고 AI 에디터에 "Initialize taskmaster-ai"라고 요청하면, 구현 순서가 정리된 작업 목록을 얻습니다. 이후 "다음 작업 구현해줘" 식으로 AI 에이전트에게 작업을 순차적으로 맡길 수 있습니다. 기존 프로젝트에서 개별 작업을 관리하거나 팀이 태그로 작업 흐름을 나누는 데도 쓸 수 있습니다.

### 기술 스택
- 언어는 JavaScript(Node.js)이고, npm 패키지 `task-master-ai`로 배포됩니다.
- CLI(`task-master`)와 MCP(stdio) 서버 두 가지 인터페이스를 제공합니다.
- 여러 AI provider를 추상화한 구조입니다. 설정은 `.env` 또는 `mcp.json`의 env로 합니다.
- 라이선스는 MIT + Commons Clause입니다.

### 주목 이유
Star가 28,597개로, AI 코딩 에이전트(vibe coding) 열풍 속에서 에이전트에게 구조화된 계획과 맥락을 주는 도구로 주목받고 있습니다. Cursor 1.0 원클릭 MCP 설치, Claude Code·Codex CLI(OAuth) 지원, 토큰을 아끼는 tool 로딩 모드가 최근 흐름에 맞습니다. Trendshift에도 올라 있고 npm 다운로드도 많습니다.

### 실용성 평가
`npx`로 바로 설치할 수 있고 문서와 CI가 갖춰져 있어 성숙도가 높고 즉시 쓸 수 있습니다. 다만 다음 점에 주의해야 합니다.
- AI API 키가 필요합니다. Claude Code CLI나 Codex CLI를 쓰면 키 없이도 쓸 수 있습니다.
- 기본 `all` 모드는 컨텍스트를 많이 소비하므로 `standard`나 `core`를 권장합니다.
- Commons Clause 때문에 호스팅 서비스 제공이나 상품 판매는 제한됩니다.
- 결과물의 품질은 PRD의 상세함에 좌우됩니다.

---

## 2. [jeffreytse/zsh-vi-mode](https://github.com/jeffreytse/zsh-vi-mode)

> 💻 A better and friendly vi(vim) mode plugin for ZSH.

- **Stars**: 4,498
- **Language**: Shell
- **Topics**: antigen, awesome, clipboard, command-line-tool, keybinding, like, oh-my-zsh, productivity, shell, shell-scripts, surround, terminal, vi-keybinds, vim, zgen, zinit, zplug, zsh, zsh-plugin, zsh-plugins
- **License**: MIT

### 한줄 요약
`zsh-vi-mode`는 ZSH 기본 vi 모드의 한계를 보완해, 네이티브 vi(vim)에 가까운 편집 경험을 제공하는 순수 Zsh 스크립트 플러그인입니다. (Stars 4,498, MIT 라이선스)

### 주요 기능
- **근접한 vim 동작**: 이동(`w`, `e`, `b`, `f{char}` 등), 삽입, Text Objects, undo/redo, cut/copy/paste, `10p`나 `4fa` 같은 반복 명령을 지원합니다.
- **Surround 기능**: `cs"'`, `ds"`, `S"`처럼 vim-surround 방식(classic)과 `sa`/`sd`/`sr`(s-prefix) 방식을 모두 지원합니다.
- **키워드 증감**: `ctrl-a`와 `ctrl-x`로 숫자(10진/16진/2진), Boolean, 요일, 월, 연산자(`&&`↔`||`)를 순환합니다.
- **시스템 클립보드와 OSC 52**: `ZVM_SYSTEM_CLIPBOARD_ENABLED=true`로 켜며, `gp`/`gP`로 붙여넣습니다. pbcopy, wl-copy, xclip, win32yank 등을 자동 감지하고, SSH나 tmux 환경에서는 OSC 52를 사용합니다.
- **편의 기능**: 모드별 커서 스타일, `gx`로 URL/파일 열기, `vv`로 외부 에디터에서 명령줄 편집, `jj`·`jk` 같은 커스텀 escape 키를 지원합니다.

### 사용 시나리오
vim 사용자가 터미널 명령줄에서도 같은 키 감각으로 긴 명령어를 편집할 때 유용합니다. 원격 서버에 SSH로 접속해 OSC 52로 로컬 클립보드에 복사하는 경우나, fzf 같은 다른 플러그인과 함께 쓰는 개발 환경에도 맞습니다. Oh My Zsh, zinit, Antigen, Homebrew, Nix 등 대부분의 방식으로 설치할 수 있습니다.

### 기술 스택
- 언어는 Shell(Zsh 스크립트)이고, 서드파티 의존성은 없습니다(ZSH 5.1.0 이상 필요).
- 기본 readkey 엔진은 자체 개발한 NEX(Beta)이며, Zsh 기본 ZLE 엔진으로 되돌릴 수 있습니다.
- Lazy keybindings와 지연 초기화(`ZVM_INIT_MODE`)로 시작 속도를 줄입니다.
- `zvm_config`, `zvm_after_init_commands`, `zvm_define_widget` 같은 훅과 설정 함수를 제공합니다.

### 주목 이유
vim 키 바인딩 기반 워크플로우와 터미널 생산성 도구에 대한 관심이 꾸준합니다. 이번 README는 Wayland·WSL·OSC 52 등 클립보드 지원과 `zsh-syntax-highlighting` 호환을 보강한 점이 눈에 띕니다. 다만 README만으로는 이번 주 star 급증의 원인을 확인할 수 없습니다. 같은 저자의 AI 스킬 패키지 매니저 Grimoire 홍보 배너가 노출된 영향일 가능성은 있지만 추정일 뿐입니다.

### 실용성 평가
설치가 쉽고 문서가 충실해 바로 쓸 수 있으며, 4천 star 이상의 검증된 프로젝트입니다. 주의할 점이 몇 가지 있습니다.
- 기본 초기화가 첫 프롬프트까지 지연되므로, fzf 같은 플러그인의 키 바인딩이 덮어씌워질 수 있습니다. `zvm_after_init_commands`로 해결해야 합니다.
- NEX 엔진은 아직 Beta입니다.
- surround 키는 `ZVM_KEYTIMEOUT`(기본 0.4초) 안에 빠르게 입력해야 합니다.
- Windows 환경에서는 열기 명령을 직접 설정해야 합니다.

---

## 3. [danvergara/dblab](https://github.com/danvergara/dblab)

> The database client every command line junkie deserves.

- **Stars**: 3,251
- **Language**: Go
- **Topics**: cli, client, developer-tools, development, golang, mysql, oracle, postgresql, sqlite, sqlserver, tui, tview
- **License**: MIT

### 한줄 요약
dblab은 Go로 작성된 터미널 기반(TUI) 인터랙티브 DB 클라이언트입니다. PostgreSQL, MySQL, SQLite3, Oracle, SQL Server를 하나의 바이너리로 다룹니다.

### 주요 기능
- **Vim 스타일 쿼리 에디터**: goeditor 기반의 normal/insert/visual 모드, 모션, undo/redo, 검색을 지원합니다.
- **멀티 쿼리 동시 실행**: `;`로 구분한 최대 5개 문장을 동시에 실행하고, 결과를 탭별로 보여줍니다.
- **셀 검사**: 쿼리 뒤에 `| text` 또는 `| json`을 붙이면 긴 텍스트나 JSON을 스크롤 패널에 렌더링합니다. JSON은 Chroma로 하이라이트합니다.
- **연결 프로필과 보안**: `--save-as`로 프로필을 저장하고, 비밀번호는 OS 키링에 보관합니다. SSH 터널과 Unix 소켓도 지원합니다.
- **안전·편의 기능**: `--readonly` 모드, `ctrl+s` 스키마 전환(PostgreSQL·Oracle), 쿼리 히스토리, 전체화면, 도움말 모달, 8가지 테마, 패널별 키 바인딩 설정을 제공합니다.

### 사용 시나리오
- 서버나 SSH 환경에서 GUI 없이 DB를 탐색하고 쿼리를 실행할 때
- `--readonly`로 운영 DB를 안전하게 조회할 때
- 배스천 호스트 뒤의 RDS 같은 DB에 SSH 터널로 접속할 때
- 여러 DB를 `.dblab.yaml`이나 프로필로 관리하며 오갈 때
- 로그나 JSON 컬럼 값을 빠르게 확인할 때

### 기술 스택
- Go 기반이며 의존성 없는 단일 바이너리입니다. macOS, Linux, Windows에서 동작합니다.
- UI는 bubbletea 계열 TUI이고, 토픽에는 tview도 있습니다.
- 에디터는 goeditor, JSON 하이라이트는 Chroma를 사용합니다.
- 설정은 YAML(`.dblab.yaml`)과 JSON 프로필(`dblab.json`)로 하고, 쿼리 히스토리는 gob 파일에 저장합니다.
- 라이선스는 MIT입니다.

### 주목 이유
Star는 3,251개입니다. 최근 Vim 에디터 엔진 도입, 멀티 쿼리 탭, `| json` 셀 검사, 연결 프로필, 스키마 전환, 패널별 키 바인딩 같은 대규모 UX 개편이 이어지고 있습니다. 터미널 중심 개발 도구(TUI)가 인기를 끄는 흐름과도 맞닿아 있습니다.

### 실용성 평가
- **즉시 사용 가능**: Homebrew나 바이너리로 설치할 수 있고 문서(dblab.app)도 갖춰져 있습니다.
- **성숙도**: CI 통합 테스트와 단위 테스트가 있고 릴리스가 꾸준합니다.
- **주의점**:
  - 키 바인딩 구조가 바뀌어(flat에서 패널별로) 기존 설정은 기본값으로 되돌아갑니다.
  - 페이지네이션이 없어 `OFFSET`/`LIMIT`을 직접 써야 합니다.
  - 한 번에 최대 5개 문장만 실행할 수 있습니다.
  - 연결 대상 DB는 하나로 고정됩니다.
  - 비밀번호를 CLI 플래그로 넘기면 셸 히스토리에 남을 수 있습니다.
  - 설치 스크립트는 `curl | bash` 방식이라 내용을 먼저 확인해야 합니다.

---

## 4. [sheprd-labs/sheprd](https://github.com/sheprd-labs/sheprd)

> Native client for Herdr on macOS, Linux, and Windows, built with Rust and GPUI. View terminal sessions, workspaces, Git worktrees, and agent activity through your local Herdr daemon.

- **Stars**: 2,409
- **Language**: Rust
- **Topics**: ai-agents, desktop-app, developer-tools, git-worktrees, gpui, herdr, macos, rust, terminal
- **License**: Apache-2.0

### 한줄 요약
Sheprd는 Rust와 GPUI로 만든 네이티브 데스크톱 앱입니다. macOS, Linux, Windows에서 터미널, Git worktree, AI 에이전트 작업을 하나의 워크스페이스로 관리합니다. 로컬 Herdr 데몬에 연결해 쓰는 클라이언트로 출발했습니다.

### 주요 기능
- 저장소, worktree, 탭, 분할 창을 하나의 사이드바에서 관리하고, 각 에이전트의 상태(idle, working, waiting)를 표시합니다.
- 에이전트의 변경 사항을 리뷰하는 기능이 있습니다. diff 줄마다 노트를 남기고 "Send to agent"로 에이전트에게 되돌려 보냅니다.
- Teleport로 worktree를 다른 SSH 호스트로 옮깁니다. 커밋, 미커밋 변경, 탭, 실행 중인 프로그램, 에이전트 세션이 함께 이동합니다.
- 브라우저 탭에서 페이지의 요소를 선택해 주석을 달 수 있고, 플랜 사용량과 호스트별 CPU·메모리·GPU를 모니터링합니다.
- `sheprd mcp`로 Claude Desktop, Cursor, Codex 같은 MCP 클라이언트와 연동합니다. iPhone/iPad용 TestFlight 베타도 있습니다.

### 사용 시나리오
여러 AI 코딩 에이전트(Claude, Codex 등)를 worktree별로 병렬 실행하면서, 어떤 에이전트가 사용자를 기다리는지 알림과 Dock 배지로 확인하는 경우에 적합합니다. 에이전트가 만든 변경을 diff로 검토해 피드백을 주거나, 원격·클라우드 머신의 작업을 한 앱에서 다루는 경우에도 쓸 수 있습니다.

### 기술 스택
- Rust 1.99.0, GPUI 0.3.10 기반이며 라이선스는 Apache-2.0입니다.
- 크레이트가 `sheprd-gpui`, `sheprd-client`, `sheprd-protocol`, `sheprd-core-client`, `sheprd-terminal`로 나뉩니다.
- Herdr 1은 bincode 프레임 기반 소켓으로, Herdr 2(herdr-core)는 JSON-RPC로 연결합니다. tmux 백엔드도 선택할 수 있습니다.
- 패키징은 Homebrew cask, deb/rpm/Arch 패키지, Windows 설치 프로그램, Nix flake로 제공합니다.

### 주목 이유
AI 에이전트를 병렬로 돌리는 워크플로가 늘면서 "에이전트 관제 도구"에 대한 수요가 커졌습니다. Sheprd는 이 흐름에 맞춰 터미널, 리뷰, 원격 작업, 모바일 제어를 통합했습니다. 현재 star는 2,409개이고, 최근 이름을 변경(rebrand)한 점도 관심을 끈 것으로 보입니다.

### 실용성 평가
Homebrew나 설치 스크립트로 바로 설치할 수 있고, CI와 성능 벤치마크도 갖추고 있어 성숙도는 높은 편입니다. 다만 다음 점을 주의해야 합니다.
- Herdr와 무관한 비공식 프로젝트입니다.
- 문서의 스크린샷이 리브랜드 이전 것입니다.
- Windows 서명과 Herdr 2 일부 기능은 아직 진행 중입니다.
- Linux는 glibc 2.39 이상과 Vulkan 드라이버가 필요합니다.
- 리브랜드 직후라 내부 이름(`herdr-gpui`)이 혼재해 있습니다.

---

## 5. [Lertaro/Lertaro](https://github.com/Lertaro/Lertaro)

> A modern, high-performance local file search and productivity tool for Windows. A sleek, customizable alternative to Everything and Listary built with C# WPF and NT Services, featuring instant NTFS MFT parsing, real-time USN monitoring, and plugin support.

- **Stars**: 1,547
- **Language**: C#
- **Topics**: application-launcher, desktop, efficiency, everyting, keyboard-launcher, launcher, listary, plugins, productivity, productivity-tools, search, windows, windows-search
- **License**: MIT

### 한줄 요약
Lertaro는 .NET 10 / WPF로 만든 Windows용 오픈소스 파일 검색 및 생산성 런처입니다. Everything과 Listary를 대체하는 것을 목표로 합니다.

### 주요 기능
- **초고속 파일 검색**: NTFS MFT로 인덱스를 만들고 USN Journal로 변경 사항을 실시간 추적합니다. FAT32, exFAT, 네트워크 공유도 지원하며, 퍼지 매칭과 병음 검색을 제공합니다.
- **문서 내용 검색**: 텍스트, Markdown, PDF, Office 문서를 색인하고 `cs 키워드`로 검색합니다.
- **창·폴더 탐색 통합**: Windows 열기/저장 대화상자, 파일 탐색기, Total Commander, Directory Opus와 연동합니다.
- **플러그인과 확장**: 계산기, 번역, 북마크, 프로세스 관리 플러그인을 제공합니다. C# SDK와 Flow Launcher 플러그인 브리지로 확장할 수 있습니다.
- **그 외**: 디스크 treemap 분석, LocalSend 기반 LAN 전송, CLI `lff`, `lertaro://` URI, Everything IPC 호환을 지원합니다.

### 사용 시나리오
수많은 파일 중에서 Ctrl 두 번 입력으로 즉시 검색해 여는 개발자나 일반 사용자에게 적합합니다. 저장 대화상자에서 최근 폴더로 바로 이동하거나, 디스크 용량이 큰 파일을 찾아 정리할 때도 쓸 수 있습니다. `lff`와 JSON 출력을 쓰면 스크립트 자동화에도 활용할 수 있습니다.

### 기술 스택
C#, .NET 10, WPF 기반입니다. 인덱싱을 담당하는 NT Service, 데스크톱 UI, 창 통합이 별도 프로세스로 분리된 구조입니다. x64와 ARM64를 지원하며, Inno Setup 설치 프로그램, Portable ZIP, Scoop으로 배포합니다. 라이선스는 MIT입니다.

### 주목 이유
Star가 1,547개로, 오랫동안 Everything과 Listary가 점유해 온 Windows 검색 런처 시장에 오픈소스 대안으로 등장해 주목받고 있습니다. 현대적인 UI, 플러그인 생태계, 다국어 README(7개 언어)와 함께 문서 내용 검색과 LocalSend 같은 통합 기능도 강점입니다.

### 실용성 평가
설치 프로그램, Portable, Scoop 배포를 갖춰 바로 쓸 수 있습니다. 다만 첫 실행 때 서비스 설치를 위해 관리자 권한이 필요하고, .NET 10 Desktop Runtime이 필요합니다. Portable을 삭제할 때도 관리자 권한이 필요하며 먼저 `portable-cleanup.bat`을 실행해야 합니다. 개발자 문서 일부가 중국어로만 제공됩니다. README에 비공식 출처 다운로드를 경고하는 보안 공지가 있으므로, 공식 GitHub Releases에서만 받아야 합니다.

---
