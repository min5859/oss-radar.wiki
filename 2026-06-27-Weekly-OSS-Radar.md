# Weekly OSS Radar - 2026-06-27

> Auto-generated on 2026-06-27 05:02 KST

---

## 1. [ripienaar/free-for-dev](https://github.com/ripienaar/free-for-dev)

> A list of SaaS, PaaS and IaaS offerings that have free tiers of interest to devops and infradev

- **Stars**: 123,661
- **Language**: HTML
- **Topics**: awesome-list, free-for-developers

### 한줄 요약
`free-for-dev`는 DevOps·인프라 개발자가 활용할 수 있는 무료 SaaS, PaaS, IaaS 서비스의 free tier 정보를 모아둔 대형 awesome-list입니다.

### 주요 기능
- Google Cloud, AWS, Azure, Oracle Cloud, Cloudflare 등 주요 클라우드의 무료 한도 정리
- CI/CD, Monitoring, DNS, Security, Web Hosting, Generative AI 등 개발·운영 카테고리별 서비스 분류
- 무료 체험판이 아니라 최소 1년 이상 제공되는 free tier 중심으로 선별
- PR 기반으로 서비스 추가·삭제·변경 사항을 지속 갱신
- TLS를 유료 플랜에만 제한하는 서비스는 제외하는 등 보안 관점의 기준 적용

### 사용 시나리오
개인 개발자, 스타트업, 오픈소스 메인테이너가 초기 비용 없이 인프라를 구성할 때 유용합니다. 예를 들어 무료 CI/CD, 로그 관리, CDN, 데이터베이스, 인증, API 테스트 도구를 비교해 MVP나 사이드 프로젝트의 운영비를 낮출 수 있습니다. 클라우드별 free tier 한도를 한곳에서 확인해 비용 초과 위험을 줄이는 용도로도 적합합니다.

### 기술 스택
레포지토리 언어는 `HTML`로 표시되지만, 본질적으로 실행형 애플리케이션이 아니라 Markdown 기반 문서형 curated list입니다. `awesome-list`, `free-for-developers` 토픽을 사용하며, GitHub Pull Request와 리뷰 흐름을 통해 관리됩니다. README 자체가 주요 산출물이고, 별도 런타임 의존성이나 배포 아키텍처는 핵심이 아닙니다.

### 주목 이유
Stars가 `123,661`개에 달하고, `1600+`명의 기여자가 참여한 점에서 개발자 생태계의 대표적인 무료 리소스 색인으로 자리 잡았습니다. 클라우드·AI·API·보안 도구의 free tier 정책은 자주 바뀌기 때문에, 최신 정보를 커뮤니티가 계속 갱신하는 구조가 특히 가치 있습니다. 비용 최적화와 부트스트래핑 수요가 커지는 흐름과도 잘 맞습니다.

### 실용성 평가
즉시 활용 가능한 성숙한 레퍼런스입니다. 다만 각 서비스의 무료 한도는 수시로 변경될 수 있으므로 실제 도입 전 공식 가격 페이지 확인이 필요합니다. 라이선스 정보가 명시되지 않은 점도 재배포나 2차 가공 시 주의해야 합니다. 문서형 프로젝트라 코드 품질보다 정보의 최신성과 검증성이 핵심입니다.

---

## 2. [grafana/grafana](https://github.com/grafana/grafana)

> The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more. 

- **Stars**: 74,842
- **Language**: TypeScript
- **Topics**: alerting, analytics, business-intelligence, dashboard, data-visualization, elasticsearch, go, grafana, hacktoberfest, influxdb, metrics, monitoring, mysql, postgres, prometheus
- **License**: AGPL-3.0

### 한줄 요약
Grafana는 여러 데이터 소스의 metrics, logs, traces를 통합해 시각화·탐색·알림까지 제공하는 오픈소스 observability 및 dashboard 플랫폼입니다.

