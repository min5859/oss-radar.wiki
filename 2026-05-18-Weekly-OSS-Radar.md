# Weekly OSS Radar - 2026-05-18

> Auto-generated on 2026-05-18 09:03 KST

---

## 1. [microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners)

> 12 Lessons to Get Started Building AI Agents

- **Stars**: 62,502
- **Language**: Jupyter Notebook
- **Topics**: agentic-ai, agentic-framework, agentic-rag, ai-agents, ai-agents-framework, autogen, generative-ai, semantic-kernel
- **License**: MIT

### 한줄 요약
Microsoft가 공개한 AI 에이전트 입문자용 12강 커리큘럼으로, 실습 코드와 영상 강의를 포함한 완결형 오픈소스 강좌입니다.

### 주요 기능
- **12개 레슨 구성**: AI 에이전트 개요부터 Tool Use, Agentic RAG, Multi-Agent, Metacognition, 프로덕션 배포까지 단계별 학습 경로 제공
- **실습 중심**: 각 레슨마다 Jupyter Notebook 코드 샘플과 YouTube 영상 강의 병행 제공
- **Microsoft 생태계 연동**: Microsoft Agent Framework(MAF) 및 Azure AI Foundry Agent Service V2 기반 예제 코드 수록
- **50개 이상 언어 번역**: GitHub Action으로 자동 번역·최신화되며 한국어 포함
- **최신 프로토콜 커버**: MCP, A2A, NLWeb 등 2025년 기준 신규 에이전트 프로토콜 레슨 포함

### 사용 시나리오
- AI 에이전트 개발을 처음 시작하는 개발자가 개념부터 배포까지 독학할 때
- 팀 내 AI 에이전트 온보딩 교육 자료로 활용할 때
- AutoGen, Semantic Kernel 등 프레임워크 도입 전 기초 개념을 정립할 때

### 기술 스택
- **주 언어**: Python (Jupyter Notebook)
- **프레임워크**: Microsoft Agent Framework, Azure AI Foundry Agent Service V2, AutoGen, Semantic Kernel
- **외부 호환**: MiniMax(204K context) 등 OpenAI 호환 프로바이더 지원
- **인프라**: Azure 계정 필요, GitHub Codespaces에서 바로 실행 가능한 구조

### 주목 이유
2025년 AI 에이전트가 단순 챗봇을 넘어 실무 자동화 도구로 본격 진입하는 시점에, Microsoft가 공식 커리큘럼으로 출시하여 주목받고 있습니다. 특히 MCP·A2A 프로토콜 레슨 추가(11강), Context Engineering(12강), Computer Use Agent(15강) 등 최신 트렌드를 빠르게 반영하고 있으며, 현재 GitHub Stars **62,502개**로 동종 교육 리포지토리 중 최상위권입니다.

### 실용성 평가
- **성숙도**: Azure 의존성이 있어 계정 없이는 일부 예제 실행 불가. 단, 코드 구조 자체는 잘 정리되어 있음
- **즉시 활용**: 개념 학습 목적이라면 즉시 사용 가능. 프로덕션 적용을 위해서는 Azure AI Foundry 설정 필요
- **주의점**: "Coming Soon" 레슨이 2개 남아있어 완전한 커리큘럼은 아직 미완성 상태이며, MAF가 비교적 최신 프레임워크라 커뮤니티 자료가 LangChain 대비 적음

---

## 2. [TryGhost/Ghost](https://github.com/TryGhost/Ghost)

> Independent technology for modern publishing, memberships, subscriptions and newsletters.

- **Stars**: 53,278
- **Language**: JavaScript
- **Topics**: blogging, cms, ghost, javascript, journalism, nodejs, publishing, web-application
- **License**: MIT

### 한줄 요약
Ghost는 멤버십·뉴스레터·구독 기능을 내장한 오픈소스 헤드리스 Node.js CMS로, 독립 퍼블리셔를 위한 현대적 출판 플랫폼입니다.

---

### 주요 기능
- **콘텐츠 관리**: 블로그, 저널리즘, 웹 퍼블리싱을 위한 풀 CMS 기능
- **멤버십 & 구독**: 유료 구독자 관리, 결제 연동을 기본 내장
- **뉴스레터**: 구독자 대상 이메일 발행 기능 통합
- **헤드리스 아키텍처**: Content API를 통해 어떤 프론트엔드와도 연동 가능
- **Ghost CLI**: `ghost install local` 한 줄로 로컬 환경 구성, Let's Encrypt SSL 자동화 포함

---

