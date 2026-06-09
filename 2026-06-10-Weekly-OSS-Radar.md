# Weekly OSS Radar - 2026-06-10

> Auto-generated on 2026-06-10 05:02 KST

---

## 1. [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

> Production-grade engineering skills for AI coding agents.

- **Stars**: 49,722
- **Language**: Shell
- **Topics**: agent-skills, antigravity, antigravity-ide, claude-code, cursor, skills
- **License**: MIT

### 한줄 요약
addyosmani/agent-skills는 AI coding agent가 스펙 작성부터 배포까지 senior engineer 수준의 개발 절차를 일관되게 따르도록 만드는 production-grade workflow skill 모음입니다.

### 주요 기능
- `/spec`, `/plan`, `/build`, `/test`, `/review`, `/code-simplify`, `/ship` 등 개발 생애주기에 맞춘 7개 slash command 제공
- 총 23개 skill 포함: 22개 lifecycle skill과 `using-agent-skills` meta-skill
- Claude Code, Cursor, Gemini CLI, Windsurf, OpenCode, GitHub Copilot, Kiro 등 다양한 agent 환경 지원
- 각 skill에 단계별 프로세스, 검증 gate, anti-rationalization table, exit criteria 포함
- `code-reviewer`, `test-engineer`, `security-auditor` 등 specialist persona 제공

### 사용 시나리오
AI agent로 실제 서비스를 개발할 때 “일단 코드부터 작성”하는 흐름을 막고, 요구사항 정의, 작업 분해, 점진 구현, 테스트, 리뷰, 보안 점검, 배포 준비를 체계화하는 데 적합합니다. 예를 들어 Claude Code에서 marketplace로 설치한 뒤 `/spec`으로 요구사항을 정리하고, `/plan`으로 atomic task를 만든 뒤, `/build`와 `/test`를 반복하며 기능을 검증할 수 있습니다. Cursor나 Copilot에서는 `SKILL.md` 또는 instruction 파일로 가져와 agent의 작업 규칙으로 활용할 수 있습니다.

### 기술 스택
주 언어는 Shell로 표시되어 있지만 핵심 자산은 Markdown 기반의 `SKILL.md`, command 정의, agent persona, reference checklist입니다. Claude Code용 plugin 구조, Gemini CLI native skills, Cursor rules, Copilot instructions 등 여러 agent 런타임에 맞춘 문서형 아키텍처를 채택했습니다. 라이선스는 MIT이며, README 기준 star 수는 49,722개입니다.

### 주목 이유
AI coding agent가 빠르게 확산되면서 단순 코드 생성보다 “어떻게 안정적으로 개발하게 만들 것인가”가 중요한 이슈가 되고 있습니다. 이 프로젝트는 testing, security, performance, CI/CD, documentation, deprecation 같은 production engineering discipline을 agent workflow에 직접 내장한다는 점에서 주목받습니다. 특히 Google engineering practices, Hyrum’s Law, Beyonce Rule, test pyramid, trunk-based development, Shift Left 같은 검증된 개념을 agent용 절차로 바꾼 점이 강점입니다.

### 실용성 평가
즉시 사용성은 높습니다. Claude Code는 marketplace 설치 명령이 제공되고, Cursor·Gemini CLI·Copilot 등도 별도 setup 문서가 있습니다. 다만 특정 프로젝트의 coding convention이나 조직별 release policy까지 자동으로 맞춰주는 것은 아니므로, 기존 AGENTS.md나 team rule과 함께 조정하는 과정이 필요합니다. 23개 skill 전체를 무작정 적용하기보다 `/spec`, `/plan`, `/test`, `/review`처럼 병목이 큰 단계부터 도입하는 방식이 현실적입니다.

---

## 2. [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)

> #1 Persistent memory for AI coding agents based on real-world benchmarks

- **Stars**: 22,097
- **Language**: TypeScript
- **Topics**: agentmemory, agents, ai, claude, claudecode, codex, copilot, cursor, genai, harness, hermes, memory, openclaw
- **License**: Apache-2.0

### 한줄 요약
agentmemory는 Claude Code, Codex CLI, Cursor 등 AI coding agent가 이전 작업 맥락을 지속적으로 기억하고 검색해 다음 세션에 주입해 주는 TypeScript 기반 persistent memory 엔진입니다.

