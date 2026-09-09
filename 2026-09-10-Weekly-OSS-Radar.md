# Weekly OSS Radar - 2026-09-10

> Auto-generated on 2026-09-10 05:03 KST

---

## 1. [liquidslr/system-design-notes](https://github.com/liquidslr/system-design-notes)

> Notes of the book System Desgin Interview - An Insider's Guide

- **Stars**: 17,893

### 한줄 요약
`System Design Interview – An Insider’s Guide` Vol. 1·2의 핵심 내용을 28개 주제로 정리한 시스템 설계 면접 학습용 오픈소스 노트입니다.

### 주요 기능
- 사용자 0명에서 수백만 명까지 확장하는 방법과 개략적 용량 산정 기법을 설명합니다.
- Rate Limiter, Consistent Hashing, Key-Value Store, Unique ID Generator 등 분산 시스템의 핵심 패턴을 다룹니다.
- YouTube, Google Drive, Google Maps, 결제 시스템, 증권거래소 등 실제 서비스 유형별 설계 사례를 제공합니다.
- Amazon Dynamo, Bigtable, Cassandra, Snowflake, Discord, Netflix 등 관련 논문과 엔지니어링 자료를 함께 연결합니다.
- 총 28개 장을 독립된 디렉터리로 구성해 원하는 주제를 선택적으로 학습할 수 있습니다.

### 사용 시나리오
백엔드·인프라 엔지니어가 시스템 설계 면접을 준비하거나, 대규모 서비스의 요구사항 분석과 병목 추정, 데이터 저장소 선택, 확장 전략을 빠르게 복습할 때 유용합니다. 스터디에서 장별 발표 자료의 뼈대로 활용하거나 실무 설계 검토 전 체크리스트로 참고할 수도 있습니다.

### 기술 스택
실행 가능한 애플리케이션이 아니라 Markdown 중심의 문서 저장소입니다. 각 장을 디렉터리 단위로 분리한 단순한 지식 베이스 구조이며 별도의 프로그래밍 언어와 런타임 의존성은 없습니다. 외부 논문, 기술 블로그, 영상 자료를 연결해 원문을 심화 학습하도록 구성했습니다. 라이선스는 제공된 정보에서 확인되지 않습니다.

### 주목 이유
17,893 Stars는 시스템 설계 면접 자료에 대한 높은 관심과 장기적인 활용 가치를 보여줍니다. 생성형 AI와 클라우드 서비스 확산으로 분산 처리, 메시지 큐, 객체 스토리지, 모니터링 같은 설계 역량이 다시 중요해진 흐름과도 맞닿아 있습니다. 다만 README만으로는 이번 주 Star 증가량이나 급상승 원인을 확인할 수 없으므로, 단기 유행보다는 누적 인지도가 높은 학습 자료로 보는 편이 정확합니다.

### 실용성 평가
설치 없이 바로 읽을 수 있어 학습 진입 장벽은 낮지만, 원저를 바탕으로 한 비공식 요약이며 아직 작업 중이라고 명시되어 있습니다. 28개 장의 폭은 충분하나 내용의 완결성과 최신성은 장별로 다를 수 있습니다. 라이선스가 명시되지 않은 만큼 재배포·상업적 활용은 피하고, 중요한 설계 결정은 원저와 연결된 최신 공식 자료로 교차 검증하는 것이 좋습니다.

---

## 2. [Volmarg/personal-management-system](https://github.com/Volmarg/personal-management-system)

> Your web application for managing personal data.

- **Stars**: 4,155
- **Language**: PHP
- **Topics**: content-management, crm, dashboard, dashboards, docker, finance-management, free, manager, mit, note-taking, open-source, password-manager, personal-finance, personal-management, php, privacy, productivity, self-hosted, symfony, todo-list
- **License**: MIT

### 한줄 요약
Personal Management System은 일정·재정·메모·연락처·파일·비밀번호 등 흩어진 개인 데이터를 한곳에서 관리하는 PHP 기반 오픈소스 셀프 호스팅 백엔드입니다.

