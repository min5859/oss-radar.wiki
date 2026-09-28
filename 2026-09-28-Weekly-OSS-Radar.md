# Weekly OSS Radar - 2026-09-28

> Auto-generated on 2026-09-28 20:03 KST

---

## 1. [byoungd/up](https://github.com/byoungd/up)

> An advanced guide which might benefit you a lot 🎉 . 韩先凯的人生进阶指南 人生进阶指南 离谱的人生 人生进阶 AI学习 AI指南 韩先凯的AI学习指南 英语学习指南/英语学习教程/英语学习/学英语

- **Stars**: 64,589
- **Language**: JavaScript
- **Topics**: chinese, english-learning, tutorial
- **License**: NOASSERTION

### 한줄 요약
저자 韩先凯(离谱)가 2017년 영어 학습 가이드에서 출발해 AI 시대 평생학습·프로젝트 실행·인생 회복까지 확장한, 64,589 star를 받은 중국어 기반 무료 전자책·가이드 프로젝트입니다.

### 주요 기능
- **5부 구성 학습 체계**: 영어 기초 → 인생 서사·증거 → AI 활용 학습·개발 → 실천·회복 → 90일 행동 계획으로 이어지는 순환 구조
- **실행 템플릿 제공**: 학습 상태(learning-state), 90일 사이클, 주간 리뷰, 영어 능력 진단 등 즉시 사용 가능한 워크시트 다수
- **AI 협업 프레임워크**: "AI로 질문·연구·피드백을 받되, 사실 검증과 최종 판단은 사람이 책임진다"는 원칙 제시
- **다국어·다포맷 배포**: 중국어/영어 원문 병행, EPUB·PDF 다운로드, GitHub Pages 온라인 열람 지원
- **투명성 장치**: 저자의 사업 관계(중국 토큰클라우드, token.love 등)를 명시하고 광고·트래킹 없는 사이트 운영

### 사용 시나리오
- 영어 실력을 기술 문서 독해·국제 협업 수준까지 끌어올리려는 학습자
- AI 도구를 활용해 실제 프로젝트(코딩, 제품 개발)를 완성하고 싶은 개발자/1인 창업자
- 커리어 전환기, 창업 실패, 건강 문제 등 인생의 저점을 겪고 있는 사람이 회복 방법론을 참고하는 경우
- 자녀의 AI 시대 학습을 지도하려는 학부모

### 기술 스택
- **언어**: JavaScript (사이트/빌드 스크립트), 콘텐츠는 Markdown 기반
- **라이선스 구조**: 본문·저자 콘텐츠는 CC BY-NC 4.0, 사이트 설정·빌드 코드는 MIT (OSI 기준 순수 오픈소스는 아님)
- **배포**: GitHub Pages를 통한 정적 사이트 호스팅
- **토픽**: chinese, english-learning, tutorial

### 주목 이유
64,589개의 star를 기록하며 중국어권에서 큰 반향을 일으킨 장기 연재형 프로젝트입니다. 단순 영어 학습서에서 "AI 시대 평생학습" 담론으로 확장하며 지속 업데이트(2026-09-02 기준)되고 있고, 저자가 실제 AI 인프라 기업(중국 토큰클라우드) 경영 경험을 콘텐츠에 투명하게 반영한 점, 그리고 실패·회복 같은 개인적 서사를 결합한 독특한 포지셔닝이 꾸준한 화제성을 유지하는 요인입니다.

### 실용성 평가
소프트웨어라기보다 **콘텐츠/가이드 프로젝트**로, 코드를 바로 실행해 쓰는 도구는 아닙니다. 즉시 가치를 얻으려면 제공된 템플릿(학습 상태, 90일 계획 등)을 다운로드해 개인 학습에 적용하는 방식이 적합합니다. 콘텐츠 성숙도는 높은 편(다수 챕터·번역·전자책 완비)이나, 개인 경험과 조언이 다수 포함되어 있어 의료·법률·투자 조언으로 오인하지 않도록 주의가 필요하며, 상업적 이해관계(저자 소유 서비스 언급)가 섞여 있다는 점도 감안해 참고해야 합니다.

