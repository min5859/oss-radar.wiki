# Weekly OSS Radar - 2026-10-20

> Auto-generated on 2026-10-20 05:02 KST

---

## 1. [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)

> Kronos: A Foundation Model for the Language of Financial Markets

- **Stars**: 41,531
- **Language**: Python
- **License**: MIT

### 한줄 요약
Kronos는 전 세계 45개 이상 거래소의 캔들스틱(K-line) 데이터로 사전학습한 최초의 오픈소스 금융 시장 파운데이션 모델로, 가격 시계열을 "언어"처럼 토큰화해 예측합니다(MIT 라이선스, Stars 41,531).

### 주요 기능
- **2단계 구조**: 전용 토크나이저가 OHLCV 데이터를 계층적 이산 토큰으로 양자화하고, 그 위에서 decoder-only 자기회귀 Transformer가 학습됩니다.
- **모델 패밀리**: Kronos-mini(4.1M, 컨텍스트 2048), small(24.7M), base(102.3M), large(499.2M, 비공개). mini, small, base는 Hugging Face에서 받을 수 있습니다. small과 base의 컨텍스트 길이는 512입니다.
- **`KronosPredictor`**: 전처리, 정규화, 예측, 역정규화를 처리합니다. `T`, `top_p`, `sample_count`로 확률적 예측이 가능하고, `predict_batch`로 여러 자산을 GPU에서 병렬 예측합니다.
- **파인튜닝 파이프라인**: Qlib 기반 A-share 예시로 데이터 준비, 토크나이저·predictor 파인튜닝(`torchrun` 멀티 GPU), 백테스트까지 제공합니다.
- **Live Demo**: BTC/USDT의 향후 24시간 예측을 시각화합니다.

### 사용 시나리오
암호화폐나 주식의 분봉·일봉 예측, 여러 종목의 일괄 예측, 퀀트 팩터(시그널) 생성 연구에 쓸 수 있습니다. 자체 시장 데이터로 파인튜닝해 도메인에 맞춘 모델을 만들거나, 금융 시계열 파운데이션 모델을 연구하는 용도에도 적합합니다.

### 기술 스택
Python 3.10+, PyTorch 기반 Transformer, pandas, Hugging Face Hub(`from_pretrained`)를 씁니다. 파인튜닝에는 `pyqlib`와 `torchrun`(멀티 GPU)을 사용하고, 실험 추적에는 선택적으로 Comet.ml을 씁니다. 구조는 토크나이저와 자기회귀 모델을 분리한 설계입니다.

### 주목 이유
시계열 파운데이션 모델(TSFM)과 금융 AI에 대한 관심이 커지는 흐름 속에서, 범용 TSFM과 달리 노이즈가 큰 금융 데이터에 특화되어 주목받습니다. 2025년 8월 arXiv 논문이 공개됐고 AAAI 2026에 채택되었으며(2025.11.10), 파인튜닝 스크립트도 공개되었습니다. 41K 이상의 star가 높은 관심을 보여줍니다.

### 실용성 평가
설치와 추론은 몇 줄로 간단해 바로 시험해 볼 수 있습니다. 다만 다음 점에 주의해야 합니다.
- 파인튜닝 예제는 README에서 직접 "데모이며 프로덕션용 퀀트 시스템이 아니다"라고 밝힙니다.
- 실거래에는 포트폴리오 최적화, 리스크 팩터 중립화, 거래비용·슬리피지 모델링이 추가로 필요합니다.
- 최대 모델인 large는 비공개입니다.
- `finetune/`의 주석 상당수가 AI(Gemini 2.5 Pro)가 생성한 것이라 부정확할 수 있습니다.
- 예측 결과가 수익을 보장하지 않습니다.

연구와 프로토타이핑용으로는 성숙도가 좋습니다.

---

## 2. [OrchestratorInc/agent-orchestrator](https://github.com/OrchestratorInc/agent-orchestrator)

> Open-source (Apache-2.0) orchestrator for Claude Code, Codex & 30+ coding agents. Plan, run and supervise agent teams from task to merged PR. Desktop (macOS, Windows, Linux) + iPhone & Android apps.

