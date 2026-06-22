# Weekly OSS Radar - 2026-06-23

> Auto-generated on 2026-06-23 05:02 KST

---

## 1. [Stirling-Tools/Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF)

> #1 PDF Application on GitHub that lets you edit PDFs on any device anywhere

- **Stars**: 82,753
- **Language**: TypeScript
- **Topics**: docker, hacktoberfest, java, pdf, pdf-converter, pdf-editor, pdf-manipulation, pdf-merger, pdf-ocr, pdf-tools, pdf-web-apps, pdfmerger, self-hosted
- **License**: NOASSERTION

### 한줄 요약
Stirling PDF는 문서를 외부 서비스로 전송하지 않고 편집·변환·서명·OCR·자동화할 수 있는 오픈코어 기반의 self-hosted PDF 플랫폼이다.

### 주요 기능
- 병합, 분할, 압축, 변환, 서명, 마스킹, OCR 등 50개 이상의 PDF 도구 제공
- Desktop client, browser UI, self-hosted server와 private API 지원
- UI에서 구성하는 no-code workflow와 대규모 PDF 처리를 위한 REST API 제공
- SSO, 감사 로그, on-prem 배포 등 기업용 기능 지원
- 40개 이상의 언어로 사용자 인터페이스 제공

### 사용 시나리오
민감한 계약서나 개인정보 문서를 외부 PDF 서비스에 업로드할 수 없는 개인·기업이 내부 서버에 배포해 활용하기 적합하다. 반복적인 문서 병합, OCR, 포맷 변환 작업은 workflow로 자동화할 수 있으며, 개발자는 REST API를 기존 업무 시스템에 연결해 수백만 건 규모의 PDF 처리 파이프라인을 구축할 수 있다.

### 기술 스택
주요 표기 언어는 TypeScript이며 Java 기반 처리 구성요소와 웹 UI를 결합한 서버형 아키텍처다. Docker 한 줄 명령으로 8080 포트에 실행할 수 있고 Desktop 및 Kubernetes 배포도 지원한다. 빌드·개발·테스트 명령은 Task로 통합되어 있으며, 대부분의 PDF 기능을 REST API로 노출한다.

### 주목 이유
82,753 Stars를 확보한 GitHub 대표 PDF 프로젝트로, 50개 이상의 도구를 하나의 제품에 통합했다. 데이터 주권과 self-hosted 소프트웨어 수요가 커지는 흐름에서 로컬 처리, 자동화, 다국어 UI, 기업용 배포를 동시에 제공한다는 점이 강점이다.

### 실용성 평가
Docker 환경이라면 즉시 시험할 수 있고 문서, API 명세, Discord 및 이슈 채널도 갖춰 실사용 성숙도가 높다. 다만 프로젝트가 완전한 단일 라이선스가 아닌 open-core 모델이며 저장소 메타데이터의 라이선스가 `NOASSERTION`으로 표시되므로, 기업 도입 전 LICENSE와 유료 기능 범위, SSO·감사 기능의 제공 조건을 반드시 확인해야 한다.

---

## 2. [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)

> Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 60-95% fewer tokens, same answers. Library, proxy, MCP server.

- **Stars**: 46,829
- **Language**: Python
- **Topics**: agent, ai, anthropic, claude-code, compression, context-engineering, context-window, cursor, fastapi, langchain, llm, mcp, openai, prompt-engineering, proxy, python, rag, token-optimization, tokens, typescript
- **License**: Apache-2.0

### 한줄 요약
Headroom은 AI 에이전트가 LLM에 전달하는 도구 출력·로그·파일·RAG 문맥을 로컬에서 압축해 비용과 컨텍스트 사용량을 줄이는 가역형 컨텍스트 압축 계층이다.

