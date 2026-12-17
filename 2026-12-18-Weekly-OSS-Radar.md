# Weekly OSS Radar - 2026-12-18

> Auto-generated on 2026-12-18 05:02 KST

---

## 1. [django-commons/django-silk](https://github.com/django-commons/django-silk)

> Silky smooth profiling for Django

- **Stars**: 5,005
- **Language**: Python
- **Topics**: debug-toolbar, debugging, developer-tools, django, django-middleware, middleware, monitoring, optimization, performance, performance-monitoring, profiling, queries, request-tracking, sql, sql-profiler
- **License**: MIT

### 한줄 요약
django-silk는 Django 애플리케이션의 HTTP 요청, SQL 쿼리, 코드 블록 실행 시간을 가로채 저장하고 웹 UI로 검사할 수 있게 해 주는 라이브 프로파일링·인스펙션 도구입니다.

### 주요 기능
- **요청 인스펙션**: 미들웨어가 요청과 응답을 가로채 소요 시간, 쿼리 수, 쿼리 시간, 헤더, 바디를 DB에 저장합니다.
- **SQL 인스펙션**: 쿼리별로 테이블, 조인 수, 실행 시간, 스택 트레이스를 보여 줍니다. `SILKY_ANALYZE_QUERIES`로 `EXPLAIN ANALYZE`도 쓸 수 있습니다.
- **Python 프로파일링**: `cProfile` 연동(`SILKY_PYTHON_PROFILER`), `.prof` 바이너리 다운로드, gprof2dot 그래프 시각화를 지원합니다. `@silk_profile` 데코레이터와 컨텍스트 매니저로 특정 블록도 측정합니다.
- **동적 프로파일링**: `SILKY_DYNAMIC_PROFILING` 설정만으로 수정할 수 없는 외부 라이브러리 함수도 런타임에 데코레이트합니다.
- **코드 생성**: 요청을 재현하는 curl 명령과 Python 코드를 자동으로 만들어 줍니다.

### 사용 시나리오
- 느린 API 엔드포인트에서 N+1 쿼리나 중복 쿼리를 찾아낼 때
- 개발·스테이징 환경에서 뷰 내부의 병목 구간을 함수 단위로 측정할 때
- 장애 요청(예: 500 응답)만 골라 기록하고 curl로 재현할 때
- 트래픽이 많은 환경에서 `SILKY_INTERCEPT_PERCENT`로 일부 요청만 샘플링할 때

### 기술 스택
- 언어는 Python이고 라이선스는 MIT입니다.
- Django 5.2, 6.0, 6.1과 Python 3.10~3.15를 지원합니다.
- 구조는 미들웨어, DB 쿼리 실행 래퍼, 프로파일러 데코레이터, 내장 UI 앱으로 이루어집니다.
- 외부 도구로는 gprof2dot, viz.js, snakeviz(분석용)를 사용합니다.
- 데이터는 Django ORM으로 저장하고, 바이너리 프로파일은 커스텀 Storage로 교체할 수 있습니다.

### 주목 이유
Star가 5,005개인 오래된 프로젝트입니다. 최근 `django-commons` 조직으로 이관되어 커뮤니티가 유지보수하고 있습니다. 최신 Django 6.x와 Python 3.14/3.15까지 지원을 넓혔고, 상태 코드별 기록(`SILKY_INTERCEPT_STATUS_CODES`)과 경로 무시(`SILKY_IGNORE_PATHS`) 같은 설정이 추가되었습니다. 이런 점이 이번 주 주목받는 배경으로 보입니다. AI 코드가 늘면서 성능 가시성 수요도 커지고 있습니다.

