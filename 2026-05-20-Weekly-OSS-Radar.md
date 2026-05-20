# Weekly OSS Radar - 2026-05-20

> Auto-generated on 2026-05-20 09:03 KST

---

## 1. [affaan-m/ECC](https://github.com/affaan-m/ECC)

> The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.

- **Stars**: 187,169
- **Language**: JavaScript
- **Topics**: ai-agents, anthropic, claude, claude-code, developer-tools, llm, mcp, productivity
- **License**: MIT

### 한줄 요약
AI 에이전트 하네스(Claude Code, Codex, Cursor 등)의 성능을 극대화하는 스킬·메모리·보안·자동화 통합 운영 시스템.

---

### 주요 기능
- **60개 전문 서브에이전트 + 232개 스킬**: 언어별 코드 리뷰어, 빌드 오류 해결사, TDD 가이드 등 즉시 위임 가능한 에이전트 풀 제공
- **지속 학습 시스템**: 세션 Stop 훅으로 패턴을 자동 추출해 `instinct`로 저장, 신뢰도 점수 기반으로 재사용 가능한 스킬로 진화
- **메모리 영속성 훅**: SessionStart/Stop 훅을 통해 컨텍스트를 세션 간 자동 저장·복원
- **AgentShield 보안 스캐너**: 1,282개 테스트, 102개 정적 분석 룰로 CLAUDE.md·settings.json·MCP 설정의 취약점·인젝션 위험 탐지
- **크로스 하네스 지원**: Claude Code, Codex, Cursor, OpenCode, Gemini, Zed, GitHub Copilot 7개 하네스에서 동일 설정 동작

---

### 사용 시나리오
- **개인 개발자**: `npx ecc consult "security reviews"` 로 필요한 컴포넌트만 선택 설치 후, `/plan "기능 추가"` 한 줄로 계획·구현·검증 파이프라인 자동화
- **팀/엔터프라이즈**: GitHub App(ECC Pro, $19/seat/월)으로 PR 자동 감사, Skill Creator로 팀 커밋 히스토리에서 재사용 스킬 자동 생성
- **ML 엔지니어**: `pytorch-build-resolver`, `mle-workflow`, `mle-reviewer` 에이전트로 GPU 빌드 오류부터 프로덕션 ML 파이프라인 모니터링까지 커버
- **보안 감사**: `npx ecc-agentshield scan --opus --stream` 으로 Opus 4.6 3개 에이전트가 병렬로 깊이 있는 취약점 분석 수행

---

### 기술 스택
- **주 언어**: JavaScript/TypeScript (Node.js 스크립트), Shell, Python (대시보드), Go, Rust (ECC 2.0 제어 플레인 프로토타입)
- **의존성**: npm/pnpm/yarn/bun 자동 감지, SQLite 상태 스토어, Tkinter GUI 대시보드
- **아키텍처**: 훅 기반 이벤트 시스템(PreToolUse·PostToolUse·Stop 등), 매니페스트 드리븐 선택적 설치(`install-plan.js`), Claude Code 플러그인 마켓플레이스 통합
- **12개 언어 생태계**: TypeScript, Python, Go, Java, Kotlin, Rust, C++, PHP, Perl, Swift, F#, HarmonyOS/ArkTS

---

### 주목 이유
2026년 4월 v2.0.0-rc.1 릴리스와 함께 **187,169 stars**에 도달하며 AI 에이전트 툴링 분야 최상위 레포로 부상했다. Anthropic 해커톤 우승작 출신으로 단일 메인테이너가 주간 릴리스 케이던스를 유지하는 희소한 사례다. Claude Code가 기업 개발 워크플로우에 본격 편입되는 흐름과 맞물려, "에이전트를 어떻게 체계적으로 운용할 것인가"라는 문제에 대한 현재 가장 완성도 높은 공개 답변으로 평가받고 있다.

---

