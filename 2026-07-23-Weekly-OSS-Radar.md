# Weekly OSS Radar - 2026-07-23

> Auto-generated on 2026-07-23 00:56 KST

---

## 1. [Zettlr/Zettlr](https://github.com/Zettlr/Zettlr)

> Your One-Stop Publication Workbench

- **Stars**: 13,285
- **Language**: TypeScript
- **Topics**: desktop, docx, electron, html, languages, libreoffice, linux, macos, markdown, nodejs, office, offline, pandoc, pdf, productivity, windows, zettlr
- **License**: GPL-3.0

### 한줄 요약
Zettlr는 Markdown 기반 집필, 지식 관리, 인용, 내보내기를 한곳에서 처리하는 크로스플랫폼 오픈소스 출판 워크벤치입니다.

### 주요 기능
- Markdown 문서 작성과 Zettelkasten 방식의 지식 관리 지원
- Zotero, JabRef 등 참고문헌 관리자와 연동되는 citation 기능
- Pandoc, LaTeX, Textbundle 기반 PDF, Word, HTML 등 다양한 출판 포맷 내보내기
- 전문 집필 환경을 위한 LaTeX 및 Word 템플릿, snippets, custom CSS, dark mode 제공
- 강력한 full-text search와 다국어 UI, 코드 하이라이팅 지원

### 사용 시나리오
Zettlr는 논문, 보고서, 책, 기술 문서처럼 긴 글을 체계적으로 작성해야 하는 연구자, 학생, 작가, 개발자에게 적합합니다. Markdown으로 초안을 작성하고, Zotero 같은 도구에서 참고문헌을 가져오며, 최종 결과물을 학교나 출판사 요구에 맞춰 PDF, DOCX, HTML 등으로 변환해야 하는 워크플로에 잘 맞습니다. 오프라인 중심의 개인 지식 저장소나 Zettelkasten 노트 앱으로도 활용할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며, Electron 기반 데스크톱 앱입니다. 프론트엔드는 Vue.js 3.x와 Pinia, 에디터는 CodeMirror 6.x를 사용합니다. 빌드에는 Node.js 22 이상, Yarn, Webpack 5.x, Electron Forge, Electron Builder가 필요합니다. 아키텍처는 Electron main process가 서버처럼 동작하고, 각 window가 SPA renderer로 구성되며 IPC를 통해 통신하는 구조입니다.

### 주목 이유
Zettlr는 GitHub Stars 13,285개를 보유한 성숙한 FOSS 프로젝트이며, `desktop`, `markdown`, `pandoc`, `pdf`, `productivity`, `office` 등 생산성·출판 관련 핵심 토픽을 폭넓게 다룹니다. AI 글쓰기 도구가 확산되는 상황에서도, 로컬 파일 기반·privacy-first·오프라인 중심의 전문 집필 도구에 대한 수요가 꾸준하다는 점에서 의미가 큽니다.

### 실용성 평가
macOS Intel/Apple Silicon, Windows x64, Debian/Ubuntu, Fedora/Red Hat, AppImage 등 주요 플랫폼용 설치 파일을 제공해 즉시 사용성이 높습니다. Homebrew, Flathub, Chocolatey, Arch Linux 등 패키지 매니저 지원도 장점입니다. 다만 모든 export 기능을 활용하려면 LaTeX 설치가 필요할 수 있고, 소스 빌드는 native C++ 모듈과 OS별 toolchain 준비가 필요합니다. 라이선스는 GPL-3.0입니다.

---

## 2. [zealdocs/zeal](https://github.com/zealdocs/zeal)

> Offline documentation browser. Your personal reference library, searchable in an instant.

- **Stars**: 12,720
- **Language**: C++
- **Topics**: api, api-documentation, dash, desktop-application, developer-tools, docs, docset, documentation, documentation-tool, linux, offline, qt, reference, windows, zeal
- **License**: GPL-3.0

