# Weekly OSS Radar - 2026-08-30

> Auto-generated on 2026-08-30 05:02 KST

---

## 1. [bigskysoftware/htmx](https://github.com/bigskysoftware/htmx)

> </> htmx - high power tools for HTML

- **Stars**: 49,072
- **Language**: JavaScript
- **Topics**: hateoas, html, htmx, hyperscript, javascript, rest
- **License**: NOASSERTION

### 한줄 요약
htmx는 HTML 속성만으로 AJAX, CSS Transitions, WebSockets, Server-Sent Events를 활용해 동적인 웹 UI를 구축하는 경량 JavaScript 라이브러리입니다.

### 주요 기능
- `hx-get`, `hx-post` 등으로 모든 HTML 요소에서 HTTP 요청 실행
- `hx-swap`을 이용해 서버 응답으로 페이지의 특정 영역만 교체
- 클릭·제출 외 다양한 브라우저 이벤트를 요청 트리거로 지정
- CSS Transitions, WebSockets, Server-Sent Events 연동
- 확장 기능을 통한 동작 추가 및 사용자 정의 지원

### 사용 시나리오
관리자 화면, 검색·필터, 인라인 편집, 무한 스크롤처럼 부분 갱신이 많은 서버 렌더링 애플리케이션에 적합합니다. React나 Vue 기반 SPA를 별도로 구성하지 않고도 백엔드가 반환한 HTML 조각을 화면에 반영할 수 있어, Django·Rails·Laravel 같은 서버 중심 프레임워크와 특히 잘 어울립니다.

### 기술 스택
핵심 구현 언어는 JavaScript이며, 최소화·gzip 기준 약 14KB이고 런타임 의존성이 없습니다. README의 CDN 예시는 htmx 2.0.10을 사용하며 npm 패키지명은 `htmx.org`입니다. HATEOAS와 REST의 하이퍼미디어 원칙을 중심으로, HTML 속성이 요청·이벤트·DOM 교체 방식을 선언하는 구조입니다. 테스트에는 Mocha, Chai, Sinon을 사용합니다.

### 주목 이유
49,072 Stars를 확보한 대표적인 경량 프런트엔드 프로젝트로, 복잡한 SPA와 과도한 클라이언트 상태 관리에서 벗어나려는 흐름과 맞닿아 있습니다. 서버 렌더링의 단순성을 유지하면서 현대적인 상호작용을 구현한다는 점이 JavaScript 피로도와 웹 복잡성에 대한 대안으로 꾸준히 주목받는 핵심 이유입니다.

### 실용성 평가
CDN 스크립트 한 줄과 `hx-*` 속성만으로 시작할 수 있어 즉시 도입하기 쉽고, 2.0.10과 대규모 커뮤니티를 갖춰 성숙도도 높습니다. 다만 서버가 HTML 부분 응답을 적절히 제공해야 하며, 복잡한 오프라인 상태나 대규모 클라이언트 상태 관리가 핵심인 앱에는 SPA 프레임워크가 더 적합할 수 있습니다. 제공 정보상 라이선스가 `NOASSERTION`이므로 상업적 도입 전 저장소의 실제 라이선스 조건을 별도로 확인해야 합니다.

---

## 2. [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)

> Universal SEO skill for Claude Code. 25 sub-skills + 18 sub-agents covering technical SEO, E-E-A-T, schema, GEO/AEO, backlinks, local SEO, maps intelligence, semantic clustering, e-commerce SEO, international SEO, Google APIs, and PDF/Excel reporting. Optional DataForSEO, Firecrawl, and Banana extensions.

- **Stars**: 15,774
- **Language**: Python
- **Topics**: ai, ai-seo, claude-code, claude-code-skill, marketing-automation, open-source, seo
- **License**: MIT

### 한줄 요약
Claude Code에서 기술·콘텐츠·AI 검색·로컬·전자상거래 SEO를 병렬 분석하고 실행 계획까지 생성하는 MIT 기반 오픈소스 플러그인입니다.

