# Weekly OSS Radar - 2026-12-12

> Auto-generated on 2026-12-12 05:02 KST

---

## 1. [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI)

> Private AI agents for highly regulated teams, and for anyone who wants AI on their own computer. Open-source Python agent framework that runs fully offline.

- **Stars**: 10,013
- **Language**: Python
- **Topics**: agents, ai, ai-agent-framework, ai-agent-sdk, ai-agents, ai-agents-sdk, aiagents, air-gapped, framework, llm, multi-agent, multi-agent-system, multi-agents, on-premise, openclaw, private-ai, python, regulated-industries, self-hosted
- **License**: MIT

### 한줄 요약
PraisonAI는 외부 클라우드 없이 로컬 모델(Ollama 등)만으로도 완전 오프라인에서 동작하는 MIT 라이선스 Python 멀티 에이전트 프레임워크입니다. 금융·의료처럼 규제가 엄격한 팀을 겨냥한 "Private AI"도 함께 내세웁니다.

### 주요 기능
- **멀티 에이전트 오케스트레이션**: `AgentFlow`의 route, parallel, loop, repeat와 handoffs, `AgentTeam`(순차·계층·워크플로)을 지원합니다.
- **MCP 양방향 지원**: 에이전트가 stdio, SSE, HTTP, WebSocket로 MCP 서버를 사용합니다. `praisonai-mcp`는 85개 도구를 22개 클라이언트(Cursor, Claude Desktop 등)에 제공합니다.
- **Bot Gateway**: Telegram, Discord, Slack, WhatsApp 등 10개 채널에 에이전트를 연결합니다.
- **메모리·RAG·가드레일**: 의존성 없이 메모리를 쓸 수 있고, doom-loop 감지, 승인 게이트, 예산 상한을 제공합니다.
- **샌드박스 실행**: Docker, E2B, Modal 등으로 도구 실행 환경을 분리합니다(`tools_run_on=`).

### 사용 시나리오
- 고객 데이터를 외부로 보낼 수 없는 은행·보험·병원에서 사내 서버의 Llama, Qwen, Gemma 모델로 업무를 자동화합니다.
- 코드 수정·PR 작성을 맡기는 터미널 코딩 에이전트(`praisonai-code`)와 PraisonAI Ship(초안 PR만 생성, 병합은 사람이 수행)으로 개발 흐름을 자동화합니다.
- Cursor나 Claude Desktop에서 `praisonai-mcp connect cursor` 한 줄로 에이전트를 연결합니다.
- YAML만으로 노코드 워크플로를 구성합니다.

### 기술 스택
Python 기반이며, 핵심 패키지는 `praisonaiagents`(경량 코어)와 `praisonai`(CLI·통합)입니다. 그 위에 bot, code, mcp, train 패키지가 모듈로 붙는 구조입니다. LLM 호출은 100개 이상의 모델·24개 provider(OpenAI, Anthropic, Gemini, Ollama, vLLM 등)를 지원합니다. 영속성은 PostgreSQL, MySQL, SQLite, MongoDB, Redis 등을 지원합니다. OpenTelemetry 텔레메트리와 JS/TS SDK(`npm install praisonai`), 데스크톱 앱도 있습니다.

### 주목 이유
현재 star는 10,013개이고, 누적 다운로드는 2M+, 최근 1년 릴리스는 600+, 기여자는 80+명입니다. 데이터 주권과 온프레미스 AI 수요가 커지는 가운데, 2027년 1월 6일부터 OpenAI가 신규 self-serve 파인튜닝을 중단합니다. 그래서 자체 보유 오픈 모델로 옮기려는 흐름과 맞물려 주목받고 있습니다. 또한 MCP 생태계 확산, 에이전트 스택을 5계층(Prompt, Context, Harness, Loop, Graph)으로 정리한 접근, 로컬 샌드박스 대신 원격 샌드박스로 실행하는 흐름과도 맞닿아 있습니다.

### 실용성 평가
`pip install praisonai`와 몇 줄의 코드로 바로 시작할 수 있고, Ollama를 쓰면 API 키 없이 동작합니다. 문서와 예제도 풍부하며 릴리스 주기가 빠릅니다. 다만 몇 가지 주의할 점이 있습니다.
- 핵심 차별점인 Private AI(Watch, Test, Hand over, Roll back, Record 단계로 작업을 자체 AI로 넘기는 기능)는 아직 early access입니다.
- 기능 범위가 넓고 패키지가 많아 학습 곡선이 있고, 잦은 릴리스로 API가 바뀔 수 있습니다.
- 도구 함수에서 `eval`이나 `subprocess`를 쓰는 것은 보안상 위험하므로 피해야 합니다.
- 로컬 모델의 성능은 하드웨어에 좌우됩니다.

