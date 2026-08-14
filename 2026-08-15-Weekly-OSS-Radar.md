# Weekly OSS Radar - 2026-08-15

> Auto-generated on 2026-08-15 05:02 KST

---

## 1. [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk)

> An open-source remote desktop application designed for self-hosting, as an alternative to TeamViewer.

- **Stars**: 120,585
- **Language**: Rust
- **Topics**: android, anydesk, dart, flatpak, flutter, flutter-apps, ios, linux, macos, p2p, rdp, remote-control, remote-desktop, rust, rust-lang, teamviewer, vnc, wayland, windows
- **License**: AGPL-3.0

### 한줄 요약

RustDesk는 데이터와 중계 인프라를 직접 통제할 수 있는 Rust 기반의 오픈소스 원격 데스크톱 애플리케이션으로, TeamViewer와 AnyDesk의 self-hosted 대안입니다.

### 주요 기능

- 별도 설정 없이 바로 사용할 수 있으며, 공식 rendezvous/relay 서버와 자체 구축 서버를 모두 지원합니다.
- TCP hole punching을 통한 P2P 직접 연결과 relay 연결을 상황에 맞게 처리합니다.
- 원격 화면 제어, 키보드·마우스 입력, 오디오, 클립보드 공유, 파일 전송을 제공합니다.
- Windows, macOS, Linux, Android, iOS와 Flutter Web 등 폭넓은 환경을 지원합니다.
- TCP Tunneling, 연결 관리, 직접 제작한 rendezvous/relay 서버 연동이 가능합니다.

### 사용 시나리오

기업 내부 PC 원격 지원, 재택근무 환경 접속, 개인 장비 관리처럼 세션과 연결 데이터를 외부 SaaS에 맡기기 어려운 상황에 적합합니다. 자체 서버를 배포하면 조직의 보안 정책과 네트워크 구조에 맞춰 원격지원 체계를 운영할 수 있으며, 소규모 사용자는 제공 서버와 배포 바이너리로 빠르게 시작할 수 있습니다.

### 기술 스택

핵심 로직은 Rust로 작성됐고 GUI는 Flutter와 Dart를 사용하며, 기존 Sciter UI는 deprecated 상태입니다. 화면 캡처는 `scrap`, 입력 제어는 `enigo`, 직렬화·통신에는 protobuf와 TCP/UDP 계층을 활용합니다. 영상·음성 처리를 위해 libvpx, libyuv, Opus, AOM을 사용하며 vcpkg, Cargo, Docker 기반 빌드를 지원합니다. 라이선스는 AGPL-3.0입니다.

### 주목 이유

120,585 Stars를 확보한 대형 오픈소스 프로젝트로, SaaS 의존 축소와 데이터 주권, self-hosting 수요가 커지는 흐름에 잘 맞습니다. Rust의 안정성과 Flutter의 다중 플랫폼 UI를 결합하고, 상용 원격제어 도구를 대체할 만큼 지원 범위가 넓다는 점이 지속적인 관심의 배경입니다.

### 실용성 평가

공식 Release, Nightly Build, F-Droid, Flathub 배포판이 있어 일반 사용자는 즉시 활용할 수 있습니다. 코드 구조와 플랫폼 지원, 커뮤니티 규모를 보면 성숙도가 높은 편이지만, 직접 빌드할 때는 C++ 도구chain과 다수의 네이티브 라이브러리가 필요해 진입 장벽이 있습니다. 운영 환경에서는 AGPL-3.0 의무, 자체 서버의 보안 설정, 무단 접근 방지 정책을 반드시 검토해야 합니다.

---

## 2. [OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut)

> The open-source CapCut alternative

- **Stars**: 83,067
- **Language**: TypeScript
- **Topics**: editor, oss, videoeditor
- **License**: MIT

### 한줄 요약
OpenCut은 CapCut을 대체하는 것을 목표로 웹·데스크톱·모바일을 지원하는 MIT 라이선스 기반의 무료 오픈소스 영상 편집기입니다.

### 주요 기능
- 하나의 Rust core와 코드베이스를 활용한 브라우저·데스크톱·모바일 지원
- Editor API 및 scripting tab을 통한 편집 기능 확장
- plugin-first architecture 기반의 서드파티 플러그인 지원
- MCP server를 활용한 AI agent 연동
- headless mode 기반 자동화·일괄 렌더링

