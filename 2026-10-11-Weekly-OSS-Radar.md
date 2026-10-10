# Weekly OSS Radar - 2026-10-11

> Auto-generated on 2026-10-11 05:02 KST

---

## 1. [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)

> 在 dsh 里装上这个插件即可，无需登录、注册或填 API Key，就能使用包括 DeepSeek V4.1 Flash、Kimi K3 在内的前沿模型——完全免费，不限量。 All you do is install this plugin in dsh: no login, no sign-up, no API key — the frontier models are just there, DeepSeek V4.1 Flash and Kimi K3 among them. Completely free, with no usage cap.

- **Stars**: 6,763
- **Language**: JavaScript
- **Topics**: ai-agents, deepseek, deepseek-harness, developer-tools, dsh, dsh-plugin, free-model, llm, model-provider, openai-compatible
- **License**: MIT

### 한줄 요약
`dsh-our-free-model`은 DeepSeek Harness(dsh)에 플러그인으로 설치하면 로그인·가입·API Key 없이 DeepSeek V4.1 Flash, Kimi K3 등의 모델을 무료로 쓸 수 있게 해 주는 MIT 라이선스 JavaScript 플러그인입니다(⭐ 6,763).

### 주요 기능
- **무설정 무료 모델**: OpenCode Zen 게이트웨이와 Kilo AI 공개 게이트웨이를 직접 연결합니다. 모델 목록은 실시간으로 가져오고, 실제로 호출 가능한 모델만 선택기에 표시합니다.
- **사고 강도 제어**: Light/Balanced/Deep이 출력 토큰 예산 2,048/8,192/모델 상한으로 실제 적용됩니다. `reasoning_effort`는 효과가 없다고 실측해서 쓰지 않습니다.
- **OpenAI 호환 로컬 포워딩**: 기본 포트 18899에서 `/v1/chat/completions`, `/v1/responses`를 제공합니다. LAN 릴레이도 지원합니다.
- **사용량 대시보드·공지·업그레이드**: 토큰 히트맵과 속도 통계는 로컬에만 저장합니다. 앱 내 업그레이드는 Ed25519 서명과 SHA-256 검증을 거치고, 핫 리로드를 지원합니다.
- **다수의 추가 채널**: CodeBuddy, TRAE, Qoder, Gemini 등 13개 계정 채널과 EAC 채널(데스크톱 전용, GitHub 로그인과 star 필요)을 지원합니다.

### 사용 시나리오
API 비용 없이 dsh에서 에이전트 코딩이나 대화를 해 보고 싶을 때 쓸 수 있습니다. 로컬 포워딩 포트를 통해 다른 도구(IDE, 스크립트)의 OpenAI 호환 백엔드로도 쓸 수 있습니다. 여러 무료 채널을 한곳에서 관리하고 싶은 경우에도 맞습니다.

### 기술 스택
- **언어·요구 사항**: 순수 JavaScript(ESM)이며 빌드 단계와 런타임 의존성이 없습니다. Node ^22.19 이상이 필요합니다.
- **구조**: `LlmAdapter`를 덕 타이핑으로 구현해 dsh 0.1.5~0.1.7을 모두 지원합니다. 스트림 디코더는 chat/messages/responses 세 가지 프로토콜을 처리합니다.
- **보안·안정성**: 요청 신뢰 펜스와 자체 JSON 저장소를 두었습니다. 응답은 Content-Type이 아니라 body 형태로 판별하고, 긴 사고가 끊기면 한 번 자동 복구합니다. 오프라인 테스트 스위트는 20개 이상입니다.
- **독립 서버**: `packages/standalone`은 독립 로컬 서버(개발 중)이며, 아직 릴리스가 없습니다.

### 주목 이유
"무료·무제한 프런티어 모델"이라는 강력한 문구와 로그인이 필요 없는 간편함 덕분에, Trendshift 일간 1위와 주간 2위에 올랐습니다. 중국어권 개발자 사이에서 DeepSeek·Kimi 등 최신 모델에 대한 수요가 커진 흐름과도 맞아떨어집니다.

