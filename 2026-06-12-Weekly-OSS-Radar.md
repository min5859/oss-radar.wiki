# Weekly OSS Radar - 2026-06-12

> Auto-generated on 2026-06-12 05:02 KST

---

## 1. [bannedbook/fanqiang](https://github.com/bannedbook/fanqiang)

> 翻墙-科学上网

- **Stars**: 46,707
- **Language**: Kotlin
- **Topics**: brook, daze, fanqiang, goflyway, lightsocks, proxy, psiphon, shadowsocks, ssr, trojan, v2ray

### 한줄 요약
bannedbook/fanqiang은 중국어권 사용자를 대상으로 다양한 우회 접속 도구와 플랫폼별 설정 방법을 모아 둔 대규모 “과학상망” 튜토리얼 저장소입니다.

### 주요 기능
- Windows, macOS, Linux, Android, iOS, 라우터, 게임기별 우회 접속 가이드 제공
- V2ray, Shadowsocks, SSR, Trojan, Brook, Psiphon, Lantern 등 여러 프록시·터널링 도구 사용법 정리
- ChromeGo, EdgeGo, Firefox 패키지처럼 브라우저 기반 “일괄 구성” 자료 제공
- 자체 V2ray/Shadowsocks 서버 구축 튜토리얼 포함
- 무료 SS/V2ray 계정, ChatGPT 가입 관련 안내 등 접근성 보조 자료 제공

### 사용 시나리오
네트워크 검열이나 지역 제한으로 특정 웹서비스에 접근하기 어려운 사용자가, 자신의 운영체제와 기기 환경에 맞는 프록시 클라이언트 설정법을 찾을 때 활용할 수 있습니다. 개인 PC뿐 아니라 iPhone, Android, OpenWRT 라우터, PS4/PS5, Switch, Apple TV처럼 여러 기기를 한꺼번에 우회 네트워크에 연결하려는 경우에도 참고 자료 역할을 합니다.

### 기술 스택
GitHub 기준 주 언어는 Kotlin으로 표시되지만, 저장소의 핵심 가치는 애플리케이션 코드보다는 문서·설정·배포 패키지 모음에 가깝습니다. 토픽은 brook, daze, goflyway, proxy, psiphon, shadowsocks, ssr, trojan, v2ray 등 프록시 생태계 전반을 포괄합니다. README는 Wiki와 하위 디렉터리 문서를 연결하는 인덱스 구조이며, 라이선스 정보는 명시되어 있지 않습니다.

### 주목 이유
Stars가 46,707개로 매우 많아, 검열 회피·프록시 도구 분야에서 장기간 축적된 관심을 보여 줍니다. 단일 도구가 아니라 여러 프로토콜과 클라이언트, 운영체제별 절차를 한곳에 묶었다는 점이 강점입니다. 특히 V2ray, Shadowsocks, Trojan 계열 도구가 계속 변화하는 네트워크 차단 환경에서 반복적으로 수요를 얻는 흐름과 맞닿아 있습니다.

### 실용성 평가
즉시 참고 가능한 문서성 저장소로는 실용성이 높지만, 보안·법적 리스크를 신중히 봐야 합니다. 무료 서버나 계정은 안정성, 개인정보 보호, 악성 구성 가능성을 검증하기 어렵고, 지역별 법규 위반 소지가 있을 수 있습니다. 또한 라이선스가 비어 있어 재배포·상업적 사용 기준이 불명확합니다. 실사용 전에는 각 도구의 공식 출처, 최신 버전, 설정 파일 신뢰성을 별도로 확인하는 것이 필요합니다.

---

## 2. [mattermost/mattermost](https://github.com/mattermost/mattermost)

> Mattermost is an open source platform for secure collaboration across the entire software development lifecycle..

- **Stars**: 37,248
- **Language**: TypeScript
- **Topics**: collaboration, golang, hacktoberfest, mattermost, monorepo, react, react-native
- **License**: NOASSERTION

### 한줄 요약
Mattermost는 조직이 자체 인프라에서 운영할 수 있는 open core 기반의 보안 협업 플랫폼으로, 채팅·워크플로 자동화·음성 통화·화면 공유·AI 통합을 제공한다.

