# Weekly OSS Radar - 2026-08-18

> Auto-generated on 2026-08-18 05:02 KST

---

## 1. [Hmbown/CodeWhale](https://github.com/Hmbown/CodeWhale)

> Open-source, community-driven agent harness

- **Stars**: 40,826
- **Language**: Rust
- **Topics**: ai, ai-agent, alibaba-cloud, anthropic, cli, coding-agent, deepseek, deepseek-harness, dsh, grok, harness, kimi, llm, openai, qwen, rust, terminal, tui
- **License**: MIT

### 한줄 요약
CodeWhale은 사용자가 원하는 AI 모델을 조합해 코드 탐색·수정·명령 실행·검증을 수행하는 Rust 기반 오픈소스 터미널 코딩 에이전트입니다.

### 주요 기능
- DeepSeek, Claude, GPT, Kimi, GLM과 30개 이상의 provider 및 Ollama·vLLM 같은 로컬 모델을 지원합니다.
- 역할별로 provider, model, reasoning tier를 지정하는 Fleet 방식의 다중 에이전트 협업을 제공합니다.
- TUI 대화형 작업, `codewhale exec` 기반 CI·스크립트 자동화, 로컬 Web 클라이언트를 지원합니다.
- `/undo`와 `/restore`로 변경을 되돌리고, append-only ledger를 이용해 중단된 Fleet 작업을 재개합니다.
- Plan 모드, 명령 승인, macOS Seatbelt·Linux bubblewrap, 저장소 constitution을 통해 권한을 통제합니다.

### 사용 시나리오
개발자는 터미널에서 실패한 테스트 수정, 코드 리팩터링, 반복 작업 자동화를 맡길 수 있습니다. 저렴하고 빠른 모델이 작업을 지휘하고 고성능 추론 모델이 구현·검토하도록 역할을 나누거나, CI에서 headless 에이전트로 활용하기에도 적합합니다.

### 기술 스택
핵심 런타임은 Rust로 작성됐으며 MIT License로 배포됩니다. npm, Cargo, Docker, Nix, Scoop, Android/Termux 설치를 지원하고, 로컬 실행 중심의 TUI·CLI·Web 구조를 갖췄습니다. MCP, lifecycle hook, VS Code 확장 scaffold와 DeepSeek Harness 연동도 제공합니다.

### 주목 이유
현재 40,826 Stars를 확보했으며, 특정 모델에 종속되지 않는 “bring your own model” 전략이 강점입니다. 단일 에이전트보다 역할별 모델 조합과 비용·성능 최적화를 중시하는 최근 coding-agent 흐름에 부합하고, 다국어 문서와 활발한 커뮤니티 확장성도 돋보입니다.

### 실용성 평가
`npm install -g codewhale`로 즉시 시험할 수 있고 모델 전환, 권한 관리, 복구 기능이 갖춰져 실사용 가능성이 높습니다. 다만 VS Code 연동은 아직 marketplace 정식 배포 전이며, provider별 인증·가격·품질 차이와 Linux sandbox의 별도 설정을 확인해야 합니다.

---

## 2. [agalwood/Motrix](https://github.com/agalwood/Motrix)

> A full-featured download manager.

- **Stars**: 52,989
- **Language**: TypeScript
- **Topics**: aria2, bittorrent, bt, download, download-manager, electron, linux, mac, macos, magnet, motrix, torrent, windows
- **License**: NOASSERTION

### 한줄 요약
Motrix는 HTTP·FTP·BitTorrent·마그넷 링크를 지원하며 데스크톱과 헤드리스 서버 환경에서 사용할 수 있는 현대적인 오픈소스 다운로드 관리자입니다.

### 주요 기능
- macOS·Windows·Linux 데스크톱 앱과 Docker 기반 헤드리스 서버를 함께 지원합니다.
- 파일별 선택이 가능한 BitTorrent, 마그넷 링크, tracker 자동 관리, UPnP·NAT-PMP 및 다중 속도 제한 프로필을 제공합니다.
- SQLite 세션 복구, 실시간 전송 통계, 완료 알림, 브라우저 확장 프로그램 연동을 지원합니다.
- JSON-RPC 2.0 기반 MDXP와 `@motrix/cli`를 통해 셸·NAS·AI agent에서 다운로드를 원격 제어할 수 있습니다.
- QuickJS 격리 환경과 세분화된 권한 체계를 갖춘 플러그인 SDK·마켓플레이스를 제공합니다.

