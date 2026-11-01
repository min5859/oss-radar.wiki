# Weekly OSS Radar - 2026-11-02

> Auto-generated on 2026-11-02 05:02 KST

---

## 1. [hyprwm/Hyprland](https://github.com/hyprwm/Hyprland)

> Hyprland is an independent, highly customizable, dynamic tiling Wayland compositor that doesn't sacrifice on its looks.

- **Stars**: 39,298
- **Language**: C++
- **Topics**: compositor, cpp26, wayland, wayland-compositor
- **License**: BSD-3-Clause

### 한줄 요약
Hyprland는 wlroots 같은 외부 라이브러리 없이 처음부터 독자적으로 구현한, 화려한 시각 효과를 지원하는 동적 타일링 Wayland compositor입니다. (C++, BSD-3-Clause, star 39,298)

### 주요 기능
- **시각 효과**: 그라데이션 border, 다양한 blur, glow, shadow, animation을 지원합니다. 커스텀 bezier 곡선과 spring 곡선으로 animation을 세밀하게 조정할 수 있습니다.
- **레이아웃**: Dwindle, Scrolling, Master, Monocle을 기본 제공합니다. Lua 또는 plugin으로 커스텀 레이아웃을 만들 수 있고, workspace별로 레이아웃을 따로 지정할 수 있습니다.
- **창 관리**: tiling, pseudotiling, floating, fullscreen을 지원합니다. special workspace(scratchpad), window group(탭 모드), window/monitor/layer rule도 있습니다.
- **확장성**: 내장 plugin manager와 socket 기반 IPC를 제공합니다. 설정은 저장하면 즉시 반영됩니다.
- **입력·게임**: 네이티브 IME와 Input Panel을 지원합니다. tearing 지원으로 게임 성능을 높였습니다.

### 사용 시나리오
- 리눅스 데스크톱에서 키보드 중심의 타일링 환경을 쓰면서 외관도 놓치고 싶지 않은 개발자나 파워 유저에게 맞습니다.
- IPC와 plugin으로 상태바, 런처, 자동화 스크립트를 연동한 개인 맞춤형 데스크톱을 구성할 때 쓸 수 있습니다.
- tearing 옵션으로 Wayland 환경의 게이밍 지연을 줄이려는 경우에도 쓸 수 있습니다.

### 기술 스택
- 언어는 C++이고, 토픽에 `cpp26`이 있어 최신 C++ 표준을 적극 사용합니다.
- 과거에는 wlroots 기반이었지만 지금은 wlroots, libweston, kwin, mutter에 의존하지 않는 완전 독립 구현입니다.
- 코드베이스를 읽기 쉽고 확장하기 쉽게 유지하는 것을 목표로 합니다. plugin 구조와 Lua 레이아웃 지원이 이를 뒷받침합니다.

### 주목 이유
- Wayland 전환이 가속되는 가운데, 최신 프로토콜과 bleeding-edge 기능을 빠르게 도입하는 개발 방침이 눈에 띕니다.
- wlroots를 벗어나 독립 스택으로 전환했고, Scrolling 레이아웃과 Lua 커스텀 레이아웃 같은 새 기능을 추가했습니다. 이런 변화가 커뮤니티의 관심을 모으고 있습니다.
- star가 약 39K에 이르는 만큼 리눅스 커스터마이징(ricing) 커뮤니티에서 영향력이 큽니다.

### 실용성 평가
- 공식 wiki(wiki.hypr.land)에 설치, Quick Start, 설정 문서가 갖춰져 있어 바로 써 볼 수 있습니다.
- CI와 활발한 개발이 이어지는 성숙한 프로젝트입니다.
- 다만 개발이 빠른 만큼 버전 업데이트 때 설정 문법이나 동작이 바뀔 수 있습니다. 안정성이 최우선이라면 업데이트 전에 변경 사항을 확인하세요.
- 일부 GPU 드라이버(특히 NVIDIA) 환경에서는 호환성 이슈가 있을 수 있습니다. 위 내용은 README에 없는 일반적인 주의사항입니다.
- 설정 자유도가 높은 대신 초기 학습 비용이 있습니다.

