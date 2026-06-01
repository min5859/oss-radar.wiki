# Weekly OSS Radar - 2026-06-02

> Auto-generated on 2026-06-02 05:02 KST

---

## 1. [godotengine/godot](https://github.com/godotengine/godot)

> Godot Engine – Multi-platform 2D and 3D game engine

- **Stars**: 111,582
- **Language**: C++
- **Topics**: game-development, game-engine, gamedev, godot, godotengine, multi-platform, open-source
- **License**: MIT

### 한줄 요약
Godot은 MIT 라이선스 기반의 무료 오픈소스 멀티플랫폼 2D·3D 게임 엔진으로, 하나의 통합 에디터에서 게임 제작과 배포를 지원합니다.

### 주요 기능
- 2D와 3D 게임 개발을 모두 지원하는 통합 게임 엔진
- Linux, macOS, Windows, Android, iOS, Web, 콘솔 등으로 one-click export 지원
- 에디터 내 class reference, 공식 문서, 데모 프로젝트 제공
- 완전 무료 MIT 라이선스, royalty 없는 상업적 사용 가능
- 커뮤니티 주도 개발과 Godot Foundation 기반의 독립 운영

### 사용 시나리오
Godot은 인디 게임 개발자, 소규모 스튜디오, 교육기관, 프로토타입 제작팀이 비용 부담 없이 게임을 만들 때 적합합니다. Unity나 Unreal Engine처럼 상용 엔진의 라이선스·수익 배분 구조를 피하고 싶은 개발자에게 특히 유용합니다. 2D 플랫폼 게임, 모바일 게임, 웹 게임, 3D 액션 게임, 학습용 프로젝트까지 폭넓게 활용할 수 있으며, 공식 demos와 community resources를 통해 입문 장벽도 낮은 편입니다.

### 기술 스택
주요 언어는 C++이며, 레포지토리 기준 Stars는 111,582개입니다. game-development, game-engine, gamedev, godot, multi-platform, open-source 등의 토픽을 갖고 있습니다. 엔진 자체는 크로스플랫폼 아키텍처를 지향하며, 에디터·런타임·export templates 구조로 여러 플랫폼 빌드를 지원합니다. 공식 문서는 Read the Docs에, 문서 소스는 godot-docs 레포지토리에 분리되어 관리됩니다.

### 주목 이유
Godot은 오픈소스 게임 엔진 중 가장 강력한 커뮤니티 기반 프로젝트 중 하나입니다. 2014년 2월 오픈소스화 이후 지속적으로 성장했고, 현재 11만 개 이상의 star를 보유할 만큼 생태계 신뢰도가 높습니다. 최근 게임 개발 업계에서는 엔진 비용, 라이선스 조건, 플랫폼 종속성에 대한 관심이 커지고 있어, “free, open source, community-driven”이라는 Godot의 정체성이 더 주목받고 있습니다.

### 실용성 평가
즉시 사용 가능한 성숙한 프로젝트입니다. 공식 binary downloads, 플랫폼별 컴파일 문서, class reference, 데모 프로젝트, 커뮤니티 학습 자료가 잘 갖춰져 있습니다. MIT 라이선스라 상업 프로젝트에도 부담이 적고, 사용자가 만든 게임의 소유권도 명확합니다. 다만 AAA급 초대형 3D 제작이나 특정 콘솔 배포에서는 플랫폼별 제약과 별도 대응이 필요할 수 있습니다. 그래도 인디·교육·프로토타입·상용 2D/3D 게임 개발에는 실용성이 매우 높습니다.

---

## 2. [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)

> TradingAgents: Multi-Agents LLM Financial Trading Framework

- **Stars**: 81,663
- **Language**: Python
- **Topics**: agent, finance, llm, multiagent, trading
- **License**: Apache-2.0

### 한줄 요약
TradingAgents는 실제 트레이딩 조직처럼 여러 LLM Agent가 협업해 금융시장 분석과 매매 의사결정을 수행하는 Python 기반 multi-agent trading framework입니다.

