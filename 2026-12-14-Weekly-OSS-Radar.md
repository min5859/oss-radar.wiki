# Weekly OSS Radar - 2026-12-14

> Auto-generated on 2026-12-14 05:02 KST

---

## 1. [antoniaci/blackbird](https://github.com/antoniaci/blackbird)

> An OSINT tool to search for accounts by username and email in social networks.

- **Stars**: 10,758
- **Language**: Python
- **Topics**: cybersecurity, osint, pentesting, python

### 한줄 요약
Blackbird는 사용자명(username)과 이메일로 600개 이상의 플랫폼에서 계정을 찾아내고, 무료 AI로 사용자 프로필까지 분석해 주는 Python 기반 OSINT CLI 도구입니다.

### 주요 기능
- **사용자명·이메일 검색**: `--username`, `--email` 옵션 하나로 600개 이상의 사이트를 빠르게 조회합니다.
- **WhatsMyName 연동**: 커뮤니티가 관리하는 WhatsMyName 데이터를 사용해 오탐(false positive)이 낮고 결과 품질이 높습니다.
- **AI 프로파일링**: `--ai` 옵션으로 계정이 발견된 사이트를 분석해 행동·기술 프로필을 생성합니다. 사이트 이름만 전송하고 민감 정보는 보내지 않으며, 하루 사용량 제한 안에서 무료입니다.
- **PDF/CSV 내보내기**: `--pdf` 옵션으로 AI 분석 결과가 포함된 보고서를 만들 수 있습니다.
- **스마트 필터**: 결과를 필터링하고 분석을 자동화합니다.

### 사용 시나리오
- 침투 테스트나 레드팀 활동에서 대상의 디지털 발자국을 조사할 때 씁니다.
- 보안 담당자가 계정 도용이나 사칭 여부를 확인할 때 씁니다.
- 디지털 포렌식이나 사이버 범죄 수사에서 동일 인물이 여러 서비스에 만든 계정을 연결할 때 씁니다.
- 개인이 자신의 온라인 노출 범위를 점검할 때 씁니다.

### 기술 스택
- 언어는 Python이고, `pip install -r requirements.txt`로 설치하는 CLI 구조입니다.
- 검색 데이터는 WhatsMyName 프로젝트의 사이트 정의에 의존합니다.
- AI 기능은 `--setup-ai`로 API 키를 발급받아 외부 AI 엔진을 호출하는 방식입니다.
- 리눅스에서는 서드파티 설치 도구 OTinstaller로도 설치할 수 있습니다.
- 토픽은 cybersecurity, osint, pentesting, python입니다.

### 주목 이유
GitHub star가 10,758개로, OSINT 분야에서 가장 인기 있는 도구 중 하나입니다. 이번 주 주목받는 이유는 README에서 강조하는 무료 AI 프로파일링 기능과 PDF 리포트 자동화입니다. 단순 계정 조회를 넘어 AI로 분석까지 해 주는 흐름이 최근 보안 도구의 트렌드와 맞습니다.

### 실용성 평가
- **장점**: 설치와 사용이 간단하고, 명령어 한 줄로 결과를 얻을 수 있으며, 문서(GitBook)도 제공됩니다.
- **주의점 1**: AI 기능은 외부 서비스에 의존하고 일일 사용 제한이 있습니다.
- **주의점 2**: 라이선스 정보가 메타데이터에 비어 있어, 상업적 이용 전에 확인이 필요합니다.
- **주의점 3**: 허가 없는 사용은 법적·윤리적 문제가 될 수 있습니다. README도 교육 목적으로만 쓰고 허가 없이 쓰지 말라고 명시합니다.
- **참고**: 설치 안내는 `p1ngul1n0/blackbird`를 가리키지만 분석 대상은 `antoniaci/blackbird`입니다. 저장소 이전이나 포크 여부를 확인하는 것이 좋습니다.
- **종합**: 합법적인 OSINT 조사에는 바로 쓸 수 있을 만큼 성숙한 도구입니다.

---

## 2. [amalshaji/portr](https://github.com/amalshaji/portr)

