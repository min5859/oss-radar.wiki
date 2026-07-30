# Weekly OSS Radar - 2026-07-31

> Auto-generated on 2026-07-31 05:02 KST

---

## 1. [herdrdev/herdr](https://github.com/herdrdev/herdr)

> the runtime your coding agents live on

- **Stars**: 22,709
- **Language**: Rust
- **Topics**: agent, agent-orchestration, ai, ai-agents, claude-code, cli, codex, coding-agents, developer-tools, devtools, multiplexer, rust, terminal, terminal-multiplexer, terminal-ui, tmux, tui, workspace-manager
- **License**: Apache-2.0

### 한줄 요약
herdr는 Claude Code, Codex 같은 coding agent를 터미널 안에서 여러 개 실행·감시·재접속할 수 있게 해주는 Rust 기반 agent multiplexer입니다.

### 주요 기능
- 여러 agent의 상태를 한 화면에서 확인: blocked, working, done 상태와 실제 터미널 출력을 함께 표시
- 세션 detach/reattach 지원: `ctrl+b q`로 분리해도 agent는 계속 실행되며, 다른 터미널이나 SSH에서도 재접속 가능
- agent용 socket API 제공: agent가 직접 pane을 생성하고 출력 읽기, 대기, 협업 흐름을 구성할 수 있음
- 키보드와 마우스 모두 지원: tmux-style prefix key와 click, drag, split 조작을 함께 제공
- plugin 시스템과 marketplace를 통해 pane 및 workflow 확장 가능

### 사용 시나리오
여러 coding agent를 동시에 돌리며 레포 분석, 코드 수정, 테스트, 리뷰를 병렬로 진행하는 개발자에게 적합합니다. 예를 들어 Claude Code가 구현을 맡고 Codex가 테스트나 리뷰를 수행하는 상황에서, 각 agent의 터미널을 pane으로 나누어 상태를 확인하고 장시간 작업은 detach한 뒤 나중에 재접속할 수 있습니다. SSH 환경이나 원격 서버에서 agent 작업을 지속 실행해야 하는 경우에도 유용합니다.

### 기술 스택
주 언어는 Rust이며, “one rust binary, no electron”을 강조합니다. 별도 Electron 앱이 아니라 사용자가 이미 쓰는 terminal 위에서 동작하는 TUI/terminal multiplexer 계열 도구입니다. Homebrew, mise, shell install script, Windows beta PowerShell install을 지원하며, 개발은 `cargo build --release`, `just test`, `just check` 흐름을 사용합니다. 라이선스는 Apache-2.0입니다.

### 주목 이유
GitHub Stars가 22,709개로 매우 높고, `agent`, `ai-agents`, `claude-code`, `codex`, `terminal-multiplexer`, `tmux`, `workspace-manager` 같은 토픽이 붙어 있어 최근 coding agent 운영 문제를 정면으로 다룹니다. 단일 agent 사용을 넘어 여러 agent를 장시간 병렬 운용하는 흐름이 확산되면서, agent 전용 runtime과 orchestration 도구에 대한 관심이 커진 맥락에서 주목받고 있습니다.

### 실용성 평가
설치 경로가 `curl`, `brew install herdr`, `mise use -g herdr`, binaries까지 제공되어 즉시 시험해보기 쉽습니다. README 기준으로 docs, quick start, configuration, session state, remote, integrations, plugins, socket api 문서가 준비되어 있어 실사용 진입 장벽도 낮은 편입니다. 다만 agent workflow 중심 도구이므로 일반 터미널 multiplexer 대체재라기보다 Claude Code, Codex 등 agent를 많이 쓰는 팀에서 가치가 큽니다. Windows는 beta로 표시되어 있어 안정성이 중요한 환경에서는 macOS/Linux 중심으로 검증하는 것이 좋습니다.

---

## 2. [paperswithbacktest/awesome-systematic-trading](https://github.com/paperswithbacktest/awesome-systematic-trading)

> A curated list of awesome libraries, packages, strategies, books, blogs, tutorials for systematic trading.

- **Stars**: 10,927
- **Language**: Python
- **Topics**: algorithmic-trading, algotrading, alpha, arbitrage-bot, awesome, awesome-list, book, finance, futures, futures-historical-data, futures-market, futuresmarkets, paper, quant, quantitative-finance, quantitative-trading, trading-algorithms, trading-bot, trading-strategies

