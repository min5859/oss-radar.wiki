# Weekly OSS Radar - 2026-11-07

> Auto-generated on 2026-11-07 05:02 KST

---

## 1. [react/react](https://github.com/react/react)

> The library for web and native user interfaces.

- **Stars**: 252,180
- **Language**: JavaScript
- **Topics**: declarative, frontend, javascript, library, react, ui
- **License**: MIT

### 한줄 요약
React는 웹과 네이티브 사용자 인터페이스를 선언형·컴포넌트 기반으로 구축하기 위한 JavaScript 라이브러리입니다. MIT 라이선스이며 Stars는 252,180개입니다.

### 주요 기능
- **선언형 UI**: 상태별로 뷰를 설계하면 데이터가 바뀔 때 React가 필요한 부분만 효율적으로 갱신합니다.
- **컴포넌트 기반**: 자체 상태를 관리하는 캡슐화된 컴포넌트를 조합해 복잡한 UI를 만듭니다. 로직은 템플릿이 아니라 JavaScript로 작성합니다.
- **Learn Once, Write Anywhere**: Node 기반 서버 렌더링과 React Native 기반 모바일 앱을 지원합니다.
- **JSX 문법**: HTML과 유사한 문법으로 가독성을 높입니다. 필수는 아닙니다.
- **점진적 도입**: 기존 프로젝트에 일부만 적용할 수도 있고, 새 프로젝트의 전체 툴체인으로 쓸 수도 있습니다.

### 사용 시나리오
- 상태 변화가 잦은 SPA나 대시보드를 개발할 때 사용합니다.
- 기존 서버 렌더링 페이지에 인터랙티브 위젯을 단계적으로 추가할 때 사용합니다.
- 웹과 React Native 앱이 UI 로직과 개발 경험을 공유해야 할 때 사용합니다.
- Next.js 같은 프레임워크의 기반 라이브러리로 쓰입니다.

### 기술 스택
- 언어는 JavaScript이고, 컴파일러 쪽은 TypeScript CI가 있습니다.
- `react`와 `react-dom/client`의 `createRoot` API를 사용합니다.
- 런타임 빌드·테스트와 Compiler 빌드를 GitHub Actions로 관리합니다.
- 토픽은 declarative, frontend, javascript, library, react, ui입니다.

### 주목 이유
README만으로는 이번 주에 갑자기 주목받는 구체적 이유를 알 수 없습니다. 저장소가 `react/react` 조직 경로로 노출된 점과 Compiler CI 배지가 보이는 점은 활발한 core 개발이 계속되고 있다는 신호입니다. 252K stars라는 규모에서 알 수 있듯이 프론트엔드 생태계의 표준이며, AI·웹 앱 개발 열기 속에서 꾸준히 참조되고 있습니다.

### 실용성 평가
- **즉시 사용 가능**: 가장 널리 쓰이는 UI 라이브러리이고, react.dev에 튜토리얼과 API 레퍼런스가 잘 갖춰져 있습니다.
- **성숙도**: 매우 높습니다. npm 배포와 CI가 안정적으로 운영되고 있습니다.
- **주의점**: React는 UI 라이브러리여서 라우팅, 데이터 페칭, 빌드 환경은 별도로 선택해야 합니다. 신규 프로젝트에는 공식 문서가 안내하는 툴체인이나 프레임워크 사용을 권장합니다. 이미 잘 알려진 프로젝트이므로 "신규 발굴"보다는 "트렌드 기준점" 성격의 항목입니다.

---

## 2. [zed-industries/zed](https://github.com/zed-industries/zed)

> Code at the speed of thought – Zed is a high-performance, multiplayer code editor from the creators of Atom and Tree-sitter.

- **Stars**: 93,429
- **Language**: Rust
- **Topics**: gpui, rust-lang, text-editor, zed
- **License**: NOASSERTION

### 한줄 요약
Zed는 Atom과 Tree-sitter를 만든 팀이 Rust로 개발한 고성능 멀티플레이어 코드 에디터로, 현재 star는 93,429개입니다.

