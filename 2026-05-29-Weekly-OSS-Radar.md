# Weekly OSS Radar - 2026-05-29

> Auto-generated on 2026-05-29 05:02 KST

---

## 1. [microsoft/markitdown](https://github.com/microsoft/markitdown)

> Python tool for converting files and office documents to Markdown.

- **Stars**: 127,496
- **Language**: Python
- **Topics**: autogen, autogen-extension, langchain, markdown, microsoft-office, openai, pdf
- **License**: MIT

### 한줄 요약
MarkItDown은 PDF, Office 문서, 이미지, 오디오, HTML 등 다양한 파일을 LLM 친화적인 Markdown으로 변환하는 Microsoft의 Python 도구입니다.

### 주요 기능
- PDF, PowerPoint, Word, Excel, HTML, CSV, JSON, XML, EPub, ZIP, YouTube URL 등 폭넓은 입력 형식 지원
- 제목, 목록, 표, 링크 같은 문서 구조를 Markdown으로 보존
- CLI, Python API, Docker 실행 방식을 모두 제공
- `markitdown-ocr` 플러그인과 `llm_client` 연동으로 이미지 기반 OCR 및 설명 생성 가능
- Azure Document Intelligence, Azure Content Understanding 연동으로 고품질 문서·멀티모달 추출 지원

### 사용 시나리오
기업 내부 문서, 논문 PDF, 회의 자료, Excel 리포트, YouTube transcript 등을 RAG, 검색 인덱싱, LLM 분석 파이프라인에 넣기 전 Markdown 텍스트로 표준화할 때 유용합니다. 예를 들어 `markitdown report.pdf > report.md`처럼 CLI에서 바로 변환하거나, Python 코드에서 `MarkItDown().convert("test.xlsx")`로 자동 처리 파이프라인에 넣을 수 있습니다.

### 기술 스택
주요 언어는 Python이며 Python 3.10 이상이 필요합니다. 패키지는 PyPI에서 `pip install 'markitdown[all]'`로 설치할 수 있고, 필요한 형식만 `[pdf, docx, pptx]`처럼 선택 설치할 수도 있습니다. OpenAI 호환 `llm_client`, Azure Document Intelligence, Azure Content Understanding, Docker, 플러그인 구조를 지원합니다. 라이선스는 MIT입니다.

### 주목 이유
127,496 stars를 기록한 대형 오픈소스 프로젝트로, LLM과 RAG 활용이 확산되면서 “문서를 모델이 잘 읽는 Markdown으로 바꾸는” 전처리 수요와 정확히 맞물립니다. 특히 Microsoft AutoGen Team이 만들었고 `openai`, `langchain`, `microsoft-office`, `pdf` 같은 토픽을 갖고 있어 AI 애플리케이션 개발자에게 직접적인 실용성이 큽니다.

### 실용성 평가
즉시 사용 가능성이 높습니다. CLI, Python API, Docker가 모두 준비되어 있고 지원 포맷도 넓습니다. 다만 출력은 사람이 보는 고충실도 변환보다 LLM·텍스트 분석용에 초점이 있습니다. 또한 `convert()`는 로컬 파일과 원격 URI를 다룰 수 있어, 서버 환경에서는 입력 검증, URI 제한, `convert_local()`·`convert_stream()` 같은 좁은 API 사용이 중요합니다. Azure 기반 변환은 품질이 높지만 호출마다 과금될 수 있습니다.

---

## 2. [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)

> 🚀🤖 Crawl4AI: Open-source LLM Friendly Web Crawler & Scraper. Don't be shy, join here: https://discord.gg/jP8KfhDhyN

- **Stars**: 66,872
- **Language**: Python
- **License**: Apache-2.0

### 한줄 요약
Crawl4AI는 웹 페이지를 RAG, AI agent, 데이터 파이프라인에 바로 넣을 수 있는 깔끔한 Markdown·구조화 데이터로 변환하는 Python 기반 오픈소스 웹 크롤러·스크래퍼입니다.

