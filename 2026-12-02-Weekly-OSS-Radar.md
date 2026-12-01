# Weekly OSS Radar - 2026-12-02

> Auto-generated on 2026-12-02 05:02 KST

---

## 1. [zzet/gortex](https://github.com/zzet/gortex)

> High-performance code-intelligence engine for AI agents and IDE, supports 257 languages, multi repositories, based on graph, with access via CLI, MCP Server, and API. AI coding agents teammate - expose only needed information, cutting token usage up to 50x. 100% local. Discord: https://discord.gg/39MFHu3J5d

- **Stars**: 2,731
- **Language**: Go
- **Topics**: ai-tools, claude-code, code-analysis, code-assistant, codex, context-window, context-window-optimization, context-window-optimizer, copilot, developer-tools, graphrag, knowledge-graph, local-first, mcp-server, pi, tokens
- **License**: Apache-2.0

### 한줄 요약
zzet/gortex는 코드를 tree-sitter 기반 지식 그래프로 인덱싱하고, CLI·MCP Server·웹 UI로 제공해 AI 코딩 에이전트의 토큰 사용량을 최대 50배까지 줄여 주는 Go 기반 로컬 코드 인텔리전스 엔진입니다.

### 주요 기능
- **257개 언어 지원**: tree-sitter AST 분석을 사용합니다. Python, TypeScript, Go, Rust 등 주요 언어는 LSP 기반의 컴파일러급 해석으로 보강합니다.
- **멀티 레포 그래프**: 여러 레포를 하나의 그래프로 묶습니다. HTTP, gRPC, GraphQL, 메시지 토픽 같은 서비스 간 계약을 자동 매칭하고 영향 범위(blast radius)를 분석합니다.
- **MCP 도구 175개(설정 가능)**: 심볼 조회, 호출 체인, 데이터플로우, `preview_edit` 같은 가상 편집, PR 리뷰(`gortex prs`, `gortex review`)를 제공합니다.
- **토큰 절감**: `gortex savings`로 절감량을 확인할 수 있고, GCX1 와이어 포맷은 JSON보다 약 27% 더 적은 토큰을 사용합니다.
- **에이전트 통합**: Claude Code, Cursor, Codex CLI, Copilot 등 19개 에이전트를 `gortex init` 한 번으로 설정합니다.

### 사용 시나리오
- 대형 모노레포나 마이크로서비스에서 AI 에이전트가 파일 전체를 읽지 않고 필요한 심볼만 가져오게 할 때 씁니다.
- "이 함수를 바꾸면 무엇이 깨지나?" 같은 영향 분석을 편집할 때마다 빠르게 확인할 때 씁니다.
- PR 위험도 분석과 리뷰 자동화에 쓸 수 있습니다.

### 기술 스택
Go 1.26+와 CGO(tree-sitter C 바인딩)로 만든 단일 정적 바이너리입니다. 저장소는 SQLite이고, 검색은 FTS5/BM25에 GloVe-50d 임베딩(3.8MB)을 결합합니다. 파일 변경은 fsnotify로 감지하고, 데몬 하나가 모든 IDE 창을 처리합니다. 웹 UI는 Next.js 15입니다. 선택적으로 10종의 LLM 공급자와 연동할 수 있습니다. 라이선스는 Apache-2.0입니다.

### 주목 이유
AI 코딩 에이전트의 컨텍스트 윈도우 비용을 줄이는 접근이 주목받고 있고, MCP 생태계도 빠르게 커지고 있습니다. Gortex는 현재 star 2,731개이며 Trendshift에 올라 있습니다. Linux 커널(7만여 파일)을 약 3분에 인덱싱했다는 벤치마크와 SLSA Level 3, Sigstore 서명 같은 공급망 보안도 관심을 끈 요인으로 보입니다.

