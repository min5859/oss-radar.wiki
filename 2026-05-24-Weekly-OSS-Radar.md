# Weekly OSS Radar - 2026-05-24

> Auto-generated on 2026-05-24 09:02 KST

---

## 1. [odoo/odoo](https://github.com/odoo/odoo)

> Odoo. Open Source Apps To Grow Your Business.

- **Stars**: 51,472
- **Language**: Python
- **Topics**: apps, business, erp, management, odoo, odoo-apps, python
- **License**: NOASSERTION

### 한줄 요약
Odoo는 CRM, eCommerce, 회계, 재고, 제조, HR 등을 하나의 플랫폼에서 제공하는 Python 기반 오픈소스 비즈니스 앱/ERP 제품군입니다.

### 주요 기능
- Open Source CRM, Website Builder, eCommerce, Project Management 등 핵심 업무 앱 제공
- Warehouse Management, Billing & Accounting, Manufacturing, Point of Sale 등 운영 관리 기능 포함
- 각 앱을 독립적으로 사용할 수 있고, 여러 앱을 함께 설치하면 통합 Open Source ERP로 동작
- 공식 문서, eLearning, 개발자 튜토리얼, Nightly Builds, Runbot 빌드 상태 제공
- 보안 이슈 대응을 위한 Responsible Disclosure 프로세스 운영

### 사용 시나리오
Odoo는 중소기업이나 성장 중인 조직이 CRM, 판매, 재고, 회계, 인사, 제조, 마케팅 시스템을 따로 도입하지 않고 하나의 통합 플랫폼으로 관리하려는 경우에 적합합니다. 예를 들어 온라인 쇼핑몰을 운영하면서 재고, 주문, 회계, 고객 관리를 함께 처리하거나, 제조 기업이 생산·창고·구매·프로젝트 관리를 연결해 업무 흐름을 표준화할 때 활용할 수 있습니다.

### 기술 스택
주요 언어는 Python이며, 웹 기반 비즈니스 애플리케이션 스위트 구조를 갖습니다. GitHub 토픽은 apps, business, erp, management, odoo, odoo-apps, python으로 구성되어 있고, 여러 업무 모듈이 통합되는 모듈형 아키텍처가 핵심입니다. 라이선스 정보는 GitHub 기준 NOASSERTION으로 표시되어 있어 실제 도입 전 에디션별 라이선스 확인이 필요합니다.

### 주목 이유
odoo/odoo는 Stars 51,472개를 보유한 대형 오픈소스 ERP 프로젝트입니다. 최근 기업들이 SaaS 비용 최적화, 내부 업무 자동화, 오픈소스 기반 운영 시스템에 관심을 키우는 흐름 속에서, Odoo처럼 CRM부터 제조·회계까지 포괄하는 통합 플랫폼은 계속 주목받기 쉽습니다. 특히 Python 기반이라 커스터마이징과 확장 개발 수요가 높은 점도 강점입니다.

### 실용성 평가
즉시 사용 가능한 성숙한 프로젝트에 가깝고, 공식 설치 문서와 교육 자료가 잘 갖춰져 있습니다. 다만 ERP 특성상 단순 설치보다 업무 프로세스 설계, 모듈 선택, 데이터 마이그레이션, 권한 설정이 중요합니다. 커뮤니티/엔터프라이즈 기능 차이와 라이선스 조건을 확인한 뒤 도입하는 것이 안전합니다.

---

## 2. [Lightning-AI/pytorch-lightning](https://github.com/Lightning-AI/pytorch-lightning)

> Pretrain, finetune ANY AI model of ANY size on 1 or 10,000+ GPUs with zero code changes.

- **Stars**: 31,152
- **Language**: Python
- **Topics**: ai, artificial-intelligence, data-science, deep-learning, machine-learning, python, pytorch
- **License**: Apache-2.0

### 한줄 요약
PyTorch Lightning은 PyTorch 학습 코드의 반복적인 엔지니어링을 추상화해, 같은 모델 코드를 CPU부터 10,000+ GPU 규모까지 확장할 수 있게 해주는 Python 딥러닝 프레임워크입니다.

