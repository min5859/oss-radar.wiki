# Weekly OSS Radar - 2026-11-23

> Auto-generated on 2026-11-23 05:02 KST

---

## 1. [abue-ammar/tinycast](https://github.com/abue-ammar/tinycast)

> A native macOS launcher built for productivity. Fast, lightweight, and open source.

- **Stars**: 9,704
- **Language**: Swift
- **Topics**: app-launcher, appkit, clipboard-manager, launcher, macos, macos-launcher, menubar-app, native-macos, productivity, swift, swiftui, window-manager
- **License**: NOASSERTION

### 한줄 요약
Tinycast는 SwiftUI와 AppKit으로 만든 macOS 네이티브 런처입니다. 빠르고 가볍고 오픈소스이며, Raycast 확장도 실행할 수 있습니다.

### 주요 기능
- 커맨드 팔레트 방식의 앱 런처로, 앱 실행과 작업 호출을 키보드 중심으로 처리합니다.
- 토픽에 `clipboard-manager`, `window-manager`, `menubar-app`이 포함되어 있어 클립보드 관리, 윈도우 관리, 메뉴바 앱 기능을 함께 제공합니다. 자세한 기능 목록은 README가 아니라 공식 사이트에서 확인해야 합니다.
- Raycast 확장 실행을 지원합니다.
- 의존성, Electron, 텔레메트리가 없습니다.
- Homebrew cask(`tinycast`, `tinycast@beta`)와 공증(notarized)된 DMG로 설치할 수 있습니다.

### 사용 시나리오
- Raycast나 Spotlight를 대체할 가볍고 개인정보 친화적인 런처를 찾는 macOS 사용자에게 맞습니다.
- 기존에 쓰던 Raycast 확장을 유지하면서 오픈소스 런처로 옮기고 싶을 때 쓸 수 있습니다.
- 앱 실행, 클립보드 히스토리, 창 배치를 한 도구로 묶어 생산성 환경을 단순화하려는 경우에 적합합니다.

### 기술 스택
- 언어는 Swift 6이고, UI는 SwiftUI와 AppKit으로 구성했습니다.
- 외부 의존성이 없는 순수 네이티브 앱입니다.
- 요구 사양은 Apple silicon 기반 macOS 26 이상입니다. Intel Mac은 Homebrew tap(`homebrew-tinycast`)으로 설치합니다.
- 빌드와 배포는 GitHub Actions의 `release.yml` 워크플로로 자동화합니다.

### 주목 이유
Star가 9,704개로 빠르게 늘고 있습니다. Raycast 같은 상용 런처의 오픈소스·무료 대안에 대한 수요와, Electron을 벗어난 네이티브 앱 흐름이 맞물린 결과로 보입니다. 텔레메트리가 없다는 점과 Raycast 확장 호환도 관심을 끈 요인으로 보입니다. 다만 이는 README에서 추론한 해석이며, 이번 주 star 증가의 직접 원인을 확인한 것은 아닙니다.

### 실용성 평가
- 설치는 Homebrew 한 줄이면 되고 배포 방식도 정식(공증)이라 바로 써볼 수 있습니다.
- macOS 26 이상이 필요해서 구버전 macOS 사용자는 쓸 수 없습니다.
- 라이선스는 AGPL-3.0입니다. GitHub 메타데이터에는 NOASSERTION으로 표시되므로 상업적·파생 활용 전에 `LICENSE` 파일을 확인해야 합니다.
- Raycast 확장 호환 범위와 안정성은 README에 구체적으로 나와 있지 않아 직접 검증이 필요합니다.
- 성숙도를 판단할 릴리스 이력과 버전 정보는 제공된 자료에 없어 평가하지 못했습니다.

---

## 2. [glauth/glauth](https://github.com/glauth/glauth)

> A lightweight LDAP server for development, home use, or CI

- **Stars**: 2,866
- **Language**: Go
- **Topics**: developer-tools, go, golang, ldap, ldap-server, security
- **License**: MIT

### 한줄 요약
**GLAuth**는 개발, 홈랩, CI 환경에서 OpenLDAP이나 Active Directory 대신 쓸 수 있는 Go 기반 경량 LDAP 인증 서버입니다. MIT 라이선스이며 Star는 2,866개입니다.

### 주요 기능
- 사용자, 그룹, SSH 키, Linux 계정, 비밀번호를 중앙에서 관리합니다.
- 백엔드는 로컬 파일, S3, 기존 LDAP 프록시를 지원합니다. 플러그인을 쓰면 SQL, PAM도 연결할 수 있습니다.
- 여러 백엔드를 체인으로 연결해 기능을 덧붙일 수 있습니다.
- 애플리케이션에는 투명하게 동작하는 2단계 인증(2FA)을 지원합니다.
- 비밀번호는 SHA256, bcrypt 해시로 저장하고, LDAPS(TLS)를 지원합니다.

