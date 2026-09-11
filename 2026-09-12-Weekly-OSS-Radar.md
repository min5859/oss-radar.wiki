# Weekly OSS Radar - 2026-09-12

> Auto-generated on 2026-09-12 05:02 KST

---

## 1. [reactive-resume/app](https://github.com/reactive-resume/app)

> A one-of-a-kind resume builder that keeps your privacy in mind. Completely secure, customizable, portable, open-source and free forever. Try it out today!

- **Stars**: 42,487
- **Language**: TypeScript
- **Topics**: agent-skills, ai, dsh-plugin, hacktoberfest, javascript, mcp-server, react, resume-builder, self-hosted, typescript
- **License**: MIT

### 한줄 요약
Reactive Resume은 개인정보 보호와 데이터 소유권을 중시하며, 이력서 작성·공유·내보내기와 자체 호스팅을 지원하는 무료 오픈소스 이력서 제작 도구입니다.

### 주요 기능

- 입력 내용을 즉시 반영하는 미리보기와 드래그 앤 드롭 섹션 정렬, Rich Text Editor를 제공합니다.
- 15개 템플릿에서 색상·글꼴·간격을 조정하고 A4 또는 Letter 규격을 선택할 수 있습니다.
- PDF·JSON·DOCX 내보내기와 JSON Resume 가져오기를 지원합니다.
- OpenAI·Google Gemini·Anthropic Claude 연동, 다국어, 고유 링크 공유 기능을 제공합니다.
- 추적·광고 없이 운영되며 데이터 전체 내보내기와 즉시 영구 삭제가 가능합니다.

### 사용 시나리오
구직자는 계정 없이 빠르게 이력서를 만들고 PDF로 제출하거나, 지원 대상에 맞춘 여러 버전을 관리할 수 있습니다. 조직은 Docker로 내부 서버에 배포해 민감한 경력 데이터를 직접 통제할 수 있으며, 개발자는 MIT 라이선스를 활용해 채용 서비스나 커리어 플랫폼에 맞게 확장할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 TanStack Start, React 19, Vite, Node.js를 기반으로 합니다. PostgreSQL과 Drizzle ORM, ORPC, Better Auth를 사용하고, UI는 Tailwind CSS와 Base UI, 상태 관리는 Zustand와 TanStack Query로 구성됩니다. Docker 배포와 AMD64·ARM64 이미지를 지원하며, v5.1.0부터 `@react-pdf/renderer`가 클라이언트에서 PDF를 생성해 Browserless나 Chromium이 필요 없습니다.

### 주목 이유
42,487 Stars를 확보한 대형 프로젝트로, 무료·무광고·자체 호스팅이라는 차별점에 AI 연동까지 결합했습니다. 저장소가 `reactive-resume/app`으로 이전되고 GHCR의 `v5.3.0` 이미지가 제공되면서 배포 경로와 최신 아키텍처가 정비된 점도 최근 관심을 끌 만한 요소입니다.

### 실용성 평가
공식 웹 서비스는 즉시 사용할 수 있고 자체 호스팅도 `docker compose up -d`로 시작할 수 있어 실용성이 높습니다. 인증, 2단계 인증, Passkey, 문서화까지 갖춰 성숙한 편입니다. 다만 자체 운영 시 PostgreSQL, 선택적 SeaweedFS, 인증·백업·업그레이드를 직접 관리해야 하며, 저장소 이전 전의 오래된 문서와 컨테이너 경로를 혼동하지 않도록 주의해야 합니다.

---

## 2. [Sonarr/Sonarr](https://github.com/Sonarr/Sonarr)

> Smart PVR for newsgroup and bittorrent users.

- **Stars**: 15,704
- **Language**: C#
- **License**: GPL-3.0

### 한줄 요약

Sonarr는 Usenet과 BitTorrent를 이용해 TV 시리즈의 신규·누락 에피소드를 자동으로 탐색하고 내려받아 정리하는 오픈소스 PVR입니다.