### 주요 기능
- Todo/Goals, 반복 일정, 진행 중인 이슈와 성취 기록을 통합 관리합니다.
- Notes, Contacts, Shopping, Travels 등 일상 정보를 카테고리별로 정리합니다.
- Payments, Bills, 채무, 상품 가격, 초과근무와 휴가를 추적합니다.
- 비밀번호를 데이터베이스에 암호화해 저장하고 필요할 때 복호화하여 제공합니다.
- 이미지 갤러리와 파일·동영상 저장소, 기존 데이터를 활용한 읽기 전용 Reports를 지원합니다.

### 사용 시나리오
Google Cloud, OneDrive, 메모 앱 등에 분산된 민감한 정보를 개인 서버로 통합하려는 사용자에게 적합합니다. 인터넷에 공개하지 않은 Raspberry Pi나 홈 서버에서 24시간 운영하면서 가계 지출, 연락처 백업, 일정, 문서와 미디어를 가족 또는 개인용 대시보드로 관리할 수 있습니다. 필요하면 자체 확장 모듈도 개발할 수 있습니다.

### 기술 스택
주 언어는 PHP이며 Symfony 기반 백엔드로 구성됩니다. 화면은 별도 저장소인 `personal-management-system-front`에서 제공되므로 이 저장소만으로는 완전한 웹 애플리케이션이 아닙니다. Docker 및 데이터베이스 중심의 셀프 호스팅 구조를 지향하고, CMS·CRM과 유사한 모듈식 설계와 MIT 라이선스를 채택했습니다.

### 주목 이유
현재 **4,155 Stars**를 확보했으며 `self-hosted`, `privacy`, `productivity`, `personal-finance`, `password-manager` 등 여러 관심 분야가 교차합니다. 구독형 클라우드 서비스 대신 개인 데이터를 직접 소유하려는 흐름과, 여러 생산성 도구를 하나의 대시보드로 통합하려는 수요에 잘 부합한다는 점이 주목 요소입니다.

### 실용성 평가
기능 범위가 넓고 데모와 공식 설치 문서가 있어 시험 도입은 가능합니다. 개발자가 실제로 일상에서 사용한다는 점도 장점입니다. 다만 개인 프로젝트 성격이 강해 지원이 보장되지 않으며, 업데이트와 신규 모듈도 필요에 따라 비정기적으로 제공됩니다. 특히 비밀번호·재정 자료를 저장할 경우 외부 공개를 피하고 HTTPS, 접근 통제, 데이터베이스 및 파일 백업 정책을 별도로 갖춰야 합니다.

---

## 3. [tutti-os/tutti](https://github.com/tutti-os/tutti)

> Where people and agents build in tune.

- **Stars**: 3,700
- **Language**: TypeScript
- **Topics**: agent-collaboration, agent-orchestration, agent-workspace, agentic-ai, agentic-workflow, ai-agents, ai-tools, ai-workspace, claude-code, codex, coding-agent, desktop-app, developer-tools, hermes-agent, local-first, macos-app, mcp, multi-agent, shared-context, vibe-coding
- **License**: Apache-2.0

### 한줄 요약
Tutti는 Claude Code, Codex, Hermes 등 여러 AI 에이전트가 맥락·파일·작업·앱 결과를 실시간으로 공유하며 협업하도록 만드는 로컬 우선 통합 작업공간입니다.

### 주요 기능
- **실시간 공유 작업공간**: 서로 다른 에이전트가 대화 맥락, 파일, 실행 상태와 결과물을 이어받아 중복 설명 없이 작업합니다.
- **Big @ 및 참조 기능**: 과거 대화, 다른 에이전트, 작업, 앱 실행 결과를 직접 호출하거나 연결합니다.
- **작업 오케스트레이션**: 목표를 하위 작업으로 분해하고 Claude Code, Codex 등에 병렬 또는 순차로 배정합니다.
- **공유 앱 생태계**: AI Canvas, UI/UX 디자인, 문서, 프레젠테이션 앱의 결과를 다음 작업에 바로 활용합니다.
- **Control Center**: 에이전트별 진행 상황과 승인 대기 작업을 GUI 한곳에서 관리합니다.

### 사용 시나리오
Claude가 API와 PRD를 작성한 뒤 Codex가 같은 맥락을 바탕으로 프런트엔드를 구현하고, 디자인 앱이 만든 시안을 즉시 코드에 반영하는 흐름에 적합합니다. 개인 개발자는 여러 구독형 에이전트를 통합할 수 있고, Tutti · VM에서는 팀원이 Room에 참여해 각자의 에이전트와 파일을 공유하거나 배포 없이 localhost 결과를 검토할 수 있습니다.

