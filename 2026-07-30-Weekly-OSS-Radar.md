# Weekly OSS Radar - 2026-07-30

> Auto-generated on 2026-07-30 05:02 KST

---

## 1. [deepfakes/faceswap](https://github.com/deepfakes/faceswap)

> Deepfakes Software For All

- **Stars**: 56,183
- **Language**: Python
- **Topics**: deep-face-swap, deep-learning, deep-neural-networks, deepface, deepfakes, deeplearning, face-swap, faceswap, fakeapp, machine-learning, myfakeapp, neural-nets, neural-networks, openfaceswap
- **License**: GPL-3.0

### 한줄 요약
FaceSwap은 사진과 영상에서 얼굴을 인식·추출하고 딥러닝 모델을 학습해 얼굴을 교체하는 Python 기반 오픈소스 face swap 도구입니다.

### 주요 기능
- `extract` 단계로 원본 이미지·영상에서 얼굴 영역을 자동 추출
- `train` 단계로 두 인물의 얼굴 데이터를 학습해 교체 모델 생성
- `convert` 단계로 학습된 모델을 사용해 이미지나 영상에 새 얼굴 적용
- `python faceswap.py gui` 기반 GUI 제공
- `effmpeg` 및 ffmpeg 연계를 통한 영상 프레임 변환·재조합 지원

### 사용 시나리오
VFX 작업자, AI 연구자, 취미 개발자가 얼굴 합성 기술을 실험하거나 영화·풍자·교육 목적의 합법적 face swap 결과물을 만들 때 사용할 수 있습니다. 예를 들어 두 인물의 사진을 수집해 얼굴을 추출하고, 모델을 학습한 뒤 기존 영상 프레임에 변환 결과를 입히는 파이프라인으로 활용합니다.

### 기술 스택
주 언어는 Python이며, 딥러닝 기반 얼굴 인식·정렬·생성 모델을 사용합니다. README 기준 Windows, Linux, MacOS를 지원하고, 최적 성능을 위해 CUDA 지원 최신 GPU가 권장됩니다. Linux에서는 ROCm을 통한 여러 AMD GPU 지원도 언급됩니다. 아키텍처는 `extract → train → convert`의 단계형 워크플로우이며, CLI와 GUI 진입점을 모두 제공합니다.

### 주목 이유
`deepfakes/faceswap`은 Stars 56,183개의 대형 GPL-3.0 프로젝트로, `deep-learning`, `machine-learning`, `face-swap`, `deepfakes` 등 핵심 토픽을 폭넓게 포함합니다. deepfake 기술이 생성형 AI, 영상 합성, 콘텐츠 신뢰성 논의와 계속 연결되는 가운데, 이 프로젝트는 초창기부터 일반 사용자가 직접 실험 가능한 통합 도구를 제공했다는 점에서 상징성이 큽니다.

### 실용성 평가
즉시 실행 가능한 CLI와 GUI, 문서, Discord 및 Forum 커뮤니티가 있어 실험 진입성은 좋은 편입니다. 다만 고품질 결과를 위해 충분한 얼굴 데이터, GPU 자원, 모델 학습 시간이 필요하며, README도 비동의·은폐·부적절한 콘텐츠 제작을 명확히 금지합니다. 실무 활용 시 저작권, 초상권, 동의 여부, 합성물 표시 등 윤리·법적 검토가 필수입니다.

---

## 2. [dailydotdev/daily](https://github.com/dailydotdev/daily)

> daily.dev is the personalized developer news feed and community. Get the best tech content from 1000+ sources in your browser new tab or on mobile. Free and open source.

- **Stars**: 19,966
- **Language**: JavaScript
- **Topics**: ai, ai-news, browser-extension, chrome-extension, community, developer-marketing, developer-news, developer-portal, developer-tools, edge-extension, hacker-news-alternative, news-aggregator, news-feed, news-feed-aggregator, newsfeed, professional-networking, pwa, tech-news, tech-newsletters, vibe-coding-friendly
- **License**: AGPL-3.0

### 한줄 요약
daily.dev는 개발자를 위한 개인화 뉴스 피드, 커뮤니티, 검색 기능을 제공하는 무료 오픈소스 개발자 포털입니다.

