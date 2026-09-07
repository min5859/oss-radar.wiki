# Weekly OSS Radar - 2026-09-08

> Auto-generated on 2026-09-08 05:03 KST

---

## 1. [lightpanda-io/browser](https://github.com/lightpanda-io/browser)

> Lightpanda: the headless browser designed for AI and automation

- **Stars**: 34,776
- **Language**: Zig
- **Topics**: browser, browser-automation, cdp, headless, lightpanda, playwright, puppeteer, zig
- **License**: AGPL-3.0

### 한줄 요약
Lightpanda는 Chromium·WebKit 기반이 아닌 Zig로 새롭게 구현된, AI 에이전트와 대규모 웹 자동화에 특화된 고성능 헤드리스 브라우저입니다.

### 주요 기능
- CDP와 WebDriver BiDi를 지원해 Puppeteer·Playwright 기반 자동화 코드와 연동
- JavaScript, DOM, Ajax, Cookie, Proxy, 네트워크 가로채기 및 Adblocker 제공
- 웹페이지를 HTML·Markdown·PNG·PDF로 추출하고 다양한 대기 조건 지원
- 자연어로 탐색·클릭·폼 입력·데이터 추출을 수행하는 내장 Agent 모드 제공
- MCP 서버와 독립 브라우징 세션을 지원해 여러 AI 에이전트가 병렬 사용 가능

### 사용 시나리오
AI 에이전트의 웹 탐색 도구, JavaScript 기반 사이트 크롤링, 검색·가격·콘텐츠 모니터링, 자동 폼 입력과 반복 업무에 적합합니다. Agent 모드에서 작업을 설계한 뒤 결과를 결정론적 PandaScript로 저장하면 운영 환경에서는 LLM 호출과 토큰 비용 없이 재실행할 수 있습니다.

### 기술 스택
주 언어는 Zig 0.15.2이며, JavaScript 실행에 V8, HTTP 통신에 Libcurl, HTML 파싱에 Rust 기반 html5ever를 사용합니다. 그래픽 렌더링 엔진을 제거한 경량 아키텍처이며 CDP·WebDriver BiDi·MCP를 함께 제공합니다. Linux·macOS의 x86_64/aarch64와 공식 Docker 이미지를 지원하지만 Windows는 WSL2가 필요합니다.

### 주목 이유
34,776 Stars를 확보했으며, AI 에이전트 확산으로 가볍고 동시 실행에 유리한 브라우저 수요가 커지는 흐름과 맞닿아 있습니다. AWS EC2 m5.large에서 실제 웹페이지 933개를 요청한 벤치마크 기준, 100페이지 처리 시 최대 메모리 123MB로 Headless Chrome의 2GB보다 약 16배 적고, 실행 시간은 5초로 46초 대비 약 9배 빠릅니다.

### 실용성 평가
Homebrew·AUR·nightly 바이너리·Docker로 즉시 시험할 수 있고 자동화 핵심 기능도 폭넓습니다. 다만 배포판이 nightly 중심이고 완전한 범용 브라우저 호환성을 보장하지 않으므로 대상 사이트별 WPT 및 통합 테스트가 필요합니다. Linux 바이너리는 glibc가 필요하며 Alpine에서는 소스 빌드가 요구됩니다. 또한 AGPL-3.0 라이선스와 기본 활성화된 사용량 텔레메트리를 도입 전에 검토해야 합니다.

---

## 2. [mksglu/context-mode](https://github.com/mksglu/context-mode)

> Context window optimization for AI coding agents. Sandboxes tool output (98% reduction), persists session memory, and   enforces routing across 17 platforms via MCP + hooks.

- **Stars**: 20,742
- **Language**: TypeScript
- **Topics**: antigravity, claude, claude-code, claude-code-hooks, claude-code-plugins, claude-code-skill, codex, codex-cli, context-mode, copilot, cursor-plugin, kiro, mcp, mcp-server, mcp-tools, openclaw, opencode, pi-agent, skills, zed-extension
- **License**: NOASSERTION

### 한줄 요약

Context Mode는 AI 코딩 에이전트의 대용량 도구 출력을 격리하고 작업 이력을 검색형 메모리로 보존해, context window 소모와 세션 단절을 줄이는 TypeScript 기반 MCP 서버입니다.

