# Weekly OSS Radar - 2026-06-29

> Auto-generated on 2026-06-29 05:02 KST

---

## 1. [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101)

> Explain complex systems using visuals and simple terms. Help you prepare for system design interviews.

- **Stars**: 84,331
- **Topics**: aws, cloud-computing, coding-interviews, computer-science, interview-questions, software-architecture, software-development, software-engineering, system-design, system-design-interview
- **License**: NOASSERTION

### 한줄 요약
ByteByteGoHq/system-design-101은 복잡한 시스템 설계 개념을 시각 자료와 쉬운 설명으로 정리한 System Design 학습용 오픈소스 지식 저장소입니다.

### 주요 기능
- API, Web Development, Database, Cloud, DevOps, Security 등 시스템 설계 핵심 주제별 가이드 제공
- Netflix, Uber, Airbnb, Figma, Discord 같은 실제 대규모 서비스 아키텍처 사례 정리
- System Design Interview 대비용 로드맵, cheat sheet, trade-off 설명 포함
- HTTP, GraphQL, Kafka, Redis, CDN, Kubernetes, AWS 등 실무 기술 개념을 짧은 글과 다이어그램 중심으로 설명
- ByteByteGo 블로그, YouTube, Newsletter와 연결된 지속 업데이트형 콘텐츠 허브

### 사용 시나리오
시스템 설계 면접을 준비하는 개발자가 핵심 개념을 빠르게 복습할 때 유용합니다. 백엔드·인프라 엔지니어가 API Gateway, Load Balancer, Database Sharding, Caching, Message Queue 같은 주제를 팀 내 스터디 자료로 공유하기에도 적합합니다. 또한 실제 기업 사례를 통해 “왜 이런 아키텍처 선택을 했는가”를 이해하고 싶은 주니어·미드레벨 개발자에게 좋은 입문 자료입니다.

### 기술 스택
일반적인 실행형 소프트웨어가 아니라 Markdown 기반 문서형 레포지토리입니다. 별도 주요 프로그래밍 언어는 표시되지 않았고, GitHub README가 목차 허브 역할을 하며 각 항목은 bytebytego.com의 가이드 페이지로 연결됩니다. 주제는 aws, cloud-computing, software-architecture, system-design, coding-interviews 등으로 태깅되어 있습니다.

### 주목 이유
Stars가 84,331개에 달할 만큼 시스템 설계 학습 분야에서 이미 강한 신뢰를 얻은 레포입니다. 최근 AI 서비스, 대규모 트래픽 처리, Cloud Native, DevOps, 분산 시스템에 대한 관심이 커지면서 “시각적으로 빠르게 이해하는 설계 지식”의 수요가 계속 증가하고 있습니다. 특히 System Design Interview가 글로벌 개발자 채용의 표준 과제로 자리 잡은 점도 인기의 핵심 배경입니다.

### 실용성 평가
즉시 활용성은 높습니다. 설치 없이 README 목차만 따라가도 API 설계, Database, Caching, Cloud, DevOps 등 실무 주제를 폭넓게 훑을 수 있습니다. 다만 라이선스가 NOASSERTION으로 명확하지 않아 콘텐츠를 재배포하거나 상업 교육 자료로 활용할 때는 주의가 필요합니다. 또한 깊이 있는 구현 코드보다는 개념 설명과 사례 요약 중심이므로, 실제 시스템 구축 단계에서는 공식 문서와 구현 예제를 함께 참고하는 것이 좋습니다.

---

## 2. [microsoft/AirSim](https://github.com/microsoft/AirSim)

> Open source simulator for autonomous vehicles built on Unreal Engine / Unity, from Microsoft AI & Research

- **Stars**: 18,272
- **Language**: C++
- **Topics**: ai, airsim, artificial-intelligence, autonomous-quadcoptor, autonomous-vehicles, computer-vision, control-systems, cross-platform, deep-reinforcement-learning, deeplearning, drones, pixhawk, platform-independent, research, self-driving-car, simulator, unreal-engine
- **License**: NOASSERTION

### 한줄 요약
AirSim은 Unreal Engine 기반의 드론·자동차 등 자율주행 시스템을 위한 고충실도 오픈소스 시뮬레이터입니다.

