# Weekly OSS Radar - 2026-11-20

> Auto-generated on 2026-11-20 05:02 KST

---

## 1. [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE)

> There can be more than Notion and Miro. AFFiNE(pronounced [ə‘fain]) is a next-gen knowledge base that brings planning, sorting and creating all together. Privacy first, open-source, customizable and ready to use. 

- **Stars**: 75,047
- **Language**: TypeScript
- **Topics**: app, crdt, editor, electron, knowledge-base, markdown, miro, notes, notion, notion-alternative, rust, rust-lang, rust-language, table, tableview, whiteboard, wiki, workspace
- **License**: NOASSERTION

### 한줄 요약
AFFiNE은 문서(Docs), 화이트보드(Edgeless 캔버스), 테이블(데이터베이스)을 하나로 합친 프라이버시 중심의 오픈소스 지식 베이스로, Notion과 Miro를 대체하는 것을 목표로 합니다.

### 주요 기능
- **Docs + 캔버스 통합**: 리치 텍스트, 스티커 노트, 웹페이지 임베드, 멀티뷰 데이터베이스, 도형, 슬라이드를 무한 캔버스 위에 자유롭게 배치합니다.
- **멀티모달 AI**: 개요를 슬라이드로 바꾸거나, 글을 마인드맵으로 요약하거나, 작업 백로그를 정리하고, 프롬프트 하나로 프로토타입 앱을 만들어 줍니다.
- **Local-first & 실시간 협업**: 데이터는 로컬 디스크에 보관하면서 웹과 크로스 플랫폼 클라이언트 간 실시간 동기화와 협업을 지원합니다.
- **셀프호스팅**: Docker로 직접 배포할 수 있고, Render와 Sealos 원클릭 배포도 제공합니다.
- **템플릿**: 플래너, 레슨 플랜, Cornell Notes 등 사전 제작 템플릿을 제공합니다.

### 사용 시나리오
개인 노트와 위키 관리, 팀 지식 베이스 구축, 브레인스토밍과 마인드맵, 발표 자료 제작, 학습 계획과 프로젝트 플래닝에 쓸 수 있습니다. 데이터 주권이 중요한 팀이 Notion 대신 자체 서버에 구축하는 경우에도 적합합니다.

### 기술 스택
- **언어**: TypeScript가 주력이고 Rust를 함께 사용합니다.
- **핵심 구성요소**: BlockSuite(에디터), y-octo(Rust 기반 YJS CRDT 구현), OctoBase(Rust 데이터 엔진), Yjs.
- **프레임워크**: React, Jotai, Electron(데스크톱), napi-rs(Rust 애드온), Vite.
- **구조**: CRDT 기반 local-first 아키텍처이며, 웹, 데스크톱, 서버 클라이언트를 함께 구성합니다.

### 주목 이유
Star가 **75,047개**에 이릅니다. Notion 대안과 local-first 흐름, 그리고 AI 워크스페이스 경쟁이 맞물리며 꾸준히 주목받고 있습니다. 문서와 화이트보드를 합친 접근과 AI 기능 강화가 트렌드에 부합합니다. Product Hunt에도 등재되어 있습니다.

### 실용성 평가
- 웹 라이브 데모와 데스크톱 앱이 제공되어 바로 써 볼 수 있고, 성숙도도 높은 편입니다.
- **주의점**: 라이선스가 `NOASSERTION`으로 표시됩니다. README는 Community Edition이 MIT라고 하지만 Enterprise Edition(SSO, 감사 등)은 별도 상용이라 `LICENSE`를 직접 확인해야 합니다.
- 일부 AI 기능은 유료 플랜일 수 있습니다.
- 플러그인과 서드파티 블록은 아직 "coming soon" 단계입니다.
- 기여하려면 CLA 서명이 필요합니다.

---

## 2. [nginx/nginx](https://github.com/nginx/nginx)

> The official NGINX Open Source repository.

