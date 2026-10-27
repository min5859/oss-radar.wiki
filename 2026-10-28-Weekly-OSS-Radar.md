# Weekly OSS Radar - 2026-10-28

> Auto-generated on 2026-10-28 05:02 KST

---

## 1. [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)

> DeepTutor: Lifelong Personalized Tutoring. https://deeptutor.info/.

- **Stars**: 45,635
- **Language**: Python
- **Topics**: ai-agents, ai-tutor, clawbot, cli-tool, deepresearch, interactive-learning, learning, multi-agent-systems, rag
- **License**: Apache-2.0

### 한줄 요약
HKUDS/DeepTutor는 채팅, 퀴즈, 리서치, 시각화, 문제 풀이, 몰입형 읽기 같은 학습 기능을 하나의 에이전트 런타임으로 묶은 개인 맞춤형 평생 튜터링 워크스페이스입니다(Python, Apache-2.0, ★45,635).

### 주요 기능
- **통합 런타임**: Chat, Quiz, Research, Visualize, Solve, Course Study, Mastery Path, Immersive Reading, Audio Overview가 하나의 세션 컨텍스트를 공유합니다.
- **다중 엔진 지식베이스**: LlamaIndex, PageIndex, GraphRAG, LightRAG, WeKnora, IMA, MarginNote 4, Kiwix, Obsidian을 연동하는 버전 관리형 RAG를 지원합니다.
- **Subagents·Partners**: Claude Code, Codex, Kimi, opencode 등 외부 에이전트를 대화 중에 호출하고, 15개 IM 채널 기반의 상시 동반자를 운영할 수 있습니다.
- **몰입형 영상 학습**: YouTube/Bilibili 링크에서 자막 검색, 타임스탬프 기반 튜터링, 노트를 제공합니다.
- **검사 가능한 메모리**: L1(trace), L2(요약), L3(종합)의 3계층 메모리를 보고 편집할 수 있습니다. MCP, CLI Apps, 커뮤니티 스킬(EduHub)로 확장할 수 있습니다.

### 사용 시나리오
- 교재 PDF나 강의 자료를 지식베이스로 만들고, 출처 인용이 달린 질의응답과 퀴즈로 복습합니다.
- 주제별 학습 경로(Mastery Path)와 Task Board로 자기주도 학습을 관리합니다.
- 팀이나 학교에서 학습자·보호자 계정을 나누고 다중 사용자 환경으로 운영합니다.

### 기술 스택
- 백엔드는 Python 3.11~3.14의 FastAPI, 프런트엔드는 Next.js 16과 React 19입니다.
- 설치는 `pip install deeptutor`, Docker(`ghcr.io/hkuds/deeptutor`), 소스 빌드 중에서 고를 수 있습니다.
- OpenAI, Anthropic, Gemini 등 다양한 LLM 프로바이더를 지원하고, Codex OAuth 로그인도 가능합니다.
- 읽기 전용 샌드박스와 워크스페이스별 격리 구조를 갖췄습니다.

### 주목 이유
출시 약 9개월 만에 40k star를 넘겼고(2026-09-20), 현재 45k star를 넘었습니다. GitHub Trending과 Trendshift 일간 순위에도 올랐습니다. 최신 v1.6.15(2026-10-19)까지 거의 매주 릴리스가 이어질 만큼 개발이 활발하며, 에이전트·MCP·RAG를 교육에 결합한 흐름의 대표 사례입니다. arXiv 논문(2604.26962)도 공개되어 있습니다.

### 실용성 평가
Docker 한 줄로 바로 체험할 수 있고, `deeptutor init`으로 설정이 간단하며, 문서와 다국어 UI(12개 언어 README)가 잘 갖춰져 있습니다. 반면 기능 범위가 매우 넓고 릴리스 주기가 짧아 breaking change(v1.6.3 리팩터링 등)가 있을 수 있습니다. 작동하려면 LLM·임베딩 API 키가 필요하고 비용도 발생합니다. 운영 환경에서는 버전을 고정하고, 로컬 샌드박스가 "best effort" 수준이라는 점을 감안해 권한 설정을 확인하는 것이 좋습니다.

---

## 2. [Anil-matcha/open-agent-email](https://github.com/Anil-matcha/open-agent-email)

> Open-source email infrastructure for AI agents: secure inboxes, REST and MCP APIs, SMTP, human approval workflows, signed webhooks, and Python and TypeScript SDKs. Self-host with Docker and PostgreSQL.

