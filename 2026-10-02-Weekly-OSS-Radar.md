# Weekly OSS Radar - 2026-10-02

> Auto-generated on 2026-10-02 20:02 KST

---

## 1. [Flow-Launcher/Flow.Launcher](https://github.com/Flow-Launcher/Flow.Launcher)

> :mag: Quick file search & app launcher for Windows with community-made plugins

- **Stars**: 15,705
- **Language**: C#
- **Topics**: alfred, application-launcher, desktop, finder, flow-launcher, hacktoberfest, keyboard-launcher, launcher, launchy, listary, plugins, portable, productivity, productivity-tools, raycast, search, spotlight, windows, wox
- **License**: MIT

### 한줄 요약
Flow Launcher는 Windows용 빠른 파일 검색·앱 실행기로, Wox 계열을 계승해 커뮤니티 플러그인 생태계를 갖춘 Spotlight/Alfred 스타일 런처입니다.

### 주요 기능
- 앱, 파일, 파일 내용 검색 (Everything, Windows Index 연동)
- 웹 검색, URL, 브라우저 북마크 바로가기
- 계산기, 쉘 명령 실행(PowerShell/Batch, 관리자 권한 지원)
- Preview Panel(이미지·마크다운 미리보기), 다크모드·테마 커스터마이징
- Plugin Store를 통한 플러그인 설치/업데이트(`pm install` 등 명령어 지원), Game Mode

### 사용 시나리오
Windows 사용자가 Spotlight(macOS)나 Raycast 같은 경험을 원할 때, 파일/앱을 즉시 검색·실행하거나 시스템 명령(종료, 잠금 등)을 빠르게 수행하고, 개발자는 .NET/Python/Node.js로 자체 플러그인을 만들어 워크플로우를 확장할 수 있습니다.

### 기술 스택
- 언어: C#, .NET 9 (Visual Studio 2022 v17.12+ 필요)
- UI: iNKORE.UI.WPF.Modern (WPF 기반)
- 배포: Winget, Scoop, Chocolatey, Portable 버전 지원
- 다국어: Crowdin 기반 번역, 25개 이상 언어 지원(한국어 포함)
- 플러그인 아키텍처: C#, F#, Python, Node.js로 작성 가능한 개방형 플러그인 시스템

### 주목 이유
15,700개 이상의 star를 보유한 성숙한 오픈소스 프로젝트로, "hacktoberfest" 토픽이 달려 있어 10월 오픈소스 기여 시즌에 커뮤니티 PR이 활발해지는 시기입니다. Raycast, Listary, Spotlight 등 생산성 런처 트렌드와 맞물려 꾸준히 재조명되는 프로젝트입니다.

### 실용성 평가
설치형(Installer)과 포터블 버전을 모두 제공하며 Winget/Scoop/Chocolatey로 바로 설치 가능해 즉시 사용할 수 있습니다. 오랜 기간 유지보수되어 안정성이 높고 플러그인 생태계도 풍부하지만, Windows 전용이라는 제약이 있고 첫 설치 시 코드 서명 미비로 보안 경고가 뜰 수 있다는 점은 주의가 필요합니다.

---

## 2. [Zettlr/Zettlr](https://github.com/Zettlr/Zettlr)

> Your One-Stop Publication Workbench

- **Stars**: 13,636
- **Language**: TypeScript
- **Topics**: desktop, docx, electron, html, languages, libreoffice, linux, macos, markdown, nodejs, office, offline, pandoc, pdf, productivity, windows, zettlr
- **License**: GPL-3.0

### 한줄 요약
Zettlr는 Markdown 기반으로 글쓰기부터 인용 관리, 다양한 포맷 출판까지 지원하는 오픈소스 데스크톱 "퍼블리케이션 워크벤치"입니다.

### 주요 기능
- **Zettelkasten 지식관리**: 메모 간 연결과 강력한 전문(full text) 검색 지원
- **인용 관리 통합**: Zotero, JabRef 등 레퍼런스 매니저와 긴밀히 연동
- **학술 출판 워크플로우**: LaTeX·Word 템플릿 지원, Pandoc 기반의 다양한 포맷(PDF, DOCX, HTML 등) 내보내기
- **스니펫 및 커스텀 CSS**: 반복 작업 자동화와 테마·다크모드 커스터마이징
- **프라이버시 우선 설계**: 로컬 파일 기반으로 데이터가 외부로 전송되지 않음
- 12개 이상 언어 지원 및 다양한 프로그래밍 언어 코드 하이라이팅

