# Weekly OSS Radar - 2026-06-24

> Auto-generated on 2026-06-24 05:02 KST

---

## 1. [calesthio/OpenMontage](https://github.com/calesthio/OpenMontage)

> World's first open-source, agentic video production system. 12 pipelines, 52 tools, 500+ agent skills. Turn your AI coding assistant into a full video production studio.

- **Stars**: 15,212
- **Language**: Python
- **Topics**: agent, agentic-ai, ai, claude, copilot, cursor, elevenlabs, ffmpeg, flux, image-generation, open-source, openai, python, remotion, stable-diffusion, text-to-speech, text-to-video, video-generation, video-production
- **License**: AGPL-3.0

### 한줄 요약
OpenMontage는 AI 코딩 어시스턴트를 영상 제작 스튜디오처럼 활용해 기획, 리서치, 에셋 생성, 편집, 렌더링까지 자동화하는 Python 기반 오픈소스 agentic video production system입니다.

### 주요 기능
- **12개 production pipeline** 제공: Animated Explainer, Documentary Montage, Cinematic, Talking Head, Localization & Dub 등
- **52개 production tools**와 **400+ agent skills**로 영상 생성, TTS, 음악, 자막, 분석, 후반작업 자동화
- Archive.org, NASA, Wikimedia Commons, Pexels 등에서 실제 동영상 footage를 검색해 “진짜 영상” 기반 편집 가능
- Remotion, HyperFrames, FFmpeg를 활용한 자동 composition 및 렌더링
- ffprobe, frame sampling, audio level analysis, subtitle check 등 production-grade quality gate 내장

### 사용 시나리오
교육용 explainer, 제품 출시 teaser, podcast clip repurpose, YouTube Shorts/Reels/TikTok용 숏폼, 다국어 dubbing, documentary montage 제작에 적합합니다. 예를 들어 “60초 neural network explainer를 만들어줘”처럼 자연어로 요청하면 agent가 리서치, 스크립트, 이미지·음성·음악 생성, 자막, 최종 렌더링까지 수행합니다. 유사한 reference video를 붙여 넣고 pacing, hook, tone을 유지한 변형 영상 기획도 가능합니다.

### 기술 스택
주 언어는 **Python**이며, 렌더링에는 **Remotion**, **HyperFrames**, **FFmpeg**를 사용합니다. Node.js 18+, Python 3.10+, FFmpeg가 필요하고, provider로 OpenAI, ElevenLabs, fal.ai, Runway Gen-4, Google Veo 3, Kling, Suno AI, Piper TTS 등을 지원합니다. 아키텍처는 `tools/`, `pipeline_defs/`, `skills/`, `schemas/`, `remotion-composer/`로 나뉘며, agent가 YAML manifest와 Markdown skill을 읽어 orchestration을 수행하는 구조입니다.

### 주목 이유
현재 **15,212 stars**를 기록했고 README에서 GitHub Trending **#1 Repository of the Day**를 강조합니다. 단순 prompt-to-video가 아니라 agentic workflow, provider scoring, budget governance, quality gate, 실제 footage 검색 기반 편집을 결합했다는 점이 최근 AI video generation 트렌드와 잘 맞습니다. 특히 “무료/open-source workflow로 실제 motion footage 기반 영상 제작”을 전면에 내세운 점이 차별화 요소입니다.

### 실용성 평가
즉시 실험 가능한 수준입니다. `make setup`만으로 Piper TTS, Archive.org/NASA/Wikimedia footage, Remotion, FFmpeg 기반 zero-key workflow를 사용할 수 있고, 예시 비용도 $0.15, $0.69, $1.33처럼 낮게 제시되어 있습니다. 다만 완성도 높은 결과를 내려면 AI coding assistant 사용 능력, provider API key, 영상 제작 프롬프트 설계가 중요합니다. 라이선스는 **AGPL-3.0**이므로 상업적 서비스 통합 시 소스 공개 의무를 반드시 검토해야 합니다.

---

## 2. [nukeop/nuclear](https://github.com/nukeop/nuclear)

> Streaming music player that finds free music for you

