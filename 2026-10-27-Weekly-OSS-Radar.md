# Weekly OSS Radar - 2026-10-27

> Auto-generated on 2026-10-27 05:02 KST

---

## 1. [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app)

> 📨 The ultimate agentic social media scheduling tool 🤖

- **Stars**: 38,313
- **Language**: TypeScript
- **Topics**: nextjs, open-source, open-source-social-media-scheduling-tool, oss, postiz-cloud, postiz-hosted, redis, scheduling-tool, social-media-scheduling-tool, typescript
- **License**: AGPL-3.0

### 한줄 요약
**Postiz**는 여러 소셜 미디어 게시물을 예약·자동화·분석하고 AI 에이전트와 연동할 수 있는 오픈소스 소셜 미디어 관리 플랫폼입니다. 클라우드형(SaaS)과 셀프호스팅형을 모두 제공합니다.

### 주요 기능
- Instagram, YouTube, LinkedIn, Reddit, TikTok, Facebook, Pinterest, Threads, X, Slack, Discord, Mastodon, Bluesky 등 다수 채널에 게시물 예약 발행
- 분석(Analytics), 캘린더 뷰, 크로스 포스팅, 반복 게시, RSS 자동 게시 지원
- AI Copilot, AI 이미지·영상 생성, AI 영상 클리핑, Smart Agent 등 AI 기능
- 팀원 초대, 댓글, 게시물 교환·구매 등 협업 기능
- Public API, Webhook, Node.js SDK, n8n·Make.com·Zapier 연동, MCP 서버와 CLI 제공

### 사용 시나리오
마케팅팀이나 1인 크리에이터가 여러 SNS의 콘텐츠를 한곳에서 일정 관리하고 성과를 측정할 때 쓸 수 있습니다. Claude, ChatGPT, Codex, Cursor 같은 AI 에이전트가 MCP·CLI로 게시를 자동화하는 워크플로에도 적합합니다. 데이터 주권이 중요한 기업은 자체 서버에 배포해 쓸 수 있습니다.

### 기술 스택
- 언어: TypeScript
- 구조: pnpm workspaces 기반 모노레포
- 프론트엔드: Next.js(React), 백엔드: NestJS
- DB: Prisma(기본 PostgreSQL), Redis
- 워크플로 엔진: Temporal
- 이메일 알림: Resend
- 라이선스: AGPL-3.0

### 주목 이유
Star가 **38,313개**에 달하고, README에 따르면 다운로드 수는 7M 이상입니다. AI 에이전트 시대에 맞춰 MCP, CLI, 각종 에이전트 커넥터를 전면에 내세우는 "agentic" 소셜 스케줄링 도구라는 점이 최근 트렌드와 맞물려 주목받는 것으로 보입니다. 기능을 제한하지 않는 오픈소스 전략과 Buffer·Hootsuite 같은 상용 도구의 대안이라는 포지셔닝도 관심을 끕니다.

### 실용성 평가
Postiz Cloud는 가입만 하면 바로 쓸 수 있어 즉시 도입이 가능합니다. 셀프호스팅은 기능과 채널, 게시물, 팀원 수에 제한이 없습니다. 다만 Postgres, Redis, Temporal, 스토리지 등 인프라를 직접 운영해야 하고, 플랫폼별 개발자 앱을 직접 만들어 승인받아야 합니다. Meta, YouTube, TikTok은 승인에 수 주가 걸릴 수 있습니다. AI 기능은 자체 API 키가 필요하고, AGPL-3.0이라 수정본을 서비스로 제공할 때 소스 공개 의무가 생기는 점에 유의해야 합니다. 프로젝트가 활발하고 성숙도는 높은 편입니다.

---

## 2. [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design)

> Huashu Design 3.0 · 在 agent 里打一句话，拿回能交付的设计：网页 / App 原型 / 可编辑 PPTX / 动画 / 信息图 · 六个候选挑三个方向 · 84 种带样张的风格库 · 越用越懂你的外观账本与设计体检 · HTML-native design skill for Claude Code, Codex, Cursor & any agent

