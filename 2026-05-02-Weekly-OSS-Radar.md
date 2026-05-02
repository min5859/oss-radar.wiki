# Weekly OSS Radar - 2026-05-02

> Auto-generated on 2026-05-02 09:03 KST

---

## 1. [open-webui/open-webui](https://github.com/open-webui/open-webui)

> User-friendly AI Interface (Supports Ollama, OpenAI API, ...)

- **Stars**: 135,121
- **Language**: Python
- **Topics**: ai, llm, llm-ui, llm-webui, llms, mcp, ollama, ollama-webui, open-webui, openai, openapi, rag, self-hosted, ui, webui
- **License**: NOASSERTION

### 한줄 요약
Ollama, OpenAI API 등 다양한 LLM 백엔드를 지원하는 자체 호스팅 가능한 오픈소스 AI 웹 인터페이스 플랫폼.

---

### 주요 기능
- **멀티 백엔드 통합**: Ollama, OpenAI API, LMStudio, GroqCloud, Mistral, OpenRouter 등 OpenAI 호환 API를 모두 단일 UI에서 연결 가능
- **로컬 RAG 파이프라인**: ChromaDB, PGVector, Qdrant, Milvus 등 9종의 벡터 DB 지원, 15개 이상의 웹 검색 프로바이더 연동으로 문서 기반 대화 구현
- **음성/영상 통화 및 멀티미디어**: Whisper, Azure, ElevenLabs 등 다양한 STT/TTS 엔진 내장, DALL-E·ComfyUI·AUTOMATIC1111 기반 이미지 생성·편집 지원
- **엔터프라이즈 인증 및 권한 관리**: LDAP/Active Directory, SCIM 2.0, SSO, RBAC, Okta·Azure AD·Google Workspace 연동
- **Pipelines 플러그인 프레임워크**: 순수 Python 함수만으로 LLM에 커스텀 로직 추가 가능 (Function Calling, Rate Limiting, 유해 메시지 필터링 등)

---

### 사용 시나리오
- **개인 개발자**: 로컬에서 Ollama로 llama3·mistral 등을 돌리면서 ChatGPT와 동일한 UX로 사용하고 싶을 때
- **팀/사내 AI 도입**: 사내 문서를 RAG로 인덱싱하고, LDAP 기반 사용자 관리와 RBAC으로 안전하게 LLM 서비스를 내부 배포할 때
- **AI 연구 환경**: 여러 모델을 동시에 비교하거나, Python 함수로 커스텀 툴을 붙여 실험 파이프라인을 구성할 때
- **오프라인 환경**: 인터넷이 차단된 폐쇄망에서도 `HF_HUB_OFFLINE=1` 설정 하나로 완전 오프라인 동작 가능

---

### 기술 스택
- **언어**: Python (백엔드), TypeScript/Svelte (프론트엔드 추정)
- **배포**: Docker, Kubernetes (kubectl/kustomize/helm), pip(`open-webui` 패키지), Python 3.11 필수
- **스토리지**: SQLite(기본), PostgreSQL, S3·Google Cloud Storage·Azure Blob Storage
- **관측성**: OpenTelemetry 내장, Redis 기반 세션 관리로 수평 확장(multi-worker/multi-node) 지원
- **아키텍처 특징**: PWA 지원, 완전 오프라인 동작, Pipelines로 사이드카 방식 로직 분리

---

### 주목 이유
GitHub Stars **135,121개**로 셀프호스팅 AI UI 분야에서 사실상 표준 위치를 차지하고 있다. 2025년 들어 로컬 LLM(특히 Ollama + llama3) 대중화 흐름과 함께 급성장했으며, MCP(Model Context Protocol) 토픽이 추가되며 Claude·Anthropic 생태계와의 연동 가능성도 커졌다. 엔터프라이즈 Plan 출시로 단순 개인 도구를 넘어 B2B 시장 공략까지 본격화하는 시점에 있다.

---

### 실용성 평가
**즉시 사용 가능** 수준의 성숙도를 갖추고 있다. `pip install open-webui && open-webui serve` 한 줄로 로컬 구동이 되며, Docker 이미지도 활발히 유지된다. 다만 라이선스가 `NOASSERTION`으로 표기되어 있어 상업적 배포 전 LICENSE 파일을 반드시 확인해야 한다(오픈소스 전환 이력이 있고 "Open WebUI" 브랜딩 보존 조항 존재). `:dev` 브랜치는 불안정할 수 있으므로 프로덕션은 `:main` 또는 버전 태그 이미지 사용을 권장한다.