- **Stars**: 13,378
- **Language**: Go
- **Topics**: agent-fleet, agent-ide, agent-orchestration, agent-swarm, agentic-coding, ai-agents, ai-coding, claude-code, codex, codex-cli, coding-agents, developer-tools, git-worktrees, mobile, multi-agent, orchestration, orchestrator, parallel-agents, parallel-coding, skills
- **License**: Apache-2.0

### 한줄 요약
OrchestratorInc/agent-orchestrator는 Claude Code, Codex 등 30개 안팎의 코딩 에이전트를 작업별로 격리된 브랜치·worktree에서 병렬로 실행하고, 계획부터 PR 머지까지 하나의 Kanban으로 감독하는 Apache-2.0 데스크톱 오케스트레이터입니다.

### 주요 기능
- **Worker 세션**: 작업 하나에 에이전트 하나와 격리된 git worktree를 할당합니다. 구조화된 Chat과 에이전트 네이티브 터미널 UI 중 선택할 수 있습니다.
- **프로젝트 오케스트레이터**: 프로젝트 단위의 계획용 에이전트입니다. 큰 목표를 작업으로 쪼개 Worker를 생성하거나 재지정합니다.
- **실시간 Kanban**: Working / Needs you / In review / Ready to merge 상태를 세션, PR, CI, 리뷰 정보로 자동 계산합니다.
- **PR·CI·리뷰 피드백 루프**: 실패한 CI나 리뷰 코멘트를 해당 작업을 맡은 에이전트에게 되돌려 보냅니다.
- **에이전트 제어 브라우저**: Worker별로 격리된 브라우저 프로필에서 로컬 앱을 미리 봅니다.

### 사용 시나리오
여러 기능과 버그 수정을 동시에 진행하는 개인 개발자나 소규모 팀에 맞습니다. 브랜치 충돌 없이 에이전트를 병렬로 돌리고, 여러 터미널 대신 한 화면에서 PR과 CI 상태를 확인하며 병합 시점을 판단할 수 있습니다. 모호한 요구사항을 오케스트레이터와 먼저 논의해 계획으로 정리하는 용도로도 쓸 수 있습니다.

### 기술 스택
백엔드는 Go로 작성했습니다. 로컬 daemon이 에이전트 활동과 소스 컨트롤 상태를 감시하고, 상태 도출에는 CDC 방식을 씁니다. 프런트엔드는 `frontend/src/renderer` 구조로 보아 Electron 계열 데스크톱 앱으로 추정됩니다. macOS, Windows, Linux용 설치 파일(dmg, exe, AppImage, deb, rpm)과 iPhone·Android 앱을 제공합니다. 지원 에이전트는 Claude Code, Codex, Cursor, opencode, Aider, Copilot, Gemini CLI, OpenHands 등입니다.

### 주목 이유
Star가 13,378개이고 README 배지에는 상위 6k 레포로 표시됩니다. 단일 에이전트 사용에서 멀티 에이전트 병렬 개발로 넘어가는 흐름 속에서, 에이전트 간 컨텍스트와 브랜치를 관리하는 도구로 주목받고 있습니다. agent-orchestration, parallel-agents, git-worktrees 같은 토픽이 이 흐름을 보여 줍니다. 특정 벤더에 종속되지 않는다는 점도 강점입니다.

### 실용성 평가
설치 파일을 받아 레포를 지정하면 바로 쓸 수 있고, 자동 업데이트와 8개 언어 문서, Discord 커뮤니티가 있어 진입 장벽이 낮습니다. 다만 사용하려는 에이전트 CLI를 따로 설치하고 인증해야 합니다. macOS에서는 Gatekeeper 경고가 나올 수 있습니다. 에이전트마다 Worker·Chat·리뷰어 지원 범위가 달라 기능 매트릭스를 확인해야 합니다. 제품 텔레메트리가 수집되며(코드와 프롬프트는 제외), 끌 수 있습니다. 병렬 실행으로 토큰 비용이 늘 수 있다는 점도 유의해야 합니다.

