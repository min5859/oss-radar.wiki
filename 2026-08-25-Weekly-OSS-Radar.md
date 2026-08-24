# Weekly OSS Radar - 2026-08-25

> Auto-generated on 2026-08-25 05:02 KST

---

## 1. [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)

> OpenAI-compatible proxy that stacks the free tiers of 28 LLM providers (~4B tokens/month) behind one /v1 endpoint — plus any custom OpenAI-compatible endpoint. Smart routing, automatic failover, encrypted keys. Personal experimentation only.

- **Stars**: 19,708
- **Language**: TypeScript
- **License**: MIT

### 한줄 요약

FreeLLMAPI는 34개 LLM 제공자의 무료 할당량을 묶어 월 약 74억 토큰을 하나의 OpenAI-compatible `/v1` API로 제공하는 로컬 우선형 TypeScript 라우터입니다.

### 주요 기능

- 474개 모델군·635개 무료 endpoint를 통합하고, 속도·성능·신뢰도를 기준으로 6가지 스마트 라우팅 전략을 적용합니다.
- 429·5xx 오류나 할당량 소진 시 다음 모델로 자동 failover하며 키별 RPM·RPD·TPM·TPD를 추적합니다.
- OpenAI, Anthropic Messages, Gemini, Ollama 형식과 chat·embedding·image·video·audio API를 지원합니다.
- provider key를 SQLite에 AES-256-GCM으로 암호화하고 단일 통합 bearer token만 외부에 노출합니다.
- React 관리 화면에서 key, fallback chain, Playground, p50/p95·TTFT 등 사용 통계를 관리합니다.

### 사용 시나리오

개인 개발자가 Claude Code, Codex CLI, Aider, Cline 같은 도구의 호출 비용을 줄이거나 여러 무료 모델을 비교·실험할 때 유용합니다. llama.cpp, LM Studio, vLLM 등 자체 endpoint를 함께 묶거나 `fusion` 모델로 여러 응답을 병렬 생성한 뒤 종합하는 용도로도 활용할 수 있습니다.

### 기술 스택

주 언어는 TypeScript이며 Node.js 20+, React dashboard, SQLite를 사용합니다. Docker와 macOS·Windows desktop app을 지원하고 유휴 메모리는 약 40MB입니다. 서명된 catalog를 하루 두 번 동기화하며 Ed25519로 무결성을 검증합니다. 라이선스는 MIT입니다.

### 주목 이유

19,708 stars를 기록했으며, 파편화된 무료 LLM 자원을 기존 OpenAI 생태계에서 그대로 사용할 수 있게 만든 점이 매력적입니다. AI coding agent 확산과 다중 provider·비용 절감 수요에 맞물려, 34개 provider와 월 74억 토큰이라는 명확한 효용이 관심을 끈 것으로 보입니다.

### 실용성 평가

Docker 한 줄 설치와 자동 설정 도구가 있어 개인 실험에는 즉시 사용할 만합니다. 다만 무료 tier 특성상 frontier model, SLA, 일정한 latency가 보장되지 않고 일일 한도 소진 시 품질이 떨어질 수 있습니다. 프로젝트도 개인 실험용을 명시하므로 운영 서비스의 핵심 인프라로 쓰기보다는 개발·학습·프로토타이핑에 적합합니다. 무료 catalog는 live feed보다 30일 늦으며, 즉시 갱신은 연 $19 또는 평생 $49 Premium이 필요합니다.

---

## 2. [freestylefly/awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2)

> Prompt as Code | GPT-Image2 工业级提示词引擎与模板库，530+ 个案例逆向工程，20+ 套工业级模板，并提炼出Skills，持续更新中

- **Stars**: 15,373
- **Language**: JavaScript
- **Topics**: agents, ai-image-generation, chatgpt, dsh-plugin, gpt-image-2, image-prompts, prompt-as-code, prompt-engineering, skills, workflow-automation
- **License**: MIT

### 한줄 요약

GPT-Image2용 이미지 프롬프트를 재사용 가능한 구조로 정리한 산업형 Prompt as Code 엔진이자 사례·템플릿·Agent Skill 라이브러리입니다.

### 주요 기능

