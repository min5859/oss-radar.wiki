# Weekly OSS Radar - 2026-10-25

> Auto-generated on 2026-10-25 05:02 KST

---

## 1. [Nutlope/hallmark](https://github.com/Nutlope/hallmark)

> Anti-AI-slop design skill for Claude Code, Cursor, and Codex.

- **Stars**: 31,961
- **Language**: CSS
- **License**: MIT

### 한줄 요약
Hallmark는 Claude Code, Codex, Cursor, OpenCode에서 사용하는 디자인 스킬입니다. AI가 만든 티가 나는 "AI slop" 디자인을 피하면서, 48개 테마 중 하나를 골라 용도에 맞는 웹페이지를 생성합니다.

### 주요 기능
- **48개 테마 카탈로그**: 각 테마는 종이, 타입, 색, 표면, 컴포넌트, 텍스처를 갖춘 하나의 "재료"입니다. 파일당 최대 8KB이고, 완성된 페이지 이미지가 함께 제공됩니다.
- **sloplint 품질 검증**: 실제 브라우저에서 8가지 너비로 렌더링해 기계적 티가 나는 패턴을 잡아냅니다. 예를 들면 모든 제목 위의 eyebrow, 대문자 라벨, 한 단어만 색을 입힌 헤드라인, 모든 페이지 끝의 이메일 가입 폼이 있습니다. 마지막에는 새 컨텍스트의 리뷰어가 최종 검토합니다.
- **3단계 게이트**: Floor(대비, 포커스, 모션 감소, 사실 날조, 모바일 깨짐은 절대 배포 불가), Reflex(근거를 남기면 예외 가능), Finish(배포를 막지 않는 마감 점검)로 나뉩니다.
- **redesign / audit**: `/hallmark redesign <path>`는 콘텐츠와 연결(링크, 필드, 핸들러)을 유지한 채 재설계합니다. `/hallmark audit <path>`는 리포트만 냅니다.
- **실제 자산 활용**: Wikimedia Commons의 openly licensed 사진 755장을 주제별로 고르고 출처를 표기합니다. 사용자 제품의 URL이나 dev server를 지정하면 스크린샷도 직접 캡처합니다.

### 사용 시나리오
- 스타트업 랜딩 페이지나 예약, 쇼핑, 뉴스레터 페이지를 빠르게 만들 때 씁니다. 페이지가 해당 목적(예약, 구매, 구독)을 중심으로 구성됩니다.
- 기존 AI 생성 페이지가 밋밋해 보일 때 redesign으로 개선하거나 audit으로 문제점만 점검할 수 있습니다.
- "custom"을 지정하면 테마 없이 프롬프트만으로 고유한 디자인을 만들 수 있습니다.

### 기술 스택
- 언어는 CSS 중심이며, 결과물은 자체 완결형 HTML+CSS입니다. 첫 CSS 주석에 설계 결정이 기록됩니다.
- `theme.mjs`, `sloplint.mjs`, `install.mjs` 등 Node 18+ 스크립트로 동작하고, 브라우저 검사에는 puppeteer-core와 Chrome이 필요합니다.
- 설치는 `npx skills add nutlope/hallmark -g`로 합니다. Claude Code 플러그인으로도 쓸 수 있고, 라이선스는 MIT입니다.

### 주목 이유
Together AI(Nutlope)가 만든 프로젝트로 star가 **31,961개**에 이릅니다. 생성형 AI 결과물이 모두 비슷해 보이는 문제가 커지면서, 코딩 에이전트용 "스킬" 생태계 안에서 디자인 품질을 규칙과 린트로 강제하는 접근이 호응을 얻고 있습니다. v2에서는 테마가 48개로 늘고 redesign/audit 기능이 추가됐습니다.