- **Stars**: 26,663
- **Language**: HTML
- **Topics**: agent-skills, ai-design, claude-code, claude-skills, codex, cursor, design, html, pptx, prototype
- **License**: MIT

### 한줄 요약
Huashu Design 3.0은 Claude Code, Codex, Cursor 같은 agent에 한 문장만 입력하면 웹페이지, App 프로토타입, 편집 가능한 PPTX, 애니메이션, 인포그래픽을 만들어 주는 HTML 기반 design skill입니다(MIT, 26,663 star).

### 주요 기능
- **디자인 방향 자문**: 최고 디자이너, 동일 매체의 수상작 참조, 초 단위 룰렛의 세 가지 논리로 후보 6개를 뽑습니다. 이를 썸네일 한 장으로 보여 주고, 그중 3개를 실제 시안으로 만듭니다.
- **84종 스타일 라이브러리**: 웹 20, PPT 20, 인포그래픽 20, App 12, 중화·동아시아 12종이며 모두 순수 HTML/CSS 샘플이 있습니다.
- **다양한 산출물**: 클릭 가능한 iPhone bezel App 프로토타입, `html2pptx.js`로 만든 편집 가능한 PPTX, MP4/GIF/60fps 애니메이션, PDF/PNG/SVG 인포그래픽을 만듭니다.
- **외관 장부와 설계 점검**: `design_lint.py`가 깨진 이미지, 작은 글자, 대비 부족 같은 사실만 검사합니다. 장부는 프로젝트끼리 비슷해지는 것을 막습니다.
- **브랜드 자산 프로토콜**: 질문, 검색, 다운로드, 색상값 추출, `brand-spec.md` 고정의 5단계로 진행합니다.

### 사용 시나리오
제품 발표 영상, 강연용 PPT, 앱 아이디어 프로토타입, 전시 웹사이트를 짧은 시간에 만들 때 쓸 수 있습니다. 3~30분이면 되고, Figma나 AE 없이 대화만으로 진행합니다. 5개 항목으로 평가하는 디자인 리뷰도 지원합니다.

### 기술 스택
- 주 언어는 HTML이고 JS(Node), Python 스크립트, React JSX 컴포넌트(`animations.jsx`, `ios_frame.jsx`)를 함께 씁니다.
- 렌더링과 검증에는 Playwright, ffmpeg를 사용합니다.
- 핵심 파이프라인은 100% 로컬에서 실행되며 telemetry가 없습니다. 클라우드 기능(TTS, AI 영상 리뷰)은 `scripts/cloud/`에 분리돼 있습니다.
- 개인 기록은 `~/.huashu-design/`에만 저장합니다.
- 설치는 `npx skills add alchaincyf/huashu-design`입니다.

### 주목 이유
v3.0이 막 출시됐고, 2026-05-14에 MIT로 전환해 상업적 이용 제약이 없어졌습니다. 개발자 "花叔"의 영향력과 맞물려 skill 생태계(skills.sh)와 agent 기반 디자인 트렌드를 타고 빠르게 star가 늘었습니다. 한국어를 포함한 커뮤니티 번역판도 있습니다.

### 실용성 평가
설치가 간단하고 결과물이 풍부해서 바로 써 볼 만합니다. 다만 몇 가지 주의할 점이 있습니다.
- `skills` CLI 1.5.15 이하에서는 하위 디렉터리가 누락되는 버그가 있어 1.5.19 이상이 필요합니다.
- Figma 레이어 편집은 지원하지 않습니다.
- 3D나 물리 기반 복잡한 애니메이션은 한계가 있습니다.
- 브랜드 자산이 없으면 품질이 60~65점 수준으로 떨어집니다.
- 작가 스스로 "80점짜리 skill"이라고 표현합니다.
- README와 문서가 중국어 중심이라 진입 장벽이 있을 수 있습니다.

---

## 3. [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev)

