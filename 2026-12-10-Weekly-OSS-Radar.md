# Weekly OSS Radar - 2026-12-10

> Auto-generated on 2026-12-10 05:02 KST

---

## 1. [hindsightai/hindsight](https://github.com/hindsightai/hindsight)

> Hindsight: Agent Memory That Learns

- **Stars**: 68,246
- **Language**: Python
- **Topics**: agentic-ai, agents, ai-memory, memory
- **License**: MIT

### 한줄 요약
Hindsight는 대화 기록을 단순히 저장하는 데 그치지 않고, 시간이 지날수록 스스로 학습하고 믿음을 정제하는 에이전트용 장기 메모리 시스템입니다. (Python, MIT, Star 68,246)

### 주요 기능
- **retain / recall / reflect**: LLM으로 사실·엔티티·시간 정보를 추출해 저장(retain)하고, 검색(recall)과 심층 추론(reflect)을 제공합니다.
- **4가지 병렬 검색**: Semantic(벡터), BM25 키워드, Graph, Temporal 검색을 병렬로 수행합니다. 그 결과를 RRF와 cross-encoder 리랭킹으로 병합합니다.
- **Observations / Mental Models / Pages**: 사실을 근거와 함께 믿음(observation)으로 통합하고, 백그라운드에서 지속적으로 갱신되는 "살아있는 문서"를 만듭니다.
- **Decision Model**: 0.8B 크기의 `hs-decide-1-flash`, `hs-rerank-1`, `hs-embed-1` 모델로 LLM 호출을 줄입니다.
- **Memory Defense와 다국어 지원**: 45개 패턴으로 비밀 정보와 PII를 차단하거나 마스킹하고, 입력 언어를 그대로 보존합니다.

### 사용 시나리오
사용자별 개인화 챗봇, 피드백으로 행동이 바뀌는 AI 직원, 영업·지원·PM 에이전트의 회고형 분석에 쓸 수 있습니다. Claude Code, Cursor, Codex 같은 코딩 에이전트에 git 히스토리 기반의 프로젝트 장기 기억을 부여하는 용도도 있습니다.

### 기술 스택
- Python 서버(`hindsight-api`)와 PostgreSQL + pgvector를 사용합니다. Oracle AI Database 23ai도 지원합니다.
- Python, Node.js, Go SDK와 CLI, REST API, 기본 내장 MCP 엔드포인트(`/mcp/{bank_id}/`)를 제공합니다.
- 25개 이상의 LLM 프로바이더(OpenAI, Anthropic, Ollama 등)를 지원하고, 60개 이상의 프레임워크 통합을 제공합니다.
- Docker, Helm, pip, 임베디드(`hindsight-all`) 방식으로 배포할 수 있고, Prometheus 모니터링과 webhook도 지원합니다.

### 주목 이유
에이전트 시대에 "기억을 넘어 학습"하는 메모리가 핵심 과제로 떠오른 흐름 속에 있습니다. LongMemEval에서 SOTA를 기록했고, 이 결과는 Virginia Tech와 Washington Post가 독립적으로 재현했다고 합니다. 또 Vectorize가 Hindsight AI로 사명을 바꾼 것과 Fortune 500 도입 사례가 화제입니다.

### 실용성 평가
Docker 한 줄로 바로 시작할 수 있고, LLM Wrapper(`wrap_openai`)로 코드 두 줄만 더하면 적용됩니다. 프로덕션 기능도 갖춘 성숙한 편입니다. 다만 retain마다 LLM 호출이 필요해 비용과 지연이 생길 수 있습니다. 단순 워크플로(n8n 등)에는 과할 수 있고, Intel Mac은 `hindsight-all-slim`을 써야 합니다. 벤치마크 수치는 대부분 벤더 자체 보고라는 점도 감안해야 합니다.

---

## 2. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

> Production-grade platform for building agentic IM bots - 生产级多平台智能机器人开发平台/ Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, deerflow