### 실용성 평가
설치가 간단하고 여러 에이전트 하네스를 지원해 바로 써볼 수 있습니다. 다만 브라우저 린트에는 Chrome과 puppeteer-core가 추가로 필요합니다. 정적 페이지 중심이라 복잡한 앱의 디자인 시스템에 그대로 적용하기는 어려울 수 있습니다. 테마 선택과 품질은 주관적이므로 결과물은 직접 검토해야 합니다.

---

## 2. [jbiaojerry/ebook-treasure-chest](https://github.com/jbiaojerry/ebook-treasure-chest)

> 欢迎来到电子书下载宝库，一个汇聚了各类电子书下载链接的地方。无论你是喜欢阅读经典文学、经管励志、终身学习、职场创业、技术手册还是其他类型的书籍，这里都能满足你的需求。 该库涵盖了帆书app(原樊登读书)、微信读书、京东读书、喜马拉雅等读书app的大部分电子书。

- **Stars**: 22,528
- **Language**: Python

### 한줄 요약
`jbiaojerry/ebook-treasure-chest`는 帆书(구 樊登读书), 微信读书, 京东读书, 喜马拉雅 등 독서 앱의 전자책 약 2만 권 이상의 다운로드 링크를 카테고리별로 모아 둔 중국어 전자책 링크 저장소입니다.

### 주요 기능
- 각 책을 epub, mobi, azw3 세 가지 포맷으로 제공해 Kindle 등 다양한 단말을 지원합니다.
- 문학(2711), 역사(1748), 과학(743), 경영(613) 등 수백 개 태그별 마크다운 목록(`md/*.md`)으로 분류합니다.
- GitHub Pages 기반 실시간 검색을 지원하며, 공백으로 구분한 다중 키워드 검색도 가능합니다.
- 인기 카테고리 인덱스와 후원자 명단(`sponsors.md`)을 제공합니다.

### 사용 시나리오
- 중국어 전자책을 e-ink 리더나 Kindle에서 읽고 싶은 독자가 책 이름, 저자, 태그로 검색해 내려받을 때 씁니다.
- 경영, 투자, 심리학, 프로그래밍(Python 28권, AI 7권 등) 같은 주제별로 독서 목록을 찾을 때 유용합니다.
- 중국어 학습자나 중화권 콘텐츠 연구자가 장르별 자료를 탐색하는 용도로도 쓸 수 있습니다.

### 기술 스택
- 언어는 Python으로 분류되지만, 실체는 코드가 아니라 데이터와 문서 중심 저장소입니다. 자동 생성된 마크다운 인덱스와 정적 페이지(GitHub Pages)의 JavaScript 검색 UI로 구성된 것으로 보입니다.
- 서버나 별도 의존성 없이 GitHub 정적 호스팅만 사용합니다.
- 라이선스와 토픽은 명시되어 있지 않습니다.

### 주목 이유
- Star 22,528개로 단기간에 큰 관심을 모았습니다.
- 실시간 검색 페이지를 추가해 사용성이 개선됐고, 독서 앱 콘텐츠를 한곳에 모아 접근성이 높아 입소문을 탄 것으로 보입니다.
- 다만 이번 주 급증의 구체적 원인은 README만으로는 확인되지 않습니다.

### 실용성 평가
- 사용 난이도는 낮고 검색 UI가 있어 즉시 활용할 수 있습니다.
- 하지만 저작권 문제가 큽니다. 상용 전자책을 무단 배포하는 링크 모음일 가능성이 높고, 라이선스도 없습니다. DMCA 삭제나 저장소 차단 위험이 있으며, 외부 링크의 안전성과 유효성도 보장되지 않습니다.
- 기업이나 공식 업무 환경에서는 사용을 권장하지 않습니다. 개인 사용 시에도 법적 책임과 보안(악성 파일)을 직접 검토해야 합니다. 소개용으로는 기술적 가치보다 트렌드 사례로서 의미가 큽니다.

---

## 3. [pollen-robotics/microduck](https://github.com/pollen-robotics/microduck)

> A Tiny biped duck robot 🦆

