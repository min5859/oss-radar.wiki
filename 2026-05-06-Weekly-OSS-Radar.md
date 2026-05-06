# Weekly OSS Radar - 2026-05-06

> Auto-generated on 2026-05-06 09:04 KST

---

## 1. [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)

> A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls.

- **Stars**: 113,814

### 한줄 요약
Andrej Karpathy의 LLM 코딩 실패 패턴 분석을 바탕으로, Claude Code의 행동을 개선하는 단일 `CLAUDE.md` 파일 가이드라인 모음.

---

### 주요 기능
- **Think Before Coding**: 모호한 상황에서 추측 대신 명시적 가정 서술 및 트레이드오프 제시를 강제
- **Simplicity First**: 요청 범위를 초과하는 추상화·유연성·에러 핸들링을 금지하여 코드 비대화 방지
- **Surgical Changes**: 요청과 무관한 코드·주석·포맷 수정을 차단하고, 변경된 줄마다 요청으로 역추적 가능성 요구
- **Goal-Driven Execution**: 명령형 지시 대신 검증 가능한 성공 기준(테스트 통과 등)으로 변환하여 LLM 자율 루프 활용
- **Claude Code Plugin / CLAUDE.md 이중 설치**: 프로젝트 전체 적용(플러그인)과 개별 프로젝트 적용(파일 복사) 모두 지원

---

### 사용 시나리오
- AI 코딩 보조 도구(Claude Code, Cursor)를 실무에 도입했으나 불필요한 리팩터링, 과도한 추상화, 엉뚱한 코드 수정이 반복되어 신뢰도가 낮은 팀
- "버그 수정"을 요청했더니 1,000줄 리팩터링이 날아온 경험이 있는 개발자
- PR 리뷰 시 AI가 만든 drive-by 수정으로 diff가 오염되는 상황을 줄이려는 프로젝트

---

### 기술 스택
- **언어**: 없음 (순수 마크다운 `CLAUDE.md` 단일 파일)
- **의존성**: Claude Code 또는 Cursor — 런타임 의존성 없음
- **아키텍처**: 프롬프트 엔지니어링 레이어. 코드베이스에 삽입하는 시스템 프롬프트 형태로 동작하며, Claude Code의 플러그인 마켓플레이스(`/plugin install`)로도 전역 적용 가능

---

### 주목 이유
**113,814 stars**를 기록하며 GitHub 트렌딩 최상위권에 오른 핵심 배경은 Andrej Karpathy의 직접적인 언급이다. Karpathy는 "LLM은 혼란을 관리하지 않고, 트레이드오프를 제시하지 않으며, 코드를 과도하게 복잡하게 만든다"는 X(구 Twitter) 포스트로 커뮤니티의 공감을 얻었고, 이 프로젝트는 그 문제의식을 즉시 적용 가능한 파일 하나로 압축했다. Claude Code 채택이 급증하는 시점에 "AI 코딩 보조 도구를 어떻게 길들일 것인가"라는 실용적 질문에 답한 것이 폭발적 반응의 원인이다.

---

### 실용성 평가
**즉시 사용 가능.** `curl` 명령 한 줄 또는 플러그인 설치로 적용 완료되며, 기존 `CLAUDE.md`에 append 방식도 지원한다. 성숙도는 높지 않으나(버전 태그 없음, 단일 파일), 내용 자체가 단순하기 때문에 복잡성 리스크가 없다. **주의점**: 이 가이드라인은 "속도보다 신중함"을 택하므로, 간단한 타이포 수정 같은 trivial한 작업에서는 오히려 과잉 절차로 느껴질 수 있다. 또한 Claude Code 전용 설계이므로 GPT 기반 도구에는 직접 적용 불가.

---

## 2. [bytedance/deer-flow](https://github.com/bytedance/deer-flow)

> An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.

