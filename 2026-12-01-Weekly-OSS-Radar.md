# Weekly OSS Radar - 2026-12-01

> Auto-generated on 2026-12-01 05:02 KST

---

## 1. [apify/apify-mcp-server](https://github.com/apify/apify-mcp-server)

> The Apify MCP server enables your AI agents to extract data from social media, search engines, maps, e-commerce sites, or any other website using thousands of ready-made scrapers, crawlers, and automation tools available on the Apify Store.

- **Stars**: 18,584
- **Language**: TypeScript
- **Topics**: agents, ai, mcp, mcp-server
- **License**: MIT

### 한줄 요약
apify/apify-mcp-server는 AI 에이전트가 Apify Store의 수천 개 Actor(스크래퍼·크롤러·자동화 도구)를 MCP로 검색하고 실행해 웹 데이터를 구조화된 형태로 받게 해 주는 공식 MCP 서버입니다.

### 주요 기능
- **Actor 검색·실행 워크플로**: `search-actors` → `fetch-actor-details` → `call-actor` → `get-dataset-items` 순서로 동작하며, Actor마다 MCP 서버를 따로 설치할 필요가 없습니다.
- **호스팅/로컬 선택**: `https://mcp.apify.com`(Streamable HTTP, OAuth)과 `npx @apify/actors-mcp-server`(stdio, Node.js 22+)를 지원합니다.
- **도구 로딩 제어**: `tools` 파라미터로 카테고리, 도구, Actor를 지정합니다. 기본값은 `actors`, `docs`, Web Search, Web Fetch입니다.
- **플랫폼 관리 도구**: 실행 로그, 데이터셋, 태스크, 스케줄, 빌드, 버전 관리와 Apify API 호출 도구를 제공합니다.
- **비용 상한 설정**: `maxTotalChargeUsd`, `maxItems` 옵션을 제공합니다.

### 사용 시나리오
- Google Maps 기반 리드 생성이나 LinkedIn 프로필 수집
- Instagram, TikTok, X의 소셜 미디어 모니터링
- Amazon 상품·리뷰 분석과 SERP 순위 조사
- 문서 사이트를 크롤링해 RAG용 Markdown 데이터를 만드는 작업
- Claude Code, Cursor, ChatGPT, VS Code 등에서 자연어로 웹 데이터를 수집하는 작업

### 기술 스택
- **언어**: TypeScript, Node.js 22+, pnpm
- **프로토콜**: MCP(Streamable HTTP, stdio), OAuth, Bearer 토큰
- **구조**: Actor의 입력 스키마를 도구 파라미터로 변환하고, 출력 스키마(dataset schema)를 에이전트에 제공합니다. MCP Apps 위젯 UI도 지원합니다.
- **라이선스**: MIT

### 주목 이유
GitHub star는 18,584개입니다. 에이전트용 도구 마켓플레이스라는 위치와 Claude, ChatGPT, Cursor, Codex 등 주요 클라이언트 지원이 맞물려 있습니다. 여기에 에이전트가 계정 없이 결제하는 실험적 기능(x402, MPP, Skyfire)과 공식 플러그인 및 agent skills까지 더해지면서 에이전트 기반 웹 데이터 수집 트렌드의 중심에 있습니다.

### 실용성 평가
- 클라이언트 설정이 간단하고 문서가 충실해 바로 쓸 수 있습니다. 설정 도구(configurator)와 Docker MCP 카탈로그, `.mcpb` 번들도 제공됩니다.
- Actor 실행은 Actor별 요금이 부과되며, 무료 플랜은 월 $5입니다. 비용 상한 옵션을 꼭 설정해야 합니다.
- 기본 도구 세트가 버전에 따라 바뀔 수 있으므로 운영 환경에서는 `tools`를 명시해 고정해야 합니다.
- 텔레메트리가 기본으로 켜져 있어 민감한 환경에서는 `telemetry-enabled=false`로 끄는 것이 좋습니다.
- 호스팅 서버의 핵심 로직은 비공개 저장소에서 실행되며, 외부 코드 기여는 제한적입니다.

---

## 2. [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)

> Non-invasive MCP accelerator plugin for Google Antigravity (CLI/Desktop/IDE): cuts LLM turns (-34%), token quota (-31%), and upload traffic (-40%) without affecting native UI or diffs.

- **Stars**: 2,901
- **Language**: TypeScript
- **Topics**: ai-agent, ai-coding, antigravity, antigravity-cli, antigravity-ide, antigravity-plugins, coding-agent, context-optimization, developer-productivity, developer-tools, gemini, google-antigravity, latency-optimization, mcp, mcp-plugin, mcp-server, model-context-protocol, performance, plugin, token-optimization
- **License**: MIT