> Paradev (formerly Superset) is an agentic IDE to orchestrate 100+ coding agents in parallel. Run any agent with your own subscription.

- **Stars**: 15,583
- **Language**: TypeScript
- **Topics**: ade, agent, agent-orchestration, ai-agents, ai-coding, claude-code, cli, codex, coding-agents, cursor-agent, developer-tools, devtools, ide, macos, opencode, orchestration, parallel-agents, terminal, worktrees, yc-backed
- **License**: NOASSERTION

### 한줄 요약
Paradev(구 Superset)는 Claude Code, Codex, Cursor Agent 같은 CLI 코딩 에이전트 100개 이상을 Git worktree 기반으로 병렬 실행하고, 터미널·diff 리뷰·브라우저 미리보기를 한 화면에서 관리하는 에이전트 IDE(ADE)입니다.

### 주요 기능
- **병렬 워크스페이스**: 작업마다 독립된 Git worktree, 브랜치, 터미널을 할당합니다. 같은 문제를 두 가지 방식으로 시도해 더 나은 결과를 고를 수도 있습니다.
- **리뷰 도구**: 내장 diff 뷰어와 PR 코멘트 기능이 있습니다. diff 라인을 골라 에이전트에 바로 피드백할 수 있고, 인앱 브라우저의 Design 모드로 UI 요소를 선택해 수정을 요청할 수도 있습니다.
- **에이전트 모니터링**: 사이드바에서 작업 상태를 확인하고, 완료 알림음과 독 배지로 주의가 필요한 에이전트를 알려줍니다.
- **원격·자동화**: Remote Access, 스케줄/이벤트 기반 Automations(PR 리뷰, Sentry 이슈 분류 등), iPhone/iPad 앱(Pro, iOS 26 이상)을 지원합니다.
- **확장 인터페이스**: CLI(`superset` 바이너리), TypeScript SDK(`@superset_sh/sdk`), MCP 서버를 제공해 에이전트가 직접 워크스페이스를 제어할 수 있습니다.

### 사용 시나리오
기능 개발, 버그 수정, 리팩터링을 여러 에이전트에 동시에 맡기고 결과를 비교해 병합할 때 씁니다. Slack 메시지나 Linear 이슈에서 워크스페이스를 자동 생성하거나, 매주 changelog 초안을 스케줄로 작성하는 팀 워크플로에도 적합합니다.

### 기술 스택
- TypeScript 모노레포: Bun, Turborepo, Vite, Biome
- 데스크톱 앱: Electron + React + Tailwind
- 백엔드: Drizzle ORM, Neon(Postgres), tRPC
- 로컬 개발은 Docker 기반 Postgres, neon-proxy, Redis로 구성합니다.
- 에이전트를 직접 호스팅하지 않고, 사용자가 가진 CLI 에이전트 구독을 그대로 사용합니다.

### 주목 이유
Star 15,583개로, 단일 에이전트에서 여러 에이전트를 병렬 오케스트레이션하는 방향으로 AI 코딩 트렌드가 옮겨가는 흐름을 보여줍니다. YC 투자를 받았고, 이름이 Superset에서 Paradev로 바뀌었으며, 지원 에이전트가 20종 이상으로 넓습니다. 모바일, MCP, SDK까지 갖춘 점도 주목받는 이유입니다.

### 실용성 평가
macOS(Apple Silicon/Intel)가 주력 타깃이라 바로 쓸 수 있습니다. Linux는 AppImage로 실험적 지원이고 Windows는 미지원입니다. 데스크톱 앱은 영구 무료이지만, 모바일과 클라우드 워크스페이스는 Pro 유료 기능입니다. 라이선스는 Elastic License 2.0이어서 자체 호스팅과 수정은 가능하지만, 이를 서비스로 재판매하는 것은 금지됩니다(GitHub상 NOASSERTION 표기). worktree는 파일만 분리할 뿐 프로세스 샌드박스나 머지 충돌 방지는 하지 않으므로 주의해야 합니다. 변경이 매우 빠르게 배포되어 문서와 기능이 어긋날 수 있습니다.