### 사용 시나리오
학술 논문이나 보고서를 작성하는 연구자가 Zotero 인용을 연동해 초안을 쓰고, Pandoc으로 PDF/DOCX로 내보내 제출하는 경우, 또는 개인 지식관리(제텔카스텐) 방식으로 메모를 서로 링크해가며 아이디어를 축적하는 "세컨드 브레인" 용도로 활용할 수 있습니다.

### 기술 스택
- **Electron** 기반 데스크톱 앱(macOS, Windows, Linux 지원, Intel/ARM 모두 빌드 제공)
- **TypeScript + Vue.js 3.x + Pinia**(프론트엔드 상태관리), **CodeMirror 6.x**(에디터)
- 메인 프로세스는 서비스 프로바이더(싱글톤) 패턴으로 구성된 서버/SPA 아키텍처, IPC로 렌더러와 통신
- 빌드 도구: Yarn, Webpack 5.x, Electron Forge/Builder, Node.js 22 이상 필요
- Pandoc, LaTeX, Hunspell(사전), Lua 필터 등 외부 도구와 연동

### 주목 이유
GitHub star 13,636개를 보유한 성숙한 오픈소스 프로젝트로, GPL-3.0 라이선스 하에 꾸준히 활발한 개발(최근 커밋, CI 배지, DOI 등록된 학술 인용 가능성까지 갖춤)이 이루어지고 있습니다. AI 글쓰기 도구가 범람하는 가운데, 프라이버시 중심·오프라인 우선의 전통적 학술 글쓰기 도구로서 꾸준한 수요를 보이고 있는 점이 특징입니다.

### 실용성 평가
설치형 바이너리(macOS/Windows/Linux, Homebrew·Flathub·Chocolatey 등 패키지 매니저 지원)를 제공해 즉시 사용 가능하며, 성숙도가 높은 프로덕션급 앱입니다. 다만 완전한 기능(모든 export 프로필)을 쓰려면 LaTeX 별도 설치가 필요하고, 소스 빌드 시 Node.js 22+, Yarn, 네이티브 빌드 툴체인 등 개발 환경 구성이 다소 까다롭습니다. 일반 사용자는 설치만으로 충분하지만 커스터마이징이나 기여에는 Electron/Vue/TypeScript 숙련도가 요구됩니다.

---

## 3. [espanso/espanso](https://github.com/espanso/espanso)

> A Privacy-first, Cross-platform Text Expander written in Rust

- **Stars**: 14,575
- **Language**: Rust
- **Topics**: espanso, linux, macos, productivity, productivity-tools, rust, text-expander, windows
- **License**: GPL-3.0

### 한줄 요약
espanso는 Rust로 작성된 프라이버시 우선의 크로스 플랫폼 텍스트 확장기로, 특정 키워드 입력 시 자동으로 미리 정의한 텍스트·스크립트·이미지 등으로 치환해주는 생산성 도구입니다.

### 주요 기능
- Windows, macOS, Linux를 모두 지원하는 크로스 플랫폼 아키텍처
- 100% 로컬 동작으로 트래킹이나 외부 전송 없는 프라이버시 우선 설계
- 텍스트뿐 아니라 이모지, 이미지, 날짜 자동 삽입, 커스텀 스크립트·셸 명령 실행 지원
- 앱별(App-specific) 설정, 정규식(Regex) 트리거, Forms 기능으로 세밀한 커스터마이징 가능
- espanso hub와 연동되는 내장 패키지 매니저로 커뮤니티 제작 스니펫 손쉽게 설치

### 사용 시나리오
반복적으로 입력하는 이메일 서명, 코드 스니펫, 주소, 정형화된 답변 등을 짧은 트리거(예: `:hello`)로 즉시 확장하여 타이핑 시간을 줄이는 데 유용합니다. 고객 지원, 개발, 이메일 작성 등 특정 문구를 자주 반복 입력하는 업무 환경에서 시스템 전역 자동완성처럼 활용할 수 있습니다.

