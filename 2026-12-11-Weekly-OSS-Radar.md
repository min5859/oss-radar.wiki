# Weekly OSS Radar - 2026-12-11

> Auto-generated on 2026-12-11 05:02 KST

---

## 1. [XiaomingX/ai-money-maker-handbook](https://github.com/XiaomingX/ai-money-maker-handbook)

> ai副业赚钱大集合，教你如何利用ai做一些副业项目，赚取更多额外收益。The Ultimate Guide to Making Money with AI Side Hustles: Learn how to leverage AI for some cool side gigs and rake in some extra cash. Check out the English version for more insights.

- **Stars**: 10,856
- **Language**: CSS
- **Topics**: awesome, jobleap
- **License**: Apache-2.0

### 한줄 요약
`XiaomingX/ai-money-maker-handbook`은 AI를 활용한 부업·수익화 아이디어, 사례, 창업 지식 글을 중국어로 모아 둔 큐레이션 문서형 레포지토리입니다. 코드가 아니라 문서와 링크 모음입니다.

### 주요 기능
- AI 부업 사례 모음: 영상, 이미지, 문구, 오디오, 라이브 방송 분야를 다룹니다.
- "AI 부업 시작 4원칙"을 제시합니다. 콘텐츠로 트래픽 확보, 곡괭이 팔기(도구 판매), 시간 투자, 자산화입니다.
- 검증된 기술 수익 모델을 정리했습니다. GPT 래퍼 사이트, API 애그리게이션, 계정 자동판매 사이트, 특화 AI 도구, 업종별 SaaS 등입니다.
- "0~1세 초기 스타트업 파트너를 위한" 31편 시리즈를 담았습니다. MAU/ARR/PMF, SAFE, LTV/CAC, ESOP, VIE, GDPR/CCPA, 투자 라운드, M&A/IPO 등을 다룹니다.
- 「프로그래머의 부업 수익 보감」 챕터(ch0443~0446)를 담았습니다. OpenClaw·Claude Code 설치 대행, 해외 광고 API 연동 등을 다룹니다.

### 사용 시나리오
- 개발자나 직장인이 퇴근 후 AI 부업 아이템을 고를 때 아이디어 목록으로 씁니다.
- 중국어권 개발자가 해외 진출(出海) 기술 스택, 결제, 컴플라이언스를 조사할 때 참고합니다.
- 초기 창업자가 투자 용어와 단위 경제 지표를 학습하는 용도로 씁니다.

### 기술 스택
- 언어는 CSS로 표시되지만 실질은 Markdown 문서 중심입니다. 빌드 가능한 애플리케이션이나 의존성은 없습니다.
- 구조는 README 하나와 챕터 `.md` 파일, 외부 블로그(Juejin, CSDN) 링크로 이뤄집니다.
- 라이선스는 Apache-2.0이고, 기여는 GitHub issue로 받습니다.

### 주목 이유
- Star는 10,856개로 높습니다. 토픽은 awesome, jobleap입니다.
- AI 에이전트와 Claude Code 같은 도구가 확산하면서 "AI로 수익 내기" 수요가 커졌고, 그 흐름에 맞아 관심을 받고 있습니다.
- 작성자의 관련 레포(indie-hacker-tools-plus 등)와 시리즈로 연결되어 유입이 이어집니다.
- 최신 챕터를 계속 추가하고 있어 활발해 보입니다.

### 실용성 평가
- 설치나 실행 없이 바로 읽을 수 있습니다.
- 대부분 중국어이고, 글이 개괄적이고 일반론 위주입니다. 수익 사례에 구체적 수치나 검증 근거가 부족합니다.
- 논문 대필, 영상 무단 퍼가기(搬运), 계정 판매 같은 항목은 저작권·약관·윤리 측면의 법적 위험이 있습니다.
- 아이디어 탐색과 영감용으로는 유용하지만, 그대로 따라 하기보다 직접 검증하는 것이 좋습니다.

---

## 2. [heyman/heynote](https://github.com/heyman/heynote)

> A dedicated scratchpad for power users

- **Stars**: 5,399
- **Language**: JavaScript
- **Topics**: developer-tools, editor, note-taking, notes, notes-app, productivity-tools, scratchpad
- **License**: NOASSERTION

### 한줄 요약
Heynote는 개발자와 파워 유저를 위한 전용 스크래치패드 겸 노트 앱으로, 하나의 거대한 영구 텍스트 버퍼를 블록 단위로 나눠 쓰는 데스크톱 앱입니다.

