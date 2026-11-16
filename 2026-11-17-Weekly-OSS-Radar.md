# Weekly OSS Radar - 2026-11-17

> Auto-generated on 2026-11-17 05:02 KST

---

## 1. [getarcaneapp/arcane](https://github.com/getarcaneapp/arcane)

> Modern Docker Management, Designed for Everyone

- **Stars**: 8,615
- **Language**: Go
- **Topics**: compose, container-management, containers, docker, docker-compose, docker-management, go, self-hosted, sveltekit, typescript, web-ui
- **License**: BSD-3-Clause

### 한줄 요약
Arcane은 Docker 컨테이너, 이미지, Compose 프로젝트를 웹 UI로 쉽게 관리할 수 있게 해 주는 셀프호스팅 Docker 관리 도구입니다. 현재 `main` 브랜치는 v3입니다.

### 주요 기능
- Docker 컨테이너·이미지·Compose 프로젝트를 한곳에서 관리하는 현대적인 웹 대시보드
- `docker-compose` 기반 스택 관리 지원
- Crowdin을 통한 커뮤니티 다국어 번역 지원
- Snyk 취약점 스캔 배지와 SBOM(Software Bill of Materials) 공개로 보안 투명성 강조
- `pkg.go.dev`에 Go 모듈(`getarcane.dev/arcane/v3`)로 공개

### 사용 시나리오
- 홈랩이나 소규모 서버에서 CLI 없이 컨테이너 상태를 확인하고 제어하려는 경우
- Docker 초심자나 비개발자 팀원이 Compose 스택을 시각적으로 운영해야 하는 경우
- Portainer 같은 기존 도구를 대체할 가볍고 현대적인 셀프호스팅 UI를 찾는 경우

### 기술 스택
- 백엔드: Go
- 프론트엔드: SvelteKit, TypeScript
- 토픽: `docker`, `compose`, `container-management`, `self-hosted`, `web-ui`
- 라이선스: BSD-3-Clause
- README만으로는 세부 의존성과 내부 아키텍처를 확인할 수 없습니다.

### 주목 이유
Stars는 8,615개입니다. v3 메이저 버전이 `main` 브랜치로 올라오면서 관심이 커진 것으로 보입니다. 셀프호스팅과 홈랩 수요가 늘고, 가볍고 사용하기 쉬운 Docker UI를 찾는 흐름도 배경으로 보입니다. 기능 요청을 Discussions로 옮기고 이슈는 버그 전용으로 운영하는 점에서 프로젝트 관리가 체계적이라는 인상도 줍니다. 스폰서 후원도 받고 있습니다.

### 실용성 평가
- 성숙도: 8천 개 이상의 star, 2.x 릴리스 이력, 공식 문서 사이트(getarcane.app)가 있어 실사용 가능성이 높습니다.
- 주의점: v3가 `main`이라 2.x에서 업그레이드할 때 호환성과 마이그레이션을 먼저 확인해야 합니다. 안정적인 운영이 필요하면 `release/2.x.x`도 선택지입니다.
- Docker 소켓에 접근하는 도구이므로 접근 제어와 네트워크 노출 범위를 신중히 설정해야 합니다.
- README에는 설치법과 기능 상세가 없어서, 자세한 내용은 공식 문서에서 확인해야 합니다.

---

## 2. [DeanChensj/jiangshan-map](https://github.com/DeanChensj/jiangshan-map)

> 江山时序 · 中国历史交互地图时间轴 (403 BCE – Present) | Interactive Historical Atlas of China across 18 dynasties, 198 territory snapshots, ancient-to-modern place genealogy & classical poetry routes

- **Stars**: 6,646
- **Language**: JavaScript
- **Topics**: ancient-china, cartography, china-map, chinese-history, classical-chinese-poetry, digital-humanities, gis, historical-atlas, historical-map, interactive-map
- **License**: GPL-3.0

### 한줄 요약
DeanChensj/jiangshan-map(江山时序)은 기원전 403년부터 현재까지 중국 18개 왕조의 영토 변화를 타임라인으로 탐색하는 인터랙티브 역사 지도책입니다. 현재 Star 6,646개를 받았고, GPL-3.0 라이선스입니다.

