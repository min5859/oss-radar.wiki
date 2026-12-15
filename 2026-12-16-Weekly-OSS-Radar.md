# Weekly OSS Radar - 2026-12-16

> Auto-generated on 2026-12-16 05:02 KST

---

## 1. [openai/plugins](https://github.com/openai/plugins)

> OpenAI Plugins

- **Stars**: 9,084
- **Language**: JavaScript

### 한줄 요약
`openai/plugins`는 OpenAI Codex용 플러그인 예제를 모아 둔 큐레이션 저장소로, 현재 Star 9,084개를 받았습니다.

### 주요 기능
- 플러그인을 `plugins/<name>/` 디렉터리 단위로 구성하고, 필수 매니페스트인 `.codex-plugin/plugin.json`을 둡니다.
- `skills/`, `.app.json`, `.mcp.json`, `agents/`, `commands/`, `hooks.json`, `assets/` 같은 선택적 확장 요소를 지원합니다.
- 기본 마켓플레이스(`.agents/plugins/marketplace.json`)와 API 키 로그인 사용자용 마켓플레이스(`api_marketplace.json`)를 분리해 제공합니다.
- Figma, Notion, iOS·macOS·Web 앱 개발, Expo, Netlify, Remotion, Google Slides 등 실전형 예제 번들을 포함합니다.

### 사용 시나리오
- Codex에서 Figma 디자인을 코드로 옮기는 작업(`use_figma`, Code to Canvas, Code Connect)에 씁니다.
- Notion 기반의 기획, 리서치, 회의록 정리, 지식 관리를 자동화할 때 씁니다.
- SwiftUI/AppKit 앱을 빌드, 디버깅, 패키징하거나 Expo/React Native 앱의 SDK 업그레이드와 EAS 워크플로를 진행할 때 씁니다.
- 자체 Codex 플러그인을 만들 때 구조와 매니페스트 작성의 레퍼런스로 씁니다.

### 기술 스택
- GitHub 기준 주 언어는 JavaScript입니다.
- 선언형 JSON 매니페스트와 Markdown 기반 skills를 중심으로 구성됩니다.
- MCP(Model Context Protocol) 서버 연동(`.mcp.json`)과 앱 연동(`.app.json`), 에이전트·훅·커맨드로 확장하는 모듈형 구조입니다.
- 토픽과 라이선스는 레포에 명시되어 있지 않습니다.

### 주목 이유
AI 코딩 에이전트 생태계가 "모델 중심"에서 "플러그인·skills·MCP 중심"으로 옮겨 가고 있고, 그 흐름의 공식 레퍼런스가 OpenAI에서 나왔기 때문입니다. Figma, Notion 같은 인기 도구와의 통합 사례를 한곳에서 볼 수 있어 개발자의 관심이 큽니다. Star 9천 개 이상은 이 저장소가 플러그인 표준의 사실상 출발점으로 인식된다는 신호입니다.

### 실용성 평가
- 플러그인 구조를 익히고 Codex에 연동하는 학습·참고용으로는 바로 쓸 수 있습니다.
- 다만 "예제 모음"이라서 독립 실행형 제품은 아닙니다. 실제 사용에는 Codex 환경과 각 서비스(Figma, Notion 등)의 계정·인증이 필요합니다.
- 라이선스가 명시되지 않아 상업적·재배포 사용 전에 확인이 필요합니다.
- 플러그인 사양이 아직 빠르게 변할 수 있으므로, 버전 변화를 지켜보며 도입하는 것이 좋습니다.

---

## 2. [yuan278501381/Tools3000](https://github.com/yuan278501381/Tools3000)

> Native C++20/Rust 28-tool Windows suite (~7.6 MB idle, 0 Electron): instant NTFS & content search (+ 350 KB MCP), SnapZones & Workspaces, CapsLayer, persistent clipboard, Text Expander, 8-lang offline OCR & 1:1 translate, auto-zoom Studio recorder, Spacebar preview, gestures & <2 MB viewer.

- **Stars**: 1,584
- **Language**: C++
- **Topics**: clipboard-manager, cpp, file-search, image-viewer, launcher, mcp-server, mouse-gestures, ocr, powertoys, productivity, quicklook, rust, screen-recorder, screenshot, text-expander, translate, window-manager, windows, windows-11, windows-utilities
- **License**: GPL-3.0

### 한줄 요약
Tools3000은 파일 검색, 클립보드, OCR, 화면 녹화, 창 관리 등 28개 기능을 하나로 묶은 Windows용 네이티브(C++20 + Rust) 생산성 스위트입니다. Electron을 쓰지 않으며 기본 프로세스 트리의 메모리 사용량은 약 7.6 MB입니다.

