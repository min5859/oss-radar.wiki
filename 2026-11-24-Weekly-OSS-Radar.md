# Weekly OSS Radar - 2026-11-24

> Auto-generated on 2026-11-24 05:02 KST

---

## 1. [AhmadHassan-BTed/Jantt](https://github.com/AhmadHassan-BTed/Jantt)

> Create interactive Gantt charts with AI — no code required, free forever. Built-in BYOK AI Copilot (10 providers + Ollama), free cloud rooms, working-calendar CPM, 6 views, React/Vue/Svelte/Python/MCP.

- **Stars**: 6,241
- **Language**: TypeScript
- **Topics**: ai-gantt-chart, ai-tools, critical-path, dag, data-visualization, gantt, gantt-chart, json, json-schema, kanban, mcp-server, no-code, ollama, productivity, project-management, react, roadmap, student-planner, timeline, typescript
- **License**: MIT

### 한줄 요약
Jantt는 AI Copilot과 선언적 JSON 스키마를 기반으로, 코드 없이 인터랙티브 Gantt 차트를 만들고 편집하는 MIT 라이선스 오픈소스 프로젝트입니다(Stars 6,241, TypeScript).

### 주요 기능
- **내장 AI Copilot**: 10개 provider(Gemini, Groq, OpenAI, Anthropic 등)와 Ollama를 BYOK 방식으로 지원합니다. 변경 전에 diff 미리보기를 보여 주고, Undo/Redo를 지원합니다.
- **6개 동기화 뷰**: Gantt, 60 FPS Canvas(10만 개 이상 task), Kanban, Checklist, Dashboard, Notes를 제공합니다.
- **Working-calendar CPM**: FS/SS/FF/SF 의존성, 지역별 공휴일, EVM, DCMA-14, PERT, 5,000회 Monte Carlo, Resource Leveling을 지원합니다.
- **상호운용성**: MS Project `.xml`과 Primavera P6 `.xer`를 가져오고 내보냅니다. CSV, SVG, PDF도 지원합니다.
- **무료 클라우드 협업**: GitHub OAuth로 로그인하면 실시간 공유 룸을 쓸 수 있고, 권한은 Owner/Editor/Viewer로 나뉩니다.

### 사용 시나리오
학생의 학기·논문 일정, 결혼이나 이사 같은 개인 계획, 회의록을 task로 변환하는 팀 업무에 쓸 수 있습니다. 엔지니어링 팀은 Critical Path 분석과 리포트에 쓸 수 있습니다. 개발자는 React, Vue, Svelte, Web Component, Python(Jupyter/Streamlit)에 임베드할 수 있고, `@jantt/mcp`로 Claude Desktop이나 Cursor 같은 AI 에이전트와도 연동할 수 있습니다.

### 기술 스택
TypeScript 5 기반 모노레포입니다. `@jantt/core`의 런타임 의존성은 `fflate` 하나뿐이고, 번들 크기는 gzip 기준 약 89KB JS + 9KB CSS입니다. 상태는 JSON Schema(v1)로 관리하는 선언적 방식입니다. 협업은 Firebase RTDB와 3-way CRDT reconciler, `@jantt/yjs`로 구현했습니다. Node.js ^20.19 또는 >=22.12가 필요하고, 1,290개 이상의 자동화 테스트가 있습니다.

### 주목 이유
Trendshift의 일간·주간 트렌딩에 올랐습니다. "AI로 만드는 무료 Gantt"라는 명확한 포지셔닝에 더해 BYOK, Ollama 로컬 실행, MCP 서버 지원이 최근 AI 에이전트 트렌드와 맞습니다. 유료 PM 도구(월 \$15~49)와 DHTMLX, Bryntum 같은 상용 라이브러리의 대안이라는 점도 관심을 끈 요인으로 보입니다.

### 실용성 평가
가입 없이 웹 앱을 바로 쓸 수 있고 JSON으로 이식할 수 있어 도입 부담이 적습니다. 패키지 구성도 폭넓습니다. 다만 README의 비교·성능 수치(10만 task, 번들 크기)는 자체 주장이라 직접 검증이 필요합니다. 클라우드 협업은 Firebase와 GitHub 로그인에 의존하며, 신생 프로젝트라 장기 유지보수와 대규모 엔터프라이즈 검증은 확인이 필요합니다. 개인·소규모 팀에는 즉시 쓸 만하고, 상용 PM 도구를 대체하려면 사전 검증이 필요합니다.