### 주요 기능
- **Visualizations**: 다양한 panel plugin으로 metrics와 logs를 빠르고 유연하게 그래프화
- **Dynamic Dashboards**: template variables 기반의 재사용 가능한 dashboard 구성
- **Explore Metrics / Logs**: ad-hoc query, split view, 시간 범위 비교, metrics에서 logs로 자연스럽게 전환
- **Alerting**: 주요 metrics에 대한 alert rule을 시각적으로 정의하고 Slack, PagerDuty, OpsGenie 등으로 알림 전송
- **Mixed Data Sources**: Prometheus, Loki, Elasticsearch, InfluxDB, Postgres, MySQL 등 여러 data source를 하나의 graph에서 혼합

### 사용 시나리오
서비스 운영팀이 Kubernetes, 애플리케이션, 데이터베이스, 인프라 상태를 한 화면에서 모니터링할 때 유용합니다. 예를 들어 Prometheus의 metrics, Loki의 logs, Elasticsearch의 검색 로그, Postgres의 비즈니스 지표를 하나의 dashboard로 묶어 장애 원인 분석과 운영 리포팅을 동시에 수행할 수 있습니다.

### 기술 스택
주 언어는 **TypeScript**이며, 토픽상 **Go**, Prometheus, InfluxDB, Elasticsearch, MySQL, Postgres 등과 깊게 연동됩니다. 구조적으로는 plugin 기반 panel/data source 확장이 핵심이며, client-side visualization과 backend observability 연동을 조합하는 composable architecture를 지향합니다.

### 주목 이유
Grafana는 이미 **74,842 stars**를 보유한 대표적인 observability 프로젝트입니다. 최근 AI·클라우드 네이티브 환경에서 시스템 복잡도가 커지면서 metrics, logs, traces를 한곳에서 다루는 통합 가시성 수요가 계속 증가하고 있습니다. 특히 Prometheus, Loki 같은 생태계와 함께 쓰기 좋아 운영 표준 도구로 자리 잡았습니다.

### 실용성 평가
즉시 실무 도입 가능한 성숙한 프로젝트입니다. 문서, 설치 가이드, play.grafana.org 데모, contributor guide가 잘 갖춰져 있어 개인 실험부터 대규모 운영 환경까지 폭넓게 사용할 수 있습니다. 다만 라이선스가 **AGPL-3.0-only**이므로 상용 제품에 내장하거나 수정 배포하는 경우 법무 검토가 필요합니다.

---

## 3. [commaai/openpilot](https://github.com/commaai/openpilot)

> openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.

- **Stars**: 61,737
- **Language**: Python
- **Topics**: advanced-driver-assistance-systems, driver-assistance-systems, robotics
- **License**: MIT

### 한줄 요약
openpilot은 comma.ai가 개발한 MIT 라이선스의 로보틱스 운영체제로, 현재 300개 이상 지원 차량의 운전자 보조 시스템을 업그레이드하는 오픈소스 ADAS 프로젝트입니다.

### 주요 기능
- comma four 또는 comma 3X 장치와 차량별 harness를 통해 지원 차량에 openpilot 설치
- 차선 유지, 주행 보조 등 기존 차량 ADAS 기능을 소프트웨어로 확장
- `release`, `staging`, `nightly`, `nightly-dev` 등 목적별 브랜치 제공
- GitHub Actions 기반 software-in-the-loop 테스트와 내부 hardware-in-the-loop 테스트 운영
- 주행 데이터, CAN, GPS, IMU, 카메라 로그 등을 활용한 모델 개선 파이프라인 지원

### 사용 시나리오
지원 차량을 보유한 사용자가 comma four 장치와 car harness를 장착해 순정 ADAS보다 발전된 주행 보조 기능을 사용하려는 경우에 적합합니다. 연구자나 개발자는 `master`, `nightly` 브랜치를 직접 실행하며 로보틱스, 차량 제어, 안전 모델, 주행 데이터 처리 기능을 실험할 수 있습니다. 실제 차량 적용 외에도 openpilot tools와 문서를 활용해 자율주행 소프트웨어 구조를 학습하거나 기여할 수 있습니다.