### 한줄 요약
**agy-fast**는 Google Antigravity(CLI `agy`, Desktop 2.0, IDE)용 무의존성 로컬 MCP 플러그인입니다. 검색, 아웃라인, 다중 파일 편집, 빌드/테스트 검사를 배치 호출로 묶어 LLM 턴 수, 토큰 쿼터, 업로드 트래픽을 줄입니다.

### 주요 기능
- **`batch_search`**: text, regex, glob, fuzzy, 읽기 전용 git 쿼리를 한 번에 최대 20개까지 병렬로 실행합니다.
- **`apply_edits`**: 최대 50개 파일의 다중 hunk를 원자적으로 편집하고, 편집 직후 `verify` 명령을 인라인으로 실행합니다.
- **`quick_outline` / `read_slices`**: 최대 40개 파일의 심볼 아웃라인을 15개 형식으로 추출하고, 필요한 라인 구간만 읽습니다.
- **`run_checks`**: 최대 12개의 빌드·린트·테스트 명령을 동시에 실행하고, 출력은 Head-Tail 방식으로 접어서 보여줍니다.
- **`SessionStart` 훅**: 세션 시작 시 약 35~50ms 만에 1.5KB 이하의 워크스페이스 스냅샷을 주입합니다.

### 사용 시나리오
Antigravity로 멀티 파일 리팩터링, 대규모 코드베이스 탐색, 빌드/테스트 반복 작업을 할 때 유용합니다. 긴 컨텍스트 세션이나 서브에이전트를 많이 쓰는 환경, 그리고 토큰 쿼터와 응답 지연이 부담되는 팀에 맞습니다. Codex나 Claude Code 같은 일반 MCP 호스트에서도 `npx -y agy-fast mcp`로 쓸 수 있습니다.

### 기술 스택
- **언어/런타임**: TypeScript, Node.js 20 이상, 런타임 의존성 0개. esbuild로 번들한 비압축 ESM이 `dist/`에 포함되어 있습니다.
- **구조**: 로컬 Stdio MCP 서버, `plugin.json`, `hooks.json`, `rules/AGENTS.md`, 백그라운드 자동 업데이터(4시간 주기, MCP 스모크 테스트 후 교체)로 구성됩니다.
- **옵션**: `ripgrep`이 있으면 사용하고, 없으면 순수 Node.js로 대체합니다.
- **출력 제한**: 인라인 출력은 8.8KB 이하로 제한해 디스크 spill을 막습니다.

### 주목 이유
Star는 **2,901개**이고 라이선스는 MIT입니다. 실제 세션 기반 벤치마크 수치를 내세웁니다. LLM 턴 -33.7%, 예상 과금 쿼터 -31.5%, 툴 반환 업로드 -39.7%이며, 서브에이전트에서는 턴 -58.8%입니다. Google Antigravity 생태계가 커지면서 플러그인 수요가 늘었고, 토큰·지연 최적화라는 트렌드와도 맞닿아 있습니다. 네이티브 UI와 diff 뷰어를 건드리지 않는 비침습 방식이라는 점도 강점입니다.

### 실용성 평가
설치는 `curl ... | sh` 또는 `npx -y agy-fast install` 한 줄이면 되고, `doctor` 진단과 오프라인 벤치마크 CLI도 있어 바로 써볼 수 있습니다. 다만 다음 점에 주의해야 합니다.
- 수치는 저자가 직접 측정한 소규모 샘플(메인 세션 7개)이어서 환경에 따라 달라질 수 있습니다.
- 특정 환경에서 eager 로딩 시 `toolSummary` 인자가 필요합니다.
- 자동 업데이트가 기본이므로 보안을 중시하는 환경에서는 `notify`나 `off`로 바꾸는 것이 좋습니다.
- Antigravity 버전 변화에 민감할 수 있습니다.

---

## 3. [scalacenter/bloop](https://github.com/scalacenter/bloop)

> Bloop is a build server and CLI tool to compile, test and run Scala fast from any editor or build tool.

- **Stars**: 944
- **Language**: Scala
- **Topics**: build-system, build-tools, compilation-server, developer-tools, java, productivity, scala
- **License**: Apache-2.0

### 한줄 요약
Bloop은 어떤 에디터나 빌드 도구에서도 Scala 코드를 빠르게 컴파일·테스트·실행할 수 있게 해 주는 빌드 서버이자 CLI 도구입니다.

### 주요 기능
- **빌드 서버**: 상주 서버 방식으로 Scala 컴파일, 테스트, 실행을 빠르게 처리합니다.
- **CLI 도구**: 터미널에서 직접 컴파일, 테스트, 실행 워크플로를 수행할 수 있습니다.
- **에디터·빌드 도구 통합**: 다양한 에디터와 빌드 도구, 기타 Scala 툴링 프로젝트와 연동됩니다.
- **툴 작성자용 플랫폼**: Integration Guide를 통해 Scala 툴체인을 소비하는 맞춤형 통합을 만들 수 있습니다.
- **CI 서버 지원**: 로컬 개발 환경뿐 아니라 CI 서버에도 설치해 쓸 수 있습니다.

