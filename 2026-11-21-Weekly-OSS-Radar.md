# Weekly OSS Radar - 2026-11-21

> Auto-generated on 2026-11-21 05:02 KST

---

## 1. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)

> AutoClip｜一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels 与 YouTube Shorts。Open-source AI video clipping & content repurposing.

- **Stars**: 12,090
- **Language**: Python
- **Topics**: ai-agent, ai-video-editor, content-repurposing, desktop-app, douyin, instagram-reels, mcp, open-source, podcast, subtitles, tiktok, video-clipping, video-editing-software, xiaohongshu, youtube-shorts
- **License**: MIT

### 한줄 요약
AutoClip은 영상 링크 하나로 팟캐스트·인터뷰·강의 같은 긴 영상을 숏폼 클립으로 자동 편집하고, 자막·썸네일·게시 문구까지 만들어 주는 MIT 라이선스 오픈소스 AI 영상 편집 데스크톱 도구입니다. 현재 star는 12,090개입니다.

### 주요 기능
- 링크를 붙여넣고 플랫폼을 고르면 해당 플랫폼의 화면비와 길이 규격에 맞춰 클립을 자동 생성합니다. 플랫폼은 Douyin, Xiaohongshu, TikTok, Reels, YouTube Shorts, Bilibili, YouTube입니다. 플랫폼당 점수가 높은 클립을 최대 10개까지 만들고, 나머지는 후보로 남깁니다.
- 클립마다 썸네일, 제목, 설명, 해시태그, ZIP 게시 패키지를 함께 제공합니다.
- 인터뷰형과 전체 화면 팟캐스트형 레이아웃을 지원하고, 화자를 따라가는 프레이밍과 자막 페이지 분할을 적용합니다.
- 작성자 자막, 로컬 Whisper/SenseVoice, 클라우드 ASR 중에서 전사 방식을 고를 수 있습니다.
- 데스크톱 앱, CLI, MCP가 같은 파이프라인을 공유합니다.

### 사용 시나리오
- 2시간짜리 팟캐스트나 인터뷰에서 하이라이트를 뽑아 Shorts, TikTok, Douyin에 올리는 크리에이터 워크플로
- 강의·구술 콘텐츠의 재활용
- MCP로 AI 에이전트(OpenCode 등)에 연결해 배치 처리하는 자동화 파이프라인

### 기술 스택
- 백엔드는 Python(FastAPI), 프론트엔드는 React, 데스크톱 셸은 Tauri입니다.
- FFmpeg, yt-dlp, Whisper, FunASR을 사용합니다.
- 분석용 LLM은 클라우드 API, Ollama, LM Studio 중에서 선택합니다.
- 배포 형태는 macOS(Apple Silicon)와 Windows x64용 설치 파일이며, Docker와 `uvx autoclip-mcp`도 지원합니다.
- 편집과 렌더링은 로컬에서 수행하고, LLM 분석은 클라우드 API를 쓸 수 있습니다.

### 주목 이유
숏폼 리퍼포징 수요와 AI 에이전트·MCP 생태계 흐름이 맞물려 있습니다. 1시간 43분짜리 영상을 7.5분에 10개 클립으로 만들었고 텍스트 모델 비용은 약 ¥0.09라고 합니다. Trendshift 트렌딩에도 올랐고, 8개 언어 README와 실제 결과물 사례 16개를 공개해 신뢰도를 높였습니다.

### 실용성 평가
설치 파일에 Python과 FFmpeg가 포함되어 있어 바로 써 볼 수 있습니다. API 키 없이 예제 프로젝트로 결과를 먼저 확인할 수도 있습니다. 다만 몇 가지 주의할 점이 있습니다.
- Intel Mac용 설치 파일은 없습니다. Intel Mac과 Linux는 Docker나 CLI를 써야 합니다.
- 클라우드 분석과 ASR을 쓰면 자막이나 오디오가 외부로 전송됩니다. 비용은 사용한 서비스 기준으로 청구됩니다.
- 로컬 Whisper는 처음에 약 220MB를 내려받아야 합니다.
- 1인 유지보수 프로젝트라 지원 응답이 불규칙합니다.
- README의 속도·비용 수치는 서로 다른 영상으로 측정한 값이라 직접 비교하기 어렵습니다.
- 스폰서 광고 링크가 포함되어 있습니다.
- 자동 선택된 클립은 사람이 한 번 검수하는 것이 좋습니다.

---

## 2. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)

> OpenVINO™ is an open source toolkit for optimizing and deploying AI inference

- **Stars**: 11,745
- **Language**: C++
- **Topics**: ai, computer-vision, deep-learning, deploy-ai, diffusion-models, generative-ai, good-first-issue, inference, llm-inference, natural-language-processing, nlp, openvino, optimize-ai, performance-boost, recommendation-system, speech-recognition, stable-diffusion, transformers, yolo
- **License**: Apache-2.0

