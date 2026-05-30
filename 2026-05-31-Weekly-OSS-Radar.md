# Weekly OSS Radar - 2026-05-31

> Auto-generated on 2026-05-31 05:02 KST

---

## 1. [DataTalksClub/data-engineering-zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp)

> Data Engineering Zoomcamp is a free 9-week course on building production-ready data pipelines. The next cohort starts in January 2026. Join the course here 👇🏼

- **Stars**: 41,754
- **Language**: Jupyter Notebook
- **Topics**: course, data-engineering, dbt, docker, free, kafka, kestra, spark

### 한줄 요약
DataTalksClub/data-engineering-zoomcamp는 Docker, Terraform, BigQuery, dbt, Spark, Kafka 등을 활용해 production-ready 데이터 파이프라인을 직접 구축하는 무료 9주 데이터 엔지니어링 코스입니다.

### 주요 기능
- Docker, Docker Compose, Terraform 기반의 로컬·클라우드 인프라 실습
- Kestra를 활용한 workflow orchestration과 데이터 파이프라인 구성
- BigQuery, DuckDB, dbt를 통한 data warehousing 및 analytics engineering 학습
- Apache Spark 기반 batch processing, Kafka 기반 streaming 처리 실습
- 최종 프로젝트, 과제, peer review, Slack 커뮤니티를 통한 실전형 학습 구조

### 사용 시나리오
데이터 엔지니어링 입문자가 실무 도구를 한 번에 훑는 데 적합합니다. 예를 들어 SQL과 기본 코딩 경험은 있지만 데이터 파이프라인, orchestration, warehouse, batch/streaming 처리 경험이 부족한 사람이 포트폴리오 프로젝트를 만들거나, 기존 분석가·백엔드 개발자가 데이터 플랫폼 영역으로 확장할 때 활용할 수 있습니다. 모든 자료가 공개되어 있어 cohort 참여 없이 self-paced로 학습할 수도 있습니다.

### 기술 스택
주 언어는 Jupyter Notebook이며, Python, SQL 중심의 실습 자료로 구성됩니다. 핵심 도구는 GCP, Docker, Docker Compose, Terraform, PostgreSQL, Kestra, BigQuery, dbt, DuckDB, Bruin, Apache Spark, Kafka, Kafka Streams, KSQL, Avro 등입니다. 모듈형 디렉터리 구조로 각 주제가 독립 실습과 과제로 연결되고, 최종적으로 end-to-end pipeline 프로젝트로 통합됩니다.

### 주목 이유
이 레포지토리는 Stars 41,754개를 보유한 대형 무료 교육 프로젝트이며, 2026 cohort가 2026년 1월 12일 시작된다고 명시되어 있어 신규 학습자 유입이 계속될 가능성이 큽니다. 데이터 엔지니어링 채용 시장에서 cloud, orchestration, dbt, Spark, Kafka 같은 실무형 스택 수요가 꾸준하고, 무료·커뮤니티 기반·프로젝트 중심이라는 점이 강한 확산 요인입니다.

### 실용성 평가
즉시 학습에 사용할 수 있는 성숙한 코스입니다. 커리큘럼, 영상, 과제, FAQ, Slack 채널, Telegram 공지, 수강 후기까지 갖춰져 있어 독학 장벽이 낮습니다. 다만 범위가 넓어 초보자에게는 9주 이상 걸릴 수 있고, GCP·Docker·Terraform 등 환경 설정에서 시행착오가 있을 수 있습니다. 라이선스 정보가 명시되지 않은 점은 자료 재사용 시 확인이 필요합니다.

---

## 2. [chen08209/FlClash](https://github.com/chen08209/FlClash)

> A multi-platform proxy client based on ClashMeta,simple and easy to use, open-source and ad-free.

- **Stars**: 40,337
- **Language**: Dart
- **Topics**: clash, clash-meta, flutter, hysteria, multi-platform, proxy, v2ray, vless, vpn
- **License**: GPL-3.0

### 한줄 요약
FlClash는 ClashMeta 기반의 오픈소스·광고 없는 멀티플랫폼 proxy 클라이언트로, Android, Windows, macOS, Linux에서 간단하게 사용할 수 있는 VPN/proxy 관리 앱입니다.

