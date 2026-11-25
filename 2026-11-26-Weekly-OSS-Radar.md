# Weekly OSS Radar - 2026-11-26

> Auto-generated on 2026-11-26 05:02 KST

---

## 1. [alejandrobujan/tendedero](https://github.com/alejandrobujan/tendedero)

> Capture it. Copy it. Hang it all out to dry. A tiny native macOS app that hangs every screenshot, and anything you copy, on a line at the top of your screen, and finds any word on it.

- **Stars**: 3,434
- **Language**: Swift
- **Topics**: appkit, clipboard-manager, macos, macos-app, menu-bar-app, native-app, offline, productivity, screen-recording, screenshot-tool, screenshots, swift, swiftui
- **License**: NOASSERTION

### 한줄 요약
Tendedero는 스크린샷과 복사한 텍스트·링크·이미지를 화면 상단의 "빨랫줄"에 걸어 두고, 줄 위의 단어까지 검색할 수 있는 macOS 네이티브 메뉴 막대 앱입니다.

### 주요 기능
- **자동 보관**: 스크린샷, 화면 녹화, 복사한 텍스트(노트)·링크·이미지를 상단 줄에 즉시 걸어 둡니다. 데스크톱에는 저장하지 않으며, 플로팅 썸네일과 5초 대기도 없앱니다.
- **제스처 조작**: 클릭하면 복사, 길게 누르면 Markup 편집, 더블클릭하면 Preview 실행, Force click이면 Quick Look입니다. 앱이나 폴더로 드래그할 수도 있습니다. Shift-click 다중 선택, ⌘Z 실행 취소, Pin, Hold, Share(AirDrop 등)도 지원합니다.
- **검색**: `⌃⌥F`로 검색하면 스크린샷 속 텍스트(온디바이스 OCR)와 노트·링크 내용에서 일치하는 항목만 남깁니다.
- **프라이버시 보호**: 비밀번호 필드, 비밀번호 관리자가 비공개로 표시한 내용, Universal Clipboard 내용은 저장하지 않습니다.
- **단축키와 Finder 연동**: `⌃⌥T`로 줄을 표시하거나 숨깁니다. Finder 우클릭 메뉴의 "Hang on Tendedero"로 파일을 걸 수 있습니다.

### 사용 시나리오
자료 조사나 문서 작업 중에 여러 스크린샷과 복사한 문구를 모아 두고 필요한 것만 골라 메신저나 문서로 드래그할 때 좋습니다. "지난번에 캡처한 화면에 있던 단어"를 검색해 찾는 용도로도 쓸 수 있습니다. 데스크톱 정리나 화면 녹화 트리밍에도 활용할 수 있습니다.

### 기술 스택
Swift, AppKit, SwiftUI로 만든 네이티브 앱입니다. 앱 크기는 5.1MB이고 macOS 14 Sonoma 이상(Apple silicon·Intel)을 지원합니다. 구성은 `LinePanel`, `PeggedView`, `ScreenshotWatcher`, `ClipboardWatcher`, `SearchIndex` 등 기능별 파일로 나뉩니다. 네트워크 접근, 계정, 분석 도구는 없습니다. 15개 언어를 지원하며 한국어도 포함됩니다.

### 주목 이유
Stars는 3,434개이고, Trendshift의 일간·주간 Swift 트렌딩에 올랐습니다. 클립보드 관리와 스크린샷 도구를 하나의 직관적인 UI로 합친 점, 완전 오프라인·프라이버시 중심 설계, 그리고 Developer ID 서명과 Apple 공증을 거친 완성도 높은 배포가 주목받는 이유로 보입니다.

