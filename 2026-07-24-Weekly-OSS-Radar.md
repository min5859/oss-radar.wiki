# Weekly OSS Radar - 2026-07-24

> Auto-generated on 2026-07-24 05:02 KST

---

## 1. [jellyfin/jellyfin](https://github.com/jellyfin/jellyfin)

> The Free Software Media System - Server Backend & API

- **Stars**: 54,683
- **Language**: C#
- **Topics**: csharp, dotnet, hacktoberfest, jellyfin
- **License**: GPL-2.0

### 한줄 요약
Jellyfin은 Plex·Emby의 대안이 되는 GPL-2.0 기반 무료 오픈소스 미디어 서버 백엔드/API로, 개인 미디어를 직접 관리하고 여러 기기로 스트리밍할 수 있게 해주는 프로젝트입니다.

### 주요 기능
- 개인 서버에서 영화, TV, 음악 등 미디어 라이브러리 관리 및 스트리밍
- 다양한 클라이언트 앱과 연동되는 서버 Backend 및 API 제공
- Web Client 정적 파일 호스팅 또는 별도 프론트엔드 호스팅 지원
- `ffmpeg` 기반 미디어 처리 및 트랜스코딩 지원
- Swagger API 문서 제공: 기본 주소 `http://localhost:8096/api-docs/swagger/index.html`

### 사용 시나리오
개인 NAS, 홈서버, VPS 등에 미디어 서버를 구축해 가족이나 여러 기기에서 콘텐츠를 스트리밍하려는 경우에 적합합니다. Plex처럼 중앙화된 상용 서비스나 프리미엄 기능에 의존하지 않고, 사용자가 직접 서버와 데이터를 통제하고 싶은 환경에서 특히 유용합니다.

### 기술 스택
주요 언어는 C#이며, .NET 10 SDK가 빌드 전제 조건입니다. 서버 실행은 `dotnet run --project Jellyfin.Server` 방식으로 가능하고, Visual Studio 2022 이상 또는 VS Code 개발 환경을 지원합니다. 미디어 처리를 위해 `jellyfin-ffmpeg`가 필요하며, 웹 UI는 별도 저장소인 `jellyfin/jellyfin-web`과 연동됩니다. 기본 접속 포트는 `8096`입니다.

### 주목 이유
Jellyfin은 현재 GitHub Stars 54,683개를 보유한 대형 오픈소스 미디어 시스템입니다. `csharp`, `dotnet`, `jellyfin`, `hacktoberfest` 토픽을 중심으로 활발한 커뮤니티와 번역(Weblate), 기능 요청 허브, Matrix 채널을 운영하고 있습니다. 구독형 미디어 서비스와 폐쇄형 홈미디어 솔루션에 대한 피로감이 커지는 흐름에서 “프리미엄 라이선스 없음, 숨겨진 기능 제한 없음”이라는 점이 강한 차별점입니다.

### 실용성 평가
즉시 사용 가능한 성숙한 프로젝트이며 Docker, 다운로드 페이지, 설치 가이드, Quick Start 문서가 준비되어 있습니다. 다만 개발 빌드는 .NET 10 SDK, ffmpeg, 경우에 따라 별도 Web Client 준비가 필요해 초보자에게는 초기 설정 부담이 있습니다. GPL-2.0 라이선스이므로 상용 배포나 수정 배포 시 라이선스 준수도 확인해야 합니다.

---

## 2. [n8n-io/self-hosted-ai-starter-kit](https://github.com/n8n-io/self-hosted-ai-starter-kit)

> The Self-hosted AI Starter Kit is an open-source template that quickly sets up a local AI environment. Curated by n8n, it provides essential tools for creating secure, self-hosted AI workflows.

- **Stars**: 15,106
- **Topics**: ai, ai-agents, low-code, self-hosted, starter-kit
- **License**: Apache-2.0

### 한줄 요약
n8n-io/self-hosted-ai-starter-kit은 n8n, Ollama, Qdrant, PostgreSQL을 Docker Compose로 묶어 로컬 AI 워크플로 환경을 빠르게 구성하는 Apache-2.0 오픈소스 템플릿입니다.