### 주요 기능
- MCP, REST API, hooks를 통해 여러 AI agent가 하나의 메모리 서버를 공유
- BM25 + Vector + Graph 기반 hybrid search와 RRF fusion으로 관련 세션 검색
- 12개 auto hooks로 작업 내용을 자동 캡처하고 수동 기록 부담 최소화
- real-time viewer와 session replay로 프롬프트, tool call, 결과를 타임라인으로 확인
- 4-tier consolidation, decay, auto-forget 등 memory lifecycle 관리 제공

### 사용 시나리오
여러 세션에 걸쳐 같은 코드베이스를 AI agent와 작업할 때 유용합니다. 예를 들어 첫 세션에서 JWT 인증 구조, 테스트 방식, `jose` 선택 이유를 설명했다면, 다음 세션에서 rate limiting을 요청할 때 agentmemory가 관련 맥락을 찾아 주입해 반복 설명을 줄입니다. Claude Code, Codex CLI, Cursor, Gemini CLI, OpenCode, Cline, Aider 등 MCP 또는 HTTP를 지원하는 agent 환경에 붙일 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 npm 패키지 `@agentmemory/agentmemory`, `@agentmemory/mcp`로 배포됩니다. 내부는 `iii engine` 기반이고, 외부 DB 없이 SQLite + iii-engine 구성을 기본으로 합니다. 로컬 embedding 모델은 `all-MiniLM-L6-v2`를 사용하며, MCP 서버, REST API, hooks, viewer 포트 `3113`, memory server 포트 `3111`로 구성됩니다.

### 주목 이유
AI coding agent 사용이 늘면서 “매번 같은 프로젝트 맥락을 다시 설명해야 하는 문제”가 커지고 있습니다. agentmemory는 이 문제를 정면으로 다루며, README 기준 GitHub Stars 22,097개, Apache-2.0 라이선스, 53개 MCP tools, 15개 skills, 1,423+ passing tests를 내세웁니다. LongMemEval-S 500문항에서 R@5 95.2%, R@10 98.6%, MRR 88.2%를 주장하고, token 비용도 연간 약 170K tokens, 약 $10 수준으로 줄인다고 설명합니다.

### 실용성 평가
즉시 설치해 시험하기 쉽습니다. `npx @agentmemory/agentmemory` 또는 전역 npm 설치 후 agent별 `connect` 명령으로 연결할 수 있습니다. 다만 벤치마크 일부는 자체 측정 또는 비교 조건이 다른 수치를 포함하므로 실제 팀 환경에서 recall 품질을 검증하는 것이 좋습니다. Windows는 WSL2가 빠른 경로이고 native 설정은 일부 제한이 있습니다.

---

## 3. [cube-js/cube](https://github.com/cube-js/cube)

> 📊 Cube Core is open-source semantic layer for AI, BI and embedded analytics

- **Stars**: 20,123
- **Language**: Rust
- **Topics**: agentic-analytics, agents, ai, analytics, bi, bigquery, business-intelligence, businessintelligence, conversational-analytics, cube, databricks, embedded-analytics, headless-bi, mysql, postgresql, rust, semantic-layer, snowflake, sql
- **License**: NOASSERTION

### 한줄 요약
Cube Core는 AI 에이전트, BI 도구, 임베디드 분석 앱에서 공통으로 사용할 수 있는 오픈소스 semantic layer입니다.

### 주요 기능
- metrics, dimensions, joins, access rules를 코드로 한 번 정의해 재사용
- SQL, REST, GraphQL API로 BI 도구·커스텀 앱·AI agents에 분석 데이터 제공
- Snowflake, Databricks, BigQuery, Presto, Amazon Athena, Postgres 등 SQL 데이터 소스 지원
- 내장 relational caching engine으로 API 요청에 sub-second latency와 높은 동시성 제공
- UI 없이 headless 방식으로 동작해 제품별 분석 경험을 자유롭게 구현 가능

