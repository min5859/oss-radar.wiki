# Weekly OSS Radar - 2026-06-15

> Auto-generated on 2026-06-15 05:02 KST

---

## 1. [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp)

> freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free.

- **Stars**: 447,105
- **Language**: TypeScript
- **Topics**: careers, certification, community, curriculum, d3, education, freecodecamp, javascript, learn-to-code, math, nodejs, nonprofits, programming, react, teachers
- **License**: BSD-3-Clause

### 한줄 요약
freeCodeCamp/freeCodeCamp는 누구나 무료로 수학, 프로그래밍, 컴퓨터 과학을 배우고 인증까지 받을 수 있는 오픈소스 학습 플랫폼이자 커리큘럼 코드베이스입니다.

### 주요 기능
- Full-Stack Developer Curriculum 기반의 무료 개발자 인증 제공
- 수천 개의 interactive coding challenges, lessons, workshops, labs, quizzes 지원
- Responsive Web Design, JavaScript, Python, Relational Databases, Back-End APIs 등 핵심 과정 제공
- forum, YouTube, news, Discord를 통한 대규모 학습 커뮤니티 운영
- 인증서 검증 링크 제공 및 Academic Honesty Policy 기반 인증 무결성 관리

### 사용 시나리오
초보자가 독학으로 웹 개발, Python, 데이터베이스, API 개발을 배우고 포트폴리오 프로젝트와 인증서를 확보하는 데 적합합니다. 비전공자가 개발자로 전직을 준비하거나, 교사·멘토가 무료 커리큘럼을 활용해 수업 자료로 쓰는 경우에도 유용합니다. 이미 개발 경험이 있는 사용자에게는 Coding Interview Prep, Project Euler, Rosetta Code 같은 심화 학습 경로가 보완재 역할을 합니다.

### 기술 스택
주 언어는 TypeScript이며, 토픽상 JavaScript, React, Node.js, D3, curriculum, education 중심의 웹 플랫폼 구조를 갖습니다. 라이선스는 소프트웨어 기준 BSD-3-Clause이고, `/curriculum` 학습 자료는 별도 저작권 정책이 적용됩니다. 실제 서비스는 freeCodeCamp.org에서 운영 중입니다.

### 주목 이유
447,105 stars를 보유한 초대형 교육 오픈소스 프로젝트로, 단순 튜토리얼 저장소가 아니라 실서비스·커리큘럼·커뮤니티가 결합된 학습 인프라입니다. 이미 100,000명 이상이 첫 개발자 직업을 얻는 데 도움을 받았다고 밝히고 있으며, Microsoft와 연계된 Foundational C# Certification까지 포함해 무료 기술 교육의 범위를 계속 넓히고 있습니다.

### 실용성 평가
즉시 사용할 수 있는 성숙한 플랫폼입니다. 무료, 자기주도형, 인증 기반이라는 점에서 접근성이 높고 커뮤니티 지원도 강합니다. 다만 인증 취득에는 각 과정의 프로젝트 5개, 시험, 퀴즈 완료 등 꾸준한 학습이 필요하며, 표절 등 Academic Honesty Policy 위반 시 인증 취소 및 계정 제재가 있을 수 있습니다.

---

## 2. [botpress/botpress](https://github.com/botpress/botpress)

> The open-source hub to build & deploy GPT/LLM Agents ⚡️

- **Stars**: 14,744
- **Language**: TypeScript
- **Topics**: agent, ai, botpress, chatbot, chatgpt, gpt, gpt-4, langchain, llm, nlp, openai, prompt
- **License**: MIT

### 한줄 요약
Botpress는 OpenAI 기반 GPT/LLM Agent와 차세대 chatbot을 빠르게 구축·배포하기 위한 TypeScript 기반 오픈소스 개발 허브입니다.

### 주요 기능
- Botpress Hub용 공개 integrations 제공 및 커뮤니티 확장 지원
- `@botpress/cli`, `@botpress/sdk`, `@botpress/client` 등 개발 도구 제공
- `bp init`, `bp deploy`를 통한 integration 생성·배포 워크플로우
- SDK와 CLI만으로 작성된 “bots as code” 예제 제공
- Botpress Cloud, Botpress Studio, Hub와 연결되는 확장형 생태계 제공