---

## 2. [liyupi/sql-generator](https://github.com/liyupi/sql-generator)

> 结构化复杂 SQL 生成器（SQL Generator）是由程序员鱼皮开源的纯前端在线工具，支持用 JSON 模板以类似函数调用与嵌套传参的方式编写结构化语句并一键生成完整的复杂 SQL，也可作为通用重复代码生成器使用。项目面向大数据离线分析、Hive 与 Spark 数仓开发及日常 MySQL 查询场景，内置静态参数替换、参数透传、括号嵌套子查询解析与可视化调用树分析功能，有效降低上千行重复 SQL 的维护成本。技术栈基于 Vue 3、TypeScript、Vite、Ant Design Vue 与 Monaco Editor 构建，代码轻量清晰、重逻辑轻页面，适合前端开发者学习递归解析算法与代码编辑器集成，在线体验地址为 http://sql.yupi.icu

- **Stars**: 3,410
- **Language**: Vue
- **Topics**: ant-design-vue, bigdata, code-generator, data-warehouse, developer-tools, frontend, hive, javascript, json, monaco-editor, mysql, online-tool, spark, sql, sql-generator, template-engine, typescript, vite, vue, vue3
- **License**: Apache-2.0

### 한줄 요약
`liyupi/sql-generator`는 JSON 템플릿에 함수 호출과 중첩 인자 전달 방식으로 규칙을 적어 복잡한 SQL을 한 번에 생성하는 순수 프런트엔드 온라인 도구입니다. 중국 개발자 鱼皮(Yupi)가 오픈소스로 공개했습니다.

### 주요 기능
- **JSON 템플릿 기반 SQL 생성**: `main` 규칙에서 시작해 `@규칙명(a = 1 ||| b = 2)` 형태로 다른 규칙을 참조하고 전체 SQL로 전개합니다.
- **파라미터 치환**: `#{변수}` 플레이스홀더를 지원합니다. 규칙의 `params`에 적은 정적 파라미터가 우선 적용되고, 없으면 외부 호출자가 넘긴 값을 씁니다. 상위 파라미터를 하위 규칙에 그대로 전달하는 투과 전달도 가능합니다.
- **괄호 중첩 파싱**: `@a(xx = @b())`처럼 여러 겹으로 중첩된 호출도 올바르게 처리합니다. 초기의 비탐욕 정규식 방식이 중첩 호출을 잘라먹던 문제를 재귀 스캔 알고리즘으로 해결했습니다.
- **호출 트리 시각화**: 각 규칙의 참조 계층과 변수 치환 과정을 화면에서 추적할 수 있습니다.
- **Monaco Editor 통합**: JSON과 SQL의 구문 강조, 검증, 포맷팅, 찾기/바꾸기, 코드 접기를 지원합니다.

### 사용 시나리오
- Hive/Spark 데이터 웨어하우스에서 수천 줄짜리 오프라인 분석 SQL을 작성할 때 씁니다. 비슷한 서브쿼리를 한 번만 정의하고 재사용하며, 기준이 바뀌면 한 곳만 고치면 됩니다.
- 다중 집계 단위의 `union`과 전일 대비/전주 대비 같은 복합 리포트에 적합합니다.
- 규칙 값에 형식 제한이 없어서 설정 파일이나 비즈니스 코드 조각을 반복 생성하는 범용 코드 생성기로도 쓸 수 있습니다.

### 기술 스택
- Vue 3, TypeScript, Vite, Ant Design Vue, Monaco Editor를 씁니다. ESLint로 코드 스타일을 검사하고, Dockerfile로 정적 이미지를 빌드할 수 있습니다.
- 모든 파싱이 브라우저에서 실행되므로 백엔드가 필요 없고, 같은 알고리즘을 Node.js에서도 재사용할 수 있습니다.
- 라이선스는 Apache-2.0이고, 설계는 페이지보다 파싱 로직에 무게를 둔 구조입니다.

### 주목 이유
GitHub star가 **3,410개**입니다. 데이터 엔지니어링에서 SQL 재사용과 모듈화 수요가 크고, AI 코딩(Vibe Coding) 시대에 개발 효율 도구가 관심을 받는 흐름과 맞물립니다. README는 자연어 요구사항에서 JSON 규칙을 자동 생성하는 AI 연동 확장도 제안합니다. 재귀 파싱 알고리즘과 Monaco Editor 연동을 배울 수 있는 학습용 소스로도 인기가 있습니다.

