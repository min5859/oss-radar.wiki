# Weekly OSS Radar - 2026-12-17

> Auto-generated on 2026-12-17 05:02 KST

---

## 1. [gofiber/fiber](https://github.com/gofiber/fiber)

> ⚡️ Express inspired web framework written in Go

- **Stars**: 40,615
- **Language**: Go
- **Topics**: express, expressjs, fast, fiber, flexible, framework, friendly, go, golang, hacktoberfest, hacktoberfest2020, nodejs, performance, rest-api, web
- **License**: MIT

### 한줄 요약
Fiber는 Go용 고성능 HTTP 엔진 Fasthttp 위에 만든 Express 스타일 웹 프레임워크입니다. 제로 메모리 할당과 개발 편의성을 목표로 합니다.

### 주요 기능
- Express와 비슷한 라우팅 API: 파라미터, 와일드카드, 선택 파라미터, `Group`, 라우트 네이밍
- 내장 미들웨어 30여 개: logger, cors, csrf, limiter, session, compress(gzip/brotli/zstd), helmet, openapi, healthcheck 등
- WebSocket, Socket.io, Server-Sent Events 지원
- 템플릿 엔진 9종 지원(`gofiber/template`)과 정적 파일 서빙
- `net/http` 핸들러와 Express 스타일(`fiber.Req`/`fiber.Res`) 핸들러 자동 어댑팅

### 사용 시나리오
- Node.js/Express 경험자가 Go로 REST API나 마이크로서비스를 빠르게 구축할 때
- 처리량이 중요한 API 게이트웨이, 프록시, 실시간 서비스(WebSocket/SSE)를 만들 때
- 기존 Fiber v2 프로젝트를 `fiber migrate --to v3` CLI로 v3로 올릴 때

### 기술 스택
- 언어: Go. v3는 Go 1.26 이상이 필요합니다.
- 기반: Fasthttp과 `unsafe` 기반 최적화. 라이선스는 MIT입니다.
- 모듈 경로는 `github.com/gofiber/fiber/v3`이며, 스토리지 드라이버(`storage`)와 `contrib` 같은 외부 모듈 생태계가 있습니다.
- 핸들러 시그니처는 `func(c fiber.Ctx) error`입니다.

### 주목 이유
- 현재 Star는 40,615개로, Go 웹 프레임워크 중 최상위권입니다.
- v3 시대에 들어 `openapi`, `paginate`, `deprecation`(RFC 9745), `hostauthorization` 같은 최신 미들웨어가 추가되고 있습니다.
- README에서 보안 모범 사례를 강조합니다. 예로 TrustProxy IP 스푸핑 방지, WebSocket 읽기 제한, DNS rebinding 방어가 있습니다. 이는 프로덕션 지향 성숙도를 보여줍니다.

### 실용성 평가
- 즉시 사용할 수 있습니다. 문서, 레시피, Discord 커뮤니티, 테스트·린트 체계가 갖춰져 있습니다.
- Fasthttp 기반이라 `net/http` 생태계와 완전 호환되지는 않습니다. 어댑터를 쓰면 성능 오버헤드가 생깁니다.
- 컨텍스트 값은 요청 간에 재사용됩니다(제로 할당). 핸들러 밖에서 참조를 보관하면 안 됩니다.
- `unsafe`를 쓰기 때문에 최신 Go 버전과 호환이 늦을 수 있습니다.
- v2에서 v3로 넘어가며 API가 바뀌었으므로 마이그레이션 시 테스트가 필요합니다.

---

## 2. [jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course)

- **Stars**: 10,831
- **Language**: Python
- **License**: MIT

### 한줄 요약
`jamwithai/production-agentic-rag-course`는 arXiv 논문을 자동 수집·분석해 연구 질문에 답하는 연구 어시스턴트를 만들면서, 프로덕션급 RAG와 Agentic RAG를 7주 동안 배우는 실습형 오픈소스 강좌입니다. (Star 10,831개, MIT 라이선스)

### 주요 기능
- **데이터 파이프라인**: Airflow로 arXiv API 논문을 매일 수집하고, Docling으로 PDF를 파싱해 PostgreSQL에 저장합니다.
- **하이브리드 검색**: OpenSearch 2.19의 BM25 키워드 검색에 Jina AI 임베딩을 더하고, RRF로 결과를 융합합니다.
- **RAG 파이프라인**: Ollama 로컬 LLM을 쓰고, SSE 스트리밍 응답과 Gradio UI를 제공합니다.
- **운영 모니터링**: Langfuse로 추적하고 Redis로 캐싱합니다. README에 따르면 캐싱으로 150~400배 속도 향상이 가능합니다.
- **Agentic RAG**: LangGraph로 guardrail, 문서 grading, 쿼리 재작성, 적응형 검색을 구현하고 Telegram 봇과 연동합니다.