- **Stars**: 10,869
- **Language**: Rust
- **License**: Apache-2.0

### 한줄 요약
pollen-robotics/microduck은 강화학습(RL) 정책으로 움직이는 약 25cm, 800g 크기의 소형 2족 보행 오리 로봇의 "두뇌" 소프트웨어를 담은 Rust 기반 오픈소스 레포(Apache-2.0)입니다.

### 주요 기능
- Rockchip RK3566에서 50 Hz 제어 루프로 서보 15개를 신경망 정책으로 구동합니다.
- 게임패드 조종으로 보행하고, 바퀴를 달면 롤러 모드로 전환해 다른 정책을 로드합니다.
- 물건 집기, 넘어졌을 때 스스로 일어나기, 앉기, 공 차기, 오리 소리 내기를 지원합니다.
- 서명된 릴리스 업데이트와 헬스 체크 기반 자동 롤백을 지원합니다.
- WebRTC 카메라 스트리밍, ToF 깊이 센서, Bluetooth 제어(`duckctl`)를 제공합니다.

### 사용 시나리오
- 로봇을 구매해 `robotctl` 명령과 게임패드로 바로 조종합니다.
- 보행·균형 제어용 RL 정책을 연구하고 sim2real을 실험합니다.
- 실물 없이 `scripts/duck-sim`으로 MuJoCo 시뮬레이션 환경에서 실제 데몬을 테스트합니다.
- 교육·취미·로보틱스 프로토타이핑에 활용합니다.

### 기술 스택
- 언어는 Rust이며, 프레임워크 없이 단일 워크스페이스로 구성됩니다.
- 데몬은 `robotd`(제어 루프, 모터 버스), `updaterd`(업데이트), `configd`(wifi, 아이덴티티), `btd`, `padd`, `mediad`, `tofd`로 나뉩니다.
- 데몬 간 통신은 Unix 소켓 위의 JSON-RPC 단일 규약으로 통일했습니다.
- 정책은 별도 레포 `microduck_rl`(MuJoCo + PPO)에서 학습하고, ONNX로 내보내 로드합니다.

### 주목 이유
Stars가 10,869개로 소형 로봇 레포로는 이례적입니다. 귀여운 폼팩터와 시연 영상, 휴머노이드와 피지컬 AI에 대한 관심 증가가 맞물린 것으로 보입니다. 하드웨어와 소프트웨어, 학습 파이프라인을 함께 공개하고 설계 결정과 미해결 문제까지 문서화한 점도 관심을 끈 요인입니다.

### 실용성 평가
README 기준으로 문서가 잘 갖춰져 있고 CI, 안전한 업데이트 체계, 시뮬레이터가 있어 성숙도는 높아 보입니다. 다만 완전한 활용에는 전용 하드웨어(Pollen Robotics 판매 제품)가 필요합니다. 하드웨어가 없으면 시뮬레이션 위주로만 쓸 수 있습니다. 정책 학습은 별도 레포를 함께 이해해야 합니다. 버전 번호는 README에 명시되지 않았으므로 릴리스 페이지에서 확인하세요.

---

## 4. [CoderLuii/HolyClaude](https://github.com/CoderLuii/HolyClaude)

> AI coding workstation: Claude Code + web UI + 8 AI CLIs + headless browser + 50+ tools

- **Stars**: 2,589
- **Language**: JavaScript
- **Topics**: ai, ai-coding, anthropic, claude, claude-code, coding-agent, container, developer-tools, devtools, docker, docker-compose, gemini, headless-browser, openai, playwright
- **License**: MIT

### 한줄 요약
CoderLuii/HolyClaude는 Claude Code, 웹 UI(CloudCLI), headless Chromium, AI CLI 8종, 개발 도구 50개 이상을 Docker 이미지 하나에 담아 `docker compose up -d` 한 번으로 AI 코딩 워크스테이션을 띄워 주는 프로젝트입니다.

