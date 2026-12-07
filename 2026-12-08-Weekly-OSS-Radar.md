# Weekly OSS Radar - 2026-12-08

> Auto-generated on 2026-12-08 05:03 KST

---

## 1. [avelino/awesome-go](https://github.com/avelino/awesome-go)

> A curated list of awesome Go frameworks, libraries and software

- **Stars**: 198,130
- **Language**: Go
- **Topics**: awesome, awesome-list, go, golang, golang-library, hacktoberfest
- **License**: MIT

### 한줄 요약
Awesome Go는 Go 프레임워크, 라이브러리, 소프트웨어를 카테고리별로 정리한 대표적인 큐레이션 리스트입니다. 현재 Star는 198,130개입니다.

### 주요 기능
- 약 70개 이상의 카테고리로 Go 생태계를 분류합니다. 예: Actor Model, Artificial Intelligence, Database, Web Frameworks, Testing, Security
- 각 항목에 프로젝트 링크와 한 줄 설명을 붙여, 필요한 라이브러리를 빠르게 찾을 수 있습니다.
- 기여 가이드라인(CONTRIBUTING.md)과 PR 기반 운영으로 유지보수가 끝난 프로젝트를 제거하고 신규 프로젝트를 추가합니다.
- awesome-go.com 웹사이트를 별도로 운영하고, Slack 커뮤니티(Golang Bridge)와 Track Awesome List를 연계합니다.
- 라이브러리 목록 외에 E-Books, Conferences, Meetups, Style Guides 같은 학습 리소스도 제공합니다.

### 사용 시나리오
- 새 프로젝트에서 JWT, ORM, CLI 프레임워크, 로거 등 적합한 Go 라이브러리를 비교·선정할 때 씁니다.
- Go를 처음 배우는 개발자가 생태계 전반을 파악하거나 학습 자료를 찾을 때 씁니다.
- 자신이 만든 Go 오픈소스를 PR로 등록해 노출시킬 때 씁니다.

### 기술 스택
- 언어는 Go이고 라이선스는 MIT입니다.
- 핵심 콘텐츠는 Markdown(README.md)이며, `tmpl/` 템플릿으로 웹사이트를 생성합니다.
- GitHub Actions(tests.yaml)로 PR을 자동 검증하고, Netlify로 사이트를 배포합니다.
- 토픽은 awesome, awesome-list, go, golang, golang-library, hacktoberfest입니다.

### 주목 이유
- AI 카테고리에 MCP 서버, 에이전트 런타임, LLM 게이트웨이 같은 신규 항목이 대거 추가되었습니다. 예: mcp-go, Genkit, langchaingo, GoModel. 이는 AI 에이전트·MCP 트렌드가 Go 생태계로 확산되고 있음을 보여줍니다.
- Claude Code, Codex, Cursor 같은 AI 코딩 도구와 연동되는 CLI·SDK도 눈에 띕니다. 예: snip, skillreaper, claude-code-go.
- 약 20만 Star 규모에, Hacktoberfest 토픽 덕에 기여자 유입이 꾸준합니다.

### 실용성 평가
- 설치나 실행이 필요 없는 참고용 목록이어서 바로 활용할 수 있습니다.
- 프로젝트 자체의 성숙도는 매우 높습니다. 다만 개별 항목의 품질과 유지보수 상태는 제각각입니다.
- 특히 최근 등록된 AI 관련 신규 프로젝트는 Star가 적고 검증이 덜 되었을 수 있습니다. 도입 전에 최근 커밋, 이슈, 라이선스를 직접 확인하는 것이 좋습니다.
- 제공된 README가 중간(Standard CLI 섹션)에서 잘려 있어, 이후 카테고리는 이 분석에 반영하지 못했습니다.

---

## 2. [nexu-io/openmotion](https://github.com/nexu-io/openmotion)

> The open-source Claude Motion & CapCut alternative. Turn a reference video into editable motion graphics with your brand kit. Export MP4s for YouTube, YouTube Shorts, Instagram Reels, and TikTok. A full-stack agentic video studio with 300+ Motion.md guides and support for 22 agents, including Claude Code, Codex, DSH, and WorkBuddy.

- **Stars**: 19,076
- **Language**: TypeScript
- **Topics**: agent-skills, ai, ai-agents, animation, claude-code, codex, deepseek-harness, dsh, dsh-plugin, ffmpeg, generative-ai, html, javascript, local-first, mcp, motion-graphics, openmotion, typescript, video-editing, video-generation
- **License**: Apache-2.0

### 한줄 요약
nexu-io/openmotion은 참조 영상을 분석해 브랜드 키트로 편집 가능한 HTML 기반 모션 그래픽으로 재구성하고 MP4로 내보내는, Claude Motion·CapCut의 오픈소스 대안 에이전트형 영상 스튜디오입니다.

