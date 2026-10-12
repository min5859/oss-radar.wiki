# Weekly OSS Radar - 2026-10-13

> Auto-generated on 2026-10-13 05:02 KST

---

## 1. [unhappychoice/gitlogue](https://github.com/unhappychoice/gitlogue)

> A cinematic Git commit replay tool for the terminal, turning your Git history into a living, animated story.

- **Stars**: 5,103
- **Language**: Rust
- **Topics**: cli, cli-tool, code-animation, commit-history, developer-tools, git, git-history, git-visualization, productivity, ratatui, rust, screensaver, syntax-highlighting, terminal, terminal-app, terminal-based, terminal-screensaver, tree-sitter, tui, visualization
- **License**: ISC

### 한줄 요약
`gitlogue`는 Git 커밋 히스토리를 타이핑 애니메이션, 구문 강조, 파일 트리 전환이 있는 영화 같은 터미널 화면으로 재생해 주는 Rust 기반 TUI 도구입니다.

### 주요 기능
- **커밋 리플레이 애니메이션**: 실제 타이핑, 커서 이동, 삭제, 파일 작업을 재현합니다.
- **Working Tree Diff 뷰**: `gitlogue diff`로 staged/unstaged 변경 사항을 커밋 전에 시각화합니다.
- **Tree-sitter 구문 강조**: 32개 언어를 지원합니다.
- **스크린세이버 모드**: 임의의 커밋을 끝없이 재생합니다. `--watch`로 새 커밋도 실시간 재생할 수 있습니다.
- **9개 내장 테마**와 커스터마이징을 지원하며, 작성자·날짜·범위·파일 패턴 필터와 파일 유형별 속도 규칙도 제공합니다.

### 사용 시나리오
- 작업 공간의 앰비언트 디스플레이나 데스크톱 꾸미기(ricing)
- 코드가 시간에 따라 어떻게 발전했는지 보여 주는 교육 자료
- 실제 커밋 이력을 라이브로 재생하는 발표
- VHS나 asciinema로 데모 영상 제작
- 회의 중 바쁜 척하는 "Look Busy" 용도

### 기술 스택
- 언어는 **Rust**이고, TUI 프레임워크는 **ratatui**입니다.
- 구문 강조는 **tree-sitter**로 처리합니다.
- 설정은 `~/.config/gitlogue/config.toml`에 저장합니다.
- 설치는 install script, Homebrew, Cargo, pacman, Nix, 소스 빌드를 지원합니다.
- 라이선스는 ISC입니다.

### 주목 이유
Star가 **5,103개**이고 Terminal Trove "Tool of The Week"와 HelloGitHub에 소개되었습니다. 터미널 감성과 코드 시각화, 데스크톱 꾸미기 문화가 유행하는 흐름에 맞습니다. 실용성보다 "보는 재미"로 입소문이 난 점이 특징입니다. 같은 작성자의 GitType과도 연계됩니다.

### 실용성 평가
설치가 간단하고 CI와 codecov 배지가 있으며 문서도 충실해 바로 써 볼 수 있습니다. 다만 다음 사항은 주의해야 합니다.
- 전원 관리나 화면 끄기 기능이 없어서 진짜 스크린세이버는 아닙니다.
- OLED 디스플레이에서는 정적 요소 때문에 번인 위험이 있습니다.
- 생산성 도구라기보다 시각화·데모·엔터테인먼트 성격이 강합니다.
- 대용량 커밋이나 락 파일은 `--ignore` 옵션으로 제외하는 것이 좋습니다.

---

## 2. [basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory)

> AI conversations that actually remember. Never re-explain your project to your AI again. Join our Discord: https://discord.gg/tyvKNccgqN

- **Stars**: 4,154
- **Language**: Python
- **Topics**: ai, claude, knowledge-management, knowlege-graph, llm, local-first, markdown, mcp, obsidian, obsidian-md, open-source, privacy-first, privacy-first-ai, productivity, python
- **License**: AGPL-3.0

### 한줄 요약
Basic Memory는 AI와의 대화 내용을 로컬 Markdown 파일 기반 지식 그래프로 저장하고, MCP를 통해 Claude, Codex, Cursor 등 여러 AI 클라이언트에서 기억을 이어가게 해 주는 오픈소스 프로젝트입니다. 현재 Stars는 4,154개입니다.