### 주요 기능
- **공식 Claude Code CLI 내장**: Max/Pro 구독(OAuth)과 Anthropic API key를 모두 지원하며, 자격 증명 중계(credential relay)는 하지 않습니다.
- **AI CLI 8종**: Claude Code, Gemini CLI, OpenAI Codex, Cursor, TaskMaster AI가 기본 포함입니다. Full 이미지에는 Junie, OpenCode, Pi Coding Agent가 추가됩니다.
- **브라우저 환경 사전 구성**: Chromium, Xvfb, Playwright 1.64.0을 설정해 두었고, `shm_size: 2g` 같은 Docker 함정도 처리했습니다.
- **개발 도구 50개 이상**: Node.js 26, Python 3, git/gh, ripgrep, DB 클라이언트, Vercel/Wrangler/Prisma 등이 들어 있습니다.
- **운영 편의 기능**: s6-overlay로 프로세스를 관리하고, PUID/PGID 매핑, Apprise 알림(100개 이상 서비스), 선택적 SSH/Mosh, Ollama 연동을 지원합니다.

### 사용 시나리오
- 홈서버, NAS, VPS, Raspberry Pi에 상시 가동하는 원격 AI 코딩 환경을 구축할 때
- 브라우저에서 접속해 어느 기기에서든 Claude Code로 작업할 때
- 여러 AI CLI의 출력을 비교하거나 Playwright로 UI 테스트와 스크린샷 자동화를 할 때
- 설정에 시간을 쓰지 않고 팀원이나 본인의 개발 환경을 빠르게 재현할 때

### 기술 스택
- **언어/런타임**: JavaScript 중심이며 Node.js 26, Python 3을 함께 사용합니다.
- **컨테이너**: Docker 이미지는 AMD64와 ARM64를 지원하고, `latest`(Full)와 `slim` 두 종류로 제공됩니다.
- **구성 요소**: entrypoint.sh → bootstrap.sh → s6-overlay(PID 1) → CloudCLI(:3001), Xvfb(:99) 순으로 기동합니다.
- **영속성**: `./data/claude`와 `./workspace`를 bind mount합니다.
- **라이선스**: MIT입니다.

### 주목 이유
Claude Code와 Codex, Gemini 같은 코딩 에이전트가 늘면서, 이를 격리된 컨테이너에서 웹으로 운영하려는 수요가 커지고 있습니다. "Stop configuring. Start building." 이라는 메시지와 구독 계정을 그대로 쓸 수 있다는 점이 맞물려 2,589 stars를 얻었습니다. 최신 릴리스는 v1.6.7이며, 공식 업스트림 릴리스로 도구를 계속 갱신하고 있습니다.

### 실용성 평가
설정이 간단하고 문서화도 잘 되어 있어 바로 쓸 수 있는 편입니다. 다만 다음 사항에 주의해야 합니다.
- 브라우저 프로파일 때문에 `SYS_ADMIN`, `SYS_PTRACE`, `seccomp=unconfined`가 필요합니다. 즉 컨테이너 보안이 느슨하므로 `127.0.0.1` 바인딩을 유지하고, 외부 접속은 포트포워딩 대신 Tailscale이나 Cloudflare Tunnel로 하세요.
- 상세 스캔에서 알려진 업스트림 취약점이 수용된 채로 남아 있습니다.
- Full 이미지는 용량이 큽니다. 용량이 부담되면 slim을 쓰세요.
- Kubernetes(Helm)는 아직 지원하지 않습니다.
- 1인 개발자가 관리하는 프로젝트이므로, 운영 환경에서는 버전을 고정(`X.Y.Z`)해서 쓰는 편이 안전합니다.

---

## 5. [onblog/miaomiao-bar](https://github.com/onblog/miaomiao-bar)

> A macOS clipboard workbench: text and pictures that land on the clipboard leave usable. 喵喵吧台：macOS 上的剪贴板工作台，文字和图片进了剪贴板就变成能直接用的样子。

