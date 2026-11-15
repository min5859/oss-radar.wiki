# Weekly OSS Radar - 2026-11-16

> Auto-generated on 2026-11-16 05:02 KST

---

## 1. [ggml-org/ggml](https://github.com/ggml-org/ggml)

> Tensor library for machine learning

- **Stars**: 15,865
- **Language**: C++
- **Topics**: machine-learning
- **License**: MIT

### 한줄 요약
`ggml`은 의존성 없는 순수 C/C++로 작성된, 단순하고 이식성이 높으며 효율적인 머신러닝용 텐서 라이브러리입니다. `llama.cpp` 등 로컬 LLM 추론의 기반 엔진으로 쓰입니다.

### 주요 기능
- 외부 의존성이 없는 Plain C/C++ 구현
- x86, ARM, RISC-V, LoongArch, PowerPC, s390x, WebAssembly를 지원하는 크로스 플랫폼
- x86, ARM, RISC-V용 SIMD 최적화 커널
- CPU, GPU, NPU, 브라우저를 아우르는 폭넓은 백엔드 지원
- 2~8비트 정수 양자화와 MXFP4, NVFP4 마이크로스케일링 포맷 지원
- 런타임 중 메모리 할당이 0회

### 사용 시나리오
- 노트북, 모바일, 임베디드 기기에서 대규모 모델을 로컬로 추론할 때
- GPU 없이 CPU만으로 가벼운 ML 추론 기능을 앱에 내장할 때
- WebAssembly로 브라우저에서 모델을 실행할 때
- GGUF 포맷으로 모델을 배포하고 양자화해 메모리를 절감할 때

### 기술 스택
- 언어는 C/C++(레포 주 언어 C++)이고 빌드는 CMake를 사용합니다.
- 라이선스는 MIT입니다.
- 텐서 연산 그래프와 백엔드 추상화 구조를 갖습니다.
- 모델 저장 포맷으로 GGUF를 사용합니다.
- 사전에 메모리를 확보해 런타임 할당을 피하는 설계입니다.

### 주목 이유
- Star가 15,865개로, 로컬 LLM 추론 생태계의 핵심 기반 라이브러리입니다.
- 온디바이스 AI와 경량 추론 수요가 커지면서 주목받고 있습니다.
- MXFP4, NVFP4 같은 최신 저정밀 포맷을 지원해 최신 양자화 트렌드를 반영합니다.
- 다양한 CPU 아키텍처와 NPU까지 지원 범위를 넓히고 있습니다.

### 실용성 평가
- 빌드 절차가 간단하고 `examples/simple`에 행렬 곱셈 예제가 있어 시작하기 쉽습니다.
- 성숙도는 높으나, 저수준 텐서 라이브러리라 PyTorch 같은 고수준 프레임워크보다 학습 곡선이 가파릅니다.
- 핵심 라이브러리 변경 PR은 `llama.cpp`에 올려야 하므로, 기여 흐름을 미리 알아 둬야 합니다.
- 실제 LLM 서비스가 목적이라면 `ggml`을 직접 쓰기보다 `llama.cpp` 활용이 더 현실적입니다.

---

## 2. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

> A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.

- **Stars**: 9,209
- **Language**: TypeScript
- **License**: Apache-2.0

### 한줄 요약
`google-labs-code/stitch-skills`는 Google Stitch(AI UI 디자인 도구)의 MCP 서버와 연동해, 코딩 에이전트가 디자인 생성부터 코드 변환까지 처리하게 해 주는 Agent Skills 및 플러그인 모음입니다.

### 주요 기능
- **stitch-design**: `generate-design`, `code-to-design`, `manage-design-system`, `extract-design-md`, `extract-static-html`, `upload-to-stitch` 등 6개 스킬로 화면 생성·편집·변형, 코드 → 디자인 변환을 지원합니다.
- **stitch-build**: Stitch 화면을 `react-components`, `react-native`, `react-vite-dashboard`로 변환하고, `remotion` 워크스루 영상과 `shadcn-ui` 가이드를 제공합니다.
- **stitch-utilities**: `design-md`, `enhance-prompt`, `stitch-loop`, `taste-design`으로 DESIGN.md 생성, 프롬프트 개선, 멀티페이지 사이트 생성을 돕습니다.
- Codex, Antigravity, Gemini CLI, Claude Code, Cursor, OpenCode(수동 설치)를 지원합니다.