### 주요 기능
- self-hosted n8n 기반으로 400개 이상 integrations와 AI Agent, Text classifier, Information Extractor 같은 AI nodes 제공
- Ollama를 통해 Llama3.2 등 로컬 LLM을 설치·실행
- Qdrant vector store와 PostgreSQL을 포함해 RAG, 문서 분석, 워크플로 저장을 지원
- CPU, Nvidia GPU, AMD GPU, Mac / Apple Silicon 환경별 Docker Compose profile 제공
- 로컬 파일 공유 폴더(`/data/shared`)를 통해 PDF, 문서, 사내 파일 기반 자동화 가능

### 사용 시나리오
사내 데이터를 외부 API로 보내기 어려운 조직에서 PDF 요약, 금융 문서 분석, Slack bot, 일정 예약 AI Agent 등을 로컬 환경에서 구축할 때 적합합니다. n8n의 low-code canvas를 사용하므로 개발자가 아닌 운영·자동화 담당자도 AI workflow를 실험할 수 있습니다.

### 기술 스택
핵심 구성은 Docker Compose, n8n, Ollama, Qdrant, PostgreSQL입니다. 브라우저에서 `http://localhost:5678/`로 n8n을 설정하고, 포함된 샘플 workflow를 실행하는 구조입니다. 언어 필드는 별도 지정되어 있지 않지만, 실제 프로젝트 성격은 컨테이너 기반 인프라 템플릿에 가깝습니다.

### 주목 이유
Stars 15,106개를 기록한 점에서 self-hosted AI와 private AI workflow 수요가 강하게 반영됩니다. 클라우드 LLM 비용, 데이터 유출 우려, 사내 자동화 요구가 커지는 흐름 속에서 n8n의 400개 이상 integrations와 로컬 LLM 실행을 결합한 점이 주목 포인트입니다.

### 실용성 평가
PoC나 내부 실험용으로는 즉시 활용도가 높습니다. `cp .env.example .env` 후 Docker Compose로 실행할 수 있어 진입 장벽이 낮고, CPU/GPU별 실행 경로도 명확합니다. 다만 README에서도 production 최적화가 완료된 구성이 아니라고 밝히므로, 운영 배포 전에는 secrets 관리, 백업, 인증, 리소스 제한, 모니터링을 별도로 보강해야 합니다.

---

## 3. [alibaba/open-code-review](https://github.com/alibaba/open-code-review)

> Open-source & free — Battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in fine-tuned ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.

- **Stars**: 11,367
- **Language**: Go
- **Topics**: agent, agent-skills, code-review, code-review-assistant, harness, repository-level-context
- **License**: Apache-2.0

### 한줄 요약
OpenCodeReview는 Alibaba 내부에서 검증된 AI 기반 코드 리뷰 CLI로, 결정론적 파이프라인과 LLM Agent를 결합해 Git diff와 전체 파일을 정밀하게 분석합니다.

### 주요 기능
- Git diff를 읽어 변경 파일별로 line-level 리뷰 코멘트를 생성
- `ocr review`, `ocr scan`으로 변경분 리뷰와 전체 파일 감사 모두 지원
- 파일 선택, 번들링, 규칙 매칭, 코멘트 위치 보정을 결정론적 모듈로 처리
- OpenAI, Anthropic 호환 모델 endpoint 설정 지원
- Claude Code, Codex, Cursor, CI/CD, MCP Server와 연동 가능

### 사용 시나리오
대규모 Pull Request에서 일반 LLM Agent가 일부 파일을 놓치거나 잘못된 라인에 코멘트를 남기는 문제가 있을 때 유용합니다. 팀은 `ocr review --from main --to feature-branch`로 브랜치 범위 리뷰를 수행하거나, GitHub Actions·GitLab CI에 연결해 병합 전 자동 리뷰 단계로 사용할 수 있습니다. 낯선 코드베이스를 인수인계받을 때는 `ocr scan --path internal/agent`처럼 디렉터리 단위 감사에도 활용할 수 있습니다.

