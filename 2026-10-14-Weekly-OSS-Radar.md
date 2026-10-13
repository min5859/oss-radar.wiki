# Weekly OSS Radar - 2026-10-14

> Auto-generated on 2026-10-14 05:02 KST

---

## 1. [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code)

> Turbocharge Claude Code, Cursor, Codex, Gemini & every coding agent: faster, cheaper, with contextual understanding specific to your codebase.

- **Stars**: 9,958
- **Language**: TypeScript
- **Topics**: ai-agents, anthropic, claude-code, cli, code-graph, codex, context-engineering, cursor, developer-tools, gemini, knowledge-graph, llm, mcp, mcp-server, open-source, openai, tree-sitter
- **License**: MIT

### 한줄 요약
Trail-Code(구 Graft)는 코드베이스를 tree-sitter로 분석해 마크다운 지식 그래프로 만든 뒤 Claude Code, Cursor, Codex, Gemini 같은 코딩 에이전트에 제공해서, 에이전트가 매번 레포를 처음부터 탐색하지 않게 해 주는 TypeScript 오픈소스 도구입니다.

### 주요 기능
- **코드 그래프 생성**: `graft build`는 모델이나 API 키 없이 tree-sitter로 함수, 클래스, 호출 관계를 추출합니다. `--deep` 옵션을 쓰면 LLM이 파일과 심볼 요약, 핵심 코드(crux)를 추가합니다.
- **MCP 서버**: `graft_find_code`, `graft_file_api`, `graft_trace_calls`, `graft_find_all`, `graft_repo_map`, `graft_check_freshness`의 6개 도구를 제공합니다.
- **Claude Code 통합**: statusline과 hook을 설치합니다. 프롬프트마다 관련 노드를 주입하고, 파일 수정 후에는 blast radius(영향 범위)를 보여 주며, 그래프를 자동으로 재동기화합니다.
- **Trail 학습 공유**: 에이전트가 세션에서 얻은 결정과 교훈을 `.trail/learnings/`에 저장해 팀과 공유합니다. `trail check`는 PR 전에 기존 학습과 충돌하는 변경을 알려 줍니다.
- **CLI와 시각화**: `grep`, `map`, `blast`, `viz` 명령으로 검색, 구조 파악, 영향 분석, 시각화를 할 수 있습니다.

### 사용 시나리오
대형 레포나 모노레포에서 에이전트가 같은 탐색을 반복해 토큰과 시간을 낭비할 때 쓸 수 있습니다. PR에서 변경의 영향 범위를 확인할 때도 유용합니다. 팀원들의 `CLAUDE.md`와 `AGENTS.md`에 규칙과 교정 내용을 일관되게 축적하는 용도로도 쓸 수 있습니다.

### 기술 스택
TypeScript(strict), Node.js, tree-sitter 기반입니다. 지원 언어는 23개이고 TS/JS, Python, Go, Java, Kotlin, PHP, Swift, R은 정밀 추출을 지원합니다. rust-analyzer, clangd, gopls 등 LSP는 선택적으로 연동합니다. 그래프는 DB나 임베딩 없이 링크된 마크다운 파일이며, 내용 해시로 캐시합니다. 라이선스는 MIT이고, LLM 제공자는 OpenAI, Anthropic, OpenRouter, 로컬 모델 중에서 고를 수 있습니다.

### 주목 이유
Star가 약 9,958개이고 Trendshift 일간 트렌딩에도 올랐습니다. 컨텍스트 엔지니어링과 코딩 에이전트의 비용 절감이 업계 핵심 화두인 시점입니다. README가 제시한 성능은 SWE-bench Verified 50개 인스턴스 기준으로 정답률 54%에서 66%(+12pt), 토큰 23% 절감, 도구 호출 25% 감소, 시간 32% 단축입니다. 자체 벤치마크에서는 비용 32% 절감, 지연 60% 단축이 나왔습니다.

