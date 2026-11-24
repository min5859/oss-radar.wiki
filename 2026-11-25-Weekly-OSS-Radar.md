# Weekly OSS Radar - 2026-11-25

> Auto-generated on 2026-11-25 05:02 KST

---

## 1. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)

> Actively maintained ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findings. Community continuation of Autumn-27/ARTEX, AGPL-3.0.

- **Stars**: 18,999
- **Language**: Go
- **Topics**: ai, ai-agents, autonomous-agents, bug-bounty, docker, golang, linux, llm, mcp, nextjs, penetration-testing, pentest, postgresql, rea, react, red-team, security, security-automation, sqlite, typescript
- **License**: AGPL-3.0

### 한줄 요약
ARTEX는 플래너가 목표를 분해하고 워커가 실제 도구를 실행해, 모든 취약점 발견(finding)을 HTTP 트래픽 증거와 함께 기록하는 셀프호스팅 AI 자율 침투 테스트 플랫폼입니다. 이 레포(BaaRai/ARTEX)는 Autumn-27/ARTEX를 이어받은 커뮤니티 포크이고, 라이선스는 AGPL-3.0입니다.

### 주요 기능
- **이중 그래프 구조**: 자산 그래프(공유)와 탐색 그래프(태스크별)를 앵커로 연결해 감사 추적과 테스트 커버리지를 제공합니다.
- **증거 기반 findings**: 기록용 MITM 프록시(:8788)와 브라우저 확장이 트래픽을 캡처합니다. 재현 테스트(retester) 에이전트도 있습니다.
- **통제 장치**: 사람 승인 게이트(argv prefix 규칙 포함), scope/deny 게이트, 토큰·턴 예산, 노이즈 거버너(quiet/balanced/aggressive), 프롬프트 인젝션 방어 프레이밍을 갖췄습니다.
- **멀티 LLM**: Anthropic, OpenAI 호환 API, Ollama, Bedrock gateway를 지원합니다. 워커 로테이션과 failover도 됩니다.
- **확장성**: MCP 서버, skills, ScopeSentry 자산 동기화, 웹 검색(Brave/Tavily)을 지원합니다.

### 사용 시나리오
버그바운티나 레드팀 업무에서 정찰부터 취약점 검증까지 자동화할 때 씁니다. 인증이 필요한 사이트는 브라우저 확장으로 세션을 캡처해 테스트할 수 있습니다. 수정 후 재검증이 필요할 때나, 승인된 범위 안에서 노이즈를 낮춰 점검할 때도 적합합니다.

### 기술 스택
- 백엔드는 Go이고, Next.js/TypeScript UI를 `go:embed`로 내장한 단일 바이너리입니다.
- PostgreSQL 16+가 유일한 외부 의존성입니다.
- Docker 이미지에 nmap, nuclei, httpx, katana, ffuf, dalfox, sqlmap 등이 포함됩니다.
- 이벤트 기반 planner→worker 루프로 동작합니다. 저장된 시크릿은 암호화됩니다.
- 릴리스에 SBOM과 provenance attestation이 붙습니다.

### 주목 이유
Star가 18,999개에 이르며, AI 에이전트와 자율 보안 테스트가 결합된 트렌드의 중심에 있습니다. 단순 스캐너 래퍼가 아니라 "증거(receipts)"와 통제 장치를 앞세워 차별화했습니다. 원 프로젝트를 활발히 유지보수하는 포크라는 점도 관심을 끕니다.

### 실용성 평가
Docker Compose로 바로 시작할 수 있고 문서화도 충실합니다. 다만 현재 릴리스는 v0.7.0으로 초기 단계입니다. GHCR 이미지는 아직 미게시라 소스 빌드가 필요합니다. 또 2026-10-23에 히스토리가 재작성되어, 이전 clone은 `git reset --hard`로 복구해야 합니다. LLM 비용과 예산 설정을 관리해야 하고, 반드시 허가된 대상에만 사용해야 하며 AGPL-3.0 조건도 확인해야 합니다.

---

## 2. [MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua)

