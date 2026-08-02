# Weekly OSS Radar - 2026-08-03

> Auto-generated on 2026-08-03 05:02 KST

---

## 1. [d2lang/d2](https://github.com/d2lang/d2)

> D2 is a modern diagram scripting language that turns text to diagrams.

- **Stars**: 24,826
- **Language**: Go
- **Topics**: developer-tools, diagramming, diagrams, go, golang, software-architecture, text-to-diagram
- **License**: MPL-2.0

### 한줄 요약
D2는 간결한 텍스트 스크립트를 구조화된 다이어그램으로 변환하는 Go 기반의 현대적 diagram-as-code 도구다.

### 주요 기능
- `.d2` 파일을 SVG·PNG·PDF로 변환하고 `--watch` 모드에서 변경 사항을 실시간 반영한다.
- dagre와 ELK를 기본 제공하며, 소프트웨어 아키텍처에 특화된 TALA 등 외부 레이아웃 엔진도 지원한다.
- 공식 테마와 글꼴 설정, autoformatter, syntax highlighting, 다중 구문 오류 탐지를 제공한다.
- CLI뿐 아니라 Go library로도 사용할 수 있어 애플리케이션에서 다이어그램을 동적으로 생성할 수 있다.
- VSCode·Vim·Obsidian·Slack·Discord를 비롯한 다양한 공식·커뮤니티 확장과 연동된다.

### 사용 시나리오
소프트웨어 아키텍처, 네트워크 흐름, 데이터 모델을 코드와 함께 버전 관리할 때 유용하다. 문서 빌드나 CI/CD에서 다이어그램을 자동 생성하거나, Go 서비스가 현재 상태에 맞는 시각 자료를 서버 측에서 렌더링하는 용도로도 활용할 수 있다. 설치 후 브라우저나 인터넷 연결 없이 실행할 수 있어 내부망 환경에도 적합하다.

### 기술 스택
주 언어는 Go이며 CLI와 embeddable library 구조를 함께 제공한다. 플러그인 방식의 렌더링 파이프라인 위에서 dagre·ELK·TALA 레이아웃 엔진을 선택할 수 있다. 결과물은 SVG·PNG·PDF로 내보내며, 라이선스는 MPL-2.0이다.

### 주목 이유
24,826 Stars를 확보한 대표적인 text-to-diagram 프로젝트로, 문서를 코드처럼 관리하려는 diagram-as-code 흐름과 잘 맞는다. ElasticSearch, Sourcegraph, Temporal, Tauri, IntelliJ 등 실제 대형 오픈소스 프로젝트의 채택 사례와 폭넓은 편집기·문서 도구 생태계도 신뢰도를 높인다.

### 실용성 평가
설치 스크립트와 Playground, 상세 문서가 준비돼 있어 즉시 도입하기 쉽고, CI와 daily workflow가 운영되는 등 성숙도도 높다. 다만 팀 도입 전 기존 Mermaid·PlantUML과 문법 및 렌더링 품질을 비교해야 하며, TALA는 별도 설치가 필요하다. 보안을 중시한다면 원격 설치 스크립트보다 OS package manager나 검증된 release 사용이 권장된다.

---

## 2. [lyogavin/airllm](https://github.com/lyogavin/airllm)

> AirLLM 70B inference with single 4GB GPU

- **Stars**: 25,535
- **Language**: Jupyter Notebook
- **Topics**: chinese-llm, chinese-nlp, finetune, generative-ai, instruct-gpt, instruction-set, llama, llm, lora, open-models, open-source, open-source-models, qlora
- **License**: Apache-2.0

### 한줄 요약

AirLLM은 모델을 계층·전문가 단위로 순차 적재해, 70B급 대규모 언어 모델도 단일 4GB GPU에서 추론할 수 있게 하는 Apache-2.0 오픈소스 프레임워크다.

### 주요 기능

