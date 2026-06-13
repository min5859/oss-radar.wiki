# Weekly OSS Radar - 2026-06-14

> Auto-generated on 2026-06-14 05:02 KST

---

## 1. [swc-project/swc](https://github.com/swc-project/swc)

> Rust-based platform for the Web

- **Stars**: 33,609
- **Language**: Rust
- **Topics**: babel, compiler, ecmascript, ecmascript-parser, javascript, parser, rust, swc, typescript, typescript-compiler, typescript-parser
- **License**: Apache-2.0

### 한줄 요약
SWC는 Rust로 작성된 초고속 TypeScript / JavaScript 컴파일러이자 Web 개발 플랫폼으로, Babel·TypeScript 변환 작업을 더 빠르게 처리하도록 설계된 프로젝트입니다.

### 주요 기능
- TypeScript / JavaScript 코드를 빠르게 파싱·변환·컴파일
- Rust와 JavaScript 양쪽에서 라이브러리로 사용 가능
- Babel 마이그레이션을 지원하는 변환 기능 제공
- `swc_ecma_parser` 등 Rust crate 기반의 세분화된 컴파일러 구성요소 제공
- Node.js 생태계에서 `@swc/core` 패키지로 손쉽게 통합 가능

### 사용 시나리오
대규모 프론트엔드 프로젝트에서 빌드 속도를 줄이고 싶을 때 유용합니다. Next.js, 번들러, 테스트 러너, 자체 개발 도구 등에서 JavaScript / TypeScript 변환 병목을 줄이는 용도로 사용할 수 있습니다. Rust 기반 도구를 만드는 팀이라면 parser나 transform crate를 직접 활용해 커스텀 분석기·컴파일러·코드 변환 도구를 만들 수도 있습니다.

### 기술 스택
주요 언어는 Rust이며, JavaScript 사용자에게는 npm 패키지 `@swc/core`로 제공됩니다. 토픽은 `babel`, `compiler`, `ecmascript`, `typescript`, `parser`, `rust` 등으로 구성되어 있습니다. Rust crate의 MSRV는 현재 `1.73`이며, Node는 사용 시 `v10+`, 개발 시 `v20+`를 지원합니다. 라이선스는 Apache-2.0입니다.

### 주목 이유
SWC는 GitHub Stars `33,609`개를 보유한 대표적인 Rust 기반 Web tooling 프로젝트입니다. JavaScript 생태계가 빌드 성능, 대형 코드베이스 최적화, Rust 기반 개발 도구로 이동하는 흐름 속에서 계속 중요한 위치를 차지합니다. Babel 대비 성능 개선을 핵심 가치로 내세우며, “Make the web development faster”라는 목표가 최신 프론트엔드 인프라 트렌드와 잘 맞습니다.

### 실용성 평가
이미 npm, Rust crate, 문서, benchmark, Discord 커뮤니티, sponsor 체계를 갖춘 성숙한 프로젝트라 실무 도입 가능성이 높습니다. 다만 Babel 플러그인 호환성이나 복잡한 커스텀 변환 로직이 있는 프로젝트는 마이그레이션 검증이 필요합니다. 최신 crate 조합이 함께 동작하도록 관리한다는 정책은 Rust 사용자에게 장점이지만, 업데이트 시 `jq`, `cargo upgrade` 등 추가 도구가 필요할 수 있습니다.

---

## 2. [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files)

> Persistent file-based planning for AI coding agents and long-running agentic tasks. Crash-proof markdown plans that survive context loss and /clear, plus a deterministic completion gate and multi-agent shared state on disk. Manus-style. Works with Claude Code, Codex CLI, Cursor, Kiro, OpenCode and 60+ agents via the SKILL.md standard.

- **Stars**: 23,230
- **Language**: Python
- **Topics**: agent-skills, agentic-ai, ai-agents, autonomous-agents, claude, claude-code, claude-skills, codex, coding-agent, context-engineering, copilot, cursor, developer-tools, github-copilot, llm-agents, long-running-agents, manus, multi-agent-systems, pi, planning
- **License**: MIT

### 한줄 요약
`planning-with-files`는 AI coding agent가 긴 작업 중에도 계획과 진행 상태를 잃지 않도록 `task_plan.md`, `findings.md`, `progress.md`를 디스크에 유지하는 파일 기반 planning skill입니다.

