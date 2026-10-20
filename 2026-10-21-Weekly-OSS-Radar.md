# Weekly OSS Radar - 2026-10-21

> Auto-generated on 2026-10-21 05:02 KST

---

## 1. [vllm-project/vllm](https://github.com/vllm-project/vllm)

> A high-throughput and memory-efficient inference and serving engine for LLMs

- **Stars**: 94,386
- **Language**: Python
- **Topics**: amd, blackwell, cuda, deepseek, deepseek-v3, gpt, gpt-oss, inference, kimi, llama, llm, llm-serving, model-serving, moe, openai, pytorch, qwen, qwen3, tpu, transformer
- **License**: Apache-2.0

### 한줄 요약
vLLM은 PagedAttention 기반으로 LLM 추론과 서빙을 빠르고 저렴하게 처리하는 고처리량·메모리 효율형 오픈소스 엔진입니다.

### 주요 기능
- **PagedAttention과 연속 배칭**: Attention의 KV 메모리를 효율적으로 관리합니다. Continuous batching, chunked prefill, prefix caching도 지원합니다.
- **다양한 양자화와 최적화 커널**: FP8, MXFP4, NVFP4, INT4, GPTQ/AWQ, GGUF를 지원합니다. FlashAttention, FlashInfer, CUTLASS 기반 커널을 사용하고, CUDA/HIP graph와 torch.compile로 실행 속도를 높입니다.
- **Speculative decoding과 분산 추론**: n-gram, EAGLE, DFlash 방식을 지원합니다. Tensor, pipeline, data, expert, context parallelism과 Disaggregated prefill/decode를 제공합니다.
- **호환 API 서버**: OpenAI 호환 API, Anthropic Messages API, gRPC를 제공합니다. Tool calling, 구조화 출력, multi-LoRA도 지원합니다.
- **폭넓은 모델·하드웨어 지원**: Hugging Face의 200개 이상 모델 아키텍처를 지원합니다. NVIDIA, AMD, Intel GPU와 CPU, 그리고 TPU, Gaudi, Ascend 등의 플러그인을 쓸 수 있습니다.

### 사용 시나리오
- 사내 GPU 클러스터에 OpenAI 호환 엔드포인트를 구축해 기존 클라이언트 코드를 그대로 쓰는 경우
- DeepSeek-V3, Qwen3, GPT-OSS 같은 대형 MoE 모델을 다중 GPU로 서빙하는 경우
- 오프라인 배치 추론이나 임베딩 생성으로 대량 처리 비용을 줄이는 경우
- 여러 LoRA 어댑터를 하나의 서버에서 동시에 운영하는 경우

### 기술 스택
Python이 주 언어이고 PyTorch 기반입니다. 성능이 중요한 부분은 CUDA/HIP, CUTLASS, Triton, CuTeDSL 커널로 작성했습니다. 구조화 출력에는 xgrammar나 guidance를 사용합니다. 라이선스는 Apache-2.0이고, `uv pip install vllm`으로 설치합니다.

### 주목 이유
Star가 94,386개이고 기여자가 2,000명 이상인 가장 활발한 AI 오픈소스 중 하나입니다. DeepSeek, Kimi, Qwen3, GPT-OSS 같은 최신 MoE 모델과 Blackwell GPU, NVFP4/MXFP4 양자화를 빠르게 지원합니다. 추론 비용이 중요해지면서 사실상 표준 서빙 엔진으로 자리 잡은 점이 배경입니다.

### 실용성 평가
프로덕션에서 바로 쓸 수 있을 만큼 성숙했고, 문서와 커뮤니티도 탄탄합니다. 다만 주의할 점이 있습니다.
- 기능과 옵션이 많아 튜닝 난이도가 높습니다.
- 하드웨어와 CUDA 버전에 따라 설치 호환성 이슈가 생길 수 있습니다.
- 릴리스 주기가 빨라 버전 업그레이드 때 동작이 바뀔 수 있으니 검증이 필요합니다.
- 이번 요청에는 벤치마크 수치가 없어, 실제 성능은 직접 측정해야 합니다.

