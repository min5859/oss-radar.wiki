# Weekly OSS Radar - 2026-10-22

> Auto-generated on 2026-10-22 05:02 KST

---

## 1. [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search)

> The job search that runs on your machine. AI job application framework built on Claude Code: evaluate postings, tailor CVs, write cover letters, prep interviews. Fork it and own it.

- **Stars**: 62,831
- **Language**: Python
- **Topics**: ai, ai-agents, career, claude-code, cover-letter, cv, interview-preparation, job-application, job-hunting, job-search, latex, resume
- **License**: MIT

### 한줄 요약
Claude Code 위에서 동작하는 AI 구직 프레임워크로, 채용공고 평가·CV 맞춤 작성·커버레터 작성·면접 준비를 로컬 환경에서 자동화합니다. (주의: 설명상 소유자는 `ai-job-search-dev`이지만, README 내부 링크는 `MadsLorentzen/ai-job-search`를 가리킵니다.)

### 주요 기능
- `/setup`, `/scrape`, `/apply <url>` 중심의 워크플로: 프로필 구축 → 포털 검색 → 적합도 평가 후 LaTeX 기반 CV·커버레터 작성
- drafter-reviewer 구조: 별도 reviewer 에이전트가 회사를 조사하고 초안을 비평한 뒤 수정
- PDF 컴파일·레이아웃 검증과 ATS 파싱 검사(`pypdf`/`pdftotext`)
- `/rank`, `/interview`, `/outcome`, `/upskill`, `/html-report`, `/notion-sync`, `/gmail-sync` 등 10여 개 확장 명령
- `/add-portal`, `/add-template`으로 구직 포털과 템플릿을 확장

### 사용 시나리오
이직 중인 개발자나 연구자가 여러 채용 포털을 훑고 공고마다 맞춤 지원서를 만들 때 씁니다. 면접 일정이 잡히면 STAR 예시와 모의면접으로 준비하고, 지원 현황은 대시보드로 추적할 수 있습니다.

### 기술 스택
- Python 3.10+, Bun 기반 포털 CLI(TypeScript, 런타임 의존성 없음), LaTeX(`lualatex`, `xelatex`), moderncv
- `.claude/commands`와 skills 구조로 프롬프트와 규칙을 관리
- CI에서 LaTeX 컴파일 테스트, skill lint, 보안 가드 검사를 수행
- 라이선스는 MIT

### 주목 이유
Stars가 62,831개에 달하고 Trendshift 일간 트렌딩에도 올랐습니다. 제작자가 직접 69건을 지원해 20번의 첫 면접을 거쳐 취업했다는 실사용 사례가 신뢰를 줍니다. Claude Code 같은 에이전트 도구를 실생활 업무에 적용하는 흐름과도 맞아떨어집니다.

### 실용성 평가
핵심 워크플로는 언어·국가에 무관하지만, 기본 포털 검색은 덴마크 시장(Jobindex 등) 위주입니다. 그 밖의 지역은 `linkedin-search`, `freehire-search`를 쓰거나 `/add-portal`로 직접 만들어야 합니다. Claude Pro/Max 구독이나 API 비용과 LaTeX 설치가 필요합니다. 포크는 공개 저장소가 되므로 개인정보 유출을 막으려면 비공개 저장소로 운영해야 합니다. 채용공고는 신뢰할 수 없는 입력으로 취급하지만 프롬프트 인젝션 방어는 지침 수준이므로, 제출 전에 결과물을 직접 검토해야 합니다. README에는 암호화폐·토큰 관련 공식 프로그램이 없다는 경고도 있습니다.

---

## 2. [strelov1/freehire](https://github.com/strelov1/freehire)

> freehire — the open-source search engine for job seekers

- **Stars**: 2,282
- **Language**: Go
- **Topics**: ats, career, careers, golang, hiring, job-aggregator, job-board, job-portal, job-scraper, job-search, jobs, langchain, llm, meilisearch, postgresql, recruitment, remote-jobs, self-hosted, svelte, sveltekit
- **License**: MIT

### 한줄 요약
freehire는 470,000개 이상의 기업 채용 페이지에서 직접 수집한 3.3M+ IT 채용 공고를 검색·지원·추적까지 지원하는 MIT 라이선스 오픈소스 구인 검색 엔진입니다.

