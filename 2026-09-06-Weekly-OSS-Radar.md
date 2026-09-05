# Weekly OSS Radar - 2026-09-06

> Auto-generated on 2026-09-06 05:02 KST

---

## 1. [xx025/carrot](https://github.com/xx025/carrot)

> AI 工具导航大全，帮你快速筛选免费、实用、高效的网站资源

- **Stars**: 17,183
- **Topics**: ai, chat, chatgpt, openai

### 한줄 요약

`xx025/carrot`은 무료·실용적인 AI 서비스와 도구를 분야별로 정리해 빠르게 탐색할 수 있게 만든 중국어 중심의 AI 도구 디렉터리입니다.

### 주요 기능

- ChatGPT, Gemini, Claude, DeepSeek 등 주요 AI 서비스를 한곳에서 안내합니다.
- 범용 AI 비서, 지능형 검색, Agent, 개발·창작 도구, 산업별 응용 서비스를 분류합니다.
- 🆕·⭐·😄·🔑·✈️ 표기로 업데이트 여부, 추천, 무료 이용, 로그인 필요, 해외망 필요 여부를 표시합니다.
- GitHub Issues를 통해 신규 사이트 제보, 접속 불가 신고, 정보 정정을 받습니다.
- 별도 웹사이트 `cc.ai55.cc`에서 목록을 탐색할 수 있습니다.

### 사용 시나리오

특정 목적에 맞는 AI 서비스를 빠르게 비교하거나, 공식 서비스와 무료 대체 도구를 찾을 때 유용합니다. AI 입문자는 주요 서비스를 둘러보는 시작점으로 활용할 수 있고, 개발자·콘텐츠 제작자는 새로운 코딩, 검색, 이미지·영상 생성 도구를 발굴하는 북마크 모음으로 사용할 수 있습니다.

### 기술 스택

README는 HTML 표와 Markdown을 조합한 정적 카탈로그 형태이며, 각 항목에 favicon, 서비스명, 설명, 상태 표식, 외부 링크를 담습니다. 제공된 정보에는 주 언어와 빌드 프레임워크가 명시되지 않았고, 실행형 라이브러리나 API라기보다 데이터 큐레이션 저장소에 가깝습니다. 버전과 성능 지표도 별도로 제공되지 않습니다.

### 주목 이유

현재 17,183 Stars를 확보한 대규모 AI 링크 모음이며, README의 인기 목록에는 12개, 범용 비서·검색 부문에는 제공된 범위 기준 80개 서비스가 수록되어 있습니다. 생성형 AI 시장이 Chatbot에서 Agent, 검색, 코딩, 이미지·영상 제작으로 확장되는 가운데 신규 서비스에 🆕 표시를 붙여 갱신한다는 점이 관심을 끄는 요인입니다.

### 실용성 평가

설치 없이 바로 활용할 수 있어 탐색용으로는 실용적입니다. 다만 라이선스가 명시되지 않아 목록 데이터의 재배포·상업적 이용 조건이 불분명합니다. 비공식 미러, 계정 공유, 무료 접속 사이트도 포함되므로 개인정보·결제정보 입력, 서비스 약관 위반, 보안 및 지속 가능성 문제에 주의해야 하며, 중요한 작업에는 가급적 공식 서비스 링크를 사용하는 편이 안전합니다.

---

## 2. [KnockOutEZ/wigolo](https://github.com/KnockOutEZ/wigolo)

> The go-to web for your AI coding agent — local-first search, fetch, crawl & research over MCP. No API keys, no cloud, $0/query. Public beta.

- **Stars**: 5,064
- **Language**: TypeScript
- **Topics**: agent, ai, ai-agent, claude, cli, developer-tools, local-first, mcp, mcp-server, metasearch, model-context-protocol, nodejs, privacy, rag, search, search-engine, typescript, web-crawler, web-scraping, web-search
- **License**: NOASSERTION

### 한줄 요약
wigolo는 AI 코딩 에이전트에 검색·수집·크롤링·리서치 기능을 제공하는 로컬 우선 MCP/REST 웹 인텔리전스 도구입니다.

