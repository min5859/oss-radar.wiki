# Weekly OSS Radar - 2026-11-11

> Auto-generated on 2026-11-11 05:02 KST

---

## 1. [we-promise/sure](https://github.com/we-promise/sure)

> The personal finance app for everyone (by everyone)

- **Stars**: 11,773
- **Language**: Ruby
- **License**: AGPL-3.0

### 한줄 요약
Sure는 폐기된 Maybe Finance 프로젝트를 커뮤니티가 포크해 이어가는, 셀프 호스팅 가능한 오픈소스 개인 재무·자산관리 앱입니다.

### 주요 기능
- 대시보드에서 현금흐름, 순자산(net worth), 지출·유출 내역을 한눈에 확인
- AI 어시스턴트가 저축 현황 같은 재무 질문에 답변
- 브라우저, macOS 데스크톱 앱, 모바일 앱, API 클라이언트, LLM 에이전트 등 다양한 클라이언트 지원
- Docker 기반 셀프 호스팅과 Render, PikaPods, Hostim 원클릭 배포
- 데모 데이터(`rake demo_data:default`)로 바로 체험 가능

### 사용 시나리오
개인 금융 데이터를 외부 SaaS에 맡기고 싶지 않은 사용자가 자기 서버에 설치해 가계부와 자산 현황을 관리할 때 적합합니다. OpenAI 등 LLM을 연결해 소비 패턴을 자연어로 질의하거나, API로 다른 도구와 연동하는 용도로도 쓸 수 있습니다. 개발자는 Rails 기반 금융 앱 코드를 학습하거나 기여하는 데 활용할 수 있습니다.

### 기술 스택
- 언어/프레임워크: Ruby (Rails 기반)
- 데이터: PostgreSQL 9.3 초과, Redis 5.4 초과, Sidekiq 백그라운드 워커
- AI용 pgvector 지원 Postgres와 외부 AI 게이트웨이(AlphaClaw/OpenClaw) 연동 옵션
- Skylight 성능 모니터링 공개 대시보드, Pipelock 보안 스캔 CI 적용
- 라이선스: AGPL-3.0

### 주목 이유
Star 11,773개로, 약 100만 달러가 투입됐다가 중단된 Maybe Finance의 코드베이스를 커뮤니티가 되살린 점이 관심을 끕니다. 프라이버시 중시 셀프 호스팅 흐름과 AI 어시스턴트·LLM 에이전트 연동이라는 트렌드가 맞물려 있습니다.

### 실용성 평가
완성도 있게 동작하는 앱이며 Docker 문서와 원클릭 배포가 잘 갖춰져 있어 바로 써볼 수 있습니다. 다만 커뮤니티 유지 프로젝트라 지속성이 유지보수자 활동에 달려 있습니다. 데이터가 많을 때 성능 이슈가 있다고 README가 직접 밝히고 있습니다. AGPL-3.0이므로 수정 후 서비스로 제공할 때는 소스 공개 의무가 있고, "Maybe" 상표는 사용할 수 없습니다. 금융 데이터를 다루므로 백업과 보안 설정에도 신경 써야 합니다.

---

## 2. [tokio-rs/topcoat](https://github.com/tokio-rs/topcoat)

> A batteries-included framework for building web apps

- **Stars**: 6,720
- **Language**: Rust
- **License**: MIT

### 한줄 요약
**tokio-rs/topcoat**는 Tokio 팀이 만든 Rust 풀스택 웹 프레임워크로, 서버 렌더링 중심의 `view!` 매크로와 Rust 코드를 JavaScript로 변환하는 클라이언트 반응성을 하나의 배터리 포함 구조로 제공합니다.

### 주요 기능
- **서버 렌더링 + async 컴포넌트**: 컴포넌트에서 DB를 직접 조회할 수 있어 별도 API 계층이 필요 없습니다.
- **`$(...)` 듀얼 표현식**: 타입 검사된 Rust 코드를 서버 초기 렌더링에 쓰고 JavaScript로도 변환해 브라우저에서 즉시 실행합니다. wasm 번들과 클라이언트 빌드 단계가 없습니다.
- **`#[shard]`**: 인자가 바뀌면 서버에서 다시 렌더링한 HTML로 교체합니다.
- **모듈 기반 라우팅**: 빌드 단계 없이 모듈 구조에서 라우트 트리를 추론합니다.
- **Topcoat UI, 에셋 번들러, Tailwind 내장**: shadcn/ui에서 영감을 받은 컴포넌트를 `topcoat ui`로 프로젝트에 복사해 수정할 수 있고, 에셋은 해시 URL로 캐싱됩니다. Session, Cookie, Mail, OpenAPI, l10n도 제공합니다.