- **Stars**: 17,863
- **Language**: TypeScript
- **Topics**: agent, ai, desktop-app, linux, mac, mcp, mcp-server, music, music-player, react, rust, spotify, streaming, tauri, typescript, windows
- **License**: AGPL-3.0

### 한줄 요약
Nuclear는 광고와 추적 없이 무료 음악을 검색·스트리밍할 수 있는 TypeScript 기반 오픈소스 데스크톱 음악 플레이어입니다.

### 주요 기능
- 여러 소스에서 음악을 검색하고 스트리밍
- 아티스트 전기, 디스코그래피, 유사 아티스트, 앨범 트랙 목록 탐색
- 셔플·반복·드래그 앤 드롭 재정렬을 지원하는 큐 관리
- 앨범·아티스트·트랙 즐겨찾기와 플레이리스트 생성, 가져오기, 내보내기
- 내장 Plugin store, 커스텀 CSS 테마, MCP server, 자동 업데이트 지원

### 사용 시나리오
Spotify 같은 상용 스트리밍 서비스 대신 광고 없는 데스크톱 음악 플레이어를 쓰고 싶은 사용자에게 적합합니다. Windows, macOS, Linux를 모두 지원하므로 여러 OS 환경에서 동일한 플레이어를 사용할 수 있고, 플러그인을 통해 스트리밍 소스나 메타데이터 제공 방식을 확장할 수 있습니다. Claude Code, Codex CLI, Cursor, Windsurf 등 AI agent가 MCP를 통해 플레이어를 제어하는 실험적 워크플로에도 활용할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며, 메인 앱은 Tauri 기반으로 Rust와 React를 함께 사용합니다. pnpm monorepo와 Turborepo로 관리되고, 개발에는 Node.js >= 22, pnpm >= 9, Rust stable, Tauri v2 의존성이 필요합니다. 빌드·테스트·린트·타입 체크 명령은 `pnpm build`, `pnpm test`, `pnpm lint`, `pnpm type-check`로 제공됩니다.

### 주목 이유
17863 stars를 보유한 성숙한 오픈소스 음악 플레이어이면서, 최근 README에서 Plugin system과 MCP server를 전면에 내세운 점이 눈에 띕니다. 단순 음악 앱을 넘어 AI agent가 로컬 플레이어를 제어하는 구조를 제공해, `agent`, `ai`, `mcp`, `desktop-app`, `tauri` 트렌드와 맞닿아 있습니다.

### 실용성 평가
Windows는 `.exe`, `.msi`, macOS는 Apple Silicon·Intel용 `.dmg`, Linux는 `.AppImage`, `.deb`, `.rpm`, `.flatpak`을 제공해 즉시 설치 가능성이 높습니다. 다만 라이선스가 AGPL-3.0이므로 수정·배포나 서비스 통합 시 의무를 확인해야 합니다. 스트리밍 소스 품질은 플러그인에 좌우될 수 있어, 안정적인 상용 서비스 대체재라기보다 확장성과 자유도를 중시하는 사용자에게 더 적합합니다.

---

## 3. [teambit/bit](https://github.com/teambit/bit)

> AI-powered development workspaces with reusable components, architectural clarity and zero overhead.

- **Stars**: 18,413
- **Language**: TypeScript
- **Topics**: ai, collaboration, component-driven, composable, composable-architecture, distributed, front-end, javascript, micro-frontend, micro-services, monorepo, multirepo, multirepo-maintenance, node-js, polyrepo, react, service-oriented-architecture, typescript, vue
- **License**: NOASSERTION

### 한줄 요약
Bit은 AI 시대의 개발 워크스페이스를 위해 TypeScript 기반 컴포넌트, 앱, 서비스의 생성·재사용·빌드·배포를 연결하는 composable build system입니다.

### 주요 기능
- 재사용 가능한 UI component, NodeJS module, backend service를 만들고 여러 코드베이스에서 공유
- dev와 AI agent가 함께 쓸 수 있는 component blueprint/template 제공
- React app 같은 shell application을 만들고 기능 단위 component를 조합
- `bit tag`, `bit export` 기반 semantic versioning 및 release workflow 지원
- Ripple CI, Bit Cloud, self-hosted scope를 통한 component build·배포 지원