---

## 2. [cjpais/Handy](https://github.com/cjpais/Handy)

> A free, open source, and extensible speech-to-text application that works completely offline.

- **Stars**: 36,396
- **Language**: Rust
- **Topics**: accessibility, cross-platform, speech-to-text, tauri-v2
- **License**: MIT

### 한줄 요약
**Handy**는 단축키를 누르고 말하면 음성이 로컬에서 텍스트로 변환되어 현재 활성화된 앱의 입력창에 붙여넣어지는, 완전 오프라인 방식의 무료 오픈소스 크로스플랫폼 음성 인식(STT) 데스크톱 앱입니다.

### 주요 기능
- **완전 오프라인 처리**: 음성이 클라우드로 전송되지 않아 프라이버시가 보장됩니다.
- **다양한 모델 선택**: Whisper(Small/Medium/Turbo/Large, GPU 가속)와 CPU 최적화 Parakeet V3(자동 언어 감지)를 지원하고, 사용자 정의 GGML 모델도 자동 인식합니다.
- **Silero VAD**: 무음 구간을 걸러 인식 품질을 높입니다.
- **유연한 단축키**: Hold/Toggle 모드를 지원하며, CLI 플래그(`--toggle-transcription` 등)와 Unix 시그널로 외부 제어가 가능합니다.
- **Raycast 연동 및 후처리(post-process)** 기능을 제공합니다.

### 사용 시나리오
코드 에디터, 메신저, 문서 작업 등 어떤 텍스트 입력창에서든 받아쓰기가 필요할 때 사용합니다. 보안상 클라우드 STT를 쓸 수 없는 환경, 접근성 도구가 필요한 사용자, Wayland 윈도우 매니저(Sway, Hyprland 등)에서 커스텀 단축키로 음성 입력을 쓰려는 개발자에게 적합합니다.

### 기술 스택
- **언어/프레임워크**: Rust, Tauri v2 (프론트엔드는 웹뷰 기반)
- **음성 엔진**: Whisper(ggml), Parakeet(GGUF), Silero VAD
- **플랫폼**: Windows, macOS, Linux. Homebrew cask와 winget으로도 설치할 수 있습니다.
- **라이선스**: MIT. 단, 이름과 로고 등 브랜드 자산은 오픈소스가 아닙니다.

### 주목 이유
Star가 **36,396개**에 이르며, 로컬 AI 모델 실행과 프라이버시 중심 도구에 대한 수요가 커지는 흐름을 잘 보여 줍니다. 유료·클라우드 기반 받아쓰기 서비스의 대안으로 주목받고 있습니다. Parakeet 모델 지원과 CLI 제어 기능 추가, Raycast 확장 등 활발한 개선도 관심을 끌고 있습니다.

### 실용성 평가
macOS, Windows에서는 설치 후 바로 쓸 수 있는 수준입니다. 다만 Linux에서는 주의할 점이 많습니다.
- Wayland에서는 `wtype`, `dotool` 등 추가 도구가 필요합니다.
- `libgtk-layer-shell` 의존성과 오버레이 포커스 문제가 있습니다.
- 시작 시 충돌이 발생할 수 있습니다.

그 밖의 주의점은 다음과 같습니다.
- macOS에서 `fn` 키 단축키는 Apple 키보드에서만 동작합니다.
- 클립보드 붙여넣기 타이밍 문제가 알려져 있습니다.
- 모델 용량이 약 500MB~1.6GB입니다.
- README에서 "활발히 개발 중이며 알려진 이슈가 있다"고 밝힌 만큼, 성숙도는 중상 정도로 평가됩니다.

---

## 3. [FlashML-org/FreeToken](https://github.com/FlashML-org/FreeToken)

> FreeToken brings datacenter-scale model serving to your desktop. Run massive models locally, fast and efficiently.

