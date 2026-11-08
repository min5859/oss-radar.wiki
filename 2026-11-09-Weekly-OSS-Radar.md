# Weekly OSS Radar - 2026-11-09

> Auto-generated on 2026-11-09 05:02 KST

---

## 1. [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)

> World's first open-source, agentic video production system. 12 production pipelines, 100+ tools, 700+ agent skill and production-knowledge files. Turn your AI coding assistant into a full video production studio.

- **Stars**: 78,614
- **Language**: Python
- **Topics**: agent, agentic-ai, ai, claude, copilot, cursor, elevenlabs, ffmpeg, flux, image-generation, open-source, openai, python, remotion, stable-diffusion, text-to-speech, text-to-video, video-generation, video-production
- **License**: AGPL-3.0

### 한줄 요약
OpenMontage는 Claude Code, Cursor, Copilot 같은 AI 코딩 어시스턴트를 영상 제작 스튜디오로 바꿔 주는 오픈소스 에이전트 기반 영상 제작 시스템입니다. 리서치부터 최종 렌더링까지 자동으로 처리합니다.

### 주요 기능
- **파이프라인 10개 이상**: 설명 영상, 시네마틱 트레일러, 다큐멘터리 몽타주, 팟캐스트 재가공, 더빙·현지화 등을 지원합니다. 모든 파이프라인은 `research → proposal → script → scene_plan → assets → edit → compose` 흐름을 따릅니다.
- **레퍼런스 영상 기반 제작**: YouTube, Reel, TikTok 영상을 분석해 2~3개의 컨셉과 비용 견적을 제시합니다.
- **100개 이상의 도구와 60개 이상의 provider**: Kling, Veo, FLUX, ElevenLabs, Piper 등을 7개 차원의 점수로 자동 선택합니다.
- **Backlot 보드**: 제작 진행 상황을 로컬에서 실시간으로 보여 주고, 스토리보드 승인 게이트를 제공합니다.
- **품질·예산 관리**: ffprobe 검증, 프레임 샘플링, 예산 상한(기본 $10), 액션별 승인(기본 $0.50)을 제공합니다.

### 사용 시나리오
- API 키 없이 Piper TTS, Archive.org, NASA 영상 등 무료 소스로 다큐멘터리 몽타주를 만들 수 있습니다.
- 긴 팟캐스트를 여러 개의 숏폼 클립으로 잘라 낼 수 있습니다.
- 제품 런치 티저나 설명 영상을 약 $1~$5 비용으로 제작할 수 있습니다.
- 기존 영상을 10개 언어로 번역·더빙할 수 있습니다.

### 기술 스택
- **언어**: Python 3.10+ 중심이며, Node.js 22.x 이상과 FFmpeg가 필요합니다.
- **렌더링**: Remotion(React), HyperFrames(HTML/GSAP), FFmpeg를 사용합니다.
- **구조**: 코드 오케스트레이터 없이 AI 에이전트가 오케스트레이터 역할을 합니다. 동작 규칙은 YAML 매니페스트와 Markdown 스킬 파일(700개 이상)에 담겨 있습니다. JSON Schema 20개 이상으로 계약을 검증하고, 체크포인트로 작업을 재개할 수 있습니다.

### 주목 이유
- Stars **78,614개**를 기록했고 GitHub Trending의 "Repository of the Day" 1위를 차지했습니다.
- "에이전트가 곧 오케스트레이터"라는 접근과 AI 코딩 어시스턴트의 영상 제작 확장이라는 트렌드에 맞았습니다.
- 데모 영상마다 프롬프트, 도구, 비용을 공개해 재현할 수 있습니다.

### 실용성 평가
- `make setup`으로 바로 시작할 수 있고, 무료 경로(Piper, 스톡·아카이브 푸티지)도 제공합니다.
- 고품질 생성 영상에는 fal.ai, ElevenLabs 같은 유료 API 키가 필요합니다.
- 라이선스가 **AGPL-3.0**이라 상업적으로 쓰거나 서비스에 포함할 때는 소스 공개 의무를 확인해야 합니다.
- 에이전트 성능에 결과가 크게 좌우됩니다. 의존성이 많고 Node.js 보안 패치 버전 요건도 있어 환경 구성에 신경 써야 합니다.

---

## 2. [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts)

> A collection of projects designed to help developers quickly get started with building deployable applications using the Claude API

- **Stars**: 19,337
- **Language**: Python
- **License**: MIT

### 한줄 요약
`anthropics/claude-quickstarts`는 Claude API로 배포 가능한 애플리케이션을 빠르게 만들 수 있도록 Anthropic이 제공하는 MIT 라이선스 예제 프로젝트 모음입니다. 현재 Star 수는 19,337개이고 주 언어는 Python입니다.