### 주요 기능
- Fundamentals, Sentiment, News, Technical Analyst가 재무·뉴스·소셜·기술지표를 분리 분석
- Bullish/Bearish Researcher가 구조화된 토론으로 투자 논리를 검증
- Trader Agent가 종합 리포트를 바탕으로 매매 시점과 규모를 제안
- Risk Management Team과 Portfolio Manager가 리스크 평가 후 최종 승인·거절
- LangGraph checkpoint resume, persistent decision log, Docker, Ollama, 다중 LLM provider 지원

### 사용 시나리오
퀀트 리서처나 AI 금융 애플리케이션 개발자가 특정 종목의 투자 아이디어를 자동 분석하거나, LLM 기반 투자 의사결정 파이프라인을 실험할 때 유용합니다. 예를 들어 `NVDA`, `AAPL`, `SPY`, `BTC-USD`, `0700.HK` 같은 Yahoo Finance 지원 ticker를 넣고 특정 날짜 기준의 분석 결과와 의사결정을 받을 수 있습니다.

### 기술 스택
주 언어는 Python이며, 핵심 오케스트레이션은 LangGraph로 구성됩니다. OpenAI, Google Gemini, Anthropic Claude, xAI Grok, DeepSeek, Qwen, GLM, MiniMax, OpenRouter, Ollama, Azure OpenAI를 지원합니다. CLI 실행, Python package 사용, Docker 실행이 가능하며 checkpoint는 SQLite, 의사결정 로그는 `~/.tradingagents/memory/trading_memory.md`에 저장됩니다.

### 주목 이유
Stars 81,663개를 기록한 대형 프로젝트로, LLM Agent와 금융 리서치 자동화라는 강한 트렌드를 직접 결합합니다. 2026년 5월 v0.2.5에서는 grounded Sentiment Analyst, GPT-5.5 등 모델 커버리지, Qwen/GLM/MiniMax dual-region, `TRADINGAGENTS_*` 환경변수, remote Ollama, non-US alpha benchmark, ticker path-traversal hardening이 추가되어 실험 범위와 안정성이 커졌습니다.

### 실용성 평가
설치와 CLI가 명확하고 Apache-2.0 라이선스라 연구·제품 실험에 바로 쓰기 좋습니다. 다만 README가 명시하듯 투자 조언용이 아니라 연구용 framework이며, LLM sampling, live data 변화, model temperature에 따라 결과가 달라질 수 있습니다. 실제 매매에는 별도 검증, 백테스트, 리스크 관리가 필수입니다.

---

## 3. [google/adk-python](https://github.com/google/adk-python)

> An open-source, code-first Python toolkit for building, evaluating, and deploying sophisticated AI agents with flexibility and control.

- **Stars**: 19,951
- **Language**: Python
- **Topics**: agent, agentic, agentic-ai, agents, agents-sdk, ai, ai-agents, aiagentframework, genai, genai-chatbot, llm, llms, multi-agent, multi-agent-systems, multi-agents, multi-agents-collaboration
- **License**: Apache-2.0

### 한줄 요약
google/adk-python은 복잡한 AI agent를 Python 코드 중심으로 구축·평가·배포할 수 있게 해주는 Google의 오픈소스 Agent Development Kit입니다.

### 주요 기능
- `Agent` API로 Gemini 기반 단일 agent를 간단히 정의하고 실행
- `Workflow Runtime`을 통해 routing, fan-out/fan-in, loop, retry, state management를 포함한 graph 기반 실행 흐름 구성
- `Task API`로 agent-to-agent 위임, multi-turn task, controlled output, human-in-the-loop 패턴 지원
- `adk run`, `adk web` 명령으로 로컬 CLI 실행 및 Web UI 테스트 가능
- multi-agent systems, nested workflows, task agents as workflow nodes 등 고급 agentic app 구조 지원

### 사용 시나리오
고객지원 챗봇, 내부 업무 자동화, 리서치 agent, 코드 분석 보조 도구처럼 여러 단계의 판단·도구 호출·위임이 필요한 AI 애플리케이션에 적합합니다. 단순 챗봇보다 복잡한 workflow가 필요하거나, 여러 agent가 역할을 나눠 협업하는 구조를 Python 코드로 명확히 관리하고 싶은 팀에 유용합니다.