### 실용성 평가
설치와 사용은 쉽지만 상태는 **beta**(v1.5.0)입니다. "무제한"은 과금 체계가 없다는 뜻일 뿐이고, 세션 기준 속도 제한(429)과 지역 제한(403)이 있습니다. Kilo 무료 풀은 프롬프트가 기록되어 서비스 개선에 쓰일 수 있다고 명시하므로, 민감한 정보나 프로덕션 용도로는 부적합합니다. 상위 서비스 정책이 바뀌면 언제든 중단될 수 있고, 데스크톱에서는 symlink 없이 실제 디렉터리로 설치해야 합니다. EAC 채널은 서버 측 GitHub 인증에 의존하고, 일부 모델은 사고 지연이 길어 빈 응답이 나올 수 있습니다.

---

## 2. [leits/MeetingBar](https://github.com/leits/MeetingBar)

> 🇺🇦 Your meetings at your fingertips in the macOS menu bar 

- **Stars**: 5,364
- **Language**: Swift
- **Topics**: apple, calendar, google-calendar, google-meet, macos, macos-calendar, meetings, microsoft-teams, productivity, swift, zoom
- **License**: Apache-2.0

### 한줄 요약
**MeetingBar**는 macOS 메뉴바에 현재·다음 캘린더 일정을 표시하고, 회의 링크를 감지해 클릭 한 번으로 참여하게 해 주는 경량 오픈소스 앱입니다.

### 주요 기능
- 메뉴바에 현재·다음 회의의 제목, 시간, 카운트다운, 아이콘을 표시하고, 오늘과 내일 일정을 메뉴로 제공합니다.
- Google Meet, Zoom, Microsoft Teams, Webex, Discord 등 50개 이상의 회의 서비스 링크를 자동 감지해 원클릭 참여를 지원합니다.
- 전역 단축키로 가장 가까운 회의에 참여할 수 있고, 서비스별로 선호 브라우저나 네이티브 앱을 지정할 수 있습니다.
- macOS 알림과 전체 화면 리마인더를 지원합니다.
- Shortcuts와 AppleScript를 연동할 수 있습니다. 예를 들어 회의에 참여할 때 음악을 자동으로 일시정지할 수 있습니다.

### 사용 시나리오
하루에 회의가 많은 개발자나 PM이 캘린더 앱을 열지 않고 메뉴바에서 바로 다음 회의에 들어갈 때 쓸 수 있습니다. 전체 화면 리마인더로 회의 시작을 놓치지 않을 수 있고, 반복 회의는 북마크해 두고 쓸 수 있습니다. 거절한 일정이나 링크가 없는 일정은 필터로 숨길 수 있습니다.

### 기술 스택
- 언어는 Swift 6이고, 라이선스는 Apache-2.0입니다.
- 의존성은 KeyboardShortcuts, Defaults, LaunchAtLogin(이상 sindresorhus 제작)과 Google Calendar OAuth용 AppAuth-iOS입니다.
- 캘린더 소스는 macOS Calendar(iCloud, Exchange, Office 365 등 Calendar.app에 동기화된 계정)와 Google Calendar 직접 연동 두 가지입니다.
- macOS 12.0 이상이 필요하고, Weblate로 번역을 관리합니다.

### 주목 이유
GitHub star가 5,364개이고, 메뉴바 생산성 도구와 화상회의 자동화 수요가 계속 늘고 있습니다. 최근 Swift 6으로 작성되어 활발히 개발되고 있고, Mac App Store, Homebrew(`brew install --cask meetingbar`), DMG 등 설치 경로가 다양해 접근성도 좋습니다. 개인정보를 수집하지 않는 무료 오픈소스라는 점도 장점입니다. 다만 이번 주에 특별히 주목받은 구체적 계기는 README만으로는 확인되지 않습니다.

