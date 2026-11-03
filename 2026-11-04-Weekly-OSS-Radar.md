# Weekly OSS Radar - 2026-11-04

> Auto-generated on 2026-11-04 05:03 KST

---

## 1. [floci-io/floci](https://github.com/floci-io/floci)

> Light, fluffy, and always free - The AWS Local Emulator alternative

- **Stars**: 28,596
- **Language**: Java
- **Topics**: aws, aws-emulation, devops, docker, ec2, ecs, localstack, s3, sqs, testcontainers
- **License**: MIT

### 한줄 요약
**Floci**는 계정·인증 토큰·기능 제한 없이 `docker compose up` 한 번으로 AWS 서비스를 로컬에서 에뮬레이션하는 MIT 라이선스 오픈소스로, LocalStack Community의 드롭인 대체재를 표방합니다. (⭐ 28,596 / Java)

### 주요 기능
- **광범위한 AWS 커버리지**: S3, SQS, DynamoDB, Lambda, IAM, Cognito, API Gateway v2 등 100여 개 서비스를 `localhost:4566` 하나로 제공
- **실제 Docker 기반 실행**: Lambda, RDS, ElastiCache, MSK, ECS, EC2, EKS, OpenSearch, CodeBuild 등은 단순 목(mock)이 아닌 실제 컨테이너로 동작
- **저장 모드 선택**: `memory`, `persistent`, `hybrid`, `wal` 4가지
- **멀티 계정 격리**: 12자리 `AWS_ACCESS_KEY_ID`를 계정 ID로 사용
- **Web Console**: `/_floci/ui`에서 사이드카 컨테이너로 리소스 확인

### 사용 시나리오
- AWS 계정 없이 로컬 개발 및 CI 파이프라인에서 통합 테스트 수행
- Terraform, OpenTofu, CDK로 작성한 IaC를 로컬에서 사전 검증
- Testcontainers(Java 1.14.0, Node.js 0.1.0, Python 0.1.1)로 테스트마다 격리된 인스턴스 구동
- 기존 LocalStack 환경에서 이미지만 `floci/floci:latest`로 교체해 마이그레이션

### 기술 스택
- **Java** 기반이며 Quarkus, JAX-RS, Vert.x를 사용하고 네이티브 이미지로 빌드(바이너리 약 40MB)
- Docker API로 하위 서비스 컨테이너를 제어하며, Athena용 DuckDB 사이드카(floci-duck)와 Cedar, GraphQL 사이드카를 사용
- 상태 저장은 `StorageBackend` 추상화 계층이 담당
- 호환성 테스트는 5개 SDK와 3개 IaC 도구에 걸쳐 총 2,576개

### 주목 이유
README에 따르면 LocalStack Community가 2026년 3월에 종료(sunset)되어 인증 토큰이 필수가 되고 보안 업데이트도 동결됐습니다. Floci는 그 대안으로 빠르게 주목받고 있습니다. 공개된 비교 수치는 다음과 같습니다.

| 항목 | Floci | LocalStack |
|---|---|---|
| 시작 시간 | 약 24ms | 약 3.3s |
| 유휴 메모리 | 약 13MiB | 약 143MiB |
| 이미지 크기 | 약 90MB | 약 1.0GB |

Azure, GCP, OCI용 자매 에뮬레이터(floci-az, floci-gcp, floci-oci)로 멀티 클라우드 확장도 진행 중입니다.

### 실용성 평가
- **장점**: 설치가 간단하고 LocalStack 환경변수와 init 스크립트를 자동 변환해 전환 비용이 낮으며, 가볍고 빠릅니다.
- **주의점**:
  - Docker 기반 서비스는 Docker 소켓 마운트가 필요하며, 이는 보안상 권한 이슈가 될 수 있습니다.
  - Bedrock Runtime, Textract 등 일부는 스텁 수준이고, Application Auto Scaling 정책처럼 저장만 되고 동작하지 않는 기능이 있습니다.
  - 성능 수치는 프로젝트 자체 주장이므로 직접 검증이 필요합니다.
  - 스타 수에 비해 프로젝트 이력이 짧아(이전 `hectorvent/floci`에서 이전) 서비스별 성숙도 편차가 있을 수 있습니다.