- 13개 분야에 걸친 532개 이미지 생성 사례와 원본 프롬프트를 제공합니다.
- UI, 인포그래픽, 포스터, 제품, 사진, 캐릭터 등 20개 이상의 산업형 템플릿을 지원합니다.
- 피사체·조명·재질·레이아웃을 원자 단위 스키마로 분리해 조합과 자동화를 쉽게 합니다.
- `gpt-image-2-style-library` Agent Skill을 통해 Claude Code, Codex, Cursor에서 스타일·장면·템플릿을 선택할 수 있습니다.
- 웹 갤러리에서 스타일별 검색, 확대 미리보기, 프롬프트 복사와 로그인 기반 이미지 생성을 지원합니다.

### 사용 시나리오

마케팅 포스터, 상품 상세 페이지, UI 시안, 기술 인포그래픽 등을 반복 제작할 때 적합합니다. 디자이너는 사례를 스타일 레퍼런스로 활용하고, 개발자는 JSON형 템플릿과 Agent Skill을 배치 생성·콘텐츠 자동화 파이프라인에 연결할 수 있습니다. 여러 이미지의 구도와 정보 계층을 일관되게 유지해야 하는 캠페인에도 유용합니다.

### 기술 스택

주 언어는 JavaScript이며 npm 패키지와 CLI로 Skill을 배포합니다. 웹 서비스는 Vite 계열 프런트엔드, Supabase Auth·Postgres, Vercel Function 기반 API 프록시로 구성됩니다. Stripe·Alipay 결제, GA4 분석, 비동기 이미지 생성 API도 연동합니다. 웹사이트와 Agent가 공통 `style-library.json` 데이터를 사용하는 구조가 특징입니다.

### 주목 이유

GPT-Image2 활용의 관심사가 단순 생성에서 안정적인 제어·재현·대량 자동화로 이동하는 흐름에 부합합니다. 532개 사례, 20개 이상 템플릿, 15,373 Stars라는 규모와 함께 Prompt as Code 및 Agent Skill을 실제 배포 형태로 제공한다는 점이 높은 관심을 끈 핵심 요인입니다.

### 실용성 평가

템플릿 탐색과 프롬프트 복사는 즉시 활용 가능하며 MIT 라이선스로 코드 수정·배포도 비교적 자유롭습니다. 다만 결과 품질은 모델과 API 제공자에 따라 달라지고, 자체 웹 서비스를 운영하려면 Supabase·Vercel·결제 시스템 설정이 필요합니다. 또한 MIT 적용 범위와 별개로 수집된 제3자 이미지·프롬프트의 상업적 이용 권한은 개별 확인해야 합니다.

---

## 3. [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian)

> Self-organizing AI second brain for Obsidian + Claude Code. Drop any source and Claude reads, links, and files it into one connected knowledge graph of plain Markdown you own. AI note-taking, personal knowledge management (PKM), and an open-source Notion alternative. Based on Karpathy's LLM Wiki pattern.

- **Stars**: 11,771
- **Language**: Python
- **Topics**: agent-skills, ai-note-taking, ai-second-brain, claude-code, claude-code-skill, claude-memory, claude-plugin, karpathy-llm-wiki, knowledge-graph, knowledge-management, note-taking, notion-alternative, obsidian, obsidian-ai, obsidian-plugin, obsidian-second-brain, open-source, personal-knowledge-management, pkm, second-brain
- **License**: MIT

### 한줄 요약
Obsidian과 Claude Code를 결합해 다양한 자료를 출처 기반의 연결된 Markdown 지식 그래프로 정리하는 local-first AI 세컨드 브레인입니다.

### 주요 기능
- 원본 자료를 content-addressed 방식으로 보존하고, 출처·주장·신뢰도·모순·검토 상태를 함께 기록합니다.
- 수집, 질의, 검색, lint, 연구, Obsidian Canvas 시각화를 아우르는 15개 Agent Skills를 제공합니다.
- Generic, LYT, PARA, Zettelkasten 방식에 맞춰 새 노트의 저장 구조를 선택할 수 있습니다.
- BM25 기반 로컬 검색과 선택적 cosine reranking을 지원하며, 모델 검색 실패 시 BM25로 안전하게 전환합니다.
- SHA-256 승인 계획, vault lock, atomic replacement, 백업 journal을 이용해 변경을 복구 가능한 단일 transaction으로 처리합니다.

