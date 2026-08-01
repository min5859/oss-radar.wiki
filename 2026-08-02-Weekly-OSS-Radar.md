# Weekly OSS Radar - 2026-08-02

> Auto-generated on 2026-08-02 05:02 KST

---

## 1. [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire)

> AI 时代的伯克希尔：基于 Claude Code / Codex 的价值投资研究框架。巴菲特·芒格·段永平·李录四大师方法论 + 多Agent并行研究。| AI-era Berkshire: a value investing research framework built for Claude Code / Codex. 4 masters' methodologies + multi-agent adversarial analysis.

- **Stars**: 14,854
- **Language**: Python
- **Topics**: ai, ai-agent, anthropic, berkshire-hathaway, charlie-munger, china-stock, claude, claude-code, financial-analysis, fintech, fundamental-analysis, investment, investment-research, llm, mcp, portfolio-management, stock-analysis, stock-market, value-investing, warren-buffett
- **License**: MIT

### 한줄 요약
AI Berkshire는 Claude Code와 Codex에서 동작하는 가치투자 리서치용 Skill 프레임워크로, 버핏·멍거·단영평·리루의 방법론을 다중 Agent 분석 워크플로로 구조화한 프로젝트입니다.

### 주요 기능
- `/investment-research`, `/investment-team` 등 20개 Skill로 기업·산업·포트폴리오 분석 지원
- 4개 투자 대가 관점을 병렬 Agent로 실행해 상호 비판적 리서치 수행
- 재무 데이터 검증 도구로 시가총액, 밸류에이션, 다중 출처 비교를 `Decimal` 기반으로 계산
- 투자 결론을 “통과/조건부/회색지대”처럼 의사결정 가능한 형태로 강제
- Claude Code commands와 Codex skills를 모두 지원

### 사용 시나리오
상장사 심층 분석, 실적 발표 리뷰, 산업 내 투자 후보 압축, 보유 포트폴리오 점검, 주가 급등락 원인 파악에 적합합니다. 예를 들어 `/investment-team PDD 2025년보`처럼 호출하면 여러 Agent가 독립적으로 검색·분석한 뒤 종합 리포트를 생성하는 방식입니다.

### 기술 스택
주 언어는 Python이며, Claude Code와 Codex를 실행 환경으로 삼습니다. 저장소는 MIT 라이선스이고 GitHub stars는 14,854개입니다. 구조는 `skills/*.md`, `codex-skills/*/SKILL.md`, `tools/financial_rigor.py`, 설치 스크립트 중심이며, AI Agent 계층과 정밀 계산 도구 계층을 분리한 아키텍처가 특징입니다.

### 주목 이유
단순히 “AI에게 투자 분석을 묻는” 수준이 아니라, 투자 원칙·체크리스트·역발상 검증·데이터 검산을 하나의 반복 가능한 워크플로로 만든 점이 돋보입니다. README에 따르면 2024년 +69.29%, 2025년 +66.38% 실전 수익률을 제시하며, 주요 지수 대비 초과 성과를 프로젝트 신뢰 요소로 내세웁니다. AI Agent, 금융 분석, 개인 리서치 자동화가 맞물린 트렌드와도 잘 맞습니다.

### 실용성 평가
Claude Code나 Codex 사용자는 설치 스크립트로 바로 활용할 수 있어 진입 장벽은 낮은 편입니다. 다만 실제 투자 판단에 쓰려면 데이터 출처 검증, 모델 환각 통제, 최신 금융 데이터 확보가 필수입니다. 프레임워크 완성도는 높지만, README의 성과 수치는 미래 수익을 보장하지 않으며 투자 조언이 아닌 리서치 보조 도구로 보는 것이 적절합니다.

---

## 2. [public-api-lists/public-api-lists](https://github.com/public-api-lists/public-api-lists)

> A curated list of free public APIs — searchable, community-maintained, with a free JSON API.

- **Stars**: 15,276
- **Topics**: api, api-list, apis, awesome, awesome-list, beginner-friendly, collection, curated-list, developer-resources, developer-tools, free-api, hacktoberfest, json-api, list, open-data, open-source, public-api, public-apis, resource, rest-api
- **License**: MIT

### 한줄 요약
public-api-lists/public-api-lists는 48개 카테고리의 730개 이상 무료 Public API를 한곳에 정리하고, 웹 검색과 JSON API로도 제공하는 커뮤니티 기반 curated list입니다.