### 주요 기능
- 18개 검색 엔진의 결과를 융합하고 ML 재정렬과 근거별 점수를 제공합니다.
- 일반 HTTP부터 headless browser까지 단계적으로 전환해 웹페이지·PDF·SPA를 수집합니다.
- BFS·DFS·sitemap 기반 크롤링과 JSON-LD, 표, 사용자 정의 JSON Schema 추출을 지원합니다.
- 검색 결과를 로컬 키워드·벡터 색인에 저장하며 유사 문서 검색, 변경 비교, webhook 감시를 제공합니다.
- `research`와 `agent`가 질의를 분해하고 자료를 수집해 출처가 포함된 결과를 생성합니다.

### 사용 시나리오
Claude Code, Cursor, Codex 등에서 최신 문서와 기술 자료를 조사하거나, 사내 RAG·n8n·LangChain 같은 에이전트에 웹 검색 계층을 붙일 때 유용합니다. 검색·수집·캐시는 API key 없이 쓸 수 있으며, 종합 답변은 Gemini 등 외부 LLM이나 Ollama를 선택적으로 연결할 수 있습니다.

### 기술 스택
TypeScript와 Node.js 20 이상을 기반으로 단일 프로세스가 MCP JSON-RPC, REST, CLI를 제공합니다. TypeScript·Python SDK와 Docker를 지원하며, 로컬 cache·embedding·reranker 및 browser pool을 지연 로딩합니다. 설치에는 약 1.5GB의 디스크가 필요합니다.

### 주목 이유
5,064 stars를 확보했고 Trendshift에 노출된 public beta 프로젝트입니다. 유료·종량제 웹 검색 API를 대체하는 `$0/query`, 로컬 데이터 보관, 설명 가능한 점수와 byte-offset 근거 제시는 비용·개인정보·출처 검증을 중시하는 AI agent 흐름과 잘 맞습니다.

### 실용성 평가
문서화, 설치 자동화, 진단 명령과 7,600개 테스트를 갖춰 즉시 시험할 만하지만 아직 public beta입니다. 공개 검색 엔진의 차단·품질 변동과 로컬 자원 사용량을 고려해야 합니다. README는 AGPL-3.0-only로 명시하므로, 수정본을 네트워크 서비스로 운영할 때 소스 공개 의무를 확인해야 합니다. 제공 메타데이터의 `NOASSERTION`과 차이가 있어 실제 LICENSE 파일을 기준으로 검토하는 것이 안전합니다.

---

## 3. [RICHQAQ/PasteMD](https://github.com/RICHQAQ/PasteMD)

> 一键将 Markdown 和网页 AI 对话（ChatGPT/DeepSeek等）完美粘贴到 Word、WPS 和 Excel 的效率工具 | One-click paste Markdown and AI responses (ChatGPT/DeepSeek) into Word, WPS, and Excel perfectly.

- **Stars**: 5,241
- **Language**: Python
- **Topics**: ai, chatgpt, clipboard, converter, deepseek, excel, latex, markdown, pandoc, productivity, python, word, wps
- **License**: AGPL-3.0

### 한줄 요약
PasteMD는 Markdown과 ChatGPT·DeepSeek 등 AI 웹페이지의 답변을 서식과 수식 손상 없이 Word, WPS, Excel에 붙여 넣도록 돕는 생산성 도구입니다.

### 주요 기능
- 기본 단축키 `Ctrl+Shift+B`로 클립보드의 Markdown·HTML을 DOCX로 변환해 현재 커서 위치에 삽입합니다.
- Markdown 표를 자동 인식해 Excel에 붙여 넣고 굵게, 기울임, 코드 등의 서식을 유지합니다.
- LaTeX 호환 문법과 단독 `$...$` 수식 블록을 보정하며, 변환 유형별 Pandoc Filter를 지원합니다.
- 대상 애플리케이션과 창 제목에 따라 HTML, Markdown, LaTeX, 파일 붙여넣기 작업을 선택할 수 있습니다.
- 시스템 트레이에서 단축키, 알림, 파일 보존, 대상 앱이 없을 때의 동작 등을 설정합니다.