- **결론**: 개발·테스트용으로는 즉시 도입을 검토할 만하며, 운영 환경 대체용은 아닙니다.

---

## 2. [Usagi-org/ai-goofish-monitor](https://github.com/Usagi-org/ai-goofish-monitor)

> 基于 Playwright 和AI实现的闲鱼多任务实时/定时监控与智能分析系统，配备了功能完善的后台管理UI。帮助用户从闲鱼海量商品中，找到心仪产品。

- **Stars**: 16,310
- **Language**: Python
- **Topics**: ai, ai-assistant, ai-tools, automation, gemini, goofish, open-source, openai, playwright, tool, xian-yu, xianyu, xianyu-bot
- **License**: MIT

### 한줄 요약
Usagi-org/ai-goofish-monitor는 Playwright와 AI(멀티모달 모델)로 중국 중고거래 플랫폼 闲鱼(Goofish/Xianyu)의 상품을 다중 작업으로 실시간·정기 모니터링하고 분석하는 시스템입니다. 웹 관리 UI도 함께 제공합니다.

### 주요 기능
- **Web UI 관리**: 작업, 계정, AI 기준 편집, 실행 로그, 결과 조회를 한 화면에서 처리합니다.
- **AI 기반 분석**: 자연어로 작업을 만들 수 있습니다. 멀티모달 모델이 상품 이미지와 설명을 분석해 추천 여부를 판단합니다.
- **다중 작업 동시 실행**: 작업마다 키워드, 가격, 필터(무료배송, 신규 등록 기간, 시/도·시·구 지역), AI Prompt를 따로 설정합니다.
- **알림 연동**: ntfy.sh, 企业微信, Bark, Telegram, Webhook, Gotify를 지원하고 Cron 스케줄링도 가능합니다.
- **계정·프록시 로테이션**: 다중 계정과 프록시 풀을 돌려 쓰고, 실패 시 재시도합니다.

### 사용 시나리오
원하는 중고 상품(전자기기, 수집품 등)을 조건에 맞게 지속적으로 찾을 때 씁니다. 예를 들어 "특정 가격 이하, 상태 양호, 특정 지역"처럼 조건을 걸어 두면, 새 매물이 올라올 때마다 AI가 판별해 조건에 맞는 것만 메신저로 알려 줍니다. 가격 이력 추적과 시세 파악에도 활용할 수 있습니다.

### 기술 스택
- **백엔드**: Python 3.10+, FastAPI(uvicorn), Playwright(Chromium)
- **프런트엔드**: Node.js 기반 web-ui(Vite)
- **저장소**: SQLite(`data/app.sqlite3`). 기존 `config.json`과 `jsonl` 데이터는 최초 실행 시 자동으로 가져옵니다.
- **AI**: OpenAI 호환 API(이미지 입력을 지원하는 모델 필요)
- **배포**: Docker Compose(Chromium 내장), MIT 라이선스

### 주목 이유
Star가 **16,310개**에 이르는 인기 프로젝트입니다. "AI 에이전트 + 브라우저 자동화"로 실생활 쇼핑을 자동화하는 흐름과 맞아떨어지고, 자연어 작업 생성과 멀티모달 분석이 눈에 띕니다. 작성자도 Claude Code, Gemini, Codex를 활용한 바이브 코딩으로 만들었다고 밝혔고, 중국 개발자 커뮤니티(LinuxDo)에서 활발히 논의됩니다. 최근 SQLite 전환과 UI 개편으로 활발히 유지보수되고 있습니다.

### 실용성 평가
Docker로 `.env`만 채우면 바로 실행할 수 있어 도입 장벽은 낮습니다. 다만 몇 가지 주의가 필요합니다.
- 闲鱼 로그인 상태(cookie)를 직접 추출해 넣어야 하고, 풍控(안티봇) 때문에 계정이 제한될 수 있습니다.
- 이미지 입력을 지원하는 AI 모델의 API 비용이 듭니다.
- 기본 계정이 `admin/admin123`이므로 반드시 바꿔야 합니다.
- 중국 서비스 중심이라 해외 사용자에게는 활용도가 제한적입니다.
- 학습·연구용 고지와 약관 준수 책임이 사용자에게 있습니다.

---

## 3. [nuttyartist/notes](https://github.com/nuttyartist/notes)