### 실용성 평가
- 설치 없이 http://sql.yupi.icu 에서 바로 쓸 수 있습니다. 로컬 실행은 `npm install` 후 `npm run dev`입니다.
- 특정 DB 방언에 묶이지 않아 MySQL, Hive, Spark SQL, ClickHouse 등에 두루 쓸 수 있습니다.
- 템플릿 저장, 버전 관리, 협업 기능은 없어서 직접 확장해야 합니다.
- 문서와 예시가 모두 중국어 중심입니다.
- 순수 텍스트 치환 방식이라 SQL 문법 검증이나 실행은 하지 않으며, 규칙 간 순환 참조 방지 여부는 README에 언급이 없습니다.
- 작은 도구이므로 SQL 재사용 문제를 가볍게 풀 용도로 적합합니다.

---

## 3. [liyupi/yuindex](https://github.com/liyupi/yuindex)

> 程序员鱼皮编程导航原创全栈项目，一款极客范儿的命令行浏览器主页与开源 Web 终端组件（Geek Browser Startpage & Web Terminal）。项目基于 Vue 3 + TypeScript + Vite + Pinia + Ant Design Vue + Node.js + Express + Sequelize + MySQL + Redis 实现，从 0 自研可复用的微终端和插件化命令系统，支持多引擎聚合搜索、类 Linux 书签空间管理、Tab 自动补全、全局快捷键、中英翻译、待办清单、变量命名、全网热榜、在线音乐、摸鱼小游戏、Docker 部署与 Chrome 新标签页扩展。既能作为程序员日常提效的个人起始页，也很适合前端进阶与全栈系统设计实战。

- **Stars**: 2,111
- **Language**: TypeScript
- **Topics**: backend, browser-startpage, chrome-extension, cli, developer-tools, express, frontend, fullstack, javascript, new-tab, nodejs, pinia, productivity, startpage, terminal, typescript, vite, vue, vue3, web-terminal
- **License**: Apache-2.0

### 한줄 요약
liyupi/yuindex는 Vue 3 + TypeScript로 만든 명령줄 스타일의 브라우저 시작 페이지이자, 재사용할 수 있는 오픈소스 Web Terminal 컴포넌트입니다(Apache-2.0, ⭐2,111).

### 주요 기능
- **자체 개발 Web Terminal**: 명령 히스토리, Tab 자동완성, 실시간 입력 힌트, 단축키(Ctrl+O 접기/펼치기, Ctrl+L 화면 지우기)를 지원합니다. 출력에는 Vue 컴포넌트를 직접 넣을 수 있습니다.
- **통합 검색**: `search`, `baidu`, `google`, `github` 등 16개 이상의 검색 엔진과 커뮤니티를 명령 하나로 이용합니다.
- **Linux 스타일 북마크 공간**: `ls`, `cd`, `mkdir`, `mv`, `rm` 같은 명령으로 즐겨찾기를 다단계 디렉터리로 관리합니다.
- **생산성·오락 명령**: `todo`, `fanyi`(번역), `varbook`(변수명 생성), `hot`(인기 순위), `music`, `moyu` 게임 등이 있습니다.
- **Chrome 새 탭 확장**: Manifest V3 기반이며 `npm run build:crx`로 빌드합니다.

### 사용 시나리오
- 키보드 중심으로 검색과 북마크 이동을 처리하는 개인 브라우저 시작 페이지로 쓸 수 있습니다.
- 관리자 페이지나 개발 도구 플랫폼, 블로그에 `YuTerminal` 컴포넌트와 명령 엔진을 붙여 사내용 명령 콘솔을 만들 수 있습니다.
- 플러그인형 아키텍처와 중재자 패턴을 학습하거나 포트폴리오 프로젝트로 삼는 데 적합합니다.

### 기술 스택
- **프론트엔드**: Vue 3, TypeScript, Vite 2, Pinia 2, Ant Design Vue 3, Vue Router 4, `getopts`, axios, dayjs, lodash를 사용합니다.
- **백엔드(선택)**: Node.js, Express, Sequelize, MySQL, Redis(세션)를 쓰며 NeteaseCloudMusicApi도 연동합니다.
- **아키텍처**: 마이크로 터미널, 명령 시스템(중재자), 명령 집합의 3계층 구조입니다. 새 명령은 `CommandType` 인터페이스에 맞춰 `commandRegister.ts`에 등록하며, Docker 배포를 지원합니다.

