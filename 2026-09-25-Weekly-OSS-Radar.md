# Weekly OSS Radar - 2026-09-25

> Auto-generated on 2026-09-25 23:28 KST

---

## 1. [obra/superpowers](https://github.com/obra/superpowers)

> An agentic skills framework & software development methodology that works.

- **Stars**: 291,645
- **Language**: Shell
- **Topics**: ai, brainstorming, coding, obra, sdlc, skills, subagent-driven-development, superpowers
- **License**: MIT

### 한줄 요약
`obra/superpowers`는 Claude Code, Cursor, Codex 등 다양한 AI 코딩 에이전트에 "브레인스토밍 → 설계 → 계획 → TDD 구현 → 코드 리뷰 → 브랜치 정리"로 이어지는 완전한 소프트웨어 개발 방법론을 자동 주입하는 에이전틱 스킬 프레임워크입니다.

### 주요 기능
- **자동 트리거 스킬 라이브러리**: `brainstorming`, `writing-plans`, `test-driven-development`, `systematic-debugging` 등 코딩 전 과정을 커버하는 조합형(composable) 스킬 세트 제공
- **Subagent-driven development**: 작업 단위별로 별도 subagent를 디스패치해 구현·검토를 반복하며 수 시간 자율 작업 가능
- **RED-GREEN-REFACTOR 강제**: TDD 원칙과 YAGNI, DRY를 강제하고, 테스트 없이 작성된 코드는 삭제
- **다중 하네스 지원**: Claude Code, Cursor, Codex(App/CLI), Gemini CLI, Antigravity, Devin, Factory Droid 등 15개 이상의 코딩 에이전트에 플러그인 형태로 설치 가능
- **문제 진단 스킬**: `diagnosing-superpowers`로 세션 로그를 분석해 스킬 오작동 원인을 추적

### 사용 시나리오
개인 개발자나 팀이 AI 코딩 에이전트에게 애드혹하게 코드를 시키는 대신, 스펙 정의 → 설계 승인 → 계획 수립 → TDD 구현 → 리뷰까지 일관된 SDLC 프로세스를 자동으로 따르게 하고 싶을 때 유용합니다. 특히 장시간 자율 작업(오토파일럿 코딩)이나 여러 하네스를 오가며 동일한 방법론을 유지하고 싶은 엔터프라이즈 팀에 적합합니다.

### 기술 스택
- **언어**: Shell 기반 스킬/훅 스크립트, `SKILL.md` 형태의 마크다운 지침 파일 조합
- **아키텍처**: 각 하네스의 세션 시작 훅(SessionStart)에서 `using-superpowers` 부트스트랩을 주입, 이후 조건에 따라 스킬이 자동 활성화되는 이벤트 기반 구조
- **평가 도구**: `superpowers-evals`의 drill eval harness로 스킬 동작을 테스트, 플러그인 인프라 테스트는 `tests/`에서 `npm test`로 실행
- **라이선스**: MIT

### 주목 이유
Star 수가 **291,449개**로 폭발적인 인기를 보이며, Anthropic 공식 Claude 플러그인 마켓플레이스에 등재될 만큼 신뢰도를 얻었습니다. Claude Code뿐 아니라 Cursor, Codex, Gemini CLI, Devin, Factory Droid 등 거의 모든 주요 AI 코딩 에이전트를 지원하는 범용성, 그리고 "AI 에이전트가 무계획하게 코드를 쏟아내는" 문제를 SDLC 방법론으로 체계화했다는 점이 개발자 커뮤니티에서 큰 반향을 얻고 있습니다.

### 실용성 평가
설치 자체는 하네스별 원라이너 명령(`/plugin install`, `agy plugin install` 등)으로 매우 간단해 즉시 사용 가능합니다. 다만 워크플로우가 상당히 규범적(prescriptive)이라 빠른 프로토타이핑보다는 정식 개발 프로세스에 적합하며, 하네스에 따라 훅 동작 방식이 달라(예: Hermes는 post-compaction 훅 미지원) 세부 동작 차이를 사전에 확인할 필요가 있습니다. 새로운 스킬 기여는 받지 않는 정책이라 커스터마이징 여지는 제한적입니다.

