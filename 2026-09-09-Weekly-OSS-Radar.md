# Weekly OSS Radar - 2026-09-09

> Auto-generated on 2026-09-09 05:03 KST

---

## 1. [viarotel-org/escrcpy](https://github.com/viarotel-org/escrcpy)

> 📱 Display and control your Android device graphically with scrcpy.

- **Stars**: 11,324
- **Language**: JavaScript
- **Topics**: android, genymobile, gnirehtet, gui, hacktoberfest, hacktoberfest2026, hacktoberfest2027, linux, macos, mapping, mirroring, recording, scrcpy, scrcpy-engine, scrcpy-gui, screensharing, screenshots, windows
- **License**: Apache-2.0

### 한줄 요약
Escrcpy는 scrcpy를 기반으로 Android 기기의 화면 미러링·조작·자동화·다중 기기 관리를 하나의 데스크톱 GUI에서 제공하는 오픈소스 도구입니다.

### 주요 기능
- 화면 해상도와 방향에 자동 대응하는 저지연 내장 미러링 창을 제공합니다.
- 터치, 조이스틱, 스와이프, 스크롤 및 자동화 동작을 Keyboard Mapping으로 설정할 수 있습니다.
- 여러 Android 기기를 동시에 제어하고 입력 전파, 일괄 스크린샷, APK 설치를 수행합니다.
- 화면 이미지 인식 기반의 시각적 Automation Script와 다중 기기 일괄 실행을 지원합니다.
- MCP 기반 Copilot, 무선 ADB 자동 탐색, Gnirehtet 역방향 테더링을 통합합니다.

### 사용 시나리오
모바일 앱 개발자가 PC에서 여러 테스트 기기를 통합 관리하거나, QA 담당자가 반복 테스트 절차를 자동화할 때 유용합니다. 게임·앱 시연, 화면 녹화, 원격 지원, 키보드 매핑이 필요한 Android 조작 환경에도 적합합니다.

### 기술 스택
주 언어는 JavaScript이며 Electron과 Vue로 크로스 플랫폼 GUI를 구성하고, scrcpy를 화면 전송·제어 엔진으로 사용합니다. adbkit, yadb, Tango ADB로 ADB 통신을 처리하며 Gnirehtet도 연동합니다. Windows, macOS, Linux를 지원하고 macOS에서는 Homebrew로 설치할 수 있습니다. 라이선스는 Apache-2.0이며 README 화면 자료에는 3.0.8 표기가 확인됩니다.

### 주목 이유
GitHub Star 11,324개를 확보한 프로젝트로, scrcpy의 성능에 GUI와 다중 기기 제어를 결합했다는 점이 강점입니다. 최근 관심이 높은 AI 에이전트 연동을 MCP 기반 Copilot으로 수용하고, 이미지 인식 자동화까지 확장해 단순 미러링 도구보다 폭넓은 활용성을 보여줍니다.

### 실용성 평가
릴리스 패키지와 문서가 제공되어 즉시 사용하기 좋고 기능 범위도 성숙한 편입니다. 다만 유지보수자의 지원 여력이 제한되어 업데이트가 불규칙하며, 일부 고급 기능은 비공개 유료 확장 저장소 EscrcpyX에서만 제공된다는 점을 도입 전에 확인해야 합니다.

---

## 2. [Splode/pomotroid](https://github.com/Splode/pomotroid)

> :tomato: Simple and visually-pleasing Pomodoro timer

- **Stars**: 5,482
- **Language**: Rust
- **Topics**: pomodoro, pomodoro-technique, pomodoro-timer, productivity, rust, svelte, tauri, time-management
- **License**: MIT

### 한줄 요약
Pomotroid는 Pomodoro Technique 기반의 집중 시간 관리와 통계·테마·외부 연동 기능을 제공하는 간결하고 시각적인 크로스 플랫폼 데스크톱 타이머입니다.