### 사용 시나리오
기업이나 개발팀이 고객지원 chatbot, 업무 자동화 assistant, GPT-4 기반 대화형 Agent를 빠르게 만들고 배포할 때 유용합니다. 특히 Slack, 웹앱, 내부 도구, CRM 등 외부 서비스와 연결되는 integration을 직접 개발해 Botpress workspace에 배포하거나, 공개 integration으로 Botpress Hub에 공유하려는 개발자에게 적합합니다. Studio 중심의 시각적 제작 방식보다 더 세밀한 코드 기반 제어가 필요한 고급 사용자도 활용할 수 있습니다.

### 기술 스택
주요 언어는 TypeScript이며, Node.js와 pnpm 기반의 monorepo 구조로 보입니다. 개발 환경에는 `git`, `node`, `pnpm`이 필요하고, 빌드는 `pnpm install`, `pnpm run build`, 검증은 `pnpm run check`로 수행합니다. 핵심 패키지는 `@botpress/cli`, `@botpress/sdk`, `@botpress/client`이며, CLI는 bots, integrations, plugins의 build·deploy·manage를 담당합니다. 라이선스는 MIT입니다.

### 주목 이유
이 레포지토리는 14,744 stars를 보유하고 있으며, 토픽도 `agent`, `ai`, `chatgpt`, `gpt-4`, `llm`, `openai`, `langchain`, `prompt` 등 현재 AI Agent 개발 흐름과 직접 맞닿아 있습니다. 단순 chatbot builder가 아니라 integrations, SDK, CLI, Cloud 배포까지 포함한 Agent 개발 플랫폼을 지향한다는 점에서 LLM 애플리케이션을 제품화하려는 수요와 잘 맞습니다.

### 실용성 평가
즉시 사용성은 높은 편입니다. CLI 설치 후 `bp init`으로 integration을 만들고 `bp deploy`로 workspace에 배포할 수 있어 진입 경로가 명확합니다. 다만 README상 Plugins는 “Coming soon” 상태이고, bots as code 방식은 권장 경로가 아니라고 명시되어 있어 Botpress Studio와 Cloud 중심의 사용을 전제로 보는 것이 안전합니다. 자체 호스팅 Botpress v12와는 별도 레포지토리이므로 on-premise 목적이라면 주의가 필요합니다.

---

## 3. [pipecat-ai/pipecat](https://github.com/pipecat-ai/pipecat)

> Open Source framework for voice and multimodal conversational AI

- **Stars**: 12,823
- **Language**: Python
- **Topics**: ai, chatbot-framework, chatbots, real-time, voice, voice-assistant
- **License**: BSD-2-Clause

### 한줄 요약
Pipecat은 실시간 음성·멀티모달 대화형 AI 에이전트를 Python으로 구축하기 위한 오픈소스 프레임워크입니다.

### 주요 기능
- STT, TTS, LLM, Transport를 조합해 실시간 voice-first AI agent 구성
- handoff, parallel fan-out, sidecar worker, shared bus 기반 multi-agent system 지원
- WebSocket, WebRTC, WhatsApp 등 다양한 실시간 transport 연동
- AssemblyAI, Deepgram, OpenAI, Anthropic, Gemini, Groq, ElevenLabs 등 폭넓은 AI 서비스 통합
- `pipecat create`, `pipecat init` 등 CLI로 프로젝트 생성·배포·모니터링 지원

### 사용 시나리오
Pipecat은 고객 응대 voice bot, 회의 assistant, AI companion, 인터랙티브 스토리텔링, 영상·음성 기반 multimodal interface처럼 지연 시간이 중요한 대화형 제품에 적합합니다. 예를 들어 WebRTC 기반 상담 agent를 만들고, STT로 음성을 텍스트화한 뒤 LLM 응답을 TTS로 다시 스트리밍하는 전체 파이프라인을 하나의 구조로 묶을 수 있습니다. 복잡한 상담 흐름은 Pipecat Flows로 상태 전이를 관리하고, React·React Native·Swift·Kotlin SDK로 클라이언트 앱에 붙일 수 있습니다.