### 주요 기능
- 무료 Public API를 카테고리별로 정리
- 각 API의 인증 방식, HTTPS 지원, CORS 상태를 표 형태로 제공
- 웹사이트에서 Browse & Search 지원
- `all.json` 형태의 무료 JSON API 제공
- PR 검증 워크플로우와 Contributing Guide로 커뮤니티 기여 관리

### 사용 시나리오
사이드 프로젝트, 해커톤, 프로토타입, 교육용 예제, 내부 도구 개발에서 빠르게 외부 데이터를 붙이고 싶을 때 유용합니다. 예를 들어 날씨, 암호화폐, 공휴일, 책, 동물 이미지, 데이터 검증 API 등을 직접 검색하지 않고 한 목록에서 비교할 수 있습니다.

### 기술 스택
주요 산출물은 Markdown 기반 awesome-list이며, GitHub Pages 웹사이트와 정적 JSON API를 함께 제공합니다. 레포 자체 언어는 명시되지 않았지만, README 구조상 데이터는 표 형태로 관리되고 GitHub Actions의 `Validate PR` 워크플로우로 PR 품질을 검증합니다. 라이선스는 MIT입니다.

### 주목 이유
Public API 수요는 AI 앱, 자동화 도구, 노코드/로우코드, 개인 생산성 앱 확산과 함께 계속 커지고 있습니다. 이 레포는 15,276 stars를 보유하고 있고, `api`, `developer-tools`, `free-api`, `json-api`, `open-data`, `public-apis` 같은 실용적인 토픽을 폭넓게 커버합니다. 단순 링크 모음에 그치지 않고 730+ API, 48 categories, 검색 가능한 웹 UI, JSON API까지 제공한다는 점이 차별점입니다.

### 실용성 평가
즉시 활용성이 높습니다. 별도 설치 없이 GitHub README나 웹사이트에서 필요한 API를 찾을 수 있고, 자동화된 도구에서는 JSON API를 바로 소비할 수 있습니다. 다만 각 API의 실제 안정성, 요금 정책, rate limit, CORS 상태는 외부 서비스별로 달라질 수 있으므로 프로덕션 적용 전에는 개별 API 문서를 반드시 확인해야 합니다. 커뮤니티 유지형 목록인 만큼 최신성은 PR 검증과 기여 활동에 의존합니다.

---

## 3. [abus-aikorea/voice-pro](https://github.com/abus-aikorea/voice-pro)

> Gradio WebUI for creators and developers, featuring key TTS (Edge-TTS, kokoro) and zero-shot Voice Cloning (E2 & F5-TTS, CosyVoice), with Whisper audio processing, YouTube download, Demucs vocal isolation, and multilingual translation.

- **Stars**: 11,686
- **Language**: Python
- **Topics**: audiobook, faster-whisper, gradio, karaoke, podcasts, speech-recognition, speech-synthesis, speech-to-text, subtitles, text-to-speech, transcription, translator, tts, voice-cloning, voice-conversion, webui, whisper, whisperx, yt-dlp
- **License**: GPL-3.0

### 한줄 요약
Voice-Pro는 YouTube 영상 처리, 음성 분리, 음성 인식, 번역, TTS, zero-shot Voice Cloning을 하나의 Gradio WebUI로 묶은 Python 기반 AI 더빙 제작 도구입니다.

### 주요 기능
- **Whisper, Faster-Whisper, Whisper-Timestamped** 기반 음성 인식 및 자막 생성
- **Edge-TTS, kokoro, F5-TTS, E2-TTS, CosyVoice**를 통한 다국어 TTS와 zero-shot Voice Cloning
- **yt-dlp**로 YouTube 다운로드 및 오디오 추출, **Demucs**로 보컬 분리
- 100+ 언어 번역, 자막 파일 처리, 실시간 음성 인식·번역 지원
- Gradio 6 기반 WebUI에서 더빙, 자막, 번역, 음성 생성 워크플로 통합

### 사용 시나리오
크리에이터가 한국어 YouTube 영상을 영어 자막과 더빙으로 재가공하거나, 팟캐스트·강의·인터뷰 콘텐츠를 다국어로 변환할 때 유용합니다. 개발자나 연구자는 Whisper 계열 ASR, TTS, voice cloning 모델을 개별로 붙이지 않고 WebUI에서 빠르게 실험할 수 있습니다. 자막 번역, AI Karaoke, 보컬 분리, 다국어 내레이션 제작처럼 미디어 후처리 작업에도 적합합니다.