### 주요 기능
- **영상 재구성**: 참조 영상이나 소셜 링크를 샷 단위로 분해하고, HTML/CSS/JavaScript로 장면·전환·타이밍을 다시 만들어 Studio 타임라인에서 편집한 뒤 MP4로 렌더링합니다.
- **Motion.md**: 샷 순서, 타이밍, 전환, 교체 가능한 에셋을 기록하는 Markdown 포맷입니다. 300개 이상의 가이드와 템플릿 라이브러리를 제공합니다.
- **BYOA/BYOK**: Claude Code, Codex, WorkBuddy, DeepSeek Harness 등 22개 로컬 에이전트를 연결하고, 사용자의 API 키를 사용합니다.
- **멀티모달 생성**: Model Gateway로 이미지(GPT Image, Nano Banana, FLUX), 영상(Seedance, Wan), 음악(Suno), TTS(Kokoro, Eleven)를 생성합니다.
- **Cloud MCP/설치 옵션**: OAuth 2.1 기반 Streamable HTTP MCP, ChatGPT 마켓플레이스, macOS·Windows 데스크톱 앱을 지원합니다.

### 사용 시나리오
- 인기 제품 영상이나 브랜드 필름을 자사 로고·카피로 리메이크해 YouTube, Shorts, Reels, TikTok용으로 내보낼 수 있습니다.
- 크리에이터는 토킹헤드 영상에 자막, 키워드 애니메이션, 화면 삽입을 추가할 수 있습니다.
- 개발자·마케터는 에이전트에게 "중간 장면을 화면 녹화로 교체하고 CTA를 2초 늘려 달라"는 식으로 수정을 요청할 수 있습니다.

### 기술 스택
- 언어는 TypeScript이고, Node.js 26.11.1과 npm을 사용합니다.
- 렌더링에는 Chrome/Chromium과 FFmpeg/FFprobe가 필요합니다.
- 구조는 HTML 컴포지션, MCP 서버(`mcp.ts`), Skills(`npx skills add nexu-io/openmotion --skill openmotion`), Studio, 렌더러로 이루어져 있습니다. 라이선스는 Apache-2.0이고, local-first 설계입니다. 템플릿 미디어는 Git LFS로 관리합니다.

### 주목 이유
- Star가 약 19,076개입니다. README 배지에는 2026-11-09 기준 9.5k로 표기되어 있어, 약 한 달 사이 두 배가 된 것으로 보입니다.
- "Claude Motion" 대안이라는 포지셔닝과 AI 에이전트 기반 영상 제작, 에이전트 스킬·MCP 생태계 확산이 맞물려 관심을 끌고 있습니다.
- 22개 에이전트를 지원하는 BYOA 전략과 OpenDesign 생태계의 연계도 한몫합니다.

### 실용성 평가
- 데스크톱 앱과 Cloud MCP로 바로 시작할 수 있고 문서가 풍부해 진입 장벽은 낮은 편입니다.
- 다만 소스 실행에는 Node 26.11.1과 FFmpeg 등이 필요합니다.
- 생성 모델 비용은 사용자 계정으로 청구되며, 결과물의 품질은 에이전트와 모델에 좌우됩니다.
- 참조 영상의 저작권과 재배포 권리를 직접 확인해야 합니다.
- npm 배포판이 저장소 최신 코드보다 늦을 수 있고, 프로젝트가 빠르게 변하고 있어 버전 안정성은 점검이 필요합니다.

---

## 3. [lukasz-madon/awesome-remote-job](https://github.com/lukasz-madon/awesome-remote-job)

> A curated list of awesome remote jobs and resources. Inspired by https://github.com/vinta/awesome-python

- **Stars**: 54,063
- **Topics**: awesome, awesome-list, list

### 한줄 요약
`lukasz-madon/awesome-remote-job`은 원격 근무 관련 글, 구인 사이트, 도구, 커뮤니티를 모아 둔 큐레이션 리스트입니다. 코드 프로젝트가 아니라 Markdown 문서입니다. Star는 54,063개입니다.

### 주요 기능
- **구인 사이트 목록**: Job boards와 Job boards aggregators 섹션에 We Work Remotely, Remote OK, Wellfound, Remotive 등 수십 개 사이트를 정리했습니다. 언어별(Go, Python, Vue.js, TypeScript)과 지역별(LATAM, 스위스, 독일어권) 전문 보드도 있습니다.
- **학습 자료**: Articles & Posts(60여 편), Videos, Books, Podcasts, Newsletters를 제공합니다. 대표 자료는 GitLab의 Remote Manifesto와 37signals의 *Remote: Office Not Required*입니다.
- **"Remote DNA" 기업 목록**: GitLab, Automattic, Doist, Datadog, Buffer 등 원격 중심 기업의 채용 페이지를 모았습니다.
- **생활·이주 지원 정보**: Housing(코리빙·코워킹), Relocation Incentives(Tulsa Remote의 $10,000 지원금 등), Interviewing, Events, Tools 섹션이 있습니다.
- **다국어 지원**: README가 영어 외에 Español, Français, 简体中文, 日本語로 제공됩니다.

