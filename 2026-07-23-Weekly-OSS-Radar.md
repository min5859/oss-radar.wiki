# Weekly OSS Radar - 2026-07-23

> Auto-generated on 2026-07-23 00:19 KST

---

## 1. [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI)

> OfficeCLI is the first and best Office suite  purpose-built for AI agents to read, edit, and automate Word, Excel, and PowerPoint files. Free, open-source, single binary, no Office installation required.

- **Stars**: 20,952
- **Language**: C#
- **Topics**: agent, ai, claude-code, cli, codex, docx, excel, office, openclaw, pptx, presentation, skills, word, xlsx
- **License**: Apache-2.0

### 한줄 요약
OfficeCLI는 AI agent가 Microsoft Office 설치 없이 `.docx`, `.xlsx`, `.pptx` 파일을 읽고, 생성하고, 수정하도록 만든 C# 기반 오픈소스 단일 바이너리 CLI 도구입니다.

### 주요 기능
- Word, Excel, PowerPoint 파일의 생성·조회·수정·검증을 CLI와 JSON 출력으로 제공
- 내장 HTML/PNG 렌더링 엔진으로 문서를 시각적으로 확인하고 `render → look → fix` 반복 가능
- Excel 350개 이상 함수 자동 계산, pivot table, chart, conditional formatting 등 지원
- `merge`, `dump`, `batch`, resident mode로 템플릿 기반 대량 문서 자동화 지원
- Claude Code, Cursor, GitHub Copilot, VS Code 등 AI agent용 skill 및 MCP server 통합 제공

### 사용 시나리오
OfficeCLI는 보고서, 제안서, 발표자료, 대시보드 같은 Office 문서를 AI agent나 CI/CD 파이프라인에서 자동 생성할 때 적합합니다. 예를 들어 데이터베이스 결과로 Excel 리포트를 만들고, 템플릿 PowerPoint에 고객별 내용을 채우거나, Word 문서의 스타일·표·주석·변경 추적을 자동 점검할 수 있습니다. Docker나 서버처럼 Microsoft Office를 설치하기 어려운 환경에서도 headless 문서 자동화를 수행할 수 있다는 점이 핵심입니다.

### 기술 스택
주 언어는 C#이며 라이선스는 Apache-2.0입니다. 런타임에는 .NET이 내장된 self-contained native binary로 배포되어 별도 Office나 .NET 설치가 필요 없습니다. 내부적으로 OOXML 문서를 다루며, L1 `view`, L2 DOM 명령, L3 raw XML 접근의 3계층 구조를 제공합니다. 렌더링에는 HTML, PNG screenshot, headless browser, KaTeX, Three.js 같은 요소가 포함됩니다.

### 주목 이유
현재 GitHub Stars가 20,952개로 매우 높고, `agent`, `ai`, `claude-code`, `codex`, `mcp`, `office`, `docx`, `xlsx`, `pptx` 등 최근 AI agent 자동화 흐름과 직접 맞물린 토픽을 갖고 있습니다. 기존 `python-docx`, `openpyxl`, `python-pptx`처럼 포맷별 라이브러리를 조합하던 방식을 단일 CLI와 JSON 인터페이스로 통합한 점이 차별화 포인트입니다. 특히 AI가 문서 구조만 읽는 것이 아니라 렌더링 결과를 보고 수정할 수 있게 한 설계가 agentic workflow 트렌드와 잘 맞습니다.

### 실용성 평가
설치 방식은 `curl`, Homebrew, Scoop, npm, GitHub Releases를 모두 지원해 도입 장벽이 낮습니다. Word·Excel·PowerPoint 모두 Read/Modify/Create를 지원하고, live preview, validation, structured error, auto-correction 힌트까지 제공해 실무 자동화에 바로 시험 적용할 만합니다. 다만 Office 문서 포맷은 복잡하므로 고급 레이아웃, 매크로, 특수 Office 호환성은 실제 파일로 검증해야 합니다. 버전은 GitHub Releases 기준 확인이 필요하지만, 기능 범위와 문서화 수준은 초기 실험용을 넘어 자동화 도구로 평가할 수 있습니다.

---

## 2. [tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph)

> Local-first code intelligence graph for MCP and CLI. Builds a persistent map of your codebase so AI coding tools read only what matters, with benchmarked context reductions on reviews and large-repo workflows.

- **Stars**: 25,128
- **Language**: Python
- **Topics**: ai-coding, claude, claude-code, code-review, graphrag, incremental, knowledge-graph, llm, mcp, python, static-analysis, tree-sitter
- **License**: MIT

