# Weekly OSS Radar - 2026-10-18

> Auto-generated on 2026-10-18 05:02 KST

---

## 1. [atlas-engineer/nyxt](https://github.com/atlas-engineer/nyxt)

> Nyxt - the hacker's browser.

- **Stars**: 11,035
- **Language**: Common Lisp
- **Topics**: browser, common-lisp, emacs, extensible, hacker, keyboard-driven, lisp, power-user, productivity, vim, web-browser

### 한줄 요약
Nyxt는 Emacs와 Vim에서 영감을 받아 만든, 키보드 중심의 해커용 웹 브라우저입니다. Common Lisp로 작성됐고 Lisp으로 무한히 확장할 수 있습니다.

### 주요 기능
- **빠른 탭 전환**: 퍼지 검색을 지원합니다. 예를 들어 `example.com`을 `ele`, `exa`, `epl` 같은 부분 문자열로 찾을 수 있습니다.
- **다중 선택(Multiple marking)**: 명령 하나로 여러 대상을 동시에 처리합니다. 북마크 여러 개를 한 번에 여는 식입니다.
- **강력한 북마크**: 태그를 붙일 수 있고, 복합 쿼리로 검색할 수 있습니다.
- **다중 탭 검색**: 열린 여러 탭을 동시에 검색하고, 결과를 한 창에서 확인합니다.
- **트리형 히스토리**: 기존의 앞으로/뒤로 방식 대신 트리 구조로 탐색 경로를 보존합니다.

### 사용 시나리오
- 마우스 없이 키보드만으로 웹을 탐색하려는 Emacs/Vim 사용자
- 수십 개의 탭을 열어 두고 리서치하는 개발자나 파워 유저
- 자신만의 워크플로에 맞춰 브라우저 동작을 Lisp 코드로 직접 바꾸고 싶은 경우
- 북마크와 히스토리를 체계적으로 정리하고 검색해야 하는 지식 노동

### 기술 스택
- 언어는 Common Lisp입니다.
- 키바인딩은 Emacs, vi, CUA 세 가지를 지원합니다.
- 브라우저 전체를 Lisp으로 확장할 수 있는 구조입니다.
- 지원 플랫폼은 GNU/Linux(공식, Flathub 배포), macOS와 Windows(개발 중), FreeBSD(비공식)입니다.
- 토픽 태그는 `browser`, `emacs`, `vim`, `keyboard-driven`, `extensible` 등입니다.

### 주목 이유
Star가 11,035개에 달하는 장수 프로젝트입니다. 키보드 중심 도구와 생산성 도구, 그리고 직접 확장하는 개발자 도구를 선호하는 흐름 속에서 계속 관심을 받고 있습니다. 주류 브라우저의 획일성에 대한 대안으로도 주목됩니다. 다만 제공된 README만으로는 이번 주에 star가 급증한 구체적 원인을 확인할 수 없습니다.

### 실용성 평가
- Linux에서는 Flathub로 바로 설치해 쓸 수 있습니다.
- README가 "활발히 개발 중"이라고 밝히고 있어 버그나 불안정성이 있을 수 있습니다.
- macOS와 Windows 지원은 아직 개발 단계라 권장하기 어렵습니다.
- Lisp이나 Emacs에 익숙하지 않으면 학습 곡선이 높습니다.
- 라이선스 정보가 제공되지 않아 사용 전에 레포에서 직접 확인해야 합니다.
- 일반 사용자의 주력 브라우저보다는 파워 유저의 보조 또는 실험용 브라우저로 적합합니다.

---

## 2. [nikolaydubina/go-recipes](https://github.com/nikolaydubina/go-recipes)

> 🦩 Tools for Go projects

- **Stars**: 4,793
- **Language**: Go
- **Topics**: awesome, awesome-list, benchmarking, code-generation, code-visualization, command-line-tool, compilers, data-visualization, developer-tools, documentation, go, golang, profiling, static-analysis, tests, visualization
- **License**: MIT