### 주요 기능
- **원천 직접 수집**: Workday, Greenhouse, Lever, Ashby, iCIMS 등 124개 ATS 플랫폼과 97개 Telegram 채널 등 총 320개 소스에서 크롤링하며, 원본 공고 링크로 연결합니다. 중복 공고는 하나로 합칩니다.
- **패싯 검색**: Meilisearch 기반으로 지역, 근무 형태, 경력, 스킬, 연봉을 필터링하며, 큐레이션된 사전에서 파생한 값만 사용합니다.
- **지원 지원 기능**: ATS 친화 PDF CV 빌더, CV↔공고 결정론적 매칭 점수, AI 적합도 분석, 없는 내용을 지어내지 않는 CV 맞춤화를 제공합니다.
- **지원 현황 추적**: 지원 보드, 리크루터 메일 인박스 연동, 이벤트 원장, 리마인더를 제공합니다.
- **개발자 연동**: 키 없이 쓰는 공개 HTTP API, CLI, MCP 서버(Claude Desktop/Code), Chrome 확장 프로그램을 지원합니다.

### 사용 시나리오
구직자가 재취업 시 리크루터 재게시나 죽은 링크 없이 기업 원본 공고만 검색하는 경우에 쓸 수 있습니다. 직접 호스팅해 사내 채용 인텔리전스나 시장 분석 도구를 만들거나, MCP/API로 Claude 같은 AI 에이전트에 구직 기능을 붙이는 용도로도 적합합니다. 새 회사 추가는 board 카탈로그에 한 행만 넣으면 됩니다.

### 기술 스택
- 백엔드: **Go** + Fiber v2, sqlc(ORM 없음)
- 저장·검색: PostgreSQL + pgvector, Meilisearch, Redis, S3 호환 스토리지
- LLM: langchaingo(OpenAI 호환), Bifrost 게이트웨이, Langfuse 트레이싱
- 프론트엔드: SvelteKit 2(Svelte 5) + Tailwind 4
- 구조: 서버는 API만 담당하고, 크롤링·보강·인덱싱은 cron용 run-once 워커로 분리했습니다. `internal/`에는 약 130개 도메인 패키지가 있고, Docker Compose로 실행합니다.

### 주목 이유
Star가 2,282개이며 Trendshift에 등재됐고 Product Hunt 런칭(2026년 8월)을 거쳤습니다. 구직 시장이 어려운 상황에서 "광고·재게시 없는 원천 공고"라는 가치와, MCP·AI 에이전트·CV 맞춤화 같은 AI 트렌드를 결합한 점이 관심을 끌고 있습니다.

### 실용성 평가
`make up` 한 번으로 전체 스택을 띄울 수 있고 freehire.me에서 바로 써볼 수 있어 접근성이 높습니다. 문서(architecture, features)와 패키지별 AGENTS.md도 잘 갖춰져 있습니다. 다만 직접 호스팅하려면 Postgres, Meilisearch, Redis, S3, 워커 cron 등 운영 부담이 크고, AI 기능은 LLM 엔드포인트 설정이 필요합니다. 프로젝트 규모가 크고 변화가 빨라 스키마 변경과 마이그레이션 관리에 주의해야 합니다. 수치는 README 자체 집계이므로 검증이 필요합니다.

---

## 3. [JetBrains/go-modern-guidelines](https://github.com/JetBrains/go-modern-guidelines)

> Help AI coding agents write modern Go

- **Stars**: 3,884
- **Language**: Go
- **Topics**: ai-agents, coding-agent, developer-tools, go, golang, guidelines
- **License**: Apache-2.0

### 한줄 요약
JetBrains/go-modern-guidelines는 AI 코딩 에이전트가 오래된 패턴 대신 최신 Go 관용구로 코드를 작성하도록 돕는 가이드라인 및 플러그인 모음입니다. (Apache-2.0, Go, ★3,884)

### 주요 기능
- `go.mod`에서 프로젝트의 Go 버전을 감지하고, 해당 버전까지 쓸 수 있는 언어·표준 라이브러리 기능만 사용하도록 안내합니다.
- Go 1.0부터 1.27까지 주요 기능을 다룹니다. `modernize` 분석기가 대상으로 하는 항목도 모두 포함합니다.
- 예시로 `max(a, b)`, `slices.Contains`, `cmp.Or`, `for i := range n`을 권장합니다. Go 1.26의 `new(42)`와 `errors.AsType[T](err)`도 다룹니다.
- Junie, Claude Code, Codex, Cursor용 마켓플레이스 플러그인을 제공합니다. skills.sh를 통해 OpenCode 등 다른 에이전트에도 설치할 수 있습니다.
- 전체 기능 목록은 `FEATURES.md`에 예제와 함께 정리되어 있습니다.

### 사용 시나리오
- AI 에이전트가 Go 코드를 생성할 때 수동 루프, if-else 최댓값 계산, nil 체크 연쇄 같은 구식 코드를 줄이고 싶을 때 씁니다.
- 팀 전체가 에이전트 기반 개발에서 일관된 최신 Go 스타일을 유지하고 싶을 때 씁니다.
- 신규 코드를 처음부터 모던하게 작성해 나중에 `modernize`로 고칠 양을 줄이고 싶을 때 씁니다.

