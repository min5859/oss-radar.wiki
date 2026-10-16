# Weekly OSS Radar - 2026-10-17

> Auto-generated on 2026-10-17 05:02 KST

---

## 1. [microsoft/autogen](https://github.com/microsoft/autogen)

> A programming framework for agentic AI

- **Stars**: 61,443
- **Language**: Python
- **Topics**: agentic, agentic-agi, agents, ai, autogen, autogen-ecosystem, chatgpt, framework, llm-agent, llm-framework
- **License**: CC-BY-4.0

### 한줄 요약
microsoft/autogen은 자율적으로 동작하거나 사람과 협업하는 멀티 에이전트 AI 애플리케이션을 만들기 위한 Python 프레임워크입니다. 현재는 Microsoft가 **아카이브**했고 더 이상 유지보수하지 않습니다.

### 주요 기능
- **계층형 API**: Core API(메시지 전달, 이벤트 기반 에이전트, 로컬·분산 런타임), AgentChat API(빠른 프로토타이핑), Extensions API(LLM 클라이언트와 코드 실행 확장)로 구성됩니다.
- **MCP 연동**: `McpWorkbench`로 Playwright 같은 MCP 서버를 에이전트의 도구로 연결할 수 있습니다.
- **멀티 에이전트 오케스트레이션**: `AgentTool`로 전문가 에이전트를 도구처럼 호출하고, 2자 대화와 그룹 채팅 패턴도 지원합니다.
- **AutoGen Studio**: 코드 없이 워크플로를 만드는 노코드 GUI입니다.
- **AutoGen Bench와 Magentic-One**: 에이전트 성능 벤치마크 도구와, 웹 브라우징·코드 실행·파일 처리를 하는 멀티 에이전트 팀입니다.

### 사용 시나리오
- LLM 에이전트 간 협업 구조를 연구하거나 실험할 때
- 웹 브라우징 에이전트나 전문가 에이전트 팀을 프로토타이핑할 때
- 기존 AutoGen v0.2 코드를 유지하거나 Microsoft Agent Framework로 이전할 때

### 기술 스택
Python 3.10 이상이 필요하고, .NET 버전도 함께 제공됩니다(Python과 .NET 간 상호운용 지원). `autogen-core`, `autogen-agentchat`, `autogen-ext[openai]`, `autogenstudio` 패키지로 배포됩니다. 아키텍처는 이벤트 기반의 비동기(asyncio) 메시지 패싱 구조입니다. 코드는 MIT, 문서는 CC-BY-4.0 라이선스입니다.

### 주목 이유
Star가 **61,443개**로, 멀티 에이전트 프레임워크 분야를 개척한 프로젝트입니다. 이번 주 주목받는 이유는 프로젝트가 아카이브되면서 후속작인 **Microsoft Agent Framework 1.0**(안정 API, 장기 지원, A2A·MCP 상호운용)으로 전환되는 흐름이 나타났기 때문으로 보입니다. 이는 README 내용에서 추정한 것입니다.

### 실용성 평가
- **신규 프로젝트에는 비권장**: 버그 수정과 보안 패치가 모두 중단되어 취약점이 방치될 수 있습니다.
- Microsoft도 연구·실험용이며 프로덕션 사용을 권장하지 않는다고 명시했습니다.
- AutoGen Studio는 프로덕션용이 아니라 프로토타입 용도입니다.
- 새로 시작한다면 Microsoft Agent Framework를 쓰고, 기존 사용자는 마이그레이션 가이드를 따르는 편이 안전합니다.
- 학습·참고용으로는 여전히 가치가 있습니다.

---

## 2. [hmjz100/LinkSwift](https://github.com/hmjz100/LinkSwift)

> 一个基于 JavaScript 的网盘文件下载地址获取工具。基于【网盘直链下载助手】修改 ，支持 百度网盘 / 阿里云盘 / 中国移动云盘 / 天翼云盘 / 迅雷云盘 / 夸克网盘 / UC网盘 / 123云盘 八大网盘