### 주요 기능
- **즉시 검색**: `Alt + Space`로 NTFS 파일을 밀리초 단위로 검색합니다. 앱, 시스템 명령, 브라우저 북마크, 문서 내용(`content:`)도 검색할 수 있습니다. 350 KB짜리 CLI/MCP 서버(`tools3000-cli.exe`)도 포함합니다.
- **캡처와 OCR**: `F1` 정밀 캡처와 주석 기능이 있습니다. 50개 언어를 지원하는 오프라인 OCR과 1:1 제자리 번역(무료 채널, BYOK, Ollama)도 제공합니다.
- **화면 녹화 Studio**: 자동 줌 편집을 지원합니다. MP4, 압축 GIF, 애니메이션 WebP로 내보낼 수 있습니다.
- **입력과 창 관리**: 영구 클립보드(`Alt + V`), Text Expander, SnapZones/Workspaces, Alt+Tab 대체, 키 리매퍼, 마우스 제스처가 있습니다.
- **Picasa 스타일 뷰어**: 2 MB 미만의 Rust 사진 뷰어이며 41개 포맷을 지원합니다.

### 사용 시나리오
Everything, Ditto, Snipaste, ShareX, PowerToys, AutoHotkey 등 여러 유틸리티를 하나로 통합하려는 Windows 파워 유저에게 맞습니다. Claude나 Cursor 같은 AI IDE에 로컬 파일 검색을 MCP로 연결하려는 개발자도 쓸 수 있습니다. 여러 사용자가 동시에 접속하는 Windows Server 환경에서도 사용할 수 있습니다.

### 기술 스택
- C++20과 Rust(Slint, Direct2D)로 구성했습니다. OCR은 PP-OCRv6 기반입니다.
- 모듈마다 독립적으로 켜고 끌 수 있습니다. 끄면 프로세스, 훅, RAM 사용이 0입니다.
- 일부 UI는 WebView2 런타임이 필요합니다.
- x64를 지원하며 ARM64는 소스 빌드가 가능합니다.
- 라이선스는 GPL-3.0입니다.

### 주목 이유
Star가 1,584개로, 가벼운 네이티브 앱과 "Electron 탈피" 흐름이 맞물려 주목받고 있습니다. 로컬 MCP 서버로 AI 에이전트와 연동할 수 있는 점도 요즘 트렌드에 맞습니다. 40회 실기 벤치마크와 8개 도구 대비 메모리 비교를 공개한 점도 신뢰를 높입니다.

### 실용성 평가
- 설치 파일, 포터블 zip, Scoop으로 바로 설치할 수 있습니다. winget 등록은 PR 병합을 기다리는 중입니다.
- SHA256, SBOM, SignPath 서명을 제공합니다. 다만 서명 인증서 적용이 진행 중이어서 SmartScreen 경고가 뜰 수 있습니다.
- 1인 개발자가 약 4개월간 직접 써 온 프로젝트이므로 다양한 환경의 엣지 케이스에서 버그가 날 수 있습니다.
- 기능 범위가 넓은 만큼 각 분야 전문 도구의 깊이에는 못 미칩니다. 예를 들어 Everything의 HTTP/ETP 서버나 Espanso의 고급 기능은 없습니다.
- Windows 전용입니다.

---

## 3. [MayGo/tockler](https://github.com/MayGo/tockler)

> An application that tracks your time by monitoring your active window title and idle time.

- **Stars**: 1,080
- **Language**: TypeScript
- **Topics**: electron, electron-app, osx, productivity, timeline, timetracker, windows
- **License**: GPL-2.0

### 한줄 요약
**Tockler**는 활성 창 제목과 유휴 시간을 자동으로 기록해 컴퓨터 사용 내역을 타임라인으로 보여 주는 크로스 플랫폼 오픈소스 시간 추적 앱입니다.

### 주요 기능
- **자동 시간 추적**: 활성 앱과 창 제목을 기록하고, 컴퓨터 상태(idle / offline / online)도 함께 추적합니다.
- **인터랙티브 타임라인**: 과거로 돌아가 그 시간에 무슨 작업을 했는지 확인할 수 있습니다.
- **사용 통계**: 일/주/월 단위 통계, 캘린더 뷰, 차트, 검색 기능을 제공합니다.
- **데이터 보호**: `tracker.db`(SQLite)를 256-bit 키로 암호화하는 "Lock the database" 기능이 있습니다. macOS Keychain, Windows DPAPI, GNOME Keyring/KWallet과 연동됩니다.
- **프라이버시 설정**: 기록 대상과 보관 기간을 지정할 수 있고, 조직 배포 가이드(`docs/DEPLOYMENT.md`)도 제공합니다.

### 사용 시나리오
- 프리랜서나 개발자가 프로젝트별 작업 시간을 사후에 정리하거나 청구 근거로 쓸 때
- 하루에 어떤 앱과 사이트에 시간을 썼는지 파악해 생산성을 점검할 때
- 클라우드 전송 없이 로컬에서만 시간 기록을 남기고 싶을 때

