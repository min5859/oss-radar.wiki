# Weekly OSS Radar - 2026-08-19

> Auto-generated on 2026-08-19 05:02 KST

---

## 1. [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book)

> 《深入理解 AI Agent：设计原理与工程实践》（李博杰 著）开源主仓库：全书正文、编译版 PDF 与按章配套代码

- **Stars**: 39,044
- **Language**: Python
- **Topics**: agent, agent-memory, ai-agent, book, coding-agent, context-engineering, large-language-models, llm, mcp, multi-agent, multimodal, rag, reinforcement-learning
- **License**: Apache-2.0

### 한줄 요약

**Agent = LLM + 컨텍스트 + 도구**라는 관점에서 AI Agent의 설계 원리부터 생산 환경의 구현·평가·학습까지 다루는 오픈소스 교재 및 실습 저장소입니다.

### 주요 기능

- 총 10개 장과 103개 실험으로 컨텍스트 엔지니어링, 사용자 메모리, RAG, MCP, Coding Agent 등을 단계적으로 설명합니다.
- 멀티모달 상호작용, Computer Use, 로봇 제어, 모델 후처리 학습, Multi-Agent 협업까지 폭넓게 다룹니다.
- 본문과 SVG 도표, Python 예제 코드를 모두 공개하며 PDF·EPUB·온라인 문서를 제공합니다.
- 한국어를 포함한 14개 언어 번역과 본문 검색, 장별 접기, 실험 바로가기를 지원합니다.
- `uv.lock`과 장별 extra를 활용해 실험별 Python 환경을 재현할 수 있습니다.

### 사용 시나리오

AI Agent를 처음 배우는 개발자의 체계적인 입문 자료, RAG·MCP·Coding Agent의 구현 참고서, 사내 Agent 교육 과정의 실습 교재로 활용하기 좋습니다. 평가 벤치마크나 SFT·RL, Multi-Agent 시스템을 연구하는 팀은 관련 장과 외부 프로젝트의 고정 commit을 재현 출발점으로 사용할 수 있습니다.

### 기술 스택

주요 언어는 Python이며 **Python 3.11~3.13**을 지원합니다. 의존성은 `pyproject.toml`, `uv.lock`, 장별 extra로 관리하고 `pip` 설치도 제공합니다. 문서는 Markdown과 SVG로 작성되며 PDF 빌드에는 Pandoc, XeLaTeX, ElegantBook이 사용됩니다. 라이선스는 **Apache-2.0**입니다.

### 주목 이유

현재 **39,044 Stars**를 확보했고 GitHub의 **Trending Project of the Day**에 선정됐습니다. 단순한 Agent 프레임워크가 아니라 급부상한 context engineering, MCP, Computer Use, Agent 평가와 지속 진화를 하나의 학습 경로로 묶었다는 점이 돋보입니다. 최근 원고가 **1.4에서 2.0**으로 재편된 것도 최신 흐름을 빠르게 반영하려는 움직임입니다.

### 실용성 평가

본문과 기본 실험은 즉시 이용할 수 있고, 한국어 번역본도 있어 접근성이 높습니다. 다만 2.0 개편 중이라 기존 PDF와 저장소의 장 번호가 다를 수 있으며 번역본은 중국어 원문보다 늦게 갱신될 수 있습니다. 일부 실험은 API Key, CUDA, FFmpeg, 브라우저 또는 외부 저장소가 필요하고, 소스 설치만으로 재현이 보장되지는 않으므로 각 실험의 상태 문서와 고정 SHA를 확인해야 합니다.

---

## 2. [volcengine/OpenViking](https://github.com/volcengine/OpenViking)

> Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.

- **Stars**: 29,258
- **Language**: Python
- **Topics**: agent-memory, agent-plugins, agentic-rag, context-database, dsh-plugin, self-evolving
- **License**: AGPL-3.0