### 한줄 요약
**go-recipes**는 Go 프로젝트의 테스트, 의존성, 빌드, 벤치마크, 정적 분석, 보안 등 개발 전 과정에서 쓸 수 있는 도구와 사용법(레시피)을 모아 둔 큐레이션 목록입니다. 현재 star는 4,793개이고 라이선스는 MIT입니다.

### 주요 기능
- 각 도구마다 한 줄 설명, 실행 명령, 설치 방법(`go install ...`), 스크린샷 또는 GIF를 함께 제공합니다.
- Test, Dependencies, Code Visualization, Code Generation, Build, Monitor, Benchmark, Security, Static Analysis 등 20여 개 카테고리로 정리했습니다.
- `gotestsum`, `govulncheck`, `staticcheck`, `golangci-lint`, `pprof`, `benchstat`처럼 널리 알려진 도구와 `go-cover-treemap`, `nilaway`, `capslock`, `gocovsh` 같은 덜 알려진 도구를 함께 소개합니다.
- :gift: 표시로 커뮤니티가 추천한 신규 항목을 구분합니다.

### 사용 시나리오
- 커버리지 시각화, flaky 테스트 재실행, JUnit 리포트 생성처럼 CI 파이프라인에 넣을 도구를 고를 때 참고할 수 있습니다.
- 바이너리 크기 축소, PGO, 인라이닝 제어 등 빌드 최적화 기법을 찾을 때 쓸 수 있습니다.
- 의존성 그래프, 고루틴 누수, 성능 병목, 취약점을 점검할 때 적합한 도구를 빠르게 찾을 수 있습니다.

### 기술 스택
- 코드가 아니라 Markdown 문서(README) 중심의 awesome-list 형태이며, 언어 표기는 Go입니다.
- 별도 런타임 의존성은 없고, 각 레시피가 `go install`, `jq`, Graphviz 등 개별 도구에 의존합니다.
- 배지(`badge.svg`)를 제공해 다른 레포 README에서 이 목록을 연결할 수 있습니다.

### 주목 이유
- Go 생태계는 개별 도구가 흩어져 있어 한곳에서 비교·탐색할 수 있는 자료의 가치가 큽니다.
- `nilaway`, `capslock`, `govulncheck`, `GoLibAFL` 같은 보안·안정성 도구와 PGO 등 최신 흐름이 반영되어 있습니다.
- 제공된 README는 일부만 포함되어 있어, 이번 주 star 증가 속도 같은 구체적 수치는 확인할 수 없습니다.

### 실용성 평가
- 설치하거나 학습할 것 없이 바로 참고할 수 있고, 명령어를 복사해 쓰기 쉽습니다.
- 도구 선정이 큐레이터의 주관에 좌우되고, 일부 도구는 유지보수가 중단됐을 수 있습니다. 예를 들어 `ifshort`처럼 deprecated된 린터가 있을 수 있습니다.
- 도입 전에 각 도구의 최신 커밋 상태와 Go 버전 호환성을 확인하는 것이 좋습니다.

---

## 3. [liaohch3/claude-tap](https://github.com/liaohch3/claude-tap)

> Intercept and inspect Coding Agent API traffic from Claude Code, Codex CLI, Gemini CLI, Cursor CLI, OpenCode, Kimi/Kimi Code, Pi, and Hermes in a local trace viewer.

- **Stars**: 3,289
- **Language**: Python
- **Topics**: agent-debugging, agent-observability, ai-agents, ai-tools, api-debugging, claude-code, codex, codex-cli, cursor-cli, developer-tools, gemini-cli, hermes-agent, kimi, llm, llm-proxy, opencode, pi-coding-agent, proxy, trace, trace-viewer
- **License**: MIT

### 한줄 요약
`claude-tap`은 Claude Code, Codex CLI, Gemini CLI, Cursor CLI 등 AI 코딩 에이전트의 실제 API 트래픽을 로컬 프록시로 가로채 트레이스 뷰어로 보여주는 Python 도구입니다. (MIT, ★3,289)

