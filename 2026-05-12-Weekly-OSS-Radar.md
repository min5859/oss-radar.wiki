# Weekly OSS Radar - 2026-05-12

> Auto-generated on 2026-05-12 09:03 KST

---

## 1. [AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui)

> Stable Diffusion web UI

- **Stars**: 162,893
- **Language**: Python
- **Topics**: ai, ai-art, deep-learning, diffusion, gradio, image-generation, image2image, img2img, pytorch, stable-diffusion, text2image, torch, txt2img, unstable, upscaling, web
- **License**: AGPL-3.0

### 한줄 요약
Gradio 기반의 웹 인터페이스로 Stable Diffusion 모델을 로컬 환경에서 손쉽게 실행할 수 있게 해주는 AI 이미지 생성 도구.

---

### 주요 기능
- **txt2img / img2img**: 텍스트 프롬프트 또는 기존 이미지를 기반으로 새 이미지를 생성하는 핵심 모드
- **Inpainting / Outpainting**: 이미지의 특정 영역을 채우거나 캔버스 바깥으로 확장 생성
- **고해상도 업스케일링**: ESRGAN, RealESRGAN, LDSR, SwinIR 등 다양한 신경망 업스케일러 내장
- **LoRA / Hypernetwork / Textual Inversion**: 파인튜닝된 소형 모델을 얹어 특정 스타일·캐릭터를 재현
- **Checkpoint Merger + 확장 플러그인 시스템**: 최대 3개 모델 병합, 커뮤니티 Custom Script로 기능 무한 확장

---

### 사용 시나리오
- **일러스트레이터·디자이너**: 레퍼런스 이미지나 스케치를 img2img로 변환해 시안을 빠르게 생성
- **게임·영상 팀**: Highres Fix와 X/Y/Z Plot으로 해상도·샘플러 조합을 체계적으로 비교 실험
- **개인 창작자**: LoRA 모델로 특정 IP 스타일을 유지하면서 배치 이미지를 대량 생산
- **연구자·개발자**: REST API를 통해 외부 앱과 파이프라인을 연결하거나 Custom Script로 기능을 프로토타이핑

---

### 기술 스택
- **언어**: Python 3.10~3.11 (3.12 이상 미지원, torch 호환 문제)
- **핵심 프레임워크**: PyTorch, Gradio (웹 UI)
- **가속 라이브러리**: xformers (선택적 VRAM·속도 최적화)
- **지원 하드웨어**: NVIDIA GPU (권장), AMD GPU, Intel CPU/GPU, Ascend NPU
- **아키텍처**: 단일 Python 프로세스 내 Gradio 서버 + 확장 가능한 Script/Extension 훅 구조
- **라이선스**: AGPL-3.0 (상용 서비스 배포 시 소스 공개 의무)

---

### 주목 이유
GitHub Stars **162,893개**로 AI 이미지 생성 분야 최다 star 레포 중 하나. Stable Diffusion 생태계가 SD 1.5 → SDXL → SD3 계열로 진화하면서 새 체크포인트 포맷(safetensors)과 Segmind SSD-1B 등 최신 모델을 지속 지원하고 있어 커뮤니티의 사실상 표준(de facto standard) 로컬 UI로 자리잡고 있다. ComfyUI 등 경쟁 도구의 부상에도 불구하고, 설치 편의성과 방대한 확장 플러그인 생태계 덕분에 진입 장벽이 낮다는 장점이 유지되고 있다.

---

### 실용성 평가
- **성숙도**: 매우 높음. 수년간 활발히 유지보수되었고 위키·커뮤니티 가이드가 풍부
- **즉시 사용 가능 여부**: NVIDIA GPU 보유자라면 `git clone` + `webui-user.bat/sh` 실행만으로 수분 내 구동 가능
- **주의점**: Python 3.10~3.11 버전 고정 필요, VRAM 4GB 이상 권장(2GB 일부 가능), AGPL-3.0이므로 상용 SaaS로 래핑할 경우 소스 공개 의무 발생. ComfyUI 대비 워크플로 세밀 제어가 어렵고, 최근 일부 최신 기능은 확장 플러그인에 의존하는 경향이 있어 플러그인 호환성 관리가 필요.

---

## 2. [GoogleChrome/lighthouse](https://github.com/GoogleChrome/lighthouse)

> Automated auditing, performance metrics, and best practices for the web.

- **Stars**: 30,177
- **Language**: JavaScript
- **Topics**: audit, best-practices, chrome-devtools, developer-tools, performance-analysis, performance-metrics, pwa, web
- **License**: Apache-2.0