### 한줄 요약
OpenViking은 AI Agent의 기억·지식 RAG·Skills를 `viking://` 가상 파일시스템으로 통합하고, 필요한 맥락만 단계적으로 불러오는 오픈소스 Context Database입니다.

### 주요 기능
- 기억, 문서, 코드, Skills를 단일 URI 체계로 관리하며 `ls`, `tree`, `find`, `grep` 방식으로 탐색합니다.
- 데이터를 L0 요약, L1 개요, L2 원문으로 계층화해 작업에 필요한 깊이만 로드합니다.
- 상위 디렉터리부터 재귀적으로 검색해 개별 결과뿐 아니라 주변 맥락까지 함께 제공합니다.
- 검색 경로와 선택 과정을 기록해 잘못된 검색 결과의 원인을 추적할 수 있습니다.
- 세션 종료 후 사용자 선호와 Agent 경험을 비동기로 추출해 장기 기억으로 축적합니다.

### 사용 시나리오
Claude Code, Codex, Cursor, OpenClaw, LangChain·LangGraph 또는 MCP 기반 Agent에 장기 기억을 연결할 때 적합합니다. 사내 문서 RAG, 코드 저장소 탐색, 개인화된 업무 Agent, 반복 작업 경험을 학습하는 고객지원 Agent 등에 활용할 수 있습니다. 설치 없이 OpenViking Studio에서 먼저 시험해 볼 수도 있습니다.

### 기술 스택
주 언어는 Python이며 Python 3.10 이상을 요구합니다. 서버·CLI 구조로 제공되고 Docker 배포를 지원하며, OpenAI, Codex OAuth, Kimi, GLM, Volcengine, 로컬 Ollama와 연동됩니다. CLI 일부는 Rust crate로 제공됩니다. 메인 프로젝트는 AGPLv3, CLI와 예제는 Apache 2.0 라이선스입니다.

### 주목 이유
29,258 Stars를 확보했으며, 일반 Vector Store의 불투명한 검색을 관찰 가능한 파일 탐색 모델로 바꾼 점이 돋보입니다. 버전 0.3.22 기준 LoCoMo 정확도를 기존 24~57%에서 80~83%로 높였고, 입력 Token은 34.3~91.0%, 질의 지연은 58.45~66.10% 줄였다고 보고합니다. tau2-bench 성공률도 Retail에서 6.87%p, Airline에서 11.87%p 향상됐습니다.

### 실용성 평가
설치 마법사, 환경 진단, Docker, Agent별 통합 문서와 재현용 Benchmark가 있어 즉시 시험하기 좋습니다. 다만 프로젝트가 아직 초기 단계이고 OpenViking Helper도 Beta이므로 운영 전 성능·장애 복구·데이터 보안을 검증해야 합니다. 특히 네트워크 서비스로 배포하거나 수정판을 제공할 경우 AGPLv3의 소스 공개 의무를 사전에 확인해야 합니다.

---

## 3. [NawfalMotii79/PLFM_RADAR](https://github.com/NawfalMotii79/PLFM_RADAR)

> Open-source, low-cost 10.5 GHz PLFM phased array RADAR system

- **Stars**: 24,257
- **Language**: PLSQL
- **License**: NOASSERTION

### 한줄 요약
AERIS-10은 10.5GHz 대역에서 동작하며 최대 20km 탐지와 전자식 빔 조향을 지원하는 저비용 오픈소스 PLFM 위상배열 RADAR 플랫폼입니다.

### 주요 기능
- AERIS-10N은 8×16 패치 배열로 최대 3km, AERIS-10X는 32×16 슬롯 도파관 배열로 최대 20km를 지원합니다.
- 방위각·고각 ±45° 전자식 빔 조향과 스테퍼 모터 기반 360° 기계식 스캔을 결합합니다.
- XC7A50T FPGA에서 pulse compression, Doppler FFT, MTI, CFAR, I/Q 변환 및 CIC/FIR 필터링을 처리합니다.
- STM32F746xx가 전원 시퀀싱, RF 설정, GPS/IMU 보정, 열 관리와 모터 제어를 담당합니다.
- Python GUI를 통해 실시간 표적 표시, 지도 연동 및 RADAR 제어 기능을 제공합니다.