### 기술 스택
주 언어는 Python이며, 설치 패키지는 `google-adk`입니다. 요구 버전은 Python 3.11+이고, 선택 통합 기능은 `google-adk[extensions]`로 설치할 수 있습니다. 기본 모델 예시는 `gemini-2.5-flash`를 사용하며, 라이선스는 Apache-2.0입니다. 아키텍처상 핵심은 code-first Agent API, graph 기반 Workflow Runtime, 구조화된 Task API입니다.

### 주목 이유
현재 Stars는 19,951개로 높은 관심을 받고 있으며, `agent`, `multi-agent`, `genai`, `llm` 관련 토픽에 집중되어 있습니다. ADK 2.0에서 Workflow Runtime과 Task API가 추가되며 단순 agent SDK를 넘어 agentic application 플랫폼에 가까워진 점이 주목할 만합니다. 최근 AI 개발 트렌드가 단일 프롬프트 호출에서 multi-agent orchestration과 human-in-the-loop workflow로 이동하는 흐름과 잘 맞습니다.

### 실용성 평가
`pip install google-adk`로 바로 시작할 수 있고, CLI와 Web UI가 제공되어 실험 장벽은 낮습니다. 다만 ADK 2.0은 1.x 대비 agent API, event model, session schema에 breaking changes가 있으며, 2.0 session은 ADK 1.28+에서는 읽히지만 더 오래된 1.x와는 호환되지 않습니다. 릴리스 주기는 약 격주라 발전 속도는 빠르지만, 운영 환경에서는 버전 고정과 마이그레이션 검토가 필요합니다.

---

## 4. [agent0ai/agent-zero](https://github.com/agent0ai/agent-zero)

> Agent Zero AI framework

- **Stars**: 17,884
- **Language**: Python
- **Topics**: agent, ai, assistant, autonomous, linux, zero
- **License**: NOASSERTION

### 한줄 요약
Agent Zero는 Docker 컨테이너 안에 Web UI, Linux Desktop, Browser, Plugin Hub를 포함해 AI agent가 실제 작업 환경을 직접 조작하도록 만든 Python 기반 agentic framework입니다.

### 주요 기능
- Docker 하나로 XFCE 기반 Linux desktop과 Web UI 실행
- Browser Annotate mode로 DOM 검사, UI 수정 지시, 컴포넌트 재구현 지원
- Markdown, LibreOffice Writer/Calc/Impress 문서 공동 편집
- 100개 이상 community plugins, Skills, MCP, A2A, custom tools 확장
- A0 CLI Connector로 host machine의 파일·터미널·브라우저까지 연결

### 사용 시나리오
로컬 앱 UI를 열어 시각적으로 검토하고 수정하거나, 기존 repository를 분석해 코드 변경과 테스트를 수행하는 software engineering workflow에 적합합니다. Blender 같은 GUI 앱 조작, ODS 예산 모델 작성, 문서·발표자료 편집, 웹 QA, 반복 모니터링 작업처럼 “채팅 답변”보다 실제 파일과 환경 조작이 중요한 작업에도 쓸 수 있습니다.

### 기술 스택
주 언어는 Python이며, 실행 단위는 Docker container입니다. 내부에는 XFCE desktop, Docker browser, Web UI Canvas, Markdown editor, LibreOffice 연동, Plugin Hub 구조가 포함됩니다. LLM provider는 OpenAI Codex OAuth, custom model preset, MCP, external tools와 연결되는 확장형 구조입니다. 설치는 macOS/Linux 기준 `curl -fsSL https://bash.agent-zero.ai | bash`, Docker 직접 실행은 `docker run -p 80:80 -v a0_usr:/a0/usr agent0ai/agent-zero`입니다.