### 주요 기능
- `task_plan.md`, `findings.md`, `progress.md` 3-file pattern으로 작업 목표, 조사 내용, 진행 로그를 영속화
- `/clear`, context loss, crash 이후에도 session recovery로 이전 작업 상태 복구
- v3.0.0부터 autonomous mode와 gated mode를 제공해 장기 agent 실행에서 완료 조건을 더 엄격히 관리
- Claude Code, Codex CLI, Cursor, GitHub Copilot, Gemini CLI, Kiro, OpenCode 등 60개 이상 agent를 SKILL.md 표준으로 지원
- SHA-256 attestation, plan isolation, hook 기반 PreToolUse/PostToolUse/Stop 검증 등 안전장치 포함

### 사용 시나리오
여러 단계가 필요한 코드 수정, 리서치, 프로젝트 생성, 장시간 autonomous agent 작업에 적합합니다. 예를 들어 Codex나 Claude Code가 50회 이상 tool call을 수행하는 동안 목표가 흐려지거나 `/clear` 이후 계획이 사라지는 문제를 줄이고, 여러 agent가 같은 디스크 상태를 공유하며 진행 상황을 이어받는 워크플로에 사용할 수 있습니다.

### 기술 스택
주 언어는 Python이며 라이선스는 MIT입니다. 설치는 `npx skills add OthmanAdi/planning-with-files --skill planning-with-files -g`로 제공되고, 내부적으로 markdown 파일, shell/PowerShell hook script, SKILL.md, IDE별 hook 설정을 조합합니다. 현재 README 기준 버전은 `v3.1.0`이며, 테스트 suite는 `180 passed`로 제시되어 있습니다.

### 주목 이유
AI coding agent 사용이 늘면서 “context engineering”과 장기 작업 안정성이 핵심 문제로 떠올랐습니다. 이 프로젝트는 Manus식 파일 기반 working memory를 범용 skill로 구현했고, README 기준 Stars가 `23,230`개에 달합니다. 또한 benchmark에서 `claude-sonnet-4-6` 기준 file-pattern fidelity `96.7%` pass rate, blind A/B `3/3` wins를 제시해 실험적 설득력도 갖췄습니다.

### 실용성 평가
즉시 도입 가능한 수준의 문서와 플랫폼별 adapter가 잘 갖춰져 있습니다. 특히 Claude Code, Codex, Cursor 사용자는 효과를 빠르게 확인할 수 있습니다. 다만 일부 수치가 goal-drift 자체가 아니라 3-file pattern 준수율을 측정한 것이므로 과대 해석은 주의해야 합니다. hook 동작과 agent별 지원 수준도 다르므로, 팀 도입 전에는 gated mode, attestation, plan isolation 설정을 작은 작업에서 먼저 검증하는 것이 좋습니다.

---

## 3. [screenpipe/screenpipe](https://github.com/screenpipe/screenpipe)

> YC (S26) | AI that knows what you've seen, said, or heard. Records everything you do, say, hear 24/7, local, private, secure

- **Stars**: 19,280
- **Language**: Rust
- **Topics**: agents, agi, ai, audio-recording, computer-vision, llm, local-ai, local-first, machine-learning, ml, multimodal, privacy, screen-recording, speech-to-text, vision, ycombinator
- **License**: NOASSERTION

### 한줄 요약
screenpipe는 사용자의 화면, 오디오, 입력 활동을 24/7 로컬에 기록하고 AI가 검색·요약·자동화에 활용할 수 있게 하는 local-first 개인/팀용 AI 메모리 플랫폼입니다.

### 주요 기능
- 화면, 오디오, 접근성 트리, OCR, 키보드 입력, 앱 전환을 이벤트 기반으로 캡처
- 자연어로 과거 화면·대화·작업 내용을 검색하는 AI-powered search 제공
- Claude, Cursor, Cline 등과 연결되는 MCP server 및 localhost REST API 지원
- Pipes라는 markdown 기반 AI agent 시스템으로 회의 요약, 일일 회고, standup 업데이트 자동화
- 앱·윈도우·콘텐츠 타입·시간대별 접근 제어와 optional encryption at rest 제공