### 기술 스택
주 언어는 **Python**이며, WebUI는 **Gradio 6.20** 기반입니다. v4.0 기준 **Python 3.12**, **Torch 2.8.0+cu128**, **faster-whisper 1.2.1**, **openai-whisper 20250625**, **whisper-timestamped 1.15.9**, **F5-TTS 1.1.21**, **kokoro 0.9.4**, **edge-tts 7.x**를 사용합니다. 설치는 Miniconda/pip에서 **uv**와 `uv.lock` 기반으로 전환되어 재현성과 속도를 개선했습니다. NVIDIA GPU 권장, VRAM은 4GB 이상, 8GB 이상이 선호됩니다.

### 주목 이유
Stars **11,686**개 규모로 이미 상당한 관심을 받은 프로젝트이며, ASR·번역·TTS·voice cloning을 한 화면에서 연결한 실용적 조합이 강점입니다. 특히 RTX 50-series 지원, CUDA Toolkit·Visual Studio Build Tools 제거, portable ffmpeg 자동 다운로드 등 v4.0에서 설치 장벽을 낮춘 점이 눈에 띕니다. ElevenLabs 대안처럼 로컬 또는 반로컬 제작 파이프라인을 찾는 흐름과도 맞닿아 있습니다.

### 실용성 평가
Windows와 NVIDIA GPU 환경에서는 바로 써볼 만한 완성도가 있습니다. 다만 첫 실행 시 AI 모델 약 **10GB** 다운로드가 필요하고, Mac/Linux 동작은 README 내 설명이 일부 혼재되어 실제 검증이 필요합니다. 또한 개발자가 WeConnect 업무로 당분간 업데이트가 어렵다고 밝혔으므로 장기 유지보수 리스크가 있습니다. 라이선스도 레포 정보는 **GPL-3.0**, README 메타데이터는 **LGPL**로 보여 배포 전 확인이 필요합니다.

---

## 4. [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory)

> TencentDB Agent Memory is a team-level memory hub for AI Agents — turning conversations, docs, and code into four reusable memory assets (Chat Memory, Skill, LLM-Wiki, Code-Graph) that are governed, shared, and equipped across agents and frameworks.

- **Stars**: 10,202
- **Language**: TypeScript
- **Topics**: agent, ai-agent, embedding, llm, local-first, long-term-memory, memory, openclaw-plugin, vector-search
- **License**: NOASSERTION

### 한줄 요약
TencentDB Agent Memory는 AI Agent 팀이 대화, 문서, 코드, 작업 경험을 재사용 가능한 팀 메모리 자산으로 축적·공유·장착할 수 있게 해주는 TypeScript 기반 Memory Hub입니다.

### 주요 기능
- Chat Memory, Skill, LLM-Wiki, CodeGraph 네 가지 Memory Asset 생성 및 관리
- 대화 내용을 L0 Conversation → L1 Atom → L2 Scenario → L3 Persona로 계층화해 장기 기억 구성
- 문서와 코드베이스를 Wiki 및 CodeGraph로 인덱싱해 검색, 호출 관계, 영향 범위 분석 지원
- Agent별 Fixed Binding, ACL, private/team/restricted 권한 모델 제공
- OpenClaw, Hermes, SDK 연동 및 Claude Code 프록시 기반 사용 지원

### 사용 시나리오
여러 AI Agent를 역할별로 운영하는 팀에서 특히 유용합니다. 예를 들어 Scout는 시장조사 Wiki와 경쟁분석 Skill을, Builder는 제품 Wiki와 CodeGraph를, Reviewer는 릴리스 체크리스트와 장애 이력 메모리를 장착할 수 있습니다. 반복적으로 프로젝트 맥락을 설명하거나, 이전 대화·문서·코드를 매번 다시 읽히는 비용을 줄이는 데 적합합니다.

### 기술 스택
주 언어는 TypeScript이며, npm 패키지 `@tencentdb-agent-memory/memory-tencentdb`로 배포됩니다. Node.js `>=22.16`을 요구하고, `memory-core`, `memory-hub`, `proxy` 3개 서비스를 함께 실행하는 구조입니다. 검색은 BM25, vector retrieval, RRF를 조합하며, Agent는 `/v3/tools/list`, `/v3/tools/call` 방식으로 필요한 지식만 호출합니다.