### 주요 기능
- Python·TypeScript 라이브러리, OpenAI 호환 Proxy, MCP server, CLI wrapper 형태로 제공한다.
- ContentRouter가 JSON·코드·일반 텍스트를 판별해 SmartCrusher, AST 기반 CodeCompressor, Kompress-v2-base 등 6개 알고리즘으로 처리한다.
- 입력 토큰을 60~95% 절감하며, CCR 캐시에 원문을 보관해 필요할 때 다시 조회할 수 있다.
- Claude Code, Codex, Cursor, Aider 등 여러 에이전트 간 메모리를 공유하고 중복 내용을 자동 제거한다.
- `headroom learn`으로 실패 세션을 분석해 `CLAUDE.md`나 `AGENTS.md`에 교정 규칙을 제안한다.

### 사용 시나리오
대규모 코드 검색 결과, 장애 로그, RAG 문서처럼 긴 자료를 AI 코딩 에이전트에 반복 전달할 때 유용하다. 기존 애플리케이션은 `compress(messages)`를 호출하거나, 코드 변경 없이 로컬 Proxy를 연결할 수 있다. 여러 에이전트가 같은 프로젝트 문맥을 공유하는 환경에도 적합하다.

### 기술 스택
주 언어는 Python이며 TypeScript SDK도 제공한다. FastAPI·ASGI 기반 Proxy, MCP, HuggingFace의 Kompress-v2-base, AST 분석, 로컬 캐시를 조합한 파이프라인 구조다. Python 3.10 이상을 요구하고 PyPI·npm·Docker로 배포되며 Apache-2.0 라이선스를 사용한다.

### 주목 이유
46,829 Stars를 확보한 가운데 LLM 비용과 컨텍스트 윈도우 관리가 에이전트 운영의 핵심 문제로 떠오른 흐름에 부합한다. 실제 워크로드에서 코드 검색과 SRE 장애 분석은 92%, GitHub 이슈 분류는 73%의 토큰 절감을 제시한다. GSM8K 정확도는 0.870으로 동일했고 TruthfulQA는 0.530에서 0.560으로 상승했다는 점도 관심을 끈다.

### 실용성 평가
설치와 Proxy 적용이 간단해 즉시 시험할 수 있고 CI·Codecov·벤치마크 및 다양한 연동 수단도 갖췄다. 다만 절감률은 입력 유형별로 47~92%까지 차이가 나므로 자체 데이터 검증이 필요하다. ML 기능은 HuggingFace 모델과 ONNX Runtime을 내려받으며, 기업망의 TLS 검사나 샌드박스 환경에서는 설치·로컬 프로세스 실행이 제약될 수 있다.

---

## 3. [jamiepine/voicebox](https://github.com/jamiepine/voicebox)

> The open-source AI voice studio. Clone, dictate, create.

- **Stars**: 32,091
- **Language**: TypeScript
- **Topics**: ai, cuda, mlx, qwen3-tts, qwen3-tts-ui, voice-ai, voice-clone, whisper
- **License**: MIT

### 한줄 요약
Voicebox는 음성 복제·합성·받아쓰기·AI 에이전트 음성 출력을 하나로 통합해 로컬에서 실행하는 오픈소스 AI 음성 스튜디오다.

### 주요 기능
- 수초 분량의 샘플로 음성을 복제하고, 7개 TTS 엔진을 이용해 최대 23개 언어의 음성을 생성한다.
- Whisper 기반 STT와 전역 단축키를 지원해 어느 앱에서든 음성을 텍스트로 입력한다.
- 최대 50,000자의 원고를 문장 단위로 자동 분할하고 crossfade로 연결해 장문 음성을 만든다.
- Stories 멀티트랙 편집기와 pitch shift, reverb, compressor 등 8가지 후처리 효과를 제공한다.
- REST API와 MCP 서버를 통해 Claude Code, Cursor, Cline 등의 AI 에이전트에 복제 음성을 연결한다.

### 사용 시나리오
팟캐스트·오디오북·게임 대사 제작, 접근성 보조, 회의 및 개발 작업의 음성 받아쓰기, 캐릭터 음성 구현에 적합하다. 특히 말로 질문하고 복제된 목소리로 에이전트의 답을 듣는 양방향 AI 개발 환경을 구성할 수 있다.

