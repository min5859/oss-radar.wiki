# Weekly OSS Radar - 2026-11-10

> Auto-generated on 2026-11-10 05:03 KST

---

## 1. [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)

> LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。  LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashboard, automated notifications, and cost-free scheduled runs.

- **Stars**: 68,723
- **Language**: Python
- **Topics**: a-stock, ai-agent, aigc, llm, quant, quantitative-finance, quantitative-trading
- **License**: MIT

### 한줄 요약
`ZhuLinsen/daily_stock_analysis`는 LLM으로 A주·홍콩·미국·일본·한국·대만 시장의 관심 종목을 매일 분석하고, 그 결과를 "결정 대시보드"로 메신저와 이메일에 자동 푸시하는 Python 기반 주식 분석 시스템입니다. (Star 68,723, MIT 라이선스)

### 주요 기능
- **AI 결정 리포트**: 핵심 결론, 점수, 추세, 매수·매도 가격대, 리스크 경고, 촉매 요인, 체크리스트를 생성합니다.
- **다중 시장 데이터 통합**: 시세, K라인, 기술 지표, 뉴스, 공시, 펀더멘털과 ETF를 다룹니다.
- **Web/데스크톱 워크벤치**: 수동 분석, 작업 진행 상황, 이력 리포트, 백테스트, 보유 종목 관리, 설정 관리, 다크 테마를 지원합니다.
- **Agent 전략 질의**: 이동평균, 찬론(缠论), 파동 이론 등 내장 전략 15종으로 다중 턴 질의를 지원합니다.
- **자동 푸시**: 기업 WeChat, Feishu, Telegram, Discord, Slack, 이메일로 보냅니다.

### 사용 시나리오
- 개인 투자자가 관심 종목을 매일 장 마감 후 자동으로 점검합니다.
- GitHub Actions에 Fork해 서버 없이 평일 18:00(KST 기준 아닌 베이징 시간)에 정기 실행합니다.
- 팀이나 커뮤니티 채널에 일일 시황 리뷰와 종목 요약을 공유합니다.
- 이미지, CSV, Excel로 종목을 일괄 가져와 분석합니다.

### 기술 스택
- **언어**: Python 3.10 이상, FastAPI 서버와 Web UI를 사용합니다.
- **LLM**: Gemini, OpenAI 호환 API, DeepSeek, Claude, 通义千问, Ollama 등을 지원합니다.
- **시세 소스**: AkShare, Tushare, Pytdx, Baostock, YFinance, Longbridge.
- **뉴스 검색**: SerpAPI, Tavily, Bocha, Brave, SearXNG 등.
- **배포**: GitHub Actions, Docker, 로컬 스케줄러를 지원합니다.

### 주목 이유
Trendshift의 "Python 일간 1위"에 올랐고 HelloGitHub에도 소개됐습니다. 스타가 약 6.9만 개로 크게 늘었습니다. LLM 에이전트를 금융 분석에 적용하는 흐름과 "서버 없이 무료로 자동 실행"이라는 낮은 진입 장벽이 맞물린 결과로 보입니다. arXiv 논문 배지도 달려 있습니다.

### 실용성 평가
- **장점**: Fork 후 Secrets만 설정하면 약 5분 만에 동작합니다. MIT 라이선스이고 문서와 Docker, CI가 갖춰져 있어 성숙도가 높습니다.
- **주의점**: 무료 시세 소스는 속도 제한과 API 변경에 영향받아 안정성이 보장되지 않습니다. 안정적으로 쓰려면 Tushare나 Longbridge 토큰이 필요합니다. 문서와 UI는 중국어 중심입니다. LLM과 뉴스 API 비용이 들 수 있습니다. 투자 조언이 아닌 학습·연구용이라고 명시돼 있습니다.

---

## 2. [garrytan/gbrain](https://github.com/garrytan/gbrain)

> Garry's Opinionated OpenClaw/Hermes Agent Brain

