# Weekly OSS Radar - 2026-06-04

> Auto-generated on 2026-06-04 05:03 KST

---

## 1. [zylon-ai/private-gpt](https://github.com/zylon-ai/private-gpt)

> Interact with your documents using the power of GPT, 100% privately, no data leaks

- **Stars**: 57,202
- **Language**: Python
- **Topics**: ai, ai-tools, on-premise
- **License**: Apache-2.0

### 한줄 요약
PrivateGPT는 로컬 LLM 서버 위에 Claude API 호환 애플리케이션 API 계층을 제공해, 문서 기반 RAG·도구 사용·MCP 연동을 100% 사설 환경에서 구현하게 해주는 Python 오픈소스 프로젝트입니다.

### 주요 기능
- OpenAI-compatible inference server(Ollama, llama.cpp, vLLM 등)에 연결해 로컬 AI 앱용 API 제공
- Messages API, streaming, async 처리, token counting 지원
- 파일·artifact ingestion, PDF/document 기반 retrieval, citations, agentic RAG 제공
- web search, web fetch, code execution, custom tools, MCP connectors 지원
- database querying, CSV/tabular analysis, embeddings, workbench UI(`/ui`) 제공

### 사용 시나리오
기업 내부 문서, 코드, 표 데이터, 데이터베이스를 외부 cloud API로 보내지 않고 분석해야 하는 환경에 적합합니다. 예를 들어 Ollama로 `qwen3.5:35b` LLM 약 24GB와 `mxbai-embed-large` embedding 모델 약 670MB를 띄운 뒤, PrivateGPT를 `OPENAI_API_BASE`에 연결하면 내부 문서 검색 챗봇, 로컬 coding agent backend, Claude Desktop/Cowork 또는 Microsoft 365 add-in용 사설 AI 백엔드로 활용할 수 있습니다.

### 기술 스택
주 언어는 Python이며 라이선스는 Apache-2.0입니다. 모델을 직접 실행하지 않고 `/v1/chat/completions`, `/v1/models`를 구현한 OpenAI-compatible 서버에 붙는 구조입니다. macOS는 Homebrew, Linux/Windows는 `uv tool install --python 3.11` 방식 설치를 제시하며, API는 Anthropic/Claude API 모델을 참고합니다.

### 주목 이유
`zylon-ai/private-gpt`는 Stars 57,202개를 보유한 대형 AI 오픈소스입니다. 2023년 “문서와 완전 오프라인으로 대화”하는 proof of concept로 주목받아 50K stars를 넘겼고, 현재는 PrivateGPT 1.0으로 재설계되어 단순 로컬 챗봇이 아니라 production AI application을 위한 API-first 계층으로 포지셔닝을 바꿨습니다. on-premise, private AI, MCP, agentic RAG 수요가 커지는 흐름과 잘 맞습니다.

### 실용성 평가
즉시 실험하기 좋은 완성도를 갖췄고 workbench UI도 있어 데모와 내부 pilot에 유용합니다. 다만 모델 실행 계층은 별도로 준비해야 하며, prompt caching과 OAuth/organizations는 미지원, skills는 basic 수준입니다. 규제 산업의 완전한 운영·거버넌스·감사 요구까지 필요하면 상용 Zylon 영역으로 넘어가야 합니다.

---

## 2. [aquasecurity/trivy](https://github.com/aquasecurity/trivy)

> Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more

- **Stars**: 35,338
- **Language**: Go
- **Topics**: containers, devsecops, docker, go, golang, hacktoberfest, iac, infrastructure-as-code, kubernetes, misconfiguration, security, security-tools, vulnerability, vulnerability-detection, vulnerability-scanners
- **License**: Apache-2.0

### 한줄 요약
Trivy는 컨테이너, Kubernetes, Git Repository, Filesystem, VM Image에서 취약점·설정 오류·Secret·SBOM·라이선스 문제를 탐지하는 Go 기반 종합 보안 스캐너입니다.