### 주목 이유
CLI 감성의 시작 페이지, 개발자 생산성 도구, Vue 3 실전 프로젝트에 대한 관심이 커지고 있습니다. 작성자 鱼皮의 인지도, 온라인 데모, 영상, 4시간 분량의 강의가 더해져 중국어권 개발자 커뮤니티에서 확산 중입니다. `xterm.js` 없이 Vue 컴포넌트를 터미널에 넣는 접근과 AI 코딩 도구로 명령을 확장하기 쉽다는 점도 장점입니다.

### 실용성 평가
- 프론트엔드만 `yarn dev`로 실행해도 대부분의 기능을 쓸 수 있고, 온라인 데모와 Docker 배포도 간단합니다.
- Vite 2, TypeScript 4.x 등 의존성이 다소 오래되어 업그레이드가 필요할 수 있습니다.
- 검색 엔진과 명령이 중국 서비스(百度, 豆瓣, 抖音 등) 중심이고 문서도 중국어 위주입니다.
- 번역, 음악, 배경화면 등 일부 기능은 외부 API와 백엔드(MySQL, Redis)에 의존하므로, 서드파티 API의 안정성과 약관을 확인해야 합니다.

---

## 4. [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)

> Don't rewrite it in Rust. Rewrite the 5% that's slow: profile Python, Node or Ruby apps, port the hot functions with your coding agent, prove they behave the same.

- **Stars**: 3,039
- **Language**: Rust
- **Topics**: agent-skills, ai-agents, claude-code, claude-code-plugin, codex, developer-tools, ffi, mcp, mcp-server, napi-rs, nodejs, optimization, performance, profiler, pyo3, python, rewrite-it-in-rust, ruby, rust, typescript
- **License**: MIT

### 한줄 요약
fast-anything은 앱 전체를 Rust로 다시 쓰는 대신, 프로파일링으로 느린 함수 약 5%만 찾아 코딩 에이전트로 Rust에 이식하고, 동작이 같은지 검증한 뒤 교체해 주는 Rust 기반 CLI 도구입니다(MIT, 3,039 stars).

### 주요 기능
- **scan**: 앱을 프로파일링해 실행 시간과 이식 용이성을 기준으로 함수 순위를 매깁니다.
- **port / verify**: 실제 호출 최대 500건을 기록해 함수 하나짜리 Rust crate와 `TASK.md`를 만듭니다. 이후 release 빌드한 결과를 기록된 호출에 재생해 비교합니다. NaN, ±infinity, -0.0, 비ASCII 문자열 같은 엣지 케이스도 자동 생성해 검증하고, 부동소수점은 1e-9 이내 오차만 허용합니다.
- **enable / disable / bench / report**: 교체와 복구는 표시된 블록 하나로 처리하며, 복구 시 바이트 단위로 원상 복귀합니다. 원본과 Rust 버전을 번갈아 실행해 벤치마크하고, PR용 마크다운과 SVG 카드를 생성합니다.
- **에이전트 연동**: `claude`, `codex` 또는 stdin 프롬프트를 받는 임의 명령을 지원합니다. Claude Code 플러그인, MCP 서버(도구 8개), Skill도 제공합니다.

### 사용 시나리오
Python, Node, Ruby 서비스에서 문자열 유사도, 중복 제거, 수치 루프 같은 CPU 병목이 확인됐지만 전면 재작성은 부담스러운 경우에 씁니다. `fast-anything go --agent claude -- python app.py` 한 줄로 병목 함수만 Rust로 옮겨 PR로 제출할 수 있습니다.

### 기술 스택
Rust 구현이며 npm(`@el4cteo/fast-anything`)과 crates.io로 배포됩니다. Python은 PyO3, Node/Bun/Deno는 napi-rs를 바인딩으로 씁니다. Ruby, Java, Kotlin, Go, PHP, C/C++, C#, R은 JSON을 주고받는 C ABI 브리지(Fiddle, FFM, cgo, FFI 등)로 연결합니다. 지원 언어는 총 12종입니다. 함수별로 별도 crate를 만들고 `.fast/target` 캐시를 공유해 컴파일 시간을 줄입니다.

### 주목 이유
"Rewrite it in Rust" 열풍에 대한 실용적 반론이면서, AI 에이전트가 만든 코드를 어떻게 믿을 것인가라는 문제에 "녹화한 실제 호출로 증명"하는 답을 제시합니다. 벤치마크는 Python 퍼지 중복제거가 4.91초에서 42ms로 116배, PHP 55배, TypeScript 20배, Go 21배였습니다. Claude Code 플러그인과 MCP 같은 에이전트 생태계 흐름에도 맞아 Trendshift에 올랐습니다.

