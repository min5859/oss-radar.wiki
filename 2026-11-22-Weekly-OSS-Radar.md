# Weekly OSS Radar - 2026-11-22

> Auto-generated on 2026-11-22 05:02 KST

---

## 1. [leo-lilinxiao/codex-autoresearch](https://github.com/leo-lilinxiao/codex-autoresearch)

> Codex Autoresearch Skill — A self-directed iterative system for Codex that continuously cycles through: modify, verify, retain or discard, and repeat indefinitely. Inspired by Karpathy’s autoresearch concept.

- **Stars**: 3,251
- **Language**: Python
- **Topics**: automation, autonomous-agent, autoresearch, codex, codex-cli, codex-skill, developer-tools, iteration, openai, skill
- **License**: MIT

### 한줄 요약
`codex-autoresearch`는 OpenAI Codex용 스킬입니다. 목표 수치를 정해 주면 "수정 → 측정 → 유지 또는 롤백"을 목표에 도달할 때까지 자율적으로 반복합니다. Karpathy의 autoresearch 개념에서 영감을 받았습니다.

### 주요 기능
- **자율 실험 루프**: Codex가 한 번에 하나씩 변경하고 커밋·측정합니다. 지표가 개선되고 guard를 통과하면 유지하고, 아니면 `git revert`로 되돌립니다.
- **포그라운드/백그라운드 모드**: 포그라운드는 Codex Goal로 실시간 제어하고, 백그라운드는 반복마다 `codex exec` 워커를 띄워 장시간·야간 실행에 씁니다.
- **실행 전 계획 확인**: 목표 수치, 수정 범위, 측정 명령, guard, 반복 제한을 먼저 확인합니다.
- **결과 기록과 리포트**: `events.jsonl`을 기준 기록으로 삼고, TSV 내보내기와 HTML 리포트를 지원합니다.
- **엄격한 안전 모델**: 범위 밖 수정, 브랜치 변경, 3회 연속 crash가 있으면 실행을 중단합니다.

### 사용 시나리오
- 실패하는 테스트 수, 타입 에러, 경고 수를 0으로 줄일 때
- 커버리지, 지연시간(latency), 바이너리 크기를 개선할 때
- 재현 가능한 보안 finding을 줄일 때

명령어로 숫자 하나를 출력할 수 있는 작업이면 모두 적용할 수 있습니다.

### 기술 스택
- 언어는 Python이고 라이선스는 MIT입니다.
- Codex Skill 형태로 설치합니다(`$skill-installer`).
- 작은 제어 스크립트가 커밋, 측정, 롤백, 기록을 맡고, 코드 변경은 Codex가 합니다.
- Git 커밋과 롤백에 의존하며, 결과는 `autoresearch-results/`에 저장하고 커밋하지 않습니다.
- 포그라운드 모드는 Codex Goals 기능을 사용합니다.

### 주목 이유
- 별 3,251개를 얻으며 빠르게 관심을 받고 있습니다.
- AI 에이전트가 사람 개입 없이 오래 도는 "autoresearch" 트렌드를 소프트웨어 레포 개선으로 일반화했습니다.
- 지표 기반 검증, 롤백, 이벤트 로그로 장시간 무인 실행의 신뢰성을 확보한 점이 눈에 띕니다.

### 실용성 평가
- 스킬 설치 후 바로 쓸 수 있습니다. 설정을 바꿀 필요도 없습니다.
- 깨끗한 Git 브랜치와 숫자로 측정 가능한 명령이 필요합니다. 레포 하나당 실행 하나만 가능합니다.
- 권장 설정이 Full Access(`--dangerously-bypass-approvals-and-sandbox`)라 보안상 주의해야 합니다. 격리된 환경에서 쓰는 편이 안전합니다.
- 실행 중에는 체크아웃을 건드리면 안 되고, 작업이 필요하면 별도 `git worktree`를 써야 합니다.
- 측정 스크립트는 수정 범위 밖에 둬야 하며, 결과가 흔들리는 지표는 중앙값을 써야 합니다.
- 최신 Codex 릴리스가 필요합니다.

