# Weekly OSS Radar - 2026-12-25

> Auto-generated on 2026-12-25 05:02 KST

---

## 1. [pydantic/monty](https://github.com/pydantic/monty)

> A secure Python sandbox, written in Rust, for code written by AI.

- **Stars**: 9,820
- **Language**: Rust
- **Topics**: python, rust, sandbox, sandboxing
- **License**: MIT

### 한줄 요약
Monty는 AI가 생성한 Python 코드를 컨테이너 없이 안전하게 실행하도록 Rust로 작성한 Python 샌드박스입니다. 라이선스는 MIT입니다.

### 주요 기능
- 새 샌드박스를 풀에서 꺼내 쓰는 데 **1ms 미만**이 걸립니다. 샌드박스 서비스는 약 1500ms, 호스팅형 Agent Sandboxes는 네트워크를 거쳐 약 20ms입니다.
- 샌드박스 안에는 파일시스템, 환경변수, 네트워크가 없습니다. 호스트에는 사용자가 전달한 함수와 mount로만 접근합니다.
- `external_lookup`으로 호스트 함수를 호출하면 샌드박스는 반환값만 받습니다.
- 리소스 제한과 스냅샷 기능을 제공합니다.
- Python, JavaScript/TypeScript, Rust 패키지로 설치할 수 있습니다. 커뮤니티 바인딩으로 Go와 Dart/Flutter도 지원합니다.

### 사용 시나리오
- LLM 에이전트가 작성한 계산·데이터 처리 코드를 서버에서 격리해 실행할 때 씁니다.
- Pydantic AI의 Code Mode처럼 모델이 도구를 코드로 조합해 호출하게 할 때 씁니다.
- Docker나 Pyodide 같은 무거운 환경 없이 저지연으로 많은 에이전트 실행을 처리할 때 씁니다.
- 실행 추적이 필요하면 Pydantic Logfire의 Agent Sandboxes(호스팅형)를 쓸 수 있습니다.

### 기술 스택
- 핵심 언어는 Rust이고, Python 3.15 서브셋을 구현한 자체 인터프리터입니다.
- CPython을 그대로 띄우지 않고 독립 구현했기 때문에 문법과 표준 라이브러리 일부가 제한됩니다.
- 배포는 PyPI(`pydantic-monty`), NPM(`@pydantic/monty`), crates.io(`monty`)로 합니다.
- CI, Codecov, CodSpeed로 커버리지와 성능을 추적합니다.

### 주목 이유
- 이 프로젝트가 이번 주 주목받는 이유로 README에서 확인되는 사실은 **Star 9,820개**라는 수치뿐입니다.
- 배경으로는 AI 에이전트가 코드를 직접 작성해 실행하는 방식이 늘면서 안전하고 빠른 샌드박스 수요가 커진 점을 짚을 수 있습니다. 이는 일반적인 흐름에 대한 추정이며, README가 직접 말하는 내용은 아닙니다.
- Pydantic 팀이 만들고 Pydantic AI·Logfire 생태계와 연동된다는 신뢰도도 한몫하는 것으로 보입니다.

### 실용성 평가
- 설치가 간단하고 문서가 잘 갖춰져 있어 바로 시도해 볼 수 있습니다.
- 지원하는 Python 범위가 제한적이라(`limitations` 문서 참조) 임의의 서드파티 라이브러리를 쓰는 코드는 실행하기 어렵습니다.
- 보안 모델의 성숙도는 직접 검증해야 합니다. 프로덕션에 도입하기 전에 보안 문서와 리소스 제한 설정을 확인하세요.
- 성능 수치는 프로젝트가 공개한 값이므로 실제 환경에서 재측정하는 것이 좋습니다.

---

## 2. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)

> Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.

- **Stars**: 9,769
- **Language**: Python
- **License**: MIT

### 한줄 요약
**reverse-api-engineer**는 웹사이트의 실제 네트워크 트래픽(HAR)을 캡처하고, AI 모델이 이를 읽어 해당 사이트가 쓰는 엔드포인트용 타입 지정 API 클라이언트를 자동 생성하는 Python CLI 도구입니다.

### 주요 기능
- **트래픽 기반 클라이언트 생성**: 브라우저 트래픽을 HAR로 저장한 뒤 Python, JavaScript, TypeScript, Go, Java, C#, PHP, Ruby, C, PowerShell 클라이언트를 생성합니다.
- **3가지 모드**: `manual`(사용자가 직접 브라우징), `agent`(AI 에이전트가 자율 캡처), `engineer`(기존 캡처로 재생성)를 Shift+Tab으로 전환합니다.
- **다양한 AI 백엔드**: Claude, Codex, Cursor, OpenCode, Copilot, Hermes, Antigravity 등을 지원합니다.
- **대량·자동화 실행**: `batch` 병렬 실행, NDJSON/`--json` 출력, `--max-cost` 비용 제한, `--sandbox` 격리를 제공합니다.
- **격리 모드**: 민감한 값을 제거한 구조 정보만 로컬 Ollama 모델에 보내 생성합니다. 선택적으로 CLI와 MCP 서버도 함께 생성합니다.

