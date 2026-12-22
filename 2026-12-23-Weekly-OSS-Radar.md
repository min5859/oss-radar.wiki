# Weekly OSS Radar - 2026-12-23

> Auto-generated on 2026-12-23 05:02 KST

---

## 1. [twbs/bootstrap](https://github.com/twbs/bootstrap)

> The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web.

- **Stars**: 175,337
- **Language**: JavaScript
- **Topics**: bootstrap, css, css-framework, html, javascript, sass, scss
- **License**: MIT

### 한줄 요약
Bootstrap은 반응형·모바일 우선 웹 개발을 위한 가장 대중적인 오픈소스 HTML/CSS/JavaScript 프론트엔드 프레임워크이며, 현재 기본 브랜치에서는 Bootstrap 6(`6.0.0-alpha.2`)을 개발 중입니다.

### 주요 기능
- **반응형 그리드와 유틸리티**: `bootstrap-grid`, `bootstrap-reboot`, `bootstrap-utilities` CSS를 개별 또는 통합 번들로 제공합니다.
- **논리 속성 기반 LTR/RTL 지원**: 별도 RTL 빌드 없이 HTML 요소에 `dir="rtl"`만 지정하면 됩니다.
- **JS 컴포넌트 번들**: `bootstrap.bundle.js`에 Floating UI(팝오버·툴팁 위치 계산)와 Vanilla Calendar Pro(달력)가 포함됩니다.
- **다양한 배포 채널**: npm, yarn, Bun, Composer, NuGet, RubyGems, Meteor로 설치할 수 있습니다.
- **Sass/SCSS 소스 제공**: 변수와 믹스인을 수정해 테마를 커스터마이징할 수 있습니다.

### 사용 시나리오
- 디자이너 없이 관리자 페이지나 대시보드를 빠르게 만들 때 씁니다.
- 스타트업 MVP나 랜딩 페이지의 프로토타입을 제작할 때 유용합니다.
- 사내 도구나 문서 사이트에서 일관된 UI를 유지하고 싶을 때 적합합니다.
- 아랍어·히브리어 등 RTL 언어를 지원하는 다국어 서비스에도 쓸 수 있습니다.

### 기술 스택
- 언어는 JavaScript, Sass/SCSS, CSS, HTML입니다.
- 문서 사이트는 Astro로 빌드하고, 검색은 Pagefind로 제공합니다.
- 의존성은 Floating UI와 Vanilla Calendar Pro입니다. 이전 버전에 필요했던 jQuery는 쓰지 않습니다.
- 소스맵과 minified 산출물을 제공하며, 라이선스는 MIT입니다(문서는 Creative Commons).

### 주목 이유
Star가 약 175,337개로 CSS 프레임워크 중 최상위권입니다. 이번에 주목받는 이유는 Bootstrap 6 알파(`6.0.0-alpha.2`) 개발이 본격화됐기 때문으로 보입니다. 이 버전은 기본 브랜치에서 개발 중이며, 논리 속성 기반 RTL, Astro 기반 문서 사이트, Floating UI 및 달력 통합 등 현대적인 방향으로 개편되고 있습니다. 한편 Tailwind CSS 등의 유틸리티 퍼스트 프레임워크와 경쟁하는 흐름 속에서 Bootstrap의 대응 전략이라는 점도 관심을 끕니다.

### 실용성 평가
- **Bootstrap 5**: 안정적이며 `v5-dev` 브랜치에 있습니다. 운영 환경에는 이쪽이 안전합니다.
- **Bootstrap 6**: 현재 알파 단계라서 API가 바뀔 수 있습니다. 프로덕션 도입은 정식 릴리스 이후를 권장합니다.
- 2011년부터 이어진 프로젝트라 문서, 커뮤니티, 생태계가 매우 성숙해 있습니다.
- 주의할 점은 5에서 6으로 넘어갈 때 마이그레이션 비용이 생길 수 있다는 것입니다. 또한 기본 스타일이 비슷해 보일 수 있으니 차별화하려면 Sass 커스터마이징이 필요합니다.

