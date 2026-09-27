# Weekly OSS Radar - 2026-09-27

> Auto-generated on 2026-09-27 20:00 KST

---

## 1. [Dokploy/dokploy](https://github.com/Dokploy/dokploy)

> Open Source Alternative to Vercel, Netlify and Heroku.

- **Stars**: 37,538
- **Language**: TypeScript
- **Topics**: agents, ai, backend, backups, databases, deployment, deployments, devops, docker, frontend, mariadb, mongodb, mysql, nextjs, postgresql, self-hosted, vps
- **License**: NOASSERTION

### 한줄 요약
Dokploy는 Vercel, Netlify, Heroku의 오픈소스 대안으로, VPS에서 애플리케이션과 데이터베이스 배포·관리를 간소화하는 무료 self-hostable PaaS(Platform as a Service)입니다.

### 주요 기능
- **다양한 애플리케이션 배포**: Node.js, PHP, Python, Go, Ruby 등 언어 종류에 상관없이 배포 지원
- **데이터베이스 관리**: MySQL, PostgreSQL, MongoDB, MariaDB, libsql, Redis 등 주요 데이터베이스 생성·관리
- **자동 백업**: 외부 스토리지로 데이터베이스 백업 자동화
- **Docker Compose 네이티브 지원**: 복잡한 애플리케이션 구성도 손쉽게 관리
- **Multi Node & Multi Server**: Docker Swarm 기반 클러스터 확장 및 원격 서버 배포
- **원클릭 템플릿**: Plausible, Pocketbase, Cal.com 등 오픈소스 템플릿 즉시 배포
- **Traefik 연동 및 실시간 모니터링**: 라우팅·로드밸런싱 자동화, CPU/메모리/스토리지/네트워크 모니터링
- **CLI/API 및 알림**: Slack, Discord, Telegram, Email 등으로 배포 성공/실패 알림

### 사용 시나리오
- 스타트업이나 개인 개발자가 자체 VPS에 애플리케이션과 DB를 배포해 Vercel·Heroku 등의 유료 요금을 절감하고 싶을 때
- 여러 프로젝트와 데이터베이스를 하나의 대시보드에서 통합 관리하고 싶은 DevOps 팀
- 온프레미스/자체 인프라 환경에서 CI/CD와 유사한 배포 파이프라인을 구축하려는 경우
- Docker Swarm 기반 멀티 노드 확장이 필요한 중소규모 서비스 운영

### 기술 스택
- **언어**: TypeScript (Next.js 기반 프론트엔드/백엔드)
- **인프라**: Docker, Docker Compose, Docker Swarm 기반 아키텍처
- **연동 도구**: Traefik(리버스 프록시/로드밸런서), 다양한 DB 엔진(PostgreSQL, MySQL, MariaDB, MongoDB 등)
- **배포 방식**: 설치 스크립트(`curl | bash`)로 VPS에 원클릭 설치, Dokploy Cloud(app.dokploy.com)로 SaaS 형태도 제공

### 주목 이유
- **37,532 stars**로 self-hosted PaaS/배포 도구 카테고리에서 상당한 커뮤니티 규모를 확보
- Vercel, Netlify, Heroku 같은 상용 PaaS의 요금 정책에 대한 대안 수요가 꾸준히 증가하는 트렌드와 맞물림
- `self-hosted`, `devops`, `docker` 토픽 인기와 함께, 클라우드 비용 절감·데이터 주권 확보를 원하는 개발자들 사이에서 화제
- Discord 커뮤니티 및 활발한 기여자(contributors) 생태계 존재

### 실용성 평가
- 설치 스크립트 한 줄로 VPS에 즉시 구축 가능해 진입장벽이 낮고, 문서(docs.dokploy.com)도 잘 정비되어 있어 **바로 사용 가능한 수준의 성숙도**
- 다만 라이선스가 **NOASSERTION**(명시적 라이선스 확인 불가)으로 표기되어 있어 상업적 활용 전 라이선스 조건 확인이 필요
- 프로덕션 환경 적용 시 백업·모니터링 기능은 지원되지만, 대규모 트래픽/고가용성 요구 환경에서는 별도의 검증과 운영 경험이 요구됨

