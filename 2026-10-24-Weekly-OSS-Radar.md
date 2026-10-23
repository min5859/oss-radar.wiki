# Weekly OSS Radar - 2026-10-24

> Auto-generated on 2026-10-24 05:02 KST

---

## 1. [SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red)

> claude-red is a curated library of offensive security skills designed for the Claude skills system. Each skill is a structured SKILL.md file that primes Claude with expert-level methodology for a specific attack surface — from SQLi to shellcode, EDR evasion to exploit development.

- **Stars**: 8,324
- **Language**: Python
- **Topics**: claude-ai, claude-pt, claude-skills, redteam, redteam-tools, skills
- **License**: MIT

### 한줄 요약
claude-red는 Claude Skills 시스템용으로 만든 공격 보안(offensive security) `SKILL.md` 모음 라이브러리입니다. SQLi부터 shellcode, EDR 우회까지 전문가 수준의 방법론을 Claude에 주입합니다.

### 주요 기능
- **78개 스킬, 23개 카테고리**: Web, Active Directory, Wireless, Cloud, Exploit Development, Fuzzing, C2, Supply Chain 등을 다룹니다.
- **온디맨드 로딩**: 대화 트리거(예: "SQL injection" 언급 시 `offensive-sqli`)에 따라 필요한 스킬만 로드하므로 컨텍스트 낭비가 적습니다.
- **다양한 설치 방식**: `git clone`, sparse-checkout(카테고리 단위), `install.sh`, Claude Code `--system-file`, Claude.ai 수동 붙여넣기를 지원합니다.
- **표준화된 구조**: frontmatter 규격과 스킬 템플릿(CONTRIBUTING.md)을 제공하고, 단일 공격면에 집중한 스킬을 지향합니다.
- **리포팅 유틸리티**: CVSS 스코어링과 증거 기준을 포함한 `offensive-reporting`, 빠른 점검용 `offensive-fast-checking`이 있습니다.

### 사용 시나리오
허가된 레드팀 엔게이지먼트, 버그 바운티 트리아지, 보안 연구, CTF 준비, 오퍼레이터 교육에 쓸 수 있습니다. 예를 들어 AD 환경 점검 때 Kerberoast, ADCS ESC1-15 방법론을 Claude에게 바로 참조시킬 수 있습니다.

### 기술 스택
- 레포 언어는 Python으로 표기되지만, 실질 콘텐츠는 Markdown 기반 `SKILL.md`입니다.
- 코드 의존성이 거의 없고, 설치는 `install.sh`(셸 스크립트) 정도입니다.
- `Skills/<카테고리>/<스킬명>/SKILL.md` 디렉터리 구조의 프롬프트 엔지니어링 자산 라이브러리입니다.
- 라이선스는 MIT입니다.

### 주목 이유
- **Stars 8,324**를 기록했고, Trendshift 주간 트렌딩 배지를 달았습니다.
- Claude Skills 생태계가 커지면서 도메인 특화 스킬 팩에 대한 수요가 늘고 있습니다.
- 와이파이/BLE/Zigbee/LoRa 등 무선 분야(14개)와 AI 보안까지 폭넓게 다루는 점이 차별점입니다.
- 목표는 약 130개 스킬이며, 현재 로드맵 Phase 3, 7, 8, 9가 완료됐습니다.

### 실용성 평가
- **즉시 사용 가능**: clone 한 번이면 설치되고, 진입장벽이 낮습니다.
- **성숙도**: 아직 개발 중입니다. 로드맵 상 AD/Cloud Identity/IoT 등 다수 단계가 "Planned"이고, 일부 카테고리(Active Directory, Cloud, Mobile 등)는 스킬이 1개뿐이라 깊이가 제한적입니다.
- **주의점**: 공격 기법 중심 콘텐츠이므로 반드시 **서면 허가된 범위**에서만 사용해야 합니다. 스킬 품질은 검증이 필요하고, Claude의 안전 정책에 따라 일부 요청이 거부될 수 있습니다. 또한 많은 스킬을 동시에 로드하면 컨텍스트 비용이 늘 수 있습니다.