### 주요 기능
- **에이전트 예제**: Customer Support Agent, Financial Data Analyst, Autonomous Coding Agent(Claude Agent SDK 기반 initializer + coding agent 2-agent 패턴)를 제공합니다.
- **Computer/Browser Use**: Computer Use Demo, Computer Use Best Practices(macOS 네이티브), Browser Use Demo(Playwright), 최소 CDP·VNC 예제(`browser_toolset_20260801`, `computer_toolset_20260801`)를 포함합니다.
- **Managed Agents 시리즈**: Slack, Linear, Sentry, Sentry Autofix, Daily Brief, Knowledge Wiki, MCP Server(TypeScript), Road Trip Planner, Chat SDK, CopilotKit/AG-UI 예제가 있습니다.
- **독립 구성**: 각 프로젝트에 별도 README와 설정 안내가 있습니다.

### 사용 시나리오
- 고객 지원 챗봇이나 금융 데이터 분석 챗 UI의 프로토타입을 만들 때 사용할 수 있습니다.
- Slack이나 Linear에서 @mention으로 호출하는 사내 에이전트를 구축할 때 참고할 수 있습니다.
- Sentry 오류를 자동으로 분류하고 PR로 수정하는 흐름을 설계할 때 활용할 수 있습니다.
- computer use 에이전트에서 prompt caching, compaction, 이미지 크기 조정 같은 모범 사례를 학습할 수 있습니다.

### 기술 스택
- 주 언어는 Python이며, 일부 예제는 TypeScript와 Next.js로 작성되어 있습니다.
- 사용 기술은 Claude API, Claude Agent SDK, Claude Managed Agents, MCP, Playwright, CDP, VNC(RFB), Vercel Chat SDK, CopilotKit(AG-UI 프로토콜)입니다.
- 아키텍처는 상태 없는 webhook bridge, session metadata 활용, vault 기반 자격 증명 관리, cron 배포 등으로 구성됩니다.
- 하나의 프레임워크가 아니라 독립된 예제 모음이라는 점이 특징입니다.

### 주목 이유
- Managed Agents 관련 예제가 대폭 추가되어 에이전트 배포 트렌드를 잘 보여줍니다.
- 새 toolset 형식(`computer_toolset_20260801`, `browser_toolset_20260801`)을 지원합니다.
- 공식 레포이고 Star가 약 1.9만 개라서 신뢰도가 높습니다.
- computer use 모범 사례 가이드와 함께 제공되어 학습 가치가 큽니다.

### 실용성 평가
- 각 예제는 API 키만 있으면 바로 실행할 수 있어 학습과 PoC 용도로 적합합니다.
- 일부 예제(Browser/Computer Toolset)는 "production code가 아님"을 명시하고 있어, 그대로 운영에 쓰기보다 참고용으로 써야 합니다.
- Computer Use Best Practices는 macOS에서 직접 실행하므로 반드시 VM에서 사용해야 합니다.
- Managed Agents 예제는 해당 API 접근 권한과 Slack, Linear, Sentry 같은 외부 서비스 설정이 필요합니다.
- 예제마다 성숙도와 의존성이 달라서, 사용 전에 개별 README를 확인해야 합니다.

---

## 3. [google-deepmind/mujoco](https://github.com/google-deepmind/mujoco)

> Multi-Joint dynamics with Contact. A general purpose physics simulator.

- **Stars**: 16,319
- **Language**: C++
- **Topics**: mujoco, physics, robotics
- **License**: Apache-2.0

### 한줄 요약
**MuJoCo**(Multi-Joint dynamics with Contact)는 Google DeepMind가 관리하는 범용 물리 시뮬레이터입니다. 로보틱스, 생체역학, 그래픽스, 머신러닝 연구를 위해 관절 구조물과 환경의 접촉을 빠르고 정확하게 시뮬레이션합니다.

### 주요 기능
- 사전 할당된 저수준 자료구조 위에서 동작하는 고성능 C API 런타임과 내장 XML(MJCF) 컴파일러
- 네이티브 데스크톱 창과 웹 브라우저(WebAssembly)에서 쓸 수 있는 인터랙티브 시각화 (MuJoCo Studio, `simulate` 뷰어)
- 공식 Python 바인딩(`pip install mujoco`), JavaScript/WASM 바인딩, C# 바인딩과 Unity 플러그인
- JAX 기반 MuJoCo XLA(MJX)로 GPU/TPU 가속과 미분 가능한 물리 지원
- 멀티스레드 `rollout` 모듈, 모델 편집(`mjspec`), LQR, 비선형 최소제곱 솔버 등 다양한 유틸리티