- **Stars**: 20,521
- **Language**: Python
- **Topics**: agent, coze, deepseek, dify, dingtalk, discord, feishu, kook, langbot, lark, line, llm, n8n, ollama, openai, plugins, qq, rag, telegram, wechat
- **License**: Apache-2.0

### 한줄 요약
LangBot은 LLM을 Discord, Slack, Telegram, WeChat, 飞书(Lark), 钉钉(DingTalk), QQ 같은 여러 메신저 플랫폼에 연결해 에이전트형 IM 봇을 만들고 운영하는 오픈소스(Apache-2.0) 프로덕션급 플랫폼입니다.

### 주요 기능
- **AI 대화·에이전트**: 멀티턴 대화, 툴 호출, 멀티모달, 스트리밍 출력을 지원합니다. 내장 RAG(지식베이스)가 있고 Dify, Coze, n8n, Langflow, Deerflow, Weknora와 연동됩니다.
- **Workflows(Beta)**: 시각적 캔버스에서 메시지, 명령, 스케줄, 웹훅 등을 트리거로 흐름을 구성합니다. 한 문장으로 설명하면 어시스턴트가 워크플로를 만들고 테스트까지 해줍니다.
- **다중 플랫폼 지원**: 하나의 코드베이스로 Discord, Telegram, Slack, LINE, QQ, WeCom, Lark, DingTalk, KOOK, Matrix 등을 지원합니다. Matrix를 통해 Signal, WhatsApp 등으로 브리지할 수도 있습니다.
- **프로덕션 기능**: 접근 제어, rate limiting, 민감어 필터링, 모니터링, 예외 처리와 Web 관리 패널을 제공합니다.
- **플러그인·MCP**: 수백 개의 플러그인과 이벤트 기반 구조를 갖추고, 자체 MCP 서버(`/mcp`)와 CLI(`lbctl`)를 제공합니다.

### 사용 시나리오
- 자사 지식베이스를 연결한 고객지원 봇을 Slack, Discord, Telegram에 배포합니다.
- n8n이나 Dify 워크플로를 WeCom, DingTalk에 연결해 사내 업무를 자동화합니다.
- QQ나 Discord 커뮤니티에서 AI 기반 콘텐츠 필터링과 응대를 수행합니다.
- 하나의 대시보드에서 여러 플랫폼의 봇을 통합 관리합니다.

### 기술 스택
- **언어**: Python 3.11~3.14
- **LLM**: OpenAI, Anthropic, DeepSeek, Gemini, xAI, Moonshot, Zhipu, Ollama, LM Studio와 SiliconFlow 등 게이트웨이를 지원합니다.
- **구조**: 멀티 파이프라인 아키텍처와 플러그인 시스템으로 이루어져 있고, 웹 UI로 설정을 관리합니다.
- **배포**: 원라인 설치 스크립트, Docker Compose, Kubernetes, Zeabur/Railway 원클릭, LangBot Cloud를 지원합니다.

### 주목 이유
GitHub star가 20,521개에 이르는 대형 프로젝트입니다. 코딩 에이전트(Claude Code, Codex, Cursor)가 직접 조작할 수 있도록 MCP 서버, `lbctl` CLI, `skills/` 디렉터리, `AGENTS.md`를 갖춘 "에이전트 친화" 설계가 최근 흐름과 맞습니다. 또 자연어로 워크플로를 생성하는 Workflows 기능과 DeepSeek 등 중국계 모델 및 메신저 생태계와의 폭넓은 통합이 관심을 끌고 있습니다.

### 실용성 평가
설치가 간단하고 Cloud 옵션도 있어 바로 써볼 수 있으며, 플랫폼과 모델 지원 범위가 넓고 운영 기능도 잘 갖춰져 있어 성숙도가 높습니다. 다만 Workflows는 아직 Beta입니다. 일부 연동(개인 WeChat/QQ 등)은 비공식 방식이라 계정 제재나 안정성 위험이 있을 수 있습니다. 문서와 생태계가 중국어권 중심이라 영어·한국어 자료는 상대적으로 적을 수 있습니다. 프로덕션에 도입하려면 API 키 관리와 접근 제어 설정을 신중히 해야 합니다.