### 실용성 평가
설치 스크립트 한 줄과 `gortex install`, `gortex init`만으로 바로 쓸 수 있고, 100% 로컬에서 동작하며 텔레메트리는 기본적으로 꺼져 있습니다. 다만 다음 점은 주의해야 합니다.
- "최대 50배" 절감은 최선의 경우 수치이므로 직접 벤치마크로 검증해야 합니다.
- 도구 수가 많아 에이전트 설정이 복잡해질 수 있습니다.
- 대형 레포는 메모리를 많이 씁니다(Linux 커널 기준 피크 힙 5GB).
- 프로젝트가 비교적 신생이라 API와 안정성은 계속 지켜봐야 합니다.

---

## 2. [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)

> A fast file manager for Windows and macOS that never freezes: tabs, dual panes, archives as folders, Quick Look-style previews. A File Explorer and Finder alternative written in Rust.

- **Stars**: 2,489
- **Language**: Rust
- **Topics**: archive-manager, desktop-app, dual-pane, explorer-alternative, file-browser, file-explorer, file-manager, fluent-design, gpu-accelerated, gpui, macos, mica, productivity, quick-look, rust, rust-gui, tabs, windows, windows-11, windows-explorer
- **License**: MIT

### 한줄 요약
rustyfiles는 Rust와 GPUI로 처음부터 작성한 Windows·macOS용 파일 관리자입니다. 디스크 I/O를 UI 스레드에서 분리해 멈추지 않는 것을 내세우며, File Explorer와 Finder의 대안을 목표로 합니다.

### 주요 기능
- 탭(드래그로 분리 가능), 듀얼 패널, 세션 저장, Details·grid·column 등 다양한 보기 모드
- ZIP·7z·RAR·tar·ISO를 폴더처럼 열 수 있고, ZIP·7z·tar는 내부 편집도 가능
- 이름 인덱스 기반 즉시 검색, 일괄 이름 변경, Undo/Redo, 자체 복사 엔진
- `Space` 키로 여는 미리보기 DirectLook (macOS에서는 Quick Look)
- 로컬 네트워크 기기 간 암호화 전송 Ferry (QUIC, TLS 1.3)

### 사용 시나리오
10만 개 이상의 파일이 든 폴더나 느린 네트워크 공유를 자주 다루는 경우에 쓸 수 있습니다. 작은 파일을 대량으로 복사하거나 압축 파일을 풀 때도 유용합니다. 듀얼 패널과 탭을 활용한 파일 정리 작업, Explorer를 대체하는 기본 파일 관리자로 쓰는 경우도 여기에 해당합니다.

### 기술 스택
- 언어는 Rust(1.95 이상)입니다. UI는 Zed 에디터의 프레임워크인 GPUI이고, Windows 레이어는 포크를 사용합니다. macOS 앱은 AppKit과 Liquid Glass로 만들었고, 공통 Rust 코어를 공유합니다.
- 크레이트가 `rf-core`, `rf-win`, `rf-archive`, `rf-nearby`, `rf-player`, `rustdecoder` 등으로 나뉘어 있습니다.
- RAR 엔진 rarchive는 자체 개발한 순수 Rust 구현입니다. 설치와 업데이트에는 Velopack을 씁니다.

### 주목 이유
star는 2,489개입니다. 10만 개 파일 폴더를 281ms에 열고(Explorer 2,318ms), 작은 파일 1만 개 복사는 1.8초(Windows 25.6초, 14배)라고 밝힙니다. 앱 내장 속도 테스트로 직접 검증할 수 있다는 점도 눈에 띕니다. 이번 릴리스에서 macOS 26 베타 지원이 추가된 것과 Rust GUI(GPUI) 생태계의 확산이 맞물려 관심을 받는 것으로 보입니다. README가 AI 코딩 도구를 활용했다고 투명하게 밝히는 것도 특징입니다.

### 실용성 평가
MIT 라이선스이고 계정과 텔레메트리가 없습니다. 설치 파일이 있어 바로 쓸 수 있고, Scoop과 ARM64도 지원합니다. 다만 프로젝트가 아직 젊고, 설치 프로그램에 코드 서명이 없어 SmartScreen 경고가 뜹니다. macOS 앱은 베타이고, Windows 11만 지원하며 Linux는 계획 단계입니다. Dock과 HyperGlass는 실험 기능입니다. 벤치마크는 한 대의 머신에서 측정한 결과이므로 실제 환경에서 확인해야 합니다.

