# Weekly OSS Radar - 2026-05-07

> Auto-generated on 2026-05-07 09:03 KST

---

## 1. [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)

> Implement a ChatGPT-like LLM in PyTorch from scratch, step by step

- **Stars**: 92,058
- **Language**: Jupyter Notebook
- **Topics**: ai, artificial-intelligence, chatbot, chatgpt, deep-learning, from-scratch, generative-ai, gpt, language-model, large-language-models, llm, machine-learning, neural-networks, python, pytorch, transformers
- **License**: NOASSERTION

### 한줄 요약
PyTorch로 ChatGPT 같은 LLM을 처음부터 단계별로 직접 구현하며 배우는 실전 교육용 레포지토리.

---

### 주요 기능
- **GPT 모델 처음부터 구현**: 어텐션 메커니즘, 트랜스포머 블록, 텍스트 데이터 처리까지 순차적으로 코드로 구현
- **사전학습(Pretraining) 실습**: 레이블 없는 데이터로 GPT 모델을 직접 사전학습하는 전체 파이프라인 제공
- **파인튜닝(Finetuning) 두 가지 방식**: 텍스트 분류용 파인튜닝(Ch6)과 인스트럭션 팔로잉 파인튜닝(Ch7) 모두 포함
- **최신 아키텍처 보너스 자료**: Llama 3.2, Qwen3, Gemma 3/4, Olmo 3 등 최신 모델을 처음부터 구현하는 예제 수록
- **LoRA, DPO, MoE 등 고급 기법**: Appendix에서 파라미터 효율적 파인튜닝(LoRA), Direct Preference Optimization, Mixture-of-Experts 실습 코드 제공

---

### 사용 시나리오
- LLM 내부 동작 원리를 깊게 이해하고 싶은 ML 엔지니어·연구자가 "블랙박스 없이" 처음부터 GPT를 구현해보고 싶을 때
- 대학원 강의나 사내 스터디에서 트랜스포머·사전학습·파인튜닝 커리큘럼의 실습 교재로 활용
- Hugging Face 같은 고수준 라이브러리 없이 PyTorch 순수 코드로 LLM 동작을 디버깅·분석하고 싶을 때
- 최신 모델(Qwen3, Gemma 4 등)의 구조적 차이를 직접 코드로 비교·학습하고 싶을 때

---

### 기술 스택
- **언어**: Python (Jupyter Notebook 중심, `.py` 스크립트 병행)
- **핵심 프레임워크**: PyTorch (외부 LLM 라이브러리 미사용)
- **토크나이저**: tiktoken (OpenAI BPE 구현체)
- **실행 환경**: 일반 노트북에서도 동작 가능하도록 설계, GPU 자동 감지 지원
- **아키텍처 특징**: 각 챕터가 독립 Jupyter Notebook으로 구성되어 단계별 실행·검증 가능, Linux/Windows/macOS 모두 CI 통과

---

### 주목 이유
GitHub Stars **92,058개**로 LLM 교육용 레포지토리 중 최상위권에 위치한다. 2026년 5월 현재 Qwen3.5, Gemma 4(E2B·E4B) 등 가장 최신 모델 아키텍처를 "처음부터 구현" 형태로 빠르게 추가하고 있어 트렌드 추종 속도가 높다. 또한 저자 Sebastian Raschka가 Manning 출판사와 함께 출간한 동명 서적(ISBN: 978-1633437166)의 공식 코드베이스로, 17시간 분량의 영상 강의도 함께 제공돼 학습 생태계가 완성되어 있다. 추론 모델 학습을 다루는 후속 서적 *Build A Reasoning Model (From Scratch)* 도 공개되며 관심이 재점화되고 있다.

---

### 실용성 평가
**즉시 사용 가능**하며 성숙도가 높다. 챕터별 Notebook이 독립적으로 실행되고, 세 플랫폼 CI가 모두 통과 상태다. 일반 노트북 CPU에서도 소형 모델 학습이 가능하도록 설계되어 진입 장벽이 낮다. 다만 프로덕션 수준의 LLM 서빙이나 대규모 학습을 위한 라이브러리가 아니라 **순수 교육·연구 목적**임을 명심해야 한다. 메인 챕터 코드는 서적과 1:1 대응하므로 임의 기여(PR)가 제한되고, 새 기능은 보너스 폴더에만 추가된다. Python과 PyTorch 기초가 있다면 누구나 1챕터부터 순서대로 따라가며 LLM 전 과정을 직접 손으로 구현해볼 수 있다.

---

## 2. [infiniflow/ragflow](https://github.com/infiniflow/ragflow)