### 주요 기능
- Playwright 기반 비동기 크롤링으로 동적 JavaScript 페이지, iframe, lazy loading, infinite scroll 콘텐츠 수집
- LLM ready Markdown 생성, BM25·Pruning 기반 노이즈 제거, 링크 citation 변환 지원
- CSS/XPath schema, LLMExtractionStrategy, table extraction을 통한 JSON·테이블 구조화 추출
- 세션, 쿠키, proxy, user script, browser profile, stealth mode 등 브라우저 제어 기능 제공
- Docker/FastAPI 서버, monitoring dashboard, playground, MCP integration 등 self-hosting 지원

### 사용 시나리오
검색 증강 생성(RAG)용 문서 수집, AI agent의 웹 탐색 도구, 경쟁사·가격·제품 정보 스크래핑, 문서 사이트 색인화, 뉴스·블로그 모니터링에 적합합니다. `crwl https://... -o markdown` 같은 CLI부터 `AsyncWebCrawler`를 쓰는 Python 코드, Docker API 서버까지 제공해 개인 자동화와 팀 단위 데이터 파이프라인 모두에 적용할 수 있습니다.

### 기술 스택
주 언어는 Python이며 Apache-2.0 라이선스입니다. 핵심 런타임은 Playwright 기반 async browser pool이고, Docker 배포판은 FastAPI 서버와 browser pooling, JWT 인증, monitoring API를 포함합니다. LLM 추출은 `LLMConfig`, schema 기반 Pydantic 모델, open-source/proprietary LLM provider 연동을 지원하며, 설치는 `pip install -U crawl4ai`와 `crawl4ai-setup`으로 시작합니다.

### 주목 이유
GitHub Stars가 66,872개에 달하고 README 기준 50K+ star 커뮤니티가 검증한 “LLM friendly crawler”입니다. 최신 v0.8.6은 `litellm` PyPI supply chain compromise 대응을 위해 `unclecode-litellm`으로 교체한 security hotfix이며, v0.8.5에서는 anti-bot detection, Shadow DOM flattening, deep crawl cancellation, 60+ bug fixes가 추가됐습니다. v0.8.0의 `prefetch=True`는 URL discovery를 5-10x 빠르게 만든다고 설명되어 AI 데이터 수집 트렌드와 잘 맞습니다.

### 실용성 평가
즉시 사용성은 높습니다. pip, CLI, Docker, Colab, 문서 사이트가 모두 제공되고 예제도 풍부합니다. 다만 브라우저 자동화 특성상 대상 사이트 약관, CAPTCHA, proxy 비용, 리소스 사용량을 고려해야 합니다. v0.x 단계라 API 변경 가능성은 있지만, 보안 패치와 운영 기능이 빠르게 반영되고 있어 실험용을 넘어 production self-hosting 후보로도 검토할 만합니다.

---

## 3. [The-Art-of-Hacking/h4cker](https://github.com/The-Art-of-Hacking/h4cker)

> This repository is maintained by Omar Santos (@santosomar) and includes thousands of resources related to ethical hacking, bug bounties, digital forensics and incident response (DFIR), AI security, vulnerability research, exploit development, reverse engineering, and more. 🔥 Also check: https://hackertraining.org

- **Stars**: 26,580
- **Language**: Jupyter Notebook
- **Topics**: ai, ai-security, artificial-intelligence, awesome-list, awesome-lists, cybersecurity, ethical-hacking, exploit, exploit-development, exploits, hacker, hackers, hacking, hacking-series, penetration-testing, training, vulnerability, vulnerability-assessment, vulnerability-identification, vulnerability-management
- **License**: MIT

### 한줄 요약
The-Art-of-Hacking/h4cker는 윤리적 해킹, DFIR, AI security, 취약점 연구, exploit development, reverse engineering 등을 학습·실습하기 위한 대규모 cybersecurity 리소스 모음입니다.

### 주요 기능
- offensive security, defensive security, application security, cloud/container security 등 보안 도메인별 자료 분류
- AI security, LLM engineering, AI-assisted incident response, AI ethics/privacy/governance 리소스 제공
- Cisco SCOR, CompTIA, ISC2, Kubernetes/CNCF, offensive security 등 자격증 학습 로드맵 정리
- build-your-own-lab 섹션을 통한 개인 보안 실습 환경 및 cyber range 구성 자료 제공
- cheat sheet, 도구 인덱스, 참고 인물·프로젝트 등 training reference 제공

