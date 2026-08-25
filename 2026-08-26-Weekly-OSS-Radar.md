# Weekly OSS Radar - 2026-08-26

> Auto-generated on 2026-08-26 05:02 KST

---

## 1. [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

> 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source.

- **Stars**: 134,143
- **Language**: Python
- **Topics**: agents, llms, python, rag
- **License**: Apache-2.0

### 한줄 요약

Claude, Gemini, GPT, DeepSeek, Llama 등 다양한 모델로 구현한 **100개 이상의 AI Agent·Agent Skills·RAG 애플리케이션 예제**를 모아 둔 실전형 오픈소스 저장소입니다.

### 주요 기능

- 여행·금융·의료·리서치·브라우저 자동화 등 폭넓은 AI Agent 템플릿 제공
- 단일 Agent부터 Multi-agent Team, Always-on Agent, Voice AI까지 다양한 구조 지원
- Basic RAG, Agentic RAG, Hybrid Search, Knowledge Graph RAG 등 검색 증강 생성 패턴 수록
- Claude Code, Codex, Cursor 등에 설치 가능한 Agent Skills와 보안·평가 CI 제공
- Memory, MCP, Generative UI, Fine-tuning 및 LLM 비용 최적화 예제 포함

### 사용 시나리오

AI Agent를 처음 학습하는 개발자는 단일 파일 예제로 빠르게 구조를 익힐 수 있습니다. 실무 개발자는 여행 플래너, 문서 질의, 시장 조사, 고객 지원, 데이터 분석 같은 템플릿을 복제해 PoC를 만들거나 서비스 초기 버전의 기반으로 활용할 수 있습니다. 예제에 따라 `pip install` 후 Streamlit으로 약 30초 내 실행하거나, `npx skills add`로 Agent Skill을 설치할 수 있습니다.

### 기술 스택

주 언어는 Python이며 Streamlit 기반 UI와 OpenAI Agents SDK, Google ADK, LangGraph, CrewAI, Pydantic AI, Qdrant 등 여러 생태계를 폭넓게 다룹니다. 모델은 Claude, Gemini, GPT, DeepSeek, Llama, Qwen 등을 지원하며, 단일 Agent·도구 호출·Memory·MCP·RAG·Multi-agent 오케스트레이션 구조를 예제별로 분리했습니다. 라이선스는 상업적 활용이 가능한 Apache-2.0입니다.

### 주목 이유

현재 **134,143 Stars**를 확보했고 Trendshift 일간 1위 배지가 표시될 만큼 관심이 큽니다. 단순 링크 모음이 아니라 100개 이상의 예제를 직접 구현하고 종단 간 테스트했다는 점이 강점입니다. 특히 Agent Skills, MCP, Always-on Agent, Generative UI처럼 최근 AI 개발 흐름을 빠르게 반영하며 새 템플릿도 매주 추가합니다.

### 실용성 평가

학습, 프로토타이핑, 기술 검증에는 즉시 활용하기 좋은 성숙한 예제 모음입니다. 다만 저장소 전체가 하나의 통합 프레임워크는 아니며 예제마다 API 키, 외부 서비스, 의존성과 품질 수준이 다릅니다. 운영 도입 전에는 보안, 비용, 오류 처리, 개인정보 보호와 모델 출력 검증을 별도로 보강해야 합니다.

---

## 2. [Zackriya-Solutions/meetily](https://github.com/Zackriya-Solutions/meetily)