### 주요 기능
- **타임라인 영토 변화**: 198개 영토 스냅샷을 제공합니다. 전국칠웅, 삼국, 송·요·금 등 여러 세력이 한 지도에 함께 표시됩니다. 이전 단계의 경계를 점선 "Ghost Boundary Diff"로 보여 주어 영토 증감을 바로 알 수 있습니다.
- **Trace Place**: 고대 도시나 관문을 클릭하면 2,400년 동안의 지명·행정구역 변천과 현장 사건 카드가 열립니다. 장안, 건강 등이 예시입니다.
- **인물 연대기(Person Chronicle)**: 이백, 소식, 현장, 제갈량, 왕양명 등의 행적을 번호 핀으로 지도에 표시합니다. 여러 인물을 겹쳐 비교할 수 있고, 초한쟁패·안사의 난 같은 사건 스토리라인도 제공합니다.
- **지도 위치 맞히기 퀴즈**: 10라운드 동안 고대 지명의 위치를 맞히고, 거리에 따라 점수를 받아 관직 칭호를 얻습니다.
- **공유·임베드**: `?year=&place=&person=` 형태의 딥링크와 `embed=1` iframe 임베드를 지원합니다. 음성 내레이션도 있습니다.

### 사용 시나리오
역사나 고전 시를 공부할 때 소식의 황주 유배지나 한유의 남관(蓝关)이 지금의 어디인지 확인하는 용도로 쓸 수 있습니다. 수업 자료나 블로그, Notion에 iframe으로 넣을 수도 있습니다. GeoJSON(RFC 7946)으로 내보내 Leaflet, MapLibre, QGIS에서 쓰는 것도 가능합니다.

### 기술 스택
- **언어**: JavaScript 기반의 정적 웹앱입니다. 빌드 단계와 의존성이 없습니다. `python3 -m http.server`나 nginx:alpine Docker 이미지로 바로 실행됩니다.
- **데이터**: 지오메트리는 위상 중복을 제거한 VLQ 번들로 저장되어 있습니다. 지형 음영 타일은 AWS Terrain Tiles로 렌더링했습니다.
- **AI 연동**: 의존성 없는 stdio MCP 서버(`scripts/mcp_server.js`)가 `inspect_place`, `inspect_person`, `search_atlas` 3개 도구를 제공합니다. 그 밖에 `llms.txt`, Agent Skill, `window.atlasAPI`, WebMCP도 있습니다.

### 주목 이유
GitHub Trending "Repository of the Day #2"에 올랐고, README에 "1k star 달성" 후기가 있습니다. 시각적으로 완성도가 높고 중국어·영어·일본어 UI를 지원해 바이럴되기 쉬운 형태입니다. 또 LLM이 `year`와 `place` 두 파라미터만으로 좌표 없이 지도를 구동하게 하는 MCP·Agent 친화 설계가 AI 에이전트 트렌드와 맞습니다.

### 실용성 평가
라이브 데모가 있어 바로 체험할 수 있고, 로컬 실행도 간단해 즉시 사용할 수 있습니다. 다만 다음 사항에 주의해야 합니다.
- 경계는 개략적인 근사치일 뿐 측량 기준이 아니므로 학술적 근거로 인용하면 안 됩니다.
- 군·주·부 단위 경계 레이어는 CHGIS V6에서 파생되어 GPL-3.0이 아닌 비영리·학술 목적 한정이며, 재배포가 금지됩니다. GeoJSON 내보내기에서도 기본적으로 제외됩니다.
- 현대 성(省) 경계는 DataV 약관을 따릅니다.
- GeoJSON 내보내기는 1948년까지만 지원합니다.
- 상업적으로 쓰려면 GPL-3.0 조건과 데이터 라이선스를 먼저 확인해야 합니다.

---

## 3. [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)

> Local video editor for coding agents: 42 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.

- **Stars**: 6,529
- **Language**: Python
- **Topics**: agent-skills, ai-agents, audio-processing, captions, claude-code, codex, coding-agent, cursor, ffmpeg, gemini-cli-extension, loudness-normalization, mcp, mcp-server, model-context-protocol, python, subtitles, transcoding, video, video-editing, whisper
- **License**: MIT

