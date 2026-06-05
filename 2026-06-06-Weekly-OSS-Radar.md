# Weekly OSS Radar - 2026-06-06

> Auto-generated on 2026-06-06 05:02 KST

---

## 1. [666ghj/MiroFish](https://github.com/666ghj/MiroFish)

> A Simple and Universal Swarm Intelligence Engine, Predicting Anything. 简洁通用的群体智能引擎，预测万物

- **Stars**: 64,628
- **Language**: Python
- **Topics**: agent-memory, financial-forecasting, future-prediction, knowledge-graph, llms, multi-agent-simulation, public-opinion-analysis, python3, social-prediction, swarm-intelligence
- **License**: AGPL-3.0

### 한줄 요약
MiroFish는 현실의 뉴스, 정책, 금융 신호, 창작 텍스트 등을 바탕으로 다중 에이전트 디지털 세계를 만들고 미래 전개를 시뮬레이션하는 Python 기반 swarm intelligence 예측 엔진입니다.

### 주요 기능
- seed materials에서 핵심 정보를 추출해 GraphRAG와 에이전트 기억 구조를 구성
- 독립 성격, 장기 기억, 행동 로직을 가진 수천 개의 agents 기반 시뮬레이션
- 자연어 예측 요구사항을 자동 해석하고 변수 주입을 통한 “what if” 분석 지원
- 시뮬레이션 결과를 ReportAgent가 예측 리포트로 정리
- 시뮬레이션 세계 안의 개별 agent 및 ReportAgent와 대화형 상호작용 제공

### 사용 시나리오
MiroFish는 여론 변화, 정책 발표, 금융 이벤트, PR 리스크 같은 복잡한 사회적 반응을 사전에 실험하는 용도로 쓸 수 있습니다. 예를 들어 특정 사건이 온라인 여론에 어떤 파장을 만들지, 정책 초안이 이해관계자 집단에 어떻게 받아들여질지, 또는 소설의 미완성 결말이 어떤 방향으로 이어질 수 있을지 시뮬레이션할 수 있습니다. README에는 Wuhan University 여론 시뮬레이션과 “Dream of the Red Chamber” 결말 추론 데모가 제시되어 있습니다.

### 기술 스택
주요 언어는 Python이며, 프론트엔드는 Node.js 18+ 기반입니다. 백엔드는 Python 3.11~3.12와 uv를 사용하고, LLM API는 OpenAI SDK 호환 형식을 지원합니다. 기본 예시는 Alibaba Qwen-plus, `LLM_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1` 구성을 사용합니다. 장기 기억에는 Zep Cloud가 필요하며, Docker Compose 배포도 지원합니다. 엔진은 CAMEL-AI의 OASIS(Open Agent Social Interaction Simulations)를 기반으로 합니다.

### 주목 이유
MiroFish는 GitHub Stars 64,628개를 기록한 대형 관심 프로젝트로, multi-agent simulation, LLMs, knowledge-graph, public-opinion-analysis, financial-forecasting 같은 최근 AI 응용 트렌드를 한데 묶고 있습니다. 단순 챗봇이 아니라 “사회적 상호작용의 집단적 창발”을 예측 도구로 삼는 접근이 강점이며, 정책·여론·금융·창작까지 “Predicting Anything”이라는 넓은 포지셔닝도 주목도를 높입니다.

### 실용성 평가
소스 실행과 Docker 배포가 모두 제공되고, 라이브 데모도 있어 실험 진입 장벽은 낮은 편입니다. 다만 LLM API와 ZEP_API_KEY가 필요하고, README에서도 소비량이 높으므로 40 rounds 미만으로 먼저 테스트하라고 안내합니다. AGPL-3.0 라이선스이므로 상용 서비스 통합 시 라이선스 의무를 검토해야 합니다. 예측 결과는 의사결정 보조용 시뮬레이션으로 보는 것이 적절하며, 실제 금융·정책 판단에는 검증 데이터와 전문가 해석이 함께 필요합니다.

---

## 2. [kubesphere/kubesphere](https://github.com/kubesphere/kubesphere)

> The container platform tailored for Kubernetes multi-cloud, datacenter, and edge management ⎈ 🖥 ☁️

- **Stars**: 16,952
- **Language**: Go
- **Topics**: agent-skills, ai, cloud-native, cncf, devops, ebpf, hacktoberfest, kubernetes, kubesphere, llm, multi-cluster, multi-tenancy, observability, servicemesh, skills, skills-sh, skillsmp
- **License**: NOASSERTION