### 주목 이유
현재 Stars는 10,202개로 높은 관심을 받고 있으며, Trendshift 배지도 포함되어 있습니다. AI Agent 활용이 단발성 채팅에서 장기 작업 자동화와 팀 단위 운영으로 이동하면서, “Agent memory”를 단순 RAG가 아니라 버전·소유권·권한·Agent loadout까지 포함한 운영 계층으로 다룬다는 점이 트렌드와 맞닿아 있습니다.

### 실용성 평가
설치는 `./start-all.sh`로 비교적 빠르게 시작할 수 있고, 로컬 패널은 `http://localhost:8125`에서 열립니다. PersonaMem benchmark에서 미사용 48% 대비 사용 시 76%, 상대 개선 +59%를 제시해 방향성은 설득력 있습니다. 다만 Team Memory Beta로 빠르게 변화 중이며, Wiki와 CodeGraph는 비동기 처리 시간이 필요합니다. private repository와 SSH credential 지원, 자동 memory routing은 아직 개선 중이므로 프로덕션 도입 전 권한 모델과 데이터 보안 검증이 필요합니다.

---

## 5. [microsoft/TRELLIS.2](https://github.com/microsoft/TRELLIS.2)

> Native and Compact Structured Latents for 3D Generation

- **Stars**: 9,872
- **Language**: Python
- **License**: MIT

### 한줄 요약
**microsoft/TRELLIS.2**는 단일 이미지에서 고해상도 PBR 3D 에셋을 생성하는 4B 파라미터급 image-to-3D 생성 모델입니다.

### 주요 기능
- **512³~1536³ 해상도 3D 생성** 지원: NVIDIA H100 기준 512³는 약 3초, 1024³는 약 17초, 1536³는 약 60초 소요
- **O-Voxel** 기반 표현으로 open surfaces, non-manifold geometry, 내부 폐쇄 구조 등 복잡한 topology 처리
- Base Color, Roughness, Metallic, Opacity를 포함한 **PBR material** 생성
- Textured Mesh ↔ O-Voxel 변환을 rendering-free, optimization-free 방식으로 처리
- Hugging Face의 **TRELLIS.2-4B** pretrained checkpoint와 web demo, training code 제공

### 사용 시나리오
게임, AR/VR, 시뮬레이션, 3D 콘텐츠 제작 파이프라인에서 이미지 한 장을 기반으로 빠르게 textured 3D asset을 만들 때 유용합니다. 예를 들어 콘셉트 이미지나 제품 이미지를 GLB로 변환해 Blender, Unity, Unreal Engine 같은 도구에서 후처리하거나, 기존 3D shape에 PBR texture를 입히는 워크플로에도 활용할 수 있습니다.

### 기술 스택
주 언어는 **Python**이며, PyTorch 2.6.0, CUDA 12.4, flash-attn, nvdiffrast, nvdiffrec, CuMesh, FlexGEMM, O-Voxel 등을 사용합니다. 구조적으로는 Sparse 3D VAE가 16× spatial downsampling으로 compact latent space를 만들고, vanilla DiT 기반 flow model이 shape와 material 생성을 담당합니다. 학습은 Objaverse-XL 기반 설정 예제가 제공됩니다.

### 주목 이유
3D 생성 분야에서 image-to-3D는 여전히 품질, 속도, topology 표현, material 완성도가 병목인데, TRELLIS.2는 **4B parameters**, **1536³ resolution**, **full PBR material**, **MIT License**, **training code 공개**를 함께 제공한다는 점이 큽니다. GitHub star도 **9,872개**로 높아 연구용 모델을 넘어 실제 제작 파이프라인 후보로 관심을 받을 만합니다.

### 실용성 평가
즉시 실험은 가능하지만 진입 장벽은 높은 편입니다. Linux 환경, Python 3.8+, CUDA Toolkit, 최소 **24GB NVIDIA GPU**가 필요하며 A100/H100에서 검증되었습니다. 결과물은 `sample.glb`와 `sample.mp4`로 내보낼 수 있어 실사용 연결성은 좋습니다. 다만 대형 모델과 다수의 CUDA 의존성 때문에 로컬 설치 난이도와 비용을 감안해야 하며, 투명도는 GLB export 후 3D 소프트웨어에서 alpha 연결을 수동 설정해야 합니다.

---