### 사용 시나리오
일반 사용자는 여러 프로토콜의 대용량 파일과 torrent를 하나의 GUI에서 관리할 수 있습니다. NAS·홈 서버에서는 Web UI와 Docker 서버로 상시 다운로드 환경을 구축하고, 개발자는 CLI나 MDXP를 자동화 파이프라인 및 AI agent에 연결할 수 있습니다. URL Resolver 플러그인을 활용한 미디어 링크 추출도 가능합니다.

### 기술 스택
TypeScript strict mode를 중심으로 Electron 43, React 19, Tailwind CSS 4, Vite 8을 사용합니다. 다운로드 엔진은 Motrix가 관리하는 aria2 fork이며, 저장소는 better-sqlite3, 검증은 Zod 4, 서버는 Node.js·Fastify·WebSocket 기반입니다. UI→공유 core→engine adapter→aria2의 4계층 구조로 데스크톱과 서버가 core를 공유하며, Vitest·Playwright·Biome로 품질을 관리합니다.

### 주목 이유
GitHub Star 52,989개를 확보한 대표적 오픈소스 다운로드 관리자가 v2인 Motrix Turbo로 전면 재구축되고 있습니다. 현재 `v2.0.0-beta.18` 단계로, 단순 GUI 도구를 넘어 CLI·브라우저 확장·플러그인 생태계·헤드리스 서버까지 확장한 점이 최근 AI agent 및 홈 서버 자동화 흐름과 맞닿아 있습니다.

### 실용성 평가
v1은 널리 알려진 프로젝트지만 v2는 아직 beta이므로 운영 환경의 즉시 전환에는 주의가 필요합니다. 특히 v1 데이터 이전이 검증되지 않았고 Windows x64 패키지는 미서명 상태입니다. 기존 데이터 백업 후 별도 계정이나 Docker 디렉터리에서 병행 시험하는 것이 안전합니다. 개발에는 Node.js 22 이상이 필요하며, README 기준 라이선스는 MIT입니다.

---

## 3. [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)

> Hundreds of models & providers. One command to find what runs on your hardware.

- **Stars**: 32,181
- **Language**: Rust
- **Topics**: gguf, llm, localai, mlx, skill, unsloth
- **License**: MIT

### 한줄 요약
llmfit은 RAM·CPU·GPU/VRAM을 자동 감지해 수백 개의 LLM 가운데 실제로 구동 가능한 모델을 추천하는 Rust 기반 터미널 도구입니다.

### 주요 기능
- 모델별 메모리 적합도, 예상 속도, 품질, context 크기를 종합 평가해 순위를 제공합니다.
- interactive TUI와 자동화용 CLI·JSON 출력을 모두 지원합니다.
- multi-GPU, MoE 아키텍처, dynamic quantization을 반영해 구동 가능성을 계산합니다.
- Ollama, llama.cpp, MLX, Docker Model Runner, LM Studio와 연동합니다.
- 실제 tok/s와 TTFT를 측정하고, 결과를 로컬에 저장하거나 커뮤니티 데이터로 제출할 수 있습니다.

### 사용 시나리오
로컬 LLM을 내려받기 전에 `llmfit` 또는 `llmfit fit`을 실행해 장비에 적합한 모델과 quantization을 고를 수 있습니다. 개발자는 `llmfit recommend --json`을 스크립트나 agent 파이프라인에 연결하고, 운영자는 `bench`로 실측 성능을 확인하거나 `doctor`로 하드웨어 감지 문제를 진단할 수 있습니다.

### 기술 스택
핵심 구현 언어는 Rust이며 TUI와 classic CLI를 함께 제공합니다. 메모리 대역폭 모델, runtime sampling, 커뮤니티 실측치를 조합해 속도를 추정하고, 각 수치의 가정과 검증 명령도 공개합니다. Homebrew, Scoop, MacPorts, uv/pip, Docker/Podman 및 사전 빌드 바이너리를 지원하며 라이선스는 MIT입니다.