---

## 3. [withmarbleapp/os-taxonomy](https://github.com/withmarbleapp/os-taxonomy)

- **Stars**: 6,042
- **Language**: JavaScript
- **License**: ODbL-1.0

### 한줄 요약
withmarbleapp/os-taxonomy는 초등 시기 아동이 배우는 내용을 1,591개의 micro-topic으로 쪼개고, 선수 지식 그래프와 국가 교육과정 표준에 연결한 오픈 데이터셋입니다.

### 주요 기능
- **Micro-topic 1,591개**: 주제마다 설명, 숙달 증거(evidence), 유형(conceptual, procedural 등), 과목·도메인, 연령 범위가 있습니다.
- **선수 관계 3,225개**: DAG 구조입니다. 각 edge에 `hard`/`soft` 강도와 한 줄 사유가 붙습니다.
- **교육과정 정렬**: NGSS, Common Core, UK National Curriculum 등의 표준과 연결됩니다.
- **교수 연구 1,051건**: Science와 Mathematics 주제의 교수법, 활동, 피드백, 평가 가이드를 담았습니다. 나머지 540개 주제에는 연구 자료가 없습니다.
- **도메인 클러스터 176개**: 학부모용 요약입니다.

### 사용 시나리오
- 에듀테크 앱에서 적응형 학습 경로나 진단 평가를 설계할 때 쓸 수 있습니다.
- 아이가 막힌 개념의 선수 지식을 역추적하는 데 쓸 수 있습니다.
- 교육과정 간 비교 연구나 AI 튜터 학습용 지식 그래프로 활용할 수 있습니다.
- 홈스쿨링 학부모가 학습 순서를 짤 때도 참고할 수 있습니다.

### 기술 스택
- 런타임이나 의존성이 없는 순수 UTF-8 JSON 데이터입니다.
- JSON Schema(`schema/`)와 SHA-256 checksum이 든 `manifest.json`을 제공합니다.
- 검증용으로 Node.js 스크립트(`scripts/validate.mjs`)와 테스트가 있습니다.
- 언어는 JavaScript로 표기되지만 사실상 데이터 레포입니다. `teaching-research.json`은 약 24MB입니다.

### 주목 이유
- Star가 6,042개로 단기간에 크게 늘었습니다.
- 대부분의 교육과정 데이터는 평면적인 표준 목록이거나 제품 안에 갇혀 있습니다. 이 레포는 그래프 구조로 공개해 AI 기반 개인화 학습 흐름에 맞습니다.
- 3D 회전 그래프 시각화가 눈길을 끌었고, withmarble.com/curriculum에서 인터랙티브 탐색도 가능합니다.

### 실용성 평가
- 데이터를 바로 불러 쓸 수 있고 검증 도구도 있어 접근성이 좋습니다. 현재 버전은 `v1`입니다.
- **라이선스 주의**: DB는 ODbL 1.0, 텍스트는 CC BY-SA 4.0이며 둘 다 attribution과 share-alike가 필요합니다. 파생 데이터베이스는 공개해야 하지만, 제품에 쓰는 것은 자유롭습니다. `curriculum-standards.json`은 upstream 라이선스를 따로 확인해야 합니다.
- 교수 연구는 에이전트가 작성했고 출처를 재검증하지 않았으며, 실증된 개입이 아닙니다. 따라서 근거 자료가 아닌 참고용 제안으로 다뤄야 합니다.
- 과목 편중(Science와 Mathematics 중심)과 부분적인 연구 커버리지도 한계입니다.

---

## 4. [TomBadash/Mouser](https://github.com/TomBadash/Mouser)

> A lightweight, open-source, fully local alternative to Logitech Options+ for remapping Logitech HID++ mice.

- **Stars**: 5,299
- **Language**: Python
- **Topics**: automation, controler, free, linux, linux-app, logi, logitech, logitech-options, macos, macos-app, mouse, mouse-remapping, mx-master, mx-master-3s, mx-master-4, open-source, productivity, python
- **License**: MIT

