# Weekly OSS Radar - 2026-09-05

> Auto-generated on 2026-09-05 05:02 KST

---

## 1. [feder-cr/AIHawk](https://github.com/feder-cr/AIHawk)

> Open-source AI browser agent: a web browsing agent in plain English, with a browser MCP for Claude Code, Codex and Gemini CLI. A computer-use agent for the web: it browses, clicks, types and reads real sites to do the tasks you describe. Standalone UI included.

- **Stars**: 30,309
- **Language**: Python
- **Topics**: agentic-ai, agents, ai, ai-agent, ai-agents, autonomous-agents, browser, browser-agent, computer-use, job-hunting, job-search, lead-generation, llm, llm-agent, mcp, personal-assistant, python, web-agent, web-automation, web-research
- **License**: MIT

### 한줄 요약
AIHawk는 자연어 지시를 받아 실제 웹사이트를 탐색하고 클릭·입력·정보 수집까지 수행하는 Python 기반 오픈소스 AI 브라우저 에이전트입니다.

### 주요 기능
- Claude Code, Codex, Gemini CLI 등에 `invisible-playwright-mcp`를 연결해 기존 AI 도구에서 바로 브라우저를 제어합니다.
- 독립형 UI를 제공하며, 왼쪽 채팅과 오른쪽 실시간 브라우저 화면을 통해 작업 과정을 확인할 수 있습니다.
- 사람처럼 포인터와 키보드를 사용하고 JavaScript를 통한 폼 값 주입을 피하여 실제 사용자에 가까운 방식으로 웹을 조작합니다.
- 프록시, 고정 seed, 영구 profile directory를 지원해 지역·브라우저 정체성·로그인 세션을 관리합니다.
- API 키를 브라우저 프로세스에서 격리하고 명령행, 환경변수, `.env` 순으로 안전하게 설정할 수 있습니다.

### 사용 시나리오
항공권 날짜별 가격 비교, 여러 페이지의 자료 조사, 잠재 고객 발굴, 반복적인 폼 작성처럼 전용 API가 없고 화면 해석이 필요한 업무에 적합합니다. 다만 제출·구매처럼 결과가 외부에 반영되는 작업은 사람이 최종 검토해야 합니다.

### 기술 스택
주 언어는 Python이며 Python 3.11 이상과 `uv`를 요구합니다. MCP 서버, Playwright 호환 API, 패치된 Firefox 엔진을 결합한 구조이고, 독립형 UI에서는 OpenRouter와 기본 모델 `z-ai/glm-4.6`을 사용합니다. Windows x86_64와 Linux x86_64·arm64를 지원하지만 macOS는 지원하지 않습니다. 최초 실행 시 약 250MB의 브라우저 엔진을 별도로 내려받습니다.

### 주목 이유
30,309개의 GitHub star와 AI agent·computer-use·MCP라는 인기 주제의 결합이 높은 관심을 보여줍니다. Claude Code, Codex, Gemini CLI에 한 줄 명령으로 연결할 수 있으며, 과거 2,843건의 구직 지원 자동화 사례가 TechCrunch·The Verge 등 주요 매체에 소개되어 실전성과 논쟁성을 함께 확보했습니다.

### 실용성 평가
설치 방식이 단순하고 UI와 MCP 양쪽을 제공해 즉시 시험하기 좋으며 MIT 라이선스로 활용 범위도 넓습니다. 다만 2026년 9월 2일 이전 배포물은 AGPL-3.0이므로 버전별 라이선스를 확인해야 합니다. macOS 미지원, 초기 엔진 다운로드 지연, 사이트 차단·약관·rate limit, 인증 없는 UI의 외부 노출 위험도 주의할 부분입니다.

---

## 2. [bikini/exploitarium](https://github.com/bikini/exploitarium)

> A single archive of public exploit PoCs and vulnerability research writeups. At the time I post these, none have been reported. Feel free to report them yourself and take credit for the CVE if handed out lulz. Please do not abuse these. I do this so to allure people into the field, and I've always found this is the most efficient way.

- **Stars**: 4,475
- **Language**: Python

