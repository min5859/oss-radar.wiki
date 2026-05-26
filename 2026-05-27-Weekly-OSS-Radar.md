# Weekly OSS Radar - 2026-05-27

> Auto-generated on 2026-05-27 05:02 KST

---

## 1. [DigitalPlatDev/FreeDomain](https://github.com/DigitalPlatDev/FreeDomain)

> DigitalPlat FreeDomain: Free Domain For Everyone

- **Stars**: 167,060
- **Language**: HTML
- **Topics**: digitalplat, domain, domain-platform, domainname, domains, free, freedomain
- **License**: AGPL-3.0

### 한줄 요약
DigitalPlatDev/FreeDomain은 누구나 무료로 도메인 이름을 등록하고 원하는 DNS 제공자에 연결할 수 있게 하는 무료 도메인 플랫폼입니다.

### 주요 기능
- `.DPDNS.ORG`, `.US.KG`, `.QZZ.IO`, `.XX.KG`, `.QD.JE` 등 무료 도메인 확장자 제공
- DigitalPlat FreeDomain Dashboard를 통한 도메인 등록
- Cloudflare, FreeDNS by Afraid.org, Hostry 등 외부 DNS 제공자와 연동 가능
- FAQ, tutorial, Discord 커뮤니티를 통한 사용자 지원
- abusereport@digitalplat.org를 통한 도메인 남용 신고 체계 운영

### 사용 시나리오
개인 개발자, 학생, 소규모 조직이 비용 없이 웹사이트나 프로젝트용 주소를 확보할 때 유용합니다. 예를 들어 포트폴리오, 오픈소스 데모, 테스트 서버, 커뮤니티 페이지, 개인 블로그 등에 무료 도메인을 연결할 수 있습니다. 기존 DNS 서비스를 그대로 사용할 수 있어 Cloudflare 같은 익숙한 관리 도구와 함께 쓰기 쉽습니다.

### 기술 스택
레포지토리의 주 언어는 HTML이며, 라이선스는 AGPL-3.0입니다. README 기준으로 핵심 서비스는 웹 기반 Dashboard와 문서, 커뮤니티, 도메인 등록 운영 체계로 구성되어 있습니다. 자체 DNS만 강제하지 않고 외부 DNS provider를 허용하는 구조가 특징입니다.

### 주목 이유
Stars가 167,060개로 매우 높고, README에 따르면 이미 500,000개 이상의 도메인이 등록되어 있습니다. 무료 도메인, 개인 웹 정체성, 개발자 배포 실험, 저비용 웹 호스팅 수요가 계속 커지는 흐름과 맞물려 관심을 끌기 쉽습니다. 특히 “도메인 비용이 웹 진입 장벽이 되어서는 안 된다”는 명확한 문제의식이 프로젝트의 확산성을 높입니다.

### 실용성 평가
즉시 사용 가능한 Dashboard와 tutorial이 제공되어 진입 장벽은 낮아 보입니다. 다만 무료 도메인 서비스 특성상 안정성, 장기 운영 지속성, 남용 대응, 확장자 신뢰도는 확인이 필요합니다. README에도 Telegram 계정 및 그룹이 탈취되었다는 보안 공지가 있으므로 공식 Discord와 Dashboard만 신뢰해야 합니다. 실험, 개인 프로젝트, 초기 서비스에는 실용적이지만, 핵심 비즈니스 도메인으로 쓰기 전에는 운영 정책과 장애 대응을 점검하는 편이 좋습니다.

---

## 2. [openai/openai-agents-python](https://github.com/openai/openai-agents-python)

> A lightweight, powerful framework for multi-agent workflows

- **Stars**: 26,676
- **Language**: Python
- **Topics**: agents, ai, framework, harness, llm, openai, python
- **License**: MIT

### 한줄 요약
OpenAI Agents SDK는 Python으로 multi-agent workflow를 가볍게 구성하고 실행할 수 있게 해주는 MIT 라이선스의 에이전트 프레임워크입니다.

