# Weekly OSS Radar - 2026-10-12

> Auto-generated on 2026-10-12 05:02 KST

---

## 1. [chrislgarry/Apollo-11](https://github.com/chrislgarry/Apollo-11)

> Original Apollo 11 Guidance Computer (AGC) source code for the command and lunar modules.

- **Stars**: 74,128
- **Language**: Assembly
- **Topics**: agc, apollo, hacktoberfest, nasa
- **License**: NOASSERTION

### 한줄 요약
Apollo 11 임무에서 사령선(Comanche055)과 달착륙선(Luminary099)에 쓰인 원본 Apollo Guidance Computer(AGC) 어셈블리 소스 코드를 보존·공개한 레포지토리입니다.

### 주요 기능
- 사령선용 Colossus 2A(Comanche055)와 달착륙선용 Luminary 1A(Luminary099)의 원본 AGC 소스 코드를 제공합니다.
- MIT Museum 소장 인쇄본 스캔을 Virtual AGC 팀이 디지털화한 전사본입니다.
- 원본 스캔과 전사본 사이의 오류를 PR로 수정할 수 있습니다.
- 40개 가까운 언어로 번역된 README를 제공합니다.
- Software Heritage 아카이브에 등재되어 있고, Comanche·Luminary 마일스톤으로 검증 진행 상황을 추적합니다.

### 사용 시나리오
- 1960년대 우주선 임베디드 소프트웨어 구조를 공부하거나 컴퓨터 역사를 연구할 때 참고할 수 있습니다.
- 어셈블리와 실시간 시스템 교육 자료로 쓸 수 있습니다.
- Margaret H. Hamilton이 이끈 프로그래밍 팀의 작업을 살펴보려는 경우에도 유용합니다.
- 코드를 직접 빌드하려면 Virtual AGC 프로젝트의 yaYUL 어셈블러와 에뮬레이터를 사용해야 합니다.

### 기술 스택
- 언어는 AGC 전용 어셈블리(`.agc`)이고, 어셈블러는 yaYUL입니다.
- Comanche055는 2021113-051(1969년 4월 1일), Luminary099는 2021112-061(1969년 7월 14일) 버전입니다.
- 저장소에는 외부 의존성이 없고 소스 파일 중심입니다.
- 계약 번호 NAS 9-4065, 보고서 R-577 등 원 문서의 메타데이터를 주석으로 보존하고 있습니다.
- 저작권은 퍼블릭 도메인이지만, GitHub 라이선스 표기는 NOASSERTION입니다.

### 주목 이유
- Stars는 74,128개로, 역사적 가치와 상징성 덕분에 꾸준히 인기가 있습니다.
- hacktoberfest 토픽이 붙어 있어 10월에는 기여자 유입이 늘어나는 시기입니다.
- 우주 탐사와 레트로 컴퓨팅에 대한 관심이 이어지는 맥락에서 계속 회자되는 프로젝트입니다.
- 이번 주 급등했다기보다 시즌 요인과 스테디셀러 성격이 겹친 결과로 보입니다.

### 실용성 평가
- 실무에 직접 쓰는 라이브러리나 도구가 아니라 교육·아카이브용 자료입니다.
- 소스 전사 자체는 마일스톤 기준으로 상당히 성숙했지만, 빌드와 실행 환경은 Virtual AGC에 의존합니다.
- AGC 어셈블리는 문법이 낯설어 학습 장벽이 있습니다.
- 기여할 때는 반드시 `CONTRIBUTING.md`를 먼저 읽어야 합니다. 원본 스캔과의 일치 여부가 핵심이므로 임의의 개선이나 리팩터링은 받아들여지지 않습니다.

---

## 2. [digitalsamba/claude-code-video-toolkit](https://github.com/digitalsamba/claude-code-video-toolkit)

> AI-native video production toolkit for Claude Code

