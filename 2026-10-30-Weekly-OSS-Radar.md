# Weekly OSS Radar - 2026-10-30

> Auto-generated on 2026-10-30 05:02 KST

---

## 1. [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)

> Turn Claude Code into a full game dev studio — 49 AI agents, 72 workflow skills, and a complete coordination system mirroring real studio hierarchy.

- **Stars**: 28,999
- **Language**: Shell
- **Topics**: ai-agents, ai-assisted-development, anthropic, claude, claude-code, game-design, game-development, gamedev, godot, indie-game-dev, unity, unreal-engine
- **License**: MIT

### 한줄 요약
Claude Code 세션 하나를 49개 에이전트와 74개 스킬로 구성된 가상 게임 개발 스튜디오로 바꿔 주는 MIT 라이선스 템플릿으로, 현재 star 28,999개를 기록하고 있습니다.

### 주요 기능
- **스튜디오 계층 구조**: Director(3), Department Lead, Specialist의 3단계로 에이전트를 나눕니다. 위임과 에스컬레이션 경로, 품질 게이트를 정의합니다.
- **74개 슬래시 명령(skills)**: `/start`, `/brainstorm`, `/design-system`, `/create-stories`, `/dev-story`, `/gate-check` 등으로 기획부터 출시까지 전 단계를 다룹니다.
- **15개 Hooks와 14개 Rules**: 커밋·푸시·에셋 변경 시 자동 검증을 수행합니다. `src/gameplay/**` 같은 경로별 코딩 표준도 강제합니다.
- **엔진별 전문 에이전트**: Godot 4, Unity, Unreal Engine 5용 세트를 제공합니다.
- **`modes.rigor` 설정**: `minimal`(기본), `standard`, `full` 중에서 프로세스 강도를 한 번에 조절합니다.

### 사용 시나리오
- 1인 또는 소규모 인디 개발자가 AI와 협업하면서 설계 문서, 코드 리뷰, QA 같은 개발 규율을 유지하고 싶을 때 씁니다.
- 아이디어 단계(`/brainstorm`)에서 스프린트 계획, 스토리 구현, 릴리스 체크리스트까지 일관된 워크플로로 진행할 수 있습니다.
- 기존 프로젝트에 `/adopt`와 `/project-stage-detect`로 도입할 수도 있습니다.

### 기술 스택
- 주 언어는 Shell(bash hooks)입니다. 에이전트와 스킬은 Markdown에 YAML frontmatter를 쓴 형태입니다.
- `project.yaml` 설정은 Python 3로 읽고, `jq`를 권장합니다.
- 문서 템플릿 62종과 `studio-tests/`(스킬 린트와 행동 스펙 검증)를 포함합니다.
- Claude Code 전용 구조이며, 모델은 Director가 Opus, 일부 Specialist가 Sonnet이고 나머지는 세션 모델을 상속합니다.

### 주목 이유
- Claude Code의 subagent, skills, hooks 생태계가 커지면서 "멀티 에이전트 스튜디오" 접근이 주목받고 있습니다.
- 바이브 코딩의 구조 부재 문제를 다룹니다.
- 실측 결과도 공개했습니다. 같은 브리프로 만든 게임에서 `standard`가 문서 30개, 58분을 쓰고도 `minimal`보다 낮게 평가됐다고 합니다. 과도한 문서화를 경계하는 솔직한 접근이 신뢰를 얻고 있습니다.

### 실용성 평가
- 클론 후 `claude`를 실행하고 `/start`를 쓰면 바로 시작할 수 있어 진입 장벽이 낮습니다.
- 모든 결정을 사용자가 승인하는 협업형이라 자동 완성형 도구는 아닙니다.
- 주의점:
  - 프로젝트 루트에서 실행해야 hooks와 권한 규칙이 적용됩니다.
  - Windows 중심으로 개발됐고, 알림 hook은 다른 OS에서 동작하지 않습니다.
  - 기본값인 `minimal`로 시작해 필요할 때 `rigor`를 올리는 것이 효율적입니다.