---

## 2. [dnote/dnote](https://github.com/dnote/dnote)

> A simple command line notebook

- **Stars**: 3,096
- **Language**: Go
- **Topics**: cli, command-line-tool, developer-tools, dnote, note-taking, notebook, personal-knowledge-base
- **License**: Apache-2.0

### 한줄 요약
Dnote는 단일 바이너리로 동작하고 노트를 SQLite 파일 하나에 저장하는 Go 기반 커맨드라인 노트 도구입니다. 2017년부터 개발되어 왔습니다.

### 주요 기능
- `dnote add`, `dnote view`, `dnote find`로 노트를 추가·조회하고 전문(full-text) 검색을 할 수 있습니다. `-c`를 생략하면 에디터가 실행됩니다.
- 노트는 책(book) 단위로 분류해 관리합니다.
- 노트 전체가 SQLite 파일 하나에 들어 있어 이식과 백업이 쉽고, 사용자가 직접 통제할 수 있습니다.
- 셀프호스팅 서버와 `dnote sync`로 여러 기기 간 동기화를 할 수 있습니다. 서버는 선택 사항입니다.
- 서버는 REST API 접근을 제공합니다.

### 사용 시나리오
터미널에서 작업하다가 `df -h` 같은 명령어 팁이나 트러블슈팅 메모를 바로 기록하고, 나중에 키워드로 검색해 꺼내 쓰는 용도에 맞습니다. 개발자의 개인 지식 베이스(personal-knowledge-base)나 치트시트 관리에 적합합니다. 노트북과 서버 등 여러 장비에서 같은 메모를 쓰려면 셀프호스팅 서버를 두고 동기화하면 됩니다.

### 기술 스택
- 언어는 Go이고 라이선스는 Apache-2.0입니다.
- 클라이언트는 외부 의존성이 없는 단일 바이너리입니다.
- 저장소는 SQLite 하나이며, 서버도 SQLite를 내장해 별도 DB 설치가 필요 없습니다.
- 서버는 `dnote/dnote` Docker 이미지로 배포되며 포트 3001을 사용합니다. `docker-compose`로 간단히 띄울 수 있습니다.
- Linux, macOS, FreeBSD, Windows를 지원하고, curl 설치 스크립트와 Homebrew(`brew install dnote`)로 설치합니다.

### 주목 이유
README만으로는 이번 주에 주목받는 구체적인 계기를 확인할 수 없습니다. 현재 star는 3,096개입니다. 다만 로컬 우선(local-first), 셀프호스팅, 데이터 주권, 터미널 중심 워크플로우를 선호하는 흐름과 잘 맞아 꾸준히 관심을 받는 것으로 보입니다. 클라우드 노트 서비스에서 벗어나려는 개발자에게 가볍고 단순한 대안입니다.

### 실용성 평가
설치가 간단하고 의존성이 없어 바로 사용할 수 있습니다. 2017년부터 이어진 프로젝트라 성숙도도 높은 편입니다. 서버 구성도 Docker 한 줄이면 됩니다. 다만 기능이 단순한 CLI 노트에 집중되어 있어 풍부한 링크·그래프형 지식 관리나 GUI 편집을 원하면 Obsidian 같은 도구가 더 맞습니다. 동기화를 쓰려면 서버를 직접 운영하고 백업해야 하며, 세부 설정은 공식 문서(getdnote.com/docs)를 확인해야 합니다.

---

## 3. [joshmedeski/sesh](https://github.com/joshmedeski/sesh)

> Smart tmux session manager

- **Stars**: 2,936
- **Language**: Go
- **Topics**: productivity, session-management, tmux, zoxide
- **License**: MIT

### 한줄 요약
**sesh**는 zoxide와 tmux를 연동해 프로젝트별 tmux 세션을 빠르게 만들고 전환하는 Go 기반 CLI 세션 관리자입니다.