### 사용 시나리오
대규모 프론트엔드나 플랫폼 팀이 React, Vue, Angular, NextJS, NodeJS 기반 기능을 작은 component 단위로 나누고, 여러 앱과 repo에서 일관되게 재사용할 때 적합합니다. monorepo뿐 아니라 polyrepo, multirepo 환경에서도 쓸 수 있어, 기존 프로젝트를 점진적으로 component-driven 구조로 현대화하는 용도에도 맞습니다. AI agent가 MCP를 통해 기존 component를 찾아 재사용하게 만들어 중복 구현을 줄이는 흐름도 핵심 사용처입니다.

### 기술 스택
주 언어는 TypeScript이며 ESM을 기본으로 합니다. 공식 dev environment로 NodeJS, React, Angular, Vue, React Native, NextJS 등을 지원하고, JS 생태계 tooling과 연동됩니다. CLI 설치는 `npx @teambit/bvm install`, 초기화는 `bit init --default-scope my-org.my-project` 방식입니다.

### 주목 이유
GitHub Stars 18,413개 규모의 성숙한 프로젝트가 최근 README에서 “AI-powered development workspaces”, MCP, AI agent 재사용을 전면에 내세우고 있습니다. component-driven architecture, micro-frontend, monorepo/polyrepo 관리, AI-assisted development가 동시에 부상하는 흐름과 잘 맞아 이번 주에도 주목할 만합니다.

### 실용성 평가
즉시 사용 가능한 CLI, 문서, Bit Cloud, CI 흐름이 갖춰져 있어 실무 도입 가능성은 높습니다. 다만 팀의 코드 구조를 component 단위로 재정의해야 하므로 초기 학습 비용과 운영 규칙 설계가 필요합니다. 레포 정보의 라이선스는 NOASSERTION으로 표시되지만 README에는 Apache License 2.0 배지가 있어, 도입 전 LICENSE 파일 기준 확인이 필요합니다.

---

## 4. [ActivityWatch/activitywatch](https://github.com/ActivityWatch/activitywatch)

> The best free and open-source automated time tracker. Cross-platform, extensible, privacy-focused.

- **Stars**: 17,987
- **Language**: Python
- **Topics**: activitywatch, afk, analytics, app, cross-platform, dashboard, productivity, quantified-self, time-tracker, time-tracking, timetracker, timetracking
- **License**: MPL-2.0

### 한줄 요약
ActivityWatch는 사용자의 앱, 창, 브라우저, AFK 상태를 로컬에 기록해 시간 사용을 분석하는 무료 오픈소스 자동 time tracker입니다.

### 주요 기능
- 현재 활성 애플리케이션과 window title 기록
- 브라우저 탭의 title, URL, 사용 시간 추적
- 키보드·마우스 입력 기반 AFK 상태 감지
- Dashboard, timeline, query explorer를 통한 활동 데이터 시각화
- REST API와 `aw-client`, `aw-client-js`, `aw-client-rust` 기반 확장형 watcher 개발 지원

### 사용 시나리오
개인 생산성 점검, 업무 시간 분석, 코딩·브라우징 패턴 파악, 프리랜서 작업 기록, quantified-self 데이터 수집에 적합합니다. RescueTime이나 WakaTime처럼 시간을 자동 추적하고 싶지만, 데이터가 중앙 서버로 넘어가는 구조를 피하고 싶은 사용자에게 특히 유용합니다.

### 기술 스택
주 언어는 Python이며, 기본 서버는 `aw-server`입니다. 향후 기본 구현으로 Rust 기반 `aw-server-rust`를 계획하고 있습니다. 구조는 `aw-qt`가 서버와 watcher를 관리하고, watcher들이 heartbeat 방식으로 활동 데이터를 `aw-server`에 전달하는 형태입니다. 데이터는 bucket 단위의 time series/event 모델로 저장되며, `aw-webui`가 REST API를 조회해 dashboard와 timeline을 제공합니다.