### 실용성 평가
무료이며 DMG나 Homebrew(`brew install tendedero`)로 바로 설치할 수 있어 즉시 쓸 수 있습니다. 다만 첫 실행 때 스크린샷 설정(썸네일 끄기, 저장 폴더 변경)을 대신 처리하도록 허용해야 합니다. 소스 빌드는 ad hoc 서명이라 재빌드할 때마다 데스크톱 접근 권한을 다시 요청합니다. 라이선스는 코드가 MIT이고 이름과 아이콘은 제외되므로, 포크하려면 별도의 이름과 아이콘이 필요합니다. 1인 개발 프로젝트라 장기 유지보수는 확인이 필요합니다.

---

## 2. [Renly1994/xiaotang-daozai](https://github.com/Renly1994/xiaotang-daozai)

> 岛仔 Daozai：Rust 构建的 Windows 桌面信息岛。音乐歌词、邮件验证码、日程提醒、待办与 AI 额度，让重要信息轻轻出现在屏幕顶部。

- **Stars**: 1,922
- **Language**: Rust
- **Topics**: desktop-widget, dynamic-island, egui, productivity, rust, windows
- **License**: MIT

### 한줄 요약
Daozai(岛仔)는 Rust와 egui로 만든 Windows용 오픈소스 데스크톱 "정보 섬(Dynamic Island)" 위젯입니다. 음악 가사, 메신저 알림, 일정, 할 일, AI 사용량을 화면 가장자리에 모아 보여줍니다.

### 주요 기능
- **알림·메일**: WeChat/QQ 읽지 않음 알림, IMAP 메일 열람, 인증코드 자동 인식과 클릭 복사를 지원합니다. 지원 메일은 QQ, 163, Gmail, iCloud 등입니다.
- **음악**: Windows 미디어 세션 기반으로 재생을 제어하고 가사를 표시합니다. NetEase, QQ Music 등과 호환됩니다.
- **일정·생산성**: Feishu, DingTalk, CalDAV, Exchange 캘린더를 연동하고 반복 할 일, 뽀모도로, 물 마시기 알림, 파일 선반, 클립보드 기록 30개를 제공합니다.
- **AI 사용량**: Codex, Claude, Gemini, Kimi, DeepSeek, Kiro 등의 한도와 잔액을 표시합니다.
- **외형**: 스킨 5종 × 노치/캡슐 2가지 형태, 상단·좌·우 도킹, 날씨(Open-Meteo)를 지원합니다.

### 사용 시나리오
업무 중 창을 전환하지 않고 인증코드를 복사하거나 회의 일정을 확인할 때 씁니다. 음악을 들으며 한 줄 가사만 띄워 두거나, 여러 AI 구독의 남은 한도를 상시 확인하는 개발자에게도 유용합니다.

### 기술 스택
Rust(stable, MSVC)와 egui/eframe으로 만들었고, Electron을 쓰지 않아 가볍습니다. 렌더링은 기본 OpenGL이고, 실패하면 Direct3D 12로 대체합니다. 비밀번호와 API Key는 Windows 자격 증명 관리자와 DPAPI로 보관합니다. 설정과 데이터는 `%APPDATA%\Daozai`에 저장합니다. 설치 파일은 NSIS로 패키징하고, 라이선스는 MIT입니다.

### 주목 이유
Star가 1,922개입니다. macOS의 Dynamic Island 스타일 위젯과 "AI 쿼터 모니터링" 수요가 맞물렸습니다. Codex, Claude, Kiro 같은 AI 코딩 도구를 여러 개 쓰는 사용자가 늘면서 한도를 한눈에 확인하려는 요구도 커졌습니다. Rust 네이티브라는 점과 중국 서비스(WeChat, Feishu 등) 연동도 주목받는 이유입니다.

### 실용성 평가
- 설치 파일(x64 exe)과 zip 포터블판이 있고 자동 업데이트도 지원해 바로 쓸 수 있습니다.
- Windows 10/11 x64 전용이며 macOS, Linux, ARM64는 지원하지 않습니다.
- 코드 서명이 없어 "알 수 없는 게시자" 경고가 뜹니다. SHA256 체크섬으로 검증하는 것이 좋습니다.
- DingTalk와 WeCom 캘린더 등 일부 연동은 실계정 검증이 끝나지 않았습니다.
- UI와 문서가 중국어 중심이고, 개인 개발 프로젝트라 장기 유지보수는 불확실합니다.