---

## 3. [jackwener/twitter-cli](https://github.com/jackwener/twitter-cli)

> A CLI for Twitter/X — feed, bookmarks, and user timeline in terminal

- **Stars**: 3,058
- **Language**: Python
- **Topics**: ai-agent, automation, claude-code, cli, developer-tools, mcp, python, scraping, terminal, twitter, twitter-cli, x
- **License**: Apache-2.0

### 한줄 요약
**twitter-cli**는 API 키 없이 브라우저 쿠키 인증만으로 Twitter/X의 타임라인, 북마크, 검색, 아티클을 읽고 글을 게시하는 터미널용 CLI입니다. 사람과 AI 에이전트(Claude Code, Cursor, MCP)가 함께 쓰도록 설계되었습니다.

### 주요 기능
- **읽기**: `for-you`/`following` 피드, 북마크(폴더 지원), 검색(Top/Latest/Photos/Videos 탭과 고급 필터), 트윗 상세와 답글, 리스트, 사용자 프로필·팔로워 조회
- **쓰기**: 트윗·답글·인용 작성(이미지 최대 4장, 영상 최대 512MB), 삭제, 좋아요, 리트윗, 북마크. 280자를 넘는 글은 `CreateNoteTweet`로 자동 처리(X Premium 필요)
- **Article**: Draft.js 형식의 X Article를 Markdown으로 내보내고, `article-publish`로 Markdown을 바로 발행
- **구조화 출력**: YAML/JSON 출력을 지원하며, non-TTY에서는 기본이 YAML
- **점수 필터**: 좋아요·리트윗·답글·북마크·조회수 가중치로 트윗을 랭킹

### 사용 시나리오
- AI 에이전트가 `SKILL.md`로 X 트렌드와 키워드를 수집해 요약
- 터미널에서 타임라인을 보고 북마크를 JSON으로 백업
- 특정 계정 트윗 모니터링, 검색 결과 데이터 분석
- Markdown 원고를 X Article로 자동 발행
- 파이썬 라이브러리(`TwitterClient`)로 자동화 스크립트 작성

### 기술 스택
- Python ≥3.10, Click CLI, Rich 테이블, `curl_cffi`(TLS 핑거프린트 위장, Chrome 버전 동적 매칭)
- GraphQL `queryId` 자동 복구(24시간 캐시, `TWITTER_QID_<OP>` 오버라이드)
- `x-client-transaction-id` 생성, 요청 지터와 쓰기 지연(1.5~4초), `TWITTER_PROXY` 프록시 지원
- Arc/Chrome/Edge/Firefox/Brave 등의 쿠키를 자동 추출
- `uv tool install twitter-cli`로 설치하며, CI는 Python 3.10~3.13에서 검증

### 주목 이유
- **Stars 3,058**, Apache-2.0 라이선스
- 공식 API의 유료화와 제한 때문에 키 없이 쓸 수 있는 대안의 수요가 큽니다.
- AI 에이전트 스킬(`npx skills add`)과 MCP 연계라는 흐름에 맞습니다.
- 같은 저자의 bilibili-cli, discord-cli 등 CLI 시리즈와 함께 확장되고 있습니다.

### 실용성 평가
- 설치와 사용이 간단하고 문서와 구조화 출력 스키마(`SCHEMA.md`)가 충실해 즉시 시도할 수 있습니다.
- 비공식 내부 GraphQL을 쓰기 때문에 X 정책이나 `queryId`가 바뀌면 깨질 수 있어 주기적 업그레이드가 필요합니다.
- 계정 정지나 약관 위반 위험이 있습니다. 프록시를 쓰고 요청량을 낮추는 것을 권장하며, 데이터센터 IP는 피하세요.
- 쿠키는 민감 정보이므로 보안에 유의해야 합니다.
- 다른 사용자의 `likes` 조회는 불가능합니다.
- 개인용·실험용 자동화에 적합하고, 상용 서비스의 핵심 의존성으로는 부적합합니다.