### 실용성 평가
`npm install -g` 후 `graft init`만 하면 바로 쓸 수 있고, 기본 빌드에는 키가 필요 없으며 로컬에서 동작합니다. 다만 주의할 점이 있습니다.
- 벤치마크는 자체 측정이고 표본이 작습니다. 50개 인스턴스입니다.
- README 상단 표와 본문 수치가 서로 다릅니다.
- 익명 텔레메트리가 기본으로 켜져 있습니다. `graft telemetry disable` 또는 `DO_NOT_TRACK=1`로 끌 수 있습니다.
- Trail 기능은 아직 브랜치 단계이고 npm 배포 전입니다.
- 프로젝트 이름이 Graft에서 Trail로 바뀌는 중이라 패키지명이 혼재합니다.

---

## 2. [xtool-org/xtool](https://github.com/xtool-org/xtool)

> Cross-platform Xcode replacement. Build and deploy iOS apps with SwiftPM on Linux, Windows, macOS.

- **Stars**: 9,120
- **Language**: Swift
- **Topics**: ios, linux, swift, swift-package-manager, windows, xcode
- **License**: MIT

### 한줄 요약
**xtool**은 Linux, Windows(WSL), macOS에서 SwiftPM으로 iOS 앱을 빌드, 서명, 설치할 수 있게 해 주는 크로스 플랫폼 Xcode 대체 도구입니다. (MIT 라이선스, Swift, ⭐ 9,120)

### 주요 기능
- **SwiftPM 패키지를 iOS 앱으로 빌드**: Xcode 없이 Swift Package를 iOS 앱 번들로 만듭니다.
- **서명 및 설치**: 앱에 서명하고 연결된 iOS 기기에 설치합니다. `install`, `uninstall`, `launch` 서브커맨드를 제공합니다.
- **Apple Developer Services 연동**: `auth`, `ds` 명령으로 인증과 서비스 호출을 프로그래밍 방식으로 처리합니다.
- **Darwin Swift SDK 관리**: `sdk` 명령으로 크로스 컴파일에 필요한 SDK를 설치하고 관리합니다.
- **프로젝트 도구**: `new`로 프로젝트를 만들고, `dev`로 빌드와 실행을 한 번에 합니다.

### 사용 시나리오
- Linux나 Windows 개발자가 Mac 없이 iOS 앱을 개발하고 기기에서 테스트할 때 씁니다.
- VSCode 같은 에디터에서 SwiftPM 기반 워크플로를 쓰고 싶을 때 씁니다.
- CI/CD나 자체 도구에서 Apple Developer Services를 자동화할 때 씁니다. 이때는 `XKit` 라이브러리를 SwiftPM 의존성으로 추가합니다. README 예시는 `.upToNextMinor(from: "1.2.0")`입니다.

### 기술 스택
- 언어는 Swift이고, 빌드 시스템은 SwiftPM입니다.
- CLI와 재사용 가능한 라이브러리(`XKit`)로 구성됩니다.
- 열린 표준을 기반으로 Xcode 기능을 재현하는 구조입니다.
- 문서는 DocC(`xtool.sh`)로 제공합니다.
- 지원 플랫폼은 Linux, WSL, macOS입니다.

### 주목 이유
- iOS 개발이 Mac과 Xcode에 묶여 있다는 오랜 불편을 직접 해결합니다.
- 토픽은 ios, linux, swift, windows, xcode입니다. 서버 사이드 Swift와 크로스 플랫폼 Swift 생태계가 커지는 흐름과 맞닿아 있습니다.
- star가 9천 개를 넘어, 개발자 관심이 큰 것을 알 수 있습니다.
- 이번 주 star 증가량은 제공된 정보에 없어 판단할 수 없습니다.

### 실용성 평가
- 설치 가이드와 첫 앱 튜토리얼이 있어 바로 시도해 볼 수 있습니다.
- 라이브러리 버전이 1.x대이고 MIT 라이선스라 상용 프로젝트에도 도입하기 쉽습니다.
- Apple 개발자 계정 인증과 서명이 필요합니다. Apple 정책 변화에 영향을 받을 수 있습니다.
- App Store 배포나 Interface Builder 같은 Xcode 고유 기능은 지원 범위를 확인해야 합니다. README만으로는 확인할 수 없습니다.
- 정식 Xcode를 완전히 대체하기보다, Mac이 없는 환경에서 개발하고 테스트하는 용도로 적합합니다.