### 사용 시나리오
- Rust만으로 프런트엔드와 백엔드를 함께 만드는 사내 도구나 대시보드, SaaS MVP
- 검색 자동완성이나 필터처럼 서버 데이터가 필요한 상호작용 UI
- htmx, Alpine AJAX, Datastar와 결합한 부분 HTML 교체 방식의 앱

### 기술 스택
- 언어는 Rust(MIT 라이선스)이고 `tokio` 런타임 위에서 동작합니다.
- 절차적 매크로(`view!`, `#[component]`, `#[page]`, `module_router!`)를 중심으로 설계됐습니다.
- Rust 표현식을 JS로 변환하는 런타임과 `topcoat` CLI(`new`, `fmt`, `ui`)를 제공합니다.
- Tailwind는 Node 없이 사용하며, Toasty ORM과의 통합을 계획하고 있습니다.

### 주목 이유
Stars는 **6,720개**입니다. Tokio 조직이 직접 만든 프레임워크라 신뢰도가 높습니다. Rust 웹 생태계에서는 Leptos, Dioxus 같은 wasm 기반 프레임워크가 주류인데, Topcoat은 wasm 없는 "서버 중심 + JS 변환" 방식으로 차별화합니다. 풀스택 단순성과 생산성을 중시하는 흐름, 그리고 `llms.txt`로 AI 에이전트를 지원하는 점도 눈에 띕니다.

### 실용성 평가
README가 **"초기 단계, 실험적, 호환성을 깨는 변경 예상"**이라고 명시하므로 프로덕션 도입은 이릅니다. 인증, 백그라운드 잡, 검증, 정적 내보내기, 배포 문서는 로드맵에만 있습니다. 문서(docs.rs, getting_started)는 비교적 충실하니 사이드 프로젝트나 학습용으로 시도하기에 적합합니다. 도입한다면 버전을 고정하고 변경 사항을 추적하세요.

---

## 3. [swiftbar/SwiftBar](https://github.com/swiftbar/SwiftBar)

> Powerful macOS menu bar customization tool

- **Stars**: 4,774
- **Language**: Swift
- **Topics**: macos, productivity, scripting
- **License**: MIT

### 한줄 요약
SwiftBar는 셸 스크립트 등 임의의 실행 파일 출력을 macOS 메뉴바 항목으로 바꿔 주는 Swift 기반 오픈소스 커스터마이징 도구입니다.

### 주요 기능
- 스크립트를 작성해 Plugin Folder에 넣으면 바로 메뉴바에 표시됩니다. 파일명 `{name}.{time}.{ext}` 형식(예: `date.1m.sh`)으로 갱신 주기(ms/s/m/h/d)를 지정합니다.
- BitBar/xbar 플러그인 API와 호환되어 기존 플러그인을 그대로 실행할 수 있습니다. 앱 내 `Get Plugins...`로 플러그인 저장소에서 설치할 수도 있습니다.
- Standard, Shortcuts, Ephemeral, Streamable(`~~~` 구분자) 등 다양한 플러그인 유형을 지원합니다.
- `color`, `sfimage`, `webview`, `shortcut`, `badge` 등 풍부한 파라미터와 SF Symbols, ANSI 색상, 마크다운 표시를 지원합니다.
- `swiftbar://` URL 스킴으로 플러그인 갱신·활성화·알림·임시 플러그인 생성을 제어합니다.

### 사용 시나리오
- CPU/배터리/날씨/주가 같은 상태 정보를 메뉴바에 실시간으로 표시할 수 있습니다.
- CI 상태나 PR 알림 같은 개발 워크플로 모니터링에 쓸 수 있습니다.
- Shortcuts 앱과 연동해 코딩 없이 메뉴바 위젯을 만들 수 있습니다.
- URL 스킴으로 스크립트 완료 알림 같은 임시 메뉴바 항목을 띄울 수 있습니다.

### 기술 스택
- 언어는 Swift이고 라이선스는 MIT입니다.
- 의존성은 HotKey, LaunchAtLogin, Preferences, Sparkle(자동 업데이트), SwiftCron입니다. 보안을 위해 모두 SwiftBar 조직으로 포크해 고정했습니다.
- 플러그인은 언어에 구애받지 않고 STDOUT 출력만 파싱합니다. 환경 변수(`SWIFTBAR_*`, `OS_APPEARANCE` 등)로 실행 컨텍스트를 전달하고, 크론 문법 스케줄(`<swiftbar.schedule>`)도 지원합니다.