### 사용 시나리오
논문이나 보고서를 작성하면서 AI 답변의 표·코드·수식을 Word/WPS로 옮기거나, Markdown 표를 Excel 데이터로 재사용할 때 유용합니다. Overleaf에는 LaTeX로, 메신저에는 변환 파일로 붙여 넣는 등 앱별 자동화에도 활용할 수 있습니다.

### 기술 스택
주 언어는 Python이며 권장 버전은 3.12 이상입니다. 클립보드 입력을 Pandoc 기반 변환 파이프라인으로 처리하고, 전면 앱 감지와 전역 단축키를 결합한 트레이 애플리케이션 구조입니다. PyInstaller로 단일 GUI 실행 파일을 만들며, 설치판에는 Pandoc이 포함됩니다. Mermaid 변환은 Node.js 기반 `mermaid-filter`를 선택적으로 연동합니다.

### 주목 이유
현재 GitHub Star 5,241개를 확보했고 HelloGitHub 추천 및 Trendshift 일간 배지에 노출되고 있습니다. 생성형 AI 답변을 업무 문서로 옮길 때 발생하는 수식 깨짐과 표 재작업이라는 보편적 불편을 한 번의 단축키로 해결한다는 점이 성장 동력입니다. ChatGPT, DeepSeek, Gemini, Grok, Claude 등 주요 서비스의 호환성 결과를 공개한 점도 신뢰도를 높입니다.

### 실용성 평가
통합 설치 파일이 제공되어 Windows의 Word/WPS/Excel 환경에서는 즉시 사용하기 쉽습니다. 다만 일부 사이트는 HTML 복사 시 수식이 누락되고, ChatGPT의 수식 포함 Markdown은 코드로 표시될 수 있습니다. 앱·클립보드 자동화 특성상 환경별 검증이 필요하며, 소스 수정이나 네트워크 서비스 형태로 배포할 경우 AGPL-3.0 의무도 확인해야 합니다.

---

## 4. [builderz-labs/mission-control](https://github.com/builderz-labs/mission-control)

> Self-hosted control plane for AI agents: dispatch tasks, review runs, track spend, and operate OpenClaw, Claude Code, Codex, and other runtimes.

- **Stars**: 6,172
- **Language**: TypeScript
- **Topics**: agent-observability, agent-operations, agent-orchestration, ai-agents, claude-code, codex, developer-tools, mcp, nextjs, open-source, openclaw, self-hosted, sqlite, task-management, typescript
- **License**: MIT

### 한줄 요약
Mission Control은 여러 AI agent의 작업 배정, 실행 관찰, 품질 검토, 비용 추적을 하나의 로컬 대시보드에서 수행하는 self-hosted control plane입니다.

### 주요 기능
- 작업을 접수·할당·실행·검토하며, Aegis 승인과 완료 증빙까지 관리
- OpenClaw, Claude Code, Codex, CrewAI, LangGraph, AutoGen 등 다양한 runtime 연동
- 실행 로그, heartbeat, token 사용량, 비용, 실패, 경고를 통합 관찰
- 역할·API key·승인·감사 기록과 memory·skill registry 관리
- Web UI, CLI, MCP, REST/OpenAPI, WebSocket, SSE 인터페이스 제공

### 사용 시나리오
여러 agent와 runtime을 함께 운용하면서 작업 담당자, 실행 결과, 승인 여부, 누적 비용을 추적해야 하는 팀에 적합합니다. 연구·개발 업무를 agent별 queue로 배정하거나 정기 작업을 cron으로 생성하고, 실패한 실행의 tool call과 검증 증거를 조사할 수 있습니다. 반면 단일 agent만 사용하는 개인 환경에는 다소 무거울 수 있습니다.

### 기술 스택
Next.js 16 App Router, React 19, TypeScript 5를 중심으로 Tailwind CSS 4, Zustand, Recharts, xterm.js를 사용합니다. 상태는 WAL mode의 SQLite와 better-sqlite3에 저장하며 Zod로 입력을 검증합니다. Vitest, Playwright, ESLint, TypeScript 검사와 API parity 검증을 갖췄습니다. Node.js 22 이상과 pnpm이 필요하며 Docker multi-architecture image도 제공합니다.