### 사용 시나리오
- RAG 시스템을 처음부터 끝까지 학습하려는 AI/ML·소프트웨어 엔지니어의 실습 교재로 쓸 수 있습니다.
- 사내 문서나 논문 검색·질의응답 시스템을 만들 때 참고할 레퍼런스 아키텍처로 쓸 수 있습니다.
- 주차별 release 태그(week1.0~week7.0)를 clone해 원하는 단계부터 학습할 수 있습니다.

### 기술 스택
- Python 3.12+, FastAPI 0.115+, PostgreSQL 16, OpenSearch 2.19, Apache Airflow 3.0, Ollama, Redis, Langfuse, LangGraph, Gradio
- Docker Compose로 서비스를 묶어 실행합니다.
- 개발 도구는 UV, Ruff, MyPy, Pytest입니다.
- 구조는 `routers` / `services` / `models` / `schemas`로 나뉘어 있습니다.

### 주목 이유
- "벡터 검색부터 시작하지 말고 키워드 검색 기반을 먼저 다진 뒤 하이브리드로 확장한다"는 실무 접근을 내세웁니다.
- RAG에서 Agentic RAG(LangGraph)로 넘어가는 최근 트렌드를 다룹니다.
- 무료 강좌이고, 블로그와 노트북이 함께 제공됩니다.

### 실용성 평가
- 학습용으로는 완성도가 높습니다. 주차별 노트북, 블로그, Makefile이 갖춰져 있습니다.
- 프로덕션에 그대로 쓰기에는 한계가 있습니다. arXiv 도메인에 특화되어 있고, 인증과 확장성 같은 운영 요소는 직접 보강해야 합니다.
- 실행하려면 8GB 이상의 RAM, 20GB 이상의 디스크, Docker가 필요하고, Jina와 Telegram 같은 API 키도 설정해야 합니다.
- Phase 1이라고 밝히고 있어, 이후 단계가 계속 추가될 것으로 보입니다.

---

## 3. [TracksApp/tracks](https://github.com/TracksApp/tracks)

> Tracks is a GTD™ web application, built with Ruby on Rails

- **Stars**: 1,240
- **Language**: Ruby
- **Topics**: getting-things-done, gtd, productivity, rails, ruby, todo, tracks
- **License**: GPL-2.0

### 한줄 요약
Tracks는 Ruby on Rails로 만든 GTD™(Getting Things Done) 방식의 셀프호스팅 웹 할 일 관리 애플리케이션입니다.

### 주요 기능
- GTD 워크플로 지원: 할 일(action), 프로젝트, 컨텍스트 기반 관리
- 웹 기반 인터페이스를 제공하며 직접 서버에 설치해 운영 가능
- Weblate를 통한 커뮤니티 다국어 번역 지원
- GitHub Actions CI와 CII Best Practices 배지로 관리되는 개발 프로세스
- 호스팅 서비스(Taskitin 등)와 상세한 Wiki 설치·업그레이드 문서 제공

### 사용 시나리오
개인 데이터를 직접 통제하며 GTD 방식으로 업무와 일상을 관리하려는 사용자에게 적합합니다. 예를 들면 "@집", "@사무실" 같은 컨텍스트별로 다음 행동을 정리하거나, 프로젝트별 진행 상황을 점검하는 주간 리뷰에 쓸 수 있습니다. 직접 운영이 부담스러우면 호스팅 버전을 이용할 수 있습니다.

### 기술 스택
언어는 Ruby이고 프레임워크는 Rails입니다. 라이선스는 GPL-2.0입니다. 제공된 README에는 데이터베이스나 의존성 정보가 없어, 자세한 내용은 Wiki의 Installation 문서를 확인해야 합니다. 전형적인 Rails MVC 구조의 웹 앱으로 추정됩니다.

### 주목 이유
현재 Star는 1,240개입니다. 이번 주 급상승한 구체적인 계기는 README만으로는 확인되지 않습니다. 다만 생산성 도구와 셀프호스팅에 대한 관심이 계속 이어지고 있고, 이 흐름이 배경일 수 있습니다. 원 개발자 bsag가 시작한 오래된 프로젝트로, 현재는 ZeiP가 주 메인테이너를 맡고 있습니다.

