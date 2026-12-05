# Weekly OSS Radar - 2026-12-06

> Auto-generated on 2026-12-06 05:02 KST

---

## 1. [Niko1221/Strata](https://github.com/Niko1221/Strata)

> Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware.

- **Stars**: 51,853
- **Language**: C++
- **License**: MIT

### 한줄 요약
Strata는 Windows·Linux·Mac의 일반 소비자용 하드웨어(Intel, AMD, Nvidia, Apple)에서 대형 AI 모델을 원클릭으로 설치해 로컬 실행하는 MIT 라이선스 C++ 추론 엔진입니다.

### 주요 기능
- 데스크톱 앱(`Strata-0.2.28`, Windows/Linux/Mac)과 터미널 앱(`strata launch`)을 제공하며, 첫 실행 때 GPU에 맞는 엔진을 자동으로 내려받습니다.
- Qwen4-35B-A3B, Qwen3.8-Flash-Next, Tencent Hy4-Flash, Inkling 2 Mini 등의 모델을 Strata 자체 양자화 팩이나 Unsloth GGUF로 지원합니다. 예를 들어 Strata Compact는 11.49GB로 12GiB GPU용입니다.
- 6GiB GPU 또는 16GiB Mac에서도 모델 실행을 시작할 수 있고, 메모리가 많을수록 빨라집니다.
- OpenAI·Anthropic 호환 API를 제공해 `strata connect`로 Claude Code, Codex CLI, OpenCode, OpenClaw 등과 연결할 수 있습니다.
- 모델 활동, 속도, 메모리를 보여주는 터미널 모니터와 Docker·소스 빌드를 지원합니다.

### 사용 시나리오
- 계정이나 클라우드 비용 없이 개인 PC에서 채팅, 코딩, 이미지 작업을 하는 경우
- 코딩 에이전트의 백엔드를 로컬 모델로 바꿔 프라이버시를 지키려는 경우
- RTX 20~50 시리즈, Radeon RX 7000/9000, Apple Silicon, Strix Halo, DGX Spark 같은 장비에서 대형 MoE 모델을 돌려보는 경우

### 기술 스택
- 핵심 엔진은 C++이고, 앱은 별도 호스트 UI(`app/host`)를 갖춘 데스크톱 구조입니다.
- 백엔드는 CUDA(NVIDIA), HIP(AMD), Intel Arc(Linux), Metal(Apple)을 지원합니다.
- 모델 포맷은 GGUF 계열 양자화(Q2_0~Q8_0, IQ, UD-Q4_K_XL)와 NVFP4이며, 모델은 Hugging Face에서 배포합니다.
- 라이선스는 MIT입니다.

### 주목 이유
Star가 51,853개로 매우 빠르게 늘고 있습니다. 로컬 LLM 수요가 커지고, 35B급 MoE 모델이 소비자 GPU에서 돌아간다는 점과 설치 난이도를 낮춘 원클릭 UX가 주목받는 이유로 보입니다. 에이전트형 코딩 도구와의 호환도 트렌드에 맞습니다.

### 실용성 평가
앱, 설치 스크립트, 하드웨어별 가이드가 갖춰져 있어 바로 써볼 수 있습니다. 다만 버전이 0.2.x라서 아직 초기 단계입니다. AMD RX 6000은 실험적 지원이고, Intel Arc는 Linux만 됩니다. 대형 모델은 용량(11~28GB)과 RAM·VRAM 요구량이 큽니다. 성능은 하드웨어와 양자화 수준에 따라 달라지므로 커뮤니티 벤치마크를 확인하세요. 설치 스크립트를 `curl | sh` 방식으로 실행하므로 출처를 확인하는 편이 안전합니다.

---

## 2. [ever-co/gauzy](https://github.com/ever-co/gauzy)

> Ever® Gauzy™ - Open Business Management Platform (ERP/CRM/HRM/ATS/PM) - https://gauzy.co

- **Stars**: 8,926
- **Language**: TypeScript
- **Topics**: accounting, billing, bookkeeping, crm, crm-platform, erp, expenses, hr, human-resources, invoices, invoicing, issue-tracker, payroll, productivity, project-management, salary, team-management, time-tracker, time-tracking, timetracking
- **License**: AGPL-3.0

### 한줄 요약
Ever® Gauzy™는 ERP, CRM, HRM, ATS, 프로젝트 관리, 시간·생산성 추적을 하나로 묶은 오픈소스 비즈니스 관리 플랫폼입니다. TypeScript로 작성됐고, 라이선스는 AGPL-3.0, star는 약 8,926개입니다.