---

## 3. [Jarvis322/macos-sysdata](https://github.com/Jarvis322/macos-sysdata)

> See what is really inside macOS System Data and delete it item by item. A free menu bar app that explains every category and shows each command before it runs.

- **Stars**: 2,411
- **Language**: Swift
- **Topics**: cache-cleaner, developer-tools, disk-cleaner, disk-cleanup, disk-space, macos, macos-app, macos-system-data, menubar, storage, swift, swiftui, system-data, xcode
- **License**: NOASSERTION

### 한줄 요약
Jarvis322/macos-sysdata("System Data Unpacked")는 macOS 저장공간 설정의 "System Data" 안에 무엇이 들어 있는지 항목별로 보여 주고, 실행할 명령을 먼저 확인시킨 뒤 하나씩 삭제할 수 있게 해 주는 무료 메뉴바·윈도우 앱입니다.

### 주요 기능
- **항목별 실측 크기와 안전 배지**: 약 180개 항목을 19개 그룹으로 나눠 보여 줍니다. 각 항목에는 Safe(자동 재생성), Review(시뮬레이터나 재다운로드 등 비용 발생), Manual(앱이 삭제 불가) 배지가 붙습니다.
- **명령 선확인 및 일괄 삭제**: 실행 전에 `rm -rf` 같은 명령어 원문을 그대로 보여 줍니다. Review 항목은 휴지통으로 이동해 30일간 복구할 수 있습니다.
- **Shrink(압축 저장)와 Free up…**: `node_modules`가 454MB에서 224MB로 줄었습니다. "20GB 확보" 같은 목표를 주면 가장 부담 적은 항목 조합을 자동 선택합니다.
- **히스토리와 알림**: 스캔 이력으로 증가 추세, 이상 증가, 저용량 경고, 주간 요약을 제공합니다. 위젯, Shortcuts, `--json`/`--clean` CLI도 지원합니다.
- **개발자 특화 탐지**: Xcode DerivedData, 시뮬레이터 런타임, Docker, Ollama·Hugging Face 모델, 유휴 프로젝트 빌드 폴더를 찾아 줍니다.

### 사용 시나리오
SSD가 부족한 개발자 Mac에서 System Data가 수십~수백 GB를 차지하는 이유를 확인하고, Xcode 캐시나 오래된 시뮬레이터 런타임, 미사용 Docker 이미지처럼 안전한 항목만 골라 정리할 때 유용합니다. 주 1회 자동 정리(옵트인)나 Shortcuts·CLI 연동 자동화에도 쓸 수 있습니다.

### 기술 스택
Swift 6, SwiftUI, macOS 14+(Xcode 16+로 빌드), 유니버설 바이너리입니다. 카테고리마다 `StorageProbe`가 하나씩 있고, 삭제는 `Reclaimer`만 수행하는 구조입니다. 루트 권한이 필요한 작업은 상주 helper 없이 `osascript` 인증 프롬프트로 실행합니다. 9개 언어를 지원하고 테스트는 92개입니다. Developer ID 서명과 notarization을 거치며, Homebrew cask(`brew install --cask Jarvis322/tap/sysdata`)로도 설치할 수 있습니다.

### 주목 이유
Star가 2,411개입니다. "System Data" 용량은 많은 Mac 사용자의 공통 불만인데, 이 앱은 블랙박스였던 항목을 투명하게 풀어 보여 주고 "단순 캐시 클리너가 아니다"라는 점을 내세웁니다. 모든 명령을 공개하고 네트워크 요청이 기본 꺼져 있는 점도 신뢰를 얻는 요인입니다. 로컬 AI 모델 같은 최신 대용량 데이터까지 다루는 점도 개발자 트렌드에 맞습니다.

