# Weekly OSS Radar - 2026-08-01

> Auto-generated on 2026-08-01 05:02 KST

---

## 1. [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)

>  🚀 通用 AI IDE 账号管理工具：支持 Antigravity / Codex / GitHub Copilot / Windsurf / Kiro / Cursor / Gemini-cli / CodeBuddy，多账号切换、配额监控、自动唤醒与多开实例管理。 🚀 Universal AI IDE account manager for Antigravity / Codex / GitHub Copilot / Windsurf / Kiro / Cursor / Gemini-cli / CodeBuddy, with multi-account switching, quota monitoring, wake-up automation, and multi-insta

- **Stars**: 14,879
- **Language**: Rust
- **Topics**: account-manager, ai, antigravity, codebuddy, codex, cursor, github-copilot, kiro, windsurf

### 한줄 요약
Cockpit Tools는 Antigravity, Codex, GitHub Copilot, Cursor, Windsurf 등 여러 AI IDE/CLI 계정을 한곳에서 관리하고 전환하는 Rust 기반 데스크톱 도구입니다.

### 주요 기능
- Antigravity, Codex, GitHub Copilot, Windsurf, Kiro, Cursor, Grok CLI, CodeBuddy, Qoder, Trae, Zed, ZCode 등 16개 플랫폼 계정 관리
- 여러 계정의 원클릭 전환, OAuth/Token/JSON/로컬 가져오기 지원
- Hourly/Weekly quota, credit, reset time, plan 정보를 대시보드에서 모니터링
- 플랫폼별 다중 인스턴스 실행으로 서로 다른 계정을 독립 환경에서 병렬 사용
- WebSocket 기반 플러그인 연동, 자동 새로고침, wake-up task, 배치 관리 제공

### 사용 시나리오
AI 코딩 도구를 여러 개 쓰거나, 개인/팀/테스트 계정을 분리해 쓰는 개발자에게 적합합니다. 예를 들어 Codex 계정 A로 한 프로젝트를 처리하면서 Cursor 계정 B를 다른 작업에 연결하거나, Copilot·Windsurf·Kiro의 사용량과 reset time을 한 화면에서 확인할 수 있습니다. 여러 IDE의 로그인/로그아웃을 반복하지 않고 계정별 isolated user directory로 병렬 실행하려는 파워유저에게 특히 유용합니다.

### 기술 스택
주 언어는 Rust이며 Tauri 기반 데스크톱 앱 구조로 보입니다. 개발에는 Node.js v18+, npm v9+, Rust/Tauri runtime이 필요하고, 빌드는 `npm run tauri build`로 수행합니다. macOS, Windows, Linux를 공식 지원하며 설치 패키지는 `.dmg`, `.msi`, `.exe`, `.deb`, `.rpm`, `.AppImage`로 제공됩니다. UI는 18개 언어를 지원하며 한국어도 포함됩니다.

### 주목 이유
AI IDE와 agent CLI가 빠르게 늘어나면서 계정, quota, plan, token, 로컬 설정을 통합 관리하려는 수요가 커지고 있습니다. 이 프로젝트는 GitHub Stars 14,879개를 기록했고, account-manager, ai, codex, cursor, github-copilot, windsurf 같은 토픽을 포괄합니다. 단순 계정 저장을 넘어 다중 인스턴스 실행과 quota 모니터링까지 제공한다는 점이 최근 AI 개발 워크플로우 트렌드와 맞습니다.

### 실용성 평가
개인 개발자는 즉시 사용 가능한 수준입니다. Homebrew 설치와 GitHub Releases 다운로드를 모두 제공하고, 플랫폼별 기능 설명도 상세합니다. 다만 보안 주의가 필요합니다. 일부 Grok CLI credential은 로컬에 평문 JSON으로 저장되며, WebSocket 기본 포트 `19528`도 필요 없으면 끄는 것이 좋습니다. 라이선스는 CC BY-NC-SA 4.0이라 상업적 사용은 별도 허가가 필요합니다.

---

## 2. [1jehuang/jcode](https://github.com/1jehuang/jcode)

> The most RAM efficient harness

- **Stars**: 14,551
- **Language**: Rust
- **Topics**: ai, ai-agent, ai-coding-agent, claude, cli, coding-agent, llm, mcp, openai, rust, terminal, tui
- **License**: MIT

