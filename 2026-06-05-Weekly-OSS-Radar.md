# Weekly OSS Radar - 2026-06-05

> Auto-generated on 2026-06-05 05:02 KST

---

## 1. [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)

> Turn any PDF or image document into structured data for your AI. A powerful, lightweight OCR toolkit that bridges the gap between images/PDFs and LLMs. Supports 100+ languages.

- **Stars**: 79,761
- **Language**: Python
- **Topics**: ai4science, chineseocr, document-parsing, document-translation, kie, ocr, paddleocr-vl, pdf-extractor-rag, pdf-parser, pdf2markdown, pp-ocr, pp-structure, rag
- **License**: Apache-2.0

### 한줄 요약
PaddleOCR는 PDF와 이미지 문서를 OCR, 문서 파싱, 구조화 변환을 통해 JSON/Markdown 형태의 LLM-ready 데이터로 바꾸는 Python 기반 Document AI toolkit입니다.

### 주요 기능
- **PaddleOCR-VL-1.6** 기반 문서 파싱: 0.9B 경량 VLM으로 OmniDocBench v1.6에서 **96.3%+ 정확도** 달성
- **PP-StructureV3**: 복잡한 PDF/이미지를 Markdown 또는 JSON으로 변환하고, 표 셀·텍스트 좌표 등 세밀한 구조 정보 제공
- **PP-OCRv5**: 중국어, 영어, 일본어, 한국어 등 **100+ languages** 지원, 이전 버전 대비 **13% 정확도 향상**
- 자연 장면 OCR: 신분증, 거리 이미지, 책, 산업 부품 등 다양한 환경의 텍스트 인식
- NVIDIA GPU, Intel CPU, Kunlunxin XPU, NPU 등 여러 하드웨어 백엔드와 ONNX Runtime, TensorRT, OpenVINO 가속 지원

### 사용 시나리오
기업 문서, 스캔 PDF, 이미지 기반 보고서, 표·수식·차트가 포함된 자료를 RAG나 Agentic application에 넣기 전 구조화할 때 유용합니다. Dify, RAGFlow, Cherry Studio, Pathway 같은 LLM 생태계 프로젝트에서 문서 이해 엔진으로 활용할 수 있으며, 대량 문서의 Markdown 변환, OCR 검색 인덱싱, 데이터셋 구축, 브라우저 OCR, 로컬/서버 배포에 적합합니다.

### 기술 스택
주 언어는 **Python**이며 PaddlePaddle 생태계를 기반으로 합니다. 핵심 구성은 PP-OCRv5, PP-StructureV3, PaddleOCR-VL 계열이며, Paddle static graph/dynamic graph, Transformers backend, ONNX Runtime, TensorRT, OpenVINO 등을 지원합니다. Python **3.8~3.12**, Linux/Windows/macOS, CPU/GPU/XPU/NPU 환경에서 동작합니다.

### 주목 이유
현재 GitHub Stars가 **79,761**개에 달하고, **6k+ repositories**에서 사용 중입니다. 2026.05.28 릴리스된 **PaddleOCR 3.6.0**에서 PaddleOCR-VL-1.6이 공개되며 문서 파싱 정확도와 표·수식·차트·고문서 인식 성능을 크게 끌어올렸습니다. RAG와 LLM agent가 비정형 문서를 다뤄야 하는 수요가 커지는 흐름과 정확히 맞물립니다.

### 실용성 평가
Apache-2.0 라이선스, 풍부한 문서, 온라인 체험, 로컬 배포, C++/C#/Java 연동, 서비스형 배포까지 제공해 즉시 도입 가능성이 높습니다. 다만 기능 범위가 넓어 OCR만 쓸지, PP-StructureV3나 PaddleOCR-VL까지 쓸지에 따라 의존성과 하드웨어 요구가 달라집니다. 프로덕션에서는 대상 문서 유형별 벤치마크와 지연 시간, 메모리 사용량 검증이 필요합니다.

---

## 2. [apache/doris](https://github.com/apache/doris)

> Apache Doris is an easy-to-use, high performance and unified analytics database.

- **Stars**: 15,432
- **Language**: Java
- **Topics**: agent, ai, bigquery, database, dbt, delta-lake, elt, hudi, iceberg, lakehouse, olap, paimon, query-engine, real-time, redshift, snowflake, spark, sql
- **License**: Apache-2.0