- **Stars**: 23,592
- **Language**: JavaScript
- **Topics**: 123pan, aliyun-drive, aliyunpan, aria2, baidu, baidu-netdisk, baidunetdisk, baidupan, baiduyun, guangya-netdisk, motrix, quark-netdisk, tampermonkey, tampermonkey-script, tampermonkey-userscript, tianyi-netdisk, uc-netdisk, userscript, xunlei-netdisk, yidong-netdisk
- **License**: AGPL-3.0

### 한줄 요약
LinkSwift는 Tampermonkey 사용자 스크립트(JavaScript)로, 중국 주요 클라우드 드라이브 9곳(百度网盘, 阿里云盘, 中国移动云盘, 天翼云盘, 迅雷云盘, 光鸭云盘, 夸克网盘, UC网盘, 123云盘)의 파일 다운로드 직링크를 얻게 해 주는 도구입니다. 원작 「网盘直链下载助手」를 수정해 만들었습니다.

### 주요 기능
- 각 클라우드 드라이브 웹 페이지에서 파일 직링크를 가져옵니다. 폴더 선택 다운로드도 지원합니다.
- Aria2, Motrix, IDM, AB Download Manager, 比特彗星 등 다운로더로 바로 보내고, Aria2·cURL 명령어를 복사할 수 있습니다.
- 다중 블록·멀티스레드 "향상 다운로드"와 진행 바를 제공합니다.
- 드라이브별 UI 테마 변경과 광고·불필요 요소 제거(페이지 정리)를 지원하고, 다크 모드도 지원합니다.
- 여러 서비스 설정을 추가, 삭제, 전환할 수 있습니다.

### 사용 시나리오
공식 클라이언트를 설치하기 어렵거나 불편한 환경(Linux, Android 등)에서 웹 브라우저로 대용량 파일을 받을 때 씁니다. Aria2나 IDM 같은 전용 다운로더로 일괄 다운로드하거나 NAS와 서버에서 명령어로 내려받는 경우에도 쓸 수 있습니다.

### 기술 스택
- 언어: 순수 JavaScript 기반 userscript이며, 실행 환경은 Tampermonkey(Chrome ≥76, Edge ≥88)입니다.
- 의존성: SweetAlert2, Font Awesome 등 UI 라이브러리를 사용하고, 최근에는 eslint로 코드를 검사합니다.
- 구조: 각 드라이브가 공개한 API를 호출해 링크를 얻습니다. 실행 시점은 document-start이고, 정식판(main)과 카나리아판(dev) 브랜치를 분리해 운영합니다.
- 라이선스는 AGPL-3.0입니다.

### 주목 이유
Star가 23,592개이고 Trendshift에도 올라 있습니다. 2026년 9월 9일 테스트판 v1.1.4에서 光鸭云盘 지원, 123云盘 대응, 요청 헤더 표준화 등이 추가되어 활발히 유지보수되고 있음을 보여 줍니다. 클라우드 드라이브의 다운로드 제한 때문에 직링크 도구를 찾는 수요가 계속 크다는 흐름도 반영합니다.

### 실용성 평가
정식판 v1.1.3과 테스트판 v1.1.4가 있어 바로 설치해 쓸 수 있고 업데이트도 빠릅니다. 다만 몇 가지를 조심해야 합니다.
- 각 서비스의 API나 페이지 구조가 바뀌면 스크립트가 자주 고장 납니다.
- 개발자는 속도 제한을 해제하는 도구가 아니라고 밝히고 있습니다.
- 비공식 경로(예: GreasyFork)로 받은 사본은 책임지지 않는다고 명시합니다.
- 서비스 약관과 저작권 문제는 사용자가 직접 판단해야 합니다.
- 주 사용자와 문서가 중국어권 중심이라 해외 사용자는 언어 장벽이 있을 수 있습니다.

