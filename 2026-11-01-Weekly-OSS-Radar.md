# Weekly OSS Radar - 2026-11-01

> Auto-generated on 2026-11-01 05:02 KST

---

## 1. [bregman-arie/devops-exercises](https://github.com/bregman-arie/devops-exercises)

> Linux, Jenkins, AWS, SRE, Prometheus, Docker, Python, Ansible, Git, Kubernetes, Terraform, OpenStack, SQL, NoSQL, Azure, GCP, DNS, Elastic, Network, Virtualization. DevOps Interview Questions

- **Stars**: 85,847
- **Language**: Python
- **Topics**: ansible, aws, azure, coding, containers, devops, docker, git, interview, interview-questions, kubernetes, linux, openstack, production-engineer, prometheus, python, sql, sre, terraform
- **License**: NOASSERTION

### 한줄 요약
bregman-arie/devops-exercises는 Linux, Kubernetes, AWS, Terraform, Network 등 DevOps·SRE 전반을 다루는 **2,624개**의 질문과 연습문제를 모아 둔 오픈소스 학습 저장소입니다. 현재 Stars는 **85,847**개입니다.

### 주요 기능
- DevOps, Git, Network, Kubernetes, Cloud(AWS/Azure/GCP), Linux, Terraform, Ansible, Observability 등 40여 개 주제로 분류된 Q&A를 제공합니다.
- 각 질문은 `<details>` 접기 형식이라 답을 가리고 스스로 점검하는 자가 학습에 적합합니다.
- OSI 모델, TCP 3-way handshake, DHCP, NAT, VLAN, OSPF 같은 핵심 개념을 간결하게 설명합니다.
- Python, Go, Perl 등 코딩 연습과 별도 레포(python-exercises, go-exercises)로 연결됩니다.
- PR로 문항을 추가할 수 있고, CONTRIBUTING.md와 FAQ가 있습니다.

### 사용 시나리오
- DevOps·SRE·Production Engineer 면접을 준비할 때 사용합니다.
- 팀 내 스터디나 온보딩에서 기초 개념을 점검할 때 사용합니다.
- 인프라 지식의 빈틈을 찾아 학습 로드맵을 짤 때 사용합니다.
- 면접관이 질문 목록을 구성할 때 참고 자료로 쓸 수 있습니다.

### 기술 스택
- 레포 언어는 Python으로 표시되지만, 실제 내용은 대부분 Markdown 문서입니다.
- 별도 의존성이나 런타임 없이 GitHub에서 바로 읽을 수 있습니다.
- `topics/` 디렉터리별로 주제를 나누고, README 상단의 이미지 테이블이 목차 역할을 합니다.
- 라이선스는 NOASSERTION으로, 명시적 라이선스가 없습니다.

### 주목 이유
- DevOps·클라우드 직군 채용이 늘면서 면접 대비 자료의 수요가 꾸준합니다. 이 저장소는 그 분야에서 가장 널리 알려진 자료 중 하나입니다.
- 이미 Stars가 8만 개를 넘었고, 주간 트렌딩에 다시 오른 것은 이런 지속적인 관심 때문으로 보입니다.
- 이번 주 구체적인 급상승 원인은 README만으로는 확인되지 않습니다.

### 실용성 평가
- 클론이나 설치 없이 즉시 볼 수 있어 접근성이 높고, 성숙도도 높습니다.
- 일부 항목은 답이 비어 있습니다(STP, VXLAN, GRE 등).
- 답변이 간략하거나 오래된 내용이 있을 수 있어 공식 문서로 교차 검증하는 것이 좋습니다.
- 저자도 FAQ에서 실제 면접 질문을 그대로 반영한 것은 아니라고 밝힙니다.
- 전달받은 README가 중간에 잘려 있어 전체 내용은 확인하지 못했습니다.

---

## 2. [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils)

> Free and open-source macOS menu bar toolkit.