---

## 2. [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)

> Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, every edge explained, no vector store.

- **Stars**: 121,450
- **Language**: Python
- **Topics**: ai-agents, antigravity, ast, claude-code, code-analysis, code-search, codex, cursor, developer-tools, gemini, graphrag, knowledge-graph, leiden, llm, mcp, openclaw, rag, skills, tree-sitter
- **License**: Apache-2.0

### 한줄 요약
`graphify`는 코드베이스, 문서, SQL 스키마, PDF, 설정 파일 등을 하나의 **쿼리 가능한 지식 그래프**로 변환해, `grep`이나 파일 읽기 대신 그래프 질의로 코드베이스를 탐색하게 해주는 Claude Code/Cursor/Codex/Gemini CLI용 `/graphify` skill입니다.

### 주요 기능
- **로컬 결정론적 AST 파싱**: tree-sitter 기반으로 약 40개 언어의 코드를 LLM 없이 완전히 로컬에서 파싱, 외부 전송 없음
- **엣지 신뢰도 태깅**: 모든 연결을 `EXTRACTED`(명시적 추출)와 `INFERRED`(추론)로 구분해 투명성 확보
- **벡터 스토어 미사용**: 임베딩 없이 실제 그래프 순회 방식으로 `query`, `path`, `explain` 명령 지원
- **Leiden 커뮤니티 탐지**: 그래프를 서브시스템(커뮤니티)으로 자동 분류, God node(허브 개념) 식별
- **멀티모달 확장**: 코드 외 문서, PDF, 이미지, 영상/음성까지 그래프에 통합, MCP 서버로도 제공

### 사용 시나리오
대규모 코드베이스에 처음 합류한 개발자가 아키텍처를 빠르게 파악하거나, AI 코딩 어시스턴트가 파일을 일일이 읽는 대신 `graphify query`로 스코프가 좁은 서브그래프를 받아 정확한 답변을 생성하는 데 유용합니다. PR 리뷰 시 `graphify prs --conflicts`로 그래프 커뮤니티가 겹치는 PR을 찾아 병합 순서 리스크를 파악하는 것도 가능합니다.

### 기술 스택
Python 기반 CLI(PyPI 패키지명 `graphifyy`), tree-sitter AST 파서, Leiden 클러스터링(graspologic/네이티브 백엔드), MCP(stdio/HTTP) 서버 지원. Neo4j·FalkorDB 연동, 다양한 LLM 백엔드(Claude, Gemini, OpenAI, Bedrock, Ollama 등) 선택 가능. Apache-2.0 라이선스.

### 주목 이유
스타 수 **121,331개**로 폭발적 인기를 얻고 있으며, Trendshift 배지에서도 확인되듯 트렌딩 중입니다. LOCOMO 벤치마크에서 recall@10 **0.497**(경쟁 도구 mem0 0.048 대비 압도적), 그래프 구축에 LLM 크레딧 **0** 소모라는 수치가 화제입니다. Y Combinator S26 배치 출신 스타트업(Graphify Labs)이 만들었고, 20개 이상 AI 코딩 어시스턴트를 지원하는 범용성도 주목 포인트입니다.

### 실용성 평가
`uv tool install graphifyy` 후 `graphify install`만으로 즉시 사용 가능해 진입 장벽이 낮습니다. Git hook 연동으로 커밋/브랜치 전환 시 그래프가 자동 갱신되는 등 팀 워크플로우에도 성숙하게 통합됩니다. 다만 PyPI 패키지명이 `graphifyy`(더블 y)라 유사 패키지 혼동 주의가 필요하고, `pip install` 시 Python 환경 불일치로 `ModuleNotFoundError`가 발생할 수 있어 공식 문서는 `uv tool`/`pipx` 사용을 권장합니다.