### 주요 기능
- **스마트 세션 생성**: git 저장소, git remote, 디렉터리 이름으로 세션 이름을 자동 지정합니다.
- **zoxide 연동**: 자주 쓰는 프로젝트로 즉시 이동합니다.
- **`sesh.toml` 설정**: 프로젝트별 시작 명령, 윈도우·패인, 미리보기 명령을 정의합니다. 와일드카드(glob) 설정도 지원합니다.
- **내장 picker와 외부 도구 연동**: 내장 picker 외에 fzf, television, gum을 쓸 수 있습니다.
- **부가 명령**: `sesh url`(패인 내 링크 열기), `sesh clone`, `sesh mkdir`, `sesh window`, `sesh last`를 제공합니다.

### 사용 시나리오
여러 저장소를 오가는 개발자가 tmux 단축키 한 번으로 퍼지 검색 popup을 띄워 프로젝트 세션으로 전환할 수 있습니다. 저장소를 clone한 직후 바로 세션을 열 수도 있고, 이슈 번호가 포함된 브랜치 세션에 GitHub 이슈 제목을 붙여 구분할 수도 있습니다. Raycast나 Ulauncher 같은 런처로 터미널 밖에서 세션을 전환할 수도 있습니다.

### 기술 스택
- 언어는 Go이고 모듈 경로는 `github.com/joshmedeski/sesh/v2`입니다.
- 외부 의존성은 tmux, zoxide이며, 선택적으로 fzf, gum, `gh` CLI를 씁니다.
- 설정은 TOML이고, taplo용 JSON Schema로 에디터 자동완성을 지원합니다.
- `tmux_command`로 psmux 같은 호환 멀티플렉서를 쓸 수 있고, `[frecency]`로 fasd나 autojump로 대체할 수 있습니다.
- 라이선스는 MIT입니다.

### 주목 이유
Star 수는 **2,936**개입니다. 최근 Jujutsu(jj) 지원, 코딩 에이전트용 **agent skill**(Claude Code, Codex, Cursor 등) 제공, `sesh url`과 윈도우 관리 같은 기능이 추가됐습니다. AI 에이전트가 tmux 세션을 직접 다루는 흐름과 맞물려 관심이 커진 것으로 보입니다.

### 실용성 평가
Homebrew, AUR, dnf/zypper, deb/rpm, Go, Nix, Conda로 설치할 수 있고 셸 자동완성도 지원해 바로 쓸 수 있습니다. 테스트 CI와 문서가 잘 갖춰져 성숙도도 높습니다. 다만 tmux와 zoxide를 먼저 설정해야 합니다. 캐시는 실험 기능입니다. git worktree 루트 기능은 `.bare` 폴더 구조를 전제로 하며, 인터페이스가 바뀐 명령(`sesh window`)이 있어 업그레이드 시 확인이 필요합니다.

---

## 4. [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance)

> Avoid common App Store and Google Play rejections. Open playbook and pre-submission guard with 117 documented rejection patterns and fixes, privacy manifest and Data safety checks, 95 tracked deadlines (EU AI Act, DSA, COPPA, age laws), and a skill for AI coding agents.

- **Stars**: 3,287
- **Language**: Shell
- **Topics**: accessibility, ai-agents, android, app-review-guidelines, app-store, app-store-connect, app-store-rejection, app-store-review, claude-code, coppa, data-safety, eu-ai-act, gdpr, google-play, google-play-policy, ios, mobile-compliance, play-console, pre-submission-checklist, privacy-manifest
- **License**: NOASSERTION

### 한줄 요약
**mjmirza/app-store-compliance**는 App Store와 Google Play의 심사 거절 패턴 117개와 해결책을 문서화하고, 제출 전에 앱을 스캔하는 Shell 기반 guard를 제공하는 오픈소스 플레이북입니다.