### 주요 기능
- 25개 하위 스킬과 18개 전문 에이전트가 최대 15개 작업을 병렬 수행
- 기술 SEO, E-E-A-T, Core Web Vitals, Schema.org, GEO/AEO를 통합 진단
- 로컬·다국어·전자상거래 SEO, 백링크, 의미 기반 키워드 군집화 지원
- Markdown·JSON·PDF 형식의 우선순위별 보고서와 검증 가능한 개선안 생성
- Google API와 Ahrefs, DataForSEO, Firecrawl 등 8개 선택형 확장 연동

### 사용 시나리오
여러 고객 사이트를 관리하는 에이전시가 주간 점검을 자동화하거나, 사내 SEO 담당자가 경영 보고 전 기술적 회귀와 검색 노출 저하 원인을 확인할 때 유용합니다. 프리랜서는 `/seo audit`으로 신규 고객 사이트를 약 10~15분 내 진단하고, 0~100 점수와 핵심 개선 과제를 제안에 활용할 수 있습니다.

### 기술 스택
Python 3.10+와 Claude Code CLI를 기반으로 하며 Playwright Chromium, trafilatura, htmldate로 SPA 렌더링과 본문 추출을 처리합니다. 3계층 구조에서 오케스트레이터가 사이트 유형을 판별한 뒤 전문 에이전트에 작업을 분배하고 결과를 종합합니다. PDF는 WeasyPrint와 matplotlib로 생성하며, SQLite 스냅샷으로 SEO 변화를 추적합니다.

### 주목 이유
15,774 stars를 확보했으며, v2.2.5까지 빠르게 개선되고 있습니다. 최신 버전은 설치 안정성, JSON-LD, 렌더링 접근성, Google Search 및 Lighthouse 지침을 2026년 8월 25일 기준으로 갱신했습니다. v1.9.9의 39개 테스트가 v2에서 410개로 늘었고, SSRF·DNS 재바인딩 우회 사례 91개를 별도로 검증한 점도 신뢰도를 높입니다.

### 실용성 평가
핵심 기능은 무료이고 API 키 없이도 바로 사용할 수 있어 실무 도입 장벽이 낮습니다. 다만 실측 검색 성과, 백링크, AI 인용 데이터에는 Google 또는 유료 확장 계정이 필요합니다. 스크롤·상호작용 후 로딩되는 복잡한 SPA에서는 오탐 가능성이 있으며, 단일 유지관리자 중심 프로젝트이므로 중요한 권고는 Search Console이나 전문 크롤러로 교차 검증하는 편이 안전합니다.

---

## 3. [p-e-w/heretic](https://github.com/p-e-w/heretic)

> Fully automatic censorship removal for language models

- **Stars**: 28,619
- **Language**: Python
- **Topics**: abliteration, llm, transformer
- **License**: AGPL-3.0

### 한줄 요약
Heretic은 transformer 기반 언어 모델의 거부·검열 성향을 directional ablation으로 자동 완화하면서 원본 모델의 성능 손실을 최소화하는 Python 도구입니다.

### 주요 기능
- Optuna의 TPE 최적화로 거부율과 원본 모델 대비 KL divergence를 함께 최소화합니다.
- dense, multimodal, 여러 MoE 및 Qwen3.5 같은 hybrid 모델을 지원합니다.
- 하드웨어를 벤치마크해 batch size를 자동 결정하고 bitsandbytes 4-bit 양자화를 지원합니다.
- 결과 모델 저장, Hugging Face 업로드, 대화형 시험 및 표준 벤치마크를 한 흐름에서 제공합니다.
- PaCMAP 시각화와 residual geometry 지표를 통해 모델 내부 표현 연구를 지원합니다.