- **Stars**: 2,200
- **Language**: Python
- **Topics**: ai-video-generator, claude-code, developer-tools, elevenlabs, open-source, openclaw, playwright, programmatic-video, qwen-tts, remotion, text-to-speech, video-editing, video-production
- **License**: MIT

### 한줄 요약
Claude Code에 원하는 영상을 말하면 스크립트 작성, 보이스오버·음악·영상 클립 생성, MP4 렌더링까지 자동으로 처리하는 AI 네이티브 영상 제작 툴킷(★2,200, MIT)입니다.

### 주요 기능
- **Skills/Commands**: remotion, elevenlabs, ffmpeg, ltx2, acestep 등 11개 스킬과 `/setup`, `/video`, `/publish` 등 슬래시 커맨드를 제공합니다.
- **오픈소스 AI 모델 도구**: Qwen3-TTS(음성·클로닝), FLUX.2(이미지), ACE-Step(음악), LTX-2.3(영상 생성), SoulX(토킹헤드)를 CLI로 호출합니다.
- **템플릿·브랜드 프로필**: sprint-review, product-demo, 9:16 숏폼 템플릿과 `brand.json` 기반 스타일링을 지원합니다.
- **프로젝트 관리**: `project.json`으로 planning부터 complete까지 멀티 세션 진행을 추적합니다.
- **전환 효과 라이브러리**: glitch, zoomBlur, lightLeak 등 7종의 커스텀 전환과 Remotion 공식 전환 4종을 포함합니다.

### 사용 시나리오
스프린트 리뷰 영상, 제품 데모, 설명형 영상, TikTok/Reels/Shorts용 세로 숏폼 제작에 쓸 수 있습니다. Playwright로 브라우저 데모를 녹화해 영상에 넣을 수도 있습니다. 완성한 영상은 YouTube에 바로 업로드할 수 있습니다.

### 기술 스택
Python(uv 의존성 관리)과 Node.js 18+ 기반이며, 영상 합성은 Remotion(React)과 moviepy를 씁니다. GPU 작업은 Modal(권장) 또는 RunPod 서버리스에 배포해 `--cloud` 옵션으로 호출합니다. Cloudflare R2를 파일 전송에 쓰고, Codex·Kiro CLI용 마이그레이션 스크립트도 있습니다.

### 주목 이유
Claude Code 같은 코딩 에이전트를 영상 제작 워크플로의 "빌더"로 쓰는 흐름이 확산되고 있습니다. 이 레포는 이 흐름을 스킬과 도구 세트로 구현했습니다. 보이스오버 약 $0.01, AI 영상 클립 약 $0.23이라는 낮은 비용도 관심을 끈 요인으로 보입니다. 쇼케이스 영상이 풍부하고 커뮤니티 애드온도 늘고 있습니다.

### 실용성 평가
`examples/hello-world`는 API 키 없이 바로 렌더링해 볼 수 있습니다. 다만 AI 기능을 쓰려면 Modal이나 RunPod 계정과 GPU 배포가 필요하고, `/setup`에 약 5분이 걸립니다. Modal Starter 플랜은 월 $30 무료 크레딧을 줍니다. 작성자의 사용 사례(스프린트 리뷰)에 맞춰져 있어 다른 용도에는 템플릿을 조정해야 할 수 있습니다. Codex·Kiro 지원은 실험적입니다. 커뮤니티 애드온은 검토되지 않았으니 사용 전에 확인하세요.

---

## 3. [777genius/agent-teams-ai](https://github.com/777genius/agent-teams-ai)

> You're the boss, agents are your team. They handle tasks on their own, message each other, and review each other's work. You just watch the kanban board and give high-level commands. Codex/Claude/OpenCode/Cursor/Grok/GitHub/Kiro/Z.AI/Xiaomi/MiniMax/Kimi(300+ models, 200+ LLM providers, free models no auth) Build your AI company with multiple teams