### 실용성 평가
README에서 "stable"이라고 밝혔고 Product Hunt 등재 이력과 Raycast 연동이 있어 바로 쓸 수 있는 성숙한 앱입니다. 설치 후 온보딩에서 캘린더 소스만 고르면 됩니다. 주의할 점은 macOS 전용이라는 것, 링크 감지가 이벤트 필드 형식에 따라 실패할 수 있다는 것, Google Calendar는 재연결이 필요할 수 있다는 것입니다. 문제가 생기면 FAQ와 최신 릴리스를 확인하는 것이 좋습니다. 개발은 주로 1인 유지보수에 후원 기반으로 이뤄지므로 장기 지속성은 고려해야 합니다.

---

## 3. [muety/wakapi](https://github.com/muety/wakapi)

> 📊 A minimalist, self-hosted WakaTime-compatible backend for coding statistics

- **Stars**: 4,448
- **Language**: Go
- **Topics**: coding-statistics, developer-tools, productivity, self-hosted, time-tracker, wakatime, wakatime-api
- **License**: MIT

### 한줄 요약
**Wakapi**는 WakaTime 클라이언트와 호환되는 미니멀한 셀프호스팅 코딩 통계 백엔드로, Go로 작성되었고 MIT 라이선스입니다(star 4,448).

### 주요 기능
- 프로젝트·언어·에디터·호스트·OS별 코딩 시간 통계와 배지(Badges) 제공
- WakaTime 부분 호환 REST API, 그리고 WakaTime 연동(클라이언트 측 다중 `api_urls` 또는 서버 relay로 heartbeat 전달)
- 주간 이메일 리포트, 공개 리더보드, Prometheus 메트릭 export(`/api/metrics`)
- OIDC(SSO), WebAuthn, trusted header 인증, 초대 코드, 요청 속도 제한 등 인증·보안 옵션
- WakaTime 또는 다른 Wakapi 인스턴스에서 데이터 import

### 사용 시나리오
- 개인 서버나 홈랩에 설치해 코딩 활동 데이터를 외부에 넘기지 않고 직접 관리하는 경우
- 팀이나 커뮤니티 단위로 인스턴스를 운영하며 리더보드와 주간 리포트로 활동을 공유하는 경우
- WakaTime의 유료 기능이나 데이터 보관 정책이 부담스러워 대안을 찾는 경우
- Prometheus·Grafana와 연동해 개발 활동을 모니터링하는 경우

### 기술 스택
- 언어: Go. 설정은 YAML 파일 또는 환경변수(`WAKAPI_*`)로 합니다.
- DB: 기본 SQLite이며 MySQL, Postgres도 지원합니다.
- 배포: 단일 바이너리, Docker(`ghcr.io/muety/wakapi`), Docker Compose, Helm chart(Kubernetes), SystemD 서비스
- 클라이언트: 기존 `wakatime-cli`와 에디터 플러그인을 그대로 사용하며 `~/.wakatime.cfg`의 `api_url`과 `api_key`만 바꾸면 됩니다.
- Docker Secrets와 Sentry 연동도 지원합니다.

### 주목 이유
AI 코딩 도구가 늘면서 개발자 생산성과 코딩 시간을 직접 측정하려는 관심이 커졌습니다. 이에 더해 셀프호스팅·프라이버시 중시 흐름이 겹치면서 주목받는 것으로 보입니다. 다만 README만으로는 이번 주 star 급증의 구체적인 원인을 확인할 수 없습니다. 이 부분은 추정입니다.

### 실용성 평가
- 즉시 사용 가능: `curl -L https://wakapi.dev/get | bash` 또는 Docker 한 줄 명령으로 시작할 수 있고, 호스팅 서비스(wakapi.dev)도 있습니다.
- 성숙도: 4천 개 이상의 star, Go Report Card·SonarCloud 배지, 다양한 인증·배포 옵션으로 보아 비교적 성숙한 프로젝트입니다.
- 주의점:
  - 유지보수 인력 부족으로 현재 PR을 받지 않습니다.
  - WakaTime과는 부분 호환만 됩니다.
  - 운영 시 `WAKAPI_PASSWORD_SALT`를 반드시 설정해야 합니다.
  - 운영 환경에서는 HTTPS를 쓰고 `insecure_cookies`를 `false`로 바꿔야 합니다.
  - trusted header 인증은 리버스 프록시 설정을 잘못하면 위험합니다.