---

## 3. [productdevbook/port-killer](https://github.com/productdevbook/port-killer)

> A powerful cross-platform port management tool for developers. Monitor ports, manage Kubernetes port forwards, integrate Cloudflare Tunnels, and kill processes with one click.

- **Stars**: 5,102
- **Language**: Swift
- **Topics**: developer-tools, kubernetes, macos, macos-app, menu-bar, port-killer, process-manager, swift, swiftui, windows
- **License**: MIT

### 한줄 요약
**PortKiller**는 개발자를 위한 크로스플랫폼(macOS/Windows) 포트 관리 도구로, 열린 포트를 모니터링하고 Kubernetes port-forward와 Cloudflare Tunnel을 관리하며 원클릭으로 프로세스를 종료할 수 있는 MIT 라이선스 앱입니다.

### 주요 기능
- **포트 자동 탐지**: 리스닝 중인 모든 TCP 포트를 자동 수집하고, 설정 가능한 주기로 새로고침합니다. 포트 번호나 프로세스명으로 검색·필터링할 수 있습니다.
- **원클릭 프로세스 종료**: graceful 종료와 force kill을 모두 지원합니다.
- **즐겨찾기·감시 포트**: 중요한 포트를 favorites로 등록하고, watched ports는 알림을 받을 수 있습니다. 포트는 Web Server, Database, Development, System으로 자동 분류됩니다.
- **Kubernetes Port Forwarding**: kubectl port-forward 세션을 생성·관리하며, 연결이 끊기면 자동 재연결합니다. 연결 로그와 상태, 연결·해제 알림도 제공합니다.
- **Cloudflare Tunnels**: 활성 터널 연결을 조회하고 관리합니다.

### 사용 시나리오
- 로컬 개발 중 "address already in use" 오류가 날 때, 터미널에서 `lsof`로 PID를 찾는 대신 앱에서 바로 종료할 수 있습니다.
- 여러 마이크로서비스를 띄우는 환경에서 DB·웹 서버 포트를 한눈에 확인합니다.
- 클러스터 내부 서비스에 접속하려고 kubectl port-forward를 여러 개 열어 둘 때, 세션을 GUI로 관리하고 끊김을 자동 복구합니다.
- Cloudflare Tunnel로 로컬 서비스를 외부에 노출할 때 상태를 점검합니다.

### 기술 스택
- 주 언어는 **Swift**이며, macOS 앱은 **SwiftUI** 기반의 메뉴바 앱입니다(macOS 15.0+).
- Windows 앱은 시스템 트레이 형태이고 Windows 10+를 지원합니다.
- 두 플랫폼 모두 각 OS에 맞는 네이티브 UI를 사용합니다.
- 배포는 Homebrew Cask(`brew install --cask productdevbook/tap/portkiller`), `.dmg`, `.zip`으로 이루어집니다.

### 주목 이유
- 현재 **5,102 stars**로 개발자 유틸리티 분야에서 빠르게 성장하고 있습니다.
- 흔한 포트 충돌 문제를 메뉴바 UI로 해결하고, Kubernetes와 Cloudflare Tunnel 관리까지 한 앱에 묶었다는 점이 차별점입니다.
- 클라우드 네이티브 개발과 로컬 터널링이 일반화되면서 이런 통합 도구에 대한 수요가 늘고 있습니다.
- Swift로 네이티브 앱을 만드는 오픈소스 개발자 도구 흐름과도 맞닿아 있습니다.

### 실용성 평가
- Homebrew로 바로 설치할 수 있고 MIT 라이선스라 개인과 업무 모두에서 부담 없이 쓸 수 있습니다.
- GitHub Releases 배포와 후원(Sponsors) 체계가 있어 유지보수가 활발한 편입니다.
- 주의할 점이 몇 가지 있습니다.
  - README에는 Linux 지원이 없습니다.
  - macOS 15.0 이상이 필요해 구버전 OS에서는 쓸 수 없습니다.
  - Kubernetes 기능은 `kubectl`이 설치되어 있어야 하고, Cloudflare Tunnel 기능은 `cloudflared`가 필요할 가능성이 높습니다.
  - 프로세스 force kill은 데이터 손실 위험이 있으니 시스템 프로세스에는 신중해야 합니다.
  - Windows 버전은 상대적으로 덜 성숙했을 수 있습니다.