### 기술 스택
주 언어는 **TypeScript**이며 데스크톱 GUI와 에이전트 오케스트레이션 구조를 중심으로 합니다. 로컬 버전은 작업 상태를 기기에 유지하고, Tutti · VM은 관리형 로컬 VM에서 에이전트를 실행하면서 Room 상태를 클라우드에 동기화합니다. Claude Code, Codex, Hermes를 지원하며 OpenClaw 연동은 개발 중입니다. 라이선스는 **Apache-2.0**입니다.

### 주목 이유
현재 **3,700 Stars**를 확보했으며, multi-agent·shared-context·local-first·MCP처럼 최근 빠르게 커지는 Agentic AI 흐름을 한 제품에 결합했습니다. 특히 사용자가 에이전트 사이에서 맥락을 복사하는 병목을 해결하고 기존 구독을 그대로 활용한다는 점이 차별화 요소입니다.

### 실용성 평가
macOS와 Windows용 Tutti · Local은 바로 내려받아 개인 다중 에이전트 환경에 적용할 수 있습니다. 다만 Tutti · VM은 **Early Access** 단계이고 Room 생성에는 초대 코드가 필요합니다. 지원 에이전트가 아직 제한적이며 클라우드 Room 사용 시 공유 범위와 민감한 작업 데이터 관리도 확인해야 합니다. 개인용 기능은 실용적이지만 팀 협업 기능은 성숙도와 운영 안정성을 검증하며 도입하는 편이 좋습니다.

---

## 4. [yvgude/lean-ctx](https://github.com/yvgude/lean-ctx)

> LeanCTX — Context Intelligence for AI systems.

- **Stars**: 3,746
- **Language**: Rust
- **Topics**: agentic-coding, ai, ai-agents, ai-coding, claude-code, context-engineering, context-intelligence, context-layer, copilot, cursor, developer-tools, gemini-cli, lean-context, llm, mcp, mcp-server, reduce-token-costs, rust, token-optimization
- **License**: Apache-2.0

### 한줄 요약
LeanCTX는 AI 코딩 에이전트가 읽고 전송하는 컨텍스트를 선별·압축·기억하고 비용과 결과까지 측정하는 Rust 기반의 로컬 우선 Context Intelligence 계층입니다.

### 주요 기능
- 10가지 읽기 모드와 27개 언어용 Tree-sitter AST 분석으로 코드 구조와 필요한 부분만 전달합니다.
- Git·npm·cargo·Docker 등 95개 이상의 명령 출력 패턴을 압축하며, 캐시된 파일 재읽기는 약 13토큰으로 줄입니다.
- Session memory와 Property Graph를 통해 대화가 바뀌어도 결정 사항을 보존하고 코드 영향 범위를 추적합니다.
- 실시간 대시보드, 예산 정책, CPAO와 Shadow Mode로 토큰·비용 절감 및 결과 품질을 검증합니다.
- 압축 원문을 content-addressed store에 보관해 `ctx_expand` 등으로 복구할 수 있습니다.

### 사용 시나리오
Cursor, Claude Code, Codex, Copilot 등으로 중대형 저장소나 모노레포를 장시간 작업할 때 유용합니다. 반복적인 파일 읽기와 빌드·테스트 로그를 줄이고, 채팅이 초기화된 뒤에도 이전 작업 맥락을 이어가거나 여러 에이전트 사이에 컨텍스트를 전달할 수 있습니다.

### 기술 스택
핵심 구현 언어는 Rust이며 표준 MCP server, 셸 훅, 선택형 요청 proxy의 이중 경로 구조입니다. Tree-sitter, BM25·embedding·graph 기반 검색, FTS5 아카이브 검색, LSP 연동을 제공하며 `.ctxpkg`와 SHA-256·ed25519 검증을 지원합니다. Apache-2.0 라이선스로 배포됩니다.

### 주목 이유
현재 GitHub Star 3,746개를 확보했고, README 기준 280개 이상의 fork와 200회 이상의 release, 30개 이상의 AI 코딩 에이전트 지원을 내세웁니다. 모델 자체보다 컨텍스트 품질·비용·소유권이 중요해지는 agentic coding 흐름과 맞물린 점이 주목 요인입니다. 자체 벤치마크에서는 50개 파일 기준 `map` 모드 98.1%, `signatures` 모드 96.7% 압축을 제시합니다.