### 주요 기능
- 1000개 이상의 신뢰할 수 있는 소스에서 개발 기사, 튜토리얼, 릴리스 노트, 기술 뉴스를 집계
- #webdev, #ai, #devops 같은 태그와 읽기 활동 기반 개인화 피드 제공
- Chrome 및 Microsoft Edge 새 탭 확장, Web App, iOS, Android 앱 지원
- Squads를 통한 개발자 커뮤니티, 콘텐츠 공유, 토론, 댓글 기능 제공
- 북마크, 읽기 목록, posts/tags/sources/discussions 통합 검색 지원

### 사용 시나리오
daily.dev는 매일 기술 트렌드를 따라가야 하는 개발자에게 적합합니다. 브라우저 새 탭을 개발자 맞춤 뉴스 홈으로 바꾸거나, 모바일에서 출퇴근 중 읽을 글을 저장하고, 팀이나 관심사가 비슷한 개발자들과 Squads에서 자료를 공유할 수 있습니다. Hacker News처럼 단일 랭킹 목록을 보는 대신, 자신이 따르는 기술 스택 중심으로 콘텐츠를 필터링하고 학습 루틴을 만들 때 유용합니다.

### 기술 스택
주 언어는 JavaScript이며, 저장소 라이선스는 AGPL-3.0입니다. 이 `dailydotdev/daily` 저장소는 중앙 허브 성격으로 문서, 커뮤니티 제안, 이슈, 프로젝트 안내를 담고 있고, 실제 frontend 애플리케이션은 `dailydotdev/apps` monorepo에서 관리됩니다. 로컬 실행은 Docker 기반이며, `docker compose up`, TypeORM migration, seed import, `npm run dev:oss` 흐름을 사용하고 앱은 `http://localhost:5002/`에서 실행됩니다.

### 주목 이유
이 프로젝트는 GitHub Stars 19,966개를 보유한 성숙한 개발자 뉴스 플랫폼입니다. AI, ai-news, developer-tools, news-aggregator, browser-extension, professional-networking 같은 토픽이 붙어 있어 최근 개발자 생산성 도구와 AI 중심 뉴스 소비 흐름에 잘 맞습니다. 특히 기술 콘텐츠가 폭증하는 상황에서 “개발자용 개인화 피드”라는 포지션은 Hacker News, dev.to, 뉴스레터를 보완하는 대안으로 주목받기 쉽습니다.

### 실용성 평가
실사용 관점에서는 즉시 활용 가능성이 높습니다. Chrome, Edge, Web App, iOS, Android를 모두 지원하고, 무료 핵심 기능에 더해 선택형 daily.dev Plus 구독 모델도 제공합니다. 다만 자체 호스팅이나 전체 서비스 로컬 구동 목적이라면 일부 서비스, 예를 들어 Daily Redirector, Daily Monetization, Authentication은 로컬 환경에서 준비되지 않았다는 제약이 있습니다. AGPL-3.0 라이선스 특성상 상업적 재사용이나 서비스형 배포를 고려한다면 라이선스 의무도 사전에 검토해야 합니다.

---

## 3. [different-ai/openwork](https://github.com/different-ai/openwork)

> The open-source alternative to Claude Cowork (powered by opencode)

- **Stars**: 17,768
- **Language**: TypeScript
- **License**: NOASSERTION

### 한줄 요약
OpenWork는 Codex, Claude Code, Cursor 등 여러 AI agent에서 동일한 skills, plugins, MCP 연결을 재사용·공유할 수 있게 해주는 오픈소스 데스크톱 및 조직 관리 플랫폼입니다.

### 주요 기능
- 하나의 OpenWork MCP로 여러 AI agent에서 공통 capabilities 사용
- `search_capabilities`, `execute_capability` 두 MCP tool을 통해 기능 검색 및 실행
- macOS, Windows, Linux용 데스크톱 앱 제공
- OpenWork Den을 통한 팀·조직 단위 권한, 모델 provider, plugin, skill 관리
- Google Workspace, Microsoft 365, remote MCP, Anthropic-compatible plugins 연동

### 사용 시나리오
개발자가 Codex, Claude Code, Cursor를 번갈아 쓰면서 매번 MCP 서버나 plugin을 다시 설정하지 않고, OpenWork에 등록한 workspace와 capabilities를 공통으로 쓰는 상황에 적합합니다. 팀에서는 특정 skill이나 plugin을 조직 전체, 팀, 개인 단위로 배포하고 접근 권한을 통제할 수 있어 AI 도구 표준화와 운영 관리에 유용합니다.