### 주요 기능
- **리버스/포워드 프록시 캡처**: 시스템 프롬프트, 대화 히스토리, 도구 스키마, tool call, 스트리밍 응답, 토큰 사용량을 기록합니다. 클라이언트별 기본 모드가 다릅니다. 예를 들어 Claude, Codex, Grok은 reverse를, Gemini, OpenCode, Pi는 forward를 씁니다.
- **구조적 diff**: 인접한 요청을 비교해 어떤 프롬프트, 메시지, 도구가 바뀌었는지 문자 단위로 보여줍니다.
- **자체 포함 HTML 뷰어**: 외부 의존성이 없습니다. 라이브 모드(기본 ON), 검색, 다크 모드, 8개 언어 i18n(한국어 포함), iframe embed를 지원합니다.
- **폭넓은 클라이언트 지원**: Claude Code, Codex CLI/App, Gemini, Kimi, OpenCode, Pi, Hermes, Cursor, Qoder, CodeBuddy 등 15개 안팎을 지원합니다. Bedrock, Vertex, DeepSeek 게이트웨이도 지원합니다.
- **로컬 보관과 보안**: 주요 인증 헤더를 자동으로 마스킹하고, 트레이스는 로컬에만 저장합니다.

### 사용 시나리오
- 에이전트가 왜 특정 도구를 호출했는지, 컨텍스트가 턴마다 어떻게 변하는지 디버깅할 때 씁니다.
- 에이전트 CLI 간 시스템 프롬프트와 토큰 비용을 비교할 때 씁니다. 관련 프로젝트 Phistory는 프롬프트 버전 스냅샷을 아카이빙하는 데 이 도구를 활용합니다.
- 트레이스를 HTML이나 `.ctap.json`으로 내보내 팀원과 공유하거나 보관할 때 씁니다.

### 기술 스택
- Python 3.11+ 기반이며 `uv tool install claude-tap` 또는 `pip`으로 설치합니다.
- SSE와 WebSocket 스트림을 저지연으로 중계합니다. 포워드 모드에서는 로컬 CA를 사용한 MITM 방식으로 동작하며, macOS용 메뉴바 앱 빌드도 지원합니다.
- Cursor는 프록시 없이 `agent-transcripts` JSONL을 감시하는 transcript 방식입니다.

### 주목 이유
AI 코딩 에이전트가 급증하면서 에이전트 관측성(observability)과 디버깅 수요가 커졌습니다. 이 도구는 멀티 클라이언트 지원을 빠르게 넓히고 있습니다. 최근에는 Codex App, Grok Build, DeepSeek Harness, Antigravity 등 신규 에이전트를 추가했습니다. 토픽에 `agent-observability`와 `llm-proxy`가 있고, 로컬 우선(hosted 대시보드 불필요)이라는 점이 호응을 얻고 있습니다.

### 실용성 평가
설치와 실행이 한 줄 명령이라 바로 쓸 수 있고, PyPI 배포와 활발한 기여자 생태계도 있어 성숙도는 양호합니다. 주의할 점은 다음과 같습니다.
- 포워드 모드는 로컬 CA를 신뢰 저장소에 등록하므로 보안상 신중해야 합니다.
- 트레이스에는 프롬프트와 코드가 그대로 담기므로 공유 전에 민감 정보를 점검해야 합니다.
- AWS SigV4 같은 일부 환경은 reverse 모드로 쓸 수 없습니다.
- 지원 클라이언트가 많아 클라이언트별로 동작이 다르고, 각 클라이언트의 업데이트에 따라 호환성이 깨질 수 있습니다.

---

## 4. [twinnydotdev/twinny](https://github.com/twinnydotdev/twinny)

> Open-source AI coding assistant for VS Code. Coding agent, code completion, chat, edits and reviews with local or hosted models. Your models, your infrastructure.

- **Stars**: 3,674
- **Language**: TypeScript
- **Topics**: ai-coding-assistant, artificial-intelligence, code-chat, code-completion, code-generation, code-review, code-review-assistant, developer-tools, embeddings, llamacpp, llm, local-ai, ollama, private-ai, self-hosted, self-hosted-ai, self-hosted-llm, vscode-extension
- **License**: MIT

