# Weekly OSS Radar - 2026-05-25

> Auto-generated on 2026-05-25 05:02 KST

---

## 1. [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)

> Master programming by recreating your favorite technologies from scratch.

- **Stars**: 504,183
- **Language**: Markdown
- **Topics**: awesome-list, free, programming, tutorial-code, tutorial-exercises, tutorials

### 한줄 요약
`codecrafters-io/build-your-own-x`는 Docker, Git, Database, Web Server, LLM 등 유명 기술을 처음부터 직접 구현해보는 튜토리얼을 모은 대규모 학습용 awesome-list입니다.

### 주요 기능
- 3D Renderer, Database, Docker, Git, OS, Programming Language, Web Browser 등 30개 안팎의 주제별 튜토리얼 큐레이션
- C, C++, Go, Python, JavaScript, Rust, TypeScript 등 다양한 언어별 구현 자료 제공
- 글, 책, GitHub 저장소, YouTube 영상, PDF 등 여러 형식의 학습 자료 링크 정리
- AI Model 항목에 `LLMs-from-scratch`, Diffusion Models, RAG for Document Search 등 최신 AI 학습 자료 포함
- “직접 만들어보며 이해한다”는 방식으로 컴퓨터 과학 핵심 시스템을 학습하도록 구성

### 사용 시나리오
시스템 내부 동작을 깊게 이해하고 싶은 개발자에게 적합합니다. 예를 들어 Redis, Git, Shell, Web Server, Regex Engine, Compiler를 단순히 사용하는 수준에서 벗어나 내부 자료구조와 프로토콜, 실행 흐름을 직접 구현하며 학습할 수 있습니다. 면접 준비, CS 심화 학습, 사이드 프로젝트 주제 탐색, 사내 스터디 커리큘럼 구성에도 유용합니다.

### 기술 스택
저장소 자체의 주 언어는 `Markdown`이며, 실행 가능한 단일 애플리케이션이 아니라 링크 기반 문서형 큐레이션입니다. 토픽은 `awesome-list`, `free`, `programming`, `tutorial-code`, `tutorial-exercises`, `tutorials`로 구성되어 있습니다. 개별 자료는 C/C++ 저수준 시스템 구현부터 Python 기반 AI, JavaScript 프론트엔드 프레임워크, Rust OS/CLI까지 폭넓게 분포합니다.

### 주목 이유
Stars가 **504,183개**에 달하는 초대형 저장소로, GitHub 학습 자료 중에서도 압도적인 인지도를 갖고 있습니다. 최근 AI 도구 확산으로 “결과물을 빠르게 만드는 능력”은 쉬워졌지만, 오히려 기술의 원리를 직접 구현하며 이해하려는 수요가 커졌습니다. 특히 LLM, RAG, Docker, Database, Compiler 같은 주제가 실무와 맞닿아 있어 꾸준히 공유될 만한 구조입니다.

### 실용성 평가
즉시 활용성은 높지만, 완성된 라이브러리나 제품이 아니라 학습 로드맵에 가깝습니다. 자료 품질은 링크별로 편차가 있고 일부 외부 링크는 오래되었을 수 있으므로 최신성 확인이 필요합니다. 다만 주제 범위와 커뮤니티 검증 규모를 고려하면, 중급 이상 개발자가 특정 기술의 내부 구조를 체계적으로 파고들 때 매우 실용적인 출발점입니다.

---

## 2. [elizaOS/eliza](https://github.com/elizaOS/eliza)

> Open source agentic operating system

- **Stars**: 18,445
- **Language**: TypeScript
- **Topics**: agent, agentic, ai, autonomous, chatbot, crypto, discord, eliza, elizaos, framework, plugins, rag, slack, swarm, telegram
- **License**: MIT

### 한줄 요약
elizaOS/eliza는 자율 AI 에이전트, 챗봇, 멀티에이전트 앱을 빠르게 만들고 배포할 수 있는 TypeScript 기반 오픈소스 에이전트 프레임워크입니다.