### 한줄 요약
OpenVINO™는 Intel이 주도하는 오픈소스 툴킷으로, 딥러닝 모델을 CPU·GPU·NPU에서 최적화하고 배포할 수 있게 해 줍니다. 현재 star는 11,745개입니다.

### 주요 기능
- **추론 최적화**: 컴퓨터 비전, 음성 인식(ASR), 생성형 AI, 대·소형 언어 모델(LLM/SLM) 등 다양한 작업의 성능을 높입니다.
- **폭넓은 모델 지원**: PyTorch, TensorFlow, ONNX, TensorFlow Lite, PaddlePaddle, JAX/Flax 모델을 `ov.convert_model`로 변환합니다. Optimum Intel을 통해 Hugging Face의 transformers와 diffusers 모델도 연동합니다.
- **다양한 하드웨어 지원**: x86과 ARM CPU, Intel 내장·외장 GPU, Intel NPU를 지원하며, 엣지부터 클라우드까지 배포할 수 있습니다.
- **다중 API**: C++, Python, C, NodeJS API와 GenAI API를 제공합니다.
- **생태계 연동**: NNCF(양자화·희소화), OpenVINO Model Server, vLLM, ONNX Runtime, LangChain, LlamaIndex, Keras 3 등과 연동됩니다.

### 사용 시나리오
- 학습된 PyTorch나 TensorFlow 모델을 원래 프레임워크 없이 Intel 하드웨어에서 빠르게 서빙할 때 씁니다.
- 엣지 기기나 노트북 NPU에서 LLM 챗봇, Whisper 음성 인식, Stable Diffusion 이미지 생성, YOLO 객체 탐지를 돌릴 때 씁니다.
- Model Server로 확장 가능한 추론 서비스를 구축할 때 씁니다.

### 기술 스택
- 핵심 언어는 C++이고, Python 바인딩과 Node.js 패키지(`openvino-node`)를 제공합니다.
- 라이선스는 Apache-2.0입니다.
- 모델을 OpenVINO 중간 표현(IR)으로 변환한 뒤 `Core.compile_model`로 디바이스별로 컴파일해 실행하는 구조입니다.
- PyPI, Conda, Homebrew, npm으로 배포하며 `pip install -U openvino`로 설치합니다.
- 문서 URL이 2026 버전이어서 최신 릴리스 주기로 유지되고 있음을 알 수 있습니다.

### 주목 이유
- 온디바이스 AI와 LLM 추론 효율화 수요가 커지면서 Intel NPU와 GPU 활용이 주목받고 있습니다.
- GenAI 저장소와 OpenVINO Tokenizers 같은 생성형 AI 지원이 강화되고 있습니다.
- vLLM, ExecuTorch, ONNX Runtime 등 주요 추론 프레임워크의 백엔드로 채택되어 영향력이 커졌습니다.
- `good-first-issue` 토픽으로 기여자 유입도 활발합니다.

### 실용성 평가
- 즉시 사용 가능한 프로덕션급 성숙도를 갖췄습니다. 문서, 노트북, 샘플, 벤치마크가 풍부하고 설치도 간단합니다.
- 최적 성능은 Intel 하드웨어에서 나옵니다. 다른 벤더의 GPU는 지원이 제한적일 수 있습니다.
- 텔레메트리가 기본으로 수집되므로 `opt_in_out --opt_out`으로 비활성화할 수 있습니다.
- 모델과 연산자별로 호환성 차이가 있을 수 있어 사전에 검증하는 것이 좋습니다.

---

## 3. [kint-php/kint](https://github.com/kint-php/kint)

> Kint - Advanced PHP dumper

- **Stars**: 2,814
- **Language**: PHP
- **Topics**: debug, dev, developer-tools, kint, php
- **License**: MIT

### 한줄 요약
Kint는 PHP의 `var_dump()`를 대체하는 고급 디버그 덤퍼입니다. 키보드 조작, 검색, 접근 경로 제공, 데이터 자동 파싱 기능을 갖췄습니다.

### 주요 기능
- **인터랙티브 덤프**: 중첩된 구조를 접고 펼칠 수 있고, 키보드로 탐색하고 검색할 수 있습니다.
- **접근 경로 제공**: 특정 필드에 접근하는 PHP 코드를 바로 보여줍니다.
- **자동 데이터 파싱**: JSON 문자열을 덤프하면 구조를 펼쳐 보고 검색할 수 있습니다.
- **간편한 단축 함수**: `d()`는 기본 덤프, `s()`는 기본 출력 모드, `+d()`는 깊이 제한 없는 덤프, `Kint::trace()`는 백트레이스입니다.
- **설정 옵션**: `Kint::$enabled_mode = false`로 전체 출력을 끌 수 있고, CSP용 `$js_nonce`와 `$css_nonce`를 지원합니다.

