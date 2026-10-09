# Weekly OSS Radar - 2026-10-10

> Auto-generated on 2026-10-10 05:02 KST

---

## 1. [BerriAI/litellm](https://github.com/BerriAI/litellm)

> The fastest, litest AI Gateway. Rust core with Python SDK. Call 100+ LLM APIs in OpenAI (or native) format with cost tracking, guardrails, load balancing, and logging [Bedrock, Azure, OpenAI, Anthropic, OpenAI, VertexAI, vLLM, Nvidia NIM]

- **Stars**: 60,582
- **Language**: Python
- **Topics**: ai-gateway, anthropic, azure-openai, bedrock, gateway, langchain, litellm, llm, llm-gateway, llmops, mcp-gateway, openai, openai-proxy, rust, rust-ai, vertex-ai
- **License**: NOASSERTION

### 한줄 요약
LiteLLM은 OpenAI 형식 하나로 100개 이상의 LLM 제공자(OpenAI, Anthropic, Bedrock, Azure, Vertex AI, vLLM 등)를 호출할 수 있게 해 주는 오픈소스 AI Gateway입니다. Python SDK와 프록시 서버 두 가지 형태로 쓸 수 있습니다.

### 주요 기능
- **통합 API**: `/chat/completions`, `/responses`, `/embeddings`, `/images`, `/audio`, `/batches`, `/rerank`, `/messages` 등을 하나의 인터페이스로 제공합니다.
- **게이트웨이 운영 기능**: 가상 키(virtual key), 프로젝트·사용자별 비용 추적, 가드레일, 로드 밸런싱, 로깅, 관리자 대시보드를 지원합니다.
- **Router**: 여러 배포(예: Azure/OpenAI) 사이에서 재시도와 fallback을 처리합니다.
- **MCP·A2A 게이트웨이**: MCP 서버와 A2A 에이전트(LangGraph, Bedrock AgentCore 등)를 게이트웨이로 연결합니다.
- **에이전트 하네스**: `litellm.agent`로 Claude Code, Codex, OpenCode, Deep Agents를 임의의 모델에서 실행할 수 있습니다.

### 사용 시나리오
- ML 플랫폼 팀이 사내 공용 LLM 게이트웨이를 만들어 팀별 예산과 접근 권한을 관리하는 경우
- 코드 수정 없이 모델 제공자를 교체하거나, 장애 시 다른 제공자로 fallback하는 경우
- Cursor IDE 등 MCP 클라이언트에서 중앙 MCP 도구를 공유하는 경우
- AWS(ECS Fargate)나 GCP(Cloud Run)에 Terraform으로 운영 환경을 구성하는 경우

### 기술 스택
- 언어는 Python이고, 설명에 따르면 Rust 코어를 포함합니다.
- 프록시는 Postgres(Prisma 마이그레이션)와 Redis를 사용하고, UI 대시보드는 npm 기반입니다.
- Docker, Helm 차트, Terraform 모듈(AWS/GCP)로 배포하며, 이미지는 cosign으로 서명합니다.
- 코드 품질 도구로 Ruff와 basedpyright를 씁니다.
- `litellm-core`라는 경량 SDK 배포판도 있습니다.

### 주목 이유
- Star가 약 60,582개로, LLM 게이트웨이 분야의 사실상 표준으로 자리 잡았습니다.
- README에 Stripe, Google ADK, OpenHands, Netflix, OpenAI Agents SDK 등이 채택 사례로 나옵니다.
- 이번에는 Rust 코어 도입으로 경량·고속을 내세우고, 8ms P95 지연(1k RPS)을 제시합니다.
- 에이전트 시대의 흐름에 맞춰 MCP 게이트웨이, A2A, 코딩 에이전트 하네스를 지원합니다.