- 가이드 문서와 테스트가 갖춰져 있어 성숙도는 높은 편입니다.

---

## 2. [mergisi/awesome-openclaw-agents](https://github.com/mergisi/awesome-openclaw-agents)

> 196 production-ready AI agent templates for OpenClaw. SOUL.md configs across 24 categories. Submit yours!

- **Stars**: 4,034
- **Language**: HTML
- **Topics**: ai-agent-templates, ai-agents, ai-automation, anthropic, automation, awesome, awesome-list, claude, community-agents, crewclaw, docker, llm, mcp, multi-agent, no-code, openclaw, productivity, soul-md, submit-your-agent, telegram-bot
- **License**: MIT

### 한줄 요약
OpenClaw 에코시스템용 AI 에이전트 템플릿 196개를 24개 카테고리로 정리한 MIT 라이선스 큐레이션 목록으로, 각 템플릿은 복사해서 바로 쓸 수 있는 `SOUL.md` 파일입니다.

### 주요 기능
- 생산성, 개발, 마케팅, 비즈니스, DevOps, 금융, 교육, 헬스케어, 법률, HR 등 24개 카테고리의 `SOUL.md` 템플릿 196개 제공
- 기계가 읽을 수 있는 `agents.json`으로 전체 에이전트와 모델 설정 제공
- `quickstart/`의 Node.js `bot.js`로 Telegram 봇 연동 및 즉시 실행
- GLM-5.1, Minimax M2.7, GPT-5.4 등의 모델 설정, Ollama Cloud 지원, 비용 최적화 가이드 포함
- MCP 서버, 통합, 보안, 튜토리얼, Memory Wiki(Karpathy 스타일 사전 컴파일 메모리), 트러블슈팅 문서 제공

### 사용 시나리오
- 코드 리뷰, PR 머지 점검, 로그 분석, 인시던트 대응 등 개발·운영 업무 자동화
- 블로그, SNS, 뉴스레터, SEO 콘텐츠 제작과 경쟁사 모니터링
- 일정 관리, 이메일 분류, 습관 추적 같은 개인 비서 용도
- `git clone`, `npm install` 후 `SOUL.md`를 복사하고 `node bot.js`를 실행하면 시작할 수 있음

### 기술 스택
- 에이전트 정의는 Markdown 기반 `SOUL.md`이고, 실행부는 Node.js 봇입니다. GitHub 언어 통계상 HTML이 주 언어로 잡힙니다.
- Docker, docker-compose, Telegram, MCP, Anthropic Claude, 멀티 에이전트 구성을 지원합니다.
- 코드 중심이 아니라 프롬프트·설정 중심의 선언적 구조입니다.

### 주목 이유
- 현재 star는 4,034개입니다.
- 노코드로 AI 에이전트를 배포하려는 흐름과 OpenClaw 생태계 성장이 맞물렸습니다.
- 최신 모델 설정(GPT-5.4, GLM-5.1 등)과 OpenClaw v2026.4.5+ 기능을 빠르게 반영하고 있습니다.
- 커뮤니티 PR 제출을 받는 awesome 리스트 형태입니다.

### 실용성 평가
템플릿은 즉시 복사해 쓸 수 있고 MIT 라이선스라 활용이 자유롭습니다. 다만 다음 점은 주의해야 합니다.
- README에 상업 서비스 CrewClaw(배포 패키지, 가격, 뉴스레터) 홍보가 많아 일부 내용은 마케팅 성격이 강합니다.
- 템플릿 품질이 고르지 않을 수 있어 검증이 필요합니다.
- 의료·법률·금융 에이전트는 전문가 판단을 대체할 수 없습니다.
- OpenClaw에 의존하므로 해당 생태계의 변화에 영향을 받습니다.

---

## 3. [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)