### 한줄 요약
**twinny**는 로컬·자체 호스팅·클라우드 모델 서버를 자유롭게 연결해 쓰는, 텔레메트리와 로그인이 없는 오픈소스(MIT) VS Code AI 코딩 어시스턴트입니다.

### 주요 기능
- **코드 완성**: FIM(Fill-in-the-Middle) 방식의 ghost text 제안입니다. 열린 파일, import, 언어 서버, 최근 편집 내용을 컨텍스트로 쓰며 7B 모델에 맞춰 튜닝되어 있습니다.
- **Inline edit / Chat**: Ctrl+I로 변경을 요청하면 diff로 보여 주고 hunk 단위로 수락·거절합니다. 채팅에서는 `@`로 파일, 심볼, git diff, 터미널을 첨부할 수 있습니다.
- **Agent mode(실험적)**: 모델이 파일을 읽고 검색·수정하고 명령을 실행합니다. 명령은 실행 전에 사용자 확인을 받습니다.
- **Workspace index와 코드 리뷰**: 키워드와 벡터를 섞은 하이브리드 검색에 rerank를 적용합니다. 작업 트리, 브랜치, GitHub PR을 리뷰하고 커밋 메시지도 생성합니다.
- **팀 게이트웨이**: `twinny-server`가 개발자별 키, 사용량, 정책, 관리자 페이지를 제공합니다.

### 사용 시나리오
- 보안 때문에 코드를 외부로 보낼 수 없는 환경에서 Ollama, LM Studio, llama.cpp 같은 로컬 모델로 완성과 채팅을 쓸 수 있습니다.
- 완성은 로컬 모델, 채팅은 Anthropic이나 OpenAI 같은 호스팅 모델로 나누어 혼합 사용할 수 있습니다.
- 팀에서 GPU 서버 한 대에 `npx twinny-server quickstart`로 게이트웨이를 띄워 전체 개발자가 공유할 수 있습니다.

### 기술 스택
- 언어는 TypeScript입니다. 확장은 `src/extension`, 사이드바 UI는 React(`src/webview`)로 구성됩니다.
- 게이트웨이는 의존성이 없는 Node 서버로, npm 패키지, Docker, Helm chart로 배포합니다.
- 확장과 게이트웨이 사이의 프로토콜(`src/protocol`)과 기기 간 P2P WebSocket 풀링을 지원합니다.
- 지원 provider는 OpenAI, Anthropic, Mistral, DeepSeek, Gemini, Groq, OpenRouter 등입니다.

### 주목 이유
- 프라이버시와 self-hosted AI에 대한 관심이 커지면서 "내 모델, 내 인프라"를 내세운 도구가 주목받고 있습니다. 이 프로젝트는 Star 3,674개를 기록했습니다.
- 단순 완성 도구에서 에이전트, 워크스페이스 인덱스, 팀 게이트웨이까지 확장해 Copilot 대안으로 자리 잡는 흐름이 보입니다.

### 실용성 평가
- VS Code 1.93 이상에서 Marketplace로 바로 설치할 수 있고, 로컬 서버를 자동 감지하므로 진입장벽이 낮습니다.
- Agent mode는 아직 실험적 기능입니다. 개발자 1인이 2023년부터 유지보수하고 있어 장기 지속성은 고려해야 합니다.
- 팀 기능은 5명까지 무료이고 이후 인당 월 $15입니다. 정책, 녹화, 플러그인은 라이선스 기능이므로 순수 오픈소스 범위와 구분해서 봐야 합니다.
- 완성 품질은 사용하는 모델과 하드웨어 성능에 크게 좌우됩니다.

---

## 5. [lmnr-ai/lmnr](https://github.com/lmnr-ai/lmnr)

> Laminar - open-source observability platform purpose-built for AI agents. YC S24.