### 주요 기능

- 여러 RSS 피드를 감시하여 새로운 에피소드를 자동으로 탐지하고 다운로드합니다.
- 기존 라이브러리를 스캔해 누락된 에피소드를 찾고 보완할 수 있습니다.
- DVD급 파일을 Blu-Ray급으로 교체하는 식의 자동 품질 업그레이드를 지원합니다.
- 다운로드 실패 시 다른 릴리스를 재시도하며, 수동 검색으로 자동 선택에서 제외된 이유도 확인할 수 있습니다.
- 에피소드 이름 변경과 Kodi·Plex·SABnzbd·NZBGet 연동을 제공합니다.

### 사용 시나리오

홈 서버나 NAS에서 TV 시리즈 라이브러리를 지속적으로 관리할 때 유용합니다. 사용자가 원하는 작품과 품질 기준을 설정하면 Sonarr가 새 에피소드 확인, 다운로드 클라이언트 전달, 파일명 정리, 미디어 서버 라이브러리 갱신까지 자동화합니다. 이미 많은 파일을 보유한 환경에서는 누락분 검색과 고품질 파일로의 교체에도 활용할 수 있습니다.

### 기술 스택

주요 언어는 C#이며 Windows, Linux, macOS, Raspberry Pi 등 다양한 플랫폼을 지원합니다. RSS 기반 릴리스 감시, 다운로드 클라이언트 연동, 파일 및 라이브러리 관리가 결합된 서비스형 아키텍처이며 웹 UI와 API도 제공합니다. 라이선스는 GNU GPL v3이고, 저작권 표기는 2010~2025년입니다.

### 주목 이유

GitHub Star 15,704개를 확보한 장수 프로젝트로, 개인 미디어 서버와 셀프호스팅 생태계에서 높은 인지도를 보여줍니다. Plex·Kodi 및 대표 Usenet 클라이언트와의 폭넓은 통합, 여러 운영체제 지원, 자동화 완성도가 꾸준한 관심의 배경입니다. 다만 제공된 정보만으로 이번 주의 구체적인 Star 증가량이나 신규 릴리스 효과까지 확인되지는 않습니다.

### 실용성 평가

핵심 기능과 설치 문서, Wiki, API 문서, Discord·포럼 등 지원 채널이 갖춰져 있어 즉시 운영 가능한 성숙한 프로젝트입니다. 특히 반복적인 영상 정리 작업을 크게 줄일 수 있습니다. 다만 다운로드 소스와 클라이언트는 별도로 구성해야 하며, 콘텐츠 이용 시 지역별 저작권과 서비스 약관을 준수해야 합니다. GPL v3 기반이므로 수정·재배포 시 라이선스 의무도 확인해야 합니다.

---

## 3. [corsairdev/corsair](https://github.com/corsairdev/corsair)

> Connect your users to their apps

- **Stars**: 11,304
- **Language**: TypeScript
- **Topics**: agentic-ai, agents, ai, ai-agents, aiagents, api-integration, corsair, developer-tools, function-calling, integrations, javascript, llm, managed-oauth, mcp, oauth, oauth2, typescript, unified-api
- **License**: NOASSERTION

### 한줄 요약
Corsair는 AI agent, 백엔드 서비스, 멀티테넌트 대시보드가 다양한 외부 앱과 연결되도록 통합 API와 OAuth 관리를 제공하는 오픈소스 플랫폼입니다.

### 주요 기능
- REST API 기반으로 agent뿐 아니라 일반 백엔드와 사용자용 대시보드에서도 동일한 통합 계층 제공
- 서로 다른 외부 API를 일관된 문법으로 호출할 수 있는 unified API 지원
- 여러 서비스의 adapter를 프로젝트 측에서 유지해 반복적인 glue code 최소화
- self-hosting을 지원하며 사용자 token과 데이터에 대한 통제권 보장
- 관리형 Hub를 통해 OAuth token 갱신과 webhook 운영 지원