---

## 4. [fallow-rs/fallow](https://github.com/fallow-rs/fallow)

> Codebase intelligence for TypeScript and JavaScript. Health, complexity hotspots, duplication, architecture boundaries, circular dependencies, design-system drift, and unused code, from one graph. CLI, GitHub Action, LSP, MCP, and VS Code. Rust, MIT licensed.

- **Stars**: 5,033
- **Language**: Rust
- **Topics**: architecture, circular-dependencies, cli, code-duplication, code-health, code-quality, codebase-intelligence, complexity, dead-code, developer-tools, javascript, mcp, monorepo, oxc, rust, static-analysis, typescript, unused-code
- **License**: MIT

### 한줄 요약
fallow는 TypeScript/JavaScript 코드베이스를 하나의 그래프로 분석해 복잡도, 중복, 아키텍처 경계, 순환 의존성, 스타일링 드리프트, 미사용 코드를 찾아내는 Rust 기반 단일 바이너리 도구입니다. 별도 설정 없이 `npx fallow`로 바로 실행할 수 있습니다.

### 주요 기능
- **`fallow audit`**: 변경된 파일에서 새로 생긴 문제만 pass/warn/fail로 판정하는 PR 게이트입니다. 기존 문제는 실패 처리하지 않습니다.
- **`fallow health`**: 복잡도 핫스팟, 0~100 헬스 점수, git churn·소유권 기반 리팩터링 대상을 제시합니다.
- **아키텍처 검사**: `bulletproof`, `layered`, `hexagonal`, `feature-sliced` 프리셋으로 경계 위반과 순환 의존성을 탐지합니다.
- **`fallow dupes`·`dead-code`·`fix`**: JS/TS/CSS/Vue/Svelte/Astro의 코드 중복과 미사용 파일·export·의존성을 찾고 자동 수정(dry-run 지원)합니다.
- **`fallow viz`**: 프로젝트를 인터랙티브 HTML 맵으로 시각화합니다.

### 사용 시나리오
기존 대형 모노레포에 CI 품질 게이트를 도입하면서 레거시 이슈로 빌드가 깨지는 것을 피하고 싶을 때 적합합니다. knip, jscpd, stylelint 설정은 `fallow migrate`로 이전할 수 있습니다. Claude Code, Codex, Cursor 같은 코딩 에이전트에 `fallow agent install`로 MCP 서버와 커밋·푸시 게이트를 붙여 AI 생성 코드를 검증하는 용도로도 쓸 수 있습니다.

### 기술 스택
Rust로 작성했고 Oxc로 구문 분석을 하므로 TypeScript 컴파일러와 Node.js 런타임이 필요 없습니다. 100개 이상의 프레임워크 플러그인이 진입점을 자동 인식합니다. npm/yarn/pnpm 워크스페이스를 지원하고, 선택 옵션 `--type-aware`로 정확한 심볼 분석을 합니다. CLI, GitHub Action, GitLab CI, LSP, MCP, VS Code 확장, Node 바인딩을 제공하며, 모든 명령이 타입이 지정된 JSON을 출력합니다. 분석기에는 AI가 없어 결과가 결정적입니다.

### 주목 이유
Star가 5,033개이고 최신 버전은 v3.33.1입니다. AI 코딩 에이전트가 코드를 대량 생성하면서 죽은 코드와 중복, 구조 붕괴를 자동으로 잡는 도구의 수요가 커진 흐름에 맞습니다. Oxc 기반 Rust 도구라 속도가 빠르고, next.js 모노레포(20,558 파일)의 미사용 코드를 2.95초에 분석했다고 합니다. 에이전트용 MCP·skills 통합도 눈에 띕니다.