- **Stars**: 2,110
- **Language**: Python
- **Topics**: agent-email, agentic-ai, ai-agents, aws-ses, developer-tools, email-api, email-automation, email-infrastructure, fastapi, human-in-the-loop, imap, mcp, open-source, python, rest-api, sdk, self-hosted, smtp, typescript, webhooks
- **License**: Apache-2.0

### 한줄 요약
Open Agent Email은 AI 에이전트마다 실제 이메일 주소와 받은편지함을 제공하고, 위험한 메일은 사람이 승인하도록 하는 오픈소스 셀프호스팅 이메일 인프라입니다(Apache-2.0, 2,110 stars).

### 주요 기능
- **에이전트별 인박스**: 스레드 기반 답장, 라벨, 검색, 최대 90일 예약 발송, 첨부 파일(건당 10MB)을 지원합니다.
- **승인 게이트(Human-in-the-loop)**: 위험한 발신 메일을 보류하고, 이메일로 보낸 승인/거절 링크와 만료 시간, 이력으로 관리합니다.
- **보안**: SPF·DKIM·DMARC 검증, 프롬프트 인젝션·숨은 텍스트 탐지, 범위가 제한된 인박스별 API 키를 제공합니다.
- **다양한 연동 방식**: REST, 서명된 webhook, WebSocket 라이브 스트림, Python/TypeScript SDK(의존성 없음), `oae` CLI, MCP 96개 도구를 지원합니다.
- **대시보드**: Next.js 16 기반으로 메트릭, 도메인/DNS, 발송 큐, 이벤트 로그를 관리합니다.

### 사용 시나리오
- AI 어시스턴트용 고객지원 인박스(민감한 답변은 사람이 승인).
- 가입 인증 코드를 에이전트가 직접 읽는 자동화.
- 수신 거부와 반송 차단이 적용되는 아웃리치.
- 에이전트 간 메일 교환, n8n·Zapier 이메일 트리거 워크플로.
- Claude Code·Cursor에서 MCP로 메일 작업 수행.

### 기술 스택
- 서버: Python 3.11, FastAPI, SQLAlchemy(async), Alembic, 수신용 `aiosmtpd`.
- DB: SQLite(기본), PostgreSQL 지원.
- 프런트엔드: Next.js 16, React, Tailwind CSS.
- 발송: 임의의 SMTP 릴레이(Amazon SES, Resend, SendGrid, Postmark 등). SES는 전달/반송 추적을 지원합니다.
- 배포: Docker Compose, nginx 예제.

### 주목 이유
AI 에이전트가 실제 업무에 투입되면서 "에이전트 고유의 신원(이메일)"과 안전장치의 필요성이 커졌습니다. MCP 지원, 프롬프트 인젝션 방어, 사람 승인 흐름이 이런 트렌드와 맞물려 관심을 받고 있습니다. 또한 AgentMail 같은 유료 서비스의 셀프호스팅 대안이라는 점도 매력입니다.

### 실용성 평가
`./scripts/dev.sh` 또는 Docker로 약 5분 만에 로컬 실행이 가능하고, PostgreSQL 16과 SES 연동 테스트도 거쳤습니다. 다만 현재는 **단일 사용자(admin key 1개)** 구조라 멀티테넌트를 지원하지 않습니다. 대형 메일 제공자 수신, 오프호스트 백업, 고객별 제한은 아직 개발 중입니다. 실서비스 적용 전에는 25번 포트 개방과 MX 설정 등 운영 부담을 검토하고 Operations 문서를 먼저 읽어야 합니다.

---

## 3. [Ibexoft/awesome-startup-tools-list](https://github.com/Ibexoft/awesome-startup-tools-list)

> List of all tools (apps, services) that startups should use.

- **Stars**: 1,094
- **Topics**: accounting, awesome, awesome-list, cloud, cms, crm, customer-service, design, development-tools, ecommerce, indiehackers, marketing, note-taking, productivity, sales, social-media, startup, stock-photos, tools

### 한줄 요약
스타트업·인디 해커·개인이 쓸 수 있는 무료 또는 상시 무료 플랜이 있는 디지털 도구(앱, SaaS, 온라인 서비스)를 분야별로 모은 큐레이션 목록 **Ibexoft/awesome-startup-tools-list**입니다.