### 주목 이유
현재 GitHub Star 32,181개를 기록했으며, “어떤 로컬 모델이 내 장비에서 잘 도는가”라는 실질적인 선택 문제를 한 명령으로 해결합니다. 특히 llmfit 1.0 이후 추정치의 검증 가능성을 강화했고, 최근에는 TUI에서 benchmark 결과를 바로 공유해 동일 하드웨어 사용자가 측정값 `✓`를 활용할 수 있게 한 점이 성장 동력입니다.

### 실용성 평가
설치 경로와 provider 지원이 폭넓어 즉시 사용하기 좋고, CI·Windows 코드 서명·상세 문서도 갖춰 성숙도가 높습니다. 다만 성능 수치는 기본적으로 추정값이므로 최종 선택 전 직접 benchmark가 필요하며, 모델 다운로드나 leaderboard 기능 사용 시에만 외부 통신이 발생한다는 점도 확인해야 합니다.

---

## 4. [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills)

> 817 structured cybersecurity skills for AI agents · Mapped to 6 frameworks: MITRE ATT&CK, NIST CSF 2.0, MITRE ATLAS, D3FEND, NIST AI RMF & MITRE F3 (Fight Fraud) · agentskills.io standard · Works with Claude Code, GitHub Copilot, Codex CLI, Cursor, Gemini CLI & 20+ platforms · 29 security domains · Apache 2.0

- **Stars**: 28,304
- **Language**: Python
- **Topics**: ai-agents, claude-code, cloud-security, cybersecurity, devsecops, ethical-hacking, incident-response, infosec, llm, malware-analysis, mcp, mitre-attack, nist-csf, osint, penetration-testing, red-team, security, security-automation, threat-hunting, threat-intelligence
- **License**: Apache-2.0

### 한줄 요약

Anthropic Cybersecurity Skills는 AI 에이전트에 보안 실무 절차를 제공하는, 29개 보안 영역과 6개 표준 프레임워크에 매핑된 817개 오픈소스 스킬 라이브러리입니다.

### 주요 기능

- Cloud Security, Threat Hunting, Digital Forensics, Red Teaming 등 29개 영역의 실무 워크플로를 제공합니다.
- 805개 스킬을 MITRE ATT&CK v19.1에, 804개를 NIST CSF 2.0에 연결하며 MITRE ATLAS·D3FEND·F3와 NIST AI RMF도 지원합니다.
- YAML frontmatter로 스킬을 탐색한 뒤 필요한 Markdown 절차와 참고 자료만 불러오는 점진적 로딩 방식을 사용합니다.
- Claude Code, GitHub Copilot, Codex CLI, Cursor, Gemini CLI 등 26개 이상의 플랫폼과 호환됩니다.
- 절차마다 사용 조건, 사전 준비, 단계별 실행 방법, 결과 검증 기준을 일관된 구조로 제공합니다.

### 사용 시나리오

SOC 경보 분류, Volatility3 기반 메모리 포렌식, 악성코드 분석, 클라우드 침해 범위 조사, 위협 헌팅, 모의 침투 등에 활용할 수 있습니다. 예를 들어 메모리 덤프 분석 요청을 받으면 관련 스킬을 검색해 LSASS 접근 흔적과 이벤트 로그를 조사하고 결과를 MITRE ATT&CK T1003에 연결할 수 있습니다.

### 기술 스택

주 언어는 Python이며, 각 스킬은 `SKILL.md`, YAML frontmatter, 참고 문서, 보조 스크립트와 템플릿으로 구성됩니다. agentskills.io 표준을 따르며 전체 탐색에는 스킬당 약 30 tokens, 실제 워크플로 로딩에는 약 500~2,000 tokens가 필요합니다. 라이선스는 Apache-2.0입니다.

### 주목 이유