---

## 2. [aipotheosis-labs/aci](https://github.com/aipotheosis-labs/aci)

> ACI.dev is the open source tool-calling platform that hooks up 600+ tools into any agentic IDE or custom AI agent through direct function calling or a unified MCP server. The birthplace of VibeOps.

- **Stars**: 4,921
- **Language**: Python
- **Topics**: agents, ai, ai-agents, api, developer-tools, function-calling, integration, llm, mcp, oauth2, open-source, permissions, tools, vibeops
- **License**: Apache-2.0

### 한줄 요약
ACI.dev는 600개 이상의 도구를 직접 function calling 또는 Unified MCP 서버로 어떤 agentic IDE나 커스텀 AI 에이전트에도 연결해 주는 오픈소스 tool-calling 플랫폼입니다.

### 주요 기능
- **600+ 사전 구축 통합**: Google Calendar, Slack, Vercel, Supabase, Cloudflare 등 주요 서비스를 몇 분 안에 연결합니다.
- **두 가지 접근 방식**: Unified MCP 서버 또는 경량 Python/TypeScript SDK를 통한 직접 function calling을 지원합니다.
- **멀티 테넌트 인증**: OAuth2 플로우와 시크릿 관리를 개발자와 최종 사용자 모두에게 제공합니다.
- **자연어 권한 경계와 동적 도구 탐색**: 에이전트 권한을 사람이 읽을 수 있는 규칙으로 제어하고, LLM 컨텍스트 과부하 없이 적합한 도구를 찾습니다.
- **Tool-use 로깅**: 에이전트의 도구 호출 내역과 발생한 문제를 확인할 수 있습니다.

### 사용 시나리오
- **VibeOps**: agentic IDE에 MCP 서버 하나만 추가해 배포, DB 설정, 디버깅을 AI가 처리하도록 하여 프로토타입을 실서비스로 전환합니다.
- 개인 비서 챗봇, 리서치 에이전트(Notion·Google Sheets 동기화), 아웃바운드 영업, 고객지원 에이전트를 구축할 수 있습니다.
- 서비스별로 OAuth와 API 클라이언트를 따로 구현하는 수고를 줄일 수 있습니다.

### 기술 스택
- 언어는 Python(backend)이며, frontend 개발자 포털이 별도로 있습니다.
- 구성은 백엔드 서버, 개발자 포털, 통합 정의, 그리고 별도 레포인 aci-mcp, aci-python-sdk, aci-typescript-sdk로 나뉩니다.
- 라이선스는 Apache-2.0이며, 특정 LLM 프레임워크에 종속되지 않습니다.

### 주목 이유
MCP 생태계가 빠르게 커지면서 여러 MCP 서버를 따로 관리하는 부담이 늘었습니다. ACI.dev는 인증, 권한, 도구 탐색을 통합해 이 문제를 해결합니다. 현재 star는 4,921개이며 Trendshift에도 등재되어 있습니다. 바이브 코딩 이후의 배포·운영 자동화를 뜻하는 "VibeOps" 개념도 화제를 모으고 있습니다.

### 실용성 평가
- 관리형 서비스(aci.dev)와 문서, SDK, 예제 에이전트가 갖춰져 있어 시작하기 쉽습니다.
- 셀프 호스팅은 backend와 frontend README를 따로 따라야 하므로 설정 부담이 있을 수 있습니다.
- 자연어 권한은 엄격한 보안 경계로 쓰기에는 한계가 있을 수 있으니, 운영 환경에서는 추가 검증이 필요합니다.
- 통합 600개 이상이라 해도 항목별 품질과 유지보수 수준은 다를 수 있습니다. 필요한 도구를 먼저 확인하세요.

---

## 3. [Renhuai123/ziwei-doushu](https://github.com/Renhuai123/ziwei-doushu)

> 紫微斗数开源排盘引擎 — 基于倪海厦《天纪》体系，含完整排盘算法、四化系统、格局知识库、古籍原文数据