### 한줄 요약
Lighthouse는 Google Chrome 팀이 만든 웹 페이지 자동 감사 도구로, 성능·접근성·SEO·PWA 등 다양한 품질 지표를 측정하고 개선 방향을 리포트로 제시한다.

---

### 주요 기능
- **종합 웹 감사**: 성능(Performance), 접근성(Accessibility), 권장 사례(Best Practices), SEO, PWA 5개 카테고리를 한 번에 측정
- **다양한 실행 환경**: Chrome DevTools 패널, Chrome 확장 프로그램, Node.js CLI, Node 모듈 프로그래밍 방식으로 유연하게 사용 가능
- **네트워크/CPU 시뮬레이션**: 저가 모바일(~$200) + 4G 환경을 기본 시뮬레이션하여 실 사용자 경험 기반 측정
- **다양한 출력 형식**: HTML·JSON·CSV 리포트 생성, Lighthouse Viewer 온라인 공유 지원
- **CI/CD 통합**: `lighthouse-ci`(공식), GitHub Actions, CircleCI Orb 등 다양한 파이프라인 연동으로 배포마다 자동 회귀 감지

---

### 사용 시나리오
- **배포 전 성능 체크**: PR마다 `lighthouse-ci`를 실행해 Core Web Vitals 점수가 기준치 미달이면 머지를 차단
- **SEO 감사 자동화**: 대규모 사이트의 수백 페이지를 `lighthouse-batch`로 일괄 스캔하여 누락된 메타태그·크롤링 이슈 발견
- **접근성 컴플라이언스**: Cypress E2E 테스트(`cypress-audit`)에 Lighthouse를 삽입해 a11y 점수를 회귀 테스트로 관리
- **외주 개발 품질 검증**: 납품받은 웹사이트를 CLI 한 줄로 감사해 성능·보안 체크리스트 충족 여부를 객관적 수치로 확인

---

### 기술 스택
- **언어**: JavaScript (Node.js 22 LTS 이상 필요)
- **핵심 의존성**: Chrome DevTools Protocol(CDP)로 Chrome 브라우저를 직접 제어, Puppeteer 계열 headless 환경 지원
- **아키텍처**: Gatherer → Audit → Report 3단계 파이프라인. `-G` 플래그로 수집(Gather)과 `-A` 플래그로 감사(Audit)를 분리 실행 가능해 CI 환경에서 브라우저 없이 재분석 가능
- **확장성**: 플러그인 API 및 커스텀 Audit 레시피를 통해 자체 지표를 Lighthouse 리포트에 통합 가능
- **패키지**: npm `lighthouse` 패키지 형태로 배포, 최신 안정 버전은 npm 배지로 확인 가능

---

### 주목 이유
Core Web Vitals가 Google 검색 순위 신호로 공식 반영된 이후 Lighthouse는 사실상 웹 성능 업계 표준 측정 도구로 자리잡았다. 30,000 stars를 돌파하며 WebPageTest·HTTPArchive·SpeedCurve 등 20개 이상의 외부 서비스가 Lighthouse 데이터를 채택하고 있고, SaaS 모니터링 시장 전반에서 Lighthouse-as-a-Service 형태로 재판매되고 있다. 2026년 현재 Node 22 LTS 요구사항으로 업그레이드되면서 런타임 요건이 명확해진 점도 기업 도입 논의에서 재조명되고 있다.

---

### 실용성 평가
| 항목 | 평가 |
|------|------|
| 즉시 사용 가능 여부 | `npm install -g lighthouse` 한 줄로 즉시 사용 가능 |
| 성숙도 | Google 공식 관리, Chrome DevTools에 기본 내장된 프로덕션 등급 |
| CI 통합 난이도 | 낮음 — `lighthouse-ci` 공식 패키지로 GitHub Actions 5분 내 연동 |
| 주의점 | 측정 환경(OS, Chrome 버전, 네트워크 상태)에 따라 점수 변동성이 크며, 동일 URL을 여러 번 측정해 평균값 사용을 권장 |
| 결론 | 웹 품질 관리 도구 중 검증도와 생태계 규모에서 경쟁자가 없는 사실상 표준 도구 |

---

## 3. [danny-avila/LibreChat](https://github.com/danny-avila/LibreChat)

> Enhanced ChatGPT Clone: Features Agents, MCP, DeepSeek, Anthropic, AWS, OpenAI, Responses API, Azure, Groq, o1, GPT-5, Mistral, OpenRouter, Vertex AI, Gemini, Artifacts, AI model switching, message search, Code Interpreter, langchain, DALL-E-3, OpenAPI Actions, Functions, Secure Multi-User Auth, Presets, open-source for self-hosting. Active.