- **Stars**: 32,289
- **Language**: C
- **Topics**: content-cache, http, http2, http3, https, load-balancer, mail-proxy-server, nginx, quic, reverse-proxy, security, tcp-proxy-server, tls, udp-proxy-server, web-server
- **License**: BSD-2-Clause

### 한줄 요약
NGINX는 웹 서버, 로드 밸런서, 리버스 프록시, API 게이트웨이, 콘텐츠 캐시로 쓰이는 고성능 오픈소스 소프트웨어이며, 이 저장소는 공식 오픈소스 저장소입니다.

### 주요 기능
- **웹 서버와 리버스 프록시**: HTTP/HTTPS, HTTP/2, HTTP/3(QUIC)를 지원합니다.
- **로드 밸런싱**: HTTP뿐 아니라 TCP·UDP 프록시와 메일 프록시도 지원합니다.
- **콘텐츠 캐싱**: CDN 엣지 서버처럼 사용할 수 있습니다.
- **보안 기능**: TLS 종단 처리와 `limit_req` 기반 rate limiting을 제공합니다.
- **모듈 구조**: 정적·동적 모듈을 지원합니다. 동적 모듈은 1.9.11 버전부터 지원하며, JavaScript 확장 모듈인 njs도 있습니다.

### 사용 시나리오
- 정적 파일 서빙과 웹 애플리케이션 앞단의 리버스 프록시로 씁니다.
- 여러 백엔드 서버에 트래픽을 분산하는 로드 밸런서로 씁니다.
- API 게이트웨이에서 요청 제한과 TLS 인증서 적용에 씁니다.
- 이미지나 정적 자원을 캐싱하는 엣지 캐시 서버로 씁니다.

### 기술 스택
- 언어는 **C**이고, 라이선스는 **BSD-2-Clause**입니다.
- master 프로세스 1개와 여러 worker 프로세스로 구성된 멀티 프로세스 구조입니다. worker 수는 CPU 코어 수에 맞춰 자동 조정할 수 있습니다.
- 프로세스끼리는 공유 메모리 zone으로 데이터를 동기화합니다.
- 설정은 텍스트 기반 directive로 하며, 빌드는 `auto/configure`와 `make`로 합니다.
- 주요 의존성은 PCRE, zlib, OpenSSL입니다.

### 주목 이유
- 이번 주에 갑자기 뜬 신규 프로젝트는 아니고, 이미 **32,289 stars**를 받은 검증된 인프라 프로젝트입니다. 제공된 README만으로는 이번 주 주목받은 구체적 계기를 알 수 없습니다.
- 토픽에 http3, quic이 포함되어 있어 차세대 프로토콜 지원이 관심 요인일 수 있습니다. 이는 토픽에 근거한 추정입니다.
- README가 입문자용으로 정리되어 있고, 프로젝트 상태 배지는 Active로 표시되어 있습니다.

### 실용성 평가
- 바로 쓸 수 있는 성숙한 프로젝트입니다. 공식 패키지 저장소로 설치하고 업그레이드할 수 있습니다.
- stable 브랜치와 mainline 브랜치 중 용도에 맞게 선택해야 합니다. stable은 치명적 수정만 백포트하고, mainline에는 최신 기능이 들어옵니다.
- 배포판 기본 패키지보다 공식 패키지를 쓰라고 권장합니다.
- Windows 버전은 **Proof-of-Concept** 단계여서 개발·테스트 용도로만 써야 합니다.
- 엔터프라이즈 지원은 F5의 유료 제품으로 제공됩니다.

---

## 3. [pixel-agents-hq/pixel-agents](https://github.com/pixel-agents-hq/pixel-agents)

> A playful way to manage your AI workforce

- **Stars**: 10,297
- **Language**: TypeScript
- **Topics**: ai-agents, claude-code, cli, developer-tools, pixel-art, vscode-extension
- **License**: MIT