### 주요 기능

- Playwright snapshot, GitHub issue, 로그 등의 원문을 sandbox에서 처리해 315KB를 5.4KB로 줄이는 등 최대 98%의 context 절감을 제공합니다.
- 파일 수정, Git 작업, 오류, 사용자 결정 등을 SQLite에 기록하고 FTS5·BM25 검색으로 필요한 기억만 복원합니다.
- `ctx_execute`, `ctx_batch_execute`, `ctx_fetch_and_index` 등 11개 MCP 도구로 데이터 처리와 검색을 지원합니다.
- 여러 파일을 모델이 직접 읽는 대신 분석용 코드를 실행하는 “Think in Code” 방식을 강제해, 사례에 따라 context 사용량을 100배까지 줄입니다.
- hooks를 통해 도구 호출 라우팅, compaction 전 snapshot 생성, 세션 재개를 자동화합니다.

### 사용 시나리오

대규모 코드베이스 탐색, 수십 개 GitHub issue 비교, 긴 access log 분석처럼 도구 출력이 많은 작업에 적합합니다. 장시간 진행되는 리팩터링이나 디버깅에서도 compaction 이후 편집 파일과 진행 중인 작업을 이어갈 수 있습니다. 새 세션을 `--continue` 없이 시작하면 이전 세션 데이터는 즉시 삭제됩니다.

### 기술 스택

주 언어는 TypeScript이며 MCP 서버와 플랫폼별 hook/plugin adapter 구조를 사용합니다. 세션 데이터는 SQLite, 검색은 FTS5와 BM25에 기반합니다. Node.js 22.5 이상 또는 Bun이 필요하며 Claude Code, Codex CLI, Cursor, Gemini CLI, Copilot, OpenCode, KiloCode, OpenClaw 등 17개 클라이언트를 지원합니다.

### 주목 이유

20,742 Stars를 확보했고 Hacker News 1위와 570점 이상을 기록했습니다. AI 코딩 도구가 보편화되면서 비용·정확도에 직접 영향을 주는 context 관리와 장기 세션 연속성이 핵심 문제로 떠오른 점이 빠른 관심의 배경입니다.

### 실용성 평가

Claude Code 등 hook 지원 환경에서는 설치 후 자동 라우팅까지 제공해 즉시 활용하기 좋습니다. 다만 플랫폼별 hook 지원 수준과 설치 방식이 다르고 일부 기능은 실험적 API에 의존합니다. 저장 데이터의 보안·삭제 정책도 확인해야 하며, 제공 정보에는 라이선스가 `NOASSERTION`으로 표시되지만 README 배지는 ELv2를 가리키므로 실제 `LICENSE` 조건을 반드시 검토해야 합니다.

---

## 3. [zce/caz](https://github.com/zce/caz)

> A simple yet powerful template-based Scaffolding tools.

- **Stars**: 2,487
- **Language**: TypeScript
- **Topics**: boilerplate, caz, generator, productivity, scaffold, scaffolding, starter-kit, template, zce
- **License**: MIT

### 한줄 요약
CAZ(Create App Zen)는 GitHub·로컬·원격 ZIP 템플릿을 활용해 프로젝트 초기 구조를 빠르게 생성하는 TypeScript 기반 스캐폴딩 도구입니다.

### 주요 기능
- 공식 또는 공개 GitHub 저장소와 특정 브랜치를 프로젝트 템플릿으로 사용할 수 있습니다.
- 로컬 디렉터리와 원격 ZIP 파일을 지원하며, 캐시를 이용한 오프라인 생성도 가능합니다.
- 대화형 질문의 답을 CLI 옵션으로 전달해 자동화할 수 있습니다.
- 파일 필터링·이름 변경·내용 렌더링부터 패키지 설치와 Git 초기화까지 처리합니다.
- CLI뿐 아니라 ESM·CommonJS API로도 제공되어 자체 생성 도구에 내장할 수 있습니다.

### 사용 시나리오
React, Vue, Vite, Node.js 모듈처럼 반복되는 프로젝트 구성을 팀 템플릿으로 표준화할 때 유용합니다. `npx caz <template> <project>`로 일회성 실행이 가능하고, 사내 GitLab이나 미러 저장소를 `~/.cazrc`에 지정해 조직 전용 프로젝트 생성기로 활용할 수도 있습니다.