### 사용 시나리오
콘텐츠 제작자는 상용 영상 편집 서비스 대신 소스가 공개된 도구로 영상을 편집할 수 있습니다. 개발자는 Editor API와 플러그인을 이용해 전용 편집 기능을 추가하고, MCP server나 headless mode를 연결해 AI 기반 영상 제작, 반복 작업 자동화, 대량 렌더링 파이프라인을 구축할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며, 새 버전은 미디어 처리와 멀티플랫폼 지원을 위한 Rust core를 중심으로 재설계되고 있습니다. monorepo 작업 실행에는 moon, 개발 도구 버전 고정에는 proto를 사용합니다. 개발 서버는 web이 `localhost:5173`, API가 `localhost:8787`에서 실행되며 별도의 desktop 앱도 포함합니다.

### 주목 이유
83,067 stars를 확보한 대형 프로젝트로, 높은 비용이나 폐쇄적인 생태계에 종속되지 않는 CapCut 대안을 원하는 수요와 맞닿아 있습니다. 특히 AI agent 연동, 플러그인 생태계, 자동 렌더링을 처음부터 고려한 전면 재작성 방향이 최근 AI 기반 콘텐츠 제작 및 오픈소스 creator tools 흐름과 잘 부합합니다.

### 실용성 평가
라이선스가 MIT라 활용 제약은 낮지만, 현재 레포지토리는 아키텍처를 설계하며 처음부터 다시 작성하는 단계입니다. 외부 기여도 아직 받지 않으며 새 버전은 `new.opencut.app`에서 개발 중이므로 즉시 안정적인 편집이 필요하다면 기존 `opencut-classic`과 `opencut.app`을 사용하는 편이 적절합니다. 장기적인 확장성은 높지만 현시점에는 API 변경, 기능 미완성, 배포 안정성을 주의해야 합니다.

---

## 3. [ToolJet/ToolJet](https://github.com/ToolJet/ToolJet)

> ToolJet is the open-source foundation of ToolJet AI - the enterprise app generation platform for building internal tools, dashboard, business applications, workflows and AI agents 🚀

- **Stars**: 38,988
- **Language**: JavaScript
- **Topics**: ai-app-builder, docker, hacktoberfest, internal-applications, internal-project, internal-tool, internal-tools, javascript, kubernetes, low-code, low-code-development-platform, low-code-framework, no-code, nodejs, reactjs, self-hosted, typescript, web-development-tools, workflow-automation
- **License**: AGPL-3.0

### 한줄 요약
ToolJet은 내부 도구, 대시보드, 업무 애플리케이션, 워크플로 및 AI agent를 시각적으로 구축·배포할 수 있는 오픈소스 low-code 플랫폼입니다.

### 주요 기능
- Table, Chart, Form 등 60개 이상의 반응형 UI component와 drag-and-drop builder를 제공합니다.
- ToolJet Database와 80개 이상의 database, API, SaaS 및 object storage 연동을 지원합니다.
- Multi-page app, 실시간 공동 편집, inline comment와 세분화된 접근 제어를 제공합니다.
- 애플리케이션 내부에서 JavaScript와 Python을 실행하고 ToolJet CLI로 plugin·connector를 확장할 수 있습니다.
- Docker, Kubernetes, AWS, GCP, Azure 등 다양한 환경에 self-hosting할 수 있습니다.

### 사용 시나리오
운영 대시보드, 관리자 페이지, 사내 승인 시스템, CRM·재고 관리 도구처럼 여러 데이터 소스를 연결해야 하는 업무용 앱을 빠르게 만들 때 적합합니다. Enterprise 제품인 ToolJet AI를 사용하면 자연어 기반 앱·query 생성, AI debugging과 workflow 자동화 agent까지 구현할 수 있습니다.

### 기술 스택
주 언어는 JavaScript이며 ReactJS, TypeScript, Node.js 생태계를 기반으로 합니다. 시각적 frontend builder, 내장 database, 외부 data source connector로 구성되며 Docker image와 Helm/Kubernetes 배포를 지원합니다. 데이터는 proxy를 거쳐 처리되고 AES-256-GCM 암호화를 적용합니다. 라이선스는 AGPL-3.0입니다.