### 주요 기능
- **사전 제출 Guard**: `app-store-compliance-guard.sh`가 Xcode·Android 프로젝트를 스캔합니다. 결과는 `BLOCKED`, `CLEAR`, `NOT CHECKED` 중 하나로 나오고, 위험 항목마다 파일·라인과 수정 방법이 함께 표시됩니다.
- **거절 패턴 DB**: `rejection-patterns.json`에 패턴별 가이드라인, 탐지 신호, 해결책이 들어 있습니다. 이 DB가 guard를 구동합니다.
- **규제 데드라인 추적**: EU AI Act, DSA, COPPA, 연령 관련 법 등 95개 기한을 추적하고, 90일 이내 도래 항목을 자동으로 알려 줍니다.
- **AI 코딩 도구 통합**: Claude Code, Codex, Gemini CLI, Cursor, Copilot 등 13종 도구에 hook과 skill을 설치하고, 제출 명령(fastlane, eas submit 등)을 실행 전에 차단합니다.
- **모니터·감사 스크립트**: Apple 요구사항 25개 트랙 모니터, 접근성·보안·개인정보 감사, 스토어 리스팅 감사를 제공합니다.

### 사용 시나리오
- 출시 직전 터미널 명령 두 줄로 개인정보 매니페스트(`PrivacyInfo.xcprivacy`), 데모 계정, 권한 선언의 누락을 점검할 수 있습니다.
- 이미 거절당한 경우 appeal 플레이북을 참고해 대응할 수 있습니다.
- 비개발자는 체크리스트 문서만으로 제출 전 점검을 할 수 있습니다.
- AI로 앱을 빠르게 만드는 팀이 AI 에이전트 워크플로에 검사 단계를 넣을 때 쓸 수 있습니다.

### 기술 스택
- 주 언어는 **Shell(bash)**이고, 보조로 **Python3** 스크립트(모니터, 감사, 인용 검증)를 사용합니다.
- 데이터는 JSON(패턴, 탐지 레시피, 규제 기한)으로 관리하고, CI에서 일관성을 검증합니다.
- 프레임워크별 소스를 파싱하지 않고 빌드 산출물 표면을 스캔하는 방식으로, Flutter, React Native, Expo, Unity, MAUI 등 크로스플랫폼 앱을 지원합니다.
- 탐지 레시피는 패턴 114개 중 107개를 커버합니다.

### 주목 이유
- AI 코딩 도구 덕분에 2026년 1분기 앱 출시량이 전년 대비 약 60% 늘었습니다. 반면 스토어 심사는 오히려 강화되어, Apple은 약 777만 건 중 약 193만 건(약 1/4)을 거절했습니다.
- 외부 AI에 개인정보를 보낼 때 동의 모달이 없으면 거절하는 정책 등, AI 시대의 규제 대응 수요가 커졌습니다.
- 현재 **Star 3,287개**로, Reddit 등에서 "첫 제출에 승인됐다"는 후기가 퍼진 점도 한몫했습니다.

### 실용성 평가
- 클론 후 바로 실행할 수 있고, 설치 시 `Install verified.`로 hook 차단 동작까지 검증합니다. CI 테스트도 갖춰져 성숙도는 높은 편입니다.
- 정적 스캔의 한계가 있습니다. 계정 상태나 App Store Connect 입력값은 확인할 수 없어 "확인 불가" 항목으로 표시되므로, 체크리스트를 병행해야 합니다.
- 라이선스가 `NOASSERTION`(OpenRoots ORA 2.3 배지)이라 상업적 사용 조건은 확인이 필요합니다.
- 일부 모니터는 기본값으로 샘플 데이터를 쓰므로 `--live` 옵션 여부를 확인해야 합니다.

---

## 5. [snownico0722/PaperTodo](https://github.com/snownico0722/PaperTodo)

