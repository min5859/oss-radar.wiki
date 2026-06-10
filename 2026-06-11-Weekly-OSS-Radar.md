# Weekly OSS Radar - 2026-06-11

> Auto-generated on 2026-06-11 05:02 KST

---

## 1. [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S)

> LEAKED SYSTEM PROMPTS FOR CHATGPT, CLAUDE, GEMINI, GROK, PERPLEXITY, CURSOR, LOVABLE, REPLIT, AND MORE! - AI SYSTEMS TRANSPARENCY FOR ALL! 👐

- **Stars**: 26,925
- **Topics**: agents, ai, chatgpt, gemini, google, grok, hacking, leak, leaked, openai, prompt, prompt-engineering, prompts, red-team, red-teaming, system, system-info, system-prompts, tools, transparency
- **License**: AGPL-3.0

### 한줄 요약
CL4R1T4S는 ChatGPT, Claude, Gemini, Grok, Cursor 등 주요 AI 서비스의 system prompt와 운영 지침을 수집해 공개하는 AI 투명성 중심의 아카이브 프로젝트입니다.

### 주요 기능
- OpenAI, Google, Anthropic, xAI, Perplexity, Cursor, Replit 등 주요 AI 시스템의 추출된 prompt 자료 모음
- 모델명, 버전, 추출일, 맥락 정보를 포함한 기여 방식 제안
- system prompt가 AI의 응답 거부, 페르소나, 정책적 프레임에 미치는 영향을 관찰하는 자료 제공
- prompt-engineering, red-teaming, AI transparency 연구를 위한 참고 데이터셋 역할
- PR 기반으로 새로운 leak, reverse-engineering 결과를 추가하는 공개 협업 구조

### 사용 시나리오
AI 보안 연구자나 red-team 담당자가 상용 AI 서비스의 행동 제약과 정책 프롬프트 구조를 비교할 때 활용할 수 있습니다. prompt-engineering 연구자는 여러 AI 제품이 어떤 방식으로 역할, 금지사항, 도구 사용 규칙을 정의하는지 분석할 수 있고, 정책 연구자는 비공개 지침이 사용자 인식에 미치는 영향을 검토하는 자료로 사용할 수 있습니다.

### 기술 스택
README 기준 별도 구현 언어는 명시되어 있지 않으며, 핵심은 코드 라이브러리라기보다 Markdown 기반 문서 저장소에 가깝습니다. GitHub 저장소, PR 워크플로, 토픽 분류가 주요 운영 방식이며 라이선스는 AGPL-3.0입니다. 현재 star 수는 26,925개로 매우 높은 관심을 받고 있습니다.

### 주목 이유
생성형 AI가 업무와 검색, 코딩 도구의 기본 인터페이스가 되면서 “모델이 어떤 숨은 지침을 따르는가”에 대한 관심이 커졌습니다. CL4R1T4S는 system-prompts, red-teaming, transparency라는 강한 트렌드 키워드를 직접 겨냥하며, 주요 AI 기업과 에이전트 제품을 폭넓게 다룬다는 점에서 이번 주에도 확산되기 쉬운 주제성을 갖습니다.

### 실용성 평가
즉시 참고 자료로는 유용하지만, 공개된 prompt의 출처·시점·정확성을 개별적으로 검증해야 합니다. 보안·윤리·저작권 이슈가 얽힐 수 있으므로 기업 내부 정책이나 제품 설계에 그대로 반영하기보다는 비교 연구와 리스크 분석용으로 사용하는 편이 적절합니다. 성숙한 소프트웨어 패키지보다는 고관심 공개 아카이브에 가깝습니다.

---

## 2. [onlook-dev/onlook](https://github.com/onlook-dev/onlook)

> The Cursor for Designers • An Open-Source AI-First Design tool • Visually build, style, and edit your React App with AI

- **Stars**: 25,904
- **Language**: TypeScript
- **Topics**: ai, cursor, cursor-ai, design, design-to-code, drizzle, editor, figma, frontend, ide, low-code, nextjs, react, supabase, tailwindcss, typescript, ui, vibe-coding, vibecoding
- **License**: Apache-2.0

### 한줄 요약
Onlook은 Next.js + TailwindCSS 앱을 브라우저에서 시각적으로 편집하고 AI로 코드까지 수정할 수 있는 오픈소스 AI-first 디자인/코드 에디터입니다.