### 주요 기능
- 작업·휴식·긴 휴식 시간과 라운드 수를 자유롭게 설정할 수 있습니다.
- 일간·주간·전체 기록, 시간대별 분석, 연속 달성 현황과 52주 히트맵을 제공합니다.
- Dracula, Nord, Tokyo Night 등 38개 테마와 JSON 사용자 테마의 실시간 hot-reload를 지원합니다.
- 전역 단축키, 동적 트레이 아이콘, 데스크톱 알림, 사용자 오디오, compact mode를 제공합니다.
- 로컬 WebSocket 서버로 타이머 상태 조회와 라운드 전환 이벤트 연동이 가능합니다.

### 사용 시나리오
개발·학습·집필처럼 일정한 집중과 휴식 주기가 필요한 작업에 적합합니다. 창을 숨긴 상태에서도 전역 단축키와 시스템 트레이로 제어할 수 있어 업무 흐름을 방해하지 않으며, 통계를 통해 집중 습관을 장기적으로 점검할 수 있습니다. 기본 포트 `1314`의 WebSocket API를 활용하면 방송용 타이머 overlay나 자동화 스크립트에도 연결할 수 있습니다.

### 기술 스택
Tauri 2와 Rust를 데스크톱 기반으로 사용하고, UI는 Svelte 5로 구성했습니다. Windows, macOS, Linux를 지원하며 npm 기반 개발·빌드 환경과 Paraglide 기반 다국어 체계를 갖췄습니다. 영어·스페인어·프랑스어·독일어·일본어·중국어·터키어·포르투갈어 등 8개 언어를 지원합니다.

### 주목 이유
5,482개 star를 확보한 프로젝트로, 단순 타이머를 넘어 생산성 통계와 높은 사용자화 수준을 결합했습니다. Tauri 2·Rust·Svelte 5라는 현대적인 경량 데스크톱 기술 조합과 38개 내장 테마, 외부 연동 API는 로컬 중심 생산성 도구를 선호하는 흐름에서 특히 돋보입니다.

### 실용성 평가
설치 파일과 Homebrew cask가 제공돼 즉시 사용하기 좋고 MIT 라이선스라 확장도 자유롭습니다. 다만 현재 앱이 서명되지 않아 최초 실행 시 OS 보안 경고가 나타날 수 있으며, Homebrew 배포판은 최신 release보다 늦을 수 있습니다. GNOME에서는 트레이 기능을 위해 AppIndicator 확장이 필요하다는 점도 유의해야 합니다.

---

## 3. [nguyenphutrong/quotio](https://github.com/nguyenphutrong/quotio)

> Stop juggling AI accounts. Quotio is a beautiful native macOS menu bar app that unifies your Claude, Gemini, OpenAI, Qwen, and Antigravity subscriptions – with real-time quota tracking and smart auto-failover for AI coding tools like Claude Code, OpenCode, and Droid.

- **Stars**: 4,846
- **Language**: Swift
- **Topics**: ai-tools, developer-tools, proxy, quota-monitor
- **License**: MIT

### 한줄 요약

Quotio는 여러 AI 계정과 코딩 에이전트를 하나의 로컬 프록시로 통합하고, 사용량과 할당량을 실시간 관리하는 macOS 메뉴 막대 앱입니다.

### 주요 기능

- Claude, OpenAI Codex, Qwen, Vertex AI, GitHub Copilot 등 8개 공급자의 OAuth 및 API key 인증을 지원합니다.
- Claude Code, Codex CLI, OpenCode, Amp CLI, Factory Droid를 자동 감지해 중앙 프록시에 연결합니다.
- 계정별 할당량, 요청 트래픽, token 사용량, 성공률을 실시간으로 시각화합니다.
- Round Robin과 Fill First 전략으로 계정 간 요청을 분산하고, 할당량 부족 시 자동 전환합니다.
- 로컬 API key 관리, 저할당량 알림, 메뉴 막대 제어, Sparkle 기반 자동 업데이트를 제공합니다.

### 사용 시나리오

여러 Claude·OpenAI·Qwen 계정을 번갈아 쓰는 개발자가 인증 정보와 잔여 할당량을 한곳에서 관리할 때 유용합니다. 특정 계정의 한도가 소진되거나 냉각 기간에 들어가도 다른 계정으로 자동 전환할 수 있어 장시간 AI 코딩 작업의 중단을 줄입니다. Cursor와 Trae는 프록시 공급자로 사용할 수 없지만 설치된 계정의 할당량 모니터링에는 활용할 수 있습니다.