### 사용 시나리오
- 텍스트나 이미지만으로 모바일·웹 화면 시안을 만들고 다크 모드 같은 변형을 여러 개 뽑을 때 씁니다.
- 기존 React·Vue 프론트엔드 코드를 Stitch 프로젝트로 올려 디자인 리뉴얼을 시작할 때 씁니다.
- 확정된 Stitch 디자인을 React/React Native 컴포넌트로 자동 변환하고, 디자인 토큰을 일관되게 유지할 때 씁니다.

### 기술 스택
- 언어는 TypeScript이고, 라이선스는 Apache-2.0입니다.
- 각 스킬은 `SKILL.md`(지침), `scripts/`(검증·네트워킹), `resources/`(체크리스트·스타일 가이드), `examples/`(참조 예시) 구조입니다. 이는 Agent Skills 오픈 표준(agentskills.io)을 따릅니다.
- Stitch MCP 서버가 필수 의존성이며, `npx plugins`, `npx skills`, Codex marketplace로 설치합니다.

### 주목 이유
Star가 9,209개에 달합니다. 에이전트 스킬 표준이 퍼지는 흐름에서 Google Labs가 디자인 → 코드 워크플로를 여러 에이전트에 공통으로 제공한다는 점이 관심을 끈 것으로 보입니다. "바이브 코딩"에서 UI 디자인 단계를 자동화하려는 수요와도 맞닿아 있습니다.

### 실용성 평가
설치 명령이 명확해서 Claude Code나 Cursor에서는 바로 시도할 수 있습니다. 다만 Stitch MCP 설정과 인증이 선행되어야 하고, 스킬 간 의존성이 있어 선택 설치 시 주의가 필요합니다. OpenCode는 `stitch::` 이름을 kebab-case로 바꾸는 등 수동 조정이 필요합니다. 공식 지원 제품이 아니며 취약점 보상 프로그램 대상도 아니므로, 프로덕션 도입 전에는 검증이 필요합니다.

---

## 3. [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)

> Keep your coding agent up to date with the latest web best practices

- **Stars**: 6,987
- **Language**: TypeScript
- **License**: Apache-2.0

### 한줄 요약
GoogleChrome/modern-web-guidance-src는 코딩 에이전트가 레거시 패턴 대신 최신 웹 플랫폼 모범 사례를 따르도록, 전문가가 큐레이션한 가이드(skill)를 에이전트 컨텍스트에 주입하는 Modern Web Guidance의 소스 레포지토리입니다.

### 주요 기능
- **CLI 제공**: `npx modern-web-guidance@latest install`로 대화형 설치 마법사를 실행합니다. `search`, `retrieve`, `legacy-scan` 명령도 지원합니다.
- **방대한 가이드 커버리지**: 250개 웹 기능과 203개 실사용 사례를 다룹니다. 범위는 CSS·HTML·JavaScript API 전반입니다.
- **토큰 효율 설계**: eval로 모델이 이미 아는 내용을 걸러내고 필요한 내용만 남깁니다.
- **레거시 코드 스캔**: 코드베이스에서 현대화 대상 패턴을 탐지합니다.
- **Eval 대시보드**: 가이드의 저작·보정·평가용 코드와 문서를 포함합니다.

### 사용 시나리오
AI 에이전트가 모달 애니메이션을 만들 때 무거운 JS 대신 `@starting-style`이나 Top Layer 기반 방식을 쓰도록 유도할 수 있습니다. 툴팁에는 Anchor Positioning, 폼 검증에는 `:user-invalid`를 쓰게 할 수 있습니다. 기존 프로젝트에서는 `legacy-scan`으로 현대화 후보를 찾는 데 쓸 수 있습니다.

### 기술 스택
주 언어는 TypeScript이고 라이선스는 Apache-2.0입니다. npm 패키지 형태의 CLI가 검색·조회 결과를 에이전트 컨텍스트로 반환합니다. 가이드는 Markdown 문서입니다. 배포용 레포(GoogleChrome/modern-web-guidance)와 저작·평가용 소스 레포를 분리한 구조입니다.

### 주목 이유
현재 Star는 6,987개입니다. LLM 학습 데이터에 레거시 코드가 많아 생기는 문제를 Chrome 팀이 직접 다루고 있습니다. 또한 Chrome, Edge, Firefox, MDN 팀과 커뮤니티가 함께 운영합니다. 에이전트 코딩 확산, 그리고 Built-in AI(Prompt/Translator/Summarizer API)와 WebMCP 같은 최신 기능까지 포괄한다는 점이 트렌드와 맞닿아 있습니다.

