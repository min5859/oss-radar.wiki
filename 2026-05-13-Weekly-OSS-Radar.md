# Weekly OSS Radar - 2026-05-13

> Auto-generated on 2026-05-13 09:04 KST

---

## 1. [rtk-ai/rtk](https://github.com/rtk-ai/rtk)

> CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies

- **Stars**: 46,714
- **Language**: Rust
- **Topics**: agentic-coding, ai-coding, anthropic, claude-code, cli, command-line-tool, cost-reduction, developer-tools, llm, open-source, productivity, rust, token-optimization
- **License**: Apache-2.0

### 한줄 요약
LLM 에이전트(Claude Code, Cursor 등)가 실행하는 CLI 명령어 출력을 AI 컨텍스트에 전달하기 전에 필터링·압축하여 토큰 소비를 60~90% 줄여주는 Rust 기반 CLI 프록시.

---

### 주요 기능
- **자동 명령어 재작성**: `git status` → `rtk git status` 처럼 PreToolUse 훅이 투명하게 가로채 압축 출력으로 대체
- **100+ 명령어 지원**: git, cargo, pytest, jest, docker, kubectl, AWS CLI, ESLint 등 광범위한 생태계 커버
- **4단계 압축 전략**: 노이즈 제거(Smart Filtering) → 유사 항목 묶기(Grouping) → 관련 내용만 유지(Truncation) → 중복 제거(Deduplication)
- **실패 시 원본 보존**: 명령 실패 시 `~/.local/share/rtk/tee/` 에 원본 출력을 저장해 LLM이 재실행 없이 전체 로그 열람 가능
- **절감량 분석**: `rtk gain`, `rtk discover` 로 세션별·일별 토큰 절감 통계 및 미적용 명령어 탐지

---

### 사용 시나리오
- **AI 코딩 비용 절감**: Claude Code로 30분 세션 진행 시 약 118,000토큰 → 23,900토큰으로 압축(약 80% 절감). GPT-4o 기준 API 비용 수백 원 수준의 실질 절감
- **CI/CD 파이프라인**: `rtk init -g --auto-patch` 로 비대화형 환경에 설치해 자동화 워크플로우에서도 토큰 절감
- **멀티 에이전트 환경**: Cursor, Gemini CLI, Codex, Windsurf 등 13종 AI 도구를 동일한 방식으로 지원해 도구 전환 시에도 일관된 절감 효과

---

### 기술 스택
- **언어**: Rust (단일 바이너리, 외부 런타임 의존 없음)
- **오버헤드**: <10ms (필터링 처리 지연)
- **설치**: Homebrew(`brew install rtk`), curl 스크립트, Cargo, 사전 빌드 바이너리 (macOS/Linux/Windows)
- **설정**: `~/.config/rtk/config.toml` TOML 파일로 제외 명령어, tee 모드 등 제어
- **아키텍처**: 훅 방식(PreToolUse) + 명령어별 특화 필터 파이프라인

---

### 주목 이유
2025~2026년 AI 코딩 에이전트 사용이 일상화되면서 **컨텍스트 창 비용**이 개발자의 실질적인 고민이 됐다. Claude Code의 토큰 과금 구조상 반복적인 `git diff`, `cargo test` 출력이 비용의 상당 부분을 차지한다는 사실이 커뮤니티에서 공유되며 주목을 받았다. 46,714개의 Star는 이 문제의 보편성을 방증한다. Apache-2.0(README에는 MIT로 혼용 표기)으로 오픈소스 공개된 점도 빠른 확산에 기여했다.

---

### 실용성 평가
- **즉시 사용 가능**: `brew install rtk && rtk init -g` 두 줄로 Claude Code에 바로 적용 가능. 현재 이 프로젝트의 RTK.md가 이미 설치된 상태
- **성숙도**: v0.28.2, 100+ 명령어, 13종 에이전트 지원으로 충분히 안정적
- **주의점**: Claude Code 내장 도구(`Read`, `Grep`, `Glob`)는 Bash 훅을 우회하므로 해당 도구에는 효과 없음. 셸 명령(`cat`, `rg`, `find`)을 사용하거나 `rtk read`, `rtk grep`을 명시적으로 호출해야 함. Windows 네이티브 환경에서는 자동 재작성 훅이 동작하지 않아 WSL 사용 권장

---

## 2. [agno-agi/agno](https://github.com/agno-agi/agno)

> Build, run, and manage agent platforms.

- **Stars**: 40,085
- **Language**: Python
- **Topics**: agents, ai, ai-agents, developer-tools, python
- **License**: Apache-2.0