### 한줄 요약
Pixel Agents는 터미널에서 실행 중인 AI 코딩 에이전트(현재 Claude Code)를 작은 픽셀아트 사무실 속 애니메이션 캐릭터로 시각화하고, 그 사무실에서 에이전트를 직접 실행·관리할 수 있게 해 주는 MIT 라이선스 오픈소스(★10,297, TypeScript)입니다.

### 주요 기능
- **에이전트당 캐릭터 1개**: 파일 편집 중에는 타이핑하고 검색 중에는 읽는 식으로 실제 작업에 맞춰 움직입니다. 서브 에이전트와 팀원도 별도 캐릭터로 표시됩니다.
- **알림**: 입력이나 권한이 필요할 때, 또는 턴이 끝났을 때 말풍선과 선택적 효과음으로 알려 줍니다.
- **사무실 레이아웃 에디터**: 바닥, 벽, 가구, 이름 붙은 Area를 꾸밀 수 있고 JSON으로 내보내거나 가져올 수 있습니다.
- **캐릭터 커스터마이징**: 옷장, 색상 선택기, 픽셀 에디터를 제공합니다.
- **사용량·컨텍스트 바와 최근 대화 재개**: 플랜 한도와 에이전트별 남은 컨텍스트를 보여 주며, 과거 세션을 한 번 클릭으로 이어서 실행합니다.

### 사용 시나리오
여러 Claude Code 세션을 동시에 돌릴 때 어떤 에이전트가 대기 중이거나 막혀 있는지 한눈에 파악하는 용도입니다. tmux나 원격 환경에서는 `npx pixel-agents`로 브라우저에서 사용할 수 있습니다. Tailscale을 연결하면 휴대폰에서도 접속해 에이전트 상태를 확인하고 터미널을 조작할 수 있습니다. 프로젝트별로 사무실과 Directory를 나눠 쓰는 것도 가능합니다.

### 기술 스택
- TypeScript 기반이며, 하나의 코드베이스에서 VS Code 확장(1.105.0 이상)과 독립 실행 CLI(Node.js 20 이상)를 모두 빌드합니다.
- 감지 방식은 두 가지입니다. 기본값인 **Hooks 모드**는 `SessionStart`, `PreToolUse`, `PermissionRequest`, `Stop` 같은 Claude 이벤트를 인증된 채널로 받습니다. 대체 수단인 **Heuristic 모드**는 `~/.claude/projects/`의 JSONL 트랜스크립트를 분석합니다.
- 웹 UI는 webview 기반이고 브라우저용 내장 터미널을 포함합니다. 절차적 8비트 음악 기능(Office radio)도 있습니다.

### 주목 이유
AI 에이전트를 병렬로 운영하는 "에이전트 오케스트레이션" 수요가 커지면서, 관리 작업을 게임처럼 즐겁게 만드는 접근이 눈길을 끌고 있습니다. VS Code Marketplace, Open VSX, npm에 모두 배포돼 접근성이 높습니다. 로드맵에는 점수 시스템, 에이전트 간 작업 인계, 보드 기반 작업 할당이 있습니다. Codex, Gemini, Cursor 등 다른 CLI 지원도 계획돼 있습니다.

### 실용성 평가
설치가 `npx pixel-agents` 한 줄로 끝나고 Windows, Linux, macOS를 지원하므로 바로 써 볼 수 있습니다. 다만 현재는 Claude Code만 지원하고, 다른 에이전트 지원은 아직 로드맵 단계입니다. 사용량 바를 켜면 `~/.claude/settings.json`의 `statusLine`을 감싸서 수정하므로 주의해야 합니다. 출력되는 URL의 `?token=`은 에이전트 실행과 편집 권한을 주는 비밀값이라 노출하면 안 됩니다. Skip Permissions 옵션은 보안 위험이 있습니다. 생산성 향상보다는 가시성과 재미를 주는 도구로 보는 편이 맞습니다.

---

## 4. [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)

> The open-source agent for CI/CD reliability.

