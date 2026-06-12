# Weekly OSS Radar - 2026-06-13

> Auto-generated on 2026-06-13 05:02 KST

---

## 1. [iptv-org/iptv](https://github.com/iptv-org/iptv)

> Collection of publicly available IPTV channels from all over the world

- **Stars**: 117,955
- **Language**: TypeScript
- **Topics**: iptv, m3u, playlist, streams, tv
- **License**: Unlicense

### 한줄 요약
iptv-org/iptv는 전 세계에서 공개적으로 접근 가능한 IPTV 라이브 채널 스트림을 M3U 플레이리스트 형태로 모아 제공하는 대규모 오픈 데이터 프로젝트입니다.

### 주요 기능
- 전 세계 공개 IPTV 채널을 통합한 메인 플레이리스트 제공
- VLC 등 live streaming 지원 플레이어에서 바로 열 수 있는 M3U 링크 제공
- 국가·카테고리 등으로 나뉜 추가 플레이리스트 문서 제공
- iptv-org/epg를 통한 Electronic Program Guide 연동
- iptv-org/database, iptv-org/api, awesome-iptv와 연결된 생태계 제공

### 사용 시나리오
사용자는 `https://iptv-org.github.io/iptv/index.m3u` 링크를 VLC, Kodi, IPTV 앱, 미디어 서버 등에 붙여 넣어 공개 TV 스트림을 바로 시청할 수 있습니다. 개발자는 공개 방송 스트림 목록이 필요한 앱, 테스트용 미디어 플레이어, EPG 연동 실험, 국가별 채널 탐색 도구를 만들 때 데이터 소스로 활용할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며, 핵심 산출물은 M3U playlist입니다. 채널 데이터는 별도 저장소인 `iptv-org/database`에서 가져오고, EPG는 `iptv-org/epg`, API 문서는 `iptv-org/api`와 연동됩니다. GitHub Actions의 `update.yml` 워크플로로 플레이리스트 갱신을 자동화하는 구조이며, 라이선스는 사실상 퍼블릭 도메인에 가까운 Unlicense/CC0 계열입니다.

### 주목 이유
Stars가 117,955개에 달할 만큼 IPTV·M3U·streaming 영역에서 사실상 표준 데이터셋처럼 쓰이는 저장소입니다. 최근 미디어 앱, 홈서버, self-hosted TV 환경, 글로벌 콘텐츠 접근성에 대한 관심이 커지면서 공개 스트림 목록을 안정적으로 관리하는 프로젝트의 가치가 높습니다. 단순한 링크 모음이 아니라 database, EPG, API, awesome-iptv로 역할을 분리한 점도 지속적인 커뮤니티 확장에 유리합니다.

### 실용성 평가
즉시 사용성은 높습니다. M3U URL 하나만 플레이어에 넣으면 바로 테스트할 수 있고, 별도 서버 구축도 필요 없습니다. 다만 README가 명시하듯 이 저장소는 동영상 파일을 호스팅하지 않고 사용자 제출 공개 URL만 포함하므로, 채널별 가용성·화질·지역 제한은 일정하지 않을 수 있습니다. 저작권 이슈가 있는 링크는 issue를 통해 제거될 수 있어 상업 서비스의 핵심 의존성으로 쓰기보다는 공개 데이터 참고용, 개인용 시청 환경, 개발·검증용으로 활용하는 것이 적절합니다.

---

## 2. [mindsdb/minds](https://github.com/mindsdb/minds)

> General-purpose AI designed for knowledge workers — creators, strategists, and operators — and individuals seeking AI systems they can truly control to help them get work done, with full flexibility to extend and deploy anywhere (VPC, on-prem, or cloud).

- **Stars**: 39,295
- **Language**: Dockerfile
- **Topics**: agents, ai, analytics, artificial-inteligence, bigquery, business-intelligence, databases, hacktoberfest, llms, mcp, mssql, mysql, postgresql, rag
- **License**: MIT

### 한줄 요약
MindsDB의 `minds`는 지식 노동자가 반복 업무를 자동화하고 내부 AI 도구를 직접 만들 수 있도록 설계된 범용 AI cowork 플랫폼입니다.

