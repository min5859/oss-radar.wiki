# Weekly OSS Radar - 2026-07-01

> Auto-generated on 2026-07-01 05:02 KST

---

## 1. [TabbyML/tabby](https://github.com/TabbyML/tabby)

> Self-hosted AI coding assistant

- **Stars**: 33,661
- **Language**: Rust
- **Topics**: ai, codegen, coding-assistant, coding-language, developer-experience, developer-tools, gen-ai, ide, llms
- **License**: NOASSERTION

### 한줄 요약
Tabby는 GitHub Copilot의 온프레미스 대안을 지향하는 self-hosted AI coding assistant로, 코드 자동완성·채팅·조직 내부 코드 컨텍스트 활용을 지원합니다.

### 주요 기능
- DBMS나 외부 cloud service 없이 자체 구동 가능한 self-contained 구조
- OpenAPI interface 제공으로 Cloud IDE나 사내 개발 플랫폼과 연동 가능
- consumer-grade GPU에서 실행 가능하며 Docker로 빠른 배포 지원
- VSCode, Vim, IntelliJ 등 IDE/Editor extensions 지원
- Answer Engine, repository context, GitLab Merge Request indexing, 문서 REST API 연동 등 팀 지식 기반 기능 제공

### 사용 시나리오
보안상 소스코드를 외부 SaaS에 보내기 어려운 기업이나 팀이 사내 서버에 AI 코딩 도우미를 구축할 때 적합합니다. 예를 들어 내부 GitHub/GitLab 저장소를 인덱싱해 코드 자동완성 품질을 높이고, 개발자가 IDE 안에서 파일·MR·문서를 컨텍스트로 질문하거나 수정 제안을 받을 수 있습니다. Docker 명령 하나로 `StarCoder-1B`, `Qwen2-1.5B-Instruct` 조합을 띄울 수 있어 PoC도 빠르게 시작할 수 있습니다.

### 기술 스택
주 언어는 Rust이며, 빌드는 `cargo build` 기반입니다. 의존성으로 `protobuf`, Ubuntu/Debian 기준 `protobuf-compiler`, `libopenblas-dev`, `sqlite3`, `graphviz` 등이 언급됩니다. 배포는 Docker를 중심으로 하며 `--gpus all`, `--device cuda` 옵션을 통해 GPU 추론을 활용합니다. 아키텍처상 OpenAPI, IDE plugin, 모델 registry, repository context, Answer Engine이 결합된 개발자 도구형 LLM 플랫폼에 가깝습니다.

### 주목 이유
Star 수가 33,661개로 이미 대형 오픈소스 프로젝트 수준이며, `ai`, `codegen`, `coding-assistant`, `developer-tools`, `llms` 토픽과 맞물려 AI 코딩 도구 트렌드의 핵심 영역에 있습니다. 특히 2025년에는 v0.27~v0.30까지 빠르게 기능이 확장되었고, GitLab Merge Request context, REST API 기반 문서 추가, shareable Pages, Pochi tasks와 GitHub issue 연동 등 “개인 자동완성”을 넘어 팀 단위 개발 워크플로로 진화하고 있습니다.

### 실용성 평가
즉시 사용성은 높은 편입니다. 1분 Docker 실행 예제가 있고, IDE 확장과 문서가 준비되어 있어 자체 호스팅 AI 코딩 보조 환경을 빠르게 실험할 수 있습니다. 다만 라이선스 정보가 `NOASSERTION`으로 제공되어 도입 전 실제 repository license 확인이 필요합니다. 또한 모델 품질과 응답 속도는 선택한 모델, GPU 성능, 인덱싱 구성에 크게 좌우되므로 운영 환경에서는 리소스 계획과 보안 정책 검토가 필요합니다.

---

## 2. [ahmedkhaleel2004/gitdiagram](https://github.com/ahmedkhaleel2004/gitdiagram)

> Free, simple, fast interactive diagrams for any GitHub repository

- **Stars**: 15,757
- **Language**: TypeScript
- **Topics**: ai, code, github, system-design
- **License**: MIT