### 주요 기능
- **Local-first 양방향 Markdown**: AI와 사람이 같은 파일을 읽고 쓰며, sync로 상태를 일치시킵니다.
- **지식 그래프**: Observations와 wikilink 기반 Relations로 문맥을 연결하고, `build_context`로 탐색합니다.
- **Semantic search**: FastEmbed 임베딩 기반 하이브리드(전문+벡터) 검색을 지원하며, cross-encoder reranking은 선택 사항입니다.
- **MCP-native**: `write_note`, `search_notes`, `schema_infer` 등 도구에 behavior hint(readOnly, destructive 등)가 붙어 있습니다.
- **Cloud 옵션**: 기기 간 동기화, 스냅샷, 모바일 접근을 월 $15에 제공합니다.

### 사용 시나리오
- 프로젝트 아키텍처 결정 사항을 매번 AI에게 다시 설명하지 않고 노트로 축적할 때
- Claude Code 세션 간 작업 맥락을 이어 가거나 Obsidian과 함께 개인 지식 베이스를 운영할 때
- 팀이 공유 워크스페이스에서 사람과 에이전트의 작업을 주고받을 때(Teams)

### 기술 스택
- Python 3.12+, FastMCP 4 pre-release, SQLite(기본) 및 Postgres 인덱스
- Loguru, Alembic, Pyright/Ruff 사용
- Cloud는 WorkOS AuthKit, Neon Postgres, Tigris S3 기반이며, 선택적으로 Milvus를 쓸 수 있습니다.
- 라이선스는 AGPL-3.0입니다.
- Claude Code, Hermes, OpenClaw 플러그인과 공용 skills를 한 저장소에서 제공합니다.

### 주목 이유
AI 에이전트의 장기 기억과 MCP 생태계가 핵심 트렌드가 되면서, 클라이언트에 종속되지 않고 로컬에 데이터를 두는 메모리 계층의 수요가 커졌습니다. 최근에는 시맨틱 검색, reranking, 자동 업데이트, Teams 출시, 여러 에이전트 플러그인 통합 등이 이어지고 있습니다.

### 실용성 평가
`uv tool install basic-memory --prerelease=allow` 한 줄로 설치할 수 있고 문서와 CLI가 잘 정비되어 있어 바로 쓸 수 있습니다. 다만 FastMCP pre-release 의존성 때문에 `--prerelease=allow` 플래그가 필수이고, AGPL-3.0이라 상용 통합 시 라이선스를 검토해야 합니다. 클라우드 홍보와 익명 텔레메트리(`BASIC_MEMORY_NO_PROMOS=1`로 비활성화)가 있다는 점도 유의해야 합니다. 로컬 사용은 무료이고 성숙도는 높은 편입니다.

---

## 3. [sayanarijit/xplr](https://github.com/sayanarijit/xplr)

> A hackable, minimal, fast TUI file explorer

- **Stars**: 4,838
- **Language**: Rust
- **Topics**: cli, command-line, console, developer-tools, file-explorer, file-launcher, file-manager, filesystem, launcher, productivity, raspberry-pi, rust, terminal, terminal-based, tui, vim, wsl
- **License**: MIT

### 한줄 요약
**xplr**는 Lua로 자유롭게 확장할 수 있는 Rust 기반의 빠르고 미니멀한 TUI 파일 탐색기로, 터미널 명령줄 도구들을 하나로 엮는 오케스트레이터입니다.

### 주요 기능
- **해커블 설계**: Lua 설정과 플러그인으로 동작·키 바인딩·레이아웃을 자유롭게 변경
- **키보드 중심 조작**: vim 스타일을 포함해 키 바인딩을 모두 설정 가능
- **실시간 시각 인터페이스**: 다양한 레이아웃 구성 지원
- **CLI 도구 통합**: 기존 셸 명령어와 파일 시스템 유틸리티를 연동하는 스크립트 인터페이스
- **풍부한 생태계**: Hacks, Plugins, Integrations 문서를 공개하며 여러 패키지 저장소에 배포됨

### 사용 시나리오
- fzf, ripgrep, bat 같은 도구와 결합해 터미널에서 파일 검색·미리보기·일괄 작업을 수행할 때
- SSH, WSL, Raspberry Pi 같은 GUI 없는 환경에서 파일을 관리할 때
- 개인 워크플로에 맞춰 파일 런처나 커스텀 명령 팔레트를 만들 때

### 기술 스택
- **언어**: Rust, 설정과 확장은 Lua
- **UI**: 터미널 TUI 기반 (Rust 생태계의 TUI 라이브러리 사용 추정)
- **구조**: 최소한의 코어에 플러그인으로 기능을 확장하는 방식
- **라이선스**: MIT, crates.io로 배포