---

## 3. [pakerwreah/Calendr](https://github.com/pakerwreah/Calendr)

> Menu bar calendar for macOS - MVVM | RxSwift | AppKit | SwiftUI

- **Stars**: 2,462
- **Language**: Swift
- **Topics**: agenda, calendar, events, macos, meetings, menubar, mvvm, productivity, reminders, rxswift, schedule, work
- **License**: MIT

### 한줄 요약
Calendr는 macOS 메뉴 바에서 일정과 미리 알림을 바로 확인하고 관리할 수 있는 MIT 라이선스의 오픈소스 캘린더 앱입니다. 현재 star는 2,462개입니다.

### 주요 기능
- **메뉴 바 캘린더**: 메뉴 바에서 바로 달력과 이벤트·미리 알림(reminders)을 확인합니다.
- **자연어 이벤트 입력**: `Pickleball with Tom next Friday from 10 to 12 /sport`처럼 제목과 날짜·시간·기간·종일 여부·캘린더를 한 번에 입력합니다. 입력 중에 인식된 지시어가 하이라이트되고, 저장할 때 제목에서 제거됩니다. 영어와 체코어를 지원합니다.
- **다중 타임존 표시**: `HH:mm | HH:mm@GMT+2 'LT'` 형식으로 메뉴 바에 여러 시간대를 함께 표시합니다.
- **URL 스킴**: `calendr://date/feb%2010%202025`처럼 특정 날짜를 바로 엽니다. `NSDataDetector`를 쓰기 때문에 `today`, `tomorrow` 같은 상대 날짜는 일부만 지원합니다.
- **간편한 설치**: Homebrew cask와 GitHub Releases로 배포합니다.

### 사용 시나리오
회의가 많은 직장인이 메뉴 바에서 다음 일정을 확인하고, 문장 한 줄로 일정을 빠르게 등록하는 용도에 맞습니다. 해외 팀과 일하는 경우에는 여러 타임존을 메뉴 바에 띄워 두고 쓸 수 있습니다. URL 스킴은 다른 앱이나 자동화 도구와 연동할 때 쓸 수 있습니다.

### 기술 스택
- **언어**: Swift
- **아키텍처와 프레임워크**: MVVM 구조에 RxSwift를 쓰고, UI는 AppKit과 SwiftUI를 함께 사용합니다.
- **CI·모니터링**: GitHub Actions와 Bitrise로 CI를 돌리고 Sentry로 오류를 수집합니다.

### 주목 이유
README에 자연어 이벤트 입력 기능이 새로 추가되어 이번 주 관심을 받는 것으로 보입니다. 이는 macOS 생산성 앱에 자연어 입력을 넣는 최근 흐름과 맞닿아 있습니다. 숨은 기능인 다중 타임존 표시와 URL 스킴도 파워 유저에게 매력적입니다. 상세한 주간 star 증가량은 제공된 정보에 없습니다.

### 실용성 평가
Homebrew cask로 설치할 수 있고 CI와 릴리스 체계를 갖춰 즉시 쓸 수 있는 성숙한 프로젝트입니다. 다만 몇 가지 주의할 점이 있습니다.
- macOS 전용입니다.
- 자연어 파서는 영어와 체코어만 공식 지원합니다. 한국어 환경에서는 영어 파서를 직접 켜야 할 수 있습니다.
- URL 스킴의 상대 날짜 지원은 제한적입니다.
- 개인 개발자가 주도하는 프로젝트라 장기 유지보수는 후원과 개발자의 의지에 달려 있습니다.

---

## 4. [supreme-gg-gg/instagram-cli](https://github.com/supreme-gg-gg/instagram-cli)

