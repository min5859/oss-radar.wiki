# Weekly OSS Radar - 2026-12-13

> Auto-generated on 2026-12-13 05:02 KST

---

## 1. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)

> 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护 | Cross-platform adult content client for images, videos, asmr, novels and game resources; unified search, rankings, reading, playback, subscriptions, offline downloads and privacy controls

- **Stars**: 9,668
- **Language**: TypeScript
- **License**: AGPL-3.0

### 한줄 요약
Hentai-Park는 여러 서드파티 사이트의 성인 콘텐츠(만화, 애니메이션, 영상, 음성, 소설, 게임)를 한곳에서 검색하고 보고 내려받을 수 있게 해 주는 크로스플랫폼 성인용 클라이언트입니다. 성인(18+) 전용이며, 원본 콘텐츠는 직접 호스팅하지 않습니다.

### 주요 기능
- **통합 검색**: 여러 사이트를 한 번에 검색합니다. 링크나 품번을 붙여 넣으면 해당 작품으로 바로 이동합니다.
- **읽기·재생**: 만화(스크롤, 페이지, 양면), 영상(회차 선택, 배속, 이어보기), 소설(북마크, 주석, 음성 낭독)을 지원합니다.
- **즐겨찾기·추적**: 그룹별로 정리하고 진행 상황을 저장합니다. 작가, 채널, 키워드를 구독해 새 챕터를 확인할 수 있습니다.
- **오프라인·내보내기**: 콘텐츠를 다운로드하고 CBZ를 가져오거나 내보냅니다. 이미지 챕터는 PDF로 내보낼 수 있습니다.
- **프라이버시·번역**: 앱 잠금, 시크릿 모드, 커버 블러, 스크린샷 방지를 제공합니다. 제목, 댓글, 본문, 자막, 채팅 번역과 태그 필터도 있습니다.

### 사용 시나리오
여러 사이트를 오가는 번거로움 없이 한 앱에서 검색하고 보고 싶을 때 씁니다. 이어보기와 신규 챕터 알림으로 연재물을 추적하거나, 오프라인용으로 내려받아 두는 경우에도 쓸 수 있습니다. 웹 게임을 설치 없이 플레이하는 용도도 있습니다. `.parkbak` 파일로 즐겨찾기와 진행 상황을 백업·복원할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이고 라이선스는 AGPL-3.0입니다. Android(7.0+), iOS/iPadOS(15+), Windows(x64/ARM64), Web 클라이언트를 제공하며, macOS 네이티브 클라이언트는 개발 중입니다. 서드파티 플러그인 구조로 사이트를 확장하고, Web 버전은 직접 배포(self-hosting)할 수 있습니다. 기기 간 자동 동기화는 없습니다.

### 주목 이유
Star가 9,668개에 이르며, 성인 콘텐츠 통합 클라이언트라는 수요가 큰 틈새를 채웠습니다. 작성자는 지인의 불편을 덜어 주려고 만든 작은 도구였는데 관심이 예상보다 컸다고 밝혔고, Android 버전은 약 2주 만에 대부분 완성했다고 합니다. AI 코딩 도구를 활용한 빠른 개발 사례라는 점도 화제가 된 맥락으로 보입니다.

### 실용성 평가
현재 일상 사용에 권장되는 것은 Android 휴대폰 버전뿐입니다. 태블릿, iOS, Windows 등은 아직 프로토타입 검증 단계입니다. iOS IPA는 직접 서명해야 설치할 수 있습니다. 백업과 반검색 기록은 암호화되지 않으며, 로그인 정보나 Cookie가 파일에 담길 수 있어 보관에 주의해야 합니다. 지역에 따라 VPN이나 프록시가 필요할 수 있습니다. 서드파티 사이트와 플러그인에 의존하므로 안정성과 보안은 직접 판단해야 합니다. 저작권과 현지 법규 문제도 있어 성인이 합법적인 범위 안에서만 써야 합니다.

---

## 2. [rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)

> Claude Code learns from your corrections: self-correcting memory that compounds over 50+ sessions. Context engineering, parallel worktrees, agent teams, and 17 battle-tested skills.

- **Stars**: 2,984
- **Language**: JavaScript
- **Topics**: agent-orchestration, ai-agents, ai-coding, ai-workflow, claude, claude-code, claude-code-plugin, claude-code-skills, claude-skills, codex, context-engineering, cursor, developer-tools, gemini-cli, hooks, productivity, self-correction, workflow, worktrees

### 한줄 요약
Pro Workflow는 Claude Code에 수정 내용과 코딩 결정을 SQLite에 저장하고 검색하게 해 주는 플러그인입니다. 세션이 바뀌어도 이전 교정 내용을 이어서 쓸 수 있습니다. 스킬은 Codex, Cursor 같은 다른 에이전트에서도 쓸 수 있습니다.