### 사용 시나리오
로컬 LLM 연구자가 별도 post-training 없이 모델의 과도한 응답 거부를 분석하거나 완화할 때 유용합니다. `heretic Qwen/Qwen3-4B-Instruct-2507`처럼 실행할 수 있으며, RTX 3090에서 해당 4B 모델 처리에는 기본 설정 기준 약 20~30분이 걸립니다.

### 기술 스택
Python 3.10+, PyTorch 2.2+, Hugging Face 생태계, Optuna, bitsandbytes, PaCMAP을 사용합니다. attention out-projection과 MLP down-projection 행렬을 residual direction에 직교화하며, 계층별 가중치와 보간된 direction index를 자동 탐색합니다. 의존성은 uv와 `uv.lock`으로 고정되며 라이선스는 AGPL-3.0입니다.

### 주목 이유
GitHub Stars 28,619개와 Trendshift ‘Repository of the Day’ 1위를 기록했고, 커뮤니티가 Heretic으로 공개한 모델도 5,000개를 넘었습니다. Gemma 3 12B 시험에서는 유해 프롬프트 거부를 97/100에서 3/100으로 낮추면서 KL divergence 0.16을 기록해 비교 모델의 0.45와 1.04보다 원본 특성을 잘 보존했습니다.

### 실용성 평가
설치와 기본 실행이 단순하고 자동화 수준도 높아 지원 모델에는 즉시 적용할 수 있습니다. 다만 pure state-space 등 일부 연구 아키텍처는 미지원이며 결과는 하드웨어에 따라 달라집니다. 안전장치 제거는 오용 위험과 배포 책임을 키우므로 격리된 연구 환경, 수동 품질 평가, 법적·윤리적 검토가 필요합니다.

---

## 4. [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)

> Open Multi-Agent Interactive Classroom — Get an immersive, multi-agent learning experience in just one click

- **Stars**: 22,077
- **Language**: TypeScript
- **License**: MIT

### 한줄 요약
OpenMAIC는 주제나 학습 자료를 입력하면 여러 AI 교사가 참여하는 슬라이드·퀴즈·시뮬레이션·PBL 중심의 대화형 강의를 자동 제작하는 오픈소스 교육 플랫폼입니다.

### 주요 기능
- 한 번의 프롬프트로 강의 개요와 장면을 구성하고, v1.0.0 Agent Workbench에서 대화로 전체 강의를 수정합니다.
- AI 교사와 동료가 음성 설명, 토론, 질의응답, 화이트보드 판서를 실시간으로 제공합니다.
- 3D 시각화, 시뮬레이션, 게임, 마인드맵, 온라인 프로그래밍과 PBL 활동을 생성합니다.
- PDF·Word·PowerPoint·이미지·음성·영상 등을 분석하며 `.pptx`, HTML, Classroom ZIP, MP4로 내보냅니다.
- OpenClaw를 통해 Slack·Discord·Telegram·Feishu 등 20개 이상의 메신저에서 강의를 생성합니다.

### 사용 시나리오
교사는 보유한 교안을 참여형 수업으로 빠르게 변환하고, 학습자는 어려운 개념을 AI 토론과 실험으로 탐구할 수 있습니다. 기업 교육, 자기주도 학습, 직업훈련 콘텐츠 제작에도 적합하며, 내보낸 패키지는 폐쇄망이나 오프라인 교실에서도 활용할 수 있습니다.

### 기술 스택
TypeScript 5, Next.js 16, React 19, Tailwind CSS 4, LangGraph 1.1 기반입니다. Node.js 20 이상과 pnpm 10 이상이 필요하며, PostgreSQL 영속화와 S3 저장소를 선택적으로 사용합니다. OpenAI·Anthropic·Gemini·Amazon Bedrock·Ollama 등 다양한 모델을 지원하고, FunASR·Lemonade 같은 로컬 음성·AI 환경도 연결합니다.