### 기술 스택
주 언어는 Go이며, npm 패키지 `@alibaba-group/open-code-review`로 배포됩니다. Git `>= 2.41`이 필요하고, 내부 구조는 deterministic engineering과 Agent를 분리한 hybrid architecture입니다. 내장 규칙셋은 NPE, thread-safety, XSS, SQL injection 같은 결함 유형을 겨냥하며, Apache-2.0 라이선스로 공개되어 있습니다.

### 주목 이유
Stars 11,367개를 기록한 Alibaba의 오픈소스 프로젝트로, “Alibaba 규모에서 검증”됐다는 점이 강한 신뢰 신호입니다. README 기준으로 지난 2년간 수만 명의 개발자에게 제공되고 수백만 개 코드 결함을 식별한 내부 도구에서 출발했습니다. 벤치마크도 50개 인기 오픈소스 저장소, 200개 실제 PR, 10개 언어, 80명 이상 시니어 엔지니어, 1,505개 정답 이슈로 구성되어 있어 단순 데모성 도구보다 근거가 뚜렷합니다.

### 실용성 평가
즉시 사용성은 높은 편입니다. `npm install -g @alibaba-group/open-code-review` 후 `ocr config provider`, `ocr config model`로 모델만 설정하면 시작할 수 있습니다. 다만 Recall을 낮추고 Precision과 F1, 비용 효율을 높이는 설계라 “놓치는 이슈 최소화”보다 “불필요한 경고 감소”에 더 적합합니다. 평균 토큰 사용량을 Claude Code 대비 약 `1/9`로 줄였다는 점은 CI 비용 관리에 특히 실용적입니다.

---

## 4. [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad)

> A collection of agent skills for CAD, robotics and hardware design

- **Stars**: 9,893
- **Language**: JavaScript
- **Topics**: 3mf, agents, ai-agents, build123d, cad, dxf, glb, mechanical-engineering, opencascade, robotics, sdf, srdf, step, stl, stp, text-to-cad, urdf
- **License**: MIT

### 한줄 요약
earthtojake/text-to-cad는 CAD, 로보틱스, 하드웨어 설계 작업을 AI agent가 수행할 수 있도록 묶어 제공하는 CAD Skills 라이브러리입니다.

### 주요 기능
- 자연어 또는 이미지 요청으로 CAD 모델을 생성·수정하고 STEP, STL, 3MF, GLB로 내보내기
- CAD, G-code, URDF/SDF/SRDF 등 로컬 설계 파일을 브라우저에서 미리보기
- screws, bearings, motors, connectors 같은 기성 STEP 부품 검색
- DXF 도면 생성, SendCutSend 업로드 전 검증, FDM `.gcode` 슬라이싱 지원
- URDF, SRDF, SDF 기반 로봇 구조·시뮬레이션·MoveIt2 설정 파일 생성

### 사용 시나리오
기계 부품을 빠르게 프로토타이핑하거나, 로봇 링크·조인트 구조를 정의하거나, 3D 프린팅용 모델을 agent workflow 안에서 생성·검증할 때 유용합니다. 예를 들어 “100 x 60 x 20 mm 블록에 8 mm 관통홀 4개를 추가” 같은 요구를 CAD 산출물로 만들고, 이후 STEP/STL 출력이나 G-code 변환까지 이어갈 수 있습니다.

### 기술 스택
주 언어는 JavaScript로 표시되어 있으며, CAD skill은 Python 3.11+ 기반 의존성을 사용합니다. 토픽상 build123d, OpenCascade, STEP/STL/3MF/DXF/GLB, URDF/SDF/SRDF, robotics, mechanical-engineering 생태계와 맞닿아 있습니다. 설치는 `npx skills install earthtojake/text-to-cad`가 기본이며, Codex와 Claude Code용 plugin 설치도 제공합니다. 라이선스는 MIT입니다.