---

## 3. [MadsLorentzen/ai-job-search](https://github.com/MadsLorentzen/ai-job-search)

> The job search that runs on your machine. AI job application framework built on Claude Code: evaluate postings, tailor CVs, write cover letters, prep interviews. Fork it and own it.

- **Stars**: 43,982
- **Language**: Python
- **Topics**: ai, ai-agents, career, claude-code, cover-letter, cv, interview-preparation, job-application, job-hunting, job-search, latex, resume
- **License**: MIT

### 한줄 요약
Claude Code 위에서 동작하는, 이력서·자소서·인터뷰 준비를 포함한 구직 전 과정을 자동화하는 개인용 AI 에이전트 프레임워크입니다.

### 주요 기능
- `/setup` → `/scrape` → `/apply` → `/interview` → `/outcome` 로 이어지는 구직 파이프라인 전체 자동화
- LaTeX(moderncv, xelatex/lualatex) 기반 CV·커버레터를 공고별로 자동 작성 후 **PDF 렌더링 검증**(페이지 넘침, 폰트 오류 등 자동 수정)
- ATS(자동 채용 필터) 통과 여부를 PDF 텍스트 레이어 기준으로 실제 검증
- Drafter-Reviewer 이중 에이전트 구조로 초안 작성 후 별도 에이전트가 기업 리서치·비평·수정
- `/rank`, `/expand`, `/upskill`, `/gmail-sync`, `/notion-sync`, `/html-report` 등 확장 명령어로 공고 랭킹, 스킬 확장, 역량 격차 분석, 지원 추적까지 지원

### 사용 시나리오
구직자가 자신의 GitHub 저장소를 fork해 개인 프로필(경력, 학력, 성격 평가 등)을 입력한 뒤, 관심 채용 공고 URL 하나를 넣으면 적합도 평가부터 맞춤형 CV/자소서 작성, 모의 면접 준비, 결과 기록까지 한 번에 처리합니다. 실제 저자는 이 워크플로로 69건 지원, 20건 1차 인터뷰, 최종 입사 계약까지 성사시켰습니다.

### 기술 스택
- Python 3.10+ 기반, Claude Code CLI(Anthropic) 위에서 동작 (Claude Pro/Max/Team 구독 또는 API 크레딧 필요)
- Bun 런타임으로 구현된 채용 포털 검색 CLI 도구들(Jobindex, Jobnet, LinkedIn, freehire 등)
- LaTeX(lualatex/xelatex) 문서 컴파일, `pypdf`/`pdftotext`로 텍스트 레이어 추출
- Notion MCP, Gmail 커넥터 연동 지원, GitHub Actions 기반 CI(LaTeX 스모크 컴파일, 린트, 타입체크)

### 주목 이유
Trendshift 트렌딩에 등재되었고 GitHub star 43,933개를 기록하며 급성장 중입니다. AI 에이전트를 실무형 개인 도구로 확장한 대표적 사례로, "Claude Code로 실제 취업에 성공했다"는 저자의 실화가 신뢰도와 화제성을 높였습니다. MIT 라이선스로 완전 오픈소스이며, 포털/템플릿/평가기준을 자유롭게 확장 가능한 구조가 커뮤니티 포크를 활발히 유도하고 있습니다.

### 실용성 평가
Claude Code 유료 구독(또는 API 크레딧)과 LaTeX 배포판 설치가 전제 조건이라 진입 장벽이 있으며, 기본 제공 채용 포털은 덴마크 시장 중심(단, LinkedIn·freehire는 국가 무관)입니다. `/add-portal`, `/add-template`로 로컬화가 가능하지만 직접 코드 리뷰·설정이 필요해 완전한 "설치 후 즉시 사용"은 아닙니다. 다만 CI, 보안 가드(`security_guards.py`), 문서화가 잘 갖춰져 있어 성숙도는 높은 편이며, 개인정보를 로컬 fork에 저장하는 구조라 프라이버시 측면도 고려되어 있습니다.