### 기술 스택
Rust로 작성되어 빠르고 안정적인 성능을 제공하며, 파일 기반(YAML) 설정 구조를 채택합니다. Linux에서는 libxdo·xclip, Wayland 환경에서는 libxkbcommon·wl-clipboard를 활용하며, GUI는 wxWidgets 기반입니다. 실험적으로 Wayland 지원도 포함되어 있습니다.

### 주목 이유
현재 GitHub star 14,575개를 보유한 꾸준히 관리되는 프로젝트로, GPL-3.0 라이선스로 공개되어 있습니다. 2019년부터 2025년까지 장기간 활발히 유지보수되고 있으며, 단일 창시자(Federico Terzi) 중심에서 소규모 메인테이너 팀 체제로 전환되며 커뮤니티 주도 생태계(Discord, 서브레딧, espanso hub 패키지 매니저)가 성장하고 있는 점이 눈에 띕니다.

### 실용성 평가
설치 후 바로 사용 가능한 성숙한 도구로, 다수의 운영체제에서 검증된 바 있어 즉시 실무에 도입할 수 있습니다. 다만 Wayland 지원은 아직 실험적 단계이며, 특정 앱이나 환경에 따라 텍스트 입력 방식 호환성 이슈가 발생할 수 있으니 리눅스/Wayland 사용자는 사전 테스트가 권장됩니다.

---

## 4. [zealdocs/zeal](https://github.com/zealdocs/zeal)

> Offline documentation browser. Your personal reference library, searchable in an instant.

- **Stars**: 12,813
- **Language**: C++
- **Topics**: api, api-documentation, dash, desktop-application, developer-tools, docs, docset, documentation, documentation-tool, linux, offline, qt, reference, windows, zeal
- **License**: GPL-3.0

### 한줄 요약
Zeal은 인터넷 연결 없이도 다양한 프로그래밍 언어·프레임워크의 공식 문서를 즉시 검색할 수 있는 오프라인 문서 뷰어입니다.

### 주요 기능
- Dash와 동일한 docset 포맷을 지원해 방대한 기존 문서 생태계를 그대로 활용 가능
- 실시간 인스턴트 검색으로 여러 docset을 한 번에 검색 (`cpp:vector`, `python,django:string` 같은 prefix·콤마 필터 문법 지원)
- `File → Docset Library`에서 원하는 문서 패키지를 선택해 다운로드하는 내장 Docset 관리자 제공
- 커맨드라인에서 `zeal python:pprint`처럼 쿼리를 바로 실행해 특정 문서로 진입 가능
- Windows·Linux·BSD 등 크로스플랫폼 지원, Flathub/Snap Store를 통한 배포

### 사용 시나리오
인터넷이 불안정하거나 보안상 외부 접속이 제한된 환경(사내 네트워크, 비행기, 원격지)에서 개발자가 API 레퍼런스나 라이브러리 문서를 빠르게 찾아야 할 때 유용합니다. 여러 언어·프레임워크를 동시에 다루는 개발자가 브라우저 탭을 여러 개 띄우지 않고 로컬에서 즉시 검색하고 싶을 때도 적합합니다.

### 기술 스택
C++ 기반 데스크톱 애플리케이션으로, UI 프레임워크는 Qt 6.4.2 이상(Qt Base, Svg, WebEngine 모듈 필요)을 사용합니다. 문서 패키지 압축 해제에 libarchive, 검색 인덱스 저장에 SQLite를 활용하며, 빌드 시스템은 CMake + Ninja입니다. Linux/X11 환경에서는 `extra-cmake-modules`, `libxkbcommon`, `xcb-util-keysyms` 등 추가 의존성이 필요합니다.

### 주목 이유
GitHub star 12,813개를 보유한 꾸준히 사랑받는 개발자 도구로, GPL-3.0 라이선스의 오픈소스 프로젝트입니다. Dash(macOS 전용 유료 앱)의 오프라인 문서 검색 경험을 Windows/Linux에서도 무료로 제공한다는 점에서 지속적인 수요가 있으며, Flathub·Snap Store를 통한 패키징 개선과 활발한 Discord/Telegram 커뮤니티 운영으로 유지보수가 활발히 이루어지고 있는 점이 꾸준히 주목받는 배경입니다.

