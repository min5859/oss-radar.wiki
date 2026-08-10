# Weekly OSS Radar - 2026-08-11

> Auto-generated on 2026-08-11 05:02 KST

---

## 1. [paperclipai/paperclip](https://github.com/paperclipai/paperclip)

> The open-source app everyone uses to manage agents at work

- **Stars**: 76,374
- **Language**: TypeScript
- **License**: MIT

### 한줄 요약
Paperclip은 여러 AI agent를 조직도·목표·예산·권한 체계로 묶어 실제 팀처럼 운영하는 오픈소스 업무 오케스트레이션 플랫폼입니다.

### 주요 기능
- Claude Code, Codex, Cursor, OpenClaw, Bash, HTTP bot 등 다양한 agent를 하나의 조직에서 통합 관리
- 회사 목표와 연결된 ticket, 위임, blocker, 승인·검토 절차 및 변경 불가능한 감사 기록 제공
- heartbeat와 이벤트 트리거를 통한 정기·상시 작업 실행, 세션 상태 유지 및 실패 자동 복구
- agent·프로젝트·모델별 비용 추적, 월별 예산과 초과 시 hard stop 지원
- 여러 회사를 한 배포 환경에서 운영하며 데이터·비밀정보·감사 이력을 회사별로 격리

### 사용 시나리오
여러 Claude Code 세션이나 서로 다른 provider의 agent를 동시에 운용하는 개발팀에 적합합니다. 예를 들어 CEO·개발자·디자이너·마케터 역할을 agent에 부여하고, 제품 출시나 매출 목표를 하위 작업으로 분해해 24시간 수행하도록 할 수 있습니다. 고객 지원, 정기 리포트, 소셜 미디어 운영 같은 반복 업무도 cron·webhook으로 자동화하면서 사람이 전략과 결과를 승인할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 Node.js 20+ 서버와 React UI로 구성됩니다. pnpm 9.15+를 사용하고, 로컬에서는 embedded PostgreSQL을 자동 생성하며 운영 환경에서는 외부 PostgreSQL을 연결할 수 있습니다. Vitest와 Playwright로 테스트하고, OpenTelemetry 추적, MCP server, plugin worker, git worktree 기반 격리 실행을 지원합니다.

### 주목 이유
GitHub Star 76,374개를 확보한 점은 단순한 agent 실행기를 넘어 ‘AI 조직 운영체제’ 수요가 커지고 있음을 보여줍니다. 특히 multi-agent 환경에서 부각되는 비용 폭주, 중복 작업, 문맥 유실, 권한 통제 문제를 조직도·예산·감사·승인이라는 익숙한 경영 모델로 해결한 접근이 돋보입니다.

### 실용성 평가
MIT 라이선스이며 `npx paperclipai onboard --yes`로 빠르게 시험할 수 있어 도입 장벽이 낮습니다. 핵심 roadmap 다수가 완료되어 기능 범위도 넓지만 Memory, Work Queues, Desktop App 등은 아직 예정 상태입니다. 기본 telemetry가 활성화되므로 민감한 환경에서는 비활성화 설정이 필요하며, 설치 스크립트는 검토하거나 release·commit 고정본을 사용하는 편이 안전합니다. 단일 agent보다는 다수 agent를 실제 업무에 지속 운용하는 팀에서 가치가 큽니다.

---

## 2. [vitali87/code-graph-rag](https://github.com/vitali87/code-graph-rag)

> The ultimate RAG for your monorepo. Query, understand, and edit multi-language codebases with the power of AI and knowledge graphs

- **Stars**: 3,459
- **Language**: Python
- **Topics**: ai, ast, claude-code, code-analysis, code-understanding, codebase-search, developer-tools, graph-database, knowledge-graph, llm, mcp, mcp-server, memgraph, monorepo, multi-language, python, rag, retrieval-augmented-generation, semantic-search, tree-sitter
- **License**: MIT