### 주요 기능
- 드론, 자동차 등 자율 이동체의 물리·시각 시뮬레이션 지원
- PX4, ArduPilot과 연동되는 software-in-the-loop 및 PX4 hardware-in-loop 지원
- C++, Python, C#, Java에서 사용할 수 있는 RPC API 제공
- 이미지, depth, disparity, surface normals, object segmentation 등 학습 데이터 수집
- 날씨 효과, 다중 드론, Computer Vision mode, ROS2 wrapper 등 확장 기능 제공

### 사용 시나리오
AirSim은 실제 차량이나 드론을 투입하기 전에 자율주행 알고리즘을 안전하게 검증하려는 연구팀에 적합합니다. 예를 들어 드론 충돌 회피 모델, 자율주행차 인지 알고리즘, reinforcement learning 정책, computer vision 데이터셋 생성 등을 가상 환경에서 반복 실험할 수 있습니다. 시뮬레이터에서 작성한 제어 코드를 실제 companion computer로 옮기는 흐름도 고려되어 있어 transfer learning 연구에도 유용합니다.

### 기술 스택
주요 언어는 C++이며, Unreal Engine plugin 구조로 설계되었습니다. 실험적 Unity plugin도 제공됩니다. 외부 제어는 RPC 기반 API로 노출되며 C++, Python, C#, Java 클라이언트에서 접근할 수 있습니다. 비행 컨트롤러는 PX4와 ArduPilot 연동을 지원하고, 문서에는 Windows, Linux, macOS 빌드 경로가 제공됩니다.

### 주목 이유
microsoft/AirSim은 Stars 18,272개를 보유한 성숙한 자율주행 시뮬레이션 프로젝트입니다. AI, autonomous-vehicles, drones, computer-vision, deep-reinforcement-learning, Unreal Engine 등 현재도 수요가 높은 연구·개발 키워드를 폭넓게 포괄합니다. 특히 실제 장비 없이 고품질 센서 데이터와 물리 환경을 재현할 수 있다는 점에서 자율 시스템 개발 비용과 위험을 줄이는 도구로 계속 주목받습니다.

### 실용성 평가
즉시 실험 가능한 수준의 문서, precompiled binaries, 튜토리얼, API 설명이 갖춰져 있어 연구·프로토타이핑에는 실용성이 높습니다. 다만 Unreal Engine 기반이라 환경 구축과 빌드 비용이 가볍지 않고, 라이선스 정보는 레포 메타데이터상 NOASSERTION으로 표시되지만 README에는 MIT License라고 명시되어 있어 실제 도입 전 LICENSE 파일 확인이 필요합니다. 대규모 제품 적용보다는 연구, 검증, 데이터 생성 용도에 특히 적합합니다.

---

## 3. [usestrix/strix](https://github.com/usestrix/strix)

> Open-source AI hackers to find and fix your app’s vulnerabilities.

- **Stars**: 26,609
- **Language**: Python
- **Topics**: agents, ai-hacking, ai-penetration-testing, ai-pentesting, ai-security, artificial-intelligence, bug-bounty, code-quality, ctf-tools, cybersecurity, cybersecurity-tools, ethical-hacking, hacking, llm-security, offensive-security, penetration-testing, pentesting-tools, red-teaming, security, security-automation
- **License**: Apache-2.0

### 한줄 요약
Strix는 AI agent가 실제 해커처럼 애플리케이션을 실행·분석해 취약점을 찾고 PoC로 검증하며 자동 수정까지 돕는 오픈소스 보안 테스트 도구입니다.

### 주요 기능
- HTTP Proxy, Browser Automation, Terminal, Python Runtime 등을 포함한 agentic security toolkit 제공
- SQL Injection, XSS, SSRF, IDOR, 권한 상승, 인증 우회 등 다양한 취약점 탐지
- 여러 agent가 병렬로 협업하는 Graph of Agents 구조
- PoC와 재현 절차가 포함된 검증된 리포트 생성
- GitHub Actions 및 CI/CD에서 PR 단위 보안 스캔 지원