---

## 2. [feder-cr/invisible_playwright_mcp](https://github.com/feder-cr/invisible_playwright_mcp)

> Playwright MCP server undetected by anti-bots and captchas: AI agent browses the web on anti-detect stealth Firefox, Python, undetected browser automation, scraping, computer use.

- **Stars**: 31,686
- **Language**: Python
- **Topics**: agentic-ai, ai-agent, ai-automation, autonomous-agents, browser, claude-code-plugin, crawler, gemini-cli-extension, job-hunting, job-search, lead-generation, llm-agent, market-research, mcp-server, model-context-protocol, playwright, productivity, scraper, web-automation, web-research
- **License**: MIT

### 한줄 요약
Playwright 기반으로 동작하지만 안티봇·캡차 탐지를 우회하는 "스텔스 Firefox" 브라우저 자동화 MCP 서버로, AI 에이전트가 마치 사람처럼 웹을 탐색하게 해주는 프로젝트입니다.

### 주요 기능
- 안티봇/캡차 탐지를 회피하는 stealth Firefox 기반 브라우저 자동화(undetected browser automation)
- Claude Code, Codex, Gemini CLI 등에 플러그인/익스텐션 형태로 설치 가능한 MCP 서버 제공
- OpenRouter API 키만 있으면 바로 쓸 수 있는 독립형 웹 UI(채팅+실시간 브라우저 뷰) 지원
- `--seed`로 동일한 브라우저 지문(fingerprint) 재현, `--proxy`로 지역/타임존/로케일 연동
- `--profile-dir`로 로그인·쿠키 세션 유지, `.env` 기반 설정 관리

### 사용 시나리오
- 항공권·호텔 가격처럼 캘린더 위젯 클릭 등 실제 사람의 조작이 필요한 웹 자동화 작업
- 구직(job-hunting), 리드 생성(lead-generation), 시장 조사(market-research) 등 반복적 웹 스크래핑·리서치
- API가 없거나 크롤링 방지가 걸린 사이트에서 AI 에이전트가 직접 브라우저를 조작해 정보 수집
- Claude Code나 Gemini CLI 등 기존 AI 코딩 어시스턴트에 "웹 탐색 능력"을 추가하고 싶을 때

### 기술 스택
- **언어**: Python (uv/uvx로 패키지 실행)
- **핵심 엔진**: Playwright API 기반의 자체 엔진 `invisible_playwright`(라이브러리), fingerprint·프록시·geolocation을 다루는 `invisible_core`
- **아키텍처**: MCP(Model Context Protocol) 서버로 동작하거나, `uvx invisible-playwright-mcp ui`로 로컬 웹 UI(기본 `127.0.0.1:8765`) 실행
- **모델**: OpenRouter를 통해 LLM 연결, 기본 모델은 `z-ai/glm-5.3-flash`
- **브라우저 엔진**: GitHub 릴리즈에서 최초 실행 시 다운로드되는 커스텀 Firefox 빌드(`STEALTHFOX_BINARY`로 직접 지정 가능)

### 주목 이유
GitHub **31,675 stars**를 기록하며 agentic-ai·web-automation 카테고리에서 상위 트렌드에 올라 있습니다. "다른 AI 브라우저 에이전트는 캡차에 막히지만 이건 안 막힌다"는 명확한 차별점을 내세우며, Claude Code·Codex·Gemini CLI 등 주요 AI 코딩 툴에 바로 꽂히는 플러그인/익스텐션 배포 방식을 채택해 설치 진입장벽을 낮춘 점이 확산의 핵심 요인으로 보입니다. computer-use, browser-use 계열 에이전트 경쟁이 뜨거운 가운데 "탐지 회피"라는 실용적 니즈를 정확히 겨냥했습니다.