### 주목 이유
Agent Zero는 현재 GitHub Stars 17,884개를 기록한 프로젝트로, 단순 agent SDK가 아니라 “AI가 사용할 수 있는 완전한 Linux workbench”를 제공한다는 점이 차별점입니다. 최근 AI agent 트렌드가 terminal-only coding assistant에서 browser, desktop, document, plugin, memory까지 포함한 작업 공간형 agent로 확장되는 흐름과 잘 맞습니다. 특히 100개 이상 plugin catalog와 OpenAI Codex plan 연동은 실사용 생태계 확장 가능성을 보여줍니다.

### 실용성 평가
즉시 설치해 실험할 수 있을 만큼 문서와 설치 경로가 잘 정리되어 있고, Docker 격리 덕분에 개인 환경을 보호하며 시작하기 쉽습니다. 다만 host machine을 A0 CLI로 연결하거나 Read+Write, remote code execution 권한을 줄 때는 보안 위험이 큽니다. 라이선스가 `NOASSERTION`으로 표시되어 있어 상업적·조직 내 도입 전에는 라이선스 확인이 필요합니다. 실험성과 확장성은 높지만, production 자동화에는 권한 범위와 백업 전략을 먼저 설계해야 합니다.

---

## 5. [kortix-ai/suna](https://github.com/kortix-ai/suna)

> The Company AI Command Center

- **Stars**: 19,810
- **Language**: TypeScript
- **Topics**: ai, ai-agents, llm
- **License**: NOASSERTION

### 한줄 요약
Kortix는 기업의 AI agent, workflow, integration, memory, automation을 한곳에서 운영하는 source-available AI command center입니다.

### 주요 기능
- 역할·업무별 AI coworker를 만들고 chat session에서 즉시 실행
- schedule, webhook, Slack message 기반 automation과 trigger 지원
- Pipedream, MCP, OpenAPI, GraphQL, HTTP를 통한 3,000개 이상 tool integration
- session마다 격리된 Linux cloud sandbox와 branch를 생성해 agent 작업을 실행
- change request 기반 review·merge 흐름, secrets manager, audit trail, 권한 관리 제공

### 사용 시나리오
기업 내부에서 반복적인 보고서 작성, 주간 commit 요약, deck 생성, code change 제안, 고객 응답 초안 작성, 운영 workflow 자동화 등을 AI agent에게 맡기고 싶을 때 적합합니다. 예를 들어 `kortix sessions new --prompt "Summarize this week's commits..."`처럼 CLI로 session을 만들면 agent가 sandbox에서 작업하고 change request를 남기며, 사람은 검토 후 merge합니다.

### 기술 스택
주 언어는 TypeScript이며 star 수는 19,810개입니다. monorepo 구조로 `apps/web`, `apps/api`, `apps/cli`, `apps/desktop`, `apps/mobile`, `apps/sandbox`가 함께 관리됩니다. 패키지 관리는 `pnpm 8`을 사용하고, sandbox 실행에는 Docker가 필요합니다. 프로젝트의 단일 진실 공급원은 git repository 루트의 `kortix.toml` manifest이며, 전체 platform은 root `VERSION` 기준으로 API, frontend, CLI, desktop이 함께 `vX.Y.Z` 형태로 release됩니다.

### 주목 이유
최근 AI tool 흐름이 단순 chatbot이나 copilot에서 실제 업무를 수행하는 agent workforce로 이동하는 가운데, Kortix는 “chat이 아니라 command center”를 전면에 내세웁니다. 특히 self-host, bring-your-own-models, 3,000+ integration, audit 가능한 code 기반 운영 모델을 결합해 기업용 AI 운영 계층이라는 포지션이 뚜렷합니다.

### 실용성 평가
Cloud는 설치 없이 바로 시작할 수 있고, builder는 `curl -fsSL https://kortix.com/install | bash`, `kortix init`, `kortix ship`으로 프로젝트를 구성할 수 있어 진입 장벽은 낮은 편입니다. 다만 license는 Elastic License 2.0의 source-available 모델이므로 완전한 오픈소스는 아니며, Docker, Supabase key, GitHub access, Pipedream credential 등 운영 환경 준비가 필요합니다. 기업 보안 기능은 강하지만 실제 도입 전 권한·secret·agent action approval 정책을 꼼꼼히 검토해야 합니다.

---
