# Weekly OSS Radar - 2026-08-13

> Auto-generated on 2026-08-13 05:02 KST

---

## 1. [localsend/localsend](https://github.com/localsend/localsend)

> An open-source cross-platform alternative to AirDrop

- **Stars**: 87,710
- **Language**: Dart
- **Topics**: dart, file-sharing, flutter, flutter-apps
- **License**: Apache-2.0

### 한줄 요약
LocalSend는 인터넷이나 외부 서버 없이 같은 로컬 네트워크의 기기끼리 파일과 메시지를 안전하게 전송하는 오픈소스 AirDrop 대안입니다.

### 주요 기능
- Windows, macOS, Linux, Android, iOS, Fire OS 간 교차 플랫폼 전송
- REST API 기반 기기 통신과 HTTPS 암호화 지원
- 각 기기에서 즉석으로 생성한 TLS/SSL 인증서로 데이터 보호
- 설치 없이 활용 가능한 Portable Mode와 트레이 숨김 실행 지원
- App Store, Play Store, F-Droid, Homebrew, Winget, Flathub 등 다양한 배포 채널 제공

### 사용 시나리오
iPhone과 Windows PC처럼 생태계가 다른 기기 사이에서 사진이나 문서를 옮길 때 유용합니다. 인터넷 연결이 불안정한 사무실·학교·현장에서도 같은 Wi-Fi에 연결된 기기끼리 자료를 공유할 수 있습니다. 파일을 클라우드나 제3자 서버에 올리고 싶지 않은 개인·조직의 내부 전송 도구로도 적합합니다.

### 기술 스택
주 언어는 Dart이며 Flutter로 단일 코드베이스의 데스크톱·모바일 앱을 구현했습니다. 통신은 LocalSend Protocol의 REST API와 HTTPS를 사용하며, 소스 빌드에는 프로젝트가 지정한 구버전 Flutter와 Rust가 필요합니다. Apache-2.0 라이선스로 공개되어 있고 Weblate 기반 다국어 번역과 CI를 운영합니다. 최소 지원 환경은 Android 5.0, iOS 12.0, macOS 11 Big Sur, Windows 10이며 Windows 7은 v1.15.4까지 지원합니다.

### 주목 이유
87,710 stars를 확보한 대형 오픈소스 프로젝트로, 개인정보 보호와 local-first 도구에 대한 관심을 대표합니다. Apple 생태계에 한정된 AirDrop의 불편을 여러 운영체제에서 해결하고, 별도 계정·클라우드·인터넷이 필요 없다는 점이 지속적인 주목의 핵심입니다.

### 실용성 평가
주요 앱 스토어와 패키지 관리자를 통해 즉시 사용할 수 있어 성숙도와 접근성이 높습니다. 다만 자동 업데이트가 없으므로 배포 채널을 통한 갱신이 권장됩니다. 연결이 안 되면 방화벽에서 TCP/UDP 53317 포트를 허용하고 공유기의 AP isolation을 확인해야 합니다. 전송 속도는 Wi-Fi 환경과 Android의 알려진 문제에 영향을 받을 수 있습니다.

---

## 2. [mindsdb/mindshub](https://github.com/mindsdb/mindshub)

> Make AI do actual work. Swap the model anytime — keep everything you've built.

- **Stars**: 39,541
- **Language**: Makefile
- **Topics**: agents, ai, anton, artificial-inteligence, claude, claude-cowork, codex, cowork, deepseek, glm, hermes, hermes-agent, kimi, mcp, mindsdb
- **License**: MIT

### 한줄 요약
MindsHub Cowork는 다양한 AI 모델과 오픈소스 에이전트, 업무 데이터를 연결해 프로젝트 수행부터 결과물 배포까지 지원하는 통합 AI 업무 플랫폼입니다.

### 주요 기능
- Claude, GPT, Gemini, DeepSeek, Qwen, Kimi 등을 교체 가능한 Model Router 제공
- Anton과 Hermes 등 오픈소스 에이전트 실행 및 전환
- BigQuery, Postgres, Gmail, Drive, HubSpot, Notion, Linear 연동
- 문서·대시보드·웹 앱·코드 등의 결과물을 생성하고 공개 URL로 배포
- 세션 간 메모리, 재사용 가능한 skills, 예약 작업 지원

### 사용 시나리오
반복적인 보고서 작성과 모니터링을 자동화하거나, 조사·분석·웹사이트 제작 같은 프로젝트 전체를 AI에 위임할 때 적합합니다. 비개발자도 사내 대시보드나 업무 도구를 만들 수 있으며, 보안 요구가 높은 조직은 VPC·온프레미스·에어갭 환경에 직접 배포할 수 있습니다.

### 기술 스택
표기상 주 언어는 Makefile이며, Electron 기반 데스크톱·웹 앱과 agent backend, data vault를 Git submodule로 결합한 superproject 구조입니다. Python 3.10~3.13을 지원하고 `make setup`, `make dev`, `make build` 중심으로 개발·빌드합니다. macOS와 Windows 패키지를 제공하며 MIT License로 공개되어 있지만, 포함된 각 submodule의 라이선스는 별도 확인이 필요합니다.