### 기술 스택
주 언어는 TypeScript이며 Node.js 16 이상(18 이상 권장), npm 7·pnpm 6·yarn 1.22 이상과 Git 2.0 이상이 필요합니다. `zce/mwa` 기반의 12단계 미들웨어 파이프라인으로 구성되며 `cac`, `prompts`, `fast-glob`, `adm-zip`, `lodash`, `node-fetch` 등을 사용합니다. MIT 라이선스로 배포됩니다.

### 주목 이유
현재 2,487 Stars를 확보했으며, AI 코딩과 템플릿 중심 개발로 프로젝트 부트스트래핑 수요가 커진 흐름에 잘 맞습니다. Yeoman이나 Vue CLI 2에서 영감을 받되 간단한 명령 체계, 사용자 템플릿, 오프라인 캐시와 확장 API를 함께 제공하는 점이 관심 요소입니다. 다만 제공된 정보만으로 이번 주의 실제 Star 증가량은 확인하기 어렵습니다.

### 실용성 평가
공식 템플릿과 문서가 마련되어 있어 즉시 시험할 수 있고, 개인·소규모 팀의 반복 작업 절감에 실용적입니다. 반면 일부 공식 템플릿과 `config`, `cache`, 전체 생명주기 훅은 아직 로드맵 단계입니다. 공개 GitHub 저장소만 사용자 템플릿으로 직접 가져올 수 있으며, 기존 경로를 덮어쓰는 `--force`와 생성 후 패키지 설치·Git 커밋 동작은 사용 전에 확인하는 편이 안전합니다.

---

## 4. [MoonTechLab/LunaTV](https://github.com/MoonTechLab/LunaTV)

> 本项目采用 CC BY-NC-SA 协议，禁止任何商业化行为，任何衍生项目必须保留本项目地址并以相同协议开源

- **Stars**: 9,673
- **Language**: TypeScript
- **License**: NOASSERTION

### 한줄 요약
LunaTV는 여러 영상 소스를 통합 검색·재생하고 시청 기록과 즐겨찾기를 동기화하는 Docker 기반의 개인용 크로스플랫폼 미디어 플레이어입니다.

### 주요 기능
- 여러 Apple CMS V10 API 소스를 한 번에 검색하고 영화·드라마 상세 정보를 제공합니다.
- ArtPlayer와 HLS.js를 이용해 HLS 스트리밍을 재생하며, 실험적인 영상 광고 구간 건너뛰기를 지원합니다.
- Kvrocks·Redis·Upstash에 즐겨찾기와 재생 위치를 저장해 여러 기기에서 동기화합니다.
- PWA 설치와 오프라인 캐시, 반응형 화면을 제공하며 Selene 및 OrionTV와도 연동됩니다.
- Douban 기반 분류·검색과 사용자 정의 카테고리, 설정 구독 기능을 지원합니다.

### 사용 시나리오
개인이 직접 확보한 합법적인 영상 API를 하나의 웹 인터페이스에 연결해 PC와 모바일에서 감상하거나, OrionTV의 백엔드로 구성해 Android TV와 시청 기록을 공유할 때 적합합니다. 배포 직후에는 재생 소스가 없는 빈 셸이므로 관리자가 소스를 별도로 설정해야 합니다.

### 기술 스택
Next.js 14 App Router, TypeScript 4.x, Tailwind CSS 3으로 구성됐으며 재생 계층에는 ArtPlayer와 HLS.js를 사용합니다. 데이터 계층은 Redis 호환 구조로 Kvrocks를 권장하고 Upstash도 지원합니다. ESLint·Prettier·Jest를 품질 도구로 사용하며 배포 방식은 Docker 및 Docker 기반 플랫폼으로 제한됩니다.

### 주목 이유
9,673 Stars를 확보한 프로젝트로, 자체 호스팅·PWA·클라우드 동기화·TV 연동을 한 제품에 결합했다는 점이 관심 요인입니다. Zeabur 원클릭 배포와 사전 빌드 이미지도 진입 장벽을 낮춥니다. 다만 제공 정보만으로 이번 주의 구체적인 Star 증가량은 확인할 수 없습니다.