### 주요 기능
- `LightningModule`로 모델 로직, 학습 단계, optimizer 설정을 구조화
- multi-GPU, multi-node, TPU, Apple Silicon, CUDA 등 다양한 가속기 지원
- mixed precision, checkpointing, early stopping, logger 연동 등 40+ 고급 기능 제공
- `Lightning Fabric`으로 기존 PyTorch 루프를 유지하면서 분산 학습 제어 가능
- TorchScript, ONNX export를 통한 production 배포 경로 지원

### 사용 시나리오
연구팀이나 ML 엔지니어가 PyTorch로 작성한 모델을 빠르게 실험하고, 이후 코드 변경을 최소화한 채 대규모 GPU 학습으로 확장할 때 유용합니다. 이미지 분류, segmentation, object detection, BERT 기반 text classification, Hugging Face transformer 요약, LLM finetuning, diffusion image generation, recommendation system, time-series forecasting까지 폭넓은 예제가 제공됩니다.

### 기술 스택
주요 언어는 Python이며 PyTorch 위에서 동작합니다. 설치는 `pip install lightning` 또는 conda로 가능하고, `torchvision`, TensorBoard, WandB, Comet, MLflow, DeepSpeed, FSDP, DDP 등과 통합됩니다. 핵심 구조는 고수준 `PyTorch Lightning`과 저수준 제어용 `Lightning Fabric` 두 패키지로 나뉩니다.

### 주목 이유
AI 모델 규모가 커지면서 단일 GPU 실험 코드를 분산 학습으로 옮기는 비용이 계속 커지고 있습니다. 이 프로젝트는 31,152 stars, Apache-2.0 라이선스, 800+ community contributors, 10+ core contributors를 갖춘 성숙한 PyTorch ecosystem 프로젝트이며, README 기준 순수 PyTorch 대비 epoch당 약 300 ms 수준의 낮은 오버헤드를 강조합니다.

### 실용성 평가
즉시 실무 적용 가능한 수준입니다. CI는 주요 Python, PyTorch 버전, Linux/macOS/Windows, GPU/TPU 조합을 폭넓게 테스트하며 Codecov도 90%+로 소개됩니다. 다만 추상화가 강한 만큼 기존 PyTorch 루프를 세밀하게 제어해야 하는 팀은 처음부터 Fabric을 검토하는 편이 좋습니다.

---

## 3. [ComposioHQ/composio](https://github.com/ComposioHQ/composio)

> Composio powers 1000+ toolkits, tool search, context management, authentication, and a sandboxed workbench to help you build AI agents that turn intent into action.

- **Stars**: 28,418
- **Language**: TypeScript
- **Topics**: agentic-ai, agents, ai, ai-agents, aiagents, developer-tools, function-calling, gpt-4, javascript, js, llm, llmops, mcp, python, remote-mcp-server, sse, typescript
- **License**: MIT

### 한줄 요약
Composio는 AI agent가 외부 서비스와 도구를 안전하게 호출하도록 돕는 TypeScript/Python SDK 및 통합 플랫폼입니다.

### 주요 기능
- 1000+ toolkits, tool search, context management, authentication, sandboxed workbench 제공
- TypeScript SDK(`@composio/core`)와 Python SDK(`composio`) 동시 지원
- OpenAI, OpenAI Agents, Anthropic, LangChain, LangGraph, LlamaIndex, Google Gemini 등 주요 agent framework와 연동
- Gmail, Slack, GitHub, Notion 등 500+ 앱을 연결하는 MCP server인 Rube 제공
- OpenAPI specification 기반 SDK 문서 및 패키지 생성을 지원

### 사용 시나리오
AI agent가 단순 답변을 넘어 실제 행동을 수행해야 할 때 유용합니다. 예를 들어 OpenAI Agents 기반 assistant가 Hacker News 최신 글을 조회하거나, MCP-compatible client에서 Gmail 메일 발송, Notion task 생성, GitHub 작업 조회 같은 외부 앱 액션을 실행할 수 있습니다. Cursor, Claude Desktop, VS Code, Claude Code 같은 개발 환경에 agent tool layer를 붙이고 싶은 팀에도 적합합니다.