- **Stars**: 65,149
- **Language**: Python
- **Topics**: agent, agentic, agentic-framework, agentic-workflow, ai, ai-agents, deep-research, harness, langchain, langgraph, langmanus, llm, multi-agent, nodejs, podcast, python, superagent, typescript
- **License**: MIT

### 한줄 요약
ByteDance가 공개한 오픈소스 Super Agent 하네스로, 서브에이전트·메모리·샌드박스를 조율해 리서치·코딩·콘텐츠 생성 등 수분~수시간짜리 복잡한 작업을 자율적으로 수행한다.

---

### 주요 기능
- **멀티 서브에이전트 오케스트레이션**: Lead Agent가 복잡한 작업을 동적으로 분해해 병렬 서브에이전트를 생성·통합, 심층 리서치나 대형 보고서 생성에 특화
- **샌드박스 실행 환경**: Docker/Kubernetes 기반 격리 컨테이너에서 코드 실행·파일 읽기·쓰기를 직접 수행하며 `/mnt/user-data/` 구조로 업로드·워크스페이스·출력물 관리
- **확장형 Skills 시스템**: Markdown 기반 `.skill` 아카이브로 리서치, 보고서 생성, 슬라이드 제작, 웹페이지, 이미지/영상 생성 등을 추가하거나 교체 가능
- **장기 메모리(Long-Term Memory)**: 세션 종료 후에도 사용자 프로필·선호·지식을 로컬에 영속 저장해 반복 사용할수록 개인화
- **다채널 IM 통합**: Telegram·Slack·Feishu/Lark·WeChat·WeCom·DingTalk를 `config.yaml` 설정만으로 연결, 공개 IP 없이 챗봇 인터페이스로 활용 가능

---

### 사용 시나리오
- **딥 리서치 자동화**: 특정 주제에 대해 수십 개의 서브에이전트가 각각 다른 각도에서 정보를 수집한 후 단일 보고서로 통합
- **데이터 파이프라인 및 대시보드 생성**: 코드 작성부터 실행, 시각화 결과물 저장까지 에이전트가 직접 수행
- **슬라이드·웹페이지 자동 생성**: 리서치 결과를 바탕으로 프레젠테이션 또는 웹 콘텐츠를 원스톱으로 제작
- **사내 메신저 AI 비서**: Slack·DingTalk 등 기업 메신저에 연결해 팀원이 `/new` 명령으로 리서치 작업을 위임

---

### 기술 스택
- **언어**: Python 3.12+, Node.js 22+(TypeScript 프론트엔드)
- **핵심 프레임워크**: LangGraph(멀티에이전트 워크플로우), LangChain(LLM 인터랙션)
- **모델 지원**: OpenAI-compatible API 전체 + vLLM, Claude Code OAuth, Codex CLI, OpenRouter 등 CLI 백엔드까지 지원; Doubao-Seed-2.0-Code, DeepSeek v3.2, Kimi 2.5 권장
- **인프라**: Docker/Kubernetes 샌드박스, nginx 리버스 프록시, LangSmith/Langfuse 트레이싱
- **관찰성**: LangSmith와 Langfuse 동시 활성화 지원

---

### 주목 이유
2026년 2월 28일 버전 2.0 공개 직후 **GitHub 트렌딩 1위**를 기록했으며, 현재 **65,149 stars**를 보유하고 있다. v1이 단순 Deep Research 프레임워크였다면 v2는 코드를 완전히 새로 작성해 "Super Agent Harness"로 포지셔닝을 전환했다는 점이 큰 화제가 됐다. ByteDance의 자사 클라우드(Volcengine)와의 Coding Plan 연동, InfoQuest 검색 툴셋 통합, Claude Code 플러그인 지원 등 에코시스템 확장이 빠르게 진행 중이다. Super Agent·Long-Horizon Agent 트렌드가 업계 핵심 키워드로 부상한 시점과 맞물려 주목도가 급상승했다.

---