### 주목 이유
GitHub star가 **4,838개**로 꾸준히 늘고 있습니다. Rust로 만든 CLI/TUI 도구가 인기를 끌고, 개발자 생산성과 터미널 중심 워크플로에 대한 관심이 높아진 흐름과 맞닿아 있습니다. Linux Magazine FOSSPicks에 소개되었고 유튜브 리뷰도 있습니다. 다만 이번 주 급등의 구체적인 계기는 README만으로는 확인되지 않습니다.

### 실용성 평가
- **성숙도**: crates.io와 Repology 등 여러 저장소에 패키징되어 있고 문서도 갖춰져 있어 바로 설치해 쓸 수 있습니다.
- **장점**: 가볍고 빠르며 확장성이 뛰어납니다.
- **주의점**: ranger나 nnn처럼 바로 쓸 수 있는 기본 설정을 기대하면 맞지 않습니다. 원하는 워크플로를 만들려면 Lua 설정을 직접 익혀야 하므로 초기 학습 비용이 있습니다. 또 xplr은 셸이나 GUI 파일 관리자를 대체하려는 도구가 아니라 보완하는 도구입니다.

---

## 4. [MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget)

> DeepSeek Harness（DSH）一只住在 DSH 界面右下角的小鲸鱼娘，帮你盯着DeepSeek账户余额。QQ弹弹，支持拖拽吸附、左吸附翻转、数字滚动动画，随界面自动启用，建议直接喊来你的dsh安装

- **Stars**: 4,608
- **Language**: JavaScript
- **Topics**: cordis, deepseek, deepseek-harness, developer-tools, dsh, dsh-plugin, dsh-plugins, floating-widget, plugin
- **License**: MIT

### 한줄 요약
MeteorNOX/DeepSeek-Balance-Whale-Widget은 DeepSeek Harness(DSH) Web 화면 우측 하단에 상주하며 DeepSeek API 잔액과 사용 금액을 보여 주는 고래 캐릭터 플러그인입니다. 별(star)은 4,608개이고, 라이선스는 MIT입니다.

### 주요 기능
- **잔액·소비 기록**: 잔액을 60초마다 자동으로 갱신합니다. 잔액이 바뀌면 숫자가 롤링 애니메이션으로 표시되고, 오늘 사용액과 대화 턴별 비용도 실제 토큰 usage 기준으로 계산합니다.
- **드래그·스냅**: 네 가장자리에 스냅할 수 있고, 왼쪽에 붙으면 좌우로 반전되며, 누르면 말랑하게 눌리는 효과가 있습니다.
- **말풍선 커스터마이징**: 클릭 순서, 모듈형 레이아웃, 가중치 랜덤 문구·이미지, 잔액·피크/오프피크 모듈을 지원합니다.
- **멀티 벤더 지원**: 34개의 벤더 템플릿(OpenRouter, Kimi, OpenCode Go 등)으로 잔액과 쿼터를 조회합니다.
- **사운드·알림**: 누름 효과음, 작업 종료음, 질문·승인 대기 알림, 잔액 경고와 일일 예산 알림이 있습니다.

### 사용 시나리오
DeepSeek API를 코딩 에이전트(DSH)로 자주 쓰는 개발자가 토큰 비용을 실시간으로 확인할 때 쓸 수 있습니다. 대화가 끝날 때마다 비용을 확인하거나, 예산을 초과하기 전에 알림을 받는 용도입니다. 여러 LLM 벤더의 잔액을 한 위젯에서 모아 보는 용도로도 쓸 수 있습니다.

### 기술 스택
JavaScript 기반입니다. 호스트 쪽은 `lib/index.js`(라우트, 기록, 오디오 서비스)와 `lib/accounting.mjs`(고정소수점 회계 원장)이고, 프런트엔드는 `assets/whale-widget.js`입니다. 표준 DSH bundle 플러그인(`cordis.patch.yml`)이며 npm으로 배포합니다. 데이터는 `~/.dsh`의 JSON 파일에 저장합니다.

### 주목 이유
DeepSeek Harness 생태계가 커지면서 이 플러그인도 함께 주목받는 것으로 보입니다. 귀여운 캐릭터에 실용적인 비용 추적을 결합했고, 높은 커스터마이징 자유도와 활발한 커뮤니티 기여(여러 PR과 이슈)가 인기 요인입니다. 최근에는 Codex 버전을 별도 저장소로 분리했습니다.

### 실용성 평가
`dsh plugin --profile web add dsh-whale-widget` 한 줄로 설치할 수 있고, 현재 버전은 v0.3.19 전후입니다. 문서가 매우 상세하고, 보안도 신경 썼습니다. 쓰기 요청은 로컬 호스트만 허용하고, 인증 정보는 DSH credential 서비스에만 저장합니다.