### 주요 기능
- 팀 채팅, 채널 기반 협업, 파일 공유를 지원하는 self-hosted 협업 환경
- DevSecOps, Incident Resolution, IT Service Desk에 맞춘 운영 워크플로 제공
- voice calling, screen sharing, AI integration 등 실시간 협업 기능 포함
- APIs, Webhooks, slash commands, Apps, plugins를 통한 확장 가능
- Android, iOS, Windows, macOS, Linux용 네이티브 클라이언트 제공

### 사용 시나리오
보안 요구가 높은 기업이나 공공기관이 Slack 같은 SaaS 협업 도구 대신 내부망 또는 전용 클라우드에 협업 시스템을 구축할 때 적합하다. 특히 개발·운영 조직에서는 장애 대응 채널, 배포 알림, 보안 이벤트 공유, IT 서비스 데스크 요청 처리 등을 Mattermost 중심으로 통합할 수 있다.

### 기술 스택
저장소의 주요 언어는 TypeScript로 표시되어 있으며, README 기준 핵심 플랫폼은 Go와 React로 작성된다. 서버는 단일 Linux binary로 실행되며 PostgreSQL에 의존한다. monorepo 구조이고 React Native 기반 모바일 앱, 데스크톱 앱, 플러그인 생태계를 함께 제공한다.

### 주목 이유
Mattermost는 GitHub Stars 37,248개를 보유한 성숙한 오픈소스 협업 플랫폼이다. 최근 기업들이 AI 통합, 보안 협업, self-hosted 인프라, DevSecOps 자동화에 다시 관심을 두는 흐름과 잘 맞는다. 매월 16일 MIT license로 새 compiled version을 릴리스한다는 점도 운영 예측 가능성을 높인다.

### 실용성 평가
즉시 도입 가능한 수준의 문서와 설치 옵션이 갖춰져 있다. Docker, Ubuntu, tar, Kubernetes, Helm, Debian, RHEL 8 등 다양한 배포 경로를 지원하고, 700개 이상의 Mattermost integrations도 제공된다. 다만 라이선스가 저장소 메타데이터상 NOASSERTION으로 표시되어 있어, 상용·내부 배포 전에는 LICENSE.txt와 edition별 권한을 반드시 확인해야 한다. 보안 운영 환경에서는 Security Bulletin 구독도 권장된다.

---

## 3. [restic/restic](https://github.com/restic/restic)

> Fast, secure, efficient backup program

- **Stars**: 34,110
- **Language**: Go
- **Topics**: backup, dedupe, deduplication, go, restic, secure-by-default
- **License**: BSD-2-Clause

### 한줄 요약
restic은 Go로 작성된 빠르고 안전하며 효율적인 크로스 플랫폼 백업 프로그램입니다.

### 주요 기능
- Linux, macOS, Windows, FreeBSD, OpenBSD 등 주요 OS 지원
- Local directory, sftp, HTTP REST, Amazon S3, OpenStack Swift, BackBlaze B2, Azure Blob Storage, Google Cloud Storage, rclone Backend 등 다양한 저장소 지원
- snapshot 기반 백업과 `restic restore`, `restic mount`를 통한 복구 및 탐색
- 암호화를 통한 데이터 기밀성·무결성 보장
- 중복 제거(deduplication)로 증분 백업 저장 공간 최소화

### 사용 시나리오
개인 개발자나 팀이 노트북, 서버, NAS, 클라우드 스토리지에 중요한 파일을 주기적으로 백업할 때 적합합니다. 예를 들어 `/tmp/backup` 같은 로컬 저장소에 `restic init --repo`로 repository를 만들고, `restic backup ~/work`로 작업 디렉터리를 백업할 수 있습니다. 이후 특정 시점의 파일을 `restore`로 복구하거나 FUSE 기반 `mount`로 snapshot을 탐색할 수 있어 장애 복구, 랜섬웨어 대비, 개발 환경 백업에 유용합니다.

