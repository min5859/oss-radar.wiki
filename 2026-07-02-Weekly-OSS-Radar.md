# Weekly OSS Radar - 2026-07-02

> Auto-generated on 2026-07-02 05:02 KST

---

## 1. [yikart/AiToEarn](https://github.com/yikart/AiToEarn)

> Let's use AI to Earn!

- **Stars**: 22,481
- **Language**: TypeScript
- **Topics**: auto-publish, douyin, douyin-api, electron-app, electron-react, kuaishou, kwai, published, shipinhao, tool, xiaohongshu
- **License**: MIT

### 한줄 요약
AiToEarn은 AI Agent로 콘텐츠 생성, 다중 플랫폼 발행, 자동互动, 수익화를 연결하는 TypeScript 기반 AI 콘텐츠 마케팅 플랫폼입니다.

### 주요 기능
- **Monetize**: 창작자가 브랜드·상점의 홍보任务를 수행하고 CPS, CPE, CPM 방식으로 정산받는 콘텐츠 수익화 기능
- **Publish**: 抖音, 小红书(Rednote), 快手, B站, 视频号, TikTok, YouTube, Facebook, Instagram, Threads, X, Pinterest, LinkedIn 등 10개 이상 플랫폼에 콘텐츠를 일괄 발행
- **Engage**: 브라우저 플러그인을 통해 자동 좋아요,收藏,关注, AI 댓글 답변, 구매 신호 댓글 탐지, 브랜드 모니터링 지원
- **Create**: Grok, Veo, Seedance, Nano Banana 등 AI 모델을 활용해 영상·이미지·문구를 생성하고 배치 작업으로 대량 콘텐츠 제작
- **MCP 지원**: Claude, Cursor 등 MCP 호환 AI助手에서 API Key 기반으로 직접 호출 가능

### 사용 시나리오
1인 회사(OPC), 크리에이터, 브랜드 마케터, 로컬 매장 운영자가 여러 SNS 채널에 반복적으로 콘텐츠를 만들고 배포해야 할 때 유용합니다. 예를 들어餐厅,零售店,民宿 같은 오프라인 매장은 홍보 캠페인을 온라인传播任务로 바꾸고, 크리에이터는 해당任务를 수행해 성과 기반 보상을 받을 수 있습니다. 팀은 Docker로 사내 배포해 자체 워크플로에 붙일 수도 있습니다.

### 기술 스택
주 언어는 **TypeScript**이며, Node.js **20.18.x**가 요구됩니다. 웹 서비스, backend, AI server, Electron desktop client, browser plugin, MCP endpoint, Docker Compose 배포 구조를 포함합니다. 라이선스는 **MIT**이고, GitHub 기준 **22,481 stars**를 보유하고 있습니다.

### 주목 이유
AiToEarn은 단순 자동 게시 도구가 아니라 생성형 AI, SNS 운영 자동화, 콘텐츠 마켓플레이스, MCP Agent 생태계를 결합한 점이 특징입니다. 2026-06-23 공개된 **v2.5.0**에서는 Relay 설정을 Server Relay와 AI Relay로 분리하고,开放平台 문서를 추가해 외부 연동성을 강화했습니다. “AI로 콘텐츠를 만들고 바로 배포·수익화한다”는 흐름이 강해지는 가운데, Trendshift 배지와 2만 개 이상의 star는 시장 관심을 보여줍니다.

### 실용성 평가
웹에서 바로 사용할 수 있고, Docker로 `localhost:8080`에 배포할 수 있어 진입 장벽은 낮은 편입니다. 다만 실제 게시·OAuth·AI 모델 사용에는 API Key와 Relay 설정이 필요하며, 중국판 `aitoearn.cn`과 국제판 `aitoearn.ai`의 Key·환경 불일치 시 401 오류가 날 수 있습니다. 여러 플랫폼 자동화는 정책 변화와 계정 리스크가 따르므로 운영 전 각 플랫폼 약관 확인이 필요합니다.

---

## 2. [coderamp-labs/gitingest](https://github.com/coderamp-labs/gitingest)

> Replace 'hub' with 'ingest' in any GitHub URL to get a prompt-friendly extract of a codebase 

- **Stars**: 14,995
- **Language**: Python
- **Topics**: ai, code, developer-tool, ingestion
- **License**: MIT