### 실용성 평가
- `pip`(`uv add litellm`)이나 `litellm --model gpt-4o` 한 줄로 바로 시작할 수 있고, 성숙도가 높아 프로덕션 도입 사례도 많습니다.
- 안정 버전은 `-stable` 태그 이미지를 쓰는 것이 좋습니다. 이 이미지는 12시간 부하 테스트를 거칩니다.
- 라이선스가 NOASSERTION이고, SSO 같은 일부 기능은 Commercial License(Enterprise) 대상입니다. 도입 전에 라이선스를 확인해야 합니다.
- `litellm`과 `litellm-core`는 한 환경에 함께 설치할 수 없습니다.
- 운영 환경에서는 Postgres/Redis 구성과 마스터 키 관리에 주의해야 합니다.

---

## 2. [Robbyant/lingbot-map](https://github.com/Robbyant/lingbot-map)

> [ECCV 2026 Best Paper Award Candidate] LingBot-Map: Geometric Context Transformer for Streaming 3D Reconstruction

- **Stars**: 17,637
- **Language**: Python
- **License**: Apache-2.0

### 한줄 요약
Robbyant/lingbot-map은 Geometric Context Transformer를 기반으로, 영상이나 이미지 스트림에서 카메라 포즈와 3D 포인트 클라우드를 실시간에 가깝게 복원하는 feed-forward 스트리밍 3D 재구성 모델입니다. ECCV 2026 Best Paper Award 후보이고 라이선스는 Apache-2.0입니다.

### 주요 기능
- **Geometric Context Transformer**: anchor context, pose-reference window, trajectory memory를 하나의 스트리밍 구조에 통합해 좌표 기준 설정, 조밀한 기하 정보 활용, 장거리 drift 보정을 처리합니다.
- **고효율 스트리밍 추론**: FlashInfer의 paged KV cache attention을 사용합니다. 518×378 해상도에서 약 20 FPS로 동작하고, 10,000프레임 이상의 긴 시퀀스도 안정적으로 처리합니다.
- **긴 시퀀스 대응**: windowed 모드와 `--keyframe_interval`을 지원합니다. 약 25,000프레임(13분) 실내 영상 예제도 제공합니다.
- **오프라인 렌더링**: `demo_render/batch_demo.py`로 point cloud flythrough MP4를 생성합니다. YAML로 follow, birdeye 등의 카메라 경로를 설정합니다.
- **인터랙티브 시각화·평가**: viser 뷰어, sky masking을 지원하고, KITTI·Oxford Spires 등 평가 벤치마크 스크립트도 공개되어 있습니다.

### 사용 시나리오
- 로봇이나 자율주행 차량의 주행 영상에서 실시간 맵핑과 위치 추정을 할 때
- 실내외 워크스루 영상, 드론 항공 영상을 3D 장면으로 복원할 때
- LingBot-World 같은 world model이 생성한 영상을 3D로 복원할 때
- SLAM, 3D 비전 연구에서 baseline이나 벤치마크 비교용으로 쓸 때

### 기술 스택
- Python 3.10, PyTorch 2.8.0(CUDA 12.8), FlashInfer(미설치 시 SDPA 폴백)
- VGGT, DINOv2를 기반으로 합니다.
- 렌더링에는 Open3D, NVIDIA Kaolin, ffmpeg, onnxruntime을 쓰고, 직접 빌드하는 CUDA 확장(`voxel_morton_ext`, `frustum_cull_ext`)도 필요합니다.
- 모델 가중치는 HuggingFace와 ModelScope에서 받습니다.
- 학습 시 video RoPE를 320 view로 학습했기 때문에, 그보다 긴 시퀀스에서는 keyframe 전략이나 windowed 모드가 필요합니다.

### 주목 이유
Star가 17,637개로 단기간에 크게 늘었습니다. 요즘 3D 비전 분야는 VGGT 계열의 feed-forward 3D foundation model로 흐르고 있습니다. 이 프로젝트는 그 흐름을 스트리밍과 장시퀀스로 확장했고, 반복 최적화 기반 방식보다 성능이 높다고 주장합니다. ECCV 2026 Best Paper 후보라는 점, FlashInfer 버그 수정과 `--compile` 가속 같은 활발한 업데이트, 풍부한 데모 영상과 벤치마크 공개도 관심을 끈 요인입니다.

