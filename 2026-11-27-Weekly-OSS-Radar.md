# Weekly OSS Radar - 2026-11-27

> Auto-generated on 2026-11-27 05:02 KST

---

## 1. [LinwoodDev/Butterfly](https://github.com/LinwoodDev/Butterfly)

> 🎨 Powerful, minimalistic, cross-platform, opensource note-taking app

- **Stars**: 2,124
- **Language**: Dart
- **Topics**: android, app, cross-platform, customizable, dart, dartlang, drawing, flutter, linux, note, note-taking, notes, notes-app, onenote, opensource, productivity, web, windows, writing
- **License**: AGPL-3.0

### 한줄 요약
Butterfly는 무한 캔버스 위에 필기, 텍스트, 도형, 이미지, PDF를 자유롭게 배치할 수 있는 Flutter 기반 크로스플랫폼 오픈소스 노트 앱입니다.

### 주요 기능
- **조정 가능한 드로잉 도구**: 스무딩, 씨닝, 필압, 줌 연동 스트로크, 도형 인식을 지원합니다.
- **혼합 콘텐츠**: 손글씨, Markdown, 도형, 이미지, PDF, SVG, 눈금자, 그리드, 레이저 포인터, 프레젠테이션 도구를 한 캔버스에서 함께 씁니다.
- **프로젝트 구조화**: 다중 페이지, 폴더, 레이어, 이름 붙인 영역(area), 웨이포인트로 큰 문서를 정리합니다.
- **재사용 설정**: 템플릿, 팩, 팔레트, 스탬프, 텍스트 스타일을 저장할 수 있습니다.
- **유연한 내보내기**: PDF, SVG, 이미지, Butterfly 파일로 내보냅니다.

### 사용 시나리오
수업·회의 필기, 연구 노트, 수학 풀이, 워크시트, 화이트보드 브레인스토밍, 스토리보드, 제품 스케치에 쓸 수 있습니다. 스타일러스, 터치, 마우스를 모두 지원해 태블릿 필기에도 적합합니다. WebDAV나 Nextcloud로 직접 동기화 환경을 구성할 수도 있습니다.

### 기술 스택
- 언어는 **Dart**이고 **Flutter**로 Android, Linux, Windows, 웹 등을 지원합니다.
- 로컬 우선(local-first) 구조입니다. 계정이나 구독 없이 오프라인으로 쓰고, 저장 경로를 바꾸거나 WebDAV와 Nextcloud를 연동할 수 있습니다.
- 실험적 협업 기능은 Swamp 또는 자체 호스팅 WebSocket 서버를 통한 종단간 암호화 세션을 사용합니다.
- 라이선스는 **AGPL-3.0**입니다. `api`는 Apache-2.0, 이미지와 문서는 CC-BY-SA-4.0입니다.

### 주목 이유
현재 **star 2,124개**입니다. OneNote나 Notability 같은 상용 노트 앱의 대안으로 프라이버시와 데이터 소유권을 중시하는 흐름이 커지면서 관심을 받는 것으로 보입니다. 구독 없는 로컬 우선 방식과 무한 캔버스, 크로스플랫폼 지원이 강점입니다. README는 v2 문서를 안내하고 있어 활발히 발전 중인 프로젝트로 보입니다.

### 실용성 평가
앱 설치형 배포(다운로드 페이지)와 웹 버전이 있어 바로 써볼 수 있고, 문서와 커뮤니티(Matrix, Discord)와 Crowdin 번역도 갖춰져 있습니다. 다만 협업 기능은 아직 실험적이고, 웹 앱은 Chromium 계열 브라우저를 권장합니다. 코드를 수정해 서비스로 배포할 때는 AGPL-3.0의 소스 공개 의무를 확인해야 합니다. 개인 노트와 필기 용도로는 성숙도가 충분해 보입니다.

---

## 2. [carapace-sh/carapace-bin](https://github.com/carapace-sh/carapace-bin)

> A multi-shell completion binary.