### 사용 시나리오
- 개인 기술 블로그 혹은 미디어를 운영하며 광고 없이 유료 구독으로 수익화하려는 1인 크리에이터
- 사내 지식 공유나 개발자 블로그를 자체 서버에 셀프 호스팅하려는 팀
- 기존 WordPress에서 더 가벼운 Node.js 기반 CMS로 마이그레이션하려는 경우
- Substack 대안으로, 플랫폼 종속 없이 독립적인 뉴스레터 비즈니스를 구축하려는 경우

---

### 기술 스택
- **언어**: JavaScript (Node.js)
- **라이선스**: MIT
- **런타임**: Node.js 기반, 권장 호스팅 스택은 Ubuntu + MySQL + Nginx
- **아키텍처**: 헤드리스 CMS — Admin API와 Content API가 분리되어 프론트엔드 프레임워크에 무관하게 사용 가능
- **의존성**: ghost-cli를 통한 설치 자동화, LetsEncrypt SSL 통합, CDN 친화적 설계
- **테마 시스템**: Handlebars 기반의 커스텀 테마 개발 지원

---

### 주목 이유
누적 다운로드 **1억 회 이상**, GitHub Stars **53,278개**로 오픈소스 CMS 중 최상위권을 유지하고 있습니다. Substack·Medium 등 중앙화 플랫폼에 대한 피로감이 높아지는 가운데, 데이터 소유권을 유지하면서 구독 수익화까지 가능한 셀프 호스팅 대안으로 지속적으로 재조명받고 있습니다. 2026년에도 Ghost Foundation이 풀타임 스태프 엔지니어를 채용 중일 만큼 활발히 유지보수되고 있습니다.

---

### 실용성 평가
**즉시 사용 가능한 성숙한 프로젝트**입니다. `npm install ghost-cli -g && ghost install local`만으로 로컬 환경을 1분 내에 구성할 수 있고, 공식 문서와 커뮤니티 포럼이 탄탄합니다. Ghost(Pro) 관리형 서비스($9/월~)도 있어 인프라 관리 부담을 덜 수 있습니다. 주의점으로는 Node.js와 MySQL 운영 경험이 없으면 프로덕션 셀프 호스팅이 까다로울 수 있으며, WordPress 생태계보다 플러그인·테마 수가 적습니다.

---

## 3. [calcom/cal.diy](https://github.com/calcom/cal.diy)

> Scheduling infrastructure for absolutely everyone.

- **Stars**: 43,254
- **Language**: TypeScript
- **Topics**: next-auth, nextjs, open-source, postgresql, prisma, t3-stack, tailwindcss, trpc, turborepo, typescript, zod
- **License**: MIT

### 한줄 요약
Cal.diy는 Cal.com의 엔터프라이즈 코드를 완전히 제거한 100% MIT 라이선스 기반의 셀프호스팅 오픈소스 일정 예약 플랫폼입니다.

---

### 주요 기능
- **일정 예약 페이지 생성**: 개인 예약 링크를 통해 타인이 일정을 잡을 수 있는 페이지 제공
- **캘린더 연동**: Google Calendar, Microsoft 365, Zoom, Daily.co 등 주요 서비스와 OAuth 통합
- **Docker 기반 셀프호스팅**: `docker compose up -d` 한 줄로 전체 스택(앱 + PostgreSQL + Prisma Studio) 구동
- **앱 스토어 생태계**: HubSpot, ZohoCRM, Pipedrive, Basecamp 등 CRM·생산성 도구와 연동
- **Unkey 기반 Rate Limiting**: 선택적으로 API 요청 속도 제한 적용 가능

---

### 사용 시나리오
프리랜서나 1인 개발자가 Cal.com 유료 플랜 대신 자체 서버에서 예약 시스템을 운영하고 싶을 때 적합합니다. 기업 내부에서 라이선스 비용 없이 완전한 소스 코드 통제권을 갖고 싶은 팀에도 유용하며, 개인 포트폴리오 사이트에 미팅 예약 기능을 붙이는 용도로도 활용할 수 있습니다.

---

### 기술 스택
- **언어**: TypeScript (전체)
- **프레임워크**: Next.js + tRPC + React
- **데이터**: PostgreSQL 13+ / Prisma ORM
- **인증**: next-auth
- **스타일**: Tailwind CSS
- **모노레포**: Turborepo + Yarn Workspaces
- **유효성 검증**: Zod
- **아키텍처**: T3 Stack 기반 풀스택, 멀티패키지 모노레포 구조

---

### 주목 이유
Cal.com이 "Open Core" 전략으로 Teams·SSO·Insights 등 핵심 기능을 유료 Enterprise Edition으로 이동시키면서, 커뮤니티 반발로 순수 오픈소스 포크 수요가 급증했습니다. 43,254 stars라는 수치는 셀프호스팅·데이터 주권에 대한 관심이 높아지는 트렌드를 반영하며, 라이선스 비용 없이 Calendly 수준의 기능을 자체 운영하려는 개발자층에서 꾸준히 화제가 되고 있습니다.