### 사용 시나리오
공식 API가 없는 사이트의 데이터를 수집할 때 유용합니다. 예를 들어 채용 공고 목록, Airbnb 숙소 검색, Steam 차트를 API처럼 호출하고 싶은 경우입니다. `npx skills add`로 스킬을 설치하면 코딩 에이전트에 "이 페이지의 클라이언트를 만들어 줘"라고 요청하는 방식으로도 쓸 수 있습니다.

### 기술 스택
Python 3.11+ 기반이며 `uv`/`pip`로 설치합니다. 에이전트 모드는 Node.js 브라우저 도구(Playwright MCP, Chrome DevTools MCP, Vercel `agent-browser`)를 사용하고, 수동 모드는 Playwright(`[manual]` extra)를 사용합니다. 설정은 `~/.reverse-api/config.json`에 저장하며 기본 모델은 Claude Sonnet 4.6입니다. 라이선스는 MIT입니다.

### 주목 이유
Star가 **9,769개**로, "웹사이트를 API로 바꾼다"는 아이디어와 AI 코딩 에이전트 생태계(MCP, skills) 통합이 맞물려 관심을 받고 있습니다. 데스크톱 앱(RAE Desktop) 데모와 여러 에이전트 SDK 지원도 확산을 도왔습니다.

### 실용성 평가
PyPI로 바로 설치할 수 있고 기능과 옵션이 풍부해 성숙도가 높은 편입니다. 다만 다음 점에 주의해야 합니다.
- Intel macOS와 32비트 Windows는 지원하지 않습니다.
- `chrome-mcp` 모드는 Chrome 146+와 Node 20.19+가 필요하고 HAR을 저장하지 않습니다.
- 생성된 코드는 실행 전에 검토해야 합니다.
- 봇 탐지가 강한 사이트는 캡처가 막힐 수 있습니다.
- 대상 사이트의 약관과 robots.txt 준수 여부는 사용자가 확인해야 합니다.

---

## 3. [google-gemini/demolab](https://github.com/google-gemini/demolab)

> Skills, prompts, and scripts used to build and reproduce Gemini model demos

- **Stars**: 9,260
- **Language**: JavaScript
- **License**: Apache-2.0

### 한줄 요약
Gemini 팀이 만든 프론트엔드 디자인, 딥 리서치, 시각화용 에이전트 스킬(Agent Skills)을 모아 둔 라이브러리입니다. Claude Code, Cursor, Codex 등 여러 코딩 에이전트에 설치해 쓸 수 있습니다.

### 주요 기능
- `deep-research`: 병렬 서브에이전트가 각자 검색하고 1차 출처를 검증한 뒤, 인용이 달린 리포트를 종합합니다.
- `gemini-frontend-design`: 첫 화면 형식, 레이아웃, 색상, 타이포그래피, 카피, 모션까지 고려해 웹 UI를 설계하고 구현합니다.
- `nano-banana-parallax`: Nano Banana 3의 네이티브 투명도와 Node.js + sharp RGBA 파이프라인으로 4K 멀티플레인 2.5D 패럴랙스 사이트를 만듭니다. Playwright로 픽셀 대비도 검사합니다.
- `research-visuals`: 검증된 근거를 HTML/SVG와 Nano Banana 3로 차트, 다이어그램, 일러스트, 지도로 바꿉니다.

### 사용 시나리오
- 디자인 감각이 필요한 랜딩 페이지나 데모 사이트를 에이전트에게 맡길 때
- 복잡한 주제를 출처 검증과 함께 조사해 보고서로 만들 때
- 스크롤 기반 스토리텔링 사이트나 과학·하드웨어 도해를 만들 때
- 매번 긴 프롬프트를 쓰지 않고, 필요한 순간에만 스킬을 불러오고 싶을 때

### 기술 스택
- 언어는 JavaScript이고, 라이선스는 Apache-2.0입니다.
- agentskills.io 오픈 스킬 규격(SKILL.md 기반)을 따릅니다.
- 설치 방법은 Vercel `skills` CLI, Context7 CLI, Antigravity(AGY), Claude Code 마켓플레이스, Cursor `/add-plugin`, Codex 플러그인입니다.
- 이미지 생성에는 Gemini Nano Banana 3, 자동 QA에는 Playwright, 이미지 처리에는 sharp를 씁니다.