### 기술 스택
주 언어는 Go이며 라이선스는 BSD-2-Clause입니다. GitHub Stars는 34,110개입니다. 핵심 아키텍처는 repository, snapshot, backend abstraction, 암호화, 중복 제거를 중심으로 구성됩니다. released binary는 버전 0.6.1부터 reproducible builds를 지원해 동일 소스에서 byte-identical binary를 재현할 수 있습니다.

### 주목 이유
백업 도구는 클라우드 비용, 보안, 데이터 주권 이슈가 커질수록 중요해지고 있습니다. restic은 `secure-by-default`, `dedupe`, 다양한 backend 지원을 모두 갖춘 성숙한 CLI 도구라는 점에서 계속 주목받습니다. 특히 S3 호환 스토리지, rclone 연동, self-hosted 백업 전략을 원하는 사용자에게 매력적입니다.

### 실용성 평가
즉시 사용 가능한 수준의 성숙한 프로젝트입니다. 문서, forum, blog, Mastodon 채널이 있고 CI 및 Go Report Card도 공개되어 운영 신뢰성이 높습니다. 다만 repository password를 잃으면 데이터 복구가 불가능하므로 키 관리가 가장 큰 주의점입니다. 백업 자체보다 복구 검증이 중요하므로 `check`, restore 테스트를 정기적으로 수행해야 합니다.

---

## 4. [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot)

> Open-source live-chat, email support, omni-channel desk. An alternative to Intercom, Zendesk, Salesforce Service Cloud etc. 🔥💬

- **Stars**: 30,277
- **Language**: Ruby
- **Topics**: actioncable, chat-widget, conversation, customer-support, dashboard, design, docker, docker-image, heroku, intercom, javascript, livechat, opensource, rails, ruby, sass, vuejs, whatsapp, zendesk
- **License**: NOASSERTION

### 한줄 요약
Chatwoot은 Intercom, Zendesk, Salesforce Service Cloud의 오픈소스 대안으로, 기업이 고객 대화를 여러 채널에서 통합 관리할 수 있게 해주는 self-hosted 고객지원 플랫폼입니다.

### 주요 기능
- 웹사이트 live chat, email, Facebook, Instagram, Twitter, WhatsApp, Telegram, Line, SMS 등을 하나의 inbox로 통합
- Captain AI Agent로 반복 문의 자동 응답, 상담원 업무량 감소, 빠른 1차 대응 지원
- Help Center Portal을 통해 FAQ, 가이드, 도움말 문서를 발행해 셀프서비스 지원 제공
- private notes, @mentions, labels, canned responses, auto-assignment, business hours 등 팀 협업 기능 제공
- conversation, agent, inbox, team, CSAT report와 downloadable report로 운영 지표 분석 가능

### 사용 시나리오
SaaS, 이커머스, B2B 서비스처럼 고객 문의가 여러 채널에서 들어오는 조직에 적합합니다. 예를 들어 웹사이트 채팅, WhatsApp, email 문의를 한 화면에서 처리하고, 반복 질문은 Captain이나 canned responses로 자동화하며, Shopify 주문 정보나 Linear ticket을 연결해 지원팀과 개발팀의 후속 처리를 이어갈 수 있습니다.

### 기술 스택
주 언어는 Ruby이며 Rails 기반 프로젝트로 보이고, topic 기준으로 Vue.js, JavaScript, Sass, ActionCable, Docker, Heroku, Kubernetes 배포 흐름을 지원합니다. Docker image, Heroku one-click deploy, DigitalOcean 1-Click Kubernetes deployment, Helm package가 제공되어 self-hosting 선택지가 넓습니다.

### 주목 이유
Stars 30,277개 규모의 성숙한 오픈소스 고객지원 플랫폼이며, AI Agent인 Captain을 전면에 내세워 고객지원 자동화 트렌드와 맞닿아 있습니다. Intercom·Zendesk 같은 SaaS 비용과 데이터 통제 문제를 고민하는 팀에게 “오픈소스 + self-hosted + omnichannel + AI” 조합은 매력적인 대안입니다.