### 실용성 평가
오랜 기간 유지된 성숙한 프로젝트로, CI, 번역 체계, 설치 문서가 갖춰져 있어 바로 쓸 수 있습니다. 다만 Rails 앱이라 Ruby 환경과 서버 운영 경험이 필요하고, 업그레이드 전에는 반드시 데이터를 백업해야 합니다. GPL-2.0이라 수정 후 배포할 때 라이선스 조건을 지켜야 합니다. 최신 Ruby·Rails 버전 호환성은 Wiki나 이슈에서 따로 확인하는 것이 좋습니다.

---

## 4. [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)

> Community maintained hardware plugin for vLLM on Huawei Ascend

- **Stars**: 3,336
- **Language**: Python
- **Topics**: inference, llm, llm-serving, llmops, mlops, model-serving, transformer, vllm
- **License**: Apache-2.0

> *분석 생성에 실패하여 레포 설명을 표시합니다.*

Community maintained hardware plugin for vLLM on Huawei Ascend

---

## 5. [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)

> A fast, native Microsoft Teams chat client.

- **Stars**: 2,494
- **Language**: Rust
- **Topics**: artcraft, gpui, ms-teams, rust
- **License**: MIT

### 한줄 요약
Rusty Teams는 Rust와 GPUI로 만든 Microsoft Teams용 비공식 네이티브 데스크톱 클라이언트입니다. Windows, Linux, macOS를 지원하며, 로그인만 하면 바로 쓸 수 있습니다.

### 주요 기능
- 채팅과 채널: 핀 순서, 채팅 폴더, 읽음 확인, 활동 피드, 오프라인 전문 검색(SQLite FTS5), `Ctrl+K` 전환기를 제공합니다.
- 메시지 작성기: 편집, 삭제, 리액션, 전달, @멘션, GIF, Adaptive Cards, Markdown 단축키, 예약 전송(`Ctrl+Shift+Enter`)을 지원합니다.
- 통화와 회의: 1:1 및 그룹 통화, 화면 공유, 배경 흐림, 실시간 자막을 지원합니다. 다만 아직 불안정합니다.
- 캘린더: Outlook 캘린더를 지원하고, Google Calendar와 병합할 수도 있습니다.
- MCP 서버: 로컬 MCP 서버(기본 꺼짐)로 Claude Code, Codex CLI, Cursor 등 에이전트가 허용된 채팅을 읽고 답장을 제안할 수 있습니다. 전송은 사용자가 직접 합니다.

### 사용 시나리오
공식 Teams 앱이 무겁게 느껴지는 직장인이나 개발자가 가벼운 대안으로 쓸 수 있습니다. 회사 테넌트 계정으로 별도 앱 등록 없이 로그인합니다. Linux 사용자는 공식 데스크톱 클라이언트가 없으므로 특히 유용합니다. 코딩 에이전트와 연동해 메시지 요약이나 답장 초안 작성에도 쓸 수 있습니다.

### 기술 스택
- 언어는 Rust(2024 edition)이고, UI는 GPUI를 씁니다.
- 로컬 캐시는 SQLite를 쓰고, 통화에는 libwebrtc를 씁니다.
- 숨겨진 브라우저 페이지(Windows는 WebView2, Linux·macOS는 헤드리스 Chromium/Firefox 계열)를 CDP로 제어합니다. 이 페이지의 MSAL 토큰을 빌려 Graph, chat service(ic3), Trouter 소켓을 Rust에서 호출합니다.
- `app`, `core`, `store`, `calling`, `graph`, `mcp` 등 16개 crate로 구성된 워크스페이스이며, 라이선스는 MIT입니다.

### 주목 이유
Star가 2,494개에 이릅니다. Electron 기반 Teams의 무거움에 대한 불만, Rust 네이티브 GUI(GPUI) 확산, 그리고 MCP를 통한 AI 에이전트 연동 트렌드가 겹쳤습니다. Linux·macOS까지 아우르는 크로스플랫폼 지원과 nightly 빌드, 활발한 Discord 커뮤니티도 관심을 끈 요인입니다.

### 실용성 평가
메시지, 채널, 검색, 캘린더 같은 일상 기능은 바로 써볼 만합니다. 하지만 통화와 회의는 README가 직접 "불안정"하다고 밝히므로 중요한 회의에는 공식 앱을 병행해야 합니다. 또한 Microsoft 비공식 웹 API에 의존하기 때문에 API가 바뀌면 언제든 깨질 수 있고, 회사 보안 정책이나 약관상 허용되는지도 확인해야 합니다. 비밀번호는 저장하지 않고 토큰은 메모리에만 보관해 보안 설계는 신중한 편입니다. macOS는 Apple Silicon(macOS 14+)을 우선 지원합니다.

---