- **Stars**: 36,877
- **Language**: TypeScript
- **Topics**: ai, anthropic, artifacts, aws, azure, chatgpt, chatgpt-clone, claude, clone, deepseek, gemini, google, gpt-5, librechat, mcp, o1, openai, responses-api, vision, webui
- **License**: MIT

### 한줄 요약
LibreChat은 ChatGPT 클론을 넘어 Claude, GPT-5, Gemini, DeepSeek 등 주요 AI 제공자를 단일 인터페이스에서 통합 운영할 수 있는 셀프호스팅 오픈소스 AI 채팅 플랫폼이다.

---

### 주요 기능

- **멀티 AI 모델 통합**: Anthropic Claude, OpenAI GPT-5/o1, Google Gemini, AWS Bedrock, Azure OpenAI, DeepSeek, Mistral, Groq 등 사실상 모든 주요 AI 제공자를 하나의 UI에서 전환 가능
- **AI 에이전트 및 MCP 지원**: 노코드 커스텀 에이전트 빌더, Agent Marketplace, Model Context Protocol(MCP) 서버 연동으로 외부 툴과 자유로운 통합 가능
- **Code Interpreter**: Python, Node.js, Go, Rust, Java, C/C++ 등 다중 언어 샌드박스 실행 환경 내장, 파일 업로드/다운로드 지원
- **Generative UI (Artifacts)**: React, HTML, Mermaid 다이어그램을 채팅 내에서 직접 생성·렌더링하는 코드 아티팩트 기능
- **엔터프라이즈급 멀티유저 인증**: OAuth2, LDAP, 이메일 로그인 지원, 토큰 사용량 모니터링, 그룹별 에이전트·프롬프트 공유 기능

---

### 사용 시나리오

- **기업 내부 AI 포털**: 외부 ChatGPT 서비스 대신 사내 서버에 배포하여 데이터 유출 없이 다양한 LLM을 직원들에게 제공
- **개인 AI 허브**: 여러 AI 서비스 구독 대신 하나의 인터페이스에서 모델을 상황에 따라 선택해 사용
- **개발자 프로토타이핑**: Code Interpreter와 MCP 연동으로 코드 실행·검증·외부 API 호출까지 채팅 안에서 완결
- **연구·교육 환경**: Reasoning UI로 DeepSeek-R1 등 사고 과정(Chain-of-Thought) 모델의 추론 흐름을 시각적으로 추적

---

### 기술 스택

- **언어**: TypeScript (프론트엔드·백엔드 공통), Python (RAG API 별도 레포)
- **아키텍처**: Docker 기반 컨테이너 배포, Redis를 활용한 수평 확장(Resumable Streams), MongoDB 데이터 저장
- **프론트엔드**: React, Tailwind CSS 기반 ChatGPT 유사 UI
- **AI 연동**: OpenAI SDK 호환 공통 인터페이스로 커스텀 엔드포인트 추가 용이
- **배포 옵션**: Docker Compose, Railway, Zeabur, Sealos 원클릭 배포 지원

---

### 주목 이유

2025년 GPT-5, Claude 4 시리즈 출시와 MCP 생태계 급성장이 맞물리면서 "모든 AI를 하나로" 수요가 폭발적으로 증가하고 있다. LibreChat은 MCP 공식 클라이언트로 등재되어 있으며, GPT-5·o1·DeepSeek-R1 등 신규 모델을 빠르게 지원하면서 **36,877개 스타**를 달성했다. Runa Capital의 ROSS Index Q1 2024 가장 빠르게 성장하는 오픈소스 스타트업에 선정된 이력도 있다.

---

### 실용성 평가

- **성숙도**: 활발한 커밋 히스토리, 공식 문서(docs.librechat.ai), Discord 커뮤니티를 갖춘 프로덕션 수준 프로젝트로 즉시 도입 가능
- **라이선스**: MIT — 상업적 활용 제약 없음
- **주의점**: 기능이 방대한 만큼 초기 설정 복잡도가 높고, 다수의 AI API 키 관리와 Docker 운영 경험이 필요함. 또한 업데이트 시 breaking change가 잦아 공식 changelog 확인이 필수적임
- **총평**: AI 모델을 여러 개 구독 중이거나 사내 AI 포털이 필요한 팀에게 가장 완성도 높은 오픈소스 선택지

---

## 4. [pingcap/tidb](https://github.com/pingcap/tidb)