### 주요 기능
- **HRM·시간 추적**: 직원 관리, 온보딩, 타임시트, 스크린샷과 활동 모니터링을 지원합니다.
- **CRM·영업**: 고객과 리드 관리, 영업 파이프라인, 제안서 기능이 있습니다.
- **재무·ERP**: 회계, 인보이스, 견적, 결제, 수입·지출, 재고와 공급망을 다룹니다.
- **프로젝트·목표 관리**: 작업 관리와 Goals/KPI/OKR을 제공합니다.
- **확장성**: Headless API, Upwork·HubStaff 연동, 다국어, 다중 통화, 역할·권한 관리를 갖췄습니다.

### 사용 시나리오
프리랜서 에이전시, 스튜디오, 사내 팀, 온디맨드 사업체가 직원의 근무 시간, 고객, 청구, 프로젝트를 한곳에서 관리할 때 쓸 수 있습니다. 소규모 조직은 Gauzy Server나 Desktop App으로 시작하면 됩니다. 직원은 Desktop Timer App으로 시간만 기록할 수도 있습니다.

### 기술 스택
- **언어·프레임워크**: TypeScript, NestJS(백엔드), Angular와 RxJS(프론트엔드, Ngx-admin 기반), Nx/Lerna 모노레포를 씁니다.
- **ORM·DB**: TypeORM, MikroORM, Knex를 쓰고 SQLite(기본), PostgreSQL(운영 권장), MySQL을 지원합니다.
- **인프라 연동**: Redis, OpenSearch, MinIO, Jitsu, Cube, Zipkin을 선택적으로 붙일 수 있습니다.
- **배포**: Docker Compose, Kubernetes, DigitalOcean, Caddy(자동 HTTPS) 등을 지원합니다. Node.js 26 이상이 필요합니다.

### 주목 이유
오픈소스 올인원 ERP/업무 관리 도구에 대한 수요가 크고, Trendshift 트렌딩 배지를 달고 있습니다. 최근 README에는 운영 환경 보안 강화가 많이 반영됐습니다. JWT 시크릿과 데모 비밀번호가 기본값이면 기동을 거부하고, 로그인 rate limit과 계정 잠금도 추가됐습니다. 에이전트형 런타임인 Ever Works, 그리고 Ever Teams와 함께 생태계를 넓히는 중입니다.

### 실용성 평가
기능 범위가 넓고 배포 옵션이 다양해서 바로 시험해 볼 수 있습니다. 데모는 `docker-compose.demo.yml`로 실행하면 됩니다. 다만 SaaS(app.gauzy.co)는 아직 Alpha 상태입니다. 운영에 쓰려면 시크릿과 비밀번호 설정, Redis와 worker 구성이 필수라서 초기 설정이 복잡합니다. AGPL-3.0이고 Enterprise 라이선스가 따로 있어서 상용 사용 전에 라이선스를 검토해야 합니다. 기능이 많은 만큼 모듈별 완성도 편차도 확인해야 합니다.

---

## 3. [thesysdev/openui](https://github.com/thesysdev/openui)

> The Open Standard for Generative UI

- **Stars**: 18,046
- **Language**: TypeScript
- **Topics**: ag-ui, agent, agents, ai, generative-ui, javascript, langchain, llm, mastra, react
- **License**: MIT

### 한줄 요약
OpenUI는 LLM이 스트리밍으로 UI를 생성하도록 설계된 토큰 효율적인 언어 "OpenUI Lang"과 이를 렌더링하는 런타임을 제공하는, 프레임워크 독립적인 Generative UI 오픈 표준 프레임워크입니다(MIT, ★18,046).

### 주요 기능
- **OpenUI Lang**: 스트리밍에 최적화된 간결한 UI 생성 언어로, JSON 대비 최대 67% 적은 토큰을 사용합니다.
- **컴포넌트 라이브러리 기반 프롬프트 생성**: 허용한 컴포넌트(Zod 스키마)에서 시스템 프롬프트를 자동 생성합니다.
- **스트리밍 렌더러**: 토큰이 도착하는 대로 React, Vue, Svelte, Angular에서 점진적으로 렌더링합니다.
- **내장 컴포넌트·채팅 UI**: 차트, 폼, 테이블, 레이아웃과 즉시 사용 가능한 채팅 인터페이스(`@openuidev/react-ui`)를 제공합니다.
- **통합 패키지**: LangChain/LangGraph(AG-UI), assistant-ui, React Email, A2UI, CLI 등 16개 이상의 패키지를 제공합니다.