- **Stars**: 2,026
- **Language**: Go
- **Topics**: bash, carapace, cli, completion, elvish, fish, ion, nushell, oil, powershell, productivity, shell, tcsh, terminal, xonsh, xontrib, zsh
- **License**: MIT

### 한줄 요약
carapace-bin은 Go로 작성된 멀티 셸 자동완성 바이너리로, 수많은 CLI 명령어의 인자 자동완성을 Bash, Zsh, Fish, Nushell 등 여러 셸에서 동일하게 제공합니다.

### 주요 기능
- **멀티 셸 지원**: Bash, Elvish, Fish, Nushell, Oil, PowerShell, Xonsh, Zsh를 지원합니다. Cmd와 Tcsh는 experimental입니다.
- **다양한 completer 제공**: 여러 CLI 도구의 자동완성을 [공식 completers 목록](https://carapace-sh.github.io/carapace-bin/completers.html)으로 관리합니다.
- **통합된 단일 바이너리**: 셸마다 별도 스크립트를 유지하지 않고 하나의 바이너리로 완성 결과를 생성합니다.
- **Macros·Spec 지원**: YAML 기반 spec과 macros로 직접 completer를 정의하고 확장할 수 있습니다.
- **패키지 배포**: Repology에 등록되어 여러 패키지 매니저로 설치할 수 있습니다.

### 사용 시나리오
- Zsh에서 Fish나 Nushell로 셸을 옮긴 뒤에도 같은 자동완성 경험을 유지하고 싶을 때
- 여러 셸을 병행하는 개발자가 `git`, `docker` 같은 명령의 완성 규칙을 한 곳에서 관리하고 싶을 때
- 사내 CLI 도구에 대해 spec 기반으로 자동완성을 만들어 팀에 배포할 때
- Windows(PowerShell)와 Linux/macOS 환경을 함께 쓰는 개발 환경을 구성할 때

### 기술 스택
- **언어**: Go (라이선스 MIT)
- **핵심 라이브러리**: 자매 프로젝트인 `carapace` 라이브러리(Cobra 기반 completion 프레임워크)를 사용합니다. 이 점은 README에 직접 명시되어 있지 않아 일반적 맥락에서의 추정입니다.
- **구조**: 셸별 초기화 스크립트가 바이너리를 호출하고, 바이너리가 공통 형식의 완성 결과를 각 셸 형식으로 변환합니다.
- **문서**: GitBook 기반 문서 사이트와 pkg.go.dev의 `pkg/actions` API 문서를 제공합니다.

### 주목 이유
현재 star는 2026개입니다. Nushell, Elvish, Xonsh 같은 차세대 셸이 늘면서 셸 종속적이지 않은 자동완성 수요가 커지고 있습니다. 토픽에 productivity, terminal, cli가 있어 개발자 생산성 도구 흐름과도 맞닿아 있습니다. 다만 이번 주에 특별히 급등한 구체적 원인은 README만으로는 확인되지 않습니다.

### 실용성 평가
- **성숙도**: 문서, 패키징 현황(Repology), FAQ 토론 등이 갖춰져 있어 즉시 도입할 수 있는 수준으로 보입니다.
- **주의점**: Cmd와 Tcsh는 experimental이라 안정성을 보장하기 어렵습니다. completer별 품질은 편차가 있을 수 있습니다.
- **권장 대상**: 여러 셸을 쓰거나 비주류 셸 사용자에게 특히 유용합니다. 설치 후 Setup 문서의 셸별 설정만 추가하면 됩니다.

---

## 3. [open-saas-directory/awesome-native-macosx-apps](https://github.com/open-saas-directory/awesome-native-macosx-apps)

> Discover the best mac apps: fast, lightweight Mac apps for productivity, developer tools, and everyday utilities.

- **Stars**: 1,708
- **Language**: Shell
- **Topics**: awesome-list, awesome-mac, awesome-macos, desktop-apps, mac-apps, macos, macos-app, macos-apps, menu-bar-apps, native-apps, open-source, productivity
- **License**: MIT

### 한줄 요약
`open-saas-directory/awesome-native-macosx-apps`는 Swift, SwiftUI, AppKit으로 만든 네이티브 macOS 앱만 엄선해 31개 카테고리로 정리한 awesome 리스트입니다. Electron 앱과 웹 래퍼는 등재 대상이 아닙니다.

### 주요 기능
- AI Tools, 개발자 도구, 클립보드, 메뉴바, 윈도우 관리 등 31개 카테고리로 앱을 분류합니다.
- 각 앱에 `Free`, `Paid`, `Freemium`, `Subscription`, `Open Source`, `EU` 태그를 붙여 가격과 라이선스를 바로 확인할 수 있습니다.
- "New to Mac? Start Here" 섹션이 Rectangle, Maccy, IINA, Mole, iTerm2, TinyCast 6개를 필수 앱으로 추천합니다.
- 유료 플랜(MacNative Pro) 스폰서 앱을 Spotlight 섹션에 노출합니다. 이때도 네이티브 앱만 허용합니다.
- 뉴스레터와 macnative.io 디렉터리 사이트, 앱 제출 페이지로 연결됩니다.

### 사용 시나리오
- 새 Mac을 세팅할 때 필수 앱을 빠르게 고르는 용도로 쓸 수 있습니다.
- Maccy, Stats, Rectangle처럼 가볍고 오픈소스인 앱을 찾는 개발자에게 맞습니다.
- Electron 앱의 메모리 사용량이 부담스러워 네이티브 대안을 찾을 때 유용합니다.
- 앱 개발자는 자신의 앱을 등재하는 홍보 채널로 활용할 수 있습니다.

### 기술 스택
- 코드 프로젝트가 아니라 Markdown 기반의 큐레이션 문서입니다. GitHub가 감지한 언어가 Shell이어서, 보조 스크립트가 있는 것으로 보입니다.
- README는 HTML `<table>`과 아이콘 이미지(`resources/icons/`)로 구성됩니다.
- 라이선스는 MIT이고, 토픽은 awesome-list, macos, menu-bar-apps 등입니다.
- 등재 앱의 기술은 Swift, SwiftUI, AppKit, Objective-C입니다.

### 주목 이유
- Star는 1,708개이고, 2026년 기준 "Best Mac Apps"로 갱신되고 있습니다.
- Electron 피로감과 경량 네이티브 앱 선호 흐름을 반영합니다.
- Headroom(Claude Code 사용량 표시)과 Vibedock(MCP 서버 관리) 같은 AI 코딩 도구 관련 메뉴바 앱도 등재되어 있습니다.
- OpenQuack처럼 로컬 WhisperKit을 쓰는 앱도 있어, 온디바이스 AI 트렌드와 맞닿아 있습니다.

### 실용성 평가
- 읽기만 하면 되므로 바로 쓸 수 있고, 설치할 것도 없습니다.
- 큐레이션 품질은 좋은 편입니다. 다만 스폰서 슬롯이 있어 광고성 노출이 섞여 있을 수 있습니다.
- 완성도는 아직 고르지 않습니다. AI Tools 카테고리는 비어 있고, 카테고리 간 중복 등재(Holeberry, Itsycal 등)가 있으며, README 일부 표가 잘려 있습니다.
- 네이티브 여부는 자기 신고에 의존하므로, 설치 전에 직접 확인하는 편이 안전합니다.

---

## 4. [chocoford/ExcalidrawZ](https://github.com/chocoford/ExcalidrawZ)

> Excalidraw app for mac. Powered by pure SwiftUI.

- **Stars**: 1,983
- **Language**: Swift
- **Topics**: drawing, ios, macos, productivity, swiftui
- **License**: MIT

### 한줄 요약
ExcalidrawZ는 Excalidraw 캔버스를 그대로 유지하면서 파일 관리, iCloud 동기화, AI 어시스턴트, MCP 연동을 더한 macOS·iPadOS·iOS용 네이티브 SwiftUI 클라이언트입니다.

### 주요 기능
- **네이티브 파일 관리**: 그룹, 정렬, 로컬 폴더, 외부 파일을 지원합니다. `.excalidraw`, `.excalidraw.png`, `.excalidraw.svg`를 직접 편집하고, iCloud로 기기 간 동기화하며, 파일 히스토리 체크포인트로 이전 버전을 복원합니다.
- **AI 드로잉 어시스턴트**: 캔버스를 읽고, 생성하고, 수정합니다. 적용 전에 proposal 미리보기를 제공하고, 파일별로 AI 공개 여부를 제어합니다.
- **MCP 서버**: 앱이 HTTP 엔드포인트로 MCP 서버 역할을 합니다. Basic 모드는 `excalidraw-mcp` 워크플로를, Optimized 모드는 현재 파일 편집, 히스토리, 내보내기, 수학 도구 등 더 깊은 통합을 제공합니다.
- **수학·다이어그램 도구**: LaTeX 수식, 함수 그래프, 수학 템플릿을 지원하며, PDF 가져오기와 Mermaid 변환도 가능합니다.
- **잠금·보안·내보내기**: 로컬 인증으로 파일을 잠그고, 잠긴 파일과 체크포인트를 암호화하며 Recovery Key를 제공합니다. 이미지, PDF, 편집 가능한 파일로 내보낼 수 있습니다.

### 사용 시나리오
Mac, iPad, iPhone에서 Apple Pencil로 다이어그램과 노트를 그리고 iCloud로 이어서 작업할 수 있습니다. Claude 같은 MCP 클라이언트와 연결해 아키텍처 다이어그램을 자동 생성하거나, 수식이 필요한 학습 노트와 기술 문서를 만들 때도 유용합니다. 민감한 설계도는 잠금 기능으로 AI와 타인에게서 보호할 수 있습니다.

### 기술 스택
- 언어는 **Swift**이고 UI는 순수 **SwiftUI**입니다.
- Excalidraw 코어는 포크한 오픈소스 버전(`ExcalidrawZ-core`)을 웹 캔버스로 내장합니다.
- iCloud(CloudKit), App Group, QuickLook 확장을 사용하고, OneDrive와 Google Drive는 선택적으로 연동합니다.
- 설정은 `Config/Overrides.xcconfig`와 `Secrets.plist`로 분리하며, 라이선스는 MIT입니다.

### 주목 이유
Star는 약 1,983개입니다. 이번 주에 AI 어시스턴트와 MCP 통합이 주목받는 것으로 보입니다. 에이전트가 직접 그림을 읽고 편집하는 흐름이 확산되는 추세와 맞물려, 단순한 클라이언트를 넘어 AI 협업용 캔버스로 진화하고 있습니다. 다만 README에는 구체적인 주간 star 증가 수치가 없어 이 부분은 추정입니다.

### 실용성 평가
App Store 버전과 `.dmg` 릴리스가 있어 바로 설치해 쓸 수 있고, 기능 범위도 넓어 성숙도는 높은 편입니다. 다만 빌드하려면 Apple Developer Team ID, iCloud 컨테이너, `Secrets.plist`(`COLLAB_URL`)를 직접 설정해야 합니다. 협업 기능은 별도로 배포한 Excalidraw 웹 클라이언트가 필요하고, Apple 플랫폼에서만 쓸 수 있습니다. AI 기능의 구체적인 모델과 비용 구조는 README에 명시되어 있지 않습니다.

---

## 5. [kubewall/kubewall](https://github.com/kubewall/kubewall)

> kubewall - Kubernetes Dashboard for Multi-Cluster Management Real-Time, Self-Hosted, Single Binary, AI-powered. Manage, monitor & debug K8s clusters in your browser, no cloud, no agents.

- **Stars**: 1,950
- **Language**: TypeScript
- **Topics**: cloud-native, dashboard, developer-tools, devops, golang, k8s, k8s-dashboard, kubectl, kubernetes, kubernetes-dashboard, kubernetes-debugging, kubernetes-helper, kubernetes-monitoring, kubernetes-troubleshooting, kubernetes-ui, lmstudio, ollama, orchestration, productivity
- **License**: Apache-2.0

### 한줄 요약
**kubewall**은 단일 바이너리로 실행되는 오픈소스 Kubernetes 대시보드로, 여러 클러스터를 브라우저에서 실시간으로 관리하고 AI로 문제를 진단합니다. (Apache-2.0, ★1,950)

### 주요 기능
- **멀티 클러스터 관리**: 개수 제한 없이 여러 클러스터를 하나의 UI에서 제어합니다.
- **AI 통합**: OpenAI, Claude 4, Gemini, DeepSeek, OpenRouter, Ollama, Qwen, LMStudio를 연동해 트러블슈팅과 설정 최적화를 지원합니다.
- **실시간 모니터링**: Pod, Service, 메트릭을 SSE 기반으로 자동 갱신하며, 여러 Pod와 컨테이너의 로그를 집계해 스트리밍합니다.
- **원클릭 운영**: Port Forwarding, 스케일링, rollout restart, manifest 적용을 지원하고, namespace, label, image, node 검색과 필터를 제공합니다.

### 사용 시나리오
- 여러 환경(dev, staging, prod)의 클러스터를 `kubectl` context 전환 없이 한 화면에서 점검할 때 쓸 수 있습니다.
- 장애가 났을 때 멀티 레플리카 로그를 모아 보고, AI에게 원인 분석을 요청할 수 있습니다.
- 폐쇄망이나 온프레미스처럼 클라우드 의존이 불가능한 환경에서, Ollama나 LMStudio 같은 로컬 LLM과 함께 쓸 수 있습니다.
- 로컬 `~/.kube` 설정으로 바로 실행하거나, Helm으로 클러스터 내부에 배포할 수 있습니다.

### 기술 스택
- 백엔드는 Go(topics의 golang), 프론트엔드는 TypeScript입니다.
- 프론트엔드가 바이너리에 내장된 단일 바이너리 구조이며, 별도 에이전트나 클라우드 없이 동작합니다.
- 설치는 Docker, Helm(OCI 차트, 포트 8443과 자체 서명 인증서), Homebrew, Snap, Winget, Scoop, AUR을 지원합니다.
- 기본 리슨 주소는 `127.0.0.1:7080`입니다. `--listen`, `--certFile`, `--keyFile`, `--k8s-client-qps`(100), `--k8s-client-burst`(200) 플래그를 제공합니다.

### 주목 이유
Kubernetes 운영에 AI를 접목하는 흐름과, 프라이버시를 지키는 self-hosted 도구 수요가 맞물려 있습니다. 로컬 LLM(Ollama, LMStudio)을 지원하고, 설치가 가벼우며(단일 바이너리, 설정 불필요), 무거운 대시보드의 대안이라는 점이 star 증가로 이어진 것으로 보입니다.

### 실용성 평가
- 패키지 매니저가 다양하고 설정이 필요 없어 바로 써 볼 수 있습니다.
- 사용 가능한 AI 모델이 다양해 선택지가 넓습니다.
- 다만 프로젝트가 비교적 젊고 개발자가 2명이라 장기 유지보수 리스크가 있습니다.
- 원격 노출 시에는 HTTPS를 반드시 사용해야 합니다. HTTP/1.1에서는 SSE 연결 수 제한이 있기 때문입니다.
- 외부 AI API를 쓰면 클러스터 정보가 외부로 전송될 수 있으므로, 민감한 환경에서는 로컬 LLM을 권장합니다.
- 인증과 RBAC 관련 세부 사항은 README에 명시되어 있지 않아, 운영 환경 도입 전에 확인이 필요합니다.

---