### 한줄 요약
Gitingest는 GitHub URL이나 로컬 디렉터리를 LLM 프롬프트에 넣기 좋은 텍스트 요약본으로 변환해주는 Python 기반 코드베이스 인제스션 도구입니다.

### 주요 기능
- GitHub URL의 `hub`를 `ingest`로 바꾸기만 해도 코드베이스 digest 생성
- 파일·디렉터리 구조, 추출 크기, token count 등 통계 제공
- CLI 명령어와 Python 패키지 API를 모두 지원
- private repository 접근을 위한 GitHub Personal Access Token 지원
- Docker, Docker Compose 기반 self-hosting 및 browser extension 제공

### 사용 시나리오
LLM에게 특정 오픈소스 프로젝트를 분석시키거나, 레거시 코드베이스를 빠르게 요약해 코드 리뷰·마이그레이션·문서화 작업을 시작할 때 유용합니다. 예를 들어 `gitingest https://github.com/coderamp-labs/gitingest` 명령으로 `digest.txt`를 만들고, 이를 Claude나 ChatGPT에 넣어 구조 분석을 요청할 수 있습니다. 특정 subdirectory만 대상으로 삼을 수도 있어 대형 repo 일부만 검토할 때도 적합합니다.

### 기술 스택
주 언어는 Python이며 Python 3.8+를 요구합니다. CLI와 `ingest`, `ingest_async` Python API를 제공하고, backend는 FastAPI, templating은 Jinja2, frontend는 Tailwind CSS를 사용합니다. token 추정에는 `tiktoken`, analytics에는 posthog, 오류 추적에는 Sentry를 사용합니다. self-hosting은 Docker 및 Docker Compose를 지원하며, 개발 환경에서는 MinIO 기반 S3-compatible storage도 구성할 수 있습니다.

### 주목 이유
AI coding assistant와 LLM 기반 코드 분석 수요가 커지면서 “코드베이스를 모델이 읽기 좋은 형태로 압축하는 도구”의 가치가 높아졌습니다. Gitingest는 GitHub URL 변환이라는 단순한 사용법, CLI·Python·browser extension·웹 서비스까지 포함한 접근성, 그리고 14,995 stars라는 높은 관심도를 바탕으로 developer-tool 영역에서 빠르게 확산되고 있습니다.

### 실용성 평가
MIT 라이선스이며 PyPI에서 `pip install gitingest` 또는 `pipx install gitingest`로 바로 사용할 수 있어 실용성이 높습니다. private repo, submodule, `.gitignore` 처리, STDOUT 출력 등 실제 개발 워크플로에 필요한 옵션도 갖췄습니다. 다만 큰 repo는 token 수와 출력 크기가 커질 수 있고, 민감한 private code를 외부 LLM에 전달할 때는 보안 정책과 token 관리에 주의해야 합니다.

---

## 3. [plait-board/drawnix](https://github.com/plait-board/drawnix)

> 开源白板工具（SaaS），一体化白板，包含思维导图、流程图、自由画等。All in one open-source whiteboard tool with mind, flowchart, freehand and etc.

- **Stars**: 14,130
- **Language**: TypeScript
- **Topics**: collaboration, drawing, flowchart, localfirst, mind-map, mindmap, productivity, whiteboard
- **License**: MIT

### 한줄 요약
Drawnix는 mind map, flowchart, freehand drawing을 한 화면에서 다루는 TypeScript 기반 MIT 라이선스 오픈소스 whiteboard SaaS 도구입니다.

### 주요 기능
- mind map, flowchart, freehand drawing을 통합 지원
- PNG와 JSON(`.drawnix`) 형식으로 내보내기 가능
- 브라우저 캐시 기반 자동 저장, undo/redo/copy/paste 등 기본 편집 기능 제공
- 무한 캔버스, zoom, scroll, theme mode, 모바일 기기 대응
- mermaid 문법을 flowchart로 변환하고, markdown 텍스트를 mind map으로 변환하는 기능 지원

### 사용 시나리오
Drawnix는 제품 기획, 기술 설계, 회의 화이트보딩, 지식 정리, 아이디어 스케치에 적합합니다. 예를 들어 개발팀은 mermaid로 작성한 흐름을 시각적 flowchart로 바꾸고, 기획자는 markdown 메모를 mind map으로 전환해 구조화할 수 있습니다. 별도 상용 도구 없이 브라우저에서 빠르게 다이어그램과 자유 드로잉을 함께 다루고 싶은 팀이나 개인에게 유용합니다.