### 주요 기능
- **블록 기반 버퍼**: `Ctrl/Cmd + Enter`로 새 블록을 만들고, 블록마다 언어(JavaScript, JSON, Markdown 등)를 따로 지정할 수 있습니다.
- **구문 강조 및 자동 포맷팅**: C++, Go, Rust, Python, SQL, YAML 등 30여 개 언어를 지원합니다. 언어 자동 감지와 Prettier 기반 포맷팅(예: JSON 정리)도 제공합니다.
- **계산기·환율 변환**: Math.js 기반 Math/Calculator 모드와 통화 변환을 지원합니다.
- **멀티 버퍼와 검색**: 탭, 사이드바 버퍼 트리, 단일·다중 버퍼 검색, 인라인 이미지를 지원합니다.
- **편의 기능**: 멀티 커서, 다크/라이트 테마, 전역 단축키, Emacs 스타일 또는 커스텀 키 바인딩, 맞춤법 검사를 지원합니다.

### 사용 시나리오
실수로 전송하기 싫은 Slack 메시지 초안을 써 두거나, API의 JSON 응답을 붙여 넣고 정리할 때 쓸 수 있습니다. 회의 메모, 일일 To-do, 임시 코드 조각 보관, 간단한 계산에도 적합합니다. 전역 단축키로 언제든 바로 불러낼 수 있습니다.

### 기술 스택
JavaScript 기반 **Electron** 데스크톱 앱입니다. 에디터는 **CodeMirror**, UI는 **Vue**, 수식 처리는 **Math.js**, 포맷팅은 **Prettier**를 사용합니다. 테스트는 Playwright로 하고, Mac·Windows·Linux를 지원합니다. 라이선스는 NOASSERTION으로 표기돼 있어 사용 전에 직접 확인해야 합니다.

### 주목 이유
현재 star는 약 5,399개입니다. 최근 사이드바 버퍼 트리 기능이 추가됐고, 개발자 생산성 도구와 "가볍고 빠른 로컬 퍼스트 노트" 흐름에 맞아 관심을 받고 있는 것으로 보입니다. Notion 같은 무거운 도구의 대안으로 주목받는 맥락입니다.

### 실용성 평가
릴리스 바이너리와 CI 테스트, 공식 문서가 갖춰져 있어 바로 설치해 쓸 수 있는 성숙도입니다. 다만 모바일 앱은 범위 밖이라 지원하지 않고, 협업이나 동기화 기능은 README에 언급이 없습니다. 기여는 프로젝트 방향에 맞는 것만 받으며, 버그 수정은 환영합니다. 라이선스 조건은 도입 전에 확인하세요.

---

## 3. [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)

> The all-in-one local AI studio for your desktop: chat, image and video generation and a coding agent in one free, open source app. Windows and Linux. No Docker, no terminal, no cloud required.

- **Stars**: 7,150
- **Language**: TypeScript
- **Topics**: agent, ai-chat, ai-studio, all-in-one, coding-agent, desktop-app, flux, image-generation, linux, llm, local-ai, local-llm, open-source, privacy, self-hosted, stable-diffusion, uncensored, uncensored-ai, video-generation, windows
- **License**: AGPL-3.0

### 한줄 요약
Locally Uncensored는 채팅, 이미지·비디오 생성, 코딩 에이전트를 하나로 묶은 데스크톱용 올인원 로컬 AI 스튜디오입니다. Docker, 터미널, 설정 파일 없이 쓸 수 있는 AGPL-3.0 오픈소스입니다.

### 주요 기능
- **Chat**: 거부 없이 직접 답하는 abliterated 모델을 지원합니다. 이미지 질의, 문서 대화, 메모리, 페르소나, 음성 입출력이 가능하고, ChatGPT·Claude·Gemini 대화 내역도 가져올 수 있습니다.
- **Create**: 노드 그래프 없이 ComfyUI를 자동 설치·관리하며 FLUX, Wan, LTX 같은 모델로 이미지와 비디오를 만듭니다. 인페인팅, LoRA 스택, Character Studio도 지원합니다.
- **Code**: 코딩 에이전트가 diff를 먼저 보여주고, 테스트를 실행하며, `.lurules` 규칙을 적용합니다. Local API는 OpenAI 호환 주소로 열 수 있습니다.
- **Agent**: 웹 검색, 파일, 셸, MCP 서버를 쓰며, 모든 도구 호출은 권한 게이트를 거칩니다. 백그라운드 에이전트도 있습니다.
- **기타**: 모바일 원격 접속(QR + 패스코드), 모델 비교·벤치마크, Voice와 Computer control(Beta)이 있습니다.

### 사용 시나리오
- 개인정보를 외부로 보내지 않고 로컬 GPU에서 채팅, 이미지, 영상을 만드는 경우
- Ollama나 LM Studio 같은 기존 엔진을 연결해 하나의 UI로 통합 사용하는 경우
- 로컬 모델 기반 코딩 보조 도구를 쓰거나, 다른 도구에 OpenAI 호환 API를 제공하는 경우
- GPU가 부족할 때 옵션인 LU Cloud(크레딧 팩 €15, Hosted 월 €19)로 대형 모델을 돌리는 경우