---

## 2. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

> The agent that grows with you

- **Stars**: 128,253
- **Language**: Python
- **Topics**: ai, ai-agent, ai-agents, anthropic, chatgpt, claude, claude-code, clawdbot, codex, hermes, hermes-agent, llm, moltbot, nous-research, openai, openclaw
- **License**: MIT

### 한줄 요약
Hermes Agent는 경험으로부터 스스로 스킬을 만들고 개선하는 자기 학습형 AI 에이전트 프레임워크로, 어떤 LLM이든 연결해 사용할 수 있다.

---

### 주요 기능

- **폐쇄형 학습 루프**: 복잡한 작업 수행 후 자율적으로 스킬을 생성하고, 사용 중 스킬을 지속적으로 개선하며, FTS5 세션 검색과 LLM 요약을 통해 과거 대화를 회상
- **멀티 플랫폼 메시징 게이트웨이**: Telegram, Discord, Slack, WhatsApp, Signal에서 단일 게이트웨이 프로세스로 동작하며, 음성 메모 전사 및 플랫폼 간 대화 연속성 지원
- **완전한 LLM 독립성**: Nous Portal, OpenRouter(200+ 모델), OpenAI, Anthropic, Hugging Face 등 200개 이상의 모델을 `hermes model` 명령 하나로 전환 가능 — 코드 변경 없음
- **자동화 스케줄러**: 자연어로 정의한 cron 작업을 임의 플랫폼으로 전달하는 내장 스케줄러 (일간 리포트, 야간 백업 등)
- **서브에이전트 병렬 실행**: 독립된 서브에이전트를 스폰해 워크스트림을 병렬 처리하고, Python 스크립트에서 RPC로 툴을 호출해 컨텍스트 소비 없이 멀티스텝 파이프라인 처리

---

### 사용 시나리오

- **원격 개발 환경**: $5 VPS나 GPU 클러스터에 설치하고 Telegram에서 모바일로 작업 지시 — 노트북 없이 클라우드에서 장시간 코딩 작업 위임
- **반복 업무 자동화**: "매주 월요일 GitHub 이슈 요약 보내줘" 같은 자연어 지시로 cron 자동화 구성, 결과를 Discord나 Slack으로 수신
- **멀티 LLM 실험**: 동일 워크플로우에서 Claude, GPT-4o, Mistral, Nemotron을 모델 전환 명령 하나로 비교 테스트
- **RL 학습 데이터 수집**: Atropos RL 환경을 통한 배치 트라젝터리 생성 및 툴 콜링 모델 학습용 데이터 압축

---

### 기술 스택

- **언어**: Python 3.11, 패키지 관리는 `uv`
- **터미널 UI**: 멀티라인 편집, 슬래시 커맨드 자동완성, 스트리밍 툴 출력을 지원하는 풀 TUI
- **실행 백엔드**: Local, Docker, SSH, Daytona, Singularity, Modal 6종 — Daytona·Modal은 서버리스 퍼시스턴스로 유휴 시 비용 거의 없음
- **메모리 레이어**: Honcho dialectic 사용자 모델링 + agentskills.io 오픈 표준 호환 스킬 시스템
- **MCP 지원**: 표준 MCP 서버 연결로 툴 확장 가능
- **의존성**: `.[all]` 설치 시 atroposlib·tinker(RL 통합)까지 포함, `.[termux]` 별도 지원

---

### 주목 이유

128,253 star라는 폭발적인 수치는 "에이전트가 스스로 자신을 개선한다"는 컨셉이 시장의 급소를 찌른 결과다. Claude Code, Codex 등 코딩 에이전트가 주목받는 2025~2026년 흐름에서, Hermes는 특정 LLM 벤더에 종속되지 않는 범용 자기 개선 에이전트로 포지셔닝하며 차별화하고 있다. OpenClaw 마이그레이션 지원과 WeChat 브리지(HermesClaw) 등 커뮤니티 기여가 활발하고, Nous Research라는 오픈소스 LLM 연구 조직의 신뢰도가 더해졌다.