### 실용성 평가
**즉시 사용 가능 수준**: `make setup` 위저드가 설정 대부분을 자동화하고 Docker 원라인 기동을 지원해 진입 장벽이 낮다. 단, 권장 스펙이 8 vCPU·16GB RAM이므로 저사양 로컬 환경에서는 체감 성능이 크게 떨어질 수 있다.

**성숙도**: v2.0 직후라 기능 변동이 잦고 v1 코드와 완전 단절되어 있어 마이그레이션 경로가 없다. 그러나 CI 테스트, Pydantic 스키마 검증, 보안 권고사항 문서화 등 프로덕션 고려가 반영되어 있다.

**주의점**: 시스템 명령 실행·파일 읽기/쓰기 등 고권한 기능이 있어 공개 네트워크 배포 시 IP 허용 목록과 인증 게이트웨이 설정이 필수다. 로컬 신뢰 환경 전용으로 설계되었음을 README에서 명시적으로 경고하고 있다.

---

## 3. [daytonaio/daytona](https://github.com/daytonaio/daytona)

> Daytona is a Secure and Elastic Infrastructure for Running AI-Generated Code

- **Stars**: 72,380
- **Language**: TypeScript
- **Topics**: agentic-workflow, ai, ai-agents, ai-runtime, ai-sandboxes, code-execution, code-interpreter, developer-tools
- **License**: AGPL-3.0

### 한줄 요약
AI 에이전트가 생성한 코드를 90ms 이내에 안전하게 실행할 수 있는 격리 샌드박스 인프라 플랫폼.

---

### 주요 기능

- **고속 샌드박스 기동**: 코드 실행까지 90ms 미만으로 완전 격리된 가상 컴퓨터(전용 커널, 파일시스템, 네트워크 스택, vCPU/RAM/디스크)를 제공
- **상태 보존 스냅샷**: 세션 간 환경 상태를 영속적으로 저장해, AI 에이전트가 중단 없이 장기 작업을 이어갈 수 있음
- **멀티 언어 SDK**: Python, TypeScript, Ruby, Go, Java 5개 언어 SDK를 공식 제공하며, OpenAPI 기반 REST 클라이언트로 통합
- **에이전트 도구 풀**: 파일시스템 조작, Git 연산, LSP(Language Server Protocol), MCP 서버, PTY, 컴퓨터 조작(Computer Use) 등 AI 에이전트가 필요한 프로그래밍 인터페이스 일괄 제공
- **유연한 배포 모델**: 관리형 SaaS(`app.daytona.io`), 자체 호스팅(Docker Compose), 하이브리드(Daytona 오케스트레이션 + 자체 컴퓨팅) 세 가지 방식 지원

---

### 사용 시나리오

- **AI 코드 인터프리터**: Claude, GPT 등 LLM이 생성한 Python/TypeScript 코드를 호스트 환경 오염 없이 실시간 실행
- **자율 AI 에이전트**: 파일 수정, 테스트 실행, Git 커밋까지 이어지는 다단계 에이전트 워크플로우를 격리 환경에서 안전하게 수행
- **코딩 교육 플랫폼**: 수강생마다 독립된 샌드박스를 즉시 제공하여 환경 충돌 없는 실습 환경 구성
- **CI/CD 코드 실행**: 대규모 병렬 샌드박스를 활용해 테스트 워크로드를 탄력적으로 분산 처리

---

### 기술 스택

- **주요 언어**: TypeScript(API, 대시보드), Go(CLI, Runner), Python/Ruby/Java(SDK)
- **API 레이어**: NestJS 기반 RESTful 서비스
- **컨테이너**: OCI/Docker 호환 런타임 위에서 샌드박스 구동
- **개발 환경**: Nix flake로 언어별 dev shell 제공, devcontainer 지원
- **관측성**: OpenTelemetry 수집기 내장, 감사 로그, 웹훅
- **아키텍처**: Interface plane → Control plane → Compute plane 3계층 분리

---

### 주목 이유