> Fast and beautiful note-taking app written in C++. Write down your thoughts.

- **Stars**: 4,263
- **Language**: C++
- **Topics**: c-plus-plus, cross-platform, gui, local-first, markdown, note-managment, note-taker, note-taking, note-taking-app, notes, personal-knowledge-base, productivity, qt, qt5, qt6
- **License**: MPL-2.0

### 한줄 요약
**Notes**는 C++와 Qt로 작성된 크로스플랫폼 오픈소스 노트 앱으로, 빠르고 프라이버시 중심이며 Markdown과 Kanban 보기를 지원합니다. (Stars 4,263, MPL-2.0)

### 주요 기능
- **Markdown 지원**: 키보드에서 손을 떼지 않고 텍스트를 서식화하고, Markdown 작업 목록을 Kanban 보드로 변환합니다.
- **정리 기능**: 중첩 폴더와 태그로 노트를 계층적·범용적으로 분류합니다.
- **Feed View**: 여러 노트를 선택해 에디터에서 연속으로 볼 수 있습니다.
- **테마와 단축키**: Light, Dark, Sepia 테마를 제공합니다. 백그라운드에서 상시 실행되며 전역 단축키(Win+Shift+N, macOS는 Ctrl+N)로 호출합니다.
- **완전한 프라이버시**: 사용자 추적이 전혀 없는 local-first 방식입니다.

### 사용 시나리오
- 클라우드 동기화 없이 로컬에 개인 지식 베이스를 구축하려는 경우
- 빠르게 메모를 남기고 Markdown 체크리스트로 할 일을 Kanban 보드로 관리하는 경우
- Linux, macOS, Windows를 오가며 동일한 UI의 가벼운 네이티브 노트 앱이 필요한 경우
- Electron 기반 앱의 무거움이 부담스러운 개발자

### 기술 스택
- **언어/프레임워크**: C++, Qt5/Qt6 (네이티브 GUI)
- **서드파티 라이브러리**: QMarkdownTextEdit, QSimpleUpdater, QAutostart, Qxt
- **저장소**: 로컬 데이터베이스와 설정 파일(`~/.config/Awesomeness` 등)
- **배포**: Snap, Flatpak 지원, GitHub Actions CI

### 주목 이유
local-first, 프라이버시, 네이티브 성능을 중시하는 흐름 속에서 Electron 기반 노트 앱의 대안으로 관심을 받고 있습니다. 로드맵에 모바일 앱, 임의 폴더 지원, 자체 동기화, 블록 에디터, Qt for WebAssembly 기반 브라우저 버전이 있어 확장 기대감도 큽니다. 다만 이번 주 star 증가량 같은 구체적 트렌드 수치는 제공된 정보에 없습니다.

### 실용성 평가
- **성숙도**: 활발한 커뮤니티(Discord), CI, 다양한 패키징을 갖춰 일상 사용에 충분합니다.
- **라이선스**: Pro 기능(Kanban 내 편집)은 유료 라이선스가 필요합니다. 소스에서 직접 빌드하면 무료로 쓸 수 있습니다.
- **주의점**: 현재는 자체 DB 방식이라 일반 폴더의 .md 파일을 직접 다루지 못하고, 자체 동기화도 아직 없습니다. 키보드 전용 사용성도 개선 중입니다. 다른 기기 간 동기화가 필수라면 Obsidian 같은 대안을 고려해야 합니다.

---

## 4. [eneskirca/nodeterm](https://github.com/eneskirca/nodeterm)

> Node-based terminal manager for AI coding agents — tmux-backed terminals and parallel agent sessions as draggable nodes on an infinite pan/zoom canvas. macOS, Linux, and a browser Server Edition.

- **Stars**: 2,391
- **Language**: TypeScript
- **Topics**: adhd, agent-orchestration, ai-agents, canvas, claude-code, codex, coding-agents, developer-tools, electron, gemini, linux, macos, multiplexer, opencode, parallel-agents, terminal, terminal-emulator, terminal-multiplexer, tmux, workspace-manager
- **License**: NOASSERTION