> RAGFlow is a leading open-source Retrieval-Augmented Generation (RAG) engine that fuses cutting-edge RAG with Agent capabilities to create a superior context layer for LLMs

- **Stars**: 79,828
- **Language**: Python
- **Topics**: agentic-ai, agentic-retrieval, agentic-search, ai, ai-agents, context-engine, context-management, llm-apps, rag, retrieval-augmented-generation
- **License**: Apache-2.0

### 한줄 요약
RAGFlow는 최신 RAG 기술과 Agent 기능을 결합하여 LLM을 위한 고품질 컨텍스트 레이어를 제공하는 오픈소스 RAG 엔진이다.

---

### 주요 기능
- **딥 문서 이해(Deep Document Understanding)**: PDF, Word, Excel, 슬라이드, 스캔본, 웹페이지 등 다양한 비정형 데이터에서 고품질 지식 추출
- **템플릿 기반 청킹(Template-based Chunking)**: 직관적이고 설명 가능한 다양한 청킹 옵션 제공, 사람이 직접 개입해 조정 가능
- **할루시네이션 감소 및 근거 있는 인용**: 텍스트 청킹 시각화와 추적 가능한 인용 지원으로 답변의 신뢰성 확보
- **Agentic 워크플로우 및 MCP 지원**: AI Agent 메모리, Python/JavaScript 코드 실행, 오케스트레이션 파이프라인 구성 가능
- **다양한 데이터 소스 동기화**: Confluence, S3, Notion, Discord, Google Drive 등 외부 데이터 소스와 자동 연동

---

### 사용 시나리오
- 사내 문서(계약서, 매뉴얼, 보고서)를 기반으로 직원 질의응답 시스템을 구축할 때
- 고객지원 챗봇에 제품 문서와 FAQ를 연동하여 정확한 답변을 제공할 때
- 법률·의료·금융처럼 출처 추적이 필수인 전문 도메인 AI 어시스턴트를 개발할 때
- 여러 외부 데이터 소스를 통합해 엔터프라이즈 규모의 RAG 파이프라인을 자동화할 때

---

### 기술 스택
- **언어**: Python (백엔드), TypeScript/React (프론트엔드)
- **인프라**: Docker Compose 기반 배포, Elasticsearch(기본) 또는 자체 개발 Infinity 벡터 DB 선택 가능
- **의존성**: MinIO(오브젝트 스토리지), Redis, MySQL, gVisor(샌드박스)
- **LLM 호환**: DeepSeek v4, GPT-5, Gemini 3 Pro 등 최신 모델 지원
- **아키텍처**: 컨텍스트 엔진(Context Engine) + Agent 템플릿 + 오케스트레이션 파이프라인 구조, MCP 프로토콜 지원
- **최소 사양**: CPU 4코어, RAM 16GB, 디스크 50GB

---

### 주목 이유
GitHub Star 79,828개로 RAG 분야 최상위권 오픈소스 프로젝트로, Trendshift에서도 주목받고 있다. 2026년 4월 DeepSeek v4 지원, Agent 메모리, MCP 연동 등 빠른 업데이트 주기가 커뮤니티의 관심을 지속적으로 유지시키고 있다. 엔터프라이즈 RAG 수요가 급증하는 가운데, 단순 문서 검색을 넘어 Agentic 워크플로우까지 지원한다는 점이 차별화 포인트다.

---

### 실용성 평가
**성숙도**: v0.25.1까지 출시된 안정적인 프로젝트로, Docker Compose 기반 즉시 배포가 가능해 진입 장벽이 낮다. 클라우드 버전(cloud.ragflow.io)도 제공해 로컬 설치 없이 바로 체험할 수 있다.

**주의점**: x86 아키텍처 전용 공식 Docker 이미지를 제공하며, ARM64(Apple Silicon 등)는 직접 빌드가 필요하다. 코드 실행 샌드박스 기능 사용 시 gVisor 설치가 추가로 요구된다. RAM 16GB 이상의 서버 환경이 전제되므로 개인 개발 환경에서는 다소 무거울 수 있다.

---

## 3. [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

> Real-time global intelligence dashboard. AI-powered news aggregation, geopolitical monitoring, and infrastructure tracking in a unified situational awareness interface

- **Stars**: 53,651
- **Language**: TypeScript
- **Topics**: ai, dashboard, geopolitics, monitoring, news, opensource, osint, palantir, situation
- **License**: NOASSERTION

### 한줄 요약
AI 기반 뉴스 집계와 지정학적 모니터링, 인프라 추적을 하나의 상황 인식 인터페이스로 통합한 실시간 글로벌 인텔리전스 대시보드.

---