### 주요 기능
- **고성능 에디터**: Rust와 자체 UI 프레임워크 GPUI로 만들어 빠르게 반응합니다. 토픽에 `gpui`가 있습니다.
- **멀티플레이어 협업**: 여러 사용자가 같은 코드를 실시간으로 함께 편집할 수 있습니다.
- **Tree-sitter 기반 분석**: 구문 인식과 코드 파싱에 Tree-sitter를 활용합니다.
- **크로스 플랫폼**: macOS, Linux, Windows용 바이너리와 패키지 매니저 설치를 지원합니다.
- **문서화된 빌드 절차**: 플랫폼별 빌드 문서가 있습니다.

### 사용 시나리오
- 대형 코드베이스에서 VS Code나 Atom 같은 Electron 기반 에디터의 느린 반응이 불편할 때 대안으로 쓸 수 있습니다.
- 원격 페어 프로그래밍이나 팀 코드 리뷰처럼 실시간 협업이 필요한 개발 환경에 적합합니다.
- Rust 및 GPUI 기반 데스크톱 앱에 관심 있는 개발자가 코드를 연구하거나 기여하는 용도로도 쓸 수 있습니다.

### 기술 스택
- **언어**: Rust
- **UI**: GPUI (자체 GPU 가속 UI 프레임워크)
- **파싱**: Tree-sitter
- **라이선스 관리**: `cargo-about`으로 서드파티 라이선스를 자동 점검하며, CI에서 검증합니다.
- **구조**: 다수의 crate로 나뉜 Cargo workspace 구조로 보이며, 별도의 crate마다 라이선스 설정을 요구합니다.

### 주목 이유
Zed는 star가 93,429개에 달하는 대표적인 Rust 기반 에디터 프로젝트입니다. 성능을 중시하는 개발 도구와 협업 기능이 주목받는 흐름 속에서 계속 관심을 받고 있습니다. README만으로는 이번 주 급등 요인을 확인할 수 없으므로, 구체적인 이유는 릴리스나 이슈 등 추가 자료가 필요합니다.

### 실용성 평가
- **즉시 사용 가능**: 공식 다운로드와 패키지 매니저로 바로 설치할 수 있어 실사용 진입장벽이 낮습니다.
- **성숙도**: 규모와 CI 체계를 볼 때 활발하게 유지되는 프로젝트입니다.
- **주의점**: Web 버전은 아직 지원하지 않습니다. 라이선스는 주로 GPL-3.0-or-later이고 일부 Apache-2.0 구성요소가 있습니다. GitHub 메타데이터에는 NOASSERTION으로 표시되므로 상업적 이용이나 재배포 시 확인이 필요합니다. 후원금은 별도 혜택 없이 Zed Industries의 일반 수익으로 처리됩니다.

---

## 3. [AsyncFuncAI/deepwiki-open](https://github.com/AsyncFuncAI/deepwiki-open)

> Open Source DeepWiki: AI-Powered Wiki Generator for GitHub/Gitlab/Bitbucket Repositories. Join the discord: https://discord.gg/gMwThUMeme

- **Stars**: 18,372
- **Language**: Python
- **Topics**: ai, codex, gemini, github, grok-cli, ollama, open-source, openai, openrouter, self-hosted, wiki
- **License**: MIT

### 한줄 요약
**DeepWiki-Open**(Grok-Wiki)은 GitHub, GitLab, Bitbucket 레포지토리 주소만 입력하면 코드 구조를 분석해 다이어그램이 포함된 인터랙티브 Wiki를 자동 생성하는 오픈소스 AI 문서화 도구입니다.

### 주요 기능
- 코드 구조를 분석하고 종합 문서를 자동 생성합니다.
- 동작 방식을 설명하는 시각적 다이어그램을 만듭니다.
- 생성한 문서를 탐색하기 쉬운 Wiki 형태로 정리합니다.
- 코드 중심의 가이드 투어용 codemap을 생성합니다.
- Helm chart(`charts/deepwiki-open`)로 Kubernetes에 배포할 수 있습니다. Ingress와 Gateway API를 지원하고, `~/.adalflow`는 PVC에 보관합니다.

### 사용 시나리오
- 처음 접하는 대형 코드베이스를 빠르게 파악해야 할 때 씁니다.
- 신규 팀원 온보딩용 문서를 자동으로 만들 때 씁니다.
- 사내 비공개 레포를 외부로 보내지 않고 self-hosted 환경(Ollama 등)에서 문서화할 때 씁니다.
- 오픈소스 프로젝트의 아키텍처를 학습하거나 분석할 때 씁니다.