### 실용성 평가
설치가 pip, 미들웨어, URL 등록 정도로 간단해서 바로 쓸 수 있고, 성숙도도 높습니다. 주의할 점은 다음과 같습니다.
- 기본값에서는 누구나 `/silk/`에 접근할 수 있으므로 `SILKY_AUTHENTICATION`과 `SILKY_AUTHORISATION`을 켜야 합니다.
- 요청·응답 바디를 크기 제한 없이 저장하므로 운영 환경에서는 크기 제한과 `SILKY_MAX_RECORDED_REQUESTS`를 설정해야 합니다.
- `SILKY_ANALYZE_QUERIES`는 쿼리를 두 번 실행할 수 있어 데이터를 변경할 위험이 있습니다.
- Python 3.12 이상에서는 `cProfile`이 동시에 실행되지 못해 일부 요청이 프로파일링되지 않을 수 있습니다.
- 미들웨어 순서에 민감하므로 GZip은 Silk보다 앞에 두어야 합니다.

---

## 2. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

> Skills for the Gemini API, SDK and model/agent interactions

- **Stars**: 5,868
- **Language**: Python
- **Topics**: gemini, gemini-api, skills
- **License**: Apache-2.0

### 한줄 요약
`google-gemini/gemini-skills`는 Gemini API, SDK, 모델·에이전트 연동에 필요한 최신 모범 사례를 AI 코딩 에이전트에 주입하는 Skills 라이브러리입니다. Stars는 5,868개이고 라이선스는 Apache-2.0입니다.

### 주요 기능
- **gemini-api-dev**: Interactions API와 Decisions API 기반 앱 개발을 지원합니다. 텍스트 생성, 함수 호출, 구조화 출력, 이미지·음악 생성, TTS, Deep Research를 다루며 Python과 TypeScript SDK를 모두 포함합니다.
- **gemini-api-cli**: `gemini-api` CLI로 셸에서 Gemini API를 호출하는 방법을 다룹니다.
- **gemini-embeddings-rag**: `gemini-embedding-2`와 File Search를 이용한 RAG 구축을 지원합니다.
- **gemini-live-api-dev**: WebRTC·WebSocket 기반 실시간 오디오/비디오 스트리밍 앱을 다룹니다.
- **gemini-omni-flash-api**, **genie-4-live-world**: 영상 편집·생성과 실시간 3D 월드 생성을 다룹니다.

### 사용 시나리오
- Gemini API 코드를 작성할 때 LLM이 모르는 최신 SDK 변경과 모델명을 에이전트가 올바르게 반영하게 합니다.
- Claude Code, Cursor, Codex, Antigravity 같은 도구에서 Gemini 기반 챗봇, RAG, 음성·영상 앱을 만들 때 씁니다.
- 폐기 예정(deprecated) 모델 사용을 막는 가드레일로도 쓸 수 있습니다.

