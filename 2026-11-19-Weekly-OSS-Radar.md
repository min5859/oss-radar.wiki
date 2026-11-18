# Weekly OSS Radar - 2026-11-19

> Auto-generated on 2026-11-19 05:02 KST

---

## 1. [astral-sh/uv](https://github.com/astral-sh/uv)

> An extremely fast Python package and project manager, written in Rust.

- **Stars**: 92,189
- **Language**: Rust
- **Topics**: packaging, python, resolver, uv
- **License**: Apache-2.0

### 한줄 요약
**uv**는 Astral이 Rust로 만든 초고속 Python 패키지·프로젝트 관리자입니다. `pip`, `poetry`, `pyenv`, `pipx`, `virtualenv` 등을 하나로 대체합니다.

### 주요 기능
- `pip`보다 **10~100배 빠른** 의존성 해석·설치 (PubGrub 기반 resolver, 전역 캐시로 중복 제거)
- 프로젝트 관리: `uv init/add/lock/sync/run`, universal lockfile, Cargo 스타일 workspace
- 단일 파일 스크립트 실행: inline metadata로 의존성을 선언하고 격리 환경에서 실행
- 도구 실행·설치: `uvx`(`uv tool run`)와 `uv tool install`
- Python 버전 설치·전환: `uv python install/pin`, CPython과 PyPy 지원
- `uv pip` 인터페이스: 기존 pip/pip-tools 워크플로 호환

### 사용 시나리오
- 기존 `requirements.txt` 기반 프로젝트에서 `uv pip install`로 바꿔 CI 시간을 단축할 때
- 새 프로젝트를 `uv init`으로 시작하고 lockfile로 팀 간 재현성을 확보할 때
- `uvx ruff`처럼 도구를 설치 없이 일회성으로 실행할 때
- 의존성이 있는 단일 스크립트를 공유할 때
- 여러 Python 버전을 테스트하는 모노레포를 운영할 때

### 기술 스택
- 언어는 **Rust**이고, 라이선스는 Apache-2.0과 MIT 듀얼입니다.
- resolver는 **PubGrub**을 사용합니다. Git 구현은 Cargo를, 최적화는 pnpm, Orogene, Bun을 참고했고, Windows trampoline은 Posy를 변형해 썼습니다.
- `curl`/`irm` 설치 스크립트나 PyPI(`pip install uv`)로 설치하며, Rust나 Python 없이도 설치됩니다.
- macOS, Linux, Windows를 지원합니다.

### 주목 이유
**92,189 stars**를 기록한 Python 생태계의 대표 도구입니다. Ruff와 ty를 만든 Astral이 개발하며, Rust 기반 Python 툴체인(린터, 타입체커, 패키지 매니저) 흐름의 중심에 있습니다. 여러 도구를 하나로 통합한다는 점과 압도적인 속도가 계속 도입을 늘리고 있습니다. README는 이번 주에 별도로 확인된 변화를 언급하지 않습니다. 주목도는 누적된 채택 추세에서 나온 것으로 보입니다.

### 실용성 평가
README에서 "프로덕션에서 안정적이며 널리 사용된다"고 밝혔고, versioning policy 문서도 공개되어 있어 **즉시 도입할 수 있는 수준**입니다. `uv pip`으로 점진적 마이그레이션이 가능하다는 점도 장점입니다. 다만 uv는 아직 1.0 이전 버전 체계를 쓰는지 등 버전 정책을 확인해야 하고, 일부 pip 동작과 차이가 있을 수 있어 CI에 적용하기 전에 검증하는 편이 좋습니다. 이 부분은 README만으로는 확인되지 않아 문서를 직접 봐야 합니다.

---

## 2. [jquery/jquery](https://github.com/jquery/jquery)

> jQuery JavaScript Library

- **Stars**: 59,996
- **Language**: JavaScript
- **Topics**: jquery
- **License**: MIT