### 한줄 요약
Agno는 AI 에이전트를 프로덕션 서비스로 빌드·실행·관리할 수 있는 풀스택 에이전트 플랫폼 SDK다.

---

### 주요 기능
- **3계층 아키텍처**: SDK(에이전트 구축) → Runtime(서비스 실행) → Control Plane(AgentOS UI 관리)로 구성되며, SDK와 Runtime은 완전 오픈소스
- **30줄 코드로 프로덕션 API 구동**: FastAPI 기반 50개 이상의 엔드포인트, SSE·WebSocket 스트리밍, 세션 격리까지 자동 제공
- **인간 승인(Human Approval) 플로우**: `write`, `delete`, `shell` 같은 위험 작업을 실행 전 일시 정지하여 사용자 확인 요구
- **통합 관찰가능성**: OpenTelemetry 트레이싱, 실행 이력, 감사 로그를 별도 인프라 없이 기본 제공
- **100개 이상의 도구 통합 및 멀티 인터페이스**: Slack, Telegram, WhatsApp, Discord, MCP 연동과 크론 스케줄링 내장

---

### 사용 시나리오
- **팀 내 코드 도우미(Coda)**: Slack에 상주하며 코드 리뷰·질의응답을 처리하는 에이전트 서비스 구축
- **자체 학습 데이터 에이전트(Dash)**: 사내 데이터를 6개 컨텍스트 레이어로 그라운딩하여 질의에 답변
- **문서·드라이브 탐색 에이전트(Scout)**: Slack과 Google Drive를 탐색해 질문에 맥락 기반 응답
- **엔터프라이즈 멀티테넌트 플랫폼**: JWT 기반 RBAC와 사용자별 세션 격리가 필요한 B2B SaaS 에이전트 서비스

---

### 기술 스택
- **언어**: Python (Apache-2.0 라이선스)
- **웹 프레임워크**: FastAPI (에이전트 서버 자동 생성)
- **DB**: SQLite(경량), PostgreSQL(세션·메모리), ClickHouse(트레이스 OLAP)
- **모델 지원**: OpenAI GPT, Claude(Anthropic), 기타 멀티 프로바이더
- **관찰가능성**: OpenTelemetry 네이티브 통합
- **패키지 관리**: `uv` 기반 설치 권장
- **아키텍처 특징**: SDK·Runtime 오픈소스, Control Plane(AgentOS UI)만 클라우드 서비스(os.agno.com)

---

### 주목 이유
2025년 AI 에이전트 붐이 심화되며 "에이전트를 어떻게 프로덕션에 올리느냐"가 핵심 과제로 부상했다. Agno는 기존 LangChain·CrewAI 계열이 해결하지 못한 **프로덕션 운영 레이어**(RBAC, 멀티테넌트, 인간 승인, 스케줄링)를 SDK 수준에서 통합 제공하며 차별화한다. GitHub Stars 40,085개는 이 포지셔닝에 대한 시장 검증이다. Claude Agent SDK 공식 지원도 추가되며 Anthropic 생태계 사용자 유입도 가속 중이다.

---

### 실용성 평가
- **성숙도**: 튜토리얼 4종(Coda, Dash, Scout, Starter)과 50개 이상의 API 엔드포인트를 문서화한 수준으로 프로덕션 검증 단계에 진입한 것으로 보임
- **즉시 사용 가능성**: `uv pip install 'agno[os]'` 한 줄로 시작 가능하며, 30줄 코드로 동작하는 퀵스타트는 실질적인 진입 장벽이 낮음
- **주의점**: Control Plane(AgentOS UI)은 클라우드 서비스(os.agno.com)로 제공되어 완전 자체 호스팅 시 관리 UI가 제한됨. 또한 GPT-5.4 등 최신 모델명이 문서에 등장하는 것으로 보아 빠른 업데이트 사이클에 따른 API 변경 위험 상존. 텔레메트리가 기본 활성화(`AGNO_TELEMETRY=false`로 비활성화 필요)되어 있어 기업 환경에서는 정책 검토 필요.

---

## 3. [hpcaitech/ColossalAI](https://github.com/hpcaitech/ColossalAI)

> Making large AI models cheaper, faster and more accessible

- **Stars**: 41,380
- **Language**: Python
- **Topics**: ai, big-model, data-parallelism, deep-learning, distributed-computing, foundation-models, heterogeneous-training, hpc, inference, large-scale, model-parallelism, pipeline-parallelism
- **License**: Apache-2.0

### 한줄 요약
대규모 AI 모델의 분산 학습·추론 비용을 획기적으로 절감해주는 오픈소스 딥러닝 병렬화 프레임워크.