### 주요 기능
- Discord, Telegram, Farcaster 등 다양한 채널 커넥터를 기본 제공
- OpenAI, Gemini, Anthropic, Llama, Grok 등 주요 LLM을 교체 가능하게 지원
- 에이전트, 그룹, 대화를 실시간 관리하는 Web UI와 CLI 제공
- actions, providers, services 기반 플러그인 시스템으로 기능 확장 가능
- 문서 ingestion과 RAG를 통해 사용자 데이터 기반 질의응답 지원

### 사용 시나리오
기업 내부 업무 자동화 에이전트, 커뮤니티용 Discord/Telegram 봇, 문서 기반 Q&A 비서, 게임 NPC, 온체인·트레이딩 에이전트처럼 여러 도구와 모델을 연결해야 하는 AI 애플리케이션에 적합합니다. `elizaos create`로 프로젝트나 플러그인을 생성하고, `bun run dev`로 로컬 개발을 시작할 수 있어 프로토타입 제작에도 유리합니다.

### 기술 스택
주 언어는 TypeScript이며, 런타임은 `@elizaos/core`, 에이전트 실행은 `@elizaos/agent`, API와 대시보드는 `@elizaos/app-core`, CLI는 `elizaos` 패키지로 분리된 모노레포 구조입니다. Node.js v24+와 bun을 전제로 하며, Vite + React UI, Express API, PGlite·Redis mock stack, 30개 이상의 examples와 benchmarks를 포함합니다.

### 주목 이유
현재 18,445 Stars를 보유한 MIT 라이선스 프로젝트로, agentic AI, multi-agent, RAG, plugin ecosystem 흐름을 한데 묶고 있습니다. 단순 챗봇 프레임워크를 넘어 Discord, Slack, Telegram, crypto, browser automation, benchmark까지 포괄해 “AI agent operating system”에 가까운 방향성을 보여주는 점이 주목 포인트입니다.

### 실용성 평가
즉시 실험 가능한 CLI quick start와 30개 이상 examples가 있어 진입 장벽은 낮은 편입니다. 다만 Node.js v24+와 bun 의존성이 있고, 프레임워크·프로젝트·app plugin 개념이 분리되어 있어 본격 도입 전 아키텍처 이해가 필요합니다. 빠른 프로토타입과 확장형 에이전트 플랫폼에는 실용성이 높지만, 운영 환경에서는 플러그인 품질, 모델 비용, 보안 권한 설계를 별도로 검토해야 합니다.

---

## 3. [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)

> Learn it. Build it. Ship it for others.

- **Stars**: 15,559
- **Language**: Python
- **Topics**: agents, ai, ai-agents, ai-engineering, computer-vision, course, deep-learning, from-scratch, generative-ai, llm, machine-learning, mcp, nlp, python, reinforcement-learning, rust, swarm-intelligence, transformers, tutorial, typescript
- **License**: MIT

### 한줄 요약
`ai-engineering-from-scratch`는 AI의 수학 기초부터 LLM, agents, MCP, production까지 직접 구현하며 배우는 435개 레슨 규모의 오픈소스 AI Engineering 커리큘럼입니다.

### 주요 기능
- 20개 phase, 435개 lesson, 약 320시간 분량의 선형 학습 로드맵 제공
- Linear Algebra, ML, Deep Learning, Vision, NLP, Transformers, LLMs, Agents, Production 등을 단계적으로 구성
- 각 lesson에서 raw math 기반 구현 후 PyTorch, sklearn 등 production library로 같은 개념 재구현
- lesson마다 prompt, skill, agent, MCP server 같은 재사용 가능한 artifact 산출
- `/find-your-level`, `/check-understanding <phase>` 같은 Claude, Cursor, Codex용 built-in agent skill 포함

### 사용 시나리오
AI API 사용법을 넘어 모델 내부 동작을 이해하고 싶은 개발자, LLM agent나 MCP server를 직접 설계하려는 엔지니어, 또는 포트폴리오형 학습 결과물을 만들고 싶은 학습자에게 적합합니다. 예를 들어 Phase 14에서는 약 120줄의 순수 Python으로 agent loop를 직접 만들고, 이를 실제 skill과 prompt artifact로 확장합니다.

