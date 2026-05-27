# Weekly OSS Radar - 2026-05-28

> Auto-generated on 2026-05-28 05:02 KST

---

## 1. [twentyhq/twenty](https://github.com/twentyhq/twenty)

> The open alternative to Salesforce, designed for AI.

- **Stars**: 47,253
- **Language**: TypeScript
- **Topics**: crm, crm-system, customer, good-first-issue, graphql, hacktoberfest, javascript, marketing, monorepo, nestjs, open-source, postgresql, react, reactjs, sales, typescript, web
- **License**: NOASSERTION

### 한줄 요약
Twenty는 Salesforce의 오픈소스 대안을 지향하는 TypeScript 기반 CRM으로, 기술팀이 CRM 객체·뷰·워크플로·AI agents를 코드처럼 정의하고 배포할 수 있게 해주는 플랫폼입니다.

### 주요 기능
- 고객, 거래, 영업 프로세스를 관리하는 현대적 CRM 기능 제공
- `npx create-twenty-app`으로 CRM 앱을 스캐폴딩하고 객체·필드·뷰를 코드로 정의
- `npx twenty app:publish --private`를 통한 워크스페이스 배포 및 버전 관리
- Cloud, Docker Compose 기반 self-hosting, 로컬 개발 환경 지원
- AI agents와 chats, workflows, layouts 등 확장 가능한 CRM primitives 제공

### 사용 시나리오
Twenty는 Salesforce 같은 폐쇄형 CRM을 그대로 도입하기보다, 자사 영업·고객 데이터 모델에 맞춰 CRM을 커스터마이즈하려는 스타트업이나 기술 조직에 적합합니다. 예를 들어 `Deal` 객체에 `amount`, `closeDate` 같은 필드를 TypeScript 코드로 정의하고, 내부 업무 흐름에 맞는 뷰와 자동화를 배포할 수 있습니다. SaaS 기업, B2B 세일즈 팀, 고객 성공 조직이 자체 인프라에서 CRM을 운영하거나, 빠르게 Cloud로 시작한 뒤 점진적으로 확장하는 방식에 잘 맞습니다.

### 기술 스택
주 언어는 TypeScript이며, monorepo 구조와 Nx를 사용합니다. 백엔드는 NestJS 기반이고 BullMQ, PostgreSQL, Redis를 함께 사용합니다. 프론트엔드는 React를 중심으로 Jotai, Linaria, Lingui를 활용합니다. README 기준 GitHub Stars는 47,253개이며, 토픽은 `crm`, `graphql`, `nestjs`, `postgresql`, `react`, `typescript`, `open-source` 등입니다.

### 주목 이유
CRM 영역은 Salesforce, HubSpot처럼 강력하지만 폐쇄적이고 비용이 큰 SaaS가 지배해 왔습니다. Twenty는 “The #1 Open-Source CRM”을 내세우며, CRM을 애플리케이션 코드처럼 빌드·배포·버전 관리하려는 흐름과 맞닿아 있습니다. 특히 AI agents를 제품 핵심 요소로 포함해, 단순 고객 관리 도구를 넘어 AI 기반 업무 자동화 플랫폼으로 확장하려는 점이 최근 트렌드와 잘 맞습니다.

### 실용성 평가
Cloud는 1분 내 워크스페이스 생성이 가능하다고 안내되어 즉시 체험하기 쉽고, Docker Compose self-hosting도 지원해 도입 경로가 명확합니다. 다만 라이선스 정보가 `NOASSERTION`으로 표시되어 상업적 사용 전 실제 라이선스 조건 확인이 필요합니다. 성숙한 CRM 대체재로 검토할 만하지만, 핵심 영업 데이터가 걸리는 만큼 권한, 백업, 마이그레이션, 플러그인 생태계는 별도 검증이 필요합니다.

---

## 2. [byoungd/English-level-up-tips](https://github.com/byoungd/English-level-up-tips)

> An advanced guide to learn English which might benefit you a lot 🎉 .  离谱的英语学习指南/英语学习教程/英语学习/学英语

- **Stars**: 46,331
- **Topics**: chinese, english-learning, tutorial