---

### 주요 기능
- **다차원 병렬화 전략**: Data Parallelism, Pipeline Parallelism, 1D/2D/2.5D/3D Tensor Parallelism, Sequence Parallelism, ZeRO Optimizer 등을 통합 지원
- **이기종 메모리 관리**: PatrickStar 기법으로 CPU·GPU 메모리를 혼합 활용하여 단일 GPU에서도 훨씬 큰 모델 학습 가능 (GPT-2 기준 120배 모델 크기)
- **Colossal-Inference**: vLLM 대비 일부 케이스에서 추론 속도 2배, Grok-1 314B 모델은 3.8배 가속
- **완성된 RLHF 파이프라인**: ColossalChat을 통해 ChatGPT 방식의 PPO Stage3 학습을 최대 10배 빠르게 수행
- **AIGC·바이오 가속**: Stable Diffusion 학습 메모리 5.6배 절감, AlphaFold 기반 FastFold로 단백질 구조 예측 3배 가속

---

### 사용 시나리오
- 수백만 달러 GPU 클러스터 없이 **LLM 파인튜닝**을 진행해야 하는 스타트업·연구자 (Colossal-LLaMA-2-7B: 수백 달러, 반나절 학습)
- 단일 서버 다중 GPU 환경에서 **70B급 모델 사전학습**을 빠르게 돌려야 할 때 (LLaMA2-70B 195% 가속)
- 소비자용 GPU(RTX 3080 등)로 **GPT-2 이상 규모 모델**을 실험하려는 개인 연구자
- Stable Diffusion 계열 **AIGC 모델 학습 비용**을 A100 대비 46배 절감하고 싶은 팀
- DeepSeek 671B 등 초대형 모델의 **분산 파인튜닝** 파이프라인을 구축하려는 ML 엔지니어

---

### 기술 스택
- **언어**: Python (PyTorch 기반), CUDA 커널 일부 C++ 구현
- **요구 환경**: PyTorch ≥ 2.2, Python ≥ 3.7, CUDA ≥ 11.0, NVIDIA GPU Compute Capability ≥ 7.0 (V100/RTX20 이상), Linux
- **의존성**: HuggingFace Transformers와 긴밀하게 통합, Docker 이미지 공식 제공
- **아키텍처 특징**: 설정 파일 기반 병렬화 선언으로 기존 단일 GPU 코드를 최소 수정으로 분산 환경에 적용 가능. Auto-Parallelism 기능으로 최적 병렬 전략 자동 탐색. FP8 혼합 정밀도 학습 지원으로 추가 30% 비용 절감

---

### 주목 이유
2025년 2월 DeepSeek 671B 파인튜닝 가이드를 공개하며 다시 한번 주목받았다. DeepSeek 열풍 속에서 오픈소스 커뮤니티가 초대형 MoE 모델을 직접 파인튜닝할 수 있는 실용적 경로를 제시했기 때문이다. NVIDIA Blackwell B200 벤치마크(H200 대비 7B 모델 50%, 70B 모델 70% 이상 처리량 향상)를 빠르게 공개하여 차세대 하드웨어 지원 레퍼런스로도 부각되고 있다. Series A $5,000만 달러 투자 유치(2024년 9월) 이후 HPC-AI Cloud와 연계한 상용 GPU 임대 서비스도 병행해 생태계를 넓히는 중이다.

---

### 실용성 평가
- **성숙도**: GitHub Stars 41,380개, NeurIPS·SC·AAAI·CVPR 등 최상위 학회 공식 튜토리얼 채택. ICPP 2023 논문 발표. 프로덕션 수준의 안정성 검증됨
- **즉시 사용 가능 여부**: `pip install colossalai` 한 줄로 설치 가능하며 HuggingFace 모델과 바로 연동 가능. 단, Linux + NVIDIA GPU 필수이며 Windows 미지원
- **주의점**: CUDA 커널 최초 실행 시 런타임 빌드로 초기 지연 발생. 멀티 노드 환경에서는 네트워크 토폴로지에 따른 병렬 전략 튜닝이 필요하며, 최적 설정 도출에는 HPC 경험이 있으면 유리함. 빠르게 업데이트되는 만큼 nightly 버전과 stable 버전 간 API 변동 주의

---

## 4. [danielmiessler/Fabric](https://github.com/danielmiessler/Fabric)

> Fabric is an open-source framework for augmenting humans using AI. It provides a modular system for solving specific problems using a crowdsourced set of AI prompts that can be used anywhere.

- **Stars**: 41,672
- **Language**: Go
- **Topics**: ai, augmentation, flourishing, life, work
- **License**: MIT