### 주요 기능
- 텍스트·이미지·템플릿 기반으로 Next.js 앱을 빠르게 생성
- Figma-like UI에서 DOM 요소를 직접 선택해 스타일, 레이아웃, 텍스트를 실시간 편집
- 선택한 요소의 실제 코드 위치로 이동하고, 코드 에디터와 디자인 미리보기를 나란히 확인
- 체크포인트 저장·복원, CLI 명령 실행, 브랜칭 기반 디자인 실험 지원
- 공유 링크 생성, 커스텀 도메인 연결 등 배포 흐름 제공

### 사용 시나리오
디자이너가 Figma에서 정적인 시안을 만든 뒤 개발자에게 넘기는 대신, 실제 React 코드베이스 위에서 바로 화면을 조정하고 AI chat으로 컴포넌트·스타일을 수정하는 상황에 적합합니다. 초기 프로토타입 제작, 랜딩 페이지 실험, Next.js + TailwindCSS 프로젝트의 UI 다듬기, 디자이너와 프론트엔드 개발자 간 협업에 특히 유용합니다.

### 기술 스택
주 언어는 TypeScript이며, 프론트엔드는 Next.js, TailwindCSS, tRPC를 사용합니다. 데이터 계층은 Supabase와 Drizzle, AI 계층은 AI SDK, OpenRouter, Morph Fast Apply, Relace를 활용합니다. 샌드박스와 호스팅에는 CodeSandboxSDK와 Freestyle을 쓰고, 런타임·번들링·모노레포 관리는 Bun, 컨테이너 관리는 Docker 기반입니다. 구조적으로 코드를 web container에 로드해 실행하고, iframe 미리보기와 코드 인덱싱을 연결한 뒤 DOM 요소를 실제 코드 위치와 매핑합니다.

### 주목 이유
Stars 25,904개를 기록한 Apache-2.0 라이선스 프로젝트로, “Cursor for Designers”라는 포지션이 명확합니다. Bolt.new, Lovable, V0, Replit Agent, Figma Make, Webflow 같은 AI 코딩·디자인 도구 흐름과 맞물려 있으며, 코드 생성보다 “기존 코드베이스 위에서 시각적으로 디자인하고 AI로 수정”하는 접근이 차별점입니다. hosted product는 현재 early access waitlist로 운영 중입니다.

### 실용성 평가
Next.js + TailwindCSS 프로젝트라면 바로 실험해볼 가치가 큽니다. README 기준 시각 편집, 실시간 코드 에디터, 체크포인트, 배포, 실시간 편집 등 핵심 기능은 구현되어 있지만, comments, 이미지 참조 AI, MCP 설정, non-NextJS 및 non-Tailwind 지원은 아직 미완성입니다. 따라서 범용 디자인 툴이라기보다는 AI-native 프론트엔드 제작 환경으로 보는 것이 현실적입니다.

---

## 3. [apple/container](https://github.com/apple/container)

> A tool for creating and running Linux containers using lightweight virtual machines on a Mac. It is written in Swift, and optimized for Apple silicon. 

- **Stars**: 29,400
- **Language**: Swift
- **License**: Apache-2.0

### 한줄 요약
`apple/container`는 Apple silicon Mac에서 Linux containers를 lightweight virtual machines 형태로 생성·실행할 수 있게 해주는 Swift 기반 container runtime 도구입니다.

### 주요 기능
- OCI-compatible container images를 pull, run, build, push 가능
- 표준 container registry와 호환되어 기존 image 생태계 활용 가능
- Apple silicon과 macOS 26의 virtualization/networking 기능에 최적화
- `container system start/stop` 기반의 system service 운영
- Apple의 `Containerization` Swift package를 사용한 low-level container, image, process 관리

### 사용 시나리오
Mac 개발자가 Docker Desktop 같은 무거운 도구 대신 Apple silicon에 최적화된 방식으로 Linux container를 실행하고 싶을 때 유용합니다. 로컬 개발 환경에서 web server image를 빌드·실행하거나, registry에서 OCI image를 받아 테스트하고 다시 publish하는 워크플로에 적합합니다. 특히 macOS 네이티브 virtualization 기능을 활용해 container를 격리된 lightweight VM으로 실행하려는 팀에 맞습니다.