> 说人话｜中文优先的去 AI 味改写 skill：保事实、分场景、改完可直接发。Chinese-first rewrite skill for Codex / Claude Code / Cursor / ChatGPT — removes AI tone, preserves facts.

- **Stars**: 2,772
- **Language**: Python
- **Topics**: agent-skill, ai-writing, anti-slop, chatgpt, chinese, claude-code, codex, cursor, developer-tools, openclaw, prompt, prompt-engineering, rewriting, skill, text-quality, writing
- **License**: MIT

### 한줄 요약
shuorenhua(说人话)는 Claude Code, Codex, Cursor, ChatGPT에 설치해 쓰는 중국어 우선 "AI 말투 제거" 리라이팅 skill입니다. 사실, 수치, 조건, 약속과 작성자의 어조는 그대로 두고 상투구와 반복되는 군더더기만 걷어냅니다. 현재 star는 2,772개이고 라이선스는 MIT입니다.

### 주요 기능
- **일상 문구 정리(기본)**: 인사말, 예고 문장, 중복 문장, 어색한 어순을 삭제합니다. 판단이 애매하면 원문을 그대로 두고 완성된 전문만 돌려줍니다.
- **홍보 어조 제거**: "别吹", "写平实点"처럼 명시적으로 요청할 때만 작동합니다. 정도만 과장하는 단어는 평범한 표현으로 바꾸고, "국내 최초" 같은 주장과 수치는 유지합니다.
- **수정본(修订稿) 모드**: 전문용어가 많은 장문을 대상으로 합니다. `不动:` 목록으로 건드리지 않을 표현을 먼저 밝히고, 모든 변경을 `等义`, `猜的`, `删除`, `校对` 태그가 붙은 번호 목록으로 보여줍니다. "撤销 2、5"처럼 답하면 해당 항목을 원문대로 복원합니다.
- **검토 전용 모드**: 문제 구간만 인용해 개선 방향을 알려주고 전문은 바꾸지 않습니다.
- **수정 범위 제어**: `structural`, `bounded`, `in-place` 중에서 고를 수 있습니다.

### 사용 시나리오
업무 보고, 공지, 블로그 등 AI가 쓴 중국어 초안을 바로 발행할 수 있게 다듬을 때 씁니다. README 예시에서는 130자짜리 주간 보고가 56자로 줄었습니다. 이때 "하루 24회 → 7회"라는 수치와 "금요일 전까지"라는 조건은 유지됐습니다. 전문용어가 많은 기획·컨설팅 장문은 수정본 모드로 변경 사항을 하나씩 검토하며 확정하는 방식이 맞습니다. 영어 텍스트도 처리하지만, 중국어가 주 대상입니다.

### 기술 스택
- 저장소 언어는 Python으로 분류되어 있습니다. 실제 핵심은 모델이 읽는 규칙 문서(`SKILL.md`, `editing-guide.md` 등 실행 파일 4개)와 평가 스크립트입니다.
- 설치는 `npx skills add MrGeDiao/shuorenhua`로 합니다. Claude Code는 plugin marketplace로도 설치할 수 있습니다.
- ChatGPT는 Project에 파일을 올려 쓰며, 1,500자 이내의 단일 파일 `dist/shuorenhua-mini.md`도 제공합니다.
- 최신 버전은 v2.7.x입니다. 123건 벤치마크와 11편 장문 평가 세트를 갖추고 있습니다.

### 주목 이유
AI 글쓰기의 "slop"을 제거하는 도구는 영어권(stop-slop, humanizer)에 많았습니다. 이 프로젝트는 그 흐름을 중국어로 가져왔고, agent-skill 생태계(Claude Code, Codex, Cursor 공용)와도 잘 맞습니다. 또 AI 탐지 우회를 내세우지 않고 "사실 보존"과 "되돌리기 가능한 수정"을 강조해 차별화했습니다. 평가 결과와 한계를 투명하게 공개한 점도 신뢰를 얻고 있습니다.