### 한줄 요약
`code-review-graph`는 코드베이스를 로컬 지식 그래프로 색인해 AI 코딩 도구가 리뷰나 변경 영향 분석 시 필요한 파일만 읽도록 돕는 Python 기반 MCP/CLI 도구입니다.

### 주요 기능
- Tree-sitter 기반 AST 파싱으로 함수, 클래스, import, 호출, 상속, 테스트 관계를 그래프로 저장
- 변경 파일의 caller, dependent, test를 추적하는 blast-radius 분석 제공
- MCP 연동으로 Codex, Claude Code, Cursor, Gemini CLI, GitHub Copilot 등 여러 AI 도구에 컨텍스트 제공
- `detect-changes`, `review-pr`, GitHub Action을 통한 위험도 기반 PR 리뷰 지원
- D3.js 시각화, GraphML, Neo4j Cypher, Obsidian vault, SVG 등 다양한 export 지원

### 사용 시나리오
대형 레포나 monorepo에서 AI에게 코드 리뷰를 맡길 때 유용합니다. 전체 소스 파일을 무작정 읽게 하는 대신 변경된 함수와 영향 범위, 관련 테스트, 실행 흐름만 전달해 토큰 비용과 리뷰 시간을 줄입니다. CI에서는 GitHub Action으로 PR마다 sticky comment를 남기고, `fail-on-risk` 옵션으로 위험 변경을 merge gate로 막을 수 있습니다.

### 기술 스택
주 언어는 Python이며 Python 3.10+가 필요합니다. 핵심 파서는 Tree-sitter이고, 그래프 저장은 `.code-review-graph/` 아래 SQLite 로컬 파일을 사용합니다. 선택적으로 sentence-transformers, Google Gemini, MiniMax, OpenAI-compatible endpoint 기반 vector embedding을 붙일 수 있습니다. MCP compatible 구조이며 CLI 명령은 `code-review-graph build`, `update`, `watch`, `serve`, `detect-changes` 등으로 구성됩니다.

### 주목 이유
이 레포는 Stars 25,128개를 기록한 MIT 라이선스 프로젝트로, `ai-coding`, `claude-code`, `mcp`, `graphrag`, `static-analysis`, `tree-sitter` 같은 현재 AI 개발 도구 생태계의 핵심 키워드를 정면으로 다룹니다. README 기준 6개 실제 오픈소스 레포에서 질문당 median 약 82x 토큰 절감, 최대 528x 절감(fastapi), 평균 impact F1 0.714를 제시해 “AI 코드 리뷰의 컨텍스트 낭비”라는 실질적인 문제를 수치로 공략합니다.

### 실용성 평가
즉시 사용성은 높은 편입니다. `pip install code-review-graph` 후 `install`, `build`만 실행하면 주요 AI 도구 설정을 자동 감지합니다. Python, JavaScript/TypeScript, Go, Rust, Java, C/C++, PHP, Swift, SQL, Terraform, Jupyter 등 언어 지원도 넓습니다. 다만 작은 레포나 단일 파일 변경에서는 그래프 메타데이터가 오히려 과할 수 있고, README도 검색 품질 MRR 0.35, flow detection recall 33%, graph-derived recall의 한계를 명시합니다. 대형 코드베이스와 반복 리뷰 워크플로에서는 실용성이 크지만, 결과는 보수적 영향 분석으로 false positive가 생길 수 있습니다.

---

## 3. [diegosouzapw/OmniRoute](https://github.com/diegosouzapw/OmniRoute)

> Never stop coding. Free MIT AI gateway: one endpoint, 268+ providers (50+ free), 500+ models — Kimi, Claude, GPT, OpenAI, Gemini, GLM, DeepSeek, MiniMax. Works with Claude Code, Codex, Cursor, OpenCode, Cline & Copilot. Quota-aware auto-fallback, RTK+Caveman compression saves 15-95% tokens, MCP/A2A, Desktop/PWA. Built by 500+ contributors

- **Stars**: 24,616
- **Language**: TypeScript
- **Topics**: a2a, ai-agents, ai-gateway, anthropic, claude, claude-code, cline, codex, copilot, cursor, deepseek, free-ai, gemini, kimi, llm-gateway, mcp, openai, openai-proxy, qwen, token-saver
- **License**: MIT

### 한줄 요약
OmniRoute는 Claude Code, Codex, Cursor, Cline, Copilot 같은 AI 코딩 도구를 하나의 OpenAI 호환 엔드포인트로 묶어 278개 AI provider와 500개 이상 모델에 자동 라우팅하는 TypeScript 기반 무료 MIT AI gateway입니다.