---

## 3. [android/skills](https://github.com/android/skills)

- **Stars**: 7,998
- **Language**: Kotlin
- **Topics**: skills
- **License**: Apache-2.0

### 한줄 요약
`android/skills`는 Android 개발의 모범 사례를 AI 에이전트가 따르도록, [developer.android.com](https://developer.android.com) 가이드를 모듈형 `SKILL.md` 지침으로 정리한 Google 공식 저장소입니다.

### 주요 기능
- **AI 최적화 모듈형 지침**: 오픈 표준 [agent skills](https://agentskills.io/home) 형식(`SKILL.md`)으로 작업 명세를 제공해 LLM을 특정 도메인에 grounding합니다.
- **Android CLI 설치/업데이트**: `android skills add r8-analyzer --project=.`, `android skills add --all`, `android skills update --all` 명령을 지원합니다.
- **멀티 에이전트 지원**: 감지된 모든 agent 디렉터리에 설치할 수 있습니다. 에이전트가 없으면 Gemini와 Antigravity용 경로(`~/.gemini/antigravity/skills`)에 설치합니다.
- **플러그인 배포**: Claude Code(`/plugin install android-skills`)와 Codex(`codex plugin add`) 마켓플레이스를 지원합니다.
- **자동 활성화**: "앱 UI를 edge-to-edge로 만들어줘" 같은 요청에 맞는 skill을 에이전트가 자동으로 찾아 사용합니다.

### 사용 시나리오
- R8 분석, Wear Compose M3 적용 같은 특정 작업을 에이전트에게 맡길 때 공식 가이드를 따르게 하고 싶은 경우
- 팀 프로젝트에 `--project` 옵션으로 skill을 포함해 모든 구성원이 같은 AI 작업 품질을 얻도록 하는 경우
- Android Studio의 Gemini나 Claude Code, Codex를 함께 쓰는 환경에서 지침을 통일하는 경우

### 기술 스택
- 저장소 언어는 Kotlin으로 표시되지만, 실제 핵심은 Markdown 기반 `SKILL.md`와 리소스입니다.
- 배포는 Android CLI와 에이전트 플러그인 마켓플레이스로 이뤄집니다.
- 라이선스는 Apache-2.0입니다.
- Compose 기초처럼 LLM이 이미 잘하는 영역은 제외합니다. 평가(eval)에서 LLM 성능이 낮게 나온 워크플로에 집중하는 것이 설계상 특징입니다.

### 주목 이유
Stars가 7,998개로 빠르게 늘고 있습니다. Agent Skills 표준이 Claude Code, Codex, Gemini 등으로 확산되는 시점에 플랫폼 소유자인 Google이 공식 skill을 내놓았다는 점이 크게 작용했습니다. "AI 코딩 에이전트에 공식 도메인 지식을 주입한다"는 흐름을 보여주는 사례입니다.

### 실용성 평가
- Android CLI가 있으면 바로 설치해 쓸 수 있고, 여러 에이전트와 호환됩니다.
- 공식 문서와 연계되어 신뢰도가 높습니다.
- 외부 기여(PR)는 받지 않고 이슈 제안만 가능합니다. 커뮤니티 확장성은 제한적입니다.
- skill 종류가 아직 한정적일 수 있습니다.
- README가 직접 경고하듯 AI 결과물은 반드시 검증해야 합니다.

---

## 4. [txn2/kubefwd](https://github.com/txn2/kubefwd)

> Bulk port forwarding Kubernetes services for local development.

- **Stars**: 4,178
- **Language**: Go
- **Topics**: api-rest, developer-tools, devops, devops-tools, devtools, k8s, kubefwd, kubernetes, kubernetes-clusters, kubernetes-namespace, mcp-server, networking, port-forward, port-forwarding, proxy
- **License**: Apache-2.0

### 한줄 요약
**kubefwd**는 Kubernetes 네임스페이스의 모든 서비스를 서비스별 고유 loopback IP(127.x.x.x)로 로컬에 한 번에 포트 포워딩하고, 서비스 이름으로 접근할 수 있게 해주는 Go 기반 CLI 도구입니다. 현재 Star는 4,178개입니다.

### 주요 기능
- **Bulk Forwarding**: 명령어 한 번으로 네임스페이스 내 전체 서비스를 포워딩하고, 여러 네임스페이스와 label selector(`-l app=api`)도 지원합니다.
- **서비스별 고유 IP**: 서비스마다 별도의 127.x.x.x 주소를 할당해 포트 충돌을 없앱니다.
- **자동 이름 해석 및 재연결**: `/etc/hosts`를 자동 갱신해 `db:5432`처럼 클러스터 내부와 같은 이름으로 접속합니다. Pod가 재시작되거나 연결이 끊기면 자동으로 다시 연결합니다.
- **인터랙티브 TUI**: 실시간 트래픽(bytes in/out, HTTP 활동)과 Pod 로그 스트리밍을 볼 수 있습니다.
- **REST API 및 MCP 지원**: HTTP 엔드포인트로 제어할 수 있고, Claude Code, Cursor 같은 AI 어시스턴트와도 연동됩니다.

### 사용 시나리오
- 로컬에서 새 API를 개발하면서 개발 클러스터의 DB, 인증 서비스, Redis에 기존 연결 문자열 그대로 접속할 때 씁니다.
- Docker Compose나 환경별 설정 없이 `http://api-gateway:8080` 같은 주소를 로컬에서도 그대로 사용할 때 씁니다.
- 여러 서비스를 동시에 디버깅하거나 트래픽을 모니터링할 때 씁니다.
- AI 에이전트가 MCP를 통해 포워딩을 제어하는 자동화 워크플로에 활용할 수 있습니다.

### 기술 스택
- 언어는 **Go**이고 라이선스는 Apache-2.0입니다.
- Kubernetes API를 통해 포트 포워딩을 수행하고, `/etc/hosts`와 네트워크 인터페이스(loopback alias)를 조작합니다.
- Homebrew, winget, scoop, deb/rpm, Docker 등 다양한 배포 방식을 지원합니다.
- OpenSSF Scorecard와 Best Practices, SLSA 3, Codecov 배지가 있어 공급망 보안과 품질 관리에 신경 쓴 프로젝트입니다. CNCF Landscape에도 등재되어 있습니다.

### 주목 이유
Kubernetes 기반 로컬 개발 경험(DX)에 대한 수요가 계속 커지고 있습니다. 여기에 TUI, REST API, **MCP 서버** 지원이 더해져 AI 에이전트 시대의 개발자 도구라는 흐름과 맞닿아 있습니다. `kubectl port-forward`의 한계(서비스 하나씩, 이름 해석 불가, 재연결 없음)를 해소하고, Telepresence나 mirrord의 가벼운 대안으로 주목받고 있습니다.

### 실용성 평가
- 설치 후 `sudo -E kubefwd svc -n <ns> --tui` 한 줄이면 바로 쓸 수 있어 진입 장벽이 낮고, 배포 채널도 성숙했습니다.
- 주의점: `/etc/hosts`와 네트워크 인터페이스를 수정하므로 root/sudo 권한이 필요하고, 보안 정책이 엄격한 환경에서는 제약이 있을 수 있습니다.
- 클러스터 → 로컬 방향의 접근만 지원하는 것으로 보입니다. 로컬 서비스를 클러스터로 가로채는 intercept 기능은 README에 언급이 없습니다.
- 외부 기능 개발은 메인테이너로 제한되고, 기여는 버그 수정, 테스트, 문서만 받습니다.
- 개발 환경용으로는 즉시 사용할 만하며, 프로덕션 클러스터에는 신중하게 사용해야 합니다.

---

## 5. [code-yeongyu/lazycodex](https://github.com/code-yeongyu/lazycodex)

> The one and only agent harness for complex codebases. Project memory, planning, execution, and verified completion inside Codex.

- **Stars**: 3,783
- **Language**: TypeScript
- **Topics**: ai, ai-agents, claude, claude-code, cli, codex, developer-tools, lazy, lazycodex, oh-my-openagent, omo, openai, orchestration, typescript
- **License**: MIT

### 한줄 요약
**LazyCodex**는 OmO(oh-my-openagent) 에이전트 하네스를 OpenAI Codex용으로 패키징해, 프로젝트 메모리·계획·실행·검증 완료까지 한 번에 제공하는 TypeScript 기반 배포판입니다(Stars 3,783, MIT).

### 주요 기능
- **`$init-deep`**: 복잡한 디렉터리를 점수화해 계층형 `AGENTS.md` 프로젝트 메모리를 생성합니다.
- **`$ulw-plan` / `$start-work`**: Prometheus 플래너가 `plans/<slug>.md`에 계획을 작성하고(코드는 수정하지 않음), 체크박스가 모두 끝날 때까지 실행합니다.
- **`$ulw-loop`**: Oracle이 검증할 때까지 반복하는 루프입니다(ultrawork 모드 최대 500회, 일반 모드 100회).
- **멀티 에이전트·모델 라우팅**: `explorer`, `librarian`, `momus`, `metis` 등의 역할을 두고 작업 난이도에 따라 `gpt-5.4-mini`, `gpt-5.5 xhigh` 등을 자동 선택합니다.
- **스킬·훅**: `review-work`, `remove-ai-slops`, LSP, AST-grep, `comment-checker` 등을 제공합니다.

### 사용 시나리오
대규모 모노레포에서 AI가 맥락을 놓치는 문제를 `$init-deep`으로 완화할 수 있습니다. 큰 기능은 `$ulw-plan`으로 설계하고 `$start-work`로 실행합니다. 증거 기반 완료 검증이 필요한 장시간 작업에는 `$ulw-loop`가 맞습니다.

### 기술 스택
- TypeScript 기반이며, 핵심 엔진인 oh-my-openagent를 `src/` 서브모듈로 포함하는 얇은 배포 계층입니다.
- 설치는 `npx lazycodex-ai install`이고, Codex 마켓플레이스 플러그인으로도 설치할 수 있습니다(실험적).
- 웹사이트(`packages/web`)는 Next.js 15, Tailwind v4, Cloudflare Workers(opennextjs-cloudflare)로 구성됩니다.
- 에이전트 역할은 `~/.codex/agents/`에 설치되며, Codex의 `spawn_agent`와 `multi_agent_v2`를 활용합니다.

### 주목 이유
OmO가 60K Stars를 달성하면서 그 품질 기준을 Codex에서도 쓰려는 수요가 커졌습니다. LazyVim처럼 "설정 부담 없는 배포판" 콘셉트가 맞물렸고, 에이전트 하네스와 멀티 모델 라우팅이 최근 트렌드와도 맞습니다. 쿼터 절약형 라우팅도 관심을 받는 요인입니다.

### 실용성 평가
`npx` 한 줄로 설치할 수 있고 `doctor` 진단 명령도 있어 진입 장벽은 낮습니다. 다만 다음 점은 주의해야 합니다.
- 마켓플레이스 설치는 아직 실험적이며, 업그레이드 때마다 훅을 재승인해야 합니다.
- `--codex-autonomous` 옵션은 권한 설정에 영향을 주므로 신중히 써야 합니다.
- 루프와 멀티 에이전트 특성상 토큰 소모가 클 수 있습니다("token burner"라는 표현이 README에도 나옵니다).
- OmO 서브모듈에 의존하고, 모델 라우팅은 OpenAI 모델 가용성에 좌우됩니다.

---
