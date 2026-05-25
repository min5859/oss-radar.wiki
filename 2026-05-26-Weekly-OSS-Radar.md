# Weekly OSS Radar - 2026-05-26

> Auto-generated on 2026-05-26 05:02 KST

---

## 1. [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks)

> A collection of notebooks/recipes showcasing some fun and effective ways of using Claude.

- **Stars**: 43,961
- **Language**: Jupyter Notebook
- **License**: MIT

### 한줄 요약
Claude Cookbooks는 Claude API를 활용해 실제 애플리케이션을 만들 수 있도록 Jupyter Notebook 기반 예제와 복사 가능한 코드 레시피를 모아둔 개발자용 실전 가이드입니다.

### 주요 기능
- Classification, Summarization, Retrieval Augmented Generation 등 Claude 핵심 활용 패턴 제공
- Tool use, calculator integration, SQL queries, customer service agent 같은 외부 도구 연동 예제 포함
- Pinecone, Wikipedia, Web pages, Voyage AI embeddings 등 third-party 통합 사례 제공
- Vision, PDF 업로드, chart 해석, form transcription 등 multimodal 워크플로우 지원
- JSON mode, prompt caching, automated evaluations, moderation filter 등 운영 단계에 가까운 고급 기법 제공

### 사용 시나리오
Claude API를 처음 도입하는 팀이 빠르게 프로토타입을 만들거나, RAG·tool calling·vision·평가 자동화 같은 기능을 기존 서비스에 붙일 때 유용합니다. 예를 들어 고객지원 agent, 문서 요약 파이프라인, 내부 지식 검색, SQL 질의 보조, 이미지·차트 분석 기능을 구현할 때 레시피를 참고해 바로 실험할 수 있습니다.

### 기술 스택
주요 언어는 Jupyter Notebook이며, 예제 코드는 주로 Python으로 작성되어 있습니다. Claude API key가 필요하고, 일부 레시피는 Pinecone, Voyage AI, Stable Diffusion, Wikipedia, 웹 페이지 파싱 등 외부 서비스나 라이브러리와 결합됩니다. 라이선스는 MIT로, 프로젝트 코드와 예제를 비교적 자유롭게 재사용할 수 있습니다.

### 주목 이유
anthropics/claude-cookbooks는 Stars 43,961개를 보유한 Anthropic 공식 성격의 실전 예제 저장소로, Claude 기반 앱 개발 수요가 커지는 흐름과 직접 맞닿아 있습니다. 단순 API 문서가 아니라 RAG, tool use, vision, prompt caching, evals처럼 현재 LLM 애플리케이션 개발에서 자주 부딪히는 주제를 구체적인 notebook으로 다룬다는 점이 강점입니다.

### 실용성 평가
즉시 참고 가능한 수준의 예제가 많아 실용성은 높습니다. 다만 cookbook 특성상 완성된 프레임워크라기보다 학습·참조용 샘플 모음에 가깝기 때문에, 실제 운영 서비스에 적용하려면 인증, 비용 관리, 오류 처리, 보안, 관측성, 테스트를 별도로 보강해야 합니다. Claude API 사용 경험이 적다면 README에서 권장하는 Claude API Fundamentals course를 먼저 보는 편이 좋습니다.

---

## 2. [onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx)

> Open Source AI Platform - AI Chat with advanced features that works with every LLM

- **Stars**: 29,721
- **Language**: Python
- **Topics**: ai, ai-chat, chatgpt, chatui, enterprise-search, gen-ai, information-retrieval, llm, llm-ui, nextjs, python, rag, self-hosted, vector-search
- **License**: NOASSERTION

### 한줄 요약
Onyx는 RAG, Agent, web search, code execution, Deep Research 등을 갖춘 self-hosted 가능한 오픈소스 AI 플랫폼입니다.

