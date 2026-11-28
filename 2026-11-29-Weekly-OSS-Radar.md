# Weekly OSS Radar - 2026-11-29

> Auto-generated on 2026-11-29 05:02 KST

---

## 1. [matt1398/claude-devtools](https://github.com/matt1398/claude-devtools)

> The missing DevTools for Claude Code — inspect session logs, tool calls, token usage, subagents, and context window in a visual UI. Free, open source.

- **Stars**: 4,055
- **Language**: TypeScript
- **Topics**: ai, ai-agent, ai-debugging, ai-tools, anthropic, claude, claude-code, claude-code-tools, debugging, desktop-app, developer-tools, devtools, electron, llm, macos-app, observability, open-source, session-viewer, token-usage, typescript
- **License**: MIT

### 한줄 요약
**claude-devtools**는 `~/.claude/`에 저장된 Claude Code 세션 로그를 읽어 도구 호출, 토큰 사용량, 서브에이전트, 컨텍스트 윈도우를 시각적 UI로 보여주는 무료 오픈소스 디버깅 도구입니다.

### 주요 기능
- **컨텍스트 재구성**: 턴별 토큰 사용량을 CLAUDE.md, skills, @-mention 파일, tool I/O, thinking, team overhead, user text의 7개 카테고리로 나눠 보여줍니다.
- **Tool Call Inspector**: 구문 강조된 Read 결과, 인라인 Edit diff, Bash 출력을 확인할 수 있습니다.
- **서브에이전트·팀 트리**: 에이전트별 실행 트리, 토큰, 소요 시간, 비용을 재귀적으로 보여줍니다.
- **Compaction 시각화와 알림**: 컨텍스트가 압축되는 시점을 보여주고, `.env` 접근이나 높은 토큰 사용 같은 이벤트를 알립니다.
- **기타**: SSH 원격 세션, Cmd+K 검색, 멀티 패널, Project Memory 뷰어, Markdown/JSON 내보내기를 지원합니다.

### 사용 시나리오
- Claude Code가 어떤 파일을 읽고 수정했는지 정확히 추적할 때 사용합니다.
- "Claude가 왜 앞의 내용을 잊었는지"를 compaction 시점으로 분석할 때 유용합니다.
- 토큰 비용이 큰 원인을 파악해 CLAUDE.md나 skills를 최적화할 때 씁니다.
- 원격 서버의 세션을 SSH로 점검하거나, Docker로 서버에 띄워 팀이 공유할 때도 쓸 수 있습니다.

### 기술 스택
- **TypeScript** 기반 **Electron** 데스크톱 앱입니다. Node.js 20+와 pnpm 10+가 필요합니다.
- Electron 없이 Node.js 서버로도 실행할 수 있습니다. Docker 기본 포트는 3456입니다.
- Claude Code를 감싸지 않고 로그 파일만 읽습니다. 별도 설정이나 API 키가 필요 없습니다.
- 스탠드얼론 서버는 외부 네트워크 호출이 없습니다. IPC 입력은 경로 검증으로 제한합니다.

### 주목 이유
Claude Code v2.1.20 이후 출력이 `Read 3 files` 같은 요약으로 바뀌면서 불만이 커졌습니다. `--verbose`는 노이즈가 많아 그 중간을 채워주는 도구로 주목받고 있습니다. 현재 **4,055 stars**이고, Awesome Claude Code에 소개되었습니다. AI 에이전트 observability 트렌드와도 맞닿아 있습니다.

### 실용성 평가
- macOS, Linux, Windows 설치 파일과 Homebrew, Docker를 지원해 바로 쓸 수 있습니다. 라이선스는 MIT입니다.
- 읽기 전용이라 기존 워크플로에 영향이 없고 위험이 낮습니다.
- 주의할 점은 두 가지입니다. Claude Code 로그 포맷이 바뀌면 호환성이 깨질 수 있습니다. 미서명 앱이라 macOS와 Windows에서 첫 실행 시 경고가 뜰 수 있습니다.
- Claude Code 사용자라면 도입 가치가 높습니다.