### 한줄 요약
jQuery는 DOM 조작, 이벤트 처리, AJAX, 애니메이션을 크로스 브라우저로 단순화한 MIT 라이선스 JavaScript 라이브러리입니다. 이번에 4.x가 `main` 브랜치의 정식 버전이 되었습니다.

### 주요 기능
- 선택자 엔진 기반 DOM 탐색과 조작 (`$()`, `.css()`, `.wrap()` 등)
- 이벤트 시스템 (`.on()`, `.off()`, `.trigger()`)과 `$.ajax()`, `$.get()`, `$.post()`, JSONP
- `.animate()`와 `.slideUp()` 같은 효과, `Deferred` 기반 비동기 처리
- 모듈 단위 커스텀 빌드: `--exclude`, `--include`, `--slim` 옵션으로 `ajax`, `css`, `effects` 등을 제외할 수 있음
- 배포 형태 다양화: `jquery.js`, `jquery.slim.js`, ESM(`jquery.module.js`), 팩토리 모드(비브라우저 환경)

### 사용 시나리오
- 레거시 웹 애플리케이션이나 CMS 테마, 플러그인 생태계를 유지·보수할 때
- 번들러 없이 `<script>` 한 줄로 가벼운 인터랙션을 추가할 때
- 필요한 모듈만 골라 용량을 줄인 커스텀 빌드를 만들 때
- Node나 브라우저 확장 같은 비브라우저 환경에서 factory 빌드를 쓸 때

### 기술 스택
- 언어는 JavaScript이고, 빌드에는 Node.js/npm과 git을 사용합니다.
- 테스트는 QUnit과 PHP 로컬 서버로 하며, 테스트 헬퍼는 `test/data/testinit.js`에 있습니다.
- `src/` 아래 모듈을 조합해 `dist/`(스크립트)와 `dist-module/`(ESM)을 생성합니다.
- 선택자 모듈을 제외하면 `querySelectorAll` 기반의 `selector-native.js`로 대체됩니다.
- 이슈 참조는 `gh-NUMBER`와 구 Trac의 `trac-NUMBER` 형식을 씁니다.

### 주목 이유
- 2026년 1월 17일에 jQuery 4.0.0이 릴리스되어 신규 메이저 버전이 `main`으로 자리 잡았습니다.
- 3.x는 critical-only로 전환되었고, 2.x와 1.x는 지원이 종료되었습니다.
- Star가 59,996개로 약 6만에 가깝고, 업그레이드와 EOL 대응 논의가 다시 활발해졌습니다.
- 지원이 끝난 버전에 대해서는 HeroDevs와 TuxCare가 상용 지원을 제공합니다.

### 실용성 평가
- 20년 가까이 검증된 성숙한 프로젝트로, 문서와 생태계가 풍부해 바로 쓸 수 있습니다.
- 신규 프로젝트에서는 네이티브 DOM API와 프레임워크가 대안이지만, 기존 자산이 있으면 여전히 유효합니다.
- 1.x/2.x 사용자는 보안과 성능을 위해 4.x 업그레이드를 검토해야 합니다. 3.x에서 올릴 때는 제거된 API와 호환성 변경을 점검해야 합니다.
- 비공식 커스텀 빌드는 정기 테스트 대상이 아니므로 자체 검증이 필요합니다.
- 단위 테스트를 돌리려면 PHP 서버가 필요합니다.

---

## 3. [appwrite/appwrite](https://github.com/appwrite/appwrite)

> The open-source cloud for agents & devs. Including Auth, Databases, Storage, Functions, Messaging, Hosting, Realtime, WAF and more

- **Stars**: 58,190
- **Language**: TypeScript
- **Topics**: android, appwrite, backend, backend-as-a-service, docker, firebase, firewall, flutter, hosting, ios, javascript, nextjs, react, react-native, reactnative, self-hosted, selfhosted, supabase, swift, web
- **License**: BSD-3-Clause