### 사용 시나리오
- sbt, Mill 같은 빌드 도구로 만든 Scala 프로젝트를 에디터(IDE)에서 빠르게 컴파일하고 테스트할 때 씁니다.
- 반복되는 컴파일 대기 시간을 줄이고 싶은 Scala 개발자에게 맞습니다.
- 새로운 Scala 개발 도구나 빌드 도구를 만들면서 컴파일·테스트·실행 기능을 직접 구현하지 않고 Bloop에 맡기고 싶은 도구 제작자에게 맞습니다.
- CI 환경에서 일관된 Scala 빌드 환경을 구성할 때도 쓸 수 있습니다.

### 기술 스택
- **언어**: Scala (JVM 기반, Java 생태계와 연동)
- **아키텍처**: 클라이언트-서버 구조의 컴파일 서버와 CLI
- **라이선스**: Apache-2.0
- **토픽**: build-system, build-tools, compilation-server, developer-tools, java, productivity, scala
- README에 의존성 목록은 명시되어 있지 않습니다.

### 주목 이유
- 현재 star는 944개이고, 릴리스 다운로드 수와 CI 배지를 공개하고 있습니다.
- Scala Center가 운영하는 프로젝트라 신뢰도가 높습니다.
- 개발자 생산성과 빌드 속도에 대한 관심이 계속 커지고 있습니다. Bloop은 이 흐름 속에서 "best out-of-the-box experience"를 목표로 합니다.
- 다만 README만으로는 이번 주에 특별히 주목받은 구체적인 계기를 알 수 없습니다.

### 실용성 평가
- **즉시 사용성**: 설치 페이지, 문서 사이트, Discord 채널이 갖춰져 있어 바로 도입하기 쉽습니다.
- **성숙도**: Scala Center가 관리하고, CI와 릴리스 체계가 정비되어 있으며, 라이선스가 명확합니다.
- **주의점**: README에는 구체적인 성능 수치나 벤치마크가 없습니다. 도입 전에 본인 프로젝트에서 직접 속도 이점을 검증하는 것이 좋습니다. 또 Scala 생태계에 특화된 도구라 다른 언어에는 적용할 수 없습니다.

---

## 4. [gioxx/MarvellousSuspender](https://github.com/gioxx/MarvellousSuspender)

> A free, open-source Chrome extension - no ads, no tracking. Based on The Great Suspender, cleaned up and actively maintained.

- **Stars**: 1,413
- **Language**: JavaScript
- **Topics**: browser-extension, chrome, chrome-browser, chrome-extension, google-drive, i18n, javascript, manifest-v3, memory-management, productivity, tab-management
- **License**: GPL-2.0

### 한줄 요약
The Marvellous Suspender는 일정 시간 사용하지 않은 Chrome 탭을 자동으로 "suspend"해 메모리와 CPU를 확보하는 무료 오픈소스 확장 프로그램으로, 광고와 추적이 없는 The Great Suspender의 유지보수 포크입니다.

### 주요 기능
- 기본값 또는 사용자 지정 시간 동안 사용하지 않은 탭을 자동으로 suspend해 메모리·CPU 사용량 절감
- Manifest V3 기반이며 Chrome 110 이상 지원
- 광고와 트래킹 없이 GPL-2.0 라이선스로 공개
- Crowdin을 통한 다국어(i18n) 지원. 다만 `en`과 `it`만 직접 검수하고, 나머지 언어는 AI 번역 상태
- Chrome Web Store 설치와 소스 빌드(`.crx`), 압축 해제 로드를 모두 지원

### 사용 시나리오
탭을 수십 개씩 열어 두고 작업하는 개발자, 리서처, 지식 노동자가 브라우저 속도 저하와 RAM 부족을 줄이고 싶을 때 씁니다. 저사양 노트북이나 메모리가 작은 환경에서도 유용합니다. 단, 기존 확장을 제거하기 전에 suspend된 탭을 모두 복원해야 합니다. 그렇지 않으면 해당 탭이 영구히 사라집니다.

### 기술 스택
- 언어: JavaScript
- 플랫폼: Chrome Extension Manifest V3
- 빌드: `npm ci`, `npm run build`로 `.crx`와 `.zip` 생성. `openssl`로 키 생성
- 테스트: Vitest(Node 환경)로 `tests/` 단위 테스트 실행
- 토픽에 `google-drive`, `memory-management`, `tab-management` 포함