### 기술 스택
주요 언어는 TypeScript이며, 저장소는 `apps/web`, `packages/drawnix`, `packages/react-board`, `packages/react-text` 등으로 구성됩니다. 핵심 기반은 오픈소스 drawing framework인 Plait이고, rich text 처리는 Slate, 팝오버·레이어 UI에는 floating-ui를 사용합니다. 아키텍처는 plugin mechanism을 중심으로 하며 Angular, React 같은 여러 UI framework와의 통합 가능성을 염두에 둔 구조입니다.

### 주목 이유
Stars 14,130개를 기록한 프로젝트로, collaboration, drawing, flowchart, localfirst, mind-map, productivity, whiteboard 같은 현재 생산성 도구 트렌드와 직접 맞닿아 있습니다. 특히 Excalidraw류 화이트보드 경험에 mind map, flowchart, markdown-to-mind-map, mermaid 변환을 결합한 점이 차별점입니다. HelloGitHub 추천 및 Trendshift 배지도 있어 최근 오픈소스 커뮤니티 내 관심을 받은 것으로 보입니다.

### 실용성 평가
MIT 라이선스, Docker image(`pubuzhixing/drawnix:latest`), 간단한 `npm install` / `npm run start` 개발 흐름을 제공해 바로 테스트하기 쉽습니다. 다만 README상 drawnix.com은 “최소화 애플리케이션”이며 Dawn 버전까지 고빈도 개선 예정이라고 밝히고 있어, 장기 운영 환경에서는 기능 안정성, 데이터 저장 방식, 협업 기능의 성숙도를 확인해야 합니다. 개인·소규모 팀의 시각화 도구로는 즉시 활용 가치가 높습니다.

---

## 4. [electerm/electerm](https://github.com/electerm/electerm)

> 📻Terminal/ssh/sftp/ftp/telnet/serialport/RDP/VNC/Spice client(linux, mac, win)

- **Stars**: 14,403
- **Language**: JavaScript
- **Topics**: ai, electerm, electron, file-manager, ftp, linux-app, macos-app, mcp, open-source, rdp, serialport, sftp, spice, ssh, telnet, terminal, vnc, windows-app, zmodem
- **License**: MIT

### 한줄 요약
electerm은 Terminal, SSH, SFTP, FTP, Telnet, serialport, RDP, VNC, Spice를 하나로 묶은 Electron 기반 오픈소스 크로스플랫폼 원격 접속 클라이언트입니다.

### 주요 기능
- Linux, macOS, Windows에서 동작하는 통합 terminal/file manager 및 원격 접속 클라이언트
- SSH/SFTP/FTP/Telnet/serialport/RDP/VNC/Spice 연결 지원
- Zmodem, Trzsz, ssh tunnel, global/session proxy, deep link 지원
- GitHub/Gitee secret gist, WebDAV, custom server, electerm cloud를 통한 북마크·테마·quick command 동기화
- DeepSeek, OpenAI 및 OpenAI-compatible API를 활용한 AI assistant와 MCP widget 지원

### 사용 시나리오
서버 운영자나 개발자가 여러 서버에 SSH로 접속하고, SFTP로 파일을 수정하며, 필요할 때 RDP/VNC 같은 GUI 원격 접속까지 한 앱에서 처리할 때 유용합니다. 작은 원격 파일은 더블클릭으로 바로 편집할 수 있고, quick commands와 quick input을 통해 여러 터미널에 반복 명령을 보내는 운영 자동화에도 적합합니다. `ssh://user@host:22`, `telnet://192.168.2.31:34554` 같은 deep link를 활용하면 문서나 내부 도구에서 접속 흐름을 바로 연결할 수 있습니다.

### 기술 스택
주 언어는 JavaScript이며 Electron 기반 데스크톱 앱 구조입니다. 개발 환경은 Node.js 24.x를 권장하고, Vite dev server와 electron-builder를 사용합니다. 코드 스타일은 standardjs를 따르며, 패키징은 Windows 7+ X64/ARM64, macOS 10.15+ x64/arm64, Linux x64/arm64/Loong64 및 glibc 2.17+ 구형 Linux까지 넓게 지원합니다. 라이선스는 MIT입니다.