2025년 들어 Claude Code, Devin 등 **자율 코딩 에이전트**의 실용화가 가속되면서, AI가 생성한 코드를 안전하게 실행할 격리 런타임 수요가 폭증하고 있다. Daytona는 이 공백을 정면으로 겨냥한 포지셔닝으로 **72,000+ stars**를 달성했다. MCP 서버를 네이티브 지원하고 Computer Use API와 직접 연동되는 점이 현재 AI 에이전트 생태계 흐름과 정확히 맞물린다.

---

### 실용성 평가

- **성숙도**: 관리형 SaaS가 운영 중이고 5개 언어 SDK가 패키지 매니저에 배포되어 있어 즉시 사용 가능한 수준. Python SDK 기준 `pip install daytona` 한 줄로 시작 가능
- **주의점**: 라이선스가 **AGPL-3.0**이므로 자체 호스팅 후 서비스로 배포할 경우 소스 공개 의무 발생. 관리형 SaaS는 유료 과금 구조. 완전한 자체 운영을 원하면 Docker Compose 스택을 직접 관리해야 함
- **추천 대상**: AI 에이전트 파이프라인을 구축하는 스타트업, 코드 실행 기능이 필요한 LLM 애플리케이션 개발자

---

## 4. [jeecgboot/JeecgBoot](https://github.com/jeecgboot/JeecgBoot)

> AI低代码平台，支持「低代码 + 零代码」双模式：零代码 5 分钟搭建业务系统，低代码模式一键生成前后端代码。 内置AI 应用，支持AI聊天、知识库、流程编排、MCP与插件，支持各种模型。Skills能力实现：一句话画流程图、设计表单、生成系统。 引领 AI生成→在线配置→代码生成→手工合并的开发模式，解决Java项目80%的重复工作，快速提高效率，又不失灵活性。

- **Stars**: 46,074
- **Language**: Java
- **Topics**: activiti, agent, ai, antd, claude-code, cli, codegenerator, codex, flowable, langchain4j, llm, low-code, mcp, mybatis-plus, rag, skills, spring-ai, springboot, springcloud, vue3
- **License**: Apache-2.0

### 한줄 요약
Java 기반의 엔터프라이즈급 AI 저코드(Low-Code) 개발 플랫폼으로, 자연어 한 문장으로 전체 비즈니스 시스템을 생성하는 "AI Skills" 기능을 탑재한 풀스택 개발 도구다.

---

### 주요 기능

- **AI Skills 자연어 프로그래밍**: Claude Code와 결합하여 한 문장으로 CRUD 코드(전/후단 + SQL + 메뉴 권한) 전체를 자동 생성. BPMN 흐름도, 보고서, 대시보드까지 자연어 한 마디로 완성
- **저코드 + 제로코드 이중 모드**: 개발자는 코드 생성기(저코드)를, 비개발 업무 담당자는 온라인 폼/보고서 설정(제로코드)을 동일 플랫폼에서 사용. 전체 Java 프로젝트 반복 작업의 80% 절감을 표방
- **내장 AI 애플리케이션 플랫폼**: ChatGPT, DeepSeek, Ollama, 千問(Qwen) 등 주요 LLM 호환. AI 챗봇, RAG 기반 지식 베이스, MCP 플러그인 관리, 흐름 편성(Flow Orchestration) 기능을 Dify와 유사한 형태로 통합 제공
- **엔터프라이즈 워크플로우**: Flowable BPM 엔진 기반의 온라인 흐름 설계, 표단 디자이너, OA 결재 자동화. 페이지 설정만으로 흐름 방향 구성 가능
- **데이터 시각화 도구 내장**: JimuReport(보고서 설계), JimuBI(대화면·대시보드 설계)를 자체 개발하여 드래그앤드롭으로 복잡한 시각화 화면 제작 가능

---

### 사용 시나리오