### 기술 스택
주 언어는 Python이며, 최소 Python 3.11, 권장 Python은 3.12 이상입니다. 패키지는 `pipecat-ai`로 배포되며 `uv add pipecat-ai` 또는 `pip install pipecat-ai`로 설치할 수 있습니다. 핵심 구조는 composable pipeline이며, 각 pipeline을 agent처럼 다루는 방식입니다. 기본 설치는 가볍게 유지하고, 외부 서비스는 `pipecat-ai[option,...]` 형태의 extras로 추가하는 설계입니다. 테스트는 `uv run pytest`, 개발 환경은 `uv sync --group dev --all-extras`를 사용합니다.

### 주목 이유
GitHub star 12,823개를 보유한 BSD-2-Clause 라이선스 프로젝트로, voice assistant와 real-time multimodal AI 수요가 커지는 흐름에 직접 맞닿아 있습니다. 특히 OpenAI Realtime, Gemini Multimodal Live, LiveKit, Daily, Twilio, OpenTelemetry, Sentry 등 실제 제품화에 필요한 서비스 연결 폭이 넓어 단순 예제 프레임워크가 아니라 운영 가능한 에이전트 플랫폼에 가깝습니다. Claude Code Skills, Whisker debugger, Voice UI Kit, Tail dashboard까지 생태계를 확장하고 있다는 점도 주목할 만합니다.

### 실용성 평가
즉시 실험하기 좋습니다. `pipecat create quickstart`로 빠르게 시작할 수 있고, examples와 complete app 저장소가 제공됩니다. 다만 실서비스에서는 STT/TTS/LLM provider별 비용, 지연 시간, WebRTC 인프라, 음성 품질, system dependency가 있는 extras 관리가 중요합니다. 통합 범위와 문서화는 성숙해 보이지만, voice AI 특성상 provider 장애와 latency 튜닝까지 고려해야 안정적인 운영이 가능합니다.

---

## 4. [Tencent/WeKnora](https://github.com/Tencent/WeKnora)

> Open-source LLM knowledge platform: turn raw documents into a queryable RAG, an autonomous reasoning agent, and a self-maintaining Wiki.

- **Stars**: 16,261
- **Language**: Go
- **Topics**: agent, agentic, ai, chatbot, embeddings, evaluation, generative-ai, golang, knowledge-base, llm, multi-tenant, multimodel, ollama, openai, question-answering, rag, reranking, semantic-search, vector-search, wiki
- **License**: NOASSERTION

### 한줄 요약
WeKnora는 문서·웹·업무 지식 소스를 RAG 검색, ReAct Agent 추론, 자동 Wiki 생성으로 전환하는 Go 기반 오픈소스 LLM 지식 플랫폼입니다.

### 주요 기능
- PDF, Word, 이미지, Excel, Markdown 등 10개 이상 문서 형식 수집·파싱
- RAG 기반 Quick Q&A, ReAct Agent, MCP 도구 호출, web search 통합
- raw document를 구조화된 Markdown Wiki와 knowledge graph로 자동 변환하는 Wiki Mode
- OpenAI, Claude, DeepSeek, Qwen, Gemini, Ollama 등 20개 이상 LLM provider 연동
- multi-tenant RBAC, audit log, Langfuse tracing, Docker/Kubernetes 배포 지원

### 사용 시나리오
기업 내부 문서, Notion·Feishu·Yuque 지식, 운영 매뉴얼, FAQ, 기술 문서를 한곳에 모아 검색 가능한 지식베이스로 만들 때 유용합니다. Slack, Telegram, Feishu, WeCom 같은 IM 채널과 연결해 사내 Q&A bot으로 쓰거나, 복잡한 질의에는 Agent가 검색·도구 호출·추론을 조합해 답변하도록 구성할 수 있습니다. Chrome Extension과 WeChat Mini Program을 통해 웹 콘텐츠나 모바일 환경의 지식 수집도 가능합니다.

### 기술 스택
주 언어는 Go이며, Web UI, RESTful API, CLI `weknora`, MCP server로 접근할 수 있습니다. vector DB는 PostgreSQL pgvector, Elasticsearch, OpenSearch, Milvus, Weaviate, Qdrant, Apache Doris, Tencent VectorDB를 지원하고, storage는 Local, MinIO, AWS S3, OSS, KS3, OBS 등을 선택할 수 있습니다. v0.6.2 기준 HNSW index, 1024-dim pgvector embeddings, Langfuse-only tracing이 포함됩니다.