### 사용 시나리오
- 강화학습과 모델 기반 제어 연구용 환경 구축 (`dm_control` 등)
- 휴머노이드나 로봇 팔의 제어기 설계와 궤적 최적화
- 근골격계 모델 기반 생체역학 분석 (OpenSim → MJCF 변환 활용)
- 브라우저에서 모델을 바로 확인하거나 데모로 공유

### 기술 스택
핵심은 C/C++로 작성되었고 라이선스는 Apache-2.0입니다. 모델은 MJCF(XML)로 기술합니다. Python 3.11 이상을 지원하고, MJX는 JAX 위에서 동작합니다. 서드파티 바인딩으로 Julia, Rust, Swift, Java, MATLAB Simulink를 지원합니다. 변환 도구로는 SDFormat, OBJ, Onshape용 컨버터가 있습니다. 미리 빌드된 바이너리는 Linux(x86-64, AArch64), Windows(x86-64), macOS(universal)용이 제공됩니다.

### 주목 이유
Star가 약 **16,319개**이며, 로보틱스와 embodied AI 시뮬레이션의 사실상 표준 도구입니다. README에는 브라우저에서 바로 쓰는 MuJoCo Studio(WASM), MJX 기반 미분 가능 물리 학습 튜토리얼, JS 바인딩 확장이 강조되어 있습니다. 매월 첫째 주 정기 릴리스를 목표로 하며, 3.5.0부터 수정된 Semantic Versioning을 따릅니다. 이는 최근 로봇 학습과 시뮬레이션 트렌드를 반영합니다.

### 실용성 평가
연구와 개발 용도로는 바로 쓸 수 있을 만큼 성숙했고, 문서와 Colab 튜토리얼도 충실합니다. 안정적인 사용을 위해 **릴리스 바이너리나 PyPI 패키지**를 권장합니다. `main` 브랜치 최신 커밋은 불안정할 수 있습니다. "공식 지원되는 Google 제품은 아니다"라는 고지가 있으므로 상용 지원은 기대하기 어렵습니다. C API는 저수준이라 학습 곡선이 있습니다. Windows는 x86-64만 지원하고, WASM 버전은 네이티브보다 느립니다.

---

## 4. [ranxianglei/billion-context](https://github.com/ranxianglei/billion-context)

> A context-compression plugin for month-long single sessions (billions of tokens) ,small context windows (a 100K context is enough) and token savings (5x fewer tokens) .上下文压缩插件，月级长会话会话， 兼顾小窗口(100k上下文足矣)省token(省5倍token) . billion-context is all you need

- **Stars**: 5,048
- **Language**: TypeScript
- **Topics**: dsh-plugin
- **License**: NOASSERTION