- **Stars**: 15,299
- **Language**: Python
- **Topics**: deepseek-v4, edge, glm, inference, minimax, moe, qwen, transformer
- **License**: Apache-2.0

### 한줄 요약
FreeToken은 290B+ 규모의 최신 오픈 웨이트 MoE 모델을 게이밍 PC 같은 개인·소비자용 하드웨어에서 빠르게 서빙하도록 만든 엣지 네이티브 MoE 추론 엔진입니다.

### 주요 기능
- **대역폭 적응형 CPU–GPU 협업 실행**: `q*` 정책을 사용합니다. 여기에 전체 레이어 double-buffered prefill 스트리밍, 전역 LRU expert 캐시, graph 호환 실행, 자체 가중치 포맷 FTW를 결합했습니다.
- **Semantic-aware 캐싱**: 시맨틱 앵커 체크포인트로 recurrent state와 KV 캐시를 보존합니다. 도구 호출이나 thinking 블록 같은 에이전트 컨텍스트 수정 때 재계산을 피합니다.
- **탄력적 메모리 관리**: 엔진을 재시작하거나 가중치를 다시 로드하지 않고 VRAM을 expert 캐시와 KV 메모리 사이에서 동적으로 재할당합니다.
- **폭넓은 모델·API 지원**: DeepSeek-V4-Flash, Qwen3.6-35B-A3B, GLM-5.2를 지원하고 MXFP4/NVFP4/FP8/BF16 양자화를 지원합니다. Anthropic/OpenAI 호환 API를 제공합니다.
- **데스크톱 앱과 CLI**: Windows/Linux GUI 앱과 `uv pip install "freetoken[accel]"` CLI 설치를 모두 제공합니다.

### 사용 시나리오
- 클라우드 비용이나 데이터 반출 걱정 없이 로컬에서 대형 MoE 모델을 돌리고 싶을 때 씁니다.
- Codex, Claude Code, OpenCode 같은 코딩 에이전트의 백엔드를 로컬 API로 대체할 수 있습니다.
- 긴 컨텍스트와 잦은 도구 호출이 있는 에이전트 워크플로에서 지연 시간을 줄일 수 있습니다.
- 소비자 GPU 환경에서 MoE 서빙 연구나 실험을 하는 용도로도 쓸 수 있습니다.

### 기술 스택
언어는 Python이고 Apache-2.0 라이선스입니다. mini-sglang의 설계에서 영감을 받았고 SGLang, vLLM, FlashInfer, flash-linear-attention, LightLLM, llama.cpp의 설계와 코드를 일부 활용했습니다. NVIDIA RTX 30/40/50 시리즈를 네이티브로 지원합니다. 설치는 `uv`나 pip로 하고 가속 옵션은 `[accel]` extra입니다. 토픽은 deepseek-v4, glm, qwen, minimax, moe, inference, edge 등입니다.

### 주목 이유
Stars가 15,299개로 빠르게 늘고 있습니다. 로컬 대형 모델 실행과 에이전트형 코딩 수요가 커지는 가운데 MoE 모델이 주류가 되고 있기 때문입니다. UC Berkeley의 Ion Stoica, Matei Zaharia, Stanford·MIT 계열의 Song Han 등 저명 연구진이 낸 논문(arXiv:2608.16157)이 뒷받침하고, 데스크톱 앱으로 진입 장벽을 낮춘 점도 주목받는 요인입니다.

### 실용성 평가
데스크톱 앱과 상세 문서(설치, 퀵스타트, 모델 목록, CLI 레퍼런스)가 갖춰져 있어 바로 써보기 좋습니다. 다만 다음 점은 주의해야 합니다.
- 구형 FTW 체크포인트는 복구(hotfix) 작업이 필요하고, 체크포인트 로딩 실패 진단 스크립트가 따로 있습니다. 포맷이 아직 안정화 단계임을 시사합니다.
- 290B급 모델은 호스트 메모리 요구량이 클 가능성이 높습니다. 실제 속도는 하드웨어에 따라 다르므로 README의 "blistering speeds"는 직접 검증해야 합니다.
- 지원 GPU가 NVIDIA 중심입니다.