### 사용 시나리오
- 웹 개발 중 복잡한 배열, 객체, API 응답을 브라우저에서 시각적으로 확인할 때 씁니다.
- JSON 응답 필드의 접근 코드를 빠르게 얻고 싶을 때 씁니다.
- 호출 흐름을 추적하는 디버깅 (`Kint::trace()`)에 씁니다.
- CSP가 적용된 환경에서도 nonce 설정으로 디버깅할 수 있습니다.

### 기술 스택
- **언어**: PHP (라이선스 MIT)
- **설치**: `composer require kint-php/kint --dev`. Composer 없이도 `kint.phar`를 `require`해서 쓸 수 있습니다.
- **구조**: 파서가 데이터를 분석하고 `Kint\Renderer` 계층이 출력합니다. HTML, JS, CSS로 렌더링하는 방식입니다.
- 별도 런타임 의존성 없이 단일 phar로 배포할 수 있다는 점이 특징입니다.

### 주목 이유
- 현재 star는 2,814개입니다. 토픽은 `debug`, `developer-tools`, `php` 등입니다.
- README만으로는 이번 주 급상승한 구체적 원인을 알 수 없습니다. 개발자 도구와 디버깅 생산성에 대한 관심이 꾸준한 흐름 속에서 주목받는 것으로 보입니다.
- 오랜 기간 유지된 프로젝트로, 개발자 도구 카테고리에서 재조명되고 있다고 추정됩니다.

### 실용성 평가
- **즉시 사용 가능**: Composer 한 줄이나 phar 로드만으로 도입할 수 있고, 학습 비용이 낮습니다.
- **성숙도**: 오래 유지된 MIT 라이선스 프로젝트로, 문서와 데모 사이트(GH pages)를 제공합니다.
- **주의점**: 디버깅 도구이므로 `--dev` 의존성으로 설치하세요. 운영 환경에서는 출력이 노출되지 않도록 `Kint::$enabled_mode = false`로 끄는 것이 안전합니다. 민감 데이터가 덤프될 수 있다는 점도 유의해야 합니다.

---

## 4. [jhlee0409/omnilogue](https://github.com/jhlee0409/omnilogue)

> Desktop app and web server to browse, search and analyze your AI coding assistant history — Claude Code, Codex CLI, GitHub Copilot, Gemini CLI, Cursor, OpenCode and more. 100% offline.

- **Stars**: 2,332
- **Language**: TypeScript
- **Topics**: ai-coding-assistant, chat-history, claude, claude-code, codex, conversation-history, copilot-cli, cursor, desktop-app, developer-tools, gemini-cli, github-copilot, offline-first, opencode, react, rust, session-viewer, tauri
- **License**: MIT

### 한줄 요약
Omnilogue는 Claude Code, Codex CLI, Cursor, GitHub Copilot 등 AI 코딩 어시스턴트의 로컬 대화 기록을 한곳에서 검색·열람·분석하는 오프라인 오픈소스 데스크톱 앱(선택적 WebUI 서버 포함)입니다.

### 주요 기능
- **통합 탐색·검색**: 프로젝트별 또는 어시스턴트별로 세션을 탐색하고 전체 세션을 가로질러 검색합니다.
- **세션 리뷰**: 대화 분기(branch)를 따라가고, 단계 간 이동, tool call과 파일 편집 내역을 확인합니다.
- **사용량 분석**: 로그에 데이터가 충분하면 토큰 수와 예상 API 비용을 보여 주며, subagent 작업도 따로 확인할 수 있습니다.
- **로컬 우선**: 디스크의 대화 파일만 읽으며 세션 데이터를 업로드하지 않고 계정도 필요 없습니다.
- **40종 가까운 소스 지원**: Aider, Cline, Gemini CLI, OpenCode, Goose, Kiro, Zed 등을 지원합니다.

### 사용 시나리오
과거에 AI와 해결했던 버그 수정 대화를 다시 찾고 싶을 때, 여러 도구를 섞어 쓰며 흩어진 히스토리를 한 번에 검색할 때, 팀·개인의 토큰 소비와 비용을 점검할 때 유용합니다. 서버 모드로 브라우저에서 접근하는 것도 가능합니다.

### 기술 스택
TypeScript(React) 프런트엔드와 Rust 기반 Tauri 데스크톱 셸로 구성됩니다. 서버 모드는 `cchv-server` 바이너리로 제공되며 Docker도 지원합니다. macOS(Apple silicon/Intel), Windows x64, Linux x86-64용 빌드와 Homebrew, Flatpak 패키지를 제공합니다. 빌드에는 Node.js 20.19+ 또는 22.12+, pnpm, stable Rust가 필요합니다. 라이선스는 MIT입니다.