### 기술 스택
- 언어는 Go입니다. 에이전트용 스킬(`use-modern-go`)과 첫 사용 시 `go install`로 설치되는 소형 CLI로 구성됩니다.
- CLI는 Go 1.25 이상을 대상으로 합니다. 더 낮은 버전에서는 `GOTOOLCHAIN=auto`로 호환 툴체인을 받아 동작합니다.
- CLI는 로컬 캐시(`~/.cache/go-modern-guidelines`)에 설치되며 프로젝트를 수정하지 않습니다.
- 개발 시에는 `make dev-install`과 `GO_MODERN_GUIDELINES_DEV=1`로 로컬 빌드를 사용할 수 있습니다.

### 주목 이유
- 모델은 학습 데이터 시점이 뒤처지고 빈도 편향이 있어 구식 Go를 생성하는 경향이 있습니다. 이 프로젝트는 이 문제를 명시적인 참조 자료로 해결합니다.
- 에이전트용 skill/plugin 생태계가 커지는 흐름에 맞춰 JetBrains가 공식 프로젝트로 내놓았습니다.
- Go 팀의 `modernize` 방향과도 맞닿아 있습니다.

### 실용성 평가
- 마켓플레이스 명령 한두 줄로 설치할 수 있어 도입 장벽이 낮습니다. 에이전트가 Go 작업에서 자동으로 호출합니다.
- JetBrains 공식 프로젝트이고 기여 가이드가 있어 유지보수 신뢰도가 높습니다.
- 주의할 점이 있습니다. Go 툴체인이 `PATH`에 있어야 합니다. Cursor 플러그인은 설치된 플러그인을 CLI로 비대화식 업데이트할 수 없습니다. Claude Code는 서드파티 마켓플레이스의 자동 업데이트가 기본으로 꺼져 있습니다. Go 1.27 항목은 아직 정식 릴리스 전 내용일 수 있어 확인이 필요합니다.

---

## 4. [AmintaCCCP/GithubStarsManager](https://github.com/AmintaCCCP/GithubStarsManager)

> AI-powered GitHub stars manager with semantic search, auto-categorization, and release tracking

- **Stars**: 3,722
- **Language**: TypeScript
- **Topics**: ai-powered, bookmark-manager, cloudflare-workers, desktop-app, electron, fork-manager, gist-client, github-api, github-client, github-helper, github-stars, hacktoberfest, productivity, release-tracker, repo-manager, semantic-search, star-manager, trending-repositories
- **License**: MIT

### 한줄 요약
GithubStarsManager는 GitHub star 레포를 자동 동기화하고, AI로 요약·태그·분류하며 시맨틱 검색과 릴리스 추적까지 제공하는 TypeScript 기반 데스크톱/웹 앱입니다. 현재 star는 3,722개이고 라이선스는 MIT입니다.

### 주요 기능
- **AI 자동 관리**: star 레포의 요약, 태그, 카테고리를 일괄 생성합니다. 일시정지와 재개를 지원하고, 잠금한 카테고리는 덮어쓰지 않습니다.
- **벡터 시맨틱 검색**: Cloudflare Vectorize 기반으로 자연어 검색을 하고, "유사 레포 찾기"도 지원합니다.
- **릴리스 추적**: 구독한 레포의 새 버전을 타임라인으로 보여 주고, 플랫폼별 에셋 필터와 원클릭 다운로드(aria2 RPC 포함)를 지원합니다.
- **MCP 서버**: Claude Code, Cursor 같은 에이전트가 읽기 전용 도구(`gsm_search_repos` 등)로 star 데이터를 조회할 수 있습니다.
- **부가 기능**: Fork 동기화, Gist 관리, GitHub Lists 양방향 동기화, 12개 테마, 10개 언어 UI, WebDAV 백업 등이 있습니다.

### 사용 시나리오
수백~수천 개의 star를 쌓아 두고도 필요한 레포를 못 찾는 개발자에게 맞습니다. "벡터 DB 라이브러리"처럼 의도로 검색할 수 있고, 관심 앱의 새 릴리스를 macOS arm64 같은 조건으로 걸러 내려받을 수도 있습니다. 코딩 에이전트에 개인 star 지식베이스를 연결하는 용도로도 쓸 수 있습니다.

### 기술 스택
- React 18, TypeScript, Tailwind CSS, Zustand, Vite로 프론트엔드를 구성합니다.
- 데스크톱 클라이언트는 Electron으로 패키징합니다.
- 선택형 백엔드는 Express와 SQLite로 만들었고, 크로스 디바이스 동기화, CORS 프록시, AES-256 토큰 암호화를 제공합니다.
- 벡터 검색은 Cloudflare Worker/Vectorize를 사용하며, OpenAI, Gemini, Cohere, Ollama 등 임베딩 제공자를 지원합니다.
- AI 제공자는 OpenAI, Anthropic, Ollama와 OpenAI 호환 API를 지원합니다.
- 배포는 Docker(frontend, backend, fullstack 이미지)와 정적 호스팅으로 할 수 있습니다.