### 기술 스택
- **프레임워크**: Electron + Webpack + TypeScript
- **프론트엔드**: React, Chakra UI
- **시각화**: D3.js, Victory Chart
- **저장소**: 로컬 SQLite
- **패키지 관리**: pnpm. `client/`(렌더러)와 `electron/`(메인 프로세스)를 분리한 구조입니다.
- **지원 플랫폼**: Windows(x64/ARM64/Universal, Portable 포함), macOS(Universal/Apple Silicon DMG), Linux(AppImage)
- **라이선스**: GPL-2.0

### 주목 이유
Star는 1,080개입니다. 이번 주 급등 원인은 README만으로 확인되지 않습니다. 다만 README에 암호화 잠금 기능, OS별 키 관리 방식, 조직 배포 문서, 보안 정책이 새로 상세히 정리되어 있습니다. 이를 보면 최근 프라이버시와 보안 강화에 힘쓴 것으로 보입니다. 클라우드 기반 시간 추적 서비스(RescueTime 등)의 프라이버시 우려에 대한 로컬 우선 대안이라는 점도 주목받는 배경으로 추정됩니다.

### 실용성 평가
- **즉시 사용 가능**: 릴리스 페이지에서 설치 파일을 받아 바로 쓸 수 있고, 무료입니다.
- **성숙도**: 다양한 아키텍처 빌드, 문서, 후원 채널이 갖춰져 있어 운영 중인 프로젝트로 보입니다.
- **주의점**:
  - DB 잠금은 기본 설정이 아닙니다. 켜지 않으면 `tracker.db`가 평문 SQLite입니다.
  - Windows에서는 같은 계정으로 실행되는 프로그램이 키를 풀 수 있습니다.
  - Linux에서는 키링이 없으면 잠금을 켤 수 없습니다.
  - 복구 키를 따로 보관해야 합니다.
  - 창 제목에 민감 정보가 담길 수 있으니 Privacy 설정 확인이 필요합니다.
  - GPL-2.0이므로 파생물을 배포할 때 라이선스 조건을 지켜야 합니다.

---

## 4. [RARgames/4gaBoards](https://github.com/RARgames/4gaBoards)

> Straightforward realtime kanban boards management for intuitive task tracking. 4ga Boards features an elegant dark mode, collapsible todo lists, and multitasking tools to supercharge your team's productivity.

- **Stars**: 746
- **Language**: JavaScript
- **Topics**: agile, boards, collaboration, docker, issue-management, javascript, kanban, kanban-board, kanban-boards, productivity, project-management, react, real-time, realtime, redux, self-hosted, task-management, todo, todolist, trello
- **License**: MIT

### 한줄 요약
4ga Boards는 실시간 협업과 다크 모드를 지원하는 MIT 라이선스의 셀프호스팅 칸반 보드 기반 프로젝트 관리 도구입니다.

### 주요 기능
- **실시간 웹앱**: 페이지를 새로고침하지 않아도 변경 사항이 즉시 반영되며, 카드 편집 중에도 로컬 description 변경이 유지됩니다.
- **계층 구조와 접이식 UI**: projects → boards → lists → cards → tasks 구조를 지원하고, 리스트와 사이드바를 접어 화면을 효율적으로 쓸 수 있습니다.
- **Advanced Markdown Editor**와 강력한 단축키를 제공합니다.
- **SSO 로그인**: Google, GitHub, Microsoft, OIDC를 지원합니다.
- **Export/Import**: Trello 가져오기를 지원하고, 16개 이상의 언어(KO 포함)를 제공합니다.

### 사용 시나리오
소규모 팀이나 스타트업이 Trello·Jira 대신 데이터를 직접 통제하며 쓰는 사내 칸반 도구로 적합합니다. 개인 할 일 관리(todo list), 사내 SSO와 연동한 프로젝트 보드, 기존 Trello 보드의 이전에도 쓸 수 있습니다. 모바일은 PWA 또는 Google Play 앱으로 접근합니다.

### 기술 스택
- 프론트엔드: JavaScript, React, Redux, Redux-Saga, Redux-ORM, floating-ui
- 백엔드: Sails.js, Knex.js
- DB: PostgreSQL
- 배포: Docker Compose(권장), Kubernetes, TrueNAS, 수동 설치
- 패키지 관리는 pnpm을 사용하며, 백업·복원 스크립트(`boards-backup.sh`, `boards-restore.sh`)를 제공합니다.

### 주목 이유
오픈소스 self-hosted 협업 도구에 대한 관심이 계속 커지는 가운데, 이 프로젝트는 Google Play 앱을 막 출시했습니다. 현재 star는 746개입니다. 또한 GitHub 양방향 동기화(2-way sync)를 예고해 개발자 워크플로 통합 기대감이 있습니다.