- **Stars**: 32,062
- **Language**: TypeScript
- **License**: MIT

### 한줄 요약
garrytan/gbrain은 YC CEO Garry Tan이 만든 MIT 라이선스 오픈소스로, Claude Code·Codex·OpenClaw·Hermes 같은 AI 에이전트에 출처가 붙은 영속 메모리와 지식 그래프, 그리고 인용이 달린 합성 답변을 제공하는 "에이전트 브레인"입니다.

### 주요 기능
- **키 없이 시작하는 메모리**: 명시적 사실을 출처와 함께 저장하고, 정정·철회할 수 있습니다. 기본은 PGLite와 키워드 검색이며, 시맨틱 검색은 선택입니다.
- **`gbrain think` 합성 레이어**: 관련 페이지 목록을 반환하는 대신, 인용이 달린 답변과 "브레인이 아직 모르는 것"(gap analysis)을 함께 제공합니다.
- **타입 지정 지식 그래프**: 자동 링크 추출로 관계를 저장하고 BFS로 탐색합니다. BrainBench 관계 질문에서 R@5가 0.6626에서 0.7241로 향상되었다고 합니다.
- **MCP 및 멀티 에이전트 연동**: `gbrain mcp expose`로 Tailscale 상에 공개하고, 여러 클라이언트가 같은 메모리를 공유합니다.
- **dream cycle**: 야간에 인물 중복 제거, 인용 수정, 모순 탐지를 수행합니다.

### 사용 시나리오
- 미팅 전에 "Alice에 대해 알아야 할 것"을 물어 미결 사항까지 정리된 브리핑을 받습니다.
- 코딩 에이전트에 영속 메모리를 붙여 세션이 바뀌어도 맥락을 유지합니다.
- 팀 단위 company brain을 구축하거나, 이메일·캘린더·Slack·음성 통화를 수집해 자동으로 enrichment 합니다.

### 기술 스택
- TypeScript, Bun 1.4.4 이상이 필요하며, npm이 아닌 `bun install -g github:garrytan/gbrain#stable`로 설치합니다.
- 엔진은 PGLite(약 5만 페이지까지)와 Postgres+pgvector 두 가지이며, `BrainEngine` 계약을 공유합니다.
- 임베딩은 Voyage(기본), OpenAI, Ollama 등을 지원하고, CLI와 MCP는 하나의 operation registry를 씁니다.
- Markdown repo가 원본이고 DB는 재구축 가능한 인덱스입니다.

### 주목 이유
- Stars가 **32,062**입니다. 개발자의 인지도가 높고, 155,795 페이지, 24,589명, 5,340개 회사, 66개 cron job이라는 실사용 규모를 공개했습니다.
- 에이전트 장기 메모리, MCP, 에이전트 간 공유라는 현재 트렌드와 맞닿아 있습니다. Grok Bot, Muse, Codex 등 여러 하네스를 지원하고 호스팅 버전(gbrain.io)도 있습니다.

### 실용성 평가
- 키 없이 `gbrain init --pglite --no-embedding`으로 바로 시작할 수 있어 진입 장벽이 낮습니다.
- 다만 기능 범위가 매우 넓고 문서가 방대해 학습 비용이 있습니다. 24시간 enrichment에는 8GB 이상 RAM과 별도 API 비용이 필요합니다.
- 클라우드 임베딩이나 합성 사용 시 텍스트가 외부로 전송될 수 있고, 공유 환경에서는 접근 경계를 꼼꼼히 확인해야 합니다. Markdown export는 전체 DB 백업이 아닙니다.
- 성능 수치는 자체 벤치마크이고 Garry의 주관이 강하게 반영된 도구라, 도입 전 검증이 필요합니다.

---

## 3. [mg-chao/snow-shot](https://github.com/mg-chao/snow-shot)