### 주요 기능
- 리포트 작성, 모니터링, 워크플로우처럼 읽기·쓰기 중심의 반복적인 다단계 업무 자동화
- 엔지니어링 없이 내부용 AI 앱, 문서, deck, 분석 산출물 제작 및 팀 배포
- Web, macOS, Windows용 데스크톱 앱 제공
- Cloud, VPC, On-Prem, Air-Gapped, Hybrid 환경 배포 지원
- PostgreSQL, MySQL, MSSQL, BigQuery 등 데이터베이스 및 RAG·LLM·MCP 기반 워크플로우와 연결 가능한 구조

### 사용 시나리오
전략팀이 시장 조사 리포트를 주기적으로 만들거나, 운영팀이 지표 모니터링과 알림 보고서를 자동화하거나, 기획자가 사내 지식과 데이터를 바탕으로 팀 전용 AI 분석 도구를 만드는 상황에 적합합니다. 특히 데이터와 권한을 외부 SaaS에 완전히 맡기기 어려운 기업이 VPC, on-prem, air-gapped 환경에서 통제 가능한 AI 시스템을 운영하려는 경우 활용도가 높습니다.

### 기술 스택
레포지토리 메인 언어는 Dockerfile로 표시되며, Python 3.10.x, 3.11.x, 3.12.x, 3.13.x를 지원합니다. 실행 방식은 Electron 기반 Desktop app, Web app, production build, macOS/Windows 패키징으로 나뉘며 `make setup`, `make dev`, `make dev-web`, `make build`, `make dist-mac`, `make dist-win` 명령을 제공합니다. 라이선스는 MIT입니다.

### 주목 이유
이 프로젝트는 GitHub Stars 39,295개를 보유한 대형 오픈소스 AI 프로젝트로, 최근 AI agent, RAG, MCP, business intelligence, database 통합 수요가 커지는 흐름과 잘 맞습니다. 단순 챗봇이 아니라 지식 노동자의 실제 업무 산출물과 내부 도구 제작을 겨냥하고, 배포 위치를 Cloud부터 air-gapped 환경까지 열어둔 점이 기업 AI 도입 트렌드에서 강점입니다.

### 실용성 평가
Web 서비스와 macOS/Windows 설치 파일이 제공되어 바로 체험하기 쉽고, 소스 빌드 경로도 비교적 명확합니다. 다만 README 기준으로 구체적인 모델 구성, 권한 설계, 운영 비용, 엔터프라이즈 보안 기능의 세부는 문서 확인이 필요합니다. 성숙도는 높은 편이지만 실제 도입 전에는 사내 데이터 연결, 배포 환경, 권한 관리, 보안 정책을 검증해야 합니다.

---

## 3. [phuryn/pm-skills](https://github.com/phuryn/pm-skills)

> PM Skills Marketplace: 100+ agentic skills, commands, and plugins — from discovery to strategy, execution, launch, and growth.

- **Stars**: 16,876
- **Topics**: agent-skill-repository, agent-skills, agentic-skills, claude-code-marketplace, claude-code-plugins, claude-cowork-plugin, product-management
- **License**: MIT

### 한줄 요약
phuryn/pm-skills는 Product Manager가 Claude Code, Claude Cowork, Codex 등 AI 어시스턴트에서 제품 발견부터 전략, 실행, 출시, 성장까지 구조화된 PM 워크플로를 실행할 수 있게 해주는 agentic skills marketplace입니다.

### 주요 기능
- 9개 plugin에 걸쳐 68개 PM skills와 42개 chained workflows 제공
- `/discover`, `/strategy`, `/write-prd`, `/plan-launch`, `/north-star` 등 PM 실무 중심 command 지원
- Teresa Torres, Marty Cagan, Alberto Savoia 등 검증된 제품 프레임워크를 AI 작업 흐름에 내장
- Claude Code, Claude Cowork, Codex CLI, Gemini CLI, OpenCode, Cursor, Kiro 등 다양한 도구와 호환
- discovery, strategy, execution, market research, analytics, GTM, growth, AI shipping까지 PM 전 과정을 커버