> Expose local http, tcp or websocket connections to the public internet

- **Stars**: 3,197
- **Language**: Go
- **Topics**: cli, developer-tools, golang, http, ngrok-alternative, ngrok-replacement, open-source, python, reverse-tunnel, self-hosted, shadcn-svelte, shadcn-ui, ssh-tunnel, svelte, tcp, tunneling
- **License**: AGPL-3.0

### 한줄 요약
Portr는 로컬 HTTP, TCP, WebSocket 서비스를 공개 인터넷 URL로 노출해 주는 셀프 호스팅형 터널 솔루션으로, ngrok의 오픈소스 대안입니다. 현재 star는 3,197개입니다.

### 주요 기능
- 로컬 HTTP, TCP, WebSocket 서비스를 공개 HTTPS URL로 노출합니다. `portr http 9000 -s amal-test`처럼 서브도메인도 지정할 수 있습니다.
- `localhost:7777`에서 내장 인스펙터를 제공합니다. 요청과 응답 확인, 헤더·바디 수정 후 재전송(replay), WebSocket 세션과 프레임 모니터링이 가능합니다.
- `portr.enable` 라벨만 추가하면 Docker Compose 서비스를 터널링할 수 있습니다.
- `portr logs` 명령으로 `~/.portr/db.sqlite`에 저장된 요청 로그를 조회하며, `--json` 출력도 지원합니다. AI 에이전트가 쓰기에도 적합합니다.
- 팀, 사용자, 연결을 관리하는 관리자 대시보드를 제공합니다.

### 사용 시나리오
- 소규모 팀이 개발 서버를 공개 URL로 공유해 QA를 받거나 데모를 보여줄 때 씁니다.
- Stripe, GitHub 등 외부 서비스의 웹훅을 로컬에서 테스트하고 디버깅할 때 씁니다.
- ngrok의 유료 정책이나 제한을 피해 자체 도메인으로 터널 서버를 운영하고 싶을 때 씁니다.

### 기술 스택
- 언어: 서버와 클라이언트는 Go로, 관리자 UI는 Svelte와 shadcn-svelte로 작성했습니다. 토픽에 Python도 있습니다.
- 전송 방식: 서버를 SSH 또는 WebSocket 터널 전송으로 운영할 수 있습니다. 생성된 클라이언트 설정이 사용할 전송 방식을 알려 줍니다.
- 구조: HTTP 터널은 기본적으로 워커 2개(`pool_size`로 조정 가능)를 띄우는 리버스 터널 구조입니다. 로컬 데이터는 SQLite에 저장합니다.
- 라이선스: AGPL-3.0입니다.

### 주목 이유
ngrok 대체재와 셀프 호스팅 수요가 계속 커지고 있습니다. 여기에 Docker Compose 연동, 에이전트 친화적 CLI 로그, Claude Code·Codex용 `portr-cli` 스킬 제공 같은 AI 에이전트 워크플로 지원이 더해져 관심을 끌고 있는 것으로 보입니다. Railway 원클릭 배포로 서버 구축 문턱도 낮췄습니다.

### 실용성 평가
공식 문서(portr.dev)와 설치 가이드가 갖춰져 있고 기능 범위가 넓어, 개발·스테이징 용도로는 바로 쓸 만합니다. 다만 README가 프로덕션 서버와 함께 쓰는 것을 권장하지 않는다고 밝히고 있습니다. AGPL-3.0이라 수정본을 네트워크 서비스로 제공하면 소스 공개 의무가 생길 수 있어, 사내 상용 활용 전에 라이선스를 검토해야 합니다. 서버는 직접 운영해야 하므로 도메인, 와일드카드 DNS, TLS 설정 부담도 있습니다.

---

## 3. [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk)

> Open-source, self-hosted customer support desk in a single binary. A lightweight alternative to Intercom, Zendesk, Chatwoot.

- **Stars**: 4,070
- **Language**: Go
- **Topics**: ai-agent, chat-widget, customer-service, customer-success, customer-support, customer-support-automation, golang, helpcenter, helpdesk, intercom, knowledge-base, livechat, omnichannel, self-hosted, support, ticketing-system, vue, zendesk
- **License**: AGPL-3.0