### 사용 시나리오
개발자가 Claude Code나 Cursor에 “최근 5분 동안 무엇을 봤는지” 같은 작업 맥락을 제공하거나, 원격 근무자가 Zoom·Google Meet·Teams 대화를 자동 전사해 회의 노트를 만드는 데 적합합니다. 연구자나 지식 노동자는 하루 동안 본 문서, 웹페이지, 대화 기록을 검색 가능한 개인 타임라인으로 보관할 수 있습니다.

### 기술 스택
주 언어는 Rust이며, 데스크톱 앱은 Tauri 기반으로 Rust + TypeScript 구조를 사용합니다. 데이터는 로컬 SQLite와 FTS5에 저장하고, 음성 전사는 로컬 Whisper Large-V3-Turbo 또는 Deepgram을 사용할 수 있습니다. SDK는 Tauri, Electron, Swift가 제공되며 REST API는 기본 `localhost:3030`에서 동작합니다.

### 주목 이유
screenpipe는 19,280 stars를 기록한 프로젝트로, Microsoft Recall, Rewind.ai, Granola 같은 AI memory 제품의 source-available 대안으로 주목받고 있습니다. 05/14에 YC S26 합류를 발표했고, 05/29에는 computer recording data에서 Google, Microsoft, OpenAI 모델보다 우수하다고 주장하는 alpha AI PII model을 공개했으며 소비자 기기에서 9ms로 동작한다고 소개했습니다.

### 실용성 평가
macOS Apple Silicon/Intel, Windows 10/11은 정식 지원하고 Linux는 source build를 지원해 바로 실험하기 좋습니다. 다만 5~10% CPU, 0.5~3GB RAM, 월 5~10GB 또는 README 상단 기준 약 20GB 저장공간을 요구하므로 상시 실행 비용을 고려해야 합니다. 소스는 개인 비상업 용도 무료지만 상업적 사용은 Screenpipe Commercial License가 필요하고, signed desktop app은 월 $25부터 시작합니다.

---

## 4. [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix)

> DeepSeek-native AI coding agent for your terminal. Engineered around prefix-cache stability — leave it running.

- **Stars**: 21,763
- **Language**: Go
- **Topics**: agent, agent-framework, ai-agent, ai-coding, cli, coding-agent, deepseek, developer-tools, ink, llm, prompt-caching, r1, terminal, tool-use, tui, typescript
- **License**: MIT

### 한줄 요약
Reasonix는 DeepSeek에 최적화된 터미널용 AI coding agent로, 긴 개발 세션에서도 prefix cache를 안정적으로 활용해 토큰 비용을 낮추는 Go 기반 단일 바이너리 도구입니다.

### 주요 기능
- `reasonix.toml` 기반 설정으로 provider, model, agent, tool, plugin을 코드 수정 없이 구성
- DeepSeek flash/pro, MiMo preset 및 OpenAI-compatible endpoint 지원
- executor + planner 형태의 two-model 협업 모드 제공
- MCP-compatible stdio JSON-RPC plugin 구조와 built-in tool 자동 등록
- `npm i -g reasonix`, Homebrew, prebuilt archive로 macOS/Linux/Windows `amd64|arm64` 배포

### 사용 시나리오
터미널에서 `reasonix chat`으로 프로젝트 메모리용 `AGENTS.md`를 만들고, `reasonix run "implement the TODOs in main.go"`처럼 코드 수정 작업을 직접 맡길 수 있습니다. 특정 모델을 지정해 테스트 추가, 코드 설명, 리팩터링을 실행하거나, `echo "explain this code" | reasonix run`처럼 파이프라인에 붙여 CLI 자동화 흐름에 통합할 수 있습니다.

### 기술 스택
핵심 구현 언어는 Go이며, Reasonix 1.0은 기존 `0.x` TypeScript 버전을 대체하는 ground-up rewrite입니다. `CGO_ENABLED=0` 단일 정적 바이너리로 배포되고, 외부 의존성은 TOML parser 중심으로 최소화되어 있습니다. 설정 우선순위는 flag, `./reasonix.toml`, 사용자 config, built-in defaults 순서이며, API key는 `DEEPSEEK_API_KEY` 같은 환경변수로만 주입해 config 파일에 저장하지 않습니다.

### 주목 이유
이 레포는 Stars 21,763개를 기록했고, oosmetrics 기준 Agents velocity Top 2, LLMs velocity Top 3, CLI velocity Top 3 배지를 내세우고 있습니다. Claude Code, Cursor, Codex류 터미널 에이전트가 빠르게 확산되는 흐름 속에서, DeepSeek-native와 prefix-cache stability를 전면에 둔 비용 최적화 전략이 차별점입니다. 특히 `main-v2`가 기본 브랜치가 되고 1.0 Go rewrite가 진행되면서 성능과 배포 편의성 측면에서 관심을 끌고 있습니다.