### 사용 시나리오
- 로컬 개발이나 CI에서 LDAP 연동 기능을 테스트할 때 가볍게 띄워 쓸 수 있습니다.
- 홈랩에서 Linux/macOS 머신의 계정과 SSH 키를 한곳에서 관리할 수 있습니다.
- Jenkins, Apache/Nginx, Graylog2 같은 도구의 인증 백엔드로 쓸 수 있습니다.
- Puppet, Chef, Ansible로 설정 파일을 배포하는 소규모 인프라에도 맞습니다.

### 기술 스택
- 언어는 Go이고, 단일 바이너리로 배포합니다. Docker 이미지도 제공합니다.
- 설정은 TOML 파일(`sample-simple.cfg`)로 작성하며, 사용자와 그룹을 선언적으로 정의합니다.
- 백엔드를 플러그인 방식으로 교체하거나 조합할 수 있는 구조입니다.
- 실행 예시는 `./glauth64 -c sample-simple.cfg`이며, 기본 포트는 3893입니다.

### 주목 이유
- 홈랩과 셀프호스팅 인기가 높아지면서 가벼운 중앙 인증 수요가 커지고 있습니다.
- 개발자 도구와 보안 토픽에서 OpenLDAP의 복잡한 설정을 피하려는 대안으로 꾸준히 언급됩니다.
- 이 README만으로는 이번 주 급등 여부를 알 수 없습니다. Star 2,866개 규모의 성숙한 프로젝트가 꾸준히 관심을 받는 쪽에 가깝습니다.

### 실용성 평가
- 바이너리를 내려받아 설정 파일 하나로 바로 실행할 수 있어 도입 장벽이 낮습니다.
- 개발, 테스트, 홈랩 용도로는 적합합니다.
- 운영 환경에서는 반드시 SSL/TLS를 설정해야 합니다. README도 quickstart를 비프로덕션용으로 안내합니다.
- PR은 `master`가 아닌 `dev` 브랜치 기준으로 보내야 합니다.
- 대규모 엔터프라이즈 디렉터리 기능은 OpenLDAP이나 AD에 비해 제한적일 수 있습니다.
- 자세한 문서는 https://glauth.github.io/ 에서 볼 수 있습니다.

---

## 3. [oinkvm/oink](https://github.com/oinkvm/oink)

> Your computers, working as one. Share keyboard, mouse, trackpad, clipboard, drag and drop and audio across Macs and PCs.

- **Stars**: 2,635
- **Language**: Rust
- **Topics**: audio-sharing, barrier-alternative, clipboard-sync, cross-platform, drag-and-drop, keyboard-sharing, kvm, macos, mouse-sharing, productivity, rust, software-kvm, synergy-alternative, tauri, universal-control, windows
- **License**: GPL-3.0

### 한줄 요약
Oink(Oink Is Not only a KVM)는 여러 대의 Mac과 Windows PC를 피어투피어로 묶어 키보드·마우스·트랙패드·클립보드·드래그 앤 드롭·오디오를 하나처럼 공유하게 해 주는 Rust 기반 오픈소스 소프트웨어 KVM입니다.

### 주요 기능
- **키보드·마우스·트랙패드 공유**: 어느 기기의 입력 장치로든 주변 기기를 제어할 수 있고, 모든 기기에서 네이티브와 같은 조작감을 제공합니다.
- **피어투피어 구조**: 컨트롤러 기기를 따로 지정할 필요가 없고, 로컬 네트워크의 기기를 자동으로 검색합니다.
- **클립보드 자동 동기화와 드래그 앤 드롭**: 텍스트, 이미지, 파일을 기기 간에 끌어다 놓을 수 있고 Chrome 같은 앱으로 바로 놓는 것도 가능합니다.
- **오디오 공유**: 여러 기기의 소리를 한 기기에 연결된 스피커나 헤드폰으로 재생합니다.
- **기본 암호화**: 모든 트래픽이 기본적으로 암호화됩니다.

### 사용 시나리오
맥북과 Windows 데스크톱을 함께 쓰는 개발자나 크리에이터가 책상 위 키보드와 마우스 하나로 두 기기를 오가며 작업할 때 유용합니다. 한쪽에서 복사한 텍스트나 파일을 다른 쪽 앱에 바로 붙여 넣을 수 있고, 두 기기의 소리를 헤드폰 하나로 들을 수도 있습니다. Barrier, Synergy, Universal Control의 대안을 찾는 사용자에게 맞습니다.

### 기술 스택
- 언어는 Rust이고, 데스크톱 UI에는 Tauri를 사용합니다.
- 클라이언트–서버 방식이 아니라 자체 P2P 프로토콜을 씁니다. Deskflow나 다른 소프트웨어 KVM과는 호환되지 않으며, 처음부터 새로 만든 프로젝트입니다.
- Windows에서는 WebView2 Runtime이 필요합니다.
- 라이선스는 GPL-3.0-only에 추가 조항이 붙습니다.