### 한줄 요약
Appwrite는 Auth, Databases, Storage, Functions, Sites, Messaging, Realtime, Firewall을 하나로 묶은 오픈소스 BaaS(Backend-as-a-Service)입니다. 이번 릴리스부터 MCP와 AI 에이전트 지원을 전면에 내세웁니다. GitHub star는 58,190개이고 BSD-3-Clause 라이선스입니다.

### 주요 기능
- **통합 백엔드 제품군**: 이메일·SMS·OAuth·익명 세션·magic URL 인증을 지원합니다. 데이터베이스는 Appwrite 자체 DB, 관리형 PostgreSQL, MySQL 중에서 고를 수 있습니다. Storage는 압축·암호화·이미지 변환을 제공합니다.
- **Functions & Sites**: 격리된 런타임에서 서버리스 함수를 이벤트 기반으로 실행합니다. Git 연동으로 static, SSR, CSR 프론트엔드를 배포하고 프리뷰까지 제공합니다.
- **Messaging, Realtime, Firewall**: email, SMS, push를 통합 발송하고, 이벤트를 실시간으로 구독할 수 있습니다. 트래픽 규칙과 abuse 제어도 포함합니다.
- **호스팅 MCP 서버**: `https://mcp.appwrite.io/` 에서 OAuth로 연결하므로 API 키를 따로 관리하지 않아도 됩니다. Cursor, Claude Code, Codex 등이 실제 프로젝트를 직접 조작합니다. `npx skills add appwrite/agent-skills`로 agent skills도 설치할 수 있습니다.
- **다양한 API와 SDK**: REST, GraphQL, WebSocket을 지원합니다. 클라이언트 SDK는 Web, Flutter, Apple, Android, React Native, Unity용이고, 서버 SDK는 Node.js, Python, PHP, Go, Rust 등 10종입니다.

### 사용 시나리오
- Firebase나 Supabase의 대안으로, 모바일·웹 앱 백엔드를 빠르게 구축할 때 씁니다.
- 데이터 주권이나 비용 문제로 Docker 기반 self-hosting이 필요한 팀에 맞습니다.
- Cursor나 Claude Code 같은 코딩 에이전트에게 DB 조회, 트래픽 분석, 배포를 맡기는 agent-first 워크플로에 쓸 수 있습니다.

### 기술 스택
- 구조는 hybrid monolithic-microservice입니다. API 계층은 in-memory 캐시를 활용하고, 무거운 작업은 queue와 Workers에 위임합니다. Executor는 Open Runtimes 위에서 동작합니다.
- 배포는 Docker 기반이며 현재 버전은 `appwrite/appwrite:2.7.2`입니다. 설치 마법사는 localhost의 20080 포트에서 열리고 일회성 installer secret을 사용합니다.
- GitHub 언어 통계는 TypeScript로 표시되지만, 코어 백엔드는 PHP 기반으로 알려져 있습니다. README만으로는 이를 확인할 수 없습니다.

### 주목 이유
Appwrite는 "agents & devs를 위한 오픈소스 클라우드"로 포지셔닝을 바꿨습니다. 호스팅 MCP, agent skills, AGENTS.md 생성 같은 AI 코딩 도구 통합이 최근 트렌드와 맞물립니다. 여기에 Sites 호스팅, 관리형 PostgreSQL/MySQL, WAF·Firewall까지 더해져 단순 BaaS를 넘어 풀스택 클라우드 플랫폼으로 확장하고 있습니다.

### 실용성 평가
- Cloud Free plan으로 바로 시작할 수 있고, self-hosting도 명령어 한 줄로 설치합니다. 58k star의 커뮤니티와 광범위한 SDK 덕분에 성숙도가 높습니다.
- 주의점이 몇 가지 있습니다.
  - 설치 시 Docker socket을 마운트하므로 보안에 유의해야 합니다.
  - 호스트 Docker보다 이미지 내 CLI가 최신이면 API 버전 불일치가 생길 수 있어, `DOCKER_API_VERSION` 설정이 필요합니다.
  - 호스팅 MCP는 Cloud 전용이고, self-hosted는 로컬 MCP 서버를 따로 써야 합니다.
  - 이전 버전에서 올릴 때는 마이그레이션 절차를 확인하세요.