---

## 2. [Gimanh/taskview-community](https://github.com/Gimanh/taskview-community)

> TaskView is a self-hosted project and task management platform focused on clarity, ownership, and control. TaskView is built for teams that want a transparent, self-hosted alternative to SaaS task managers.

- **Stars**: 1,736
- **Language**: TypeScript
- **Topics**: graphview, kanban-board, nodejs, productivity, project-management, self-hosted, task, task-management, task-manager, todoapp
- **License**: NOASSERTION

### 한줄 요약
TaskView는 소프트웨어 팀을 위해 칸반 보드, 커스텀 워크플로, 개발자 연동, 분석, MCP 기반 AI 자동화를 하나로 묶은 self-hosted 프로젝트·태스크 관리 플랫폼입니다.

### 주요 기능
- 프로젝트·리스트·중첩 서브태스크, 커스텀 칸반 보드와 상태, 의존성 그래프, 스프린트, 반복 태스크를 지원합니다.
- SAML 2.0, OpenID Connect, SCIM 프로비저닝, 세분화된 권한과 범위 지정 API 토큰(`tvk_`)을 제공합니다.
- GitHub·GitLab 연동, 서명된 Webhook, TypeScript API 클라이언트(`taskview-api`), 공개 HTTP API를 갖추고 있습니다.
- 시간 추적(청구/비청구), 워크로드·생산성 분석, 수입·지출 리포트를 제공합니다.
- `taskview-mcp` 서버로 Claude Code, Cursor 등 MCP 클라이언트가 태스크를 조회·생성·수정할 수 있습니다.

### 사용 시나리오
데이터 소유권이나 사내 인프라 운영이 필요한 스타트업, 에이전시, 개발팀이 Jira 같은 SaaS 대신 쓰기에 적합합니다. AI 에이전트에 태스크 관리를 맡기고 싶은 개발자나 개인 프로젝트 관리용으로도 쓸 수 있습니다. 웹, iOS, Android 앱을 모두 지원합니다.

### 기술 스택
- 프론트엔드는 Vue, Nuxt UI, TypeScript이고 모바일은 Capacitor를 사용합니다.
- 백엔드는 Node.js와 Express, DB는 PostgreSQL과 Drizzle ORM입니다.
- 개발 환경에서는 Bun과 pnpm을 사용하고 Docker로 배포합니다.
- 구조는 api, web, taskview-packages(api, db-schemas, mcp)로 나뉜 모노레포이며, 전체가 단일 버전을 공유합니다.

### 주목 이유
star가 1,736개이고 토픽은 kanban-board, self-hosted, task-management입니다. SaaS 의존을 줄이려는 self-hosted 수요와, MCP를 통해 AI 에이전트로 업무를 자동화하는 흐름이 맞물려 주목받는 것으로 보입니다. SSO·SCIM 같은 엔터프라이즈 기능을 갖춘 점도 특징입니다.

### 실용성 평가
Docker Compose로 바로 배포할 수 있고 문서와 모바일 앱, npm 패키지도 갖췄습니다. 다만 주의할 점이 있습니다.
- 라이선스가 OSI 인증 오픈소스가 아니라 Source-Available입니다. 호스팅 SaaS 제공과 경쟁 제품 개발은 금지되어 있습니다.
- 활발히 개발 중이라 릴리스 사이에 DB 마이그레이션이나 breaking change가 있을 수 있습니다. 업데이트 전에 백업이 필요합니다.
- 구버전 설치본에는 공개된 기본 비밀번호 계정이 남아 있을 수 있으니 확인해야 합니다.
- 플러그인 시스템과 데스크톱 앱은 아직 로드맵 단계입니다.

---

## 3. [OlaProeis/Ferrite](https://github.com/OlaProeis/Ferrite)

> A fast, lightweight text editor for Markdown, JSON, YAML, and TOML files. Built with Rust and egui for a native, responsive experience.

- **Stars**: 1,927
- **Language**: Rust
- **Topics**: cross-platform, editor, egui, json, markdown, markdown-editor, mermaid, native-app, productivity, rust, text-editor, wysiwyg, yaml
- **License**: MIT