> Open-source AI coworkers that each get a computer of their own: a browser, files and tools, with every action decided before it happens and recorded after. Bring any AG-UI agent.

- **Stars**: 8,013
- **Language**: TypeScript
- **Topics**: ag-ui, agent-governance, ai-agents, browser-automation, copilotkit, generative-ui, mcp
- **License**: MIT

### 한줄 요약
CopilotKit/OpenBot은 각 AI 동료(Bot)에게 전용 브라우저·파일·도구를 주고, 모든 행동을 실행 전에 판단하고 실행 후에 기록하는 셀프호스팅형 오픈소스 AI 어시스턴트 템플릿입니다(MIT, ★8,013).

### 주요 기능
- **Bot별 전용 컴퓨터**: 컨테이너마다 독립된 Chromium, 로그인 세션, 워크스페이스, 셸을 제공하고, `runsc`(gVisor)도 지원합니다.
- **단일 게이트웨이 + CEL 정책**: 브라우저·파일·MCP 호출을 모두 게이트웨이가 정책으로 판단하고(deny 우선, fail-closed) 감사 로그를 남깁니다. `/admin/audit`에서 확인할 수 있습니다.
- **Take the wheel**: 로그인이나 2FA 같은 상황에서 사람이 화면을 넘겨받았다가 다시 Bot에게 돌려줄 수 있습니다.
- **AG-UI 기반 Bring your own agent**: LangGraph, Mastra, CrewAI, Pydantic AI, Google ADK 등 AG-UI 엔드포인트라면 Bot으로 붙일 수 있습니다.
- **Governed MCP, 컴포넌트 UI, Routines**: Google Drive, Notion, Parallel, Exa, Firecrawl, Composio를 연동하고, React 컴포넌트로 응답하며, 15분 단위 이상의 스케줄 작업을 실행합니다.

### 사용 시나리오
- 사내 지식 질의, 비용 청구 검토, 회의록 후속 조치 정리, 릴리스 노트 초안, 티켓 분류 같은 업무를 맡기는 데 쓸 수 있습니다. `examples/fintech/catalog/`에 예시 코워커 10종이 있습니다.
- 사내 인프라 안에서 Google, Microsoft, Okta 또는 SAML/OIDC 로그인과 감사 추적을 갖춘 에이전트 플랫폼이 필요한 조직에 맞습니다.
- 에이전트에게 실제 웹 로그인과 파일 작업을 맡기되 권한을 통제해야 하는 경우에도 적합합니다.

### 기술 스택
- TypeScript 기반이며 Bun 1.4+, React/Vite 앱(3010), Hono API 서버(3001)로 구성됩니다.
- PostgreSQL(pgvector), Drizzle ORM, Docker Compose를 쓰고, Helm 차트와 단일 이미지(`ghcr.io/copilotkit/openbot`)로 배포할 수 있습니다.
- supervisor가 사람별·Bot별 컴퓨터 컨테이너를 관리하고, 스레드와 메모리는 CopilotKit Intelligence에 저장합니다. 인증은 Better Auth를 씁니다.

### 주목 이유
AI 에이전트가 브라우저와 도구를 직접 다루는 흐름에서 거버넌스, 감사, 권한 통제가 핵심 과제로 떠올랐습니다. OpenBot은 이를 AG-UI 프로토콜 수준에서 풀어냅니다. 프레임워크에 종속되지 않고 자체 소유할 수 있다는 점도 강점입니다. Trendshift 일간 3위를 기록했고 star는 8천 개를 넘었습니다.

### 실용성 평가
- 제품이 아니라 클론해서 커스터마이징하는 **템플릿**이고, 호스팅 버전과 패키지 배포는 없습니다.
- 현재 **Beta** 단계라 변경이 잦고 버그가 있을 수 있습니다.
- CopilotKit Intelligence 프로젝트와 라이선스(무료 플랜 있음), 모델 키(OpenAI 등)가 필요합니다. 로컬 Intelligence 평가는 macOS와 Docker Desktop에서만 가능합니다.
- 기본값인 `OPENBOT_SINGLE_USER=true`는 로컬 전용입니다. 운영 환경에서는 로그인 설정과 TLS가 필수입니다.
- 브라우저 로그인 세션을 다루므로 `agent-computer`는 loopback 바인딩을 유지해야 합니다.