### 주목 이유
39,541 stars를 확보한 대형 프로젝트로, 특정 모델에 종속되지 않고 작업과 결과물을 유지한 채 모델을 교체한다는 점이 돋보입니다. AI agent, MCP, cowork, Claude, Codex 등 최근 관심이 집중된 흐름을 한 플랫폼에 결합했고, 로컬부터 클라우드까지 폭넓은 배포 선택지를 제공합니다.

### 실용성 평가
웹 앱과 macOS·Windows 설치 파일이 있어 즉시 시험할 수 있으며 기능 범위와 문서도 비교적 충실합니다. 다만 전체 스택을 소스에서 구축하면 여러 submodule과 런타임 관리가 필요해 운영 복잡도가 높습니다. `make flush`는 대화·데이터베이스·저장된 키까지 삭제하므로 사용 전 백업과 명확한 확인이 필요합니다.

---

## 3. [stablyai/orca](https://github.com/stablyai/orca)

> Orca is the ADE for working with a fleet of parallel agents. Run any coding agent with your own subscription. Available on desktop, mobile and VPS.

- **Stars**: 43,714
- **Language**: TypeScript
- **Topics**: ade, agent-ide, ai-agents, claude-code, cli, codex, cursor-agent, devtools, ghostty, ide, mobile-app, opencode, orchestration, parallel-agents, pi, terminal, worktrees, yc-backed
- **License**: MIT

### 한줄 요약

Orca는 여러 CLI 코딩 에이전트를 독립된 Git worktree에서 병렬 실행하고, 데스크톱·모바일·VPS에서 통합 관리하는 오픈소스 ADE(Agent Development Environment)입니다.

### 주요 기능

- 하나의 프롬프트를 최대 5개 에이전트에 전달해 결과를 비교하고 최적 구현을 병합합니다.
- Codex, Claude Code, Cursor, OpenCode, Pi 등 터미널에서 실행되는 모든 CLI 에이전트를 지원합니다.
- WebGL 터미널 분할, 내장 Chromium Design Mode, VS Code 기반 편집 환경을 제공합니다.
- GitHub·Linear 작업과 AI 생성 diff 검토, 줄 단위 피드백 및 commit을 한곳에서 처리합니다.
- SSH worktree와 모바일 앱을 통해 원격 에이전트를 모니터링하고 후속 지시를 보낼 수 있습니다.

### 사용 시나리오

동일한 기능을 여러 에이전트가 서로 다른 방식으로 구현하게 한 뒤 품질을 비교하거나, 여러 이슈를 병렬 처리할 때 유용합니다. 고성능 VPS에서 에이전트를 실행하면서 로컬 PC와 모바일로 진행 상황을 확인하는 원격 개발에도 적합합니다. UI 요소의 HTML·CSS·스크린샷을 에이전트에 바로 전달할 수 있어 프런트엔드 수정과 디자인 재현 작업에도 활용할 수 있습니다.

### 기술 스택

주요 언어는 TypeScript이며, 격리된 Git worktree를 중심으로 에이전트·터미널·편집기·브라우저를 결합한 구조입니다. WebGL 렌더링 터미널, Chromium 기반 Design Mode, VS Code 편집기, SSH 자동 재연결 및 포트 포워딩을 지원합니다. macOS, Windows, Linux와 headless Linux 서버에서 실행되며 CLI 자동화 명령도 제공합니다.

### 주목 이유

GitHub Star 43,714개를 확보한 대형 프로젝트로, 단일 AI 코딩 도구 사용에서 여러 에이전트를 동시에 지휘하는 오케스트레이션 방식으로 개발 흐름이 이동하는 추세와 맞닿아 있습니다. 특정 모델이나 구독에 종속되지 않고 기존 CLI 에이전트를 그대로 활용하며, 빠른 릴리스와 모바일 연동까지 제공한다는 점이 특히 돋보입니다.

### 실용성 평가

설치 파일과 Homebrew·AUR 패키지가 제공되어 즉시 사용하기 쉽고, Android 앱도 0.0.42 버전까지 공개되어 있습니다. MIT 라이선스라 도입과 수정의 제약도 적습니다. 다만 다수 에이전트 병렬 실행은 API 사용량과 비용을 늘릴 수 있으며, 모바일 기능의 플랫폼별 완성도, 빠른 업데이트에 따른 안정성, 익명 telemetry 설정은 실제 도입 전에 확인해야 합니다.

---

## 4. [ZuodaoTech/everyone-can-use-english](https://github.com/ZuodaoTech/everyone-can-use-english)

> 人人都能用英语

- **Stars**: 36,036
- **Language**: TypeScript
- **License**: GPL-3.0

### 한줄 요약
AI를 외국어 교사로 활용해 영상·전자책·플래시카드·훈련 과정으로 영어 학습을 지원하는 TypeScript 기반 오픈소스 플랫폼입니다.