### 한줄 요약
LibreDesk는 이메일, 라이브챗, WhatsApp 문의를 하나의 인박스에서 처리하는 오픈소스 셀프호스팅 고객지원 데스크입니다. 단일 바이너리로 배포되며 Intercom, Zendesk, Chatwoot의 경량 대안을 지향합니다(Go, AGPL-3.0, star 약 4,070개).

### 주요 기능
- **옴니채널 공유 인박스**: 이메일, 라이브챗 위젯, WhatsApp(Meta Cloud API)을 통합합니다. 팀, 태그, 커스텀 상태·속성, 스누즈, 검색도 지원합니다.
- **Help center와 AI**: 다국어 지식베이스를 제공합니다. AI 어시스턴트가 지식베이스로 라이브챗에 응답하고 필요하면 상담원에게 넘깁니다. 상담원 copilot은 답장 초안 작성과 대화 요약을 돕습니다.
- **워크플로 자동화**: 자동화 규칙, 매크로, 용량 기반 자동 배정, SLA 관리를 제공합니다.
- **리포팅**: CSAT 수집과 응답 시간·해결률·상담원 활동 분석을 제공합니다.
- **관리·연동**: 역할별 권한, Google/Microsoft/OIDC SSO, 활동 로그, API와 webhook을 지원합니다.

### 사용 시나리오
- SaaS 비용이나 데이터 주권 문제로 Zendesk 같은 상용 도구를 쓰기 어려운 스타트업이나 기업이 자체 서버에 지원 데스크를 구축할 때 쓸 수 있습니다.
- 웹사이트 챗 위젯과 지식베이스 기반 AI 1차 응대로 상담 부하를 줄이고 싶을 때 적합합니다.
- 이메일과 WhatsApp으로 들어오는 문의를 SLA 기준에 따라 팀별로 분배하고 관리할 때 유용합니다.

### 기술 스택
- 백엔드는 Go, 프론트엔드는 Vue.js 3와 Shadcn UI입니다.
- 데이터 저장소는 PostgreSQL과 Redis입니다.
- 프론트엔드를 포함한 단일 바이너리로 배포합니다. Docker Compose, Railway 1-click 배포, 바이너리 직접 실행을 지원합니다.
- 번역은 Crowdin으로 관리하고, 인증은 OIDC 기반 SSO를 지원합니다.

### 주목 이유
- AI 에이전트와 고객지원 자동화가 이번 주 트렌드 키워드로 부상한 가운데, LibreDesk는 AI 어시스턴트와 copilot을 오픈소스로 내장했습니다.
- 상용 헬프데스크 가격 부담과 셀프호스팅 선호가 커지면서 Chatwoot의 대안으로 관심을 받고 있습니다.
- 인도 증권사 Zerodha 관련 프로젝트(Zerodha Tech 배지)라는 신뢰도와 단일 바이너리의 간편한 설치도 장점입니다.

### 실용성 평가
- Docker Compose나 Railway로 빠르게 시작할 수 있고, 라이브 데모와 공식 문서가 있어 바로 평가해 볼 수 있습니다.
- 기능 범위는 상용 제품에 가깝지만 프로젝트가 비교적 젊어서 대규모 운영 사례와 생태계는 아직 검증이 더 필요합니다.
- **AGPL-3.0**이므로 수정 후 서비스로 제공할 경우 소스 공개 의무를 검토해야 합니다.
- 자체 운영하려면 Postgres, Redis 관리와 이메일 인프라 설정이 필요합니다. WhatsApp은 Meta Cloud API 계정이 있어야 합니다.

---

## 4. [CM-idea/SnowAir](https://github.com/CM-idea/SnowAir)

> SnowAir 是一款轻量化效率工具，涵盖截图、录屏、演示、贴图、识别、翻译，剪切板，图片编辑，晾衣架等功能，自由高效，尽在轻雪。