---

## 4. [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)

> Open-source skills for designing and reviewing software with AI agents

- **Stars**: 5,751
- **Language**: Python
- **Topics**: agent-skills, ai-agents, antigravity, claude-code, claude-code-plugin, claude-skills, codex, codex-plugin, coding-agents, context-engineering, developer-tools, gemini, llm, multi-agent, prompt-engineering, spec-driven-development
- **License**: Apache-2.0

### 한줄 요약
**Elephant-Goldfish Model(EGM)**은 컨텍스트가 풍부한 에이전트(Elephant)가 설계 스펙을 작성하고, 컨텍스트가 없는 서브에이전트(Goldfish)가 이를 검토하게 하는 AI 코딩 에이전트용 오픈소스 스킬 플러그인입니다.

### 주요 기능
- **egm-brainstorm / egm-draft**: 아이디어를 검증해 `concepts_brief.md`를 만들고, 이를 섹션별로 사용자 피드백을 받으며 `design_draft.md`로 발전시킵니다.
- **egm-review**: 새 컨텍스트의 리뷰어가 설계의 명확성, 코드와의 정합성, 구현 계획을 5단계로 검토합니다.
- **egm-resolve / egm-review-loop**: 리뷰 결과를 함께 정리하고, 지정한 리뷰어 그룹을 반복 실행합니다.
- **egm-bootstrap / egm-drift-report**: 기존 코드베이스의 문서를 생성·갱신하고, 문서와 현재 소스 간 불일치를 비교합니다.

### 사용 시나리오
웹훅 전달 기능처럼 구현 전에 설계 결정이 필요한 기능에 적합합니다. 예를 들어 전송 실패나 중복 이벤트 처리 방식을 논의하고 스펙을 작성합니다. 이후 Goldfish 리뷰로 숨은 가정과 사각지대를 점검하고, 사용자가 승인하면 구현에 들어갑니다. 작고 명확한 버그 수정에는 맞지 않습니다.

### 기술 스택
- 언어: Python (스킬은 `SKILL.md`와 프롬프트 중심)
- 지원 환경: Antigravity(agy CLI), Claude Code, Codex 플러그인. Claude Cowork와 ChatGPT Work는 별도 설정 가이드를 제공합니다.
- 구조: 리뷰마다 새 서브에이전트 컨텍스트를 요구합니다. 생성이 불가능하면 리뷰를 중단합니다.
- 라이선스: Apache-2.0

### 주목 이유
Star가 **5,751개**에 이른 Google 계열 프로젝트로, README에 따르면 수천 명의 Google 엔지니어가 사용합니다. spec-driven development, context engineering, 멀티에이전트 리뷰라는 최근 트렌드와 맞닿아 있습니다. Dave Rensin의 에세이에서 출발한 개념이라는 점도 관심을 끕니다.

### 실용성 평가
설치는 명령 두세 줄이면 되고 문서도 잘 갖춰져 있어 바로 써볼 수 있습니다. 다만 서브에이전트를 생성할 수 있는 환경이 필수입니다. 리뷰가 테스트나 사람의 판단을 대체하지 못한다고 README가 밝히고 있습니다. 또한 공식 지원 제품이 아니라는 점도 고려해야 합니다.

---

## 5. [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)

> Open-source Grok Bot alternative with a virtual machine that bots can use

- **Stars**: 7,346
- **Language**: TypeScript
- **Topics**: ai-agents, claude-code, codex, computer-use, docker, electron, expo, grok, grok-bot, grok-bot-alternative, self-hosted, typescript
- **License**: Apache-2.0