---

## 2. [rocketride-org/rocketride-server](https://github.com/rocketride-org/rocketride-server)

> High-performance AI pipeline engine with a C++ core and 50+ Python-extensible nodes. Build, debug, and scale LLM workflows with 13+ model providers, 8+ vector databases, and agent orchestration, all from your IDE. Includes VS Code extension, TypeScript/Python SDKs, and Docker deployment.

- **Stars**: 17,195
- **Language**: Python
- **Topics**: ai, cpp, data-pipeline, data-processing, machine-learning, mcp, python, sdk, typescript, vscode-extension
- **License**: MIT

### 한줄 요약
RocketRide는 C++ 코어와 Python 확장 노드로 구성된 오픈소스 AI 파이프라인 엔진으로, IDE 안에서 시각적으로 LLM 워크플로우를 설계·디버깅·배포할 수 있는 "AI Development Environment(AIDE)"입니다.

### 주요 기능
- **시각적 파이프라인 빌더**: VS Code에서 노드를 드래그·연결해 `.pipe`라는 이식 가능한 JSON 형식으로 파이프라인 구성
- **고성능 C++ 런타임**: 멀티스레드 네이티브 엔진으로 AI/데이터 워크로드 처리량 최적화
- **100개 이상의 파이프라인 노드**: 15개 이상 LLM 프로바이더, 9개 벡터DB, OCR, NER, PII 익명화 등 Python으로 확장 가능한 노드 제공
- **멀티에이전트 워크플로우**: CrewAI, LangChain 기반 에이전트 체이닝 및 메모리 공유 지원
- **TypeScript/Python/MCP SDK**: 기존 애플리케이션에 파이프라인을 손쉽게 통합, AI 어시스턴트용 도구로도 노출 가능

### 사용 시나리오
문서(PDF·이미지)에서 텍스트를 추출해 개인정보를 탐지·마스킹하는 파이프라인, RAG 기반 문서 질의응답 시스템, 도구를 호출하는 에이전트 워크플로우 등을 코드 작성 없이 시각적으로 구성한 뒤, Python/TypeScript SDK로 몇 줄 코드만으로 서비스에 호출해 통합할 수 있습니다.

### 기술 스택
- 코어 언어: **C++**(런타임 엔진), **Python**(노드 확장), **TypeScript**(SDK/확장)
- VS Code Extension 및 CLI 제공, Docker 이미지(`ghcr.io/rocketride-org/rocketride-engine`)로 배포 가능
- 자체 빌드 도구 `./builder`가 C++ 툴체인, Python 환경, Java/Tika 의존성을 자동 관리
- 라이선스: **MIT**

### 주목 이유
Star **17,195개**를 기록하며 "IDE 안에서 완결되는 AI 파이프라인 도구"라는 포지셔닝이 눈에 띕니다. LangChain·n8n류의 로우코드 AI 오케스트레이션 트렌드에, C++ 기반 고성능 런타임과 IDE 네이티브 워크플로우(Cursor/Claude 코딩 에이전트 자동 감지)를 결합한 점이 차별점입니다. 완전 오픈소스(MIT)이면서 동시에 매니지드 클라우드(RocketRide Cloud)를 함께 제공하는 오픈코어형 비즈니스 모델도 특징입니다.

### 실용성 평가
로컬 실행은 API 키 없이 IDE 확장 설치만으로 즉시 체험 가능해 진입장벽이 낮습니다. CI 배지, 릴리스 버전 관리, 활발한 기여 가이드(`CONTRIBUTING.md`, `good first issue` 라벨)를 갖춰 프로젝트 성숙도가 높은 편입니다. 다만 C++ 런타임과 다양한 노드 의존성(Java/Tika 등)이 얽혀 있어 온프레미스 배포 시 빌드 복잡도가 있을 수 있고, 프로덕션 도입 전에는 벡터DB·LLM 프로바이더별 노드의 실제 안정성을 별도로 검증할 필요가 있습니다.