### 실용성 평가
- **즉시 사용성**: `pip install -e .`와 체크포인트 다운로드 후 `demo.py` 한 줄로 실행할 수 있어 시작이 쉽습니다.
- **요구사항**: CUDA GPU가 필수입니다. 오프라인 렌더링은 Kaolin과 CUDA 확장 빌드가 필요해 환경 설정이 까다롭습니다. 저VRAM 환경은 커뮤니티 포크(RTX 4060 8GB)를 참고해야 합니다.
- **주의점**: 상태 리셋을 하지 않는 기본 설정에서는 매우 긴 시퀀스에서 pose collapse가 생길 수 있어 `--mode windowed` 튜닝이 필요합니다. 더 강력한 장시퀀스 모델은 "coming soon" 단계입니다. 연구용 프로토타입으로는 성숙도가 높지만, 상용 프로덕션에 쓰려면 추가 검증이 필요합니다.

---

## 3. [Anil-matcha/open-spaces](https://github.com/Anil-matcha/open-spaces)

> Free, open-source alternative to ChatGPT Spaces: a self-hostable AI workspace for shared pages and conversations.

- **Stars**: 3,393
- **Language**: JavaScript
- **Topics**: ai-assistant, ai-chat, ai-workspace, artificial-intelligence, chatgpt-spaces-alternative, collaboration, document-editor, fastapi, knowledge-base, knowledge-management, nextjs, open-source, postgresql, productivity, self-hosted, self-hosting, supabase, team-collaboration, tiptap, workspace
- **License**: MIT

### 한줄 요약
Anil-matcha/open-spaces(OpenSpaces)는 ChatGPT Spaces의 대안을 목표로 하는 MIT 라이선스의 셀프호스팅 AI 워크스페이스로, 공유 페이지, 대화, AI 도구를 한곳에 모았습니다.

### 주요 기능
- Space, 페이지, 메시지를 만들고 관리합니다.
- TipTap 기반 리치 텍스트 에디터를 제공합니다. Markdown 모드, 슬래시 명령, 자동 저장, 인라인 AI 액션을 지원합니다.
- MuAPI 연동으로 채팅과 이미지 생성을 지원합니다.
- 제공자 연동을 통해 미디어를 업로드할 수 있습니다.
- 회의록(meeting notes)과 Dot 에이전트 인터페이스는 초기 단계 프로토타입입니다.

### 사용 시나리오
- 팀이나 개인이 직접 운영하는 인프라에 AI 노트·지식 관리 워크스페이스를 구축하려는 경우
- ChatGPT Spaces 같은 UX를 코드 수준에서 커스터마이징하거나 실험하려는 경우
- Next.js와 FastAPI 기반 AI 협업 도구를 만들 때 참고용 베이스로 쓰는 경우

### 기술 스택
- 프론트엔드: JavaScript, Next.js, React, Tailwind CSS, TipTap
- 백엔드: Python 3.10 이상, FastAPI, SQLAlchemy
- DB: PostgreSQL 호환(Supabase 포함). 개발용 인메모리 폴백도 있습니다.
- AI 연동: MuAPI(`MUAPI_API_KEY` 필요)
- `client/`와 `server/`를 분리한 구조이고, API 문서는 `/docs`(포트 8000)에서 볼 수 있습니다.

### 주목 이유
ChatGPT Spaces류의 AI 협업 워크스페이스에 대한 무료·오픈소스 대안 수요가 커지고 있습니다. 셀프호스팅과 지식 관리 트렌드가 맞물리면서 3,393 stars를 모았습니다. 다만 README가 과거의 과장된 설명을 스스로 정정하고 있다는 점은 감안해야 합니다.

### 실용성 평가
- 성숙도는 낮습니다. 활발히 개발 중이고 일부 UI는 프로토타입이거나 시뮬레이션입니다.
- WebSocket은 실시간 공동 편집이 아니고, 에이전트 실행과 회의 전사도 미완성입니다.
- **가장 큰 주의점은 보안입니다.** 인증과 Space별 권한 검증이 API 전반에 일관되게 적용되지 않았습니다. 다중 사용자 서비스로 공개하거나 민감한 데이터에 쓰면 안 됩니다.
- 소프트웨어는 무료지만 호스팅, DB, MuAPI 사용 비용은 별도입니다. 모델 추론은 포함되어 있지 않습니다.
- 지금은 로컬 실험이나 학습용으로 적합하고, 운영 환경에는 아직 이릅니다.