### 사용 시나리오
보안 입문자가 학습 경로를 잡거나, penetration testing·incident response·cloud security 실습 자료를 찾을 때 유용합니다. 버그바운티 참여자, 보안 엔지니어, 자격증 준비생은 특정 도메인 landing page에서 도구, 랩, 스크립트, 참고 문서를 빠르게 찾아 학습 자료로 활용할 수 있습니다.

### 기술 스택
주요 언어는 Jupyter Notebook이며, MIT 라이선스로 공개되어 있습니다. 전통적인 단일 애플리케이션보다는 문서, 링크, 코드, 랩, 스크립트가 계층형 디렉터리로 정리된 awesome-list 및 교육 자료 저장소에 가깝습니다.

### 주목 이유
현재 Stars 26,580개를 보유한 대형 보안 리소스 저장소이며, 토픽도 ai, ai-security, cybersecurity, ethical-hacking, exploit-development, penetration-testing, vulnerability-management 등 최근 수요가 높은 영역을 폭넓게 포함합니다. 특히 AI security와 LLM 관련 보안 자료가 별도 섹션으로 정리되어 있어 최신 보안 트렌드와 잘 맞습니다.

### 실용성 평가
즉시 활용 가능한 참고 자료 저장소로 실용성이 높습니다. 다만 도구 자체라기보다는 큐레이션 리포지토리이므로, 자료의 최신성·정확성은 각 링크와 문서를 개별 확인해야 합니다. 범위가 매우 넓어 처음부터 전부 읽기보다는 목표 도메인과 자격증 섹션을 기준으로 탐색하는 방식이 적합합니다.

---

## 4. [assafelovic/gpt-researcher](https://github.com/assafelovic/gpt-researcher)

> An autonomous agent that conducts deep research on any data using any LLM providers

- **Stars**: 27,372
- **Language**: Python
- **Topics**: agent, ai, automation, deepresearch, llms, mcp, mcp-server, python, research, search, webscraping
- **License**: Apache-2.0

### 한줄 요약
GPT Researcher는 웹과 로컬 문서를 대상으로 여러 LLM provider를 활용해 출처가 포함된 심층 리서치 보고서를 자동 생성하는 Python 기반 autonomous research agent입니다.

### 주요 기능
- 웹 검색과 로컬 문서 기반 리서치 보고서 생성
- 20개 이상 소스를 종합해 편향을 줄인 결론 도출
- planner agent와 execution agent를 분리한 병렬 리서치 구조
- PDF, Word, Markdown 등 다양한 형식으로 보고서 내보내기
- MCP, LangGraph, AG2, LangSmith, Docker, NextJS frontend 지원

### 사용 시나리오
시장 조사, 기술 비교, 투자 리서치, 논문 전 단계의 자료 수집, 사내 지식 문서 분석처럼 최신 정보와 여러 출처 검증이 필요한 작업에 적합합니다. 예를 들어 “Nvidia 주가가 왜 오르는가?” 같은 질문을 넣으면 `GPTResearcher`가 자료를 수집하고 최종 보고서를 작성합니다. PDF, CSV, Excel, Markdown, PowerPoint, Word 문서 기반 로컬 리서치도 가능해 내부 문서 분석에도 활용할 수 있습니다.

### 기술 스택
주 언어는 Python이며, 실행에는 Python 3.11 이상이 필요합니다. FastAPI/Uvicorn 서버, PIP package, Docker Compose, NextJS + Tailwind frontend를 지원합니다. 검색에는 Tavily, 확장 데이터 소스에는 MCP를 사용할 수 있고, multi-agent 구성에는 LangGraph와 AG2가 쓰입니다. Observability는 LangSmith 연동을 제공합니다.

### 주목 이유
GitHub Stars가 27,372개에 달하고, `agent`, `deepresearch`, `llms`, `mcp`, `webscraping` 등 현재 AI agent 생태계의 핵심 토픽을 모두 포함합니다. 특히 Claude Skill 설치(`npx skills add assafelovic/gpt-researcher`), MCP client/server 연계, Gemini 기반 inline image generation, Deep Research 기능처럼 최신 LLM 워크플로 흐름을 빠르게 반영하고 있습니다. Deep Research는 약 5분, `o3-mini` high reasoning 기준 약 $0.4 비용이라는 구체적 운영 수치도 제시합니다.