### 한줄 요약
jcode는 Rust로 만든 초경량 AI coding agent harness로, 낮은 RAM 사용량과 빠른 TUI 응답성, 멀티 에이전트 협업, 장기 메모리 기능을 앞세운 개발자용 CLI/TUI 도구입니다.

### 주요 기능
- AI coding agent를 위한 고성능 TUI/CLI 실행 환경 제공
- 세션별 memory embedding과 memory graph 기반 자동 회상 지원
- 여러 agent가 같은 repo에서 동시에 작업하는 Swarm 협업 기능
- Claude, OpenAI, Gemini, Copilot, Ollama, LM Studio 등 다양한 provider 로그인 지원
- Firefox Agent Bridge 기반 browser automation과 MCP 설정 지원

### 사용 시나리오
jcode는 Claude Code, Codex CLI, Cursor Agent 같은 도구를 자주 쓰지만 메모리 사용량과 시작 시간이 부담되는 개발자에게 적합합니다. 여러 coding agent를 같은 저장소에서 병렬로 돌려 리팩터링, 테스트 작성, 대규모 코드 탐색을 나눠 맡기거나, 장기 프로젝트에서 이전 세션 내용을 memory로 재활용하는 워크플로에 특히 유용합니다. `jcode serve`와 `jcode connect`로 persistent server/client 형태로 운용할 수 있고, `jcode run "say hello"`처럼 비대화형 자동화에도 쓸 수 있습니다.

### 기술 스택
주 언어는 Rust이며 라이선스는 MIT입니다. Linux, macOS, Windows를 지원하고 Termux도 glibc/patchelf 설치 시 지원합니다. OpenAI-compatible `/v1/chat/completions` 계열 provider, MCP stdio 서버, Firefox browser backend, semantic vector memory, custom scrollback, mermaid rendering, side panel UI 같은 구조를 포함합니다. README 기준 repo는 14,551 stars를 보유하고 있습니다.

### 주목 이유
AI coding agent가 늘어나면서 “모델 성능”뿐 아니라 harness 자체의 속도, RAM 효율, 멀티 세션 운영성이 중요해지고 있습니다. jcode는 1 active session에서 local embedding off 기준 PSS 27.8 MB, 10 active sessions에서 117.0 MB를 제시하며, Time to first frame도 14.0 ms로 Claude Code 3436.9 ms, Cursor Agent 1949.7 ms보다 훨씬 빠르다고 주장합니다. 이처럼 agent를 많이 띄우는 workflow에 맞춘 성능 지표가 관심을 끌 만합니다.

### 실용성 평가
설치 경로는 `curl -fsSL https://jcode.sh/install | bash`, Homebrew, source build 등으로 비교적 명확하고, provider 지원 폭도 넓어 바로 실험해볼 수 있습니다. 다만 README에는 “work in progress”, “planned features”, 자체 benchmark 중심의 수치가 섞여 있어 프로덕션 표준 도구로 보기 전에는 실제 환경에서 안정성, provider별 호환성, memory 품질, browser automation 설정 난이도를 검증해야 합니다. 성숙도는 빠르게 발전 중인 power-user용 도구에 가깝습니다.

---

## 3. [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill)

> Reverse Engineering / Authorized Penetration Testing / Security Research Skill Router Pack AI-powered routing + On-demand toolchain bootstrapping + Self-evolving knowledge base  Supports Claude Code, Kiro, Cursor, Cline, and other AI coding clients 逆向/渗透/安全技能路由包 - AI 自动路由 + 按需自举工具链 + 自动进化经验库 | 支持 Claude Code / Kiro / Cursor / Cline 等代码 AI 客户端

- **Stars**: 10,534
- **Language**: PowerShell
- **License**: MIT

### 한줄 요약
`reverse-skill`은 Claude Code, Codex CLI, Cursor 같은 AI 코딩 에이전트가 리버스 엔지니어링·인가된 침투 테스트·보안 연구 작업을 상황별 플레이북으로 자동 라우팅하도록 돕는 보안 분석 Skill Router Pack입니다.

### 주요 기능
- APK, iOS, ELF/EXE/DLL/SO, .NET, JS 암호화, PCAP, CTF 등 작업 유형별 분석 경로 제공
- `MASTER-ROUTING.md`와 `master-route.ps1` 기반의 빠른 1차 triage 지원
- `case-init`, `scope.md`, timeline, Evidence→Finding→Path 구조로 분석 절차 표준화
- jadx, apktool, Frida, IDA Pro, radare2, Ghidra, BurpSuite, nmap 등 로컬 도구 인덱싱
- Claude Code, Codex CLI, Cursor, Kiro, Cline 등 여러 AI coding client에서 사용 가능