### 주요 기능
- `enjoy.bot`에서 설치 없이 이용할 수 있는 웹 버전 제공
- 영상과 전자책을 활용한 영어 입력·반복 학습 지원
- 복습용 플래시카드와 단계별 학습 과정 제공
- Chrome 확장 프로그램을 통한 YouTube·Netflix 학습 지원
- 발음과 말하기를 포함한 ‘1,000시간’ 자기 훈련 자료 제공

### 사용 시나리오
YouTube나 Netflix를 보며 실제 표현을 익히거나, 전자책을 읽으면서 어휘와 문장을 반복 학습할 때 유용합니다. 플래시카드로 취약한 표현을 복습하고, 발음·낭독·정독 자료를 따라 장기적인 자기주도 영어 훈련 과정을 구성할 수도 있습니다.

### 기술 스택
주요 언어는 TypeScript이며 웹 애플리케이션과 Chrome 확장 프로그램을 중심으로 구성됩니다. GitHub Actions를 통해 웹 배포, 애플리케이션 테스트, 릴리스가 자동화되어 있습니다. 향후 데스크톱 버전은 웹 버전을 감싸면서 네이티브 기능을 보강하는 구조로 제공될 예정입니다. 라이선스는 GPL-3.0입니다.

### 주목 이유
36,036 Stars를 확보한 대형 교육 오픈소스로, 생성형 AI를 단순 번역기가 아니라 개인 외국어 교사로 활용한다는 방향성이 최근 AI 학습 도구 흐름과 맞닿아 있습니다. 2010년의 《人人都能用英语》 콘텐츠를 2024년 ‘一千小时’ 훈련 체계와 웹·브라우저 제품으로 확장했다는 점도 돋보입니다.

### 실용성 평가
웹 버전과 Chrome 확장 프로그램은 바로 사용할 수 있어 접근성이 높고, YouTube와 Netflix를 자주 이용하는 학습자에게 특히 실용적입니다. 자동 테스트·배포 체계와 높은 Star 수는 프로젝트의 관심도와 운영 기반을 보여줍니다. 다만 README에 명시적인 버전 번호가 없고 데스크톱판은 아직 출시 전이며, 중국어 중심 문서와 GPL-3.0의 파생 배포 조건은 도입 전에 확인해야 합니다.

---

## 5. [ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp)

> Community plugin to control Blender 3D with any LLM of your choice

- **Stars**: 25,762
- **Language**: Python
- **Topics**: 3d-modeling, ai, blender, blender-addon, claude, generative-ai, llm, mcp, model-context-protocol, python
- **License**: MIT

### 한줄 요약
BlenderMCP는 MCP를 통해 Claude, Cursor 등 다양한 LLM이 Blender 3D 장면을 직접 생성·분석·수정하도록 연결하는 MIT 라이선스 기반 커뮤니티 플러그인입니다.

### 주요 기능
- 자연어 명령으로 3D 객체 생성·수정·삭제 및 위치·카메라·조명 제어
- 재질과 색상 적용, Blender 장면·객체 정보 조회, viewport 스크린샷 확인
- Sketchfab 모델 검색·다운로드 및 Poly Haven의 모델·텍스처·HDRI 활용
- Hyper3D Rodin과 Hunyuan3D를 이용한 AI 3D 모델 생성
- LLM이 Blender 내부에서 임의의 Python 코드를 실행하도록 지원

### 사용 시나리오
“용이 금화를 지키는 로우 폴리 던전”처럼 자연어만으로 장면을 제작하거나, 참고 이미지를 기반으로 3D 구성을 만들 때 유용합니다. 기존 모델의 재질·조명·카메라를 빠르게 수정하고, 현재 장면 정보를 추출해 three.js 시각화로 옮기는 프로토타이핑에도 활용할 수 있습니다. 원격 Blender 호스트와 CI·headless 환경도 지원합니다.

### 기술 스택
주 언어는 Python이며 Blender 3.0 이상과 Python 3.10 이상이 필요합니다. Blender Addon이 TCP socket 기반 JSON 명령 서버를 열고, 별도의 Python MCP Server가 LLM 클라이언트와 Addon을 중계하는 2계층 구조입니다. `uvx` 또는 `pipx`로 실행하며 Claude Desktop, Claude Code, Cursor, VS Code, OpenCode와 연동됩니다. 기본 연결 주소는 `localhost:9876`입니다.

### 주목 이유
현재 25,762 Stars를 확보했으며, MCP 생태계 확장과 생성형 AI 기반 3D 제작 자동화 흐름을 동시에 포착했습니다. 단순 객체 제어를 넘어 Hunyuan3D, Hyper3D, Sketchfab, Poly Haven까지 결합해 에이전트형 3D 작업 환경으로 발전한 점이 특히 돋보입니다.

### 실용성 평가
설치 문서와 튜토리얼이 충분해 개인 제작·실험에는 즉시 활용할 수 있는 수준입니다. 다만 복잡한 작업은 작은 단계로 나눠야 하며, `execute_blender_code`는 임의 Python 코드를 실행하므로 작업 파일 백업과 신뢰할 수 있는 LLM 사용이 필수입니다. telemetry에는 prompt·코드·스크린샷이 포함될 수 있으므로 민감한 환경에서는 `DISABLE_TELEMETRY=true` 설정을 권장합니다.

---