### 주요 기능
- Android, Windows, macOS, Linux를 지원하는 멀티플랫폼 클라이언트
- ClashMeta 기반 proxy 구성 지원 및 subscription link 연동
- Material You Design 기반 UI, Surfboard 스타일의 직관적인 인터페이스
- 화면 크기에 적응하는 반응형 레이아웃과 여러 color theme, Dark mode 지원
- WebDAV를 통한 데이터 동기화 지원

### 사용 시나리오
FlClash는 여러 기기에서 동일한 proxy 구성을 쓰고 싶은 사용자에게 적합합니다. 예를 들어 Android 휴대폰과 macOS 노트북, Linux 데스크톱을 함께 쓰는 개발자나 고급 사용자가 subscription link를 등록해 네트워크 라우팅을 관리할 수 있습니다. Android에서는 `com.follow.clash.action.START`, `STOP`, `TOGGLE` action을 지원하므로 자동화 앱이나 시스템 단축 동작과 연결해 proxy 상태를 제어할 수도 있습니다.

### 기술 스택
주 언어는 Dart이며, UI는 Flutter 기반으로 구성됩니다. core proxy 기능은 ClashMeta 계열에 기반하고, 빌드에는 Flutter와 Golang 환경이 필요합니다. Android 빌드에는 Android SDK와 Android NDK가 필요하며, Windows는 GCC와 Inno Setup, Linux는 `libayatana-appindicator3-dev`, `libkeybinder-3.0-dev` 의존성이 요구됩니다. 라이선스는 GPL-3.0입니다.

### 주목 이유
FlClash는 현재 GitHub Stars 40,337개를 기록한 대형 오픈소스 proxy 클라이언트입니다. `clash`, `clash-meta`, `v2ray`, `vless`, `hysteria`, `vpn`, `flutter` 같은 토픽을 포함해, 개인용 네트워크 도구와 크로스플랫폼 Flutter 앱 수요가 만나는 지점에 있습니다. 광고 없는 오픈소스 클라이언트라는 점도 기존 폐쇄형 VPN 앱에 피로감을 느끼는 사용자에게 매력적입니다.

### 실용성 평가
GitHub Releases와 F-Droid repo를 통해 배포되므로 일반 사용자도 비교적 바로 설치해 사용할 수 있습니다. 다만 proxy/VPN 도구 특성상 subscription 설정, 네트워크 정책, 지역별 법적·서비스 약관 이슈를 사용자가 직접 이해해야 합니다. 빌드 환경은 플랫폼별 요구사항이 있어 개발자 입장에서는 약간의 준비가 필요하지만, 성숙도와 사용자 관심도는 높은 편입니다.

---

## 3. [surrealdb/surrealdb](https://github.com/surrealdb/surrealdb)

> A scalable, distributed, collaborative, document-graph database, for the realtime web

- **Stars**: 32,277
- **Language**: Rust
- **Topics**: backend-as-a-service, cloud-database, database, database-as-a-service, developer-tools, devtools, distributed, distributed-database, document-database, graph-database, iot-database, nosql, realtime-database, serverless, sql, surreal, surrealdb, web
- **License**: NOASSERTION

### 한줄 요약
SurrealDB는 Rust로 작성된 단일 바이너리 기반의 multi-model database로, document·graph·relational·time-series·geospatial·vector search와 realtime API를 한 엔진에 통합한 데이터 플랫폼입니다.

### 주요 기능
- document, graph, relational, key-value, time-series, geospatial 데이터를 SurrealQL 하나로 모델링
- WebSocket 기반 live query, realtime sync, event-driven 처리 지원
- row-level permissions와 end user authentication으로 Backend-as-a-Service처럼 사용 가능
- full-text, vector, hybrid search 및 ACID transaction 제공
- embedded, browser WebAssembly, edge, self-hosted, distributed cloud cluster 배포 지원

### 사용 시나리오
AI agent의 data layer, knowledge graph, 추천 엔진, fraud detection, realtime 협업 앱처럼 여러 데이터 모델과 실시간 변경 감지가 동시에 필요한 서비스에 적합합니다. 별도 API 서버, GraphQL 계층, 권한 서버를 줄이고 클라이언트가 직접 안전하게 데이터에 접근해야 하는 프로토타입이나 SaaS 백엔드에도 잘 맞습니다.