### 기술 스택
저장소 언어는 Python이고, 핵심은 코드가 아니라 [agentskills.io](https://agentskills.io/) 표준을 따르는 마크다운 기반 스킬 문서입니다. 설치는 Vercel skills CLI(`npx skills add`), Context7, Claude Code 플러그인 마켓플레이스, Cursor `/add-plugin`, Codex 플러그인으로 할 수 있습니다. 주제는 `gemini`, `gemini-api`, `skills`입니다.

### 주목 이유
LLM은 학습 시점의 지식만 갖고 있어 새 API와 모범 사례(예: thought signatures)를 놓치는 지식 격차가 있습니다. 이 저장소는 그 격차를 줄이는 가벼운 방법으로 Agent Skills를 제시합니다. 공식 평가에서 스킬을 적용하면 올바른 API 코드 생성률이 Gemini 3 Flash에서 87%, Gemini 3.1 Pro에서 96%까지 올랐다고 합니다. 또한 여러 AI 코딩 도구에 두루 설치할 수 있어 확산이 빠릅니다.

### 실용성 평가
설치가 간단해 바로 쓸 수 있고, Google이 직접 관리하며 Gemini 신규 모델에 맞춰 갱신됩니다. 다만 README에 "공식 지원 제품이 아니다"라는 면책 문구가 있고 취약점 보상 프로그램 대상도 아닙니다. 모델명과 API가 빠르게 바뀌므로 정기적으로 업데이트해야 합니다. `vertex-ai-api-dev` 스킬은 `google/skills`로 이전됐습니다. Gemini 중심이라 다른 벤더 API 개발에는 도움이 되지 않습니다.

---

## 3. [rs/curlie](https://github.com/rs/curlie)

> The power of curl, the ease of use of httpie.

- **Stars**: 3,741
- **Language**: Go
- **Topics**: api-client, cli, curl, developer-tools, go, http-client, httpie, terminal, webdevelopment
- **License**: MIT

### 한줄 요약
`curlie`는 `curl`의 모든 기능과 성능을 유지하면서 `HTTPie` 스타일의 간결한 문법과 보기 좋은 출력 포맷을 제공하는 Go 기반 CLI 프런트엔드입니다.

### 주요 기능
- **curl 옵션 완전 지원**: 모든 `curl` 옵션을 그대로 쓰면서 HTTPie식 문법(`curlie [CURL_OPTIONS...] [METHOD] URL [ITEM...]`)을 함께 쓸 수 있습니다.
- **JSON pretty-print**: 터미널에서 실행하면 JSON을 자동으로 정리해 출력하며, `--pretty`로 강제할 수도 있습니다.
- **스트리밍 출력**: 버퍼링 없이 즉시 포맷하므로 스트리밍 데이터를 디버깅하기 좋습니다.
- **`--curl` 옵션**: 내부에서 실제 실행한 `curl` 명령을 출력합니다.
- **다양한 설치 경로**: Homebrew, Scoop, MacPorts, pkg, mise, webi, eget, `go install`, 바이너리 릴리스를 지원합니다.

### 사용 시나리오
- REST API를 개발하거나 테스트할 때 헤더, 메서드, JSON 본문을 짧은 명령으로 보내고 싶을 때 씁니다.
- `curl`의 고급 옵션(프록시, TLS, HTTP/2 등)이 필요하지만 HTTPie 같은 가독성도 원할 때 씁니다.
- 스트리밍 API나 SSE 응답을 실시간으로 확인할 때 씁니다.
- 셸 스크립트에서 쓰던 `curl` 명령을 `--curl`로 확인해 이식할 때 씁니다.

### 기술 스택
- **언어**: Go (MIT 라이선스)
- **구조**: 자체 HTTP 클라이언트 대신 시스템 `curl`을 래핑합니다. 인자를 변환해 `curl`을 실행하고 출력을 실시간으로 후처리합니다.
- **빌드/배포**: `goreleaser`로 멀티 플랫폼 빌드와 릴리스를 합니다.
- **토픽**: api-client, cli, curl, developer-tools, http-client, httpie 등

### 주목 이유
- Star 수는 3,741개입니다. 개발자 도구와 CLI 생산성 도구에 대한 관심이 계속 높습니다.
- HTTPie의 사용성과 `curl`의 범용성 사이에서 타협하지 않는다는 점이 매력입니다.
- 여러 패키지 매니저를 지원해 설치 장벽이 낮고, 터미널 중심 개발 환경 트렌드와도 맞습니다.
- 다만 README만으로는 이번 주에 갑자기 주목받은 구체적인 계기를 확인할 수 없습니다.

### 실용성 평가
- 설치가 간단하고 기존 `curl` 지식을 그대로 활용할 수 있어 바로 쓸 수 있습니다.
- `curl`에 의존하므로 시스템에 `curl`이 설치되어 있어야 합니다.
- HTTPie와 달리 헤더가 `stderr`로 출력됩니다. 파이프나 리다이렉션을 쓸 때 주의해야 합니다.
- HTTPie의 세션, 플러그인 같은 고급 기능은 기대하기 어렵습니다.
- 가볍고 목적이 분명한 도구라 일상적인 API 디버깅용으로 추천합니다.

---

## 4. [the-open-engine/zeroshot](https://github.com/the-open-engine/zeroshot)

> The meta factory. Build your own software factory for Claude Code, Codex and other coding agents, as a directed cyclic graph the engine enforces. Runs locally on your subscription.

- **Stars**: 2,400
- **Language**: Rust
- **Topics**: agent-harness, agent-loops, agent-orchestration, agentic-workflow, ai-agents, ai-code-review, claude, claude-code, code-quality, code-review, codex, coding-agents, developer-tools, github-copilot, harness-engineering, loop-engineering, meta-harness, multi-agent, qa, software-factory
- **License**: MIT

### 한줄 요약
zeroshot은 Claude Code, Codex 같은 코딩 에이전트를 JSON 방향성 순환 그래프(DCG)로 감싸고, 엔진이 작성·리뷰·수리 흐름을 강제하는 "소프트웨어 팩토리" 오케스트레이션 도구입니다.

### 주요 기능
- **결정론적 제어 평면**: `--validate-only`로 토큰을 쓰기 전에 payload 타입, 바인딩, 도달 불가 분기, 루프 한도를 정적으로 검증합니다.
- **verdict 기반 라우팅**: 리뷰어가 새 컨텍스트에서 enum 판정을 내리고, reducer가 다음 노드를 결정합니다.
- **19가지 그래프 메커니즘**: `loop`, `par`, `map`, 투표(quorum), 피어 네트워크, 사람 승인, 대기 등을 지원합니다.
- **멀티 하니스**: Claude Code, Codex, Copilot CLI, Pi, Antigravity, OpenCode, Hermes를 단계별로 섞어 쓸 수 있습니다.
- **내장 그래프**: `software-change`, `code-review`, `pr-review`, `issue-review`, `auto-research`, `single-worker`가 있습니다.

### 사용 시나리오
- PR 하나를 Claude Code와 Codex가 병렬로 리뷰하고, 검증된 발견 사항만 한 코멘트로 게시합니다.
- 이슈에서 시작해 구현, 병렬 리뷰, 거절 시 수리 루프, CI, PR 생성까지 자동화합니다.
- API 변경 시 클라이언트별 테스트를 `map`으로 병렬 실행하고, 영향이 있으면 사람 승인을 거칩니다.
- Jira, Linear, GitHub 이슈에서 작업을 시작할 수 있습니다.

### 기술 스택
- 설명상 언어는 Rust이고, 설치는 npm(`@the-open-engine-company/zeroshot`, Node.js 18+)으로 합니다. Python SDK(PyPI)도 제공합니다.
- 로컬 실행 상태는 SQLite에 저장하며, 실패한 실행은 체크포인트에서 재개할 수 있습니다.
- WebSocket JSON-RPC API, `zeroshot acp`(실험적), Docker 이미지, Kubernetes Helm 차트를 지원합니다.
- 그래프(JSON)와 런타임 플랜(에이전트·모델 바인딩)을 분리했습니다.

### 주목 이유
"프롬프트는 제안이고, 그래프는 강제"라는 메시지로 하니스·루프 엔지니어링 트렌드를 겨냥합니다. ReviewBench(219 PR)에서 70.7% grounded F1, PR당 2분 42초를 기록했다고 주장합니다. ProgramBench에서는 더 큰 모델 비용의 중앙값 58%로 같은 점수를 냈다고 합니다. 또한 zeroshot이 자기 자신의 PR을 만들어 개발됩니다. 현재 Stars는 2,400개입니다.

### 실용성 평가
기존 CLI 로그인과 구독을 그대로 쓰고, 계정이나 텔레메트리가 필요 없어 도입 장벽이 낮습니다. 처음에는 파일을 수정하지 않는 `code-review` 그래프로 시작하는 것이 안전합니다. 다만 벤치마크는 자체 발표 수치이고, 구현 작업은 로컬 파일을 바꾸므로 미리 커밋해 두어야 합니다. 여러 에이전트를 병렬로 호출하므로 구독 사용량도 늘 수 있습니다. 라이선스는 MIT입니다.

---

## 5. [Zaneris/passenger](https://github.com/Zaneris/passenger)

> A free, open-source IDE for C# and .NET on Windows, macOS and Linux: step back debugging, Hot Reload, a CPU and memory profiler, database tools, live XAML previews, Godot games, Aspire and containers, and tools your AI coding agent can use.

- **Stars**: 2,127
- **Language**: C#
- **Topics**: avalonia, csharp, debugger, dotnet, ide, mcp, profiler, roslyn
- **License**: MIT

### 한줄 요약
Passenger는 C#과 .NET 개발자를 위한 무료 오픈소스(MIT) IDE입니다. 스텝 백 디버깅, Hot Reload, 프로파일러, DB 도구를 기본으로 내장했고, Windows·macOS·Linux에서 실행됩니다.

### 주요 기능
- **스텝 백 디버깅**: 디버깅하는 모든 프로그램이 자동으로 호출을 기록합니다. 정지 지점에서 인자·반환값·예외를 따라 과거로 되돌아갈 수 있고, 호출당 오버헤드는 약 0.27µs입니다.
- **디버거 + Hot Reload**: 실행 중인 프로그램에 코드 수정을 바로 적용합니다. Smart Step Into, 스냅샷 포인트, 동시 다중 디버깅을 지원합니다.
- **프로파일링**: CPU 호출 트리, 플레임 그래프, 힙 스냅샷 비교를 제공합니다.
- **DB Deck**: SQLite, PostgreSQL, SQL Server, MongoDB, Redis 등 다수의 DB를 탐색·쿼리·편집합니다.
- **XAML/Godot/컨테이너 지원**: Avalonia·WPF·MAUI 실시간 미리보기, Godot 4 게임 디버깅, Docker Compose·Aspire 디버깅을 지원합니다.

### 사용 시나리오
- Visual Studio for Mac가 종료된 뒤 macOS에서 쓸 .NET IDE가 필요할 때
- Aspire나 compose 기반 마이크로서비스를 한 IDE에서 디버깅·프로파일링할 때
- N+1 쿼리를 찾거나 EF Core 마이그레이션을 관리할 때
- Claude Code, Codex, Copilot 같은 AI 에이전트가 MCP로 빌드·디버그·테스트를 직접 수행하게 할 때

### 기술 스택
- **C#**으로 작성했고 .NET 11 기반이며 UI는 Avalonia를 씁니다.
- 코드 분석은 Roslyn이 맡습니다.
- 디버거는 SharpDbg·ICorDebugSharp(ICorDebug 기반)로 구현했고, 프로파일러는 EventPipe를 씁니다.
- 자체 텍스트 컨트롤(immutable rope)과 MCP 서버 모드(`--mcp-attach`, `--mcp`)를 갖췄습니다.
- 빌드 도구는 `just`입니다.

### 주목 이유
- 현재 star는 **2,127개**이고, 유료 IDE에서나 보던 기능을 계정·라이선스·텔레메트리 없이 MIT로 공개했습니다.
- MCP를 통해 AI 에이전트가 IDE 기능을 직접 쓰는 흐름과 맞물려 있습니다.
- 버전은 0.5.7이며, .NET 11과 C# 15를 일찍 지원합니다.
- 한국어를 제외한 10개 언어 현지화를 제공합니다.

### 실용성 평가
- 아직 0.x 버전이라 성숙도는 검증이 필요합니다. 기능 범위는 매우 넓지만, 대규모 프로젝트에서의 안정성 정보는 README에 없습니다.
- 설치는 설치 프로그램, Homebrew, WinGet, Linux 아카이브로 쉽습니다. 프로젝트용 .NET SDK(8 이상)와 Git은 따로 필요합니다.
- Windows Forms 디자이너는 Windows 전용이고, .NET Framework와 Mono는 지원하지 않습니다.
- 번역이 전부 기계 번역이라 품질에 한계가 있습니다.
- 보조 IDE로 먼저 시험해 보기를 권합니다.

---
