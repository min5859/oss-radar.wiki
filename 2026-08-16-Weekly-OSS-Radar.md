# Weekly OSS Radar - 2026-08-16

> Auto-generated on 2026-08-16 05:02 KST

---

## 1. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

> 29 editorial diagram types for Claude Code. Self-contained HTML + SVG. No shadows, no Mermaid-slop.

- **Stars**: 18,455
- **Language**: HTML
- **License**: MIT

### 한줄 요약
Claude Code·Codex·Pi에서 브랜드에 맞는 편집 디자인 수준의 다이어그램을 self-contained HTML·SVG로 생성하는 MIT 라이선스 Agent Skill입니다.

### 주요 기능
- Architecture, Flowchart, Sequence, ER, Gantt, Loop 등 27개 시각 유형을 light·dark·full-editorial 변형으로 제공합니다.
- 웹사이트에서 색상과 글꼴을 추출해 `paper`, `ink`, `accent` 등 브랜드 토큰으로 자동 변환합니다.
- draw.io와 Mermaid 원본을 형식·크기·상세도·독자 수준에 맞춰 재설계하며 변경 내역도 기록합니다.
- HTML·SVG·PNG 출력을 지원하고, 기본 정적 결과에 선택적 접근성 모션을 적용할 수 있습니다.
- WCAG AA 대비 검사, SVG 접근성 이름, 기하학적 겹침 검사와 각종 self-check를 제공합니다.

### 사용 시나리오
개발자가 시스템 아키텍처나 인증 흐름을 문서화하거나, 기획자가 로드맵·프로세스·2×2 매트릭스를 제작할 때 유용합니다. 기존 Mermaid 또는 draw.io 자료를 블로그, 발표 슬라이드, 소셜 카드용으로 빠르게 다시 그리는 용도에도 적합합니다.

### 기술 스택
주 언어는 HTML이며 inline SVG와 CSS 중심의 정적 구조입니다. 일반 출력에는 build step, JavaScript, 외부 이미지 의존성이 없습니다. Agent Skills 규격과 Claude·Codex plugin manifest를 제공하며, Python 기반 importer·검증 스크립트와 Playwright 기반 PNG 변환을 지원합니다. 버전 2.3에서는 semantic system patterns와 선택적 accessible motion이 추가됐습니다.

### 주목 이유
현재 18,455 Stars를 확보했으며, AI가 흔히 만드는 둥근 상자 중심의 획일적 다이어그램을 브랜드 친화적인 결과로 바꾼다는 점이 돋보입니다. Claude Code뿐 아니라 Codex와 Pi까지 같은 Skill을 공유하고, 접근성·검증·CI까지 제품 수준으로 갖춘 점이 Agent Skill 생태계 확산 흐름과 맞물립니다.

### 실용성 평가
기본 템플릿은 브라우저에서 즉시 열 수 있어 도입 장벽이 낮고 MIT 라이선스로 활용 범위도 넓습니다. 다만 README 설명 기준 제공 유형은 27개이며, PNG 내보내기에는 Playwright와 Chromium 설치가 필요합니다. 브랜드 자동 추출 결과와 복잡한 원본의 단순화 내역은 실제 배포 전에 검토하는 것이 좋습니다.

---

## 2. [megadose/holehe](https://github.com/megadose/holehe)

> holehe allows you to check if the mail is used on different sites like twitter, instagram and will retrieve information on sites with the forgotten password function.

- **Stars**: 13,070
- **Language**: Python
- **Topics**: ebay, email, emails, information-gathering, instagram, open-source-intelligence, osint, osint-python, osint-tools, pypi, python, social-network, tellonym, trio, twitter
- **License**: GPL-3.0

### 한줄 요약
Holehe는 이메일 주소가 Twitter, Instagram, GitHub 등 120개 이상의 서비스에 가입되어 있는지 비동기 방식으로 조회하는 Python 기반 OSINT 도구입니다.