### 주목 이유
2026년 8월 27일 공개된 v1.0.0이 일회성 생성기를 지속적으로 지시·수정할 수 있는 Agent Workbench로 확장했습니다. 재시작 후에도 복구되는 세션, 자료 업로드, 20개 내장 skill, 공급자 중립 구조가 추가됐으며, MIT 라이선스와 22,077 Stars는 높은 관심과 빠른 확산을 보여줍니다.

### 실용성 평가
Live Demo와 Vercel·Docker 배포 경로가 있어 즉시 시험하기 좋고, 편집·내보내기·다국어 기능도 충실합니다. 다만 고급 Workbench는 PostgreSQL과 명시적인 모델 라우팅이 필요하며, 기본 개발용 persistence token은 사용자 격리를 제공하지 않으므로 공개 서비스에서는 별도 인증 구현이 필수입니다. AI 결과의 사실성, API 비용, 미디어 생성 자원도 운영 전에 검증해야 합니다.

---

## 5. [every-app/open-seo](https://github.com/every-app/open-seo)

> Open source alternative to Semrush and Ahrefs

- **Stars**: 14,554
- **Language**: TypeScript
- **Topics**: backlink-analysis, google-search-console-mcp, keyword-research, mcp, seo, seo-tools, site-audit
- **License**: MIT

### 한줄 요약
OpenSEO는 Semrush·Ahrefs의 복잡한 구독형 모델을 대신해, 사용자가 직접 제어하고 AI 에이전트와 연동할 수 있는 오픈소스 올인원 SEO 도구입니다.

### 주요 기능
- 키워드 조사와 검색 순위 추적
- 경쟁사 분석 및 backlink 탐색
- 기술적 SEO 문제를 찾는 site audit
- AI 검색 환경에서의 브랜드 노출도 분석
- MCP와 Agent Skills를 통한 SEO 작업 자동화

### 사용 시나리오
개인 개발자나 소규모 마케팅 팀이 키워드 발굴, 경쟁 사이트 조사, 순위 모니터링을 하나의 도구에서 수행할 때 적합합니다. Claude Code, OpenClaw, Hermes 같은 AI 에이전트에 MCP 서버를 연결하면 SEO 데이터를 바탕으로 반복 분석과 보고서 작성도 자동화할 수 있습니다. 기존 제품의 높은 구독료가 부담되거나 자체 워크플로를 만들고 싶은 사용자에게 특히 유용합니다.

### 기술 스택
주 언어는 TypeScript이며, 현대적인 웹 UI와 SEO 워크플로, MCP 서버, 재사용 가능한 Agent Skills로 구성됩니다. 실제 SEO 데이터는 DataForSEO API를 통해 가져옵니다. 개인 테스트용 Docker 배포와 팀·다중 기기 사용에 적합한 Cloudflare 배포를 지원하며, 라이선스는 MIT입니다.

### 주목 이유
현재 14,554 stars를 확보했으며, `seo-tools`, `keyword-research`, `backlink-analysis`, `mcp` 등의 주제를 결합합니다. 생성형 AI 에이전트가 전문 데이터를 직접 활용하는 흐름과 맞물려, 단순한 Semrush·Ahrefs 복제보다 “AI가 실행하는 SEO 도구”라는 점이 차별점입니다. 소스 수정과 자체 호스팅이 가능하다는 점도 빠른 관심 확산에 기여한 것으로 보입니다.

### 실용성 평가
핵심 워크플로와 배포 문서가 마련되어 있어 즉시 시험할 수 있고, 공식 호스팅은 무료 체험 후 월 $10입니다. 자체 호스팅 시 구독료는 없지만 DataForSEO API 키와 사용량별 비용이 필요합니다. 호스팅 서비스는 DataForSEO 요청 비용에 28%를 추가합니다. 다만 외부 API 의존성, 운영·보안 관리 부담, Railway·Coolify·Dokploy 배포 편의성이 아직 개선 중이라는 점은 도입 전에 확인해야 합니다.

---