---

## 4. [eclipse-theia/theia](https://github.com/eclipse-theia/theia)

> Eclipse Theia is an open-source platform for building custom IDEs and tools for browser and desktop. It includes Theia AI, the vendor-neutral AI harness platform, and powers the AI-native Theia IDE.

- **Stars**: 21,768
- **Language**: TypeScript
- **Topics**: agent-skills, agentic-ai, ai, ai-agents, ai-harness, ai-native, cloud-ide, editor, electron, ide, ide-framework, language-server-protocol, llm, mcp, model-context-protocol, typescript
- **License**: EPL-2.0

### 한줄 요약
Eclipse Theia는 브라우저와 데스크톱 모두에서 동작하는 커스텀 IDE와 도구를 만들기 위한 오픈소스 프레임워크입니다. 벤더 중립 AI 하네스인 Theia AI도 포함합니다.

### 주요 기능
- **IDE 프레임워크**: 클라우드(브라우저)와 Electron 데스크톱 환경에서 다중 언어 IDE를 구축할 수 있습니다.
- **VS Code 확장 호환**: VS Code Extension 프로토콜을 지원하므로 기존 확장을 그대로 활용할 수 있습니다.
- **Theia AI**: 벤더 중립 AI 하네스 플랫폼입니다. LLM, AI 에이전트, MCP(Model Context Protocol)를 연동하며, AI 네이티브 Theia IDE의 기반이 됩니다.
- **유연한 확장 구조**: Theia extension, VS Code 스타일 plugin, LSP(Language Server Protocol) 기반 언어 지원으로 자유롭게 커스터마이징할 수 있습니다.
- **릴리스 및 보안 관리**: 매 릴리스마다 SBOM(소프트웨어 자재 명세서)을 생성해 Eclipse Foundation 레지스트리에 게시합니다.

### 사용 시나리오
- 사내 전용 클라우드 IDE나 개발 플랫폼을 구축할 때
- 특정 도메인(임베디드, 데이터 사이언스 등)에 특화된 전용 도구를 만들 때
- Electron으로 패키징한 데스크톱 IDE를 배포할 때
- 자체 AI 에이전트와 LLM 워크플로를 IDE에 통합하되 특정 벤더에 종속되고 싶지 않을 때

### 기술 스택
- 언어는 TypeScript입니다.
- 브라우저/Electron 이중 타깃 구조이며, LSP와 MCP를 표준 프로토콜로 사용합니다.
- 의존성 주입 기반의 모듈형 아키텍처입니다.
- 라이선스는 EPL-2.0이고, 보조 라이선스로 GPL-2.0 with Classpath Exception을 제공합니다.

### 주목 이유
GitHub star는 약 21,768개입니다. 최근 AI 에이전트, agent-skills, AI 하네스, MCP가 개발 도구의 핵심 흐름이 되면서 "AI 네이티브 IDE"를 직접 만들려는 수요가 늘었습니다. Theia는 특정 벤더에 종속되지 않는 오픈 거버넌스(Eclipse Foundation)를 앞세워, 폐쇄형 AI IDE의 대안으로 주목받고 있습니다. 토픽에 `agentic-ai`, `ai-harness`, `ai-native`가 포함된 점도 이런 방향을 보여 줍니다.

### 실용성 평가
- **성숙도**: 오랜 기간 개발되어 온 프로젝트입니다. CI/CD, 정기 릴리스, 로드맵, 주간 개발자 미팅이 갖춰져 있고 문서도 풍부합니다.
- **즉시 사용**: 완성된 제품을 설치하는 방식이 아닙니다. 프레임워크이므로 애플리케이션 구성과 확장 개발이 필요합니다. 바로 써 보려면 Theia IDE(theia-blueprint)가 적합합니다.
- **주의점**: 학습 곡선이 있습니다. VS Code API 호환성은 비교 리포트로 별도 확인해야 합니다. Theia AI는 비교적 새로운 영역이라 API 변화에 유의해야 합니다.