### 한줄 요약
awesome-systematic-trading은 systematic trading/quantitative trading 전략을 찾고 개발·운영하기 위한 라이브러리, 전략, 책, 영상, 블로그, 강의를 큐레이션한 Awesome list입니다.

### 주요 기능
- 연구 및 실거래용 **97개 libraries and packages**를 분야별로 정리
- 기관·학계 기반 **40+ trading strategies**와 Sharpe Ratio, 변동성, 리밸런싱 주기 제공
- 초보자부터 전문가까지 참고할 수 있는 **55권 books** 목록 제공
- **23개 videos/interviews**, blogs, courses 등 학습 자료 연결
- Backtesting, live trading, Broker APIs, Data Sources, Machine Learning, Risk, Visualization 등 실무 카테고리로 분류

### 사용 시나리오
퀀트 트레이딩을 처음 시작하는 개발자나 리서처가 어떤 도구를 써야 할지 비교할 때 유용합니다. 예를 들어 Python 기반 백테스트 프레임워크를 찾는다면 `backtrader`, `zipline`, `QuantConnect Lean`, `vectorbt` 등을 한눈에 비교할 수 있고, crypto trading bot이 필요하면 `Freqtrade`, `Jesse`, `OctoBot`, `Hummingbot` 같은 후보를 빠르게 찾을 수 있습니다. 또한 전략 아이디어를 탐색하거나 논문 기반 전략의 Sharpe Ratio와 구현 예제를 확인하는 출발점으로도 적합합니다.

### 기술 스택
이 저장소 자체는 실행형 애플리케이션이라기보다 Markdown 중심의 curated list이며, GitHub 메타데이터상 주 언어는 **Python**입니다. 포함된 리소스는 Python이 가장 많지만 C++, Go, Rust, TypeScript, JavaScript, OCaml 등도 다룹니다. 카테고리는 event-driven backtesting, vector-based backtesting, broker API, financial data source, portfolio optimization, risk analytics, time series analysis, visualization 등으로 구성됩니다.

### 주목 이유
현재 **10,927 stars**를 보유한 대형 Awesome list로, algorithmic-trading, quantitative-finance, trading-bot, trading-strategies 같은 토픽에서 진입점 역할을 합니다. AI와 자동화 기반 투자 리서치 수요가 커지면서, 개별 도구보다 생태계 전체를 빠르게 훑을 수 있는 큐레이션 저장소의 가치가 높습니다. README가 명시한 수치만 봐도 97개 패키지, 40+ 전략, 55권 책을 모아 둔 폭이 강점입니다.

### 실용성 평가
즉시 설치해 쓰는 라이브러리는 아니지만, 도구 선정과 학습 로드맵 작성에는 매우 실용적입니다. 다만 일부 trading bots 항목은 “old and not maintained”라고 명시되어 있어 실제 운용 전에는 각 프로젝트의 유지보수 상태, 라이선스, 거래소 API 변경 대응, 실거래 리스크를 별도로 검증해야 합니다.

---

## 3. [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys)

> Socket-based TS/JavaScript API for WhatsApp Web

- **Stars**: 10,407
- **Language**: JavaScript
- **Topics**: bun, deno, nodejs, reverse-engineering, typescript, websockets, whatsapp-web, ws
- **License**: MIT

### 한줄 요약
Baileys는 WhatsApp Web API와 상호작용할 수 있게 해주는 WebSockets 기반 TypeScript/JavaScript 라이브러리입니다.

### 주요 기능
- WhatsApp Web 프로토콜을 WebSocket 기반으로 연결해 메시지 송수신 기능 제공
- Node.js, Bun, Deno 등 JavaScript 런타임 환경에서 활용 가능
- TypeScript 기반 API로 봇, 자동화 도구, 내부 메시징 연동 개발 지원
- WhatsApp Web 동작을 reverse-engineering한 비공식 클라이언트 라이브러리
- 새 가이드 사이트 `baileys.wiki`와 기존 README/NPM 문서를 통한 사용법 제공