### 한줄 요약
GitDiagram은 GitHub 레포지토리 URL을 입력하면 코드 구조를 AI로 분석해 몇 초 안에 클릭 가능한 Mermaid 기반 아키텍처 다이어그램으로 변환해주는 오픈소스 도구입니다.

### 주요 기능
- GitHub 레포지토리의 파일 트리와 README를 기반으로 시스템 설계/아키텍처 다이어그램 자동 생성
- 다이어그램 노드를 클릭하면 실제 GitHub 소스 파일이나 디렉터리로 이동
- Mermaid 코드 복사 및 PNG 다운로드 지원
- public/private repository 모두 지원하며, private repo는 GitHub personal access token 사용
- `fastapi`와 `next` 두 가지 생성 백엔드 선택 가능

### 사용 시나리오
대규모 오픈소스 프로젝트에 처음 기여하려는 개발자가 전체 구조를 빠르게 파악할 때 유용합니다. 신규 팀원이 기존 코드베이스를 온보딩하거나, 기술 검토 과정에서 특정 GitHub 프로젝트의 모듈 관계를 시각적으로 확인할 때도 쓸 수 있습니다. 문서가 부족한 레포지토리라도 파일 트리와 README를 바탕으로 구조 설명과 다이어그램을 생성할 수 있다는 점이 실용적입니다.

### 기술 스택
주요 언어는 TypeScript이며, Stars는 15,757개입니다. Frontend는 Next.js, TypeScript, Tailwind CSS, ShadCN으로 구성되어 있고, Backend는 Railway에서 동작하는 FastAPI 또는 Next.js Route Handlers를 선택합니다. 저장소는 Cloudflare R2, quota와 실패 요약은 Upstash Redis를 사용합니다. AI provider는 OpenAI, OpenRouter, Atlas Cloud를 지원하며 기본 서버 모델은 OpenAI `gpt-5.4-mini`입니다. Mermaid 검증에는 Mermaid와 DOMPurify 기반 검증 로직을 사용하고, FastAPI 경로에서는 Python과 Bun이 혼합된 런타임 구조를 가집니다.

### 주목 이유
AI 기반 코드 이해 도구와 개발자 온보딩 자동화 수요가 커지는 흐름에 잘 맞는 프로젝트입니다. `ai`, `code`, `github`, `system-design` 토픽을 중심으로 GitHub 레포지토리를 시각화한다는 명확한 문제를 해결하며, URL의 `hub`를 `diagram`으로 바꾸는 단순한 접근 방식도 확산에 유리합니다. MIT 라이선스라 자체 호스팅과 확장도 부담이 적습니다.

### 실용성 평가
즉시 사용 가능한 웹 서비스와 self-hosting 경로를 모두 제공해 실용성은 높습니다. `bun install`, `bun run dev`, `.env.example` 기반 설정, `bun run check/test/build` 검증 절차가 문서화되어 있어 개발 환경 재현도 비교적 명확합니다. 다만 결과 품질은 GitHub API로 수집한 파일 트리, README, 선택한 AI 모델 성능에 영향을 받으며, private repo 사용 시 `repo` scope 토큰 관리에 주의해야 합니다.

---

## 3. [GLips/Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP)

> MCP server to provide Figma layout information to AI coding agents like Cursor

- **Stars**: 15,267
- **Language**: TypeScript
- **Topics**: ai, cursor, figma, mcp, typescript
- **License**: MIT

### 한줄 요약
Framelink MCP for Figma는 Cursor 같은 AI coding agent가 Figma 파일의 레이아웃·스타일 정보를 직접 읽어 더 정확하게 UI 코드를 생성하도록 돕는 TypeScript 기반 MCP server입니다.

### 주요 기능
- Figma file, frame, group 링크를 입력하면 관련 디자인 메타데이터를 AI agent에 제공
- Figma API 응답을 모델이 이해하기 쉬운 레이아웃·스타일 중심 정보로 단순화
- Cursor agent mode와 연동해 스크린샷 기반 구현보다 정확한 one-shot UI 구현 지원
- `npx figma-developer-mcp`로 MacOS, Linux, Windows에서 MCP server 설정 가능
- `FIGMA_API_KEY`, `PORT` 환경변수 또는 config 파일 기반 실행 지원