---

### 실용성 평가
**즉시 사용 가능 여부**: Docker Compose 환경이 갖춰져 있다면 로컬 구동은 빠르나, 실제 운영을 위해서는 PostgreSQL 관리·SSL 설정·환경변수 보안 처리 등 서버 관리 지식이 필수입니다. 공식적으로도 "개인·비프로덕션 용도"를 권장하며 상업용에는 Cal.com을 유도합니다.

**성숙도**: Cal.com 본 프로젝트에서 파생된 코드베이스이므로 기반 안정성은 높지만, cal.diy 자체는 커뮤니티 유지보수 체제로 전환된 지 얼마 되지 않아 Enterprise 기능(팀·조직·SSO 등)은 제거된 상태입니다.

**주의점**: Node.js 18+ 및 PostgreSQL 13+ 필수, Vercel 배포 시 유료 Pro 플랜 필요, ARM 아키텍처는 별도 Docker 이미지 태그(`-arm` suffix) 사용해야 합니다.

---

## 4. [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)

> Shannon Lite is an autonomous, white-box AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.

- **Stars**: 42,691
- **Language**: TypeScript
- **Topics**: penetration-testing, pentesting, security-audit, security-automation, security-tools
- **License**: AGPL-3.0

### 한줄 요약
Shannon은 웹 애플리케이션과 API의 소스코드를 분석해 실제 익스플로잇을 자동 실행하는 자율형 화이트박스 AI 침투테스트 도구입니다.

---

### 주요 기능
- **완전 자율 침투테스트**: 단일 명령으로 소스코드 분석 → 취약점 발굴 → 실제 익스플로잇 실행 → 보고서 생성까지 자동 수행, 2FA/TOTP 로그인도 처리
- **"익스플로잇 없으면 보고 없음" 정책**: 실제로 공격에 성공한 취약점만 보고서에 포함, 복사-붙여넣기 가능한 PoC 코드 제공으로 오탐 최소화
- **OWASP 5대 카테고리 병렬 분석**: Injection, XSS, SSRF, Broken Authentication, Broken Authorization 에이전트가 동시에 실행되어 속도 최적화
- **워크스페이스 재개 기능**: 중단된 스캔을 git 체크포인트 기반으로 이어서 실행, 완료된 에이전트는 재실행하지 않음
- **다중 AI 백엔드 지원**: Anthropic API, AWS Bedrock, Google Vertex AI, 커스텀 프록시 엔드포인트를 통한 Claude 모델 사용

---

### 사용 시나리오
- **CI/CD 파이프라인 통합**: 매 릴리스마다 자동 침투테스트를 실행해 연간 1회 외부 모의해킹의 공백(364일)을 메우는 용도
- **개발 중 보안 검증**: 스테이징 환경에서 신기능 배포 전 OWASP 취약점 존재 여부를 사전 확인
- **오픈소스 프로젝트 자체 감사**: OWASP Juice Shop에서 단일 실행으로 20개 이상 취약점(SQL 인젝션, 권한 우회, IDOR, SSRF) 검출한 사례

---

### 기술 스택
- **언어**: TypeScript
- **AI 엔진**: Anthropic Claude Agent SDK (Haiku 4.5 요약 / Sonnet 4.6 분석 / Opus 4.7 심층 추론, 3단계 모델 티어)
- **워크플로우 오케스트레이션**: Temporal (태스크 큐, 에이전트 체크포인트)
- **실행 환경**: Docker (--rm 에피머럴 컨테이너, 타깃 레포는 read-only 마운트)
- **브라우저 자동화**: 브라우저 기반 익스플로잇 실행
- **라이선스**: AGPL-3.0 (SaaS 제공 시 소스 공개 의무)

---

### 주목 이유
42,691 Stars를 기록하며 Trendshift 상위권에 오른 이 프로젝트는, Claude Code·Cursor 등 AI 코딩 도구의 보급으로 코드 배포 속도가 급격히 빨라진 반면 보안 검증은 여전히 연 1회 수준에 머무는 구조적 격차를 정확히 파고들었습니다. "AI가 코드를 쓰고, AI가 그 코드를 해킹한다"는 컨셉이 DevSecOps 트렌드와 맞물려 주목받고 있으며, XBOW 벤치마크에서 힌트 없이 96.15%(104문제 중 100개)를 달성한 수치가 성능 신뢰도를 뒷받침하고 있습니다.

---

### 실용성 평가
**즉시 사용 가능** — `npx @keygraph/shannon start` 한 줄로 시작할 수 있어 진입 장벽이 낮습니다. 단, 주의해야 할 점이 있습니다.

