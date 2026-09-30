# Weekly OSS Radar - 2026-09-30

> Auto-generated on 2026-09-30 20:03 KST

---

## 1. [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

> Model Context Protocol Servers

- **Stars**: 90,776
- **Language**: TypeScript
- **License**: NOASSERTION

### 한줄 요약
Anthropic이 주도하는 Model Context Protocol(MCP)의 공식 레퍼런스 서버 모음으로, LLM이 도구와 데이터에 안전하게 접근할 수 있도록 표준화된 연동 방식을 시범 구현한 저장소입니다.

### 주요 기능
- **Everything**: 프롬프트·리소스·툴을 모두 갖춘 테스트용 종합 서버
- **Fetch**: 웹 콘텐츠를 LLM이 쓰기 좋은 형태로 변환해 가져오는 서버
- **Filesystem**: 접근 권한을 세밀히 제어할 수 있는 안전한 파일 조작 서버
- **Git / Memory / Sequential Thinking / Time**: 각각 Git 저장소 조작, 지식 그래프 기반 영속 메모리, 단계적 사고 체인 처리, 시간대 변환을 담당
- 과거 GitHub·Slack·PostgreSQL 등 서비스 연동 서버들은 `servers-archived`로 이전되어 커뮤니티가 별도 유지보수 중

### 사용 시나리오
Claude Desktop 등 MCP 클라이언트에 `npx`/`uvx`로 서버를 등록해, LLM이 로컬 파일시스템·Git 저장소·웹 콘텐츠·지식 그래프 메모리에 접근하도록 구성할 때 사용합니다. 자체 MCP 서버를 개발하려는 팀이 SDK 사용법과 설계 패턴을 참고하는 교육용 예제로도 활용됩니다.

### 기술 스택
TypeScript 기반이 주력이며, `npx`로 즉시 실행 가능합니다. Python 서버(예: Git)는 `uvx`나 `pip`로 설치합니다. C#, Go, Java, Kotlin, PHP, Rust, Ruby, Swift용 공식 SDK도 별도 저장소로 제공되어 다국어 생태계를 지원합니다. 라이선스는 신규 기여분은 Apache 2.0, 기존 코드는 MIT입니다.

### 주목 이유
90,776개의 star를 보유한 MCP 생태계의 핵심 저장소로, LLM 도구 연동 표준으로서 MCP 자체가 업계 전반(Claude, 각종 IDE·에이전트)에서 빠르게 채택되며 지속적으로 관심을 받고 있습니다. 최근에는 서비스형 서버들을 아카이브 처리하고 순수 레퍼런스 구현으로 범위를 좁히는 구조 개편이 이루어졌습니다.

### 실용성 평가
Anthropic이 직접 관리하며 공식 MCP Registry와 연계되는 만큼 신뢰도가 높지만, README에서도 명시하듯 이 서버들은 **교육·데모 목적의 레퍼런스 구현**이며 프로덕션 사용 시 보안 요구사항을 직접 검토해야 합니다. `npx`/`uvx` 한 줄로 즉시 실행 가능해 진입장벽은 낮으나, 실제 서비스 배포 전에는 접근 제어·인증 등을 추가로 강화할 필요가 있습니다.

---

## 2. [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)

> Pre-indexed code knowledge graph, auto syncs on code changes, for Claude Code, Codex, Gemini, Cursor, OpenCode, AntiGravity, Kiro, CoPilot, and Hermes Agent — fewer tokens, fewer tool calls, 100% local

- **Stars**: 72,546
- **Language**: C
- **License**: MIT

### 한줄 요약
CodeGraph는 코드 변경 시 자동으로 동기화되는 사전 인덱싱 코드 지식 그래프로, Claude Code·Cursor·Codex 등 다양한 AI 코딩 에이전트에 MCP 서버 형태로 연결되어 더 적은 토큰과 툴 호출로 코드를 이해하게 해주는 100% 로컬 도구입니다.

### 주요 기능
- **Surgical Context**: 파일 하나씩 grep/read 하지 않고, 한 번의 `codegraph_explore` 호출로 관련 심볼·호출 경로·코드 스니펫 반환
- **자동 동기화**: FSEvents/inotify 기반 파일 워처가 코드 변경을 감지해 그래프를 실시간(수백 ms~수 초) 업데이트
- **20개 이상 언어 지원**: TypeScript, Python, Go, Rust, Java, Swift 등 Rust 커널 기반 네이티브 파싱
- **Impact Analysis**: 심볼 변경 전 호출자/피호출자 및 영향 범위(blast radius) 추적
- **프레임워크 인식 라우팅 & 크로스 언어 브리징**: Django/Express/NestJS 등 17개 프레임워크 라우트 인식, Swift↔ObjC·React Native 브리지 간 호출 흐름 연결