### 실용성 평가
설치가 간단하고 MIT 라이선스라 바로 쓸 수 있습니다. 다만 몇 가지 주의할 점이 있습니다.
- 기본 모드는 보수적이어서 수정이 적게 이뤄집니다.
- 수정본 모드는 "等义"로 표시된 항목에서도 오류가 나므로 목록을 직접 검토해야 합니다.
- 평가는 주로 Claude Code(Opus 5.5)와 Codex에서 했습니다. Cursor와 ChatGPT는 검증되지 않았고, Gemini, DeepSeek, Grok은 권장되지 않습니다.
- 평가는 항목당 1회만 실행했고 채점 모델이 Claude 계열이라 편향 가능성이 있습니다.
- 현재는 중국어 편집자나 개발자에게 유용한 특화 도구입니다.

---

## 3. [insin/control-panel-for-twitter](https://github.com/insin/control-panel-for-twitter)

> Browser extension which gives you more control over your Twitter timeline and adds missing features and UI improvements - for desktop and mobile

- **Stars**: 2,707
- **Language**: JavaScript
- **Topics**: chrome-extension, edge-extension, firefox-addon, legal-comedy, masterful-gambits, productivity, safari-extension, twitter, user-friendly, userscript

### 한줄 요약
Control Panel for Twitter는 Twitter 타임라인에 대한 제어권을 높이고 빠진 기능과 UI 개선을 추가해 주는 브라우저 확장 프로그램으로, 데스크톱과 모바일 브라우저를 모두 지원합니다.

### 주요 기능
- 타임라인 표시 방식 제어: 사용자가 원하는 대로 타임라인을 조정할 수 있습니다.
- Twitter에 없는 기능 보충: 공식 UI에 빠진 기능을 추가합니다.
- UI 개선: 사용성을 높이는 인터페이스 변경을 제공합니다.
- 멀티 브라우저 지원: Chrome, Edge, Firefox, Safari 확장과 userscript 형태로 배포됩니다.
- 모바일 지원: 모바일 브라우저에서도 동작합니다.

README에는 개별 기능 목록이 없고 상세 내용은 공식 웹사이트(soitis.dev)에 안내되어 있어, 위 항목은 설명과 토픽을 바탕으로 정리했습니다.

### 사용 시나리오
- 추천 위주의 타임라인에서 벗어나 원하는 정보 중심으로 Twitter를 보고 싶을 때
- 공식 앱이나 웹에 없는 기능이 필요한 데스크톱 사용자
- 모바일 브라우저에서도 같은 개선 사항을 쓰고 싶은 사용자
- 생산성을 위해 Twitter 사용 경험을 더 단순하고 통제 가능하게 만들고 싶을 때

### 기술 스택
- 언어: JavaScript
- 형태: 브라우저 확장(Manifest 기반)과 userscript
- 대상 브라우저: Chrome, Edge, Firefox, Safari
- 구조: 페이지에 content script를 주입해 DOM과 스타일을 조정하는 방식으로 추정됩니다. README에는 세부 아키텍처나 의존성 정보가 없습니다.

### 주목 이유
- Stars는 2,707개로, 이번 주 관심이 높은 프로젝트입니다.
- X(Twitter)의 타임라인과 알고리즘 추천에 대한 사용자 불만이 커지면서, 사용자가 직접 제어할 수 있는 도구에 대한 수요가 늘고 있습니다.
- 여러 브라우저 스토어와 모바일을 아우르는 폭넓은 배포가 강점입니다.

### 실용성 평가
- 실사용성: 스토어와 releases 페이지를 통해 설치할 수 있어 바로 쓸 수 있습니다. 설치 링크와 FAQ는 공식 웹사이트에 있습니다.
- 성숙도: 여러 브라우저로 배포되고 지원 채널(GitHub Issues, 피드백 폼, 이메일)이 갖춰져 있어 비교적 성숙해 보입니다.
- 주의점: 이 레포는 지원용 레포라 소스와 기능 상세를 README만으로 확인하기 어렵습니다. 라이선스 정보가 비어 있습니다. Twitter의 DOM이나 정책이 바뀌면 동작이 깨질 수 있습니다. 아이콘은 CC 3.0 BY 출처 표기가 필요합니다.