---

## 4. [jackwener/xiaohongshu-cli](https://github.com/jackwener/xiaohongshu-cli)

> A CLI for Xiaohongshu (小红书) — search, read, interact via reverse-engineered API

- **Stars**: 2,770
- **Language**: Python
- **Topics**: ai-agent, automation, claude-code, cli, developer-tools, mcp, python, rednote, terminal, xhs, xiaohongshu, xiaohongshu-cli

### 한줄 요약
`xiaohongshu-cli`는 샤오홍슈(小红书/RedNote)를 리버스 엔지니어링한 API로 터미널에서 검색·조회·상호작용·게시까지 할 수 있게 해 주는 Python CLI입니다. 사람과 AI 에이전트 모두를 위해 만들어졌습니다.

### 주요 기능
- **인증**: 브라우저 쿠키를 자동 추출하고, QR 코드 로그인(`xhs login --qrcode`)도 지원합니다. 쿠키 TTL은 7일입니다.
- **검색·조회**: 노트, 사용자, 토픽을 검색합니다. 노트 상세, 댓글 전체(`--all`), 대댓글, 프로필도 볼 수 있습니다.
- **단축 인덱스 탐색**: 목록 명령을 실행한 뒤 `xhs read 1`, `xhs like 1`처럼 번호만으로 후속 동작을 실행합니다.
- **상호작용·창작**: 좋아요, 즐겨찾기, 댓글, 답글, 팔로우, 이미지 노트 게시·삭제, 알림 조회를 지원합니다.
- **구조화 출력**: `--yaml`과 `--json`을 지원하며, 비TTY 환경에서는 기본값이 YAML입니다. `ok/schema_version/data/error` envelope 형식을 씁니다.

### 사용 시나리오
- 샤오홍슈의 트렌드와 인기 노트(`xhs hot -c fashion` 등)를 수집해 시장 조사나 콘텐츠 분석에 씁니다.
- Claude Code 같은 AI 에이전트에 `SKILL.md`를 설치해(`npx skills add jackwener/xiaohongshu-cli`) 검색, 요약, 댓글 수집을 자동화합니다.
- 크리에이터가 게시와 알림 확인을 스크립트로 처리합니다.

### 기술 스택
- Python 3.10 이상, Click 기반 CLI이며 `uv`나 `pipx`로 설치합니다. 라이선스는 Apache-2.0입니다.
- `signing.py`가 `x-s`, `x-s-common`, `x-t` 서명을 생성하고, `creator_signing.py`는 크리에이터 API용 AES-128-CBC 서명을 처리합니다.
- 안티디텍션: macOS Chrome 145 핑거프린트를 일관되게 유지하고, 가우시안 지터, 캡차(461/471) 발생 시 5→30초 점진 쿨다운, 지수 백오프(최대 3회)를 적용합니다.

### 주목 이유
- Star가 2,770개로 빠르게 늘고 있습니다. AI 에이전트가 쓰는 CLI와 Skill 형태의 도구, MCP 생태계가 확산되는 흐름에 맞아 있습니다.
- 같은 작성자의 bilibili-cli, twitter-cli, discord-cli, tg-cli와 함께 "플랫폼별 에이전트 친화 CLI" 시리즈를 이루고 있습니다.

### 실용성 평가
- 설치와 사용은 간단하고 문서와 테스트(pytest, ruff)도 갖췄습니다. 다만 비공식 리버스 엔지니어링 API라서 사이트가 변경되면 깨질 수 있으니 정기적으로 업그레이드해야 합니다.
- 계정 제재, 캡차, IP 차단 위험이 있고 약관 위반 소지도 있습니다. 자동 댓글이나 좋아요를 대량으로 쓰는 것은 피하고, 읽기 중심으로 보수적으로 사용하길 권합니다.
- 라이선스 필드가 비어 있지만 README에는 Apache-2.0으로 표기돼 있습니다.