### 한줄 요약
Code-Graph-RAG는 다중 언어 모노레포를 지식 그래프로 변환해 자연어로 검색·이해·수정·최적화할 수 있게 하는 오픈소스 코드 분석 RAG 도구입니다.

### 주요 기능
- Tree-sitter로 함수·클래스·메서드·모듈과 호출·참조 관계를 추출해 Memgraph에 저장
- 자연어 질문을 Cypher로 변환하고 실제 코드 구조에 근거한 답변과 소스 검색 제공
- AST 기반 정밀 패치, 변경 전 diff 미리보기, 코딩 규칙에 따른 최적화 지원
- 호출 그래프 기반 미사용 코드 탐지와 `FLOWS_TO` 간선 기반 데이터 흐름·오염 추적
- ast-grep 패턴을 이용한 저장소 전체 구조적 검색·치환 및 MCP 도구 연동

### 사용 시나리오
대규모 모노레포의 구조 파악, 신규 개발자 온보딩, 영향 범위 분석, 미사용 코드 정리, 보안성 데이터 흐름 추적에 적합합니다. Claude Code 등 MCP 클라이언트에 연결하면 AI 에이전트가 코드베이스를 직접 조회하고 안전하게 수정하도록 구성할 수 있습니다.

### 기술 스택
주 언어는 Python이며 Tree-sitter, ast-grep, Memgraph, Qdrant, Cypher 기반으로 구성됩니다. Python·TypeScript·TSX·JavaScript·Rust·Go·Java·C·C++·C#·PHP·Lua·Dart를 완전 지원하고, Scala는 개발 중이며 Ruby는 구조 분석을 지원합니다. PyPI의 `code-graph-rag` 패키지로 배포되며 Docker, cmake, ripgrep이 필요합니다.

### 주목 이유
현재 3,459 stars를 확보했으며, 단순 임베딩 검색을 넘어 코드의 구조·관계·데이터 흐름을 결합한 Graph RAG라는 점이 돋보입니다. 최근 Ruby 확장 계층, AST 구조 검색·치환, C#·Java·C·Go 데이터 흐름 추적이 추가돼 AI 코딩 에이전트와 대형 코드베이스 분석 수요에 부합합니다.

### 실용성 평가
CLI, MCP Server, Python SDK, 실시간 업데이트와 문서가 마련돼 즉시 시험할 수 있고 MIT 라이선스로 활용 제약도 낮습니다. 다만 Memgraph·Qdrant용 Docker 인프라와 AI 모델 설정이 필요하며, `--clean`은 공유 그래프의 모든 프로젝트를 삭제하므로 운영 환경에서 특히 주의해야 합니다.

---

## 3. [semantica-agi/semantica](https://github.com/semantica-agi/semantica)

> Graph-Native Infrastructure for Context and Accountable AI Systems

- **Stars**: 3,971
- **Language**: Python
- **Topics**: agent-memory, ai, ai-governance, ai-infrastructure, artificial-intelligence, context-engineering, context-graphs, data-engineering, decision-intelligence, developer-tools, explainable-ai, generative-ai, graph-rag, knowledge-graph, llm, ontology, provenance, python, reasoning, semantic-search
- **License**: MIT

### 한줄 요약
Semantica는 기업 데이터를 Context Graph와 Knowledge Graph로 변환해 AI의 판단 근거·인과관계·출처를 추적하는 오픈소스 Graph-Native 인프라입니다.

### 주요 기능
- AI의 결정과 원인, 결과를 그래프 객체로 기록하고 유사 결정 검색·영향 분석·정책 검증 지원
- W3C PROV-O 기반 데이터 계보와 감사 기록을 JSON, CSV, RDF 형식으로 내보내기
- Forward Chaining, Rete, Datalog, SPARQL을 이용한 결정론적 추론과 설명 가능한 경로 제공
- 문서 수집부터 NER, 관계·이벤트 추출, 충돌 탐지, 중복 병합, Knowledge Graph 구축까지 통합
- Neo4j, Oxigraph, AWS Neptune, FAISS, Qdrant 등 RDF·LPG·Vector Store 백엔드 교체 지원