### 주목 이유
6,172 stars를 확보한 MIT 라이선스 프로젝트로, AI agent 활용이 단일 CLI 실행에서 다중 agent 운영·관찰·거버넌스로 확장되는 흐름을 잘 반영합니다. 특정 agent framework에 종속되지 않고 Claude Code와 Codex 등을 한곳에서 제어하며, self-hosted 방식으로 데이터와 비용 정보를 직접 보유할 수 있다는 점이 매력적입니다.

### 실용성 평가
로컬 설치 스크립트와 Docker Compose, REST API, CLI, MCP 문서가 제공되어 즉시 시험할 수 있습니다. 다만 현재 alpha 단계이므로 release 간 API·schema·설정 변경 가능성이 큽니다. 외부 네트워크에 공개할 때는 TLS reverse proxy, `MC_ALLOWED_HOSTS`, hardened Compose 구성이 필요하며 runtime별 adapter 지원 깊이도 동일하지 않습니다. 프로덕션 도입 전 보안 지침과 호환 범위를 반드시 검증해야 합니다.

---

## 5. [darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)

> AI agent framework for plan-first development workflows with approval-based execution. Multi-language support (TypeScript, Python, Go, Rust) with automatic testing, code review, and validation built for OpenCode

- **Stars**: 4,825
- **Language**: TypeScript
- **Topics**: ai-agents, ai-agents-framework, ai-t, automation, code-generation, code-validation, developer-tools, opencode, prompt-engineering
- **License**: MIT

### 한줄 요약
OpenAgents Control(OAC)은 프로젝트의 코딩 패턴을 학습한 AI agent가 구현 계획을 먼저 제안하고, 사용자 승인 후 테스트·검토·검증까지 수행하도록 설계된 OpenCode 기반 개발 프레임워크입니다.

### 주요 기능
- ContextScout가 기술 스택, 명명 규칙, 보안 기준 등 프로젝트별 패턴을 찾아 코드 생성에 반영합니다.
- 파일 수정, 명령 실행, subagent 위임 전에 Approval Gate를 적용해 개발자가 변경을 통제합니다.
- OpenAgent·OpenCoder와 TestEngineer·CodeReviewer·ExternalScout 등 전문 agent를 조합합니다.
- Markdown 파일로 agent 동작을 직접 편집하고 팀 공통 context를 Git에 저장할 수 있습니다.
- MVI(Minimal Viable Information) 방식의 선택적 context 로딩으로 README 기준 8,000 tokens를 750 tokens까지 줄입니다.

### 사용 시나리오
Next.js API, 인증 기능, 대규모 리팩터링처럼 기존 아키텍처와 규칙을 정확히 따라야 하는 작업에 적합합니다. 팀의 `.opencode/context/`를 저장소에서 공유하면 신규 구성원도 동일한 패턴으로 코드를 생성할 수 있습니다. 반면 승인 없이 빠르게 실행되는 완전 자율형 agent가 필요한 경우에는 맞지 않습니다.

### 기술 스택
주 언어는 TypeScript이며 OpenCode CLI와 Bash 3.2+, Git을 기반으로 합니다. TypeScript·Python·Go·Rust·C# 등을 지원하고 Claude·GPT·Gemini·MiniMax 및 local model과 연동됩니다. 계획, 승인, 점진적 구현, test·type check·code review로 이어지는 다단계 agent 아키텍처이며, Claude Code plugin도 Beta로 제공합니다.

### 주목 이유
4,825 stars를 확보한 MIT 프로젝트로, 단순 코드 생성보다 조직의 개발 규칙 준수와 인간의 통제를 강조합니다. AI coding agent 시장이 자율 실행 중심으로 확대되는 가운데, 반복 가능한 결과·모델 비종속성·token 비용 절감을 함께 내세운 점이 차별화 요소입니다.

### 실용성 평가
한 줄 설치와 기본 모델 설정만으로 시작할 수 있어 도입 장벽은 낮습니다. 특히 규칙이 정립된 production 팀에는 실용적이지만, 최상의 결과를 내려면 10~15분가량 context를 구성해야 합니다. Python·Go·Rust는 TypeScript보다 검증 범위가 작고 Claude Code plugin은 Beta이므로, 실제 적용 전 별도 branch에서 보안 권한과 생성 결과를 검증하는 것이 안전합니다.

---