---

## 3. [dream-num/univer](https://github.com/dream-num/univer)

> The Office Harness for AI Agents — Spreadsheets, Docs, Slides, Canvas, Relational Tables, and PDF in one runtime.

- **Stars**: 21,147
- **Language**: TypeScript
- **Topics**: board, collaboration, data-table, doc, docx, excel, grid, pdf, ppt, pptx, presentation, sdk, sheet, slides, spreadsheet, table, word, wordprocessor, xlsx
- **License**: Apache-2.0

### 한줄 요약
Univer는 스프레드시트·문서·프레젠테이션·PDF 등 오피스 기능을 웹/Node.js 환경에 임베드할 수 있게 해주는 오픈소스 SDK로, AI 에이전트가 직접 다룰 수 있는 "Office Harness" 역할을 지향합니다.

### 주요 기능
- Canvas 기반 렌더링 엔진과 독자 수식(formula) 엔진으로 대용량 스프레드시트도 빠르게 처리
- 플러그인 아키텍처로 필요한 기능만 조합(Plugin Mode) 하거나, 미리 구성된 Preset Mode로 빠르게 시작 가능
- 브라우저와 Node.js에서 동일하게 동작하는 isomorphic 설계 → 서버사이드 headless 처리 지원
- 워크북·범위·수식·문서를 일관되게 다루는 통합 Facade API 제공
- React/Vue/Web Components 등 다양한 프레임워크 어댑터와 다크모드 UI 지원

### 사용 시나리오
- SaaS 제품, 내부 툴, BI 대시보드에 엑셀/워드 같은 편집 기능을 직접 내장하고 싶을 때
- AI 에이전트가 스프레드시트·문서를 프로그래밍적으로 생성·검증·수정해야 하는 워크플로우(예: 대시보드 자동 생성, 리포트 작성)
- 서버에서 수식 계산이나 문서 변환 등을 UI 없이 headless하게 처리해야 할 때

### 기술 스택
- TypeScript 기반 모노레포(pnpm 워크스페이스), React 18(16.9+/17 부분 호환) 뷰 레이어
- Node.js `>=18.17.0`(런타임) / `>=22.18`(개발), pnpm `>=11` 요구
- `@univerjs/core`, `@univerjs/engine-render`, `@univerjs/engine-formula` 등 세분화된 패키지 구조 + Apache-2.0 라이선스
- Chrome 88+, Safari 14.1+, Electron 12+ 등 폭넓은 브라우저 호환성 목표

### 주목 이유
GitHub star 21,147개를 보유한 성숙한 프로젝트로, Trendshift에도 등재되어 있습니다. 최근에는 단순 오피스 SDK를 넘어 "AI 에이전트를 위한 Office Harness"라는 포지셔닝으로 확장하며, `univer-workspace`, `univer-mcp` 등 에이전트-인간 협업(Worktree 기반 초안 검토 등) 생태계를 빠르게 구축하고 있어 AI 자동화 트렌드와 맞물려 주목받고 있습니다.

### 실용성 평가
오픈소스 코어는 즉시 상용 제품에 통합 가능할 만큼 성숙했으며(빌드/테스트/타입체크 CI, Codecov 등 정비), 문서와 예제(`examples/`, `presets/`)도 풍부합니다. 다만 실시간 협업, import/export, 차트, 피벗 테이블 등 고급 기능은 유료인 Univer Pro로 분리되어 있어, 협업·엔터프라이즈 기능이 필요하면 별도 라이선스 검토가 필요합니다. `Intl.Segmenter` 폴리필 필요 등 브라우저 호환성도 사전에 확인해야 합니다.

---

## 4. [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)

> 数字生命卡兹克开源的 AI Skills 合集 | Agent Skills: leader（帮你定义目标）, neat-freak 洁癖, hv-analysis, khazix-writer & more — Claude Code, Codex & 40+ agents

- **Stars**: 20,971
- **Language**: Python
- **Topics**: agent-skills, ai-agents, claude, claude-code, codex, developer-tools, llm, skills, vibe-coding
- **License**: MIT