> Instagram's CLI and TUI client -- The ultimate weapon against brainrot

- **Stars**: 2,217
- **Language**: TypeScript
- **Topics**: brainrot, cli, command-line-app, ink, instagram, messenger, productivity, react, terminal-graphics, terminal-ui, typescript
- **License**: MIT

### 한줄 요약
`supreme-gg-gg/instagram-cli`는 터미널에서 Instagram의 DM, 피드, 스토리, 알림을 키보드만으로 쓸 수 있게 해 주는 비공식 CLI/TUI 클라이언트입니다. MIT 라이선스이고 TypeScript로 작성됐습니다.

### 주요 기능
- **채팅 TUI**: `:select`, `:react`, `:reply`, `:unsend`, `:upload`, `:download` 명령과 vim 스타일 이동키(`:j`, `:k`)를 지원합니다. 마우스 클릭과 스크롤도 일부 됩니다.
- **피드, 스토리(BETA), 알림 보기**: `instagram-cli feed`, `stories`, `notify` 명령으로 실행합니다.
- **멀티 계정 관리**: `auth switch <username>`과 `--username` 플래그를 쓰며, 로그인 정보는 로컬에만 저장됩니다.
- **터미널 이미지 렌더링**: `ascii`, `halfBlock`, `braille`, `kitty`, `iterm2`, `sixel` 프로토콜을 터미널에 맞춰 자동 선택하거나 직접 지정합니다.
- **AI 에이전트용 one-turn 명령**: `inbox`, `send`, `read`, `reply`, `unsend`는 비대화형이며 `-o json` 출력을 지원합니다. `skills/instagram-skill/SKILL.md`도 제공합니다.

### 사용 시나리오
- 업무 중 피드나 릴스에 빠지지 않고 DM만 확인하고 싶을 때 씁니다.
- SSH로 접속한 Linux 서버나 VSCode 터미널 안에서 메시지를 주고받을 때 씁니다.
- AI 에이전트나 스크립트가 JSON 출력을 파이프로 받아 메시지를 읽고 보내는 자동화에 씁니다.

### 기술 스택
- TypeScript(Node.js v22 이상)와 React 기반 TUI 프레임워크 Ink를 사용합니다.
- 자체 제작 오픈소스인 Ink Picture(이미지 컴포넌트)와 Wax(라우팅)를 씁니다.
- npm(`@i7m/instagram-cli`)과 Homebrew로 설치하며, PyPI에도 `instagram-cli` 패키지가 있습니다. 한 저장소에서 두 클라이언트(TypeScript, Python)를 관리합니다.
- 설정 파일은 `~/.instagram-cli/config.ts.yaml`입니다.

### 주목 이유
- Star가 2,217개이며 Trendshift에도 올라 있습니다.
- "brainrot 방지"와 디지털 디톡스라는 주제가 요즘 관심사와 맞습니다.
- AI 에이전트용 JSON 출력과 Skill 지원이 에이전트 도구 사용 트렌드와 맞물립니다.
- Ink 기반 TUI 생태계의 성장도 한몫합니다.

### 실용성 평가
- 설치가 간단해서(`npm i -g`) 바로 써 볼 수 있고, 문서와 명령 체계도 잘 갖춰져 있습니다.
- 다만 Instagram 비공식 API에 의존하므로 프로토콜이 바뀌면 기능이 깨질 수 있습니다. 이슈를 제기할 때는 `~/.instagram-cli/logs/`의 로그를 첨부해야 합니다.
- Meta 이용약관 위반 가능성과 계정 제재 위험이 있어 주 계정 사용은 조심해야 합니다.
- 스토리는 아직 BETA이고, 봇 성격의 기능은 기여로 받지 않는다고 밝혔습니다.
- 개인 용도로는 쓸 만하지만, 중요한 계정이나 업무용 자동화에는 권하기 어렵습니다.

---

## 5. [westpoint-io/mimik](https://github.com/westpoint-io/mimik)