- **Stars**: 31,800
- **Language**: Swift
- **Topics**: alt-tab, app-uninstaller, appkit, finder, free, keep-awake, mac-os, menu-bar, menubar, open-source, swift, swift-ui, system-monitor, uninstaller, volume-mixer, window-switcher
- **License**: GPL-3.0

### 한줄 요약
Vorssaint는 앱별 볼륨 믹서, 시스템 모니터, 앱 스위처, 클립보드 기록, 언인스톨러 등 유료 Mac 유틸리티 십수 개의 기능을 메뉴바 아이콘 하나에 담은 GPL-3.0 오픈소스 macOS 툴킷입니다.

### 주요 기능
- **사운드 제어**: 앱별 볼륨 조절, 100% 초과 부스트, 앱별 출력 장치 분리. 별도 오디오 드라이버가 필요 없습니다.
- **시스템 모니터링**: CPU, GPU, 메모리, 온도, 배터리 상태, 네트워크 트래픽을 보여 주고 팬 속도 제어(베타)와 알림을 지원합니다.
- **창·Dock 관리**: 실시간 미리보기 앱 스위처, 창 스냅, Dock Preview, ⌘Q/⌘W 오입력 방지.
- **생산성 도구**: 클립보드 기록, 텍스트 스니펫, Shelf, Command Bar, 스크린샷·녹화·OCR.
- **앱 관리**: Uninstaller, Cleaner, Homebrew 매니저, 포트 매니저, Keep awake.

### 사용 시나리오
통화는 헤드셋으로, 음악은 스피커로 분리해 재생할 수 있습니다. 개발 중 점유된 포트의 프로세스를 종료하거나, 앱을 지우면서 남은 캐시와 설정 파일까지 정리하는 데 쓸 수 있습니다. 멀티 모니터 환경의 창 배치와 밝기 제어, 뚜껑을 닫은 상태에서 작업 유지(Keep awake)도 가능합니다. Claude, Codex, Copilot 같은 AI 에이전트의 사용량과 한도를 Dynamic Island에서 확인하는 기능도 있습니다.

### 기술 스택
- **언어/프레임워크**: Swift, SwiftUI, AppKit
- **빌드**: `build.sh`와 Xcode Command Line Tools만 필요합니다.
- **구조**: 기능별로 설치·제거할 수 있는 모듈형 구조입니다. 제거한 기능은 로딩되지 않고, 다시 설치하면 설정이 복원됩니다.
- **배포**: Developer ID 서명 및 notarization을 거친 빌드를 Homebrew Cask나 릴리스 DMG로 받을 수 있습니다.

### 주목 이유
Star가 **31,800개**입니다. README에 따르면 첫 커밋 후 3일 만에 GitHub Trending 상위권과 Swift 차트 1위에 올랐고, Trendshift 주간·월간 랭킹에도 올라 있습니다. 구독료를 내는 유틸리티에 대한 피로감과 "무료·무계정·무텔레메트리" 메시지가 반응을 얻은 것으로 보입니다. AI 에이전트 사용량 추적 같은 최신 트렌드 기능을 넣은 점도 한몫했습니다.

### 실용성 평가
- **요구사항**: Apple Silicon Mac과 macOS 14 Sonoma 이상이 필요하며, Intel Mac은 지원하지 않습니다.
- **설치**: `brew install --cask vorssaint` 한 줄로 바로 쓸 수 있고, 권한 요청은 선택한 기능에 필요한 것만 합니다.
- **프라이버시**: 로컬 우선이며, 네트워크는 업데이트 확인이나 속도 테스트처럼 사용자가 볼 수 있는 동작에만 쓰입니다.
- **주의점**: 프로젝트가 매우 새롭습니다. 기능 범위가 넓은 만큼 안정성은 검증이 더 필요하고, Fan Control은 베타입니다. Accessibility나 화면 녹화 같은 강한 권한을 요구하는 기능이 많아 필요한 기능만 설치하는 편이 안전합니다. 또 GPL이어도 이름과 로고는 상표로 보호되므로, 포크하려면 별도의 정체성이 필요합니다.