---

### 실용성 평가

**즉시 사용 가능성**: `curl` 한 줄 설치 후 `hermes`로 바로 시작 가능 — 진입 장벽이 매우 낮다.

**성숙도**: 문서화 수준(전용 docs 사이트, 섹션별 가이드)과 기능 범위를 보면 단순 프로토타입을 넘어 프로덕션 인접 수준에 도달해 있다. Android/Termux 지원까지 갖추고 있으나 Windows 네이티브는 미지원.

**주의점**: 스킬 자동 생성·개선 루프는 강력하지만, 에이전트가 스스로 코드를 작성하고 실행하는 특성상 샌드박스 설정과 명령 승인 정책을 반드시 검토해야 한다. 보안 가이드(`/docs/user-guide/security`)를 먼저 숙지한 후 원격 서버 배포를 권장한다.

---

## 3. [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw)

> Virtual whiteboard for sketching hand-drawn like diagrams

- **Stars**: 122,333
- **Language**: TypeScript
- **Topics**: canvas, collaboration, diagrams, drawing, hacktoberfest, productivity, whiteboard
- **License**: MIT

### 한줄 요약
손으로 그린 듯한 스타일의 무한 캔버스 기반 오픈소스 가상 화이트보드로, 실시간 협업과 종단간 암호화를 지원한다.

---

### 주요 기능
- **손그림 스타일 다이어그램**: 직사각형, 원, 다이아몬드, 화살표, 자유 드로잉 등 다양한 도구를 제공하며 의도적으로 "불완전한" 손그림 느낌을 구현
- **실시간 협업 + E2E 암호화**: 공유 링크 하나로 여러 명이 동시 편집 가능하며, 종단간 암호화로 서버에서도 내용을 볼 수 없음
- **PWA 오프라인 지원**: 브라우저에 로컬 자동저장되며 인터넷 없이도 동작, 설치형 앱처럼 사용 가능
- **npm 패키지로 임베드**: `@excalidraw/excalidraw`를 설치해 React 앱에 화이트보드 기능을 손쉽게 내장 가능
- **다양한 내보내기 포맷**: PNG, SVG, 클립보드 복사, `.excalidraw` JSON 포맷으로 저장·공유 지원

---

### 사용 시나리오
- 개발팀 아키텍처 다이어그램 초안 작성 시 형식에 구애받지 않고 빠르게 스케치할 때
- 원격 회의에서 공유 링크를 통해 여러 참가자가 동시에 화이트보드 작업할 때
- Obsidian, Notion, Replit 등 자사 제품에 드로잉 기능을 npm 패키지로 통합할 때
- UI/UX 와이어프레임을 손그림처럼 표현해 "이건 아직 완성된 게 아닙니다"라는 맥락을 전달할 때

---

### 기술 스택
- **언어**: TypeScript (프론트엔드 전용)
- **렌더링**: HTML5 Canvas API 기반 무한 캔버스
- **의존성**: React, React-DOM (피어 디펜던시)
- **배포**: Vercel 호스팅, Sentry 에러 모니터링, Crowdin 현지화(i18n)
- **아키텍처**: 로컬 퍼스트(브라우저 스토리지 우선) + 선택적 서버 동기화, npm 패키지와 앱이 같은 모노레포에서 관리

---

### 주목 이유
GitHub Stars **122,333개**로 화이트보드/다이어그램 도구 카테고리에서 최상위권을 유지하고 있다. Google Cloud 아키텍처 치트시트, Meta, CodeSandbox, Replit, Notion, HackerRank 등 빅테크 및 주요 개발 도구들이 공식 통합해 사용하는 점이 신뢰도를 높인다. AI 코딩 어시스턴트 붐과 함께 시스템 설계 시각화 수요가 급증하면서, "빠르고 가벼운 다이어그램 도구"로 재조명받고 있다. Hacktoberfest 참여 프로젝트로 커뮤니티 기여도 활발하다.

---