### 사용 시나리오
Baileys는 WhatsApp을 중심으로 한 자동 응답 봇, 알림 발송 도구, 고객 문의 라우팅, 개인용 메시지 자동화, 내부 운영 시스템과 WhatsApp 간 연동을 만들 때 사용할 수 있습니다. 예를 들어 서버 이벤트를 WhatsApp 메시지로 보내거나, 특정 채팅방의 입력을 감지해 워크플로를 실행하는 식의 자동화에 적합합니다. 다만 bulk messaging, spam, stalkerware 같은 용도는 프로젝트 측에서도 명확히 경고하고 있습니다.

### 기술 스택
주 언어는 JavaScript이며 TypeScript API를 중심으로 설계되어 있습니다. 핵심 통신 방식은 WebSockets이고, 토픽상 `nodejs`, `bun`, `deno`, `typescript`, `ws`, `whatsapp-web`, `reverse-engineering` 생태계와 맞닿아 있습니다. 라이선스는 MIT이며, 현재 GitHub Stars는 10,407개입니다.

### 주목 이유
WhatsApp은 공식 API 접근성이 제한적이고 비즈니스 중심으로 운영되기 때문에, 개발자가 WhatsApp Web 기반 자동화나 실험적 연동을 구현할 수 있는 오픈소스 수요가 꾸준합니다. Baileys는 10k stars를 넘긴 성숙한 프로젝트이고, 7.0.0부터 여러 breaking change가 도입되며 구조 개편과 최신화가 진행 중이라는 점도 주목할 만합니다.

### 실용성 평가
실험용, 개인용, 내부 도구 개발에는 바로 활용 가능성이 높습니다. 다만 WhatsApp 또는 Meta가 공식 승인한 SDK가 아니며, README에서도 WhatsApp과 무관한 비공식 프로젝트임을 강조합니다. 서비스 운영에 쓰려면 계정 차단, 약관 위반, 프로토콜 변경에 따른 장애 가능성을 반드시 고려해야 합니다.

---

## 4. [tt-a1i/archify](https://github.com/tt-a1i/archify)

> Agent skill for beautiful, verifiable architecture, workflow, sequence, data-flow, and lifecycle diagrams—self-contained HTML with motion and crisp export.

- **Stars**: 8,161
- **Language**: HTML
- **Topics**: agent-skills, anthropic, architecture-diagram, claude-skill, codex, dark-mode, data-flow-diagram, developer-tools, diagram-as-code, html-diagram, lifecycle-diagram, mermaid-alternative, opencode, sequence-diagram, svg, system-design, workflow-diagram
- **License**: MIT

### 한줄 요약
Archify는 코드베이스나 시스템 설명을 기반으로 검증 가능한 인터랙티브 아키텍처·워크플로·시퀀스 다이어그램을 단일 HTML 산출물로 만들어주는 agent skill입니다.

### 주요 기능
- Architecture, Workflow, Sequence, Data Flow, Lifecycle 등 5가지 기술 다이어그램 지원
- typed JSON IR 기반 생성과 schema, layout, HTML/SVG, route 검증
- Before / Delta / After 스냅샷 비교로 PR 전 아키텍처 변경 리뷰 가능
- 검색, upstream/downstream 추적, route probe, semantic lens, guided story 등 인터랙티브 탐색 제공
- PNG, SVG, WebM, 1200×630 share card 등 발표·문서용 export 지원

### 사용 시나리오
대규모 코드베이스의 런타임 구조를 빠르게 파악하거나, PR 병합 전 시스템 변경점을 시각적으로 검토할 때 유용합니다. 예를 들어 “이 저장소의 runtime architecture를 8~12개 핵심 컴포넌트로 그려줘”처럼 Cursor, Claude Code, Codex CLI, Raven, OpenCode에서 요청하면 발표 가능한 기술 지도를 생성할 수 있습니다. CI/CD 흐름, 로그인 sequence, Kafka data flow, 장애 복구 lifecycle 같은 특정 흐름 문서화에도 적합합니다.

### 기술 스택
주 언어는 HTML이며, Node.js CLI인 `archify/bin/archify.mjs`를 통해 `validate`, `preview`, `deliver`, `guide`, `compare` 명령을 제공합니다. 산출물은 self-contained HTML이고, 내부 표현은 typed JSON IR입니다. 설치는 `npx skills add tt-a1i/archify -g` 또는 Codex용 `npx skills use tt-a1i/archify@archify --agent codex`로 가능합니다.