### 주요 기능
- **Agents**: instructions, tools, guardrails, handoffs를 포함한 LLM 에이전트 구성
- **Handoffs / Agents as tools**: 작업 성격에 따라 다른 agent에게 위임하는 다중 에이전트 오케스트레이션
- **Tools 지원**: functions, MCP, hosted tools를 통해 agent가 외부 동작 수행
- **Guardrails / Human in the loop**: 입력·출력 검증과 사람 개입 흐름 내장
- **Sessions / Tracing / Realtime Agents**: 대화 이력 관리, 실행 추적, `gpt-realtime-2` 기반 voice agent 지원

### 사용 시나리오
여러 역할의 AI agent가 협업해야 하는 업무 자동화에 적합합니다. 예를 들어 코드 저장소를 분석하는 agent, 문서를 요약하는 agent, 외부 API를 호출하는 tool agent를 분리해 하나의 workflow로 묶을 수 있습니다. 새로 추가된 **Sandbox Agents**는 파일을 읽고, 명령을 실행하고, patch를 적용해야 하는 장기 작업형 agent에 특히 유용합니다.

### 기술 스택
주 언어는 **Python**이며 Python **3.10 이상**이 필요합니다. 패키지는 `openai-agents`로 설치하며, voice 기능은 `openai-agents[voice]`, Redis session은 `openai-agents[redis]` 옵션으로 확장합니다. 내부적으로 Pydantic, Requests, MCP Python SDK, Griffe를 활용하고, 선택적으로 websockets, SQLAlchemy, any-llm, LiteLLM을 지원합니다. 개발 도구로는 uv, ruff, mypy, Pyright, pytest, Coverage.py, MkDocs를 사용합니다.

### 주목 이유
이 레포지토리는 **26,676 stars**를 기록한 OpenAI 공식 Python agent framework입니다. OpenAI Responses API와 Chat Completions API뿐 아니라 **100개 이상 LLM**을 지원하는 provider-agnostic 구조가 강점입니다. 최근 README에서 강조된 **Sandbox Agents 0.14.0**은 실제 파일시스템과 명령 실행을 다루는 agent 수요와 맞물려 주목도가 높습니다.

### 실용성 평가
문서, 예제, tracing, guardrails, session 관리가 갖춰져 있어 즉시 실험 가능한 성숙한 SDK입니다. 다만 실제 운영에서는 tool 권한, sandbox 격리, human approval, 비용 추적을 신중히 설계해야 합니다. OpenAI 생태계와 agent workflow를 빠르게 구축하려는 Python 팀에게 실용성이 높습니다.

---

## 3. [go-kratos/kratos](https://github.com/go-kratos/kratos)

> Your ultimate Go microservices framework for the cloud-native era.

- **Stars**: 25,690
- **Language**: Go
- **Topics**: ai, architecture, cloud-native, framework, generate, go, golang, grpc, http, kratos, mcp, microservice, microservices, protobuf
- **License**: MIT

### 한줄 요약
Kratos는 cloud-native 시대의 Go 기반 microservices를 빠르게 설계·구현하기 위한 경량 프레임워크입니다.

### 주요 기능
- Protobuf 중심의 API-first 개발과 HTTP/gRPC 코드 생성 지원
- HTTP와 gRPC를 아우르는 통합 transport 계층 제공
- recovery, logging, validation, tracing, metrics, auth 등 composable middleware 지원
- registry, configuration, encoding 컴포넌트를 pluggable 구조로 교체 가능
- metadata, errors, validation, OpenAPI, code-generation workflow를 일관된 방식으로 제공

### 사용 시나리오
Kratos는 Go로 여러 microservice를 운영해야 하는 팀에 적합합니다. 예를 들어 신규 서비스 템플릿을 `kratos new helloworld`로 생성하고, Protobuf 정의를 기반으로 client/server 코드를 자동 생성해 HTTP API와 gRPC endpoint를 함께 제공할 수 있습니다. 서비스 디스커버리, 설정 관리, observability, 인증 middleware가 필요한 SaaS 백엔드나 내부 플랫폼 개발에도 잘 맞습니다.