- **Stars**: 2,255
- **Language**: TypeScript
- **Topics**: agent-orchestration, agent-teams, agent-to-agent, ai-agents, claude, claude-code, codex, coding-agent, cursor, developer-tools, electron, github-copilot, kiro, llm, mcp-server, multi-agent, multi-agent-systems, openai, opencode, typescript
- **License**: AGPL-3.0

### 한줄 요약
777genius/agent-teams-ai는 Claude Code, Codex, OpenCode, Cursor 등 여러 AI 코딩 에이전트를 하나의 팀으로 묶어 칸반 보드로 관리하는 무료 오픈소스 데스크톱 앱입니다. (Stars 2,255, TypeScript, AGPL-3.0)

### 주요 기능
- **자율 에이전트 팀**: 프롬프트 하나로 역할이 다른 에이전트 팀을 만듭니다. 에이전트들은 병렬로 일하고, 서로 메시지를 주고받고, 태스크를 직접 생성하고, 서로의 작업을 리뷰합니다.
- **칸반 보드와 코드 리뷰**: 태스크 상태가 실시간으로 바뀝니다. 코드 변경은 hunk 단위로 승인, 거절, 코멘트할 수 있습니다.
- **멀티 프로바이더**: 300개 이상의 모델과 200개 이상의 LLM provider를 지원합니다. 인증이 필요 없는 무료 모델로 바로 시작할 수 있습니다.
- **토큰 분석과 예산 관리**: 팀, 에이전트, 모델별 사용량을 추적합니다. 월간 예산을 설정하면 80%와 100%에서 알림을 보냅니다.
- **조직 구조와 팀 간 통신**: 팀을 부서처럼 중첩 구성할 수 있고, 팀 간 메시지도 지원합니다. 내장 터미널, 코드 에디터, MCP 서버, git worktree 격리, 29개 UI 언어도 제공합니다.

### 사용 시나리오
- 한 명의 개발자가 리드, 구현, 리뷰 역할의 에이전트를 동시에 돌려 기능 개발을 병렬화할 때 씁니다.
- 여러 프로젝트와 팀을 한 화면에서 관제하고, 필요할 때만 DM이나 코멘트로 개입할 때 씁니다.
- 토큰 비용을 모니터링하면서 Claude, Codex 등 보유한 구독을 섞어 쓸 때 씁니다.
- 토큰 절약이 필요하면 Solo mode(1인 팀)로 시작해 나중에 팀으로 확장할 수 있습니다.

### 기술 스택
Electron 40, React 19, TypeScript 5, Tailwind CSS 3, Zustand 4를 사용합니다. 패키지 매니저는 pnpm 11.x이고, 빌드에는 Node.js 24 LTS 또는 26이 필요합니다. 터미널은 Terminal Platform SDK를 vendor 방식으로 포함합니다. 런타임 오케스트레이터는 Bun 기반이며, 에이전트 조율 로직은 `agent-teams-controller`와 `mcp-server`에 분리되어 있습니다. macOS, Windows, Linux(AppImage, deb, rpm, pacman) 설치 파일을 배포합니다.

### 주목 이유
멀티 에이전트 오케스트레이션이 2026년 AI 코딩의 핵심 흐름이 되었고, 이 프로젝트는 터미널 중심의 Gas Town이나 Paperclip과 달리 GUI 중심으로 접근합니다. 무료 모델과 무인증 온보딩, Cursor와 Claude Code 스타일의 리뷰 UX, 최근 추가된 조직 단위 관리가 관심을 끈 것으로 보입니다. README의 비교표는 프로젝트가 직접 작성한 것이라 홍보 성격이 있습니다.

### 실용성 평가
설치 파일을 받아 바로 실행할 수 있어 진입 장벽이 낮습니다. 코드를 Agent Teams 서버로 보내지 않는다고 밝히고 있습니다. 다만 다음 점은 주의해야 합니다.
- 로드맵의 클라우드 24/7 실행, 자동 계정 전환, 플러그인 시스템은 아직 미완성입니다.
- 웹 버전은 개발 중입니다.
- AGPL-3.0이라 상용 통합이나 배포 시 라이선스 검토가 필요합니다.
- 에이전트를 여러 개 병렬로 돌리면 토큰 비용이 커질 수 있습니다.
- 외부 런타임은 각 provider의 약관을 따릅니다.