---

## 4. [indexable-inc/blaze](https://github.com/indexable-inc/blaze)

> Incremental rust builds up to 92x faster than cargo/rustc. Backed by Y Combinator (F26).

- **Stars**: 2,564
- **Language**: Rust
- **Topics**: cargo, compiler, cranelift, developer-tools, hot-reload, incremental-compilation, jit, live-coding, rust, rust-analyzer
- **License**: Apache-2.0

### 한줄 요약
**blaze**는 `cargo` 대신 쓰는 Rust 증분 빌드 도구입니다. 상주 데몬이 프로젝트를 메모리에 컴파일된 상태로 유지해서, 수정한 함수만 다시 컴파일하고 재링크합니다.

### 주요 기능
- `cargo`와 같은 자리에서 `blaze build/check/run/test/bench` 명령을 쓰며, cargo와 rustc 없이 자체 파이프라인으로 빌드합니다.
- 데몬이 변경된 함수만 컴파일하고 자체 링커로 다시 링크합니다.
- 실행 중인 프로그램에 코드를 반영하는 live edit를 지원합니다. 파일 저장부터 반영까지 약 20 ms입니다. v1 기능이며 v2에는 아직 없습니다.
- 자체 Rust 툴체인(`blaze-2026-10-27` nightly)을 내장해 프로젝트가 지정한 툴체인과 상관없이 빌드합니다.
- macOS(Apple silicon)와 Linux용 설치 스크립트를 제공합니다.

### 사용 시나리오
- 대형 Rust 프로젝트에서 수정과 빌드를 자주 반복하는 개발 루프를 줄일 때 씁니다.
- GUI나 게임 같은 앱을 실행한 채로 코드를 고치는 라이브 코딩에 씁니다.
- 팀 단위로는 빠른 Rust CI와 원격 빌드 도입을 검토할 때 참고할 수 있습니다.

### 기술 스택
- 언어는 Rust이고 라이선스는 Apache-2.0입니다. README 끝에는 "MIT or Apache-2.0"이라고도 적혀 있어 표기가 일치하지 않습니다.
- 의존성은 rust-analyzer(분석과 MIR), Cranelift(빠른 코드 생성), LLVM/inkwell(최적화 티어), salsa(증분 엔진), object(실행 파일 입출력)입니다.
- 구조는 rust-analyzer의 MIR을 직접 컴파일하는 JIT 지향 설계이며, 함수 단위 증분 컴파일을 합니다.

### 주목 이유
- star는 2,564개이고 Y Combinator(F26) 후원을 받습니다.
- 평균 증분 빌드가 macOS arm64에서 10배, Linux aarch64에서 24배, Linux x86-64에서 11배 빨라집니다. 최대 92배라는 주장도 있습니다. 예를 들어 bun은 9.11초에서 451 ms로 줄었습니다.
- Rust 컴파일 속도에 대한 불만이 크고 AI 시대에 빠른 피드백 루프가 중요해진 흐름과 맞물려 주목받고 있습니다.

### 실용성 평가
- 한 줄 설치가 가능하고 cargo, zed, servo, bun, Codex CLI 등 실제 프로젝트로 검증했다고 밝힙니다.
- 아직 초기 단계라 README도 cargo나 CI를 최종 기준으로 쓰라고 안내합니다. `build/check/run/test/bench` 외의 cargo 명령은 지원하지 않습니다.
- 작은 프로젝트에도 메모리를 수 GB 쓰고, 자체 nightly를 125~160 MB 내려받아야 합니다.
- Windows는 설치 프로그램이 없고, 공개된 벤치마크 수치는 v1 기준이며 v2는 아직 측정되지 않았습니다.
- 개발 중 보조 도구로는 시도해 볼 만하지만, 배포 빌드에 바로 쓰기에는 이릅니다.

---

## 5. [dongdongbh/Mindwtr](https://github.com/dongdongbh/Mindwtr)