---

## 4. [kornia/kornia](https://github.com/kornia/kornia)

> 🐍 Geometric Computer Vision Library for Spatial AI

- **Stars**: 11,731
- **Language**: Python
- **Topics**: artificial-intelligence, computer-vision, deep-learning, hacktoberfest, image-processing, machine-learning, neural-network, python, pytorch, robotics, spatial-ai
- **License**: Apache-2.0

### 한줄 요약
**Kornia**는 PyTorch 위에서 동작하는 미분 가능한(differentiable) 컴퓨터 비전·기하 라이브러리입니다. GPU 배치 연산과 auto-differentiation을 지원합니다.

### 주요 기능
- 1,200개 이상의 공개 연산자를 제공합니다. 카메라 모델, epipolar geometry, 필터, 형태학(morphology), 색공간, 손실 함수·메트릭 등이 포함됩니다.
- 샘플별 파라미터를 한 번의 배치 호출로 처리합니다. 예를 들어 `gaussian_blur2d`에 `(B, 2)` 모양의 sigma를 줄 수 있습니다.
- 배치 minimal solver와 `RANSAC`(homography, fundamental, essential)을 지원합니다. `compile=True` 옵션(PyTorch ≥ 2.14)도 있습니다.
- `AugmentationSequential`은 이미지, 마스크, 박스, 키포인트에 같은 변환을 함께 적용하고 역변환도 할 수 있습니다.
- SIFT, DISK, LoFTR, LightGlue 같은 로컬 피처와 SAM, YuNet 등 사전학습 모델을 제공합니다.

### 사용 시나리오
- 딥러닝 학습 파이프라인에서 GPU로 데이터 증강을 처리할 때 씁니다.
- SLAM, 3D 재구성, 로보틱스에서 depth·pose에 대한 gradient가 필요한 기하 연산에 씁니다.
- 이미지 매칭, 정합(registration), 카메라 포즈 추정에 씁니다.
- `torch.compile`이나 ONNX로 내보내 배포할 때 씁니다.

### 기술 스택
- 언어는 Python이고 PyTorch 2.5.1 이상이 필요합니다. 라이선스는 Apache-2.0입니다.
- 개발 환경은 pixi로 관리하고, 이미지 I/O는 `kornia_rs`를 사용합니다.
- `torch.compile`로 실행되고, 1,000개 이상의 연산자가 ONNX로 내보내집니다.
- CPU 기준 half precision(float16/bfloat16) 테스트를 CI에서 검증합니다.

### 주목 이유
- Star는 11,731개입니다.
- 프로젝트 방향을 "API 확장보다 명시적 규약과 적합성 테스트, 정직한 벤치마크를 갖춘 미분 가능 비전·기하의 참조 구현(executable specification)"으로 재정립했습니다.
- 0.9.x 릴리스에서 GPU 동기화 제거와 성능 벤치마크를 공개했습니다.
- RTX 4090, batch 32 기준으로 OpenCV·scikit-image(CPU) 대비 약 10~70배, compile 시 100배 이상 빠르다고 밝혔습니다.
- 모델 zoo 확장은 동결했습니다.

### 실용성 평가
- `pip install kornia`로 바로 쓸 수 있고, 2019년부터 이어진 성숙한 프로젝트입니다.
- 주의점
  - 단일 이미지나 고정 파라미터 연산은 torchvision이나 OpenCV가 더 낫습니다. torchvision과 겹치는 영역에서는 eager Kornia가 더 느립니다.
  - half precision은 float16 243건, bfloat16 256건의 실패가 기록되어 있고, CUDA·MPS half 정밀도는 CI가 없습니다.
  - 신규 모델 통합은 어렵습니다.
- GPU 배치 기반 기하·증강 워크로드에는 적합합니다.

---