### 한줄 요약
Ferrite는 Rust와 egui로 만든 가볍고 빠른 네이티브 에디터입니다. Markdown, JSON, YAML, TOML, CSV 파일을 다루고, WYSIWYG 편집과 Mermaid 렌더링을 지원합니다. 라이선스는 MIT이고 star는 1,927개입니다.

### 주요 기능
- **WYSIWYG Markdown 편집**: Raw, Rendered, Split 세 가지 뷰 모드를 제공합니다. 블록 단위 전환과 스크롤 동기화가 되고, Zen 모드와 Preview Lock도 있습니다.
- **Mermaid 네이티브 렌더링**: Flowchart, Sequence, Git Graph 등 11종 다이어그램을 그립니다. 팝업 줌/팬 뷰어와 인라인 검증도 지원합니다.
- **구조화 데이터 도구**: JSON/YAML/TOML용 Tree Viewer, CSV/TSV 셀 편집, 다중 인코딩 자동 감지(UTF-8, Shift-JIS, GBK 등)가 있습니다.
- **개발자 워크스페이스**: 통합 터미널(분할·타일링), Git 상태 표시, `Ctrl+P` 빠른 전환, 전체 검색, 실행형 코드 블록(`▶ Run`)을 제공합니다.
- **편집 편의 기능**: 멀티 커서, 코드 폴딩, PDF/HTML 내보내기, YouTube 임베드, 멀티 윈도우, 맞춤법 검사가 있습니다.

### 사용 시나리오
- 개발 문서, README, 노트를 가벼운 앱에서 작성하고 미리보기로 확인할 때 씁니다.
- 80MB급 대용량 로그나 JSON 설정을 빠르게 열어 구조를 탐색하거나 수정할 때 씁니다.
- Mermaid 다이어그램이 들어간 기술 문서를 작성하고 PDF로 내보낼 때 씁니다.
- 에디터와 터미널을 한 창에 두고 AI 에이전트 작업을 병행할 때 씁니다.

### 기술 스택
- **언어/GUI**: Rust 1.92+, egui/eframe 0.34
- **텍스트·파싱**: ropey 1.6(rope 버퍼), comrak 0.22(Markdown), syntect 5.1(구문 강조)
- **기타 의존성**: git2, portable-pty, vte, encoding_rs, rust-i18n, notify
- **구조**: 가상 스크롤을 쓰는 자체 에디터 엔진 위에 만든 immediate-mode GUI입니다. 배포는 Windows(MSI/portable), Linux(deb/rpm/AUR/Nix), macOS(dmg/Homebrew)로 합니다.

### 주목 이유
- 2026-11-11에 v0.3.1이 나왔습니다. 멀티 윈도우, YouTube 임베드, Mermaid 2차 개선, 설정 검색, 맞춤법 검사가 포함됐습니다.
- Electron 기반 에디터 대신 가벼운 네이티브 Rust 도구를 찾는 흐름과 맞습니다.
- 코드 전체를 Claude와 Cursor로 생성했고, 프롬프트와 워크플로를 공개했습니다. 이 점이 AI 주도 개발 사례로 관심을 끕니다.

### 실용성 평가
- **성숙도**: Windows와 Linux는 바로 쓸 수 있습니다. Windows 릴리스는 SignPath로 서명되어 있습니다.
- **주의점**:
  - macOS는 실험적이고, 서명과 공증이 없어 Gatekeeper 우회가 필요합니다.
  - Linux에서는 YouTube Error 153이 나고, Ubuntu 24.04 Wayland에서는 키보드가 먹통이 됩니다. 이 경우 X11로 실행해야 합니다.
  - 이모지는 단색으로만 표시되고, LSP는 아직 지원하지 않습니다.
- **종합**: 문서 편집용으로는 충분하지만, 코드 IDE를 대체하기는 어렵습니다.

---

## 4. [steven-jianhao-li/zotero-AI-Butler](https://github.com/steven-jianhao-li/zotero-AI-Butler)