### 주목 이유
AI 코딩 도구를 여러 개 병행하는 개발자가 늘면서 도구별로 파편화된 대화 히스토리 관리가 새로운 문제가 되었습니다. Omnilogue는 이 문제를 프라이버시 친화적인 100% 오프라인 방식으로 풀어, star 2,332개를 얻으며 관심을 받고 있습니다. 5개 언어 README도 제공합니다.

### 실용성 평가
설치형 바이너리와 Homebrew 지원으로 바로 쓸 수 있고, 기존 설치는 즐겨찾기와 설정을 유지한 채 업데이트됩니다. 다만 비용 추정은 로그에 데이터가 충분할 때만 가능하고, 지원 소스마다 파싱 완성도가 다를 수 있습니다. 서버 모드를 네트워크에 노출할 때는 반드시 인증을 설정해야 합니다(예시는 loopback 바인딩). 각 어시스턴트와 무관한 독립 프로젝트이므로 로그 포맷이 바뀌면 호환성 문제가 생길 수 있습니다.

---

## 5. [ViscousPot/GitSync](https://github.com/ViscousPot/GitSync)

> Mobile Git client for syncing a repository between remote and a local directory

- **Stars**: 2,534
- **Language**: Dart
- **Topics**: git, obsidian, productivity, sync
- **License**: GPL-3.0

### 한줄 요약
GitSync는 Android와 iOS에서 원격 Git 저장소와 로컬 디렉터리를 백그라운드로 자동 동기화해 주는 Flutter 기반 모바일 Git 클라이언트입니다.

### 주요 기능
- 인증은 HTTP/S, SSH, OAuth(GitHub, GitLab, Gitea)를 지원합니다. clone, fetch, pull, commit, push를 지원하고 머지 충돌도 앱에서 해결할 수 있습니다.
- 앱 실행·종료 시점, 주기적 스케줄, 퀵 타일, 홈 화면 위젯, iOS 단축어, 커스텀 intent로 동기화를 실행할 수 있습니다.
- 앱 안에서 코드 에디터가 있는 파일 탐색기, 커밋·diff 보기, 브랜치와 멀티 remote 관리를 할 수 있습니다.
- OAuth 로그인 시 GitHub·GitLab의 이슈, PR, GitHub Actions 실행 내역을 확인할 수 있습니다.
- AI 기능으로 저장소 채팅, 커밋 메시지 자동 완성(wand), 저장소 작업을 대신 수행하는 에이전트를 제공합니다. 전체 AI 기능을 끄는 토글도 있습니다.

### 사용 시나리오
- Obsidian 노트 볼트를 Git으로 PC와 스마트폰 사이에서 동기화할 때 쓸 수 있습니다.
- 외출 중 모바일에서 문서나 코드를 가볍게 수정하고 바로 push할 때 쓸 수 있습니다.
- 여러 저장소를 컨테이너 단위로 나눠 관리하면서 이슈와 PR 상태를 확인할 때 쓸 수 있습니다.

### 기술 스택
- 언어는 Dart(Flutter 3.35.2, FVM 사용)이고, 핵심 Git 로직은 Rust(git2-rs)로 작성되어 있습니다.
- Rust와 Dart는 `flutter_rust_bridge` 2.12.0으로 연결합니다.
- Android는 minSdk 21(Android 5+), iOS는 13+를 지원합니다.
- 라이선스는 GPL-3.0이고, 한국어를 제외한 9개 언어 현지화가 제공됩니다.

### 주목 이유
Star가 2,534개이며 "2024 Gem of the Year (Obsidian Tools)"를 수상했습니다. Obsidian 등 로컬 우선 노트 도구의 모바일 Git 동기화 수요가 크고, 최근 AI 채팅·에이전트 기능이 추가되며 개발자 생산성 도구로서 다시 관심을 받고 있습니다.

### 실용성 평가
Google Play, App Store, F-Droid, IzzyOnDroid, Obtainium으로 바로 설치할 수 있어 즉시 사용할 수 있습니다. 위키와 다국어 지원이 있어 성숙도도 높은 편입니다. 다만 직접 빌드하려면 Flutter, Rust, OAuth 시크릿 설정이 필요합니다. OAuth 없이는 HTTPS Basic과 SSH만 쓸 수 있고, 일부 동기화 방식(앱 열기·닫기 트리거, 퀵 타일)은 Android 전용입니다. 개발은 개인 메인테이너 중심이어서 지원 속도는 불확실할 수 있습니다.

---