### 한줄 요약
Exploitarium은 다양한 공개 소프트웨어의 취약점 연구 문서와 재현용 PoC를 한곳에 모은 보안 연구 아카이브입니다.

### 주요 기능

- 7-Zip, Docker, Firefox, Ghidra, OpenSSH, PostgreSQL, QEMU, Redis 등 폭넓은 프로젝트를 대상으로 한 39개 연구 항목 제공
- RCE, 권한 상승, 인증 우회, 정보 유출, 메모리 손상 등 여러 취약점 유형의 재현 자료 수록
- 각 연구를 독립적인 폴더로 구성해 README, 실행 코드, 입력 샘플 등을 함께 보존
- 기존 독립 저장소 12개의 96개 추적 항목을 Git blob ID 기준으로 검증했으며 불일치 0건
- GPT-5.3 기반 자동화 fuzzing 워크플로와 사람의 검토를 결합한 취약점 발굴 사례 제시

### 사용 시나리오
보안 연구자는 공개 PoC를 분석해 취약점의 발생 조건과 공격 표면을 학습할 수 있습니다. 제품 개발팀과 CERT 담당자는 자사 환경의 영향 여부를 제한된 테스트 환경에서 검증하거나 탐지 규칙·회귀 테스트를 만드는 참고 자료로 활용할 수 있습니다. 단, 실제 서비스나 타인 소유 시스템이 아닌 격리된 실험 환경에서만 사용해야 합니다.

### 기술 스택
GitHub 기준 주 언어는 Python이며, 대상 제품에 따라 네이티브 실행 파일, 네트워크 프로토콜, 파일 포맷, 브라우저 및 서버 애플리케이션을 다루는 이종 PoC가 포함됩니다. 단일 애플리케이션이 아니라 폴더별로 코드와 연구 문서를 캡슐화한 아카이브 구조입니다. fuzzing은 GPT-5.3으로 자동화했지만 PoC는 RustDesk 관련 일부를 제외하면 작성자가 직접 구현했다고 밝힙니다.

### 주목 이유
4,475 Stars를 확보했으며, 널리 쓰이는 소프트웨어를 아우르는 다수의 미공개·공개 취약점 연구를 한 번에 제공한다는 희소성이 큽니다. AI가 취약점을 대신 찾는다는 단순한 서사보다, 정형화된 fuzzing 절차와 인간 감독의 조합이 중요하다는 실전 사례라는 점도 최근 AI 보안 연구 흐름과 맞닿아 있습니다.

### 실용성 평가
자료량과 재현성이 높아 연구·방어 목적으로 즉시 참고할 수 있지만, 일반 사용자를 위한 완성형 도구는 아닙니다. 라이선스가 명시되지 않아 코드 재사용 권한이 불분명하며, 일부 PoC는 환경 의존성이 높고 공개 당시 미신고 취약점이 포함됐다는 설명도 있습니다. 실행 전 대상 버전, 패치 여부와 법적 권한을 확인하고 반드시 샌드박스에서 검증해야 합니다.

---

## 3. [clshortfuse/renodx](https://github.com/clshortfuse/renodx)

> Renovation Engine for DirectX Games

- **Stars**: 3,496
- **Language**: HLSL
- **Topics**: directx, games, hdr, mod
- **License**: MIT

### 한줄 요약
RenoDX는 Reshade의 add-on 시스템을 활용해 DirectX 게임의 셰이더와 렌더링 자원을 개조하고 HDR 품질 등을 개선하는 MIT 라이선스 기반 모딩 도구 모음입니다.

### 주요 기능
- 게임 셰이더 교체와 버퍼 주입을 통해 렌더링 동작 및 화면 효과 수정
- 게임 내 설정용 overlay 추가와 사용자 설정의 디스크 저장 지원
- swapchain 및 texture resource를 업그레이드해 HDR 출력과 화질 개선
- Shader Model 6.0 이상을 분석하는 `decomp.exe` 디컴파일러 제공
- FPS 제한기와 add-on 개발용 `renodx-devkit.addon64` 제공