### 한줄 요약
nodeterm은 tmux 기반 터미널과 AI 코딩 에이전트(Claude Code, Codex, Gemini 등)를 무한 pan/zoom 캔버스 위의 드래그 가능한 노드로 배치해 관리하는 Electron 기반 터미널 매니저입니다. (Stars 2,391, TypeScript)

### 주요 기능
- **노드 기반 캔버스**: 터미널, 에이전트, 스티키 노트, Monaco 에디터, Diff, Web/Video 노드를 공간적으로 배치합니다. 앱이나 머신을 재시작해도 tmux 덕분에 세션이 복원됩니다.
- **에이전트 상태 알림**: 출력 스크래핑 대신 hook 기반으로 RUNNING / NEEDS YOU 배지, 서브에이전트 카드, 컨텍스트 미터, OS 알림을 제공합니다.
- **칸반 보드 전환**: `⌘⇧B`로 캔버스를 칸반으로 바꿉니다. 카드가 곧 실행 중인 세션이며, GitHub Issues 양방향 동기화도 지원합니다.
- **모바일·원격 접속**: QR 한 번으로 iOS/Android 앱과 연동하며, relay를 통한 E2E 암호화를 지원합니다. 브라우저용 Server Edition과 SSH 원격 프로젝트도 제공합니다.
- **로컬 음성 입력**: `⌘⌥`를 누르고 말하면 온디바이스 Whisper가 전사해 프롬프트에 입력합니다.

### 사용 시나리오
- 여러 레포에서 에이전트를 병렬로 돌리며 어느 세션이 입력을 기다리는지 한눈에 파악해야 할 때 씁니다.
- git worktree에 그룹을 연결해 브랜치마다 에이전트를 배정하는 워크플로에 적합합니다.
- 장시간 작업을 Linux 서버의 Server Edition에서 돌리고 브라우저나 휴대폰으로 확인·승인할 수 있습니다.
- 탭이 쌓여 맥락을 잃기 쉬운 ADHD 성향 개발자에게 도움이 됩니다.

### 기술 스택
- **언어/프레임워크**: TypeScript, Electron 42, React(React Flow), xterm, node-pty, Monaco, smart-whisper
- **구조**: `main` / `preload` / `renderer`의 3개 컨텍스트로 나뉩니다. `src/core`는 electron에 의존하지 않는 `CorePlatform` 인터페이스 뒤에 서비스를 둡니다. 덕분에 데스크톱과 WebSocket-RPC 기반 Server Edition이 같은 렌더러를 공유합니다.
- **추상화**: `TerminalTransport`(Local/Remote SSH)를 사용합니다.
- **빌드**: Node 20+(Server Edition은 Node 22), tmux가 필요합니다. macOS 앱은 tmux를 번들합니다.

### 주목 이유
Claude Code, Codex 등 멀티 에이전트 병렬 작업이 일반화되면서 "에이전트 오케스트레이션 UI" 수요가 급증했습니다. 캔버스·칸반·모바일 알림을 하나로 묶었고, Trendshift에 오른 데다 macOS·Linux·Windows(beta)·iOS·Android까지 지원해 빠르게 주목받고 있습니다.

### 실용성 평가
- macOS 12+, Linux(AppImage/deb/rpm)는 바로 쓸 수 있고, Homebrew(`brew install --cask nodeterm`)도 지원합니다. Windows는 beta라 설치 파일이 미서명이고 세션 연속성이 아직 미완성입니다.
- 라이선스가 **BUSL-1.1**(4년 후 MIT 전환)이라 경쟁 서비스 제공은 금지되며, 순수 OSS(OSI 기준)는 아닙니다.
- 개인 프로젝트로, 후원($2,000/월 운영비 언급)에 의존한다는 점과 에이전트 CLI 설정에 hook을 병합하는 점은 유의해야 합니다. 제거 스크립트는 제공됩니다.

---

## 5. [InukaAsith/TwinDesk](https://github.com/InukaAsith/TwinDesk)

>  All your computers and your phone, working as one desk. Screens, apps, files, clipboard, calls, texts, notifications, mouse and keyboard, shared between Mac, Windows, Linux and Android. Free and open source. No account, no cloud, and now no shared network needed.

- **Stars**: 3,230
- **Language**: JavaScript
- **Topics**: android, connect, electron, kde-connect-alternative, kvm, linux, macbook, macos, mouse-sharing, phone-link-alternative, productivity, screen-sharing, synergy-alternative, windows
- **License**: GPL-3.0