### 기술 스택
주 언어는 Go이며 현재 25,690 stars를 보유하고 MIT license로 공개되어 있습니다. Go 1.25 이상, `protoc`, `protoc-gen-go`가 요구됩니다. 핵심 구조는 `github.com/go-kratos/kratos/v3` 모듈과 CLI 중심이며, `log/slog` 기반 logging, OpenTelemetry 확장, contrib 패키지를 통한 registry·config store·middleware·encoding 통합이 특징입니다.

### 주목 이유
Go microservices 생태계에서 Kratos는 go-kit, go-micro, go-zero 등 기존 프로젝트의 영향을 받아 실무형 구조를 제공하면서도 v3에서 core dependencies를 줄이고 implicit behavior를 explicit하게 바꾸는 방향으로 진화했습니다. 토픽에 `cloud-native`, `grpc`, `protobuf`, `mcp`, `ai`가 함께 붙어 있어 최근 AI 서비스 백엔드와 platform engineering 흐름에서도 재조명될 만합니다.

### 실용성 평가
문서, examples, project layout, Discord, Discussions가 갖춰져 있어 즉시 실험하기 좋고, `kratos run`으로 로컬 서비스를 빠르게 띄울 수 있습니다. 다만 production 서비스에서 v2에서 v3로 올리는 경우 migration guide 검토가 필수이며, Protobuf 기반 개발 방식과 코드 생성 workflow에 익숙하지 않은 팀은 초기 학습 비용이 있습니다.

---

## 4. [onnx/onnx](https://github.com/onnx/onnx)

> Open standard for machine learning interoperability

- **Stars**: 20,885
- **Language**: Python
- **Topics**: ai, artificial-intelligence, deep-learning, deep-neural-networks, dnn, keras, machine-learning, ml, neural-network, onnx, pytorch, scikit-learn, tensorflow
- **License**: Apache-2.0

### 한줄 요약
ONNX는 PyTorch, TensorFlow, scikit-learn 등 다양한 ML 프레임워크와 하드웨어 사이에서 모델을 교환·배포할 수 있게 해주는 AI 모델 표준 포맷입니다.

### 주요 기능
- 딥러닝과 전통적 ML 모델을 표현하는 open source format 제공
- 확장 가능한 computation graph model, built-in operators, standard data types 정의
- 추론 중심의 모델 교환과 scoring 워크플로 지원
- Shape and Type Inference, Opset Version Conversion 등 그래프 작업 유틸리티 제공
- PyPI 패키지, weekly package, Python 3.12+ abi3-compatible wheels 제공

### 사용 시나리오
연구 단계에서 PyTorch나 TensorFlow로 학습한 모델을 운영 환경의 다른 inference runtime, 최적화 도구, 또는 특정 하드웨어 가속 환경으로 옮겨야 할 때 유용합니다. 예를 들어 모델 개발팀은 익숙한 프레임워크에서 실험하고, 플랫폼팀은 ONNX 포맷을 기준으로 모델 검증·최적화·배포 파이프라인을 통일할 수 있습니다. 여러 팀이나 제품이 서로 다른 ML 스택을 쓰는 조직에서는 모델 전달 형식을 표준화하는 역할을 합니다.

### 기술 스택
주요 언어는 Python이며, PyPI에서 `pip install onnx` 또는 `pip install onnx[reference]`로 설치할 수 있습니다. 내부적으로 ONNX IR, operators spec, versioning 원칙을 기반으로 동작하며, 테스트는 `pytest`를 사용합니다. 프로젝트는 Apache-2.0 라이선스이고, CI, CII Best Practices, OpenSSF Scorecard, SLSA 2, REUSE compliant, Ruff, reproducible builds Linux 지원 등 공급망 신뢰성과 개발 품질 관련 장치도 갖추고 있습니다.