### 실용성 평가
**즉시 사용 가능**하지만 학습 비용이 존재한다. 플러그인 설치(`/plugin install ecc@ecc`)는 2분 내 완료되나, 전체 스킬·규칙 체계를 실전 활용하려면 Shorthand/Longform 가이드 숙지가 필요하다. **주의점**: 플러그인 경로와 수동 설치(`install.sh --profile full`)를 혼용하면 중복 동작이 발생하므로 단일 설치 경로를 반드시 지켜야 한다. OSS는 MIT 영구 무료이며, GitHub App 프리미엄 기능(비공개 레포 PR 감사 등)은 $19/seat/월. ECC 2.0 Rust 제어 플레인은 현재 알파 단계로 프로덕션 의존 불가.

---

## 2. [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)

> A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls.

- **Stars**: 137,941

### 한줄 요약
Andrej Karpathy의 LLM 코딩 함정 관찰에서 도출한 4가지 원칙을 담은 단일 `CLAUDE.md` 파일로, Claude Code의 동작 품질을 개선하는 가이드라인 모음.

---

### 주요 기능
- **Think Before Coding**: 가정을 명시하고, 모호함이 있을 때 침묵 대신 명확화 질문을 강제
- **Simplicity First**: 요청 범위를 벗어난 추상화·기능 추가·오버엔지니어링 방지 원칙
- **Surgical Changes**: 요청과 무관한 코드·주석·포매팅 수정을 금지하는 최소 변경 원칙
- **Goal-Driven Execution**: "수정해" 대신 "이 테스트를 통과시켜"처럼 검증 가능한 성공 기준으로 변환
- **Claude Code Plugin / CLAUDE.md 이중 설치**: 전체 프로젝트 공통 적용(플러그인) 또는 프로젝트별 적용(파일 추가) 모두 지원

---

### 사용 시나리오
- Claude Code를 팀 전체에 도입할 때, AI가 과도한 리팩터링이나 불필요한 변경을 만들어내는 문제를 줄이고 싶은 경우
- "버그를 고쳐줘"라고 지시했더니 관련 없는 코드까지 대거 수정되는 상황을 반복 경험하는 개발자
- LLM이 조용히 가정을 세우고 틀린 방향으로 진행하는 패턴을 방지하고 싶은 경우
- Cursor와 Claude Code를 병행 사용하는 팀(`.cursor/rules` 동시 지원)

---

### 기술 스택
- **언어**: 없음 (순수 Markdown 파일)
- **의존성**: Claude Code CLI, 선택적으로 Cursor
- **아키텍처**: 단일 파일(`CLAUDE.md`) 기반 — 설치·의존성 없이 `curl` 한 줄로 적용 가능
- **배포 방식**: Claude Code 공식 플러그인 마켓플레이스(`forrestchang/andrej-karpathy-skills`) 등록

---

### 주목 이유
이 프로젝트가 **137,941 stars**라는 압도적인 수치를 기록한 배경은 두 가지다. 첫째, Andrej Karpathy(전 Tesla AI 디렉터, OpenAI 공동창업자)가 X(트위터)에 LLM 코딩 도구의 구체적 문제점을 직접 지적한 포스트가 큰 화제를 모았고, 이를 즉시 실용 파일로 구현한 반응 속도가 주목을 받았다. 둘째, Claude Code가 급격히 확산되는 시점에 "어떻게 하면 AI가 덜 망가지게 쓸 수 있는가"라는 실용적 질문에 가장 간결하게 답한 프로젝트로 평가받았다. 단일 파일이라는 극단적 단순성이 오히려 바이럴 확산을 도왔다.

---

### 실용성 평가
**즉시 사용 가능**, 설치 장벽이 사실상 없다. `curl` 한 줄 또는 Claude Code 플러그인 명령 두 줄이 전부다. 프로젝트 고유 규칙과 병합 설계가 되어 있어 기존 `CLAUDE.md`에 충돌 없이 추가할 수 있다. 다만 이 파일은 가이드라인일 뿐이며, Claude 모델 버전·프롬프트 컨텍스트 길이·작업 복잡도에 따라 효과는 달라진다. 단순 typo 수정처럼 가벼운 작업에는 오히려 응답 속도를 늦출 수 있으므로 트레이드오프를 인지하고 사용해야 한다. 성숙도는 높다—원칙 자체가 명확하고 커뮤니티 검증이 충분히 이루어져 있다.

---

## 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

> "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/

- **Stars**: 37,680
- **Language**: Python
- **License**: Apache-2.0