---

## 2. [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)

> An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.

- **Stars**: 167,125
- **Language**: Python
- **Topics**: ai-skills, antigravity, claude, claude-code, codex, command-line, copilot, cursor-ai, html5, kiro, landing-page, mobile-ui, qoder, react, tailwindcss, trae, ui-design, uikit, windsurf-ai
- **License**: MIT

### 한줄 요약
UI UX Pro Max는 Claude Code, Cursor, Codex 등 20여 개 AI 코딩 어시스턴트에 전문가 수준의 UI/UX 디자인 지식과 추론 엔진을 제공하는 오픈소스 스킬입니다. (MIT, Python, ⭐167,125)

### 주요 기능
- **Design System Generator (v2.0)**: 프로젝트 요구사항을 분석해 패턴, 스타일, 색상, 타이포그래피, 이펙트, 안티패턴, 배포 전 체크리스트를 한 번에 생성합니다.
- **대규모 디자인 데이터**: 80개 검색 가능 UI 스타일(활성 51개), 194개 색상 팔레트, 74개 폰트 페어링, 25개 차트 유형, 141개 UX 가이드라인을 담고 있습니다.
- **194개 산업별 추론 규칙**: SaaS, 핀테크, 헬스케어 등 업종별로 맞는 스타일과 피해야 할 패턴을 제시합니다.
- **22개 기술 스택 지원**: React, Next.js, Vue, SwiftUI, Flutter, Jetpack Compose, WPF 등을 지원합니다.
- **토큰·미리보기 출력**: DTCG/CSS 디자인 토큰, `MASTER.md` 영속화, `preview.html`, RTL 필터를 제공합니다.

### 사용 시나리오
- "SaaS 랜딩 페이지 만들어줘"처럼 말하면 스킬이 자동 활성화되어 일관된 디자인 시스템 기반으로 코드를 생성합니다.
- 기존 React 앱의 테마를 시맨틱 토큰 기준으로 마이그레이션할 때 씁니다.
- `MASTER.md`와 페이지별 오버라이드로 세션 간 디자인 일관성을 유지할 때 씁니다.

### 기술 스택
- Python 3 표준 라이브러리만 사용하며, 네트워크 호출이 없고 설치도 필요 없습니다.
- BM25 검색 랭킹과 JSON 조건 기반 규칙 엔진을 씁니다.
- 데이터는 CSV로 관리하고, 설치용 CLI(`ui-ux-pro-max-cli`, npm)가 플랫폼별 템플릿을 생성합니다.
- semantic-release로 릴리스를 자동화합니다. 현재 `dev`는 베타, `main`은 정식 릴리스입니다.

### 주목 이유
AI 에이전트 "스킬" 생태계가 커지면서, 에이전트 간 호환(Claude Code, Cursor, Copilot, Gemini CLI, Kiro 등)이 되는 범용 디자인 스킬로 자리 잡았습니다. 167K star 규모로 AI가 만든 UI가 어색하다는 문제(예: AI 보라색 그라데이션)를 데이터 기반으로 해결한다는 점이 관심을 모읍니다. 또한 Claude Marketplace, `gh skill install` 등 설치 경로가 다양합니다.

### 실용성 평가
- `npm i -g ui-ux-pro-max-cli` 후 `uipro init --ai <도구>` 한 줄로 바로 쓸 수 있고, 성숙도도 높은 편입니다.
- 결과는 "가이드"이지 앱을 자동 수정하지 않으므로, 최종 검증(대비, 포커스, 반응형)은 사용자 몫입니다.
- 브랜드, 로고, CIP, 이미지 생성 같은 기능은 유료 Premium에만 있습니다.
- 구버전 `uipro-cli`는 사용하면 안 됩니다.

---

## 3. [xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager)