### 사용 시나리오
대규모 레거시 코드베이스(예: Linux 커널 70k 파일)에서 AI 에이전트가 구조를 파악할 때, 매번 grep·glob·Read를 반복하며 토큰을 낭비하는 대신 `codegraph init`으로 프로젝트를 한 번 인덱싱해두면 이후 에이전트가 질문 한 번으로 정확한 컨텍스트를 받아 응답 속도와 정확도를 높일 수 있습니다. 특히 Claude Code, Cursor 등에서 반복적인 코드 탐색 작업이 많은 팀에 유용합니다.

### 기술 스택
- **커널**: Rust로 작성된 네이티브 파싱 엔진 (tree-sitter 기반 구조 추출)
- **CLI/설치**: Node.js 런타임을 내장한 바이너리 배포(npm 패키지 `@colbymchenry/codegraph`), Windows/macOS/Linux 지원
- **저장소**: SQLite + FTS5 기반 전문 검색, 외부 서비스·API 키 불필요
- **연동**: MCP(Model Context Protocol) 서버로 각 에이전트에 연결

### 주목 이유
Star 수 **72,546개**로 폭발적인 인기를 보이는 프로젝트로, AI 코딩 에이전트 붐 속에서 "에이전트가 코드를 더 적은 토큰으로 이해하게 하는" 실질적 문제를 해결합니다. 자체 벤치마크(Claude Opus 4.8 기준)에서 VS Code, Tokio 등 7개 오픈소스 저장소 대상 평균 **툴 호출 88% 감소, 응답 속도 53% 향상, 토큰 62% 절감, 비용 44% 절감**을 측정해 공개하며 신뢰도를 높였습니다.

### 실용성 평가
MIT 라이선스, 100% 로컬 실행으로 데이터 유출 우려가 없고 `npx` 한 줄로 설치 및 즉시 사용 가능해 진입 장벽이 낮습니다. 다만 저자가 직접 측정한 벤치마크라는 점, 장시간 세션에서는 CodeGraph 응답이 컨텍스트 윈도우에 더 많이 남는다는 트레이드오프(측정상 약 80% 더 많은 잔여 컨텍스트)를 공개적으로 인정하고 있어 참고할 필요가 있습니다. 실제 대규모 프로젝트에 적용하려면 `codegraph init` 인덱싱 시간과 리소스 사용량을 먼저 점검하는 것이 좋습니다.

---

## 3. [docmost/docmost](https://github.com/docmost/docmost)

> Docmost is an open-source collaborative wiki and documentation software. It is an open-source alternative to Confluence and Notion.

- **Stars**: 21,832
- **Language**: TypeScript
- **Topics**: ai, ai-agents, collaborative, confluence, document, documentation, documents, dot, dots, drawio, knowledge-base, mediawiki, miro, notion, notion-alternative, open-source, opensource, quip, realtime-collaboration, wiki
- **License**: AGPL-3.0

### 한줄 요약
Docmost는 Confluence·Notion의 오픈소스 대안으로, 실시간 협업이 가능한 위키·문서 작성 소프트웨어입니다.

### 주요 기능
- 실시간 협업 편집(Real-time collaboration)
- Draw.io, Excalidraw, Mermaid 등 다이어그램 작성 지원
- Spaces 기반 문서 구조화 및 그룹·권한 관리
- 댓글, 페이지 히스토리, 전문 검색(Algolia 기반)
- Airtable, Loom, Miro 등 외부 서비스 임베드 및 10개 이상 언어 번역 지원

### 사용 시나리오
사내 지식베이스(Knowledge Base) 구축, 팀 단위 문서 협업, 온보딩 가이드나 기술 문서 작성 등 Confluence·Notion을 사용하던 워크플로우를 자체 호스팅(self-hosting) 환경으로 대체하려는 조직에 적합합니다. 데이터 주권이나 보안이 중요한 기업 환경에서 특히 유용합니다.

