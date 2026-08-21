# Weekly OSS Radar - 2026-08-22

> Auto-generated on 2026-08-22 05:02 KST

---

## 1. [plainhub/plain-app](https://github.com/plainhub/plain-app)

> 🔥 PlainApp is an open-source app that lets you securely manage your phone from a web browser. Access files, media, contacts, SMS, calls, and more through a simple, easy-to-use interface on your desktop.

- **Stars**: 6,552
- **Language**: Kotlin
- **Topics**: android, android-app, compose, compose-ui, f-droid, fdroid, filemanager, graphql, jetpack-compose, ktor, learning, material-you, music-player, note-taking, privacy-protection, productivity, rss, rss-reader, screen-mirroring, web
- **License**: AGPL-3.0

### 한줄 요약
PlainApp은 Android 스마트폰의 파일·미디어·연락처·SMS·화면 등을 같은 네트워크의 웹 브라우저에서 안전하게 관리하는 오픈소스 셀프호스팅 앱입니다.

### 주요 기능
- 데스크톱 앱이나 계정 없이 브라우저에서 파일 전송, 미디어 스트리밍, 연락처·SMS·통화 기록을 관리합니다.
- 알림 실시간 미러링과 오디오를 포함한 화면 공유·원격 제어를 지원합니다.
- TLS와 XChaCha20-Poly1305로 휴대전화와 브라우저 간 통신을 암호화합니다.
- Markdown 노트, RSS Reader, 미디어 플레이어, Pomodoro Timer 등 독립형 Android 도구를 제공합니다.
- P2P 채팅·파일 공유와 DLNA/Chromecast 기반 TV Cast, PWA 설치를 지원합니다.

### 사용 시나리오
USB 케이블 없이 PC로 사진과 문서를 옮기거나, 업무 중 데스크톱에서 SMS와 알림을 확인할 때 유용합니다. 클라우드 업로드가 곤란한 민감한 자료를 내부 Wi-Fi에서 관리하거나, 휴대전화 화면을 브라우저로 공유·제어하는 용도로도 활용할 수 있습니다.

### 기술 스택
주 언어는 Kotlin이며 Jetpack Compose·Compose UI·Material You 기반 Android 앱 구조를 사용합니다. Ktor와 GraphQL 관련 기술을 활용하며 웹 대시보드, PWA, 로컬 서버 기능이 결합된 형태입니다. Android 9.0 이상이 필요하고 라이선스는 AGPL-3.0입니다.

### 주목 이유
6,552 Stars를 확보했으며, 구독·광고·클라우드 의존 없이 AirDroid류의 관리 기능을 제공한다는 점이 돋보입니다. 개인정보 보호와 셀프호스팅 수요가 커지는 흐름에서 로컬 처리, 종단 간 암호화, F-Droid 배포까지 갖춘 대안으로 주목할 만합니다.

### 실용성 평가
Google Play, F-Droid, GitHub Releases에서 바로 설치할 수 있어 실사용 진입 장벽이 낮고 기능 범위도 넓습니다. 다만 동일 네트워크 연결과 Android 권한 설정이 필요하며, SMS·알림·화면 제어처럼 민감한 기능은 권한과 네트워크 신뢰성을 확인해야 합니다. 자체 빌드 시 별도의 keystore 설정도 필요합니다.

---

## 2. [massCodeIO/massCode](https://github.com/massCodeIO/massCode)

> A free, open-source developer workspace. Snippets, notes, HTTP requests, calculations, and dev tools in one local-first app.

- **Stars**: 6,961
- **Language**: TypeScript
- **Topics**: api-client, code-snippets, developer-tools, electron, http-client, knowledge-base, linux, local-first, macos, markdown, note-taking, notes, productivity, snippets, snippets-manager, vue, windows
- **License**: AGPL-3.0

### 한줄 요약
massCode는 코드 조각, Markdown 노트, HTTP 요청, 계산, 드로잉과 개발 도구를 하나로 통합한 무료·오픈소스 local-first 개발자 워크스페이스입니다.