> Privacy first, AI meeting assistant with 4x faster Parakeet/Whisper live transcription, speaker diarization, and Ollama summarization built on Rust. 100% local processing. no cloud required. Meetily (Meetly Ai - https://meetily.ai) is the #1 Self-hosted, Open-source Ai meeting note taker for macOS & Windows. Understand How to write meeting minutes

- **Stars**: 29,887
- **Language**: Rust
- **Topics**: ai, ai-meeting-assistant, llm, local-ai, mac, meeting-minutes, meeting-notes, offline-first, ollama, parakeet, privacy-focused, privacy-tools, rust, self-hosted, sortformer, speech-to-text, transcription, whisper, whisper-cpp, windows
- **License**: MIT

### 한줄 요약
Meetily는 회의 음성의 녹음·실시간 전사·AI 요약을 로컬 환경에서 처리하는 Rust 기반의 오픈소스 회의 도우미입니다.

### 주요 기능
- Whisper 또는 Parakeet 모델을 이용한 실시간 로컬 음성 전사
- Ollama를 비롯해 Claude, Groq, OpenRouter, OpenAI 및 사용자 지정 OpenAI 호환 엔드포인트 지원
- 기존 오디오 파일 가져오기와 다른 모델·언어를 사용한 재전사 기능(Beta)
- 마이크와 시스템 오디오 동시 녹음, 지능형 ducking 및 clipping 방지
- Apple Silicon의 Metal·CoreML, NVIDIA의 CUDA, AMD·Intel의 Vulkan 가속 지원

### 사용 시나리오
법률·의료·국방·기업 회의처럼 녹음과 대화 내용을 외부 클라우드로 전송하기 어려운 환경에 적합합니다. 인터넷 연결 없이 회의를 기록하고 회의록 초안을 만들거나, 사내 Ollama 및 자체 AI 인프라와 연결해 데이터 통제권을 유지할 수 있습니다.

### 기술 스택
백엔드는 Rust, 데스크톱 프레임워크는 Tauri, 프런트엔드는 Next.js로 구성된 단일 애플리케이션입니다. 음성 인식에는 Whisper.cpp 계열 코드와 Parakeet ONNX 모델 등을 활용하며, 빌드에는 Rust·Node.js·pnpm이 필요합니다. macOS와 Windows는 설치 파일을 제공하고 Linux는 소스 빌드를 지원합니다.

### 주목 이유
29,887개의 GitHub star를 확보했으며, 유료 클라우드 회의 도구의 개인정보·비용 문제에 대응하는 offline-first·self-hosted 대안이라는 점이 강점입니다. 100% 로컬 처리, 최대 4배 빠른 Parakeet/Whisper 전사를 내세우고 GPU 가속과 다양한 LLM 연동까지 제공해 local AI와 데이터 주권 흐름에 부합합니다.

### 실용성 평가
MIT License이며 Community Edition은 무료로 유지됩니다. macOS·Windows 사용자는 공개된 0.4.0 설치 파일로 비교적 즉시 사용할 수 있지만, Linux는 직접 빌드해야 합니다. 오디오 가져오기는 Beta이고, 화자 분리·고급 내보내기·맞춤 요약 등 일부 기능은 별도 코드베이스의 PRO에 포함되거나 출시 예정이므로 Community Edition에서 실제 제공되는 범위를 확인해야 합니다. 민감한 회의 녹음 전에는 지역별 동의·고지 의무도 검토할 필요가 있습니다.

---

## 3. [apache/maka](https://github.com/apache/maka)

> Apache Maka (Incubating) is a local-first AI agent workspace. Model messages, tool calls, tool results, permission decisions, and termination events are recorded as an append-only log.

- **Stars**: 3,268
- **Language**: TypeScript
- **Topics**: agent-runtime, ai, ai-agent, apache, cli, desktop, electron, event-sourcing, incubator, llm, local-first, maka, tool-use, typescript
- **License**: Apache-2.0

### 한줄 요약
Apache Maka는 AI 에이전트의 메시지·도구 호출·권한 결정·종료 상태를 로컬의 append-only log로 보존하며 Desktop, TUI/CLI, Eval을 하나의 Runtime Host로 통합한 local-first 작업 공간입니다.

### 주요 기능
- `Read`, `Write`, `Edit`, `Bash`, `Glob`, `Grep` 도구와 다중 모델 연결 및 streaming 출력을 지원합니다.
- sandbox 밖의 작업에 승인을 요구하고, 실행 중단·실패 분류·crash recovery·선택적 resume 기능을 제공합니다.
- 세션 검색·분기·재생성, Artifact 미리보기, 로컬 메모리와 선택적 web search를 지원합니다.
- task × repetition × subject 조합의 재현 가능한 다중 실험과 비용·시간·점수·실패 원인 측정을 제공합니다.
- 오래된 도구 출력을 다음 prompt에서 제외해도 원본 실행 기록은 삭제하지 않습니다.

### 사용 시나리오
개발자는 로컬 프로젝트를 분석하거나 코드를 수정하는 에이전트를 Desktop에서 대화형으로, `maka run`에서 자동화 작업으로 실행할 수 있습니다. 보안 승인이 필요한 shell·파일 작업을 통제하면서 장애 후 실행을 복구하거나, 여러 모델과 외부 에이전트를 동일한 조건으로 반복 평가할 때도 적합합니다.

### 기술 스택
주 언어는 TypeScript이며 Electron·React 기반 Desktop, TUI/CLI, SQLite 저장소로 구성됩니다. `core`, `storage`, `runtime`, `eval`, `cli`, `ui`의 npm workspace 구조를 사용하고, Runtime Event Log에서 Context·Session·UI projection을 만드는 event-sourcing 아키텍처를 채택했습니다. 실행에는 Node.js 22.19 이상, npm 11, Git, ripgrep이 필요하며 라이선스는 Apache-2.0입니다.

### 주목 이유
3,268 stars를 확보한 Apache Incubator 프로젝트로, 에이전트 실행의 추적 가능성과 local-first 데이터 소유권을 함께 다룬다는 점이 돋보입니다. 최근 AI coding agent 분야에서 권한 통제, 실행 복구, 비용 측정, 짧은 context와 원본 기록의 분리가 중요해진 흐름과 맞닿아 있습니다.

### 실용성 평가
소스에서 `npm ci && npm run dev`로 바로 시험할 수 있지만 아직 공식 Apache release는 없습니다. macOS Apple Silicon만 초기 지원하며 Windows는 unsigned preview, Intel Mac과 Linux는 미지원입니다. 데이터 형식과 CLI가 바뀔 수 있고 API key가 OS 계정만 읽을 수 있는 로컬 평문 파일에 저장되므로 운영 투입 전 보안 검토가 필요합니다. 현재는 성숙한 범용 제품보다는 개발·실험용에 적합합니다.

---

## 4. [asciimoo/hister](https://github.com/asciimoo/hister)

> Your own search engine

- **Stars**: 2,701
- **Language**: Go
- **Topics**: browser-history, go, golang, history, index, mcp, mcp-server, personal-search, personal-search-engine, privacy, search, search-engine, semantic-search, web
- **License**: AGPL-3.0

### 한줄 요약
Hister는 방문한 웹페이지와 로컬 파일의 본문을 직접 색인해 Web UI, 터미널, MCP 기반 AI assistant에서 검색할 수 있는 개인용 비공개 검색 엔진입니다.

### 주요 기능
- 제목과 URL뿐 아니라 웹페이지·파일의 전체 내용을 색인하는 full-text search
- Firefox·Chrome 확장 프로그램을 통한 신규 방문 페이지 자동 저장
- 필드 필터, 구문, wildcard, 부정 조건, alias, 우선순위를 지원하는 고급 질의
- 외부 embeddings endpoint를 활용한 선택적 semantic search
- Web UI, TUI, CLI, MCP client와 다중 사용자 데이터 분리 지원

### 사용 시나리오
과거에 읽었던 문서나 웹페이지를 내용 일부만으로 다시 찾거나, 기존 browser history를 가져와 개인 지식 검색기로 활용할 수 있습니다. 웹사이트 crawler와 로컬 파일 색인을 결합해 사내 문서 검색 서버를 만들거나, MCP로 연결한 AI assistant가 사용자의 자료를 탐색하도록 구성하는 용도에도 적합합니다.

### 기술 스택
핵심 서버는 Go로 작성되었으며 개발에는 Go 1.26, npm, CGO 의존성을 위한 C compiler가 필요합니다. Web UI는 Vite 기반이고, 개발 중에는 air가 Go backend를 자동 재빌드합니다. 단일 실행 파일 중심의 서버에 browser extension, Web UI, TUI·CLI 및 MCP 접점을 결합한 구조입니다.

### 주목 이유
현재 2,701 Stars를 확보했으며, 개인 데이터 주권과 local-first 도구에 대한 관심을 semantic search 및 MCP 생태계와 결합했다는 점이 돋보입니다. 단순 방문 기록 검색을 넘어 AI가 활용할 수 있는 개인 검색 기반을 제공해 privacy, personal-search, MCP 흐름과 잘 맞습니다.

### 실용성 평가
최신 release 바이너리를 내려받아 `hister listen`을 실행하면 별도 설정 없이 `127.0.0.1:4433`에서 사용할 수 있어 도입 장벽이 낮습니다. telemetry와 필수 cloud sync가 없어 로컬 사용에는 실용적이지만, 원격 embeddings를 활성화하면 문서 내용이 해당 endpoint로 전송될 수 있습니다. 다중 사용자 운영 시에는 접근 통제와 백업을 직접 관리해야 하며, AGPL-3.0 라이선스의 네트워크 배포 의무도 검토해야 합니다.

---

## 5. [marin-community/marin](https://github.com/marin-community/marin)

> Open-source framework for the research and development of foundation models.

- **Stars**: 2,056
- **Language**: Python
- **License**: Apache-2.0

### 한줄 요약

Marin은 데이터 준비부터 사전학습·후속학습·평가까지 foundation model 개발 전 과정을 재현 가능하게 공개하는 Python 기반 오픈소스 연구 프레임워크입니다.

### 주요 기능

- 데이터 큐레이션, 변환, 필터링, tokenization, pretraining, posttraining, evaluation을 하나의 파이프라인으로 구성합니다.
- 실험 단계를 의존성 그래프로 정의하고 Makefile처럼 위상 순서에 따라 실행합니다.
- 단일 CPU 실험부터 대규모 GPU 및 multislice TPU 환경까지 확장할 수 있습니다.
- 체크포인트뿐 아니라 학습 recipe, 데이터 혼합 파이프라인, 실패한 실험과 의사결정 과정까지 공개합니다.
- LLM 외에도 audio-text, DNA, protein model 연구에 라이브러리 형태로 활용할 수 있습니다.

### 사용 시나리오

연구자는 TinyStories 기반 초소형 모델로 실험 구조를 익힌 뒤 DCLM 1B급이나 대규모 MoE 학습으로 확장할 수 있습니다. 공개 데이터 혼합을 재현하거나 작은 모델의 결과로 대형 모델 성능을 예측하는 scaling law 연구, GPU·TPU 클러스터의 학습 효율 비교에도 적합합니다.

### 기술 스택

주 언어는 Python이며 Apache-2.0 라이선스로 배포됩니다. 예제에서는 `fray`의 자원 설정, `levanter`의 `AdamConfig`, Marin의 lazy execution과 `StepRunner`를 결합합니다. 데이터 tokenization과 모델 학습을 독립 단계로 선언하는 DAG형 아키텍처이며 Hugging Face, Weights & Biases, Google TPU Research Cloud와 연계됩니다.

### 주목 이유

현재 2,056 Stars를 확보했으며, 최근에는 총 5,000억 개 이상 파라미터와 `5e24 model-FLOPs` 규모의 frontier MoE 모델 개발에 집중하고 있습니다. Delphi는 `3e18`에서 `1e23 FLOPs`까지 확장되는 recipe와 체크포인트, plot-ready 데이터를 공개했습니다. 기존 Marin 8B가 자체 base-model benchmark에서 Llama 3.1 8B를 앞섰다는 결과도 관심을 끄는 요소입니다.

### 실용성 평가

문서, 설치 안내, 소형 학습 예제, 공개 체크포인트가 있어 연구용으로 바로 시험할 수 있습니다. 다만 대규모 실험은 막대한 GPU·TPU 자원과 분산학습 경험이 필요하며, 빠르게 변화하는 연구 코드의 특성상 운영 서비스용 안정성은 별도로 검증해야 합니다. 결과뿐 아니라 과정 전체를 공개한다는 점에서 재현 연구와 foundation model 개발팀에 특히 실용적입니다.

---