### 주목 이유
AI 기반 개인 지식 관리와 MCP를 통한 에이전트 연동이 올해 트렌드와 맞닿아 있습니다. Trendshift 일간 배지와 Product Hunt 등재, Hacktoberfest 토픽이 노출을 늘렸습니다. 저자가 코드를 직접 짜지 못하고 AI로 전부 개발했다고 밝힌 점도 화제가 됩니다.

### 실용성 평가
데스크톱 클라이언트나 Docker로 바로 쓸 수 있고, 백엔드 없이 localStorage만으로도 동작해 진입 장벽이 낮습니다. 기능 범위는 넓습니다. 다만 다음 사항에 주의해야 합니다.
- 백엔드 없이 쓰면 데이터가 브라우저에만 저장되므로 백업이 필요합니다.
- 임베딩 모델을 바꾸면 인덱스를 재구축해야 합니다.
- 벡터 검색에는 Cloudflare 설정이 별도로 필요합니다.
- Repository Q&A는 early-access 단계입니다.
- 저자가 버그 수정과 기능 추가를 보장하지 않는다고 밝혔으므로, 장기 유지보수 면에서는 불확실성이 있습니다.

---

## 5. [rio-labs/rio](https://github.com/rio-labs/rio)

> WebApps in pure Python. No JavaScript, HTML and CSS needed

- **Stars**: 3,648
- **Language**: Python
- **Topics**: app, crud-application, data-analysis, data-science, data-visualization, developer-tools, framework, gui, machine-learning, python, web
- **License**: Apache-2.0

### 한줄 요약
Rio는 HTML, CSS, JavaScript 없이 순수 Python만으로 웹사이트와 앱을 만드는 React 스타일의 선언형 UI 프레임워크입니다. (Apache-2.0, Stars 3,648)

### 주요 기능
- **100% Python**: 프런트엔드 코드를 따로 쓰지 않고 UI 전체를 Python으로 작성합니다.
- **React 스타일 컴포넌트**: `rio.Component`의 속성이 바뀌면 `build` 메서드가 다시 호출되어 GUI가 자동으로 갱신됩니다.
- **50개 이상의 내장 컴포넌트**: `rio.Button`, `rio.Switch`, `rio.Text` 등을 제공하며, 이를 조합해 커스텀 컴포넌트를 만들 수 있습니다.
- **로컬·웹 겸용 실행**: `app.run_in_browser()`와 `app.run_in_window()`로 같은 앱을 웹과 데스크톱 앱 두 방식으로 실행합니다.
- **개발 도구와 CLI**: `rio new`로 템플릿 프로젝트를 만들고 `rio run`으로 실행합니다. 개발 도구도 포함되어 있습니다.

### 사용 시나리오
- 데이터 과학자나 ML 엔지니어가 분석 결과를 대시보드나 데이터 시각화 웹앱으로 빠르게 공유할 때
- 프런트엔드 경험이 없는 백엔드 개발자가 CRUD 관리 도구나 사내 툴을 만들 때
- 프로토타입이나 데스크톱 GUI 앱을 Python만으로 만들고, 같은 코드를 웹으로도 배포할 때

### 기술 스택
- 언어는 Python이며, PyPI 패키지 `rio-ui`로 배포됩니다(`pip install rio-ui`).
- 선언형, 컴포넌트 기반 구조이고 상태 변화를 감지해 UI를 갱신하는 반응형 방식입니다.
- 타입 힌트를 완전히 지원해 에디터에서 자동완성과 오류 표시를 받을 수 있습니다.

### 주목 이유
Streamlit, NiceGUI, Reflex 같은 "Python 전용 UI" 흐름 속에서 Rio는 React식 컴포넌트 모델과 타입 안전성을 내세웁니다. 데이터·AI 도구를 Python 개발자가 직접 앱으로 만들려는 수요가 커지면서 관심이 늘고 있습니다. README에 따르면 매주 새 기능이 추가되고 있습니다.

### 실용성 평가
템플릿과 CLI가 있어 시작은 쉽고, 공식 문서·튜토리얼·Discord 커뮤니티도 갖춰져 있습니다. 다만 README만으로는 버전 성숙도와 성능을 확인하기 어렵습니다. 업데이트가 잦아 API가 바뀔 수 있으니, 프로덕션에 도입하기 전에 이슈와 릴리스 노트를 확인하고 소규모 내부 도구부터 적용해 보기를 권합니다.

---