### 실용성 평가
`lean-ctx wrap` 한 번으로 설치할 수 있어 즉시 시험하기 쉽고, 로컬 실행과 기본 telemetry 비활성화도 강점입니다. 다만 절감 효과는 저장소 규모, 세션 길이, proxy 사용 여부와 provider 과금 방식에 따라 달라집니다. 압축 과정에서 세부 로그가 가려질 수 있으므로 중요한 디버깅에는 `--raw`와 원문 복구 기능을 병행하는 것이 안전합니다.

---

## 5. [NVIDIA/skills](https://github.com/NVIDIA/skills)

> Agent Skills for NVIDIA products — install into Claude Code, Codex, and other coding agents to run Physical AI, robotics, simulation, CUDA, and RAG workflows end to end.

- **Stars**: 3,245
- **Language**: Python
- **Topics**: agent-skills, agentic-ai, ai-agents, claude-code, codex, coding-agents, cuda, developer-tools, llm, omniverse, physical-ai, rag, robotics, simulation
- **License**: Apache-2.0

### 한줄 요약

NVIDIA/skills는 Claude Code, Codex 등 AI 코딩 에이전트가 CUDA, 로보틱스, 시뮬레이션, RAG 같은 NVIDIA 기술을 활용하도록 안내하는 공식 검증형 Agent Skills 카탈로그입니다.

### 주요 기능

- NVIDIA 제품별 설치·설정·개발·배포·문제 해결 절차를 재사용 가능한 Skill로 제공합니다.
- Physical AI, CUDA-X, Jetson, NeMo, DeepStream, DOCA, cuOpt 등 광범위한 워크플로를 지원합니다.
- `npx skills add nvidia/skills`로 원하는 Skill과 설치 대상 에이전트를 선택할 수 있습니다.
- `npx skills update`, `list`, `check`를 통해 설치 현황과 변경·폐기된 Skill을 관리합니다.
- 각 제품 저장소의 Skill을 자동 동기화하여 카탈로그에 매일 반영합니다.

### 사용 시나리오

개발자가 Codex에 cuOpt 선형계획 문제 해결을 요청하거나, Jetson 장치 진단, DeepStream 파이프라인 생성, NeMo 기반 분산 학습, RAG Blueprint 배포 등을 수행할 때 활용할 수 있습니다. 복잡한 NVIDIA 문서를 매번 탐색하는 대신 에이전트가 제품별 권장 절차와 API 사용법을 따라 작업하도록 만드는 용도에 적합합니다.

### 기술 스택

주 언어는 Python이며 Agent Skills Specification을 따르는 이식 가능한 지침 파일 중심 구조입니다. `skills` CLI와 `npx`를 설치 인터페이스로 사용하고 Claude Code, Codex, Cursor, Kiro CLI, Snowflake CoCo 등을 지원합니다. 정상적인 Skill 노출을 위해 CLI v1.5.16 이상이 필요합니다. 라이선스는 코드에 Apache-2.0, 문서성 콘텐츠에 CC-BY-4.0을 적용합니다.

### 주목 이유

3,245 Stars를 확보했으며, 코딩 에이전트가 단순 코드 생성을 넘어 GPU 컴퓨팅·Physical AI·로보틱스의 실제 운영 절차까지 수행하는 흐름과 맞닿아 있습니다. NVIDIA가 직접 검증하고 지속적으로 Skill을 추가하는 공식 카탈로그라는 점도 신뢰성과 확산 가능성을 높입니다.

### 실용성 평가

설치 명령이 단순하고 제품·작업별 Skill이 세분화되어 있어 지원 환경을 갖춘 개발자는 즉시 활용할 수 있습니다. 다만 실제 실행에는 NVIDIA GPU, 관련 SDK, 컨테이너 또는 Kubernetes 같은 별도 인프라가 필요할 수 있습니다. 카탈로그가 빠르게 개편되므로 정기적인 업데이트가 필요하며, 개별 Skill 문제는 이 저장소가 아닌 해당 제품의 원본 저장소에서 관리해야 합니다.

---