### 실용성 평가
- **즉시 사용 가능성**: uv 설치 후 한 줄 커맨드로 MCP 서버나 웹 UI를 바로 구동할 수 있어 진입 장벽이 낮음
- **성숙도**: MIT 라이선스(2026년 9월 2일 이전 배포분은 AGPL-3.0 유지)이며, 자체 엔진(`invisible_playwright`, `invisible_core`)까지 별도 리포로 분리해 운영 중이라 구조적으로 성숙한 편
- **주의점**: `--host`를 기본값 외로 변경하면 인증 없는 인터페이스가 외부에 노출됨, API 키는 프로세스 목록/쉘 히스토리 노출을 피하려면 `.env`나 환경변수 사용 권장, 사이트 이용약관·rate limit 준수 및 캡차 우회의 법적/윤리적 책임은 사용자에게 있음

---

## 3. [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight)

> Hindsight: Agent Memory That Learns

- **Stars**: 36,965
- **Language**: Python
- **Topics**: agentic-ai, agents, ai-memory, memory
- **License**: MIT

### 한줄 요약
Hindsight는 단순히 대화 기록을 저장하는 것을 넘어, 시간이 지남에 따라 스스로 학습하고 발전하는 에이전트 메모리 시스템입니다.

### 주요 기능
- **retain/recall/reflect** 3대 오퍼레이션으로 메모리 저장, 검색, 심층 추론을 지원
- Semantic·Keyword(BM25)·Graph·Temporal 4가지 검색을 병렬 수행 후 reciprocal rank fusion과 cross-encoder 재순위화로 결합
- 세계 사실(World facts), 경험(Experiences), 관찰(Observations), 정신 모델(Mental models) 등 생물모방적 메모리 구조 채택
- 사용자·에이전트·프로젝트 단위로 격리되는 **Memory Bank**와 disposition trait(회의성, 문자적 해석, 공감 등) 지원
- 60개 이상의 통합(Claude Code, Cursor, LangGraph, CrewAI 등)과 MCP 서버 내장

### 사용 시나리오
개인화된 챗봇의 사용자별 기억 관리, 장기 실행되는 자율 AI 에이전트(AI 프로젝트 매니저, 세일즈 에이전트, 지원 에이전트)의 학습 및 피드백 반영, 그리고 Claude Code·Cursor 등 코딩 에이전트에 저장소별 장기 프로젝트 메모리(아키텍처, 컨벤션, 진행 중 작업)를 부여하는 용도로 활용됩니다.

### 기술 스택
Python 기반이며, 저장소는 **PostgreSQL + pgvector** 또는 **Oracle AI Database 23ai**를 지원합니다. Docker, pip, Kubernetes(Helm), 완전 임베디드(pg0) 배포가 가능하며, `HINDSIGHT_API_LLM_PROVIDER`를 통해 OpenAI, Anthropic, Gemini, Ollama 등 **25개 이상의 LLM 제공자**와 연동됩니다. Python/Node.js/Go SDK와 CLI, REST API, MCP 서버를 제공하며 LiteLLM 기반의 LLM Wrapper로 2줄 코드만으로 통합 가능합니다.

### 주목 이유
LongMemEval 벤치마크에서 SOTA(최고 성능)를 기록했다고 보고되었으며, 이 결과는 Virginia Tech Sanghani Center와 The Washington Post가 독립적으로 재현했다는 점이 신뢰도를 높입니다. **35,082 star**를 기록하며 GitHub 트렌딩 상위권에 올랐고, 관련 논문(arXiv:2512.12818)까지 공개되어 있어 학계·산업계 양쪽에서 주목받고 있습니다. MIT 라이선스이며 Fortune 500 기업 실사용 사례도 언급됩니다.

### 실용성 평가
Docker/pip 설치와 2줄짜리 LLM Wrapper 통합 덕분에 즉시 실험이 가능할 정도로 성숙도가 높습니다. 다만 벤치마크 수치는 대부분 자체 보고(self-reported)이거나 부분 재현 검증 수준이므로 프로덕션 도입 전 자체 검증이 필요하며, n8n 같은 단순 워크플로우에는 "오버킬"이라고 스스로 명시하고 있어 도입 목적에 대한 신중한 판단이 필요합니다.