### 실용성 평가
MIT 라이선스, prebuilt binary, npm/Homebrew 설치, Windows code signing까지 갖춰 즉시 시험하기 좋습니다. 다만 DeepSeek API key와 모델 비용 구조를 이해해야 하며, 권한·sandbox·plugin 설정은 Guide를 보고 신중히 구성하는 편이 안전합니다. 1.0 전환기이므로 기존 `0.x` 사용자는 migration guide 확인이 필요합니다.

---

## 5. [arc53/DocsGPT](https://github.com/arc53/DocsGPT)

> Private AI platform for agents, assistants and enterprise search. Built-in Agent Builder, Deep research, Document analysis, Multi-model support, and API connectivity for agents.

- **Stars**: 17,933
- **Language**: Python
- **Topics**: agent-builder, agents, ai, chatgpt, docsgpt, hacktoberfest, hacktoberfest2025, information-retrieval, language-model, llm, machine-learning, natural-language-processing, python, pytorch, rag, react, search, semantic-search, transformers
- **License**: MIT

### 한줄 요약
DocsGPT는 문서·웹·음성 데이터를 기반으로 사내 검색, AI assistant, agent workflow를 구축할 수 있는 Python 기반 오픈소스 private AI 플랫폼입니다.

### 주요 기능
- PDF, DOCX, CSV, XLSX, EPUB, HTML, JSON, PPTX, 이미지, MP3/WAV/M4A 등 폭넓은 포맷 수집 및 분석
- OpenAI, Google, Anthropic 같은 주요 LLM과 Ollama, llama_cpp 등 로컬 모델 지원
- 출처 인용이 포함된 답변 UI로 RAG 기반 문서 질의응답 제공
- API, 도구, 외부 서비스와 연결해 LLM agent가 실제 작업을 수행하도록 구성
- HTML/React chat widget, search tool, Discord/Telegram bot 등 사전 구축된 integration 제공

### 사용 시나리오
기업 내부 문서 검색, 고객지원 챗봇, 개발 문서 assistant, 회의 녹취 검색, Confluence·SharePoint 기반 지식 검색 등에 적합합니다. 민감한 문서를 외부 SaaS에 맡기기 어려운 조직은 Docker 또는 Kubernetes로 자체 배포해 privacy control을 유지하면서 RAG와 agent 기능을 운영할 수 있습니다.

### 기술 스택
주 언어는 Python이며 메인 애플리케이션은 Flask 기반입니다. Frontend는 Vite와 React를 사용하고, 배포는 Docker Compose 및 Kubernetes를 지원합니다. RAG, semantic search, information retrieval, transformers, PyTorch 관련 생태계를 활용하며, Postgres migration, OpenTelemetry observability, BYOM 같은 엔터프라이즈 운영 요소도 로드맵에 반영되어 있습니다.

### 주목 이유
DocsGPT는 17,933 stars와 MIT 라이선스를 가진 성숙한 GenAI 오픈소스 프로젝트입니다. 단순 문서 Q&A를 넘어 Agent Builder, Research mode, API connectivity, SharePoint·Confluence connectors까지 확장하고 있어 “사내 지식 검색 + agent 자동화” 흐름과 잘 맞습니다. 2026년 로드맵에는 conditional node 기반 Agent Workflow Builder, Research mode, BYOM, OpenTelemetry가 이미 완료로 표시되어 있고, Q2 2026에는 RedBeat 기반 agent scheduling이 예정되어 있습니다.

### 실용성 평가
QuickStart는 `./setup.sh` 또는 Windows용 `setup.ps1`로 시작할 수 있고, 실행 후 `http://localhost:5173/`에서 접근하는 구조라 초기 체험 난이도는 낮습니다. 다만 실제 운영에서는 모델 provider, embedding/search 설정, 문서 권한, Kubernetes 배포, API key 관리 등을 신중히 설계해야 합니다. 이미 다양한 connector와 enterprise support 채널을 갖췄기 때문에 PoC를 넘어 사내 AI 검색 플랫폼 후보로 검토할 만합니다.

---