### 주요 기능
- 다단계 폴더·태그로 코드 조각을 관리하며 160개 이상의 문법, Prettier, HTML/CSS 실시간 미리보기를 지원합니다.
- 작업 관리, Mermaid, 마인드맵, 노트 그래프와 프레젠테이션 모드를 갖춘 Markdown 노트를 제공합니다.
- 환경 변수, 인증, 헤더·본문 편집과 응답 검사를 지원하는 HTTP Client를 내장합니다.
- 자연어 계산, 단위·날짜 변환, 166개 이상 법정화폐와 21개 암호화폐 환율 계산을 지원합니다.
- Excalidraw 기반 드로잉, JSON Diff, 인코더·변환기·생성기와 통합 Command Palette를 제공합니다.

### 사용 시나리오
프로젝트별 코드 조각과 기술 문서를 함께 관리하고, API를 테스트하거나 계산·다이어그램 작성까지 한 앱에서 처리하려는 개발자에게 적합합니다. Obsidian, Postman, Bruno, VS Code 등의 자료를 가져올 수 있어 기존 작업 공간을 통합하기에도 좋습니다.

### 기술 스택
TypeScript와 Vue 기반의 Electron 데스크톱 앱으로 macOS, Windows, Linux를 지원합니다. Node.js 20.16.0 이상과 pnpm 9.0.0 이상으로 빌드하며, Prettier·Mermaid·Excalidraw를 통합했습니다. 데이터는 frontmatter가 포함된 일반 `.md` 파일로 저장되고 외부 변경을 실시간 감지하는 Markdown Vault 구조입니다.

### 주목 이유
6,961개의 GitHub star를 확보한 검증된 프로젝트로, 단순 snippet manager에서 local-first 통합 개발 환경으로 범위를 크게 확장했습니다. 구독형 클라우드 도구 피로와 데이터 소유권에 대한 관심이 커지는 흐름에서 Git·iCloud·Dropbox·Syncthing으로 직접 동기화할 수 있다는 점이 돋보입니다.

### 실용성 평가
다운로드 가능한 크로스플랫폼 앱과 문서, VS Code·Raycast 확장 기능이 있어 즉시 활용하기 좋습니다. Markdown 기반이라 이관과 백업도 쉽지만, 기능이 매우 많아 단순 메모 도구보다 학습 부담과 앱 무게가 클 수 있습니다. 또한 AGPL-3.0 라이선스이므로 수정본을 배포하거나 서비스에 결합할 때 공개 의무를 검토해야 합니다.

---

## 3. [Michael-A-Kuykendall/shimmy](https://github.com/Michael-A-Kuykendall/shimmy)

> ⚡ Pure-Rust WebGPU inference engine — OpenAI-API compatible, GGUF native, runs on any GPU. No Python. No llama.cpp. Single binary.

- **Stars**: 5,774
- **Language**: Rust
- **Topics**: api-server, command-line-tool, developer-tools, gguf, huggingface, huggingface-models, huggingface-transformers, inference-server, llama, llamacpp, llm-inference, local-ai, machine-learning, ollama-api, openai-compatible, rust, rust-crate, transformers, webgpu, webgpu-shaders
- **License**: Apache-2.0

### 한줄 요약
Shimmy는 Python이나 llama.cpp 없이 단일 Rust 바이너리로 GGUF 모델을 실행하고, OpenAI 호환 API를 제공하는 경량 로컬 LLM 추론 서버입니다.

### 주요 기능
- OpenAI SDK, Cursor, Continue.dev 등에서 기존 API 주소만 바꿔 사용할 수 있습니다.
- 순수 Rust 기반 Airframe 엔진과 WebGPU/WGSL을 통해 NVIDIA·AMD·Intel 및 내장 GPU를 지원합니다.
- 11개 모델 계열, 25개 모델·양자화 조합을 5단계 수학 검증 절차로 인증합니다.
- `--kv-quant int4` 사용 시 KV Cache VRAM을 약 7분의 1로 줄여 4GB GPU에서도 Llama-3.2-3B를 실행할 수 있습니다.
- GGUF 메타데이터에서 모델 사양과 채팅 템플릿을 자동으로 판별하며, YaRN RoPE 기반 확장 컨텍스트를 지원합니다.