- **Stars**: 3,400
- **Language**: TypeScript
- **Topics**: agent-observability, agents, ai, ai-observability, aiops, analytics, developer-tools, evals, evaluation, llm-evaluation, llm-observability, llmops, monitoring, observability, open-source, rust, rust-lang, self-hosted, ts, typescript
- **License**: Apache-2.0

### 한줄 요약
Laminar(lmnr-ai/lmnr)는 AI 에이전트를 위해 만든 오픈소스 observability 플랫폼입니다. Y Combinator S24 출신이며 Apache-2.0 라이선스로 공개되어 있고, 트레이싱·평가·대시보드를 제공합니다.

### 주요 기능
- **Tracing**: OpenTelemetry 기반 SDK입니다. 코드 한 줄로 Vercel AI SDK, Browser Use, Stagehand, LangChain, OpenAI, Anthropic, Gemini 등을 자동 추적합니다.
- **Signals**: "에이전트가 루프에 빠졌다" 같은 행동을 자연어로 정의하면 Laminar가 모든 실행을 읽고 감지해 Slack으로 알립니다.
- **Evals**: 로컬 또는 CI/CD에서 실행하는 SDK와 CLI, 결과 비교 UI를 제공합니다.
- **MCP/CLI 연동**: 코딩 에이전트가 SQL로 trace, span, metric, event를 조회하고 디버깅할 수 있습니다.
- **Dashboards, Datasets**: 커스텀 SQL 대시보드와 데이터 어노테이션 UI를 제공합니다.

### 사용 시나리오
- 멀티스텝 에이전트의 실행 흐름과 비용, 지연 시간을 추적하고 실패 원인을 분석할 때
- 프롬프트나 모델을 바꿀 때 CI에서 평가를 돌려 회귀를 막을 때
- 데이터 외부 반출이 어려워 Docker Compose로 직접 호스팅해야 하는 팀
- Cursor나 Claude Code 같은 코딩 에이전트에 운영 trace를 보여주고 자동으로 버그를 고치게 할 때

### 기술 스택
- 백엔드는 Rust, 프론트엔드는 TypeScript로 작성되어 있습니다.
- 저장소는 ClickHouse와 Postgres(Drizzle 마이그레이션)를 사용하며, 스키마는 `POSTGRES_SCHEMA`로 변경할 수 있습니다.
- gRPC exporter, 자체 실시간 엔진, 전문 검색(full-text search)을 갖췄고, trace를 20x 압축해 저장합니다.
- LLM provider로 Gemini, OpenAI 호환 게이트웨이(LiteLLM, OpenRouter, vLLM), AWS Bedrock, Azure AI Foundry를 지원합니다.
- SDK는 TS(`@lmnr-ai/lmnr`)와 Python(`lmnr`) 두 가지입니다.

### 주목 이유
에이전트 도입이 늘면서 LLM 호출 로그 수준을 넘어 에이전트 단위의 추적과 행동 감지가 필요해졌습니다. Laminar는 이 요구에 맞춰 "에이전트 전용 observability"를 내세웁니다. 코딩 에이전트가 trace를 직접 조회하는 MCP/CLI 연동도 최근 흐름에 부합합니다. 현재 star는 약 3,400개입니다.

### 실용성 평가
- **도입 난이도**: 클라우드 서비스는 바로 쓸 수 있고, 셀프호스팅도 `docker compose up -d` 한 번이면 UI(localhost:5667)가 열립니다.
- **성숙도**: SDK, 문서, 마이그레이션 가이드가 갖춰져 있어 비교적 성숙해 보입니다.
- **주의점**: 기본 compose는 경량 구성이라 프로덕션에는 `docker-compose-full.yml`이나 관리형 서비스를 권장합니다. 셀프호스팅은 기본으로 익명 텔레메트리를 수집하므로 끄려면 `LAMINAR_TELEMETRY_DISABLED=true`를 설정해야 합니다. AI 기능(chat-with-trace 등)을 쓰려면 별도 LLM provider 설정이 필요합니다.

---