### 주요 기능
- **교정 규칙 저장·재사용**: `/pro-workflow:learn save`로 규칙을 저장하고, `/pro-workflow:search`와 `/pro-workflow:replay`로 다음 세션에서 다시 찾아봅니다. Stop hook은 `[LEARN]` 블록을 자동으로 저장할 수 있습니다.
- **로컬 위키**: `/pro-workflow:wiki`로 결정, 근거, 예외를 마크다운으로 기록합니다. 키워드 검색은 provider 키 없이 동작하고, HTML 뷰어도 생성합니다.
- **개별 스킬 설치**: `npx skills add`로 `session-handoff`, `module-map` 같은 스킬을 단독으로 설치합니다. Codex 등 호환 에이전트에서 쓸 수 있습니다.
- **일상 업무 명령어**: `develop`, `commit`, `permission-tuner`, `wrap-up`, `handoff` 등을 제공합니다.
- **선택적 리서치 도구**: 자동 리서치(기본 비활성), 임베딩, 모델 비교를 지원합니다.

### 사용 시나리오
결제 타임아웃 후 재시도에서 새 idempotency key를 써서 이중 결제가 난 버그를 고쳤다고 해 보겠습니다. 이 교정을 규칙으로 저장해 두면, 나중에 같은 코드를 수정하기 전에 `replay`로 규칙을 확인하고 위키에서 당시 판단 근거를 읽을 수 있습니다. 작업을 마칠 때는 `handoff`로 다음 세션에 이어갈 내용을 넘깁니다.

### 기술 스택
- 주 언어는 JavaScript(Node.js 22, TypeScript 빌드)입니다.
- 저장소는 로컬 SQLite(`~/.pro-workflow/data.db`)입니다.
- 구성은 Claude Code 플러그인(commands, hooks, agents, skills)과 Bash 스크립트입니다.
- 위키 파일은 `~/.pro-workflow/wikis/` 또는 프로젝트의 `.claude/wikis/`에 저장됩니다.
- 검증은 `npm test`, `tsc`, 통합 테스트, 오프라인 점검 스크립트로 합니다.

### 주목 이유
Star가 2,984개이고 Claude Code 플러그인·스킬 생태계와 컨텍스트 엔지니어링에 대한 관심이 커지는 흐름 위에 있습니다. 세션이 끝나면 맥락이 사라진다는 불편을 영속 메모리로 해결하려는 프로젝트입니다. 병렬 worktree, 에이전트 팀 같은 최신 워크플로도 함께 다룹니다.

### 실용성 평가
- 플러그인 설치는 간단하지만, 빌드(`npm ci`, `npm run build`, `npm run db:init`)와 `sqlite3` CLI, Bash가 필요합니다.
- 키 없이 로컬에서 돌아가고, `doctor` 명령과 오프라인 점검 스크립트로 설치 상태를 확인할 수 있습니다.
- 라이선스가 명시되어 있지 않으니 팀에서 쓰기 전에 확인해야 합니다.
- 규칙에 비밀 정보를 넣지 않도록 주의해야 합니다.
- 일부 기능(hooks, DB)은 Claude Code 전용입니다.
- 스킬 수가 많아 처음에는 `skill-router`로 필요한 것만 골라 쓰는 편이 좋습니다.

---

## 3. [PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2)

- **Stars**: 2,175
- **Language**: Lua
- **License**: NOASSERTION

### 한줄 요약
Path of Building 2는 Path of Exile 2용 오프라인 빌드 플래너로, 캐릭터의 DPS, 방어력, 패시브 트리, 장비 효과를 시뮬레이션하는 Lua 기반 커뮤니티 도구입니다.

### 주요 기능
- **공격/방어 계산**: 스킬 DPS, 지속 피해, life/mana/ES 총량, 예약량을 계산합니다. 오라, 버프, 저주, 몬스터 저항도 반영하며, 상세 계산 내역 탭을 제공합니다.
- **패시브 트리 플래너**: 대부분의 radius/conversion 쥬얼과 timeless jewel을 지원합니다. Shift 경로 추적을 쓸 수 있고, 노드별 효과를 실시간으로 비교할 수 있습니다.
- **스킬/아이템 플래너**: 메인·서포트 스킬을 여러 개 구성하고, 게임 내 아이템을 복사해 붙여 넣을 수 있습니다. 트레이드 사이트 검색, 유니크 DB, 크래프팅 시스템, 레어 템플릿도 포함합니다.
- **임포트/공유**: 기존 캐릭터를 불러오고, PathOfExile.com과 PoEPlanner.com 트리 링크를 가져올 수 있습니다. 공유 코드로 빌드를 공유할 수 있습니다.
- **자동 업데이트**: 대부분의 업데이트가 몇 초 만에 적용됩니다.