### 기술 스택
핵심 구현 언어는 Rust이며, 단일 실행 파일로 동작합니다. 쿼리 언어는 SQL-like 문법의 SurrealQL이고, REST, JSON-RPC over WebSockets, GraphQL 예정, JavaScript embedded functions를 지원합니다. SDK는 Rust, JavaScript, Python, Go, .NET, PHP, Java 등으로 제공되며 Docker, Homebrew, Kubernetes 환경에서도 실행할 수 있습니다.

### 주목 이유
GitHub Stars 32,277개 규모의 대형 오픈소스 데이터베이스로, 최근 AI 앱과 realtime web에서 “하나의 데이터베이스로 검색·그래프·문서·권한·API까지 처리”하려는 수요와 맞물립니다. vector indexing, hybrid retrieval, knowledge graph 같은 키워드가 AI 인프라 트렌드와 직접 연결되고, Rust 기반 single binary라는 배포 편의성도 개발자 관심을 끄는 요소입니다.

### 실용성 평가
개발 서버는 `brew install surrealdb/tap/surreal` 또는 Docker 한 줄로 바로 띄울 수 있어 진입 장벽이 낮습니다. 기능 폭은 매우 넓고 Cloud 서비스도 제공되어 프로토타입부터 운영 전환까지 고려할 수 있습니다. 다만 core database code는 Business Source License 1.1이며 레포 라이선스가 일반적인 MIT/Apache 단일 구조가 아니므로 상용 도입 전 라이선스 조건을 확인해야 합니다. 기존 PostgreSQL/MySQL 생태계만큼 성숙한 운영 노하우를 기대하기보다는, multi-model과 realtime 요구가 명확한 프로젝트에서 우선 검증하는 접근이 현실적입니다.

---

## 4. [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)

> Free, local, open-source 24/7 Cowork app for OpenClaw, Hermes Agent, Claude Code, Codex, OpenCode, Gemini CLI and 20+ more CLI | Customize your assistants | Star if you like it!

- **Stars**: 27,239
- **Language**: TypeScript
- **Topics**: acp, agent-team, ai, ai-agent, chat, chatbot, claude-code, clawdbot, codex, cowork, gemini, gemini-cli, hermes, llm, nano-banana, office, openclaw, opencode, skills, webui
- **License**: Apache-2.0

### 한줄 요약
AionUi는 Claude Code, Codex, Gemini CLI 등 다양한 AI Agent를 하나의 데스크톱/WebUI 환경에서 실행·조율하는 무료 오픈소스 Cowork 플랫폼입니다.

### 주요 기능
- 내장 Agent로 파일 읽기·쓰기, 웹 검색, 이미지 생성, MCP 도구 사용 지원
- Claude Code, Codex, Gemini, OpenCode, Hermes Agent 등 20개 이상 CLI Agent 자동 감지 및 통합
- Team Mode로 Leader/Teammate Agent를 나눠 병렬 작업, 작업 보드, 비동기 결과 공유 지원
- PPTX, DOCX, XLSX, Markdown, PDF 등 문서 생성·미리보기·편집 워크플로 제공
- WebUI, Telegram, Lark, DingTalk, WeChat 연동과 Cron 기반 24/7 예약 자동화 지원

### 사용 시나리오
AionUi는 로컬 파일 정리, Excel 데이터 분석, 보고서·PPT·논문 초안 생성, 반복 업무 자동화에 적합합니다. 개발자는 Claude Code나 Codex 같은 기존 CLI Agent를 한 화면에서 병렬로 실행하고, 비개발자는 Google 로그인 또는 API Key만으로 내장 Agent를 사용할 수 있습니다. 원격 WebUI를 켜면 휴대폰에서 Agent 작업을 확인하거나 지시할 수도 있습니다.

### 기술 스택
주 언어는 TypeScript이며, 개발 스택은 Electron, Vite, React, Bun입니다. 로컬 데이터는 SQLite에 저장한다고 설명되어 있고, MCP, ACP, aionrs 기반 백엔드, OfficeCLI와 연동합니다. Apache-2.0 라이선스이며 macOS 10.15+, Windows 10+, Ubuntu 18.04+/Debian 10+/Fedora 32+를 지원합니다.