### 한줄 요약
`English-level-up-tips`는 영어를 자연스럽고 체계적으로 익히기 위한 고급 학습 가이드로, 어휘·듣기·읽기·말하기·쓰기·AI 활용까지 포괄하는 중국어 기반 영어 학습 튜토리얼입니다.

### 주요 기능
- CEFR 기준을 참고한 영어 수준별 학습 방향 제시
- 어휘, 듣기, 읽기, 말하기, 쓰기 등 영역별 학습 챕터 제공
- `2026`년판 AI 학습 챕터를 통해 `Gemini`, `ChatGPT`, `Claude`, `Perplexity`, `DeepL Write` 활용법 정리
- 온라인 문서 형태로 GitHub Pages, GitBook, Zhihu에서 읽기 지원
- 일반적인 암기식 학습보다 장기적인 훈련 루프와 흥미 유지를 강조

### 사용 시나리오
영어 실력을 중급 이상으로 끌어올리고 싶은 학습자, TOEFL·IELTS 같은 시험 준비생, 독학으로 듣기·말하기·쓰기 훈련 루틴을 만들고 싶은 사람에게 적합합니다. 특히 AI 도구를 단순 번역기가 아니라 영어 학습 코치처럼 활용하려는 사용자에게 유용합니다.

### 기술 스택
일반 소프트웨어 라이브러리보다는 문서형 오픈소스 프로젝트에 가깝습니다. GitHub 저장소와 Markdown 문서, 이미지 자료, GitHub Pages/GitBook 기반 온라인 배포 구조를 사용합니다. 주요 토픽은 `chinese`, `english-learning`, `tutorial`이며, 라이선스는 `CC BY-NC 4.0` 계열 비상업적 이용 조건입니다.

### 주목 이유
Star 수가 `46,331`개로 교육 콘텐츠 저장소 중 매우 높은 관심을 받고 있습니다. 최근 AI 영어 학습 흐름에 맞춰 `2026`년판 AI 챕터를 추가했고, `Gemini`를 중심 엔진으로 두면서 `Live`, `Guided Learning`, `Canvas`, `quiz`, `flashcards`를 연결하는 학습 흐름을 제안한 점이 현재 트렌드와 잘 맞습니다.

### 실용성 평가
즉시 읽고 적용 가능한 실용 문서이며, 영어 학습 방법론을 넓게 훑기에 좋습니다. 다만 README의 상당 부분이 중국어로 작성되어 있어 한국어 사용자에게는 번역 보조가 필요할 수 있습니다. 또한 개인 경험과 주관적 조언이 섞여 있으므로, 시험 대비나 학술 목적이라면 공인 교재·강의와 병행하는 것이 안전합니다.

---

## 3. [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)

> 📑 PageIndex: Document Index for Vectorless, Reasoning-based RAG

- **Stars**: 32,236
- **Language**: Python
- **Topics**: agentic-ai, agents, ai, ai-agents, context-engineering, information-retrieval, llm, rag, reasoning, retrieval, retrieval-augmented-generation, vector-database
- **License**: MIT

### 한줄 요약
PageIndex는 Vector DB와 Chunking 없이 문서의 계층 구조를 만들고 LLM이 Tree Search로 추론하며 검색하는 Python 기반 reasoning-based RAG 프레임워크입니다.

### 주요 기능
- PDF나 Markdown 문서를 “Table-of-Contents” 형태의 계층적 tree index로 변환
- Vector DB 없이 문서 구조와 LLM reasoning을 이용해 관련 섹션 검색
- 인위적 chunking 대신 자연스러운 문서 섹션 단위로 검색 가능
- page, section reference 기반의 explainability와 traceability 제공
- OpenAI Agents SDK를 활용한 agentic vectorless RAG 예제 제공

### 사용 시나리오
PageIndex는 금융 리포트, SEC filing, 규제 문서, 법률 문서, 기술 매뉴얼, 학술 교재처럼 길고 구조가 복잡한 전문 문서 분석에 적합합니다. 예를 들어 애널리스트가 연차보고서에서 특정 회계 지표의 근거를 찾거나, 법무팀이 긴 계약서의 관련 조항을 추적하거나, 사내 지식 검색 시스템이 대화 맥락을 반영해 문서 섹션을 찾아야 할 때 사용할 수 있습니다.