- 전체 모델 대신 한 번에 하나의 계층만 GPU에 올려 VRAM 사용량 최소화
- `AutoModel.from_pretrained()`로 Llama, Qwen, DeepSeek, Mistral, Gemma 등 자동 지원
- 4bit·8bit 블록 단위 압축으로 정확도 손실을 억제하면서 최대 3배 가속
- 모델 적재와 연산을 겹치는 prefetching으로 약 10% 성능 개선
- CPU 추론과 Apple silicon 기반 macOS, safetensors, FP8·MoE 모델 지원

### 사용 시나리오

고가의 다중 GPU 서버 없이 로컬 워크스테이션이나 개인용 GPU에서 초대형 모델을 시험할 때 적합하다. Llama 3.x 70B는 약 4GB, Llama 3.1 405B는 약 8GB, DeepSeek-V3 671B는 약 12GB, Qwen3-235B는 약 3GB VRAM으로 실행할 수 있다. 연구용 모델 비교, 오프라인 실험, 저비용 프로토타이핑에 특히 유용하다.

### 기술 스택

주요 생태계는 Python·Jupyter Notebook이며 PyTorch, Hugging Face Transformers, bitsandbytes, safetensors를 활용한다. macOS에서는 MLX가 필요하다. 핵심 구조는 모델을 계층별 shard로 변환해 디스크에서 순차 스트리밍하는 방식이며, sparse MoE는 토큰이 선택한 expert만 적재한다.

### 주목 이유

GitHub Star 25,535개를 확보한 가운데, v3.0에서 FP8과 최신 Qwen3·DeepSeek·Llama 모델 지원을 확장했다. 2026년 7월에는 Kimi K3 2.8T를 RTX 6000 Ada에서 VRAM 3.72GB로 실행한 결과를 공개해 초대형 MoE의 개인용 하드웨어 활용 가능성을 보여줬다.

### 실용성 평가

`pip install airllm`만으로 시작할 수 있어 접근성은 높지만, 낮은 VRAM 사용량이 빠른 추론을 뜻하지는 않는다. 반복적인 디스크 적재가 병목이 되며 모델 원본과 변환 shard를 저장할 큰 디스크 공간도 필요하다. Kimi K3는 CUDA 12, `flash-attn`, `compressed-tensors`, Transformers 4.56.x라는 제약이 있다. 실험·검증에는 실용적이지만 지연시간이 중요한 운영 서비스에는 충분한 벤치마크가 필요하다.

---

## 3. [antirez/ds4](https://github.com/antirez/ds4)

> DeepSeek 4 Flash and PRO local inference engine for Metal, CUDA and ROCm

- **Stars**: 19,945
- **Language**: C
- **License**: MIT

### 한줄 요약
DwarfStar는 DeepSeek V4 Flash·PRO와 GLM 5.2를 개인용 고성능 장비에서 실행하도록 특화된 C 기반 로컬 추론 엔진이다.

### 주요 기능
- Metal, NVIDIA CUDA, AMD ROCm을 지원하며 다중 GPU와 DGX Spark에서도 실행된다.
- RAM이 부족하면 SSD streaming으로 MoE expert를 필요할 때 불러와 대형 모델을 구동한다.
- pipeline parallelism과 RDMA 기반 tensor parallelism으로 여러 장비의 메모리·연산 자원을 결합한다.
- HTTP 서버, 다중 세션 micro batching, 영속 KV cache, 네이티브 코딩 에이전트를 통합 제공한다.
- GGUF 생성, imatrix 양자화, 품질 회귀 검사, 벤치마크 도구를 함께 제공한다.

### 사용 시나리오
96~128GB MacBook이나 Strix Halo에서 2비트 DeepSeek V4 Flash를 로컬 코딩 모델로 활용하거나, 8×L40S 서버를 사내 다중 사용자 LLM 서버로 재활용할 수 있다. 두 대의 Mac을 연결해 더 큰 모델을 실행하거나, 512GB Mac Studio 두 대에서 DeepSeek V4 PRO Q4를 분산 구동하는 용도에도 적합하다.