### 기술 스택
주 언어는 TypeScript이며 Python SDK도 함께 제공합니다. Node.js/browser 환경을 위한 `@composio/core`, Python 3.10+ 기반 `composio` 패키지가 핵심입니다. provider package는 OpenAI, Anthropic, LangChain, LlamaIndex, Vercel AI SDK, Google Gemini, Mastra, Cloudflare Workers AI, CrewAI, AutoGen 등으로 나뉘며, MCP, function-calling, LLMOps 흐름에 맞춘 모듈형 구조입니다. 라이선스는 MIT입니다.

### 주목 이유
ComposioHQ/composio는 현재 28,418 stars를 보유하고 있으며, agentic-ai, ai-agents, mcp, function-calling 같은 최근 AI 개발 트렌드의 핵심 키워드를 직접 겨냥합니다. 특히 agent가 실제 SaaS 앱을 조작하려면 인증, 도구 스키마, 권한, 실행 환경 관리가 필요한데, Composio는 이 복잡한 연결 계층을 SDK와 MCP server 형태로 추상화합니다.

### 실용성 평가
문서와 설치 경로가 명확해 즉시 실험하기 쉽습니다. TypeScript는 npm/yarn/pnpm, Python은 pip/poetry 설치를 지원하고, OpenAI Agents 예제가 바로 제공됩니다. 다만 실제 운영에서는 Composio API key, 외부 앱 인증, provider별 지원 차이를 확인해야 합니다. Vercel AI SDK는 TypeScript만, Google ADK·CrewAI·AutoGen은 Python만 지원하는 식의 차이가 있어 도입 전 target framework 호환성 검토가 필요합니다.

---

## 4. [lutzroeder/netron](https://github.com/lutzroeder/netron)

> Visualizer for neural network, deep learning and machine learning models

- **Stars**: 32,943
- **Language**: JavaScript
- **Topics**: ai, coreml, deep-learning, deeplearning, keras, machine-learning, machinelearning, ml, neural-network, numpy, onnx, pytorch, safetensors, tensorflow, tensorflow-lite, visualizer
- **License**: MIT

### 한줄 요약
Netron은 neural network, deep learning, machine learning 모델 구조를 시각적으로 열람하고 분석할 수 있는 JavaScript 기반 모델 뷰어입니다.

### 주요 기능
- ONNX, TensorFlow Lite, PyTorch, TorchScript, TensorFlow, Core ML, OpenVINO, Keras 등 주요 ML 모델 포맷 시각화
- Safetensors, NumPy, Caffe, Darknet 같은 실무·레거시 포맷 지원
- MLIR, JAX, GGUF, RKNN, ncnn, MNN, PaddlePaddle, scikit-learn에 대한 experimental support 제공
- 브라우저, macOS, Linux, Windows, Python 패키지 등 다양한 실행 방식 지원
- 샘플 모델 URL을 통해 웹에서 바로 모델 구조 확인 가능

### 사용 시나리오
모델을 학습하거나 배포하기 전에 layer 구성, tensor 흐름, operator 구조를 빠르게 검토할 때 유용합니다. 예를 들어 ONNX 변환 결과가 올바른지 확인하거나, PyTorch/TensorFlow 모델을 TensorFlow Lite, Core ML, OpenVINO 등으로 변환한 뒤 구조 손상 여부를 점검할 수 있습니다. ML 엔지니어뿐 아니라 모델을 인수받아 분석해야 하는 MLOps, 모바일 AI, edge AI 개발자에게도 실용적입니다.

### 기술 스택
주요 언어는 JavaScript이며, 라이선스는 MIT입니다. 프로젝트는 독립 실행형 데스크톱 앱, 브라우저 앱, Python 패키지 형태로 배포됩니다. 설치는 macOS `.dmg` 또는 `brew install --cask netron`, Linux `.deb`/`.rpm`, Windows `.exe` 또는 `winget install -s winget netron`, Python에서는 `pip install netron` 후 `netron [FILE]` 또는 `netron.start('[FILE]')`로 실행할 수 있습니다.

### 주목 이유
Netron은 GitHub Stars 32,943개를 보유한 성숙한 ML tooling 프로젝트입니다. 최근 AI 모델 생태계가 ONNX, PyTorch, TensorFlow Lite, Core ML, GGUF, Safetensors처럼 다양한 포맷으로 분화되면서, 모델 내부를 프레임워크에 종속되지 않고 확인하는 도구의 가치가 커졌습니다. 특히 LLM, edge AI, 모바일 배포 흐름에서 모델 변환과 검증이 중요해지며 Netron의 범용 포맷 지원이 계속 주목받고 있습니다.