개인이나 소규모 팀의 실험용으로는 충분히 시도해 볼 만하지만, 프로덕션 워크플로 도입 전에는 안정성 검증이 필요합니다.

---

## 4. [ShawnPana/phone-harness](https://github.com/ShawnPana/phone-harness)

> let your agent control your phone

- **Stars**: 3,231
- **Language**: Python
- **Topics**: agent, ai, automation, developer-tools
- **License**: MIT

### 한줄 요약
Phone Harness는 Claude Code, Codex 같은 AI 에이전트가 실제 iPhone(Mac의 iPhone Mirroring 이용)과 Android(adb 이용)를 화면 인식, 탭, 타이핑으로 직접 조작하게 해 주는 Python 기반 오픈소스 도구입니다.

### 주요 기능
- **iPhone 제어**: iPhone Mirroring 창을 캡처하고, Apple Vision 프레임워크로 OCR을 수행해 탭 좌표를 얻습니다. HID 수준 이벤트로 탭, 스와이프, 타이핑을 전달합니다.
- **Android 제어**: adb의 `screencap`, 접근성 트리, `input`을 사용합니다. USB와 Wi‑Fi 연결을 모두 지원하고, macOS, Linux, Windows에서 동작합니다.
- **헬퍼 API**: `open_app`, `tap_text`, `type_text`, `ocr`, `find_text`, `screenshot` 등을 미리 import해 제공합니다. 두 플랫폼이 같은 헬퍼를 씁니다.
- **Phone Harness Cloud**: 실제 기기를 대여해 쓰는 서비스입니다. Android는 adb, iPhone은 HTTPS로 제어합니다. 첫 100분은 무료입니다.
- **에이전트 연동**: `phone-harness skill`로 스킬을 등록할 수 있고, Hermes Agent 플러그인(`phone_exec`)도 제공합니다.

### 사용 시나리오
- 앱 UI 자동 테스트와 QA
- 공개 API가 없는 모바일 앱 작업 자동화(예: 데모 영상의 "Waymo 호출")
- 메모 작성, 날씨 확인 같은 일상 작업을 에이전트에 위임
- 실기기 없이 클라우드 폰으로 크로스 플랫폼 테스트

### 기술 스택
- **언어**: Python (MIT 라이선스)
- **도구**: pip/uv로 설치하고, `phone-harness` CLI를 PATH에 등록해 heredoc으로 Python 코드를 실행합니다.
- **구조**: 화면 캡처, 텍스트 추출, 입력 주입의 3단계로 이뤄집니다. iPhone은 OCR과 HID 이벤트를, Android는 adb를 씁니다. 탈옥이나 Xcode, 폰 내 앱 설치가 필요 없습니다.
- **진단**: `phone-harness --doctor`로 연결 상태를 점검합니다.

### 주목 이유
에이전트의 활동 범위가 브라우저와 코드에서 실제 모바일 기기로 확장되는 흐름에 딱 맞습니다. 에이전트에게 붙여넣는 한 줄 프롬프트로 설치와 온보딩이 끝나는 "agent-native" 방식입니다. 이런 점이 ★3,231이라는 빠른 관심으로 이어진 것으로 보입니다. 데모 영상도 이해하기 쉽습니다.