### 기술 스택
핵심은 C로 구현됐으며 MIT 라이선스를 사용한다. `llama.cpp`와 GGML의 GGUF 형식, 양자화 구조, CPU 연산 및 커널 설계를 계승·응용했다. 지원 백엔드는 Metal·CUDA·ROCm이며, routed MoE expert에 IQ2_XXS·Q2_K·Q4_K 등을 선택 적용한다. 범용 GGUF 실행기가 아니라 검증된 DeepSeek V4와 GLM 5.2 레이아웃만 지원하는 수직 통합형 구조다.

### 주목 이유
19,945 stars를 확보했으며, 초대형 공개 가중치 모델을 개인 워크스테이션에서 실용적으로 돌리려는 흐름과 맞물린다. M5 Max 128GB의 Flash q2 기준 짧은 입력 생성은 34.27 t/s, 장문 prefill은 463.44 t/s이며, 8×L40S 서버에서는 총 생성 120 t/s와 prefill 2,000 t/s를 기록했다.

### 실용성 평가
지원 모델과 하드웨어가 맞으면 즉시 시험할 수 있고 성능도 인상적이다. 다만 공식 상태가 beta이며 변화가 빠르고, 임의의 GGUF는 실행할 수 없다. 분산 프로토콜에는 암호화·인증이 없으므로 신뢰할 수 있는 네트워크에서 동일 커밋으로 사용해야 한다. DSpark·MTP 추론도 아직 실험 단계이므로 운영 도입 전 품질·안정성 검증이 필요하다.

---

## 4. [ohmybash/oh-my-bash](https://github.com/ohmybash/oh-my-bash)

> A delightful community-driven framework for managing your bash configuration, and an auto-update tool so that makes it easy to keep up with the latest updates from the community.

- **Stars**: 7,617
- **Language**: Shell
- **Topics**: bash-configuration, oh-my-bash, productivity, shell, terminal, theme
- **License**: MIT

### 한줄 요약
Oh My Bash는 Bash 설정을 플러그인과 테마 중심으로 관리하고 자동 업데이트까지 지원하는 커뮤니티 기반 터미널 환경 프레임워크다.

### 주요 기능
- 수백 개의 플러그인으로 Git, Ruby, tmux 등 다양한 개발 도구의 명령·별칭·자동 완성을 확장한다.
- 100개 이상의 테마와 무작위 테마 선택 기능으로 프롬프트를 자유롭게 꾸밀 수 있다.
- `custom/` 디렉터리에서 기존 모듈을 덮어쓰거나 자체 플러그인·테마를 추가할 수 있다.
- 자동·수동 업데이트와 `uninstall_oh_my_bash`를 통한 설정 복구를 지원한다.
- 무인 설치와 사용자 지정 경로, `--prefix` 기반 시스템 전역 설치를 제공한다.

### 사용 시나리오
Bash를 기본 셸로 사용하는 개발자가 여러 장비의 터미널 설정을 일관되게 유지하거나, Git·tmux 중심 작업을 단축하고 프롬프트에 Python 가상환경 및 Spack 환경 정보를 표시할 때 적합하다. dotfiles 저장소와 결합한 개발 환경 자동화나 팀 공용 서버의 Bash 환경 표준화에도 활용할 수 있다.

### 기술 스택
주요 언어는 Shell이며 Bash 설정 파일과 모듈형 플러그인·테마 구조로 구성된다. macOS와 Linux를 주 대상으로 하며 설치에는 `curl` 또는 `wget`, `git`이 필요하다. 기본 설치 위치는 `~/.oh-my-bash`이고, 설정은 `~/.bashrc`의 `plugins`, `OSH_THEME`, 각종 `OMB_*` 변수로 제어한다. Oh My Zsh와 Bash-it의 설계를 계승했으며 MIT 라이선스로 배포된다.

### 주목 이유
7,617 Stars를 확보한 성숙한 프로젝트로, Zsh 중심의 셸 꾸미기 생태계와 달리 Bash 사용자가 기존 셸을 바꾸지 않고 생산성과 시각적 완성도를 높일 수 있다는 점이 돋보인다. 개발 환경 개인화와 dotfiles 자동화 수요가 이어지는 가운데 방대한 플러그인·테마와 커뮤니티 유지보수 체계가 재조명될 만하다.

