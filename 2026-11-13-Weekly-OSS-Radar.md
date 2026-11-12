# Weekly OSS Radar - 2026-11-13

> Auto-generated on 2026-11-13 05:03 KST

---

## 1. [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)

> Use Claude Code, Codex, Antigravity, VSCode, Pi, and OpenCode (and 6 other harnesses) for free (1.3B+ free tokens) from your terminal, app, IDE, or phone, and now from the browser with native browser sessions (multi-harness + multi-model) like OpenClaw (voice supported + ToS friendly)

- **Stars**: 69,145
- **Language**: Python
- **License**: NOASSERTION

### 한줄 요약
Free Claude Code(FCC)는 Claude Code, Codex, Pi, OpenCode 등 12개 코딩 에이전트 하니스를 NVIDIA NIM, OpenRouter 등 61개 모델 제공자에 연결하는 로컬 프록시 서버입니다. 무료 토큰으로 코딩 에이전트를 쓸 수 있게 해 줍니다.

### 주요 기능
- **멀티 하니스·멀티 프로바이더 라우팅**: 12개 하니스를 61개 프로바이더(무료, 유료, 구독, 로컬)의 모델에 연결합니다. 스트리밍, 도구 호출, interleaved thinking을 네이티브로 유지합니다.
- **Claude Code 티어 매핑**: Fable, Opus, Sonnet, Haiku를 각각 다른 모델로 라우팅합니다.
- **다양한 사용 환경**: 터미널, 데스크톱 앱, VS Code·JetBrains 확장, Discord·Telegram 봇(Whisper 또는 NVIDIA NIM 음성 메모), 브라우저 세션을 지원합니다.
- **토큰 절감**: RTK와 Headroom을 사용해 토큰 사용량을 최대 90% 줄입니다.
- **안정성 기능**: 자동 재시도, 속도·동시성 제한, 모델/프로바이더 폴백, 다중 API 키 폴백을 제공합니다.

### 사용 시나리오
- NVIDIA NIM 무료 키로 `fcc-claude`를 실행해 비용 없이 코딩 에이전트를 씁니다.
- 외부에서 Telegram이나 Discord로 로컬 개발 작업을 원격 지시합니다.
- LM Studio, Ollama, llama.cpp 같은 로컬 모델을 Claude Code나 Codex 인터페이스로 사용합니다.
- 프로바이더 장애 시 폴백 모델로 자동 전환해 작업을 이어갑니다.

### 기술 스택
- **언어**: Python 3.14
- **도구**: uv(패키지 관리), pytest, ty(타입 체크), ruff, loguru
- **구조**: 로컬 서버 `fcc-server`(기본 `127.0.0.1:8082`)가 OpenAI 호환 `/v1` 엔드포인트를 제공합니다. Admin UI에서 키, 모델, 추론 강도(reasoning effort)를 관리합니다.
- **설치**: `install.sh`, `install.ps1`, 데스크톱 런처와 `fcc-update`, `fcc-doctor` 명령을 제공합니다.

### 주목 이유
Stars가 **69,145개**로, 코딩 에이전트 비용 부담이 커진 흐름을 반영합니다. README는 월 **1.3B+** 무료 토큰을 내세웁니다. 12개 하니스를 하나의 프록시로 묶고, 브라우저 네이티브 세션과 음성 입력까지 지원해 범용성이 높습니다.

### 실용성 평가
- 설치 스크립트와 Admin UI 덕분에 바로 시도할 수 있고, 기능도 풍부해 성숙도가 높아 보입니다.
- 무료 한도와 정책은 프로바이더가 결정하며 바뀔 수 있습니다. 구독형 플랜은 약관상 개인용 제한이 있을 수 있습니다.
- 라이선스는 **AGPL-3.0**이라 서비스 형태로 배포할 때 소스 공개 의무를 확인해야 합니다. GitHub 메타데이터에는 NOASSERTION으로 표시됩니다.
- Anthropic과 무관한 비공식 프로젝트입니다.
- `curl | sh` 설치 방식과 API 키 보관에 주의해야 합니다.