### 실용성 평가
즉시 사용 가능한 완성도 높은 도구입니다. 웹 버전인 `netron.app`에서 바로 시작할 수 있고, 데스크톱·CLI·Python 환경도 지원해 워크플로에 쉽게 통합됩니다. 다만 MLIR, JAX, GGUF 등 일부 포맷은 experimental support이므로 복잡한 모델에서는 표시가 완전하지 않을 수 있습니다. 그래도 모델 구조 확인, 변환 검증, 디버깅 목적에는 매우 실용적입니다.

---

## 5. [blakeblackshear/frigate](https://github.com/blakeblackshear/frigate)

> NVR with realtime local object detection for IP cameras

- **Stars**: 32,569
- **Language**: TypeScript
- **Topics**: ai, camera, google-coral, home-assistant, home-automation, homeautomation, mqtt, nvr, object-detection, realtime, rtsp, tensorflow
- **License**: MIT

### 한줄 요약
Frigate NVR™는 IP camera 영상을 로컬에서 녹화하면서 TensorFlow 기반 실시간 객체 감지를 수행하는 Home Assistant 친화형 NVR 프로젝트입니다.

### 주요 기능
- OpenCV와 TensorFlow를 이용한 로컬 실시간 object detection
- Home Assistant custom component와 긴밀한 연동
- MQTT 기반 이벤트 통신으로 다른 home automation 시스템과 통합
- 객체 감지 결과에 따른 영상 보존 정책, 24/7 recording, RTSP re-streaming 지원
- WebRTC 및 MSE 기반 저지연 live view, mask/zone editor, multi-camera scrubbing 제공

### 사용 시나리오
가정이나 소규모 사무실에서 여러 IP camera를 운영하면서, 클라우드 감시 서비스에 영상을 보내지 않고 로컬에서 사람·차량 등 객체를 감지하고 싶을 때 적합합니다. Home Assistant를 이미 쓰는 사용자는 감지 이벤트를 자동화 트리거로 연결해 조명, 알림, 보안 루틴을 구성할 수 있습니다. RTSP re-streaming을 통해 카메라 연결 수를 줄이고, MQTT로 별도 시스템과도 연동할 수 있습니다.

### 기술 스택
주요 언어는 TypeScript이며, README 기준 Stars는 32,569개입니다. 핵심 처리에는 OpenCV, TensorFlow, multiprocessing 구조가 사용되고, MQTT, RTSP, WebRTC, MSE를 지원합니다. GPU 또는 Google Coral 같은 AI accelerator 사용을 강하게 권장하며, CPU만으로도 가능하지만 실시간 성능과 효율성은 accelerator 쪽이 유리합니다. 라이선스는 MIT이지만, “Frigate”, “Frigate NVR”, 로고는 Frigate, Inc.의 trademark로 별도 정책이 적용됩니다.

### 주목 이유
Frigate는 AI, camera, google-coral, home-assistant, mqtt, nvr, object-detection, realtime, rtsp, tensorflow 등 현재 홈 자동화와 로컬 AI 감시 영역의 핵심 키워드를 모두 포괄합니다. 클라우드 의존을 줄이고 프라이버시를 중시하는 흐름, 저비용 edge AI accelerator 보급, Home Assistant 생태계 확장과 맞물려 이번 주에도 주목할 만한 프로젝트입니다.

### 실용성 평가
문서가 별도 사이트인 docs.frigate.video로 제공되고, live dashboard, review workflow, multi-camera scrubbing, zone editor 등 완성도 높은 운영 기능을 갖춰 즉시 활용 가능성이 높습니다. 다만 NVR 특성상 카메라, 저장소, 네트워크, GPU/AI accelerator 설정이 성능을 크게 좌우하므로 초보자에게는 초기 설정 난도가 있습니다. 로컬 AI 감시 시스템을 직접 운영할 의지가 있다면 성숙도와 실용성이 높은 선택지입니다.

---