### 한줄 요약
`ffmpeg-skill`은 Claude Code, Cursor, Codex 같은 코딩 에이전트가 로컬 FFmpeg로 영상을 편집하고 결과를 스스로 검증하게 해 주는 Agent Skill입니다. 42개 도구와 MCP 서버를 제공합니다.

### 주요 기능
- **42개 FFmpeg 도구**: cut, join, silence 제거, fit(길이·비율 맞춤), 자막/karaoke, overlay, 색 보정(HDR → SDR, LUT), loudness, 멀티캠 등을 지원합니다.
- **기계 판독 가능한 contract**: `contract --json`이 각 도구의 입력 스키마와 필요한 FFmpeg 컴포넌트를 설명합니다. 스키마는 `argparse` 파서에서 자동 생성되는 SPEC 패턴입니다.
- **MCP 서버**: `tools/list`는 기본으로 핵심 12개를 노출합니다. `FFMPEG_SKILL_MCP_FULL=1`을 설정하면 42개 전체를 노출합니다.
- **플랫폼별 납품**: `render.py --template`로 TikTok, Reels, Shorts, YouTube 등 10개 템플릿을 렌더링합니다. 템플릿은 세이프존과 −14 LUFS 기준을 반영합니다.
- **검증 중심 워크플로**: probe → 편집 → check → look.py 컨택트 시트 순서로 진행합니다. 모든 도구가 `--dry-run`, `--plan`, `--json`을 지원합니다.

### 사용 시나리오
- "인터뷰 영상에서 0:45~3:10 구간만 남기고 60초 Reels용으로 만들어 줘"라고 요청하면, 에이전트가 cut → fit(9:16 crop) → export → check를 자동으로 실행합니다.
- 팟캐스트 무음 제거와 loudness 정규화, 숏폼 자막 자동 생성에 쓸 수 있습니다. 업로드하기 꺼려지는 민감한 영상도 로컬에서 처리합니다.
- 폴더 단위 batch 처리나 Final Cut, Resolve, Premiere용 타임라인(FCPXML/EDL/OTIO) 내보내기에도 쓸 수 있습니다.

### 기술 스택
- Python 3.10+ 표준 라이브러리만 사용하며, 외부 Python 의존성은 없습니다. 실제 처리는 `ffmpeg`/`ffprobe`가 맡습니다.
- 배포는 npm(`npx ffmpeg-skill`)으로 하고, MCP는 stdio JSON-RPC 방식입니다.
- 셸 문자열이나 filter graph를 받지 않고 타입이 지정된 argparse 인자만 받습니다.
- 자막 전사는 faster-whisper, parakeet 같은 로컬 엔진을 선택적으로 사용합니다.
- CI에서 FFmpeg 6.1, 7.1, 8, 9를 테스트하며, 라이선스는 MIT입니다.

### 주목 이유
Star가 6,529개로 많고, "코딩 에이전트에 도구를 붙인다"는 Agent Skills와 MCP 트렌드에 정확히 맞습니다. 클라우드나 API 키 없이 로컬에서 동작하고, "실행 후 검증"이라는 설계 원칙을 내세웁니다. 자막 중심의 숏폼 제작 수요도 인기에 한몫합니다. README 안의 데모 GIF도 설득력이 있습니다.

### 실용성 평가
- `ffmpeg`와 `python3`만 있으면 바로 쓸 수 있고, `doctor` 명령으로 환경을 점검할 수 있습니다.
- 테스트, OpenSSF Scorecard, 버전 호환성 관리가 갖춰져 있어 성숙도가 높은 편입니다.
- 주의점:
  - 일부 기능은 FFmpeg 빌드에 `libass`나 `libvidstab` 같은 컴포넌트가 있어야 합니다.
  - 음성 자막은 별도의 음성 인식 엔진이 필요합니다.
  - 무엇을 자를지에 대한 판단은 에이전트의 몫입니다. 이 도구는 자동 reframing이나 하이라이트 판단을 하지 않습니다.