### 사용 시나리오
기본 HDR 구현이 없거나 품질이 낮은 DirectX 게임에 HDR 모드를 적용하고, 색조 매핑·밝기·셰이더 효과를 조정할 때 활용할 수 있습니다. 모드 개발자는 devkit과 디컴파일러를 이용해 셰이더를 조사하고 게임별 add-on을 제작할 수 있으며, 사용자는 Wiki의 Mods 목록에서 지원 게임용 모드를 찾아 적용할 수 있습니다.

### 기술 스택
주요 언어는 HLSL이며 DirectX 렌더링 파이프라인과 Reshade add-on API를 기반으로 합니다. 실행 파일을 버전별로 직접 패치하는 대신 Reshade가 그래픽 API hook을 담당하는 구조여서 비교적 폭넓은 호환성을 지향합니다. Clang, Ninja, Visual Studio x64 빌드를 CI로 검증하며 라이선스는 MIT입니다.

### 주목 이유
현재 3,496 stars를 확보했고 `directx`, `games`, `hdr`, `mod` 분야의 수요를 한 프로젝트에 결합했습니다. HDR 모니터 보급과 기존 게임의 HDR 개조 관심이 커지는 가운데, 단순 후처리를 넘어 swapchain과 texture resource까지 다루는 확장성이 주목받을 만합니다. 공개 devkit과 MCP 개발 흐름도 생태계 확장에 유리합니다.

### 실용성 평가
지원 모드와 Reshade 설치 경험이 있다면 즉시 활용 가능한 수준이며, 여러 컴파일러의 CI와 전용 유틸리티는 개발 성숙도를 보여줍니다. 다만 게임 업데이트로 셰이더가 바뀌면 모드가 깨질 수 있고, 온라인 게임의 anti-cheat가 Reshade 또는 add-on 주입을 차단할 가능성이 있습니다. 적용 전 게임별 호환성과 설치 지침을 확인하는 것이 안전합니다.

---

## 4. [radixark/miles](https://github.com/radixark/miles)

> Miles is an enterprise-facing reinforcement learning framework for LLM and VLM post-training, forked from and co-evolving with slime.

- **Stars**: 2,524
- **Language**: Python
- **License**: Apache-2.0

### 한줄 요약
Miles는 SGLang의 고속 추론과 Megatron-LM의 분산 학습을 결합해 LLM·VLM을 최대 1조 매개변수 규모로 후처리하는 엔터프라이즈급 강화학습 프레임워크입니다.

### 주요 기능
- rollout과 학습 worker를 분리한 완전 비동기 RL로 on-policy·off-policy 일정과 평가 방식을 유연하게 구성합니다.
- P2P RDMA를 통해 Kimi-K2.6 같은 1조 매개변수 모델의 가중치를 수 초 안에 추론 engine으로 전달합니다.
- GRPO, GSPO, PPO, REINFORCE++, SFT, on-policy distillation과 LoRA·multi-LoRA를 지원합니다.
- MXFP8, NVFP4, FP8, INT4 QAT, BF16, FP16 저정밀 학습을 제공하며 수치 발산을 줄이는 안정화 기법을 포함합니다.
- TITO, MoE routing 불일치를 해소하는 R3, SGLang engine 자동 복구 기능으로 정확성과 내결함성을 강화합니다.

### 사용 시나리오
대규모 언어·멀티모달 모델의 RL 후처리, 코딩·컴퓨터 사용 agent 학습, 여러 GPU·노드에 분산된 장기 학습 운영에 적합합니다. Harbor, HUD, NeMo Gym, OpenEnv 등과 연동하고 AgentENV, Daytona, E2B, Modal을 작업 sandbox로 사용할 수 있습니다. 별도 Miles-diffusion에서는 생성 모델의 Flow-GRPO와 DiffusionNFT도 수행할 수 있습니다.

### 기술 스택
주 언어는 Python이며 Apache-2.0 라이선스로 배포됩니다. rollout은 SGLang, 주 학습 backend는 Megatron-LM이고, HuggingFace 모델을 그대로 학습할 때는 PyTorch FSDP2를 선택할 수 있습니다. NVIDIA A100부터 GB300, AMD MI300X부터 MI355X까지 지원하며 ROCm 환경도 포괄합니다.