### 사용 시나리오
논문, 웹 자료, 문서, 아이디어를 Obsidian vault에 축적한 뒤 근거가 연결된 답변을 얻거나, 개인 연구·업무 지식을 장기적으로 관리할 때 적합합니다. 기존 vault도 비파괴적인 `adopt` 절차로 도입할 수 있으며 Claude Code 외에 Codex, OpenCode, Gemini, Cursor, Windsurf와도 연동할 수 있습니다.

### 기술 스택
주 언어는 Python이며 portable core는 Python 3.11 이상을 요구합니다. 저장소는 Markdown, JSON, 원본 파일로 구성되고 Obsidian Graph·Canvas를 표현 계층으로 활용합니다. Bash 기반 설치 및 테스트 도구와 Claude Code plugin·Agent Skills 아키텍처를 채택했으며 라이선스는 MIT, 현재 공개 버전은 v2.1.0입니다.

### 주목 이유
11,771 stars를 확보했으며, AI note-taking·PKM·Notion alternative 수요와 Karpathy의 LLM Wiki 패턴이 맞물린 프로젝트입니다. 단순 요약이 아니라 출처 보존, 모순 표시, 로컬 소유권, 다중 agent의 충돌 방지까지 다룬다는 점이 차별화됩니다.

### 실용성 평가
설치·마이그레이션·복구·release audit와 Linux/macOS CI가 마련돼 있어 실제 사용 가능한 수준입니다. 다만 PDF·EPUB은 아직 의미 추출을 내장하지 않았고 URL·YouTube·OCR에는 외부 runner가 필요합니다. Windows의 vault 쓰기는 WSL이 필요하며, local-first라도 백업과 source control은 사용자가 별도로 관리해야 합니다.

---

## 4. [ankitpokhrel/jira-cli](https://github.com/ankitpokhrel/jira-cli)

> 🔥 Feature-rich interactive Jira command line.

- **Stars**: 5,912
- **Language**: Go
- **Topics**: atlassian, cli, cli-app, command-line, command-line-tool, console, go, golang, golang-cli, jira, jira-cli, made-in-nepal, productivity, productivity-tools, terminal, terminal-app, tui
- **License**: MIT

### 한줄 요약

JiraCLI는 Jira의 핵심 업무를 터미널에서 조회·생성·수정·자동화할 수 있게 해주는 Go 기반 대화형 CLI/TUI 도구입니다.

### 주요 기능

- Issue 검색, 생성, 편집, 할당, 전환, 복제, 연결, 삭제와 댓글·worklog 관리를 지원합니다.
- Epic과 Sprint를 탐색하고 각각 최대 50개 Issue를 한 번에 추가하거나 제거할 수 있습니다.
- JQL 및 다양한 POSIX 호환 필터를 조합하며, 결과를 TUI·plain text·JSON·CSV로 출력합니다.
- Jira Cloud와 Jira Server를 모두 지원하고 basic, bearer(PAT), mtls 인증을 제공합니다.
- Markdown 템플릿, 표준 입력, shell completion, 다중 프로젝트 설정을 지원합니다.

### 사용 시나리오

개발자가 브라우저를 오가지 않고 담당 Issue를 조회하거나 상태 변경, 댓글 작성, 작업시간 기록까지 처리할 때 유용합니다. `--plain`, `--raw`, `--csv`, `--no-input`을 활용하면 CI/CD나 shell script에서 Jira 티켓 생성, Sprint 통계 집계, 반복 업무 자동화에도 사용할 수 있습니다.

### 기술 스택

Go로 구현된 단일 CLI 애플리케이션이며, GitHub CLI에서 영감을 받은 명령 구조와 키보드 중심 TUI를 제공합니다. Linux·macOS·FreeBSD·NetBSD를 지원하고 Windows는 부분 지원합니다. 배포 방식은 바이너리, Docker, Homebrew, Nix 등이며 MIT 라이선스입니다. 설정 파일과 `JIRA_API_TOKEN`, `JIRA_AUTH_TYPE` 같은 환경변수로 인증 및 프로젝트별 구성을 관리합니다.

### 주목 이유