---

## 4. [oliverschwendener/ueli](https://github.com/oliverschwendener/ueli)

> Cross-Platform Keystroke Launcher

- **Stars**: 4,607
- **Language**: TypeScript
- **Topics**: electron, fluentui, keystroke, launcher, productivity, react, typescript
- **License**: MIT

### 한줄 요약
**Ueli**는 Electron, React, TypeScript로 만든 크로스플랫폼 키보드 런처입니다. Windows, macOS, Linux에서 단축키 한 번으로 앱, 파일, 각종 도구를 검색하고 실행할 수 있습니다. 라이선스는 MIT입니다.

### 주요 기능
- **글로벌 단축키 런처**: 기본 단축키 `Alt+Space`로 창을 열고 닫습니다. 방향키로 이동하고 `Enter`로 실행합니다.
- **23개 확장(Extension)**: Application Search, Calculator, File Search, Browser Bookmarks, Currency Conversion, DeepL Translator, VSCode, JetBrains Toolbox 등을 제공합니다. 설정에서 개별로 켜고 끌 수 있습니다.
- **추가 액션 메뉴**: `Cmd/Ctrl+K`로 선택 항목의 추가 액션을 엽니다. 즐겨찾기에 등록하면 검색 결과 맨 위에 고정됩니다.
- **개발자 유틸리티**: Base64 변환, UUID 생성, 비밀번호 생성, 색상 변환 같은 기능이 들어 있습니다.
- **디버그 화면**: 설정의 Debug 탭에서 로그를 확인할 수 있습니다.

### 사용 시나리오
- 마우스 없이 앱을 실행하거나 파일을 찾는 경우
- 계산, 환율 변환, 번역, UUID 생성 같은 작업을 런처 안에서 바로 처리하는 경우
- 여러 OS를 오가며 같은 런처 경험을 유지하려는 개발자
- Alfred나 Raycast 같은 런처의 오픈소스 대안을 찾는 경우

### 기술 스택
- **언어**: TypeScript
- **UI**: Electron 위에 React와 FluentUI를 사용합니다.
- **개발 환경**: Node.js 24가 필요합니다. `npm run dev`, `lint`, `typecheck`, `test`, `package` 스크립트를 제공합니다.
- **구조**: 기능을 확장 단위로 분리한 모듈형 구조입니다.

### 주목 이유
- Star 수가 **4,607**개이고 활발히 유지보수되고 있습니다.
- Raycast, Alfred 같은 런처의 오픈소스 대안에 대한 관심이 커지고 있습니다.
- 생산성 도구와 Electron 기반 데스크톱 앱이 계속 주목받는 흐름에 맞습니다.
- Microsoft Store에 정식 배포되어 있어 Windows 접근성이 좋습니다.

### 실용성 평가
- **성숙도**: 확장이 풍부하고 문서화도 되어 있어 실사용이 가능한 수준입니다. 다만 Settings 문서는 아직 "Under construction"입니다.
- **설치 주의점**: GitHub 릴리스 바이너리는 비용 문제로 서명되어 있지 않습니다. Windows와 macOS(미서명, 미공증)에서는 설치할 때 OS 경고를 우회해야 합니다. Microsoft Store 설치(`winget install Ueli -s msstore`)를 권장합니다.
- **Linux 제약**: Wayland에서는 글로벌 단축키가 동작하지 않을 수 있습니다. 시스템 단축키에 `ueli --toggle`을 등록하는 방법으로 우회할 수 있습니다.
- **총평**: Electron 기반이라 메모리 사용량이 클 수 있습니다. 그래도 크로스플랫폼 오픈소스 런처가 필요하다면 충분히 시도할 만합니다.

---

## 5. [kubero-dev/kubero](https://github.com/kubero-dev/kubero)

> A free and self-hosted PaaS alternative to Heroku / Netlify / Coolify / Vercel / Dokku / Portainer running on Kubernetes

