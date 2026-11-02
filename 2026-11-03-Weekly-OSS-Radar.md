# Weekly OSS Radar - 2026-11-03

> Auto-generated on 2026-11-03 05:02 KST

---

## 1. [karpathy/nanochat](https://github.com/karpathy/nanochat)

> The best ChatGPT that $100 can buy.

- **Stars**: 59,782
- **Language**: Python
- **License**: MIT

### 한줄 요약
nanochat은 토크나이저부터 사전학습, 파인튜닝, 평가, 추론까지 LLM 전 과정을 단일 GPU 노드에서 최소한의 코드로 수행하는 Andrej Karpathy의 실험용 학습 하네스입니다.

### 주요 기능
- `--depth` 하나만 지정하면 너비, 헤드 수, 학습률, 학습 길이, weight decay 등 나머지 하이퍼파라미터가 compute-optimal하게 자동 계산됩니다.
- `runs/speedrun.sh` 한 번으로 8XH100 노드에서 약 2시간(약 $48)에 GPT-2급 모델을 학습하고 CLI(`scripts.chat_cli`)로 대화할 수 있습니다.
- BPE 토크나이저, SFT, RL(`chat_rl.py`), CORE 평가, KV Cache 추론 엔진, Python 코드 실행 툴을 포함합니다.
- "Time-to-GPT-2" 리더보드를 운영합니다. 현재 최고 기록은 1.65시간(CORE 0.2626)이며, 168시간이던 OpenAI 원본과 비교됩니다.
- AdamW와 Muon 옵티마이저, FP8, 명시적 `COMPUTE_DTYPE` 정밀도 관리를 지원합니다.

### 사용 시나리오
- LLM 전 과정을 코드 수준에서 학습하려는 개발자와 학생
- 사전학습 개선 아이디어(옵티마이저, 데이터셋, 배치 크기 등)를 d12 규모(약 5분)로 빠르게 검증하려는 연구자
- 소규모 모델을 처음부터 끝까지 직접 만들어 보려는 팀. 예산은 $1000 미만 수준입니다.
- 새 능력을 추가하는 실험(예: strawberry의 r 개수 세기)

### 기술 스택
- Python, PyTorch, `uv` 의존성 관리, MIT 라이선스
- 모델 가중치는 fp32로 저장하고, 커스텀 `Linear`가 forward 시 bf16으로 캐스팅합니다. `autocast`는 사용하지 않습니다.
- 데이터셋은 NVIDIA ClimbMix, SmolTalk 등이며 wandb로 로깅합니다.
- 설정 객체나 팩토리 없이 단일하고 해킹하기 쉬운 구조를 지향합니다.
- 어텐션은 FA3/SDPA fallback을 지원합니다.

### 주목 이유
Star가 59,782개로 매우 높고, "$100로 살 수 있는 최고의 ChatGPT"라는 메시지가 화제입니다. 2019년에 약 $43,000가 들던 GPT-2급 학습을 7년간의 발전으로 $100 미만에 구현했다는 점이 핵심입니다. autoresearch 라운드로 기록을 3.04시간에서 1.65시간으로 줄이는 등, 커뮤니티가 함께 속도를 겨루는 모습도 modded-nanogpt와 같은 흐름입니다.

### 실용성 평가
- 교육과 연구용으로는 즉시 쓸 수 있고 문서(Guides, Discussions)도 충실합니다.
- 결과 모델은 "유치원생 수준"으로 환각이 많아, 프로덕션 챗봇 용도로는 부적합합니다.
- 8XH100급 GPU가 필요합니다. 80GB 미만 GPU에서는 `--device-batch-size`를 조정해야 하고, CPU/MPS는 결과가 약합니다.
- 비주류 하드웨어 경로는 검증이 덜 되어 있습니다.
- PR에는 LLM 기여분을 공개해야 하는 정책이 있습니다.

---

## 2. [phone-harness/phone-harness](https://github.com/phone-harness/phone-harness)

> let your agent control your phone

- **Stars**: 4,069
- **Language**: Python
- **Topics**: agent, ai, automation, developer-tools, mobile-ai, mobile-development
- **License**: MIT

### 한줄 요약
phone-harness는 Claude Code, Codex 같은 AI 에이전트가 실제 iPhone이나 Android 폰을 탭, 스크롤, 입력, 화면 읽기로 직접 제어하게 해 주는 Python 기반 오픈소스(MIT)입니다.