### 한줄 요약
Zeal은 개발자가 여러 기술 문서를 로컬에 내려받아 인터넷 없이도 즉시 검색할 수 있는 C++ 기반 오프라인 문서 브라우저입니다.

### 주요 기능
- Dash와 동일한 docset 형식을 지원해 다양한 API 문서를 재사용 가능
- `cpp:vector`, `python,django:string`처럼 docset별 검색 범위 필터링 지원
- 명령줄에서 `zeal python:pprint` 형태로 바로 검색 실행 가능
- File → Docset Library에서 필요한 문서를 선택해 다운로드
- Windows, Linux/BSD 계열에서 사용할 수 있는 데스크톱 애플리케이션 제공

### 사용 시나리오
인터넷 연결이 불안정한 환경에서 개발하거나, 브라우저 탭을 여러 개 열지 않고 언어·프레임워크 문서를 빠르게 검색해야 할 때 유용합니다. 예를 들어 C++ STL, Python 표준 라이브러리, Django API 문서를 로컬에 받아두고 IDE 옆에 띄워 즉시 참조하는 방식으로 쓸 수 있습니다.

### 기술 스택
주 언어는 C++이며, UI와 렌더링에는 Qt 6.4.2 이상을 사용합니다. 필수 Qt 모듈은 Qt Base 외에 Svg, WebEngine이며, 빌드 도구로 CMake와 Ninja를 사용합니다. 문서 압축 처리에는 libarchive, 색인·메타데이터 저장에는 SQLite가 쓰입니다. Linux/BSD에서는 extra-cmake-modules가 필요하고, X11 환경에서는 libxkbcommon, xcb-util-keysyms가 추가로 필요합니다.

### 주목 이유
Zeal은 GitHub Stars 12,720개를 보유한 성숙한 개발자 도구로, AI 코딩 도구가 확산되는 흐름 속에서도 “빠르고 신뢰 가능한 로컬 레퍼런스”라는 명확한 가치를 제공합니다. Dash docset 호환성 덕분에 기존 생태계를 활용할 수 있고, 오프라인·검색 중심 워크플로는 보안 환경이나 집중 개발 환경에서 여전히 강점이 큽니다.

### 실용성 평가
즉시 사용 가능한 수준의 완성도를 갖췄으며 Flathub, Snap Store, Windows 바이너리 등 설치 경로도 잘 마련되어 있습니다. 다만 라이선스가 GPL-3.0이므로 재배포나 제품 통합 시 조건을 확인해야 합니다. 최신 문서 품질은 각 docset의 유지 상태에 좌우될 수 있습니다.

---

## 3. [espanso/espanso](https://github.com/espanso/espanso)

> A Privacy-first, Cross-platform Text Expander written in Rust

- **Stars**: 14,136
- **Language**: Rust
- **Topics**: espanso, linux, macos, productivity, productivity-tools, rust, text-expander, windows
- **License**: GPL-3.0

### 한줄 요약
espanso는 Rust로 작성된 privacy-first, cross-platform Text Expander로, 사용자가 입력한 trigger를 감지해 문장, 코드 조각, 날짜, 이미지, 스크립트 실행 결과 등으로 자동 확장해 주는 생산성 도구입니다.

### 주요 기능
- Windows, macOS, Linux를 모두 지원하며 거의 모든 프로그램에서 system-wide로 동작
- `:hello` 같은 trigger를 YAML 기반 설정으로 문장, 코드 snippet, emoji, 이미지로 확장
- Search Bar, Forms, Regex triggers, app-specific configurations 제공
- custom scripts와 shell commands 실행을 통한 동적 텍스트 생성 지원
- espanso hub와 built-in package manager로 확장 패키지 설치 가능

### 사용 시나리오
반복 이메일 답변, 고객지원 문구, 개발용 boilerplate 코드, 자주 쓰는 CLI 명령, 개인 맞춤 자동교정, 날짜 템플릿, emoji 입력을 빠르게 처리할 때 유용합니다. 특정 앱에서만 다른 치환 규칙을 적용할 수 있어 개발자, 운영자, 작가, CS 담당자 모두에게 맞습니다.

