# Weekly OSS Radar - 2026-08-04

> Auto-generated on 2026-08-04 05:02 KST

---

## 1. [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

> An open-source AI coding agent that lives in your terminal.

- **Stars**: 26,609
- **Language**: TypeScript
- **Topics**: agentic, ai, ai-agent, ai-coding, cli, coding-agent, developer-tools, llm, mcp, qwen, terminal, typescript
- **License**: Apache-2.0

### 한줄 요약
Qwen Code는 터미널에서 코드 분석·수정·테스트와 복합 작업을 수행하는 TypeScript 기반 오픈소스 AI 코딩 에이전트다.

### 주요 기능
- Auto-Memory, Auto-Skills, SubAgents, Agent Teams로 동적 에이전트 워크플로 제공
- OpenAI·Anthropic·Gemini·Qwen API와 Ollama·vLLM 등 로컬 모델 지원
- MCP, Plan Mode, LSP, Hooks, Sandbox, Git Worktrees 및 데스크톱 자동화 통합
- 대화형 TUI와 Headless 모드 외에 IDE, Desktop, SDK, IM Bot 지원
- `qwen serve`를 통한 HTTP+SSE 기반 다중 클라이언트 공유 세션 제공(실험적)

### 사용 시나리오
개발자는 `qwen`으로 저장소를 탐색하며 기능 구현, 버그 수정, 코드 리뷰, 테스트 실행을 맡길 수 있다. `qwen -p "..."`는 CI/CD나 반복적인 배치 분석에 적합하며, TypeScript·Python·Java SDK로 자체 개발 도구에 에이전트를 내장할 수도 있다. Telegram, DingTalk, WeChat, Feishu와 연결해 메신저 기반 개발 자동화도 가능하다.

### 기술 스택
주 언어는 TypeScript이며 NPM 설치에는 Node.js 22 이상이 필요하다. Gemini CLI v0.8.2에서 출발했지만 Qwen Code v0.1부터 독립적인 다중 프로토콜·다중 플랫폼 프레임워크로 발전했다. 터미널 UI를 중심으로 ACP 기반 daemon, MCP 도구 연동, IDE 플러그인, 다언어 SDK가 결합된 구조이며 Apache-2.0 라이선스를 사용한다.

### 주목 이유
현재 GitHub Star 26,609개를 확보했고 Trendshift 배지가 표시될 만큼 빠르게 관심을 모으고 있다. Claude Code 수준의 기능 범위를 오픈소스로 제공하면서 특정 모델이나 사업자에 종속되지 않는 점이 강점이다. 프로젝트 자체의 이슈 등록, PR 제출, 리뷰와 테스트에도 Qwen 에이전트를 활용하는 자기개선 방식도 기술적 화제성을 높인다.

### 실용성 평가
standalone 설치 스크립트, NPM, Homebrew를 지원해 즉시 시험하기 쉽고 기능 범위도 상당히 성숙하다. 특히 모델 선택권과 자동화 확장성이 뛰어나다. 다만 API 비용·로컬 모델 성능·자동 코드 변경 권한을 관리해야 하며, 실험 단계인 daemon 기능과 에이전트의 명령 실행은 격리된 환경에서 검증하는 것이 안전하다.

---

## 2. [livekit/agents](https://github.com/livekit/agents)

> A framework for building realtime voice AI agents 🤖🎙️📹 

- **Stars**: 11,906
- **Language**: Python
- **Topics**: agents, ai, openai, real-time, video, voice
- **License**: Apache-2.0

### 한줄 요약

LiveKit Agents는 음성·영상·텍스트를 실시간으로 처리하는 멀티모달 AI 에이전트를 Python으로 구축하고 서버에서 운영하기 위한 오픈소스 프레임워크다.

### 주요 기능