### 한줄 요약
KubeSphere는 Kubernetes를 커널처럼 활용해 멀티클라우드, 데이터센터, 엣지 환경의 컨테이너 운영을 통합 관리하는 Go 기반 클라우드 네이티브 플랫폼입니다.

### 주요 기능
- 여러 Kubernetes 클러스터를 중앙 제어 plane에서 관리하고, 앱을 여러 클라우드 클러스터로 배포
- Jenkins 기반 CI와 Argo CD 기반 GitOps CD를 통합한 DevOps 워크플로우 제공
- 모니터링, 이벤트, 감사 로그, 알림, 멀티테넌트 로그 조회를 포함한 observability 기능
- Istio 기반 Service Mesh, Helm 기반 App Store, KubeEdge 기반 엣지 배포 지원
- RBAC, workspace, quota를 통한 Multi-Tenancy와 GPU workload 스케줄링 지원

### 사용 시나리오
기업이 여러 클라우드와 온프레미스 Kubernetes 클러스터를 동시에 운영하거나, 개발팀별로 격리된 workspace를 제공해야 할 때 적합합니다. 플랫폼 팀은 KubeSphere를 통해 클러스터 프로비저닝, 앱 배포, CI/CD, 로그·메트릭 관측, 권한 관리를 하나의 웹 콘솔에서 처리할 수 있습니다. 인터넷이 제한된 환경을 위한 Air-gapped Installation도 지원해 금융, 제조, 공공기관 같은 폐쇄망 운영에도 활용 가능합니다.

### 기술 스택
주 언어는 Go이며, Kubernetes를 기반으로 동작합니다. KubeSphere 4.x는 LuBan이라는 microkernel + extension components 아키텍처를 채택해 KubeSphere Core에는 필수 기능만 두고, DevOps, App Store, Observability, Service Mesh, KubeEdge 같은 기능은 extension으로 동적 관리합니다. Helm 설치를 지원하며 예시 버전은 `ks-core-1.1.3.tgz`, 최신 릴리스는 v4.1.2입니다.

### 주목 이유
KubeSphere는 GitHub Stars 16,952개를 보유한 성숙한 Kubernetes 플랫폼이며, CNCF member이자 Kubernetes Conformance Certified platform입니다. 최근 클라우드 네이티브 운영의 관심사가 단일 클러스터 관리에서 멀티클러스터, 멀티테넌시, GitOps, observability, edge computing으로 확장되는 흐름과 잘 맞습니다. 특히 plug-and-play extension 구조는 복잡한 엔터프라이즈 요구사항을 단계적으로 붙일 수 있다는 점에서 주목할 만합니다.

### 실용성 평가
즉시 사용성은 높은 편입니다. 기존 Kubernetes 클러스터에는 Helm 명령 한 줄로 설치할 수 있고, Amazon EKS, Azure AKS, DigitalOcean Kubernetes, QingCloud QKE에서도 설치 경로를 제공합니다. 다만 기능 범위가 넓어 운영 조직이 Kubernetes, RBAC, storage, networking, CI/CD에 대한 기본 역량을 갖춰야 안정적으로 활용할 수 있습니다. 라이선스 정보는 제공 데이터 기준 `NOASSERTION`이므로 도입 전 별도 확인이 필요합니다.

---

## 3. [oraios/serena](https://github.com/oraios/serena)

> A powerful MCP toolkit for coding, providing semantic retrieval and editing capabilities  - the IDE for your agent

- **Stars**: 24,970
- **Language**: Python
- **Topics**: agent, ai, ai-coding, claude, claude-code, codex, ide, jetbrains, language-server, mcp-server, programming, vibe-coding
- **License**: MIT

### 한줄 요약
Serena는 AI 코딩 에이전트에 IDE 수준의 semantic code retrieval, editing, refactoring, debugging 도구를 제공하는 Python 기반 MCP toolkit입니다.

### 주요 기능
- symbol 단위의 코드 검색, file outline, reference lookup, declaration/implementation 탐색 제공
- search-and-replace보다 안정적인 rename, replace symbol body, insert before/after symbol, safe delete 지원
- LSP backend로 40개 이상 언어 지원, JetBrains Plugin으로 더 강력한 분석·리팩터링 제공
- Claude Code, Codex, OpenCode, Gemini-CLI, VSCode, Cursor, JetBrains IDE 등 MCP client와 연동
- 장기 agent workflow를 위한 memory system과 YAML 기반 다층 configuration 제공