### 한줄 요약
Fabric은 크라우드소싱 방식의 AI 프롬프트(Pattern) 라이브러리와 CLI/REST API를 제공하여, AI를 일상 업무에 손쉽게 통합할 수 있게 해주는 오픈소스 증강 프레임워크다.

---

### 주요 기능
- **Pattern 시스템**: YouTube 요약, 논문 분석, 코드 설명, SNS 포스트 생성 등 수백 개의 검증된 AI 프롬프트를 카테고리별로 관리하고 파이프라인으로 바로 실행
- **다중 AI 제공자 지원**: OpenAI, Anthropic(Claude), Google Gemini, Ollama, Azure OpenAI, Amazon Bedrock, Vertex AI 등 30개 이상의 벤더를 단일 인터페이스로 통합
- **REST API 서버**: `--serve` 옵션으로 HTTP 서버를 기동하고 Swagger UI로 문서화된 엔드포인트를 제공; Ollama 호환 모드도 지원
- **Prompt Strategies**: Chain-of-Thought(cot), Tree-of-Thought(tot), Self-Refine 등 고급 추론 전략을 `--strategy` 플래그 한 줄로 적용
- **YouTube 통합 및 웹 스크래핑**: `-y` 옵션으로 YouTube 영상 트랜스크립트를 추출하거나 `-u` 옵션으로 URL을 마크다운으로 변환해 Pattern에 바로 투입

---

### 사용 시나리오
- 터미널에서 클립보드 내용을 `pbpaste | fabric --pattern summarize`로 즉시 요약
- 긴 YouTube 강연을 `fabric -y "URL" --pattern extract_wisdom`으로 핵심 인사이트만 추출
- Obsidian 같은 마크다운 노트 앱과 연동하여 분석 결과를 날짜별 파일로 자동 저장
- 사내 Microsoft 365 Copilot, Azure AI Gateway를 통해 기업 데이터 기반 AI 워크플로 구축
- REST API를 배포하여 팀 전체가 공유하는 AI 프롬프트 서버로 운영

---

### 기술 스택
- **언어**: Go (v1.4.x 계열, 이전 Python 버전에서 Go로 완전 전환)
- **배포**: 단일 바이너리 배포, Homebrew/Winget/Scoop/AUR 패키지 관리자 지원, Docker 이미지 제공(Docker Hub: `kayvan/fabric`, GHCR)
- **아키텍처**: Pattern을 `~/.config/fabric/patterns/` 디렉터리의 Markdown 파일로 관리하는 플러그인형 구조; 벤더별 플러그인 시스템으로 AI 제공자를 추가
- **주요 의존성**: Jina AI(URL 스크래핑), yt-dlp(YouTube 트랜스크립트), Swagger/OpenAPI(REST 문서화), MSAL(Azure Entra ID 인증)

---

### 주목 이유
2026년 4월 Claude Opus 4.7(1M 토큰 컨텍스트 윈도우) 지원, 3월 OpenAI Codex 플러그인 추가 등 최신 모델 업데이트 속도가 빠르다. GitHub Stars **41,672개**로 AI 툴링 카테고리에서 상위권을 유지하며, 터미널 중심 개발자들 사이에서 "프롬프트 패키지 매니저"로 자리매김하고 있다. 복잡한 AI 앱 개발 없이 검증된 프롬프트를 셸 파이프라인에 바로 연결한다는 철학이 LLM 피로도가 높은 현재 트렌드와 맞닿아 있다.

---

### 실용성 평가
- **성숙도**: MIT 라이선스, v1.4.447까지 빠른 릴리즈 사이클, 크로스플랫폼(macOS/Linux/Windows/ARM) 바이너리 제공으로 프로덕션 사용 가능 수준
- **즉시 사용 가능 여부**: `curl | bash` 한 줄 설치 후 `fabric --setup`으로 즉시 사용 가능; 기존 Python 버전에서 마이그레이션 시 `pipx uninstall` 후 Go 버전 재설치 필요
- **주의점**: 패턴 수가 많아 처음에 어디서 시작할지 파악하는 데 시간이 필요하며, 커스텀 Pattern 작성 시 Markdown 포맷 규칙 숙지 필요. 기업 환경에서는 API 키 관리와 데이터 유출 방지 정책을 별도로 검토해야 한다.

---

## 5. [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills)

> Installable GitHub library of 1,400+ agentic skills for Claude Code, Cursor, Codex CLI, Gemini CLI, Antigravity, and more. Includes installer CLI, bundles, workflows, and official/community skill collections.