### 주목 이유
현재 Stars 8,161개, MIT 라이선스, 버전 2.12.0으로 빠르게 관심을 모으는 developer-tools 프로젝트입니다. Mermaid 대체재를 표방하면서도 단순 다이어그램 렌더링이 아니라 검증, deep link, motion, export, PR delta review까지 포함해 AI agent 기반 개발 워크플로와 잘 맞습니다.

### 실용성 평가
즉시 사용 가능한 수준의 문서, 예제, Proof Lab, 실제 `mco-org/mco` 분석 사례가 제공됩니다. 다만 범용 WYSIWYG 편집기나 hosted sharing, 자동 Mermaid parsing은 의도적으로 범위 밖입니다. 정확한 결과를 얻으려면 agent가 생성한 JSON IR을 검증하고, 실패 시 diagnostics의 `supportedFixes`에 맞춰 좁게 수정하는 흐름을 따라야 합니다.

---

## 5. [huggingface/speech-to-speech](https://github.com/huggingface/speech-to-speech)

> Build local voice agents with open-source models

- **Stars**: 8,603
- **Language**: Python
- **Topics**: ai, assistant, language-model, machine-learning, python, speech, speech-synthesis, speech-to-text, speech-translation
- **License**: Apache-2.0

### 한줄 요약
huggingface/speech-to-speech는 VAD, STT, LLM, TTS를 조합해 로컬 또는 자체 호스팅 환경에서 저지연 음성 에이전트를 만들 수 있는 Python 기반 오픈소스 파이프라인입니다.

### 주요 기능
- **VAD → STT → LLM → TTS** 구조의 모듈형 음성 에이전트 파이프라인 제공
- OpenAI Realtime 호환 WebSocket API(`/v1/realtime`) 지원
- Parakeet TDT, Whisper, Faster Whisper, Paraformer 등 다양한 STT 백엔드 지원
- Qwen3-TTS, Kokoro, Pocket TTS, ChatTTS, MMS TTS 등 교체 가능한 TTS 지원
- OpenAI, HF Inference Providers, OpenRouter, vLLM, llama.cpp 등 OpenAI-compatible LLM 백엔드 연결 가능

### 사용 시나리오
로컬 음성 비서, 로봇 대화 백엔드, 사내 폐쇄망 음성 인터페이스, 실시간 음성 번역·응답 시스템, OpenAI Realtime API 클라이언트를 자체 서버로 전환하려는 경우에 적합합니다. README에 따르면 실제로 수천 대의 Reachy Mini 로봇 대화 백엔드로 운영 중입니다.

### 기술 스택
주 언어는 **Python**이며 Python 3.10+가 필요합니다. 기본 구성은 Silero VAD v5, Parakeet TDT, OpenAI-compatible LLM API, Qwen3-TTS입니다. 각 컴포넌트는 thread와 queue로 연결되며, 실행 모드는 `realtime`, `local`, `websocket`, `socket`을 지원합니다. Apple Silicon에서는 MLX 계열 백엔드, Linux/CUDA 환경에서는 GGML·CUDA 기반 TTS 구성이 가능합니다.

### 주목 이유
현재 **8,603 stars**를 기록한 Apache-2.0 라이선스 프로젝트로, 음성 에이전트 수요가 커지는 흐름과 잘 맞습니다. 특히 OpenAI Realtime 프로토콜과 호환되면서도, llama.cpp나 vLLM을 통해 완전 로컬 스택을 구성할 수 있다는 점이 강점입니다. 클라우드 API 의존도를 줄이고 지연시간, 비용, 데이터 통제를 직접 관리하려는 개발자에게 매력적입니다.

### 실용성 평가
`pip install speech-to-speech` 후 실행할 수 있어 진입 장벽은 낮은 편입니다. 다만 Qwen3-TTS의 Linux CUDA wheel, Pocket TTS와 DeepFilterNet의 `numpy` 버전 충돌 등 환경별 주의점이 있습니다. 백엔드 선택지가 많아 실험성과 확장성은 높지만, 실제 서비스 적용 시 인증·rate limit·보안 게이트웨이는 별도로 설계해야 합니다.

---