### 한줄 요약
Apache Doris는 MPP 아키텍처 기반의 고성능 실시간 분석 데이터베이스로, 대규모 데이터에서도 sub-second 응답을 목표로 하는 통합 OLAP·Lakehouse 분석 엔진입니다.

### 주요 기능
- MySQL protocol 및 standard SQL 호환으로 기존 BI 도구와 쉽게 연동
- FE/BE 2종 프로세스 기반의 단순한 storage-compute integrated architecture
- columnar storage, vectorized query engine, Pipeline execution engine 기반 고성능 쿼리 처리
- Hive, Iceberg, Hudi, MySQL, Elasticsearch 등에 대한 federated query 지원
- Spark-Doris-Connector, Flink-Doris-Connector, DBT Doris Adapter 등 풍부한 생태계 제공

### 사용 시나리오
Apache Doris는 실시간 리포팅, ad-hoc query, 사용자 행동 분석, AB test platform, 로그·이벤트 분석, 주문 분석, user profiling 같은 대규모 분석 업무에 적합합니다. 특히 데이터가 Apache Hive, Iceberg, Hudi 같은 lakehouse에 흩어져 있거나, Kafka/MySQL Binlog 기반 실시간 ingest가 필요한 환경에서 분석 계층을 단순화하는 용도로 쓸 수 있습니다.

### 기술 스택
주 언어는 Java이며, Backend 영역에는 C++ 기반 컴포넌트와 별도 coding specification이 존재합니다. 핵심 구조는 Frontend(FE)와 Backend(BE)로 나뉘며, FE는 query parsing/planning, metadata management, node management를 담당하고 BE는 data storage와 query execution을 수행합니다. query engine은 MPP, SIMD 친화적 vectorized execution, CBO/RBO/HBO optimizer, runtime filter, materialized view, BloomFilter/Inverted Index 등을 활용합니다.

### 주목 이유
apache/doris는 GitHub Stars 15,432개를 보유한 Apache Top-Level Project이며, 2022년 6월 Apache incubator를 졸업했습니다. AI, lakehouse, real-time analytics, query-engine, dbt, Iceberg, Hudi, Paimon 등 최근 데이터 인프라 트렌드와 직접 맞닿아 있고, 중국 상위 인터넷 기업 다수와 전 세계 수천 개 회사의 production 환경에서 사용된다는 점이 신뢰도를 높입니다.

### 실용성 평가
즉시 도입 가능한 성숙한 분석 DB에 가깝습니다. MySQL 호환, 표준 SQL, BI 도구 연동, Spark/Flink/DBT 생태계가 강점이며, 수백 대 머신과 tens of petabytes 규모까지 확장 가능하다고 설명됩니다. 다만 분산 DB 운영 경험, FE/BE 클러스터 설계, 라이선스 비호환 third-party dependency 기능 비활성화 여부는 도입 전에 검토해야 합니다.

---

## 3. [cheahjs/free-llm-api-resources](https://github.com/cheahjs/free-llm-api-resources)

> A list of free LLM inference resources accessible via API.

- **Stars**: 22,798
- **Language**: Python
- **Topics**: ai, claude, gemini, llama, llm, openai

### 한줄 요약
free-llm-api-resources는 API로 접근 가능한 무료 LLM 추론 서비스와 trial credits 제공처를 한곳에 정리한 리소스 목록입니다.

### 주요 기능
- OpenRouter, Google AI Studio, NVIDIA NIM, Mistral, Groq, Cohere, GitHub Models, Cloudflare Workers AI 등 무료 LLM API 제공처 정리
- 각 provider별 요청 제한, 토큰 제한, 일일 quota, 인증 조건을 비교 가능하게 제공
- trial credits 제공 서비스(Fireworks $1, Baseten $30, AI21 $10, Modal $5/month 등) 별도 분류
- 지원 모델 목록을 provider별로 정리해 Llama, Gemini, Gemma, Qwen, DeepSeek, GPT 계열 모델 탐색 지원
- README가 `src/pull_available_models.py`로 생성되는 구조라 모델 목록 자동 갱신 가능성이 있음