---

## 2. [vinvcn/mattpocock-skills-zh-CN](https://github.com/vinvcn/mattpocock-skills-zh-CN)

> Matt Pocock skills 的简体中文本地化：人工审核每一次更新，定期同步上游，支持 Claude、Codex 和 DSH 插件。

- **Stars**: 5,132
- **Language**: JavaScript
- **Topics**: ai-agent, chinese, developer-skills, productivity, prompt-engineering, skills, translation, vibe-coding
- **License**: MIT

### 한줄 요약
Matt Pocock의 `mattpocock/skills`(실무 엔지니어링용 agent skills 모음)를 간체 중국어로 현지화한 비공식 레포로, 상위 레포를 정기 동기화하며 모든 업데이트를 사람이 검수합니다.

### 주요 기능
- 작고 수정하기 쉬우며 조합 가능한 agent skills 제공 (`/grill-me`, `/grill-with-docs`, `/tdd`, `/diagnosing-bugs`, `/to-spec`, `/improve-codebase-architecture` 등)
- `npx skills@latest add vinvcn/mattpocock-skills-zh-CN` 한 줄로 설치하고, 첫 설치 시 `/setup-matt-pocock-skills`로 issue tracker·label·docs 경로를 설정
- Claude Code plugin(`/plugin marketplace add`)과 DeepSeek Harness(dsh) 플러그인(`/zh-<name>` 호출, 상위 레포에는 없는 기능) 지원
- Engineering / Productivity / Misc 카테고리로 분류하고, user-invoked와 model-invoked skills를 구분
- 디렉터리명, 명령어, 코드 블록은 원문 유지, 자연어 설명만 번역 (용어집·기여 가이드 제공)

### 사용 시나리오
AI 코딩 에이전트와 요구사항을 맞추는 grilling 세션, 공통 용어집(GLOSSARY/ADR) 구축, TDD 기반 구현, 까다로운 버그 진단, 코드베이스 구조 개선에 쓸 수 있습니다. 중국어 중심으로 작업하는 팀이나 중국어 최적화 모델에서 특히 유용합니다.

### 기술 스택
레포 언어는 JavaScript로 표기되지만 실질적인 내용은 Markdown 기반 `SKILL.md`와 frontmatter입니다. 설치는 skills.sh installer(npx)를 쓰고, Claude Code plugin 형식과 dsh 플러그인 패키지(`@vinvcn/dsh-mattpocock-skills-zh`)를 함께 제공합니다. 번역 동기화는 Codex가 수행하고, 유지보수자가 PR을 검수해 `main`에 병합합니다. 규칙은 `.skills/translate-skill/SKILL.md`에 있습니다.

### 주목 이유
Stars는 5,132개입니다. GSD, BMAD, Spec-Kit처럼 흐름을 통째로 장악하는 방식 대신, 개발자가 통제권을 유지하는 가벼운 skills가 주목받고 있습니다. 원작자의 뉴스레터 구독자는 약 60,000명이고, Agent Skills 생태계가 커지면서 중국어권 수요도 늘고 있습니다.

### 실용성 평가
MIT 라이선스이고 설치가 간단해 바로 써볼 수 있습니다. 다만 비공식 번역본이어서 상위 레포보다 반영이 늦을 수 있습니다. skills.sh(복사 후 수정)와 plugin(읽기 전용 관리) 방식을 함께 설치하면 skill이 중복되므로 하나만 선택해야 합니다. Codex 네이티브 plugin은 아직 없고, 효과는 `/setup-matt-pocock-skills` 설정과 사용자의 운영 방식에 크게 좌우됩니다.

---

## 3. [romgX/openrelay](https://github.com/romgX/openrelay)

> 几百个免费 AI 模型配额，一键接入本地项目。| Hundreds of free AI model quotas, one-click access to local projects. 