### 주요 기능
- 회원가입·로그인·비밀번호 찾기 응답을 활용해 이메일별 계정 존재 여부를 확인합니다.
- 대상 이메일로 알림을 보내지 않고 여러 서비스를 한 번에 조사합니다.
- 마스킹된 복구 이메일이나 전화번호 등 추가 단서를 수집할 수 있습니다.
- 조회 결과를 `exists`, `rateLimit`, `emailrecovery`, `phoneNumber` 등의 표준화된 구조로 반환합니다.
- CLI, Python 모듈, Docker 및 Maltego Transform 연동을 지원합니다.

### 사용 시나리오
보안 담당자의 계정 노출 점검, 침해사고 조사, 디지털 포렌식, 허가받은 인물·조직 대상 OSINT 조사에 활용할 수 있습니다. 예를 들어 특정 업무용 이메일이 외부 서비스에 과도하게 등록되었는지 확인하거나, 유출 계정의 활동 범위를 파악하는 초기 조사 도구로 적합합니다.

### 기술 스택
주 언어는 Python 3이며 `trio`와 `httpx`를 사용해 여러 사이트를 비동기로 조회합니다. 서비스마다 독립된 모듈을 두는 구조여서 기능 확장이 쉽고, PyPI의 `holehe` 패키지 또는 소스 설치와 Docker 실행을 지원합니다. 라이선스는 GPL-3.0입니다.

### 주목 이유
13,070 Stars를 확보한 대표적인 이메일 기반 OSINT 프로젝트로, 120개 이상의 서비스를 단일 인터페이스에서 조사한다는 점이 강점입니다. 계정 탈취와 개인정보 노출에 대한 관심이 커지는 흐름 속에서 간단한 CLI와 자동화 가능한 Python API를 함께 제공해 꾸준히 주목받고 있습니다.

### 실용성 평가
설치와 기본 사용법이 단순해 즉시 시험할 수 있지만, 외부 서비스의 화면·API 변경으로 일부 모듈이 갑자기 실패할 수 있습니다. 빈번한 조회는 rate limit이나 IP 차단을 유발하며, 결과가 없다고 해서 미가입을 확정할 수도 없습니다. 교육·방어 목적과 명시적 권한 범위에서만 사용해야 하며, 개인정보 보호법과 각 서비스 약관을 반드시 확인해야 합니다.

---

## 3. [citrolabs/ego-lite](https://github.com/citrolabs/ego-lite)

> The fastest browser for AI agents to run browser automation, built for sharing your logged-in browser state with your AI agents, like Codex or Claude Code, without disturbing you. Zero cost, zero config.

- **Stars**: 10,851
- **Language**: JavaScript
- **Topics**: agent-skills, ai-agent, automation, browser, browser-automation, claude-code, codex, hermes-agent, skills, skills-sh
- **License**: MIT

### 한줄 요약
ego lite는 사용자의 로그인 상태와 탭 환경을 AI agent가 공유하면서도, 독립된 Space에서 빠르고 병렬적으로 웹 자동화를 수행하게 해주는 무료 브라우저입니다.

### 주요 기능
- Claude Code, Codex, Cursor 등 외부 agent가 `ego-browser`를 통해 snapshot, fill, click, navigate, capture 작업을 수행합니다.
- agent마다 격리된 Space를 제공해 사용자의 탭이나 마우스를 방해하지 않고 여러 작업을 병렬 실행합니다.
- Chrome 데이터 이전 시 기존 로그인, cookie, extension, bookmark를 그대로 활용할 수 있습니다.
- JavaScript 함수를 한 번에 조합하는 code-based 실행 방식으로 복잡한 작업을 기존 CLI 방식보다 최대 2.5배 빠르게 처리한다고 제시합니다.
- 깊게 중첩된 iframe까지 다루는 고품질 page Snapshot과 로컬 데이터 저장을 지원합니다.

### 사용 시나리오
로그인이 필요한 서비스에서 lead 정보 보강, 경쟁사 사이트 조사, 반복적인 양식 입력, 콘텐츠 수집 등을 자동화할 때 적합합니다. 예를 들어 Claude Code가 10개 고객 후보를 조사하는 동안 Codex가 5개 경쟁사 사이트를 별도 Space에서 수집하도록 구성할 수 있으며, 사용자는 같은 브라우저에서 계속 업무를 진행할 수 있습니다.