---

## 4. [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)

> Claude Code skills for equity investors and traders — market analysis, technical charting, economic calendars, screeners, and trading strategy development.

- **Stars**: 6,198
- **Language**: Python
- **License**: MIT

### 한줄 요약
tradermonty/claude-trading-skills는 시간이 부족한 개인 투자자가 시장 점검, 리스크 관리, 매매 계획, 저널링을 구조화하도록 돕는 Claude Skills 기반 트레이딩 워크플로 툴킷입니다. 매수·매도 결정을 AI에 맡기지 않고 의사결정 과정을 개선하는 데 목적이 있습니다.

### 주요 기능
- **시장 국면 점검**: `market-breadth-analyzer`, `uptrend-analyzer`, `exposure-coach`로 시장 폭과 상승 참여도를 점수화하고, 순노출 상한을 제시하는 Market Posture 요약을 만듭니다.
- **스윙 후보 발굴**: `vcp-screener`, `canslim-screener`, `breakout-trade-planner` 등으로 Minervini, O'Neil 방식의 후보를 선별합니다.
- **리스크·규율 관리**: `position-sizer`, `drawdown-circuit-breaker`, `pre-trade-discipline-gate`로 포지션 크기를 계산하고 무계획 진입이나 과도한 위험을 차단합니다.
- **트레이드 메모리**: `trader-memory-core`, `signal-postmortem`으로 투자 논지를 기록하고 청산 후 복기합니다.
- **전략 연구**: `backtest-expert`, `edge-pipeline-orchestrator` 등을 제공합니다.
- 스킬 정의는 `skills-index.yaml`에 있고, 5개 운영 워크플로 매니페스트는 `workflows/`에 있습니다.

### 사용 시나리오
- 매일 15분 동안 시장 상태를 확인하고 신규 진입 허용 여부를 판단합니다.
- 주간 장기 포트폴리오와 배당주 점검, 월간 성과 리뷰를 수행합니다.
- 리스크가 허용될 때만 스윙 후보를 찾고 매매 계획을 세웁니다.
- 청산한 거래를 기록하고 규칙을 개선합니다.
- 유료 API가 없어도 공개 CSV와 로컬 파일만으로 5개 스킬 스타터 경로를 쓸 수 있습니다.

### 기술 스택
- 언어는 Python이며 라이선스는 MIT입니다.
- 각 스킬은 `SKILL.md`, 참고 자료, 보조 스크립트로 구성됩니다.
- Python 3.11~3.13을 지원하고, 단독 패키지는 3.9 이상을 지원합니다.
- 외부 연동은 FMP, FINVIZ Elite, Alpaca, yfinance, 공개 CSV 등이며, 일부는 선택 사항입니다.
- Claude 웹 앱용 `.skill` 패키지와 Claude Code용 폴더 설치를 모두 지원합니다. `skillsets/`와 `workflows/`의 YAML 매니페스트를 검증기로 확인합니다.

### 주목 이유
- Stars는 6,198개로, Claude Skills 생태계가 커지는 흐름 속에서 금융 도메인 특화 사례로 주목받고 있습니다.
- 자동매매나 시그널 서비스가 아니라 "사람의 판단을 돕는 프로세스 도구"라는 차별화된 포지셔닝을 택했습니다.
- 일본어와 영어 문서, 샘플 실행 결과, Hermes 에이전트 워크패키지 연계 등 문서화가 충실합니다.

### 실용성 평가
- 오프라인 퀵스타트와 샘플이 있어 진입 장벽이 낮습니다. 대부분의 스킬이 production 상태이고 일부는 beta입니다.
- 스크리너 다수는 FMP API가 필수라서 유료 구독이 필요할 수 있습니다. 포트폴리오 리뷰는 Alpaca 연동이 필요합니다.
- 투자 자문이 아니며 원금 손실 위험이 있고, 모든 판단과 책임은 사용자에게 있습니다.
- 스킬 수가 많아 처음에는 권장 워크플로부터 시작하는 것이 좋습니다.

---

## 5. [Tencent/LoopForge](https://github.com/Tencent/LoopForge)