> Snow Shot is free, open-source screenshot software and a screen recording tool for Windows and macOS, with annotation, scrolling screenshots, offline OCR and image pinning. 免费开源截图软件，支持截图标注、滚动长截图、离线 OCR、贴图与录屏。

- **Stars**: 6,846
- **Language**: C++
- **Topics**: image-annotation, image-viewer, macos, ocr, productivity, screen-capture, screen-recorder, screenshot, screenshot-tool, scrolling-screenshot, tools, windows
- **License**: NOASSERTION

### 한줄 요약
**Snow Shot**은 Windows와 macOS에서 쓸 수 있는 무료 오픈소스 스크린샷·화면 녹화 도구로, 주석 편집, 스크롤 캡처, 오프라인 OCR, 이미지 핀 기능을 제공합니다.

### 주요 기능
- **캡처**: 영역 선택, 활성 창, 현재 모니터, 지연 캡처, 스크롤 롱 스크린샷을 지원합니다.
- **주석**: 화살표, 도형, 텍스트, 번호, 하이라이트, 블러를 지원하며 기존 이미지도 편집할 수 있습니다.
- **핀(Pin)**: 이미지와 클립보드 내용을 다른 창 위에 고정하고 정리·복원할 수 있습니다.
- **OCR/QR**: 로컬 OCR과 QR 인식을 지원하고, 선택적으로 온라인 번역·표 인식·AI 변환을 쓸 수 있습니다.
- **화면 녹화**: 시스템·마이크 오디오를 포함하며 영상, GIF, APNG, WebP로 내보냅니다.

### 사용 시나리오
- 버그 리포트나 튜토리얼 문서에 화살표와 번호가 달린 스크린샷을 만들 때 씁니다.
- 긴 웹페이지나 채팅을 스크롤 캡처할 때 씁니다.
- 참고 자료를 핀으로 띄워 놓고 작업할 때 씁니다.
- 이미지 속 텍스트를 오프라인으로 추출할 때 씁니다.
- 짧은 GIF 데모를 녹화할 때 씁니다.
- 선택 기능인 MCP 연동으로 AI 클라이언트가 Snow Shot 도구를 호출하게 할 수도 있습니다.

### 기술 스택
- **C++ / Qt**와 **Rust**를 함께 사용합니다. 저장소 주 언어는 C++입니다.
- OCR 모듈은 서브모듈로 분리되어 있습니다.
- 지원 환경은 Windows x64/ARM64와 macOS 15+입니다.
- 배포는 WinGet, Scoop, Homebrew, 설치 파일, 포터블 ZIP으로 합니다.
- 전체 버전인 Snow Shot과 경량 버전인 Snow Shot Mini가 있습니다. Mini는 OCR 모델을 온디맨드로 내려받습니다.
- 라이선스는 GPL-3.0-or-later이며, GitHub 메타데이터에는 NOASSERTION으로 표시됩니다.

### 주목 이유
- 현재 **6,846 stars**를 기록하고 있습니다.
- 무료 오픈소스이면서 스크롤 캡처, 오프라인 OCR, 녹화까지 한 앱에 담았습니다. 유료 도구인 Snagit 등의 대안으로 주목받는 것으로 보입니다.
- MCP 연동 등 AI 워크플로 흐름을 반영했습니다.
- 최신 릴리스 버전 번호는 README에 명시되지 않았습니다.

### 실용성 평가
- 설치 파일과 패키지 매니저로 바로 쓸 수 있고, 핵심 기능은 로컬에서 동작해 프라이버시 면에서 유리합니다.
- 번역, 고급 인식, AI 변환, 클라우드 업로드는 외부 서비스를 사용하므로 데이터 전송에 유의해야 합니다.
- macOS에서는 권한 설정이 필요하고, Homebrew 설치 시 로컬 서명과 Keychain 접근을 요청할 수 있습니다.
- 기여는 버그 수정 PR 위주로만 검토합니다.
- Linux는 지원하지 않습니다.

---

## 4. [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)