### 사용 시나리오
개발팀은 `strix --target ./app-directory`로 로컬 코드베이스를 점검하거나, GitHub repository URL과 배포된 웹앱 URL을 함께 지정해 white-box와 black-box 테스트를 병행할 수 있습니다. 보안팀은 수동 pentesting 전 사전 진단에 활용할 수 있고, bug bounty 연구자는 취약점 후보 탐색과 PoC 생성 자동화에 사용할 수 있습니다. CI에서는 `strix -n -t ./ --scan-mode quick`로 pull request 변경분만 빠르게 검사해 취약 코드 병합을 차단할 수 있습니다.

### 기술 스택
주 언어는 Python이며 라이선스는 Apache-2.0입니다. Docker 기반 sandbox 이미지를 사용하고, OpenAI, Anthropic, Google, Vertex AI, Bedrock, Azure, Ollama, LMStudio 등 다양한 LLM provider를 지원합니다. 내부적으로 LiteLLM, Playwright, Nuclei, Textual, Caido 같은 오픈소스 프로젝트의 영향을 받았으며, CLI 중심 구조에 Strix Platform, GitHub, Slack, Jira, Linear 연동을 더한 형태입니다.

### 주목 이유
Strix는 GitHub Stars 26,609개를 기록한 보안 자동화 프로젝트로, AI agent와 offensive security가 결합되는 흐름을 잘 보여줍니다. 단순 static analysis가 아니라 실제 실행, 공격 시도, PoC 검증을 강조한다는 점이 최근 “AI pentesting”, “red-teaming automation”, “CI/CD security gate” 트렌드와 맞닿아 있습니다.

### 실용성 평가
설치는 `curl -sSL https://strix.ai/install | bash`로 간단하며 Docker와 LLM API key만 있으면 바로 첫 스캔을 시작할 수 있습니다. 다만 결과 품질은 선택한 모델, 대상 범위, 제공한 instruction에 크게 의존합니다. 실제 공격 행위를 수행할 수 있는 도구이므로 반드시 소유하거나 허가받은 시스템에만 사용해야 하며, CI 차단 정책에는 false positive·비용·실행 시간 관리가 필요합니다.

---

## 4. [simplex-chat/simplex-chat](https://github.com/simplex-chat/simplex-chat)

> SimpleX - the first messaging network operating without user identifiers of any kind - 100% private by design! iOS, Android and desktop apps 📱!

- **Stars**: 14,815
- **Language**: Haskell
- **Topics**: chat, double-ratchet, e2ee, encryption, haskell, messaging, privacy, protocol, security
- **License**: AGPL-3.0

### 한줄 요약
SimpleX Chat은 사용자 ID, 전화번호, 계정 식별자 없이 동작하는 privacy-first 메시징 네트워크이자 iOS·Android·desktop·CLI용 오픈소스 메신저입니다.

### 주요 기능
- 사용자 식별자 없이 pairwise per-queue identifier로 대화별 메타데이터 분리
- Double Ratchet E2EE, NaCl cryptobox, Curve25519/Curve448 기반 암호화
- post-quantum resistant key exchange를 ratchet 단계마다 적용
- Android, iOS, desktop, terminal CLI 지원
- Tor, private message routing, 로컬 DB·파일 암호화, XFTP 파일 전송 지원

### 사용 시나리오
전화번호나 계정 기반 식별자를 노출하지 않고 민감한 대화를 해야 하는 개인, 활동가, 보안 연구자, 언론인에게 적합합니다. 조직 내부에서 자체 SMP relay를 운영해 메시지 서버를 통제하거나, SimpleX CLI/WebSocket API를 이용해 chat bot, 자동화, 알림 시스템을 만들 수도 있습니다.

### 기술 스택
주 언어는 Haskell이며, 라이선스는 AGPL-3.0입니다. SimpleX Messaging Protocol, SMP relay, XFTP, Double Ratchet, NaCl cryptobox, TLS 1.2/1.3, Tor 접근, WebRTC audio/video call 등 보안·통신 계층이 중심입니다. TypeScript SimpleX Chat client와 JavaScript bot 예제도 제공됩니다.

### 주목 이유
GitHub Stars 14,815개를 보유했고, `chat`, `double-ratchet`, `e2ee`, `privacy`, `security`, `protocol` 토픽에서 강한 존재감을 보입니다. Signal, Matrix류 메신저가 여전히 사용자 식별자나 federation metadata 문제를 갖는다는 비판 속에서, “식별자 없는 메신저”라는 차별점이 privacy tech 트렌드와 맞물립니다. 2024년 Trail of Bits cryptographic review, v6.0 private message routing, v5.6 post-quantum resistance 등 보안 개선 이력도 신뢰도를 높입니다.