### 주요 기능
- **무설치 제어**: 탈옥, Xcode, 폰 내 앱 설치가 모두 필요 없습니다.
- **iPhone**: macOS 15+의 iPhone Mirroring 창을 캡처하고 Apple Vision OCR로 화면을 읽습니다.
- **Android**: adb로 스크린샷과 입력을 처리하고, 접근성 트리에서 텍스트를 읽습니다. USB와 Wi-Fi를 지원합니다.
- **공통 헬퍼 API**: `open_app`, `tap_text`, `type_text`, `screen()` 등을 쓰며, 한 번 작성한 스크립트를 모든 기기에서 실행할 수 있습니다.
- **통합**: MCP 서버, Hermes Agent, OpenClaw 플러그인, 클라우드 CLI(`cloud start/stop`)를 제공합니다.

### 사용 시나리오
"현재 위치에서 Delah Coffee까지 Waymo 호출" 같은 모바일 앱 작업을 자동화할 수 있습니다. 모바일 앱 QA와 반복 작업 자동화, 여러 대의 클라우드 폰을 병렬로 쓰는 에이전트 워크플로에도 쓸 수 있습니다. 앱 설정이나 메모 작성처럼 API가 없는 작업도 처리할 수 있습니다.

### 기술 스택
- Python 3.12, uv로 설치, `phone-harness` CLI
- adb, Apple Vision OCR, iPhone Mirroring 입력 이벤트
- 클라우드 iPhone은 HTTPS, 클라우드 Android는 adb로 연결
- 에이전트가 만든 헬퍼는 `~/.phone-harness/agent-workspace`에 저장
- `phone-harness doctor`로 환경을 진단

### 주목 이유
AI 에이전트의 영역이 브라우저와 데스크톱에서 모바일로 넓어지는 흐름에 맞는 프로젝트입니다. 현재 **star 4,069개**를 기록했습니다. 에이전트에게 setup 프롬프트 하나만 보내면 설치가 진행되는 방식과 MCP 및 여러 에이전트 프레임워크 지원이 확산에 도움이 된 것으로 보입니다.

### 실용성 평가
개인 폰으로 바로 시험해 볼 수 있고, 문서화와 `doctor` 진단 도구도 갖춰져 있습니다. 다만 한계가 분명합니다.
- OCR은 텍스트만 인식하므로, 아이콘 위주의 UI에는 스크린샷과 비전 모델이 필요합니다.
- 멀티터치, 카메라, Face ID는 지원하지 않고, DRM 영상은 검게 표시됩니다.
- iPhone을 잠금 해제하면 미러링이 중단되고, PIN이 걸린 Android는 사용자가 직접 풀어야 합니다.
- 폰 연결은 항상 사용자가 직접 해야 합니다.
- 결제와 같은 민감한 작업은 에이전트에 맡기기 전에 권한 범위를 신중히 정해야 합니다.
- 클라우드 기능은 유료 서비스 중심입니다.

---

## 3. [l0ng-ai/openidea](https://github.com/l0ng-ai/openidea)

> The IDE you know, rebuilt in Rust. IntelliJ IDEA–style keymap, tool windows and search-everywhere in a fast native app: editor, code insight, debugger, Git, terminal, database and HTTP clients for 60+ languages.

- **Stars**: 4,834
- **Language**: TypeScript
- **Topics**: code-editor, cross-platform, dap, database-client, debugger, desktop-app, developer-tools, git, http-client, ide, intellij, lsp, rust, tauri, terminal
- **License**: Apache-2.0

### 한줄 요약
OpenIDEA는 IntelliJ IDEA의 키맵과 도구 창, 검색 방식을 Rust 코어 기반의 네이티브 앱으로 다시 구현한 오픈소스 IDE입니다(Apache-2.0, Star 4,834).

### 주요 기능
- IntelliJ IDEA 스타일 키맵, 도구 창(tool windows), Search Everywhere 지원
- 에디터와 코드 인사이트(LSP 기반), 60개 이상의 언어 지원
- 디버거(DAP), Git, 터미널 통합
- 데이터베이스 클라이언트와 HTTP 클라이언트 내장
- macOS, Windows, Linux 크로스 플랫폼 빌드

### 사용 시나리오
- IntelliJ 사용 습관은 유지하면서 더 가벼운 IDE로 바꾸고 싶은 개발자
- 메모리가 부족한 노트북이나 원격 개발 환경에서 대형 프로젝트를 여는 경우
- 여러 도구를 따로 쓰던 작업(DB 조회, API 테스트, Git, 디버깅)을 한 앱에서 처리하려는 경우
- 빠른 실행과 종료가 중요한 스크립트·Python 프로젝트 작업

### 기술 스택
- 코어는 Rust이고, 프레임워크는 Tauri입니다(토픽 기준). 저장소 언어 비율에서는 프론트엔드인 TypeScript가 가장 큽니다.
- 언어 지능과 디버깅은 LSP와 DAP 표준 프로토콜을 사용합니다.
- 데스크톱 네이티브 앱 구조이며, 라이선스는 Apache-2.0입니다.