### 기술 스택
주 언어는 Python이며, LLM 호출은 LiteLLM을 통해 multi-LLM을 지원합니다. 기본 모델은 `gpt-4o-2024-11-20`이고, 실행은 `python3 run_pageindex.py --pdf_path ...` 방식입니다. PDF parsing 기반 self-host 구성이 가능하며, Markdown 입력은 `--md_path`로 처리합니다. 고급 OCR, tree building, retrieval은 PageIndex Cloud Service, MCP, API로 제공됩니다.

### 주목 이유
PageIndex는 “similarity ≠ relevance”라는 문제의식에서 출발해 기존 vector-based RAG의 한계를 정면으로 겨냥합니다. 최근 RAG 트렌드가 단순 embedding 검색에서 agentic retrieval, context engineering, reasoning-native workflow로 이동하는 가운데, 32,236 stars와 `agentic-ai`, `rag`, `reasoning`, `vector-database` 토픽 조합은 높은 관심을 보여줍니다. FinanceBench에서 PageIndex 기반 Mafin 2.5가 98.7% accuracy를 달성했다는 수치도 강한 주목 포인트입니다.

### 실용성 평가
즉시 실험 가능한 오픈소스 예제와 Colab notebook이 있고 MIT 라이선스라 도입 장벽은 낮습니다. 다만 self-host 버전은 표준 PDF parsing을 사용하므로 복잡한 PDF에서는 품질 한계가 있을 수 있습니다. 운영 환경에서는 enhanced OCR과 API/MCP 기반 cloud pipeline을 검토하는 것이 현실적입니다.

---

## 4. [DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io)

> A next.js web application that integrates AI capabilities with draw.io diagrams. This app allows you to create, modify, and enhance diagrams through natural language commands and AI-assisted visualization.

- **Stars**: 30,083
- **Language**: TypeScript
- **Topics**: ai, diagrams, productivity
- **License**: Apache-2.0

### 한줄 요약
Next AI Draw.io는 자연어 명령으로 draw.io 다이어그램을 생성·수정·복제할 수 있는 TypeScript 기반 AI 다이어그램 웹 애플리케이션입니다.

### 주요 기능
- LLM을 이용해 텍스트 프롬프트만으로 draw.io XML 다이어그램 생성 및 편집
- 이미지, 기존 다이어그램, PDF, 텍스트 파일을 업로드해 구조를 추출하고 시각화
- OpenAI, Anthropic, Google AI, Azure OpenAI, DeepSeek, Ollama, Vercel AI Gateway 등 다중 AI provider 지원
- 다이어그램 변경 이력 관리와 이전 버전 복원 기능
- AWS, GCP, Azure 등 클라우드 아키텍처 다이어그램과 animated connectors 지원

### 사용 시나리오
개발자나 솔루션 아키텍트가 RAG 구조, 인증 플로우, 서버리스 아키텍처, 클라우드 인프라 구성을 빠르게 시각화할 때 유용합니다. 문서나 PDF를 기반으로 회의용 구조도를 만들거나, Claude Desktop, Cursor, VS Code 같은 MCP 클라이언트에서 “로그인, MFA, 세션 관리를 포함한 flowchart를 만들어줘”처럼 요청해 브라우저에서 실시간 다이어그램을 확인하는 워크플로에도 적합합니다.

### 기술 스택
주요 언어는 TypeScript이며, 프론트엔드는 Next.js 16.x와 React 19.x를 사용합니다. AI 응답 스트리밍과 provider 추상화에는 Vercel AI SDK(`ai`, `@ai-sdk/*`)를 쓰고, 다이어그램 표현·조작에는 `react-drawio`를 사용합니다. 내부적으로 다이어그램은 draw.io에서 렌더링 가능한 XML로 관리됩니다. 배포는 Vercel, Tencent EdgeOne Pages, Cloudflare Workers를 지원하며 Docker와 Windows, macOS, Linux용 데스크톱 앱도 제공합니다.