> See how your app actually fits together. An interactive, plain-English map of your codebase, drawn by Claude or Codex.

- **Stars**: 3,341
- **Language**: JavaScript
- **Topics**: ai-coding, architecture-diagram, claude, claude-code, claude-code-plugin, codebase-visualization, codex, codex-plugin, developer-tools, onboarding, openai, vibe-coding
- **License**: MIT

### 한줄 요약
haydenschmitty/floorplan은 Claude Code 또는 Codex가 코드베이스를 읽고, 각 부분·파일·웹 요청에 쉬운 이름을 붙여 연결 관계를 인터랙티브 지도로 그려 주는 플러그인입니다. (v0.6.3, MIT, ★3,341)

### 주요 기능
- **줌 단위 지도**: 앱 전체에서 파트, 파일 그룹, 파일, endpoint까지 더블클릭으로 내려가며 각 요소의 의존 관계를 확인합니다.
- **레포 간 연결 추적**: import를 따라가고, 프론트엔드의 웹 요청을 서버 endpoint와 매칭합니다. 별도 레포에 있어도 매칭됩니다.
- **Ask the map / Start from a screen**: 질문에 답과 관련 요소만 담은 미니맵을 돌려주고, 특정 화면 뒤의 요청·서버 코드·DB·외부 서비스를 보여줍니다.
- **Health check**: 코드에 박힌 키, 공개된 Supabase 테이블, 열린 Firebase 규칙, 위조 가능한 Stripe webhook, 인증 없는 endpoint를 찾고 수정 프롬프트를 제공합니다. 감사(audit)를 대신하지는 못합니다.
- **Recent work / Blueprint**: AI가 방금 바꾼 카드를 초록색으로 표시하고, PRD로 아직 없는 앱의 계획 지도도 만듭니다.

### 사용 시나리오
- AI(vibe coding)로 만든 앱의 구조를 코드를 읽지 않고 파악할 때
- 신규 팀원 온보딩, 변경 영향 범위 확인("users 테이블을 바꾸면 무엇이 깨지나")
- AI가 수정한 부분을 리뷰하거나 배포 전 기본 보안 실수를 점검할 때
- Export로 HTML 한 파일을 만들어 팀에 공유할 때

### 기술 스택
- 순수 Node.js(18+)로, 의존성이 0개이고 설치 스크립트·hook·MCP 서버가 없습니다.
- 스크립트가 스캔·파싱·매칭·레이아웃을 맡고, LLM이 파트 이름과 설명을 담당합니다.
- TS/JS, Python, Go, Rust, Java, Kotlin, Scala와 Vue/Svelte/Astro를 지원합니다.
- Express, FastAPI, Spring, Next.js 등 다양한 프레임워크의 endpoint를 인식합니다.
- 결과물은 로컬 `floorplan/index.html`이며 오프라인에서도 동작하고 git에 커밋되지 않습니다.

### 주목 이유
AI 코딩이 보편화되면서 "내가 만든 앱이 어떻게 돌아가는지 모른다"는 문제가 커졌습니다. 이 프로젝트는 그 문제를 겨냥하고, Claude Code와 Codex 플러그인을 모두 지원합니다. Trendshift 일간 랭킹에 올랐고 Archify, Understand Anything과 직접 비교할 만큼 이 분야가 주목받고 있습니다. 여기에 라이브 데모와 영상이 있어 진입 장벽이 낮습니다.

### 실용성 평가
- 플러그인 두 줄 설치로 바로 쓸 수 있고, 별도 API 키 없이 기존 Claude/ChatGPT 요금제로 동작합니다.
- 초기 지도 생성은 대형 프로젝트에서 오래 걸리고 사용량을 소모합니다. 이후 업데이트는 변경분만 다시 읽습니다.
- 버전이 0.x라 아직 초기 단계입니다. LLM이 붙인 이름과 설명은 부정확할 수 있어 검수가 필요합니다.
- Health check 결과는 참고용으로만 쓰는 편이 안전합니다.