> 【Zotero AI 管家】调用大模型，自动精读论文库里的论文，总结为Zotero笔记。支持主流大模型平台！您只需像往常一样把文献丢进 Zotero， 管家会自动帮您精读论文，将文章揉碎了总结为笔记，让您“十分钟完全了解”这篇论文！

- **Stars**: 1,908
- **Language**: TypeScript
- **Topics**: academic-tools, ai, ai-butler, artificial-intelligence, butler, knowledge-management, llm, markdown, paper-reading, pdf-analysis, plugin, productivity, research-assistant, workflow, zotero, zotero-plugin
- **License**: AGPL-3.0

### 한줄 요약
zotero-AI-Butler는 Zotero에 추가된 논문 PDF를 LLM으로 자동 정독해 Markdown 노트로 요약해 주는 TypeScript 기반 Zotero 플러그인입니다(AGPL-3.0, ⭐1,908).

### 주요 기능
- **자동 정독·노트 생성**: 새 PDF를 자동으로 감지해 요약 노트를 Zotero 항목에 저장합니다. 트리거는 우클릭, 자동 순항, 배치 처리 세 가지입니다.
- **5.0 AI 집사 에이전트**: 문헌 검색, 논문 읽기, 도구 호출, 멀티 에이전트 협업, 컨텍스트 압축을 지원하며 연구 질문에 자율적으로 답합니다.
- **멀티모달 분석**: PDF를 Base64로 전달해 수식, 도표, 스캔 PDF까지 처리합니다.
- **시각화 및 종합 기능**: 한 장 요약 포스터(Nano Banana Pro), 마인드맵(PNG/OPML 내보내기), 다중 논문 문헌 리뷰를 제공합니다.
- **사이드바 몰입 읽기**: LaTeX(KaTeX) 렌더링과 후속 질문을 지원하며, 프롬프트와 테마를 모두 커스터마이즈할 수 있습니다.

### 사용 시나리오
쌓아 둔 논문을 빠르게 훑어야 하는 대학원생이나 연구자에게 맞습니다. 새 논문을 Zotero에 넣으면 자동으로 요약 노트가 생깁니다. 원문과 노트를 나란히 보며 읽을 수 있고, 한 분류의 여러 논문을 묶어 문헌 리뷰 초안도 만들 수 있습니다. 밀린 논문은 일괄 스캔해 큐에 넣어 처리합니다.

### 기술 스택
- TypeScript, Zotero Plugin Template 기반
- 생산자-소비자 방식의 작업 큐
- 지원 LLM: Google Gemini, OpenAI, Anthropic Claude, OpenAI 호환 API(SiliconFlow 등), 화산방주(Doubao), Ollama(로컬)
- PDF 처리는 Base64 멀티모달, 텍스트 추출, MinerU 중에서 선택합니다.
- 사용자가 직접 API 키를 설정하며, 개발자는 데이터를 수집하지 않고 요청은 로컬에서 각 LLM 서비스로 직접 전송됩니다.

### 주목 이유
논문 읽기 자동화와 에이전트화라는 AI 연구 보조 트렌드에 맞습니다. 5.0에서 에이전트 기능이 추가되었고, 한 장 요약과 마인드맵 같은 차별화 기능도 있습니다. 중국어권 연구자 커뮤니티에서 빠르게 확산 중이며, DOI(Zenodo)를 부여해 학술 인용도 가능합니다. 무료 Gemini 3 Pro 접근 팁을 공유하는 등 커뮤니티 활동도 활발합니다.

### 실용성 평가
.xpi 파일을 설치하고 API 키만 넣으면 바로 쓸 수 있어 진입 장벽이 낮습니다. 문서와 Wiki도 갖춰져 있습니다. 다만 몇 가지 주의할 점이 있습니다.
- 사용 시 LLM API 비용이 발생합니다. 특히 자동 한 장 요약은 비용이 크고, 에이전트는 도구 호출을 지원하는 모델이 필요합니다.
- 후속 대화 기능은 Pre-release 단계입니다.
- UI와 문서가 중국어 중심이어서 영어 README는 별도로 제공됩니다.
- AGPL-3.0 라이선스를 확인해야 합니다.