---

## 2. [weave-os/router](https://github.com/weave-os/router)

> Model router for agentic systems. Routes every prompt to the right model in <50ms. Cut costs 40-70% with just an endpoint change.

- **Stars**: 5,970
- **Language**: Go
- **Topics**: agentic-coding, ai-gateway, anthropic, claude-code, codex, model-router, openai-compatible
- **License**: Apache-2.0

### 한줄 요약
Weave Router는 Anthropic·OpenAI·Gemini API 요청마다 최적의 모델을 자동 선택해 주는 Go 기반 모델 라우터 프록시로, 엔드포인트만 바꿔도 비용을 40~70% 줄인다고 주장합니다.

### 주요 기능
- HMM 분류기 정책으로 프롬프트마다 활성화된 모델 중 적합한 모델을 50ms 미만에 선택
- Anthropic Messages, OpenAI Chat Completions/Responses, Gemini API 호환, 스트리밍·tool call·vision 지원
- `npx @weave-os/router` 설치기로 Claude Code, Codex, Copilot, opencode, pi 설정을 자동화하며 `off`/`on`/`--uninstall`로 전환 가능
- `POST /v1/route`로 실제 호출 없이 라우팅 결정만 확인
- 셀프호스팅 시 대시보드(`/ui`), Postgres 기반 키·사용량 관리, OpenTelemetry 트레이싱 제공

### 사용 시나리오
코딩 에이전트(Claude Code, Codex 등)를 많이 쓰는 개발자나 팀이 단순 작업은 저렴한 모델로, 복잡한 작업은 고성능 모델로 보내 비용을 절감할 때 유용합니다. 자체 애플리케이션의 LLM 게이트웨이로도 쓸 수 있습니다. 보안상 프롬프트를 외부로 보내기 어려우면 `make full-setup`으로 직접 운영할 수 있고, Cursor는 공개 접근 가능한 URL이 필요합니다.

### 기술 스택
Go 1.26 이상, Docker Compose, Postgres, HMM 정책 사이드카(기본 임베딩은 Google API), 설치기는 Node 18+ 기반입니다. 멀티 레플리카 환경에서는 캐시 무효화에 Pub/Sub가 필요합니다. 라이선스는 Apache-2.0(`router-v0.2.24`부터 적용)입니다.

### 주목 이유
Claude Code와 Codex 같은 에이전트형 코딩 도구가 확산되면서 토큰 비용이 부담이 되었고, 모델 라우팅으로 비용을 줄이려는 수요가 커졌습니다. 현재 star가 5,970개이며, OpenAI 호환 엔드포인트만 교체하면 되는 낮은 도입 장벽도 인기 요인으로 보입니다.

### 실용성 평가
호스팅 버전은 설치기 한 줄로 바로 쓸 수 있어 도입이 쉽습니다. 다만 README가 가장 좋은 경험으로 권하는 관리형 서비스는 프롬프트가 Weave 서버를 거치므로 보안과 의존성을 고려해야 합니다. 셀프호스팅용 HMM은 학습·온라인 러닝이 빠진 고정 버전이고, 기본 로컬 구성은 스텁 분류기라 실제 라우팅 품질은 `make up-hmm` 설정 후에 확인해야 합니다. 비용 절감률(40~70%)은 자체 주장이므로 직접 검증하는 것이 좋습니다.

---

## 3. [ShayanAbbas1/dbdelve](https://github.com/ShayanAbbas1/dbdelve)

> Fast and lightweight DB Client made in Rust and GPUI.

- **Stars**: 2,445
- **Language**: Rust
- **Topics**: database, dbclient, developer-tools, gpui, linux, local-first, macos-app, mariadb, mongodb, mssql-database, mssqlserver, mysql, odbc, postgresql, redis, rust, snowflake, sql, sqlite, windows
- **License**: GPL-3.0

### 한줄 요약
DBDelve는 Rust와 GPUI로 만든 빠르고 가벼운 네이티브 크로스플랫폼 멀티 엔진 DB 클라이언트로, Electron과 JVM 없이 동작하는 GPL-3.0 오픈소스입니다.

### 주요 기능
- Postgres, MySQL, MariaDB, SQLite, DuckDB, Snowflake, SQL Server, MongoDB, Redis, ClickHouse를 지원합니다. ODBC 브리지를 통해 Oracle, Db2, BigQuery 등도 연결할 수 있습니다.
- 셀을 수정하면 실행 전에 `UPDATE` 문을 미리 보여 줍니다. 연결별로 읽기 전용, 읽기·쓰기, 전체 권한 모드를 지정할 수 있고, 위험한 작업은 먼저 확인을 요청합니다.
- 스키마를 인식하는 자동완성과 FK 기반 JOIN 조건 제안, 실행 계획(Explain) 시각화, 잘못된 행 추정치 경고를 제공합니다.
- CSV·TSV·JSON 임포트를 지원하고, CSV·Excel·Parquet 파일을 드롭하면 DuckDB 인메모리로 바로 쿼리할 수 있습니다.
- 시스템 `ssh`를 사용하는 SSH 터널, AWS SSM, SOCKS5/HTTP 프록시, IAM 단기 토큰 인증을 지원합니다. DBeaver·TablePlus 연결 가져오기와 테마 커스터마이징도 됩니다.