### 주목 이유
Tencent/WeKnora는 현재 Stars 16,261개를 기록한 프로젝트로, RAG에서 Agent, 자동 Wiki, knowledge graph까지 한 제품 안에 묶은 점이 강점입니다. 최근 v0.6.x에서 4-tier RBAC, per-tenant audit log, OpenSearch driver, declarative model YAML, CLI v0.9, 문서 파싱 trace timeline 등 엔터프라이즈 기능이 빠르게 보강되었습니다. LLM knowledge platform 수요가 커지는 흐름에서 self-hosting과 다양한 중국·글로벌 LLM provider 지원이 돋보입니다.

### 실용성 평가
Docker Compose로 `docker compose up -d` 후 `http://localhost`에서 시작할 수 있어 실험 장벽은 낮습니다. 다만 기능 범위가 넓어 production 운영에는 LLM key, vector DB, object storage, RBAC, tracing 설정을 신중히 설계해야 합니다. README에는 MIT License badge와 LICENSE가 있지만 제공 메타데이터는 `NOASSERTION`이므로 도입 전 라이선스 파일 확인이 필요합니다.

---

## 5. [jujumilk3/leaked-system-prompts](https://github.com/jujumilk3/leaked-system-prompts)

> Collection of leaked system prompts

- **Stars**: 14,654
- **Topics**: ai, document, llm, prompt

### 한줄 요약
`jujumilk3/leaked-system-prompts`는 널리 사용되는 LLM 기반 서비스의 유출 또는 재현 가능한 system prompt를 모아 문서화하는 공개 아카이브입니다.

### 주요 기능
- 다양한 LLM 서비스의 system prompt 사례를 한곳에 수집
- PR 제출 시 기존 문서 형식과 검증 가능한 source 또는 reproducible prompt 요구
- Issues를 통한 간단한 링크 제보 방식 지원
- 논문 인용을 고려해 DMCA 위험이 있는 민감한 상용 source code 포함을 금지
- `ai`, `document`, `llm`, `prompt` 토픽 중심의 연구·분석 자료 제공

### 사용 시나리오
LLM 보안 연구자, prompt engineer, AI 제품 기획자, 정책 연구자가 실제 서비스의 system prompt 설계 방식을 비교할 때 유용합니다. 예를 들어 ChatGPT류 서비스가 안전성, 역할 정의, 도구 사용, 거절 정책, 출력 형식 등을 어떻게 prompt로 제어하는지 분석하거나, prompt injection 방어 전략을 연구하는 데 참고 자료로 활용할 수 있습니다.

### 기술 스택
이 레포지토리는 특정 실행 언어나 애플리케이션 코드 중심 프로젝트가 아니라 문서형 데이터셋에 가깝습니다. GitHub Markdown 문서를 기반으로 운영되며, 핵심 의존성은 별도 코드 라이브러리가 아니라 검증 가능한 출처, 재현 가능한 prompt, 커뮤니티 PR 및 Issue workflow입니다.

### 주목 이유
Stars가 **14,654개**로 매우 높고, `ai`, `llm`, `prompt`라는 현재 AI 개발 생태계의 핵심 주제와 직접 연결됩니다. LLM 제품이 늘어나면서 system prompt가 모델 동작, 안전성, 브랜드 톤, 도구 호출 정책을 좌우하는 중요한 인터페이스로 인식되고 있어, 이런 prompt 아카이브의 연구 가치가 커지고 있습니다.

### 실용성 평가
즉시 참고 자료로 활용할 수 있지만, 유출 prompt 특성상 출처 신뢰도와 최신성을 반드시 검증해야 합니다. README에서도 검증 가능한 source 또는 reproducible prompt를 요구하고, DMCA takedown을 피하기 위해 민감한 상용 source code를 금지한다고 명시합니다. 운영 성숙도는 커뮤니티 큐레이션 기반으로 보이며, 제품 구현용 코드보다는 연구·비교·보안 분석용 자료로 보는 것이 적절합니다.

---