### 실용성 평가
Apache-2.0 라이선스, PIP 설치(`pip install gpt-researcher`), Docker 실행, frontend 제공까지 갖춰 즉시 실험하기 쉽습니다. 다만 OPENAI_API_KEY, TAVILY_API_KEY 등 외부 API 키가 필요하고, 결과 품질은 검색 소스와 LLM provider에 크게 의존합니다. README에도 experimental application이며 학술 조언이나 논문용 권고가 아니라고 명시되어 있어, 중요한 의사결정에는 출처 검증 절차를 별도로 두는 것이 좋습니다.

---

## 5. [Lum1104/Understand-Anything](https://github.com/Lum1104/Understand-Anything)

> Graphs that teach > graphs that impress. Turn any code into an interactive knowledge graph you can explore, search, and ask questions about. Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more.

- **Stars**: 42,529
- **Language**: TypeScript
- **Topics**: antigravity-skills, business-knowledge, claude-code, claude-skills, codebase-analysis, codex, codex-skills, developer-tools-ai-agent, gemini-cli-skills, karpathy-llm-wiki, knowledge-base, knowledge-graph, memory, opencode-skills, pi-agent, understandcode, vibe-coding
- **License**: MIT

### 한줄 요약
Understand Anything은 대규모 codebase, docs, knowledge base를 분석해 파일·함수·클래스·의존성을 interactive knowledge graph로 시각화하고 질문까지 가능하게 해주는 TypeScript 기반 개발자 도구입니다.

### 주요 기능
- codebase를 스캔해 파일, 함수, 클래스, import/export, call site를 graph node와 edge로 변환
- `/understand-dashboard`로 pan, zoom, search, click 가능한 interactive dashboard 제공
- `/understand-chat`, `/understand-explain`, `/understand-onboard`로 코드 질의응답, 특정 파일 해설, 온보딩 가이드 생성
- `/understand-diff`로 변경사항의 영향 범위를 commit 전 분석
- `/understand-domain`, `/understand-knowledge`로 business logic과 Karpathy-pattern LLM wiki까지 graph화

### 사용 시나리오
새 팀에 합류했거나 200,000줄 규모의 낯선 codebase를 빠르게 파악해야 할 때 유용합니다. 신규 개발자 온보딩, PR 리뷰 전 영향도 확인, 아키텍처 탐색, PM이나 junior developer를 위한 business flow 이해, 내부 문서나 LLM wiki의 지식 구조화에 활용할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며, MIT License로 공개되어 있습니다. 핵심 구조는 Tree-sitter와 LLM을 결합한 hybrid 분석 방식입니다. Tree-sitter는 imports, exports, functions, classes, inheritance 같은 구조 정보를 deterministic하게 추출하고, LLM은 요약, architectural layer, business-domain mapping, guided tour 같은 의미 정보를 생성합니다. `project-scanner`, `file-analyzer`, `architecture-analyzer`, `tour-builder`, `graph-reviewer` 등 5개 agent와 domain/wiki 전용 agent가 multi-agent pipeline을 구성합니다.

### 주목 이유
Stars 42,529개를 기록한 점이 가장 눈에 띕니다. Claude Code, Codex, Cursor, Copilot, Gemini CLI, OpenCode, Trae 등 여러 AI coding platform을 지원해 특정 도구에 종속되지 않는 점도 강점입니다. AI coding agent 사용이 늘면서 “코드를 생성하는 도구”뿐 아니라 “기존 codebase를 이해시키는 도구”에 대한 수요가 커지고 있는데, 이 프로젝트는 그 흐름에 정확히 맞닿아 있습니다.

### 실용성 평가
설치와 사용 흐름은 비교적 명확합니다. Claude Code에서는 plugin marketplace로 설치하고, Codex 등은 `install.sh codex` 같은 one-line installer를 사용할 수 있습니다. graph는 `.understand-anything/knowledge-graph.json`으로 저장되어 팀과 공유 가능하며, incremental update와 post-commit auto-update도 지원합니다. 다만 LLM 기반 의미 분석은 비용·속도·품질 편차가 있을 수 있고, 10 MB 이상 large graph는 git-lfs 관리가 필요합니다. 성숙도는 높아 보이지만, 실제 도입 전에는 사내 코드 보안 정책과 LLM 전송 범위를 확인해야 합니다.

---