- **비용**: Claude Sonnet 4.6 기준 1회 풀스캔에 약 **$50 USD**, 소요 시간 **1~1.5시간**으로 가볍지 않습니다.
- **범위 제한**: Lite 버전은 Injection/XSS/SSRF/Auth 4개 카테고리만 지원, SCA·시크릿 스캐닝·비즈니스 로직은 유료 Pro 버전 전용입니다.
- **환경 제약**: 반드시 스테이징/로컬 환경에서만 실행, 프로덕션 데이터 변조 위험이 있으며, PR 기여는 현재 비공개 정책입니다.
- **보안 전문가 검토 필수**: LLM 특성상 할루시네이션 가능성이 있으므로 보고서의 인간 검증은 필수입니다.

---

## 5. [spmallick/learnopencv](https://github.com/spmallick/learnopencv)

> Learn OpenCV  : C++ and Python Examples

- **Stars**: 22,918
- **Language**: Jupyter Notebook
- **Topics**: ai, computer-vision, computervision, deep-learning, deep-neural-networks, deeplearning, machine-learning, opencv, opencv-cpp, opencv-library, opencv-python, opencv-tutorial, opencv3

### 한줄 요약
컴퓨터 비전·딥러닝·AI 분야의 최신 논문 및 기법을 C++와 Python 예제 코드로 직접 실습할 수 있는 OpenCV 공식 블로그 LearnOpenCV.com의 코드 저장소.

---

### 주요 기능
- **YOLO 시리즈 전체 커버**: YOLOv8~YOLO26까지 객체 탐지·세그멘테이션·포즈 추정 코드 및 커스텀 데이터 파인튜닝 가이드 제공
- **최신 VLM·LLM 실습**: Gemma 3, Qwen3, LLaVA, MedGemma, SmolVLA 등 멀티모달 모델 추론·파인튜닝 노트북 포함
- **3D 비전·NeRF·Gaussian Splatting**: DUSt3R, MASt3R, 3D Gaussian Splatting, VGGT 등 최신 3D 재구성 기법 구현
- **엣지·로보틱스**: Jetson, Raspberry Pi, Arduino 배포, ROS 2 연동, 자율주행 Carla 시뮬레이션 코드
- **RAG·에이전트 파이프라인**: GraphRAG, LightRAG, LangGraph, VideoRAG 등 프로덕션 AI 파이프라인 예제

---

### 사용 시나리오
- 컴퓨터 비전 입문자가 OpenCV 기초부터 최신 딥러닝까지 단계적으로 학습할 때
- 최신 논문(CVPR, arXiv)의 핵심 아이디어를 빠르게 실험·검증하고 싶은 연구자
- 산업 프로젝트에서 YOLO 기반 객체 탐지나 SAM 기반 세그멘테이션 PoC를 빠르게 구축할 때
- 엣지 디바이스(Jetson, Raspberry Pi) AI 배포를 처음 시도하는 엔지니어

---

### 기술 스택
- **언어**: Python (주), C++ (일부), Jupyter Notebook 기반
- **핵심 프레임워크**: OpenCV, PyTorch, TensorFlow/Keras, Hugging Face Transformers/Diffusers
- **모델 허브**: Ultralytics, Roboflow, Hugging Face, ONNX
- **아키텍처 특징**: 각 블로그 포스트별 독립 디렉터리 구조, 재현 가능한 Notebook 형식, Dropbox 보조 파일 링크 병행

---

### 주목 이유
2025년 상반기 기준 YOLO26, SAM-3, V-JEPA 2, Gemma 3n, Qwen3 등 직전 몇 주 사이 공개된 최신 모델들의 튜토리얼이 이미 포함되어 있어 **논문 발표와 실습 코드 공개 사이의 시차가 매우 짧다**. VLM·에이전트·엣지 배포가 AI 트렌드의 중심으로 부상한 시점에 해당 분야를 고르게 포괄하며, LearnOpenCV.com 블로그와 OpenCV 공식 강좌(AI Courses by OpenCV)를 연결하는 허브 역할로 지속적인 신규 유입이 이어지고 있다.

---

### 실용성 평가
**즉시 사용 가능 (★★★★☆)**. 22,900+ stars를 보유한 성숙한 레포지토리로, 각 예제가 블로그 아티클과 1:1 대응되어 맥락 이해가 쉽다. 단, 몇 가지 주의점이 있다: ① 디렉터리별로 의존성이 제각각이어서 환경 설정 비용이 높음, ② 일부 최신 노트북은 고사양 GPU(A100급)를 전제, ③ C++ 예제는 Python 대비 수가 적어 C++ 사용자는 활용 범위가 제한적. 그럼에도 최신 AI 기법의 **실험·교육 목적 레퍼런스**로는 현존 최상위권 저장소 중 하나다.

---