- STT, LLM, TTS, Realtime API를 원하는 공급자 조합으로 구성할 수 있다.
- WebRTC 기반 클라이언트와 SIP 전화망을 연결해 통화 발신·수신을 지원한다.
- 작업 예약·분산, 사용자별 세션 관리, 멀티 에이전트 간 handoff를 기본 제공한다.
- transformer 기반 semantic turn detection으로 발화 종료를 판단해 불필요한 끼어들기를 줄인다.
- MCP 도구 연동과 LLM judge를 활용한 내장 테스트 프레임워크를 지원한다.

### 사용 시나리오

고객센터 전화 상담, 식당 주문·예약, 다국어 음성 비서, 실시간 회의 전사, 화상 상담용 AI avatar 등에 적합하다. 여러 전문 에이전트가 정보를 수집한 뒤 업무 담당 에이전트로 제어를 넘기는 복합 워크플로도 구현할 수 있다. 터미널의 `console` 모드로 빠르게 검증하고, `dev` 모드로 개발한 뒤 `start` 모드로 운영할 수 있다.

### 기술 스택

주 언어는 Python이며 핵심 구조는 `Agent`, `AgentSession`, `AgentServer`, `entrypoint`로 구성된다. LiveKit의 WebRTC 미디어 서버와 결합하고 OpenAI, Deepgram, Cartesia, Google 계열 모델 등을 플러그인 방식으로 연결한다. 패키지는 PyPI와 `uv`로 관리하며 `pytest`, `ruff`, `pdoc` 기반의 테스트·품질·문서화 환경을 갖췄다. 라이선스는 Apache-2.0이지만 turn detection 모델에는 별도 LiveKit Model License가 적용된다.

### 주목 이유

11,906 stars를 확보한 프로젝트로, 실시간 음성 AI가 단순 데모에서 전화·영상·업무 자동화 단계로 확장되는 흐름과 맞닿아 있다. MCP, 멀티 에이전트 handoff, semantic turn detection, 테스트 자동화를 하나의 프레임워크에 통합하고 완전한 self-hosting도 지원한다는 점이 이번 주 주목할 만한 요소다.

### 실용성 평가

예제와 개발·운영 명령, 다양한 SDK가 준비돼 있어 프로토타입은 즉시 시작할 수 있으며 운영 기반도 비교적 성숙하다. 다만 실제 서비스에서는 LiveKit 및 모델 공급자 인증 정보, 호출 비용, 네트워크 지연, 음성 품질을 별도로 관리해야 한다. 프로젝트가 빠르게 개발 중이므로 API 변경 가능성과 플러그인별 통합 테스트 요구도 고려해야 한다.

---

## 3. [firecrawl/pdf-inspector](https://github.com/firecrawl/pdf-inspector)

> Fast Rust library for PDF inspection, classification, and text extraction. Intelligently detects scanned vs text-based PDFs to enable smart routing decisions.

- **Stars**: 7,827
- **Language**: Rust
- **Topics**: markdown, nodejs, ocr-routing, pdf, pdf-classification, pdf-extraction, pdf-parser, python, rust, text-extraction
- **License**: MIT

### 한줄 요약
`pdf-inspector`는 PDF가 텍스트형인지 스캔형인지 빠르게 분류하고, OCR 없이 구조화된 Markdown으로 변환하는 고성능 Rust 라이브러리다.

### 주요 기능
- 약 10~50ms 안에 PDF를 `TextBased`, `Scanned`, `ImageBased`, `Mixed`로 분류하고 신뢰도와 페이지별 OCR 필요 여부를 제공한다.
- 글꼴과 X/Y 좌표를 활용해 다단 편집, RTL 텍스트, 읽기 순서를 보존하며 본문을 추출한다.
- 제목, 목록, 코드 블록, 링크, 굵게·기울임, 페이지 구분을 자동 판별해 Markdown으로 변환한다.
- PDF 도형과 텍스트 정렬을 함께 분석해 금융표, 각주, 여러 페이지에 이어진 표를 처리한다.
- Python, Node.js/Bun, browser WebAssembly, Rust API와 `pdf2md`, `detect-pdf` CLI를 지원한다.