### 사용 시나리오
디자이너가 만든 Figma 화면을 개발자가 React, Vue, Svelte, HTML/CSS 등 원하는 프레임워크로 빠르게 구현해야 할 때 유용합니다. Cursor 채팅에 Figma 링크를 붙여넣고 “이 디자인을 구현해줘”라고 요청하면, AI가 이미지 추측이 아니라 실제 Figma 구조와 스타일 정보를 바탕으로 코드를 작성할 수 있습니다.

### 기술 스택
주요 언어는 TypeScript이며, Model Context Protocol(MCP)을 통해 Cursor 및 AI-powered coding tools와 통신합니다. Figma API를 사용하므로 개인 Figma access token이 필요합니다. 실행은 `npx -y figma-developer-mcp --figma-api-key=YOUR-KEY --stdio` 형태로 구성되며, 라이선스는 MIT입니다.

### 주목 이유
AI coding agent가 단순 코드 보조를 넘어 디자인 구현까지 담당하는 흐름에서 Figma와 IDE를 연결하는 MCP 도구는 수요가 큽니다. 이 레포지토리는 15,267 stars를 기록하고 있으며, `ai`, `cursor`, `figma`, `mcp`, `typescript` 토픽이 보여주듯 최근 AI 개발 워크플로우의 핵심 관심사와 맞닿아 있습니다.

### 실용성 평가
즉시 사용 가능성이 높습니다. 설정은 비교적 단순하고, README에 MacOS/Linux/Windows 예제가 제공됩니다. 다만 Figma access token 관리가 필요하며, 결과 품질은 Figma 파일 구조의 정리 상태와 Cursor 같은 클라이언트의 MCP 지원 수준에 영향을 받습니다. UI 구현 자동화에는 강력하지만, 생성된 코드는 반드시 접근성, 반응형 동작, 컴포넌트 품질을 개발자가 검토해야 합니다.

---

## 4. [Lightning-AI/litgpt](https://github.com/Lightning-AI/litgpt)

> 20+ high-performance LLMs with recipes to pretrain, finetune and deploy at scale.

- **Stars**: 13,451
- **Language**: Python
- **Topics**: ai, artificial-intelligence, deep-learning, large-language-models, llm, llm-inference, llms
- **License**: Apache-2.0

### 한줄 요약
LitGPT는 Llama, Qwen, Gemma, Phi 등 20개 이상 LLM을 사전학습·파인튜닝·평가·배포까지 다룰 수 있게 만든 Python 기반 고성능 LLM 개발 프레임워크입니다.

### 주요 기능
- Llama 3.x, Qwen2.5/Qwen3, Gemma, Phi, Mistral, Falcon 등 20+ LLM 지원
- `litgpt finetune`, `pretrain`, `chat`, `evaluate`, `serve` 명령으로 전체 워크플로우 제공
- LoRA, QLoRA, Adapter, Adapter v2 등 parameter-efficient finetuning 지원
- Flash Attention v2, FSDP, TPU/XLA, CPU offloading, multi-GPU 학습 지원
- FP16/BF16/FP32, 4-bit float, 8-bit integer, double quantization 등 메모리 절감 기능 제공

### 사용 시나리오
기업이나 연구팀이 자체 데이터로 LLM을 파인튜닝하거나, 작은 GPU 환경에서 모델을 실험하고 배포할 때 적합합니다. 예를 들어 금융 JSON 데이터셋으로 `microsoft/phi-2`를 파인튜닝한 뒤 `litgpt serve`로 API 서버를 띄울 수 있습니다. 연구자는 nanoGPT처럼 읽기 쉬운 코드 기반에서 새로운 학습 기법을 실험할 수 있고, 제품팀은 Hugging Face 모델을 내려받아 빠르게 채팅·평가·서빙 흐름을 검증할 수 있습니다.

### 기술 스택
주 언어는 Python이며 PyTorch, Lightning Fabric, bitsandbytes, Flash Attention 2, EleutherAI Evaluation Harness 계열 도구와 밀접합니다. 내부 추상화를 최소화한 “from scratch implementation”을 지향하며, 단일 파일 중심 구현과 YAML 기반 training recipe를 통해 학습 파라미터를 세밀하게 제어합니다. Apache-2.0 라이선스로 상업적 사용에도 유리합니다.