### 기술 스택
주요 언어는 Python이며, 안전 모델을 강제하는 핵심 코드는 별도 프로젝트인 panda에 C로 구현되어 있습니다. GitHub Actions 테스트, Jenkins 기반 HIL 테스트, 10대 comma device를 통한 지속 route replay 테스트를 운영합니다. 설치는 `bash <(curl -fsSL openpilot.comma.ai)` 또는 comma four 설정 URL `openpilot.comma.ai`로 진행합니다.

### 주목 이유
Stars 61,737개 규모의 대형 오픈소스 자율주행 프로젝트이며, 단순 데모가 아니라 300개 이상 차량을 지원하는 실사용 지향 생태계를 갖췄습니다. 로보틱스, advanced-driver-assistance-systems, driver-assistance-systems 분야에서 공개 코드, 실제 하드웨어, 커뮤니티, 문서, bounty가 함께 움직이는 드문 사례라 이번 주에도 계속 관찰할 가치가 큽니다.

### 실용성 평가
지원 차량과 comma four, car harness가 있다면 바로 설치를 시도할 수 있지만, README는 이 소프트웨어를 “ALPHA QUALITY SOFTWARE FOR RESEARCH PURPOSES ONLY”라고 명시합니다. 안정성을 위해 release 브랜치 사용이 권장되며, `nightly` 계열은 불안정할 수 있습니다. 또한 기본적으로 주행 데이터가 comma 서버에 업로드되므로 개인정보, 지역 법규, 안전 책임을 반드시 검토해야 합니다.

---

## 4. [letta-ai/letta](https://github.com/letta-ai/letta)

> Platform for stateful agents: AI with advanced memory that can learn and self-improve over time.

- **Stars**: 23,534
- **Language**: Python
- **Topics**: ai, ai-agents, llm, llm-agent
- **License**: Apache-2.0

### 한줄 요약
Letta는 장기 기억을 가진 stateful AI agent를 만들고, 시간이 지나며 학습·개선할 수 있게 해주는 Python 기반 오픈소스 에이전트 플랫폼입니다.

### 주요 기능
- 로컬 터미널에서 실행하는 `Letta Code` CLI 제공
- 애플리케이션 통합용 `Letta API`와 Python/TypeScript SDK 지원
- `memory_blocks` 기반의 고급 메모리 관리로 사용자·페르소나·작업 맥락 유지
- `skills`, `subagents`, `web_search`, `fetch_webpage` 같은 도구 확장 지원
- 특정 모델에 종속되지 않는 model-agnostic 구조

### 사용 시나리오
Letta는 단순 챗봇보다 오래 지속되는 작업 맥락이 필요한 에이전트에 적합합니다. 예를 들어 개발자가 터미널에서 `letta`를 실행해 로컬 코딩 보조 에이전트를 사용하거나, SaaS 제품 안에 고객별 기억을 가진 AI assistant를 붙일 수 있습니다. 사용자의 선호, 과거 대화, 프로젝트 상태를 기억해야 하는 개인 비서, 개발 도구, 업무 자동화 에이전트에도 활용 가능합니다.

### 기술 스택
주 언어는 Python이며, API 클라이언트는 `letta-client` Python 패키지와 `@letta-ai/letta-client` TypeScript/Node.js 패키지를 제공합니다. CLI는 Node.js 18+ 환경에서 `npm install -g @letta-ai/letta-code`로 설치합니다. README 예제는 `openai/gpt-5.2` 모델, `memory_blocks`, tools 배열을 사용해 stateful agent를 생성하는 구조를 보여줍니다.

### 주목 이유
Letta는 23,534 stars를 보유한 Apache-2.0 라이선스 프로젝트로, `ai-agents`, `llm-agent`, `llm` 분야에서 장기 기억과 자기 개선을 전면에 내세웁니다. 최근 AI agent 트렌드는 단발성 응답보다 지속적 작업 수행, 개인화된 메모리, 도구 사용 능력으로 이동하고 있는데, Letta는 기존 MemGPT의 방향성을 이어받아 이 문제를 플랫폼 수준에서 다룹니다.