### 주요 기능
- 278개 AI provider, 90개 이상 free tier, 40개 이상 free forever provider를 단일 `/v1` 엔드포인트로 통합
- `auto`, `auto/coding`, `auto/cheap` 등 자동 라우팅과 18개 routing strategy 지원
- Quota-aware auto-fallback, circuit breaker, key cooldown, model lockout으로 장애와 quota 초과 시 자동 우회
- RTK + Caveman stacked compression으로 토큰 사용량을 15~95%, 평균 약 89% 절감
- MCP 104 tools, A2A JSON-RPC 2.0, Desktop, PWA, Termux, remote mode 지원

### 사용 시나리오
AI 코딩 도구를 많이 쓰는 개발자가 Claude, GPT, Gemini, DeepSeek, Kimi, Qwen 등을 매번 별도 설정하지 않고 `http://localhost:20128/v1` 하나로 연결할 때 유용합니다. 팀에서는 Quota-Share로 하나의 Codex Pro, Kimi, GLM Coding seat 같은 shared upstream quota를 공정하게 나눌 수 있고, 개인 사용자는 free tier를 묶어 비용을 줄이면서 rate limit에 걸렸을 때 자동 fallback을 받을 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 MIT 라이선스입니다. OpenAI-compatible API proxy, provider catalog, dashboard, routing engine, compression engine, MCP server, A2A protocol, memory 기능을 포함한 구조입니다. README 기준 최신 강조 버전 범위는 v3.8.20에서 v3.8.49이며, Web, Desktop, PWA, Docker, npm 패키지 형태로 제공됩니다.

### 주목 이유
현재 Stars는 24,616개로 이미 큰 관심을 받고 있으며, AI coding agent 확산과 함께 “여러 모델·provider·subscription을 어떻게 싸고 안정적으로 쓸 것인가”라는 문제가 커진 흐름에 정확히 맞닿아 있습니다. 특히 43 provider pools / 460+ models 기준 월 약 1.53B free tokens, 278 providers, 90+ free tiers라는 수치가 강한 차별점입니다.

### 실용성 평가
즉시 실험해볼 가치는 높습니다. Claude Code, Codex, Cursor 등 기존 도구를 바꾸지 않고 endpoint만 바꿔 비용, quota, fallback을 관리할 수 있기 때문입니다. 다만 README의 무료 토큰 수치는 provider 정책 변화에 따라 오르내릴 수 있고, 15 providers는 ToS flag가 있다고 명시되어 있어 업무용 도입 전 각 provider 약관, 보안 설정, key 관리 방식을 확인해야 합니다. 기능 범위가 넓은 만큼 운영 환경에서는 라우팅 정책과 quota 정책을 명확히 제한하는 것이 좋습니다.

---

## 4. [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)

> 数字生命卡兹克开源的 AI Skills 合集 | Agent Skills: neat-freak 洁癖 (docs/memory closeout), hv-analysis, khazix-writer & more — Claude Code, Codex & 40+ agents

- **Stars**: 17,731
- **Language**: Python
- **Topics**: agent-skills, ai-agents, claude, claude-code, codex, developer-tools, llm, skills, vibe-coding
- **License**: MIT

### 한줄 요약
Khazix Skills는 Claude Code, Codex, Cursor 등 40+ Agent에서 바로 사용할 수 있는 실전형 AI Skill 모음입니다.

### 주요 기능
- `storage-analyzer`: Mac / Windows 디스크를 스캔해 정리 우선순위를 🟢🟡🔴 등급으로 제시
- `aihot`: API Key 없이 AI HOT 일간 리포트와 AI 동향을 Agent가 조회
- `neat-freak`: 작업 종료 후 문서, `CLAUDE.md`, `AGENTS.md`, Agent 메모리를 정리·동기화
- `hv-analysis`: 제품, 회사, 개념을 종횡 분석해 10,000~30,000자 PDF 연구 보고서 생성
- `khazix-writer`: 작성자의公众号 스타일을 반영한 장문 글쓰기 Skill 제공

### 사용 시나리오
Agent 기반 개발 환경에서 반복 작업을 자동화하고 싶은 사용자에게 적합합니다. 예를 들어 프로젝트 마무리 시 `/neat`로 문서와 규칙을 정리하거나, 저장 공간 부족 문제를 `storage-analyzer`로 진단할 수 있습니다. AI 뉴스 모니터링, 리서치 보고서 작성, 특정 문체의 장문 콘텐츠 생성에도 활용 가능합니다.