> Self-hosted workflows for coding-agent delivery. Orchestrate CodeBuddy, Codex and Claude Code with scripts and human approval gates. Includes Local workflows for coding assistants.

- **Stars**: 2,297
- **Language**: Go
- **Topics**: agent-orchestration, agentic-workflow, ai-agents, ai-coding, claude-code, code-review, codebuddy, codex, coding-agents, cursor, developer-tools, human-on-the-loop, llm, mcp, multi-agent, sdlc, self-hosted, sop, workflow-automation, workflow-engine
- **License**: NOASSERTION

### 한줄 요약
Tencent/LoopForge는 CodeBuddy, Codex, Claude Code 같은 코딩 에이전트 CLI를 Docker 샌드박스에서 역할·스크립트·사람 승인 게이트(SOP)로 오케스트레이션하는 셀프호스팅 소프트웨어 전달 워크스페이스입니다.

### 주요 기능
- **Main Bot 채팅 워크벤치**: 요청하면 Docker 샌드박스를 열고 레포를 체크아웃해 프로젝트 역할에 위임한 뒤 PR까지 생성합니다.
- **SOP 엔진**: Agent, Script, Human gate, Sub-SOP, Preview build 노드를 시각 캔버스에서 설계합니다. 실패 시 이전 단계로 되돌리는 재작업 엣지와 버전 관리를 지원합니다.
- **역할(Role) 분리**: 계획·구현·리뷰·테스트마다 프롬프트, executor, 모델, Skills, MCP 도구를 따로 지정합니다.
- **실행 추적**: 노드 상태, 툴 트레이스, 로그, 아티팩트, "Needs review" 인박스, 토큰·비용 집계를 제공합니다.
- **LoopForge Local**: `npx -y loopforge-cli@latest install claude` 한 줄로 서버 없이 기존 코딩 어시스턴트에 워크플로를 설치합니다.

### 사용 시나리오
팀이 요구사항마다 설계→구현→독립 리뷰→테스트→사람 승인 순서를 고정해 일관되게 배포하고 싶을 때 쓸 수 있습니다. 버그 수정 SOP로 PR을 자동 생성하거나, 채팅으로 빠르게 탐색한 뒤 검증된 방식을 SOP로 저장하는 식입니다. 개인 개발자는 Local 에디션을 IDE나 CLI 안에서 쓸 수 있습니다.

### 기술 스택
- 백엔드 언어는 Go입니다. 소스 개발 시 Go 1.26.11+가 필요합니다.
- MySQL, Docker Compose, GHCR 릴리스 이미지를 사용합니다.
- 10종 코딩 에이전트 CLI(CodeBuddy, Codex, Claude Code, OpenCode, Cursor CLI, Antigravity, Kimi Code, Pi, DeepSeek Harness, ZCode)를 executor로 지원합니다.
- GitHub 연동, MCP, OpenAPI 기반 HTTP API를 제공합니다.

### 주목 이유
- Star가 2,297개이고 Trendshift 배지가 달려 있습니다.
- Tencent가 공개했습니다.
- 에이전트가 "한 번 실행하면 결과가 들쭉날쭉한" 문제를 SOP와 human-on-the-loop로 풀려는 흐름과 맞습니다. 멀티 에이전트 오케스트레이션과 에이전트 거버넌스에 대한 관심 증가가 배경입니다.

### 실용성 평가
- `./start.sh` 한 번으로 설치되고, API 키 없이 스크립트+승인 데모를 체험할 수 있어 진입장벽이 낮습니다.
- 다만 Docker 소켓 접근 권한이 필요해 신뢰된 팀 환경에만 적합하며, 멀티테넌트에는 맞지 않습니다.
- 기본값이 전체 인터페이스(0.0.0.0:8090) 리슨이므로 HTTPS와 접근 제한이 필수입니다.
- 모델 비용은 별도이고, 채팅 워크벤치 UI는 현재 중국어입니다.
- 라이선스는 README상 MIT지만 GitHub 메타데이터는 NOASSERTION이어서 확인이 필요합니다.
- 일부 executor는 첫 사용 시 설치가 필요합니다.

---