### 한줄 요약
**Mouser**는 Logitech Options+ 없이 HID++ 마우스(MX Master·MX Anywhere 등)의 버튼과 DPI를 로컬에서 리매핑하는 MIT 라이선스 오픈소스 앱입니다. 텔레메트리, 클라우드, 계정이 모두 필요 없습니다.

### 주요 기능
- **버튼 리매핑**: 제스처 버튼, 뒤로/앞으로, 모드 시프트, 가로 스크롤 등 거의 모든 프로그래밍 가능 버튼을 바꿀 수 있습니다. 40개 이상의 내장 액션과 사용자 정의 단축키를 지원하고, 앱별 프로필이 자동으로 전환됩니다.
- **장치 제어**: DPI는 200부터 최대 8000(MX Master)까지 조절합니다. Smart Shift(HID++ `0x2111`)와 Scroll Force, 스크롤 방향 반전도 지원합니다.
- **제스처 스와이프**: 버튼 하나로 탭 동작 1개와 상/하/좌/우 스와이프 동작 4개를 지정할 수 있습니다. MX Master 4의 Actions Ring과 햅틱도 지원합니다.
- **크로스 플랫폼**: Windows(`WH_MOUSE_LL`), macOS(`CGEventTap`, Intel·Apple Silicon 각각 빌드), Linux(`evdev`+`uinput`)에서 동작합니다. Bluetooth와 Logi Bolt 모두 쓸 수 있고 자동 재연결됩니다.
- **UI**: 영어, 중국어 간체, 중국어 번체를 지원하며 트레이/메뉴바 상주, 로그인 시 자동 시작, 단일 인스턴스 보호 기능이 있습니다.

### 사용 시나리오
- Options+ 계정이나 클라우드 연동이 부담스러운 사용자가 로컬 대안으로 쓸 수 있습니다.
- Chrome과 VS Code처럼 앱마다 다른 버튼 매핑을 쓰고 싶을 때 유용합니다.
- 사이드 버튼에 복사/붙여넣기, 데스크톱 전환, 미디어 제어를 할당하는 용도로 쓸 수 있습니다.
- Linux에서 Options+ 같은 설정 도구가 필요한 사용자에게 도움이 됩니다.

### 기술 스택
- 언어는 **Python 3.10+**(3.14까지 테스트)이고, UI는 Qt Quick(QML, `main_qml.py`)입니다.
- `hidapi` 기반 HID++ 통신을 쓰고, 패키징은 PyInstaller로 합니다.
- 플랫폼별 네이티브 훅을 쓰는 Engine + 재연결 구조이며, 태그를 푸시하면 GitHub Actions가 4개 플랫폼 빌드를 자동 릴리스합니다.

### 주목 이유
- **5,299 star**를 얻으며 빠르게 성장 중입니다. 설정 도구가 클라우드와 계정에 의존하는 데 대한 피로감이 커지면서 "로컬 우선, 무텔레메트리" 흐름과 맞아떨어진 것으로 보입니다.
- 기여자가 많아 MX Master 4 지원, macOS/Linux 포팅, 다국어 지원이 빠르게 늘고 있습니다.

### 실용성 평가
- 압축을 풀어 바로 실행할 수 있는 빌드를 제공해 진입 장벽이 낮습니다. MX Master와 MX Anywhere 계열은 완성도가 높습니다.
- 주의점은 다음과 같습니다.
  - **Options+와 동시에 실행할 수 없습니다.**
  - 프로필 매핑이 아직 전역이라 장치별로 분리되지 않습니다.
  - Linux는 GNOME 등 대부분의 Wayland에서 앱 감지가 제한됩니다.
  - macOS는 Accessibility 권한이 필요하고, 릴리스는 notarize 없이 ad-hoc 서명만 되어 있습니다.
  - 관리자 권한 창이나 일부 게임에서는 입력 주입이 안 될 수 있습니다.
  - MX Vertical 등 다른 모델은 전용 오버레이가 없어 범용 카드로 표시됩니다.