- **사내 업무 시스템 구축**: MIS, OA, ERP, CRM 등 반복적인 CRUD 중심 기업 정보 시스템을 코드 생성기로 빠르게 구축할 때 핵심 부스터로 활용
- **AI 애플리케이션 프로토타이핑**: LLM 기반 챗봇이나 사내 문서 지식 베이스를 Dify 없이 JeecgBoot 단독으로 구성하고 싶은 팀에 적합
- **중국 공공기관·신창(信創) 환경**: 국산 OS(麒麟), 국산 DB(達夢·人大金倉), 국산 미들웨어(TongWeb) 호환을 공식 지원하므로 중국 공공 조달 프로젝트에 직접 적용 가능
- **멀티 플랫폼 앱 동시 개발**: Uniapp3 기반 APP 프레임워크를 통해 H5, 소형 프로그램, Android, iOS, 홍멍(HarmonyOS) Next까지 단일 코드베이스로 대응

---

### 기술 스택

| 영역 | 구성 요소 |
|------|-----------|
| **백엔드** | Java 17(21/24 지원), Spring Boot 3.5.5, Spring Cloud Alibaba 2023.0.3.3, MyBatis-Plus 3.5.12, Apache Shiro 2.0.4, JWT 4.5.0 |
| **프론트엔드** | Vue 3 + TypeScript + Vite 6 + Ant Design Vue 4 + Pinia + ECharts + UnoCSS |
| **마이크로서비스** | Nacos, Gateway, Sentinel, Skywalking, RabbitMQ, xxl-job, Seata |
| **AI 연동** | Spring AI, LangChain4j, MCP, RAG 파이프라인, 벡터 DB 연동 |
| **DB** | MySQL, PostgreSQL, Oracle, SQL Server, MariaDB, 達夢, 人大金倉, TiDB 등 8종 |
| **인프라** | Docker Compose, Kubernetes, Jenkins, MinIO, 알리바바 OSS, Redis |

아키텍처는 단일 모놀리식 ↔ 마이크로서비스 전환을 코드 변경 없이 지원하는 것이 특징이다.

---

### 주목 이유

2026년 4월 30일에 버전 3.9.2를 릴리스하며 **AI Skills(자연어 프로그래밍)** 기능을 전면 공개한 것이 이번 주 관심의 핵심이다. Claude Code와의 직접 연동(토픽에 `claude-code`, `codex` 명시)을 통해 "프롬프트 한 문장 → 완성된 운영 시스템"이라는 흐름을 처음으로 저코드 플랫폼에서 실증한 사례로 주목받고 있다. MCP 지원, Spring AI·LangChain4j 통합, GitHub Stars **46,074개**라는 대규모 커뮤니티도 신뢰 지표로 작용한다.

---

### 실용성 평가

**성숙도**: 높음. 2019년부터 운영된 프로젝트로, 문서·튜토리얼·QQ 커뮤니티가 체계적으로 구축되어 있다. Apache License 2.0이므로 상업적 활용도 가능하다.

**즉시 사용 가능성**: 중국어 중심 생태계(문서, 커뮤니티, UI 기본 언어)이므로 **한국 기업이 그대로 도입하기엔 언어 현지화 작업이 필요**하다. Spring Boot 3.5 + Vue3 최신 스택이어서 국내 Java 개발자의 학습 곡선은 낮은 편이다.

**주의점**: 핵심 AI Skills 기능은 Claude Code CLI 설치가 전제 조건이며, 별도 LLM API 비용이 발생한다. 또한 기능 범위가 매우 광범위하여 소규모 팀이 전체를 운영·유지보수하기엔 초기 학습 비용이 상당할 수 있다. 기본 관리자 계정(`admin/123456`)을 반드시 즉시 변경해야 한다.

---

## 5. [OpenBB-finance/OpenBB](https://github.com/OpenBB-finance/OpenBB)

> Financial data platform for analysts, quants and AI agents.

- **Stars**: 67,061
- **Language**: Python
- **Topics**: ai, crypto, derivatives, economics, equity, finance, fixed-income, machine-learning, openbb, options, python, quantitative-finance, stocks
- **License**: NOASSERTION