28,304 stars를 확보했고, 2026년 3월 v1.0.0의 734개 스킬·26개 영역에서 현재 817개·29개 영역으로 빠르게 확장됐습니다. 특히 최신 MITRE ATT&CK v19.1과 금융사기 대응용 MITRE F3 v1.1까지 반영해, 범용 AI 에이전트를 보안 실무에 투입하려는 흐름과 맞닿아 있습니다.

### 실용성 평가

복제하거나 `npx skills add`로 즉시 적용할 수 있어 도입 장벽은 낮습니다. 다만 최신 확장은 정식 릴리스보다 `main`에 먼저 반영되어 운영 환경에서는 버전 고정과 절차 검증이 필요합니다. 공격·피싱·C2 등 이중용도 기술도 포함하므로 소유 시스템이나 명시적 허가를 받은 환경에서만 사용해야 하며, Anthropic 공식 프로젝트가 아니라는 점도 유의해야 합니다.

---

## 5. [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader)

> Production-grade Rust-native trading engine with deterministic event-driven architecture

- **Stars**: 25,817
- **Language**: Rust
- **Topics**: algorithmic-trading-engine, artificial-intelligence, crypto-trading, equity-trading, forex, futures-trading, machine-learning, options-trading, python, rust, sports-betting, trading, trading-platform
- **License**: LGPL-3.0

### 한줄 요약
NautilusTrader는 연구·결정론적 백테스트·실거래를 동일한 실행 모델로 연결하는 Rust 기반의 프로덕션급 멀티자산 알고리즘 트레이딩 엔진입니다.

### 주요 기능
- 나노초 정밀도의 호가·체결·봉·오더북 데이터를 이용해 여러 거래소, 종목, 전략을 동시에 백테스트합니다.
- 연구와 실거래에서 동일한 event-driven architecture와 시간 모델을 사용해 전략 코드 변경 없이 배포할 수 있습니다.
- CEX·DEX·FX·주식·선물·옵션·스포츠 베팅을 지원하며 REST API와 WebSocket adapter를 확장할 수 있습니다.
- IOC, FOK, GTC, OCO, OTO, iceberg, post-only 등 고급 주문 유형과 실행 조건을 제공합니다.
- 빠른 실행 성능으로 RL·ES 기반 AI 트레이딩 에이전트 학습도 지원합니다.

### 사용 시나리오
Python으로 전략을 빠르게 개발한 뒤 동일한 로직을 실거래에 투입하려는 퀀트 개발자에게 적합합니다. Binance·Bybit·Coinbase·Interactive Brokers 등 여러 venue를 연결한 시장조성, 차익거래, 포트폴리오 전략과 대규모 이벤트 기반 시뮬레이션에 활용할 수 있습니다. 지연시간이 중요한 구성 요소는 Rust로 직접 구현할 수 있습니다.

### 기술 스택
핵심 엔진은 Rust 1.97.1, 비동기 네트워킹은 tokio, 메모리 할당은 mimalloc을 사용합니다. 전략·설정·오케스트레이션은 Python 3.12~3.14가 담당하며 PyO3로 Rust v2 runtime과 연결됩니다. Linux·macOS·Windows, Docker, 선택적 Redis 영속화를 지원합니다. 가격·수량은 최대 소수점 16자리의 128-bit 고정밀 모드를 제공합니다.

### 주목 이유
25,817 stars 규모의 높은 관심과 함께, Python의 연구 생산성과 Rust의 성능·안전성을 결합해 research-to-live 불일치 문제를 직접 해결한다는 점이 돋보입니다. crypto뿐 아니라 전통 금융과 prediction market까지 stable adapter 범위를 넓혔고, 현재 v2 release candidate를 통해 안정적인 2.x API로 전환 중입니다.

### 실용성 평가
PyPI wheel로 바로 설치할 수 있어 진입 장벽이 낮고, 문서·예제·CI·보안 체계도 프로덕션 지향적입니다. 다만 아직 활발히 개발 중이라 release 간 breaking change가 가능하며, `2.0.0rcN`과 nightly 빌드는 실제 자금 운용에 권장되지 않습니다. 실거래 전 adapter 안정성, 체결 모델, 위험관리 로직을 별도로 검증해야 하며 LGPL-3.0 라이선스 조건도 확인해야 합니다.

---