### 사용 시나리오
PoE2 유저가 새 빌드를 설계하거나 장비 교체 효과를 사전에 수치로 검증할 때 씁니다. 트레이드에서 가장 효율적인 업그레이드 아이템을 찾거나, 파티 플레이용 서포트 빌드를 구성하거나, 커뮤니티에 빌드 코드를 공유하는 경우에도 유용합니다.

### 기술 스택
언어는 Lua이고 데스크톱 앱 형태입니다. 설치 마법사와 portable zip으로 배포하며, 인터넷 없이 동작하는 오프라인 구조입니다. 원작 Path of Building의 계산 엔진을 PoE2 데이터에 맞게 확장한 포크 계열입니다. 라이선스는 MIT이고, 서드파티 라이선스는 LICENSE.md에 별도로 명시되어 있습니다.

### 주목 이유
현재 Star는 2,175개입니다. PoE2의 시즌과 패치마다 빌드 이론화 수요가 급증하는데, 이 도구는 사실상 필수 유틸리티로 자리 잡았습니다. 신규 콘텐츠가 나올 때마다 데이터와 모드 지원이 갱신되어 커뮤니티의 관심이 이어집니다.

### 실용성 평가
바로 사용할 수 있고, 릴리스 페이지에서 설치 파일을 받아 쓰면 됩니다. 자동 업데이트와 활발한 커뮤니티 기여 체계(CONTRIBUTING.md, CHANGELOG.md)도 갖춰 성숙도가 높습니다. 다만 일부 패시브와 아이템 모드는 미지원(빨간색 표시)일 수 있어 계산값이 실제와 다를 수 있습니다. PoE2가 아직 변화가 큰 시기라서 패치 직후에는 데이터 반영이 늦어질 수 있습니다.

---

## 4. [OpenTodoApp/OpenTodo](https://github.com/OpenTodoApp/OpenTodo)

> Your tasks, your server. An open-source, local-first task manager you can host yourself. Everything you expect from a commercial task app, without the subscription or the lock-in.

- **Stars**: 1,458
- **Language**: TypeScript
- **Topics**: caldav, end-to-end-encryption, golang, gtd, kanban, local-first, mcp, offline-first, productivity, pwa, react, self-hosted, selfhosted, sqlite, task, task-manager, todo, todo-app, todoist-alternative
- **License**: AGPL-3.0

### 한줄 요약
OpenTodo는 Go 바이너리와 SQLite 하나로 직접 호스팅할 수 있는 오픈소스 local-first 태스크 매니저로, 구독이나 락인 없이 상용 To-do 앱의 기능을 제공합니다(AGPL-3.0, star 1,458개).

### 주요 기능
- **자연어 빠른 입력**: `Call Sarah next Wed 3pm #work p1`처럼 입력하면 날짜·시간·프로젝트·우선순위가 자동 설정됩니다. 음성 입력, 브라우저 확장(Chrome/Firefox), 이메일 전달로도 캡처할 수 있습니다.
- **일정 계획과 집중**: Today, Day/Week 캘린더 타임블로킹, Pomodoro/Flowtime 타이머로 작업 시간을 기록합니다.
- **공유와 협업**: 프로젝트 단위로 viewer/editor/admin 권한을 주고, 담당자 지정과 댓글을 지원하며 오프라인 편집도 가능합니다.
- **데이터 주권**: 전체 export/import, 암호화 백업(디스크·S3·WebDAV), E2EE, Todoist·TickTick·Things 등에서 가져오기를 지원합니다.
- **확장성**: MCP 연동 AI, `ot` CLI, Obsidian 플러그인, CalDAV, REST API(OpenAPI 3.1)를 제공합니다.

### 사용 시나리오
개인이나 가족이 Todoist 같은 구독형 서비스를 대체하려는 경우에 적합합니다. 소규모 팀이 프로젝트를 공유하며 칸반 보드로 관리하는 경우나, 홈서버(Raspberry Pi, 512MB VPS, Unraid, Home Assistant)에서 개인정보를 직접 통제하려는 경우에도 쓸 수 있습니다. 네트워크가 불안정한 환경에서 오프라인으로 쓰다가 재연결 시 동기화하는 용도도 가능합니다.

### 기술 스택
- 서버: Go + SQLite 단일 파일. 웹 앱을 바이너리에 내장하며 유휴 메모리는 약 20MB입니다.
- 클라이언트: TypeScript, React PWA, IndexedDB, iOS/Android 앱.
- 동기화: hybrid logical clock 기반 필드 단위 last-writer-wins op 로그를 사용하고, 노트는 문자 단위로 병합합니다. REST, CalDAV, 이메일, import가 모두 같은 op 로그로 기록됩니다.
- 배포: Docker(amd64/arm64), 단일 바이너리, Helm 등 21개 플랫폼을 지원합니다.