### 사용 시나리오
대학의 위상배열·신호처리 연구, 드론 탐지 기술 개발, SDR 및 RF 실험, beamforming·Doppler 처리 교육에 활용할 수 있습니다. 회로도, PCB, BOM, FPGA·MCU 펌웨어가 공개되어 자체 제작과 알고리즘 개조에도 적합합니다.

### 기술 스택
RF부는 ADAR1000 phase shifter 4개, ADTR1107 front end 16개, LTC5552 mixer와 ADF4382 synthesizer를 사용합니다. 연산부는 Xilinx Artix-7 XC7A50T FPGA와 STM32F746xx, 시각화 계층은 Python 3.8+ 및 PyQt6/Tk 기반입니다. GitHub의 대표 언어가 PLSQL로 표시되지만 실제 구성은 VHDL/Verilog, STM32 firmware, Python과 하드웨어 설계 파일 중심입니다.

### 주목 이유
24,257 stars를 확보해 고가·폐쇄형 장비가 주류인 RADAR 분야에서 보기 드문 대규모 관심을 받고 있습니다. 3km와 20km 두 모델, 제조 자료부터 GUI까지 공개한 수직 통합 구조가 오픈 하드웨어와 드론 탐지 수요에 맞물린 점이 성장 동력입니다.

### 실용성 평가
현재 상태는 Alpha이며 일부 기능은 Work in Progress이므로 완제품처럼 즉시 운용하기보다는 전문 연구·개발용 기반으로 보는 편이 적절합니다. Vivado 경험, 고주파 PCB 조립 역량과 안전 검증이 필요합니다. 소프트웨어는 MIT, 하드웨어는 CERN-OHL-P로 구분되므로 수정·상용화 시 각 라이선스 조건도 확인해야 합니다.

---

## 4. [jundot/omlx](https://github.com/jundot/omlx)

> LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar

- **Stars**: 19,336
- **Language**: Python
- **Topics**: apple-silicon, inference-server, llm, macos, mlx, openai-api
- **License**: Apache-2.0

### 한줄 요약
oMLX는 Apple Silicon Mac에서 여러 로컬 AI 모델을 효율적으로 실행하고 macOS 메뉴 막대에서 관리하는 OpenAI·Anthropic 호환 추론 서버입니다.

### 주요 기능
- `mlx-lm` 기반 continuous batching으로 기본 최대 8개의 동시 요청을 처리합니다.
- RAM의 Hot tier와 SSD의 Cold tier를 결합한 KV cache, prefix sharing, Copy-on-Write로 이전 문맥을 재사용합니다.
- LLM·VLM·OCR·Embedding·Reranker를 한 서버에서 제공하며 LRU 제거, 모델 고정, TTL을 지원합니다.
- `/v1/chat/completions`, `/v1/messages`, tool calling, structured output 등 OpenAI·Anthropic 호환 API를 제공합니다.
- 웹 Admin Dashboard와 native SwiftUI 메뉴 막대 앱에서 모델 다운로드, 채팅, 벤치마크, 상태 관리를 수행합니다.

### 사용 시나리오
Claude Code, Codex, OpenCode 같은 개발 도구를 클라우드 대신 로컬 모델에 연결하거나, 여러 MLX 모델을 필요할 때 자동 교체하는 개인용 AI 서버로 적합합니다. VLM 이미지 분석, OCR, 문서 embedding·reranking도 단일 엔드포인트에서 운영할 수 있습니다.