### 주목 이유
- Stars는 9,260개로, 공개 직후 빠르게 늘고 있습니다.
- Gemini 4 모델 시대에 맞춘 공식 팀의 스킬이라는 점이 눈에 띕니다. 에이전트 스킬 생태계가 확산되는 흐름과도 맞습니다.
- README에 적힌 평가 수치는 다음과 같습니다.
  - `deep-research`: 블라인드 평가에서 90% 이상 선호
  - `gemini-frontend-design`: 스킬이 없을 때보다 67%, 서드파티 스킬보다 75% 선호
  - `research-visuals`: `deep-research` 단독 대비 97.5% 승률
- 이 수치는 모두 팀이 직접 낸 결과라 독립적으로 검증된 것은 아닙니다.

### 실용성 평가
- 설치가 간단하고 여러 에이전트에서 동작해, 바로 써 볼 수 있습니다.
- 개별 스킬만 골라 설치할 수 있어 부담이 적습니다.
- 일부 스킬은 Gemini 4와 Nano Banana 3에 최적화되어 있어, 다른 모델에서는 효과가 다를 수 있습니다.
- Google 공식 지원 제품이 아니고 취약점 보상 프로그램 대상도 아닙니다.
- 스킬이 서브에이전트를 여러 개 띄우면 토큰 비용이 늘 수 있습니다.

---

## 4. [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime)

> A lightweight sandboxing tool for enforcing filesystem and network restrictions on arbitrary processes at the OS level, without requiring a container.

- **Stars**: 8,302
- **Language**: TypeScript
- **License**: Apache-2.0

### 한줄 요약
`anthropics/sandbox-runtime`(srt)은 컨테이너 없이 OS 수준에서 임의 프로세스의 파일시스템·네트워크 접근을 제한하는 경량 샌드박스 도구입니다. CLI와 라이브러리로 모두 쓸 수 있습니다.

### 주요 기능
- **네트워크 제한**: 기본은 전면 차단(allow-only)이고, 도메인 allow/deny 목록(와일드카드, `:port` 지원)을 HTTP/SOCKS5 프록시로 강제합니다.
- **파일시스템 제한**: 읽기는 deny-then-allow, 쓰기는 allow-only 방식입니다. `~/.ssh` 같은 민감 경로를 차단합니다.
- **런타임 설정 갱신**: `--control-fd`로 실행 중에도 네트워크 규칙을 바꿀 수 있습니다.
- **고급 네트워크 제어**: TLS termination, 요청 단위 규칙(`allowRead`/`denyWrite`), 해석된 IP 검사(메타데이터 엔드포인트·loopback 차단), 명령별 allow 리스트를 지원합니다.
- **위반 모니터링**: 위반을 추적하고 stderr에 주석으로 붙이며, ask 콜백으로 동적 승인을 받을 수 있습니다.

### 사용 시나리오
- MCP 서버를 `srt npx ...`로 감싸 쓰기 경로와 외부 통신을 제한합니다.
- AI 에이전트가 실행하는 bash 명령을 격리하고, SSH 키 같은 자격 증명 유출을 막습니다.
- `npm install` 같은 빌드·테스트 작업을 허용 도메인(github.com, npmjs.org 등)에만 접속하게 제한합니다.

### 기술 스택
- **언어**: TypeScript(Node, Bun 1.4 이상), 설정 검증에 Zod를 씁니다.
- **macOS**: `sandbox-exec`가 만든 Seatbelt 프로파일을 사용합니다.
- **Linux**: `bubblewrap`과 네트워크 네임스페이스 제거를 쓰고, 트래픽은 Unix 소켓을 통해 호스트 프록시로 보냅니다.
- **Windows**: 전용 `srt-sandbox` 계정, WFP egress 필터, write-restricted token, ACE를 사용합니다.
- **구조**: `sandbox-manager`, `http-proxy`, `socks-proxy`, 플랫폼별 유틸로 모듈화되어 있습니다.

### 주목 이유
Star가 8,302개이고 라이선스는 Apache-2.0입니다. Claude Code용으로 개발되어 AI 에이전트 보안이 화두인 시점에 맞습니다. 에이전트와 MCP 서버의 권한 폭주 우려가 커지면서, 컨테이너보다 가볍게 쓸 수 있는 격리 수단으로 관심을 받고 있습니다. 최근에는 Windows 지원, 요청 단위 규칙, TLS termination 같은 기능이 활발히 추가되고 있습니다.