### 실용성 평가
`docker compose up -d` 한 번으로 demo/demo 계정이 준비되어 바로 써 볼 수 있고, 문서와 호스팅 옵션도 갖춰져 있습니다. 다만 star 규모가 아직 작아 생태계와 플러그인은 제한적일 수 있습니다. GitHub 동기화는 아직 미출시입니다. 운영 시에는 `SECRET_KEY`와 DB 비밀번호를 반드시 변경하고 기본 계정을 정리해야 합니다.

---

## 5. [flyl1u/fly-island](https://github.com/flyl1u/fly-island)

> A lightweight Dynamic Island for Windows. Track AI agent sessions and quotas, handle approvals, and see WeChat, QQ and email alerts. Includes synced lyrics, a file shelf, clipboard history, quick translation and to-dos. | Windows 轻量灵动岛。查看 AI Agent 会话和额度、处理审批、接收微信、QQ 和邮件提醒。支持同步歌词、文件中转、剪贴板历史、快捷翻译和待办。

- **Stars**: 1,376
- **Language**: TypeScript
- **Topics**: ai-agents, claude-code, clipboard-manager, codex, desktop, dynamic-island, lyrics, media-controls, notifications, productivity, quick-translation, react, rust, tauri, tauri-app, todo, wechat, windows, windows-11, windows-app
- **License**: GPL-3.0

### 한줄 요약
fly-island는 Windows 화면 상단에 작은 캡슐로 상주하며, 메신저·메일 알림, AI Agent 세션, 음악 가사, 할 일, 클립보드 등을 한곳에서 처리하는 경량 Dynamic Island 앱입니다.

### 주요 기능
- **메시지 알림**: WeChat, QQ, 이메일(IMAP) 알림을 섬 위에 표시합니다. DingTalk, Feishu, WeCom, Telegram은 플러그인으로 추가합니다.
- **AI Agent 관리**: Claude Code, Codex, Cursor, Kimi Code 등의 세션 상태(실행·완료·대기)를 보여 줍니다. Claude, Codex, DeepSeek 등 여러 서비스의 잔여 할당량 링도 표시합니다. 명령 실행이나 파일 수정 승인은 섬에서 바로 "허용/거부"로 처리합니다.
- **미디어 컨트롤**: 앨범 커버, 진행 바, 곡 전환, 동기화 가사를 지원합니다.
- **생산성 도구**: 할 일·일일 노트·타이머, 클립보드 기록(`Ctrl+Shift+V`), 파일 임시 보관함, 전역 단축키 번역(DeepSeek, Qwen 연동 가능)을 제공합니다.
- **플러그인 마켓·테마**: 클래식, 리퀴드 글라스, 프로스트 글라스 3종 질감을 지원합니다. UI는 5개 언어(중국어, 영어, 스페인어, 일본어, 한국어)입니다.

### 사용 시나리오
코딩 중 터미널을 계속 보지 않고도 여러 AI Agent의 진행 상황과 승인 요청을 확인할 수 있습니다. 음악을 들으며 업무 메신저 알림을 놓치지 않을 수 있고, 두 창 사이에서 파일을 옮기거나 복사 기록을 검색할 때도 유용합니다.

### 기술 스택
- TypeScript(React 19) 프런트엔드와 Rust 백엔드를 Tauri 2로 묶은 구조입니다.
- 라이선스는 GPL-3.0이고, 설치 파일은 x64 `setup.exe`입니다.
- 메모리 사용량은 약 0.2~0.5%(15GB RAM 노트북 기준 약 0.3%)로 가볍습니다.
- 비밀번호와 키는 Windows 자격 증명 관리자에 저장하고, 메신저 메시지는 메모리에만 보관합니다.

### 주목 이유
Claude Code, Codex 같은 코딩 에이전트가 빠르게 퍼지면서 멀티 세션 모니터링과 승인 처리, 할당량 확인 수요가 커졌습니다. 이 프로젝트는 그 수요를 데스크톱 상시 UI로 해결합니다. 현재 star는 1,376개입니다. 온라인 데모와 플러그인 생태계(외부 기여자 다수), 활발한 중국어권 커뮤니티가 성장을 뒷받침합니다.

### 실용성 평가
- 설치형 릴리스와 자동 업데이트, 코드 서명 정책이 있어 바로 쓸 수 있는 수준입니다.
- Windows 전용이고(10/11), WeChat·QQ 알림은 데스크톱 클라이언트의 알림 방식에 의존하므로 버전 호환성을 확인해야 합니다.
- 문서는 중국어 중심이라 영어 README(`README.en.md`)를 참고하는 편이 좋습니다.
- Agent 연동은 설정에서 훅을 설치해야 하고, GPL-3.0이라 상업적 재사용에는 제약이 있습니다.

---