- **Stars**: 6,814
- **Language**: TypeScript
- **Topics**: bazi, chinese-astrology, divination, fortune-telling, nextjs, open-source, purple-star-astrology, typescript, zi-wei-dou-shu, ziwei-doushu
- **License**: MIT

### 한줄 요약
倪海厦(니하이샤)의 《天纪》 체계를 기반으로 한 자미두수(紫微斗数) 오픈소스 명반(排盘) 엔진입니다. 67.5만 명반 × 13개 차원의 해석 데이터셋을 함께 공개합니다.

### 주요 기능
- **명반 엔진**: 명궁 배치, 오행국 결정, 14주성·보성 배치, 대한·유년 계산을 지원합니다.
- **정밀 보정**: 진태양시(경도차+균시차)와 중국 하령시(1986–1991)를 반영합니다. 윤달 4가지 기준과 만자시 날짜 전환은 설정으로 바꿀 수 있습니다.
- **사화·격국**: 사화 비성 시스템과 1100줄 이상의 격국 규칙 라이브러리를 갖췄습니다.
- **데이터셋 v4.0**: 명반 674,976개 × 13차원, 즉 8,774,688개 해석 구간입니다. 본문은 약 204억 자이고, 압축 시 161MB, 해제 시 56.6GB입니다.
- **고전·지식 데이터**: 《紫微斗数全书》 등 고전 원문, 니 선생 발언 1,848건, 14주성 × 12궁 지식 그래프를 담았습니다.

### 사용 시나리오
- 자미두수 서비스나 앱을 만들 때 명반 계산 코어로 씁니다.
- LLM 파인튜닝용 코퍼스나 RAG 검색 소스로 씁니다.
- 명리 연구와 데이터 분석, 격국 규칙 수정 후 A/B 비교에 씁니다.
- 브라우저에서 바로 명반을 그려 보는 Demo UI로 씁니다. API 키는 필요 없습니다.

### 기술 스택
- TypeScript, Next.js 16(App Router), Tailwind CSS, Framer Motion을 씁니다.
- 명반 계산은 iztro와 lunar-javascript를 기반으로 합니다.
- 핵심 로직은 `lib/ziwei/`에 있고, `npm test`로 768개 명반 회귀 테스트를 돌립니다. CI는 GitHub Actions로 구성했습니다.
- 데이터셋은 AI 없이 엔진과 해석 라이브러리로 결정적으로 생성하며, zstd JSONL 형식으로 배포합니다.

### 주목 이유
- Star가 **6,814개**입니다.
- 2026-10-15에 v4.0 데이터셋(v3.0 대비 명반 +30%, 용량 +71%)을 공개했습니다.
- 해석 문구를 니 선생 원문과 《全书》에 맞춰 줄 단위로 교정했습니다.
- 10-20에는 성요 밝기 기본값을 《斗数全书》 기준으로 바꿨습니다.
- 대규모 도메인 데이터셋을 오픈소스로 푸는 흐름과 맞물려 관심을 받는 것으로 보입니다.

### 실용성 평가
- 엔진은 바로 쓸 수 있고 테스트와 CI도 있어 성숙한 편입니다. 다만 저자가 "전담 유지보수 제품이 아닌 공개 스냅샷"이라고 밝혔습니다.
- **오픈소스가 아닌 부분**: 해석 문구 라이브러리(`db-analysis.ts`는 자리표시자), AI 프롬프트, 백엔드 API(`/api/interpret` 등)입니다. AI 해석은 직접 구현해야 합니다.
- **라이선스**: 코드는 MIT, 데이터는 CC BY 4.0(출처 표기 필요)입니다. 니 선생 발언 부분은 CC BY-NC-SA 4.0이라 상업 이용이 불가합니다.
- **데이터셋 주의점**: v4.0은 구 기본값인 "현대 수정 v2" 밝기 기준으로 생성되어 현재 엔진 출력과 다를 수 있습니다. 진태양시 보정도 적용되지 않았습니다.
- 육친(六亲) 판단은 참고용으로만 보라는 한계도 명시되어 있습니다.