### 기술 스택
Tauri와 Rust 기반 네이티브 데스크톱 앱이며, React·TypeScript·Tailwind CSS 프런트엔드와 Python FastAPI 백엔드로 구성된다. Zustand, React Query, SQLite, WaveSurfer.js, librosa, Spotify Pedalboard를 사용한다. 추론은 Apple Silicon의 MLX와 CUDA·ROCm·DirectML·XPU·CPU 기반 PyTorch를 지원하며, Qwen3-TTS, Chatterbox, Kokoro, Whisper 및 로컬 Qwen3 LLM을 결합한다.

### 주목 이유
32,091 Stars를 확보했으며 Trendshift에도 등재됐다. ElevenLabs의 음성 출력과 WisprFlow의 음성 입력 영역을 단일 MIT 라이선스 앱으로 통합하고, 음성 데이터와 모델을 외부 서버로 보내지 않는 local-first 전략이 개인정보 보호와 로컬 AI 흐름에 부합한다. 82M 경량 모델부터 Qwen3 4B까지 폭넓게 선택할 수 있다는 점도 경쟁력이다.

### 실용성 평가
macOS와 Windows는 설치 바이너리, Docker는 `docker compose up`으로 즉시 시작할 수 있어 활용 진입점이 명확하다. 다만 Linux는 아직 소스 빌드가 필요하고, Windows·Linux의 자동 붙여넣기와 streaming transcription은 로드맵 단계다. 모델별 언어·감정 표현·VRAM 요구량이 다르므로 목적과 하드웨어에 맞춘 엔진 선택이 필요하다.

---

## 4. [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)

> High-performance code intelligence MCP server. Indexes codebases into a persistent knowledge graph — average repo in milliseconds. 158 languages, sub-ms queries, 99% fewer tokens. Single static binary, zero dependencies.

- **Stars**: 11,356
- **Language**: C
- **Topics**: aider, ast, claude-code, code-analysis, code-intelligence, codex, cursor, cypher, developer-tools, gemini-cli, graph-visualization, kilocode, knowledge-graph, mcp, mcp-server, model-context-protocol, opencode, sqlite, tree-sitter, windsurf
- **License**: MIT

### 한줄 요약
codebase-memory-mcp는 코드베이스를 로컬 지식 그래프로 색인해 AI 코딩 에이전트에 빠르고 토큰 효율적인 구조·의존성 분석을 제공하는 고성능 MCP 서버다.

### 주요 기능
- 158개 언어를 tree-sitter로 분석하며, 주요 9개 언어군에는 Hybrid LSP 기반 타입 해석을 적용한다.
- 함수 호출 추적, 아키텍처 요약, 변경 영향 분석, dead code 탐지, Cypher 유사 쿼리 등 14개 MCP 도구를 제공한다.
- BM25·정규식·semantic search와 HTTP, gRPC, GraphQL 등 서비스 간 연결 분석을 지원한다.
- 선택형 3D 그래프 UI와 압축된 팀 공유용 SQLite 그래프 아티팩트를 제공한다.
- Claude Code, Codex CLI, Cursor 계열을 포함한 11개 코딩 에이전트에 자동 설정된다.

### 사용 시나리오
대규모 또는 낯선 저장소에서 AI 에이전트가 파일을 반복 탐색하지 않고 호출 관계와 전체 구조를 파악할 때 유용하다. 리팩터링 전 영향 범위 확인, 미사용 코드 탐지, 마이크로서비스 간 API 연결 추적, 아키텍처 인수인계에도 활용할 수 있다.

### 기술 스택
핵심 구현은 C이며 vendored tree-sitter grammar, SQLite·FTS5, LZ4, zstd, Aho-Corasick 등을 사용한다. RAM-first 다단계 색인 후 영속 그래프를 저장하는 구조이며, macOS·Linux·Windows용 단일 static binary로 배포돼 런타임 의존성과 외부 API가 없다.