---

## 3. [uditgoenka/autoresearch](https://github.com/uditgoenka/autoresearch)

> Claude Autoresearch Skill — Autonomous goal-directed iteration for Claude Code. Inspired by Karpathy's autoresearch. Modify → Verify → Keep/Discard → Repeat forever.

- **Stars**: 6,780
- **Language**: Shell
- **Topics**: ai, autonomous-agent, autoresearch, claude, claude-code, iteration, karpathy, productivity, skill
- **License**: MIT

### 한줄 요약
uditgoenka/autoresearch는 Karpathy의 autoresearch 원리(수정 → 검증 → 유지/폐기 → 반복)를 일반화한 스킬입니다. Claude Code, OpenCode, Codex, pi, Muse 같은 코딩 에이전트에 자율 반복 개선 루프를 부여합니다.

### 주요 기능
- **핵심 루프**: 한 번에 하나만 변경하고 git commit 후 기계적 검증(테스트·벤치마크)을 실행합니다. 개선되면 유지하고, 악화되면 자동 revert하며, 결과는 TSV로 기록합니다.
- **14개 서브커맨드**: `plan`, `debug`, `fix`, `security`(STRIDE·OWASP), `ship`, `scenario`, `predict`, `reason`, `probe`, `improve`, `evals`, `regression` 등을 제공합니다.
- **Autonomous Orchestrator (v2.2.0)**: 자연어 목표를 입력하면 분류하고 Success predicate를 도출한 뒤, 서브커맨드를 연쇄 실행합니다.
- **Fork-and-flush**: 정체(plateau)가 오면 최적 커밋에서 새 컨텍스트 브랜치를 분기합니다.
- **Guard와 Hooks**: Guard는 회귀를 방지하고, hooks는 `.env` 읽기와 force-push 같은 위험 동작을 차단합니다.

### 사용 시나리오
- 테스트 커버리지를 72%에서 90%로 올리거나 번들 크기·API 응답 시간을 줄일 때 사용합니다.
- 밤새 에러를 0으로 만들거나 버그를 일괄 탐색할 때 씁니다.
- PR 푸시 전에 `regression`으로 STABLE/UNSTABLE 판정을 받을 때 활용합니다.
- 마케팅이나 영업처럼 측정 가능한 지표가 있는 비코드 작업에도 적용할 수 있습니다.

### 기술 스택
- 주 언어는 Shell이며, 실체는 Markdown 기반 스킬·커맨드 파일입니다(SKILL.md 41줄 라우팅 + 커맨드별 94~120줄).
- `scripts/install.sh`와 `transform.sh`가 `.claude/` 구성을 `.opencode/`, `.agents/`, `.muse/`로 변환합니다.
- git을 메모리로 사용하며, 상태는 TSV와 `handoff.json`으로 전달합니다.
- v2.1.0에서 토큰 사용량을 약 95% 줄였습니다(약 100K → 5~8K).

### 주목 이유
- 현재 **6,780 stars**(v2.3.0)입니다.
- Karpathy의 autoresearch가 화제가 되면서, 에이전트에 "목표 + 지표 + 무한 루프"를 맡기는 흐름이 확산되고 있습니다.
- 여러 에이전트 플랫폼을 동시에 지원하고, 최신 논문(Fork-and-Flush 등)을 빠르게 반영했습니다.

### 실용성 평가
- MIT 라이선스이고 `npx skills add uditgoenka/autoresearch` 한 줄로 설치할 수 있어 도입 장벽이 낮습니다.
- 기본 반복 횟수가 제한(25회 등)되어 있고 Guard와 hooks로 안전장치를 갖췄습니다.
- 다만 신뢰할 수 있는 기계적 지표와 검증 명령을 직접 정의해야 효과가 있습니다.
- 설치 후 새 세션을 시작해야 하며, hooks는 Claude Code와 pi에서만 지원됩니다.
- 장시간 루프는 토큰 비용이 크고, 지표를 악용한 과최적화 위험이 있습니다.
- 일부 인용 논문과 수치는 README 자체 주장이므로 검증이 필요합니다.