### 실용성 평가
- **장점**: 설치가 간단하고, 플랫폼 전반에서 같은 API를 씁니다. 클라우드 옵션도 있고 문서(SKILL.md, install.md)가 잘 갖춰져 있습니다.
- **한계**: OCR은 텍스트만 인식하므로 아이콘 위주 UI에는 스크린샷과 비전 모델이 필요합니다. 멀티터치와 카메라, Face ID는 지원하지 않고, DRM 영상은 검정 화면으로 보입니다. iPhone 잠금을 해제하면 미러링이 일시 중지되며, 폰 연결과 권한 승인은 사용자가 직접 해야 합니다.
- **주의**: iPhone 로컬 제어는 macOS에서만 가능합니다. 에이전트가 실제 폰을 조작하므로 결제나 개인정보 작업은 권한과 범위를 신중히 제한하세요. 클라우드는 유료 서비스입니다.

---

## 5. [okteto/okteto](https://github.com/okteto/okteto)

> Develop your applications directly in your Kubernetes Cluster

- **Stars**: 3,554
- **Language**: Go
- **Topics**: cloud-native, cloud-native-developers, debug, developer-tools, development, docker, hacktoberfest, helm, kubernetes, okteto
- **License**: Apache-2.0

### 한줄 요약
Okteto는 로컬에서 코드를 작성하면 Kubernetes 클러스터 안의 Development Container에 즉시 반영해 주는 Go 기반 Apache-2.0 CLI로, 클러스터 안에서 직접 개발할 수 있게 해 줍니다.

### 주요 기능
- `okteto up`: Kubernetes Deployment를 개발 도구가 들어 있는 Development Container로 교체합니다.
- 파일 변경을 실시간으로 동기화하며, 기존 hot-reload 메커니즘을 그대로 활용합니다.
- 원본 Deployment의 secret, configmap, volume, sidecar 설정을 그대로 상속합니다.
- `okteto context`와 `okteto down`으로 클러스터 컨텍스트와 개발 환경 종료를 관리합니다.
- 어떤 Docker 이미지든 개발 컨테이너로 쓸 수 있고, kubectl, Helm, CI 등 배포 방식과 무관하게 동작합니다.

### 사용 시나리오
- 마이크로서비스를 개발할 때 다른 의존 서비스를 로컬에 띄우지 않고 클러스터의 실제 환경에서 통합 테스트하는 경우
- 이미지 빌드와 재배포(docker build/redeploy) 사이클 없이 코드 수정 결과를 바로 확인해야 하는 경우
- 로컬 PC 자원이 부족해서 클러스터의 하드웨어와 네트워크를 활용하고 싶은 경우
- 팀원 모두가 같은 개발 이미지를 쓰게 해서 로컬 환경 설정 차이를 없애고 싶은 경우

### 기술 스택
- 언어는 Go이고, Kubernetes API와 Docker 이미지를 기반으로 합니다.
- 로컬 파일시스템과 원격 컨테이너를 동기화하는 구조입니다.
- macOS, Linux, Windows를 지원하고 로컬·원격 어느 Kubernetes 클러스터와도 호환됩니다.
- 토픽은 cloud-native, debug, helm, docker 등입니다.
- 릴리스는 매월 stable, beta, dev 세 채널로 나뉩니다.

### 주목 이유
현재 star는 3,554개입니다. 클라우드 네이티브 개발에서 느린 inner loop가 병목이라는 문제의식 속에서 다시 관심을 받고 있습니다. hacktoberfest 토픽이 붙어 있어 10월 기여 시즌의 노출 효과도 있는 것으로 보입니다. 다만 README만으로는 이번 주 급등의 구체적인 원인을 확인할 수 없습니다.

### 실용성 평가
CII Best Practices 배지와 CircleCI, 월간 릴리스가 있어 성숙도는 높은 편입니다. Node.js, Go, Python, Java, PHP, Ruby, ASP.NET 샘플이 있어 바로 시도할 수 있습니다. 주의할 점은 오픈소스 CLI가 manifest의 dev 섹션과 `context`, `up`, `down` 명령만 지원한다는 것입니다. build, deploy, 사용자 관리, 접근 제어, preview environment, 시크릿 관리 같은 기능은 상용 Okteto Platform이 필요합니다. 팀 단위로 도입하려면 이 차이를 먼저 고려해야 합니다.

---