### 주목 이유
11,356 Stars를 기록했으며, AI 코딩 에이전트의 높은 컨텍스트 비용과 부정확한 문자열 검색을 동시에 줄인다는 점이 돋보인다. Linux kernel 2,800만 LOC를 3분에 색인하고 구조 쿼리는 1ms 미만에 처리한다. 자체 평가에서는 파일 단위 탐색보다 토큰을 99.2% 줄였고, 31개 저장소에서 답변 품질 83%, 도구 호출 2.1배 감소를 제시했다.

### 실용성 평가
설치가 간단하고 5,604개 테스트, MIT 라이선스, SLSA Level 3 및 서명·체크섬을 갖춰 즉시 도입하기 좋다. 다만 성능과 정확도 수치는 프로젝트 자체 벤치마크이므로 실제 코드베이스에서 검증해야 한다. 설치 과정이 에이전트 설정 파일을 수정하고 소스 전체를 읽으므로, 보안 민감 환경에서는 스크립트와 바이너리를 사전 감사하는 것이 바람직하다.

---

## 5. [tursodatabase/turso](https://github.com/tursodatabase/turso)

> Turso is an in-process SQL database, compatible with SQLite.

- **Stars**: 21,330
- **Language**: Rust
- **Topics**: database, embedded-database, sql, sqlite3, webassembly
- **License**: MIT

### 한줄 요약
Turso는 SQLite 호환성을 유지하면서 비동기 I/O, MVCC, 벡터 검색 등 현대적 기능을 제공하는 Rust 기반 인프로세스 SQL 데이터베이스다.

### 주요 기능
- SQL 문법·파일 형식·C API에서 SQLite 호환성을 제공한다.
- `BEGIN CONCURRENT`와 MVCC로 동시 쓰기 처리량을 개선한다.
- CDC, 정확 벡터 검색, 확장된 `ALTER`, 빠른 스키마 변경을 지원한다.
- Rust, JavaScript, Python, Go, Java, .NET, WebAssembly 바인딩을 제공한다.
- CLI에 9개 도구를 갖춘 MCP Server를 내장해 AI assistant가 자연어로 데이터베이스를 조회·수정할 수 있다.

### 사용 시나리오
데스크톱·CLI·로컬 우선 애플리케이션의 내장 DB, 브라우저용 WebAssembly 저장소, AI agent의 로컬 데이터 계층에 적합하다. Linux에서는 `io_uring` 기반 비동기 I/O를 활용할 수 있으며, CDC를 이용한 실시간 변경 추적이나 벡터 데이터를 결합한 AI 애플리케이션도 구현할 수 있다.

### 기술 스택
핵심 엔진은 Rust로 작성됐으며 Linux, macOS, Windows와 브라우저를 지원한다. Full-Text-Search에는 `tantivy`, 증분 계산에는 DBSP를 사용한다. CLI, Docker, Cargo와 언어별 패키지 생태계를 제공하며 라이선스는 MIT다. 저장 데이터 암호화, 다중 프로세스 WAL 조정, 증분 뷰 유지 기능은 아직 실험적이고 벡터 인덱싱은 로드맵 단계다.

### 주목 이유
GitHub Stars **21,330개**를 확보한 대형 프로젝트로, 단순 SQLite fork가 아니라 Rust로 다시 구현해 native async와 현대적 확장성을 추구한다는 점이 돋보인다. 특히 MCP 내장, 벡터 기능, WebAssembly 지원은 AI agent와 로컬 AI 애플리케이션 수요에 직접 맞닿아 있다. Turso가 장기 방향을 production-ready인 libSQL에서 이 프로젝트로 전환한 점도 성장 가능성을 높인다.

### 실용성 평가
패키지와 사용 예제가 잘 갖춰져 있어 시험 도입과 비핵심 로컬 데이터에는 즉시 활용할 수 있다. 실제 Turso Cloud, Kin, Spice.ai 사례와 체계적인 결정론적 테스트도 강점이다. 다만 공식 상태는 **BETA**이며 아직 SQLite 수준의 신뢰성에 도달하지 않았다. 핵심 운영 데이터나 mission-critical 환경에서는 독립 백업과 호환성 검증이 필수이고, 안정성이 우선이라면 현재는 libSQL 또는 SQLite가 더 안전하다.

---