### 사용 시나리오
보안 연구자가 Android APK, 난독화된 frontend JS, CTF 문제, 펌웨어, 패치 diff, API/GraphQL, supply chain, LLM security 같은 대상을 분석할 때 유용합니다. AI 에이전트에게 “무슨 도구를 써야 하는지”부터 맡기는 대신, 권한 범위 확인, 도구 점검, 분석 절차, 증거 기록, 리포트 작성까지 반복 가능한 흐름으로 정리해 줍니다.

### 기술 스택
주요 언어는 PowerShell이며, Bash 스크립트도 함께 제공합니다. 실행 환경은 Java/JDK, Node.js 22.12+, Python 3.x를 전제로 하며, IDA Pro, radare2, Ghidra, jadx, apktool, Frida, Docker, Git 등 보안 분석 도구 체인과 연동됩니다. 라이선스는 기본적으로 MIT지만, `CTF-Sandbox-Orchestrator/`는 GNU GPLv3, Pentest Swarm AI 연동은 AGPL-3.0 프로젝트를 CLI/MCP로 호출하는 방식입니다.

### 주목 이유
Star 수가 10,534개에 달하고 release `v1.0.0`을 명시한 점에서 초기 실험성 저장소를 넘어 실제 사용 가능한 패키지로 관심을 받고 있습니다. 최근 보안 분야에서도 AI agent를 단순 명령 실행기가 아니라 절차 기반 분석 보조자로 쓰려는 흐름이 강해지고 있는데, 이 프로젝트는 리버싱·펜테스트·CTF 영역의 복잡한 도구 선택 문제를 “라우팅 레이어”로 해결하려는 점이 돋보입니다.

### 실용성 평가
즉시 클론해서 `refresh-tool-index.ps1` 또는 `refresh-tool-index.sh`로 로컬 도구 상태를 점검할 수 있어 도입 장벽은 낮습니다. 다만 실제 침투 테스트나 악성코드 분석에 쓰려면 권한 범위, 네트워크 프로파일, 증거 관리 규칙을 엄격히 지켜야 합니다. 다양한 스킬이 넓게 포함된 만큼, 팀 표준에 맞춰 필요한 경로만 선별하고 내부 승인 절차와 함께 쓰는 것이 현실적입니다.

---

## 4. [github/copilot-sdk](https://github.com/github/copilot-sdk)

> Multi-platform SDK for integrating GitHub Copilot Agent into apps and services

- **Stars**: 10,111
- **Language**: Java
- **License**: MIT

### 한줄 요약
GitHub Copilot SDK는 앱과 서비스 안에 Copilot CLI 기반의 agentic workflow를 직접 통합할 수 있게 해주는 멀티 플랫폼 SDK입니다.

### 주요 기능
- Python, TypeScript/Node.js, Go, .NET, Java, Rust 등 6개 공식 SDK 제공
- Copilot CLI와 JSON-RPC로 통신해 planning, tool invocation, file edits 등을 프로그램에서 실행
- SDK가 Copilot CLI 프로세스 생명주기를 자동 관리하거나 외부 CLI server에 연결 가능
- GitHub 로그인, OAuth GitHub App, 환경변수 토큰, BYOK 인증 지원
- custom agents, skills, tools 및 SDK별 permission handler로 도구 실행 제어 가능

### 사용 시나리오
개발 도구, IDE 확장, 내부 자동화 플랫폼, DevOps 콘솔, 코드 리뷰 도우미 같은 제품에 Copilot Agent를 내장하고 싶을 때 유용합니다. 예를 들어 사용자가 자연어로 “이 저장소의 테스트를 고쳐줘”라고 요청하면, 애플리케이션은 SDK를 통해 Copilot CLI engine을 호출하고 파일 수정이나 도구 실행 흐름을 제어할 수 있습니다.

### 기술 스택
레포지토리 대표 언어는 Java로 표시되어 있지만, 실제로는 Node.js/TypeScript, Python, Go, .NET, Java, Rust SDK를 함께 제공하는 다중 언어 프로젝트입니다. 아키텍처는 `Your Application → SDK Client → JSON-RPC → Copilot CLI(server mode)` 구조이며, Node.js, Python, .NET은 CLI가 자동 번들링됩니다. Go, Java, Rust는 기본적으로 별도 `copilot` CLI 설치 또는 PATH 설정이 필요합니다.