> A lightweight desktop app to manage, sync, and organize AI agent skills across 50+ coding tools — Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more.

- **Stars**: 8,207
- **Language**: Rust
- **Topics**: agent-skills, agent-skills-manager, ai-agents, ai-coding, claude-code, claude-code-skills, claude-skills, cli, codex, cursor, desktop-app, developer-tools, gemini-cli, github-copilot, opencode, rust, skills-management, skills-manager, tauri
- **License**: MIT

### 한줄 요약
Skills Manager는 Claude Code, Codex, Cursor, Copilot, Gemini CLI 등 56개 AI 코딩 에이전트의 skills를 한곳에서 설치·동기화·정리하는 경량 데스크톱 앱(Tauri 2 + Rust)입니다.

### 주요 기능
- **통합 라이브러리**: Git 레포, 로컬 폴더, `.zip`/`.skill` 아카이브, skills.sh 마켓플레이스에서 설치하며 기본 저장 위치는 `~/.skills-manager`입니다.
- **Preset과 Workspace**: skills를 Preset으로 묶습니다. Global, Agent, Project, Linked Workspace 단위로 적용하며, 심볼릭 링크 또는 복사 방식으로 동기화합니다.
- **백업·멀티 디바이스 동기화**: GitHub 로그인 한 번으로 private 레포에 자동 백업합니다. skill 단위로 병합하고, 충돌이 나도 로컬 버전을 유지하며, 스냅샷 복원을 지원합니다.
- **CLI 제공**: `skills-manager-cli`로 `skills`, `presets`, `agents`, `git` 명령을 쓸 수 있고, `--json`과 `--dry-run` 옵션이 있습니다. 에이전트가 직접 skills를 관리할 수도 있습니다(`manage-skills` skill).
- **업데이트 추적·태깅·일괄 작업**: 업스트림 변경을 확인하고, 태그와 필터, 일괄 활성화·삭제를 지원합니다.

### 사용 시나리오
여러 AI 코딩 도구를 함께 쓰는 개발자가 같은 skills를 도구마다 수동으로 복사하는 번거로움을 줄일 수 있습니다. 노트북과 데스크톱 간 skills 환경을 맞추거나, 프로젝트별로 필요한 skills만 배포하는 경우에도 유용합니다. WSL 환경에서는 Linux CLI로 실제 symlink 배포를 할 수 있습니다.

### 기술 스택
- 프론트엔드: React 19, TypeScript, Vite, Tailwind CSS
- 데스크톱/백엔드: Tauri 2, Rust
- 저장소: SQLite(`rusqlite`), 백업은 Git 기반
- i18n: react-i18next
- 데스크톱 앱과 CLI가 같은 Rust 공유 코어와 DB를 사용합니다.
- 토큰은 OS 키체인에 저장합니다.

### 주목 이유
Agent skills가 Claude Code, Codex 등 여러 도구의 표준 확장 방식으로 퍼지면서 skills가 도구마다 흩어지는 문제가 커졌고, 이 프로젝트가 그 문제를 직접 다룹니다. 현재 star는 8,207개이며 Trendshift에 올라 있고 영상 소개도 활발합니다. 에이전트가 앱을 통해 skills를 관리하는 방식도 최근 흐름에 맞습니다.

### 실용성 평가
macOS(Homebrew), Windows(Scoop, exe, msi), Linux(AppImage, deb, rpm)용 설치 파일이 있어 바로 쓸 수 있습니다. macOS는 v1.29.0부터 서명·공증이 적용되어 이전 버전(v1.28.5 이하)에서 나던 실행 오류가 없습니다. 라이선스는 MIT입니다. 지원하는 에이전트 수가 많은 만큼 도구별 경로 호환성은 직접 확인해야 합니다. Windows 앱은 WSL 안에 symlink를 만들 수 없어 복사만 하므로, WSL에서는 Linux CLI를 쓰는 편이 좋습니다. 백업은 기본이 private GitHub 레포이고, 100MB가 넘는 skill은 백업에서 제외됩니다.