### 사용 시나리오
신규 제품 아이디어를 검증하거나, PRD를 작성하거나, feature request를 우선순위화하거나, launch plan과 GTM 전략을 세울 때 사용할 수 있습니다. 예를 들어 `/discover AI-powered meeting summarizer`처럼 입력하면 아이디어 발산, assumption mapping, 위험 가정 우선순위화, experiment 설계까지 이어지는 제품 발견 흐름을 실행할 수 있습니다.

### 기술 스택
주요 구성은 `SKILL.md` 기반의 universal skill format, Claude slash command, plugin marketplace 구조입니다. Claude Code에서는 `claude plugin marketplace add phuryn/pm-skills`로 설치하고, Codex CLI에서는 `codex plugin marketplace add phuryn/pm-skills` 및 `codex plugin add` 방식으로 사용할 수 있습니다. 라이선스는 MIT이며, 언어 필드는 별도 지정되어 있지 않습니다.

### 주목 이유
이 저장소는 16,876 stars를 기록한 PM 특화 AI workflow 저장소로, 단순 문서 생성이 아니라 PM 의사결정 구조 자체를 AI에 주입한다는 점이 강점입니다. 최근 AI coding agent와 agent skill repository 흐름이 확산되는 가운데, product-management 영역에 특화된 100개 이상 skills, commands, plugins 조합을 제공한다는 점에서 차별성이 큽니다.

### 실용성 평가
즉시 사용성은 높습니다. Claude Cowork 사용자는 GitHub marketplace로 9개 plugin을 한 번에 설치할 수 있고, Claude Code와 Codex CLI도 공식 명령 예시가 제공됩니다. 다만 Codex에서는 `/slash` command가 그대로 실행되지는 않으며, workflow를 자연어로 설명하거나 command file을 skill로 변환해야 합니다. PM 실무 프레임워크가 풍부하지만, 조직별 프로세스와 용어에 맞게 결과물을 검토·조정하는 과정은 필요합니다.

---

## 4. [refactoringhq/tolaria](https://github.com/refactoringhq/tolaria)

> Desktop app to manage markdown knowledge bases

- **Stars**: 15,691
- **Language**: TypeScript
- **License**: AGPL-3.0

### 한줄 요약
Tolaria는 macOS, Windows, Linux에서 동작하는 TypeScript 기반 데스크톱 앱으로, markdown 지식 베이스를 파일·Git 중심으로 관리하는 오픈소스 도구입니다.

### 주요 기능
- plain markdown 파일과 YAML frontmatter 기반 노트 관리
- 모든 vault를 Git repository로 다뤄 버전 이력과 원격 저장소 활용 가능
- 오프라인 우선 구조로 계정, 구독, 클라우드 의존성 없이 사용
- Claude Code, Codex CLI, Gemini CLI 등 AI agent 작업 흐름 지원
- 키보드 중심 Editor와 Command Palette 제공

### 사용 시나리오
Tolaria는 개인의 second brain, 일지, 업무 지식 저장소를 장기적으로 관리하려는 사용자에게 적합합니다. 작성자는 실제로 10,000개 이상의 노트로 구성된 개인 workspace를 매일 운영한다고 설명합니다. 회사에서는 문서 저장소를 AI context로 정리하거나, OpenClaw/assistants memory와 절차 문서를 Git 기반으로 관리하는 용도로 쓸 수 있습니다.

### 기술 스택
주요 언어는 TypeScript이며, 앱은 Tauri, React, TypeScript로 구축되어 있습니다. 로컬 개발에는 Node.js 20+, pnpm 8+, Rust stable이 필요하고, Linux에서는 WebKit2GTK 4.1과 GTK 3 의존성이 필요합니다. 개발 모드는 `pnpm dev`로 브라우저 mock mode를 `http://localhost:5173`에서 실행하거나, `pnpm tauri dev`로 네이티브 데스크톱 앱을 실행하는 방식입니다.

### 주목 이유
Tolaria는 현재 GitHub Stars 15,691개를 기록하고 있으며, markdown, Git, offline-first, AI agent workflow라는 최근 개발자 생산성 트렌드를 한데 묶고 있습니다. 특히 Obsidian류 지식 관리 도구의 휴대성과 AI coding agent 시대의 “파일 기반 context” 요구를 동시에 겨냥한다는 점이 주목할 만합니다. Homebrew 설치(`brew install --cask tolaria`)와 macOS, Windows, Linux release 제공도 진입 장벽을 낮춥니다.