### 주목 이유
Stars 9,893개 규모로 이미 강한 관심을 받고 있으며, “text-to-CAD” 흐름이 LLM agent의 다음 응용 영역으로 확장되는 맥락과 잘 맞습니다. 단순 코드 생성이 아니라 실제 제조·로봇·시뮬레이션 산출물인 STEP, STL, URDF, SDF까지 다룬다는 점이 차별점입니다. README에는 10개 benchmark 예제가 포함되어 CAD 생성 품질을 구체적으로 보여줍니다.

### 실용성 평가
즉시 실험 가능한 수준의 문서와 Demo, Docs, benchmark가 갖춰져 있어 활용 진입 장벽은 낮습니다. 다만 정밀 제조용 CAD는 치수, 공차, 재료, 후처리 검증이 중요하므로 생성 결과를 그대로 생산에 투입하기보다는 CAD Viewer와 전문 CAD 도구로 검토해야 합니다. Implicit CAD는 experimental로 명시되어 있어 보수적으로 접근하는 편이 좋습니다.

---

## 5. [Pumpkin-MC/Pumpkin](https://github.com/Pumpkin-MC/Pumpkin)

> Empowering everyone to host fast and efficient Minecraft servers.

- **Stars**: 8,829
- **Language**: Rust
- **Topics**: docker, game-server, gamedev, minecraft, minecraft-bedrock-edition, minecraft-protocol, minecraft-server, networking, rust, server
- **License**: GPL-3.0

### 한줄 요약
Pumpkin은 Rust로 완전히 구현된 고성능 Minecraft 서버로, Java Edition과 Bedrock Edition 호환성, Vanilla 메커닉 유지, 플러그인 확장성을 목표로 하는 프로젝트입니다.

### 주요 기능
- Rust 기반 멀티스레딩으로 빠르고 효율적인 Minecraft 서버 운영 지향
- 최신 Java Edition 지원 및 Bedrock Edition 지원 작업 진행 중
- 서버 Status/Ping, Encryption, Packet Compression, Query, RCON 지원
- World Loading/Saving, Chunk Loading/Saving, Lighting, Inventory, Movement 등 핵심 게임 시스템 구현
- Bungeecord, Velocity 프록시 연동 및 Permissions, Translations, Chat 기능 제공

### 사용 시나리오
기존 Java 기반 Minecraft 서버보다 더 낮은 리소스 사용량과 높은 처리 성능을 원하는 서버 운영자에게 적합합니다. 특히 대규모 멀티플레이 서버, 커스텀 서버 런처, 실험적인 Minecraft 인프라, Rust 기반 게임 서버 연구에 활용할 수 있습니다. Docker, networking, minecraft-protocol 관련 토픽을 포함해 자동화된 배포 환경에도 어울립니다.

### 기술 스택
주요 언어는 Rust이며, 서버 설정은 TOML 기반입니다. 아키텍처는 Minecraft 프로토콜 처리, 월드/청크 시스템, 플레이어 상태, Entity, 서버 명령, 프록시 연동 등으로 나뉜 모듈형 구조를 지향합니다. 라이선스는 GPL-3.0입니다.

### 주목 이유
Pumpkin은 현재 8,829 stars를 기록한 Rust 기반 Minecraft 서버 구현체입니다. Minecraft 서버 생태계는 성능, 보안, 확장성 요구가 꾸준히 높고, Rust는 메모리 안전성과 동시성 성능 측면에서 주목받고 있습니다. Java 중심의 기존 서버 구현과 달리 Rust로 Vanilla 호환 서버를 재구현한다는 점이 개발자와 서버 운영자 모두에게 흥미로운 지점입니다.

### 실용성 평가
README에서 명시하듯 Pumpkin은 아직 heavy development 단계이며, 1.0.0 Release 전 완료해야 할 작업이 남아 있습니다. Chunk Generation, Redstone, Combat, Entity AI, Plugins 등 일부 핵심 기능은 추적 이슈로 관리되거나 W.I.P 상태입니다. 따라서 즉시 안정적인 프로덕션 서버로 쓰기보다는 테스트 서버, 성능 실험, 기여 대상 프로젝트로 보는 것이 현실적입니다. 다만 이미 많은 서버 기능이 구현되어 있고 문서와 Discord 커뮤니티가 있어 성장 가능성은 높습니다.

---