> TiDB is built for agentic workloads that grow unpredictably, with ACID guarantees and native support for transactions, analytics, and vector search. No data silos. No noisy neighbors. No infrastructure ceiling.

- **Stars**: 40,078
- **Language**: Go
- **Topics**: agent, agent-context, agent-memory, agentic, ai, cloud-native, database, distributed-database, distributed-transactions, go, hacktoberfest, htap, memory, mysql, mysql-compatibility, scale, serverless, sql, tidb
- **License**: Apache-2.0

### 한줄 요약
TiDB는 예측 불가능하게 성장하는 에이전틱 워크로드를 위해 설계된 오픈소스 클라우드 네이티브 분산 SQL 데이터베이스로, ACID 트랜잭션·분석·벡터 검색을 단일 시스템에서 제공한다.

---

### 주요 기능
- **분산 트랜잭션**: 2단계 커밋(2PC) 프로토콜 기반 ACID 완전 보장, 노드 장애 시에도 강한 일관성 유지
- **HTAP (Hybrid Transactional/Analytical Processing)**: 행(row) 기반 스토리지 TiKV와 열(columnar) 기반 스토리지 TiFlash를 동시 운용, OLTP와 OLAP를 단일 DB에서 처리
- **수평·수직 확장**: 컴퓨팅과 스토리지 레이어 분리 설계로 무중단 스케일아웃 지원
- **고가용성**: Raft 합의 프로토콜 기반 자동 장애복구, 멀티 레플리카 및 지역 분산 배치 지원
- **MySQL 8.0 호환성**: 기존 MySQL 드라이버·ORM·툴 그대로 사용 가능, 코드 변경 최소화

---

### 사용 시나리오
- **AI 에이전트 백엔드**: 에이전트가 생성하는 메모리·컨텍스트 데이터를 벡터 검색과 트랜잭션 DB로 통합 관리. 데이터 사일로 없이 단일 DB로 처리 가능
- **대규모 핀테크·커머스**: 수천만 건의 동시 트랜잭션과 실시간 매출 분석을 별도 데이터 파이프라인 없이 동일 클러스터에서 수행
- **Kubernetes 기반 클라우드 서비스**: TiDB Operator로 완전 자동화된 클러스터 운영, TiDB Cloud로 관리형 서비스 즉시 사용

---

### 기술 스택
- **언어**: Go
- **스토리지 엔진**: TiKV (행 기반, RocksDB 기반), TiFlash (열 기반, ClickHouse 유사)
- **합의 알고리즘**: Raft (Multi-Raft Learner로 TiKV↔TiFlash 실시간 복제)
- **배포**: Kubernetes (TiDB Operator), 퍼블릭 클라우드, 온프레미스, TiDB Cloud (완전관리형)
- **라이선스**: Apache 2.0 (엔터프라이즈 기능 포함 전체 소스 공개)

---

### 주목 이유
AI 에이전트 열풍 속에서 TiDB가 "agentic workloads"를 공식 포지셔닝으로 전면에 내세우며 재조명받고 있다. 에이전트는 메모리(벡터), 상태(트랜잭션), 분석(OLAP)을 동시에 요구하는데, 기존에는 PostgreSQL + pgvector + Redshift 등 여러 시스템을 조합해야 했다. TiDB는 벡터 검색을 네이티브 지원하면서 HTAP까지 갖춰 이 세 요구를 단일 시스템으로 충족한다는 점에서 차별화된다. GitHub Stars 40,078개로 분산 DB 진영에서 확고한 인지도를 보유하고 있다.

---

### 실용성 평가
- **성숙도**: 높음. 글로벌 핀테크·커머스 기업 다수 프로덕션 도입, 버전 안정성 검증 완료
- **즉시 사용 가능 여부**: TiDB Cloud 무료 플랜(신용카드 불필요)으로 수분 내 클러스터 생성 가능. 로컬은 TiUP 단일 커맨드로 테스트 클러스터 기동
- **MySQL 호환성**: 대부분의 MySQL 애플리케이션이 무수정 또는 최소 수정으로 이전 가능
- **주의점**: 자체 호스팅 시 TiDB Server + PD + TiKV 최소 3종 컴포넌트 운영 필요, 소규모 단일 서버 환경에는 오버스펙. 벡터 검색은 비교적 신기능으로 프로덕션 적용 전 충분한 검증 권장

---

## 5. [mindsdb/mindsdb](https://github.com/mindsdb/mindsdb)

> AI Data Vault - A query engine for AI Agents to securely query data from any datasource