---

## 4. [Kuddev/pebrel](https://github.com/Kuddev/pebrel)

> AI-native, GPU-accelerated terminal emulator for Windows with SSH, persistent sessions, split panes, and first-class AI CLI workflows.

- **Stars**: 3,585
- **Language**: Rust
- **Topics**: ai-cli, ai-terminal, claude-code, codex, conpty, developer-tools, gpu-accelerated, opengl, powershell, rust, session-persistence, split-panes, ssh, ssh-client, terminal, terminal-emulator, windows
- **License**: GPL-3.0

### 한줄 요약
Pebrel(구 Nebula)은 Rust와 GPUI로 만든 GPU 가속 터미널 에뮬레이터입니다. SSH/SFTP, 분할 패널, Claude Code·Codex 같은 AI CLI 워크플로를 한 데스크톱 작업공간에서 쓸 수 있습니다. 현재 3,585 stars이고 라이선스는 GPL-3.0입니다.

### 주요 기능
- **터미널·세션 관리**: 탭, 드래그 가능한 분할 패널, 워크스페이스 레이아웃 저장, AI 대화 복원, Windows 백그라운드 상주를 지원합니다.
- **지능형 자동완성**: 자체 엔진이 Git 브랜치, npm 스크립트, SSH 설정, WSL 배포판, 파일명을 제안합니다. 셸 플러그인이나 AI 요청이 필요 없습니다. Inline, List, Hybrid 모드가 있습니다.
- **SSH·SFTP**: 호스트 라이브러리, 점프 호스트와 프록시, 키 인증, 파일 업로드/다운로드를 지원합니다.
- **AI CLI 통합**: Claude Code와 Codex의 활동 상태 아이콘, 알림, 답변 리더(Markdown, 수식, 이미지 미리보기), 클립보드 이미지 경로 삽입 기능이 있습니다.
- **설정**: Lua 설정과 실시간 리로드, 11개 UI 언어, 명령 팔레트를 제공합니다.

### 사용 시나리오
여러 AI 코딩 에이전트(Claude Code, Codex, OpenCode)를 분할 패널에서 동시에 돌리면서 각 에이전트의 진행 상태와 알림을 한눈에 확인할 때 유용합니다. 원격 서버를 SSH로 관리하며 SFTP로 파일을 옮기는 Windows 개발자에게도 적합합니다. WSL과 PowerShell을 오가는 환경에서도 쓸 수 있습니다.

### 기술 스택
- Rust (2024 edition), GPUI 기반 네이티브 UI, OpenGL ES 2.0+ 렌더링
- Windows ConPTY 사용, WebView 없이 Markdown과 수식을 네이티브로 렌더링
- Windows 10 1809+/11(x64)은 안정 버전, Linux(glibc 2.35+)와 macOS 14+(arm64/x64)는 Preview 빌드
- 내부 Cargo 패키지명은 아직 `nebula`입니다. 빌드는 `cargo build --release --locked -p nebula --bin pebrel --features gpui-shell`로 합니다.

### 주목 이유
Claude Code, Codex 같은 AI CLI 에이전트 사용이 늘면서 여러 에이전트 세션을 관리하는 "에이전트 친화적 터미널" 수요가 커졌습니다. 그 흐름에 맞춰 Windows 중심으로 AI 상태 표시, 세션 복원, 알림을 갖춘 점이 주목받는 것으로 보입니다. 2.1 버전에서 Linux와 macOS 지원이 추가된 점도 있습니다. 다만 star 증가의 구체적인 원인은 README만으로는 확인되지 않습니다.

### 실용성 평가
Windows에서는 설치형 `.exe`와 포터블 ZIP이 있어 바로 써 볼 수 있습니다. Linux와 macOS는 Preview 단계입니다. macOS 빌드는 ad-hoc 서명이라 첫 실행 시 "Open Anyway" 조작이 필요합니다. GPL-3.0이라 상업적 재배포나 포크에는 제약이 있습니다. 이름 변경(Nebula → Pebrel)의 흔적이 남아 있고, 후원사 홍보 문구가 README에 포함되어 있습니다. AI 세션 복원은 지원되는 CLI와 세션 ID가 있어야 동작합니다. 기능은 풍부하지만 아직 빠르게 변하는 프로젝트이므로 안정성은 직접 검증해 보길 권합니다.