### 기술 스택
주 언어는 Python이며, 레포지토리는 Agent Skills 표준을 따르는 `SKILL.md` 기반 구조입니다. Claude Code, Codex, Qoder, Kimi Code, iFlow, CodeBuddy, Cursor 등 40+ Agent 호환성을 강조합니다. 라이선스는 MIT이고, 각 Skill은 독립적으로 설치해 사용할 수 있습니다.

### 주목 이유
이 레포는 현재 17,731 stars를 기록하고 있으며, `agent-skills`, `ai-agents`, `claude-code`, `codex`, `developer-tools`, `vibe-coding` 같은 최근 AI 개발 워크플로우 핵심 토픽을 직접 겨냥합니다. 단순 프롬프트 모음이 아니라, 작성자가 실제 프로젝트에서 매일 사용하며 검증한 Skill을 공개했다는 점이 관심을 끕니다.

### 실용성 평가
즉시 사용성은 높은 편입니다. Claude Code나 Codex에서 GitHub URL을 지정해 Skill 설치를 요청하면 바로 쓸 수 있고, Skill 미지원 Agent에서도 `SKILL.md`를 규칙 파일처럼 붙여 사용할 수 있습니다. 다만 일부 기능은 로컬 파일 접근이나 삭제 후보 제시처럼 민감한 작업을 포함하므로 권한과 실행 범위를 확인해야 합니다. Windows 지원은 코드 준비 상태로 보이며, README상 macOS가 더 충분히 실사용 검증된 것으로 보입니다.

---

## 5. [AsyncFuncAI/deepwiki-open](https://github.com/AsyncFuncAI/deepwiki-open)

> Open Source DeepWiki: AI-Powered Wiki Generator for GitHub/Gitlab/Bitbucket Repositories. Join the discord: https://discord.gg/gMwThUMeme

- **Stars**: 17,399
- **Language**: Python
- **Topics**: ai, codex, gemini, github, grok-cli, ollama, open-source, openai, openrouter, self-hosted, wiki
- **License**: MIT

### 한줄 요약
DeepWiki-Open은 GitHub, GitLab, Bitbucket 레포지토리를 입력하면 코드 구조를 분석해 AI 기반 대화형 Wiki 문서와 다이어그램을 자동 생성하는 오픈소스 도구입니다.

### 주요 기능
- 레포지토리 코드 구조 자동 분석
- 프로젝트 문서와 Wiki 페이지 자동 생성
- 코드 흐름과 아키텍처를 설명하는 시각적 다이어그램 생성
- GitHub, GitLab, Bitbucket 레포지토리 지원
- self-hosted 환경과 다양한 AI provider 연동을 지향

### 사용 시나리오
새로운 오픈소스 프로젝트를 빠르게 파악해야 하는 개발자, 사내 레거시 코드베이스의 구조를 문서화하려는 팀, 온보딩 자료를 자동 생성하려는 엔지니어링 조직에 적합합니다. 예를 들어 대형 GitHub 레포를 처음 인수한 팀이 README만으로는 부족한 구조 설명, 주요 모듈 관계, 동작 흐름을 Wiki 형태로 만들 때 활용할 수 있습니다.

### 기술 스택
주요 언어는 Python이며, 토픽 기준으로 ai, codex, gemini, grok-cli, ollama, openai, openrouter 등 여러 LLM 생태계와의 연결을 염두에 둔 프로젝트입니다. 아키텍처는 레포지토리 소스 수집, 코드 구조 분석, 문서 생성, 다이어그램 생성, Wiki UI 구성으로 이어지는 자동화 파이프라인에 가깝습니다. 라이선스는 MIT입니다.

### 주목 이유
17,399 stars를 기록하고 있으며, “코드를 읽는 AI”에서 “코드베이스를 설명 가능한 지식 베이스로 변환하는 AI”로 관심이 이동하는 흐름과 잘 맞습니다. 특히 DeepWiki류 도구에 대한 수요가 커지는 상황에서, 특정 상용 서비스에 의존하지 않고 open-source, self-hosted 방식으로 유사 기능을 실험할 수 있다는 점이 주목 포인트입니다.

### 실용성 평가
README 기준 기능 설명은 명확하지만, “Deepwiki-Open 2.0 / Grok Wiki is now live”와 별도 다운로드 링크가 강조되어 있어 현재 GitHub 저장소 자체가 최신 제품의 전체 구현인지 확인이 필요합니다. stars 수와 MIT 라이선스는 긍정적이며, 문서 자동화 실험에는 바로 검토할 가치가 큽니다. 다만 실제 도입 전에는 지원 AI provider, 비용 구조, 대형 레포 처리 성능, 비공개 코드 사용 시 보안 정책을 반드시 점검해야 합니다.

---