> A minimalist Windows desktop sticky note tool. It puts a few quiet, usable, and unobtrusive sheets of paper on your desktop. Native WPF, with support for to-dos and Markdown.——极简 Windows 桌面便签工具。让桌面上有几张安静、可用、不会打扰人的纸。WPF 原生，支持待办与 Markdown。

- **Stars**: 2,813
- **Language**: C#
- **Topics**: avalonedit, csharp, desktop, markdown, minimalist, note-taking, notes, productivity, sticky-notes, todo, windows, wpf
- **License**: NOASSERTION

### 한줄 요약
PaperTodo는 .NET 10과 WPF 네이티브로 만든 미니멀 Windows 데스크톱 스티커 노트 앱입니다. 할 일(Todo)과 Markdown 노트를 "종이" 창으로 바탕화면에 띄워 둡니다.

### 주요 기능
- **두 가지 종이**: Todo 종이는 드래그 정렬, 연속 다중 선택, 여러 줄 붙여넣기 자동 분리를 지원합니다. Note 종이는 3단계 실시간 Markdown 렌더링과 로컬 이미지 붙여넣기를 지원합니다.
- **엣지 캡슐**: `Ctrl+W`로 종이를 캡슐로 접으면 화면 가장자리에 자동으로 붙습니다. 캡슐에 마우스를 올리면 인터랙티브 미리보기 카드가 열립니다.
- **플러그인 시스템(Preview)**: 시계, 뽀모도로, 회고 풀 같은 마이크로 앱으로 전환할 수 있습니다. `plugins/` 폴더에 넣으면 바로 인식됩니다.
- **스크립트 캡슐**: 노트 첫 줄에 `!p`를 쓰면 PowerShell 스크립트 실행기가 됩니다.
- **로컬 MCP**: `--mcp` 옵션으로 Claude나 Cursor 같은 외부 AI가 할 일과 노트를 읽고 쓰게 할 수 있습니다.

### 사용 시나리오
메모와 체크리스트를 바탕화면에 두고 수시로 확인하려는 사용자에게 맞습니다. 멀티 모니터나 고주사율(120/144/165Hz) 환경에서 화면 공간을 아끼려는 경우에도 쓸 수 있습니다. 다른 앱 창에 종이를 붙여 참고용 메모로 쓰거나, 마감 알림을 받는 용도도 가능합니다. MCP를 연동하면 AI 비서가 할 일을 관리하게 할 수도 있습니다.

### 기술 스택
- C#, .NET 10, WPF 네이티브입니다. Web 래퍼는 쓰지 않았습니다.
- Markdown 편집에 AvaloniaEdit 계열(토픽 `avalonedit`)을 사용하는 것으로 보입니다.
- 데이터는 `data.json`과 `note-assets.lmdb`(LMDB)에 로컬로 저장하며, 쓰기 전에 스냅샷을 백업합니다.
- 포터블 단일 exe로 배포합니다(self-contained / no-runtime).

### 주목 이유
Star가 2,813개이고 버전은 v4.0.0-beta2입니다. HelloGitHub에 소개됐고 linux.do 커뮤니티의 지원을 받았습니다. 가벼운 네이티브 앱을 선호하는 흐름과 MCP 및 AI 에이전트 연동 트렌드가 맞물립니다. 4.0에서 플러그인과 캡슐 미리보기가 추가된 점도 관심을 끈 이유로 보입니다.

### 실용성 평가
설치가 필요 없어 바로 쓸 수 있고, 완전 오프라인으로 동작합니다. 다만 다음 주의점이 있습니다.
- Windows x64 전용입니다.
- 4.0은 beta 단계이며 플러그인과 MCP는 Preview입니다.
- 라이선스가 NOASSERTION이라 상업적 이용 전에 확인이 필요합니다.
- 쓰기 가능한 전용 폴더에 두어야 합니다.
- 기여 가이드가 중국어 위주입니다.

개인 용도로는 성숙도가 충분해 보이지만, 실험 기능은 안정성을 확인한 뒤 쓰는 편이 좋습니다.

---