### 사용 시나리오
대형 코드베이스나 monorepo에서 AI agent가 전체 파일을 읽지 않고도 필요한 symbol과 reference를 찾아 수정해야 할 때 유용합니다. 예를 들어 Codex나 Claude Code가 cross-file rename, dependency jump, 안전한 symbol body 교체, unused code 삭제 같은 작업을 수행할 때 Serena를 붙이면 line number 기반 편집보다 오류 가능성과 token 사용량을 줄일 수 있습니다.

### 기술 스택
Serena는 Python 프로젝트이며 MIT 라이선스로 공개되어 있습니다. 설치는 `uv tool install -p 3.13 serena-agent` 방식이며, 기본 backend는 Language Server Protocol입니다. 선택적으로 유료 Serena JetBrains Plugin을 사용하면 IntelliJ IDEA, PyCharm, WebStorm, GoLand 등 JetBrains IDE의 분석 기능을 활용할 수 있습니다. MCP server 형태로 동작해 다양한 LLM client가 launch command 또는 HTTP mode로 연결합니다.

### 주목 이유
AI coding agent가 실제 개발 도구로 자리 잡으면서, 단순 텍스트 편집이 아니라 IDE 수준의 코드 이해와 refactoring을 agent에 제공하려는 수요가 커지고 있습니다. Serena는 agent, ai-coding, claude-code, codex, mcp-server 같은 핵심 토픽을 직접 겨냥하며, 현재 24,970 stars를 기록할 만큼 빠르게 관심을 모으고 있습니다. README에서도 Opus 4.6, GPT 5.4 기반 평가에서 cross-file refactor와 reference lookup의 효과를 강조합니다.

### 실용성 평가
즉시 도입 가능성은 높습니다. `uv`만 있으면 설치와 `serena init`으로 시작할 수 있고, MCP를 지원하는 주요 client와 연결됩니다. 다만 marketplace 설치 명령은 outdated될 수 있어 공식 Quick Start를 따라야 합니다. LSP backend는 무료이고 폭넓지만 일부 기능은 언어 서버 한계가 있으며, debugging, move, inline, type hierarchy 등 고급 기능은 JetBrains Plugin 의존도가 큽니다.

---

## 4. [Skyvern-AI/skyvern](https://github.com/Skyvern-AI/skyvern)

> Automate browser based workflows with AI

- **Stars**: 21,833
- **Language**: Python
- **Topics**: ai, api, automation, browser, browser-automation, computer, gpt, llm, playwright, powerautomate, puppeteer, python, rpa, selenium, vision, workflow
- **License**: AGPL-3.0

### 한줄 요약
Skyvern은 LLM과 Computer Vision을 결합해 웹사이트 구조 변화에 강한 브라우저 기반 업무 자동화를 구현하는 Python 중심의 AI RPA 플랫폼입니다.

### 주요 기능
- 자연어 기반 `page.act`, `page.extract`, `page.validate`, `page.prompt` 명령 제공
- Playwright 호환 SDK로 기존 selector 방식과 AI 기반 조작을 함께 사용
- no-code workflow builder로 비개발자도 다단계 웹 자동화 구성 가능
- 파일 다운로드, 폼 입력, 로그인, 2FA, 데이터 추출, 이메일 발송 등 업무 블록 지원
- Skyvern Cloud에서 병렬 실행, proxy, CAPTCHA solver, anti-bot 기능 제공

### 사용 시나리오
반복적인 웹 업무 자동화에 적합합니다. 예를 들어 여러 사이트에서 인보이스를 내려받거나, 채용 지원서를 자동 작성하거나, 정부 사이트 계정 등록·폼 제출을 처리할 수 있습니다. 전자상거래 checkout, 보험 견적 조회, 제조업 구매 프로세스, 로그인 뒤 파일 다운로드처럼 DOM 구조가 자주 바뀌어 Selenium/XPath 스크립트가 쉽게 깨지는 작업에 특히 유용합니다.

### 기술 스택
주 언어는 Python이며, Playwright 위에 AI 기능을 얹는 구조입니다. Python SDK는 `pip install skyvern` 또는 `pip install "skyvern[all]"`로 설치하고, TypeScript SDK는 `@skyvern/client`를 제공합니다. 로컬 실행은 SQLite를 기본 DB로 사용하며, Docker Compose 구성에서는 Postgres를 포함합니다. 지원 LLM은 OpenAI, Anthropic, Azure OpenAI, AWS Bedrock, Gemini, Ollama, OpenRouter, OpenAI-compatible API 등으로 폭넓습니다.