### 실용성 평가
즉시 도입 가능성이 높은 프로젝트입니다. 문서, Discord 커뮤니티, Crowdin 번역, Docker/Heroku/DigitalOcean 배포 옵션이 갖춰져 있고 2017-2026년까지 이어진 장기 프로젝트입니다. 다만 모든 기능을 안정적으로 쓰려면 환경변수와 채널별 연동 설정이 필요하며, 레포 메타데이터의 라이선스는 NOASSERTION으로 표시되지만 README에는 MIT License라고 적혀 있어 실제 도입 전 라이선스 파일 확인이 필요합니다.

---

## 5. [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori)

> Memori is agent-native memory infrastructure. A LLM-agnostic layer that turns agent execution and conversation into structured, persistent state for production systems.

- **Stars**: 15,267
- **Language**: Python
- **Topics**: agent, agent-memory, ai, ai-memory, aiagent, awesome, chatgpt, llm, long-short-term-memory, memori-ai, memory, memory-management, memory-mcp, openclaw-memory, python, rag, state-management, stateful, typescript
- **License**: NOASSERTION

### 한줄 요약
Memori는 LLM 에이전트의 대화와 실행 결과를 구조화된 장기 메모리로 저장·회상하게 해주는 agent-native memory 인프라입니다.

### 주요 기능
- OpenAI, Anthropic, Gemini, Bedrock, DeepSeek, Grok 등 여러 LLM을 지원하는 LLM-agnostic 메모리 계층
- Python SDK(`pip install memori`)와 TypeScript SDK(`npm install @memorilabs/memori`) 제공
- 대화뿐 아니라 tool call, 결정, 실행 결과를 entity·process·session 단위로 구조화해 저장
- Memori Cloud, BYODB, MCP, OpenClaw, Hermes Agent 연동 지원
- attributes, events, facts, people, preferences, relationships, rules, skills 기반 Advanced Augmentation 제공

### 사용 시나리오
고객 지원 에이전트가 사용자의 선호나 이전 문의 맥락을 기억해야 할 때, 코딩 에이전트가 프로젝트 규칙·리뷰 취향·기술 스택을 세션 간 유지해야 할 때 유용합니다. Claude Code, Cursor, Codex, Warp 같은 MCP 클라이언트에는 SDK 통합 없이 HTTP MCP 서버를 추가하는 방식으로 붙일 수 있고, LangChain·Agno·Pydantic AI 기반 앱에도 적용할 수 있습니다.

### 기술 스택
주 언어는 Python이며 TypeScript SDK도 함께 제공합니다. OpenAI Chat Completions 및 Responses API를 포함해 streamed/unstreamed, sync/async 호출을 지원합니다. 구조적으로는 기존 LLM 클라이언트에 `Memori().llm.register(client)` 형태로 래핑하고, `entity_id`와 `process_id` attribution을 통해 메모리 범위를 관리합니다. Cloud API 키 기반으로 바로 사용할 수 있으며, 자체 데이터베이스를 쓰는 BYODB 구성도 지원합니다.

### 주목 이유
이 레포는 현재 15,267 stars를 기록했고, agent-memory, memory-mcp, state-management, rag 등 최근 에이전트 인프라 핵심 토픽을 정면으로 다룹니다. 특히 LoCoMo 장기 대화 메모리 벤치마크에서 **81.95% overall accuracy**를 달성하면서 쿼리당 평균 **1,294 tokens**, 전체 컨텍스트 대비 **4.97%**만 사용했다고 제시합니다. Zep, LangMem, Mem0 대비 성능 우위를 주장하고, full-context prompting 대비 컨텍스트 비용을 **20배 이상** 낮춘 점도 주목 포인트입니다.

### 실용성 평가
Cloud API 키만 있으면 몇 분 안에 적용할 수 있어 도입 장벽은 낮습니다. Python·TypeScript SDK, CLI, Dashboard, MCP, OpenClaw, Hermes까지 사용 경로가 넓어 실제 에이전트 제품에 붙이기 좋습니다. 다만 README의 라이선스 배지는 Apache 2.0이지만 제공 메타데이터는 `NOASSERTION`으로 표시되어 있어 배포 전 LICENSE 파일 확인이 필요합니다. 또한 attribution을 설정하지 않으면 메모리가 생성되지 않으므로 운영 환경에서는 사용자·프로세스 식별 설계를 먼저 잡아야 합니다.

---