### 주요 기능
- Container Image, Filesystem, 원격 Git Repository, VM Image, Kubernetes 클러스터 스캔 지원
- OS package와 software dependency를 분석해 SBOM 및 CVE 취약점 탐지
- IaC misconfiguration, Kubernetes 설정 오류, 민감 정보·Secret 노출 검사
- GitHub Actions, Kubernetes operator, VS Code plugin 등 다양한 생태계 통합
- `brew install trivy`, `docker run aquasec/trivy`, 바이너리 다운로드 등 간단한 설치 방식 제공

### 사용 시나리오
DevSecOps 파이프라인에서 Docker 이미지 배포 전 취약점을 검사하거나, GitHub Actions에 붙여 Pull Request 단위로 dependency·Secret·IaC 문제를 자동 차단할 수 있습니다. Kubernetes 운영 환경에서는 `trivy k8s --report summary cluster`처럼 클러스터 보안 상태를 요약 점검하고, 로컬 프로젝트에서는 `trivy fs --scanners vuln,secret,misconfig myproject/`로 코드와 설정을 함께 검사할 수 있습니다.

### 기술 스택
주 언어는 Go이며 Apache-2.0 라이선스로 공개되어 있습니다. 컨테이너, Kubernetes, IaC, vulnerability-detection, security-tools 분야에 초점을 둔 CLI 중심 아키텍처입니다. GitHub Release, Docker Hub, ECR, canary build, GitHub Actions workflow를 통해 배포·검증 체계를 갖추고 있습니다.

### 주목 이유
Trivy는 Stars 35,338개를 보유한 대표적인 오픈소스 보안 도구로, 컨테이너 보안에서 시작해 SBOM, Secret scanning, IaC misconfiguration, Kubernetes까지 범위를 넓혔습니다. 최근 소프트웨어 공급망 보안, SBOM 의무화, 클라우드 네이티브 보안 자동화 수요가 커지면서 단일 도구로 여러 보안 검사를 수행하는 Trivy의 가치가 계속 높아지고 있습니다.

### 실용성 평가
즉시 사용성이 매우 높습니다. 설치가 쉽고 CLI 예제가 명확하며, GitHub Actions와 Kubernetes operator 연동으로 CI/CD와 운영 환경에 바로 붙일 수 있습니다. 다만 canary build는 critical bug 가능성이 있어 production 사용은 권장되지 않습니다. 취약점 결과는 정책·예외 관리와 함께 운영해야 하며, Aqua Security의 상용 제품과 비교해 엔터프라이즈 관리 기능은 제한될 수 있습니다.

---

## 3. [opendataloader-project/opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf)

> PDF Parser for AI-ready data. Automate PDF accessibility. Open-source.

- **Stars**: 23,178
- **Language**: Java
- **Topics**: a11y, accessibility, ai, bounding-box, document-parsing, eaa, html, json, markdown, ocr, ocr-recognition, pdf, pdf-accessibility, pdf-converter, pdf-extraction, pdf-parser, pdf-ua, rag, tables, tagged-pdf
- **License**: Apache-2.0

### 한줄 요약
OpenDataLoader PDF는 PDF를 RAG/LLM용 Markdown·JSON·HTML로 구조화하고, 비접근성 PDF를 Tagged PDF로 자동 변환하는 Java 기반 오픈소스 PDF 파서입니다.

### 주요 기능
- PDF 텍스트, 표, 제목, 목록, 이미지 등을 읽기 순서와 함께 추출
- 모든 요소에 `bounding box`와 페이지 정보를 포함한 JSON 출력 제공
- Hybrid mode로 OCR, 복잡한 표, 수식 LaTeX, 차트·이미지 설명 지원
- Untagged PDF를 screen-reader-ready Tagged PDF로 자동 태깅
- 숨은 텍스트, off-page content 등 PDF prompt injection 위험 필터링

### 사용 시나리오
기업 문서, 논문, 계약서, 보고서 PDF를 RAG 파이프라인에 넣기 전 구조화된 Markdown이나 JSON으로 변환할 때 유용합니다. 특히 답변 근거를 원본 PDF 위치에 연결해야 하는 “click to source” UX에 적합합니다. 또한 EAA, ADA/Section 508, 한국 Digital Inclusion Act 같은 접근성 규정 대응을 위해 기존 Untagged PDF를 Tagged PDF로 대량 변환하는 워크플로에도 쓸 수 있습니다.