> Get tasks and ideas out of your head. A free GTD to-do app for desktop and mobile. Works offline, no account needed

- **Stars**: 2,468
- **Language**: TypeScript
- **Topics**: adhd, cross-platform, getting-things-done, gtd, gtd-applications, gtd-workflow, personal-management, productivity, second-brain, task-management, todo-app, todolist
- **License**: AGPL-3.0

### 한줄 요약
Mindwtr는 Getting Things Done(GTD) 방법론을 기반으로 한 무료 오픈소스 할 일 관리 앱입니다. 오프라인에서 동작하고 계정 없이 쓸 수 있으며, 데스크톱과 모바일을 모두 지원합니다.

### 주요 기능
- **GTD 전체 워크플로우**: Inbox 수집, 다음 행동 선택, Waiting For, Someday/Maybe, Focus 화면, 주간 리뷰 가이드까지 지원합니다.
- **선택형 동기화**: iCloud, Dropbox, 공유 폴더, WebDAV, 자체 서버 중에서 고를 수 있습니다. 로컬 우선이고 백업 내보내기도 가능합니다.
- **크로스플랫폼**: Windows, macOS, Linux, iOS, Android를 지원하고 23개 언어를 제공합니다.
- **가져오기**: Todoist, TickTick, OmniFocus 등에서 기존 작업을 가져올 수 있습니다.
- **부가 기능**: 캘린더, 반복 작업, 노트와 첨부파일, 선택형 AI 도우미(기본값 꺼짐)를 제공합니다.

### 사용 시나리오
- 머릿속의 아이디어와 할 일을 데스크톱 단축키, 폰 위젯, 공유 시트로 빠르게 Inbox에 담을 때 씁니다.
- 장소나 보유 도구(context)별로 필터링해 지금 할 수 있는 일을 고를 때 씁니다.
- 매주 가이드에 따라 프로젝트를 점검하고 대기 항목을 추적할 때 씁니다.
- 클라우드 계정 없이 개인 데이터를 직접 통제하고 싶은 사용자, 또는 ADHD 성향으로 단순한 구조가 필요한 사용자에게 맞습니다.

### 기술 스택
- 주 언어는 TypeScript입니다. 모노레포 구조(`apps/mobile`, `packages/core` 등)로, 핵심 로직과 i18n을 공유하는 것으로 보입니다.
- 모바일 앱 아이콘 경로(`apps/mobile/assets`)로 볼 때 모바일은 React Native/Expo 계열일 가능성이 높습니다. 다만 README에는 명시되어 있지 않습니다.
- 로컬 API, MCP 서버, Docker 기반 셀프 호스팅 웹 앱과 동기화 서버를 제공합니다.
- 라이선스는 AGPL-3.0입니다.

### 주목 이유
GitHub star는 2,468개, 사용자는 30,000명 이상입니다. 개인 데이터 소유권과 오프라인 우선 흐름에 대한 관심이 커지고 있고, 이 앱은 MCP 연동과 선택형 AI로 AI 에이전트 생태계와도 맞닿아 있습니다. Microsoft Store, App Store, Google Play, Flathub, F-Droid, Snap 등 배포 채널이 폭넓은 점도 눈에 띕니다. Todoist나 TickTick과 달리 오픈소스이고 완전 무료라는 점이 차별점입니다.

### 실용성 평가
- **즉시 사용 가능**: 주요 스토어와 패키지 매니저(`brew`, `winget`, `flatpak` 등)로 바로 설치할 수 있습니다.
- **성숙도**: CI, 문서, 다국어 지원, 활발한 커뮤니티(Discord)를 갖췄습니다. 다만 Windows 코드 서명 인증서는 아직 발급 대기 중입니다.
- **주의점**: 개인용 작업에 초점을 맞춘 앱이라 팀 협업 기능은 기대하기 어렵습니다. AGPL-3.0이므로 수정해서 서비스로 배포하려면 소스 공개 의무가 있습니다. README의 비교표는 프로젝트 자체 주장이므로 참고용으로만 보세요.

---