### 기술 스택
- 주 언어는 Python이며 프런트엔드 포트는 3000, API 포트는 8001입니다.
- 토픽상 OpenAI, Gemini, OpenRouter, Ollama 등 여러 LLM provider를 지원합니다.
- 사용하는 provider 키는 `GOOGLE_API_KEY`, `OPENAI_API_KEY` 같은 환경변수나 Secret으로 주입합니다.
- 컨테이너 이미지는 `ghcr.io/asyncfuncai/deepwiki-open`으로 배포됩니다.
- 라이선스는 MIT입니다.

### 주목 이유
- Devin의 DeepWiki 같은 'AI가 레포를 자동 문서화'하는 흐름의 대표적인 오픈소스 대안으로, star가 **18,372개**에 달합니다.
- Deepwiki-Open 2.0이 Grok-Wiki(grok-wiki.com)로 공개되면서 관심이 다시 커졌습니다.
- Helm chart 추가로 운영 환경 도입 장벽이 낮아졌습니다.
- codex, grok-cli 등 최신 AI 에이전트 생태계와 맞물려 있습니다.

### 실용성 평가
- Docker나 Helm으로 바로 배포할 수 있고 다국어 README와 활발한 커뮤니티(Discord)를 갖춰 도입이 쉽습니다.
- 문서 품질은 선택한 LLM과 API 비용에 좌우됩니다.
- 큰 레포는 토큰 비용과 처리 시간이 늘 수 있습니다.
- 개인 구현 프로젝트이므로 기업 도입 전에 보안, 키 관리, 업데이트 지속성을 점검하는 것이 좋습니다.
- 위 내용은 README 기준이며, 세부 기능과 성능은 직접 검증이 필요합니다.

---

## 4. [prometheus/prometheus](https://github.com/prometheus/prometheus)

> The Prometheus monitoring system and time series database.

- **Stars**: 67,096
- **Language**: Go
- **Topics**: alerting, graphing, hacktoberfest, metrics, monitoring, prometheus, time-series
- **License**: Apache-2.0

### 한줄 요약
Prometheus는 CNCF 프로젝트로, 설정된 대상에서 주기적으로 메트릭을 수집하고 규칙을 평가해 알림까지 보내는 모니터링 시스템 겸 시계열 데이터베이스입니다.

### 주요 기능
- **다차원 데이터 모델**: 메트릭 이름과 key/value 레이블 조합으로 시계열을 정의합니다.
- **PromQL**: 레이블 차원을 활용하는 강력하고 유연한 쿼리 언어입니다.
- **HTTP pull 모델**: 대상에서 메트릭을 직접 가져옵니다. 배치 작업은 중간 게이트웨이로 push할 수 있습니다.
- **서비스 디스커버리**: Kubernetes 등 다양한 SD 플러그인과 정적 설정을 지원합니다. 빌드 태그로 SD를 선택적으로 제외할 수 있습니다.
- **독립 운영과 확장**: 분산 스토리지 없이 단일 서버 노드가 자율적으로 동작하며, 계층형·수평 federation을 지원합니다.

### 사용 시나리오
- 마이크로서비스와 Kubernetes 클러스터의 CPU, 메모리, 요청 지연 시간을 수집해 장애를 조기에 감지합니다.
- 임계값 기반 알림 규칙을 만들어 운영팀에 통보합니다.
- Grafana 등과 연동해 대시보드를 구성하고, 여러 Prometheus 서버를 federation으로 묶어 대규모 환경을 관측합니다.

### 기술 스택
- 언어는 Go이고, 웹 UI는 React(NodeJS, npm 10 이상 필요)입니다.
- 빌드는 `make build`와 promu를 사용하며, `prometheus`와 `promtool` 바이너리를 생성합니다.
- 배포는 Quay.io와 Docker Hub의 이미지 및 사전 컴파일 바이너리로 제공됩니다.
- Remote Write protobuf는 buf.build에 별도로 공개되어 있습니다(실험적).
- 라이선스는 Apache-2.0입니다.

### 주목 이유
Stars가 67,096개에 이르는 클라우드 네이티브 관측성(observability)의 사실상 표준입니다. 이번 주 급등했다기보다 v3 계열 릴리스(Go 모듈 태그 v0.3y.z)와 OpenTelemetry, 클라우드 네이티브 모니터링 확산이라는 흐름 속에서 꾸준히 주목받는 것으로 보입니다. README만으로는 이번 주의 구체적인 변화를 확인할 수 없습니다.