### 주요 기능
- **500개 이상의 큐레이션 뉴스 피드**: 15개 카테고리를 AI가 요약·합성하여 브리핑 제공
- **듀얼 맵 엔진**: globe.gl 기반 3D 지구본과 deck.gl 기반 WebGL 평면 지도를 45개 데이터 레이어와 함께 제공
- **교차 스트림 상관 분석**: 군사·경제·재난·에스컬레이션 신호를 통합 분석하는 Country Intelligence Index (12개 신호 카테고리)
- **Finance Radar**: 92개 증권거래소, 원자재, 암호화폐, 7신호 복합 시장 지수 실시간 추적
- **로컬 AI 지원**: Ollama를 통해 API 키 없이 모든 기능을 로컬에서 실행 가능
- **네이티브 데스크탑 앱**: Tauri 2(Rust) 기반으로 macOS, Windows, Linux 전 플랫폼 지원

---

### 사용 시나리오
- **OSINT 분석가·연구자**: 지정학적 리스크, 군사 동향, 사이버 위협을 단일 화면에서 추적
- **금융 투자자**: 92개 거래소와 원자재·암호화폐 데이터를 지정학 이벤트와 연계하여 시장 신호 포착
- **언론인·정책 연구자**: 21개 언어 네이티브 피드와 RTL 지원으로 글로벌 이슈 모니터링
- **개인 사용자**: 별도 API 키 없이 `npm run dev` 한 줄로 로컬 구동 가능 (기본 기능 무료)

---

### 기술 스택
| 분류 | 기술 |
|---|---|
| 프론트엔드 | Vanilla TypeScript, Vite, globe.gl + Three.js, deck.gl + MapLibre GL |
| 데스크탑 | Tauri 2 (Rust) + Node.js 사이드카 |
| AI/ML | Ollama / Groq / OpenRouter, Transformers.js (브라우저 사이드) |
| API | Protocol Buffers (92개 proto, 22개 서비스) |
| 배포 | Vercel Edge Functions (60개 이상), Railway, PWA |
| 캐싱 | Redis (Upstash), 3계층 캐시, CDN, Service Worker |

바닐라 TypeScript 기반으로 프레임워크 의존성을 최소화한 점이 특징이며, 단일 코드베이스에서 world·tech·finance·commodity·happy 5가지 사이트 변형을 빌드한다.

---

### 주목 이유
2026년 5월 기준 **53,651 Stars**를 기록하며 GitHub 급상승 차트에 등장한 프로젝트다. "오픈소스 Palantir"라는 포지셔닝이 화제를 모았으며, OSINT(공개출처정보)와 AI 분석의 결합이 지정학적 불확실성이 높아진 시대의 수요와 맞아떨어졌다. 로컬 AI(Ollama) 지원으로 프라이버시 우려 없이 민감한 정보를 분석할 수 있다는 점도 주목받는 이유다. 65개 이상의 외부 데이터 소스를 통합한 규모 역시 개인 개발 프로젝트로는 이례적이다.

---

### 실용성 평가
**즉시 사용 가능**: `git clone` 후 `npm install && npm run dev`만으로 기본 구동이 된다. 웹 앱(worldmonitor.app)도 별도 설치 없이 바로 접근 가능하다.

**성숙도**: 활발히 개발 중이며 최근 커밋이 지속적으로 이루어지고 있다. Vercel·Docker·정적 배포 등 다양한 배포 옵션을 제공해 자체 호스팅도 수월하다.

**주의점**: 라이선스가 **AGPL-3.0**으로, 상업적 사용(SaaS, 리브랜딩 포함)은 별도 상업 라이선스가 필요하다. 보안 연구자가 IPC 커맨드 노출, renderer-to-sidecar 신뢰 경계, fetch 패치 크리덴셜 인젝션 등 3건의 보안 이슈를 이미 제보했으므로, 민감한 환경에서의 배포 시 보안 정책(SECURITY.md)을 반드시 검토해야 한다.

---

## 4. [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)

> A curated list of awesome Claude Skills, resources, and tools for customizing Claude AI workflows

- **Stars**: 58,343
- **Language**: Python
- **Topics**: agent-skills, ai-agents, antigravity, automation, claude, claude-code, codex, composio, cursor, developer-tools, gemini-cli, mcp, openai-codex, rube, saas, skill, workflow-automation

## ComposioHQ/awesome-claude-skills 분석 리포트

---

### 한줄 요약
Claude AI의 기능을 확장하는 1,000개 이상의 프로덕션 레디 Skill과 플러그인을 카테고리별로 정리한 curated 컬렉션.

---