### 기술 스택
주요 언어는 JavaScript이며, agent가 브라우저 내 도구를 함수 형태로 호출하는 구조입니다. `ego-browser` Skill이 agent CLI와 전용 브라우저를 연결하고, semantic Snapshot을 입력으로 사용해 tool call과 token 소비를 줄입니다. `npx skills add citrolabs/ego-lite`로 Skill을 설치할 수 있으며, 현재 Apple Silicon과 Intel 기반 macOS를 지원합니다.

### 주목 이유
10,851 Stars를 확보했고 Trendshift에도 소개될 만큼 빠르게 관심을 모으고 있습니다. 기존 browser automation framework의 로그인 이전 문제와 AI 브라우저의 내장 agent 종속성을 동시에 해결하려는 접근이 차별점입니다. 무료·zero config, 병렬 Space, 최대 2.5배 성능이라는 명확한 메시지도 확산에 유리합니다.

### 실용성 평가
macOS 환경에서는 즉시 시험할 수 있고 MIT License라 Skill 코드의 활용과 검토도 용이합니다. 다만 Windows와 Linux는 아직 roadmap 단계이며, 최대 2.5배 성능과 향후 최대 5배 빨라지는 경험 축적 기능은 자체 benchmark 또는 출시 예정 주장입니다. 또한 저장소 코드는 MIT이지만 ego lite 브라우저 자체는 별도 무료 배포물이므로, 보안 정책이 엄격한 조직에서는 로그인 정보 접근 범위와 배포 조건을 별도로 확인해야 합니다.

---

## 4. [altic-dev/FluidVoice](https://github.com/altic-dev/FluidVoice)

> Fastest and only macOS Dictation app with on-device STT and custom trained AI enhancement model. A local Wispr Flow alternative. ⭐ helps a ton :) Windows & iOS waitlist open. Linux soon.

- **Stars**: 10,273
- **Language**: Swift
- **Topics**: ai, dictation, ios, llama-cpp, macos, swift
- **License**: GPL-3.0

### 한줄 요약
FluidVoice는 음성 인식과 AI 후처리를 기기 안에서 수행하며, 받아쓰기·문장 수정·Mac 제어를 지원하는 macOS용 local-first 오픈소스 앱입니다.

### 주요 기능
- Nemotron Speech 3.5, Parakeet, Cohere Transcribe, Apple Speech, Whisper 등 다양한 STT 모델을 지원합니다.
- Write Mode로 모든 앱의 입력창에 받아쓰기 결과를 삽입하거나 선택한 문장을 다시 작성할 수 있습니다.
- Command Mode를 통해 앱 실행, Shortcut 호출, 시스템 작업 등 Mac을 음성으로 제어합니다.
- 실시간 Live Preview, 전역 단축키, 앱별 프롬프트, 오디오 기록, 사용량 통계를 제공합니다.
- Fluid Intelligence가 스마트 서식, 문맥 기반 대문자 처리 등 AI 후처리를 로컬에서 수행합니다.

### 사용 시나리오
이메일·문서·메신저를 음성으로 빠르게 작성하거나, 키보드 없이 반복적인 macOS 작업을 실행할 때 적합합니다. 개인정보나 회의 내용처럼 클라우드 전송이 부담스러운 음성도 로컬 모델로 처리할 수 있습니다. 한국어는 Cohere Transcribe와 최대 99개 언어를 지원하는 Whisper 등을 선택할 수 있습니다.

### 기술 스택
Swift와 Swift Package Manager 기반의 네이티브 macOS 앱이며 Accessibility API, macOS Keychain, llama.cpp 계열 로컬 AI 기술을 활용합니다. 버전 1.6.0 기준 macOS 15.0 이상이 필요하며, Apple Silicon은 전체 모델을 지원하고 Intel Mac은 Whisper를 사용할 수 있습니다. 음성 모델은 약 75MB~2.9GB, 선택형 Fluid Intelligence는 약 3.5GB입니다.

### 주목 이유
GitHub Star 10,273개를 확보했으며, 클라우드 중심 상용 받아쓰기 앱의 비용·개인정보 문제를 해결하는 Wispr Flow 대안으로 관심을 받고 있습니다. 1.6.0에서 Parakeet 지연 시간을 거의 없애고 완전 로컬 AI 보정 기능을 추가한 점도 성장 요인입니다.