### 주목 이유
GitHub star 38,988개를 확보한 대표적인 오픈소스 internal tool builder입니다. 기존 low-code 수요에 생성형 AI와 agent 기반 업무 자동화 흐름이 결합되면서 활용 범위가 넓어졌고, 60개 이상의 component와 80개 이상의 연동, 폭넓은 self-hosting 선택지가 높은 관심을 뒷받침합니다.

### 실용성 평가
Community Edition만으로도 일반적인 내부 도구를 즉시 개발할 수 있고 Cloud와 Docker quickstart가 있어 도입 장벽도 낮습니다. 운영 환경에서는 최신판보다 보안 패치와 성능 개선이 제공되는 LTS version 사용이 권장됩니다. 다만 AI App Generation, GitSync·CI/CD, audit log, 고급 RBAC 등은 Enterprise 기능이며, AGPL-3.0의 소스 공개 의무와 `linux/amd64` 중심의 예제 설정도 도입 전에 검토해야 합니다.

---

## 4. [hoothin/UserScripts](https://github.com/hoothin/UserScripts)

> Greasemonkey scripts ( Pagetual / Picviewer CE+ / DownloadAllContent ) 油猴腳本集 ユーザースクリプト集

- **Stars**: 4,252
- **Language**: JavaScript
- **Topics**: add-on, auto-scroll, autopager, autopagerize, chrome-extension, firefox-addon, greasemonkey, hoverzoom, image-downloader, image-enlarger, image-zoomer, infinite-scroll, infinite-scrolling, novel-downloader, picture-download, picture-gallery, productivity, tampermonkey, userscript, zoom-images

### 한줄 요약
hoothin/UserScripts는 웹 탐색·검색·이미지 감상·콘텐츠 저장을 편리하게 만드는 Greasemonkey/Tampermonkey용 JavaScript 사용자 스크립트 모음입니다.

### 주요 기능
- **Pagetual**: 다음 페이지를 자동으로 불러와 일반 페이지를 무한 스크롤 방식으로 탐색
- **Picviewer CE+**: 웹 이미지 확대, 회전, 팝업 보기와 일괄 저장 지원
- **DownloadAllContent**: 현재 페이지의 본문을 추출·저장하며 웹소설 다운로드에 특화
- **SearchJumper**: 선택한 텍스트나 이미지를 Google, Bing 및 사용자 지정 검색 엔진에서 즉시 검색
- 간체·번체 변환, 체크박스 일괄 선택, 코드 강조, Steam 평점 통합 등 다양한 보조 도구 제공

### 사용 시나리오
검색 결과나 게시판을 페이지 이동 없이 연속 탐색하거나, 이미지 중심 사이트에서 원본 이미지를 빠르게 확인·수집할 때 유용합니다. 연재 소설과 긴 문서를 오프라인으로 보관하려는 사용자, 반복적인 웹 조작을 줄이고 싶은 연구자와 콘텐츠 수집자에게도 적합합니다.

### 기술 스택
주 언어는 **JavaScript**이며, 브라우저의 사용자 스크립트 실행 환경인 **Greasemonkey**와 **Tampermonkey**를 기반으로 합니다. Chrome·Firefox·Edge를 지원하고, 기능별 스크립트가 독립된 디렉터리로 구성된 도구 모음형 구조입니다. 저장소 정보에는 라이선스가 비어 있지만 README 배지는 **MIT**로 표시되어 있으므로 실제 사용 전 라이선스 파일을 확인할 필요가 있습니다.

### 주목 이유
현재 **4,252 Stars**를 확보했으며, `infinite-scroll`, `image-downloader`, `novel-downloader`, `productivity`처럼 수요가 꾸준한 기능을 한 저장소에서 제공합니다. 별도 확장 프로그램 설치보다 가볍게 웹 동작을 맞춤화하려는 흐름과 잘 맞고, 여러 언어권을 고려한 스크립트 구성도 접근성을 높입니다. 다만 제공된 자료만으로 이번 주의 구체적인 Star 증가량은 확인하기 어렵습니다.