---

## 2. [xiufengsun/TokenTracker](https://github.com/xiufengsun/TokenTracker)

> Local-first AI token usage & cost tracker for 31 coding tools incl. Claude Code, Codex, Cursor, Gemini & DeepSeek Harness—with native apps. Never reads prompts.

- **Stars**: 2,232
- **Language**: JavaScript
- **Topics**: ai-coding-tools, ai-tools, antigravity, claude-code, cli, codex-cli, cost-tracker, cursor, dashboard, desktop-pet, desktop-widget, developer-tools, gemini-cli, local-first, macos-app, observability, privacy-first, token-tracker, usage-tracker, windows-app
- **License**: MIT

### 한줄 요약
TokenTracker는 Claude Code, Codex, Cursor, Gemini 등 47개 AI 코딩 도구의 토큰 사용량과 비용을 로컬에서 집계해 대시보드로 보여주는 local-first 트래커입니다. 프롬프트와 코드는 읽지 않습니다.

### 주요 기능
- **47개 도구 자동 감지**: SessionEnd hook, TOML notify 같은 hook 방식과 SQLite·JSONL을 읽는 passive reader 방식을 함께 씁니다. 첫 실행 때 자동 설치됩니다.
- **비용 엔진**: [LiteLLM](https://github.com/BerriAI/litellm) 가격표로 2,200개 이상의 모델 비용을 계산하며, 오프라인 스냅샷도 내장합니다.
- **대시보드와 네이티브 앱**: 사용 추세, 모델별 비용, 히트맵을 보여줍니다. macOS 메뉴바, Windows 트레이, Linux AppImage 앱과 위젯 4종을 제공합니다.
- **사용 한도 추적과 재미 요소**: 18개 provider의 quota를 실시간으로 확인할 수 있습니다. 데스크톱 펫과 15개 업적 트랙도 있습니다.
- **선택 기능**: 리더보드, 기기 간 클라우드 동기화, Skills 탭(250개 이상의 skill 동기화)이 있으며 모두 opt-in입니다.

### 사용 시나리오
여러 AI 코딩 도구를 함께 쓰면서 월별 비용과 한도 소진 속도를 한곳에서 보고 싶을 때 쓸 수 있습니다. `npx tokentracker-cli` 한 줄로 `localhost:7680`에서 대시보드를 열 수 있습니다. 노트북과 서버의 사용량은 오프라인 export/import나 클라우드 동기화로 합칠 수 있습니다. WSL 환경도 자동 탐색합니다.

### 기술 스택
- **언어**: JavaScript(Node.js 20+), 레포 언어 비중 1위
- **저장소와 UI**: 로컬 SQLite에 30분 단위 UTC bucket으로 집계하고, 웹 대시보드(React 계열로 추정)를 씁니다.
- **네이티브 앱**: macOS는 WKWebView, Windows는 WebView2, Linux는 WebKitGTK 기반입니다.
- **배포**: npm(`tokentracker-cli`), Homebrew, `.dmg`, `.exe`, `.deb`, `.rpm`
- **라이선스**: MIT

### 주목 이유
AI 코딩 에이전트가 늘면서 토큰 비용과 rate limit 관리 수요가 커졌습니다. ccusage나 Tokscale 같은 CLI 도구와 달리 GUI, 위젯, 펫, 업적 같은 게이미피케이션으로 차별화했습니다. Star는 2,232개이고, 阮一峰周刊 #393에 소개되었습니다. 지원 도구가 빠르게 늘고 있습니다.

### 실용성 평가
설치가 간단하고 지원 범위가 넓으며 MIT 라이선스라 바로 써볼 만합니다. 다만 다음 사항에 주의해야 합니다.
- 일부 provider(Devin 모델, hy3-preview 등)는 가격 정보가 없어 $0로 표시됩니다. 무료라는 뜻이 아닙니다.
- Grok Build 비용은 추정치입니다.
- 비공개 내부 로컬 포맷을 읽는 방식이라 도구가 업데이트되면 파서가 깨질 수 있습니다.
- 기본 telemetry(PostHog 등)는 `TOKENTRACKER_NO_TELEMETRY=1`로 끌 수 있습니다.
- TRAE Work CN은 로컬 인증 정보를 내부 API로 전송하므로 명시적 opt-in이 필요합니다.
- 클라우드 플랜은 월 4.99달러, 연 39.99달러이고, 셀프호스팅은 아직 technical preview입니다.

---

## 3. [andresgongora/synth-shell](https://github.com/andresgongora/synth-shell)

> Boost your terminal, script by script

- **Stars**: 1,137
- **Language**: Shell
- **Topics**: eye-candy, hackerman, maintenance, productivity, system-administration, terminal, utility
- **License**: GPL-3.0

### 한줄 요약
**synth-shell**은 bash 터미널에 색상, 시스템 상태 리포트, Git 상태 표시 프롬프트, 편의 alias를 추가하는 Shell 스크립트 모음입니다. 현재 star는 1,137개이고 라이선스는 GPL-3.0입니다.

### 주요 기능
- **시스템 상태 리포트**(`status.sh`): 새 터미널(로컬, SSH)을 열 때마다 외부 IP, CPU 온도, 부하 등을 보여 줍니다. CPU 부하나 메모리가 임계치를 넘으면 원인 진단 정보를 추가로 출력합니다. 사용자 지정 ASCII 로고나 배포판 로고도 표시합니다.
- **Fancy bash prompt**(`fancy-bash-prompt.sh`): powerline 스타일 삼각 구분자와 색상을 적용합니다. Git 저장소 안에서는 브랜치 이름과 상태(ahead, behind, diverged, dirty)를 아이콘으로 표시합니다.
- **better-ls**: `ls`가 기본으로 `-la`처럼 동작하고, 폴더를 먼저 정렬하며 숨김 파일은 구분선 뒤에 나열합니다.
- **alias 모음**: `grep`, `pacman`, `tree`, `dmesg`, `free`에 색상 옵션을 붙입니다. `sudo` 자동완성과 `history` 중복 제거도 포함합니다.
- 모든 기능은 선택 설치이며, 설정 파일로 커스터마이즈할 수 있습니다.

### 사용 시나리오
- 서버, Raspberry Pi, 워크스테이션에 SSH로 접속할 때 시스템 상태를 한눈에 확인하는 경우
- 여러 Git 저장소를 오가며 push/pull 필요 여부를 프롬프트에서 바로 확인하는 경우
- 터미널을 보기 좋게 꾸미면서 생산성도 높이고 싶은 경우

### 기술 스택
- **언어**: 순수 Bash(Shell)입니다.
- **설치 방식**: `setup.sh`로 user 단위(`~/.config/synth-shell/`) 또는 system-wide(`/etc/synth-shell/`)로 설치하고, `.bashrc`에서 스크립트를 호출합니다.
- **구조**: Git submodule을 사용하는 모듈형 구조입니다. `tests/test-install.sh`로 격리된 `HOME`에서 설치 테스트를 실행합니다.
- **의존성**: `powerline-fonts`와 `hack-ttf` 폰트가 필요하고, 터미널 locale은 UTF-8이어야 합니다.

### 주목 이유
토픽에 `eye-candy`, `productivity`, `system-administration`이 붙어 있습니다. 터미널 커스터마이징과 서버 관리 편의 도구에 대한 관심이 이어지는 흐름에 맞습니다. 2014년부터 2026년까지 오래 유지된 프로젝트이고, 최근 설치 테스트가 추가되는 등 활발히 관리되고 있어 다시 주목받는 것으로 보입니다. 다만 이번 주 star 증가 수치는 자료에 없어 정확한 원인은 알 수 없습니다.

### 실용성 평가
- 설치가 `git clone --recursive`와 `./setup.sh` 두 단계로 간단해 바로 쓸 수 있고, 성숙도도 높은 편입니다.
- 주의점:
  - powerline 폰트가 없으면 구분자가 깨질 수 있습니다.
  - Windows는 지원이 보장되지 않습니다.
  - bash 전용이라 zsh 사용자에게는 맞지 않습니다.
  - GPL-3.0이라 상업용 폐쇄 소스 용도에는 별도 문의가 필요합니다.
  - 기본 브랜치는 `master`입니다. `develop`은 불안정할 수 있습니다.

---

## 4. [extesy/hoverzoom](https://github.com/extesy/hoverzoom)

> Google Chrome extension for zooming images on mouse hover

- **Stars**: 2,093
- **Language**: JavaScript
- **Topics**: chrome-extension, hacktoberfest, hoverzoom, images, photos, productivity, zoom-images, zooming
- **License**: MIT

### 한줄 요약
**Hover Zoom+**는 마우스를 이미지나 동영상 위에 올리면 원본 크기로 확대해 보여 주는 오픈소스 브라우저 확장 프로그램입니다. 원조 HoverZoom이 악성코드에 오염되어 스토어에서 삭제된 뒤, 스파이웨어를 제거해 다시 만든 버전입니다.

### 주요 기능
- Facebook, Amazon 등 지원 사이트에서 이미지·동영상 위에 마우스를 올리면 원본 크기로 자동 확대합니다. 확대한 결과가 브라우저 창 안에 맞도록 크기를 조정합니다.
- `plugins` 디렉터리의 사이트별 플러그인 구조로 지원 사이트를 확장하고 유지보수합니다.
- Chrome, Mozilla Firefox, Microsoft Edge 세 브라우저를 지원합니다.
- 원본의 스파이웨어를 제거하고 사용자 데이터를 일절 수집하지 않습니다.
- Crowdin으로 커뮤니티가 다국어 번역에 참여할 수 있습니다.

### 사용 시나리오
- 쇼핑몰에서 상품 썸네일을 클릭하지 않고 바로 고해상도로 확인할 때 씁니다.
- SNS 피드나 갤러리에서 작은 미리보기 이미지를 빠르게 훑어볼 때 씁니다.
- 이미지가 많은 커뮤니티나 포럼을 탐색할 때 페이지 이동 없이 원본을 확인할 때 씁니다.

### 기술 스택
- 언어는 **JavaScript**이고 라이선스는 **MIT**입니다.
- Chrome 확장 구조(content script, 옵션 페이지)를 따릅니다.
- 사이트별로 이미지 원본 URL을 추출하는 플러그인 방식을 씁니다.
- 번역 관리는 Crowdin으로 합니다.
- 토픽은 chrome-extension, hacktoberfest, zoom-images 등입니다.

### 주목 이유
- 현재 **2,093 stars**를 기록 중입니다. 악성코드 사태로 신뢰를 잃은 확장 프로그램을 되살린 사례라서 브라우저 확장 프로그램의 공급망 보안에 대한 관심과 맞물립니다.
- 유지보수자는 이 확장을 절대 매각하지 않고 프라이버시를 침해하지 않겠다고 선언했습니다. 그 근거로 지금까지 받은 인수 제안 목록을 공개했습니다.
- hacktoberfest 토픽이 붙어 있어 오픈소스 기여가 활발합니다.
- README의 star-history 차트도 꾸준한 관심을 보여 줍니다.

### 실용성 평가
- Chrome Web Store, Firefox Add-ons, Edge Add-ons에 모두 등록되어 있어 즉시 설치해 쓸 수 있습니다.
- 이미 여러 해 운영된 프로젝트라 성숙도가 높습니다.
- 사이트 디자인이 바뀌면 해당 플러그인이 동작하지 않을 수 있습니다. 그럴 때는 GitHub Issues에 제보해야 합니다.
- 지원 사이트 목록을 먼저 확인하는 것이 좋습니다.
- 확장 프로그램은 모든 페이지에 접근하는 권한을 요구하므로, 공식 스토어 링크로만 설치하는 편이 안전합니다.

---

## 5. [happier-dev/happier](https://github.com/happier-dev/happier)

> Web, Desktop & Mobile client and orchestrator for Codex, Claude Code, OpenCode, Pi, Cursor, Grok, Antigravity, Kimi, Augment Code, Qwen, fully end-to-end encrypted

- **Stars**: 2,202
- **Language**: TypeScript
- **Topics**: ade, agent-ide, agent-orchestration, ai-agents, claude, claude-code, codex, coding-agent, developer-tools, development, devtools, gemini, ide, mobile-ade, mobile-app, opencode, orchestration, pi, vibecoding, worktrees
- **License**: MIT

### 한줄 요약
Happier는 Claude Code, Codex, OpenCode, Pi 등 100개 이상의 코딩 에이전트를 휴대폰·데스크톱·브라우저에서 병렬로 제어하고 오케스트레이션하는, 종단간 암호화(E2EE) 기반의 오픈소스(MIT) 클라이언트입니다.

### 주요 기능
- **멀티 디바이스 제어**: 한 세션을 모바일(iOS/Android), 데스크톱(macOS/Windows/Linux), 웹에서 동시에 이어서 사용할 수 있습니다.
- **에이전트 간 협업**: 세션 도중 Claude에서 Codex로 전환하거나, Claude가 Codex에 리뷰를 위임하는 등 서브에이전트를 교차 실행합니다.
- **통합 승인 인박스**: 여러 머신의 권한 요청과 질문을 한곳에 모으고, 푸시 알림으로 해당 세션을 바로 엽니다.
- **Git·worktree·diff 리뷰**: 앱에서 stage, commit, push, PR 생성을 하고, 줄 단위 코멘트를 에이전트에 되돌려 보냅니다.
- **계정 풀·사용량 추적**: 사용 한도에 도달하면 다른 계정으로 자동 전환하고, 5시간·주간 한도를 확인합니다.

### 사용 시나리오
외출 중 휴대폰으로 장시간 작업 중인 에이전트의 권한 요청을 승인하거나 방향을 조정할 수 있습니다. 여러 VPS와 dev box에서 에이전트를 병렬로 돌리며 한 목록에서 관리할 수도 있습니다. 한 머신의 세션을 다른 머신으로 handoff하거나, 읽기 전용 링크로 세션을 공유하는 용도에도 맞습니다.

### 기술 스택
TypeScript 기반 모노레포로, CLI(`@happier-dev/cli`), 데몬, 릴레이 서버, 모바일·데스크톱·웹 앱으로 구성됩니다. 에이전트는 ACP(Agent Client Protocol)로 연동하며 30개 이상을 지원합니다. `happier mcp serve`로 MCP 서버로도 쓸 수 있고, 음성 기능은 ElevenLabs, OpenAI, Gemini 등을 지원합니다. 릴레이는 암호화된 콘텐츠를 저장·전달만 하고 읽지 못하며, Docker와 Proxmox 셀프호스팅을 지원합니다.

### 주목 이유
Stars는 2,202개입니다. 코딩 에이전트가 늘고 병렬·멀티 에이전트 운영이 일반화되면서 "에이전트 관제실" 수요가 커졌습니다. 인기 프로젝트 Happy의 포크 성격으로 빠르게 기능을 확장했고, stable·preview·dev 채널을 운영합니다. 이 점이 주목받는 배경으로 보입니다.

### 실용성 평가
설치가 `curl` 한 줄 또는 데스크톱 앱으로 간단하고, 앱스토어와 Google Play에 정식 배포되어 즉시 사용할 수 있습니다. 기존 구독과 에이전트를 그대로 쓰므로 비용 부담도 적습니다. 다만 기능 범위가 넓어 아직 성숙 단계로 보기는 어렵고, dev 채널은 불안정합니다. 호스티드 클라우드는 stable 기준이라 preview·dev 기능과 호환되지 않을 수 있습니다. 라우팅 메타데이터는 서버에 노출되며, 셀프호스팅 시 저장 정책은 운영자가 정하므로 보안 설정을 확인해야 합니다.

---