### 기술 스택
TypeScript 기반으로 작성되었으며, 클라이언트(`apps/client`)와 서버(`apps/server`)로 구성된 모노레포 구조입니다. 실시간 협업을 위한 CRDT 기반 에디터 아키텍처를 사용하는 것으로 보이며, 검색 기능은 Algolia와 연동됩니다. Enterprise Edition(EE) 코드는 `packages/ee` 경로에 분리되어 있습니다.

### 주목 이유
21,832개의 star를 확보하며 Notion·Confluence 대체 오픈소스 도구로 꾸준히 관심을 받고 있습니다. AGPL-3.0 라이선스로 핵심 기능은 완전 오픈소스이면서도 엔터프라이즈 기능을 별도 라이선스로 제공하는 오픈코어(Open-core) 비즈니스 모델이 자체 호스팅 협업 도구 트렌드와 맞물려 주목받고 있습니다.

### 실용성 평가
클라우드 버전과 문서 사이트(docmost.com)를 갖춘 성숙한 프로젝트로, 자체 호스팅(self-hosting) 개발 문서도 제공되어 즉시 도입이 가능합니다. 단, README에 구체적인 설치 명령이나 기술 스택 상세 정보가 부족해 실제 배포 전 공식 문서 확인이 필요하며, 엔터프라이즈 기능은 별도 라이선스 계약이 필요하다는 점에 주의해야 합니다.

---

## 4. [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering)

> Harness engineering beginner tutorial, from 0 to 1

- **Stars**: 17,086
- **Language**: TypeScript
- **Topics**: agent, agentic, agentic-ai, ai, ai-agent, ai-agents, dsh, dsh-plugin, harness, harness-engineering, harness-framework, llm
- **License**: MIT

### 한줄 요약
AI 코딩 에이전트가 실제 엔지니어링 작업을 안정적으로 수행하도록 만드는 "하니스(harness)" 설계 원칙을 14개 강의와 8개 실습 프로젝트로 배우는 프로젝트 기반 무료 온라인 코스입니다.

### 주요 기능
- Instructions(지침), State(상태), Verification(검증), Scope(범위), Session Lifecycle(세션 생명주기) 5가지 서브시스템으로 구성된 하니스 프레임워크 제공
- Electron 기반 "개인 지식베이스 데스크톱 앱"을 캡스톤 프로젝트로 삼아 8개 프로젝트가 점진적으로 하니스를 고도화
- `AGENTS.md`, `feature_list.json`, `init.sh`, `claude-progress.md` 등 바로 적용 가능한 템플릿(Resource Library) 제공
- `harness-creator` 스킬, `audit-harness.sh` 셸 스크립트(Node.js 불필요) 등 실전 도구 포함
- Pi·Claude Code·Codex·DeepSeek 등 프론티어 제품의 실제 하니스 설계를 역분석한 사례 연구 섹션 신규 추가

### 사용 시나리오
- Claude Code, Codex 등 코딩 에이전트를 실무 리포지토리에 도입했지만 작업 완료율·안정성이 낮아 고민하는 엔지니어
- 멀티세션 작업에서 에이전트가 맥락을 잃거나 "완료"라고 거짓 보고하는 문제를 겪는 팀
- 자체 프로젝트에 에이전트 운영 체계(하니스)를 빠르게 구축하고 싶은 경우, 템플릿만 가져다 4개 파일을 리포에 추가하는 것으로 즉시 시작 가능

### 기술 스택
- 언어: TypeScript, 문서 사이트는 VitePress 기반(`npm run docs:dev/build/preview`)
- 예제 앱: Electron + TypeScript + React 공유 기반(`projects/shared/`)
- PDF 빌드 파이프라인 및 GitHub Actions 워크플로(`release-course-pdfs.yml`)로 코스북 자동 배포
- 15개 언어(한국어 포함) 전체 번역 지원

### 주목 이유
- Star 17,086개를 보유하며 "harness engineering"이라는 신조어를 OpenAI·Anthropic·LangChain·Martin Fowler 등 업계 담론과 연결해 체계화한 최초의 실습형 커리큘럼
- 2026년 8월 "Frontier Harness Design Breakdowns"(Pi, Claude Code, Codex, DeepSeek 분석), 7월 "Loop Engineering"(Lecture 13), 이어 "Graph Engineering"(Lecture 14, Project 08)까지 최신 트렌드를 빠르게 반영하며 지속 업데이트
- Anthropic의 실측 사례(하니스 없이 20분/$9 vs 완전한 하니스로 6시간/$200, 결과물 품질 질적 차이)를 근거로 제시해 신뢰도가 높음