### 기술 스택
주 언어는 TypeScript이며, Electron 기반 데스크톱 앱과 Vite 개발 서버를 사용하는 구조로 보입니다. 패키지 관리는 `pnpm`을 사용하고, 로컬 개발은 `pnpm dev` 또는 다중 worktree용 `pnpm dev:worktree`로 실행합니다. MCP는 remote HTTP endpoint `https://api.openworklabs.com/mcp/agent`를 통해 Codex, Claude Code, OpenCode 등 MCP 호환 client와 연결됩니다.

### 주목 이유
Stars가 17,768개로 이미 높은 관심을 받고 있으며, “Claude Cowork와 Codex의 open-source alternative”라는 포지셔닝이 현재 AI coding agent 생태계의 핵심 흐름과 맞닿아 있습니다. 특히 AI agent가 늘어나면서 MCP, skill, plugin, SaaS 연결을 도구마다 중복 설정해야 하는 문제가 커지고 있는데, OpenWork는 이를 workspace와 조직 단위 control plane으로 풀려는 점이 주목됩니다.

### 실용성 평가
README 기준으로 설치 프롬프트, Codex·Claude Code·OpenCode 설정 예시, 데스크톱 앱 다운로드 링크가 제공되어 즉시 실험 가능성이 높습니다. 다만 라이선스가 `NOASSERTION`으로 표시되어 상업적 사용 전 실제 라이선스 확인이 필요합니다. 또한 조직 관리, inference provisioning, desktop policy 같은 기능은 강력하지만 운영 환경에서는 인증, 권한 모델, 외부 서비스 연결 보안 검토가 선행되어야 합니다.

---

## 4. [code-charity/youtube](https://github.com/code-charity/youtube)

> YouTube / Video Browser-Extension. [Top1 FOSS.]  Enrich your experience & choice! 🧰Smart features📌set & forget📌350+ tweaks. Longest-standing. Join🧩us?👨‍👩‍👧‍👧  ⋮ {playback|discovery|extra player buttons|quality|codec|full tab|full screen|no distraction|shorts}

- **Stars**: 4,506
- **Language**: JavaScript
- **Topics**: addon, chrome-extension, css3, entertainment, extension, playback-speed, player, productivity, subtitles, video, webextension, youtube, youtube-api, youtube-channel, youtube-player, youtube-playlist
- **License**: NOASSERTION

### 한줄 요약
`code-charity/youtube`는 YouTube 시청 경험을 세밀하게 조정할 수 있는 오픈소스 브라우저 확장 프로그램 `ImprovedTube`입니다.

### 주요 기능
- YouTube 플레이어 크기, 기본 해상도, 팝업 플레이어, 전체 화면 동작 조정
- 반복 재생, 스크린샷, 회전 버튼, 추가 플레이어 버튼 제공
- Shorts, 추천 영상, 카드, 주석 등 방해 요소 숨김
- 테마, 색상, 야간 모드 스케줄 등 UI 커스터마이징
- 단축키, 재생 속도, 자막, 품질, codec 관련 세부 설정 지원

### 사용 시나리오
YouTube를 학습, 리서치, 업무 참고 자료 시청에 자주 쓰는 사용자에게 유용합니다. 예를 들어 강의 영상을 항상 특정 화질로 열거나, 반복 재생과 스크린샷 버튼을 추가하거나, 추천 영상과 Shorts를 숨겨 집중 환경을 만들 수 있습니다. 광고 차단 하나에 초점을 둔 확장보다 “시청 환경 전체를 조정하는 도구”에 가깝습니다.

### 기술 스택
주 언어는 JavaScript이며, WebExtension 기반 브라우저 확장 구조입니다. Chrome, Firefox, Edge, Opera, Whale, Safari 등 여러 브라우저 배포 링크를 제공하며, 자체 UI 라이브러리인 `Satus`를 설정 화면 구성에 활용합니다. `_locales` 기반 다국어 번역 구조를 갖추고 있고, 한국어 `KO` 번역도 포함되어 있습니다.

### 주목 이유
이 레포는 GitHub Stars 4,506개를 보유한 장수 프로젝트로, README 기준 2012년부터 YouTube 변화에 맞춰 기능을 축적해 왔습니다. 설명에는 “350+ tweaks”가 언급되어 있고, 과거 소개에는 80개 이상, 기능 문서에는 90개 이상 기능을 강조합니다. Firefox 추천 확장으로 소개된 이력과 Chrome Web Store, Mozilla Add-ons 등 주요 브라우저 생태계 배포 경험도 신뢰도를 높입니다.