### 실용성 평가
바로 설치해 쓸 수 있고 성숙도도 높습니다. 서명·notarization, 변경 이력(CHANGELOG), 삭제 전 확인 절차가 갖춰져 있습니다. 다만 다음 사항에 주의해야 합니다.
- 라이선스가 **Proprietary**입니다. v0.3.7까지는 MIT였고, 소스는 읽기 전용이며 재배포나 포크에는 서면 허가가 필요합니다.
- 전체 스캔을 하려면 Full Disk Access 권한이 필요합니다.
- Docker 볼륨과 Review 항목은 삭제 전에 신중히 확인해야 합니다.
- 번역 5개 언어는 기계 번역 기반입니다.
- 과거 1.0.x에 업데이터 결함이 있던 버전이 있었습니다.

---

## 4. [emanuele-em/kanzo](https://github.com/emanuele-em/kanzo)

> Self-hosted, sharable kanban for humans and agents. One 4.7 MB binary, 5 MB of RAM, 10 to 60 tokens per agent reply, starts in 3 ms, zero setup.

- **Stars**: 1,426
- **Language**: Rust
- **Topics**: ai-agents, claude-code, cli, codex, coding-agents, kanban, local-first, mcp, mcp-server, model-context-protocol, productivity, project-management, raspberry-pi, rust, self-hosted, sqlite, task-manager
- **License**: AGPL-3.0

### 한줄 요약
Kanzo는 브라우저 칸반 보드와 MCP 서버를 하나로 합친 약 5MB 크기의 Rust 단일 바이너리로, 사람과 코딩 에이전트가 같은 태스크를 함께 다루게 해 주는 self-hosted 도구입니다.

### 주요 기능
- **칸반 보드 + MCP 통합**: `kanzo` 한 번 실행으로 http://localhost:4242 에서 보드가 열립니다. Claude Code, Codex 등은 `kanzo mcp`로 연결해 태스크를 가져오고, 카드를 옮기고, 댓글을 남깁니다.
- **에이전트 핸드오프**: `update_task` 한 번으로 상태 이동과 댓글을 원자적으로 저장합니다. `escalated: true`로 사람에게 검토를 요청할 수 있습니다.
- **의존성·우선순위·필터**: `waits_on`으로 선행 태스크를 지정하고, P0~P3 우선순위를 둡니다. GitHub 스타일 필터(`tag:`, `status:`, `is:waiting` 등)도 지원합니다.
- **보드 공유와 동기화**: `kanzo share on` / `kanzo join <ip>`로 여러 컴퓨터가 한 보드를 실시간 공유합니다. private git 저장소를 이용한 `kanzo sync`도 있습니다.
- **이벤트 API**: `/api/events` long-polling으로 태스크가 `todo`에 들어오면 에이전트를 자동 실행하는 식의 연동이 가능합니다.

### 사용 시나리오
- 여러 코딩 에이전트에 "다음 태스크 가져와서 처리해"라고 시키고, 진행 상황을 보드에서 실시간으로 확인하는 경우
- Raspberry Pi에 보드를 두고 Tailscale 같은 VPN으로 여러 노트북이 함께 쓰는 개인·소규모 팀 워크플로
- 에이전트가 막혔을 때 `review`로 에스컬레이션하면 알림을 받고 개입하는 경우

### 기술 스택
- 언어: Rust, 저장소는 SQLite(`~/kanzo/kanzo.db`), 설정은 `config.toml`
- 프로토콜: MCP(stdio 및 HTTP `/mcp`), REST API
- 라이선스: AGPL-3.0, 배포는 curl 설치 스크립트, Homebrew, `cargo install`
- 성능(Apple M4 기준): 바이너리 5.0MB, 유휴 메모리 5MB(태스크 3,000개일 때 12MB), 시작 3ms, 에이전트 응답 10~60 토큰

### 주목 이유
star가 1,426개로 빠르게 늘고 있습니다. 코딩 에이전트(Claude Code, Codex)가 보편화되면서 에이전트용 태스크 관리 수요가 커졌고, 토큰 절약과 로컬 우선 설계, MCP 표준 지원이 이 흐름과 맞아떨어집니다. 설치와 계정이 필요 없다는 점도 장점입니다.