> 🎬 A browser extension and desktop app that turns your clicks into step-by-step guides with annotated screenshots 📖

- **Stars**: 1,936
- **Language**: TypeScript
- **Topics**: browser-extension, chrome-extension, documentation, firefox-extension, guide-generator, local-first, manifest-v3, privacy-first, productivity, react, screenshot, step-by-step-guide, tutorial, typescript, workflow, wxt
- **License**: MIT

### 한줄 요약
Mimik은 브라우저에서 클릭·입력·이동을 자동으로 캡처해, 주석이 달린 스크린샷이 포함된 단계별 가이드로 만들어 주는 로컬 우선(local-first) 브라우저 확장 프로그램입니다. 계정, 클라우드, 트래킹이 없습니다.

### 주요 기능
- **자동 캡처**: 클릭, 폼 입력, 단축키, 드래그, 페이지 이동을 단계로 기록합니다. 클릭한 요소를 강조하고 확대한 스크린샷을 만듭니다.
- **Smart blur**: 이메일, 전화번호, SSN, 카드번호, IP/MAC 주소를 감지해 마스킹합니다. 수동 blur 선택도 지원합니다.
- **AI 설명·음성 내레이션(선택)**: OpenAI 또는 Anthropic 키로 단계 설명을 생성합니다. DOM 컨텍스트(약 50~100 토큰)만 사용해 비전 모델보다 15~30배 저렴합니다. OpenAI 또는 Groq 키로 음성 내레이션을 받아쓸 수도 있습니다.
- **Guide Me 재생과 편집기**: 실제 페이지에서 다음 클릭 대상을 안내합니다. 편집기에서는 crop, 주석, 버전 이력 롤백을 지원합니다.
- **다중 내보내기**: 비디오(mp4/H.264, 음성 해설 옵션), GIF, PDF, DOCX, HTML, Markdown, `.mimik` 파일로 내보낼 수 있습니다.

### 사용 시나리오
- 사내 도구 사용법 문서화와 신규 팀원 온보딩
- 제품 튜토리얼과 고객 지원용 매뉴얼 제작
- 이슈 코멘트용 GIF 재현 영상 첨부
- Notion, GitHub, 위키에 붙여 넣을 Markdown 가이드 작성
- `.mimik` 파일을 이메일, Slack, 레포로 공유

### 기술 스택
- TypeScript, React 기반이며 WXT 프레임워크와 Manifest V3를 사용합니다.
- Chrome, Firefox, Edge를 지원하고, UI는 6개 언어로 제공됩니다.
- 모든 데이터와 내보내기는 클라이언트 측에서 처리하며 백엔드가 없습니다. `.mimik` 파일은 manifest, 스크린샷, README.md를 담은 zip입니다.
- 라이선스는 MIT입니다.

### 주목 이유
Star가 **1,936개**로, 클라우드 SaaS 대안(Scribe, Tango 등)에 대한 프라이버시 중심 오픈소스 대체재라는 점이 주목받는 것으로 보입니다. 로컬 우선과 BYO API key 흐름이 최근 트렌드에 맞고, AI 비용 절감 설계와 영상 voice-over 같은 기능도 관심을 끕니다.

### 실용성 평가
Chrome, Firefox, Edge 스토어에서 바로 설치해 쓸 수 있고, 기능이 풍부해 성숙도가 높은 편입니다. 다만 다음 점에 주의해야 합니다.
- Smart blur는 iframe, Shadow DOM, canvas/이미지 속 텍스트, `::before`/`::after` 콘텐츠를 가리지 못합니다. GDPR 목적이라면 스크린샷을 직접 확인해야 합니다.
- **Done** 이후 새로 나타나는 텍스트는 마스킹되지 않습니다.
- AI와 음성 기능을 켜면 텍스트나 오디오가 외부 제공자로 전송됩니다.
- favicon은 Google 서비스에서 가져옵니다.

---