### 사용 시나리오
운영 DB와 스테이징 DB를 오가는 개발자나 DBA가 연결별 색상과 권한 모드로 실수를 줄이면서 쓸 수 있습니다. 수백만 행 테이블을 조회하거나 로컬 데이터 파일을 빠르게 SQL로 탐색할 때도 유용합니다. DBeaver가 무겁게 느껴지는 환경에서 대안으로 쓸 수 있습니다.

### 기술 스택
Rust와 GPUI(Zed 에디터의 GPU 가속 UI 프레임워크)로 작성했습니다. macOS(Apple Silicon), Linux(x86_64/aarch64), Windows(x86_64)를 지원하고 Homebrew, AUR, Nix flake, AppImage로 설치할 수 있습니다. 텔레메트리가 없고 업데이트 확인만 합니다(끌 수 있음).

### 주목 이유
Star가 2,445개이고 "Electron·JVM 탈피, 네이티브 고성능 도구" 트렌드와 맞닿아 있습니다. 자체 벤치마크(0.3.6, M1 Pro)에서는 DBeaver 25.3.1 대비 실행 1.1초 대 5.2초, 유휴 메모리 133MB 대 606MB, 1,000행 쿼리 0.21초 대 1.96초로 앞섭니다. 모든 기능을 무료로 유지하겠다고 밝힌 점도 호응을 얻은 것으로 보입니다.

### 실용성 평가
설치가 간편하고 지원 DB 범위가 넓어 바로 써 볼 만합니다. 다만 버전이 0.3.x대라 DBeaver 같은 기존 툴과의 기능 동등성은 아직 진행 중입니다. macOS 앱은 notarize되지 않았고, Windows는 x86_64만 지원합니다. GPL-3.0이라 상용 코드에 통합할 때는 라이선스를 확인해야 합니다. 벤치마크는 개발자가 직접 측정한 값이므로 환경에 따라 다를 수 있습니다.

---

## 4. [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)

> MiniMax Code: Delivering Intelligence Under Cost and Attention Constraints

- **Stars**: 3,297
- **Language**: TypeScript
- **Topics**: coding-agents, harness, minimax
- **License**: MIT

### 한줄 요약
MiniMax Code(`mcode`, v0.8.5)는 터미널 TUI, 헤드리스 CLI, TypeScript·Python SDK, ACP 서버를 하나의 로컬 런타임으로 묶은 MIT 라이선스 오픈소스 코딩 에이전트 하네스입니다.

### 주요 기능
- **PTC(`run_code`)**: QuickJS WebAssembly 샌드박스에서 JavaScript로 `read`, `grep`, `web_fetch` 호출을 일괄 처리하고, 결과를 요약해 컨텍스트에 넣습니다.
- **캐시 친화적 컨텍스트 관리**: 자동 compaction이 유용한 명령과 막다른 길 정보를 보존합니다. `/context`, `/fork`, `/rewind`로 히스토리를 조작할 수 있습니다.
- **멀티 에이전트와 Bunny 코디네이터(Preview)**: `explore`, `worker`, `verifier` 서브에이전트와 최대 24시간 백그라운드 작업을 지원합니다. Bunny는 SQLite 기반 작업 원장과 `/space`, `/library`를 제공합니다.
- **다양한 모델 연결**: MiniMax 계정 또는 OpenAI·Anthropic·Gemini 4개 프로토콜 BYOK를 지원하고, 멀티모달 입력도 처리합니다.
- **확장성**: MCP OAuth, `tool_search`, Plugin V1, Hooks, OS 샌드박싱을 제공합니다.

### 사용 시나리오
터미널에서 버그 수정이나 리팩터링을 맡기거나, CI에서 `mcode exec`와 `mcode exec review`로 자동 코드 리뷰를 돌릴 수 있습니다. Node.js·Python 서비스에 SDK로 에이전트를 내장할 수도 있고, Zed나 JetBrains 같은 ACP 호환 에디터에 연결해 쓸 수도 있습니다.

### 기술 스택
TypeScript 기반 pnpm 모노레포입니다(Node.js 22.19+/24.2+/25/26, pnpm 9.12.0). 구조는 TUI/exec/ACP → CliService → 로컬 런타임 → 에이전트 서비스 → 모델·샌드박스 도구입니다. 저장소는 SQLite이고, `third_party/pi-mono`를 기반으로 합니다.