### 기술 스택
주 언어는 Java이며 Java 11+가 필요합니다. Python 3.10+, Node.js, Java SDK를 제공하고, PyPI `opendataloader-pdf`, npm `@opendataloader/pdf`, Maven Central 패키지로 배포됩니다. 로컬 deterministic parser와 AI backend를 조합한 Hybrid mode 구조이며, XY-Cut++ reading order, OCR 80개 이상 언어, LangChain integration, veraPDF 기반 검증 흐름을 포함합니다.

### 주목 이유
Stars 23,178개를 기록한 Apache-2.0 프로젝트로, PDF 파싱과 접근성 자동화라는 두 흐름을 동시에 겨냥합니다. 벤치마크에서 Hybrid mode가 overall 0.907로 1위이며, table accuracy 0.928, reading order 0.934를 제시합니다. 로컬 모드는 0.015s/page, README FAQ 기준 CPU에서 60+ pages/sec까지 처리 가능해 AI 문서 처리 시장의 핵심 병목인 정확도와 속도를 모두 강조합니다.

### 실용성 평가
기본 PDF 추출, Markdown/JSON 변환, Tagged PDF auto-tagging은 무료 Apache-2.0 코어로 즉시 사용할 수 있습니다. 복잡한 표, 스캔 문서, 수식, 차트 설명은 Hybrid mode 설정이 필요하지만 GPU 없이 로컬 실행 가능하다는 점이 장점입니다. 다만 PDF/UA-1·PDF/UA-2 export와 accessibility studio는 Enterprise add-on이며, 실제 규정 준수까지는 자동 태깅 결과 검증과 보정 절차가 필요합니다.

---

## 4. [supermemoryai/supermemory](https://github.com/supermemoryai/supermemory)

> Memory engine and app that is extremely fast, scalable. The Memory API for the AI era.

- **Stars**: 25,093
- **Language**: TypeScript
- **Topics**: agent-memory, ai-memory, cloudflare-kv, cloudflare-pages, cloudflare-workers, drizzle-orm, memory, postgres, remix, tailwindcss, typescript, vite
- **License**: MIT

### 한줄 요약
Supermemory는 AI 에이전트와 앱에 장기 기억, 사용자 프로필, RAG, 외부 커넥터를 단일 API로 제공하는 TypeScript 기반 메모리·컨텍스트 엔진입니다.

### 주요 기능
- 대화에서 사실, 선호도, 프로젝트 맥락을 자동 추출해 지속 메모리로 저장
- `profile()` 한 번으로 정적 사용자 정보와 최근 동적 컨텍스트를 약 50ms에 반환
- RAG와 Memory를 결합한 Hybrid Search 제공
- Google Drive, Gmail, Notion, OneDrive, GitHub 등 외부 데이터 자동 동기화
- PDF, 이미지 OCR, 비디오 전사, 코드 AST-aware chunking 등 멀티모달 처리 지원

### 사용 시나리오
개인 사용자는 Claude Desktop, Cursor, Windsurf, VS Code, Claude Code 등에 MCP로 연결해 AI가 이전 대화, 작업 중인 프로젝트, 선호하는 개발 스타일을 기억하게 만들 수 있습니다. 개발자는 `npm install supermemory` 또는 `pip install supermemory`로 AI 제품에 사용자별 메모리, 문서 검색, 프로필 주입 기능을 붙일 수 있습니다. 예를 들어 고객지원 에이전트, 개발 보조 에이전트, 개인 지식 비서, 사내 검색 시스템에 적합합니다.

### 기술 스택
주 언어는 TypeScript이며 토픽 기준으로 Remix, Vite, Tailwind CSS, Drizzle ORM, Postgres, Cloudflare Workers, Cloudflare Pages, Cloudflare KV를 활용합니다. SDK는 JavaScript/TypeScript와 Python을 지원하고, Vercel AI SDK, LangChain, LangGraph, OpenAI Agents SDK, Mastra, Agno, n8n 등과 통합됩니다. 라이선스는 MIT입니다.