### 한줄 요약
중국 인플루언서 '카즈크(Khazix)'가 실제로 매일 사용하는 6개의 AI Agent Skill을 오픈소스로 공개한 저장소로, Claude Code·Codex 등 40개 이상의 Agent가 Agent Skills 표준을 통해 바로 설치해 쓸 수 있다.

### 주요 기능
- **leader**: 모호한 아이디어를 AI가 몇 시간 동안 독립적으로 실행할 수 있는 명확한 목표 문서로 변환 (Claude Code `/goal`, Codex 목표 모드 연동)
- **storage-analyzer**: 맥/윈도우 전체 디스크를 스캔해 인터랙티브 HTML 리포트 생성, 🟢🟡🔴 3단계 위험도로 정리 우선순위 제시 및 원클릭 삭제
- **aihot**: API Key 없이 aihot.virxact.com의 AI 뉴스 일간 리포트·핫 이슈·키워드 검색을 자연어로 조회
- **neat-freak**: 작업 종료 시 `/neat` 명령으로 코드 변경사항과 문서(CLAUDE.md/AGENTS.md), Agent 메모리를 동기화하고 규칙 이행 여부 감사
- **hv-analysis**: 특정 제품·기업·개념을 시간축(종적)과 경쟁사 비교(횡적)로 분석해 1만~3만 자 PDF 리포트 생성
- **khazix-writer**: 저자 특유의 문체(클리셰 표현 배제)로 장문 콘텐츠를 작성하는 글쓰기 스타일 Skill

### 사용 시나리오
- 장시간 자율 실행되는 AI Agent에게 명확한 목표와 제약(Harness)을 부여하고 싶을 때 (`leader`)
- 디스크 용량 부족 시 안전하게 정리할 파일을 식별하고 싶을 때 (`storage-analyzer`)
- 프로젝트 인수인계나 세션 종료 시 문서·메모리 일관성을 점검할 때 (`neat-freak`)
- 신제품/경쟁사 리서치나 위챗 공식계정 스타일의 롱폼 콘텐츠 작성이 필요할 때 (`hv-analysis`, `khazix-writer`)