- **Stars**: 13,046
- **Language**: Python
- **Topics**: alerting, ci-cd, cli, datadog, devops, gitlab-ci, grafana, incident-management, llm, observability, ollama, remediation, root-cause-analysis, site-reliability-engineering, slack
- **License**: Apache-2.0

### 한줄 요약
Tracer-Cloud/opensre는 실패한 CI 실행을 읽고 원인을 추적해 수정안을 PR 브랜치에 푸시해 주는 오픈소스 CI/CD 신뢰성 에이전트(CLI)입니다. 자체 호스팅과 사용자 모델 선택을 지원합니다.

### 주요 기능
- **자동 장애 조사**: CI가 실패하면 로그, 최근 커밋·배포, 관련 로그·메트릭·트레이스를 수집합니다. 이후 tool-calling 루프로 가설을 검증합니다.
- **원인 분류와 수정**: CI 자체 원인과 코드 원인을 구분하고, 수정 사항을 PR 브랜치에 푸시해 리뷰를 받습니다.
- **60개 이상 통합**: Datadog, Grafana, CloudWatch, Kubernetes, GitHub/GitLab/Jenkins, PagerDuty 등과 연동합니다. 결과는 Slack, PagerDuty, Telegram으로 전달합니다.
- **다양한 사용 방식**: 대화형 셸(REPL), 헤드리스 CLI(`opensre ask "..."`), Python API(`start_embedded_session`)를 제공합니다.
- **CI 비용 가시화**: 실패율, 손실된 개발자 시간, `main` 브랜치가 red로 유지된 시간을 보여 줍니다.

### 사용 시나리오
- 빌드가 깨졌을 때 재실행만 반복하지 않고 근본 원인을 빠르게 파악하고 싶을 때
- 플래키 테스트가 쌓여 `main`이 계속 red인 팀의 CI 신뢰도를 분석할 때
- 온콜 알림 시 시니어 엔지니어 없이도 같은 수준의 1차 분석을 받고 싶을 때
- 사내 Python 서비스나 자동화에 장애 분석 에이전트를 내장할 때

### 기술 스택
- 언어: Python (Apache-2.0)
- LLM: Anthropic, OpenAI, Ollama, Gemini, Bedrock, OpenRouter 등을 선택할 수 있습니다.
- 배포: Docker 컨테이너(Railway/ECS/Vercel), AWS EC2 AMI + systemd, 관리형 게이트웨이를 지원합니다.
- 특징: 외부 LLM 호출 전 민감 식별자를 마스킹할 수 있습니다. MCP를 지원하고, `tests/e2e`에 실환경 기반 e2e 테스트가 있습니다.

### 주목 이유
GitHub star는 13,046개입니다. AI가 코드를 점점 더 많이 쓰면서 빌드 실패 수습이 병목이 되고 있고, 이 프로젝트는 그 문제를 겨냥합니다. 기존 "AI SRE"가 주로 SaaS 형태인 데 비해, 자체 호스팅과 자체 모델 사용이 가능한 오픈소스라는 점이 강점입니다. Trendshift에도 등재됐고 Greptile이 후원합니다.

### 실용성 평가
설치는 `curl` 한 줄로 간단하고 통합 범위도 넓습니다. 다만 현재 **Public Alpha**라서 API와 통합이 바뀔 수 있고, 운영 환경에 바로 적용하기에는 안정성 검증이 필요합니다. 첫 실행 시 로그인과 호스티드 모델 활성화 절차가 있으며, 텔레메트리(제품 분석, Sentry)가 기본 활성(opt-out)입니다. 끄려면 `OPENSRE_NO_TELEMETRY=1`을 설정하세요. 자동 푸시 기능은 반드시 리뷰 후 병합하는 방식으로 운영하길 권합니다. 먼저 비핵심 레포에서 시험해 보는 것이 좋습니다.

---

## 5. [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3)

> The only downloader you need. 下载器的集大成者。