---

## 4. [cpamp-hq/cpamp](https://github.com/cpamp-hq/cpamp)

> Self-hosted AI gateway observability, token cost analytics, and operations control plane for CPA / CLIProxyAPI v8 — SQLite request tracing, redacted diagnosis, and zero prompt capture.

- **Stars**: 4,166
- **Language**: Go
- **Topics**: ai-gateway, cliproxyapi, cost-analysis, cpa, developer-tools, gateway-monitoring, go, observability, openai-compatible, react, request-monitoring, self-hosted, sqlite, usage-tracking
- **License**: MIT

### 한줄 요약
CPAMP(CPA Manager Plus)는 셀프호스팅 AI 게이트웨이 CPA / CLIProxyAPI v8의 요청 추적, 토큰 비용 분석, 쿼터·상태 모니터링, 운영 관리를 한곳에서 하는 관측성·컨트롤 플레인입니다. 프롬프트 본문은 저장하지 않습니다.

### 주요 기능
- **SQLite 요청 모니터링**: 계정·키·trace·지연시간·캐시 히트별로 검색하고, 민감정보를 가린(redacted) 실패 진단과 JSONL import/export를 지원합니다.
- **토큰 비용 분석**: input, output, reasoning, cache, service-tier, long-context 토큰별로 비용을 산출합니다. 가격은 `models.dev`를 우선 사용하고 LiteLLM, OpenRouter, 로컬 override를 보조로 씁니다.
- **쿼터·헬스 체크**: 쿼터 윈도우와 리셋 예측, 정기 헬스 체크, rate-limit 쿨다운 정책을 제공합니다.
- **암호화된 Client API Key 관리**: AES-GCM으로 암호화하고, 제어 prefix와 추론 prefix를 무작위로 분리합니다.
- **플러그인 생태계**: Plugin Host Bridge v1, CPAMP Plugins Store, 네이티브 OAuth를 지원합니다.

### 사용 시나리오
여러 provider의 모델 트래픽을 CPA로 라우팅하는 개인·팀 운영자가 사용할 수 있습니다. 어떤 키와 모델에서 비용이 발생하는지 추적하고, 실패 요청의 원인을 진단하고, 쿼터 소진 시점을 예측하는 데 적합합니다. 외부 전송 없이 자체 서버에서 운영해야 하는 환경에도 맞습니다.

### 기술 스택
백엔드는 Go(Manager Server, Ingress, Runtime Supervisor)이고, 프론트엔드는 React입니다. 저장소는 SQLite이며 `/data` 볼륨 하나에 모읍니다. 단일 컨테이너(`:18317`만 공개)와 PID 1 `cpamp-launcher` 구조를 쓰고, Docker(amd64/arm64)와 6개 플랫폼 Native 패키지로 배포합니다. Ed25519 서명 기반 자동 업데이트와 60초 Trial Rollback도 갖췄습니다. 라이선스는 MIT입니다.

### 주목 이유
Star가 4,166개입니다. 2027-01-01에 CPA가 `/v0/management`를 제거할 예정이라 `/v8/management`로 이전하려는 수요가 커졌고, v2(`v2.0.0-rc.2`) 프리릴리스가 나온 시점과도 맞물립니다. LLM 게이트웨이의 비용·관측성에 대한 관심이 커진 흐름도 한몫합니다. 텔레메트리가 없고 프롬프트를 저장하지 않는 점도 장점으로 꼽힙니다.

### 실용성 평가
Docker 한 줄 실행과 `cpamp initialize`로 바로 시작할 수 있고, 라이브 데모와 다국어 문서가 있어 진입 장벽은 낮습니다. 다만 v2는 아직 RC 단계이고 `:latest` 태그는 1.x 안정판을 가리킵니다. 1.x의 `/data` 볼륨을 v2에 직접 마운트하면 안 되며, 마이그레이션 스크립트를 써야 합니다. CPA 생태계에 종속적이라 CPA를 쓰지 않으면 의미가 없습니다. 플러그인은 same-origin으로 렌더링되므로 신뢰할 수 있는 것만 활성화해야 합니다.