### 실용성 평가
바이너리 설치 파일이 제공되어 빌드 없이 바로 사용 가능하며, 성숙도가 높은 장기 운영 프로젝트입니다(REUSE 라이선스 컴플라이언스, CI 빌드체크 등 운영 체계도 잘 갖춰져 있음). 다만 Windows는 10 버전 1809 이상이 필요하고, 직접 빌드 시 Qt WebEngine 등 무거운 의존성 설치가 번거로울 수 있어 패키지 관리자(Flathub/Snap)를 통한 설치를 권장합니다.

---

## 5. [grafana/pyroscope](https://github.com/grafana/pyroscope)

> Continuous Profiling Platform. Debug performance issues down to a single line of code

- **Stars**: 11,690
- **Language**: Go
- **Topics**: continuous-profiling, developer-tools, devops, find-bottlenecks, golang, hacktoberfest, linux, monitoring, observability, performance, profiling, pyroscope, python, ruby
- **License**: AGPL-3.0

### 한줄 요약
Grafana Pyroscope는 애플리케이션의 CPU·메모리·I/O 사용량을 코드 라인 단위까지 추적할 수 있게 해주는 오픈소스 Continuous Profiling 플랫폼입니다.

### 주요 기능
- 애플리케이션의 CPU, 메모리, I/O 등 리소스 사용 패턴을 지속적으로 수집·분석
- 라인 레벨까지 드릴다운 가능한 플레임 그래프(Flame Graph) 시각화 제공
- Pyroscope 2.0부터 Object Storage에 프로파일을 직접 기록하는 신규 아키텍처 도입 (ingester·로컬 디스크 불필요)
- Go, Java, Python, Ruby, Node.js, .NET, Rust 등 다양한 언어 SDK 및 eBPF, OpenTelemetry OTLP 지원
- Grafana Profiles Drilldown(구 Explore Profiles)을 통한 쿼리 없는 직관적 UI 제공

### 사용 시나리오
- 프로덕션 환경에서 CPU·메모리 핫스팟을 사전에 발견해 성능을 최적화하려는 경우
- 장애 발생 시 특정 서비스의 리소스 급증 원인을 라인 단위로 빠르게 디버깅해야 하는 경우
- 마이크로서비스 전반의 리소스 소비 패턴을 지속적으로 모니터링하고 비용을 절감하려는 DevOps/SRE 팀

### 기술 스택
- 주 언어는 Go, Python/Ruby 등 다중 언어 프로파일러(SDK) 지원
- Pyroscope 서버, 클라이언트 SDK, Grafana Profiles Drilldown UI의 3단 구조
- v2 아키텍처는 Write path(오브젝트 스토리지 직접 기록) → Compaction(백그라운드 워커가 세그먼트 병합) → Read path(스토리지 전역 쿼리로 플레임그래프 생성)로 동작
- Docker, Homebrew, 바이너리, Kubernetes/Helm 등 다양한 배포 방식 지원, 라이선스는 AGPL-3.0

### 주목 이유
약 11,690개의 star를 보유한 Grafana 생태계의 핵심 observability 프로젝트로, 최근 **Pyroscope 2.0** 출시가 주요 이슈입니다. v2는 인메모리 ingester와 로컬 디스크 의존성을 제거하고 오브젝트 스토리지에 직접 쓰는 구조로 전환하여 운영 복잡도와 리소스 사용량을 크게 낮췄습니다. v1에서 데이터 손실 없이 마이그레이션 가능하다는 점도 기존 사용자들의 관심을 끌고 있습니다.

### 실용성 평가
Docker 한 줄(`docker run -p 4040:4040 grafana/pyroscope`)로 즉시 실행 가능할 정도로 진입장벽이 낮고, Grafana Cloud/OSS와 Grafana Alloy 등과 긴밀히 통합되어 있어 Grafana 사용 조직이라면 바로 도입하기 좋습니다. 다만 v2로 전환 시 아키텍처 변경에 따른 마이그레이션 검토가 필요하며, AGPL-3.0 라이선스 특성상 SaaS 형태로 재배포할 경우 라이선스 정책을 확인해야 합니다.

---