- **Stars**: 12,557
- **Language**: Python
- **Topics**: async, asyncio, bittorent, bt, cross-platform, download-manager, downloader, fluent-design, ftp, http3, magnet, pyqt, pyside6, python, qt, quic, react, software, streaming
- **License**: GPL-3.0

### 한줄 요약
Ghost-Downloader-3은 HTTP, BT, FTP, M3U8 등 거의 모든 프로토콜을 하나로 처리하는 Python/PySide6 기반 크로스플랫폼 다운로드 매니저입니다. GitHub star는 12,557개이고 라이선스는 GPL-3.0입니다.

### 주요 기능
- **다중 프로토콜 지원**: `HTTP`, `Magnet/BT`, `FTP`, `M3U8`, `MPEG-DASH`, `eD2k`를 지원합니다. `YouTube`와 `Bilibili`는 구간 선택, 화질 선택, 자막, 재생목록을 지원하고, `GitHub`와 `HuggingFace`는 미러 가속을 지원합니다.
- **빠른 다운로드**: 파일 병합이 필요 없는 스마트 청킹을 사용하고 대역폭을 자동 감지합니다. 실제 브라우저의 TLS fingerprint를 흉내 내 안티봇 검사를 피합니다.
- **브라우저 확장 연동**: 영상 다운로드 버튼, 페이지 내 미디어 스니핑, 인증 상태 승계를 지원합니다.
- **CLI와 RPC**: `ghd` 명령(`probe`, `add`, `tasks`, `wait` 등)과 `aria2` 호환 RPC API를 제공합니다. 다운로드 중에도 URL, 헤더, 프록시를 바꿀 수 있습니다.
- **플랫폼**: Windows 10+, macOS 13+, Linux(glibc 2.35+), Android 9+를 지원합니다. Android에서는 라이브 M3U8 녹화와 백그라운드 다운로드가 가능합니다.

### 사용 시나리오
- 느리거나 불안정한 네트워크에서 대용량 파일을 받을 때 유용합니다.
- 영상 사이트의 스트림이나 재생목록을 화질을 골라 저장할 때 쓸 수 있습니다.
- 토렌트에서 필요한 파일만 골라 받는 CLI 자동화(`ghd add --select 0,3`)에 적합합니다.
- 기존 aria2 연동 도구를 대체하는 용도로도 쓸 수 있습니다.

### 기술 스택
- **언어/UI**: Python, PySide6, PyQt-Fluent-Widgets(Fluent Design)
- **비동기**: asyncio, uvloop(Windows는 winloop)
- **다운로드 엔진**: libtorrent, yt-dlp, N_m3u8DL-RE, FFmpeg, aioftp, Kelpie(eD2k)
- **네트워크**: wreq(TLS fingerprint 에뮬레이션), QuickJS-NG
- **빌드**: Nuitka로 컴파일합니다.
- **구조**: Feature Packs 플러그인 구조를 갖추고 있습니다.

### 주목 이유
"하나의 다운로더로 모든 것을"이라는 포지셔닝이 눈에 띕니다. Trendshift에 오르며 관심이 커졌고, 최근에는 Android 지원, CLI, 브라우저 확장, 플러그인 생태계까지 빠르게 확장했습니다. 중국어권 커뮤니티를 중심으로 활발하며, Crowdin으로 다국어 번역을 진행합니다.

### 실용성 평가
설치형 바이너리를 4개 플랫폼용으로 배포하고 문서도 갖춰, 일반 사용자가 바로 쓸 수 있는 성숙도입니다. 다만 몇 가지 주의할 점이 있습니다.
- 플러그인 API는 아직 공개 전이고 안정화 중입니다.
- Qt 6.6+는 AVX 없는 CPU를 지원하지 않습니다.
- GPL-3.0이라 상용 소프트웨어에 포함할 때는 라이선스를 검토해야 합니다.
- 일부 사이트 다운로드는 해당 서비스의 약관과 저작권에 유의해야 합니다.

---