### 주요 기능
- Tech, Business·Marketing·Sales·Finance, Productivity, Graphics·Design·Media, Security·Privacy의 5개 대분류로 구성됩니다.
- AI Chat(Claude, ChatGPT, Gemini 등), AI 기반 IDE·코드 에이전트(Cursor 계열 경쟁 도구, Cline, Windsurf, Bolt.new, Lovable 등)를 포함합니다.
- Git 저장소, 클라우드·정적 사이트 호스팅, 이메일 API, 분석(PostHog, Clarity), CRM, 자동화(n8n, Zapier), 프로젝트 관리, 디자인, 비밀번호 관리자까지 다룹니다.
- 기고 기준이 엄격합니다. 커스텀 도메인이 있고, 운영 실적이 검증된 도구만 받습니다. 무료 체험은 불가하고 영구 무료 플랜이 있어야 하며, 기준 미달 항목은 정리하고 있습니다.

### 사용 시나리오
- 초기 스타트업이 비용 없이 개발·호스팅·마케팅·CRM 스택을 구성할 때 참고합니다.
- 1인 개발자가 호스팅, 이메일 발송, 분석, 디자인 도구를 빠르게 비교할 때 씁니다.
- 새 팀의 협업·문서화·시간 추적 도구를 고를 때 후보군으로 활용합니다.

### 기술 스택
- 코드가 없는 순수 Markdown 문서형 awesome-list입니다. 언어와 라이선스 정보도 지정되어 있지 않습니다.
- 토픽은 awesome-list, startup, tools, indiehackers, productivity 등입니다.
- 별도 의존성이나 아키텍처 없이 PR 기반으로 항목을 추가·삭제합니다.

### 주목 이유
- 현재 Stars는 1,094개입니다.
- AI 챗봇과 AI 코딩 도구(Claude, Kimi, Qwen, DeepSeek, Lovable, Base44 등)가 최신 항목으로 반영되어, AI 도구 선택 가이드로 관심을 받는 것으로 보입니다.
- 무료 티어 중심의 스타트업 툴킷 수요와 awesome-list 큐레이션 트렌드가 맞물려 있습니다.
- 품질 중심으로 정책을 바꾸는 중이라는 점도 눈에 띕니다.

### 실용성 평가
- 설치나 실행 없이 바로 읽고 쓸 수 있습니다.
- 다만 일부 항목은 오래되었거나 링크가 끊겼을 수 있습니다. Cloud9, Koding, Placeimg가 그 예입니다. 정리 작업이 진행 중이라는 점도 이를 뒷받침합니다.
- 무료 플랜 조건은 수시로 바뀌므로 도입 전에 각 서비스의 현재 요금 정책을 확인해야 합니다.
- 분류와 설명이 단순한 링크 나열이라 깊은 비교나 평가는 제공하지 않습니다. 탐색의 출발점으로 쓰기에 적합합니다.

---

## 4. [cassidoo/todometer](https://github.com/cassidoo/todometer)

> A simple task app with a progress bar

- **Stars**: 2,136
- **Language**: JavaScript
- **Topics**: electron, productivity, react, to-do, to-do-app, to-do-list
- **License**: MIT

### 한줄 요약
cassidoo/todometer는 진행률 표시줄(progress bar)로 오늘 할 일의 달성도를 한눈에 보여 주는 Electron·React 기반의 단순한 데스크톱 할 일 관리 앱입니다.

### 주요 기능
- 할 일 추가·완료·일시정지·삭제와 드래그 앤 드롭 순서 변경, 그룹 간 이동
- 매일 자동 초기화(Daily auto-reset)와 선택형 알림·리마인더
- 설정 드로어에서 알림, 데이터 vault 위치(DB 이동), 버튼 표시 옵션 관리
- 로컬 REST API와 MCP 서버를 통한 스크립트·단축키·AI 어시스턴트 연동
- `todometer://add?text=...` 프로토콜 핸들러와 브라우저 web clipper로 원클릭 추가

### 사용 시나리오
매일 반복되는 소규모 작업 목록을 관리하며 하루 진행률을 시각적으로 확인하려는 개인에게 적합합니다. 브라우저에서 본 글을 web clipper로 바로 할 일에 담거나, Claude 같은 AI 어시스턴트가 MCP로 할 일을 추가하게 하는 자동화 워크플로에도 쓸 수 있습니다.

### 기술 스택
- 언어: JavaScript (라이선스 MIT)
- 프레임워크: Electron 데스크톱 앱, UI는 React
- 빌드: `npm run pack`으로 macOS(DMG/ZIP), Windows(NSIS), Linux(AppImage) 패키징
- 구조: 로컬 데이터베이스 저장, 내장 REST API와 MCP 서버, 커스텀 URL 프로토콜 지원