### 주목 이유
LLM 운영의 관심이 단순 inference에서 pretrain, continued pretraining, finetune, quantization, deploy까지 확장되는 흐름과 맞물립니다. Stars 13,451개를 기록했고, 1개 GPU부터 1000+ GPUs/TPUs까지 확장 가능하다는 점, NeurIPS 2023 LLM Efficiency Challenge starter kit 및 TinyLlama·MicroLlama 같은 프로젝트에 활용된 이력이 신뢰도를 높입니다.

### 실용성 평가
즉시 사용성은 높습니다. `pip install 'litgpt[extra]'` 후 `LLM.load("microsoft/phi-2")` 또는 CLI로 바로 실행할 수 있고, 검증된 YAML recipe가 있어 시행착오를 줄입니다. 다만 대형 모델 학습·서빙은 여전히 GPU 메모리와 모델별 access token, quantization 호환성 확인이 필요합니다. 추상화가 적은 구조는 디버깅에는 좋지만, 고수준 AutoML식 편의성을 기대하는 사용자에게는 다소 직접적인 설정이 요구됩니다.

---

## 5. [udecode/plate](https://github.com/udecode/plate)

> Rich-text editor with AI and shadcn/ui

- **Stars**: 16,378
- **Language**: TypeScript
- **Topics**: ai, mcp, react, shadcn-ui, slate, typescript, wysiwyg
- **License**: NOASSERTION

### 한줄 요약
Plate는 `React`, `Slate`, `shadcn/ui`를 기반으로 AI 기능까지 포함할 수 있는 TypeScript 리치 텍스트 에디터 프레임워크입니다.

### 주요 기능
- `slate-react` 위에서 동작하는 플러그인 중심 에디터 코어 제공
- Notion-like template, playground template, minimal template 등 빠른 시작 템플릿 제공
- AI, Backend, Plugins 구성이 포함된 고급 템플릿 지원
- `shadcn/ui` 기반 컴포넌트와 Radix UI 계열 primitive 활용 가능
- 문서, Discord, 중국어 문서 및 기여 가이드 등 커뮤니티 지원

### 사용 시나리오
Plate는 Notion류 문서 편집기, CMS 본문 에디터, 협업 문서 도구, AI 글쓰기 인터페이스, 개발자용 지식관리 도구를 만들 때 적합합니다. 단순 WYSIWYG 입력창보다 확장성이 중요한 제품, 예를 들어 블록 기반 편집, 커스텀 플러그인, 자체 디자인 시스템 통합이 필요한 SaaS에서 특히 유용합니다.

### 기술 스택
주요 언어는 `TypeScript`이며, 핵심 생태계는 `React`, `Slate`, `shadcn/ui`, `Radix UI`입니다. 토픽에는 `ai`, `mcp`, `react`, `shadcn-ui`, `slate`, `typescript`, `wysiwyg`가 포함되어 있어 최신 AI 앱 UI와 개발자 도구 흐름에 맞춰져 있습니다. README 기준 라이선스 배지는 `MIT`로 표시되지만, 제공된 메타데이터의 라이선스 값은 `NOASSERTION`이므로 실제 도입 전 라이선스 파일 확인이 필요합니다.

### 주목 이유
현재 Stars는 `16,378`개로 이미 상당한 사용성과 인지도를 확보한 프로젝트입니다. 최근 프론트엔드에서는 AI 채팅, 문서 자동 생성, Notion-like 워크스페이스 수요가 커지고 있으며, Plate는 리치 텍스트 편집기와 AI, `shadcn/ui`를 한 번에 연결한다는 점에서 트렌드와 잘 맞습니다.

### 실용성 평가
즉시 사용 가능한 템플릿이 있어 초기 도입 장벽은 낮은 편입니다. 다만 Slate 기반 에디터는 강력한 대신 커스텀 스키마, normalization, 플러그인 조합을 이해해야 하므로 단순 입력 컴포넌트보다 학습 비용이 있습니다. 성숙한 프로젝트이지만, 제품에 깊게 통합할 경우 템플릿 의존도를 줄이고 내부 에디터 모델을 명확히 설계하는 것이 좋습니다.

---