---

## 5. [wm94i/Work-Review](https://github.com/wm94i/Work-Review)

>  Automatically tracks which apps you used, which websites you visited, and how much time you spent in each app throughout the day.

- **Stars**: 1,839
- **Language**: Rust
- **Topics**: ai, daily-report, dashboard, privacy, productivity, time-tracking, timetracker, timetracking, work-log
- **License**: MIT

### 한줄 요약
Work Review는 사용한 앱, 방문한 웹사이트, 창 제목, 사용 시간을 자동으로 기록해 타임라인과 일일 리포트로 정리해 주는 로컬 우선 개인용 업무 회고 도구입니다(Tauri 2 + Rust 기반, MIT).

### 주요 기능
- **자동 컨텍스트 기록**: 포그라운드 앱, 브라우저 URL, 창 제목, 사용 시간을 기록합니다. 선택적으로 스크린샷과 OCR도 지원합니다.
- **통합 타임라인·통계**: 개요, 타임라인, 업무 어시스턴트, 일보가 같은 로컬 기록을 공유합니다. 프로젝트별 시간 귀속과 집중도·컨텍스트 전환 지표도 제공합니다.
- **일간·주간·월간 리포트**: Markdown/Obsidian 내보내기와 문단 단위 관리를 지원합니다.
- **어시스턴트 확장**: 실행 이력, 개인 skills, 읽기 전용 예약 작업, 호출마다 승인하는 외부 MCP를 지원합니다.
- **연동**: Localhost API(기본 `127.0.0.1:47831`), MCP Server, Telegram/Feishu/DingTalk/WeCom 봇을 지원합니다.

### 사용 시나리오
"오늘 뭘 했는지" 돌아보거나 일일 보고서를 빠르게 작성할 때 유용합니다. 특정 작업에 걸린 시간을 추정하거나 지난 며칠의 집중 대상을 파악할 때도 쓸 수 있습니다. MCP Server로 Claude Code나 Cursor 같은 AI 코딩 도구에 작업 기록을 연결할 수도 있습니다.

### 기술 스택
- Tauri 2 + Rust + Svelte 4 + SQLite 조합입니다. 개발에는 Node.js 22+가 필요합니다.
- macOS, Windows, Linux(X11/Wayland, x86_64/ARM64)를 지원합니다.
- AI는 선택 사항입니다. Ollama, LM Studio, OpenAI 호환, DeepSeek, Gemini, Claude 등 다양한 provider를 사용자 API 키로 연결합니다.
- UI는 중국어 간체·번체, 영어, 아랍어(RTL)를 지원합니다.

### 주목 이유
프라이버시 중시 흐름과 개인 생산성 도구에 AI·MCP를 결합하는 트렌드가 맞물렸습니다. 데이터를 로컬 SQLite에 저장하고 AI 없이도 쓸 수 있다는 점이 차별점입니다. 현재 star는 1,839개이며, 2026-11-27에 v1.2.0 stable이 릴리스되어 관심이 커진 것으로 보입니다.

### 실용성 평가
설치형 바이너리(`.dmg`, `.exe`, `.deb`, `.rpm`, `.AppImage`)를 제공해 바로 쓸 수 있고, 업데이트 활동도 활발합니다. 다만 주의할 점이 있습니다.
- 개인용으로만 설계되어 직원 모니터링 용도는 아닙니다.
- macOS는 화면 기록과 손쉬운 사용 권한이 필요합니다.
- Windows 패키지는 Authenticode 서명이 없어 Smart App Control에 차단될 수 있습니다.
- Linux는 세션 종류와 도구 의존성에 따라 동작이 달라집니다.
- 클라우드 모델이나 원격 동기화를 켜면 데이터가 외부로 전송됩니다.
- 업그레이드 전에는 데이터 디렉터리를 백업해야 합니다. v1.2.0은 DB를 schema 4로 자동 마이그레이션합니다.

---