### 실용성 평가
`npm install -g @anthropic-ai/sandbox-runtime`로 바로 설치해 쓸 수 있고, 기본값이 안전한 편이라 도입 장벽이 낮습니다. 다만 다음 점에 주의해야 합니다.
- **Beta Research Preview**: API와 설정 포맷이 바뀔 수 있습니다.
- **Windows 한계**: 토큰 교체나 시스템 서비스 경유 트래픽은 필터가 막지 못합니다.
- **TLS termination**: 실험적 기능입니다.
- **허용 도메인**: 허용 도메인이 넓으면 데이터가 유출될 수 있으므로 설정을 신중히 해야 합니다.
- **보안 경계**: 완전한 가상화 수준의 격리는 아닙니다.

---

## 5. [aayushch/laya](https://github.com/aayushch/laya)

> Laya is an open-source, local-first AI notification command center that aggregates Slack, Gmail, GitHub, Jira, Notion, Outlook,  Calendar (and more) notifications using local LLMs via Ollama and LM Studio. Supports cloud models via BYOK.

- **Stars**: 862
- **Language**: Python
- **Topics**: ai, ai-agents, automation, byok, lmstudio, local-first, local-first-ai, localai, notification-aggregation, notifications, ollama, productivity, tools
- **License**: Apache-2.0

### 한줄 요약
Laya는 Slack, Gmail, GitHub, Jira 등의 알림을 로컬 LLM(Ollama, LM Studio) 또는 BYOK 클라우드 모델로 수집·분석해, 승인만 하면 되는 **Action Card**로 정리해 주는 오픈소스 로컬 우선 AI 알림 커맨드 센터입니다.

### 주요 기능
- **멀티 페르소나 라우팅**: Engineer, Comms, Ops, Sales, HR, Finance 페르소나가 이벤트를 분류하고 우선순위를 매깁니다.
- **Card Workspaces / Research**: Claude Code, Gemini CLI, Codex, Cursor Agent 같은 코딩 에이전트와 버그 수정이나 코드 리뷰를 여러 승인 단계로 진행합니다.
- **Cross-platform memory / Coherence**: Jira의 "BUG-1234", Bitbucket의 PR, Slack 대화를 하나로 엮고, ChromaDB 벡터 검색과 SQLite FTS5 BM25를 RRF로 결합한 하이브리드 검색을 제공합니다.
- **Corpus & Chat**: PDF, DOCX 등 문서를 로컬에서 인덱싱하고, 페이지 단위 인용과 함께 질의응답을 지원합니다.
- **Egress, 분석, 예산 관리**: 이메일·Slack 답장·PR 코멘트를 미리보기 후 발송하고, LLM 비용 대시보드와 월 한도 기능을 제공합니다.

### 사용 시나리오
여러 도구의 알림에 파묻힌 개발자나 PM이 아침 Daily Briefing으로 밤사이 상황을 파악합니다. Jira 버그 알림이 오면 관련 PR과 Slack 맥락을 모은 수정안이 이미 카드로 준비되어 있어, 승인만으로 PR 생성이나 답장 발송까지 진행할 수 있습니다. 사내 데이터를 외부로 보내기 어려운 환경에서는 로컬 LLM만으로 운영할 수도 있습니다.

### 기술 스택
- **프론트엔드/셸**: Tauri v2(Rust), Svelte 5, Skeleton UI, Tailwind v4
- **백엔드**: Python 3.10+, FastAPI, asyncio, LiteLLM
- **연동**: n8n(로컬 Node.js 24, 포트 45678)
- **저장소**: SQLite(WAL), ChromaDB, ONNX 임베딩
- **구조**: 엔진 API 28개 라우터, DB 마이그레이션 74개, n8n 워크플로 약 21개
- **라이선스**: Apache-2.0

### 주목 이유
Star 862개(Python)로 빠르게 늘고 있습니다. 로컬 우선 AI, AI 에이전트, BYOK, 알림 자동화 흐름이 맞물린 프로젝트입니다. CLI 에이전트의 자체 쿼터로 파이프라인을 돌리는 agent inference backend와 MCP 노출 같은 최신 트렌드도 반영했습니다.

### 실용성 평가
macOS(.dmg), Windows(.msi/.exe), Linux(.deb/.AppImage) 설치 파일을 제공해 Python, Node, Rust 없이도 바로 써 볼 수 있습니다. 엔진 API 토큰 인증, OS 키체인 저장, 서명된 macOS 빌드 등 보안과 운영 면에서도 성숙도가 높은 편입니다. 다만 주의할 점이 있습니다.
- 프로젝트 규모가 크고 구성 요소가 많습니다(n8n, ChromaDB 등).
- Linux AppImage는 EGL 오류가 발생할 수 있고, Windows ARM은 x64 Python이 필요합니다.
- Windows에서 n8n 업그레이드에 15~30분이 걸립니다.
- 클라우드 모델을 쓰면 LLM 비용이 발생합니다.
- WebSocket `/ws`에는 아직 인증이 없습니다.

---