### 한줄 요약
`billion-context`는 에이전트와 모델 API 사이에서 Anthropic/OpenAI 스트림을 가로채 [acp-kernel](https://github.com/ranxianglei/acp-kernel) 기반으로 대화를 계층적 요약으로 압축하는 TypeScript 프록시/플러그인입니다. 이를 통해 100K 컨텍스트 창으로도 월 단위 장기 세션을 유지할 수 있습니다.

### 주요 기능
- 모델이 직접 호출하는 4가지 도구 `compress`, `decompress`, `search_context`, `acp_status`를 주입합니다. 압축은 점진적이고 복원 가능합니다.
- prefix cache를 유지합니다. 정상 세션의 캐시 적중률은 95~97%이고, 압축 비용은 2% 이하입니다.
- pi, opencode, claude, codex, gemini, kimi, aider, goose 등 20여 개 이상의 클라이언트를 지원합니다.
- 연결 방식은 네이티브 플러그인(`bili plugin install`), 런처(`bili <client>`), URL 프리픽스(`/bili/`) 세 가지입니다.
- 웹 UI(`localhost:8787`)와 `/acp-cache`로 세션과 캐시 상태를 확인할 수 있습니다.

### 사용 시나리오
- 며칠에서 몇 주 동안 하나의 코딩 에이전트 세션을 끊김 없이 이어가는 경우에 씁니다.
- 컨텍스트 창이 작은 모델을 쓰면서 토큰 비용을 약 5배 줄이고 싶은 경우에도 맞습니다.
- 여러 에이전트 CLI를 쓰면서 압축 정책을 한곳에서 통일하고 싶은 팀에 적합합니다.

### 기술 스택
- 언어는 TypeScript이고 npm으로 배포합니다(`npm install -g billion-context --prefix=~/.local`). 명령어는 `bili`입니다.
- 로컬 HTTP 프록시 구조이며, 클라이언트에 따라 cert-MITM이나 base-URL 재작성 방식을 씁니다.
- 서버 측에서 `compress`를 실행하고, 요청마다 살아 있는 블록과 요약으로 컨텍스트를 재구성합니다.
- Dockerfile을 제공합니다.

### 주목 이유
- 장기 실행 코딩 에이전트가 늘면서 토큰 비용과 컨텍스트 한계가 핵심 문제가 되었습니다.
- Star가 5,048개입니다.
- 4.5개월, 174,327회 호출, 누적 입력 18.76B 토큰의 프로덕션 규모 연구 논문(MIT)이 있습니다.
- 3rd-party 벤치마크(1,500 문항) 결과는 ContextBench 1위(`0.3097` F1, full 대비 비용 -58.3%)입니다. LongMemEval-S에서는 최고 RAG 대비 +16.6%(79.20% vs 62.60%)입니다.

### 실용성 평가
- `npm install` 한 번으로 바로 쓸 수 있고, 제거도 쉽습니다(`bili plugin remove`).
- 클라이언트 지원이 매우 넓고 문서화도 충실합니다.
- 주의할 점은 다음과 같습니다.
  - 라이선스가 NOASSERTION이라 상용 사용 전에 확인이 필요합니다.
  - `master` 브랜치는 불안정할 수 있어 릴리스 버전 사용을 권장합니다.
  - Claude Desktop의 Code 탭은 프록시를 우회합니다.
  - 네이티브 모드와 standalone 확장을 함께 쓰면 이중 압축이 일어납니다.
  - 클라이언트 쪽 대화 파일은 줄어들지 않습니다.
  - 설정 옵션이 복잡하고 일부 벤치마크는 자체 수행 결과입니다.

---

## 5. [dsx-ai-factory/nvke](https://github.com/dsx-ai-factory/nvke)

> NVIDIA Kubernetes Engine (NVKE). A management plane for GPU Kubernetes on bare metal.

- **Stars**: 787
- **Language**: Go
- **Topics**: bare-metal, cluster-api, gpu, kubernetes, nvidia
- **License**: Apache-2.0

### 한줄 요약
NVKE(NVIDIA Kubernetes Engine)는 베어메탈 NVIDIA GPU 인프라 위에서 고객별로 독립된 Kubernetes 클러스터를 생성·운영하는 관리 플레인(management plane)이며, 현재 프리뷰 단계입니다.

### 주요 기능
- **독립 워크로드 클러스터 생성**: NVKE API 또는 `nvkectl`로 요청하면 NICo를 통해 머신을 프로비저닝합니다. 각 클러스터는 자체 control plane, etcd, node pool을 가집니다.
- **라이프사이클 관리**: node pool 생성·확장·삭제, Kubernetes 업그레이드, 노드 교체를 지원합니다.
- **노드 신원 증명**: TPM 기반 SPIFFE/SPIRE attestation으로 join 자격 증명을 발급하고, 클러스터별 etcd 암호화를 지원합니다.
- **빌드-배포 연계**: 자매 프로젝트 NVKR이 노드 이미지와 컴포넌트를 빌드하고, NVKE가 이를 배포합니다.

### 사용 시나리오
- 플랫폼 팀이 사내외 고객에게 GPU Kubernetes 서비스를 매니지드 형태로 제공할 때
- GPU 하드웨어 없이 시뮬레이션 머신으로 로컬 평가할 때(Linux 6 CPU, 12GiB 메모리, 100GiB 디스크 필요)
- 멀티테넌트 GPU 클러스터 운영 구조를 연구하거나 기여할 때

### 기술 스택
- 언어는 Go 1.27.3이고, Apache-2.0 라이선스입니다.
- Cluster API, NICo(CAPNICo), SPIFFE/SPIRE, TPM을 사용합니다.
- 바이너리 9개(`nvkectl`, `agent`, `controller`, `management-engine`, `tenant-api`, `operator-api` 등)를 빌드합니다.
- 임시 seed 클러스터가 management 클러스터를 만들고, 이 클러스터가 다수의 workload 클러스터를 관리하는 "self-hosting factory" 구조입니다.

### 주목 이유
NVIDIA가 GPU 인프라 운영 스택을 오픈소스로 공개했다는 점이 눈에 띕니다. AI 인프라 수요가 커지면서 베어메탈 GPU 클러스터 관리 도구에 관심이 높아졌고, 이런 흐름 속에서 star 787개를 모았습니다. 토픽은 cluster-api, gpu, bare-metal입니다.

### 실용성 평가
프로덕션용으로는 권장되지 않습니다. 공식적으로 프리뷰이며 API와 동작이 바뀔 수 있습니다. 주요 제약은 다음과 같습니다.
- API 인증이 기본 꺼져 있고 HTTP 평문을 사용합니다.
- management 클러스터의 업그레이드, 스케일링, 백업/복구 절차가 없습니다.
- FDE 이미지는 평가용이며 저장 데이터 기밀성을 제공하지 않습니다.
- 호환 인프라 공급자가 NICo뿐입니다.

현재는 로컬 퀵스타트로 구조를 파악하고 평가하는 용도에 적합합니다.

---