---

## 4. [monid-ai/monid](https://github.com/monid-ai/monid)

> Monid - OpenRouter for agent tools. Join our community at https://discord.gg/rQzztcgJV8

- **Stars**: 3,237
- **Language**: TypeScript
- **Topics**: ai-agents, developer-tools
- **License**: MIT

### 한줄 요약
Monid는 하나의 base URL과 하나의 키로 72개 이상 provider의 2,000개 이상 에이전트 도구(웹 검색·스크래핑, 인물·기업 정보, 영상·이미지·음성 생성 등)를 호출하게 해 주는 "에이전트 도구용 OpenRouter"이며, 이 레포는 그 커넥터 계층(MIT, TypeScript, ★3,237)입니다.

### 주요 기능
- **선언형 커넥터**: `defineProvider`와 `defineEndpoint`만으로 API를 기술합니다. 별도 클라이언트나 어댑터 코드가 필요 없습니다.
- **호출당 과금 모델**: 호출당 정액, 결과당, 천 자나 영상 1초 같은 단위당 요금을 지원합니다. 원본 응답 envelope 기준으로 정산하며, 벤더 오류는 데이터로 처리해 0으로 정산합니다.
- **`discover` / `inspect` / `run` 3개 동사**: `discover`와 `inspect`는 무료이고 `run`만 과금됩니다. `discover`는 가격, 상태, p50/p95 지연 시간을 함께 보여 주며 호출 시점에 최적 엔드포인트를 고릅니다.
- **sealed unit 실행**: 함수를 content-hash로 참조해 컴파일합니다. 같은 아티팩트가 로컬, CI, 호스팅 플랫폼에서 동일하게 동작하고, 호스팅 환경에서는 credential이 엔진 프로세스에 노출되지 않습니다.
- **Apify 스캐폴딩**: `deno task apify:scaffold`로 actor 입력 스키마를 zod 코드로 자동 생성합니다.

### 사용 시나리오
- 에이전트가 작업 성격에 맞는 검색·데이터 API를 가격과 지연 시간 기준으로 동적으로 선택해야 할 때 씁니다.
- 자사 API를 에이전트 생태계에 노출하려는 벤더가 PR 하나로 커넥터를 추가할 때 씁니다.
- 코딩 에이전트에 `AGENT.md`와 API 문서를 주고 커넥터를 자동 작성하게 할 때 씁니다.

### 기술 스택
TypeScript와 Deno 2.x 기반이며 zod 스키마를 사용합니다. 구조는 `connectors/`, `engine/`, `shared/core`, `shared/compiler`, `shared/testing`으로 나뉩니다. 변경 이력과 설계 근거는 openspec으로 관리합니다. 테스트는 녹화한 fixture를 재생하는 방식이라 188개 replay 테스트가 네트워크 없이 돌아갑니다.

### 주목 이유
MCP와 에이전트 도구 호출이 확산되면서 "도구 라우팅·과금 게이트웨이"가 새 인프라 영역으로 떠오르고 있습니다. LLM 라우팅에서 OpenRouter가 한 역할을 도구 계층에 적용한 점, 그리고 에이전트가 직접 커넥터를 작성할 수 있게 한 설계가 관심을 끌며 단기간에 star 3천 개 이상을 모았습니다.

### 실용성 평가
커넥터를 로컬에서 자기 벤더 키로 실행하거나 테스트하는 것은 바로 가능하고, 문서와 레퍼런스(`connectors/exa/`)도 잘 갖춰져 있습니다. 다만 이 레포는 커넥터 계층일 뿐이고, 통합 키와 과금, 라우팅은 호스팅 플랫폼 monid.ai에 의존합니다. 플랫폼 종속성, 비용 구조, 2026년 기준으로 아직 젊은 프로젝트라는 성숙도를 도입 전에 확인해야 합니다. Deno 기반이라 Node 환경에서는 별도 도입 부담이 있습니다.

---