### 기술 스택

Swift로 개발된 macOS 14.0 Sonoma 이상 전용 네이티브 앱이며, 핵심 서버 계층으로 로컬 `CLIProxyAPI` 바이너리를 사용합니다. 첫 실행 시 바이너리를 자동으로 내려받고, 메뉴 막대 UI와 실시간 Dashboard, 로그 조회 기능을 제공합니다. 배포 파일은 Apple Developer ID로 서명·공증되며 Homebrew Cask와 DMG 설치를 지원합니다. 라이선스는 MIT입니다.

### 주목 이유

4,846개 star를 확보했으며 Trendshift의 일간·주간·월간 및 Swift 순위 배지를 노출할 만큼 빠르게 관심을 얻고 있습니다. AI 코딩 도구가 공급자별 구독과 사용 한도로 파편화되는 상황에서, 다중 계정 통합과 자동 장애 전환이라는 현실적인 불편을 해결한 점이 성장 동력으로 보입니다.

### 실용성 평가

Homebrew 한 줄로 설치할 수 있고 서명·공증 및 자동 업데이트까지 갖춰 즉시 사용하기 좋은 편입니다. 다만 macOS 14.0 이상만 지원하며, 인증 정보와 요청 로그를 다루는 로컬 프록시인 만큼 보안 설정과 로그 보관 범위를 확인해야 합니다. 또한 서비스별 OAuth 정책 변경이나 `CLIProxyAPI` 호환성에 영향을 받을 가능성도 고려해야 합니다.

---

## 4. [nyldn/claude-octopus](https://github.com/nyldn/claude-octopus)

> Run multiple AI models against the same research, design, or coding task. Surface disagreements before you ship.

- **Stars**: 4,057
- **Language**: Shell
- **Topics**: ai-agents, ai-orchestration, claude-code, claude-code-plugin, codex, copilot, developer-tools, double-diamond, gemini, multi-ai, multi-llm, ollama
- **License**: MIT

### 한줄 요약
Claude Octopus는 Claude Code를 중심으로 최대 12개 외부 AI 제공자의 의견을 교차 검증해 연구·설계·개발·보안 검토의 사각지대를 줄이는 MIT 라이선스 멀티 LLM 오케스트레이션 도구입니다.

### 주요 기능
- Codex, Copilot, Ollama, Cursor CLI, Perplexity 등 12개 외부 제공자를 선택적으로 연동합니다.
- 3·5·7개 페르소나가 참여하는 `/octo:council`과 토론·레드팀 검토를 지원하며, 합의율 75% 미달이나 핵심 반대 의견을 배포 전에 표시합니다.
- Discover → Define → Develop → Deliver의 Double Diamond 흐름과 명세부터 결과물까지 자동 수행하는 Dark Factory 모드를 제공합니다.
- 31개 전문 페르소나, 53개 명령, 63개 재사용 기술을 갖추고 병렬 작업을 격리된 Git worktree에서 처리할 수 있습니다.
- claude-mem·agentmemory 연동으로 세션 간 결정과 연구 맥락을 유지합니다.

### 사용 시나리오
아키텍처 선택을 여러 모델이 토론하게 하거나, 중요한 변경을 적대적으로 코드 리뷰하고, 보안 취약점·CI 실패·PR 의견을 자동 추적할 때 유용합니다. 요구사항이 명확한 기능은 `/octo:embrace` 또는 `/octo:factory`로 조사부터 구현·검증까지 연결할 수 있습니다.

### 기술 스택
주 언어는 Shell이며 Claude Code 플러그인과 `bin/octopus` CLI가 중심입니다. Cursor에서는 TypeScript 기반 MCP 서버로 동작합니다. Claude Code v2.1.14 이상이 필요하고, Codex·Ollama 등은 로컬 CLI 또는 API로 연결됩니다. 명시적 `/octo:*` 호출 전에는 비활성 상태를 유지하는 구조입니다.