---

## 5. [vibheksoni/stealth-browser-mcp](https://github.com/vibheksoni/stealth-browser-mcp)

> Stealth browser automation for AI agents over MCP and the Chrome DevTools Protocol: navigation, network hooks, DOM extraction, and pixel-accurate UI cloning.

- **Stars**: 3,054
- **Language**: Python
- **Topics**: ai-agent-tools, ai-tools, anthropic, anti-bot-bypass, automation-tools, browser-automation, chrome-devtools, claude-mcp, cloudflare-bypass, developer-tools, fastmcp, mcp-server, model-context-protocol, network-interception, nodriver, python, stealth-browser, undetectable-browser, web-automation, web-scraping
- **License**: MIT

### 한줄 요약
`stealth-browser-mcp`는 nodriver, Chrome Development Protocol(CDP), FastMCP를 기반으로, MCP 호환 AI 에이전트가 안티봇 검사를 우회하며 실제 Chrome 계열 브라우저를 제어하게 해 주는 Python MCP 서버입니다.

### 주요 기능
- **안티봇 대응**: Cloudflare, Queue-It 방식의 챌린지를 테스트에서 통과했습니다. 결과는 사이트, 지역, 브라우저 버전에 따라 달라집니다.
- **101개 도구, 11개 섹션**: 탐색, 요소 상호작용, 쿠키, 탭, 디버깅 등을 제공합니다. `--minimal`(21개)이나 `--disable-*`로 도구를 줄일 수 있습니다.
- **픽셀 단위 UI 클로닝**: CDP로 CSS, DOM 구조, 이벤트, 애니메이션, 에셋을 추출합니다.
- **네트워크 검사와 동적 훅**: 요청과 응답을 조회하고, 제한된 Python 훅으로 요청을 차단, 리다이렉트, 수정합니다.
- **CDP 직접 실행**: JavaScript 실행, pre-document 스크립트, 사람 같은 타이핑, 신뢰된 키 이벤트를 지원합니다.

### 사용 시나리오
- 경쟁사 가격과 기능을 수집해 비교표를 만드는 시장 조사
- 랜딩 페이지 히어로 섹션 같은 UI를 복제하는 작업
- 재고 변동 모니터링
- 네트워크 요청을 가로채 API 엔드포인트를 분석하는 리버스 엔지니어링
- 허용된 경로의 파일을 업로드하는 폼 자동화

### 기술 스택
- Python 3.10+, nodriver, FastMCP, Chrome/Chromium/Edge
- stdio와 HTTP 전송을 지원하며, HTTP는 Bearer 토큰으로 인증합니다.
- Windows, macOS, Linux, Docker, CI에서 동작합니다.
- 유휴 브라우저 자동 정리, 임시 프로필(`uc_*`) 정리, hot reload를 갖췄습니다.
- 버전은 0.2.5, 라이선스는 MIT입니다.

### 주목 이유
AI 에이전트가 실제 웹을 다루는 수요가 커지면서, Playwright MCP(약 20개 도구)가 자주 막히는 문제를 보완하는 도구로 관심을 받고 있습니다. 현재 **3,054 stars**를 기록했습니다. 주간 자동 스텔스 벤치마크(`STEALTH_TESTS.md`)와 Agent Skill을 제공하는 점도 눈에 띕니다.

### 실용성 평가
- Claude Code, Claude Desktop, Cursor에 JSON 설정만 추가하면 바로 쓸 수 있습니다.
- 아직 0.x 버전이라 API가 바뀔 수 있고, 우회 성공률도 보장되지 않습니다.
- CDP 실행, 쿠키 접근, 요청 가로채기 같은 강력한 권한을 노출합니다. 로컬 stdio와 신뢰된 클라이언트에서만 쓰고, HTTP를 쓸 때는 반드시 토큰을 설정해야 합니다.
- 스크래핑에서는 대상 사이트의 약관과 법적 문제를 확인해야 합니다.
- README에 스폰서 광고(NodeMaven)가 포함되어 있습니다.

---