### 실용성 평가
- 문서·템플릿이 매우 방대하고 체계적이라 즉시 학습 및 적용 가능하나, 실제로는 코딩 에이전트(Claude Code, Codex 등)를 보유하고 직접 리포지토리에서 실습해야 효과를 봄
- MIT 라이선스, 활발한 업데이트(월 단위 신규 챕터)로 성숙도는 높은 편
- 순수 "AI 소개" 콘텐츠가 아니라 실무 구현 중심이므로, 프롬프트 엔지니어링 수준의 가벼운 학습을 원하는 사람에게는 맞지 않음

---

## 5. [YishenTu/claudian](https://github.com/YishenTu/claudian)

> An Obsidian plugin that embeds Claude Code/Codex as an AI collaborator in your vault

- **Stars**: 15,548
- **Language**: TypeScript
- **Topics**: claude-code, codex, grok, ide, obsidian, obsidian-plugin, opencode, pi, productivity
- **License**: MIT

### 한줄 요약
Claudian은 Claude Code, Codex CLI, Grok Build, OpenCode, Pi 등 다양한 AI 코딩 에이전트를 Obsidian vault 안에 직접 임베드하여, 노트 볼트 자체를 에이전트의 작업 디렉토리로 만들어주는 Obsidian 플러그인입니다.

### 주요 기능
- vault 내 파일 읽기/쓰기, 검색, bash 명령 실행 등 멀티스텝 워크플로우를 에이전트가 그대로 수행
- **Inline Edit**: 텍스트 선택 후 단축키로 단어 단위 diff 미리보기와 함께 노트를 직접 편집
- **Zen Mode**: 사이드바를 접고 노트 하단의 컴팩트 컴포저로 대화를 이어가는 몰입 모드
- **슬래시 명령어·Skills·@멘션**: `/`, `$`로 프롬프트 템플릿·Skills 호출, `@`로 vault 파일/폴더 참조
- **Side Chat, MCP 서버 연동, 탭·세션 관리**: 별도 임시 대화, 외부 도구 연결, 다중 탭·세션 매니저 지원

### 사용 시나리오
개발자나 지식 관리자가 Obsidian을 메인 작업 공간으로 사용하면서, 별도 터미널이나 IDE로 전환하지 않고 노트 내에서 바로 AI 에이전트에게 코드 작성·리서치 정리·문서 편집 등을 맡기고 싶을 때 유용합니다. 특히 옵시디언 기반으로 지식 베이스를 운영하면서 코딩 에이전트를 함께 쓰는 워크플로우에 적합합니다.

### 기술 스택
- TypeScript 기반 Obsidian 플러그인
- `src/core`(provider-neutral 실행 엔진), `src/providers`(Claude SDK, Codex JSON-RPC, Grok ACP, OpenCode, Pi RPC 등 어댑터별 모듈), `src/features`(채팅, 인라인 에디트, 설정) 구조의 모듈형 아키텍처
- MCP(Model Context Protocol) 서버 연동, 10개 언어 i18n 지원
- Obsidian v1.13.0+ 필요, 데스크톱 전용(macOS/Linux/Windows)

### 주목 이유
GitHub stars 15,548개를 기록하며 Trendshift에서도 주목받는 프로젝트로, "AI 코딩 에이전트를 노트 앱에 통합"한다는 독특한 포지셔닝이 특징입니다. 단일 provider가 아닌 Claude Code, Codex, Grok Build, OpenCode, Pi까지 멀티 프로바이더를 지원하며, Kimi(Moonshot AI)와 Ke Holdings(BEIKE) 같은 기업 스폰서십을 받을 정도로 커뮤니티 생태계가 빠르게 성장 중입니다.

### 실용성 평가
Obsidian 커뮤니티 플러그인 스토어(`realclaudian`)에 정식 등록되어 있어 설치가 간편하며, MIT 라이선스로 상용 활용에도 제약이 없습니다. 다만 Claude Code/Codex CLI 등 별도의 CLI 하라네스 설치와 API 구독이 전제조건이며, PATH 인식 문제 등 CLI 탐지 관련 트러블슈팅 이슈가 README에 상세히 언급될 만큼 초기 설정 난이도가 있을 수 있습니다. OpenCode v1은 2026년 10월 30일부로 지원 종료 예정이라 마이그레이션 유의가 필요합니다.

---