### 실용성 평가
핵심 스크립트는 목적이 명확해 Tampermonkey 사용 경험이 있다면 즉시 적용하기 쉽습니다. 반면 사용자 스크립트는 대상 사이트의 DOM 변경으로 갑자기 오작동할 수 있으며, 콘텐츠 다운로드 기능은 사이트 이용약관과 저작권을 확인해야 합니다. 설치 전 스크립트 권한과 외부 통신 코드를 검토하고, 필요한 기능만 선택적으로 사용하는 것이 안전합니다.

---

## 5. [Q00/ouroboros](https://github.com/Q00/ouroboros)

> Agent OS: the agent gets smarter on its own. We just hold the line: the grading command and expected result never make it into the success contract we hand it. Interview-gated, staged evaluation, budgeted evolution loop. MCP server, 13 runtimes: Claude Code, Codex CLI, Gemini CLI, OpenCode, Copilot, Kiro and more.

- **Stars**: 5,412
- **Language**: Python
- **Topics**: agent-os, agentic-ai, ai-agent, ai-coding-agent, claude-code, cli, codex, coding-agent, developer-tools, github-copilot, llm-evaluation, llm-orchestration, llm-runtime, loop-engineering, mcp, mcp-server, opencode, prompt-engineering, socratic-method, spec-driven-development
- **License**: MIT

### 한줄 요약
Ouroboros는 모호한 개발 요구를 명세로 고정하고, 실행·평가·개선 과정을 반복해 검증 가능한 AI 코딩 작업으로 만드는 로컬 우선 Agent OS입니다.

### 주요 기능
- Socratic interview로 숨은 가정과 요구사항을 찾아내며, 모호성 점수가 0.2 이하일 때 Seed 명세를 생성합니다.
- Interview → Seed → Execute → Evaluate → Evolve 순환 구조로 작업을 반복 개선하고, 온톨로지 유사도 0.95 이상에서 수렴합니다.
- Mechanical → Semantic → Multi-Model Consensus의 3단계 평가로 결과를 자동 검증합니다.
- MCP server와 어댑터를 통해 Claude Code, Codex CLI, Gemini CLI, OpenCode, Copilot 등 13개 런타임을 지원합니다.
- EventStore 기반 이벤트 소싱으로 실행 이력, 체크포인트, 재시작 후 복구와 재현성을 제공합니다.

### 사용 시나리오
요구사항이 불명확한 신규 서비스 개발, 기존 코드베이스 개선, 장시간 자율 코딩, PR·릴리스 같은 반복 업무에 적합합니다. 특히 여러 AI 코딩 도구에서 동일한 명세와 평가 정책을 유지하거나, 세션이 끊겨도 작업 계보를 이어가야 할 때 유용합니다.

### 기술 스택
Python 기반이며 Python 3.12 이상이 필요합니다. Typer CLI, SQLAlchemy·aiosqlite 영속성, LiteLLM 기반 다중 모델 연동, MCP client/server, Textual TUI를 선택적으로 사용합니다. Seed·Ledger·Runtime을 중심으로 한 계층형 구조이며 MIT License로 배포됩니다.

### 주목 이유
5,412 stars를 확보했고 Trendshift에도 노출될 만큼 관심이 높습니다. 단순 프롬프트 개선을 넘어 명세 고정, 비용 등급별 모델 라우팅, 평가 결과의 피드백, 실행 재현성을 하나의 운영 계층으로 묶었다는 점이 차별점입니다. 다양한 AI 코딩 CLI를 통합하려는 최근 흐름과도 맞닿아 있습니다.

### 실용성 평가
PyPI, pipx, uv, Homebrew와 설치 스크립트를 제공해 시험 도입은 쉽습니다. 다만 MCP server는 0.51.1 이상을 권장하며, LiteLLM 포함 프로필은 Python 3.12~3.13으로 제한됩니다. 모델 호출 비용과 13개 런타임별 설정 차이도 확인해야 합니다. 기능 범위는 성숙해 보이지만 빠르게 변화하는 도구이므로 핵심 업무에는 소규모 프로젝트에서 검증한 뒤 적용하는 편이 안전합니다.

---