### 주목 이유
README의 벤치마크가 화제의 핵심입니다. freqtrade(Python, 약 770개 파일)를 기준으로 IntelliJ IDEA 2026.2.3과 비교했습니다. 프로젝트 창 표시는 0.9초 대 3.1초, 준비 완료는 1.1초 대 13.2초입니다. 메모리는 169MB 대 2011MB, 종료는 0.3초 대 5.9초입니다. "Rust로 다시 만든 가벼운 IDE"라는 흐름과 JetBrains 사용자층의 수요가 맞물려 관심이 커진 것으로 보입니다.

### 실용성 평가
- 키맵과 UI가 익숙해서 IntelliJ 사용자는 적응 비용이 낮을 수 있습니다.
- 벤치마크는 Windows 11, 32코어, 62GB RAM 한 환경에서 측정했습니다. 저자도 IDEA가 Python을 더 깊이 분석하므로 "ready"의 작업량이 서로 다르다고 밝혔습니다. 수치는 참고용으로 보는 것이 좋습니다.
- 리팩터링, 인스펙션, 플러그인 생태계는 IDEA에 미치지 못할 가능성이 큽니다. 실무에 전면 도입하기 전에 보조 IDE로 먼저 써 보는 것을 권합니다.
- JetBrains와 제휴 관계가 없는 비공식 프로젝트입니다.

---

## 4. [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)

> Computer use CLI for AI agents

- **Stars**: 9,133
- **Language**: Rust
- **Topics**: accessibility, accessibility-api, ai-agents, automation, cli, computer-use, computer-use-agent, computer-use-agents, desktop-automation, macos, mcp, rust
- **License**: Apache-2.0

### 한줄 요약
`agent-desktop`은 OS 접근성 트리(accessibility tree)를 통해 AI 에이전트가 데스크톱 앱을 읽고 조작할 수 있게 해주는 Rust 기반 Computer use CLI입니다. Vercel Labs가 만들었고 Stars는 9,133개입니다.

### 주요 기능
- **ref 기반 스냅샷**: `snapshot`이 조작 가능한 모든 요소에 ref(`@s8f3k2p9:e8`)를 붙인 JSON을 반환합니다. 픽셀 매칭은 하지 않습니다.
- **관찰 → 행동 → 재관찰 루프**: 에이전트가 ref로 `click`, `type`, `select` 등을 실행한 뒤 다시 스냅샷을 찍어 결과를 검증합니다.
- **60개 명령어**: 관찰, 키보드·마우스, 앱·창 관리, 알림, 클립보드, `wait`, `batch` 등이 있습니다. 이 중 56개가 실제 동작하는 명령어입니다.
- **Headless 기본값**: 포인터 이동이나 포커스 탈취 없이 접근성 API로 동작합니다. 물리 입력은 `--headed`로 허용합니다.
- **FFI 라이브러리**: `libagent_desktop_ffi`로 CLI 호출 없이 프로세스 내에서 호출할 수 있습니다.

### 사용 시나리오
- Claude나 Cursor 같은 에이전트가 Finder, Slack 등 GUI 앱을 직접 조작하는 업무 자동화에 쓸 수 있습니다.
- API가 없는 레거시 데스크톱 앱을 자동화하거나 테스트할 수 있습니다.
- `AGENTS.md`에 안내문을 추가하거나 `npx skills add`로 스킬을 설치해 에이전트 하네스에 연동할 수 있습니다.

### 기술 스택
- 언어는 Rust이고 라이선스는 Apache-2.0입니다.
- 플랫폼별 어댑터는 macOS, Windows, Linux(AT-SPI) 세 가지이며, 코어 크레이트(`agent-desktop-core`)를 공유합니다.
- 배포는 npm 패키지로 하며 x64와 ARM64 네이티브 바이너리를 포함합니다.
- macOS에서는 스냅샷 네임스페이스별로 private command host를 재사용합니다. 이 호스트는 네이티브 접근성 객체를 유지해 stale 요소를 오인식하지 않으며, 15분 유휴 시 종료됩니다.
- 출력은 항상 `ok`와 `data` 또는 `error`를 담은 JSON envelope이며, `STALE_REF` 같은 에러 코드와 재시도 가이드를 제공합니다.

### 주목 이유
- 스크린샷 기반 방식보다 구조화된 접근성 트리를 쓰는 방식이 더 빠르고 정확하며 토큰 효율도 좋아, computer use 에이전트 흐름에서 주목받습니다.
- Vercel Labs 제품이고, MCP·`ai-agents`·`computer-use` 토픽과 맞물려 있습니다.
- 3대 OS를 지원하고, 바이너리 자체에 버전별 에이전트용 문서(`skills get`)가 들어 있습니다.