### 주요 기능
- **Agentic RAG**: hybrid index와 AI Agents를 결합해 문서 검색과 답변 품질을 높임
- **Deep Research**: multi-step research flow로 심층 리포트 생성, 2026년 2월 기준 자체 benchmark leaderboard 최상위권 표기
- **50+ connectors / MCP 지원**: 다양한 애플리케이션과 지식 소스를 indexing 기반으로 연결
- **LLM provider 범용성**: Ollama, LiteLLM, vLLM 같은 self-hosted 모델과 Anthropic, OpenAI, Gemini 등 상용 모델 지원
- **Artifacts, code execution, voice, image generation**: 문서·그래픽 생성, sandbox 코드 실행, 음성 입출력, 이미지 생성 지원

### 사용 시나리오
기업 내부 문서, SaaS 데이터, 코드베이스, 지식 저장소를 연결해 사내 ChatGPT형 AI 업무 포털을 만들 때 적합합니다. 예를 들어 지원팀은 고객 문서 기반 답변을 생성하고, 데이터팀은 code execution으로 분석과 그래프 생성을 자동화하며, 조직은 custom agents를 만들어 부서별 업무 지식을 분리 운영할 수 있습니다.

### 기술 스택
주 언어는 **Python**이며 토픽상 **Next.js**, vector-search, enterprise-search, RAG, MCP, self-hosted 구조가 핵심입니다. 배포는 Docker, Kubernetes, Helm/Terraform 및 주요 cloud guide를 지원합니다. Lite 모드는 1GB 미만 메모리로 Chat UI와 Agents 중심 실행이 가능하고, Standard 모드는 vector + keyword index, worker queue, inference server, Redis cache, MinIO blob store 등을 포함합니다.

### 주목 이유
GitHub Stars **29,721개**로 이미 상당한 관심을 확보했으며, “모든 LLM 위의 application layer”를 지향한다는 점이 최근 enterprise AI, private RAG, agent platform 수요와 맞물립니다. 단일 명령어 `curl -fsSL https://onyx.app/install_onyx.sh | bash` 배포를 내세우는 점도 진입 장벽을 낮춥니다.

### 실용성 평가
즉시 테스트는 Onyx Lite나 Onyx Cloud로 가능하고, 실사용 조직은 Standard Onyx 구성이 적합합니다. SSO, SAML/OIDC, SCIM, RBAC, analytics, audit query history 등 enterprise 기능이 준비되어 성숙도는 높은 편입니다. 다만 라이선스는 README에서는 **MIT**로 설명하지만 제공된 메타데이터는 **NOASSERTION**이므로 도입 전 실제 LICENSE와 CE/EE 기능 경계를 확인해야 합니다.

---

## 3. [paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx)

> A community-supported supercharged document management system: scan, index and archive all your documents

- **Stars**: 41,268
- **Language**: Python
- **Topics**: angular, archiving, django, dms, document-management, document-management-system, hacktoberfest, machine-learning, ocr, optical-character-recognition, pdf
- **License**: GPL-3.0

### 한줄 요약
Paperless-ngx는 종이 문서를 스캔·OCR·분류해 검색 가능한 개인/조직용 온라인 문서 아카이브로 바꿔주는 Python 기반 문서 관리 시스템입니다.

### 주요 기능
- 스캔한 PDF·이미지 문서를 OCR로 텍스트화해 전체 검색 가능
- 문서 태그, 유형, 작성자, 날짜 등 메타데이터 기반 정리
- `docker compose` 중심의 간편 배포와 설치 스크립트 제공
- Paperless 및 Paperless-ng의 공식 후속 프로젝트로 마이그레이션 지원
- Crowdin 기반 다국어 번역, Matrix와 GitHub Discussions 중심 커뮤니티 운영

### 사용 시나리오
가정에서는 세금 서류, 보험 문서, 영수증, 계약서처럼 자주 찾기 어렵지만 보관이 필요한 자료를 디지털 금고처럼 관리할 수 있습니다. 소규모 사무실이나 프리랜서는 송장, 거래명세서, 고객 문서 등을 스캔해 검색 가능한 기록 저장소로 만들 수 있습니다. 특히 “언젠가 필요할 문서”를 파일명만으로 관리하다가 찾지 못하는 문제를 줄이는 데 적합합니다.