### 주목 이유
14403 stars를 보유한 성숙한 프로젝트로, 단순 터미널 앱을 넘어 원격 파일 관리, GUI 원격 접속, AI assistant, MCP까지 통합한 점이 최근 개발자 도구 트렌드와 맞닿아 있습니다. 특히 OpenAI-compatible API와 Atlas Cloud 연동, MCP widget은 터미널 작업을 AI 워크플로와 연결하려는 수요를 잘 반영합니다.

### 실용성 평가
Homebrew, Snap, Microsoft Store, winget, scoop, Debian repository, npm 등 설치 경로가 다양해 즉시 도입하기 쉽습니다. 다국어 지원에 한국어도 포함되어 접근성이 좋고, 자동 업그레이드와 Wiki 기반 문서도 갖췄습니다. 다만 기능 범위가 매우 넓어 조직 표준 클라이언트로 도입할 경우 SSH 키, 동기화 서버, AI API 사용 정책을 먼저 검토하는 것이 좋습니다.

---

## 5. [web-infra-dev/midscene](https://github.com/web-infra-dev/midscene)

> AI-powered, vision-driven UI automation for every platform.

- **Stars**: 13,898
- **Language**: TypeScript
- **Topics**: ai, ai-test, browser-use, computer-use, gpt-operator, javascript, phone-use, testing
- **License**: MIT

### 한줄 요약
Midscene.js는 스크린샷 기반의 멀티모달 AI로 웹·모바일·데스크톱 UI를 자연어로 자동화하고 테스트하는 TypeScript 프로젝트입니다.

### 주요 기능
- DOM selector 없이 스크린샷만으로 UI 요소를 인식하고 `aiAct`, `aiQuery`, `aiAssert` 같은 API로 조작
- Playwright / Vitest 테스트에 통합하거나 YAML·JavaScript SDK로 자동화 작성
- 웹 브라우저, Android, iOS, HarmonyOS, desktop apps, custom interface까지 단일 API로 지원
- 색상, 레이아웃, 강조 상태 등 사용자가 실제로 보는 렌더링 결과 검증
- Midscene Skills를 통해 AI agent가 OpenClaw 기반으로 여러 플랫폼을 제어

### 사용 시나리오
DOM 구조가 자주 바뀌는 프론트엔드 제품의 E2E 테스트, `<canvas>`나 icon-only button처럼 selector 접근이 어려운 UI 검증, cross-origin iframe 테스트, 모바일 앱 주문·예약 플로우 자동화, 데스크톱 앱 또는 차량 내 인터페이스 같은 비웹 환경 자동화에 적합합니다. Chrome extension으로 코드 없이 웹 페이지에서 빠르게 실험할 수도 있습니다.

### 기술 스택
주 언어는 TypeScript이며 MIT 라이선스입니다. Puppeteer, Playwright, scrcpy, yume-chan, appium-adb, WebDriverAgent, libnut-core 등 브라우저·모바일·네이티브 제어 도구와 연계됩니다. 모델 전략은 순수 vision 중심이며 `Qwen3.x`, `Doubao-Seed-2.1`, `GLM-4.6V`, `gemini-3.5-flash`, `UI-TARS` 같은 UI localization 강한 멀티모달 모델을 사용하고, 필요 시 DOM 정보를 보조로 포함할 수 있습니다.

### 주목 이유
Stars 13,898개를 기록한 프로젝트로, AI agent와 computer-use 흐름이 확산되는 가운데 “사람이 보는 화면”을 기준으로 테스트한다는 접근이 주목됩니다. 전통적인 selector 기반 자동화의 유지보수 부담, 접근성 트리 한계, 네이티브 앱 자동화 단절 문제를 한 번에 겨냥한다는 점에서 ai-test, browser-use, phone-use 트렌드와 잘 맞습니다.

### 실용성 평가
Playwright / Vitest 통합, 문서 사이트, Chrome extension, Android·iOS·desktop 가이드, 예제 저장소가 있어 바로 실험 가능한 수준입니다. 다만 실제 안정성은 사용하는 멀티모달 모델의 시각 인식 품질, 비용, latency에 크게 좌우됩니다. CI에서 대규모로 쓰려면 모델 선택, self-host 여부, flaky test 관리 전략을 먼저 검증하는 것이 좋습니다.

---