### 사용 시나리오
LLM 기반 앱을 개발하면서 유료 API 비용을 줄이고 싶은 개인 개발자, 스타트업, 연구자가 빠르게 무료 추론 API 후보를 비교할 때 유용합니다. 예를 들어 프로토타입 단계에서 OpenRouter의 free 모델, Google AI Studio의 Gemini/Gemma quota, Groq의 고속 inference, Cloudflare Workers AI의 10,000 neurons/day free allocation 등을 비교해 실험 비용을 낮출 수 있습니다.

### 기술 스택
레포지토리 언어는 Python이며, README 상단에 따르면 문서는 직접 편집하는 방식이 아니라 `src/pull_available_models.py`로 생성됩니다. 본질적으로 라이브러리나 서비스가 아니라 curated dataset 성격의 문서형 프로젝트입니다. 토픽은 ai, claude, gemini, llama, llm, openai이며, 라이선스 정보는 README 기준 명시되어 있지 않습니다.

### 주목 이유
Stars가 22,798개에 달할 만큼 LLM API 비용과 무료 quota 정보에 대한 수요가 큽니다. 최근 AI 개발 흐름은 단일 provider 종속보다 OpenRouter, Vercel AI Gateway, GitHub Models 같은 gateway와 다양한 open model을 조합하는 방향으로 이동하고 있습니다. 이 레포는 Gemini, Llama, Qwen, DeepSeek, GPT OSS 등 여러 모델 접근 경로와 제한 수치를 한 화면에서 비교하게 해주기 때문에 개발자 커뮤니티에서 저장 가치가 높습니다.

### 실용성 평가
즉시 활용성은 높습니다. API 키 발급 전 provider별 무료 한도와 제약을 빠르게 파악할 수 있고, phone number verification, data training opt-in, token/request 제한 같은 실무상 중요한 조건도 포함합니다. 다만 무료 정책은 자주 바뀌므로 실제 사용 전 각 provider 공식 문서를 재확인해야 합니다. 또한 “무료 리소스 남용 금지”를 명시하고 있어, production 트래픽보다는 테스트·프로토타입·학습 용도에 적합합니다.

---

## 4. [Kilo-Org/kilocode](https://github.com/Kilo-Org/kilocode)

> Kilo is the all-in-one agentic engineering platform. Build, ship, and iterate faster with the most popular open source coding agent.

- **Stars**: 19,825
- **Language**: TypeScript
- **Topics**: ai, ai-age, ai-coding, ai-developer-tools, chatgpt, claude, cli, gemini, jetbrains, sonnet, vscode, vscode-extension
- **License**: MIT

### 한줄 요약
Kilo Code는 VS Code, JetBrains, CLI, Slack, Cloud에서 동작하는 오픈소스 agentic engineering 플랫폼이자 AI 코딩 에이전트입니다.

### 주요 기능
- 자연어 지시로 코드 생성, 수정, 리팩터링 수행
- Inline Autocomplete로 작성 중인 코드에 AI 기반 자동완성 제공
- 터미널 명령 실행, 브라우저 자동화, 반복 개발 작업 자동화
- Architect, Coder, Debugger 등 Multi Mode와 사용자 정의 모드 지원
- MCP Server Marketplace를 통해 에이전트 기능 확장

### 사용 시나리오
Kilo Code는 일상적인 개발 워크플로에 AI 에이전트를 붙이고 싶은 팀이나 개인 개발자에게 적합합니다. VS Code 확장으로 설치해 기능 구현, 테스트 실패 수정, 리팩터링을 맡길 수 있고, CLI에서는 `npm install -g @kilocode/cli` 후 프로젝트 디렉터리에서 `kilo`를 실행해 작업을 시작할 수 있습니다. CI/CD에서는 `kilo run --auto "run tests and fix any failures"`처럼 완전 자율 모드로 테스트 수정 작업을 자동화할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며, VS Code extension, JetBrains plugin, CLI, Slack, Cloud를 포괄하는 다중 클라이언트 구조를 지향합니다. CLI는 `@kilocode/cli` npm 패키지로 배포되고, Kilo CLI는 OpenCode의 fork를 기반으로 Kilo agentic engineering platform에 맞게 확장되었습니다. 라이선스는 MIT입니다.