### 실용성 평가
README 기준으로 이미 stable release badge, CI, Codecov, CodeScene 상태 배지를 갖추고 있고, 공개 문서와 architecture docs, ADR까지 제공해 성숙도는 높은 편입니다. plain markdown과 Git-first 설계 덕분에 lock-in 위험도 낮습니다. 다만 라이선스가 AGPL-3.0-or-later이므로 기업 내 배포나 수정 버전 운영 시 의무 사항을 검토해야 하며, Linux 개발 환경은 시스템 의존성 설치가 다소 번거로울 수 있습니다.

---

## 5. [super-productivity/super-productivity](https://github.com/super-productivity/super-productivity)

> Super Productivity is an advanced todo list app with integrated Timeboxing and time tracking capabilities. It also comes with integrations for Jira, GitLab, GitHub and Open Project.

- **Stars**: 20,044
- **Language**: TypeScript
- **Topics**: android, flowmodoro, flowtime, habit-tracker, ios, issue-tracker, linux, local-first, macos, open-source, pomodoro, pomodoro-timer, privacy, productivity, task-manager, time-tracker, time-tracking, to-do-list, todo, windows
- **License**: MIT

### 한줄 요약
Super Productivity는 할 일 관리, timeboxing, time tracking, Pomodoro, 이슈 트래커 연동을 한곳에 묶은 TypeScript 기반 오픈소스 생산성 앱입니다.

### 주요 기능
- 프로젝트, 태그, 하위 작업, 색상 분류로 작업을 체계적으로 관리
- timeboxing과 time tracking을 통해 timesheet와 업무 요약을 생성하고 외부 근태 시스템에 내보내기 가능
- Pomodoro timer, break reminder, anti-procrastination, 개인 생산성 metrics로 집중 루틴 개선 지원
- Jira, Trello, GitHub, GitLab, Gitea, OpenProject, Linear, ClickUp, Azure DevOps 작업 자동 import 및 변경 알림
- Dropbox, WebDAV 동기화와 CalDAV 기본 연동, notes·files·bookmarks·commands 첨부 지원

### 사용 시나리오
개발자나 지식노동자가 GitHub/Jira 이슈를 개인 작업 계획으로 가져와 로컬에서 세부 작업을 쪼개고, 하루 단위 timeboxing으로 집중 시간을 배치한 뒤 실제 소요 시간을 기록하는 데 적합합니다. 회사에는 timesheet나 work summary를 제출하고, 개인적으로는 Pomodoro와 휴식 알림으로 과로와 산만함을 줄일 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며, Windows, macOS, Linux, Android, iOS, Web App을 모두 지원하는 크로스플랫폼 앱입니다. 로컬 우선(local-first), privacy 중심 구조를 강조하며 계정 등록이나 데이터 수집이 없습니다. 라이선스는 MIT이고, 공식 Wiki·DeepWiki·커뮤니티 문서가 함께 제공됩니다.

### 주목 이유
GitHub Stars 20,044개를 보유한 성숙한 생산성 도구로, 단순 todo-list를 넘어 issue tracker, calendar, time tracking, habit/focus 기능을 통합한 점이 강점입니다. 최근 생산성 도구 흐름이 “개인 데이터 통제”, “로컬 우선”, “개발 워크플로 통합”으로 이동하는 가운데, Super Productivity는 privacy와 오픈소스, 멀티플랫폼 배포를 모두 만족합니다.

### 실용성 평가
즉시 사용 가능한 수준입니다. Flathub, Snap Store, Microsoft Store, Google Play, F-Droid, App Store, GitHub Releases 등 배포 경로가 넓고 문서도 충실합니다. 다만 Web App은 Desktop 대비 제한이 있으므로 본격적인 파일 첨부, 로컬 기능, 시스템 통합이 필요하면 데스크톱 앱 사용이 적합합니다. 기능 범위가 넓어 초기 설정은 다소 필요하지만, Jira/GitHub 기반 업무를 하는 사용자에게 실용성이 높습니다.

---