### 사용 시나리오
AI 어시스턴트나 코파일럿이 텍스트 대신 차트, 폼, 대시보드를 동적으로 보여주어야 할 때 유용합니다. LLM이 생성한 이메일 HTML 내보내기, CDN/iframe 임베드(`browser-bundle`)에도 쓸 수 있습니다. 시작은 `npx @openuidev/cli@latest create --name genui-chat-app` 한 줄이면 됩니다.

### 기술 스택
TypeScript 모노레포 구조입니다. 프레임워크 독립 코어(`lang-core`: 파서, 프롬프트 생성, 런타임 평가)를 중심으로 React, Vue 3, Svelte 5, Angular 런타임이 올라갑니다. 컴포넌트 계약은 Zod로 정의하고, 서버 쪽에는 `@openuidev/server`와 OpenUI Gateway, 관찰성(observability) 패키지가 있습니다.

### 주목 이유
Vercel json-render, Google A2UI, CopilotKit 등이 경쟁하는 Generative UI 분야에서, 벤치마크상 Vercel JSON 대비 -52.8%, Thesys C1 JSON 대비 -51.7%의 토큰을 절감하고(7개 시나리오, tiktoken 기준) 지연도 줄입니다(60 tok/s 기준 4.9초 vs 14.2초). 에이전트 프레임워크 확산과 AG-UI 생태계 성장이 맞물려 Trendshift에도 올랐습니다.

### 실용성 평가
CLI 스캐폴딩, 문서, 플레이그라운드, 쿡북, Agent Skill이 갖춰져 있어 도입 장벽이 낮습니다. 다만 비교표와 벤치마크는 프로젝트 측이 직접 게시한 수치이므로 독립 검증이 필요합니다. 패키지 수가 많고 새로운 언어를 학습해야 하며, Vue/Svelte/Angular 런타임은 React보다 성숙도가 낮을 수 있습니다. README 하단의 라이선스 문구는 `LICENSE` 파일 참조 형태이므로, 도입 전에 확인하세요. 또한 OpenUI 이름을 쓰는 암호화폐는 공식 프로젝트와 무관합니다.

---

## 4. [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm)

> Self-hostable CRM template for WhatsApp — shared inbox, contacts, sales pipelines, broadcasts, and no-code automations. Fork it, brand it, host it.

- **Stars**: 3,208
- **Language**: TypeScript
- **Topics**: crm, crm-template, mcp-server, nextjs, no-code, open-source-crm, sales-pipeline, self-hosted, shared-inbox, supabase, team-inbox, typescript, whatsapp, whatsapp-business-api, whatsapp-cloud-api, whatsapp-crm
- **License**: MIT

### 한줄 요약
wacrm은 공식 WhatsApp Business API(Cloud API) 위에서 공유 인박스, 영업 파이프라인, 브로드캐스트, 노코드 자동화를 제공하는 MIT 라이선스의 셀프호스팅 WhatsApp CRM 템플릿입니다.

### 주요 기능
- **공유 인박스**: 여러 상담원이 하나의 번호를 함께 운영하며, 대화별 담당자 배정·상태·메모를 지원합니다.
- **연락처·파이프라인**: 태그, 커스텀 필드, CSV 임포트, 중복 제거를 제공하고 Kanban 방식 딜을 대화와 연결합니다.
- **브로드캐스트·자동화**: Meta 승인 템플릿으로 발송하고 전달·읽음을 추적합니다. 비주얼 빌더로 트리거, 조건 분기, 대기, 웹훅을 구성합니다.
- **AI 답변 어시스턴트**: OpenAI 또는 Anthropic 키를 직접 연결해 쓰며, 지식베이스 기반 자동응답과 사람 상담원 핸드오프를 지원합니다. pgvector 시맨틱 검색도 가능합니다.
- **Public REST API(`/api/v1`)와 MCP 서버**: Claude, Cursor 등 AI 도구에서 CRM을 제어할 수 있습니다. 기본은 읽기 전용이고 쓰기는 옵트인입니다.

### 사용 시나리오
소규모 팀이나 에이전시가 Kommo, Trengo, WATI 같은 좌석당 과금 SaaS를 대체하려는 경우에 적합합니다. 고객 데이터를 자체 Supabase에 보관해야 하는 곳에서 쓸 수 있습니다. 고객 문의 응대, 영업 딜 관리, 프로모션 일괄 발송, 키워드 기반 자동 응답을 한 곳에서 처리할 수 있습니다. 브랜딩을 바꿔 고객사용 CRM으로 재배포하는 용도도 가능합니다.