### 기술 스택
주 언어는 Python이며 FastAPI, MLX, `mlx-lm`, `mlx-vlm`, safetensors를 사용합니다. 서버는 EnginePool·Scheduler·계층형 Cache 구조이고, macOS 앱은 Swift/SwiftUI로 구현됐습니다. Apache-2.0 라이선스이며 macOS 15.0+, Apple Silicon M1~M4, Python 3.11~3.13이 필요합니다.

### 주목 이유
현재 19,336 Stars를 확보했으며, 로컬 LLM 수요에 OpenAI API 호환성과 Mac다운 관리 경험을 결합한 점이 돋보입니다. 특히 GLM-5.2의 native custom kernel은 M3 Ultra 기준 prefill을 약 29 tok/s에서 845 tok/s로 높여 약 30배 성능 차이를 보여줍니다. 실험적인 Multi-Mac 분산 추론까지 지원 범위를 넓힌 점도 주목할 만합니다.

### 실용성 평가
DMG나 Homebrew로 바로 설치할 수 있고 자동 업데이트, 장애 시 재시작, 메모리 상한, 완전한 offline Dashboard를 갖춰 개인·개발 환경에는 상당히 실용적입니다. 다만 Apple Silicon 전용이며 일부 모델의 최고 성능에는 full Xcode와 별도 custom kernel 빌드가 필요합니다. Multi-Mac 기능은 아직 실험 단계이므로 운영 환경에서는 충분한 검증이 필요합니다.

---

## 5. [genlayerlabs/genlayer-project-boilerplate](https://github.com/genlayerlabs/genlayer-project-boilerplate)

- **Stars**: 15,898
- **Language**: TypeScript
- **License**: MIT

### 한줄 요약
GenLayer의 web·LLM 연동형 intelligent contract를 축구 경기 예측 서비스로 구현하고, 테스트부터 배포·프론트엔드까지 제공하는 실전형 boilerplate입니다.

### 주요 기능
- BBC Sport에서 경기 결과를 가져오고 LLM으로 점수를 추출해 예측을 판정합니다.
- `direct_deploy`, web·LLM mocking을 활용해 Studio 없이 메모리 내 테스트를 실행합니다.
- GenLayer Studio의 실제 consensus를 검증하는 end-to-end integration tests를 제공합니다.
- GenVM linter로 금지된 import, 비결정적 호출, 잘못된 storage type 등 20개 이상의 규칙을 검사합니다.
- Next.js 15 기반 UI와 TypeScript 배포 스크립트, GitHub Actions CI를 포함합니다.

### 사용 시나리오
스포츠 예측, 외부 데이터 기반 보험·예측시장, AI 판정이 필요한 dApp의 출발점으로 적합합니다. 특히 Claude Code나 Cursor 같은 AI coding agent가 lint와 빠른 direct tests를 반복하며 intelligent contract를 개발하는 환경에 유용합니다.

### 기술 스택
주 언어는 TypeScript이며 contract는 Python 3.12 이상으로 작성됩니다. frontend는 Next.js 15, TanStack Query, Radix UI를 사용하고, 테스트는 pytest·gltest, 배포는 GenLayer CLI가 담당합니다. lint는 약 250ms, direct tests는 테스트당 수 ms, integration tests는 테스트당 수 분 수준입니다.

### 주목 이유
15,898 Stars를 확보한 프로젝트로, blockchain contract에 web access와 LLM 판단을 결합하는 흐름을 구체적인 예제로 보여줍니다. AI agent 친화적인 빠른 검증 루프와 consensus 기반 결과 검증을 함께 제공한다는 점이 최근 AI·Web3 개발 트렌드와 맞닿아 있습니다.

### 실용성 평가
MIT 라이선스이며 CI, lint, 단위·통합 테스트, 배포, UI까지 갖춰 학습과 prototype 제작에는 즉시 활용할 수 있습니다. 다만 production 적용 전에는 외부 사이트 변경, LLM 응답 안정성, consensus 비용과 지연을 별도로 검토해야 하며, integration tests와 배포에는 GenLayer Studio가 필요합니다.

---