### 실용성 평가
- **즉시 사용 가능**: excalidraw.com에서 설치 없이 바로 사용 가능, 매우 낮은 진입 장벽
- **성숙도**: MIT 라이선스, 안정적인 npm 패키지(`@excalidraw/excalidraw`), 활발한 메인테이너 유지로 프로덕션 수준
- **주의점**: 고급 다이어그램(Mermaid, UML 자동 레이아웃 등)은 지원하지 않아 정형화된 문서용 도구로는 부적합. 협업 기능은 자체 호스팅 시 별도 백엔드 구성이 필요하며, Excalidraw+ 유료 플랜에서 더 완전한 팀 기능을 제공한다.

---

## 4. [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)

> The most powerful and modular diffusion model GUI, api and backend with a graph/nodes interface.

- **Stars**: 110,965
- **Language**: Python
- **Topics**: ai, comfy, comfyui, python, pytorch, stable-diffusion
- **License**: GPL-3.0

### 한줄 요약
코드 없이 노드/그래프 방식으로 Stable Diffusion 기반 AI 이미지·영상·오디오 생성 파이프라인을 설계·실행할 수 있는 가장 강력한 오픈소스 diffusion 모델 GUI.

---

### 주요 기능
- **노드 기반 워크플로우 편집기**: 드래그앤드롭으로 복잡한 AI 생성 파이프라인을 시각적으로 구성 (코딩 불필요)
- **광범위한 모델 지원**: SD1.x~SDXL, Flux, HunyuanDiT, Wan 2.2 등 이미지 모델부터 Hunyuan Video, LTX-Video 등 영상 모델, Stable Audio 등 오디오 모델, Hunyuan3D 2.0 3D 모델까지 포괄
- **스마트 메모리 관리**: VRAM 1GB에서도 대형 모델 실행 가능한 자동 오프로딩, 변경된 노드만 재실행하는 증분 실행 최적화
- **완전 오프라인 동작**: 핵심 기능은 외부 다운로드 없이 로컬에서 완전 독립 실행
- **API 서버 내장**: GUI 없이 REST API로 워크플로우 실행 가능, 자동화 파이프라인 구성 지원

---

### 사용 시나리오
- AI 아트 창작자가 ControlNet + LoRA + Upscale을 조합한 고품질 이미지 생성 파이프라인을 반복 실험할 때
- 개발자가 ComfyUI를 백엔드 API 서버로 활용해 이미지 생성 기능을 자체 서비스에 통합할 때
- 영상 제작자가 Wan 2.2, Hunyuan Video 등 최신 오픈소스 비디오 모델을 즉시 로컬에서 테스트할 때
- 연구자가 복잡한 멀티스텝 diffusion 실험 워크플로우를 JSON으로 저장·공유·재현할 때

---