- **Stars**: 2,318
- **Language**: TypeScript
- **Topics**: ai, ai-proxy, aider, cerebras, claude, claude-code, copilot, cursor, developer-tools, free-ai, free-api, groq, kiro, llm-proxy, model-router, openai, openclaw, proxy, windsurf
- **License**: MIT

### 한줄 요약
OpenRelay는 Claude Desktop, Kiro, Groq, Cerebras 등 흩어진 AI 모델 쿼터를 로컬 프록시(`localhost:18765`) 하나로 모아 Claude Code, Aider, Cursor 같은 도구에서 쓰게 해주는 TypeScript 기반 AI 쿼터 라우터입니다.

### 주요 기능
- **쿼터 자동 발견**: Claude Desktop, Kiro, Windsurf, Gemini CLI 등 로컬 소스 13종과 API/로컬 제공자 45종을 합쳐 총 58개 non-virtual provider를 하나의 Web 대시보드(중/영 지원)에서 관리합니다.
- **범용 엔드포인트**: `ANTHROPIC_BASE_URL`을 `http://localhost:18765`로 바꾸면 Anthropic/OpenAI API를 쓰는 어떤 도구든 원하는 쿼터로 구동할 수 있습니다.
- **CLI 원클릭 설정**: Claude Code, OpenClaw, Aider, Goose 등의 모델을 토글로 설정합니다.
- **IDE 프록시**: Cursor와 Windsurf는 ConnectRPC, VS Code Copilot은 Ollama BYOK 브리지, Antigravity는 Gemini REST 프록시로 연결합니다.
- **모델 그룹과 failover**: Groq, Cerebras, SambaNova를 묶어 하나의 가상 모델로 만들고 쿼터가 소진되면 자동 전환합니다.

### 사용 시나리오
Cursor의 월 500회 요청을 다 썼을 때 Kiro나 Groq 쿼터로 계속 코딩할 수 있습니다. Aider는 저지연 Groq로, Goose는 대용량 컨텍스트 Gemini로 보내는 식의 도구별 라우팅도 가능합니다. 여러 무료 티어를 묶어 중단 없는 개발 환경을 만들 때도 유용합니다.

### 기술 스택
- TypeScript 기반이며, Node 설치 없이 실행되는 단일 바이너리로 배포됩니다(Windows, macOS, Linux x64/ARM64).
- 요청 형식 변환 프록시 구조입니다.
- 인증 정보와 API Key는 `~/.openrelay/`에 로컬 저장하고, Linux에서는 `secret-tool`(gnome-keyring)을 사용합니다.
- 프롬프트는 기본적으로 로깅하지 않습니다.

### 주목 이유
AI 코딩 도구마다 구독과 쿼터가 따로 놓여 있고 무료 티어가 늘어나는 흐름 속에서, 이를 통합하는 AI 프록시/라우터 수요가 커지고 있습니다. 중국어 커뮤니티(QQ, Telegram, 포럼)를 기반으로 Star 2,318개를 빠르게 모았습니다. 다만 Star 이벤트로 Pro 체험코드를 주는 홍보 방식이 포함돼 있어 Star 수는 감안해서 봐야 합니다.

### 실용성 평가
바이너리를 받아 바로 실행할 수 있어 진입 장벽은 낮습니다. 다만 주의할 점이 있습니다.
- **라이선스**: 프록시 등 프레임워크는 MIT지만, 모델 그룹과 높은 요청 한도 같은 Pro 기능은 상업 라이선스(Open Core)입니다. 배지는 "Open Core"로 표기돼 있습니다.
- **서비스 약관**: 구독 쿼터를 다른 도구에 재사용하는 방식은 각 서비스 약관을 위반할 수 있어 계정 제재 위험이 있습니다.
- **제약**: Cursor 연동은 experimental이고, 무료 쿼터는 업스트림 정책에 따라 바뀝니다. macOS 바이너리는 서명되지 않았고, Claude Desktop과 Antigravity는 Linux를 지원하지 않습니다.
- **권장**: 개인 실험용으로 먼저 써 보고, 팀이나 업무 환경에서는 도입 전에 약관과 보안 검토를 거치세요.

