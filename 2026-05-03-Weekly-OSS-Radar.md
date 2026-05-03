# Weekly OSS Radar - 2026-05-03

> Auto-generated on 2026-05-03 09:04 KST

---

## 1. [jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university)

> A complete computer science study plan to become a software engineer.

- **Stars**: 344,546
- **Topics**: algorithm, algorithms, coding-interview, coding-interviews, computer-science, data-structures, interview, interview-prep, interview-preparation, programming-interviews, software-engineering, study-plan
- **License**: CC-BY-SA-4.0

### 한줄 요약
대형 IT 기업 소프트웨어 엔지니어 채용 면접을 위한 완전한 컴퓨터 과학 자기주도 학습 커리큘럼.

---

### 주요 기능
- **체계적인 학습 로드맵**: 자료구조(배열, 연결 리스트, 해시 테이블, 트리, 그래프), 알고리즘(정렬, 탐색, 동적 프로그래밍), 시스템 설계까지 순서대로 커버
- **진도 체크 시스템**: GitHub Markdown 체크리스트로 레포지토리를 fork한 뒤 개인 학습 진도를 직접 관리 가능
- **다국어 번역 지원**: 16개 언어 번역 완료, 14개 언어 번역 진행 중 (한국어 번역은 아직 진행 중)
- **영상 강의 큐레이션**: Harvard CS50, UC Berkeley, MIT OCW 등 검증된 무료 강의 링크를 주제별로 정리
- **플래시카드 시스템**: 복습용 플래시카드 사이트(`computer-science-flash-cards`) 및 Anki 덱(1,200~1,800장) 제공

---

### 사용 시나리오
- 비전공자 또는 CS 학위 없이 Amazon, Google, Meta, Microsoft 등 빅테크 취업을 목표로 하는 개발자
- 실무 경험은 있지만 CS 기초(Big-O, 자료구조 구현 등)에 취약한 중급 개발자
- 코딩 인터뷰를 수개월 앞두고 체계적인 커리큘럼이 필요한 취업 준비생
- 저자 본인처럼 하루 8~12시간씩 집중 학습하는 풀타임 인터뷰 준비 케이스

---

### 기술 스택
- **언어**: 특정 언어에 종속되지 않으나, 저자는 C와 Python으로 학습 진행 권장
- **포맷**: GitHub Flavored Markdown + 체크박스 기반 진도 추적
- **라이선스**: CC-BY-SA-4.0 (자유 공유 및 수정 가능, 동일 라이선스 유지 필요)
- **의존성**: 외부 도구 없음 — 순수 문서 레포지토리로 git clone 또는 ZIP 다운로드로 즉시 사용
- **연계 자료**: LeetCode, HackerRank, Codeforces 등 외부 플랫폼과 연계

---

### 주목 이유
**344,546 stars**로 GitHub 전체 역대 최다 star 레포지토리 상위권에 위치하며, 빅테크 채용 시장의 "코딩 인터뷰" 문화가 전 세계로 확산되면서 지속적으로 레퍼런스로 회자된다. 2026년 현재 AI 도구의 확산에도 불구하고 기초 CS 역량을 요구하는 대형 기술 기업들의 채용 방식이 크게 변하지 않아 꾸준히 수요가 유지되고 있다. 저자가 이 계획을 통해 실제로 Amazon SDE 직책을 획득한 성공 사례가 신뢰도를 높인다.

---

### 실용성 평가
**성숙도**: 매우 높음. 2016년부터 지속 관리되어 온 커뮤니티 검증 자료로, 링크 사후 관리 및 번역이 꾸준히 이루어지고 있다.

**즉시 활용 가능 여부**: 레포지토리 fork 후 바로 시작 가능하다. 단, 전체 커리큘럼은 수개월 소요(저자 기준 8개월, 일반적으로 3~6개월)되므로 장기 계획으로 접근해야 한다.