### 사용 시나리오
금융 대출 심사, 의료 처방 검토, 법률·정부 시스템처럼 AI 결정의 근거를 사후 감사해야 하는 환경에 적합합니다. Databricks나 Snowflake의 기존 데이터를 외부 SaaS로 반출하지 않고 그래프로 구성하거나, 여러 AI Agent가 출처와 결정 이력을 공유하는 Context 계층으로 활용할 수 있습니다.

### 기술 스택
주 언어는 Python이며 Python 3.8 이상과 `pip install semantica` 설치를 지원합니다. 확인 예시의 버전은 0.6.0이고 라이선스는 MIT입니다. SHACL·OWL·SKOS·PROV-O 등 W3C 표준을 채택했으며 REST API, MCP, CLI, Agno 연동과 self-hosting을 제공합니다. 각 파이프라인 모듈을 독립적으로 가져다 쓸 수 있는 교체형 아키텍처가 특징입니다.

### 주목 이유
현재 3,971 Stars를 확보했으며, 단순 Vector DB·RAG가 제공하지 못하는 결정 이력, 충돌 탐지, 시점별 그래프 복원, 규제 대응형 감사 기록을 한 플랫폼에 묶었습니다. 설명 가능한 AI와 AI governance 수요가 커지는 흐름에서 “Open Source Palantir for AI Agents”라는 명확한 포지셔닝도 주목도를 높입니다.

### 실용성 평가
Quick Start와 폭넓은 커넥터가 있어 PoC에는 즉시 적용할 수 있고, self-hostable 구조와 vendor lock-in 방지는 기업 환경에 유리합니다. 다만 기능 범위가 넓어 초기 모델링과 운영 구성이 복잡할 수 있으며, README가 명시한 Rete 조건 매처의 단순화 제약 때문에 실제 규제·컴플라이언스 판정에는 별도 검증이 필요합니다.

---

## 4. [tasks/tasks](https://github.com/tasks/tasks)

> Bringing Astrid Tasks back from the dead

- **Stars**: 5,471
- **Language**: Kotlin
- **Topics**: android, compose-multiplatform, productivity
- **License**: GPL-3.0

### 한줄 요약

Tasks는 2013년 종료된 생산성 서비스 Astrid의 오픈소스 Android 앱을 계승해, 현대적인 멀티플랫폼 할 일 관리 도구로 발전시킨 프로젝트입니다.

### 주요 기능

- 할 일 생성·정리·추적을 지원하는 생산성 중심 애플리케이션
- Google Play와 F-Droid를 통한 Android 앱 배포
- macOS·Linux용 데스크톱 알파 버전 제공
- Pebble 스마트워치용 앱을 Rebble 및 Repebble 스토어에서 지원
- APK 해시, macOS Team ID, Linux 저장소 공개 키를 통한 배포 파일 검증 지원

### 사용 시나리오

개인 일정과 반복 업무를 한곳에서 관리하거나, 폐쇄형 서비스 대신 직접 검증할 수 있는 오픈소스 할 일 앱이 필요할 때 적합합니다. Android를 중심으로 사용하면서 데스크톱이나 Pebble 기기까지 연계하려는 사용자에게도 유용합니다. 조직에서는 GPL-3.0 조건에 따라 내부 요구에 맞게 기능을 수정하거나 자체 배포할 수 있습니다.

### 기술 스택

주요 언어는 Kotlin이며 `android`, `compose-multiplatform`, `productivity` 토픽을 사용합니다. Android 앱을 기반으로 macOS와 Linux까지 확장하는 멀티플랫폼 구조가 특징입니다. GitHub Actions로 빌드를 자동화하고 Weblate를 통해 번역을 관리합니다. 배포 채널별 SHA-256·SHA-1 서명값과 Linux APT 저장소 키도 공개합니다.

### 주목 이유