### 사용 시나리오
여러 SaaS를 오가는 AI agent를 만들거나, 고객이 자신의 업무 앱을 연결하는 멀티테넌트 제품을 개발할 때 적합합니다. MCP 전용 도구와 달리 동일한 연동 기능을 function calling, 서버 자동화, 웹 대시보드에서 함께 사용할 수 있어 통합 로직의 중복을 줄일 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 JavaScript 생태계를 기반으로 합니다. 핵심 구조는 REST API와 integration adapter 계층으로 이루어지고, OAuth/OAuth2, webhook, MCP 및 LLM agent 연동을 다룹니다. npm 패키지를 제공하며 core library, 문서, 개발 도구, integration plugin을 외부 기여로 확장하는 구조입니다.

### 주목 이유
현재 **11,304 stars**를 확보했으며, agentic AI와 MCP 확산으로 여러 외부 서비스를 안전하게 연결하려는 수요가 커진 흐름에 부합합니다. 특히 MCP에 한정하지 않고 agent와 기존 애플리케이션이 같은 통합 계층을 재사용하게 한 점, self-hosting과 managed OAuth를 함께 제시한 점이 차별점입니다.

### 실용성 평가
명확한 사용 모델과 npm 배포, 기여 절차, 데모 및 managed Hub가 있어 실제 제품의 통합 기반으로 시험하기 좋습니다. 다만 README만으로 지원 integration 목록, 운영 규모, 보안 감사 여부와 API 안정성은 확인하기 어렵습니다. 라이선스는 README와 LICENSE에서 **Apache License 2.0**으로 안내하지만 제공된 메타데이터는 **NOASSERTION**이므로 도입 전 LICENSE 원문과 각 plugin의 조건을 확인해야 합니다.

---

## 4. [jihe520/MathModelAgent](https://github.com/jihe520/MathModelAgent)

> 🤖📐专为数学建模设计的 Agent & skills ,自动完成数学建模，生成一份完整的可以直接提交的论文。 An Agent Designed for Mathematical Modeling ,Automatically complete mathmodel and generate a complete paper ready for submission.

- **Stars**: 4,827
- **Language**: Python
- **Topics**: agent, llm, mathmodel, skills

### 한줄 요약
MathModelAgent는 수학 문제 분석부터 모델 선택, 코드 실행, 시각화, 논문 작성·검수까지 자동화하여 제출 가능한 PDF를 생성하는 Python 기반 수학 모델링 Agent입니다.

### 주요 기능
- `/1start-mathmodel` 명령으로 분석·모델링·코딩·논문 작성을 연결하는 SKILLS 기반 워크플로
- Jupyter 로컬 실행과 E2B·Daytona 클라우드 Code Interpreter 지원
- MCM/ICM, 국赛, 华数杯 등 17종 Typst 논문 템플릿과 9단계 자동 검수 제공
- LiteLLM을 통한 다중 LLM 연결 및 작업별 모델 지정
- 문제 풀이, 코드 작성, 논문 집필 역할을 분리한 multi-agent 구성

### 사용 시나리오
수학 모델링 대회에서 제한된 시간 안에 문제를 구조화하고, AHP·TOPSIS·ARIMA·GA 같은 기법을 선택해 계산 코드와 그래프, 최종 논문 초안을 만드는 데 적합합니다. 연구자가 반복적인 분석·문서화 작업을 줄이거나 기존 결과를 Typst PDF로 정리할 때도 활용할 수 있습니다.

### 기술 스택
핵심 언어는 Python이며 Jupyter, LiteLLM, Typst를 사용합니다. 개발자용 WebUI는 Node.js·pnpm 기반 프런트엔드와 Uvicorn으로 실행되는 백엔드, Redis로 구성됩니다. 실행 방식은 데스크톱 앱, Docker, 로컬 배포를 지원하며 Claude Code·Codex·Pi 같은 Harness에서 독립 Skill을 조합하는 구조입니다.