### 사용 시나리오
인터넷이나 외부 API로 데이터를 보내기 어려운 환경에서 사내 챗봇, 코딩 도우미, 개인 AI 서비스를 운영할 때 적합합니다. 기존 OpenAI SDK 기반 애플리케이션의 엔드포인트를 `127.0.0.1:11435`로 교체해 로컬 모델을 연결하거나, 별도 Python·C++ 환경 구성 없이 GGUF 모델을 빠르게 시험하는 용도로 활용할 수 있습니다.

### 기술 스택
핵심 언어는 Rust이며, 자체 Airframe Transformer 엔진과 WebGPU의 WGSL compute shader를 사용합니다. F32 정밀도를 유지하고 GGUF를 네이티브로 읽으며 Q4_0, Q4_K_M, Q5_K_M, Q6_K 등의 양자화를 지원합니다. v2.0부터 llama.cpp 백엔드를 제거한 순수 Rust 구조이고, 기본 GPU 테스트와 CPU 전용 테스트를 분리해 제공합니다.

### 주목 이유
현재 5,774 stars를 기록했으며 Hacker News 전면에 두 차례 소개됐습니다. 100ms 미만 시작 시간과 약 50MB 메모리를 내세워, README 기준 5~10초·200MB 이상인 Ollama보다 가벼운 대안을 제시합니다. 로컬 AI의 개인정보 보호 수요와 범용 GPU 지원 흐름에도 잘 맞습니다.

### 실용성 평가
사전 빌드 바이너리와 30초 Quick Start가 있어 인증 모델은 즉시 활용하기 좋습니다. 다만 지원 범위가 25개 검증 조합 중심이고 MOE CPU offloading은 아직 로드맵 단계입니다. 또한 제공 정보의 Apache-2.0 표기와 README의 MIT 표기가 서로 다르므로 상업적 도입 전 실제 저장소의 `LICENSE`를 확인해야 합니다.

---

## 4. [watchexec/watchexec](https://github.com/watchexec/watchexec)

> Executes commands in response to file modifications

- **Stars**: 7,127
- **Language**: Rust
- **Topics**: command-line, developer-tools, file-watchers, linux, macos, rust, windows
- **License**: Apache-2.0

### 한줄 요약
Watchexec는 파일 변경을 감지하면 지정한 명령을 자동 실행하거나 프로세스를 재시작하는 Rust 기반의 크로스플랫폼 개발 도구입니다.

### 주요 기능
- 현재 디렉터리와 모든 하위 디렉터리를 재귀적으로 감시하며, 확장자별 필터링을 지원합니다.
- 저장 과정에서 발생하는 여러 파일 시스템 이벤트를 하나로 병합해 명령의 중복 실행을 줄입니다.
- `.gitignore`와 `.ignore` 규칙을 자동으로 적용하여 불필요한 변경을 제외합니다.
- 프로세스 그룹을 이용해 하위 프로세스까지 추적하고, 서버와 같은 장기 실행 프로세스를 안전하게 재시작합니다.
- 변경된 파일 경로를 환경변수 또는 STDIN으로 전달하며, 별도의 언어 runtime 없이 단일 실행 파일로 동작합니다.

### 사용 시나리오
JavaScript·CSS·HTML 변경 시 `npm run build`를 자동 실행하거나, Python 파일이 수정될 때 `python server.py`를 재시작할 수 있습니다. 이 밖에도 단위 테스트, lint, 문법 검사, 문서 생성, 정적 자산 빌드처럼 코드 변경 후 반복되는 작업을 자동화하는 데 적합합니다.

### 기술 스택
핵심 구현 언어는 Rust이며 Linux, macOS, Windows를 모두 지원합니다. 저장소는 CLI뿐 아니라 이벤트 모델인 `watchexec-events`, 신호 처리용 `watchexec-signals`, 프로세스 생명주기 관리용 `watchexec-supervisor` 등 여러 crate로 분리된 모듈형 구조입니다. 파일 감지는 `notify` 생태계와 연계되며 Apache-2.0 라이선스로 배포됩니다.