---

## 4. [yyjeqhc/webcodex](https://github.com/yyjeqhc/webcodex)

> Give cloud AI agents a real development environment on your own machines.

- **Stars**: 2,371
- **Language**: Rust
- **Topics**: agent, chatgpt, claude, claude-code, codex, developer-tools, gemini, gpt-actions, grok, mcp, rust, self-hosted
- **License**: Apache-2.0

### 한줄 요약
WebCodex는 ChatGPT, Claude 같은 클라우드 AI 에이전트(MCP 클라이언트)가 사용자 자신의 머신에 있는 저장소, Git, 개발 도구를 실제 개발 환경처럼 쓸 수 있게 해 주는 Rust 기반 셀프호스팅 툴 런타임입니다.

### 주요 기능
- **코드 이해·수정**: 설정된 프로젝트 경계 안에서 파일을 읽고, 검색하고, 보호 장치(guard)가 있는 상태로 수정합니다.
- **실제 툴체인 실행**: 저장소가 있는 머신에서 명령, 테스트, 포매터, 컴파일러를 그대로 실행합니다.
- **Git 연동**: status와 diff를 확인하며 저장소 작업을 눈에 보이게 검토할 수 있습니다.
- **장기 작업 지원**: Job으로 오래 걸리는 작업을 관찰할 수 있어, 한 번의 모델 턴에 묶이지 않습니다.
- **사람의 검토 지원**: Runtime Console, Workflow Session 증적, Git/diff 리뷰를 제공합니다.

### 사용 시나리오
- 코드를 호스팅 워크스페이스로 옮기지 않고, 챗봇에게 로컬 저장소의 버그 원인 조사와 수정, 테스트 실행을 맡길 때
- `webcodex share` 명령으로 저장소 하나를 임시로 공유해 빠르게 체험할 때
- 여러 대의 컴퓨터를 하나의 Server에 연결해 상시 운영할 때

### 기술 스택
- 언어는 Rust(Apache-2.0)이고, 데스크톱 앱은 Tauri와 Node.js 22를 사용합니다.
- 구조는 AI 클라이언트 → (MCP/HTTPS) → WebCodex Server → 인증된 Runner 연결 → 로컬 저장소와 도구로 이어집니다.
- Server, Runner, CLI, Desktop을 한 패키지로 묶어 제공합니다. 대상은 Windows NSIS, macOS, Debian/Ubuntu `.deb`(x64·arm64)입니다.

### 주목 이유
- Stars 2,371로, Trendshift 배지가 붙을 만큼 GitHub Trending에서 주목받고 있습니다.
- Codex, Claude Code, Gemini, Grok 등 코딩 에이전트와 MCP 생태계가 커지면서 "클라우드 모델 + 로컬 환경" 연결 수요가 늘어난 흐름과 맞닿아 있습니다.
- 코드를 외부로 복사하지 않는다는 점이 강점입니다.

### 실용성 평가
- **체험**: `share` 기반 Quick Trial은 바로 써 볼 수 있습니다.
- **성숙도**: 통합 설치 프로그램 6종은 아직 네이티브 빌드와 설치 검증이 끝나지 않았고, 크로스플랫폼 동일 동작도 보장하지 않습니다. 영구 설치는 개발 중입니다.
- **주의점**: 파일 읽기·수정과 명령 실행 권한이 있으므로 등록할 프로젝트 루트를 최소화해야 합니다. 요청한 파일 내용이 AI 클라이언트로 전달될 수 있고, Git으로 변경 내역을 관리하는 것이 필요합니다.
- 당분간은 개인 실험용으로 적합하고, 프로덕션 도입은 검증 현황을 확인한 뒤 판단하는 편이 좋습니다.

---