### 기술 스택
주 언어는 Python이며, 토픽 기준으로 Django, Angular, OCR, machine-learning, PDF, document-management-system 등이 핵심입니다. GitHub Actions CI, codecov, Crowdin 번역, GitHub Container Registry 기반 Docker 배포 흐름을 갖추고 있습니다. 라이선스는 GPL-3.0이고, 현재 GitHub star는 41,268개입니다.

### 주목 이유
개인 데이터 주권, 셀프호스팅, 로컬 우선 문서 관리에 대한 관심이 커지는 흐름과 잘 맞습니다. 클라우드 문서 보관 서비스 대신 집이나 사내 서버에서 직접 운영하려는 사용자에게 강한 선택지이며, Paperless 계열의 공식 후속 프로젝트라는 점도 신뢰도를 높입니다. 문서 관리, OCR, 아카이빙이라는 오래된 문제를 현대적인 Docker 기반 운영 방식으로 풀고 있다는 점이 주목할 만합니다.

### 실용성 평가
즉시 사용성은 높은 편입니다. 공식 문서와 데모가 있고, `docker compose` 및 설치 스크립트로 빠르게 시작할 수 있습니다. 다만 README가 명시하듯 민감한 문서를 다루는 시스템이며 저장 정보가 암호화되지 않은 clear text일 수 있으므로 untrusted host에서 운영하면 안 됩니다. 가장 적합한 운영 방식은 백업을 갖춘 개인 로컬 서버입니다.

---

## 4. [sxyazi/yazi](https://github.com/sxyazi/yazi)

> 💥 Blazing fast terminal file manager written in Rust, based on async I/O.

- **Stars**: 38,468
- **Language**: Rust
- **Topics**: android, asyncio, cli, command-line, concurrency, cross-platform, developer-tools, file-explorer, file-manager, filesystem, linux, macos, neovim, productivity, rust, terminal, tui, vim, windows
- **License**: MIT

### 한줄 요약
Yazi는 Rust와 비동기 I/O 기반으로 만든 초고속 터미널 파일 매니저로, CLI 환경에서 파일 탐색·미리보기·플러그인 확장을 강력하게 제공하는 도구입니다.

### 주요 기능
- 모든 I/O 작업을 비동기로 처리하고 CPU 작업을 멀티스레드에 분산해 빠른 탐색 성능 제공
- kitty, iTerm2, WezTerm, Ghostty, Windows Terminal 등 다양한 터미널 이미지 프로토콜 내장 지원
- Lua 기반 플러그인 시스템으로 UI, previewer, preloader, fetcher 등을 커스터마이즈 가능
- ripgrep, fd, fzf, zoxide와 통합되어 검색·이동·파일 선택 워크플로우 강화
- 멀티 탭, cross-directory selection, bulk rename/create, archive extraction, Git Integration, Mount Manager 지원

### 사용 시나리오
터미널 중심으로 개발하는 사용자가 GUI 파일 탐색기 대신 빠르게 디렉터리를 이동하고, 코드·이미지·PDF·압축파일·비디오 등을 미리보며 파일을 관리할 때 적합합니다. Neovim, tmux, SSH 환경과 함께 쓰면 로컬과 원격 개발 환경 모두에서 일관된 파일 관리 경험을 만들 수 있습니다.

### 기술 스택
주 언어는 Rust이며, non-blocking async I/O와 멀티스레드 작업 분산 구조를 사용합니다. 내부적으로 client-server 아키텍처 기반의 Data Distribution Service를 제공하지만 별도 서버 프로세스는 필요 없습니다. 플러그인은 Lua로 작성하며, 이미지 처리는 Kitty graphics protocol, Inline images protocol, Sixel, Überzug++, Chafa 등을 지원합니다.

