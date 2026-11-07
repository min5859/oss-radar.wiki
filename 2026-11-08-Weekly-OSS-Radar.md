# Weekly OSS Radar - 2026-11-08

> Auto-generated on 2026-11-08 05:02 KST

---

## 1. [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock)

> Hunt down social media accounts by username across social networks

- **Stars**: 100,204
- **Language**: Python
- **Topics**: cli, cti, cybersecurity, forensics, hacktoberfest, information-gathering, infosec, linux, osint, pentesting, python, python3, reconnaissance, redteam, sherlock, tools
- **License**: MIT

### 한줄 요약
Sherlock은 사용자 이름(username) 하나로 400개 이상의 소셜 네트워크에서 해당 계정이 있는지 찾아주는 Python 기반 OSINT CLI 도구입니다.

### 주요 기능
- 400개 이상의 사이트에서 username 계정 존재 여부를 일괄 조회합니다.
- 여러 username을 한 번에 검색할 수 있고, `{?}` 표기로 `_`, `-`, `.` 변형을 함께 검사합니다.
- 결과를 txt, CSV, XLSX로 저장할 수 있습니다.
- `--proxy`로 SOCKS5 같은 프록시를 쓸 수 있고, `--site`로 특정 사이트만 검사할 수 있습니다.
- `--json`으로 외부 데이터 파일을 불러오고, `--browse`로 결과 페이지를 브라우저에서 바로 엽니다.

### 사용 시나리오
- 보안 담당자나 레드팀이 정찰 단계에서 대상의 온라인 흔적을 수집할 때 씁니다.
- 포렌식·사이버 위협 인텔리전스(CTI) 조사에서 동일 인물의 계정을 연결해 볼 때 씁니다.
- 개인이나 브랜드가 자신의 username이 다른 사이트에서 사칭·선점되었는지 점검할 때 씁니다.

### 기술 스택
- 언어는 Python이고 라이선스는 MIT입니다. 현재 버전은 0.16.0입니다.
- 사이트별 탐지 규칙을 담은 `data.json`을 기반으로 HTTP 요청을 보내 응답을 판별합니다.
- 설치는 `pipx`, `pip`, `uv`, Docker, `dnf` 등으로 할 수 있고, Debian, Homebrew, Kali, BlackArch 패키지도 있습니다.

### 주목 이유
- Stars가 100,204개로, OSINT 분야의 대표적인 오픈소스입니다.
- topics에 `osint`, `cybersecurity`, `pentesting`, `reconnaissance`, `hacktoberfest` 등이 있어 보안·정보 수집 도구에 대한 꾸준한 관심이 반영됩니다.
- README는 스폰서 배너와 서드파티 패키지 이슈 경고를 포함하고 있어, 프로젝트가 활발히 운영되고 있음을 보여줍니다.

### 실용성 평가
- 설치와 사용이 간단해서 `sherlock user123` 한 줄로 바로 쓸 수 있고 성숙도도 높습니다.
- 사이트 정책이 바뀌면 오탐(false positive)이나 미탐이 생길 수 있습니다. `--ignore-exclusions`를 쓰면 오탐이 더 늘 수 있습니다.
- ParrotOS와 Ubuntu 24.04의 서드파티 패키지는 동작하지 않을 수 있습니다. 이 환경에서는 `pipx`, `uv`, Docker를 권장합니다.
- 개인 정보 조사에 쓰일 수 있으므로 법적·윤리적 범위 안에서 사용해야 합니다.

---

## 2. [astral-sh/ruff](https://github.com/astral-sh/ruff)

> An extremely fast Python linter and code formatter, written in Rust.

- **Stars**: 50,929
- **Language**: Rust
- **Topics**: linter, pep8, python, python3, ruff, rust, rustpython, static-analysis, static-code-analysis, style-guide, styleguide
- **License**: MIT

### 한줄 요약
Ruff는 Astral이 Rust로 만든 Python 린터 겸 코드 포매터입니다. Flake8, Black, isort 등 여러 도구를 하나로 대체하면서 10~100배 빠릅니다.