- **Stars**: 39,145
- **Language**: Python
- **Topics**: agents, ai, analytics, artificial-inteligence, bigquery, business-intelligence, databases, hacktoberfest, llms, mcp, mssql, mysql, postgresql, rag
- **License**: NOASSERTION

### 한줄 요약
AI 에이전트가 200개 이상의 이기종 데이터 소스를 단일 SQL 방언으로 안전하게 쿼리할 수 있도록 해주는 통합 쿼리 엔진이다.

---

### 주요 기능
- **200+ 데이터 소스 통합**: MySQL, PostgreSQL, MongoDB, Salesforce, Shopify, Slack, Google Drive 등 이기종 시스템을 ETL 없이 단일 SQL로 연결
- **Knowledge Base (지식 베이스)**: 구조화된 테이블과 벡터화된 비정형 데이터(PDF, HTML, 티켓 등)를 하나의 Knowledge Base로 융합하여 하이브리드 시맨틱 검색 지원
- **데이터 에이전트**: OpenAI, 기타 LLM 프로바이더를 연결해 데이터 소스 기반의 자율 추론 에이전트를 SQL 한 줄로 생성(`CREATE AGENT`)
- **크로스 소스 JOIN 및 뷰**: MongoDB와 Salesforce처럼 전혀 다른 데이터베이스 간 JOIN, VIEW 생성 가능
- **MCP / API 지원**: Model Context Protocol(MCP)과 REST API를 통해 외부 에이전트 시스템과 연동 가능

---

### 사용 시나리오
- **영업 분석**: Salesforce 기회 데이터와 MongoDB 지원 티켓을 조인해 갱신 위험 고객을 실시간으로 식별
- **엔터프라이즈 지식 검색**: 사내 문서, 이메일, 지원 티켓을 벡터화한 뒤 시맨틱+메타데이터 복합 검색으로 정확한 답변 생성
- **고객 지원 자동화**: 부정적 감정이 감지된 티켓을 자동 분류·응답하는 워크플로 구축
- **금융 분석 에이전트**: 여러 DB에 분산된 재무 데이터를 자연어 질의로 통합 분석
- **AI 에이전트의 데이터 백엔드**: LLM 에이전트가 라이브 데이터를 직접 쿼리해 환각 없이 근거 있는 답변 제공

---

### 기술 스택
- **언어**: Python (3.10 ~ 3.13 지원)
- **배포**: Docker (`mindsdb/mindsdb:latest`), Docker Extension, PyPI(`pip install MindsDB`)
- **인터페이스**: HTTP API(포트 47334), MySQL 호환 프로토콜(포트 47335)
- **아키텍처**: Connect → Unify → Respond 3단계 파이프라인; SQL 확장 방언으로 벡터 검색·에이전트 오케스트레이션·잡/트리거 관리를 단일 언어로 처리
- **통합**: 200+ 데이터 핸들러(RDBMS, NoSQL, SaaS), OpenAI 등 LLM 프로바이더, MCP 지원

---

### 주목 이유
GitHub Stars **39,145개**를 보유한 성숙한 오픈소스 프로젝트로, 2025년 들어 AI 에이전트 붐과 함께 "에이전트에게 안전하게 데이터를 공급하는 방법"에 대한 수요가 급증하면서 재조명받고 있다. 특히 MCP(Model Context Protocol) 지원을 추가하고 "AI Data Vault"로 포지셔닝을 전환하면서 LangChain, LlamaIndex 기반 RAG 파이프라인의 데이터 레이어를 대체할 수 있는 솔루션으로 주목도가 높아졌다. 토픽 태그에 `mcp`, `agents`, `rag`가 동시에 포함된 점도 현재 트렌드와 정확히 맞닿아 있다.

---

### 실용성 평가
- **성숙도**: Docker 한 줄로 즉시 실행 가능하며, 공식 문서와 다양한 튜토리얼이 잘 정비되어 있어 프로덕션 도입 허들이 낮다.
- **즉시 활용 가능 여부**: SQL에 익숙한 팀이라면 기존 데이터 인프라에 빠르게 붙일 수 있다. LLM API 키만 있으면 에이전트까지 바로 구성 가능.
- **주의점**: 라이선스가 `NOASSERTION`으로 표기되어 있어 상업적 사용 전 라이선스 조건을 반드시 확인해야 한다. 200+ 커넥터를 모두 활성화할 경우 의존성이 방대해지므로 필요한 핸들러만 선택적으로 설치하는 것을 권장한다. 벡터 스토어 성능은 외부 벡터 DB 설정에 따라 달라진다.

---