### 주목 이유
Stars는 4,774개입니다. xbar/BitBar 생태계를 이어받은 네이티브 대안으로, Shortcuts 연동과 Streamable·Ephemeral 플러그인 같은 현대적 기능이 계속 추가되고 있습니다. 개인 생산성 도구와 스크립트 자동화에 대한 관심이 커진 흐름과도 맞아떨어집니다. 최근에는 ANSI 24-bit 색상, `collapseOnClose` 등 세부 기능이 보강되었습니다.

### 실용성 평가
- `brew install swiftbar`로 바로 설치할 수 있고, macOS Monterey(12) 이상에서 동작합니다. 성숙도가 높아 즉시 사용할 수 있습니다.
- 기존 BitBar 플러그인 자산을 그대로 쓸 수 있다는 점이 강점입니다.
- 주의할 점은 플러그인이 임의 스크립트를 실행하므로 출처가 불분명한 플러그인은 검토 후 사용해야 한다는 것입니다. 1ms 같은 짧은 갱신 주기는 리소스를 많이 소모할 수 있습니다. macOS 전용입니다.

---

## 4. [dzhng/jevgrep](https://github.com/dzhng/jevgrep)

> Find code by asking what it does. A CLI for coding agents that uses Jev to discover relevant files and source context.

- **Stars**: 3,206
- **Language**: TypeScript
- **Topics**: ai-sdk, claude-code, cli, code-search, codex, coding-agents, context-retrieval, developer-tools, jev, semantic-search, typescript, vercel-ai-gateway
- **License**: MIT

### 한줄 요약
`jevgrep`(CLI 명령어 `jg`)은 "이 코드가 무엇을 하는가"를 자연어로 질문하면, Vercel의 Jev 모델로 관련 파일과 소스 발췌를 찾아 주는 코딩 에이전트용 시맨틱 코드 검색 도구입니다.

### 주요 기능
- **자연어 코드 검색**: `jg "인증은 어디서 검사하나?" .` 형태로 질문하면 관련 파일 목록, 읽기 단서(reading leads), 줄 번호가 붙은 원문 소스를 stdout 한 번에 반환합니다.
- **계층적 탐색**: 폴더 → 파일 → 선언(declaration) 순으로 관련성을 판단합니다. Python, TypeScript/JavaScript, Go, Rust는 선언 파싱을 지원합니다.
- **에이전트 스킬 설치**: `jg skill`로 Claude Code, Codex, OpenCode 등에 `jevgrep` 스킬을 설치합니다.
- **민감 정보 필터링**: `.env`, 바이너리, 의존성 폴더, 토큰 패턴이 있는 파일을 자동으로 제외합니다. 필요하면 `--include-sensitive`로 포함할 수 있습니다.
- **다중 프로바이더**: Vercel AI Gateway, OpenRouter, OpenCode Zen 등을 지원합니다.

### 사용 시나리오
낯선 대규모 저장소에서 "DB 커넥션은 어디서 생성·종료되나?", "타임아웃 재시도를 검증하는 테스트는?" 같은 질문의 답을 찾아야 할 때 쓸 수 있습니다. 코딩 에이전트가 탐색에 쓰는 토큰과 비용을 줄이는 용도로도 적합합니다. 정확한 심볼명을 알고 있다면 `rg`가 더 간단합니다.

### 기술 스택
TypeScript 기반이며 Bun workspaces와 Turborepo로 구성된 모노레포입니다. Node.js 22+가 필요하고 macOS, Linux, Windows에서 동작합니다. Python, Bun, ripgrep을 따로 설치하지 않아도 됩니다. 라이선스는 MIT이고, npm 패키지는 `@dzhng/jevgrep`입니다. 평가 응답은 로컬에 캐시합니다.

### 주목 이유
AI 코딩 에이전트의 컨텍스트 검색(context retrieval) 비용이 화두인 가운데, 10개 SWE-bench 태스크에서 같은 8/10 해결률을 유지하면서 Sol 비용을 $7.62에서 $5.44로 약 28.6% 줄였다고 주장합니다. Jev 비용까지 포함한 0.4.3 재측정에서는 25.8% 절감이었습니다. 현재 Star는 3,206개입니다.

### 실용성 평가
설치가 간단하고 스킬 연동이 잘 갖춰져 있어 바로 시도할 수 있습니다. 다만 다음 점에 주의해야 합니다.
- 벤치마크가 Python 태스크 10개, 단일 실행 결과여서 모든 저장소에서 같은 절감을 보장하지 않습니다.
- 0.5.0에서는 Sol과 Jev를 합친 비용이 오히려 2~3% 증가했습니다.
- 소스 코드가 외부 프로바이더로 전송되며, 민감 정보 탐지는 최선 노력(best-effort) 방식이어서 검색 루트를 신중히 골라야 합니다.
- 속도 개선은 입증되지 않았습니다.
- `jg upgrade` 명령이 없어 npm으로 직접 업그레이드해야 합니다.