---

## 5. [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp)

> Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.

- **Stars**: 5,819
- **Language**: Python
- **Topics**: ai, claude, hacs, home-assistant, home-automation, llm, mcp, model-context-protocol
- **License**: MIT

### 한줄 요약
**ha-mcp**는 Claude, ChatGPT 같은 AI 어시스턴트가 Home Assistant를 설정하고 자동화할 수 있게 해 주는 MIT 라이선스의 MCP(Model Context Protocol) 서버입니다. Python으로 작성됐고 star는 5,819개입니다.

### 주요 기능
- **87개 도구**: 엔티티 검색, 기기 제어, 자동화·스크립트·씬·헬퍼·대시보드·영역·라벨 관리를 지원합니다.
- **디버깅·모니터링**: 자동화 trace, 히스토리, 로그, 카메라 스냅샷, ZHA 기기 상태를 확인할 수 있습니다.
- **시스템 관리**: 백업/복원, 업데이트, 앱(add-on), HACS, 디바이스·엔티티 레지스트리를 다룹니다.
- **안전장치**: Read Only Mode, 도구별 활성화/비활성화, 승인 정책, 편집 시 자동 백업, `/readonly` 엔드포인트를 제공합니다.
- **도구 검색 모드**: `ENABLE_TOOL_SEARCH`를 켜면 BM25 기반 검색으로 소형·로컬 LLM의 컨텍스트 부담을 줄입니다.

### 사용 시나리오
"일몰에 현관등을 켜는 자동화를 만들어 줘"처럼 자연어로 요청하면 자동화를 생성합니다. 동작하지 않는 모션 센서 자동화를 trace로 분석해 원인을 찾는 데도 쓸 수 있습니다. 기존 자동화에 동작을 추가하거나 대시보드 카드를 수정하는 작업도 가능합니다. Home Assistant 내장 MCP Server는 Assist에 노출된 엔티티 제어만 지원하는 반면, ha-mcp는 설정 구축과 유지보수까지 다룹니다.

### 기술 스택
- Python 기반이며 **FastMCP** 프레임워크 위에서 동작합니다.
- 권장 설치는 HACS(HA 2026.11+는 Marketplace)로 설치하는 **in-process 통합**입니다. HA 2026.8.0 이상이 필요합니다.
- add-on, Docker(`ghcr.io/homeassistant-ai/ha-mcp`), PyPI/uvx, stdio 방식도 지원합니다.
- OIDC 인증과 webhook(Nabu Casa) 기반 원격 접속을 지원합니다.
- 파일·YAML 편집 도구는 `ha_mcp_tools` 커스텀 컴포넌트가 필요합니다.

### 주목 이유
Home Assistant와 LLM 에이전트를 결합하는 MCP 활용이 늘고 있습니다. 이 프로젝트는 단순 제어를 넘어 설정 구축까지 지원하고, HACS/Marketplace 기본 카탈로그에 등록되어 설치 장벽이 낮습니다. 최근 v9.0.0(2026-10-28)에서 관리자 계정 설정 단계가 추가됐고, 에이전트 스킬 번들링으로 모범 사례도 제공합니다.

### 실용성 평가
설치 경로가 다양하고 문서와 Setup Wizard가 잘 갖춰져 있어 바로 쓸 수 있고, 성숙도도 높은 편입니다. 다음 점에 주의해야 합니다.
- 관리자 권한 토큰을 사용하므로 secret URL 유출에 유의해야 합니다.
- 설치 방식은 하나만 선택해야 하며, 중복 설정은 연결 hang의 원인이 됩니다.
- stdio는 전송 문제가 있어 권장되지 않습니다.
- v7.3.0에서 `ha_config_set_yaml`이 beta로 이동한 breaking change가 있습니다.
- 클라이언트의 도구 목록 캐시를 갱신해야 설정 변경이 반영됩니다.

---