### 주목 이유
GitHub Stars 21,833개를 기록한 프로젝트로, AI browser agent와 RPA의 접점에서 주목받고 있습니다. 기존 브라우저 자동화가 XPath나 CSS selector에 의존해 레이아웃 변경에 취약했던 반면, Skyvern은 Vision LLM과 agent swarm으로 화면 요소를 이해해 작업을 수행합니다. README 기준 WebBench에서 64.4% accuracy를 주장하며, WRITE task, 즉 폼 작성·로그인·다운로드 같은 실무형 작업에 강점을 내세웁니다.

### 실용성 평가
즉시 실험 가능한 수준입니다. `skyvern quickstart`, `skyvern run all`, Docker Compose, Cloud까지 진입 경로가 다양하고 UI와 SDK를 모두 제공합니다. 다만 AGPL-3.0 라이선스라 상용 제품에 내장할 때 의무 사항을 검토해야 하며, anti-bot 기능은 managed cloud 제공 범위로 분리되어 있습니다. LLM 비용, 사이트별 보안 정책, 브라우저 터널 노출 시 보안 위험도 운영 전에 반드시 점검해야 합니다.

---

## 5. [yamadashy/repomix](https://github.com/yamadashy/repomix)

> 📦 Repomix is a powerful tool that packs your entire repository into a single, AI-friendly file. Perfect for when you need to feed your codebase to Large Language Models (LLMs) or other AI tools like Claude, ChatGPT, DeepSeek, Perplexity, Gemini, Gemma, Llama, Grok, and more.

- **Stars**: 26,011
- **Language**: TypeScript
- **Topics**: ai, anthropic, artificial-intelligence, chatbot, chatgpt, claude, deepseek, developer-tools, gemini, genai, generative-ai, gpt, javascript, language-model, llama, llm, mcp, nodejs, openai, typescript
- **License**: MIT

### 한줄 요약
Repomix는 전체 코드베이스를 LLM이 읽기 쉬운 단일 파일로 패키징해 Claude, ChatGPT, Gemini 같은 AI 도구에 전달할 수 있게 해주는 TypeScript 기반 개발자 도구입니다.

### 주요 기능
- `npx repomix@latest` 한 번으로 저장소를 `repomix-output.xml`로 병합
- XML, Markdown, JSON, Plain Text 출력 형식 지원
- 파일별·전체 token count 제공 및 `--token-budget`으로 CI 제한 가능
- `.gitignore`, `.ignore`, `.repomixignore`를 반영한 파일 필터링
- Secretlint 기반 보안 검사와 Tree-sitter 기반 `--compress` 코드 압축 지원

### 사용 시나리오
대규모 코드 리뷰, 리팩터링 제안, 문서 생성, 테스트 케이스 설계처럼 AI가 전체 코드 구조를 이해해야 하는 작업에 적합합니다. 로컬 프로젝트뿐 아니라 `repomix --remote yamadashy/repomix`처럼 원격 GitHub 저장소도 직접 패키징할 수 있어, OSS 분석이나 에이전트 워크플로에도 바로 활용할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 Node.js CLI, npm/yarn/bun/Homebrew 설치, Docker 실행을 지원합니다. fast-glob 기반 include/ignore, Tree-sitter 코드 압축, Secretlint 보안 검사, MCP 서버 모드까지 갖춘 CLI 중심 아키텍처입니다. 기본 출력은 XML이며 JSON 출력은 `jq` 같은 도구로 후처리하기 쉽습니다.

### 주목 이유
Stars 26,011개, MIT 라이선스, `ai`, `llm`, `claude`, `chatgpt`, `mcp`, `developer-tools` 등 현재 AI 개발 도구 트렌드와 맞닿은 토픽을 갖고 있습니다. JSNation Open Source Awards 2025의 **Powered by AI** 부문 후보로 언급됐고, repomix.com 웹 버전, Chrome/Firefox 확장, VSCode 확장, MCP 지원까지 확장되며 단순 CLI를 넘어 AI 코딩 인프라 도구로 자리 잡고 있습니다.

### 실용성 평가
즉시 사용성이 높습니다. `npx`로 설치 없이 실행 가능하고, 출력 분할(`--split-output`), 압축(`--compress`), token tree, stdin 입력, git logs/diffs 포함 등 실제 대형 저장소 처리에 필요한 옵션이 촘촘합니다. 다만 전체 코드베이스를 AI에 전달하는 도구인 만큼 민감 정보 포함 위험이 있어 기본 보안 검사를 끄는 `--no-security-check` 사용은 신중해야 합니다.

---