### 실용성 평가
설치와 실행이 간단해 바로 써볼 수 있고 CI, 서명된 릴리스, 다국어 README 등 관리 상태도 좋아 보입니다. 다만 공유 모드에는 로그인이 없어 신뢰할 수 있는 네트워크나 VPN에서만 써야 합니다. 프로젝트가 아직 초기라 성숙도는 검증이 더 필요하고, AGPL-3.0이라 수정본을 네트워크로 서비스할 때는 소스를 공개해야 합니다. 성능 수치는 제작자가 직접 측정한 값입니다.

---

## 5. [unhappychoice/gittype](https://github.com/unhappychoice/gittype)

> A CLI code-typing game that turns your source code into typing challenges

- **Stars**: 1,677
- **Language**: Rust
- **Topics**: cli-game, cli-tool, code-practice, coding-skills, gamification, learning-tool, productivity, programming, ratatui, rust, terminal-game, touch-typing, tree-sitter, typing-game, typing-practice, typing-test, typing-trainer, typingtest
- **License**: MIT

### 한줄 요약
**GitType**은 내 소스 코드를 타자 연습 문제로 바꿔 주는 Rust 기반 CLI 코드 타이핑 게임입니다. MIT 라이선스이고 Star는 1,677개입니다.

### 주요 기능
- **다국어 지원**: Rust, TypeScript, Python, Go, Java, C++, Zig 등 20여 개 언어의 함수를 tree-sitter로 추출합니다.
- **실시간 지표**: 타이핑하는 동안 WPM, 정확도, 일관성을 보여 줍니다.
- **랭킹과 모드**: "Hello World Newbie"부터 "Quantum Computer"까지 ASCII 아트 칭호가 있습니다. Normal, Time Attack, Easy~Zen 난이도 모드와 일시정지/재개도 지원합니다.
- **트렌딩 레포 연습**: `gittype --repo owner/name`으로 GitHub 레포를 바로 clone해 연습하고, `gittype trending`으로 인기 레포를 탐색합니다.
- **테마와 분석**: 15개 이상의 내장 테마와 사용자 정의 테마, 기록/분석 화면을 제공합니다.

### 사용 시나리오
- 내 프로젝트 디렉터리에서 `gittype`을 실행하면 실제 코드를 타이핑하면서 코드베이스를 다시 읽어 볼 수 있습니다.
- 오픈소스 레포(`clap-rs/clap` 등)의 코드를 타이핑하며 코드 스타일과 관용구에 익숙해질 수 있습니다.
- 휴식 시간에 타자 속도와 정확도를 게임처럼 꾸준히 개선하는 용도로도 쓸 수 있습니다.

### 기술 스택
- **언어**: Rust
- **TUI**: ratatui 기반 터미널 UI
- **파싱**: tree-sitter로 언어별 함수와 블록을 추출합니다.
- **배포**: crates.io, Homebrew, Nix, 설치 스크립트, 5개 플랫폼용 바이너리(macOS Intel/ARM, Linux x64/ARM64, Windows)
- **품질 관리**: CI와 Codecov를 사용합니다.

### 주목 이유
AI가 코드를 대신 생성하는 시대에 "직접 타이핑하는 감각"을 되살리려는 흐름과, 터미널 TUI 도구(ratatui) 유행이 맞물렸습니다. "Show your AI who's boss" 같은 유머러스한 포지셔닝과 데모 GIF, 스크린샷이 공유를 늘렸습니다. 같은 작성자의 터미널 스크린세이버 Gitlogue도 함께 주목받고 있습니다.

### 실용성 평가
- 설치가 간단하고 `gittype` 한 줄로 바로 실행할 수 있어 진입 장벽이 낮습니다.
- 문서, 테마, 기록 분석이 갖춰져 있어 개인 취미용으로는 완성도가 높습니다.
- 다만 학습 효과는 타자 숙련도 중심이고, 코드 이해력 향상은 보장되지 않습니다.
- 언어별 추출 품질은 차이가 있을 수 있고, 지원 언어는 계속 확장 중입니다.
- README만으로는 최신 버전의 안정성을 확인할 수 없으므로 릴리스 노트를 확인하는 것이 좋습니다.

---