---

## 5. [fuxicodex/Fuxi](https://github.com/fuxicodex/Fuxi)

> FuXi is a fast, self-contained AI coding agent that lives in your terminal — edit code, run commands, and drive tools, with cost-aware routing across LLM providers.

- **Stars**: 3,234
- **Language**: Python
- **Topics**: agent, ai, ai-agent, ai-coding, autonomous-agent, cli, code-assistant, coding-agent, coding-assistant, developer-tool, developer-tools, go, golang, llm, mcp, openai-compatible, productivity, terminal, terminal-app, tui
- **License**: NOASSERTION

### 한줄 요약
FuXi는 터미널에서 코드를 읽고 수정하며 명령 실행과 도구 호출까지 수행하는, 단일 정적 바이너리 형태의 AI 코딩 에이전트(star 3,234)입니다.

### 주요 기능
- **TUI 기반 코딩 에이전트**: 코드 읽기·파일 편집·명령 실행을 터미널에서 처리합니다.
- **비용 인식 라우팅과 자동 failover**: 여러 LLM provider 사이에서 비용을 고려해 라우팅하고, 장애 시 자동 전환합니다.
- **Bring your own key + MCP client**: 자체 API 키나 FuXi 관리형 모델을 쓸 수 있고, MCP 도구를 연동합니다.
- **권한 모드**: 민감한 도구 호출은 승인을 요청합니다. `--dangerously-skip-permissions`, `plan` 모드 등을 지원합니다.
- **Self-updating**: 설치와 업그레이드가 같은 명령이며, `fuxi doctor`로 환경을 점검합니다.

### 사용 시나리오
- "실패하는 테스트를 고쳐줘" 같은 프롬프트로 리포지토리 단위 버그 수정을 맡길 때
- `fuxi setup-token`으로 CI나 헤드리스 환경에서 자동화할 때
- 컨테이너나 VM 안에서 권한 승인 없이 대규모 리팩터링을 돌릴 때
- OpenAI 호환 등 여러 provider를 오가며 비용을 최적화할 때

### 기술 스택
- 토픽과 README 기준으로 **Go**로 작성되었고, 런타임 의존성이 없는 단일 정적 바이너리로 배포됩니다. GitHub 언어 표기는 Python이지만 이는 문서·설치 스크립트 때문으로 보입니다.
- 설정은 `~/.fuxi/config.yaml`에 두고, 세션·체크포인트·메모리·감사 로그는 로컬에 저장합니다.
- 멀티 윈도우 조정, 영속성, 라우팅 계층을 갖춘 구조입니다.

### 주목 이유
Claude Code, Codex CLI 등 터미널 코딩 에이전트 경쟁이 거센 가운데, FuXi는 provider 중립성과 비용 라우팅을 내세웁니다. 또 약 **200만 줄**의 코드를 FuXi 스스로 작성했다고 주장해 "자기 부트스트랩" 사례로 화제가 되고 있습니다. 중국어 문서도 제공해 아시아권 개발자 관심이 큽니다.

### 실용성 평가
- 설치가 간단하고 문서(usage, architecture, benchmark)가 충실해 바로 써볼 수 있습니다.
- 제품 소스는 **Proprietary**(라이선스 NOASSERTION)이며, 이 저장소에는 문서·설치 스크립트·이슈 트래커만 공개됩니다. 오픈소스가 아닙니다.
- 사용하려면 FuXi 계정 등록과 로그인이 필요합니다.
- `curl | bash` 설치 방식과 `bypassPermissions` 모드는 보안상 주의해야 하고, 가급적 샌드박스에서 사용하세요.
- 200만 줄 자작 주장과 벤치마크는 독립 검증이 필요합니다.

---