### 실용성 평가
Docker 환경과 영상 소스를 보유한 사용자는 비교적 빠르게 활용할 수 있지만, 공개 서비스나 상업 운영에는 적합하지 않습니다. 강력한 관리자 암호와 비공개 운영이 필요하며 Redis 사용 시 영속화 설정을 빠뜨리면 데이터가 손실될 수 있습니다. 특히 설명에는 CC BY-NC-SA, README에는 MIT, 저장소 메타데이터에는 NOASSERTION이 표시되어 라이선스가 서로 충돌하므로 재배포·파생 개발 전 실제 LICENSE 파일과 개발자 정책을 반드시 확인해야 합니다. 영상 소스의 저작권과 지역 법규 역시 사용자가 직접 검토해야 합니다.

---

## 5. [jo-inc/camofox-browser](https://github.com/jo-inc/camofox-browser)

> Stealth headless browser for AI agents — bypass Cloudflare, bot detection, and anti-scraping. Drop-in Puppeteer/Playwright replacement.

- **Stars**: 9,563
- **Language**: JavaScript
- **Topics**: ai-agent, anti-bot, antidetect-browser, automation, bot-detection, browser-automation, cloudflare-bypass, headless-browser, javascript, nodejs, playwright, puppeteer, scraping, stealth-browser, web-scraping
- **License**: MIT

### 한줄 요약
Camoufox의 C++ 수준 fingerprint 위장 기술을 REST API로 제공해, AI agent가 bot 탐지를 피하며 웹을 탐색·조작하도록 돕는 stealth headless browser입니다.

### 주요 기능
- `navigator`, WebGL, AudioContext, WebRTC 등을 엔진 수준에서 위장해 Cloudflare·Google 등 주요 탐지 체계에 대응합니다.
- 접근성 snapshot과 안정적인 `e1`, `e2` 형태의 element ref를 제공하며, raw HTML 대비 token 사용량을 약 90% 줄입니다.
- 사용자별 cookie·localStorage를 격리하고 영속화하며, cookie import와 VNC 기반 대화형 로그인을 지원합니다.
- residential proxy 연동 시 IP에 맞춰 locale·timezone·geolocation을 자동 조정합니다.
- 검색 macro, 파일 업로드·다운로드, screenshot, 구조화 추출, Playwright trace, YouTube 자막 추출 API를 제공합니다.

### 사용 시나리오
일반 Playwright나 headless Chrome이 차단되는 사이트를 조사하는 AI agent, 인증 세션을 유지해야 하는 업무 자동화, 검색·상품·커뮤니티 데이터 수집에 적합합니다. OpenClaw plugin으로 연결하거나 독립 REST server로 운영할 수 있으며 Raspberry Pi, 저가 VPS, Docker, Fly.io, Railway에도 배포할 수 있습니다.

### 기술 스택
주 언어는 JavaScript이며 Node.js 기반 REST server와 Firefox fork인 Camoufox, Playwright 호환 제어 계층으로 구성됩니다. 접근성 snapshot 중심의 agent 친화적 API, BrowserContext 기반 session isolation, JSON logging과 OpenAPI 문서를 제공하며 MIT License로 배포됩니다. 최초 실행 시 약 300MB의 Camoufox binary를 내려받고, 유휴 상태 메모리는 약 40MB입니다.

### 주목 이유
현재 9,563 stars를 기록했으며, browser-use AI agent 확산과 함께 기존 stealth plugin의 JavaScript shim 자체가 fingerprint가 되는 문제를 C++ 구현 수준에서 해결한다는 점이 돋보입니다. 단순 우회 도구를 넘어 token 절감, session persistence, tracing, 운영 관측성까지 통합한 점도 관심을 끄는 요소입니다.

### 실용성 평가
npm의 `npx @askjo/camofox-browser`로 즉시 시험할 수 있고 API·Docker·테스트 체계가 갖춰져 있어 실사용 진입 장벽은 낮습니다. 다만 anti-bot 우회는 사이트 정책과 법률을 준수해야 하며 성공이 항상 보장되지는 않습니다. 외부 공개 시 `CAMOFOX_ACCESS_KEY` 설정이 필수적이고, 기본 활성화된 익명 telemetry는 민감한 환경에서 비활성화 여부를 검토해야 합니다.

---