### 기술 스택
핵심 언어는 Rust이며 빠르고 안정적인 로컬 실행을 지향합니다. 설정은 file-based YAML 구조이고, Linux 포트에는 libxdo, xclip, Wayland 포트에는 libxkbcommon, wl-clipboard가 사용됩니다. GUI에는 wxWidgets를 활용하며, 라이선스는 GPL-3.0입니다.

### 주목 이유
espanso는 14,136 stars를 가진 성숙한 오픈소스 생산성 도구입니다. 최근 개발 워크플로에서 “로컬 우선”, “개인 자동화”, “텍스트 입력 효율화” 수요가 커지는 흐름과 잘 맞습니다. 특히 100% local, no tracking을 강조해 클라우드 기반 자동화 도구에 부담을 느끼는 사용자에게 매력적입니다.

### 실용성 평가
즉시 사용 가능한 수준의 문서, 공식 website, Discord, Subreddit, issue tracker, espanso hub 생태계를 갖추고 있습니다. 다만 system-wide 입력 후킹 특성상 OS 권한 설정이 필요할 수 있고, Wayland 지원은 README상 experimental로 표시되어 Linux 환경에서는 확인이 필요합니다. GPL-3.0 라이선스도 배포 형태에 따라 검토해야 합니다.

---

## 4. [getpaseo/paseo](https://github.com/getpaseo/paseo)

> Orchestrate multiple coding agents from desktop and mobile

- **Stars**: 11,116
- **Language**: TypeScript
- **Topics**: ade, agents, android, claude-code, codex, copilot, developer-tools, hermes, ios, linux, mobile, opencode, orchestration, pi, windows
- **License**: NOASSERTION

### 한줄 요약
Paseo는 Claude Code, Codex, Copilot, OpenCode, Pi 같은 여러 coding agent를 하나의 self-hosted 인터페이스에서 데스크톱·모바일·CLI로 병렬 실행하고 관리하는 TypeScript 기반 오케스트레이션 도구입니다.

### 주요 기능
- 로컬 daemon을 통해 사용자의 개발 환경에서 agent 프로세스 실행
- Claude Code, Codex, Copilot, OpenCode, Pi 등 multi-provider 지원
- iOS, Android, desktop, web, CLI를 넘나드는 cross-device 워크플로우
- QR pairing, WebSocket API, remote daemon 접속으로 모바일 제어 가능
- telemetry, tracking, forced login이 없는 privacy-first 설계

### 사용 시나리오
개발자가 Claude로 설계하고 Codex로 구현하거나, 여러 agent에 테스트·리팩터링·문서화 작업을 병렬로 맡길 때 유용합니다. 책상 앞에서는 desktop app으로 작업을 시작하고, 이동 중에는 모바일에서 진행 상황을 확인하거나 후속 지시를 보낼 수 있습니다. 서버나 원격 워크스테이션에서는 `npm install -g @getpaseo/cli` 후 `paseo`를 실행해 headless 환경으로 운용할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 monorepo 구조입니다. `packages/server`는 daemon, WebSocket API, MCP server를 담당하고, `packages/app`은 Expo 기반 iOS·Android·web client, `packages/desktop`은 Electron app, `packages/cli`는 terminal workflow를 제공합니다. Docker 실행도 지원하며 기본 포트는 `6767`입니다.

### 주목 이유
현재 GitHub Stars가 **11,116개**로, coding agent를 “하나씩 쓰는 도구”에서 “여러 agent를 조율하는 작업 환경”으로 확장하려는 흐름과 맞닿아 있습니다. Claude Code, Codex, Copilot 등 agent CLI가 빠르게 늘어나는 상황에서 provider별 UI와 실행 방식을 통합하려는 수요가 커지고 있어 developer-tools, mobile, orchestration 토픽에서 주목도가 높습니다.