### 기술 스택
주 언어는 Swift이며, 라이선스는 Apache-2.0입니다. 내부적으로 Apple의 `Containerization` Swift package를 사용해 container lifecycle, image 처리, process 관리를 수행합니다. image format은 OCI 표준을 따르므로 Docker/Podman 계열 생태계와 개념적으로 호환됩니다. 현재 Stars는 29,400개입니다.

### 주목 이유
Apple이 직접 공개한 container 도구라는 점이 가장 큽니다. Mac 개발 환경에서 container 실행은 오랫동안 Docker Desktop 중심이었는데, Apple silicon과 macOS 26의 virtualization/networking 향상을 전제로 한 공식 Swift 구현이 등장하면서 대안 runtime에 대한 관심이 커졌습니다. 29,400 Stars는 macOS 개발자와 인프라 도구 커뮤니티의 높은 기대를 보여줍니다.

### 실용성 평가
실험적이지만 바로 설치해 사용해볼 수 있는 수준입니다. signed installer package와 `update-container.sh`, `uninstall-container.sh`가 제공되어 설치·업데이트·삭제 흐름은 비교적 명확합니다. 다만 macOS 26과 Apple silicon이 필수이며, 이전 macOS는 지원하지 않습니다. 또한 1.0.0 이전 active development 상태라 minor version에서 breaking changes가 발생할 수 있어 production 의존성으로 쓰기 전에는 버전 고정과 검증이 필요합니다.

---

## 4. [chopratejas/headroom](https://github.com/chopratejas/headroom)

> Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 60-95% fewer tokens, same answers. Library, proxy, MCP server.

- **Stars**: 21,602
- **Language**: Python
- **Topics**: agent, ai, anthropic, claude-code, compression, context-engineering, context-window, cursor, fastapi, langchain, llm, mcp, openai, prompt-engineering, proxy, python, rag, token-optimization, tokens, typescript
- **License**: Apache-2.0

### 한줄 요약
Headroom은 AI agent가 LLM에 보내는 tool output, log, RAG chunk, file, conversation history를 로컬에서 압축해 토큰 사용량을 줄이는 context compression layer입니다.

### 주요 기능
- Python/TypeScript 라이브러리로 `compress(messages)`를 직접 호출 가능
- `headroom proxy --port 8787`로 코드 변경 없이 OpenAI-compatible 요청 압축
- Claude Code, Codex, Cursor, Aider, Copilot CLI 등을 `headroom wrap`으로 감싸서 사용
- MCP server로 `headroom_compress`, `headroom_retrieve`, `headroom_stats` 제공
- CCR 방식의 reversible compression으로 원문을 로컬에 보관하고 필요 시 재조회

### 사용 시나리오
대규모 코드베이스 탐색, SRE incident debugging, GitHub issue triage, RAG 검색 결과 전달처럼 LLM에 긴 문맥을 자주 보내는 워크플로에 적합합니다. Claude Code나 Cursor를 매일 쓰는 개발팀이 토큰 비용과 context window 압박을 줄이면서, 원문 복구 가능성을 유지하고 싶을 때 특히 유용합니다.

### 기술 스택
주 언어는 Python이며 TypeScript/Node 패키지도 제공합니다. Python 3.10+가 필요하고, FastAPI proxy, MCP, LangChain, Agno, Vercel AI SDK, LiteLLM, ASGI middleware 등과 통합됩니다. 내부적으로 ContentRouter가 입력 유형을 판별하고 SmartCrusher는 JSON, CodeCompressor는 AST 기반 코드, Kompress-base/Kompress-v2-base는 텍스트 압축을 담당합니다. 라이선스는 Apache-2.0입니다.

### 주목 이유
이 레포는 현재 Stars 21,602개를 기록하고 있으며, README 기준 “60–95% fewer tokens”를 전면에 내세웁니다. 실제 예시로 10,144 tokens를 1,260 tokens로 줄였고, code search workload는 17,765 → 1,408 tokens로 92% 절감, SRE incident debugging도 65,694 → 5,118 tokens로 92% 절감을 제시합니다. agentic coding, context engineering, MCP, token optimization이 동시에 뜨는 흐름과 맞물려 주목받고 있습니다.