### 주목 이유
현재 Stars 25,093개를 기록한 대형 오픈소스 프로젝트이며, AI 에이전트의 “기억” 문제가 주요 트렌드로 떠오른 시점에 맞춰 강하게 주목받고 있습니다. README 기준 LongMemEval에서 81.6%로 #1, LoCoMo와 ConvoMem에서도 #1을 주장하며, MemoryBench라는 비교 벤치마크까지 제공해 신뢰성과 재현성을 강조합니다.

### 실용성 평가
바로 사용할 수 있는 앱, MCP 서버, 플러그인, API, SDK가 모두 준비되어 있어 실용성은 높습니다. 특히 벡터 DB 설정, embedding pipeline, chunking 전략 없이 메모리와 RAG를 함께 쓰게 해주는 점이 강점입니다. 다만 실제 운영에서는 외부 커넥터 권한, 사용자 기억 데이터의 개인정보 처리, 자동 기억·삭제 정책의 정확성을 검증해야 합니다.

---

## 5. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

> Write HTML. Render video. Built for agents.

- **Stars**: 23,924
- **Language**: TypeScript
- **Topics**: ai, animation, ffmpeg, framework, gsap, html, mcp, puppeteer, rendering, typescript, video
- **License**: Apache-2.0

### 한줄 요약
HyperFrames는 HTML, CSS, 미디어, seekable animation을 결정론적 MP4 영상으로 렌더링하는 TypeScript 기반 오픈소스 프레임워크입니다.

### 주요 기능
- HTML 파일과 `data-*` 속성만으로 영상 composition 정의
- CLI로 프로젝트 scaffold, preview, lint, inspect, MP4 render 지원
- Puppeteer 기반 headless Chrome 프레임 캡처와 FFmpeg 인코딩·오디오 믹싱
- GSAP, CSS animation, Lottie, Three.js, Anime.js, WAAPI 등 adapter 기반 animation 지원
- Catalog, Studio, AWS Lambda rendering, agent skills 등 제작 워크플로우 제공

### 사용 시나리오
제품 출시 영상, 기능 소개, PR walkthrough, animated code diff, chart race, 지도 animation, social video, 문서·PDF·웹사이트 기반 설명 영상처럼 반복 제작이 필요한 콘텐츠 자동화에 적합합니다. 특히 Claude Code, Cursor, Gemini CLI, Codex 같은 coding agent가 HTML을 생성하고 `npx hyperframes preview`, `npx hyperframes render`로 바로 결과를 확인하는 agent-native 영상 제작 파이프라인에 잘 맞습니다.

### 기술 스택
주 언어는 TypeScript이며 Node.js 22+와 FFmpeg가 필요합니다. 핵심 패키지는 `hyperframes` CLI, `@hyperframes/core`, `@hyperframes/engine`, `@hyperframes/producer`, `@hyperframes/studio`, `@hyperframes/player`, `@hyperframes/aws-lambda`로 나뉩니다. 렌더링은 headless Chrome에서 각 프레임을 seek한 뒤 FFmpeg로 MP4를 생성하는 구조입니다.

### 주목 이유
Stars 23,924개를 기록한 대형 프로젝트이며, 토픽도 ai, animation, ffmpeg, gsap, html, mcp, puppeteer, rendering, video 등 최근 AI agent와 자동 콘텐츠 제작 흐름에 정확히 걸쳐 있습니다. Remotion이 React 중심이라면 HyperFrames는 plain HTML을 선택해 agent와 사람 모두 작성하기 쉬운 authoring model을 내세웁니다.

### 실용성 평가
CLI, Core, Engine, Producer, Catalog, Agent skills, AWS Lambda rendering이 모두 Available 상태라 즉시 실험과 실사용이 가능합니다. Apache-2.0 라이선스라 상업적 활용 부담도 낮고, HeyGen production 사용 사례와 tldraw, TanStack 등 community adopter가 신뢰도를 높입니다. 다만 Node.js 22+, FFmpeg, Git LFS 테스트 자산 약 240MB, seekable animation 작성 규칙은 도입 전 확인해야 합니다.

---