## 5. [chipsalliance/verible](https://github.com/chipsalliance/verible)

> Verible is a suite of SystemVerilog developer tools, including a parser, style-linter, formatter and language server

- **Stars**: 1,973
- **Language**: C++
- **Topics**: analysis, formatter, hacktoberfest, language-server-protocol, lexer, linter, lsp-server, parser, productivity, style-linter, sv-lrm, syntax-tree, systemverilog, systemverilog-developer, systemverilog-parser, verible, yacc
- **License**: NOASSERTION

### 한줄 요약
Verible은 SystemVerilog(IEEE 1800-2017) 파서를 중심으로, 스타일 린터, 포매터, 언어 서버 등 개발자 도구를 제공하는 CHIPS Alliance의 C++ 기반 오픈소스 도구 모음입니다.

### 주요 기능
- **Parser**: 전처리되지 않은 소스를 직접 파싱합니다. `verible-verilog-syntax`로 구문 트리를 시각화하거나 JSON으로 내보낼 수 있습니다. Python 래퍼도 제공합니다.
- **Style Linter**: `verible-verilog-lint`가 스타일 가이드 위반을 찾습니다. 규칙 구성과 in-file/외부 waiver를 지원합니다.
- **Formatter**: `verible-verilog-format`이 들여쓰기, 간격, 줄바꿈, 표 정렬을 처리합니다. 변경된 줄만 포맷하는 증분 포맷팅도 지원합니다.
- **Language Server**: `verible-verilog-ls`가 LSP로 포맷팅, 린트, quick-fix를 에디터에서 바로 제공합니다.
- **부가 도구**: 렉시컬 diff, 코드 난독화(`obfuscate`), 프로젝트 분석(`project`), Kythe 기반 소스 인덱서를 포함합니다.

### 사용 시나리오
- RTL 설계 팀이 CI(GitHub Actions의 linter/formatter action)에서 코딩 스타일을 자동으로 검증합니다.
- VS Code 등에서 SystemVerilog 편집 중 실시간 린트, 자동 포맷, 빠른 수정을 사용합니다.
- 자체 SystemVerilog 분석 도구를 만들 때 JSON 구문 트리를 활용합니다.
- 벤더에 버그 케이스를 전달할 때 난독화 도구로 민감한 식별자를 숨깁니다.

### 기술 스택
- 언어는 C++(C++20 필요)이고, 빌드는 Bazel을 사용합니다.
- 파서는 Flex/Bison(yacc)으로 생성합니다. 기본적으로 빌드 과정에서 함께 컴파일하며, 로컬 flex/bison으로 바꿀 수도 있습니다.
- 언어 비의존 컴포넌트를 분리해 다른 언어의 도구 개발에도 재사용할 수 있게 설계했습니다.
- 라이선스는 Apache 2.0이며, GitHub 메타데이터에는 NOASSERTION으로 표시됩니다.

### 주목 이유
Star는 약 1,973개입니다. hacktoberfest 토픽이 붙어 있어 10월 기여 시즌에 관심이 커진 것으로 보입니다. 하드웨어 설계에서 오픈소스 EDA 툴체인(CHIPS Alliance, sv-tests)이 확산되고, LSP 기반 개발 환경이 보편화된 흐름과도 맞닿아 있습니다. 이 주목 이유는 README와 토픽에서 추정한 것입니다.

### 실용성 평가
Linux와 Windows용 바이너리 릴리스(x86/Arm 정적 링크 포함)가 있고, Nix와 Homebrew로도 설치할 수 있어 바로 쓸 수 있습니다. 파서가 sv-tests로 정기 검증되고 CI와 커버리지도 갖춰 성숙도가 높습니다. 다만 포매터 기능 일부는 아직 "work-in-progress"입니다. 전처리기도 완전하지 않아 매크로가 많은 코드에서는 한계가 있을 수 있습니다. 소스 빌드는 Bazel과 C++20 컴파일러가 필요해 부담이 될 수 있습니다.

---