### 주목 이유
Star가 2,635개로, 최근 주목받는 오픈소스 KVM 대안입니다. 기존 Synergy/Barrier 계열의 한계였던 서버–클라이언트 구조, 오디오 공유, 드래그 앤 드롭 부재를 한꺼번에 해결하려 합니다. Apple Universal Control 같은 경험을 크로스 플랫폼으로 제공한다는 점이 관심을 끄는 것으로 보입니다. 또한 AI 지원 개발과 AI 기반 이슈 조사를 전제로 한 운영 방식도 특징적입니다.

### 실용성 평가
- **지원 환경**: Apple silicon Mac(macOS 14.2+)과 Windows 10 1809 이상 또는 Windows 11(x64)을 지원합니다.
- **검증 수준**: Intel Mac과 22H2 이전 Windows 10은 테스트되지 않았고, Windows 트랙패드 제스처도 미검증입니다. Windows 설치 시 SmartScreen이나 UAC 경고가 나올 수 있습니다.
- **개인·상업 이용**: 개인과 상업 용도 모두 무료로 쓸 수 있습니다. 다만 배포나 수정 배포를 할 때는 소스 공개와 저작자 표기 의무가 있습니다.
- **기여 방식**: 컨텍스트 없는 PR은 받지 않고 Issue 중심으로 운영합니다.
- **종합**: 설치형 릴리스가 제공되어 바로 써 볼 수 있지만, 비교적 신생 프로젝트라 안정성은 직접 검증하며 도입하는 것이 좋습니다.

---

## 4. [engineering-management/awesome-engineering-management](https://github.com/engineering-management/awesome-engineering-management)

> Pointers and tools for learning and day-to-day practice of engineering management & leadership.

- **Stars**: 2,798
- **Topics**: awesome, awesome-list, engineering-management, leadership, productivity, project-management
- **License**: CC0-1.0

### 한줄 요약
`awesome-engineering-management`는 엔지니어링 매니지먼트·리더십의 학습과 실무에 쓸 수 있는 방법론, 프로세스 템플릿, 도구, 학습 자료를 모은 CC0-1.0 라이선스의 awesome 리스트입니다(Stars 2,798).

### 주요 기능
- **방법론 모음**: Agile, Extreme Programming, Waterfall, Rapid Prototyping, Cleanroom 등 7가지 개발 모델의 문서·도서·논문을 정리했습니다.
- **피플 매니지먼트 가이드**: 1:1 미팅, 채용, 피드백, 성과 평가, 갈등 해결, 동기부여 등 11개 주제의 글을 큐레이션했습니다.
- **프로세스·산출물 템플릿**: Project Charter, WBS, RACI, ADR, 회고, SMART 목표, 간트 차트 등을 Atlassian, Miro, PMI, CDC 템플릿과 연결합니다.
- **도구 카탈로그**: 프로젝트 관리, 보드, 스탠드업, 문서화, 메트릭, 시간 관리 등 10개 이상 분류로 OpenProject, Focalboard, Wekan 같은 오픈소스와 상용 SaaS를 함께 소개합니다.
- **학습 자원**: 도서, 강의, 팟캐스트, 다른 Awesome 리스트와 "Laws to live by" 섹션을 제공합니다.

### 사용 시나리오
- 신임 EM이 1:1 미팅, 로드맵 수립, 성과 평가 방식을 빠르게 익힐 때 참고할 수 있습니다.
- 팀 프로세스를 정비하면서 RACI나 ADR 같은 템플릿과 도구를 비교·선정할 때 유용합니다.
- 개발자가 매니저로 전환하기 위해 읽을 책과 강의를 찾을 때 쓸 수 있습니다.

### 기술 스택
- 코드가 없는 순수 Markdown 문서 레포지토리이며, 언어 지정과 런타임 의존성이 없습니다.
- 토픽은 awesome, awesome-list, engineering-management, leadership, productivity, project-management입니다.
- 구조는 Practicing(실천)과 Learning(학습)의 2단 목차이고, 표와 링크 목록 중심입니다.
- 도구 섹션은 `Link | Description` 표 형식이며, 기여는 PR로 받는 방식으로 보입니다.

### 주목 이유
- AI 시대에 엔지니어링 생산성과 AI 코딩 도구의 도입·비용을 측정하는 수요가 커졌습니다. 이를 반영해 Weave, Aidealy 같은 최신 도구와 MCP 접근을 지원하는 Orbit, AI 에이전트용 워크스페이스 Tale 같은 항목이 최근 추가된 것으로 보입니다.
- 이는 매니지먼트 도구 영역에 AI 에이전트가 들어오는 흐름과 맞닿아 있습니다.
- 다만 이번 주 star 급증의 구체적 근거는 README만으로 확인할 수 없습니다.