### 한줄 요약
AI 에이전트가 어떤 소프트웨어든 CLI를 통해 직접 제어할 수 있도록, 임의의 코드베이스를 7단계 자동화 파이프라인으로 에이전트 네이티브 CLI로 변환해주는 프레임워크.

---

### 주요 기능
- **7단계 자동 CLI 생성**: 코드베이스 분석 → 설계 → 구현 → 테스트 계획 → 테스트 작성 → 문서화 → PyPI 배포까지 단일 명령(`/cli-anything ./target`)으로 완전 자동화
- **CLI-Hub 패키지 레지스트리**: `pip install cli-anything-hub` 후 `cli-hub install <name>`으로 커뮤니티 제작 CLI를 즉시 설치·관리; GIMP, Blender, Obsidian, n8n, QGIS 등 수십 종 제공
- **SKILL.md 자동 생성**: 생성된 CLI마다 AI 에이전트가 자동 탐색 가능한 `SKILL.md` 파일을 함께 배포하여 에이전트가 도구를 스스로 발견·설치 가능
- **구조화된 JSON 출력 + REPL**: `--json` 플래그로 에이전트 친화적 구조화 출력을 제공하고, 세션 상태 유지 및 undo/redo를 지원하는 통합 REPL(ReplSkin) 인터페이스 내장
- **멀티 플랫폼 지원**: Claude Code, Pi, OpenClaw, OpenCode, Codex, GitHub Copilot CLI, Goose 등 주요 AI 코딩 에이전트 플랫폼 모두 지원

---

### 사용 시나리오
- **크리에이티브 워크플로 자동화**: Blender로 3D 오브젝트를 렌더링하거나 GIMP로 이미지 배치 처리를 하는 작업을 에이전트가 GUI 없이 완전 자동화. 실제 데모에서 에이전트가 FreeCAD로 Curiosity 로버를, Blender로 드론 모델을 단계별 프리뷰와 함께 빌드
- **분산 API 통합**: 여러 웹 서비스 API나 SDK 문서를 `/cli-anything`에 입력하면, 산발적인 엔드포인트를 단일 일관 CLI로 통합하여 에이전트 토큰 소비 절감
- **GUI 에이전트 대체**: 스크린샷 기반의 RPA/GUI 에이전트 대신 CLI를 통한 결정론적 자동화로 안정성 확보; 게임 자동화(Slay the Spire II), 동영상 자막 생성(VideoCaptioner) 등에 활용
- **과학·연구 워크플로**: QGIS(GIS 지도), UniMol(분자 모델링), RenderDoc(GPU 프레임 분석) 등 전문 연구 도구의 에이전트 제어 파이프라인 구축

---

### 기술 스택
- **언어**: Python 3.10+, Click ≥8.0 기반 CLI 프레임워크
- **테스트**: pytest 기반 2,269개 테스트 통과(유닛 + E2E); 18개 주요 애플리케이션 검증
- **아키텍처**: `cli_anything.*` 네임스페이스 하의 pip 패키지 구조; 각 CLI는 독립 패키지로 `cli-anything-gimp`, `cli-anything-blender` 형태로 PATH 등록
- **출력 포맷**: JSON + Human-readable 이중 출력; `registry.json` 기반 CLI-Hub 카탈로그 자동 갱신
- **백엔드 통합**: 실제 소프트웨어 백엔드 직접 호출(bpy, Pillow/Script-Fu, Direct SVG/XML 등) — 래퍼가 아닌 실제 기능 완전 노출
- **라이선스**: Apache-2.0

---

### 주목 이유
**37,680 stars**를 기록하며 Trendshift 상위권에 진입한 이 프로젝트는 "AI 에이전트 네이티브 소프트웨어" 패러다임 전환 논의와 맞물려 급부상했다. Claude Code, Codex 등 AI 코딩 에이전트가 대중화되면서, 에이전트가 실제 전문 소프트웨어를 다루지 못한다는 한계가 명확해졌고, CLI-Anything은 그 공백을 직접 공략한다. 홍콩 대학 연구팀(HKUDS) 주도로 2026년 3~4월에만 QGIS, UniMol, Obsidian, Safari, n8n, Exa 등 수십 개의 CLI 하네스가 커뮤니티 PR을 통해 병합되는 등 기여 속도가 매우 빠르다.