### 사용 시나리오
- 원격 개발자 직군으로 이직할 때 구인 사이트를 탐색하는 용도로 쓸 수 있습니다.
- 팀을 원격 또는 분산 체제로 전환하려는 매니저가 운영 사례와 도구를 참고할 수 있습니다.
- 디지털 노마드가 코워킹·코리빙 공간이나 이주 인센티브를 찾을 때 쓸 수 있습니다.
- 원격 면접 연습이나 페어 프로그래밍 테스트 플랫폼을 고를 때도 유용합니다.

### 기술 스택
- 언어나 의존성이 없는 순수 Markdown 문서입니다. 라이선스는 정보에 표기되지 않았습니다.
- `awesome-python` 구조를 따라 번호 목록과 TOC(MarkdownTOC)로 구성했습니다.
- Awesome 배지와 Track Awesome List 배지를 붙였고, 기여는 PR 방식으로 받습니다. 토픽은 `awesome`, `awesome-list`, `list`입니다.

### 주목 이유
- 재택·하이브리드 근무가 정착하면서 원격 채용 정보 수요가 꾸준합니다.
- AI Dev Jobs, Human Pages, MCP 서버를 제공하는 보드처럼 AI 에이전트 관련 서비스가 최근 목록에 추가되고 있습니다. 목록이 계속 갱신된다는 뜻입니다.
- 54k star가 보여 주듯 오래 쌓인 신뢰도와 커뮤니티 기여가 강점입니다.

### 실용성 평가
- 설치할 것 없이 바로 열람할 수 있어 접근성이 매우 높습니다.
- 다만 오래된 링크가 많습니다. 2013~2015년 글이 다수이고, `devtooljobs`처럼 URL 오타가 있는 항목도 있습니다.
- 목록 중간에 TOC에 섞여 들어간 Nubo Email 광고성 항목처럼 홍보 성격의 기여가 섞여 있어 품질 편차가 있습니다.
- 각 사이트의 최신 상태와 신뢰성은 직접 확인해야 합니다. 출발점으로 쓰기에는 좋습니다.

---

## 4. [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)

> Make Any Website into CLI & Use your logged-in browser by AI agent. 

- **Stars**: 32,110
- **Language**: JavaScript
- **Topics**: ai-agent, ai-agents, ai-tools, browser-automation, browser-use, cli, playwright
- **License**: Apache-2.0

### 한줄 요약
OpenCLI는 로그인된 Chrome 세션을 활용해 어떤 웹사이트든 결정적(deterministic)인 CLI 명령으로 바꾸고, AI 에이전트가 브라우저를 직접 조작할 수 있게 해 주는 브라우저 자동화 CLI입니다.

### 주요 기능
- **사이트 어댑터**: Bilibili, Zhihu, Xiaohongshu, Reddit, HackerNews, Twitter/X 등 100개 이상 사이트를 `opencli <site> <command>` 형태로 실행합니다.
- **AI 에이전트용 브라우저 제어**: `opencli browser`의 open, click, fill, extract, network, screenshot 등으로 어떤 페이지든 조작합니다.
- **어댑터 작성·자동수리 스킬**: `opencli-adapter-author`, `opencli-autofix`, `opencli-browser`, `opencli-usage` 스킬을 `npx skills add jackwener/opencli`로 설치합니다.
- **에이전트 친화적 출력**: 기본 출력은 `{ "ok": true, "data": ... }` JSON이며, 종료 코드는 sysexits 규약을 따르고 json/table/yaml/md/csv 포맷을 지원합니다.
- **플러그인과 다운로드**: 커뮤니티 플러그인을 설치할 수 있고, 이미지·영상·기사 다운로드도 지원합니다.

### 사용 시나리오
- Claude Code나 Cursor 에이전트에 "내 샤오훙슈 알림 확인해 줘"처럼 로그인이 필요한 작업을 맡길 때
- 공식 API가 없는 사이트의 데이터를 스크립트나 CI에서 JSON으로 수집할 때
- 여러 사이트의 인기 글을 모아 LLM 요약 파이프라인에 넣을 때
- 사이트별 개인 어댑터를 만들어 Git으로 관리할 때

### 기술 스택
- 언어는 JavaScript(Node.js 20.18.1 이상)이고, npm 패키지 `@jackwener/opencli`로 배포됩니다.
- 구조는 CLI, 로컬 데몬(포트 19825), Chrome Browser Bridge 확장으로 이루어집니다.
- Playwright 계열 자동화를 사용하고, `OPENCLI_CDP_ENDPOINT`로 원격 브라우저에 연결할 수 있습니다.
- 데스크톱 앱 OpenCLIApp(macOS/Windows)도 제공합니다. 라이선스는 Apache-2.0입니다.