### 실용성 평가
문서상 CLI와 API, Python/TypeScript SDK가 모두 제공되어 바로 실험하기 쉽습니다. 다만 API 사용에는 Letta API key가 필요하고, 최적 성능 모델로 Opus 4.5와 GPT-5.2를 권장하므로 비용과 모델 접근성이 변수입니다. 100명 이상의 contributor가 참여한 프로젝트라는 점은 성숙도에 긍정적이지만, 실제 프로덕션 적용 전에는 메모리 동작, 데이터 보존 정책, hosted service 약관을 확인해야 합니다.

---

## 5. [MODSetter/SurfSense](https://github.com/MODSetter/SurfSense)

> An open source, privacy focused alternative to NotebookLM for teams with no data limits. Join our Discord: https://discord.gg/ejRNvftDp9

- **Stars**: 15,122
- **Language**: Python
- **Topics**: agent, agents, ai, chrome-extension, extension, fastapi, langchain, langgraph, nextjs, notebooklm, ollama, perplexity, python, rag, typescript
- **License**: Apache-2.0

### 한줄 요약
SurfSense는 팀이 자체 데이터와 원하는 AI 모델을 연결해 문서 검색, 인용 기반 질의응답, 자동화, 협업을 수행할 수 있는 오픈소스 NotebookLM 대안입니다.

### 주요 기능
- 무제한 notebook/source 추가와 50+ 파일 형식 지원
- OpenAI spec, LiteLLM, Ollama, vLLM 기반 100+ LLM 및 6,000+ embedding 모델 연동
- Google Drive, Slack, Notion, GitHub, Gmail 등 27+ 외부 connector 지원
- Semantic + Full Text Hybrid Search, Hierarchical Indices, Reciprocal Rank Fusion 기반 인용 검색
- 실시간 multiplayer chat, comment, RBAC, desktop app, browser extension 제공

### 사용 시나리오
연구팀이나 스타트업이 Google Drive, Slack, Notion, GitHub 이슈, PDF 문서 등을 하나의 지식 베이스로 모아 검색하고 싶을 때 유용합니다. 예를 들어 신제품 리서치 리포트를 PDF/DOCX/HTML/LaTeX로 생성하거나, 새 문서가 특정 폴더에 들어오면 AI agent가 요약 후 Slack이나 Notion에 결과를 쓰는 workflow를 만들 수 있습니다. Obsidian vault를 local folder sync로 연결해 개인 지식관리 도구로도 활용 가능합니다.

### 기술 스택
주 언어는 Python이며 FastAPI, LangChain, LangGraph/Deep Agents 계열 agentic architecture를 사용합니다. 프론트엔드는 Next.js와 TypeScript 기반으로 보이며, Docker one-liner와 Docker Compose 방식의 self-host 배포를 지원합니다. 검색은 RAG 구조에 hybrid retrieval을 결합하고, 문서 처리는 LlamaCloud, Unstructured, Docling(local) 등을 선택할 수 있습니다.

### 주목 이유
SurfSense는 15,122 stars를 기록한 Apache-2.0 라이선스 프로젝트로, NotebookLM의 source 수 제한, Google Gemini 종속, self-host 불가, 협업 기능 부족을 정면으로 겨냥합니다. 특히 “privacy focused”, “no data limits”, “no vendor lock-in”을 내세우며 기업 내부 지식 검색과 AI automation 수요에 맞닿아 있습니다. AI workspace, RAG, agent automation, private LLM 트렌드가 겹치며 주목받기 좋은 포지션입니다.

### 실용성 평가
Docker Desktop만 있으면 Linux/macOS에서 `install.sh`, Windows에서 PowerShell 설치 스크립트로 빠르게 실행할 수 있어 진입 장벽은 낮습니다. 다만 README가 명시하듯 아직 production-ready는 아니며, video/podcast 생성 품질도 NotebookLM이 더 낫다고 인정하고 있습니다. 민감한 사내 데이터용으로는 self-host와 local model 조합이 강점이지만, 실제 운영 전 connector 안정성, 권한 관리, indexing 비용, 모델 설정을 충분히 검증해야 합니다.

---