### 실용성 평가
Homebrew의 `brew install --cask fluidvoice`로 바로 설치할 수 있어 실사용 진입 장벽이 낮습니다. 본체는 GPL-3.0 오픈소스지만 Fluid Intelligence 런타임은 비공개로 유지된다는 점을 구분해야 합니다. 마이크·Accessibility 권한이 필수이고, 익명 분석 기능은 기본 활성화되므로 민감한 환경에서는 설정을 확인해야 합니다. Windows와 iOS는 아직 대기 명단 단계입니다.

---

## 5. [rorkai/App-Store-Connect-CLI](https://github.com/rorkai/App-Store-Connect-CLI)

> Fast, scriptable CLI for the App Store Connect API. Automate TestFlight, builds, submissions, signing, analytics, screenshots, subscriptions, and more. JSON-first, no interactive prompts

- **Stars**: 5,877
- **Language**: Go
- **Topics**: app-store-connect, apple, automation, cicd, cli, command-line-tool, developer-tools, devops, go, golang, ios, macos, swift, testflight, xcode
- **License**: MIT

### 한줄 요약
App Store Connect API를 터미널과 CI/CD에서 제어해 Apple 플랫폼 앱의 빌드부터 배포·운영까지 자동화하는 Go 기반 비대화형 CLI입니다.

### 주요 기능
- iOS·macOS·tvOS·visionOS 빌드 업로드, TestFlight 배포, App Store 제출 및 심사 상태 추적
- 앱 메타데이터·다국어 현지화·키워드·스크린샷·영상 미리보기 동기화
- 인증서, 프로비저닝 프로파일, Bundle ID 등 코드 서명 리소스 관리
- Xcode·Xcode Cloud 워크플로와 Apple Ads, StoreKit Retention Messaging 지원
- JSON 중심 출력, `--dry-run`, 상태 검증, 23개 Agent Skills를 통한 자동화 제공

### 사용 시나리오
모바일 개발팀이 GitHub Actions·GitLab·Bitrise·CircleCI에서 IPA 또는 PKG를 업로드하고 TestFlight 그룹 배포와 App Store 제출을 자동화할 때 적합합니다. 여러 지역의 메타데이터와 스크린샷을 코드로 관리하거나, 릴리스 상태·충돌 보고·베타 피드백을 정기 수집하는 운영 작업에도 활용할 수 있습니다.

### 기술 스택
핵심 구현 언어는 Go이며 MIT 라이선스로 배포됩니다. 릴리스 바이너리는 Go 설치가 필요 없는 단일 실행 파일이고 Homebrew와 설치 스크립트를 지원합니다. 비대화형 명령 구조와 JSON-first 설계로 파이프라인 조합이 쉽고, TTY에서는 표, 파이프·CI에서는 JSON을 기본 출력합니다. App Store Connect API 키 기반 인증과 macOS Keychain 또는 설정 파일 저장 방식을 제공하며, 스크린샷 처리에는 Koubou `0.18.1`과 AXe CLI를 활용합니다.

### 주목 이유
GitHub Star **5,877개**를 확보했으며, 단순 업로드 도구를 넘어 TestFlight·심사·서명·분석·Apple Ads까지 폭넓게 통합했습니다. 특히 AI 에이전트용 **23개 Skills**와 Xcode 자동화가 추가되어 “릴리스 운영을 코드와 에이전트로 수행”하려는 최근 개발 흐름에 잘 맞습니다.

### 실용성 평가
Homebrew 설치, 인증 진단, 문서화된 실전 워크플로가 있어 즉시 도입 가능한 수준입니다. 다만 Apple 공식 도구가 아니며 `[experimental]` 명령은 변경 가능성이 있습니다. 기본 활성화된 익명 사용량 telemetry가 조직 정책에 맞는지 확인해야 하고, Windows WinGet 패키지는 아직 등록 진행 중입니다. 실제 제출 전에는 `--dry-run`과 `--confirm`으로 변경 범위를 검증하는 편이 안전합니다.

---