### 한줄 요약
TwinDesk는 Mac·Windows·Linux·Android 기기를 하나의 책상처럼 묶어 마우스·키보드, 화면, 앱, 파일, 클립보드, 통화·문자, 카메라를 공유하게 해 주는 무료 오픈소스(GPL-3.0) 크로스 플랫폼 앱입니다. 계정과 클라우드 없이 동작합니다.

### 주요 기능
- **마우스·키보드 공유**: 화면 가장자리를 넘기면 다른 컴퓨터로 포인터가 이동하고, 트랙패드 제스처도 함께 전달됩니다. Scroll Lock으로 커서를 잠글 수 있습니다.
- **확장 디스플레이·원격 앱**: 가상 디스플레이로 화면을 확장하고, 다른 컴퓨터의 앱을 독립 창으로 띄웁니다. H.264 저지연 스트리밍을 씁니다.
- **폰 연동**: Android의 통화·문자·사진·파일을 컴퓨터에서 처리하고, 폰 카메라를 웹캠(TwinDesk Camera)으로, 폰을 리모컨·게임패드로 쓸 수 있습니다.
- **공유 클립보드·파일**: 이미지(최대 10MB)까지 복사·붙여넣기가 되고, 드래그 앤 드롭과 공유 폴더(Samba 등)를 지원합니다.
- **TwinDesk Mesh(베타)**: 모든 기기가 허브 없이 동시에 연결됩니다.

### 사용 시나리오
- Mac과 Windows PC를 나란히 두고 마우스와 키보드 하나로 작업하는 경우
- 남는 노트북이나 Android 태블릿을 보조 모니터로 쓰는 경우
- 책상에서 폰 통화·문자에 답하고, 폰 카메라로 Zoom·Teams 화상회의를 하는 경우
- 공용 Wi-Fi가 기기 간 통신을 막는 카페나 이동 중에 Bluetooth·Wi-Fi Direct로 연결하는 경우

### 기술 스택
- 각 컴퓨터에서 **Electron(JavaScript)** 앱과 네이티브 헬퍼가 짝으로 동작합니다. 헬퍼는 macOS는 Swift, Windows는 C#, Linux는 C로 작성됐습니다.
- Android 앱은 Kotlin과 Jetpack Compose로 만들었고, adb와 scrcpy 서버로 폰을 제어합니다.
- 기기 간 통신은 TLS 세션 하나로 이뤄지며, LAN, USB(adb), Bluetooth LE 중 어느 경로든 같은 방식입니다. 포트는 TCP 47800, UDP 47801입니다.
- 계정, 텔레메트리, 클라우드 릴레이가 없습니다.

### 주목 이유
Stars는 3,230개이고 최신 버전은 v2.4.0입니다. Synergy, KDE Connect, Phone Link를 하나로 합친 대안이라는 점이 주목받는 것으로 보입니다. 2.3에서 카메라, 리모컨·게임패드, 이미지 클립보드가 추가됐고, 2.2에서 Mesh가, 2.1에서 Bluetooth·Wi-Fi Direct가 들어왔습니다. 프라이버시 중심의 로컬 우선 설계도 요즘 흐름과 맞습니다.

### 실용성 평가
macOS(13+), Windows 10/11(x64·ARM64), Linux(.deb, AppImage, Arch, Nix), Android 10+용 바이너리가 모두 배포되어 바로 써 볼 수 있습니다. 다만 아래 점은 주의해야 합니다.
- 앱이 **코드 서명되지 않아** 최초 실행 시 macOS Gatekeeper와 Windows SmartScreen 경고를 수동으로 넘겨야 합니다. Windows 11의 Smart App Control이 켜져 있으면 설치가 차단됩니다.
- Mesh는 베타입니다.
- Android의 화면·앱 창 기능은 무선 디버깅 설정이 필요하고, Xiaomi 기기는 추가 설정이 필요합니다.
- Linux는 일부 기능에 제약이 있습니다. 예를 들어 앱 공유에는 Xorg가 필요합니다.
- 기능 범위가 넓은 만큼 안정성은 직접 검증해 보는 것이 좋습니다.

---