### 기술 스택
- Next.js 16(App Router), React 19, TypeScript, Tailwind v4
- Supabase(Postgres, Auth, Storage, RLS)
- Meta Cloud API
- 보안: AES-256-GCM 토큰 암호화, 모든 테이블 RLS, HMAC 검증 웹훅, CSP, 레이트 리밋
- UI는 영어·한국어·포르투갈어·스페인어를 지원하고, Docker 배포도 가능합니다.

### 주목 이유
Star가 3,208개로 빠르게 늘고 있습니다. 좌석당 과금 SaaS의 대안이라는 점, MCP 서버와 BYOK AI 어시스턴트처럼 AI 에이전트 흐름에 맞는 기능이 있다는 점, 한국어 UI를 기본 지원한다는 점이 주목받는 배경으로 보입니다.

### 실용성 평가
README 기준으로는 하루 안에 구축할 수 있고, Hostinger나 Vercel, Docker 등으로 배포할 수 있습니다. 다만 "제품이 아닌 템플릿"을 표방하므로 업스트림 기여나 장기 지원은 기대하기 어렵습니다. 운영하려면 Supabase 마이그레이션, Meta 비즈니스 인증, 템플릿 승인 같은 설정을 직접 해야 합니다. 이 분석은 README만 읽고 작성했으므로, 실제 코드 품질과 성숙도는 직접 검증해야 합니다. README에 Hostinger 추천 링크(레퍼럴)가 있다는 점도 감안해야 합니다.

---

## 5. [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)

> A guide on how to use the Figma MCP server

- **Stars**: 2,356
- **Language**: Python

### 한줄 요약
`figma/mcp-server-guide`는 Figma 디자인 컨텍스트를 AI 코딩 에이전트에 제공하는 Figma MCP 서버(`https://mcp.figma.com/mcp`)의 설정 방법과 모범 사례를 정리한 공식 가이드 레포(Stars 2,356)입니다.

### 주요 기능
- **캔버스 쓰기**(원격 서버 전용): 에이전트가 프레임, 컴포넌트, 변수, auto layout을 직접 생성·수정합니다.
- **코드 생성**: 선택한 프레임에서 `get_design_context`로 React + Tailwind 구조를 얻고, 이를 다른 프레임워크로 변환합니다.
- **디자인 컨텍스트 추출**: `get_variable_defs`로 색상·간격·타이포 변수를 가져옵니다.
- **Code Connect**: 실제 코드베이스 컴포넌트를 재사용하게 합니다.
- **보조 기능**: `generate_image`로 플레이스홀더 이미지를 만들고, 웹페이지를 Figma 디자인으로 변환합니다(롤아웃 중). Make 프로젝트 컨텍스트도 가져올 수 있습니다.

### 사용 시나리오
Figma 프레임 링크를 복사해 Cursor나 Claude Code에 "이 디자인을 구현해줘"라고 요청하면 됩니다. 디자인 시스템 기반 UI 개발, PRD를 FigJam 계획 보드로 바꾸기, UI 녹화 영상을 스토리보드로 만들기(workflow-skills) 같은 작업에 쓸 수 있습니다.

### 기술 스택
- 레포 언어는 Python으로 표기되지만 실체는 문서와 스킬 중심입니다.
- Streamable HTTP 기반 원격 MCP 서버를 사용하고, 서버 구성은 JSON입니다.
- VS Code(GitHub Copilot 필요), Cursor(`/add-plugin figma`), Claude Code(`claude plugin install figma@claude-plugins-official`), Gemini CLI 확장을 지원합니다.
- Agent Skills와 규칙 파일로 출력 품질을 제어합니다.

### 주목 이유
AI 에이전트가 디자인과 코드를 오가는 흐름이 확산되고 있습니다. Figma가 읽기 중심에서 캔버스 쓰기(현재 베타, 무료)로 확장했고, 에이전트 플러그인과 스킬 생태계를 공식 지원하면서 관심이 커졌습니다.

### 실용성 평가
- 설정이 간단해서 바로 써볼 수 있습니다.
- 스킬은 베타 단계이고, 캔버스 쓰기는 향후 사용량 기반 유료로 전환될 예정입니다.
- Starter 플랜이나 View/Collab 좌석은 월 6회 호출로 제한됩니다. Dev/Full 좌석은 분당 제한이 있고 REST API Tier 1과 같습니다.
- 대형 선택 영역은 작게 나누고, 변수·시맨틱 레이어명·Code Connect를 갖춰야 결과가 좋습니다.
- 코드 자체보다 Figma 계정과 플랜 조건이 도입의 핵심입니다.

---