**주의점**: 커리큘럼 범위가 넓어 "과잉 학습" 위험이 있다고 저자 스스로 경고한다. 일부 Coursera/edX 강의는 개강 기간에만 접근 가능하다는 제약이 있으며, 프론트엔드·SQL·JavaScript는 의도적으로 제외되어 있어 해당 직군 준비에는 적합하지 않다.

---

## 2. [sansan0/TrendRadar](https://github.com/sansan0/TrendRadar)

> ⭐AI-driven public opinion & trend monitor with multi-platform aggregation, RSS, and smart alerts.🎯 告别信息过载，你的 AI 舆情监控助手与热点筛选工具！聚合多平台热点 +  RSS 订阅，支持关键词精准筛选。AI 智能筛选新闻 + AI 翻译 +  AI 分析简报直推手机，也支持接入 MCP 架构，赋能 AI 自然语言对话分析、情感洞察与趋势预测等。支持 Docker ，数据本地/云端自持。集成微信/飞书/钉钉/Telegram/邮件/ntfy/bark/slack 等渠道智能推送。

- **Stars**: 56,044
- **Language**: Python
- **Topics**: ai, bark, data-analysis, docker, hot-news, llm, mail, mcp, mcp-server, news, ntfy, python, rss, trending-topics, wechat, wework
- **License**: GPL-3.0

### 한줄 요약
TrendRadar는 중국 주요 플랫폼(웨이보, 바이두, 빌리빌리 등) 11개의 실시간 트렌드를 AI로 분석·필터링하여 WeChat, 飞书, Telegram, 이메일 등 9개 채널로 자동 푸시하는 오픈소스 여론 모니터링 도구다.

---

### 주요 기능
- **멀티플랫폼 트렌드 집계**: 지후(知乎), 웨이보, 바이두, 빌리빌리, 더우인, 오늘의 헤드라인 등 11개 플랫폼 핫이슈를 단일 피드로 통합
- **AI 스마트 필터링 및 분석**: LiteLLM 기반 100+ AI 제공사(DeepSeek, OpenAI, Gemini, Claude 등) 연동으로 뉴스 요약·감성 분석·트렌드 예측 자동 생성, 자연어 관심사 설정으로 키워드 문법 없이 맞춤 필터 가능(v6.5.0)
- **RSS 구독 통합**: RSS/Atom 피드를 열榜과 동일한 형식으로 집계·키워드 그룹화하여 핫이슈와 통합 발송(v4.5.0)
- **MCP 서버 지원**: Model Context Protocol v4.0.2로 21개 도구 제공, Claude Desktop·Cursor 등 AI 클라이언트와 자연어 대화형 분석 가능
- **9채널 다중 알림 발송**: WeChat, 飞书(Feishu), 钉钉(DingTalk), Telegram, 이메일, ntfy, Bark, Slack, 범용 Webhook 동시 발송 지원

---

### 사용 시나리오
- **개인 투자자**: "AI ETF", "전기차 정책" 키워드를 등록해두면 관련 뉴스가 오전 9시에 Telegram으로 자동 도착, 시장 개장 전 정보 파악
- **브랜드 홍보 담당자**: 브랜드명을 필수 키워드로 등록해 실시간 여론 흐름을 飞书 그룹으로 팀 공유
- **미디어·크리에이터**: `incremental`(증분) 모드로 새로 진입한 핫이슈만 감지, 콘텐츠 소재 발굴
- **글로벌 팀**: AI 다국어 번역 기능으로 중국어 트렌드를 영어·한국어·일본어로 자동 변환해 해외 팀에 발송

---