### 실용성 평가
`npx` 한 줄로 바로 설치할 수 있어 도입 장벽이 낮습니다. 다만 이 레포는 저작·평가용 소스이므로 사용자는 배포 레포나 npm 패키지를 쓰는 것이 맞습니다. 가이드에는 일부 실험적 API(Interest Invokers, `focusgroup` 등)가 포함되어 있어 브라우저 호환성을 확인해야 합니다. 효과는 에이전트가 가이드를 실제로 호출하느냐에 달려 있습니다. 프로젝트가 비교적 신생이라 가이드 품질과 API 변동을 지켜볼 필요가 있습니다.

---

## 4. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)

> A Claude Code skill bundle for bug hunting and external red-team work - 82 skills, 15 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

- **Stars**: 6,233
- **Language**: Python
- **Topics**: ai-security, anthropic, application-security, bug-bounty, bugbounty, bugcrowd, claude, claude-code, claude-skills, ethical-hacking, hackerone, offensive-security, pentesting, red-team, security-tools, web-security
- **License**: MIT

### 한줄 요약
Claude-BugHunter는 Claude Code를 버그바운티 연구원이나 외부 레드팀 운영자처럼 동작하게 만드는 Skill 번들입니다. 83개 skill, 15개 slash command, 681개의 공개 리포트 패턴(24개 핵심 취약점 클래스)이 들어 있습니다.

### 주요 기능
- **hunt-* skill 58종**: HackerOne 공개 리포트 681건에서 뽑은 XSS, SQLi, SSRF, IDOR, SSTI, XXE 등의 탐지 패턴, payload, 우회 표, 체인 템플릿을 담고 있습니다.
- **엔터프라이즈 공격 매트릭스**: M365/Entra, Okta, vCenter, SSL-VPN 장비, SharePoint, 클라우드 IAM의 2024~2026 CVE 체인과 post-credential 권한 상승을 다룹니다.
- **검증·리포팅**: 제출 전 7-Question Gate, VRT 기반 severity 판정, PII 마스킹(evidence-hygiene), H1/Bugcrowd/Intigriti/Immunefi 보고서 양식과 레드팀 납품 양식을 제공합니다.
- **엔진·CLI**: `/hunt` engagement 폴더 스캐폴딩, `cbh` CLI, 코드로 scope를 강제하는 engine, Burp MCP 연동이 포함됩니다.
- **멀티 하네스 지원**: Claude Code, OpenCode, Codex CLI, Hermes Agent, Google AntiGravity에서 사용할 수 있습니다.

### 사용 시나리오
- 허가받은 버그바운티 타깃에서 recon부터 공격면 순위화, 취약점 탐색, 리포트 작성까지 자연어로 진행할 수 있습니다.
- 계약된 기업 대상 외부 레드팀의 초기 침투 단계에서 쓸 수 있습니다.
- 확보한 AWS 키나 JWT가 어떤 권한을 갖는지 분석하고 에스컬레이션 경로를 짜는 데 쓸 수 있습니다.
- 내부 코드 방어 점검에도 쓸 수 있습니다.

### 기술 스택
- 언어는 Python(helper, `cbh` CLI)과 shell script(install.sh/ps1)이고, 핵심은 `SKILL.md` 형식의 Markdown skill입니다.
- Claude Code plugin marketplace로 설치할 수 있고, `pipx`로 `cbh`를 따로 설치할 수도 있습니다.
- ProjectDiscovery 도구(subfinder, httpx, nuclei 등)와 Burp MCP를 연동합니다.
- 라이선스는 코드가 MIT, 콘텐츠가 CC BY 4.0입니다.

### 주목 이유
- **star 수**: 6,233개입니다.
- **Claude Code skill 생태계**: 특정 분야의 전문 지식을 skill로 패키징하는 흐름이 커지면서 보안 분야 번들로 주목받고 있습니다.
- **ai-security·bug-bounty 수요**: AI 기반 공격 보안 자동화에 대한 관심이 높습니다.
- **멀티 하네스 호환성**: 여러 에이전트 도구에서 같은 skill을 쓸 수 있습니다.