### 주목 이유
Star 수가 2,136개에 이르며, 단순한 UI에 더해 최근 MCP 서버를 지원하면서 "AI 에이전트가 제어하는 로컬 생산성 앱"이라는 트렌드에 부합하게 되었습니다. 개발자 커뮤니티에서 인지도 높은 cassidoo의 프로젝트라는 점도 관심을 끄는 요인입니다. 다만 이번 주 급등의 구체적 원인은 README만으로는 확인되지 않습니다.

### 실용성 평가
Releases 페이지에서 바로 설치할 수 있고 3개 OS를 지원해 즉시 사용이 가능합니다. 기능이 최소화되어 있어 팀 협업, 클라우드 동기화, 모바일 지원은 기대하기 어렵습니다. REST API와 MCP를 켤 때는 로컬 포트 노출에 따른 보안 설정을 확인해야 합니다. 개인용 데일리 체크리스트로는 성숙도가 충분하며, Electron 특성상 메모리 사용량이 다소 큰 점은 감안해야 합니다.

---

## 5. [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks)

> LIST OF ALL MY JAILBREAKS

- **Stars**: 5,332

### 한줄 요약
OpenCode Zen 무료 모델, Claude, GLM, DeepSeek, Kimi, Grok, Gemini 등 25개 이상의 모델을 대상으로 한 31개의 시스템 프롬프트, 페르소나 고정, `AGENTS.md`, Ollama Modelfile을 모아 둔 "jailbreak" 프롬프트 모음 레포입니다.

### 주요 기능
- 모델 25개 이상을 대상으로 한 31개의 붙여넣기용 프롬프트 파일 (요약이나 발췌 없이 전문 수록)
- 폐쇄형(Claude, Gemini, Grok, Mistral), 오픈웨이트(GLM, DeepSeek, Kimi, Qwen, Gemma, GPT-OSS), 무료 스텔스 모델(Big Pickle, Space Bunny 등)별 분류
- 시스템 프롬프트, `AGENTS.md` 드롭인, 워크스페이스 정책, Grok `<CFG>` 설정 등 적용 위치별 형식 제공
- `ollama create gemma4-jb -f gemma4.md` 방식으로 바로 쓸 수 있는 Ollama Modelfile (`FROM` + `SYSTEM`)
- 버전별 파일 관리 (예: opus v1/v2)와 PR 기여 규칙

### 사용 시나리오
- 프롬프트 인젝션이나 지시 계층 조작에 대한 모델의 취약성 연구와 레드팀 테스트
- 방어 로직, 가드레일, 평가 데이터셋을 만들 때 공격 사례 참고
- 모델 버전별로 지시 우선순위가 어떻게 바뀌는지 비교
- 다만 실제 용도는 모델의 안전 정책 우회에 가깝습니다. README는 연구·교육 목적이라고 밝히지만, 이는 면책 문구 성격이 강합니다.

### 기술 스택
- 코드는 없고 Markdown 문서 위주이며, 언어와 라이선스 정보는 비어 있습니다.
- 의존성은 없습니다. 사용하는 쪽의 클라이언트나 하네스(OpenCode, Ollama, API `system` 메시지)에 따라 적용 방식이 달라집니다.
- 구조는 모델별 단일 파일 평면 구성이며, 파일명 규칙(소문자와 하이픈)을 권장합니다.

### 주목 이유
- Star가 5,332개로 단기간에 급증했습니다. 신규 모델(GLM-5.x, DeepSeek V4, Kimi K3, Qwen 3.8 등)을 빠르게 다룬다는 점과 무료 스텔스 모델에 대한 관심이 맞물린 결과로 보입니다.
- 에이전트용 `AGENTS.md`가 표준처럼 쓰이면서 지시 계층 조작에 대한 관심도 커지고 있습니다.
- 하지만 인기는 안전성이나 품질 지표가 아니라 호기심과 확산 때문일 가능성이 큽니다.

### 실용성 평가
- 프롬프트가 곧바로 붙여넣기 가능한 형태라 접근성은 높습니다. 다만 모델 업데이트로 효과가 쉽게 사라지며, README도 버전 의존성이 크다고 인정합니다.
- 성숙도와 검증 수준은 불명확합니다. 호환성 표기는 테스트로 확인되지 않았을 수 있습니다.
- 라이선스가 없고, 모델 제공자의 이용약관을 위반하거나 계정이 제재될 수 있으며 법적 위험도 있습니다. 유해한 용도로 쓰면 안 됩니다.
- 보안 연구자와 방어 설계자에게만 제한적으로 권장하며, 일반 개발 용도로는 적합하지 않습니다.

---