### 주목 이유
The Great Suspender는 과거 보안 및 신뢰 문제로 Chrome Web Store에서 퇴출되었습니다. 그 뒤 신뢰할 수 있는 대체재를 찾는 수요가 계속되고 있고, 이 프로젝트는 약 1,413 star를 얻었습니다. Manifest V2 종료에 따른 MV3 전환 흐름에도 부합합니다. 또 `AGENTS.md`와 "Contributing with AI tools" 항목으로 AI 코딩 도구 활용 가이드를 명시한 점이 최근 오픈소스 트렌드를 보여 줍니다.

### 실용성 평가
Chrome Web Store에 정식 등록되어 있어 바로 설치해 쓸 수 있고, 3인 메인테이너 체제로 활발히 관리됩니다. `SECURITY.md`, `CONTRIBUTING.md` 같은 문서도 갖춰져 성숙도가 높은 편입니다. 주의할 점은 세 가지입니다. 비영어·비이탈리아어 번역은 검수되지 않았습니다. 기존 Suspender 계열에서 이전할 때는 탭 데이터 손실 위험이 있습니다. 소스 설치는 개발자 모드가 필요합니다.

---

## 5. [namannn04/veronica](https://github.com/namannn04/veronica)

> Native Ubuntu control center for agent usage, system utilities, media, clipboard, emoji and GNOME integration.

- **Stars**: 1,067
- **Language**: Rust
- **Topics**: gnome, linux, productivity, rust, tauri, ubuntu
- **License**: GPL-3.0

### 한줄 요약
Veronica는 Ubuntu용 네이티브 데스크톱 컨트롤 센터로, 에이전트 사용량·시스템 도구·미디어·클립보드·GNOME 통합 기능을 계정, 텔레메트리, 유료 플랜 없이 제공하는 Rust/Tauri 기반 앱입니다.

### 주요 기능
- **에이전트 사용량 추적**: Claude, Codex, Cursor, Command Code의 비용·토큰을 로컬에서 집계하고, rate-limit 링, 대시보드, 활동 캘린더, 공유 카드를 제공합니다.
- **시스템 모니터링**: CPU, 메모리, 디스크, 센서, 프로세스, 앱별 오디오 믹서, Bluetooth, 마이크 음소거를 지원합니다.
- **원격 머신 관리**: 기존 SSH 설정으로 실시간 통계, 파일, 컨테이너, 전원을 제어합니다.
- **생산성 도구**: 클립보드 히스토리, 컬러/이모지 피커, 키 입력 표시, Focus Dim, 상단바 notch(재생 중인 미디어, 알림 등)를 제공합니다.
- **유지보수**: apt·snap·flatpak 업데이트 통합 목록과 휴지통 기반 디스크 정리를 지원합니다.

### 사용 시나리오
여러 AI 코딩 에이전트를 쓰는 개발자가 월간 비용과 한도 소진 속도를 한눈에 확인할 때 유용합니다. `Ctrl+Alt+V`(앱), `Ctrl+Alt+B`(클립보드) 같은 전역 단축키로 데스크톱 작업을 빠르게 처리할 수도 있습니다. SSH 서버 여러 대를 GUI로 모니터링하거나, `vr mcp install`로 코딩 에이전트가 `vr` 명령을 호출하게 하는 자동화에도 쓸 수 있습니다.

### 기술 스택
- **언어/프레임워크**: Rust, Tauri(WebKitGTK 4.1, GTK3), bun
- **구조**: 작은 코어 앱과 서명된 카탈로그로 검증·업데이트되는 확장(Library) 구조이며, 모든 확장 패키지가 앱에 내장되어 오프라인에서도 동작합니다.
- **배포**: deb, Flatpak, AppImage, classic snap, 서명된 apt 저장소
- **CLI**: `vr` 명령(대부분 `--json` 지원), MCP 연동

### 주목 이유
Claude Code, Codex, Cursor 등 AI 코딩 에이전트 사용이 늘면서 비용과 rate-limit 가시성 수요가 커졌습니다. 이 프로젝트는 Linux에서 이 수요를 로컬 우선·무텔레메트리 방식으로 충족해 약 1,067 star를 얻었습니다. GNOME 사용자용 올인원 도구라는 점도 차별점입니다.

### 실용성 평가
v0.1.26으로 아직 초기 단계이지만, CI와 다양한 설치 경로, 서명 저장소를 갖춰 설치 편의성은 높습니다. 다만 Ubuntu 24.04 이상, x86_64, GNOME Shell 46~50 환경으로 제한됩니다. 라이선스는 GPL-3.0에 attribution 조항이 추가되어 재배포 시 주의가 필요합니다. `curl | bash` 설치 방식은 사전에 스크립트를 검토하는 편이 좋습니다. 기능 범위가 넓은 만큼 일부 확장의 안정성은 직접 확인해야 합니다.

---