### 실용성 평가
이미 모바일 앱, desktop client, CLI가 제공되어 즉시 사용 가능합니다. 다만 README가 직접 “work in progress”라고 밝히며, automatic queue rotation, message mixing, reproducible client builds 등은 계획 단계입니다. 기본 서버는 SLA를 보장하지 않으므로 고위험 환경에서는 자체 서버 운영과 보안 모델 검토가 필요합니다.

---

## 5. [jarun/nnn](https://github.com/jarun/nnn)

> n³ The unorthodox terminal file manager

- **Stars**: 21,658
- **Language**: C
- **Topics**: android, batch-rename, c, cli, command-line, developer-tools, disk-usage, file-manager, file-preview, file-search, filesystem, launcher, multi-platform, ncurses, productivity, raspberry-pi, terminal, tui, vim, wsl
- **License**: BSD-2-Clause

### 한줄 요약
`nnn`은 매우 작고 빠른 C 기반 터미널 파일 매니저로, 파일 탐색·검색·디스크 사용량 분석·배치 리네임·플러그인 확장을 한 번에 제공하는 생산성 도구입니다.

### 주요 기능
- `100KB` 안팎의 작은 바이너리와 일반적으로 `3.5MB` 미만의 resident memory 사용
- fuzzy, regex, string 필터를 지원하는 즉시 검색 및 type-to-nav 탐색
- 디스크 사용량 분석, 파일 선택기, batch rename, archive 처리, trash 연동
- plugin 시스템을 통한 live preview, mount/unmount, diff, upload, thumbnail 확장
- Linux, macOS, BSD, Haiku, Cygwin, WSL, Raspberry Pi, Termux(Android) 지원

### 사용 시나리오
`nnn`은 GUI 파일 매니저 없이 터미널 중심으로 작업하는 개발자, 서버 관리자, CLI 파워유저에게 적합합니다. 원격 서버에서 빠르게 디렉터리를 이동하거나, 대량 파일을 선택해 복사·이동·삭제하고, `$EDITOR`와 연동해 텍스트 파일을 바로 열 수 있습니다. `cd on quit` 설정을 쓰면 파일 탐색 후 shell의 현재 경로까지 동기화할 수 있어 `ls`, `cd`, `find`를 오가던 반복 작업을 줄일 수 있습니다.

### 기술 스택
주 언어는 `C`이며, `ncurses` 기반 TUI에 가까운 구조를 갖습니다. POSIX 호환을 지향하고 Linux kernel coding style을 따르며, 정적 분석이 통합되어 있습니다. 설정 파일 없이 sensible defaults로 동작하고, 필요한 기능은 compile-time 옵션, 환경변수, 외부 plugin으로 확장합니다. 라이선스는 `BSD-2-Clause`입니다.

### 주목 이유
`nnn`은 GitHub Stars `21,658`개를 보유한 성숙한 터미널 생산성 도구입니다. 최근 개발 환경이 로컬 IDE뿐 아니라 SSH, container, WSL, Termux, Raspberry Pi 같은 경량·원격 환경으로 넓어지면서, 빠르고 이식성 높은 CLI 파일 매니저의 가치가 커지고 있습니다. 특히 privacy-aware, no unconfirmed user data collection, 낮은 메모리 사용량, 다중 플랫폼 지원은 현대의 무거운 Electron 기반 도구들과 대비되는 강점입니다.

### 실용성 평가
즉시 사용 가능한 수준의 완성도가 높습니다. 패키지 매니저 배포가 넓고 static binary도 제공되며, 기본 조작은 arrows, `/`, `q`, `Tab`, `?` 정도로 시작할 수 있습니다. 다만 고급 워크플로우는 `NNN_OPENER`, clipboard 동기화, plugin 설치, live preview 설정 등 환경별 구성이 필요합니다. 터미널 도구에 익숙한 사용자에게는 매우 실용적이지만, GUI 중심 사용자에게는 초기 학습 비용이 있습니다.

---