- **Stars**: 1,431
- **Language**: C++
- **Topics**: annotation, canvas, clipboard, gif, image-editor, ocr, pdf, portable, productivity, screen-capture, screen-recorder, screenshot, screenshot-tool, snowair, tools, translation, whiteboard, windows
- **License**: Apache-2.0

### 한줄 요약
SnowAir(轻雪)는 截图·录屏·OCR·번역·클립보드·이미지 편집을 하나의 5MB급 단일 exe에 담은 Windows용 경량 생산성 도구입니다(C++, Apache-2.0, ⭐1,431).

### 주요 기능
- **스크린샷**: 영역·전체 화면·스크롤 롱 캡처(긴 웹페이지와 채팅 기록 이어붙이기), 캡처 되돌아보기 지원
- **화면 녹화**: MP4 또는 GIF/WEBP/PNG 애니메이션으로 저장하고, 녹화 중 주석도 가능
- **OCR/번역**: 기울어진 텍스트, 세로 텍스트, QR 코드를 인식하고, `Alt+C` 빠른 번역 팝업과 오프라인 구성요소를 제공
- **클립보드·이미지 편집**: 텍스트, 이미지, 파일, 색상값을 기록하고 OCR로 검색(`Alt+V`). 콜라주와 PDF/PPT 병합도 지원
- **발표 캔버스·고정(핀)**: 전체 화면 화이트보드와 화면 위 이미지 고정. 프로 버전은 슈퍼 액션, 화면 미러링, AI 모델 연동을 추가

### 사용 시나리오
강의나 발표 때 화이트보드에 필기하고 화면을 녹화할 수 있습니다. 버그 리포트용 GIF를 만들거나, 외국어 문서를 OCR로 번역할 수도 있습니다. 참고용 이미지를 화면에 고정해 두고 작업하거나, 클립보드 기록을 검색해 재사용하는 데도 적합합니다. USB에 넣어 설치 없이 쓰는 휴대용 환경에도 맞습니다.