### 한줄 요약
OpenBB는 퀀트·애널리스트·AI 에이전트를 위한 오픈소스 금융 데이터 통합 플랫폼으로, "한 번 연결, 어디서나 소비"라는 아키텍처로 다양한 금융 데이터 소스를 단일 인터페이스로 제공한다.

---

### 주요 기능
- **통합 데이터 레이어**: 주식, 암호화폐, 파생상품, 채권, 경제지표 등 다양한 자산군의 데이터를 단일 Python API(`obb.*`)로 조회
- **다중 소비 경로**: Python 환경, REST API, MCP 서버, Excel, OpenBB Workspace UI 등 하나의 연결로 여러 인터페이스에 동시 노출
- **FastAPI 백엔드 내장**: `openbb-api` 명령 한 줄로 로컬 REST 서버(포트 6900) 즉시 구동, 외부 대시보드와 연동 가능
- **AI 에이전트 지원**: MCP(Model Context Protocol) 서버로 동작하여 LLM 기반 AI 코파일럿이 금융 데이터를 직접 호출 가능
- **CLI 도구 제공**: `openbb-cli` 패키지로 터미널에서 바로 데이터 조회 가능

---

### 사용 시나리오
- **퀀트 리서처**: `pip install openbb` 후 단 3줄 코드로 AAPL 과거 가격 DataFrame 획득, 백테스팅 파이프라인에 즉시 투입
- **AI 에이전트 개발자**: OpenBB를 MCP 서버로 등록하면 Claude·GPT 등 LLM이 실시간 금융 데이터를 툴 호출로 직접 수집
- **기업 애널리스트**: OpenBB Workspace(pro.openbb.co)와 연동해 사내 독점 데이터 소스를 Excel·대시보드에 통합

---

### 기술 스택
- **언어**: Python 3.9.21 ~ 3.12
- **웹 프레임워크**: FastAPI + Uvicorn (REST API 레이어)
- **패키지 배포**: PyPI (`openbb`, `openbb-cli`, `openbb[all]`)
- **프로토콜**: MCP(Model Context Protocol) 서버 지원으로 AI 에이전트 네이티브 통합
- **라이선스**: AGPLv3 (상업적 사용 시 소스 공개 의무 주의)
- **아키텍처**: 데이터 소스 프로바이더를 플러그인으로 교체 가능한 확장형 레이어 구조

---

### 주목 이유
2025년 현재 LLM 기반 AI 에이전트가 실시간 외부 데이터를 필요로 하는 수요가 폭증하면서, MCP 프로토콜을 네이티브 지원하는 금융 데이터 레이어로서 OpenBB의 포지셔닝이 급부상하고 있다. 기존 Bloomberg Terminal·Refinitiv 대비 압도적으로 낮은 진입 장벽(무료 오픈소스)과 AI 코파일럿 통합 지원이 맞물려 GitHub Star 67,061개를 기록하며 금융 오픈소스 생태계에서 사실상 표준 자리를 굳혀가고 있다.

---

### 실용성 평가
- **즉시 사용 가능**: `pip install openbb` 한 줄로 설치, 코드 3줄로 실제 데이터 조회 가능한 수준의 DX(개발자 경험)
- **성숙도**: Star 6.7만, 다수 외부 컨트리뷰터, 체계적인 문서화(docs.openbb.co) 및 Discord 커뮤니티 운영 중으로 프로덕션 검토 가능 수준
- **주의점 1**: AGPLv3 라이선스 특성상 이를 내장한 상업 서비스는 소스 공개 의무가 발생하므로 엔터프라이즈 도입 전 법무 검토 필요
- **주의점 2**: 무료 공개 데이터 소스의 정확성·완전성은 보장되지 않으며, 프리미엄 데이터 프로바이더 연동 시 별도 라이선스 비용 발생
- **주의점 3**: OpenBB Workspace(pro.openbb.co)의 기업용 UI는 별도 유료 서비스로, 오픈소스 범위와 명확히 구분 필요

---