---

## 5. [aardappel/treesheets](https://github.com/aardappel/treesheets)

> Hierarchical spreadsheet: a free-form data organizer that replaces outliners, mind maps and spreadsheets.

- **Stars**: 3,200
- **Language**: C++
- **Topics**: brainstorming, cpp, cpp20, cross-platform, desktop-app, hierarchical-data, knowledge-management, linux, lobster, mind-map, note-taking, organizer, outliner, pim, productivity, project-management, spreadsheet, todo, windows, wxwidgets
- **License**: Zlib

### 한줄 요약
TreeSheets는 스프레드시트, 마인드맵, 아웃라이너, 텍스트 에디터를 하나로 합친 "계층형 스프레드시트" 데스크톱 앱입니다. 셀 안에 다시 그리드를 중첩해 자유 형식 데이터를 정리합니다. (C++, Zlib 라이선스, ★3,200)

### 주요 기능
- **중첩 그리드 구조**: 셀 안에 셀을 무한히 넣을 수 있습니다. 스프레드시트처럼 익숙하면서 복잡한 데이터에 맞는 계층 구조를 제공합니다.
- **다목적 데이터 정리**: 할 일 목록, 캘린더, 프로젝트 관리, 브레인스토밍, 요구사항 수집, 소규모 데이터베이스 용도로 쓸 수 있습니다.
- **크로스 플랫폼**: Windows, macOS, Linux에서 동작합니다. 바이너리, Debian 패키지, AppImage(x86_64/aarch64), Flatpak(Flathub)으로 배포합니다.
- **gettext 기반 다국어 UI**: `TS/translations/<language>/ts.po` 파일로 번역을 관리합니다.
- **Claude Code 연동**: `.claude/skills/treesheets-agent` 스킬이 실행 중인 문서를 소켓(`TS/docs/AGENT_SOCKET.md`)으로 조회하고 스크립팅합니다.

### 사용 시나리오
- 아이디어 정리와 기획 문서를 마인드맵처럼 구조화하면서 표 형태로 압축할 때
- 개인 일정, 할 일, 연구 노트를 하나의 문서에 중첩해서 관리할 때
- 가벼운 PIM이나 소형 DB 대용으로 오프라인 데이터를 정리할 때
- Claude Code가 문서 내용을 읽고 수정하도록 자동화할 때

### 기술 스택
- **언어**: C++ (C++20)
- **GUI**: wxWidgets. `-DTREESHEETS_BUNDLE_WXWIDGETS=ON`으로 정적 링크할 수 있습니다.
- **빌드**: CMake + CPack, 의존성은 FetchContent로 내려받습니다.
- **구조**: `src`에 코드가 있고, 사용자 배포용 파일은 `TS` 폴더에 모읍니다. 코드는 한 사람이 쓴 듯 간결하고 주석이 적으며, 중복과 과도한 추상화를 피한 설계입니다.
- **기타**: 토픽에 Lobster(저자의 언어)가 포함되어 있고, GitHub Actions로 빌드합니다.

### 주목 이유
최근 AI 에이전트 시대에 맞춰 Claude Code 스킬과 플러그인 마켓플레이스 연동을 추가한 점이 눈에 띕니다. 오래된 데스크톱 생산성 도구가 에이전트로 제어할 수 있는 지식 관리 도구로 확장되는 흐름입니다. 또 Apple Silicon, Windows ARM, aarch64 AppImage 지원과 번역 워크플로 정비로 접근성이 좋아졌습니다. 이런 점이 노트·지식관리(PKM) 도구에 대한 관심과 맞물려 주목받는 것으로 보입니다.

### 실용성 평가
- **즉시 사용 가능**: 사전 빌드 바이너리가 있어 설치 후 바로 쓸 수 있습니다. 라이선스도 Zlib로 자유롭습니다.
- **성숙도**: 오래 유지된 프로젝트로 커뮤니티(Discord, Google Group, Wiki)가 있습니다.
- **주의점**:
  - macOS 앱은 Apple Developer ID로 서명되지 않아 "Open Anyway"나 `xattr` 명령이 필요합니다.
  - 빌드 바이너리는 Ubuntu 22.04 기준이라 오래된 배포판에서는 호환 문제가 있을 수 있습니다.
  - 코드에 주석이 적어 기여 장벽이 있고, 기능 추가에도 보수적입니다.
  - 모바일과 클라우드 동기화는 지원하지 않습니다.

---