---

## 4. [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI)

> OfficeCLI is the first and best Office suite  purpose-built for AI agents to read, edit, and automate Word, Excel, and PowerPoint files. Free, open-source, single binary, no Office installation required.

- **Stars**: 31,298
- **Language**: C#
- **Topics**: agent, ai, claude-code, cli, codex, docx, excel, office, openclaw, pptx, presentation, skills, word, xlsx
- **License**: Apache-2.0

### 한줄 요약
OfficeCLI는 Word·Excel·PowerPoint 문서를 AI 에이전트가 명령줄과 JSON만으로 생성·읽기·수정·검증할 수 있게 해주는, Office 설치가 필요 없는 오픈소스 단일 바이너리 CLI 도구입니다.

### 주요 기능
- `.docx`/`.xlsx`/`.pptx`를 CLI 명령 한 줄로 생성·수정·읽기 (path 기반 요소 접근, L1~L3 레이어드 아키텍처)
- 자체 개발한 고화질 HTML/PNG 렌더링 엔진으로 `render → look → fix` 루프 구현 (headless 환경에서도 동작)
- 350개 이상의 Excel 함수 자동 평가 엔진 및 피벗 테이블 네이티브 생성 지원
- `merge`(템플릿 병합), `dump`/`batch`(문서 구조를 JSON으로 직렬화·재생) 등 대량 문서 생성 워크플로우 지원
- MCP(Model Context Protocol) 서버 내장으로 Claude Code, Cursor, VS Code 등과 즉시 연동

### 사용 시나리오
- AI 에이전트가 사용자 요청만으로 발표자료(PPT), 보고서(Word), 대시보드(Excel)를 자동 생성
- DB/API 데이터를 기반으로 보고서 자동 생성, CI/CD 파이프라인에서 문서 검증 및 배치 처리
- Docker/서버 등 GUI가 없는 headless 환경에서 Office 문서를 다루는 자동화
- 템플릿 하나를 만들고 데이터만 바꿔 대량의 인보이스·보고서를 반복 생성

### 기술 스택
- **언어**: C# (.NET 10 SDK로 빌드, 런타임은 바이너리에 임베드되어 실행 시 별도 설치 불필요)
- **아키텍처**: L1(읽기/뷰) → L2(DOM 조작: get/set/add/remove) → L3(Raw XML/XPath) 3계층 구조
- **연동**: MCP 서버, Python(`officecli-sdk`)·Node.js(`@officecli/sdk`) SDK, CLI 직접 호출
- **라이선스**: Apache-2.0, 단일 self-contained 바이너리로 macOS/Linux/Windows 전 플랫폼 지원

### 주목 이유
GitHub star 수가 **31,281개**에 달할 정도로 빠르게 확산되고 있으며, `claude-code`, `codex`, `agent`, `mcp` 등의 토픽에서 보듯 "AI 에이전트가 직접 다루는 Office 자동화"라는 최근 트렌드의 핵심에 위치합니다. 기존 `python-docx`/`openpyxl` 같은 라이브러리가 언어 종속적이고 렌더링 미지원인 것과 달리, 언어 무관 CLI + JSON 스키마 + 렌더링 엔진을 결합해 "에이전트가 결과물을 눈으로 확인하고 스스로 수정"하는 워크플로우를 실현한 점이 화제성의 핵심입니다.

### 실용성 평가
설치가 매우 간단(원라인 curl/brew/npm)하고 `--json` 출력, 구조화된 에러 코드, 자동 속성 교정 등으로 즉시 프로덕션 파이프라인에 투입 가능한 완성도를 보입니다. 다만 C# 기반 신생 프로젝트로서 대규모 실사용 검증 사례는 아직 축적 중이며, 렌더링 엔진의 완전한 시각적 fidelity, 복잡한 OOXML 엣지 케이스, 대용량 문서 성능 등은 실무 적용 전 직접 테스트가 필요합니다.

---

## 5. [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender)

> Community plugin to control Blender 3D with any LLM of your choice