### 기술 스택
Tauri v2(Rust 백엔드), React 19, TypeScript, Tailwind CSS 4, Vite 8로 구성됩니다. 이미지·비디오는 ComfyUI, 음성은 faster-whisper, Piper, Pipecat으로 처리합니다. Ollama, LM Studio, llama.cpp, vLLM 등 12개 엔진을 감지하며, 자체 LU Engine(Vulkan)도 제공합니다.

### 주목 이유
Star는 약 7,150개이고, 최신 v3.1.6(2026년 12월)이 Qwen 4 모델 지원과 Mac 이미지 모델 설치 수정을 내놓았습니다. 3.1.x에서는 코딩 에이전트 재설계, 스케줄 Watcher, 3D 생성, 긴 영상 제작이 추가됐습니다. 프라이버시를 중시하는 로컬 AI와 에이전트·멀티모달 통합 흐름에 맞는 프로젝트입니다.

### 실용성 평가
- **플랫폼**: Windows, Linux, Android는 바로 설치할 수 있습니다. macOS는 Apple Silicon 베타이고 일부 기능은 검증이 덜 됐습니다. iPhone은 심사 중입니다.
- **하드웨어**: 채팅은 RAM 8GB면 되지만, 이미지는 VRAM 6~8GB, 대형 비디오는 12GB 이상이 필요합니다.
- **주의점**: Windows 설치 파일은 아직 코드 서명이 없어 SmartScreen 경고가 뜹니다. Voice와 Computer control은 베타입니다. Cloudflare 터널로 원격 접속하면 종단간 암호화가 아닙니다. 서버용 headless 실행은 지원하지 않습니다.

---

## 4. [zed-industries/gpui](https://github.com/zed-industries/gpui)

> A GPU-accelerated, open-source UI framework for Rust that combines immediate and retained modes. 🚀

- **Stars**: 4,404
- **Language**: Rust
- **Topics**: cross-platform, desktop, framework, gpu, gpu-acceleration, gpui, gui, mobile, rust, web
- **License**: NOASSERTION

### 한줄 요약
GPUI는 Zed와 Delta를 만든 팀이 공개한, Rust용 GPU 가속 오픈소스 UI 프레임워크입니다. 즉시 모드(immediate)와 유지 모드(retained)를 결합했습니다. Stars는 4,404개입니다.

### 주요 기능
- **GPU 직접 렌더링**: 플랫폼별 그래픽 API(`Metal`, `DirectX 11`, `wgpu`, WebAssembly)로 직접 그리며 120fps를 목표로 합니다.
- **Tailwind 스타일 API**: Flexbox 레이아웃, 간격, 색상, 테두리, hover 상태를 Rust 메서드 호출로 작성합니다.
- **선언형 뷰와 명시적 상태**: Virtual DOM이나 hooks 없이, 일반 Rust 구조체를 갱신하고 `cx.notify()`를 호출하면 다음 프레임을 그립니다.
- **크로스 플랫폼**: macOS, Windows, Linux, 웹(WebAssembly)에서 동작하고, iOS는 실험적으로 지원합니다.
- **풍부한 예제와 문서**: 레이아웃, 텍스트 입력, 가상화 리스트, 커스텀 셰이더, 메뉴, AccessKit 예제가 있습니다.

### 사용 시나리오
- 에디터, IDE, 데이터 뷰어처럼 높은 반응성이 필요한 데스크톱 앱을 Rust로 개발할 때 사용합니다.
- Electron 대신 네이티브 성능을 내면서 웹 배포도 함께 노리는 도구를 만들 때 적합합니다.
- 대용량 리스트나 커스텀 셰이더가 필요한 그래픽 중심 UI를 만들 때도 쓸 수 있습니다.

### 기술 스택
- 언어는 Rust이며, 최신 stable 툴체인을 따릅니다(MSRV 보장 없음).
- 렌더링 백엔드는 Metal, DirectX 11, wgpu, WebAssembly입니다.
- 엔티티(entity)와 컨텍스트 기반의 상태 모델을 쓰고, 접근성은 AccessKit으로 지원합니다.
- 라이선스는 Apache-2.0이지만 GitHub 메타데이터에는 NOASSERTION으로 표시됩니다.
- 토픽은 `cross-platform`, `gpu`, `gui`, `mobile`, `web` 등입니다.

### 주목 이유
Zed 에디터의 UI 엔진이 독립 레포로 정리되어 공개되었고, 웹과 모바일(iOS 실험)까지 지원 범위를 넓혔습니다. 최근 Rust GUI 생태계(Slint, egui, Iced, Dioxus 등)가 활발해지면서, 실제 제품에서 검증된 프레임워크라는 점이 관심을 끌고 있습니다. 4,404 stars도 이런 관심을 보여 줍니다.