### 주목 이유
7,127 Stars를 확보한 성숙한 프로젝트로, 언어와 build system에 종속되지 않는 범용성이 강점입니다. 자동 테스트와 개발 서버 재시작이 보편화된 가운데 Rust 기반 단일 binary, 크로스플랫폼 지원, ignore 규칙 및 이벤트 병합 기능이 개발자 도구 수요와 잘 맞습니다. `cargo-watch`, `cargo-lambda`, `devenv.sh` 등 여러 프로젝트가 관련 crate를 활용하는 점도 생태계 영향력을 보여줍니다.

### 실용성 평가
Homebrew, Debian, Nix, Scoop, Chocolatey, Binstall, 사전 빌드 binary, Cargo 등 설치 경로가 다양해 즉시 도입하기 쉽습니다. 기본 사용법도 간단하고 라이브러리 확장성까지 갖춰 성숙도가 높습니다. 다만 대규모 monorepo에서는 감시 범위와 ignore 규칙을 세밀하게 설정해야 하며, 자동 재시작 시 종료 신호와 하위 프로세스 정리 방식도 확인하는 것이 좋습니다.

---

## 5. [passbolt/passbolt_api](https://github.com/passbolt/passbolt_api)

> Passbolt Community Edition (CE) API. The JSON API for the open source password manager for teams!

- **Stars**: 6,083
- **Language**: PHP
- **Topics**: cakephp, cakephp5, credentials, passbolt, password, password-manager, php, productivity, security
- **License**: AGPL-3.0

### 한줄 요약

Passbolt Community Edition은 팀이 비밀번호와 비밀 정보를 중앙에서 안전하게 공유·감사할 수 있도록 지원하는 오픈소스 JSON API 기반 비밀번호 관리자입니다.

### 주요 기능

- 사용자 소유 비밀 키와 end-to-end encryption을 적용한 보안 중심 설계
- 세분화된 정책을 바탕으로 자격 증명을 팀원과 안전하게 공유
- 비밀번호와 비밀 정보의 중앙 관리, 정리 및 접근 이력 감사
- 개인정보·telemetry를 수집하지 않으며 air-gapped 환경 지원
- Chrome·Firefox·Edge 확장 프로그램과 모바일·CLI 클라이언트 제공

### 사용 시나리오

개발팀의 서버 계정, API 자격 증명, 운영 도구 비밀번호처럼 여러 구성원이 함께 사용해야 하는 비밀 정보를 관리할 때 적합합니다. 자체 서버에 배포해 데이터 통제권을 유지하려는 기업이나, 인터넷과 분리된 내부망에서 비밀번호 공유 및 감사 체계가 필요한 조직에도 활용할 수 있습니다.

### 기술 스택

서버 API는 PHP와 CakePHP 5 계열을 중심으로 구성되며 클라이언트와 JSON API로 통신합니다. PHPStan level 6과 Psalm level 4 정적 분석을 적용하고 있습니다. Docker·Kubernetes뿐 아니라 Ubuntu, Debian, RedHat, Rocky Linux, Raspberry Pi, AWS 등 폭넓은 배포 환경을 지원하며, 브라우저 확장·iOS·Android·Go 기반 CLI가 API를 소비하는 분리형 아키텍처입니다.

### 주목 이유

GitHub Star 6,083개를 확보한 성숙한 보안 프로젝트로, 비밀 정보의 SaaS 의존도를 낮추려는 self-hosted 및 데이터 주권 흐름과 잘 맞습니다. 연간 여러 차례 보안 감사를 수행하고 결과를 공개하며, EU 소재 기업이 운영하면서 개인정보와 telemetry를 수집하지 않는다는 점도 차별점입니다.

### 실용성 평가

다양한 공식 설치 경로와 클라이언트가 마련되어 있어 즉시 도입 가능한 수준입니다. 다만 운영 조직은 서버 업데이트, 백업, TLS, 메일 및 키 복구 절차를 직접 책임져야 합니다. AGPL-3.0의 네트워크 배포 관련 소스 공개 의무와 별도로 보호되는 Passbolt 상표 정책도 사전에 검토해야 합니다.

---