- **Stars**: 4,435
- **Language**: TypeScript
- **Topics**: ci-cd, cloud, coolify, developer-tools, dokku, gitops, hacktoberfest, heroku, hosting, infrastructure, internal-developer-platform, kubernetes, netlify, nodejs, operator, paas, productivity, self-hosted, vercel
- **License**: GPL-3.0

### 한줄 요약
Kubero는 Kubernetes 위에서 동작하는 무료 셀프호스팅 PaaS입니다. Heroku, Netlify, Vercel, Coolify, Dokku 같은 서비스의 대안으로, Kubernetes 전문 지식 없이도 앱을 배포할 수 있게 해 줍니다.

### 주요 기능
- **배포 방식**: Helm 차트 없이 Docker 컨테이너나 소스 코드를 바로 배포합니다. 12-factor 앱 원칙을 따릅니다.
- **CI/CD·GitOps**: 파이프라인은 개수 제한이 없고 최대 4개의 스테이징 환경을 둘 수 있습니다. PR을 열고 닫을 때 Review App이 자동으로 생성·정리되고, 브랜치나 태그에 push하면 자동 재배포됩니다.
- **템플릿·Add-on**: WordPress, Grafana 등 160개 이상의 앱 템플릿을 제공합니다. PostgreSQL, Redis, MongoDB 같은 Add-on도 앱과 함께 배포할 수 있습니다.
- **운영 도구**: 메트릭, 로그, 웹 콘솔, 크론잡, 취약점 스캔, Discord·Slack·Webhook 알림을 지원합니다.
- **인증·멀티테넌시**: 멀티테넌시, GitHub/OAuth2 SSO, Basic Auth를 지원합니다.

### 사용 시나리오
- 소규모 팀이 Heroku 같은 개발자 경험을 사내 Kubernetes에서 직접 운영하려는 경우
- PR마다 미리보기 환경을 자동으로 띄워 리뷰하려는 경우
- 개인 서버나 클러스터에 Uptime Kuma, Bitwarden 등 오픈소스 앱을 템플릿으로 간편하게 셀프호스팅하려는 경우
- 내부 개발자 플랫폼(IDP)을 가볍게 구축하려는 경우

### 기술 스택
- **백엔드**: NestJS, TypeScript, Jest
- **프론트엔드**: Vue.js, Vuetify
- **CLI**: Go, Cobra
- **Operator**: Operator SDK, Helm
- **구조**: kubero-ui와 Operator, 두 컨테이너로 동작합니다. 별도 DB 없이 모든 데이터를 Kubernetes etcd에 저장합니다.
- **Git 연동**: GitHub, GitLab, Bitbucket, Gitea/Forgejo, Gogs

### 주목 이유
Kubero는 현재 star가 약 4,435개입니다. 셀프호스팅 PaaS 수요가 늘고 있고, Heroku 같은 상용 PaaS의 비용과 종속성 부담 때문에 Coolify, Dokku 같은 대안이 주목받는 흐름 속에 있습니다. Kubernetes 네이티브 방식이라는 점이 차별점입니다. Hacktoberfest 토픽이 붙어 있어 10월 기여자 유입도 영향을 줬을 가능성이 있습니다. Bitnami 이미지 저장소 제거 이슈에 대응해 자체 Add-on으로 전환 중인 점도 눈에 띕니다.

### 실용성 평가
`curl -fsSL get.kubero.dev | bash`로 CLI를 설치한 뒤 `kubero install`을 실행하면 바로 시작할 수 있습니다. GKE, DigitalOcean, Kind 등을 지원하고 데모 사이트와 문서도 갖춰져 있어 진입 장벽이 낮습니다. 주의할 점은 다음과 같습니다.
- 라이선스가 GPL-3.0이라 상용 활용 시 조건을 확인해야 합니다.
- 내장 Add-on은 HA(고가용성)를 지원하지 않아 프로덕션에는 별도 Operator 기반 Add-on이 필요합니다.
- Bitnami 기반 Add-on은 deprecated 상태입니다.
- 소규모 커뮤니티 프로젝트라 대규모 운영 사례는 검증이 필요합니다.

---