### 실용성 평가
- **장점**: Zed와 Delta로 프로덕션 검증을 거쳤고, 문서(gpui.rs)와 예제가 갖춰져 있으며 Discord 커뮤니티도 활발합니다.
- **주의점**:
  - 1.0 이전 버전이라 API가 깨지는 변경이 잦을 수 있습니다.
  - MSRV 보장이 없어 최신 Rust를 계속 따라가야 합니다.
  - Linux의 `calloop`, `khronos-egl` 같은 일부 의존성은 `[patch.crates-io]`로 포크를 직접 지정해야 합니다.
  - 라이선스는 NOASSERTION 표기와 번들 폰트, 예제 에셋의 별도 라이선스를 확인해야 합니다.
- 결론적으로, 변경을 감수할 수 있는 Rust 개발팀이 신규 데스크톱 앱에 시도해 볼 만한 단계입니다. 안정성이 최우선인 서비스에는 아직 신중해야 합니다.

---

## 5. [mhss1/MyBrain](https://github.com/mhss1/MyBrain)

> All-in-one productivity app and AI assistant with Tasks, Notes, Calendar, Diary and Bookmarks.

- **Stars**: 2,251
- **Language**: Kotlin
- **Topics**: android, chatbot, clean-architecture, gemini, gpt, jetpack-compose, koin, kotlin, kotlin-multiplatform, ktor, local-first, mvi, mvvm, notes-app, privacy, productivity, productivity-app, second-brain
- **License**: GPL-3.0

### 한줄 요약
**MyBrain**은 작업(Tasks), 노트, 캘린더, 일기, 북마크를 하나로 묶고 AI 어시스턴트까지 내장한 로컬 우선(local-first) 안드로이드 생산성 앱입니다(Kotlin, GPL-3.0, ★2,251).

### 주요 기능
- **통합 생산성 도구**: 우선순위·하위 작업·마감일·알림이 있는 Tasks, Markdown 노트(서식 바 제공), 일일 기분 기록과 그래프, 공유 메뉴를 통한 북마크 저장
- **AI 어시스턴트/에이전트**: 대화 중 객체를 첨부할 수 있고, 항목 생성·검색을 AI에 맡길 수 있음. 여러 대화를 병렬로 실행
- **AI 시각화**: 차트·표·다이어그램·실시간 앱 데이터를 렌더링해 대시보드에 고정
- **다양한 AI 공급자**: OpenAI, Gemini, Anthropic, OpenRouter, 로컬 서버(Ollama, LM Studio), 온디바이스 Gemini Nano
- **암호화 로컬 동기화**: 같은 네트워크 안에서 기기 간 동기화(AES-GCM)

### 사용 시나리오
클라우드 서비스 없이 개인 데이터를 직접 관리하려는 사용자가 할 일 관리, 메모, 일정 확인, 일기 작성을 한 앱에서 처리할 수 있습니다. "이번 주 할 일을 정리해줘"처럼 AI에 요청하거나, Ollama 등 로컬 LLM과 연결해 프라이버시를 지키는 "세컨드 브레인"으로 쓸 수 있습니다. 태블릿·폴더블 기기와 홈 화면 위젯도 지원합니다.

### 기술 스택
- **언어/프레임워크**: Kotlin Multiplatform, Compose Multiplatform(현재 Android 타깃), Navigation 3, Jetpack Glance 위젯
- **아키텍처**: Clean Architecture, MVI, 멀티 모듈
- **라이브러리**: Room, Paging, Koin, Ktor(클라이언트·CIO 서버·WebSocket), DataStore, WorkManager, Koog(AI 에이전트 프레임워크), ML Kit GenAI Prompt API
- **동기화**: Android NSD 기기 탐색, Zstandard 압축, ZXing QR 페어링

### 주목 이유
프라이버시 중시 흐름과 온디바이스·로컬 LLM 확산이 맞물려 있습니다. 노트 앱에 AI 에이전트와 생성형 시각화를 결합했고, Obtainium·GitHub Releases·Orion Store로 배포되어 FOSS 사용자층의 관심을 받습니다. 토픽에 `second-brain`, `local-first`, `gemini`가 포함된 점도 이 흐름을 보여줍니다.

### 실용성 평가
APK로 바로 설치해 쓸 수 있고, 기능 범위가 넓으며 Crowdin 번역과 기여 가이드도 갖췄습니다. 다만 현재 **Android 전용**이며(KMP 확장은 아직 계획 단계), iOS·데스크톱은 쓸 수 없습니다. 클라우드 AI를 쓰면 데이터가 외부 공급자로 전송되므로 민감한 정보는 로컬 모델 사용을 권장합니다. 또 GPL-3.0이라 파생물 배포 시 소스 공개 의무가 있습니다. 개인용으로는 충분히 쓸 만하지만, 팀 협업 기능은 없습니다.

---