### 사용 시나리오
조직 내부 BI, SaaS 제품의 customer-facing embedded analytics, AI agent가 신뢰 가능한 지표를 질의해야 하는 환경에 적합합니다. 예를 들어 매출, 활성 사용자, 전환율 같은 비즈니스 지표를 Cube Core 모델에 정의해두면 Tableau, Power BI, 자체 대시보드, 대화형 분석 agent가 같은 의미 체계를 공유할 수 있습니다.

### 기술 스택
주요 언어는 Rust이며, Cube 생태계는 npm 패키지인 `@cubejs-backend/server`도 제공합니다. Docker로 로컬 실행이 가능하고 기본 포트는 `4000`, SQL 인터페이스는 `15432`를 사용합니다. 아키텍처상 UI를 포함하지 않는 headless BI 구조이며, semantic layer, API gateway, caching engine이 핵심 구성입니다.

### 주목 이유
현재 GitHub Stars는 **20,123개**로 이미 상당한 채택을 확보했습니다. 최근 분석 시장에서는 “지표를 한 번 정의하고 여러 도구에서 재사용”하려는 headless BI, semantic layer, agentic analytics 수요가 커지고 있습니다. Cube Core는 BI와 AI agent 모두를 대상으로 한다는 점에서 최신 데이터/AI 인프라 흐름과 잘 맞습니다.

### 실용성 평가
Docker 한 줄로 시작할 수 있어 도입 장벽은 낮고, 주요 데이터 웨어하우스와 데이터베이스를 폭넓게 지원해 실무 적용성이 높습니다. 다만 자체 UI가 없으므로 완성형 BI 제품을 원하는 팀은 상용 Cube를 검토해야 합니다. 라이선스는 구성요소별로 Cube Client는 MIT, Cube Backend는 Apache 2.0이며, 레포 전체 메타데이터는 NOASSERTION으로 표시되어 있어 배포 전 라이선스 범위 확인이 필요합니다.

---

## 4. [SWE-agent/SWE-agent](https://github.com/SWE-agent/SWE-agent)

> SWE-agent takes a GitHub issue and tries to automatically fix it, using your LM of choice. It can also be employed for offensive cybersecurity or competitive coding challenges. [NeurIPS 2024] 

- **Stars**: 19,465
- **Language**: Python
- **Topics**: agent, agent-based-model, ai, cybersecurity, developer-tools, llm, lms
- **License**: MIT

### 한줄 요약
SWE-agent는 GPT-4o, Claude Sonnet 4 같은 LM이 실제 GitHub 이슈를 읽고 도구를 사용해 자동으로 버그 수정, 취약점 탐색, 코딩 과제를 수행하도록 만드는 Python 기반 소프트웨어 엔지니어링 에이전트입니다.

### 주요 기능
- GitHub issue를 입력받아 실제 레포지토리에서 수정 작업을 자동 수행
- SWE-bench 기준 open-source 프로젝트 중 state of the art 성능 강조
- 단일 `yaml` 설정 파일로 모델, 실행 방식, 태스크를 구성 가능
- EnIGMA 모드를 통해 offensive cybersecurity, CTF 과제 해결 지원
- Codespaces, CLI, batch mode, SWE-bench 벤치마킹 문서 제공

### 사용 시나리오
오픈소스 유지보수자가 반복적인 버그 리포트 재현과 패치 생성을 자동화하거나, 연구자가 SWE-bench 같은 자동 소프트웨어 엔지니어링 벤치마크에서 LM agent 성능을 실험할 때 유용합니다. 보안 연구 환경에서는 EnIGMA를 통해 CTF 유형 문제나 취약점 탐색 워크플로에도 활용할 수 있습니다.

### 기술 스택
주요 언어는 Python이며 라이선스는 MIT입니다. 핵심 구조는 LM이 셸, 파일 편집, 테스트 실행 같은 도구를 자유롭게 사용하도록 하는 agent-computer interface입니다. 설정은 `yaml` 중심이고, 문서·CLI·Codespaces 실행 경로를 제공합니다. 관련 논문은 arXiv `2405.15793`, NeurIPS 2024 채택 논문입니다.