### 주목 이유
Stars 27,239개 규모의 프로젝트로, README에 GitHub Trending 배지가 포함되어 있을 만큼 최근 AI Agent 데스크톱 도구 흐름에서 강하게 주목받고 있습니다. 특히 Claude Cowork류의 “AI가 내 컴퓨터에서 함께 일하는” 경험을 특정 모델이나 macOS에 묶지 않고, Gemini, OpenAI, Anthropic, Ollama, LM Studio, Bedrock, OpenRouter 등 30개 이상 AI 플랫폼으로 확장한 점이 트렌드와 맞닿아 있습니다.

### 실용성 평가
설치 후 바로 쓰는 내장 Agent, Homebrew 설치, 크로스 플랫폼 지원, 21개 기본 assistant, 10개 이상 파일 미리보기 등 실사용 요소가 풍부합니다. 다만 YOLO Mode나 Full-Auto Mode처럼 권한 확인을 우회하는 기능은 로컬 파일 변경 위험이 있으므로 신뢰 가능한 작업 폴더에서 제한적으로 써야 합니다. 기능 범위가 매우 넓어 초기 설정과 보안 모델 이해가 실사용의 관건입니다.

---

## 5. [modular/modular](https://github.com/modular/modular)

> The Modular Platform (includes MAX & Mojo)

- **Stars**: 26,253
- **Language**: Mojo
- **Topics**: ai, language, machine-learning, max, modular, mojo, programming-language
- **License**: NOASSERTION

### 한줄 요약
Modular Platform은 **MAX**와 **Mojo**를 중심으로 AI 모델 서빙, GPU/CPU 커널, 프로그래밍 언어까지 통합 제공하는 오픈소스 AI 개발·배포 플랫폼입니다.

### 주요 기능
- **MAX inference server**로 OpenAI-compatible REST API 엔드포인트 제공
- NVIDIA, AMD, Apple silicon 등 다양한 하드웨어에서 AI 모델 실행 지원
- **Mojo standard library**와 Mojo 기반 GPU/CPU 커널 제공
- Python 기반 MAX model pipelines와 Graph API로 모델 아키텍처 확장 가능
- Kubernetes-compatible Docker container로 운영 환경 배포 지원

### 사용 시나리오
기업이나 연구팀이 LLM, 이미지 생성 모델, 오픈 모델을 별도 코드 변경 없이 여러 GPU/CPU 환경에 배포할 때 유용합니다. 예를 들어 `modular/max-nvidia-full:latest` 컨테이너로 `google/gemma-3-27b-it` 같은 모델을 띄우고 OpenAI-compatible API로 기존 애플리케이션에서 바로 호출할 수 있습니다. 커스텀 연산, 모델 파이프라인, GPU 커널을 직접 최적화해야 하는 시스템 개발자에게도 적합합니다.

### 기술 스택
주요 언어는 **Mojo**이며, Python 기반 MAX pipelines, Mojo standard library, MAX GPU/CPU kernels, Docker/Kubernetes 배포 구성을 포함합니다. README 기준 2025년 5월 현재 **450,000줄 이상 코드**, **6,000명 이상 contributor** 규모이며, repo 언어는 Mojo, GitHub stars는 **26,253개**입니다.

### 주목 이유
AI 인프라가 NVIDIA, AMD, Apple silicon, CPU까지 분산되면서 하드웨어별 최적화 부담이 커지고 있습니다. Modular는 이를 “unified compute layer”로 묶으려는 접근을 취하며, 2026년 3월 **Modular Platform 26.2**에서 FLUX.2 모델 이미지 생성 **4배 이상 speedup**, NVIDIA B300, Jetson Thor, DGX Spark, AMD RDNA 지원 확대를 발표했습니다. Mojo 1.0을 향한 로드맵도 개발자 관심을 끄는 요소입니다.

### 실용성 평가
즉시 사용성은 높은 편입니다. repo를 clone하지 않아도 `pip`, `conda`, `uv`, `pixi`로 설치하고 MAX quickstart를 따라 모델 서빙을 시작할 수 있습니다. 다만 `main` branch는 nightly build라 버그 가능성이 있고, 안정 버전은 `max/vX.X`, `mojo/vX.X.X` branch를 선택해야 합니다. 라이선스도 Apache License v2.0 with LLVM Exceptions와 Modular Community License가 함께 언급되므로 상업적 사용 전 검토가 필요합니다.

---