### 실용성 평가
실사용 가능성은 높습니다. 이미 여러 브라우저에서 설치 경로를 제공하고, 약 500,000 사용자 규모를 언급할 만큼 운영 경험이 있습니다. 다만 README가 매우 산만하고 Roadmap에 버그, 문서화, tooltips, UX 개선 항목이 남아 있어 신규 사용자는 설정 탐색이 복잡할 수 있습니다. 라이선스가 `NOASSERTION`으로 표시된 점은 재배포나 상업적 활용 전에 별도 확인이 필요합니다.

---

## 5. [lintsinghua/DeepAudit](https://github.com/lintsinghua/DeepAudit)

> DeepAudit：人人拥有的 AI 黑客战队，让漏洞挖掘触手可及。国内首个开源的代码漏洞挖掘多智能体系统。小白一键部署运行，自主协作审计 + 自动化沙箱 PoC 验证。支持 Ollama 私有部署 ，一键生成报告。支持中转站。​让安全不再昂贵，让审计不再复杂。

- **Stars**: 6,726
- **Language**: Python
- **Topics**: ai, bug-detection, code-audit, code-quality, code-review, developer-tools, devsecops, google-gemini, llm, react, sast, security-scanner, supabase, typescript, vite, vulnerability-scanner, xai
- **License**: AGPL-3.0

### 한줄 요약
DeepAudit은 Multi-Agent와 LLM을 활용해 코드 보안 감사, 취약점 탐지, Docker 샌드박스 PoC 검증, 리포트 생성을 자동화하는 오픈소스 보안 감사 플랫폼입니다.

### 주요 기능
- Orchestrator, Recon, Analysis, Verification Agent가 협업하는 Multi-Agent 심층 감사
- RAG 지식베이스와 AST 분석을 결합한 코드 의미 기반 취약점 탐지
- Docker 샌드박스에서 PoC 스크립트를 자동 생성·실행해 취약점 유효성 검증
- GitHub, GitLab, Gitea 프로젝트 가져오기와 ZIP 업로드 지원
- PDF, Markdown, JSON 형식의 감사 리포트 원클릭 내보내기

### 사용 시나리오
보안팀이나 개발팀이 오픈소스·사내 프로젝트를 배포 전 점검할 때 유용합니다. 기존 SAST 도구가 잡기 어려운 비즈니스 로직 취약점, 인증 우회, SSRF, SQL Injection, XSS, hardcoded secret 등을 LLM 기반 분석으로 탐색하고, 실제 악용 가능성을 PoC로 확인할 수 있습니다. Ollama 기반 로컬 모델도 지원해 민감한 코드가 외부 LLM 서버로 나가는 것을 피하려는 조직에도 적합합니다.

### 기술 스택
주 언어는 Python이며 백엔드는 FastAPI, 프론트엔드는 React 18, TypeScript 5.7, Vite 기반입니다. Python 3.11+, Node.js 20+, PostgreSQL 15+, Docker가 요구되며, LangChain, LangGraph, ChromaDB, LiteLLM, Tree-sitter, Semgrep 등을 활용합니다. UI는 Radix UI, TailwindCSS, shadcn/ui 계열로 구성됩니다.

### 주목 이유
DeepAudit은 GitHub Stars 6,726개를 기록한 보안·AI 결합 프로젝트로, “AI 보안 감사 에이전트”라는 흐름에 잘 맞습니다. README 기준 버전은 3.0.4이며, 폐쇄형 버전에서 49개 CVE와 6개 GHSA 보안 공지를 발견했다고 강조합니다. 특히 OpenClaw에서 Signature Verification Bypass, Code Execution, Credential Exposure 등 여러 취약점을 확인했다는 사례가 있어 단순 데모형 도구보다 실전 지향 이미지를 강하게 줍니다.

### 실용성 평가
Docker Compose로 한 줄 배포가 가능하고, OpenAI GPT-4o, Claude 3.5 Sonnet, Gemini Pro, DeepSeek V3, Qwen, Kimi, Ollama 등 다양한 LLM을 지원해 도입 장벽은 낮은 편입니다. 다만 AGPL-3.0 라이선스라 상용 서비스 통합 시 의무 사항을 검토해야 하며, LLM 분석 특성상 오탐·누락 가능성도 남습니다. 실제 운영에서는 권한 있는 코드베이스에 한해 사용하고, 자동 결과를 최종 판단으로 삼기보다 보안 리뷰 보조 도구로 쓰는 접근이 현실적입니다.

---