### 주목 이유
GitHub 공식 프로젝트이며 Stars 10,111개, MIT 라이선스를 가진 SDK라는 점이 큽니다. Copilot을 단순한 IDE 보조 기능이 아니라 외부 앱의 agent runtime으로 확장하려는 흐름과 맞닿아 있습니다. 특히 BYOK를 통해 OpenAI, Microsoft Foundry, Anthropic 등 지원 LLM provider의 자체 API key를 사용할 수 있어 기업 환경에서 인증과 비용 통제 선택지가 넓습니다.

### 실용성 평가
README 기준으로 GitHub Copilot SDK는 generally available 상태이며 semantic versioning을 따릅니다. 문서, Getting Started Guide, Cookbook, API docs, 인증 가이드가 갖춰져 있어 즉시 실험하기 좋습니다. 다만 표준 사용에는 GitHub Copilot subscription이 필요하고, prompt 단위 사용량 과금 모델이 적용됩니다. 또한 기본 도구가 `--allow-all`과 유사하게 노출되므로 실제 서비스에 넣을 때는 permission handler와 tool allow/deny 정책을 반드시 설계해야 합니다.

---

## 5. [voidcosmos/npkill](https://github.com/voidcosmos/npkill)

> List any node_modules 📦 dir in your system and how heavy they are. You can then select which ones you want to erase to free up space 🧹

- **Stars**: 9,404
- **Language**: TypeScript
- **Topics**: cli, command-line, developer-tools, hacktoberfest, javascript, module, node, nodejs, npm, tool, typescript
- **License**: MIT

### 한줄 요약
npkill은 로컬 시스템의 `node_modules` 디렉터리를 찾아 용량과 최근 사용 시점을 보여주고, 불필요한 폴더를 CLI에서 바로 삭제해 디스크 공간을 확보하는 TypeScript 기반 개발자 도구입니다.

### 주요 기능
- `node_modules` 및 `.cache` 같은 대상 디렉터리를 검색하고 크기 표시
- 방향키, `j/k`, `Space`, `Del`로 선택·삭제하는 대화형 CLI 제공
- `T`, `A`, `V`, `Enter` 기반 다중 선택 및 범위 선택 삭제 지원
- `--json`, `--json-stream`으로 자동화·스크립트 연동 가능
- `--sort size|path|age`, `--exclude`, `--dry-run`, `--delete-all` 등 운영 옵션 제공

### 사용 시나리오
여러 JavaScript/Node.js 프로젝트를 오래 다룬 개발자가 노트북이나 CI 캐시, 백업 디렉터리에 쌓인 `node_modules`를 정리할 때 유용합니다. 예를 들어 `npkill -d ~/projects`로 프로젝트 폴더를 훑고, 오래 쓰지 않았거나 용량이 큰 항목만 골라 삭제할 수 있습니다. 자동화가 필요하면 `npkill --json | jq ...`로 100MB 이상 디렉터리만 필터링하는 식의 스크립트도 만들 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며, Node.js CLI 도구로 동작합니다. 설치 없이 `npx npkill`로 실행할 수 있고, 전역 설치는 `npm i -g npkill`을 사용합니다. 현재 README 기준으로 `node<v14`는 지원하지 않으며, 구버전 환경은 `npkill@0.8.3` 사용을 안내합니다. 라이선스는 MIT입니다.

### 주목 이유
`voidcosmos/npkill`은 Stars 9,404개를 보유한 성숙한 개발자 생산성 도구입니다. JavaScript 생태계에서 `node_modules` 용량 문제는 여전히 반복적인 불편이며, npm 다운로드 수·버전 배지와 다국어 문서화, JSON 출력, multi-select 같은 기능 확장이 더해져 단순 정리 도구를 넘어 자동화 가능한 CLI 유틸리티로 발전하고 있습니다.

### 실용성 평가
즉시 사용성은 높습니다. `npx npkill` 한 줄로 실행 가능하고 UI가 단순해 학습 비용이 낮습니다. 다만 시스템 애플리케이션의 `node_modules`를 삭제하면 동작이 깨질 수 있어 경고 표시를 확인해야 합니다. README의 known bugs에는 삭제 중 CLI가 멈출 수 있음, 대량 결과에서 정렬이 느려질 수 있음, 크기 계산이 실제보다 크게 나올 수 있음이 명시되어 있어 대규모 정리 전에는 `--dry-run`이나 수동 선택을 권장합니다.

---