### 실용성 평가
- **즉시 사용 가능**: `docker run -p 9090:9090 prom/prometheus` 한 줄로 바로 실행할 수 있습니다. CII Best Practices, OpenSSF Scorecard, OSS-Fuzz 등으로 성숙도도 높습니다.
- **주의점**: 단일 노드 중심 설계라 장기 보관과 글로벌 뷰에는 별도 솔루션이 필요합니다. 이 저장소는 라이브러리로 쓰도록 설계되지 않았고, 내부 Go API는 마이너 릴리스에서도 깨질 수 있습니다. `go install`로 빌드하면 웹 에셋이 포함되지 않으므로 `make build`를 권장합니다.

---

## 5. [rails/rails](https://github.com/rails/rails)

> Ruby on Rails

- **Stars**: 58,965
- **Language**: Ruby
- **Topics**: activejob, activerecord, framework, html, mvc, rails, ruby
- **License**: MIT

### 한줄 요약
Ruby on Rails는 MVC 패턴에 따라 데이터베이스 기반 웹 애플리케이션을 만드는 데 필요한 요소를 모두 갖춘 풀스택 웹 프레임워크입니다.

### 주요 기능
- **Active Record / Active Model**: DB 행을 객체로 다루고 비즈니스 로직을 붙이는 ORM과 모델 인터페이스를 제공합니다.
- **Action Pack / Action View**: 라우팅과 컨트롤러, ERB 기반 템플릿 렌더링을 담당합니다.
- **Active Job, Action Mailer, Action Mailbox**: 백그라운드 작업 처리와 이메일 발송·수신을 지원합니다.
- **Action Cable, Active Storage, Action Text**: WebSocket 통합, 클라우드·로컬 파일 첨부, 리치 텍스트 처리를 제공합니다.
- **Active Support**: 유틸리티 클래스와 표준 라이브러리 확장 모음입니다. Rails 밖에서도 독립적으로 쓸 수 있습니다.

### 사용 시나리오
스타트업 MVP, 커머스, SaaS, 콘텐츠 관리 시스템처럼 DB를 중심으로 하는 웹 서비스를 빠르게 구축할 때 적합합니다. `rails new myapp` 한 줄로 프로젝트를 만들고 `bin/rails server`로 바로 실행할 수 있습니다. Active Record나 Active Support처럼 일부 컴포넌트만 다른 Ruby 프로젝트에 단독으로 도입하는 사용 방식도 가능합니다.

### 기술 스택
- 언어는 Ruby이고 라이선스는 MIT입니다.
- 여러 독립 gem(activerecord, actionpack 등)을 묶은 모노레포 구조입니다.
- "설정보다 관례(Convention over Configuration)"를 따르는 MVC 아키텍처입니다.
- 요청은 Action Dispatch가 라우팅해 `ActionController::Base`를 상속한 컨트롤러로 전달합니다.
- Active Job은 다양한 큐 백엔드를 추상화합니다.

### 주목 이유
Rails는 약 58,965개의 star를 가진 성숙한 프로젝트입니다. 이번 주에 주목받는 구체적인 계기는 README만으로는 알 수 없습니다. 다만 MVC 풀스택 프레임워크로서 오랜 기간 꾸준한 지지를 받고 있고, 메일·잡·스토리지·실시간 통신까지 한 번에 제공하는 "배터리 포함" 철학이 소규모 팀의 생산성 측면에서 다시 평가받는 흐름과 맞닿아 있습니다.

### 실용성 평가
- **즉시 사용 가능**: `gem install rails`로 설치하고 가이드 문서(Getting Started, API 문서)를 따라가면 됩니다. 문서와 커뮤니티가 매우 풍부합니다.
- **성숙도**: 장기간 검증된 프레임워크이고 보안 취약점 신고 정책(security policy)과 행동 강령이 갖춰져 있습니다.
- **주의점**: 풀스택 구조라 학습 범위가 넓습니다. Ruby 런타임이 필요하며, 관례에 크게 의존하므로 내부 동작 이해가 필요합니다. 대규모 트래픽에서는 성능 튜닝과 아키텍처 설계를 별도로 고려해야 합니다.

---