### 주목 이유
ActivityWatch는 GitHub Stars 17,987개를 보유한 성숙한 productivity 프로젝트로, “privacy-focused”, “cross-platform”, “extensible”이라는 장점이 뚜렷합니다. Windows, macOS, Linux, Android를 지원하고, browser extension과 editor plugin까지 확장 가능한 점이 일반 time tracker와 차별화됩니다. 최근 로컬 우선, 개인정보 보호, 자기 데이터 소유권에 대한 관심이 커지면서 다시 주목받기 좋은 프로젝트입니다.

### 실용성 평가
즉시 사용 가능한 release와 문서가 제공되며, MPL-2.0 라이선스로 상업적·개인적 활용 모두 비교적 부담이 낮습니다. 다만 sync는 아직 WIP이며, 이 저장소는 여러 core component와 official module을 `git submodule`로 묶은 meta-package 성격이 강합니다. 고급 분석이나 커스텀 watcher를 원한다면 REST API, Query API, bucket/event 모델을 이해해야 하므로 초기 학습 비용은 있습니다.

---

## 5. [googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox)

> MCP Toolbox for Databases is an open source MCP server for databases.

- **Stars**: 15,692
- **Language**: Go
- **Topics**: agent, agents, ai, bigquery, clickhouse, cockroachdb, database, elasticsearch, firestore, genai, llm, mcp, mongodb, mysql, oracle, postgresql, redis, server, spanner, tidb
- **License**: Apache-2.0

### 한줄 요약
googleapis/mcp-toolbox는 AI agent, IDE, 애플리케이션이 PostgreSQL, BigQuery, MySQL 등 다양한 데이터베이스에 안전하게 연결하도록 돕는 Go 기반 오픈소스 MCP server입니다.

### 주요 기능
- `list_tables`, `execute_sql` 같은 prebuilt tool로 즉시 데이터베이스 탐색 가능
- `tools.yaml`로 SQL, semantic search, NL2SQL 등 custom tool 정의
- Gemini CLI, Claude Code, Codex 등 MCP-compatible client와 연동
- Python, JS/TS, Go, Java SDK 제공
- connection pooling, IAM auth, OpenTelemetry 기반 metrics/tracing 지원

### 사용 시나리오
개발자가 IDE나 CLI에서 자연어로 스키마를 탐색하거나 SQL을 실행하고, agent가 운영 데이터베이스에 제한된 방식으로 접근해야 할 때 유용합니다. 예를 들어 사내 PostgreSQL 데이터를 조회하는 고객지원 agent, BigQuery 기반 분석 assistant, LangChain/LlamaIndex 애플리케이션의 데이터 tool layer로 활용할 수 있습니다.

### 기술 스택
주 언어는 Go이며 Apache-2.0 라이선스입니다. 서버는 MCP endpoint를 제공하고, 설정은 `tools.yaml` 중심입니다. 지원 DB는 AlloyDB, BigQuery, Cloud SQL, Spanner, Firestore, PostgreSQL, MySQL, Oracle, MongoDB, Redis, Elasticsearch, ClickHouse, Snowflake, Trino 등으로 폭넓습니다. 최신 README 기준 설치 예시는 `v1.5.0`이며, binary, Docker, Homebrew, `npx @toolbox-sdk/server` 실행을 지원합니다.

### 주목 이유
AI agent가 실제 업무 시스템과 연결되는 흐름에서 “안전한 데이터 접근 계층” 수요가 커지고 있습니다. 이 프로젝트는 Stars 15,692개를 기록했고, Google APIs 조직에서 관리하며, MCP 생태계 확산과 함께 agent와 database를 연결하는 표준형 도구로 주목받고 있습니다. Trendshift badge, SDK 다국어 지원, Google Antigravity MCP Store 연동도 성장 신호입니다.

### 실용성 평가
즉시 사용성은 높습니다. prebuilt 모드로 빠르게 시작할 수 있고, production에서는 custom tool로 허용된 쿼리와 파라미터를 제한할 수 있습니다. 다만 데이터베이스 권한, SQL 실행 범위, secret 관리, agent의 오작동 가능성은 별도 통제가 필요합니다. 운영 환경에서는 read-only 계정, toolset 분리, observability 설정을 함께 적용하는 것이 좋습니다.

---