### 기술 스택
Lite 버전은 C++ 네이티브 구현이고, 프로 버전은 Qt6 기반입니다. 설정은 `%AppData%\SnowAir\`에 저장되며, 같은 폴더에 빈 `config.json`을 두면 포터블 모드로 동작합니다. 클립보드 기록은 DPAPI로 암호화할 수 있습니다. 오프라인 OCR은 PPOCR 계열 엔진을, 오프라인 번역은 Bergamot과 Mozilla Firefox Translations 언어 팩을 사용하며, 모두 선택 플러그인입니다. 유휴 시 CPU 0%, 상주 메모리 약 5MB를 내세웁니다.

### 주목 이유
무겁고 광고가 붙은 중국계 캡처 도구의 대안으로, 설치 없는 초경량·무광고·오픈소스 포지셔닝이 주목받고 있습니다. 로컬 우선과 오프라인 AI/OCR 흐름, 그리고 Snipaste·ScreenCapture 계열의 올인원 트렌드와도 맞닿아 있습니다. 비교적 신생 레포가 약 1.4k star를 모았습니다.

### 실용성 평가
Windows 10 1809 이상(64비트)에서 Releases의 `SnowAir-Lite.exe`를 받아 바로 쓸 수 있어 즉시 사용성이 높습니다. 다만 몇 가지 주의할 점이 있습니다.
- 실행에 필요한 비공개 커스텀 Ling 분支가 공개되지 않아 소스 빌드가 불가능하므로, 완전한 오픈소스로 보기는 어렵습니다.
- Windows 전용이며, 문서가 주로 중국어입니다.
- 일부 기능(슈퍼 액션, 화면 미러링, AI)은 프로 버전에서만 제공됩니다.
- 온라인 OCR/번역은 외부 서비스에 접속하므로, 민감한 자료는 오프라인 모드를 권장합니다.

---

## 5. [tover0314-w/opentypeless](https://github.com/tover0314-w/opentypeless)

> Open-source AI voice typing for macOS, Windows, and Linux. Press a hotkey, speak naturally, get polished text in any app.

- **Stars**: 733
- **Language**: Rust
- **Topics**: ai, ai-tools, byok, cross-platform, desktop-app, dictation, linux, llm, macos, open-source, productivity, rust, speech-to-text, stt, tauri, typescript, voice-input, voice-typing, whisper, windows
- **License**: MIT

### 한줄 요약
OpenTypeless는 단축키를 누르고 말하면 어떤 앱에서든 AI가 다듬은 텍스트를 입력해 주는 오픈소스(MIT) 크로스플랫폼 음성 입력 데스크톱 앱입니다. Wispr Flow와 Superwhisper의 대안을 표방하며, macOS, Windows, Linux를 지원합니다.

### 주요 기능
- **AI 받아쓰기·교정**: STT로 받아 적은 뒤 LLM으로 문장을 정리합니다. Off, Minimal, Clean, Structured, Professional, Custom 스타일을 고를 수 있습니다.
- **Ask Anything**: 단축키로 음성 질문을 하면 작은 플로팅 카드에 답만 보여 주는 원샷 Q&A입니다.
- **선택 텍스트 편집·번역**: 선택한 텍스트에 음성 지시로 재작성, 요약, 교정, 번역(20개 이상 대상 언어)을 적용합니다.
- **앱 인식 글쓰기**: 활성 앱(이메일, 채팅, 문서, 코딩 도구 등)을 로컬에서 감지해 톤과 구조를 바꿉니다. 로컬 사전과 교정 규칙도 지원합니다.
- **자유로운 모델 선택**: BYOK, 관리형 Cloud, Ollama·Whisper 호환 로컬 엔드포인트 중 고를 수 있습니다.

### 사용 시나리오
Slack이나 Gmail에서 말로 답장을 쓰고, 코드 에디터에서 프롬프트나 이슈 설명을 구술할 때 씁니다. 문서 작업 중에는 선택한 문단을 말로 고치거나 번역할 수 있습니다. Ollama와 로컬 Whisper(Speaches)를 조합하면 오프라인에 가까운 환경에서도 쓸 수 있어, 개인정보에 민감한 사용자에게 맞습니다.

### 기술 스택
- **Tauri** 데스크톱 셸 위에서 **Rust** 백엔드가 동작합니다. 오디오는 cpal로 캡처하고, STT와 LLM 프로바이더, 출력, 앱 감지, SQLite 저장을 Rust가 맡습니다.
- 프론트엔드는 **React + TypeScript + Zustand**이고, 다국어는 i18next로 처리합니다. UI는 10개 언어를 지원합니다.
- 파이프라인은 녹음, STT, LLM, 키보드 또는 클립보드 출력 순입니다.
- 지원 STT는 Deepgram, AssemblyAI, Groq, OpenAI Whisper 등이고, LLM은 OpenAI, Claude, Gemini, DeepSeek 등입니다.
- API 키는 OS 자격 증명 저장소에 보관합니다.

### 주목 이유
Wispr Flow 같은 유료 AI 음성 입력 도구의 오픈소스 대안이라는 점이 주목받는 이유로 보입니다. 이번 주 star는 733개입니다. 현재 버전은 1.1.94로 릴리스가 매우 활발합니다. 음성 입력, 재작성, Q&A를 한 도구에 합친 점과 BYOK 및 로컬 모델 지원이 요즘 AI 데스크톱 도구 트렌드와 맞습니다.

### 실용성 평가
v1.1.x까지 빠르게 개발되고 있고 설치 파일(.exe/.msi, .dmg, .AppImage/.deb/.rpm)도 제공합니다. 다만 주의할 점이 있습니다.
- Windows 설치 파일에는 Authenticode 서명이 없을 수 있습니다.
- macOS는 공증 여부를 확인해야 합니다.
- Linux에서는 Wayland 환경에 `wtype`/`kwtype`이 필요하고, 전역 단축키가 불안정할 수 있습니다.
- 자동 습관 학습은 아직 없습니다.
- Cloud 모드는 오디오가 관리형 프록시를 거칩니다.

BYOK 설정으로 개인용으로 시도해 볼 만하지만, 조직 배포 전에는 서명과 권한을 검증해야 합니다.

---