---

## 4. [karanb192/awesome-claude-skills](https://github.com/karanb192/awesome-claude-skills)

> 🎯 The definitive collection of 50+ verified Awesome Claude Skills for Claude Code, Claude.ai, and API. Boost productivity with TDD, debugging, git workflows, document processing, and more. Community-driven, actively maintained.

- **Stars**: 580
- **Topics**: agent-skills, ai, anthropic, anthropic-claude, artifical-intelligence, automation, awesome, awesome-list, claude, claude-ai, claude-code, claude-code-skills, claude-skills, debugging, development-tools, llm, productivity, skills, tdd
- **License**: MIT

### 한줄 요약
`karanb192/awesome-claude-skills`는 Claude Code, Claude.ai, API에서 쓸 수 있는 Claude Skills를 카테고리별로 모아 둔 커뮤니티 디렉터리(awesome-list)입니다. 라이선스는 MIT이고 Star는 580개입니다.

### 주요 기능
- 문서·파일 처리, 테스트·품질, 디버깅, 협업·워크플로, 개발·아키텍처, 보안·성능, 미디어, 데이터, 금융·세무 등 카테고리별로 스킬을 분류합니다.
- 각 스킬은 소스 링크와 한 줄 설명을 함께 제공합니다. 예: `pdf`, `docx`, `systematic-debugging`, `test-driven-development`, `skill-creator`.
- "다음 작업에 무엇을 쓸까"에 맞춰 시작점을 추천하는 표(PDF 표 추출, 테스트 실패 원인 추적 등)를 제공합니다.
- `CONTRIBUTING.md`로 커뮤니티 기여 절차를 안내합니다.
- 설명에는 "50+ verified"라고 되어 있지만, README 본문의 목록은 이보다 훨씬 많은 항목을 담고 있습니다.

### 사용 시나리오
- 반복 업무를 자동화할 스킬을 찾을 때(Cmd/Ctrl+F로 검색).
- TDD, 체계적 디버깅, 코드 리뷰, git worktree 같은 개발 워크플로 스킬을 도입할 때.
- 팀에서 쓸 Claude 스킬 후보를 비교하거나, 직접 만든 스킬을 커뮤니티에 등록할 때.

### 기술 스택
- 실행 코드가 없는 Markdown 기반 큐레이션 저장소이며, 언어 정보도 없습니다.
- README의 표와 앵커 링크로 구성하고, `assets/header.svg`를 헤더로 사용합니다.
- 스킬 자체는 외부 저장소(`jeffallan/claude-skills`, Anthropic 공식 스킬 등)에 분산되어 있고, 이 저장소는 링크 인덱스 역할만 합니다.

### 주목 이유
- Anthropic의 Agent Skills 생태계가 커지면서 스킬을 찾아주는 디렉터리 수요가 늘었습니다.
- 토픽에 `claude-code`, `agent-skills`, `tdd`가 걸려 있고, MCP·유료 API 연동 스킬과 지역 특화 스킬(인도 세금, 일본 고향납세 등)까지 목록이 빠르게 넓어지고 있습니다.
- 이번 주 구체적인 Star 증가 수치는 제공된 정보에 없습니다.

### 실용성 평가
- 문서만 있는 저장소라 설치할 것이 없고, 링크를 따라가 개별 스킬을 쓰면 됩니다.
- README가 "포함이 보안 감사를 의미하지 않는다"고 명시합니다. 외부 스킬은 설치 전에 반드시 직접 검토해야 합니다.
- 일부 스킬은 유료 API나 계정, 제한적 라이선스(CC BY-NC-SA 등)가 필요합니다.
- 항목 수가 많고 검증 수준이 균일하지 않으므로, 공식 스킬과 평판 좋은 저장소 위주로 선별해서 쓰는 것이 좋습니다.