---

## 4. [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector)

> Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, security risks, prompt injection, data exfiltration, and supply-chain risks in Claude Code, Codex, and MCP skills before you install them.

- **Stars**: 22,018
- **Language**: Python
- **Topics**: agent-security, agent-skills, agentic-ai, ai-security, claude-code, mcp, prompt-injection, security-scanner, security-tools, security-workflow, supply-chain-security
- **License**: Apache-2.0

### 한줄 요약
NVIDIA/SkillSpector는 Claude Code, Codex, MCP 등 AI 에이전트 스킬을 설치하기 전에 취약점, 악성 패턴, 프롬프트 인젝션, 데이터 유출, 공급망 위험을 검사하는 Python 기반 보안 스캐너입니다.

### 주요 기능
- **71개 취약점 패턴, 17개 카테고리**: 프롬프트 인젝션, 데이터 유출, 권한 상승, 공급망, MCP Tool Poisoning, YARA 시그니처, AST 및 taint tracking 등을 탐지합니다.
- **2단계 분석**: 빠른 정적 분석과, 선택적으로 쓰는 LLM 의미 분석(`--no-llm`으로 생략 가능)으로 구성됩니다.
- **다양한 입력·출력**: Git 저장소, URL, zip, 디렉터리, 단일 파일을 스캔하고 Terminal, JSON, Markdown, SARIF로 출력합니다.
- **위험 점수화**: 0~100점 점수에 따라 SAFE, CAUTION, DO NOT INSTALL 권고를 냅니다. 또한 baseline 파일로 오탐을 억제합니다.
- **MCP 서버 모드**: `scan_skill` 도구로 에이전트가 설치 전에 스캔 결과를 확인하도록 게이팅할 수 있습니다.

### 사용 시나리오
- 외부 스킬이나 MCP 서버를 설치하기 전 안전성 검증
- CI/CD에서 SARIF 리포트를 생성해 스킬 배포를 차단하는 게이트로 활용
- 수천 개 스킬을 병렬로 점검하는 배치 스캔(`contrib/batch_scan`)과 MCP Registry 스냅샷 비교

### 기술 스택
Python 3.12+ 기반이며 Apache-2.0 라이선스입니다. LangChain의 structured output을 사용하고, OSV.dev으로 CVE를 실시간 조회하며 오프라인 폴백도 지원합니다. LLM 공급자는 OpenAI, Anthropic, Bedrock, Gemini, Ollama, Azure 등 다양하고 기본값은 `nv_build`입니다. `uv`/`pip`와 Docker로 설치할 수 있고, FastMCP로 stdio 및 HTTP 전송을 지원합니다.

### 주목 이유
README에 따르면 분석한 31,132개 스킬 중 **26.1%에 취약점**이 있고 **5.2%는 악성 의도**가 의심됩니다. 에이전트 스킬과 MCP 생태계가 커지면서 공급망 보안이 쟁점이 되었고, NVIDIA가 Verified Skills 파이프라인의 일부로 공개했다는 점이 더해져 **22,018 star**를 얻었습니다.

### 실용성 평가
`skillspector scan ./my-skill/ --no-llm` 한 줄로 바로 써 볼 수 있고, Docker와 SARIF 연동으로 도입 장벽이 낮습니다. 다만 다음 사항에 주의해야 합니다.
- LLM 분석은 API 키가 필요하고 결과가 실행마다 달라질 수 있습니다.
- MCP HTTP 전송은 인증이 없어 loopback 바인딩만 허용됩니다.
- `codex_cli` 공급자는 비활성화되어 있습니다.
- 점수는 정적 분석만으로는 완전한 안전을 보장하지 않으므로, 최종 판단에는 사람의 검토를 병행하는 것이 좋습니다.

---

## 5. [makecindy/cindy](https://github.com/makecindy/cindy)