## 5. [michael-denyer/pstack-claude](https://github.com/michael-denyer/pstack-claude)

> Claude Code, Codex, Copilot, Pi, OpenCode, Gemini, and Prime Agent versions of Poteto's pstack. Rigorous agent workflows with Cursor primitives translated for other harnesses.

- **Stars**: 3,168
- **Language**: JavaScript
- **Topics**: agent-plugin, agent-skills, agentic-ai, anthropic, chatgpt, claude, claude-code, claude-code-skills, claude-plugin, claude-skills, code-review, codex, codex-cli, codex-plugin, codex-skills, coding-agent, developer-tools, gemini-cli, opencode, pstack
- **License**: MIT

### 한줄 요약
Lauren Tan의 Cursor용 스킬 스택 pstack을 Claude Code, Codex, Copilot, Pi, OpenCode, Gemini, Prime Agent 등 여러 에이전트 하네스에서 쓸 수 있게 포팅한 JavaScript 기반 플러그인입니다.

### 주요 기능
- **poteto-mode**: 사용자가 목표를 말하면 버그 수정, 계획, 기능 개발, 리팩터링, 성능 개선 등 적절한 playbook을 자동으로 호출합니다.
- **검증 중심 워크플로**: 실패 재현, `how`/`why` 조사, 수정 위임, 재실행 순서로 진행하고 통과·실패 증거를 함께 제공합니다.
- **architect / arena / swarm / interrogate**: 설계, 병렬 실행, 리뷰를 위한 스킬 모음입니다.
- **/create-formal-verification-skill**: 동시성 버그처럼 테스트로 잡기 어려운 속성을 검증하고, 다음 에이전트가 재실행할 프로젝트 스킬을 남깁니다.
- **setup-pstack**: 자동 라우팅 on/off, 모델 기본값, 역할별 reasoning effort를 설정합니다.

### 사용 시나리오
"검색 필터가 페이지를 바꾸면 초기화되는 버그를 poteto-mode로 고쳐줘"처럼 요청하면 재현, 원인 조사, 수정, 재검증을 거쳐 결과를 받습니다. 여러 AI 코딩 도구를 함께 쓰는 팀이 같은 워크플로를 공유할 때도 유용합니다.

### 기술 스택
- 언어는 JavaScript이고 라이선스는 MIT입니다.
- 스킬은 `plugins/pstack/skills/`에 마크다운 기반으로 구성됩니다.
- 하네스별 배포 방식이 다릅니다. Claude Code(2.1.292 이상), Codex, Copilot은 plugin marketplace와 세션 시작 hook을 쓰고, Pi는 전용 extension을 씁니다. 나머지는 `~/.agents/skills/` 심볼릭 링크로 설치합니다.
- upstream을 추적하면서 `tools/forks.json`에 정책 포크를 선언합니다.
- 서버와 telemetry는 없습니다.

### 주목 이유
AI 코딩 에이전트가 여러 종류로 늘면서 하네스에 종속되지 않는 스킬·워크플로 공유 수요가 커졌습니다. 이 레포는 Cursor 전용 pstack을 널리 이식했고, 현재 star가 3,168개입니다. 토픽에는 agent-skills, claude-code-skills, codex-plugin 등이 있습니다.

### 실용성 평가
설치 명령이 간단해서 바로 써볼 수 있고, 문서와 CONTRIBUTING, SECURITY 정책도 갖춰져 있습니다. 다만 몇 가지 주의할 점이 있습니다.
- Codex는 `/hooks`에서 hook을 신뢰 처리해야 동작합니다.
- Copilot CLI 1.0.92에서는 `copilot -p` 모드에서 skill을 찾지 못하는 문제가 있습니다.
- hook이 없는 하네스에서는 `poteto-mode`를 직접 호출해야 합니다.
- 세션 transcript 등 읽은 내용은 모델 제공자에게 전달됩니다.
- 비공식 포트여서 upstream 변경과 모델 설정을 따로 확인해야 합니다.

---