### 실용성 평가
설치 경로가 desktop app, CLI, Docker로 나뉘어 있어 바로 시험해 보기 쉽고, 기존 agent CLI 자격 증명을 그대로 활용하는 점이 실용적입니다. 다만 solo maintainer 프로젝트이며 README에도 GitHub Issues 대응이 매일 이루어지지 않을 수 있다고 명시되어 있어, 업무 핵심 인프라로 쓰기 전에는 장애 대응 방식과 보안 설정을 검증해야 합니다. README 상단 라이선스 메타데이터는 NOASSERTION으로 보이지만 본문에는 **AGPL-3.0**이 명시되어 있어 배포·수정 시 라이선스 확인이 필요합니다.

---

## 5. [grafana/pyroscope](https://github.com/grafana/pyroscope)

> Continuous Profiling Platform. Debug performance issues down to a single line of code

- **Stars**: 11,569
- **Language**: Go
- **Topics**: continuous-profiling, developer-tools, devops, find-bottlenecks, golang, hacktoberfest, linux, monitoring, observability, performance, profiling, pyroscope, python, ruby
- **License**: AGPL-3.0

### 한줄 요약
Grafana Pyroscope는 애플리케이션의 CPU, memory, I/O 병목을 코드 한 줄 수준까지 추적하는 Go 기반 continuous profiling platform입니다.

### 주요 기능
- CPU, memory, I/O 사용량을 지속적으로 수집해 flame graph와 Profiles Drilldown으로 시각화
- Pyroscope SDK, Grafana Alloy, OTLP, OpenTelemetry eBPF profiler를 통한 다양한 프로파일 수집 방식 지원
- Go, Java, Python, Ruby, Node.js, .NET, Rust, eBPF 등 주요 런타임과 통합
- Pyroscope 2.0의 v2 architecture로 object storage에 직접 profile을 기록
- Docker, Homebrew, binary, Kubernetes/Helm 배포 지원

### 사용 시나리오
대규모 서비스에서 지연 시간 증가, CPU 급증, memory 사용량 증가 같은 성능 문제를 원인 코드까지 추적할 때 유용합니다. 사전 최적화 관점에서는 리소스 사용량을 줄이고, 장애 대응 관점에서는 운영 중인 서비스의 병목을 빠르게 좁혀볼 수 있습니다. Grafana를 이미 쓰는 팀이라면 Profiles Drilldown을 통해 로그·메트릭·트레이스와 함께 프로파일링 데이터를 분석하는 흐름에 자연스럽게 붙일 수 있습니다.

### 기술 스택
주 언어는 Go이며 GitHub star는 11,569개입니다. 서버는 profiling data 저장·처리·쿼리를 담당하고, 클라이언트 계층은 SDK push, Grafana Alloy pull/push, OTLP 수집을 지원합니다. v2 architecture는 in-memory ingester와 local disk 의존을 줄이고 profile을 object storage에 직접 기록하며, background compaction-worker가 작은 segment를 block으로 병합합니다. 라이선스는 AGPL-3.0입니다.

### 주목 이유
Pyroscope 2.0에서 v2 architecture가 기본값이 된 점이 핵심 변화입니다. object storage 중심 구조는 대규모 운영에서 리소스 사용량과 운영 복잡도를 낮추는 방향이며, OpenTelemetry와 eBPF 기반 관측성 흐름과도 맞물립니다. 성능 비용을 지속적으로 측정하려는 DevOps·observability 팀에게 시의성이 큽니다.

### 실용성 평가
Docker 한 줄(`docker run -it -p 4040:4040 grafana/pyroscope`)로 로컬 실행이 가능하고 Grafana Cloud/OSS와 연동성이 좋아 즉시 시험해보기 쉽습니다. 다만 production에서는 profile 데이터 보관 비용, object storage 구성, AGPL-3.0 라이선스 조건, v1에서 v2로의 migration guide 검토가 필요합니다.

---