5,912 Stars를 확보한 성숙한 생산성 도구로, Jira 웹 UI의 반복적인 화면 전환을 줄이면서도 Issue·Epic·Sprint·Release 전반을 폭넓게 다룹니다. 특히 터미널 중심 개발 문화와 자동화 수요가 커지는 흐름에서 대화형 사용성과 스크립트 친화성을 함께 제공한다는 점이 돋보입니다. Atlassian과 JetBrains의 지원도 프로젝트 신뢰도와 지속 가능성을 높입니다.

### 실용성 평가

패키지 바이너리와 Docker 이미지가 제공되어 즉시 시험할 수 있고, 일상적인 Jira 업무에는 충분히 실용적입니다. 다만 Jira Cloud와 온프레미스 간 동작 차이가 있으며, 비영어권 구형 Jira API에서는 Issue·Epic 생성 설정을 수동 보완해야 할 수 있습니다. 일부 Atlassian Document Format 노드의 변환 오류와 Windows 부분 지원도 도입 전에 확인해야 합니다.

---

## 5. [FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB)

> A super fast Graph Database uses GraphBLAS under the hood for its sparse adjacency matrix graph representation. Our goal is to provide the best Knowledge Graph for LLM (GraphRAG).

- **Stars**: 5,640
- **Language**: Rust
- **Topics**: cloud-database, database, database-as-a-service, developer-tools, devtools, graph-database, graphrag, knowledge-graph, realtime-database
- **License**: NOASSERTION

### 한줄 요약
FalkorDB는 GraphBLAS 희소 행렬과 선형대수를 활용해 낮은 지연시간의 GraphRAG·Knowledge Graph 구축을 지원하는 멀티테넌트 Graph Database입니다.

### 주요 기능
- 희소 인접 행렬로 그래프를 표현해 저장 공간과 탐색 연산을 최적화합니다.
- Property Graph Model과 OpenCypher를 지원하며 고급 질의를 위한 자체 확장 기능도 제공합니다.
- Redis 프로토콜의 `GRAPH.QUERY` 명령과 기존 Redis client를 통해 사용할 수 있습니다.
- Python, Java, Node.js, Rust, Go, C#용 공식 client를 제공합니다.
- Docker 이미지에 데이터베이스와 웹 UI가 포함되어 빠르게 실행할 수 있습니다.

### 사용 시나리오
LLM이 관계 기반 문맥을 검색하는 GraphRAG, 장기 정보를 연결해 관리하는 AI agent memory, 사용자·계정·거래 관계를 분석하는 fraud detection에 적합합니다. 또한 cloud security 자산 관계 분석이나 실시간 추천 시스템처럼 복잡한 연결을 낮은 지연시간으로 탐색해야 하는 환경에도 활용할 수 있습니다.

### 기술 스택
핵심 구현 언어는 Rust이며 `libfalkordb.so` 또는 `libfalkordb.dylib` 형태의 Redis module로 빌드됩니다. 그래프 저장·순회에는 GraphBLAS와 LAGraph, 검색 기능에는 RediSearch를 사용하며 병렬 처리를 위해 OpenMP에 의존합니다. `cargo`, `pytest`, TCK·MVCC·동시성·flow test로 구성된 다층 테스트 체계도 갖추고 있습니다.

### 주목 이유
GitHub Star 5,640개를 확보했으며, LLM의 정확한 문맥 검색을 위해 vector search와 구조화된 관계 탐색을 결합하려는 GraphRAG 흐름에 부합합니다. 생성형 AI뿐 아니라 agent memory, 보안, 부정 탐지까지 사용 범위를 넓힌 점과 희소 행렬 기반의 차별화된 실행 구조가 관심 요인입니다.

### 실용성 평가
`docker run` 한 번으로 `6379` 포트와 웹 UI용 `3000` 포트를 열어 즉시 시험할 수 있어 도입 장벽이 낮습니다. 공식 client와 Cloud 서비스도 있어 프로토타입부터 운영까지 확장 가능합니다. 다만 직접 빌드할 때 GraphBLAS, LAGraph, RediSearch, clang·OpenMP 설정이 필요해 개발 환경 구성이 복잡합니다. 라이선스는 SSPLv1이므로 SaaS나 상용 서비스에 통합하기 전 공개 의무와 배포 조건을 반드시 검토해야 합니다.

---