---

## 5. [solidjs/solid](https://github.com/solidjs/solid)

> A declarative, efficient, and flexible JavaScript library for building user interfaces.

- **Stars**: 36,518
- **Language**: TypeScript
- **Topics**: declarative, fine-grained, javascript, jsx, performance, proxies, reactive, solid
- **License**: MIT

### 한줄 요약
Solid는 Virtual DOM 없이 JSX 템플릿을 실제 DOM 노드로 컴파일하고, 세밀한 반응형(fine-grained reactivity)으로 필요한 부분만 갱신하는 선언형 JavaScript UI 라이브러리입니다.

### 주요 기능
- **세밀한 DOM 업데이트**: 상태가 바뀌면 그 상태에 의존하는 표현식만 다시 실행합니다.
- **반응형 프리미티브**: `createSignal`, `createMemo`, `createStore`를 제공하고, 의존성은 자동으로 추적합니다.
- **Render-once 컴포넌트**: 컴포넌트 함수는 마운트 시 한 번만 실행됩니다. 업데이트는 마이크로태스크로 배치 처리하며, 동기 상호운용이 필요하면 `flush()`를 씁니다.
- **일급 async 지원**: `Promise`/`AsyncIterable`을 반환할 수 있고, `<Loading>`/`<Errored>` 경계와 `createOptimistic`, `action(...)` 기반 낙관적 UI를 제공합니다.
- **SSR**: 스트리밍 SSR과 점진적 하이드레이션을 지원합니다.

### 사용 시나리오
- 성능이 중요한 대시보드나 실시간 UI처럼 잦은 상태 변경이 있는 웹 앱
- Vite 기반 신규 프로젝트, 또는 기존 Vite 프로젝트에 `solid-js`와 `@solidjs/web`을 추가하는 경우
- `@solidjs/universal`로 비-DOM 플랫폼용 커스텀 렌더러를 만드는 경우
- `@solidjs/element`를 이용한 Web Components 제작

### 기술 스택
TypeScript 기반 PNPM 워크스페이스 모노레포입니다. 핵심 패키지는 `solid-js`, `@solidjs/signals`, `@solidjs/web`, `@solidjs/universal`, `@solidjs/diagnostics`이고 버전을 함께 관리합니다. 컴파일러는 네이티브 Oxc 기반 `@solidjs/compiler`와 `@solidjs/babel-plugin` 두 가지입니다. 라이선스는 MIT입니다. 지원 환경은 최근 2년의 최신 브라우저, Node LTS, Deno, Cloudflare Workers입니다.

### 주목 이유
현재 README는 **Solid 2.0** 배너와 마이그레이션 가이드를 내세우고 있어, 2.0 API로의 전환기에 있습니다. 이 점이 주목받는 배경으로 보입니다. 비동기를 일급 개념으로 다루고 낙관적 UI 프리미티브를 내장한 것도 큰 변화입니다. AI 어시스턴트용 `SKILL.md`와 `CHEATSHEET.md`를 npm 패키지에 포함한 것도 눈에 띕니다. 현재 **36,518 stars**이며, JS Framework Benchmark에서 순수 JavaScript에 가까운 성능을 보인다고 합니다.

### 실용성 평가
1.x는 `1.x` 브랜치(`npm i solid-js@v1-latest`)에서 유지되므로 안정성이 필요하면 1.x를 선택할 수 있습니다. 2.0은 API가 크게 바뀌었습니다. 기존 1.x 예제나 AI가 생성한 코드는 그대로 동작하지 않을 수 있으니 마이그레이션 가이드를 먼저 확인해야 합니다. 생태계는 React보다 작지만 Kobalte, solid-primitives 같은 라이브러리가 있습니다. 신규 프로젝트는 템플릿(`npx degit solidjs/templates/solid-v2/basic my-app`)으로 바로 시작할 수 있습니다.

---