### 주목 이유
이 레포지토리는 Stars 19,825개를 기록한 대형 오픈소스 AI 코딩 에이전트 프로젝트입니다. README 기준 500+ models를 하나의 에이전트에서 사용할 수 있고, GPT-5.5, Claude Opus 4.7, Claude Sonnet 4.6, Gemini 3.1 Pro Preview 등 최신 모델 접근을 강조합니다. ai-coding, developer-tools, MCP, CLI, IDE 확장 흐름이 겹치며, “API keys optional”과 provider rate 기준 투명 가격 정책도 진입 장벽을 낮춥니다.

### 실용성 평가
VS Code Marketplace, npm CLI, GitHub Releases 바이너리까지 제공되어 즉시 사용 가능성이 높습니다. 다만 `--auto`는 권한 프롬프트 없이 모든 작업을 실행하므로 신뢰된 CI/CD 환경에서만 써야 합니다. 모델·가격·플랫폼 의존성이 큰 도구인 만큼 실제 도입 전 권한 범위, 코드 변경 검토 방식, 팀 보안 정책을 함께 점검하는 것이 좋습니다.

---

## 5. [charmbracelet/crush](https://github.com/charmbracelet/crush)

> Glamourous agentic coding for all 💘

- **Stars**: 25,004
- **Language**: Go
- **Topics**: agentic-ai, ai, llms, ravishing
- **License**: NOASSERTION

### 한줄 요약
Crush는 터미널 안에서 여러 LLM과 개발 도구를 연결해 코드 이해, 수정, 세션 관리까지 지원하는 Go 기반 agentic coding 도구입니다.

### 주요 기능
- OpenAI, Anthropic, Groq, OpenRouter, Vercel AI Gateway 등 다양한 LLM provider 지원
- 세션 중간에 LLM을 바꿔도 기존 context를 유지하는 Multi-Model 워크플로
- 프로젝트별 여러 작업 세션과 context를 유지하는 session-based 구조
- LSP 연동으로 Go, TypeScript, Nix 등 코드베이스 맥락을 더 정확히 반영
- MCP 지원: `stdio`, `http`, `sse` transport로 외부 도구와 기능 확장

### 사용 시나리오
Crush는 터미널 중심으로 개발하는 사용자가 AI coding assistant를 IDE 밖에서도 쓰고 싶을 때 적합합니다. 예를 들어 기존 shell workflow를 유지하면서 코드 탐색, 리팩터링, 설정 파일 작성, provider 전환, MCP 기반 도구 호출을 한 세션 안에서 처리할 수 있습니다. macOS, Linux, Windows PowerShell/WSL, Android, FreeBSD, OpenBSD, NetBSD까지 지원해 다양한 개발 환경에서 동일한 방식으로 사용할 수 있습니다.

### 기술 스택
주 언어는 Go이며, Charm ecosystem 위에 구축되었습니다. README 기준 Charm 생태계는 25k+ applications에서 쓰이고 있다고 설명합니다. 설정은 `.crush.json`, `crush.json`, `$HOME/.config/crush/crush.json` 우선순위로 관리되며, LSP, MCP, custom OpenAI-compatible/Anthropic-compatible provider, local model인 Ollama와 LM Studio까지 JSON 설정으로 확장합니다.

### 주목 이유
agentic-ai와 AI coding tool 경쟁이 치열해지는 가운데, Crush는 “터미널 네이티브”, “provider 선택권”, “MCP/LSP 확장성”을 동시에 내세웁니다. Stars 25004개로 이미 높은 관심을 받고 있으며, Homebrew, NPM, Arch, Nix, FreeBSD, Winget, Scoop, Debian/Ubuntu, Fedora/RHEL 등 설치 경로가 폭넓어 진입 장벽도 낮습니다.

### 실용성 평가
즉시 사용 가능성은 높습니다. API key를 넣으면 바로 시작할 수 있고, `go install github.com/charmbracelet/crush@latest`도 지원합니다. 다만 라이선스 표기는 메타데이터상 NOASSERTION이고 README에는 FSL-1.1-MIT가 명시되어 있어 조직 도입 전 LICENSE.md 확인이 필요합니다. 또한 `crush.json`의 `$(...)` expansion은 로드 시 shell 권한으로 실행되므로, 신뢰하지 않는 프로젝트에서는 설정 파일 검토가 필수입니다.

---