---

## 5. [soumatheusgomes/vibe-coding-toolkit](https://github.com/soumatheusgomes/vibe-coding-toolkit)

> A curated, battle-tested AI-coding toolkit: Claude Code plugins, subagent orchestration, quality gates, and ready-to-copy prompts, extracted from real production use.

- **Stars**: 2,170
- **Language**: JavaScript
- **Topics**: ai-agents, ai-coding, claude-code, developer-tools, llm-agents, prompts
- **License**: MIT

### 한줄 요약
`vibe-coding-toolkit`은 Claude Code·Codex 같은 AI 에이전트가 개발 머신과 개별 프로젝트를 설정하고 품질을 유지하도록 돕는 문서·프롬프트·템플릿 모음입니다. 현재 star는 2,170개, 라이선스는 MIT입니다.

### 주요 기능
- **머신 설정**: Node.js, Docker, 에이전트, 플러그인을 구성하고 버전과 백업 내역을 기록합니다.
- **신규 프로젝트 부트스트랩**: 프롬프트 두 줄로 Next.js(App Router, TypeScript, Tailwind, Drizzle/PostgreSQL, Vitest) 기반과 문서 9종을 만듭니다.
- **기존 프로젝트 도입**: 진단, 브레인스토밍, 구성, 검증 순서로 진행합니다. 재실행해도 기존 스택과 커스터마이징을 보존합니다.
- **서브에이전트 오케스트레이션**: 작업 복잡도와 위험도에 따라 모델과 effort를 고르고, 병렬 wave로 작업합니다.
- **품질 게이트와 프롬프트 라이브러리**: ESLint(350줄 제한)와 보안 리뷰·감사를 포함한 프롬프트 16종이 있습니다.

### 사용 시나리오
- 아이디어만 있는 상태에서 Next.js MVP 기반을 빠르게 구축할 때
- 레거시 코드에 lint 규칙, `AGENTS.md`, Context7, Graphify를 점진적으로 도입할 때
- 새 PC에서 AI 코딩 환경을 재현하거나 팀의 에이전트 작업 규칙을 표준화할 때

### 기술 스택
- 저장소 언어는 JavaScript이며, 실제로는 Markdown 문서와 템플릿이 중심입니다.
- `scripts/`에 링크·앵커·JSON을 검사하는 Node.js 검증 스크립트(Node 24 필요)가 있습니다. GitHub Actions는 Ubuntu와 Windows에서 실행됩니다.
- Superpowers, RTK, Ponytail, Caveman, Graphify, Context7, agent-browser, Vercel Agent Skills를 조합합니다.
- 코드는 사용자 프로젝트에 남고, 이 저장소는 "레시피"만 제공합니다.

### 주목 이유
Claude Code와 Codex 등 에이전트 기반 개발이 확산되면서, 하네스 엔지니어링(instruction, context, 검증 환경 설계)이 중요해졌습니다. 이 프로젝트는 "다 된 것 같다" 대신 증거 기반 검증을 내세웁니다. 영어, 포르투갈어, 스페인어 README도 제공해 접근성이 높습니다.

### 실용성 평가
프롬프트 URL을 에이전트에 붙여넣기만 하면 바로 쓸 수 있고, macOS·Linux·Windows 검증 문서도 있습니다. 다만 주의할 점이 있습니다.
- 터미널 접근 권한이 있는 에이전트가 필요합니다.
- 원격 프롬프트는 `main` 브랜치 기준이라 버전이 달라질 수 있습니다.
- 에이전트가 시스템을 변경하므로 실행 전 내용 검토가 필요합니다.
- 신규 프로젝트 기본값이 Next.js에 치우쳐 있습니다.
- 외부 도구 의존도가 높습니다.

---