---

## 5. [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird)

> Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.

- **Stars**: 9,649
- **Language**: Python
- **Topics**: ai-agent, autonomous-agent, claude, claude-code, codex, cold-email, email-verification, grok, grok-bot, harvey, lead-generation, outreach, prospecting, python, sales-agent, sales-automation, sellbird
- **License**: AGPL-3.0

### 한줄 요약
Sellbird(구 Harvey)는 Claude Pro/Max 또는 ChatGPT(Codex) 구독 위에서 동작하며, 잠재 고객 발굴부터 이메일 검증, 개인화된 콜드 메일 작성·발송, 회신 처리까지 자동화하는 오픈소스 아웃리치 플랫폼입니다.

### 주요 기능
- **기업·의사결정자 발굴**: OpenStreetMap(무료) 또는 유료 소스(DataForSEO 등)로 기업을 찾고, 회사 웹사이트에서 담당자를 최대 2명까지 추출합니다.
- **구매 신호 분석**: 모델 호출 없이 웹사이트 HTTP 요청 3회로 29가지 신호(온라인 예약 부재, 광고 집행, 채용 등)를 확인합니다.
- **이메일 검증·발송**: 주소를 verified/risky/guess/invalid로 분류하고 deliverable만 발송합니다. Gmail, Microsoft 365, SMTP를 지원합니다.
- **회신 처리**: 회신을 읽고 답변 초안을 작성하며, 자동응답과 수신거부를 처리합니다.
- **에이전트 통합(0.5)**: `sellbird connect`로 Claude Code, Claude desktop, Codex 안에서 "What needs me?"로 현황 카드를 확인합니다.

### 사용 시나리오
소규모 SaaS나 에이전시가 치과, 지붕 공사, HVAC 같은 지역 업종을 대상으로 콜드 메일 캠페인을 돌릴 때 쓸 수 있습니다. 또한 `sellbird export`로 검증된 리드 CSV만 뽑아 기존 시퀀서에 넘기는 용도로도 쓸 수 있습니다.

### 기술 스택
Python 3.11+ 기반이며 Claude Code CLI 또는 Codex CLI를 LLM 백엔드로 사용합니다(API 키·토큰 과금 없음). 로컬 대시보드(127.0.0.1:5555), 데이터는 SQLite로 보이는 `data/sellbird.db`에 저장하고 Docker(Linux)도 지원합니다. 15분 주기 heartbeat 루프와 스킬/서브에이전트 구조가 특징이며, 라이선스는 AGPL-3.0입니다(0.3.x까지는 MIT).

### 주목 이유
Star 9,649개로 급성장 중이며 Trendshift에도 올랐습니다. 구독형 AI(Claude/ChatGPT 플랜)를 에이전트 런타임으로 쓰는 흐름과 Apollo·Clay 같은 유료 도구를 대체하려는 흐름이 맞물렸습니다. 최근 Harvey에서 Sellbird로 리브랜딩했고 0.5 버전에서 에이전트 앱 내부 통합이 추가됐습니다.

### 실용성 평가
설치 가이드가 상세하고 CI 테스트 배지도 있어 바로 시험해 볼 수 있습니다. 모든 발송은 기본적으로 사용자 승인을 거치고, 발송 전 규칙 기반 점검도 수행합니다. 다만 별도 발송 도메인, 메일박스 워밍업(TrulyInbox 권장), 주소 검증 서비스(Reoon, ZeroBounce)가 필요합니다. 또한 콜드 메일 관련 법규와 스팸 위험을 직접 책임져야 하며, AGPL 라이선스와 아직 0.x 단계라는 점, 호스팅 버전이 "coming soon" 상태라는 점에 유의해야 합니다.

---