### 실용성 평가
- 설치가 간단합니다. plugin 명령 두 줄이면 되고, 바로 쓸 수 있습니다.
- 내부 AD, C2, post-exploit, 회피 기법은 의도적으로 범위에서 제외했습니다.
- Anthropic의 실시간 cyber safeguard 때문에 거부가 나올 수 있습니다. 합법적인 작업이라면 Cyber Verification Program(CVP) 등록이 권장됩니다.
- Opus 5에서는 일부 고위험 요청이 Opus 4.8로 자동 전환될 수 있습니다.
- README의 skill 수가 82개, 83개로 엇갈려 표기되어 있어 문서 정합성에 약간 아쉬움이 있습니다.
- 반드시 서면 승인을 받은 자산에만 사용해야 합니다.

---

## 5. [frain-dev/convoy](https://github.com/frain-dev/convoy)

> The Cloud Native Webhooks Gateway

- **Stars**: 2,891
- **Language**: Go
- **Topics**: angular, api-gateway, automation, cli, cloud, convoy, developer-tools, devtools, gateway, gateways, golang, incoming-webhooks, infrastructure, outgoing-webhooks, webhook-gateway, webhook-service, webhooks, webhooks-server
- **License**: NOASSERTION

### 한줄 요약
Convoy는 웹훅을 안전하게 수신·저장·디버깅·전달·관리하는 Go 기반 오픈소스 클라우드 네이티브 웹훅 게이트웨이입니다.

### 주요 기능
- **재시도 및 속도 제한**: 고정 간격과 jitter가 포함된 지수 백오프를 지원하고, 연속 실패 엔드포인트에는 배치 재시도를 제공합니다. 엔드포인트별 전송 속도도 제한할 수 있습니다.
- **보안**: 페이로드 서명, Bearer 토큰, OAuth2, mTLS, 고정 IP, 시크릿 롤링을 지원합니다.
- **Fan Out, 필터, 변환**: 이벤트 타입이나 페이로드에 따라 여러 엔드포인트로 라우팅합니다. body, header, query, path 필터와 JS transform도 쓸 수 있습니다.
- **서킷 브레이킹 및 알림**: 연속 실패 시 엔드포인트를 비활성화하고 Email, Slack, Microsoft Teams로 알립니다.
- **고객용 대시보드**: iframe으로 임베드해 고객이 직접 디버깅하고 재시도할 수 있습니다. 이벤트 검색과 동적 엔드포인트도 지원합니다.

### 사용 시나리오
SaaS가 고객에게 이벤트를 웹훅으로 보낼 때(outgoing), 또는 결제 같은 외부 제공자의 웹훅을 받아 내부 서비스로 라우팅할 때(incoming) 씁니다. 내부 시스템을 공용 인터넷에 노출하지 않고 웹훅 인프라를 직접 만들지 않아도 됩니다.

### 기술 스택
- 언어는 Go이고 대시보드는 Angular(`web/ui`)입니다.
- `server`와 `agent` 두 컴포넌트로 구성되며, 각각 독립적으로 수평 확장할 수 있습니다.
- 전달 큐는 기본이 Redis이고, Postgres 큐는 실험적 기능이라 라이선스가 필요합니다.
- Go, Python, JavaScript, Ruby, PHP, Java SDK를 OpenAPI 스펙에서 생성합니다.
- Docker와 Kubernetes(Helm)로 배포합니다.

### 주목 이유
Star는 2,891개입니다. 웹훅 신뢰성과 관측성을 직접 구현하는 부담이 커지면서 Svix 같은 웹훅 서비스의 셀프호스팅 대안으로 관심이 늘고 있습니다. AI와 이벤트 기반 SaaS가 늘어난 흐름도 배경입니다. 동적 엔드포인트, 서킷 브레이커, Postgres 큐 같은 최근 기능이 눈에 띕니다.

### 실용성 평가
Docker와 Helm 문서가 있고 Docker Pulls 배지와 CI(린트·통합 테스트)도 갖춰 즉시 도입할 수 있는 성숙도입니다. 다만 라이선스가 Elastic License v2.0이라 OSI 기준의 오픈소스가 아니며, 매니지드 서비스로 재판매하는 데 제약이 있습니다. 커뮤니티 버전은 사용자 1명, 조직 1개, 프로젝트 2개로 제한되고 유료 기능은 라이선스 키가 필요합니다. Postgres 큐는 아직 실험적이므로 운영 환경에서는 Redis를 권장합니다.

---