### 주목 이유
ONNX는 이미 Stars 20,885개를 보유한 성숙한 표준 프로젝트이며, AI 모델이 특정 프레임워크에 묶이지 않도록 하는 interoperability 문제가 계속 중요해지면서 가치가 커지고 있습니다. 최근 AI 서비스는 연구, 서빙, 엣지 배포, 하드웨어 최적화가 빠르게 분화되고 있어, 모델 포맷 표준화와 runtime 간 이동성은 실무적으로 더 큰 관심을 받는 영역입니다. PyTorch, TensorFlow, Keras, scikit-learn 관련 토픽을 모두 포괄한다는 점도 생태계 중심 프로젝트라는 신호입니다.

### 실용성 평가
즉시 사용 가능한 수준의 성숙한 프로젝트입니다. 공식 문서, 튜토리얼, pre-trained ONNX models, operator 문서, Python API 개요가 잘 정리되어 있고, 정기적인 roadmap process와 SIG/Working Groups 기반의 open governance도 운영됩니다. 다만 ONNX는 단순 라이브러리라기보다 표준과 생태계에 가까우므로, 실제 도입 시에는 사용하는 framework의 exporter 품질, 대상 runtime의 operator 지원 범위, opset version 호환성을 반드시 확인해야 합니다.

---

## 5. [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)

> Taste-Skill - gives your AI good taste. stops the AI from generating boring, generic slop 

- **Stars**: 21,241
- **Language**: Shell
- **Topics**: agent, ai, claude, claude-code, codex, coding, design, frontend, lowcode, nocode, skill, skills, vibecoding
- **License**: MIT

### 한줄 요약
Taste Skill은 Codex, Cursor, Claude Code 같은 AI coding agent가 평범하고 반복적인 UI 대신 더 세련된 frontend를 만들도록 돕는 portable Agent Skills 모음입니다.

### 주요 기능
- `design-taste-frontend` v2를 중심으로 layout, typography, motion, spacing 품질을 높이는 지침 제공
- Codex/GPT용 `gpt-taste`, 기존 프로젝트 개선용 `redesign-existing-projects`, image-to-code 워크플로 등 목적별 skill 제공
- `DESIGN_VARIANCE`, `MOTION_INTENSITY`, `VISUAL_DENSITY` 1~10 다이얼로 디자인 성향 조정
- `imagegen-frontend-web`, `imagegen-frontend-mobile`, `brandkit` 등 이미지 생성용 reference skill 포함
- `npx skills add`로 전체 또는 단일 skill 설치 지원

### 사용 시나리오
AI로 landing page, dashboard, mobile screen, brand kit, 기존 frontend redesign을 만들 때 유용합니다. 특히 “기능은 나오지만 UI가 밋밋한” 결과를 줄이고, reference image 생성 후 Codex/Cursor/Claude Code에 구현을 맡기는 image-first workflow에 적합합니다.

### 기술 스택
주 언어는 Shell로 표시되며, 핵심은 framework code가 아니라 `SKILL.md` 기반 instruction package입니다. React, Vue, Svelte 등 특정 frontend framework에 종속되지 않고, `npx skills add https://github.com/Leonxlnx/taste-skill` CLI 설치 방식을 사용합니다. 라이선스는 MIT입니다.

### 주목 이유
이 저장소는 21,241 stars를 기록하며 AI agent 기반 개발 흐름에서 커지는 “AI-generated slop” 문제를 직접 겨냥합니다. 최근 vibe coding, lowcode/nocode, Claude Code, Codex, Cursor 생태계가 확장되면서 단순 코드 생성보다 디자인 감각과 완성도 높은 UI를 강제하는 instruction layer가 주목받는 흐름과 맞닿아 있습니다.

### 실용성 평가
즉시 사용성은 높습니다. 설치 명령이 단순하고, 전체 skill 또는 `design-taste-frontend` 같은 단일 skill만 선택할 수 있습니다. 다만 기본 v2는 README에서 experimental로 명시되어 있어 결과 일관성이 중요한 팀은 v1 고정 설치도 고려해야 합니다. 실제 제품 UI 품질은 agent, prompt, reference image 품질에 크게 좌우됩니다.

---