> Consider it done. The open-source AI agent that works out of the box · 想到，就能做到。开源、开箱即用的 AI Agent。

- **Stars**: 6,273
- **Language**: TypeScript
- **Topics**: agent, ai-agent, ai-assistant, android, claude-code, codex, electron, ios, llm, macos, react-native, typescript, windows
- **License**: Apache-2.0

### 한줄 요약
Cindy(makecindy/cindy)는 Claude Code·Codex 등 여러 harness와 모델을 하나로 묶어, 사용자의 로컬 PC와 휴대폰에서 실제 작업을 수행하는 오픈소스 AI Agent 클라이언트입니다(Apache-2.0, ⭐6,273).

### 주요 기능
- **멀티 harness·모델 혼용**: Claude Code와 Codex를 지원하고, 작업 도중에도 모델과 harness를 전환할 수 있습니다. 워크스페이스, 메모리, 스킬, 도구는 그대로 이어집니다.
- **병렬 오케스트레이션**: 한 작업을 서로 다른 harness × 모델 조합이 계획·병렬 실행·리뷰합니다.
- **컴퓨터·브라우저·폰 제어**: 로그인된 앱과 실제 파일을 사용하며, IM 메시지와 스케줄로도 작업을 받습니다.
- **확장성**: Memory(하네스 간 공유), Skills, Automation, MCP를 지원합니다. Plugin 마켓플레이스는 준비 중입니다.
- **유연한 모델 연결**: 공식 Cindy 서비스, 기존 Claude Code/Codex Coding Plan, 자체 API 키, 로컬 모델 중에서 선택할 수 있습니다.

### 사용 시나리오
- 이미 결제한 Claude Code/Codex 구독을 하나의 데스크톱 앱에서 통합해 쓰는 개발자
- 반복 업무(리포트, 정리 작업)를 스케줄로 자동화하려는 경우
- 사내 도구를 MCP로 연결해 업무 에이전트를 구성하려는 팀
- 코드 변경을 한 모델이 작성하고 다른 모델이 리뷰하는 교차 검증 워크플로

### 기술 스택
- **언어**: TypeScript, pnpm 10 monorepo, Node.js 22.x
- **클라이언트**: `apps/desktop`(Electron), `apps/mobile`(Expo/React Native). iOS, Android, macOS, Windows를 지원하고 Linux는 별도 가이드가 있습니다.
- **구조**: `packages/*`에 인증, device-link, agent orchestration, model provider를 공유합니다. claude-code, codex, ripgrep 바이너리는 `pnpm install` 시 내려받습니다. Git LFS가 필요합니다.
- **백엔드**: 별도 비공개 저장소이며 이 레포에는 포함되지 않습니다.

### 주목 이유
Claude Code와 Codex 같은 코딩 에이전트를 범용 업무 에이전트로 확장하고, 구독을 중복 결제 없이 재활용하려는 흐름과 맞닿아 있습니다. 데스크톱과 모바일을 아우르는 "개봉 즉시 사용" 에이전트를 오픈소스로 공개했다는 점이 star 6천 개 이상의 관심으로 이어진 것으로 보입니다.

### 실용성 평가
- 앱을 내려받아 바로 쓸 수 있고 "Skip Sign-In"으로 로컬 에이전트만 쓸 수도 있습니다. 다만 이 경우 서버 기반 기능은 제한됩니다.
- 기본값이 공식 클라우드이고, 백엔드가 비공개라 완전한 셀프호스팅은 어렵습니다.
- 공식 빌드는 TapDB 사용 통계와 온라인 heartbeat를 전송합니다. 대화·파일 내용은 수집하지 않으며, 소스 빌드에서는 이를 제거할 수 있습니다.
- native harness, 플러그인 마켓, 팀 스킬 공유는 아직 개발 중이라 성숙도는 초기~중기로 판단됩니다.
- 주의: 로컬 파일과 로그인된 앱에 접근하는 에이전트이므로 권한 관리를 신중히 해야 합니다.

---