### 실용성 평가
MIT 라이선스에 npm 배포, CI·에디터 연동이 갖춰져 있어 바로 도입할 수 있고 성숙도도 높은 편입니다. 점진적 도입을 위한 baseline 기능과 `audit` 모드가 있어 부담이 적습니다. 다만 프레임워크 특화 진입점이나 생성 파일은 설정이 필요할 수 있습니다. PR 모드와 로컬 전체 실행의 결과가 다를 수 있고, `fallow watch`는 에이전트 루프에서 쓰면 안 됩니다. 보안 분석과 `similar-code`는 옵트인 기능입니다.

---

## 5. [ligurio/awesome-ci](https://github.com/ligurio/awesome-ci)

> The list of continuous integration services and tools

- **Stars**: 4,161
- **Topics**: awesome, ci, comparison, continuous-integration, developer-tools, development, devops
- **License**: NOASSERTION

### 한줄 요약
ligurio/awesome-ci는 클라우드·셀프호스팅 CI/CD 서비스와 도구 약 60여 개를 기능, 지원 저장소, 가격, Stars 기준으로 비교한 표 형태의 awesome 리스트입니다(Stars 4,161).

### 주요 기능
- Abstruse CI, Agola, Woodpecker, Drone, Jenkins 같은 오픈소스·셀프호스팅 CI와 CircleCI, Buildkite, GitHub Actions 같은 호스팅 서비스를 한 표에서 비교합니다.
- 서비스별 지원 언어, 연동 저장소(GitHub, GitLab, Bitbucket, Gitea 등), 문서 링크를 제공합니다.
- 무료 플랜 제한, 오픈소스 여부, 체험 기간 등 가격 정보를 정리합니다.
- 오픈소스 프로젝트는 shields.io 배지로 GitHub Stars를 표시해 인기도를 가늠할 수 있습니다.
- 모바일 CI(Bitrise, Codemagic, Appcircle), 코드 품질·SAST(SonarQube, Codacy, Betterscan) 등 영역별 도구도 포함합니다.

### 사용 시나리오
- 팀 상황에 맞는 CI 서비스를 선정하거나 현재 서비스의 대안을 찾을 때 사용합니다.
- 사내 인프라에 CI를 직접 구축하려고 셀프호스팅 후보(Concourse, Laminar, Kraken CI, Crow CI 등)를 비교할 때 유용합니다.
- 로컬 파이프라인 실행 도구(gitlab-ci-local, Previs)나 Dagger, Pipelight 같은 코드형 파이프라인 도구를 탐색할 때도 참고할 수 있습니다.

### 기술 스택
- 코드가 없는 Markdown 문서 레포로, 별도 언어 지정이 없습니다.
- 하나의 README 표에 정보를 모았고, 라이선스는 CC0 Public Domain으로 표기되어 있습니다(GitHub 메타데이터는 NOASSERTION).
- 토픽은 awesome, ci, comparison, continuous-integration, devops 등입니다.

### 주목 이유
최근 Crow CI, PikoCI, PandaCI, Jaypore CI처럼 가볍고 코드로 설정하는 신생 CI가 목록에 추가되었습니다. 이는 Travis CI·Wercker 같은 기존 서비스의 쇠퇴와 셀프호스팅·AI 기반 CI 인사이트(CICube) 수요 증가라는 흐름을 보여줍니다. 이런 점이 개발자 도구 큐레이션 자료로 관심을 받는 배경으로 보입니다.

### 실용성 평가
- 설치나 실행이 필요 없어 바로 참고할 수 있고, 비교 출발점으로 좋습니다.
- 일부 항목은 오래되었습니다. Travis CI는 travis-ci.org 링크를 쓰고, Wercker·Codeship은 서비스 종료 또는 정체 가능성이 있습니다.
- 표 구조가 어긋난 행(PikoCI, Recidiv)이 있고, SonarQube의 Stars 배지가 abstruse 레포를 가리키는 오류도 있습니다.
- 가격과 기능은 공식 사이트에서 다시 확인해야 합니다.
- 코드가 아니라 큐레이션 목록이므로 성숙도는 정보의 최신성에 달려 있습니다.

---