5,471 Stars를 확보한 장수 오픈소스 프로젝트로, 종료된 Astrid를 커뮤니티 중심으로 부활시켰다는 역사성이 돋보입니다. 최근 오픈소스 생산성 도구와 로컬 중심 앱에 대한 관심이 커지는 가운데, Compose Multiplatform 기반의 데스크톱 확장과 Pebble 생태계 지원은 차별화 요소입니다.

### 실용성 평가

Android 버전은 Google Play와 F-Droid에서 바로 설치할 수 있어 실사용 가능성이 높습니다. 반면 데스크톱 버전은 아직 알파 단계이므로 오류나 기능 부족을 예상해야 합니다. GPL-3.0 라이선스의 배포 의무를 확인해야 하며, 설치 파일은 공식 링크와 공개된 서명값으로 검증하는 것이 안전합니다.

---

## 5. [KunAgent/Kun](https://github.com/KunAgent/Kun)

> Local-first AI agent workspace for coding, writing, design, research, and automation — one runtime for desktop GUI and TUI.

- **Stars**: 6,070
- **Language**: TypeScript
- **Topics**: agentic-workflow, ai-agent, ai-assistant, ai-design, automation, coding-agent, deepseek, desktop-app, electron, llm, local-first, mcp, multi-agent, openai-compatible, productivity, react, tui, typescript, writing-assistant
- **License**: NOASSERTION

### 한줄 요약
Kun은 코딩·글쓰기·디자인·리서치·자동화를 하나의 로컬 환경에서 수행하며, 데스크톱 GUI와 터미널 TUI가 동일한 실행 상태를 공유하는 AI Agent 작업대입니다.

### 주요 기능
- `kun serve` 기반의 단일 런타임으로 GUI·TUI·백그라운드 작업·모바일 연결 간 스레드, 계획, 승인 및 기록 공유
- Code, Write, Design, Research 작업 공간과 Markdown·PDF·DOCX·PPTX 등 결과물 생성 지원
- Plan, Todo, Diff, 테스트, 브라우저 작업 및 `/review`를 연결해 요구사항부터 검수까지 추적
- 복잡한 작업을 하위 Agent에 배분하고 검증하는 실험적 Agent Graph 제공
- Schedule, Loop, Hook, MCP, Skills, `.kunx` Extension을 통한 자동화와 확장 지원

### 사용 시나리오
개발자는 실제 저장소의 기능 구현과 코드 리뷰를, 작성자는 자료 정리와 문서 제작을, 디자이너는 인터랙티브 프로토타입과 디자인 시스템 구축을 수행할 수 있습니다. 반복 업무는 예약 실행하고, 여러 파일과 단계가 얽힌 작업은 Agent Graph로 분담·감독하는 용도에 적합합니다.

### 기술 스택
주 언어는 TypeScript이며 React와 Electron 기반의 크로스 플랫폼 데스크톱 앱 및 TUI 구조를 채택했습니다. macOS Apple Silicon·Intel, Windows x64, Linux x64를 지원하며 소스 실행에는 Node.js 22.19+가 필요합니다. OpenAI·Anthropic 호환 API, Ollama 등 자체 호스팅 모델과 MCP를 폭넓게 연결할 수 있습니다.

### 주목 이유
현재 6,070 Stars를 확보했으며, AI Agent 시장의 핵심 흐름인 local-first, multi-agent, 모델 중립성, GUI·TUI 통합을 한 제품에 결합했습니다. 단순 대화보다 실행 과정과 검증 근거를 남기는 작업 중심 설계가 차별점입니다.

### 실용성 평가
Release 설치 패키지가 제공되어 개인 사용자는 즉시 시험할 수 있고, 모델 선택과 작업 범위도 넓습니다. 다만 Agent Graph는 아직 실험적이며 클라우드 Provider 사용 시 작업 문맥이 외부로 전송됩니다. 또한 PolyForm Noncommercial 1.0.0이므로 상업적 이용·배포·SaaS 통합에는 별도 서면 허가가 필요합니다.

---