### 주요 기능
- 기존 린터(Flake8)와 포매터(Black)보다 10~100배 빠른 속도를 냅니다. 내장 캐싱으로 변경되지 않은 파일은 다시 분석하지 않습니다.
- 900개가 넘는 lint 규칙을 Rust로 직접 재구현했습니다. flake8-bugbear, pyupgrade, isort, pydocstyle 같은 플러그인도 포함됩니다.
- `--fix` 옵션으로 미사용 import 제거 같은 오류를 자동 수정합니다.
- `pyproject.toml`, `ruff.toml`, `.ruff.toml` 설정을 지원하고, 모노레포용 계층형·캐스케이딩 설정도 가능합니다.
- VS Code 확장, pre-commit hook, GitHub Action(`ruff-action`)을 공식 지원합니다.

### 사용 시나리오
- 여러 개의 Python 품질 도구를 Ruff 하나로 통합해 CI 시간을 줄일 때
- 대형 코드베이스나 모노레포에서 저장할 때마다 즉시 lint하고 포맷할 때
- pre-commit hook이나 GitHub Action으로 PR 품질을 자동 검증할 때
- 레거시 코드를 최신 Python 문법으로 자동 업그레이드할 때

### 기술 스택
- 핵심 언어는 Rust이고, PyPI를 통해 `pip`, `uv`, `pipx`로 설치합니다. 현재 버전은 0.17.4입니다.
- 포매터는 Rome의 `rome_formatter` 포크를 기반으로 합니다.
- import resolver는 Pyright의 알고리즘을 참고했습니다.
- 라이선스는 MIT입니다.
- 분석과 수정은 단일 바이너리에서 처리합니다.

### 주목 이유
- Star가 50,929개에 이르는 Python 도구 생태계의 대표 프로젝트입니다.
- `uv`, `ty`를 만든 Astral이 Rust 기반 고성능 Python 툴체인을 이어 가고 있습니다.
- Python 3.15 호환을 지원합니다.
- Apache Airflow, FastAPI, Pandas, SciPy, Hugging Face Transformers 같은 주요 프로젝트가 채택했습니다.