### 주목 이유
현재 2,524 Stars를 기록했으며, 2026년 8월 v0.1 공개를 계기로 생산 수준의 후처리 역량을 전면에 내세웠습니다. DeepSeek-V4, Kimi-K3, Inkling, Nemotron 3 Ultra를 출시 당일부터 지원하고 Blackwell 기반 8-bit·4-bit RL까지 빠르게 도입한 점이 주목받는 핵심 배경입니다.

### 실용성 평가
문서, Quick Start, model·hardware 지원표가 마련되어 있어 호환 장비를 보유한 조직은 즉시 검증할 수 있습니다. 다만 v0.1 단계이고 대규모 GPU 인프라와 분산 학습 운영 경험이 필요합니다. 최대 규모 recipe가 Megatron-LM 중심이라는 점과 모델별 GPU·container 호환 상태를 도입 전에 확인해야 합니다.

---

## 5. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

> Open source inference server that runs the best local models for your hardware, plugged into the agent you already use. Works with Pi, OpenCode, Hermes, OpenClaw, Codex, Claude Code, Oh My Pi, and Cline.

- **Stars**: 2,341
- **Language**: TypeScript
- **License**: Apache-2.0

### 한줄 요약
Magnitude는 사용자의 하드웨어를 분석해 적합한 로컬 AI 모델을 추천·설치·최적화하고, 기존 코딩 에이전트와 연결하는 오픈소스 추론 서버입니다.

### 주요 기능
- CPU·칩·메모리·대역폭을 프로파일링해 실행 가능한 모델과 예상 처리 속도(tok/s)를 제시합니다.
- 선택한 모델의 다운로드부터 speculative decoding, 동시성 설정까지 자동으로 최적화합니다.
- 요청 시 모델을 로드하고, 유휴 상태이거나 메모리가 부족하면 자동으로 언로드합니다.
- Pi, OpenCode, Hermes, OpenClaw, Codex, Claude Code, Oh My Pi, Cline 및 내장 harness를 지원합니다.
- 외부 API 없이 무료·비공개·오프라인으로 동작하며, 호환되는 GGUF 모델도 직접 사용할 수 있습니다.

### 사용 시나리오
소스 코드나 프롬프트를 외부 서버에 보내기 어려운 개발 환경, API 비용과 rate limit 없이 코딩 에이전트를 장시간 운영하려는 경우에 적합합니다. `npm i -g @magnitudedev/cli`로 설치한 뒤 `magnitude setup`을 실행하면 권장 모델을 직접 선택할 수 있고, 에이전트에게 onboarding 명령을 맡겨 설정을 자동화할 수도 있습니다.

### 기술 스택
주요 언어는 TypeScript이며 CLI는 npm 패키지 `@magnitudedev/cli`로 배포됩니다. 로컬 추론 서버와 CLI, 모델 catalog, 에이전트 연동 계층으로 구성된 agent-first 아키텍처를 채택했습니다. macOS와 Linux를 지원하고 Windows에서는 WSL이 필요하며, 라이선스는 Apache-2.0입니다.

### 주목 이유
현재 GitHub Star 2,341개를 확보했습니다. 로컬 모델의 성능이 향상되는 가운데 개인정보 보호, 추론 비용 절감, 오프라인 실행 수요가 커지고 있으며, 단순 모델 실행을 넘어 하드웨어별 모델 선택과 에이전트 설정까지 자동화한다는 점이 차별점입니다.

### 실용성 평가
설치 절차가 간단하고 여러 주요 코딩 에이전트를 지원해 즉시 시험하기 좋습니다. 고정된 최소 사양은 없지만 대형 모델은 충분한 메모리가 필요하며, 실제 속도와 품질은 하드웨어·양자화·선택 모델에 좌우됩니다. 비교적 초기 생태계일 가능성을 고려해 도입 전 catalog 지원 범위와 업무별 모델 품질을 검증하는 것이 안전합니다.

---