### 실용성 평가
설치 직후 활용할 수 있을 만큼 진입 장벽이 낮고 백업·제거·업데이트 기능도 갖췄다. 다만 원격 설치 스크립트를 바로 실행하므로 내용을 먼저 검토하는 편이 안전하다. 설치 과정에서 기존 `~/.bashrc`를 교체하며 타임스탬프 백업을 남기므로 사용자 설정 병합이 필요할 수 있다. 일부 테마는 Powerline 폰트가 필요하고, 플러그인의 `sudo` 사용 및 셸 시작 속도 저하도 확인해야 한다.

---

## 5. [YaoApp/yao](https://github.com/YaoApp/yao)

> ✨ Build AI agents and web apps — with a single binary.

- **Stars**: 7,555
- **Language**: Go
- **Topics**: agent, agentic-ai, agents, ai, ai-applications, ai-dev, ai-developer-tools, ai-generated-code, ai-native, ai-native-development, aigc, api, autonomous, autonomous-agents, autonomous-robots, autonomous-systems, chatbot, cli, developer-tools, golang
- **License**: NOASSERTION

### 한줄 요약
Yao는 AI agent와 데이터·API·웹 UI를 하나의 실행 파일로 구축·운영할 수 있는 Go 기반 오픈소스 애플리케이션 런타임이다.

### 주요 기능
- `Create Hook`과 `Next Hook`으로 요청 전후에 컨텍스트 주입, 제약 적용, 결과 검증 및 반복 작업을 제어한다.
- OpenAI·Anthropic 기반 LLM, 격리된 CLI Agent, TypeScript로 작성한 Pure Hook 모드를 함께 사용할 수 있다.
- MCP 연결, 4단계 Memory API, 전문 agent 위임과 병렬 실행, `SKILL.md` 기반 기능 확장을 지원한다.
- JSON/YAML 데이터 모델, REST API, 서버 측 렌더링 SUI, 내장 Chat UI를 제공한다.
- Vector Search, Knowledge Graph, GraphRAG를 통해 복합 지식 검색을 구현한다.

### 사용 시나리오
사내 문서 질의응답, 고객지원 chatbot, 반복 업무 자동화, 코드 작성 agent처럼 대화와 도구 실행이 결합된 서비스를 만들 때 적합하다. 일부 요청은 LLM에 맡기고 권한 검사나 메뉴 흐름은 Pure Hook으로 처리할 수 있어, 유연성과 예측 가능성이 모두 필요한 시스템에 유용하다. Claude Code·Codex 같은 CLI 도구를 container와 VNC 환경에서 격리 실행하는 용도로도 활용할 수 있다.

### 기술 스택
핵심 구현 언어는 Go이며 ARM64와 x64용 single binary로 배포된다. 내장 V8 엔진에서 TypeScript Hook과 processor를 실행하므로 호스트에 Node.js나 Python이 필요 없다. 전체 구조는 Hook 기반 요청 파이프라인을 중심으로 agent 실행기, MCP 도구, 다중 범위 memory, 데이터 모델, API, UI 및 검색 계층을 통합한 형태다.

### 주목 이유
7,555개의 Stars를 확보했으며, 최근 관심이 높은 agentic AI, MCP, multi-agent, GraphRAG, sandbox 및 Skills 생태계를 하나의 런타임에 결합한다. AI agent 프레임워크에 그치지 않고 실제 웹 애플리케이션 배포 영역까지 포괄한다는 점이 차별점이다.

### 실용성 평가
문서와 Desktop 배포판이 제공되고 의존성이 적어 빠른 시험 도입이 가능하다. 특히 자체 인프라에서 통합형 AI 서비스를 만들려는 팀에 실용적이다. 다만 라이선스가 `NOASSERTION`으로 표시되어 있으므로 상용 도입 전 실제 라이선스 조건을 반드시 확인해야 한다. 또한 폭넓은 내장 기능은 편리하지만 Yao 고유 모델과 Hook 구조에 대한 학습 및 종속 가능성을 함께 검토할 필요가 있다.

---