### 한줄 요약
OpenMausBot은 Claude·Codex·Grok CLI를 로컬에서 구동해, 각 봇이 고유한 성격, 모델, 클라우드 컴퓨터, 연결 앱을 갖는 "채팅 앱 형태의 AI 에이전트 팀"을 만드는 Apache-2.0 오픈소스 Grok Bot 대안입니다.

### 주요 기능
- **봇별 모델 선택**: 봇마다 Claude·Codex 모델을 지정하고 대화 중에도 바꿀 수 있습니다.
- **봇 전용 컴퓨터**: Boat 클라우드 Linux 데스크톱, 격리된 Local VM, 또는 명시적으로 허용한 내 PC(macOS, Ubuntu Xorg)를 쓸 수 있습니다.
- **승인 카드**: 셸 명령과 파일 수정 같은 위험 작업은 Permission broker를 거쳐 Allow/Deny 카드로 사용자가 결정합니다.
- **앱 연동과 자동화**: Composio를 통해 500개 이상의 앱(Gmail, Slack, GitHub 등)을 연결하고, 스케줄과 웹훅 트리거를 지원합니다.
- **팀 공유와 확장**: Markdown 한 파일로 팀을 설치하고, MCP 서버와 headless CLI를 제공하며, 음성(ElevenLabs, Fish Audio, Grok)으로 대화할 수 있습니다.

### 사용 시나리오
- 업무, 개인, 프로젝트별 채널에 전담 봇을 두고 메일 요약이나 PR 정리를 맡깁니다.
- "평일 9시에 받은편지함 요약" 같은 반복 작업을 트리거로 자동화합니다.
- VPS에서 `npx openmausbot serve`로 상시 서버를 돌리고, 휴대폰에서 페어링해 원격으로 지시합니다.
- CI에서 `openmausbot run`으로 에이전트 작업을 실행하고 결과물을 export합니다.

### 기술 스택
- **언어와 프론트엔드**: TypeScript(strict), React 19, Vite, Tailwind CSS
- **데스크톱**: Electron(macOS, Windows, Ubuntu 24.04), Node 24+, pnpm
- **구조**: App과 Harness 서버(127.0.0.1:8799)로 나뉩니다. App은 HTTP 명령을 보내고 SSE 이벤트 스트림 하나로 상태를 갱신합니다. Harness는 provider별 Driver(stream-JSON, JSON-RPC, ACP)를 하나의 이벤트 스트림으로 정규화합니다.
- **외부 연동**: Composio, Boat, Cua Driver 0.19.3
- **저장소**: 데이터는 `~/.openmausbot`에 저장합니다.

### 주목 이유
Grok Bot, Meta Muse, OpenAI dots, Cue by Manus 등 폐쇄형 개인 에이전트 제품이 2026년에 잇따라 나오면서 오픈소스 대안 수요가 커졌습니다. 이 프로젝트는 기존 구독과 로그인을 그대로 쓰는 BYO-agent와 로컬 우선 방식으로 이 수요를 겨냥합니다. 현재 star는 7,346개입니다. 다만 README는 가상 토큰과 무관하다고 경고하고 있어, 인기에 편승한 사칭 코인도 있는 것으로 보입니다.

### 실용성 평가
macOS, Windows, Ubuntu용 빌드가 배포되어 바로 설치할 수 있고, 로컬 채팅은 별도 키 없이 동작합니다. 다만 README가 "Early but real"이라고 밝히듯 초기 단계입니다. Ubuntu는 베타이고, Wayland에서는 로컬 PC 제어가 비활성화되어 있습니다. 음성 통화는 macOS 전용이며, Windows 설치 파일은 코드 서명이 없습니다. Boat 클라우드 컴퓨터는 체험 이후 유료입니다. API 키가 `config.json`에 평문으로 저장되므로 보안 관리에 주의해야 합니다. `enterprise/` 폴더는 별도 라이선스입니다.

---