- **Stars**: 37,322
- **Language**: Python
- **Topics**: agent-skills, agentic-skills, ai-agent-skills, ai-agents, ai-coding, ai-workflows, antigravity, antigravity-skills, claude-code, claude-code-skills, codex-cli, codex-skills, cursor, cursor-skills, developer-tools, gemini-cli, gemini-skills, kiro, mcp, skill-library
- **License**: MIT

## sickn33/antigravity-awesome-skills 분석 리포트

---

### 한줄 요약

Claude Code, Cursor, Gemini CLI, Codex CLI 등 주요 AI 코딩 어시스턴트에 `npx` 한 줄로 설치 가능한 1,453개 이상의 에이전트 스킬 플레이북 라이브러리.

---

### 주요 기능

- **npm 원클릭 설치**: `npx antigravity-awesome-skills --claude` 등 툴별 플래그로 즉시 스킬 디렉토리에 배포
- **1,453개 SKILL.md 플레이북**: 개발·테스트·보안·인프라·제품·마케팅 전 영역 커버
- **번들 & 워크플로우**: `Web Wizard`, `Security Engineer`, `OSS Maintainer` 등 역할별 큐레이션 번들과 순서형 실행 워크플로우 제공
- **멀티툴 호환**: Claude Code, Cursor, Gemini CLI, Codex CLI, GitHub Copilot, Kiro, OpenCode 등 9개+ 플랫폼 지원
- **플러그인 마켓플레이스 배포**: Claude Code / Codex용 플러그인 안전 배포 경로 별도 제공

---

### 사용 시나리오

- AI 코딩 어시스턴트를 쓰는 개발자가 `@security-auditor` 스킬로 API 엔드포인트 보안 리뷰를 즉시 수행
- SaaS MVP 개발 시 `Essentials + Full-Stack Developer + QA & Testing` 번들을 선택해 에이전트 작업 흐름을 표준화
- 오픈소스 메인테이너가 `@create-pr` 스킬로 PR 패키징을 자동화
- 컨텍스트 초과 문제가 발생하는 팀이 `--risk safe,none --category development,backend` 옵션으로 경량 설치 구성

---

### 기술 스택

- **주 언어**: Python (분석·검증 스크립트), Node.js/npm (설치 CLI)
- **배포 방식**: `npx antigravity-awesome-skills` — npm 패키지 기반 shallow clone 설치
- **스킬 포맷**: `SKILL.md` 마크다운 플레이북 (각 스킬이 독립 파일로 구성)
- **메타데이터**: `CATALOG.md`, `skills_index.json`, `data/*.json` 자동 생성 레지스트리
- **웹 UI**: GitHub Pages 호스팅 브라우저블 카탈로그
- **라이선스**: MIT

아키텍처 특징으로는 스킬 자체가 코드가 아닌 구조화된 마크다운 지시문이라는 점에서, 모델 종속성 없이 어느 AI 에이전트에든 이식 가능한 설계가 돋보인다.

---

### 주목 이유

2026년 현재 AI 코딩 어시스턴트가 단순 자동완성을 넘어 멀티스텝 에이전트 워크플로우로 진화하면서, 에이전트에게 일관된 "작업 방식"을 주입하는 스킬/룰 레이어의 중요성이 급부상했다. Claude Code의 `/skills` 생태계, Gemini CLI의 출시, Codex CLI의 확산이 동시에 맞물리며 이 레포는 모든 툴체인을 단일 카탈로그로 통합하는 포지션을 선점했다. V11.1.0 릴리즈(2026-05-11)와 함께 **37,322 stars**(빠르게 성장 중)를 기록 중이며, Anthropic·Google·Microsoft·Vercel·Supabase 등 주요 기업의 공식 스킬 레포를 통합 집계한다는 점이 신뢰도를 높이고 있다.

---

### 실용성 평가

- **즉시 사용 가능성**: 높음. `npx` 한 줄이면 5분 내 적용 가능하며, Claude Code 플러그인 마켓플레이스 경로도 지원
- **성숙도**: V11.1.0, 37k+ stars, 자동화된 `skill-review` CI 검사, CONTRIBUTING/SECURITY 정책 완비 — 프로덕션 수준으로 성숙
- **주의점**:
  - 1,453개 전체 설치 시 에이전트 컨텍스트 초과(context overload) 위험 → `--category`/`--risk` 필터 또는 번들 선택 필수
  - 커뮤니티 기여 스킬은 품질 편차 존재 — `aptratcn/skill-audit` 스킬로 사전 보안 감사 권장
  - Windows 환경에서 경로 truncation 이슈 보고됨 (전용 복구 가이드 있음)

---