### 실용성 평가
- 바로 도입할 수 있는 성숙한 프로젝트입니다. 기본 규칙만으로 설정 없이 시작할 수 있고, Flake8·isort·Black과의 동작 호환성을 높게 유지합니다.
- 다만 Flake8 플러그인 중 일부는 아직 미지원이거나 이슈로 추적 중입니다. 예를 들어 flake8-bandit(#1646)이 그렇습니다.
- `preview` 모드의 기능은 불안정해서 변경될 수 있으므로 운영 환경에서는 주의해야 합니다.
- 버전 업 시 규칙이나 포맷이 바뀔 수 있으니 버전을 고정해서 사용하는 것을 권장합니다.

---

## 3. [Klavis-AI/klavis](https://github.com/Klavis-AI/klavis)

> [DEPRECATED] Legacy Klavis AI MCP integrations. See klavis.ai for RL environments and training data.

- **Stars**: 5,828
- **Language**: Python
- **Topics**: agents, ai, ai-agents, api, deprecated, developer-tools, discord, function-calling, integration, llm, mcp, mcp-client, mcp-server, oauth2, open-source
- **License**: Apache-2.0

### 한줄 요약
Klavis-AI/klavis는 AI 에이전트용 MCP(Model Context Protocol) 통합 100여 개와 Strata 커넥터를 제공했던 오픈소스 레포입니다. 현재는 **DEPRECATED** 상태이며, Klavis AI는 RL 환경과 학습 데이터 사업으로 방향을 바꿨습니다.

### 주요 기능
- **Strata**: 에이전트의 context window 사용량을 줄이는 지능형 커넥터입니다. 로컬에서는 `pipx install strata-mcp`로 설치합니다.
- **MCP Integrations**: OAuth를 지원하는 100개 이상의 사전 구축 MCP 서버(Gmail, Slack, GitHub 등)를 제공합니다.
- **MCP Sandbox**: LLM 학습과 RL용으로 확장 가능한 MCP 환경을 제공합니다.
- **다양한 배포 방식**: 클라우드 호스팅, Docker 셀프호스팅(`ghcr.io/klavis-ai/github-mcp-server`), Python/TypeScript SDK, REST API를 지원합니다.

### 사용 시나리오
- 여러 SaaS(Gmail, Slack 등)를 에이전트에 OAuth로 연결해 메일 처리나 알림 자동화를 구현할 때 씁니다.
- 도구가 많아 context가 부족한 에이전트에 Strata를 붙여 도구 탐색을 최적화할 때 씁니다.
- 기존 MCP 서버 구현을 참고하거나 포크해 자체 서버를 만들 때 씁니다.

### 기술 스택
- 주 언어는 Python이고, TypeScript SDK도 제공합니다.
- MCP 서버 형태이며 Docker 이미지로 배포되고, 인증은 OAuth2를 사용합니다.
- 라이선스는 Apache-2.0입니다.
- 토픽은 mcp-server, mcp-client, function-calling, ai-agents 등입니다.

### 주목 이유
Star가 **5,828개**로 많이 쌓여 있어 MCP 생태계에서 영향력이 컸던 프로젝트입니다. 이번에 주목받는 이유는 활발한 신규 기능이 아니라 **deprecated 선언**입니다. MCP 통합 SaaS가 AI 랩 대상 RL 환경·학습 데이터로 피벗하는 업계 흐름을 보여주는 사례입니다. 다만 README는 이것이 호스팅 MCP 서비스의 종료 공지가 아니라고 밝힙니다. 기존 고객은 klavis.ai의 Product 메뉴에서 MCP Platform을 계속 사용할 수 있습니다.

### 실용성 평가
- **신규 도입은 비권장입니다.** 더 이상 활발히 개발되지 않아 보안 패치나 신규 MCP 스펙 대응을 기대하기 어렵습니다.
- Issues와 PR은 열려 있지만, 메인테이너 응답 속도는 보장되지 않습니다.
- 통합 코드는 참고용이나 포크 기반으로 쓰기에 적합합니다. Apache-2.0이라 상업적 활용도 가능합니다.
- 프로덕션에서 쓰려면 의존 서비스(호스팅 API)의 장기 지속성을 먼저 확인해야 합니다. 대안으로는 공식 MCP 서버 레포나 다른 커뮤니티 구현을 검토하는 것이 안전합니다.

---

## 4. [github/squad](https://github.com/github/squad)

> Squad: AI agent teams for any project

- **Stars**: 3,346
- **Language**: TypeScript
- **Topics**: ai, cli, copilot, developer-tools, github-copilot, multi-agent, typescript
- **License**: MIT

### 한줄 요약
Squad는 GitHub Copilot 위에서 frontend, backend, tester, lead 같은 전문 AI 에이전트 팀을 레포 안의 파일(`.squad/`)로 구성해 주는 TypeScript 기반 멀티 에이전트 CLI입니다(MIT, 3,346 stars).

### 주요 기능
- **영속적 에이전트 팀**: `squad init` 한 번으로 `.squad/team.md`, `charter.md`, `history.md` 등이 생성됩니다. 팀원은 세션이 바뀌어도 코드베이스를 학습하며 유지되고, 이 폴더를 git에 커밋하면 clone한 사람도 같은 팀을 씁니다.
- **병렬 실행과 기록**: 코디네이터가 작업을 에이전트들에게 동시에 배분합니다. 결정은 `decisions.md`, 실행 내역은 `orchestration-log/`에 남아 사람이 검토할 수 있습니다.
- **Ralph 워치 모드**: `squad watch --execute`가 이슈를 주기적으로(기본 10분) 폴링해 triage하고 Copilot 에이전트를 띄웁니다. 4단계 에러 복구와 야간 일시정지도 지원합니다.
- **멀티 클라이언트 지원**: `--client` 옵션으로 Claude Code, Kiro, OpenCode, Cursor, Codex, Antigravity에도 같은 팀을 적용할 수 있습니다.
- **SDK와 .NET 패키지**: `@bradygaster/squad-sdk`로 코드 기반 팀 정의(`squad.config.ts`)가 가능하고(실험적), `Squad.Agents.AI` 1.0.0(.NET 8/9/10)도 제공합니다.

### 사용 시나리오
- 신규 프로젝트에서 "레시피 공유 앱을 React와 Node로 만든다"고 설명하면 팀을 제안받아 병렬로 개발합니다.
- 이슈가 많은 레포에서 `squad watch`로 triage와 PR 초안 작성을 자동화합니다.
- GitHub Agentic Workflows에 설치해 이슈 코멘트(`/squad`, `/squad implement`)로 팀을 관리합니다.

### 기술 스택
TypeScript 모노레포(npm workspaces)이며 SDK와 CLI 패키지로 나뉩니다. Node.js ≥22.5, `gh` CLI가 필요하고 changesets로 버전을 관리합니다. 상태는 마크다운 파일 중심이며, `git-notes`나 `orphan-branch` 백엔드도 선택할 수 있습니다. 설치는 npm, Homebrew, WinGet, 설치 스크립트를 지원하고, 모델은 작업 성격에 따라 프리미엄, 표준, 빠른 모델로 자동 선택됩니다.

### 주목 이유
GitHub Copilot CLI와 에이전트 워크플로가 확산되면서 멀티 에이전트 협업이 주요 트렌드가 됐습니다. Squad는 "사람이 주도하는(human-led)" 책임 있는 AI 방식을 내세웁니다. 팀 상태를 git에 저장해 공유하고 여러 AI 호스트를 지원하는 점이 차별점입니다. 레포가 `github` 조직 아래에 있다는 점도 신뢰도를 높입니다.

### 실용성 평가
CLI 설치와 `squad init --preset default`로 바로 써 볼 수 있고, 문서와 샘플 8종이 갖춰져 있습니다. 다만 다음 주의점이 있습니다.
- Copilot 구독이 필요합니다.
- 권장 실행 방식인 `--yolo`는 도구 호출을 자동 승인하므로 보안상 주의해야 합니다.
- SDK-first 모드는 실험적이며 알려진 버그가 있습니다.
- 인터랙티브 shell은 deprecated 상태입니다.
- 레포 URL과 패키지 소유자(`bradygaster`)가 달라 출처를 확인해야 합니다.

프로덕션에서는 마크다운 기반 기본 모드를 권장하며, 변경 사항은 CHANGELOG에서 꼭 확인해야 합니다.

---

## 5. [meta/astryx](https://github.com/meta/astryx)

> An open source design system that's fully customizable and agent ready

- **Stars**: 14,352
- **Language**: TypeScript
- **License**: MIT

### 한줄 요약
Astryx는 Meta 내부에서 8년간 발전한 디자인 시스템을 오픈소스로 공개한 것으로, 사람과 AI 에이전트가 함께 쓰도록 설계된 React 19 + StyleX 기반의 완전 커스터마이즈 가능한 UI 라이브러리입니다.

### 주요 기능
- 접근성을 갖춘 **150개 이상의 컴포넌트**와 다크 모드, 브랜드 단위 테마, 즉시 사용 가능한 템플릿 제공
- CSS custom property 오버라이드만으로 테마를 바꾸며, 컴포넌트를 래핑하거나 포크할 필요가 없음
- `swizzle` 명령으로 컴포넌트 전체 소스를 프로젝트로 추출해 직접 소유 가능
- `@astryxdesign/cli`로 컴포넌트 문서 조회, 템플릿, 스캐폴딩, 테마, codemod 지원
- neutral, butter, chocolate, matcha, stone, gothic, y2k 등 **7종 테마** 제공

### 사용 시나리오
Next.js, Vite, Tailwind 프로젝트에 CSS import와 theme provider만 추가해 관리자 대시보드, 테이블 페이지, 폼 위저드 같은 화면을 빠르게 만들 수 있습니다. Cursor나 Claude 같은 코딩 에이전트가 CLI 문서를 참조해 일관된 UI 코드를 생성하는 워크플로에도 적합합니다.

### 기술 스택
TypeScript, React 19 이상(peer dependency), StyleX로 스타일을 작성하고 미리 빌드된 CSS로 배포합니다. 소비자는 빌드 플러그인이 필요 없고 `className`으로 Tailwind, CSS Modules, 일반 CSS를 섞어 쓸 수 있습니다. 모노레포(pnpm 11, Node 22+)이며 core, cli, build, themes 패키지로 구성됩니다. 라이선스는 MIT입니다.

### 주목 이유
Meta가 **13,000개 이상의 앱**에 쓰인 사내 최대 디자인 시스템을 공개했다는 점과 "에이전트 친화적(agent ready)" 개념이 맞물려 **Star 14,352개**를 모았습니다. API, 문서, CLI를 사람과 AI가 같은 기준으로 쓰도록 설계했다는 점이 AI 코딩 시대의 흐름과 맞습니다.

### 실용성 평가
현재 **Beta** 단계이며, `@astryxdesign/charts`와 `vega`는 `@canary` 태그로만 배포되어 안정 버전이 없습니다. 반면 core 컴포넌트와 문서, Storybook, Sandbox는 잘 갖춰져 있어 신규 프로젝트나 사내 도구에서 시험해 볼 만합니다. 다만 React 19 이상이 필수여서 구버전 프로젝트에는 바로 적용하기 어렵습니다. Beta라서 API 변경 가능성도 염두에 두어야 합니다.

---