---

## 5. [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)

> NVIDIA Open Computer Agent (NOCA): a computer-use agent and CLI for desktop, browser, and terminal workflows on isolated target machines.

- **Stars**: 8,249
- **Language**: Python
- **License**: Apache-2.0

### 한줄 요약
NVIDIA/NOCA는 격리된 대상 머신(VM)에서 데스크톱·브라우저·터미널 작업을 수행하는 컴퓨터 사용(computer-use) AI 에이전트와 Go CLI를 묶은, 보안 연구용 실험 툴킷입니다.

### 주요 기능
- **멀티 역할 에이전트**: Planner가 계획을 세우고, Executor가 computer·browser·terminal 도구로 실행하며, Assessor가 결과를 평가합니다.
- **격리 실행**: OpenShell 샌드박스에서 에이전트를 돌리고, 대상 VM(Multipass 또는 SSH 연결 머신)과는 HTTPS 서비스로만 통신합니다.
- **보안 통제**: 샌드박스 정책, 자격 증명 분리(CLI 라우터가 provider 키를 샌드박스 밖에 보관), 도구 승인(tool approval)을 지원합니다.
- **모델 구성 유연성**: planning과 execution에 서로 다른 OpenAI 호환 엔드포인트를 쓸 수 있고, MCP 서버 연동과 모델 없는 Lite 모드도 제공합니다.
- **감사·추적**: 작업 이벤트, 실행 기록, 결과물을 저장해 사후 분석이 가능합니다.

### 사용 시나리오
VM 8대와 샌드박스 8개를 한 터미널에서 병렬로 실행하는 대규모 실험에 쓸 수 있습니다. 예시 작업으로는 Street View 기반 사진 위치 추적, 기차 여행 예약, SolveSpace 3D 부품 재현, Overleaf 코멘트 처리, KiCad 회로 설계가 있습니다. 모델별 성능 비교와 실패 사례 분석 같은 연구에도 적합합니다.

### 기술 스택
- 에이전트는 Python 기반이며 Pydantic AI로 만들어졌습니다. 컨테이너 이미지는 `ghcr.io/nvidia/noca`로 배포됩니다.
- CLI는 Go로 작성되었고, VM 서비스는 HTTPS로 동작합니다.
- 문서는 Fern으로 빌드하며, 라이선스는 Apache-2.0입니다.
- 구조는 운영자 → CLI → OpenShell 샌드박스(에이전트) → 대상 VM 순입니다.

### 주목 이유
Star가 8,249개에 이르며, NVIDIA가 컴퓨터 사용 에이전트의 보안과 확장성을 다룬 논문(arXiv 2612.29645)과 블로그를 함께 공개했습니다. 벤치마크 결과도 눈에 띕니다. Claude Opus 5.5 기준 OSWorld 1.0은 88.1%(부분 점수 포함 90.8%), WebArena-Verified는 76.4%입니다. 에이전트 자율성이 커지면서 "범위 안에 가두는 통제"가 중요한 주제가 된 흐름과 맞닿아 있습니다.

### 실용성 평가
README가 "experimental"이라고 밝히고 있어, 프로덕션 도구라기보다 연구·평가용입니다. OpenShell, VM, 모델 엔드포인트를 모두 준비해야 해서 설정 부담이 있습니다. 모델 가중치는 포함되어 있지 않습니다. 참고 트레이스 데이터셋은 접근이 제한되어 있고, 결과는 모델·작업·환경에 따라 달라집니다. OSWorld 2.1은 완전 성공률이 44.4%여서 어려운 작업에서는 아직 한계가 있습니다. 보안 연구나 에이전트 벤치마킹이 목적이라면 바로 시도해 볼 만합니다.

---