### 기술 스택
주요 언어는 Python이며 TypeScript, Rust, Julia도 일부 phase에서 사용됩니다. 커리큘럼은 `phases/<phase>/<lesson>/code`, `docs/en.md`, `outputs` 구조로 구성되며, MIT License로 공개되어 있습니다. 토픽은 `ai-agents`, `llm`, `mcp`, `transformers`, `deep-learning`, `computer-vision`, `reinforcement-learning` 등 최신 AI engineering 전반을 포괄합니다.

### 주목 이유
현재 GitHub Stars는 15,559개로, 단순 튜토리얼이 아니라 “배우고, 만들고, 배포한다”는 흐름을 435개 artifact로 연결한 점이 강합니다. README가 지적하듯 학생의 84%가 AI tools를 쓰지만 전문적으로 준비됐다고 느끼는 비율은 18%에 그치는데, 이 격차를 겨냥한 실전형 커리큘럼이라는 점이 AI agent 시대의 학습 수요와 잘 맞습니다.

### 실용성 평가
즉시 읽고 따라 할 수 있는 공개 자료이며, 웹사이트와 clone 실행 경로가 모두 제공됩니다. 다만 전체 분량이 약 320시간이라 빠른 API 사용법을 원하는 사람에게는 과할 수 있습니다. 성숙도는 높은 편이지만, 방대한 로드맵 특성상 각 lesson의 완성도와 최신성은 phase별로 확인해야 합니다. 제대로 소화하면 AI 개념 학습과 실무 artifact 축적을 동시에 얻을 수 있는 장기 학습형 프로젝트입니다.

---

## 4. [microsoft/semantic-kernel](https://github.com/microsoft/semantic-kernel)

> Integrate cutting-edge LLM technology quickly and easily into your apps

- **Stars**: 27,967
- **Language**: C#
- **Topics**: ai, artificial-intelligence, llm, openai, sdk
- **License**: MIT

### 한줄 요약
Microsoft Semantic Kernel은 LLM 기반 AI agent와 multi-agent workflow를 애플리케이션에 빠르게 통합하기 위한 model-agnostic SDK입니다.

### 주요 기능
- OpenAI, Azure OpenAI, Hugging Face, NVIDIA NIM 등 다양한 LLM provider 연결
- tool/plugin, memory, planning을 갖춘 modular AI agent 구성
- 여러 specialist agent가 협업하는 multi-agent orchestration 지원
- OpenAPI spec, native code function, prompt template, MCP 기반 plugin 확장
- Azure AI Search, Elasticsearch, Chroma 등 vector DB 및 text·vision·audio multimodal 입력 지원

### 사용 시나리오
Semantic Kernel은 단순 chatbot부터 고객지원 triage agent, 환불·결제 담당 agent처럼 역할이 나뉜 multi-agent system까지 구현할 때 적합합니다. 기업 내부 업무 자동화, RAG 기반 지식 검색, OpenAPI나 사내 함수 호출을 결합한 agentic workflow, Ollama·LMStudio·ONNX를 활용한 local LLM 배포에도 사용할 수 있습니다.

### 기술 스택
주 언어는 C#이며, Python 3.10+, .NET 10.0+, Java JDK 17+를 지원합니다. 패키지는 Python의 `semantic-kernel`, .NET의 `Microsoft.SemanticKernel` 및 `Microsoft.SemanticKernel.Agents.Core`로 제공됩니다. 아키텍처는 Kernel을 중심으로 model connector, agent, plugin, vector store, process framework를 조합하는 구조이며, Windows, macOS, Linux에서 동작합니다.

### 주목 이유
이 저장소는 GitHub Stars 27,967개를 보유한 Microsoft의 대표 AI SDK입니다. 특히 README에서 Semantic Kernel이 이제 production-ready 1.0 release인 Microsoft Agent Framework의 전신이자 successor 관계로 정리되었다는 점이 중요합니다. AI 개발 트렌드가 단일 prompt 호출에서 MCP, A2A, multi-provider, multi-agent orchestration으로 이동하는 흐름과 맞물려 다시 주목받기 쉽습니다.