### 주목 이유
현재 4,057 Stars를 확보했으며 최신 v11.3.0은 Council의 근거 연결과 인용 검증을 강화했습니다. 단일 AI의 환각과 편향을 줄이려는 수요가 커지는 가운데, GPT-5.6 Sol·Claude Opus 5 등 최신 모델을 역할별로 배치하고 비용·정족수·거부권까지 통제한다는 점이 돋보입니다.

### 실용성 평가
Claude만으로 바로 시작할 수 있고 외부 제공자는 필요할 때 추가할 수 있어 도입 장벽은 낮습니다. 다만 다중 모델 실행은 비용과 지연이 증가하며, 제공자별 인증·데이터 보존 정책도 확인해야 합니다. 기능 범위와 자동화 수준은 높지만 빠른 단순 작업보다 고위험 설계·리뷰·배포 검증에서 가치가 큽니다.

---

## 5. [metalbear-co/mirrord](https://github.com/metalbear-co/mirrord)

> Run any process, on your machine or in an AI agent's environment, as if it were a pod in your Kubernetes cluster: real env vars, DNS, network, traffic.

- **Stars**: 5,323
- **Language**: Rust
- **Topics**: agent-skills, ai-agents, ai-coding, api, backend, claude-code, cli, cloud, cloud-native, debug, developer-tools, development, devops, devtool, ide, jetbrains, kubernetes, rust, traffic, vscode
- **License**: MIT

### 한줄 요약
mirrord는 로컬 프로세스나 AI coding agent의 실행 환경을 실제 Kubernetes Pod처럼 연결해, 배포 없이 운영 클러스터의 네트워크·파일·환경 변수를 활용하며 개발과 검증을 수행하는 도구입니다.

### 주요 기능
- 대상 Pod의 인바운드 트래픽을 로컬 프로세스로 미러링하고, 아웃바운드 트래픽은 클러스터 내부에서 발생한 것처럼 라우팅합니다.
- 실제 Pod의 환경 변수와 파일 읽기·쓰기를 로컬 실행 환경에 연결합니다.
- VS Code extension, IntelliJ plugin, CLI를 제공하며 `mirrord exec`로 기존 실행 명령을 감쌀 수 있습니다.
- Claude Code, Cursor, Codex CLI, Gemini CLI 등 AI coding agent가 생성한 코드를 실제 서비스와 데이터에 연결해 검증할 수 있습니다.
- 일부 Linux capability를 설정으로 비활성화하여 보안 정책에 맞게 기능 범위를 조정할 수 있습니다.

### 사용 시나리오
마이크로서비스를 수정할 때 로컬 서비스를 실제 클러스터의 API, DNS, queue, database에 연결해 end-to-end 동작을 빠르게 확인할 수 있습니다. 복잡한 Kubernetes 개발 환경을 로컬에 복제하지 않고도 장애를 재현하거나, AI agent가 작성한 코드를 배포 전 실제 환경 맥락에서 검증하는 데 특히 유용합니다.

### 기술 스택
핵심 구현 언어는 Rust이며 Kubernetes API와 기본 kubeconfig를 사용합니다. 대상 Pod와 같은 node에 agent Pod를 띄우는 구조로, 네트워크 namespace와 routing table을 다루기 위해 `CAP_NET_ADMIN`, `CAP_NET_RAW`, `CAP_SYS_PTRACE`, `CAP_SYS_ADMIN` 권한을 활용합니다. macOS·Linux CLI 외에 Windows Chocolatey와 Nix 설치도 지원하며 라이선스는 MIT입니다.

### 주목 이유
현재 5,323 stars를 확보했고 monday.com, SurveyMonkey 등 실제 도입 사례가 있습니다. Kubernetes 개발 복잡성과 AI coding agent의 검증 신뢰성이 동시에 중요해지는 흐름에서, “배포 없이 실제 클러스터에서 실행한 것 같은 피드백”을 제공한다는 점이 주목 요인입니다.

### 실용성 평가
설치 경로와 IDE 연동이 잘 갖춰져 있어 즉시 시험하기 좋고 도입 사례도 있어 성숙도는 높은 편입니다. 다만 운영 데이터 접근 위험, 트래픽 간섭 가능성, 강한 Linux capability 요구가 있으므로 RBAC·namespace 격리·읽기 전용 설정을 먼저 검토해야 합니다.

---