### 실용성 평가
바로 써볼 수 있습니다. 설치가 간단하고 `FAST_ANYTHING_DISABLE=1`로 즉시 원본을 실행할 수 있어 위험이 낮습니다. 다만 다음 제약이 있습니다.
- Rust 툴체인이 필요합니다.
- 순수하고 결정적인, 단순 데이터를 받는 최상위 함수만 이식할 수 있습니다.
- 수치는 i5-10500 환경의 데모 예제 기준이며, JVM 같은 환경에서는 효과가 3배 수준으로 작습니다.
- 호출 오버헤드 때문에 오히려 느려지는 포팅은 자동으로 거부됩니다.
- 프로젝트가 신생이라 장기 안정성은 더 지켜봐야 합니다.

---

## 5. [flawiddsouza/Restfox](https://github.com/flawiddsouza/Restfox)

> Offline-First Minimalistic HTTP & Socket Testing Client for the Web & Desktop

- **Stars**: 2,785
- **Language**: TypeScript
- **Topics**: api-client, api-testing, developer-tools, graphql-client, hacktoberfest, http, http-client, pwa, rest-api, rest-client, testing-tools, vue, websocket
- **License**: MIT

### 한줄 요약
Restfox는 웹(PWA)과 데스크톱(Electron)에서 모두 쓸 수 있는, 오프라인 우선 방식의 미니멀한 HTTP 및 소켓(WebSocket) 테스트 클라이언트입니다.

### 주요 기능
- **오프라인 우선**: 브라우저에 데이터를 저장하고, PWA로 설치하면 네트워크 없이도 동작합니다.
- **다양한 프로토콜 지원**: REST, GraphQL, WebSocket 요청을 테스트할 수 있습니다.
- **환경 변수와 응답 히스토리**: 환경별 변수를 관리하고, 이전 응답을 다시 확인할 수 있습니다.
- **플러그인 시스템**: 요청과 응답을 스크립트로 확장할 수 있습니다.
- **다양한 배포 형태**: 웹 앱, Electron 데스크톱 앱, Docker 기반 web-standalone로 쓸 수 있습니다.

### 사용 시나리오
- Postman이나 Insomnia처럼 무겁거나 계정이 필요한 도구가 부담스러운 개발자가 가벼운 API 테스트 도구로 씁니다.
- 사내망이나 폐쇄망에서 Docker로 web-standalone를 띄워 팀 전용 API 테스트 환경으로 씁니다.
- 이동 중이나 오프라인 상태에서 API를 점검하거나 디버깅할 때 씁니다.

### 기술 스택
- 언어는 TypeScript입니다.
- 프론트엔드는 Vue 기반이고, 에디터는 CodeMirror를 씁니다.
- 데스크톱 앱은 Electron(Forge, electron-builder)으로 패키징합니다.
- `packages/ui`, `electron`, `web-standalone`으로 나뉜 모노레포 구조입니다.
- Docker 이미지는 현재 버전 0.42.0을 제공합니다.

### 주목 이유
Stars는 2,785개이고 라이선스는 MIT입니다. 이번 주 주목받는 이유를 보여주는 데이터는 README에 없습니다. 다만 상용 API 클라이언트의 계정 강제와 클라우드 동기화에 대한 피로감 때문에, 로컬 우선의 가벼운 오픈소스 대안이 주목받는 흐름으로 볼 수 있습니다. Homebrew, Snap, Scoop, Docker 등 설치 경로가 다양한 점도 확산에 도움이 됩니다. 이 부분은 추정입니다.

### 실용성 평가
- **즉시 사용**: `restfox.dev` 웹 앱이나 `brew install restfox`로 바로 쓸 수 있습니다.
- **성숙도**: 버전이 0.x대라 아직 1.0 전이지만, 문서(docs.restfox.dev)와 다양한 패키지를 갖추고 있습니다.
- **주의점**: 브라우저 저장소에 데이터가 쌓이므로 백업과 내보내기가 필요합니다. 웹 버전은 CORS 제약이 있을 수 있어 데스크톱 앱이나 standalone 사용이 안전합니다. 대규모 팀 협업 기능은 Postman보다 제한적일 수 있습니다.

---