- **Stars**: 29,485
- **Language**: Python
- **Topics**: 3d-modeling, ai, blender, blender-addon, blender-mcp, claude, generative-ai, llm, mcp, model-context-protocol, python
- **License**: MIT

### 한줄 요약
Blender와 Claude 등 LLM을 소켓 기반 MCP(Model Context Protocol) 서버로 연결해, 자연어 프롬프트만으로 3D 모델링·씬 구성·에셋 임포트를 수행할 수 있게 해주는 커뮤니티 플러그인입니다.

### 주요 기능
- Blender 애드온(`addon.py`)과 MCP 서버(`src/blender_mcp/server.py`) 간 소켓 기반 양방향 통신
- 객체 생성·수정·삭제, 머티리얼/색상 적용 등 씬 조작 및 임의의 Python 코드 실행
- Poly Haven(HDRI·텍스처·모델, 약 2,400개, CC0), Sketchfab, Poly Pizza(약 10,600개 저폴리 모델) 에셋 검색·다운로드
- Hyper3D Rodin, Hunyuan3D(Tencent Cloud) 기반 AI 3D 모델 생성
- `export_scene`을 통한 GLB/FBX 내보내기, `BLENDER_MCP_SAFE_MODE`를 통한 위험 코드 실행 차단(세이프 모드)

### 사용 시나리오
- "던전에 용이 지키는 보물 상자가 있는 로우폴리 씬을 만들어줘"처럼 자연어로 3D 씬을 빠르게 프로토타이핑
- 참조 이미지를 주고 이를 기반으로 Blender 씬을 자동 구성
- 게임/영상 제작 시 CC0·CC-BY 무료 에셋(HDRI, 텍스처, 저폴리 모델)을 프롬프트로 검색·임포트
- 현재 씬 정보를 추출해 three.js 코드 등 다른 파이프라인으로 변환
- Hyper3D/Hunyuan3D로 텍스트 기반 AI 3D 모델을 생성해 씬에 바로 배치

### 기술 스택
- **언어**: Python (Blender 3.0+, Python 3.10+ 요구)
- **패키지 관리**: `uv`/`uvx`로 설치(PyPI 패키지명이 `blender-mcp`에서 `mcp-for-blender`로 변경, 기존 설정 호환 유지)
- **아키텍처**: Blender 애드온(소켓 서버) ↔ MCP 서버(JSON 기반 TCP 프로토콜) ↔ Claude/Cursor/Codex 등 MCP 클라이언트의 3단 구조
- **배포 옵션**: Docker 컨테이너 실행 지원(`BLENDER_HOST=host.docker.internal` 등 환경변수로 연결), pipx를 통한 무uv 설치도 가능
- **라이선스**: MIT

### 주목 이유
Star 수 **29,463개**를 기록하며 Trendshift에서도 트렌드 리포지토리로 소개된 대표적인 "AI × 3D" MCP 프로젝트입니다. Claude, Cursor, Codex, OpenCode, Antigravity 등 주요 LLM/IDE 클라이언트를 모두 지원하도록 최근 확장되었고, 패키지명을 `mcp-for-blender`로 리브랜딩하며 하위호환을 유지한 점, 프리미엄 AI 3D 생성(Hunyuan3D, Tripo, Hyper3D Rodin) 기능 추가 등 활발한 업데이트가 이어지는 것이 최근 주목의 배경입니다.

### 실용성 평가
설치가 `uv` 설치 → MCP 서버 등록 → 애드온 설치의 3단계로 비교적 간단해 즉시 사용 가능한 성숙도를 갖췄습니다. 다만 `execute_blender_code` 도구가 임의 Python 코드를 실행할 수 있어 **보안·안전성 주의가 필요**하며(세이프 모드로 일부 완화), 애드온 소켓 서버에 인증·암호화가 없어 로컬호스트 외 네트워크 노출은 위험합니다. 또한 Blender 메인 스레드에서 에셋을 다운로드해 대용량 파일 시 UI가 멈추는 등 실무 대량 작업보다는 개인/프로토타이핑 용도에 적합합니다.

---