### 기술 스택
- 주 언어: Python, 라이선스: MIT
- [Agent Skills](https://agentskills.io) 개방형 표준을 따르는 구조화된 `SKILL.md` 지침 세트로 구성 (별도 런타임 의존성 없이 마크다운 기반)
- Claude Code, Codex, Qoder, Kimi Code, iFlow, CodeBuddy, Cursor 등 40개 이상 Agent와 호환
- `storage-analyzer`는 127.0.0.1 로컬 서버 + 랜덤 포트 + 토큰 인증으로 로컬 웹 UI 제공, macOS는 실사용 검증 완료, Windows는 코드 준비 단계

### 주목 이유
공개 직후 Star 20,971개를 기록하며 급상승 중인 저장소로, 코드가 아닌 "Agent가 즉시 실행 가능한 구조화된 지침"이라는 Agent Skills 트렌드를 잘 보여주는 대표 사례다. 특정 인플루언서의 실제 워크플로우(장기 자율 작업 목표 설계, 디스크 클리너, 리서치, 글쓰기 스타일)를 그대로 공개해, "바이브 코딩" 이후 등장한 Agent 생태계에서 실용적 Skill 배포 방식을 잘 보여준다.

### 실용성 평가
- Claude Code, Codex 등에서 저장소 링크만 알려주면 즉시 클론·설치 가능해 진입 장벽이 낮음
- Skill을 지원하지 않는 Agent도 `SKILL.md` 내용을 규칙 파일로 붙여넣으면 동일하게 활용 가능
- `storage-analyzer`는 macOS에서만 완전 검증됐고 Windows는 아직 검증 부족하므로 초회 사용 시 주의 필요
- 삭제·파괴적 작업은 항상 사용자 재확인을 요구하는 등 안전장치가 잘 설계되어 있어 실무 적용성이 높음
- 다만 README와 대부분 문서가 중국어 위주이며, 각 Skill의 실효성은 사용하는 기반 Agent(Claude Code, Codex 등)의 목표/메모리 기능 지원 여부에 크게 의존한다는 점은 유의해야 함

---

## 5. [getpaseo/paseo](https://github.com/getpaseo/paseo)

> Orchestrate multiple coding agents from desktop and mobile

- **Stars**: 18,884
- **Language**: TypeScript
- **Topics**: ade, agents, android, claude-code, codex, copilot, developer-tools, hermes, ios, linux, mobile, opencode, orchestration, pi, windows
- **License**: NOASSERTION

### 한줄 요약
Paseo는 Claude Code, Codex, Copilot, OpenCode, Pi 등 여러 코딩 에이전트를 데스크톱·모바일·CLI에서 하나의 인터페이스로 병렬 오케스트레이션할 수 있게 해주는 자가호스팅 플랫폼입니다.

### 주요 기능
- **멀티 프로바이더 지원**: Claude Code, Codex, GitHub Copilot, OpenCode, Pi 등 다양한 코딩 에이전트를 동일 인터페이스에서 전환·병렬 실행
- **자가호스팅(Self-hosted)**: 로컬 머신에 daemon을 띄워 자신의 개발 환경, 설정, 스킬을 그대로 사용
- **크로스 디바이스**: iOS, Android, 데스크톱, 웹, CLI 등 다양한 클라이언트에서 동일 작업에 접근 가능
- **음성 제어**: 음성 모드로 작업을 지시하거나 문제를 논의할 수 있는 핸즈프리 기능
- **플러그인 시스템**: 신뢰 가능한 TypeScript 플러그인으로 테마, 패널, 커맨드, 에이전트 프로바이더 확장 가능

### 사용 시나리오
개발자가 여러 대의 워크스테이션이나 서버에서 여러 코딩 에이전트를 동시에 병렬 실행하고, 외출 중에는 모바일 앱으로 진행 상황을 확인하거나 후속 지시를 내리는 워크플로우에 적합합니다. 예를 들어 Claude로 계획을 세우고 Codex로 구현을 넘기는 `/paseo-handoff` 스킬처럼 에이전트 간 협업 오케스트레이션에 활용됩니다.

### 기술 스택
- 언어: TypeScript 기반 모노레포 (`packages/server`, `packages/app`(Expo), `packages/cli`, `packages/desktop`(Electron), `packages/relay`, `packages/website`)
- 아키텍처: 로컬 daemon이 WebSocket API와 MCP 서버를 제공하고, 각 클라이언트(데스크톱/모바일/웹/CLI)가 이에 연결
- SDK: `@getpaseo/client` TypeScript SDK로 에이전트 생성·제어 자동화 가능
- 배포: Docker 이미지(`ghcr.io/getpaseo/paseo`) 제공, 종단간 암호화 릴레이로 기기 페어링 지원

### 주목 이유
Claude Code, Codex, Copilot 등 코딩 에이전트가 급증하는 가운데, 이를 통합 관리하는 오케스트레이션 계층에 대한 수요가 커지고 있습니다. 18,884개의 star를 기록하며, 텔레메트리·강제 로그인 없는 프라이버시 우선 설계와 모바일에서도 에이전트를 제어할 수 있다는 점이 트렌드로 부각되고 있습니다.

### 실용성 평가
CLI(`npm install -g @getpaseo/cli`)와 데스크톱 앱 설치만으로 즉시 사용 가능하며 GitHub Releases를 통한 지속적 배포가 이루어지고 있어 성숙도가 높은 편입니다. 다만 Apache-2.0 라이선스이나 일부 구성 요소는 NOASSERTION 표기가 있어 라이선스 검토가 필요하며, 각 에이전트 CLI(Claude Code, Codex 등)의 별도 인증·크레덴셜 설정이 선행되어야 한다는 점, 1인 개발자가 유지보수한다는 점은 장기적 안정성 측면에서 주의가 필요합니다.

---