### 실용성 평가
설치가 `pip install "headroom-ai[all]"` 또는 `npm install headroom-ai` 수준이라 진입 장벽은 낮습니다. benchmark에서 GSM8K baseline 0.870 대비 Headroom 0.870, TruthfulQA 0.530 대비 0.560처럼 정확도 보존을 주장하는 점도 강점입니다. 다만 compression layer가 추가되는 만큼 latency, proxy 안정성, OS별 Copilot auth 검증 상태, 보안 정책상 로컬 프로세스 실행 가능 여부는 도입 전에 확인해야 합니다.

---

## 5. [marimo-team/marimo](https://github.com/marimo-team/marimo)

> A reactive notebook for Python — run reproducible experiments, query with SQL, execute as a script, deploy as an app, and version with git. Stored as pure Python. All in a modern, AI-native editor.

- **Stars**: 21,381
- **Language**: Python
- **Topics**: artificial-intelligence, dag, data-science, data-visualization, dataflow, developer-tools, machine-learning, notebooks, pipeline, python, reactive, sql, web-app
- **License**: Apache-2.0

### 한줄 요약
marimo는 재현성, Git 친화성, 앱 배포까지 지원하는 reactive Python notebook 환경입니다.

### 주요 기능
- 셀 간 변수 의존성을 정적으로 분석해 변경된 셀의 하위 셀을 자동 실행하거나 stale 상태로 표시
- notebook을 `.py` 순수 Python 파일로 저장해 Git diff, 리뷰, 재사용이 쉬움
- SQL cell을 통해 dataframe, database, warehouse, lakehouse, CSV, Google Sheets 등을 직접 질의
- slider, table, plot, chat interface 같은 UI 요소를 callback 없이 Python 코드와 동기화
- notebook을 script, interactive web app, slides, WASM browser 실행 형태로 공유 가능

### 사용 시나리오
데이터 과학자나 ML 엔지니어가 실험 notebook을 만들 때, Jupyter의 hidden state 문제를 줄이고 결과 재현성을 보장하는 용도로 적합합니다. 분석 결과를 팀에 공유해야 할 때는 같은 `.py` notebook을 `marimo run your_notebook.py`로 web app처럼 배포할 수 있고, CLI 인자로 parameterized script 실행도 가능합니다. 교육 자료, 데이터 대시보드, SQL 기반 탐색 분석, 모델 비교 UI에도 잘 맞습니다.

### 기술 스택
주 언어는 Python이며 Apache-2.0 라이선스입니다. 설치는 `pip install marimo` 또는 `conda install -c conda-forge marimo`로 가능하고, SQL cell·AI completion 등 확장 기능은 `pip install "marimo[recommended]"`로 활성화합니다. 아키텍처 핵심은 reactive dataflow와 deterministic execution order이며, Ruff formatting, package management, VS Code/Cursor extension, GitHub Copilot, AI assistant 연동을 포함합니다.

### 주목 이유
GitHub Stars 21,381개를 기록한 프로젝트로, Jupyter, Streamlit, Jupytext, ipywidgets, papermill의 일부 역할을 하나의 환경으로 통합하려는 점이 강합니다. 최근 notebook 생태계는 AI-native editor, 재현 가능한 실험, Git 기반 협업, app 배포를 동시에 요구하는 방향으로 이동하고 있는데, marimo는 이 흐름을 정면으로 겨냥합니다. Claude Code, Codex, OpenCode 같은 agent CLI와의 연동도 현재 개발자 도구 트렌드와 맞닿아 있습니다.

### 실용성 평가
즉시 사용 가능성이 높습니다. 기본 튜토리얼은 `pip install marimo && marimo tutorial intro`로 시작할 수 있고, 기존 Jupyter notebook은 `marimo convert your_notebook.ipynb`로 변환할 수 있습니다. 다만 기존 Jupyter 생태계의 모든 extension과 workflow를 그대로 대체하기보다는, reactive execution과 `.py` 기반 관리 방식에 맞춰 작업 습관을 조정해야 합니다. 대규모 연산 notebook에서는 lazy runtime 설정을 활용해 의도치 않은 고비용 셀 실행을 피하는 것이 중요합니다.

---