---

## 4. [kelseyhightower/kubernetes-the-hard-way](https://github.com/kelseyhightower/kubernetes-the-hard-way)

> Bootstrap Kubernetes the hard way. No scripts.

- **Stars**: 50,120
- **License**: Apache-2.0

### 한줄 요약
자동화 도구 없이 Kubernetes 클러스터의 각 구성요소를 처음부터 직접 부트스트랩하며 내부 동작 원리를 학습하는 실습형 튜토리얼입니다.

### 주요 기능
- 컨트롤 플레인 1대, 워커 노드 2대로 구성된 최소 클러스터를 처음부터 구축
- CA 구축 및 TLS 인증서 생성, 인증용 kubeconfig 파일 작성 등 보안 설정을 수동으로 진행
- etcd 클러스터, Kubernetes 컨트롤 플레인, 워커 노드를 단계별로 부트스트랩
- 데이터 암호화 설정, Pod 네트워크 라우팅, kubectl 원격 접속 구성까지 커버
- 13개 문서(01~13)로 구성된 순차적 랩(lab) 형식 가이드 제공

### 사용 시나리오
- CKA/CKAD 등 Kubernetes 자격증 준비생이 내부 아키텍처를 깊이 이해하고자 할 때
- kubeadm, minikube 같은 자동화 도구 뒤에 숨겨진 인증서 발급, etcd 클러스터링, kube-apiserver·kubelet 통신 구조를 직접 체험하고 싶을 때
- 플랫폼 엔지니어나 SRE가 온보딩 교육 자료로 활용할 때
- ARM64/AMD64 기반 VM 또는 물리 서버 4대(점프박스 포함)를 준비할 수 있는 학습 환경에서 실습

### 기술 스택
- 특정 프로그래밍 언어 기반 도구가 아닌 Shell/CLI 명령과 Markdown 문서로 구성
- 핵심 컴포넌트 버전: kubernetes v1.32.x, containerd v2.1.x, cni v1.6.x, etcd v3.6.x
- 스크립트 없이(No scripts) 순수 명령어 실행으로 클러스터를 구성하는 방식
- 라이선스는 저장소 자체는 Apache-2.0, 문서 콘텐츠는 CC BY-NC-SA 4.0 별도 적용

### 주목 이유
- kelseyhightower가 만든 Kubernetes 학습계의 스테디셀러로, 50,000개 이상의 star를 보유한 대표적인 인프라 교육 자료
- 최근 커밋에서 Kubernetes v1.32, containerd v2.1 등 최신 버전으로 업데이트되며 꾸준히 관리되고 있어 재조명받는 중
- Kubernetes 생태계 변화(containerd 2.x 전환 등)를 따라가는 실습 자료로서 지속적인 재방문 가치가 있음

### 실용성 평가
- 프로덕션용이 아닌 순수 학습 목적이며, 저장소 자체도 이를 명시하고 있어 실제 운영 환경 적용은 부적합
- VM 4대 이상의 인프라 준비와 수 시간의 시간 투자가 필요해 즉시 완료 가능한 자료는 아님
- 문서화 품질과 관리 활성도가 높아 최신 버전 기준으로 안정적으로 따라 할 수 있으나, 명령어 오타나 환경 차이로 막힐 경우 별도 커뮤니티 지원은 제한적임

---

## 5. [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat)

> Enhanced ChatGPT Clone: Features Agents, MCP, Skills, DeepSeek, Anthropic, AWS, OpenAI, Responses API, Azure, Groq, o1, GPT-5, Mistral, OpenRouter, Vertex AI, Gemini, Artifacts, AI model switching, message search, Code Interpreter, langchain, DALL-E-3, OpenAPI Actions, Functions, Secure Multi-User Auth, Presets, open-source for self-hosting. Active