- **Stars**: 1,966
- **Language**: JavaScript
- **Topics**: chinese, clipboard, clipboard-manager, electron, macos, menu-bar, productivity, typography, writing
- **License**: AGPL-3.0

### 한줄 요약
**miaomiao-bar(喵喵吧台)**는 클립보드에 들어온 텍스트·이미지를 메뉴바 패널에서 클릭 한 번으로 정리·변환해 바로 붙여넣을 수 있게 해주는 macOS용 클립보드 워크벤치입니다. 현재 v1.8.1이고 star는 1,966개입니다.

### 주요 기능
- **상황별 액션 21개**: 현재 클립보드 내용에 맞는 액션만 표시합니다. 예를 들어 서식 있는 텍스트일 때만 "일반 텍스트로" 항목이 나타납니다.
- **리치 텍스트 ⇄ Markdown 양방향 변환**: 웹 기사를 Markdown으로, Markdown을 Word·WeChat·Mail용 리치 텍스트로 바꿉니다.
- **중문 조판**: 중문과 영문 사이 공백을 넣고, 구두점을 전각으로 바꿉니다. 추적 파라미터(`utm_source` 등) 제거와 중복 줄 제거·정렬도 지원합니다.
- **이미지 처리**: 클립보드로 복사, Preview로 열기, Downloads 저장, R2/COS/OSS/MinIO 업로드를 지원합니다. 링크는 URL·Markdown·HTML·BBCode 형식으로 받을 수 있습니다.
- **히스토리와 Undo**: 기본 100개/200MB를 로컬에 보관하고, `⌥⌘Z`로 직전 작업을 되돌립니다.

### 사용 시나리오
웹 기사를 Markdown으로 정리하거나, 중영 혼용 문서의 띄어쓰기를 고치는 데 쓸 수 있습니다. 스크린샷을 자기 버킷에 올려 블로그용 링크를 바로 얻거나, 목록을 한 줄로 합치고 중복을 제거하는 작업에도 적합합니다. 주 대상은 글 쓰는 사람과 운영 담당자입니다.

### 기술 스택
- **언어/런타임**: JavaScript, Electron 45, Vite 기반 렌더러
- **런타임 의존성 0개**: AWS SigV4 서명, S3 PUT, 변환 로직을 모두 Node 내장 모듈로 직접 구현했습니다.
- **구조**: 액션은 Electron과 분리된 순수 함수이고 `node:test` 단위 테스트가 102개 있습니다. `contextIsolation`과 `sandbox`를 켰고, 비밀 키는 macOS Keychain으로 암호화합니다.

### 주목 이유
생산성·메뉴바 도구와 "의존성 없는 미니멀 Electron 앱"이라는 흐름에 맞습니다. 중문 사용자를 정확히 겨냥한 조판 기능, 로컬 우선 프라이버시, 자체 버킷 업로드가 차별점입니다. 1.8.0에서 이름을 喵喵吧台로 바꾸고 bar.wordtk.com으로 이전하며 관심이 늘었습니다.

### 실용성 평가
macOS 13+에서 Apple Silicon과 Intel 모두 dmg로 바로 쓸 수 있습니다. 다만 공증(notarize)이 아니라 ad-hoc 서명이라 첫 실행 때 우클릭 → 열기가 필요합니다. 라이선스는 AGPL-3.0과 상용의 듀얼이며, 이름과 아이콘은 오픈소스 허용 범위에 포함되지 않습니다. README에 프라이버시 설명이 일관되지 않은 부분도 있습니다. 한쪽은 익명 실행 신호와 업데이트 확인을 언급하고, 다른 쪽은 "텔레메트리·업데이트 확인 없음"이라고 적혀 있습니다. 도입 전에 설정에서 Anonymous usage를 끄는 것이 좋습니다. 개발자용 도구(Base64, 정규식 등)는 의도적으로 제외했습니다.

---