### 실용성 평가
MIT 라이선스이고 Microsoft 생태계 문서, samples 100개 이상, Discord와 GitHub Discussions가 있어 실무 도입 장벽은 낮습니다. 다만 신규 프로젝트라면 Semantic Kernel 자체보다 Microsoft Agent Framework migration guide를 먼저 검토해야 합니다. 기존 Semantic Kernel 사용자는 API 안정성, 장기 지원, migration 비용을 확인한 뒤 단계적으로 전환하는 전략이 현실적입니다.

---

## 5. [carla-simulator/carla](https://github.com/carla-simulator/carla)

> Open-source simulator for autonomous driving research.

- **Stars**: 13,985
- **Language**: C++
- **Topics**: ai, artificial-intelligence, autonomous-driving, autonomous-vehicles, carla, carla-simulator, computer-vision, cross-platform, deep-learning, deep-reinforcement-learning, imitation-learning, research, ros, self-driving-car, simulator, ue4, unreal-engine-4
- **License**: MIT

### 한줄 요약
CARLA는 자율주행 시스템의 개발, 학습, 검증을 위해 설계된 오픈소스 도시 주행 시뮬레이터입니다.

### 주요 기능
- 도시 레이아웃, 건물, 차량 등 자유롭게 사용할 수 있는 디지털 자산 제공
- 카메라, LiDAR 등 다양한 센서 구성을 유연하게 시뮬레이션
- 날씨, 조명, 교통 상황 등 환경 조건을 조정해 자율주행 테스트 가능
- Python API, Blueprint library, ROS-bridge, Scenario_Runner 등 연구용 생태계 지원
- Autonomous Driving leaderboard와 연계해 주행 스택 성능 검증 가능

### 사용 시나리오
CARLA는 실제 도로 테스트 전에 자율주행 알고리즘을 안전하게 실험해야 하는 연구실, 기업 R&D 팀, 대학 프로젝트에 적합합니다. 예를 들어 perception 모델의 카메라 인식 성능을 검증하거나, reinforcement learning 기반 주행 정책을 학습시키거나, ROS/AutoWare 기반 자율주행 스택을 가상 도시 환경에서 반복 테스트하는 데 사용할 수 있습니다.

### 기술 스택
주요 언어는 C++이며, 현재 README 기준 개발 브랜치는 `ue5-dev`로 Unreal Engine 5.5 버전입니다. 기존 Unreal Engine 4.26 기반 `ue4-dev`와 병행됩니다. 빌드는 CMake와 Ninja를 사용하며, Python API 설치 타깃도 제공합니다. Linux에서는 Ubuntu 22.04 또는 24.04, Windows에서는 Windows 11이 필요하고, 권장 사양은 32GB 이상 RAM, 16GB 이상 VRAM, NVIDIA RTX 3070/3080/3090, RTX 4090, RTX 5090 이상급 GPU입니다.

### 주목 이유
CARLA는 GitHub Stars 13,985개를 보유한 자율주행 연구 분야의 대표 오픈소스 프로젝트입니다. ai, autonomous-driving, computer-vision, deep-reinforcement-learning, ROS, simulator, Unreal Engine 4/5 등 핵심 토픽을 폭넓게 포함하며, CoRL 2017 논문 “CARLA: An Open Urban Driving Simulator” 이후 학술·산업 연구에서 지속적으로 활용되어 왔습니다. 특히 UE 5.5 기반 브랜치는 더 현대적인 렌더링과 시뮬레이션 환경을 원하는 연구 흐름과 맞닿아 있습니다.

### 실용성 평가
연구·검증 목적에는 매우 실용적이지만, 즉시 가볍게 실행하는 도구라기보다는 고사양 워크스테이션과 Unreal Engine 접근 권한, 빌드 시간이 필요한 대형 시뮬레이션 플랫폼입니다. MIT License로 코드 사용은 유연하고, CARLA 자산은 CC-BY License입니다. 다만 Unreal Engine 5.5 버전은 Ubuntu 20.04나 Windows 10 이하에서 동작하지 않으며, UE 4.26 버전과 차이가 크므로 도입 전에 필요한 브랜치와 호환성을 확인해야 합니다.

---