### 주요 기능
- **Claude Skills 표준 포맷 제공**: `SKILL.md` + YAML frontmatter로 구성된 재사용 가능한 인스트럭션 패키지 체계를 소개하며, 세션 시작 시 약 100 토큰의 경량 로드 후 필요 시에만 전체 내용(최대 5,000 토큰)을 로드하는 점진적 로딩 방식 적용
- **78개 SaaS 앱 자동화**: Composio 기반의 Rube MCP를 통해 Slack, GitHub, Notion, Salesforce, Stripe 등 주요 서비스와 연동하는 워크플로 Skill 제공
- **크로스 플랫폼 호환**: Claude.ai, Claude Code, Claude API 뿐 아니라 OpenAI Codex, Cursor, Gemini CLI, Windsurf 등 주요 AI 에이전트 플랫폼 전체를 지원
- **도메인별 전문 Skill**: 문서 처리, 보안 포렌식, 데이터 분석, 비즈니스 마케팅, 크리에이티브 미디어 등 9개 카테고리에 걸쳐 세분화된 전문 Skill 수록
- **connect-apps 플러그인**: 단일 설치로 500개 이상 앱과 Claude를 연결, 이메일 발송·이슈 생성·Slack 메시지 전송 등 실제 액션 수행 가능

---

### 사용 시나리오
- **개발자**: TDD, Git 워크트리 관리, Playwright 테스트 자동화, MCP 서버 빌드 등 개발 워크플로를 Claude에 위임
- **비즈니스 팀**: HubSpot·Salesforce·Jira 등 CRM·PM 툴과 Claude를 연결해 리포트 작성, 리드 리서치, 내부 커뮤니케이션 자동화
- **콘텐츠 크리에이터**: YouTube 트랜스크립트 요약, Twitter 알고리즘 최적화, EPUB 변환, 이미지 생성 등 미디어 작업 자동화
- **보안 담당자**: 디지털 포렌식, Sigma 룰 기반 위협 탐지, 메타데이터 추출 등 보안 분석 업무에 활용
- **1인 개발자·스타트업**: solo-skills(영어·중국어 이중 언어), Brand Build Skills(59종) 등으로 브랜딩·마케팅·런칭 전 과정을 처리

---

### 기술 스택
- **주 언어**: Python (레포 분류 기준), 개별 Skill은 Markdown(SKILL.md) + YAML 프론트매터로 작성
- **핵심 의존성**: Composio MCP 플랫폼(Rube), Anthropic Claude API, Playwright(웹 자동화), Playwright·ffuf·PostgreSQL 등 외부 툴 연동
- **아키텍처 특징**: Skills는 MCP 서버나 툴이 아닌 별도의 계층(워크플로 레이어)으로, MCP(연결) → 툴(액션) → Skills(행동 패턴) 3계층 구조로 동작. Anthropic이 2025년 10월 포맷 도입 후 12월 오픈 스탠다드로 공개

---

### 주목 이유
2025년 10월 Anthropic이 Skills 포맷을 도입하고 12월 오픈 스탠다드로 공개한 이후, 에이전트 플랫폼 간 호환 가능한 워크플로 패키지 생태계가 빠르게 형성되고 있다. 58,343 Stars라는 압도적인 수치는 "Claude를 특정 도메인 전문가로 즉시 변환"하는 Skills 패러다임이 개발자 커뮤니티에서 폭발적으로 수용되고 있음을 보여준다. MCP와 함께 2025년 AI 에이전트 워크플로 표준화의 핵심 트렌드로 자리잡는 중이며, Cursor·Codex·Gemini CLI 등 경쟁 플랫폼이 동일 Skills 포맷을 지원하기 시작한 점도 생태계 확장의 신호다.

---

### 실용성 평가
**즉시 활용 가능성: 높음.** 개별 Skill은 폴더 하나를 `~/.config/claude-code/skills/`에 복사하는 것만으로 사용 가능하며 별도 설정이 거의 없다. 다만 Composio 기반 SaaS 자동화 Skill은 별도 API 키(무료 플랜 제공)가 필요하고, 78개 앱 연동의 실제 안정성은 각 Skill마다 상이할 수 있다. 성숙도 측면에서 공식 Anthropic Skills(docx, pdf, xlsx 등)는 검증된 품질이나, 커뮤니티 기여 Skill은 품질 편차가 있으므로 별도 검토가 필요하다. Apache 2.0 라이선스로 상업적 활용도 자유롭다.

---

## 5. [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling)

> 🕷️ An adaptive Web Scraping framework that handles everything from a single request to a full-scale crawl!