### 주목 이유
현재 Stars 30,083개를 기록한 대형 프로젝트로, AI agent와 시각화 도구를 연결하는 흐름을 잘 보여줍니다. 특히 MCP Server를 제공해 Claude Code CLI, Cursor, VS Code 같은 개발 환경에서 직접 다이어그램 생성을 호출할 수 있다는 점이 최근 agentic coding 트렌드와 맞닿아 있습니다. ByteDance Doubao 후원으로 데모 사이트에서 glm-4.7 모델을 사용한다는 점도 접근성을 높입니다.

### 실용성 평가
온라인 데모, Docker, 로컬 설치, 데스크톱 앱, 원클릭 배포까지 제공하므로 즉시 사용 가능성이 높습니다. Apache-2.0 라이선스라 상업적 활용 부담도 비교적 낮습니다. 다만 고품질 draw.io XML 생성을 위해서는 Claude Sonnet 4.5, GPT-5.1, Gemini 3 Pro, DeepSeek V3.2/R1처럼 강한 모델이 권장되며, API 비용과 provider 설정, 데모 사이트 사용량 제한은 운영 전 확인해야 합니다.

---

## 5. [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot)

> AI Agent Assistant & development framework that integrates lots of IM platforms, LLMs, plugins and AI feature, and can be your openclaw alternative. ✨

- **Stars**: 33,250
- **Language**: Python
- **Topics**: agent, ai, chatbot, chatgpt, discord, docker, gemini, gpt, llama, llm, mcp, openai, python, qq, qqbot, telegram
- **License**: AGPL-3.0

### 한줄 요약
AstrBot은 QQ, Telegram, Slack, Discord 등 다양한 메신저 위에서 LLM Agent, 플러그인, 지식베이스, 멀티모달 기능을 통합해 운영할 수 있는 Python 기반 오픈소스 AI 챗봇 플랫폼입니다.

### 주요 기능
- OpenAI, Anthropic, Gemini, DeepSeek, Ollama, LM Studio 등 다양한 LLM 서비스 연동
- QQ, Telegram, Slack, Discord, Feishu, DingTalk, LINE, Mattermost 등 다중 IM 플랫폼 지원
- Agent, MCP, Skills, Knowledge Base, Persona Settings, Auto Context Compression 제공
- 1000개 이상의 community plugins를 원클릭 설치할 수 있는 Marketplace 지원
- Agent Sandbox로 code 실행, shell 호출, 세션 리소스 재사용을 격리된 환경에서 처리

### 사용 시나리오
개인용 AI companion, 사내 메신저 기반 업무 자동화 assistant, 고객 응대 챗봇, 팀 지식베이스 질의응답, 커뮤니티 운영 봇에 적합합니다. 특히 이미 Telegram, Slack, QQ, Discord 같은 채널을 쓰는 팀이라면 별도 앱을 만들지 않고 기존 대화 흐름 안에 AI 기능을 넣을 수 있습니다.

### 기술 스택
주 언어는 Python이며 Python 3.12 이상을 권장하고, 배포는 `uv tool install astrbot --python 3.12`, Docker / Docker Compose, Desktop App, Replit, AUR 등으로 가능합니다. 개발 환경에는 `ruff`, `pre-commit`을 사용합니다. 라이선스는 AGPL-3.0입니다.

### 주목 이유
Stars 33,250개 규모의 프로젝트로, AI Agent와 메신저 자동화 수요가 커지는 흐름에 잘 맞습니다. 단순 챗봇을 넘어 MCP, Agent Sandbox, WebUI, Web ChatUI, 다중 모델 provider, 1000+ plugin 생태계를 묶어 “메신저 안의 AI 운영 플랫폼”으로 포지셔닝한 점이 강점입니다. Trendshift와 HelloGitHub에도 노출되어 커뮤니티 관심을 받고 있습니다.

### 실용성 평가
즉시 사용성은 높은 편입니다. `uv` 기반 빠른 실행과 Docker 배포가 모두 제공되고, 지원 플랫폼과 모델 범위도 넓습니다. 다만 WebUI로 업데이트할 수 없는 `uv` 배포 제약, AGPL-3.0 라이선스에 따른 상용 서비스 공개 의무 검토, 다중 메신저·플러그인 구성 시 운영 복잡도는 주의해야 합니다.

---