### 기술 스택
- **언어**: Python (PyTorch 기반), 프론트엔드는 TypeScript/Vue (별도 레포지토리 [ComfyUI_frontend](https://github.com/Comfy-Org/ComfyUI_frontend))
- **하드웨어 지원**: NVIDIA (CUDA), AMD (ROCm), Intel Arc (XPU), Apple Silicon (MPS), Ascend NPU, Cambricon MLU, CPU 모드
- **아키텍처**: 비동기 큐 시스템 + 증분 실행 엔진 + 플러그인 확장(Custom Nodes) 구조
- **배포 형태**: Windows 포터블 패키지, Desktop 앱(Windows/macOS), 수동 설치, comfy-cli, Comfy Cloud

---

### 주목 이유
GitHub Stars **110,965개**로 AI 이미지 생성 도구 중 최상위권. 2024년 Flux, 2025년 Wan 2.2·Hunyuan Video 1.5·Flux Kontext 등 최신 오픈소스 모델이 출시될 때마다 ComfyUI가 가장 빠르게 공식 지원을 추가하면서 오픈소스 AI 생성 생태계의 사실상 표준 인터페이스로 자리잡았다. 최근 Flux Kontext(이미지 편집 모델), Qwen Image, HiDream E1.1 등 2025년 최신 모델 지원이 잇달아 추가되며 활발한 업데이트가 지속 중이다.

---

### 실용성 평가
**성숙도**: 매우 높음. GPL-3.0 라이선스, 주 1회 안정 릴리스 사이클, ComfyUI-Manager를 통한 커스텀 노드 생태계 완비.

**즉시 사용 가능 여부**: Windows 사용자는 포터블 패키지 다운로드 후 즉시 실행 가능. macOS는 Desktop 앱 제공. Linux는 수동 설치 필요.

**주의점**: VRAM 8GB 이상 권장(1GB에서도 동작하나 속도 느림). Python 3.13 권장이며 3.14는 일부 커스텀 노드 호환성 문제 발생 가능. GPL-3.0이므로 상업적 서비스 통합 시 라이선스 검토 필수.

---

## 5. [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

> An open-source AI agent that brings the power of Gemini directly into your terminal.

- **Stars**: 102,901
- **Language**: TypeScript
- **Topics**: ai, ai-agents, cli, gemini, gemini-api, mcp-client, mcp-server
- **License**: Apache-2.0

### 한줄 요약
Google이 공식 출시한 터미널 기반 AI 에이전트로, Gemini 모델의 강력한 기능을 커맨드라인에서 직접 사용할 수 있게 해주는 오픈소스 CLI 도구다.

---

### 주요 기능
- **코드 이해 및 생성**: 대규모 코드베이스 질의·수정, PDF/이미지에서 앱 생성, 자연어 기반 디버깅
- **무료 티어 제공**: Google 계정으로 로그인 시 분당 60회, 일 1,000회 요청 무료 사용
- **MCP(Model Context Protocol) 클라이언트/서버**: GitHub, Slack, 데이터베이스 등 외부 도구를 플러그인처럼 연결 가능
- **빌트인 도구 내장**: Google Search 그라운딩, 파일 시스템 조작, 셸 명령 실행, 웹 페치
- **GitHub Actions 연동**: PR 자동 리뷰, 이슈 분류, `@gemini-cli` 멘션으로 온디맨드 AI 보조

---

### 사용 시나리오
- 레포지토리를 클론한 후 `gemini` 실행 → "어제 들어온 변경사항 요약해줘" 와 같이 자연어로 코드 파악
- CI/CD 파이프라인 스크립트에서 `--output-format json` 플래그로 비대화형 자동화 워크플로우 구성
- MCP 서버를 추가해 Slack 채널에 커밋 요약 자동 전송, DB 쿼리 실행 등 팀 맞춤형 자동화
- 스케치나 PDF를 입력해 처음부터 앱 프로토타입을 생성하는 멀티모달 활용

---

### 기술 스택
- **언어**: TypeScript (Node.js 기반)
- **패키지 배포**: npm (`@google/gemini-cli`), Homebrew, MacPorts, Anaconda 지원
- **릴리즈 채널**: Nightly(매일) / Preview(매주 화요일) / Stable(매주 화요일 검증 후) 3단계 운영
- **컨텍스트 윈도우**: Gemini 3 모델 기준 1M 토큰
- **인증 방식**: Google OAuth, Gemini API Key, Vertex AI(엔터프라이즈) 세 가지
- **아키텍처 특징**: GEMINI.md 커스텀 컨텍스트 파일, 대화 체크포인팅, 토큰 캐싱 내장

---

### 주목 이유
출시 직후 GitHub Stars **102,901개**를 기록하며 폭발적 반응을 얻었다. Claude Code, Cursor 등 AI 코딩 도구가 시장을 장악하는 흐름 속에서, Google이 직접 터미널 에이전트 시장에 뛰어든 것이 핵심이다. 특히 개인 Google 계정만으로 무료 사용이 가능하고, 이미 검증된 Gemini 2.5 Flash/Pro 모델에 접근할 수 있다는 점이 개발자 커뮤니티의 관심을 집중시켰다. MCP 표준을 채택해 Claude Code와의 생태계 호환성도 확보했다.

---

### 실용성 평가
**즉시 사용 가능**하다. `npx @google/gemini-cli` 한 줄이면 설치 없이 바로 실행되며, OAuth 로그인으로 API 키 관리 부담도 없다. 다만 주의할 점은 세 가지다. 첫째, Nightly/Preview 채널은 검증되지 않은 버전이므로 프로덕션 자동화에는 Stable 채널만 사용할 것. 둘째, 무료 티어의 분당 60회 제한은 스크립트 자동화 시 금방 소진될 수 있다. 셋째, 셸 명령 실행 권한이 있으므로 신뢰 폴더(Trusted Folders) 설정과 샌드박싱 정책을 반드시 검토해야 한다. 전반적으로 성숙도는 높은 편이며, Apache 2.0 라이선스로 상업적 활용도 자유롭다.

---