### 주목 이유
Stars 19,465개를 기록한 대형 프로젝트이며, `agent`, `ai`, `developer-tools`, `cybersecurity`, `llm` 토픽과 맞물려 AI coding agent 흐름의 핵심 사례로 볼 수 있습니다. README 기준 SWE-agent 1.0 + Claude 3.7이 SWE-bench full 및 verified에서 SoTA를 달성했다는 소식이 있고, Mini-SWE-Agent는 SWE-bench verified 65%를 100줄 Python으로 달성했다고 소개됩니다.

### 실용성 평가
문서화와 벤치마크, 테스트 배지가 갖춰져 있어 연구·실험용으로는 성숙도가 높습니다. 다만 README가 현재 개발 중심이 `mini-SWE-agent`로 이동했으며, 일반 사용자에게는 앞으로 `mini-SWE-agent` 사용을 권장한다고 명시합니다. 따라서 신규 도입 시 SWE-agent 본체는 검증된 연구 플랫폼으로, 실제 경량 운영은 mini-SWE-agent와 비교해 선택하는 것이 좋습니다.

---

## 5. [qax-os/excelize](https://github.com/qax-os/excelize)

> Go language library for reading and writing Microsoft Excel™ (XLAM / XLSM / XLSX / XLTM / XLTX) spreadsheets

- **Stars**: 20,652
- **Language**: Go
- **Topics**: agent, ai, analytics, chart, ecma-376, excel, excelize, formula, go, mcp, microsoft, office, ooxml, spreadsheet, statistics, table, vba, visualization, xlsx, xml
- **License**: BSD-3-Clause

### 한줄 요약
Excelize는 Go에서 Microsoft Excel™ 스프레드시트(XLAM / XLSM / XLSX / XLTM / XLTX)를 읽고 쓰기 위한 순수 Go 기반 라이브러리입니다.

### 주요 기능
- Excel 2007 이후 형식의 스프레드시트 읽기·쓰기 지원
- 셀 값 설정, 시트 생성, 행/열 데이터 조회 등 기본 Excel 조작 제공
- 차트 생성 및 관리 지원, 예제처럼 3D clustered column chart도 코드로 삽입 가능
- PNG, JPEG, GIF 이미지 삽입과 크기 조정, 오프셋, 인쇄 옵션 설정 지원
- 대용량 워크시트를 위한 streaming API 제공

### 사용 시나리오
Go 백엔드에서 리포트, 정산서, 통계표, 운영 대시보드용 Excel 파일을 자동 생성할 때 적합합니다. 예를 들어 SaaS 서비스의 월간 사용량 리포트, 회계 데이터 내보내기, 데이터 분석 결과를 XLSX로 제공하는 API, 기존 Excel 파일을 읽어 내부 시스템에 적재하는 배치 작업에 사용할 수 있습니다. Microsoft Excel 설치 없이 서버 환경에서 동작한다는 점도 실무 활용도가 높습니다.

### 기술 스택
핵심 언어는 Go이며, 패키지는 `github.com/xuri/excelize/v2`로 사용합니다. README 기준 Go 1.25.0 이상이 필요합니다. 내부적으로 Office Open XML 형식을 다루며, XML은 ECMA-376 5th edition Part 1 표준을 따릅니다. 라이선스는 BSD-3-Clause입니다.

### 주목 이유
Excelize는 Stars 20,652개를 보유한 성숙한 Go Excel 처리 라이브러리입니다. 토픽도 `excel`, `xlsx`, `ooxml`, `chart`, `formula`, `analytics`, `visualization`, `mcp`, `ai` 등으로 넓어, 단순 파일 변환을 넘어 자동 리포팅과 데이터 워크플로우 영역에서 쓰임새가 큽니다. AI agent나 분석 자동화 시스템이 구조화된 결과물을 Excel로 내보내는 수요가 커지는 흐름과도 맞물립니다.

### 실용성 평가
즉시 사용 가능한 수준의 문서와 예제가 있으며, build status, code coverage, Go Report Card, go.dev reference 배지도 제공되어 유지보수 상태를 확인하기 좋습니다. 순수 Go 라이브러리라 배포가 단순하고 서버 환경 친화적입니다. 다만 Excel 고급 기능을 모두 동일하게 재현해야 하는 경우에는 OOXML 호환성, 매크로 포함 파일(XLSM), 대용량 처리 시 메모리 사용량을 실제 데이터로 검증하는 것이 좋습니다.

---