다만 주의할 점이 있습니다.
- DSH 전용이므로 다른 환경에서는 쓸 수 없습니다.
- 공식 데스크톱 클라이언트는 `desktop` profile이라 설치 방식이 다릅니다.
- 많은 벤더에는 잔액 조회 API가 없어 사용액이 추정치입니다.
- `assets/`의 아트워크는 MIT 범위 밖이며 AI로 생성한 것입니다.

---

## 5. [initialcommit-com/git-sim](https://github.com/initialcommit-com/git-sim)

> The visual layer for Git in your own repos: simulate, record, replay, audit, and share entire Git workflows, wherever you or your agents run them.

- **Stars**: 4,684
- **Language**: Python
- **Topics**: developer-tools, devops, devtools, git, git-learn, git-learning, git-learning-tutorial, git-viewer, git-visualization, git-visualizer, gitpython, learn-git, manim, python, python3, vcs, version-control, version-control-system, visualization
- **License**: GPL-2.0

### 한줄 요약
**git-sim**은 Git 명령을 실행하기 전에 시뮬레이션하고, 실제 실행 중인 저장소의 변화를 기록·재생·공유할 수 있는 Python 기반 Git 시각화 도구입니다(Stars 4,684, GPL-2.0).

### 주요 기능
- **명령 시뮬레이션**: `git-sim rebase main`처럼 `git` 대신 `git-sim`을 붙이면 저장소를 바꾸지 않고 결과를 인터랙티브 그래프로 보여줍니다. merge, rebase, reset, cherry-pick, bisect, blame 등 다수의 명령을 지원합니다.
- **Live mode**: `git-sim live`가 사람이나 AI 에이전트가 실행한 모든 Git 작업을 실시간 애니메이션으로 기록합니다. 세션은 저장, 재생, HTML이나 비디오 내보내기가 가능합니다.
- **Pre-flight 안전 검사**: `git-sim preflight reset --hard HEAD~2`는 위험도(SAFE/CAUTION/DESTRUCTIVE), 유실될 커밋과 변경 사항, 복구 명령을 알려 줍니다.
- **AI 에이전트 연동**: `git-sim wire-agents`로 Claude Code, Codex, Cursor, Copilot CLI, Gemini CLI 등에 hook과 MCP 서버(`git_preflight`, `git_simulate`)를 설정합니다.
- **통합과 공유**: VS Code 확장(Cursor, Windsurf, VSCodium 지원), Jupyter 매직(`%gitsim`), GitHub PR Action을 제공합니다. 링크, embed, PNG/SVG, MP4 등으로 공유할 수 있습니다.

### 사용 시나리오
위험한 `reset --hard`나 `force push`, `rebase` 전에 결과를 미리 확인할 수 있습니다. Git을 배우는 학생이나 팀 교육에서는 시각 자료로 쓸 수 있습니다. AI 에이전트가 자동으로 Git을 다루는 환경에서는 파괴적 명령을 사람이 승인하도록 막는 안전장치가 됩니다. PR 리뷰에서는 머지 충돌 여부와 되돌리는 방법을 자동으로 코멘트할 수 있습니다.

### 기술 스택
Python 3.10~3.14와 Git이 필요하고 GitPython을 사용합니다. 애니메이션 영상(`--animate`)은 Manim으로 렌더링합니다. Linux 최소 환경에서는 `libEGL`, `libGL`, `fontconfig`가 필요합니다. 기본 출력은 웹 기반 viewer입니다. 그래프 데이터는 URL `#fragment`에 압축되어 서버로 전송되지 않습니다. `--open-in local`로 완전 오프라인 사용도 가능합니다.

### 주목 이유
AI 코딩 에이전트가 Git을 대신 실행하는 일이 늘면서 에이전트의 파괴적 명령을 통제하려는 수요가 커졌습니다. git-sim은 기존 학습용 시각화에서 에이전트 감사·안전 계층으로 방향을 넓혀 이 흐름에 맞췄습니다. 주요 에이전트 전반을 한 번에 연동하는 점도 관심을 끄는 요인으로 보입니다.

### 실용성 평가
`pip install git-sim` 한 줄로 설치해 바로 쓸 수 있고, 지원 명령 범위가 넓어 성숙도가 높습니다. 다만 GPL-2.0이므로 상업적 재배포 시 라이선스를 확인해야 합니다. 기본 viewer가 initialcommit.com에 의존하며, Public link를 만들면 그래프 데이터가 서버에 저장됩니다. 민감한 저장소라면 `--open-in local`을 권장합니다. Manim 기반 영상 렌더링은 무거울 수 있습니다.

---