### 실용성 평가
- **즉시 활용**: 설치할 것이 없고, 링크를 바로 열어 볼 수 있습니다.
- **성숙도**: 2,798 stars이고 목차가 체계적입니다. 반면 일부 섹션(Hiring, Collaboration 등)은 항목이 적습니다.
- **주의점**:
  - 오래된 링크가 있을 수 있습니다. Phabricator, Nylas Mail, Clubhouse, huboard 등은 유지보수가 중단되었거나 이름이 바뀐 것으로 알려져 있습니다.
  - 최근 항목 중에는 홍보성 자기 등록 항목이 섞여 있어 품질 검증이 필요합니다.
  - 설명이 간략해서 각 자료의 깊이와 품질은 직접 확인해야 합니다.
  - README 일부가 잘려 있어(Kimai2 항목에서 끊김) 전체 구성은 확인하지 못했습니다.

---

## 5. [NeuralNomadsAI/CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad)

> CodeNomad: The command center that puts AI coding on steroids.

- **Stars**: 2,680
- **Language**: TypeScript
- **Topics**: agentic-coding, ai, ai-coding, coding-agent, desktop-app, developer-tools, electron, llm, opencode, solidjs, tauri, typescript
- **License**: MIT

### 한줄 요약
CodeNomad는 OpenCode V2의 공유 백그라운드 서비스에 연결해, 여러 프로젝트·긴 대화·Git worktree를 데스크톱 앱과 브라우저에서 관리하는 AI 코딩 워크스페이스입니다.

### 주요 기능
- **프로젝트·세션 관리**: 여러 프로젝트를 창별 탭으로 열고, 중첩 세션, 대화 fork, 전체 히스토리 검색과 타임라인 탐색을 지원합니다.
- **Git worktree 통합**: worktree를 생성·선택하고, 세션과 하위 세션을 함께 옮기며, 워크스페이스 안에서 Git 변경 사항을 검토합니다.
- **원격 접근**: 비밀번호 인증과 HTTPS로 서버에 접속할 수 있습니다. OpenTunnel 릴레이 기반 Remote Control로 포트를 열지 않고 휴대폰이나 다른 PC를 페어링할 수 있습니다.
- **도구·미리보기**: MCP 연결과 플러그인을 관리하고, SideCars(VSCode, ttyd 터미널 등)를 탭으로 엽니다. 에이전트가 직접 브라우저 미리보기를 조작할 수도 있습니다.
- **입출력 편의 기능**: 음성 입력과 응답 읽기, `@` 파일 참조, 명령 팔레트, 다국어 UI를 제공합니다.

### 사용 시나리오
- 여러 레포를 동시에 오가며 AI 에이전트와 장시간 작업하는 개발자
- 브랜치별 worktree에서 세션을 분리해 병렬로 작업하는 경우
- 원격 개발 서버를 브라우저나 휴대폰으로 제어하는 경우
- 터미널 OpenCode 세션을 GUI에서 이어서 확인하고 싶은 경우

### 기술 스택
- 언어는 TypeScript이고, 프론트엔드는 SolidJS입니다.
- 데스크톱 셸은 Electron과 Tauri 두 가지로 제공됩니다.
- monorepo 구조(server, ui, electron-app, tauri-app)이며, 서버는 OpenCode 프록시, 인증, 음성 기능을 담당합니다.
- Node.js 24 LTS 기반이고 데스크톱 빌드에는 Node가 포함됩니다.
- 라이선스는 MIT입니다.

### 주목 이유
Star는 2,680개입니다. Claude Code, OpenCode 같은 코딩 에이전트가 늘면서 에이전트용 GUI와 관제 도구 수요가 커졌습니다. 이 프로젝트는 OpenCode V2 전환 시점에 맞춰 0.20(1.0 투어 공개)을 내놓았고, 세션 공유 서비스와 원격 제어를 차별점으로 내세웁니다.

### 실용성 평가
- 플랫폼별 설치 파일과 `npx @neuralnomads/codenomad` 한 줄 실행을 제공해 바로 써볼 수 있습니다.
- OpenCode V2 2.3.2 이상과 Git이 필수입니다. Git이 없으면 디렉터리 전용 모드로 제한됩니다.
- Linux 빌드는 Ubuntu 24.04에서만 검증됐고, macOS는 공증이 없어 quarantine 해제가 필요합니다.
- SideCar는 앱과 같은 권한으로 실행되므로 신뢰할 수 있는 서비스만 추가해야 합니다.
- 0.19.x에서 올라오는 경우 서버도 0.20.0 이상으로 업그레이드해야 합니다.

---