### 주목 이유
- 32,110 stars를 기록 중입니다. 에이전트가 사용자의 로그인된 브라우저를 쓰는 "Browser Use" 흐름이 확산되는 시점입니다.
- agent-browser의 대안으로 자리 잡았고, 스크린샷 대신 구조화된 DOM 스냅샷과 JSON 계약을 제공하는 점이 에이전트 시대에 맞습니다.
- 최근 CLI 문법과 JSON 출력이 크게 개편되었고, 어댑터가 계속 늘어나고 있습니다.

### 실용성 평가
- `npm install -g`와 확장 설치, `opencli doctor` 점검만으로 바로 시작할 수 있고, 문서와 스킬이 잘 갖춰져 있습니다.
- 다만 개편으로 CLI 문법과 JSON 출력이 바뀌어 하위 호환성은 확인해야 합니다.
- 로그인 세션을 사용하므로 계정 보안 위험이 있습니다. 사이트 약관과 자동화 탐지(계정 제재) 위험도 있어, 쓰기·게시 작업은 신중해야 합니다.
- 어댑터는 사이트 개편 시 깨질 수 있어 `opencli-autofix` 같은 유지보수가 필요합니다.
- 중국계 서비스 위주의 어댑터가 많아 국내 사용자는 활용 범위를 따져 봐야 합니다.

---

## 5. [jesdga95/basalt](https://github.com/jesdga95/basalt)

> Local inference engine optimized for NVIDIA Blackwell

- **Stars**: 3,948
- **Language**: C++
- **License**: MIT

### 한줄 요약
Basalt는 NVIDIA Blackwell GPU(sm_120, DGX Spark의 GB10 포함)에 최적화된 C++ 기반 로컬 LLM 추론 엔진으로, OpenAI·Anthropic 호환 API 서버를 제공합니다.

### 주요 기능
- Qwen3.8-Flash-Next, DeepSeek-V4.1-Flash, Gemma 4, GLM-5.3-Flash 등 10개 계열 모델 지원
- VRAM에 들어가지 않는 MoE 전문가(experts)를 시스템 RAM에 두는 오프로딩과 다중 GPU(`peer` 모드) 지원
- MTP, DFlash 2, DSpark 등 모델별 드래프터를 이용한 speculative decoding(기본 활성화)
- 이미지·PDF 문서 입력과 일부 모델의 비디오 입력(FFmpeg, NVDEC 사용)
- 웹 UI 내장, 컨텍스트 최대 1M(모델별 상이), `.basalt` 전용 모델 포맷(NVFP4 양자화 등)

### 사용 시나리오
RTX 50 시리즈 등 Blackwell GPU 워크스테이션이나 DGX Spark에서 대형 MoE 모델을 로컬로 구동하는 경우에 적합합니다. 기존 OpenAI/Anthropic SDK 기반 앱의 백엔드를 사내·오프라인 환경으로 바꾸거나, 긴 컨텍스트 문서 분석과 멀티모달 처리에 쓸 수 있습니다.

### 기술 스택
- C++와 CUDA 13 기반이며 CMake 3.24+, Ninja, GCC 13+, Python 3.12+가 필요합니다.
- Linux x64/Arm64와 Windows x64를 지원하고, Windows on Arm은 소스 빌드로 지원합니다.
- Strata 포크이며 Infernix, llama.cpp(ggml), NInfer의 커널을 차용했습니다.
- 설정은 `basalt_config.json`으로 관리하고 라이선스는 MIT입니다.

### 주목 이유
현재 3,948 stars를 얻었습니다. Blackwell의 NVFP4 같은 저정밀 연산과 MoE 모델이 늘어나는 흐름 속에서, 범용 엔진보다 특정 하드웨어에 특화해 속도를 높였다는 점이 주목받는 것으로 보입니다. 최신 모델을 빠르게 지원하는 점과 Discord 커뮤니티도 영향을 준 것으로 보입니다.

### 실용성 평가
Blackwell GPU와 CUDA 13이 필수라 하드웨어 진입 장벽이 높습니다. 프리빌트 바이너리는 glibc 2.38 이상이 필요해 Ubuntu 22.04에서는 직접 빌드하거나 컨테이너를 써야 합니다. 전용 `.basalt` 팩 변환이나 다운로드가 필요하고, 모델 빌드 옵션(`-DBASALT_MODELS`)도 지정해야 합니다. 개인 중심 프로젝트라 장기 유지보수 면에서는 주의가 필요하지만, 해당 하드웨어 보유자에게는 즉시 시험해 볼 만합니다.

---