---

### 실용성 평가
**즉시 활용 가능한 CLI**: GIMP(107 tests), Blender(208), Inkscape(202), LibreOffice 등 검증된 하네스는 `pip install cli-anything-hub` 후 바로 사용 가능하며 프로덕션 수준의 테스트 커버리지를 갖춘다.

**신규 CLI 생성 성숙도**: 7단계 파이프라인이 Claude Code 플러그인으로 잘 통합되어 있으나, 대상 소프트웨어의 코드베이스 품질과 LLM의 코드 이해 수준에 결과물이 의존한다. 복잡한 상용 소프트웨어보다 오픈소스 프로젝트에서 안정적.

**주의점**: Windows 환경에서는 Git Bash 또는 WSL이 필요(`cygpath` 의존성). 단일 연구팀 주도 프로젝트이므로 장기 유지보수 지속성 확인 필요. CLI-Hub의 공개 레지스트리 품질은 커뮤니티 기여자 역량에 따라 편차가 있음.

---

## 4. [frappe/erpnext](https://github.com/frappe/erpnext)

> Free and Open Source Enterprise Resource Planning (ERP)

- **Stars**: 34,260
- **Language**: Python
- **Topics**: accounting, asset-management, crm, distribution, erp, erpnext, frappe, healthcare, hrms, manufacturing, point-of-sale, procurement, project-management, python, retail, support
- **License**: GPL-3.0

### 한줄 요약
ERPNext는 회계·재고·제조·HR·프로젝트 관리를 하나로 통합한 100% 오픈소스 전사적 자원관리(ERP) 시스템입니다.

### 주요 기능
- **회계**: 거래 기록부터 재무 보고서 분석까지 현금 흐름 전체 관리
- **주문 관리**: 재고 수준 추적, 발주 보충, 판매/구매 주문 및 배송 통합 관리
- **제조**: 생산 사이클 단순화, 자재 소비 추적, 생산 용량 계획 및 외주 처리 지원
- **자산 관리**: 구매부터 폐기까지 IT 인프라·장비 등 조직 전체 자산 중앙 관리
- **프로젝트 관리**: 작업·타임시트·이슈를 프로젝트 단위로 추적하여 납기·예산·수익성 관리

### 사용 시나리오
중소~중견 제조업체가 별도 회계 소프트웨어와 재고 시스템을 통합하고 싶을 때, 또는 SAP·Oracle ERP의 고비용을 피하고 싶은 스타트업이 자체 서버에 구축하여 사용할 수 있습니다. 의료·소매·유통 등 토픽에서 확인되듯 업종별 맞춤 모듈도 제공합니다.

### 기술 스택
- **언어**: Python (백엔드), JavaScript (프런트엔드)
- **프레임워크**: Frappe Framework (풀스택 웹 앱 프레임워크, REST API·DB 추상화 내장)
- **UI**: Frappe UI (Vue.js 기반 컴포넌트 라이브러리)
- **DB**: MariaDB
- **배포**: Docker / Docker Compose 지원, Frappe Cloud 매니지드 호스팅 옵션 제공
- **라이선스**: GPL-3.0

### 주목 이유
Stars 34,260개로 오픈소스 ERP 분야에서 압도적 1위입니다. SAP S/4HANA 등 엔터프라이즈 ERP의 라이선스 비용이 수억 원대인 반면, ERPNext는 완전 무료로 동일 수준의 기능을 제공합니다. 최근 AI 기반 비즈니스 자동화 트렌드와 맞물려 Frappe 생태계 전체가 주목받고 있으며, Docker 이미지 풀 수가 꾸준히 증가 중입니다.

### 실용성 평가
**즉시 사용 가능**: Docker Compose 한 줄로 데모 환경 구성이 가능하고, Frappe Cloud를 통한 매니지드 호스팅도 지원합니다. 다만 프로덕션 도입 시 Frappe bench 설치 및 MariaDB 운영 지식이 필요하며, 커스터마이징은 Frappe Framework 학습 곡선이 있습니다. 커뮤니티(포럼·텔레그램)와 공식 문서가 방대하여 장기 운영 지원 체계는 안정적입니다. GPL-3.0 라이선스이므로 소스 수정 시 공개 의무를 반드시 확인해야 합니다.