- **Stars**: 46,250
- **Language**: Python
- **Topics**: ai, ai-scraping, automation, crawler, crawling, crawling-python, data, data-extraction, mcp, mcp-server, playwright, python, scraping, selectors, stealth, web-scraper, web-scraping, web-scraping-python, webscraping, xpath
- **License**: BSD-3-Clause

### 한줄 요약
Scrapling은 단순 HTTP 요청부터 대규모 크롤링까지 모든 웹 스크래핑 시나리오를 커버하는 적응형 Python 프레임워크로, 안티봇 우회와 웹사이트 구조 변경에 자동 적응하는 기능을 내장하고 있다.

---

### 주요 기능
- **적응형 요소 추적**: 웹사이트 디자인이 변경되어도 CSS/XPath 셀렉터로 저장된 요소를 유사도 알고리즘으로 자동 재탐색 (`adaptive=True` 옵션)
- **멀티레이어 Fetcher**: 일반 HTTP(`Fetcher`), 브라우저 자동화(`DynamicFetcher`), Cloudflare Turnstile 우회 특화(`StealthyFetcher`) 세 가지 계층 제공
- **Scrapy 호환 Spider 프레임워크**: 동시성 제어, 멀티 세션, Pause/Resume 체크포인트, 스트리밍 출력 지원
- **내장 MCP 서버**: Claude/Cursor 등 AI 도구와 직접 연동 가능한 MCP 서버로, 토큰 사용량을 최소화하면서 웹 데이터 추출
- **CLI 및 대화형 Shell**: 코드 없이 터미널에서 URL 스크래핑, Markdown/HTML/TXT 출력, curl → Scrapling 변환 지원

---

### 사용 시나리오
- **가격 모니터링**: 쇼핑몰 레이아웃이 수시로 바뀌는 환경에서 `auto_save=True`로 요소를 등록해두고, 변경 후 `adaptive=True`로 자동 재탐색
- **Cloudflare 보호 사이트 수집**: `StealthyFetcher`와 `solve_cloudflare=True`로 별도 CAPTCHA 솔버 없이 접근
- **AI 에이전트 웹 검색**: MCP 서버를 Claude Desktop에 연결해 자연어 명령으로 타깃 데이터만 추출, 토큰 낭비 없이 LLM에 전달
- **대규모 뉴스/리서치 크롤링**: Spider + 동시 요청 수 제어 + Pause/Resume으로 장시간 크롤링 안정적 운영

---

### 기술 스택
- **언어**: Python 3.10+
- **파싱 엔진**: lxml 기반, Parsel/Scrapy 호환 셀렉터 API
- **브라우저 자동화**: Playwright (Chromium / Google Chrome)
- **HTTP 레이어**: TLS 핑거프린트 스푸핑, HTTP/3 지원
- **비동기**: 전체 fetcher/spider에 asyncio 완전 지원
- **직렬화**: 표준 라이브러리 대비 10× 빠른 JSON 직렬화
- **타입 안전성**: PyRight + MyPy 전체 커버리지, Docker 공식 이미지 제공
- **확장**: `[fetchers]`, `[ai]`, `[shell]`, `[all]` 선택적 설치

---

### 주목 이유
**46,250 stars**로 2025년 기준 Python 스크래핑 생태계에서 가장 빠르게 성장 중인 프로젝트 중 하나다. 주목받는 핵심 배경은 두 가지다. 첫째, **MCP 서버 내장**으로 AI 에이전트 워크플로우와 네이티브 연동이 가능해져, LLM이 웹 데이터를 직접 소비하는 트렌드에 정확히 부합한다. 둘째, Cloudflare Turnstile·Interstitial을 추가 서비스 없이 기본 우회한다는 점이 실무 스크래퍼들 사이에서 입소문을 탔다. TikHub, SerpApi 등 데이터 인프라 기업들이 공식 스폰서로 참여하며 프로젝트의 지속성도 뒷받침하고 있다.

---

### 실용성 평가
**즉시 투입 가능한 성숙도**를 갖추고 있다. 테스트 커버리지 92%, 전체 타입 힌트, GitHub Actions CI, Docker 공식 이미지, ReadTheDocs 문서, BSD-3-Clause 라이선스 등 프로덕션 요건을 대부분 충족한다. 파서 성능 벤치마크에서 BeautifulSoup4(lxml) 대비 약 **784×** 빠른 수치를 기록했다.

주의할 점은 `[fetchers]` 설치 시 Playwright 브라우저 바이너리를 함께 내려받아야 하므로 초기 환경 구성에 디스크 용량과 시간이 든다. 또한 안티봇 우회 기능은 대상 사이트 이용약관 준수 여부를 사용자가 직접 판단해야 한다.

---