### 사용 시나리오
대규모 문서 처리 파이프라인에서 먼저 PDF를 분류한 뒤, 텍스트형 문서는 로컬에서 약 150ms에 처리하고 스캔 페이지에만 OCR을 적용할 수 있다. 연구 논문, 보고서, 송장, 재무자료, 법률문서를 검색·RAG·아카이빙용 Markdown으로 변환할 때 특히 유용하다.

### 기술 스택
핵심은 Pure Rust이며 PDF 파싱 의존성은 `lopdf` 하나다. Python은 PyO3, Node.js는 napi-rs, 브라우저는 wasm-bindgen으로 연결한다. 문서를 한 번만 로드해 detector와 extractor가 공유하며, 글꼴 해석→콘텐츠 연산자 분석→레이아웃 복원→표 감지→Markdown 후처리의 모듈형 파이프라인을 사용한다. 라이선스는 MIT다.

### 주목 이유
현재 GitHub Stars 7,827개를 기록했다. 2026년 7월 31일 갱신된 200개 PDF 벤치마크에서 버전 0.2.6이 종합 0.875, 읽기 순서 0.915, 표 0.814로 비교군 최고였고 전체 처리 시간도 0.470초로 가장 빨랐다. 약 54%의 PDF가 OCR 없이 처리 가능하다는 문제의식과 AI 문서 파이프라인의 비용·지연 절감 수요가 맞물린 점이 성장 배경이다.

### 실용성 평가
패키지와 CLI, 다중 언어 바인딩, 재현 가능한 벤치마크가 있어 텍스트형 PDF에는 즉시 도입할 만하다. 다만 OCR 기능 자체는 없으며 손상된 인코딩, 복잡한 그림 중심 문서, 정밀 스캔 문서는 외부 OCR로 우회해야 한다. README의 Rust 수동 설정 예시는 `0.1`로 표시되어 있으므로 실제 도입 시 최신 배포 버전과 API 호환성을 확인하는 것이 안전하다.

---

## 4. [usekaneo/kaneo](https://github.com/usekaneo/kaneo)

> 🎯 All you need. Nothing you don't. Open source project management that works for you, not against you.

- **Stars**: 6,761
- **Language**: TypeScript
- **Topics**: hacktoberfest, hono, issue-management, issue-tracker, jira-alternative, kanban, linear-alternative, project-management, react, self-hosted, typescript
- **License**: MIT

### 한줄 요약
Kaneo는 복잡한 기능을 덜어내고 속도와 사용성에 집중한 TypeScript 기반의 오픈소스·셀프호스팅 프로젝트 및 이슈 관리 도구다.

### 주요 기능
- 깔끔한 Kanban 화면을 중심으로 프로젝트와 이슈를 직관적으로 관리한다.
- 자체 서버에 배포할 수 있어 조직의 업무 데이터를 직접 통제할 수 있다.
- `drim setup`으로 HTTPS, 데이터베이스, 서비스 구성을 자동화한다.
- Docker Compose와 Helm chart를 제공해 단일 서버부터 Kubernetes까지 지원한다.
- MIT 라이선스로 소스 수정, 사내 도입, 상업적 활용이 자유롭다.

### 사용 시나리오
Jira나 Linear의 복잡한 설정과 과도한 알림이 부담스러운 스타트업·개발팀에 적합하다. 소규모 팀의 제품 개발, 이슈 추적, 작업 우선순위 관리에 활용할 수 있으며, 보안이나 규정 때문에 프로젝트 데이터를 외부 SaaS에 저장하기 어려운 조직은 사내 인프라에 직접 구축할 수 있다.

### 기술 스택
주 언어는 TypeScript이며 React 기반 웹 화면과 Hono 계열 백엔드 구성이 토픽으로 제시된다. 데이터 저장소는 PostgreSQL 16을 사용하고, 공식 컨테이너 `ghcr.io/usekaneo/kaneo:latest`가 웹과 API를 함께 제공한다. 기본 서비스 포트는 `5173`이다. 개발 환경은 pnpm으로 관리하며 Docker Compose, Kubernetes, Helm 배포 방식을 지원한다.