### 기술 스택
- **언어**: Python (단일 언어, `main.py` 중심 구조)
- **AI 레이어**: LiteLLM 통합으로 DeepSeek(기본값), OpenAI, Gemini, Anthropic, 로컬 Ollama 등 100+ 프로바이더 단일 인터페이스 지원
- **데이터 저장**: SQLite(로컬/Docker) + S3 호환 원격 스토리지(Cloudflare R2, 텐센트 COS 등) 자동 전환
- **배포 방식**: Docker(`wantcat/trendradar` 공식 다중 아키텍처 이미지), GitHub Actions(무서버), 로컬 실행 3가지 지원
- **프로토콜**: MCP(Model Context Protocol), RSS/Atom, 다수 메신저 Webhook API
- **데이터 소스**: [newsnow](https://github.com/ourongxing/newsnow) 프로젝트 API 활용

---

### 주목 이유
GitHub Stars **56,044개**로 중국발 오픈소스 프로젝트 중 단기간에 급성장한 사례다. 2025년 10월 MCP 지원(v3.0.0) 추가 이후 AI 에이전트 생태계와의 연동이 부각되면서 AI·LLM 커뮤니티에서 확산됐다. 特히 "AI 자연어 관심사 설정"(v6.5.0, 2026년 3월)과 "AI 메시지 직접 채널 발송"(mcp-v4.0.0, 2026년 2월)이 연달아 출시되며 순수 크롤러 도구에서 AI 워크플로 허브로 포지셔닝이 이동 중이다. 阮一峰 주간지·소중소프트웨어 등 영향력 있는 중화권 미디어의 추천도 Stars 급증에 기여했다.

---

### 실용성 평가
- **성숙도**: v6.6.2, 2025년 5월~2026년 3월 사이 20회 이상 릴리스. 배포 문서, 설정 편집기(GUI), 업그레이드 가이드가 잘 정비되어 있어 완성도가 높다.
- **즉시 사용 가능 여부**: Docker 한 줄 배포 또는 GitHub Actions fork 후 Secret 설정만으로 30초 내 구동 가능. 중국 플랫폼 특화 데이터라 국내 사용자는 RSS 구독원 추가나 AI 번역 기능 활용으로 보완 필요.
- **주의점**: ① 데이터 소스가 newsnow API에 의존하므로 해당 서비스 가용성에 종속 ② GitHub Actions 방식은 정기 수동 갱신(서명) 필요 ③ AI 분석 기능은 별도 API 비용 발생 ④ GPL-3.0 라이선스이므로 상업적 파생 시 소스 공개 의무 있음.

---

## 3. [supabase/supabase](https://github.com/supabase/supabase)

> The Postgres development platform. Supabase gives you a dedicated Postgres database to build your web, mobile, and AI applications.

- **Stars**: 101,765
- **Language**: TypeScript
- **Topics**: ai, alternative, auth, database, deno, embeddings, example, firebase, nextjs, oauth2, pgvector, postgis, postgres, postgresql, postgrest, realtime, supabase, vectors, websockets
- **License**: Apache-2.0

### 한줄 요약
Supabase는 PostgreSQL을 기반으로 인증, 실시간 구독, 파일 스토리지, Edge Functions, AI/벡터 검색까지 제공하는 오픈소스 Firebase 대체 백엔드 플랫폼이다.

---

### 주요 기능
- **PostgreSQL 호스팅 데이터베이스**: 30년 이상의 검증된 Postgres를 완전 관리형으로 제공하며, PostgREST를 통해 REST/GraphQL API를 자동 생성
- **인증 및 권한 관리**: GoTrue 기반의 JWT 인증으로 소셜 로그인(OAuth2), 이메일/패스워드, Magic Link 등을 코드 몇 줄로 구현 가능
- **실시간 구독(Realtime)**: Elixir 서버가 PostgreSQL의 WAL(Write-Ahead Log)을 감지해 WebSocket으로 DB 변경사항을 클라이언트에 실시간 브로드캐스트
- **파일 스토리지**: S3 호환 RESTful API로 파일 관리, Postgres Row Level Security를 통한 세밀한 권한 제어
- **AI/벡터 임베딩 툴킷**: pgvector 및 PostGIS 통합으로 벡터 유사도 검색, 임베딩 저장, AI 앱 구축을 Postgres 안에서 직접 처리

---

### 사용 시나리오
- **스타트업 MVP 개발**: Firebase 수준의 개발 속도를 오픈소스로 구현, 벤더 종속 없이 자체 Postgres DB 보유
- **AI 애플리케이션**: pgvector로 RAG(Retrieval-Augmented Generation) 파이프라인 구축, 임베딩 저장 및 유사도 검색
- **실시간 협업 도구**: Realtime 채널을 활용한 채팅, 공동 편집, 라이브 대시보드 구현
- **자체 호스팅이 필요한 기업**: 규정 준수(GDPR 등)가 필요한 환경에서 Docker Compose로 완전 셀프호스팅

---

### 기술 스택
- **주 언어**: TypeScript (대시보드/클라이언트), Elixir (Realtime 서버), Go (GoTrue 인증), Rust (pg_graphql)
- **핵심 의존성**: PostgreSQL, PostgREST, Kong(API Gateway), Deno(Edge Functions)
- **아키텍처**: 각 기능이 독립적인 오픈소스 컴포넌트로 분리된 모듈형 구조. 공식 클라이언트는 JavaScript/TypeScript, Flutter, Swift, Python을 지원하며 커뮤니티 라이브러리로 C#, Go, Kotlin, Ruby, Rust 등도 지원

---

### 주목 이유
GitHub 스타 **101,765개**를 돌파하며 오픈소스 BaaS(Backend-as-a-Service) 분야의 사실상 표준으로 자리잡고 있다. 생성형 AI 붐과 함께 pgvector 기반 벡터 검색 수요가 급증하면서 "AI 앱의 기본 인프라"로 재조명받고 있으며, Vercel·Next.js 생태계와의 높은 친화성으로 풀스택 개발자들 사이에서 de facto 선택지가 되었다. Firebase의 클로즈드소스 및 가격 정책에 대한 대안으로 꾸준히 언급된다.

---

### 실용성 평가
**즉시 사용 가능**한 성숙한 프로덕션급 플랫폼이다. 클라우드 호스팅 무료 티어(500MB DB, 1GB 스토리지)로 바로 시작할 수 있고, 로컬 개발 환경도 Supabase CLI로 Docker 기반 셋업이 간단하다. Apache-2.0 라이선스로 상업적 셀프호스팅도 자유롭다. 다만 셀프호스팅 시 다수의 컨테이너를 운영해야 하므로 인프라 관리 부담이 있고, Realtime 기능의 대규모 동시 접속 시나리오는 별도 성능 검증이 권장된다. 전반적으로 스타트업부터 중견 기업까지 폭넓게 적용 가능한 수준의 성숙도를 갖췄다.

---

## 4. [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam)

> real time face swap and one-click video deepfake with only a single image

- **Stars**: 92,562
- **Language**: Python
- **Topics**: ai, ai-deep-fake, ai-face, ai-webcam, artificial-intelligence, deep-fake, deepfake, deepfake-webcam, faceswap, fake-webcam, gan, real-time-deepfake, realtime, realtime-deepfake, realtime-face-changer, video-deepfake, webcam, webcamera
- **License**: AGPL-3.0

### 한줄 요약
단 한 장의 이미지만으로 웹캠 영상에서 실시간 얼굴 교체(deepfake)를 구현하는 오픈소스 AI 도구.

---

### 주요 기능
- **실시간 얼굴 교체**: 웹캠 스트림에서 1장의 사진만으로 즉시 다른 얼굴로 바꿔 표시
- **Mouth Mask**: 입 모양은 원본을 유지하여 자연스러운 발화 동작 구현
- **Face Mapping (다중 얼굴)**: 영상 내 여러 인물에 각각 다른 얼굴을 동시에 매핑
- **이미지/영상 배치 처리**: 정적 이미지 또는 동영상 파일에 오프라인으로 적용 가능
- **다중 GPU 백엔드 지원**: CUDA(NVIDIA), CoreML(Apple Silicon), DirectML(Windows AMD/Intel), OpenVINO 등 다양한 가속 옵션

---

### 사용 시나리오
- 스트리머가 OBS와 연동하여 방송 중 캐릭터 얼굴로 자신의 얼굴을 실시간 대체
- 영화·드라마 영상을 시청하면서 원하는 배우 얼굴로 즉석 교체 감상
- 밈(meme) 영상 제작 및 SNS 콘텐츠 크리에이터의 빠른 영상 가공
- AI 미디어 아트, 커스텀 캐릭터 애니메이션 제작에 활용

---

### 기술 스택
- **언어**: Python 3.11
- **핵심 모델**: `inswapper_128_fp16.onnx` (InsightFace 기반 얼굴 교체), `GFPGANv1.4.onnx` (얼굴 화질 복원)
- **추론 엔진**: ONNX Runtime (CPU/CUDA/CoreML/DirectML/OpenVINO)
- **의존성**: ffmpeg(영상 처리), InsightFace(얼굴 인식), GFPGAN(화질 향상), tkinter(GUI)
- **아키텍처**: 프레임 단위 파이프라인 — 얼굴 감지 → 교체 → 화질 향상 순서로 구성, 실행 프로바이더를 CLI 인자로 교체 가능한 모듈형 구조
- **라이선스**: AGPL-3.0 (상업적 이용 시 소스 공개 의무)

---

### 주목 이유
2024년 8월 GitHub 트렌드 1위에 오르며 Ars Technica, CNN Brasil, Bloomberg 등 주요 외신에 대대적으로 보도되었고, IShowSpeed·Linus Tech Tips 등 유명 유튜버의 시연으로 폭발적으로 확산되었다. 기존 deepfake 도구가 고성능 장비와 복잡한 설정을 요구하던 것과 달리, **3단계 클릭만으로 실시간 사용**이 가능하다는 점이 소셜미디어에서 큰 화제가 되었다. 현재 ★92,562를 기록 중이며, deepfake 접근성에 관한 사회적 논의를 촉발시킨 대표 프로젝트로 자리매김했다.

---

### 실용성 평가
- **즉시 사용 가능성**: 프리빌트 패키지(deeplivecam.net)를 이용하면 비개발자도 즉시 사용 가능. 수동 설치는 CUDA, cuDNN, Python 3.11 고정 등 의존성 충돌이 잦아 기술 숙련도 필요.
- **성숙도**: v2.1.3 공개, v2.7 베타는 유료 프리빌트로 제공. 오픈소스 버전은 커뮤니티 기여에 의존하며 CLI 인자 문서가 "Unmaintained(미유지)"로 표기되어 있어 일부 기능의 안정성 불확실.
- **주의점**: InsightFace 모델은 **비상업적 연구 목적 전용** 라이선스이므로 상업적 활용 불가. AGPL-3.0에 따라 수정 배포 시 소스 공개 의무 발생. 딥페이크 특성상 실제 인물 사용 시 반드시 동의 획득 필요.

---

## 5. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

> 🔥 The API to search, scrape, and interact with the web for AI

- **Stars**: 114,251
- **Language**: TypeScript
- **Topics**: ai, ai-agents, ai-crawler, ai-scraping, ai-search, crawler, data-extraction, html-to-markdown, llm, markdown, scraper, scraping, web-crawler, web-data, web-data-extraction, web-scraper, web-scraping, web-search, webscraping
- **License**: AGPL-3.0

### 한줄 요약
AI 에이전트에게 웹 검색·스크래핑·인터랙션 기능을 API 형태로 제공하는 오픈소스 웹 데이터 수집 플랫폼.

---

### 주요 기능
- **Scrape**: 임의의 URL을 Markdown, HTML, JSON, 스크린샷 등 LLM 친화적 포맷으로 변환
- **Search**: 웹 검색 후 결과 페이지의 전체 본문까지 한 번에 반환
- **Interact**: 스크래핑한 페이지에서 클릭·입력·스크롤 등 브라우저 액션을 AI 프롬프트로 지시
- **Agent (Spark 모델)**: URL 없이 자연어로 데이터 요구사항만 기술하면 자율적으로 탐색·추출 (`spark-1-mini` / `spark-1-pro` 선택 가능)
- **Crawl / Map / Batch Scrape**: 사이트 전체 크롤링, URL 목록 즉시 탐색, 수천 건 URL 비동기 일괄 처리

---

### 사용 시나리오
- **RAG 파이프라인 구축**: 경쟁사 문서, 뉴스, 공개 API 명세를 Markdown으로 수집해 벡터 DB에 적재
- **AI 에이전트 웹 도구**: Claude, GPT 계열 에이전트에 MCP 서버로 연결해 실시간 웹 조회 능력 부여
- **가격·상품 모니터링**: Pydantic 스키마를 지정해 경쟁사 가격을 구조화 JSON으로 정기 수집
- **JS 렌더링 필요 사이트 처리**: Headless 브라우저 설정 없이 SPA·JS 헤비 페이지 데이터 추출
- **문서 자동화**: PDF·DOCX 등 웹 호스팅 문서 파싱 후 LLM 입력 데이터로 변환

---

### 기술 스택
- **주 언어**: TypeScript (백엔드·API 서버), Python·Node.js·Java·Elixir·Rust·Go SDK 공식 제공
- **아키텍처**: REST API 중심의 비동기 잡 큐 구조 (Crawl/Batch는 폴링 또는 웹훅 방식)
- **브라우저 자동화**: Playwright 기반 Headless 처리로 JS 렌더링 페이지 대응
- **MCP 지원**: `npx firecrawl-mcp` 한 줄로 모든 MCP 호환 클라이언트에 연결
- **라이선스**: 서버 코드 AGPL-3.0, SDK·일부 UI는 MIT (클라우드 서비스는 별도 상용 기능 포함)
- **인프라 지표**: 96% 웹 커버리지, P95 레이턴시 3.4초 (수백만 페이지 기준)

---

### 주목 이유
2025년 들어 AI 에이전트가 웹을 직접 탐색하는 수요가 폭발적으로 증가하면서, Firecrawl은 **MCP 생태계의 사실상 표준 웹 도구**로 자리잡았다. Claude Code·Antigravity·OpenCode 등 주요 에이전트 런타임이 공식 통합 대상으로 명시하고 있으며, `npx -y firecrawl-cli@latest init --all --browser` 한 줄 설치가 확산되면서 GitHub Stars가 **114,000개를 돌파**했다. 최근 출시된 `/v2/interact` 엔드포인트와 Spark 자율 에이전트 모델은 단순 스크래핑에서 **웹 조작(browser-use)** 영역으로 확장되는 트렌드를 직접 반영한다.

---

### 실용성 평가
| 항목 | 평가 |
|------|------|
| 즉시 사용 가능 여부 | `pip install firecrawl-py` 후 API 키만 있으면 즉시 사용 가능 |
| 성숙도 | v2 API 안정화, 다국어 SDK 완비, 대규모 상용 사례 다수 |
| 자체 호스팅 | 가능하나 오픈소스 버전은 Interact·Agent 등 일부 기능 제한 |
| 비용 구조 | 클라우드 API는 크레딧 소비 방식 (무료 티어 있음) |
| 주의점 | AGPL-3.0이므로 서버 코드 수정 시 소스 공개 의무 발생; `robots.txt` 기본 준수이나 스크래핑 정책 사전 확인 필수 |

프로덕션 AI 에이전트에 웹 데이터 수집 기능을 붙여야 한다면 현시점 가장 완성도 높은 선택지다.

---