---

## 5. [humanlayer/12-factor-agents](https://github.com/humanlayer/12-factor-agents)

> What are the principles we can use to build LLM-powered software that is actually good enough to put in the hands of production customers?

- **Stars**: 21,167
- **Language**: TypeScript
- **Topics**: 12-factor, 12-factor-agents, agents, ai, context-window, framework, llms, memory, orchestration, prompt-engineering, rag
- **License**: NOASSERTION

### 한줄 요약
프로덕션 수준의 LLM 에이전트를 구축하기 위한 12가지 설계 원칙을 정리한 실전 가이드.

---

### 주요 기능
- **12가지 핵심 팩터**: 자연어→툴 콜 변환, 프롬프트 직접 관리, Context Window 직접 제어, 상태 통합, Human-in-the-loop 등 에이전트 설계의 전 영역을 체계화
- **Context Engineering 가이드**: Factor 3에서 context window를 직접 소유·설계하는 방법을 상세히 다루며, 최근 "Context Engineering"이라는 용어 확산의 기원이 된 콘텐츠
- **Stateless Reducer 패턴**: Factor 12에서 에이전트를 순수 함수형 상태기계로 설계해 테스트 가능성과 재현성을 극대화
- **Human Contact 패턴**: Factor 7에서 툴 콜로 사람에게 승인을 요청하는 HumanLayer 연동 패턴 제시
- **프레임워크 없이 구현**: LangChain, CrewAI 등 기존 프레임워크 의존 없이 소프트웨어 엔지니어링 원칙만으로 프로덕션 에이전트를 구축하는 방법론

---

### 사용 시나리오
- SaaS 제품에 에이전틱 기능을 추가하려는 기술 창업자가 프레임워크 없이 안정적인 AI 워크플로를 설계할 때
- LangGraph, CrewAI 등 프레임워크로 70~80% 품질 달성 후 벽에 부딪힌 팀이 처음부터 재설계할 때
- 고객 대면 기능에 AI를 도입해야 하는데 에러율과 예측 불가능성이 허용되지 않는 엔터프라이즈 환경
- 에이전트 루프의 일시정지/재개(Factor 6) 패턴이 필요한 장기 실행 워크플로우 구현 시

---

### 기술 스택
- **언어**: TypeScript 중심(Python 등 다른 언어에도 적용 가능한 언어 중립적 원칙)
- **아키텍처**: DAG 오케스트레이터 → LLM 에이전트 루프 → Stateless Reducer로의 진화 계보를 설명
- **핵심 패턴**: `while True` 루프 기반 에이전트 + structured output으로서의 툴 콜 + context array 직접 관리
- **라이선스**: 코드 Apache 2.0, 콘텐츠 CC BY-SA 4.0

---

### 주목 이유
21,167 stars를 기록하며 현재 AI 엔지니어링 커뮤니티에서 가장 빠르게 성장 중인 레퍼런스 문서 중 하나다. AI Engineer World's Fair 발표 영상이 확산되면서 주목받았으며, "Context Engineering"이라는 용어가 업계 화두로 떠오른 시점에 Factor 3이 그 실천 방법론의 출처로 자주 인용되고 있다. 기존 12 Factor App(heroku 방법론)의 철학을 LLM 에이전트에 접목한 명명 방식도 개발자들에게 친숙하게 받아들여졌다.

---

### 실용성 평가
코드 라이브러리가 아닌 **설계 원칙 문서**이므로 즉시 설치·실행 가능한 도구는 아니다. 그러나 각 Factor마다 TypeScript 코드 예제가 포함되어 있고, `npx create-12-factor-agent` CLI 도구가 커뮤니티 주도로 개발 중이다. 프레임워크 과의존으로 인한 기술 부채를 안고 있는 팀, 또는 처음부터 견고한 에이전트를 설계하려는 팀 모두에게 높은 실용적 가치가 있다. 단, 완전 초보자보다는 LLM 애플리케이션 개발 경험이 있고 프레임워크 한계를 직접 체감한 개발자에게 더 유용하다.

---