### 주목 이유
현재 GitHub Star **6,761개**를 확보했으며 `jira-alternative`, `linear-alternative`, `self-hosted` 토픽이 보여주듯 고비용·고복잡도 협업 SaaS의 대안을 찾는 흐름과 맞닿아 있다. 최소 기능과 빠른 성능을 강조하면서도 간편 설치, PostgreSQL, Kubernetes 지원까지 갖춘 점이 관심을 끄는 핵심 요인이다. 다만 최근 7일간의 Star 증가량은 제공된 정보만으로 확인할 수 없다.

### 실용성 평가
Docker Compose나 drim을 이용하면 즉시 시험 운영하기 좋고, 자동 HTTPS와 데이터베이스 구성도 배포 부담을 낮춘다. 반면 프로덕션에서는 `POSTGRES_PASSWORD`, `AUTH_SECRET`, 백업, TLS, 업그레이드 정책을 별도로 관리해야 한다. Star와 문서·커뮤니티 규모는 유망하지만, Jira급 고급 워크플로와 연동 기능이 필요한 조직은 기능 충족 여부를 먼저 검증하는 것이 안전하다.

---

## 5. [vicinaehq/vicinae](https://github.com/vicinaehq/vicinae)

> A focused launcher for your desktop - native, fast, extensible

- **Stars**: 8,773
- **Language**: C++
- **Topics**: app-launcher, cpp23, linux, macos, nodejs, poweruser, productivity, qt, raycast, react
- **License**: GPL-3.0

### 한줄 요약
Vicinae는 데스크톱 작업을 하나의 명령 팔레트로 통합하는 빠르고 확장 가능한 C++ 기반 네이티브 런처다.

### 주요 기능
- 앱·파일 검색과 창 전환을 통해 키보드 중심의 빠른 탐색 지원
- 클립보드 기록, snippets 기반 텍스트 확장, emoji picker 제공
- 브라우저 탭 전환, 계산기, 글꼴 탐색, 볼륨 제어 기능 내장
- React/TypeScript 확장과 script commands를 지원하며 Raycast 생태계와 호환
- Linux 사용자를 위한 dmenu 방식의 사용자 정의 메뉴 지원

### 사용 시나리오
개발자나 파워 유저가 마우스 사용을 줄이고 앱 실행, 파일 검색, 반복 문구 입력, 계산, 창·브라우저 탭 전환을 단축키 기반으로 처리할 때 유용하다. 기존 Raycast 확장 또는 script commands를 활용해 업무 자동화 명령을 데스크톱 검색창에 통합하려는 경우에도 적합하다.

### 기술 스택
주요 언어는 C++이며 `cpp23`, `Qt`, `Node.js`, `React`, `TypeScript` 관련 기술을 활용한다. 핵심 기능은 네이티브 애플리케이션으로 구현하면서 확장 기능은 웹 기술로 작성하는 구조다. Vicinae store와 Raycast store를 앱 내부에서 연동하며, macOS 계산기 백엔드에는 SoulverCore를 사용한다. 라이선스는 GPL-3.0이다.

### 주목 이유
현재 8,773 stars를 확보해 오픈소스 데스크톱 생산성 도구로 상당한 관심을 받고 있다. Raycast와 유사한 사용 경험을 제공하면서 Linux까지 겨냥하고, 기존 Raycast 확장 생태계를 재사용할 수 있다는 점이 차별점이다. 네이티브 성능과 개방형 확장 모델을 함께 원하는 수요에도 부합한다.

### 실용성 평가
기본 기능이 다양하고 공식 문서, 확장 스토어, Discord 커뮤니티까지 갖춰 즉시 사용해 볼 수 있는 수준이다. 다만 README에는 구체적인 버전, 벤치마크, 플랫폼별 지원 범위가 제시되지 않았으므로 도입 전 공식 문서에서 설치 조건과 기능 차이를 확인해야 한다. GPL-3.0의 배포 의무도 상용 제품에 통합할 경우 검토가 필요하다.

---