### 실용성 평가
- `npm install -g agent-desktop` 한 줄로 바로 설치해 쓸 수 있습니다.
- 기능 범위가 넓고 에러 계약이 명확해 성숙도는 높은 편입니다.
- 주의할 점은 다음과 같습니다.
  - macOS는 Accessibility 권한이 필요합니다.
  - Linux는 X11/Wayland와 GNOME 의존성에 따라 지원 범위가 다릅니다.
  - `key-down` 같은 일부 명령은 아직 비활성 상태입니다.
  - Homebrew와 Scoop은 등록 심사 중입니다.
  - 스냅샷, 클립보드, 스크린샷에 개인 정보가 담길 수 있으므로 로그와 업로드 관리가 필요합니다.

---

## 5. [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)

> Experience-Driven Black-Box Cost Control for Coding Agents

- **Stars**: 4,432
- **Language**: Python
- **Topics**: agentic-ai, agentic-coding, ai-coding, ai-coding-assistant, anthropic, artificial-intelligence, claude-code, codex, coding-agent, coding-agents, cost-optimization, cost-reduction, developer-tools, github-copilot, llm, open-source, openai, productivity, token-optimization
- **License**: Apache-2.0

### 한줄 요약
**microsoft/TokenEconomizer**는 에이전트 자체를 수정하지 않고, 레포지토리별 과거 세션 경험을 학습해 Claude Code·Codex 같은 코딩 에이전트의 실행 비용을 줄이는 Python 플러그인입니다. (Apache-2.0, ⭐4,432)

### 주요 기능
- **Micro-skills**: 반복 실패나 세션 리뷰(k=3)에서 `python -m pytest` 같은 레포 고유 사실을 학습해 세션 시작 시 주입하고, 이후 세션이 반박하면 폐기합니다.
- **Tool pruning**: 10개 프롬프트(2개 세션 이상) 또는 5개 세션 동안 쓰이지 않은 도구를 에이전트 설정으로 제외합니다. 복원 명령도 제공합니다.
- **Loop guard**: 같은 실패가 반복되면 judge 모델이 확신도 0.7 이상일 때 턴당 최대 1회 우회 안내를 주입합니다. 턴을 직접 중단하지는 않습니다.
- 각 메커니즘은 개별로 on/off 하고 `te` 명령으로 상태를 확인합니다.

### 사용 시나리오
같은 레포에서 Claude Code나 Codex를 반복 사용하는 개발자가 토큰 비용을 줄이고 싶을 때 씁니다. 매 세션 빌드·테스트 명령을 다시 탐색하는 낭비, 쓰지 않는 MCP 도구 정의 전송, 에이전트가 같은 오류에 갇히는 상황을 줄일 수 있습니다.

### 기술 스택
- Python 3.10+, 표준 라이브러리만 사용합니다.
- 훅·플러그인 방식으로 Claude Code, Codex, Copilot CLI, Pi를 지원하고 opencode와 Cursor Agent는 실험적으로 지원합니다.
- 학습 데이터는 로컬 `~/.tokeneconomizer`에 저장합니다.
- 모델 호출은 사용자의 에이전트 로그인으로 처리하므로 별도 API 키가 필요 없습니다.
- 비용은 캐시 단가 기준으로 계산하고 플러그인 자체 호출 비용도 포함합니다.

### 주목 이유
Microsoft Research와 UC Berkeley 공동 논문(arXiv 2610.22732)으로, SWE-Bench 277개 태스크에서 5개 에이전트·모델 조합의 평균 비용이 **18.4~30.9%** 감소했고 30개 셀 모두 더 저렴했으며 Pass@1은 5개 중 4개에서 상승했다고 보고합니다. 코딩 에이전트 비용 급증 속에서 블랙박스 방식의 비용 최적화라는 점이 관심을 끌고 있습니다.

### 실용성 평가
설치는 마켓플레이스 명령 몇 줄로 간단하고 실패 시 세션은 그대로 진행되도록 설계되었습니다. 다만 다음 주의점이 있습니다.
- 지원 버전 범위가 좁습니다. 예: Claude Code 2.1.300~2.1.310.
- Micro-skills는 기본 off입니다.
- Cursor Agent와 opencode는 실험적이며, Cursor는 훅 동작이 미검증이고 비용 집계도 불가합니다.
- 수치는 논문 벤치마크 기준이라 실제 효과는 레포와 작업에 따라 다릅니다.

---