### 주목 이유
SaaS 구독 피로와 self-hosted, local-first 흐름이 맞물려 있습니다. 여기에 MCP를 통한 AI 에이전트 연동까지 갖춰 1,400개 이상의 star를 모았습니다. iOS/Android 앱 출시, PikaPods 같은 관리형 호스팅, 1.x 호환성 보장도 관심을 끈 요인입니다.

### 실용성 평가
Docker 한 줄(`docker run ... opentodo:stable`)로 설정 없이 바로 시작할 수 있고, 데모도 공개되어 있습니다. 1.x 안정성 정책과 문서화 수준이 높아 성숙도는 좋은 편입니다. 다만 AGPL-3.0이므로 수정본을 네트워크 서비스로 제공하면 소스를 공개해야 합니다. 프로젝트 역사가 짧고 1인 메인테이너 중심으로 보여 장기 유지 가능성은 확인이 필요합니다. 인터넷에 노출할 때는 setup code와 리버스 프록시 설정이 필요합니다.

---

## 5. [Razeeman/Android-SimpleTimeTracker](https://github.com/Razeeman/Android-SimpleTimeTracker)

> Simple app that tracks time.

- **Stars**: 1,264
- **Language**: Kotlin
- **Topics**: android, kotlin, productivity, time-tracker
- **License**: GPL-3.0

### 한줄 요약
Simple Time Tracker는 Android에서 활동별 소요 시간을 기록하고 통계로 보여주는 오픈소스(GPL-3.0) 시간 추적 앱입니다. Kotlin으로 작성되었고 Stars는 1,264개입니다.

### 주요 기능
- 활동(타이머)을 시작·중지하며 기록하고, 카테고리와 태그로 분류합니다.
- 파이 차트와 바 차트 기반의 상세 통계, 목표(Goals), 리마인더, 복합 규칙(Complex Rules)을 제공합니다.
- Pomodoro 모드, 위젯, 알림, 단축키(Shortcuts), 활동 추천 기능이 있습니다.
- 데이터베이스 백업·복원, 자동 백업, CSV 내보내기를 지원합니다.
- Wear OS 앱과 complication으로 시계에서도 타이머를 제어할 수 있고, 다크 모드와 다국어 번역을 지원합니다.

### 사용 시나리오
- 업무, 공부, 운동, 취미에 쓴 시간을 정확히 파악하고 싶은 개인 사용자에게 맞습니다.
- 프리랜서가 프로젝트별 작업 시간을 기록하고 CSV로 정리하는 데 쓸 수 있습니다.
- 집중 시간 관리(Pomodoro)나 주간 목표 달성도 점검에도 쓸 수 있습니다.
- 계정이나 서버 없이 기기 안에서만 데이터를 관리하려는 프라이버시 중시 사용자에게 적합합니다.

### 기술 스택
- 언어는 Kotlin이고, Gradle Kotlin DSL을 사용하는 멀티 모듈, Single Activity 구조입니다.
- MVVM(Jetpack ViewModel + LiveData), Jetpack Navigation, Jetpack Compose를 함께 사용합니다.
- Hilt, Room(마이그레이션 포함), Coroutines, View Binding, EmojiCompat을 씁니다.
- 파이 차트, 바 차트, 캘린더 등 커스텀 View와 Adapter Delegates, DiffUtils를 구현했습니다.
- `features/` 아래 약 30개의 기능 모듈로 나뉘고, 단위 테스트·UI 테스트·GitHub Actions CI를 갖췄습니다.
- 빌드 flavor는 base(F-Droid, Google Play 서비스와 Wear OS 없음)와 play(Google Play, Wear OS 지원) 두 가지입니다.

### 주목 이유
README에는 이번 주 급부상한 근거가 없습니다. 자료만 보면 최근 갱신(2020~2025 저작권 표기)이 이어지는 꾸준한 프로젝트로, 광고와 추적이 없는 FOSS 생산성 앱을 찾는 흐름 속에서 관심을 받는 것으로 보입니다. F-Droid, Google Play, GitHub Releases로 모두 배포되어 접근성이 좋습니다.

### 실용성 평가
- 즉시 설치해 쓸 수 있고, 여러 스토어와 다국어 지원이 있어 성숙도가 높습니다.
- 모듈 구조와 테스트·CI가 잘 갖춰져 있어 Android 아키텍처 학습용 레퍼런스로도 가치가 있습니다.
- 주의점은 두 가지입니다. 앱 본체는 GPL-3.0이고 Wear OS 앱은 MPL-2.0이라 포크나 재사용 시 라이선스를 확인해야 합니다. Wear OS는 play flavor에서만 쓸 수 있습니다.
- 기기 로컬 저장 방식이라 백업을 직접 챙겨야 하고, 플랫폼은 Android로 한정됩니다.

---