- **Stars**: 44,953
- **Language**: TypeScript
- **Topics**: ai, anthropic, artifacts, aws, azure, chatgpt, chatgpt-clone, claude, clone, deepseek, gemini, google, gpt-5, librechat, mcp, o1, openai, responses-api, vision, webui
- **License**: MIT

### 한줄 요약
LibreChat은 OpenAI, Anthropic(Claude), AWS Bedrock, Google Vertex AI 등 주요 AI 모델과 MCP·Agents·Code Interpreter를 하나의 인터페이스에 통합한 오픈소스 셀프호스팅 ChatGPT 클론입니다.

### 주요 기능
- **다중 AI 모델 지원**: Anthropic, AWS Bedrock, OpenAI, Azure, Google Vertex AI, Ollama, Groq, Mistral 등 거의 모든 주요 LLM 프로바이더와 OpenAI 호환 Custom Endpoint 연동
- **Agents & MCP & Skills**: 노코드 커스텀 어시스턴트 제작, Model Context Protocol(MCP) 서버 연동, `SKILL.md` 기반 재사용 가능한 워크플로우, Subagent(하위 에이전트) 위임 실행
- **Code Interpreter & Artifacts**: Python·Go·Rust 등 다국어 샌드박스 코드 실행, React/HTML/Mermaid 기반 생성형 UI(Artifacts) 지원
- **웹 검색 & 이미지 생성**: 검색·스크래핑·재랭킹 결합 웹 검색, GPT-Image-1·DALL-E·Stable Diffusion·Flux 기반 이미지 생성/편집
- **엔터프라이즈급 운영 기능**: OAuth2/LDAP 다중 사용자 인증, 관리자 패널, Resumable Streams(Redis 기반 스트림 재연결), OpenTelemetry/Langfuse 관측성

### 사용 시나리오
- 회사·팀이 여러 LLM API 키를 하나의 UI에서 통합 관리하며 ChatGPT 대체 사내 챗봇을 자체 서버에 구축할 때
- MCP 서버와 Agent Marketplace를 활용해 코드 실행·파일 검색·이미지 생성 등 커스텀 AI 업무 자동화 도구를 만들 때
- 개인정보 보호가 중요한 환경에서 완전 로컬/온프레미스로 AI 채팅 인프라를 운영하고 싶을 때

### 기술 스택
- **언어**: TypeScript 기반 풀스택(React 프런트엔드 + Node.js 백엔드)
- **아키텍처**: 단일 서버부터 Redis 기반 수평 확장 배포까지 지원, ClickHouse/code-interpreter를 활용한 샌드박스 실행, S3+CloudFront 미디어 전송 옵션
- **배포**: Docker Compose, Railway, Zeabur, Sealos 등 원클릭 배포 지원, MIT 라이선스

### 주목 이유
44,933 stars를 보유한 대표적 오픈소스 ChatGPT 대체재로, 최근 v0.8.8-rc4 릴리스에서 Agents API 공개 문서화, Trace Viewer(대화 추적 뷰어), Skills 기능, MCP 신뢰성 개선(OAuth 리플리카 간 동기화) 등을 추가하며 빠르게 발전 중입니다. Trendshift·ROSS Index에서도 성장세가 확인된 프로젝트입니다.

### 실용성 평가
Docker Compose로 손쉽게 자체 호스팅이 가능하며 문서·다국어(한국어 포함) 지원도 우수해 즉시 도입 가능한 수준입니다. 다만 Agents/Skills/Attached Workspaces 같은 최신 기능은 "highly experimental"로 표시되어 있어 프로덕션 적용 전 검증이 필요하며, 다양한 프로바이더 설정과 MCP 연동에는 초기 구성 작업이 요구됩니다.

---