### 주목 이유
Yazi는 현재 GitHub Stars 38,468개를 기록한 인기 Rust 기반 developer-tools 프로젝트입니다. 터미널 생산성 도구, Neovim 생태계, 고성능 Rust CLI 도구에 대한 관심이 계속 커지는 흐름과 맞물려 주목받고 있습니다. 특히 “Why is Yazi Fast?” 문서처럼 내부 성능 설계를 공개하며 단순 파일 매니저를 넘어 고성능 TUI 플랫폼에 가까운 방향으로 발전하고 있습니다.

### 실용성 평가
프로젝트 상태는 Public beta이며 README 기준 “daily driver”로 사용할 수 있다고 명시되어 있습니다. MIT 라이선스라 도입 부담이 낮고, macOS, Linux, Windows, Android 등 폭넓은 플랫폼 토픽을 갖습니다. 다만 heavy development 단계라 breaking changes 가능성이 있으므로, 팀 표준 도구로 고정하기 전에는 버전 pinning과 설정 백업을 권장합니다.

---

## 5. [simstudioai/sim](https://github.com/simstudioai/sim)

> Build, deploy, and orchestrate AI agents. Sim is the central intelligence layer for your AI workforce.

- **Stars**: 28,607
- **Language**: TypeScript
- **Topics**: agent-workflow, agentic-workflow, agents, ai, aiagents, anthropic, artificial-intelligence, automation, chatbot, deepseek, gemini, low-code, nextjs, no-code, openai, rag, react, typescript
- **License**: Apache-2.0

### 한줄 요약
Sim은 AI agent 워크플로를 시각적으로 설계·배포·운영할 수 있는 오픈소스 agentic workforce 플랫폼입니다.

### 주요 기능
- 캔버스 기반 workflow builder로 agent, tool, block을 연결해 즉시 실행
- Copilot을 통해 자연어로 node 생성, 오류 수정, flow 반복 개선
- 문서 업로드와 vector store 연동으로 RAG 기반 질의응답 구성
- 1,000개 이상 integration 및 OpenAI, Anthropic, Gemini, DeepSeek 등 LLM 연결
- cloud-hosted `sim.ai`, `npx simstudio`, Docker Compose, manual setup 지원

### 사용 시나리오
반복 업무 자동화, 내부 문서 기반 AI assistant, 고객지원 chatbot, 개발·운영 workflow orchestration에 적합합니다. 예를 들어 사내 지식 문서를 vector database에 올리고, 여러 LLM과 외부 SaaS tool을 연결해 문서 검색, 판단, 실행까지 이어지는 agent workflow를 만들 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 Stars는 28,607개입니다. Next.js App Router, Bun, PostgreSQL, Drizzle ORM, Better Auth, Zod, Shadcn, Tailwind CSS, Zustand, TanStack Query, ReactFlow, Socket.io, Trigger.dev, E2B, isolated-vm을 사용합니다. Monorepo는 Turborepo 기반이고, PostgreSQL 12+ 및 pgvector가 필요합니다. 수동 설치는 Node.js v20+와 Bun을 요구합니다.

### 주목 이유
AI agent를 단일 chatbot이 아니라 여러 tool과 workflow로 운영하려는 수요가 커지면서, no-code/low-code 방식의 agent orchestration 플랫폼이 빠르게 주목받고 있습니다. Sim은 Apache-2.0 라이선스, self-hosting, local model 지원(Ollama, vLLM), 1,000+ integration을 함께 제공해 폐쇄형 agent builder의 대안으로 매력적입니다.

### 실용성 평가
즉시 사용성은 높은 편입니다. `npx simstudio` 또는 Docker Compose로 `http://localhost:3000`에서 실행할 수 있고, cloud-hosted 옵션도 있습니다. 다만 Docker가 필요하며, README 기준 메모리 12GB+가 권장되고 포트 `3000`, `3002`, `5432` 충돌에 주의해야 합니다. Copilot은 Sim-managed service라 self-hosted 환경에서도 별도 `COPILOT_API_KEY` 설정이 필요합니다.

---