### 주목 이유
기술 보고서(arXiv:2612.13801)가 근거입니다. 같은 M4 체크포인트로 8개 하네스를 230개 과제에서 비교했더니, 점수는 비슷해도 과제당 토큰 비용은 약 3배 차이가 났다고 합니다. MiniMax Code는 Claude Code와 비슷한 품질을 **토큰 57% 절감**으로 달성했다고 주장합니다. 모델이 아니라 하네스 효율(토큰·주의력·레버리지)을 내세운 점이 트렌드와 맞고, 현재 Star는 **3,297개**입니다.

### 실용성 평가
설치 스크립트와 npm으로 바로 쓸 수 있고, BYOK 덕분에 MiniMax 계정 없이도 사용할 수 있어 진입 장벽이 낮습니다. 다만 Bunny는 Preview 단계라 공개 빌드에서는 기본 비활성이고, 소스 빌드나 설정이 필요합니다. 외부 PR은 협력자만 가능하며, 데스크톱 앱 UI 소스는 포함되지 않습니다. 버전이 0.8.5라 아직 초기 단계이고, 효율 수치는 자체 보고서 기준이므로 독립 검증이 필요합니다.

---

## 5. [foqos-community/foqos](https://github.com/foqos-community/foqos)

> Foqos allows you to lock apps behind the tap of a NFC tag or scan of a QR code. Free and open source alternative to Brick, Opal, ScreenZen, Unpluq, Scrolly, Blok and more!

- **Stars**: 984
- **Language**: Swift
- **Topics**: ios-app, productivity, swiftui
- **License**: MIT

### 한줄 요약
Foqos는 Apple Screen Time API로 앱과 웹사이트를 차단하고, NFC 태그나 QR 코드를 스캔해야 차단을 해제할 수 있는 무료 오픈소스(MIT) iOS 앱 블로커입니다. Brick, Opal, Unpluq 같은 유료 앱의 대안을 표방합니다.

### 주요 기능
- Screen Time API 기반의 앱·웹사이트 차단과 루틴별 커스텀 프로필
- NFC 태그와 QR 코드·바코드로 세션을 시작하고 종료
- 타이머, Pause Timer, Temporary Access 등 12가지 차단 전략(`NFCBlockingStrategy`, `QRTimerBlockingStrategy` 등)
- Live Activities, 위젯, App Intents, Siri 음성 명령, iOS Shortcuts 연동
- 세션 기록, 집중 streak, 프로필 인사이트 제공. 데이터는 로컬에만 저장하고 계정, 광고, 분석, 구독이 없습니다.

### 사용 시나리오
책상이나 침대 옆에 NTAG213 NFC 태그를 두고, 스캔해야만 SNS 차단이 풀리게 할 수 있습니다. 공부나 업무 시간에는 타이머 세션을 쓰고, 급할 때만 NFC나 QR로 일찍 해제하는 식입니다. QR 코드는 무료로 출력해 쓸 수 있습니다. 25mm NFC 태그용 3D 프린팅 브릭·키체인 디자인도 제공합니다.

### 기술 스택
- Swift 5.9+, SwiftUI, SwiftData
- Family Controls, Managed Settings, Device Activity, Core NFC, CodeScanner, ActivityKit, WidgetKit, App Intents, BackgroundTasks
- 메인 앱과 Widget, DeviceMonitor, ShieldAction, ShieldConfig 확장으로 구성된 멀티 타깃 구조
- 최소 iOS 17.6, 빌드와 린트는 `Makefile`로 관리하며, Mac 버전은 Sparkle과 notarized DMG로 배포합니다.

### 주목 이유
Star는 984개이고 사용자는 10만 명 이상으로 알려져 있습니다. 디지털 디톡스와 "물리적 마찰" 기반 집중 도구 수요가 커지는 가운데, 하드웨어를 사야 하거나 구독료가 드는 유료 앱의 무료 대안이라는 점이 눈에 띕니다. 최근 Pause Timer, Temporary Access, Siri 지원, Mac 릴리스 등 기능이 빠르게 확장되고 있습니다.

### 실용성 평가
App Store에서 바로 설치해 쓸 수 있어 일반 사용자에게는 성숙도가 높습니다. 직접 빌드하려면 Apple Developer 계정과 Screen Time·NFC entitlement가 필요합니다. 메인테이너 한 명이 여가 시간에 운영해서 개별 지원은 제한적이고, 이슈 응답이나 수정이 보장되지 않습니다. iOS 전용이라 Android 사용자는 Switchly나 Lock 같은 다른 앱을 써야 합니다.

---