### 주목 이유
4,827 stars를 확보한 가운데, 범용 Agent 프레임워크를 직접 구축하는 방식에서 Harness와 재사용 가능한 SKILLS 중심 구조로 전환한 점이 최근 Agent 생태계 흐름과 맞닿아 있습니다. 설치 부담을 줄인 macOS·Windows 데스크톱판과 17종 대회 템플릿도 접근성을 높입니다.

### 실용성 평가
초안 작성과 반복 작업 자동화에는 즉시 활용할 만하지만 README가 스스로 “실험 단계”라고 밝히며, HIL·RAG·Tavily 검색·Evaluator·Fallback은 설명상 제공 기능과 실제 로드맵 상태가 엇갈립니다. 생성 결과의 수식·수치·인용은 반드시 사람이 검증해야 하며, 저자도 현 수준으로 대회 수상을 보장할 수 없다고 명시합니다. 별도 표준 라이선스가 제시되지 않고 개인 무료·상업 이용 금지 조건이 있으므로 상업적 활용 전 저자 허가가 필요합니다.

---

## 5. [armory3d/armorpaint](https://github.com/armory3d/armorpaint)

> Graphics Creation Tools

- **Stars**: 4,683
- **Language**: C
- **Topics**: 3d, armorpaint, painting, texturing, tool
- **License**: NOASSERTION

### 한줄 요약
ArmorPaint는 3D 모델에 PBR 기반 텍스처를 직접 페인팅하고 제작할 수 있는 크로스플랫폼 그래픽 도구입니다.

### 주요 기능
- 3D 에셋을 대상으로 PBR 텍스처 페인팅 작업 지원
- Windows, Linux, macOS, Android, iOS 등 다양한 플랫폼용 네이티브 빌드 제공
- WASM 타깃을 통한 웹 환경용 빌드 지원
- locale JSON 생성으로 다국어 인터페이스 확장 가능
- C23 `#embed`를 활용한 데이터 파일 내장 지원

### 사용 시나리오
게임·애니메이션·제품 시각화용 3D 모델에 재질과 텍스처를 제작할 때 활용할 수 있습니다. 상용 바이너리를 구매해 바로 사용하거나, 그래픽 도구 개발자와 스튜디오가 소스 코드를 직접 빌드하여 자체 파이프라인 및 플랫폼에 맞게 수정하는 방식에 적합합니다.

### 기술 스택
주요 언어는 C이며 자체 `base/make` 빌드 도구를 중심으로 구성됩니다. Windows에서는 Visual Studio와 clang tools, Linux에서는 clang 및 별도 의존성, macOS·iOS에서는 Xcode, Android에서는 Android Studio가 필요합니다. x64와 arm64를 모두 다루며 WASM도 지원합니다. 데이터 내장 기능에는 clang 19 이상과 C23 `#embed` 지원이 요구됩니다.

### 주목 이유
현재 4,683 Stars를 확보했으며 `3d`, `painting`, `texturing` 분야에서 주목받는 오픈소스 기반 제작 도구입니다. 고가의 전문 3D 텍스처링 소프트웨어를 대체하거나 내부 제작 환경에 맞게 확장하려는 수요와 맞물려 관심을 끌 만합니다. 데스크톱뿐 아니라 모바일과 웹까지 폭넓게 빌드할 수 있다는 점도 차별점입니다.

### 실용성 평가
기능 목적과 빌드 절차는 비교적 명확하지만, 저장소가 개발자용이며 안정성을 보장하지 않는다고 명시되어 있어 일반 사용자가 즉시 도입하기에는 진입 장벽이 있습니다. 배포 바이너리는 프로젝트 후원을 위해 유료로 제공되므로 안정적인 사용이 목적이라면 공식 바이너리가 적합합니다. 직접 빌드할 경우 플랫폼별 툴체인과 의존성 관리가 필요하며, 라이선스가 `NOASSERTION`으로 표시되어 있으므로 수정·재배포 전 실제 라이선스 조건을 반드시 확인해야 합니다.

---