## 5. [jgravelle/jcodemunch-mcp](https://github.com/jgravelle/jcodemunch-mcp)

> Cut AI token costs 95%+ on code exploration. The leading MCP server for precise, symbol-level GitHub code retrieval via tree-sitter AST. Works with Claude Code, Cursor & any MCP client. 313B+ tokens saved.

- **Stars**: 2,746
- **Language**: Python
- **Topics**: ai-coding, ast, claude, claude-code, cline, code-intelligence, codex, context-window, copilot, cursor, developer-tools, gemini-cli, llm, mcp, mcp-server, model-context-protocol, opencode, token-optimization, tree-sitter, windsurf
- **License**: NOASSERTION

### 한줄 요약
jCodeMunch MCP는 tree-sitter AST로 코드를 심볼 단위로 색인해, AI 에이전트가 파일 전체 대신 필요한 함수·클래스만 정밀하게 가져오게 하는 Python 기반 MCP 서버입니다. Stars는 2,746개입니다.

### 주요 기능
- **심볼 단위 검색·조회**: `search_symbols`와 `get_symbol_source`로 함수 본문만 바이트 단위로 정확히 가져옵니다. 700줄 파일에서 한 함수만 읽으면 약 95%를 절감합니다.
- **구조적 질의**: `find_importers`, `get_blast_radius`, `get_call_hierarchy`, `find_dead_code` 등 grep으로는 답하기 어려운 질문에 답합니다.
- **변경 안전성 사전 점검**: `check_edit_safe`, `check_rename_safe`, `get_pr_risk_profile`, `plan_refactoring`을 제공합니다.
- **컨텍스트 자동 조립**: `assemble_task_context`가 작업 의도를 분류해 토큰 예산 안에서 필요한 도구를 순서대로 실행합니다.
- **신뢰성·보안**: 신뢰도 점수, 최신성 플래그, 비밀정보 자동 마스킹을 지원하고, 색인은 로컬(`~/.code-index/`)에 저장합니다.

### 사용 시나리오
대형 레포나 낯선 코드베이스에서 Claude Code, Cursor, Codex CLI 같은 에이전트가 코드를 탐색하고 수정할 때 유용합니다. 리팩터링 전 영향 범위 분석, 미사용 코드 탐지, PR 위험도 평가에도 쓸 수 있습니다. 모노레포도 지원합니다.

### 기술 스택
Python 기반이며 tree-sitter 파서(`tree-sitter-language-pack` <1.0.0)를 사용해 70개 이상의 언어를 지원합니다. 로컬 색인에는 심볼 메타데이터와 원본 내용을 함께 저장하고, 응답은 MUNCH 압축 포맷으로 중앙값 45.5%를 추가로 줄입니다. 전송 방식은 stdio, SSE, streamable-http를 지원하며 SCIP 가져오기와 선택적 시맨틱 검색도 있습니다. 최신 버전은 v1.108.338(2026-10-09)입니다.

### 주목 이유
AI 코딩 에이전트의 토큰 비용과 컨텍스트 낭비가 핵심 이슈로 떠오른 흐름에 맞는 프로젝트입니다. README에 따르면 grep 후 읽기 방식 대비 28.3x(96.5%) 토큰을 절감했고, 누적 838B+ 토큰 절감과 136,000+ 설치를 주장합니다. 거의 매일 릴리스가 이어지며 활발하게 개발되고 있습니다.

### 실용성 평가
`uv tool install jcodemunch-mcp` 후 `jcodemunch-mcp init`으로 바로 쓸 수 있고 성숙도도 높습니다. 다만 다음 점에 주의해야 합니다.
- 라이선스는 Dual-Use입니다. 비상업적 사용은 무료이지만 상업적 사용은 유료입니다(Builder $79부터).
- 익명 절감량 카운터가 기본으로 전송되므로 `share_savings: false`로 끌 수 있습니다.
- 파일 전체 맥락이 필요한 편집에서는 절감 효과가 거의 없습니다.
- 벤치마크 수치는 제작자가 직접 발표한 것입니다.
- 에이전트가 도구를 쓰도록 CLAUDE.md에 지침을 추가해야 합니다.

---
