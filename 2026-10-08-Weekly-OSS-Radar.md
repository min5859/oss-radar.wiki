# Weekly OSS Radar - 2026-10-08

> Auto-generated on 2026-10-08 05:02 KST

---

## 1. [trycua/cua](https://github.com/trycua/cua)

> Scale computer-use 2.0 with open-source drivers, cross-OS fleets, and benchmarks for training, evaluation, and data generation.

- **Stars**: 28,689
- **Language**: Rust
- **Topics**: agent, ai-agent, apple, computer-use, computer-use-agent, containerization, cua, desktop-automation, hacktoberfest, lume, macos, manus, operator, swift, virtualization, virtualization-framework, windows, windows-sandbox
- **License**: MIT

### 한줄 요약
trycua/cua는 AI 에이전트가 실제 데스크톱을 조작할 수 있도록 드라이버, 로컬 VM, SDK/CLI, 소형 의사결정 모델, 벤치마크를 한데 묶은 오픈소스 computer-use 인프라입니다(★28,689, Rust, MIT).

### 주요 기능
- **Cua Spaces**: macOS VM(또는 Linux/Omarchy 이미지)을 에이전트용 데스크톱으로 제공합니다. 로그인된 앱을 옮기는 Teleport와, 사용자와 에이전트가 각자 커서로 같은 화면을 쓰는 Multiplayer를 지원합니다.
- **Cua Driver**: macOS, Windows, Linux의 네이티브 앱과 브라우저를 CLI, MCP, 타입드 SDK로 제어합니다. 포인터나 포커스를 빼앗지 않는 백그라운드 입력도 가능합니다.
- **Lume**: Apple Silicon에서 Virtualization.Framework 기반으로 macOS/Linux VM을 생성하고 관리합니다.
- **Cua SDK/CLI**: Python(`pip install cua`), TypeScript, Swift, Kotlin에서 같은 샌드박스 API를 씁니다. 예: `cua sb create ubuntu`.
- **CUA-S1 / Cua Bench**: 폼 입력처럼 빠르고 한정된 결정을 내리는 소형 모델입니다. 태스크 작성, 에이전트 평가, 궤적(trajectory) 내보내기를 위한 벤치마크도 제공합니다.

### 사용 시나리오
- Claude Code, Codex, Cursor 같은 코딩 에이전트에 Cua Driver MCP를 연결해 계산기 같은 GUI 앱을 자동 조작하고 결과를 검증합니다.
- 격리된 VM이나 gVisor 컨테이너에서 위험한 자동화를 안전하게 실행합니다.
- 여분의 Mac이나 자체 클라우드(AWS, GCP, Modal)에 에이전트용 데스크톱 플릿을 구성합니다.
- 강화학습과 평가용 computer-use 태스크를 만들어 학습 데이터를 생성합니다.

### 기술 스택
핵심은 Rust이고, Swift(macOS 앱, Lume), Python, TypeScript, Kotlin 바인딩이 함께 있습니다. 샌드박스 안에서는 gRPC 기반 데몬 `cua-spacesd`(포트 3211)가 프로세스, 파일, 스크린샷, 입력, 영상·음성 스트리밍을 담당합니다. `cua daemon`과 릴레이를 통해 포트포워딩 없이 원격 머신에 접속합니다. 라이선스는 대부분 MIT입니다. Cua Spaces 앱, cua-spacesd, Keyvault는 FSL-1.1-MIT이고, 릴리스 2년 후 MIT로 전환됩니다.

### 주목 이유
에이전트가 코드, API, GUI를 오가며 작업하는 "Computer-Use 2.0" 흐름이 확산되면서, 기존의 단일 에이전트 중심 구조에서 드라이버, VM, 벤치마크를 포함한 인프라 계층으로 관심이 이동하고 있습니다. Cua Spaces 0.1.0 출시와 Star History 트렌딩 배지가 이번 주 관심을 뒷받침합니다.

### 실용성 평가
- Driver, Lume, SDK는 설치 스크립트와 문서가 잘 갖춰져 있어 바로 써볼 수 있습니다.
- Spaces는 0.1.0 초기 버전이고 macOS 26 이상이 필요합니다. Pro/Teams 요금제는 아직 출시 전입니다.
- CUA-S1은 초기 연구용 소스 공개 단계입니다.
- `cuabot`, `cua-computer`, `cua-agent` 등 기존 패키지는 deprecated이므로 마이그레이션이 필요합니다. 특히 `cuabot`은 보안 문제가 있어 실행하면 안 됩니다.
- `cua-perception` 확장은 AGPL 의무가 생길 수 있어 라이선스를 확인해야 합니다.
- `curl | sh` 방식의 설치와 데스크톱 제어 권한은 보안 측면에서 신중히 검토해야 합니다.

---

## 2. [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux)

> Open source Ghostty-based macOS terminal with vertical tabs and notifications for AI coding agents. Built for multitasking, organization, and programmability.

- **Stars**: 27,797
- **Language**: Swift
- **Topics**: amp, claude-code, cli, codex, coding-agents, gemini, ghostty, macos, multiplexer, multitasking, opencode, organization, parallel-agents, programmability, terminal, terminal-multiplexer, tmux, workspace-manager
- **License**: NOASSERTION

### 한줄 요약
cmux는 Ghostty의 libghostty 렌더링 엔진 위에 Swift/AppKit으로 만든 macOS 전용 네이티브 터미널입니다. AI 코딩 에이전트를 병렬로 돌릴 때 쓰도록 세로 탭, 알림, 내장 브라우저를 제공합니다.

### 주요 기능
- **알림 시스템**: 에이전트가 입력을 기다리면 해당 pane에 파란 링이 표시되고 사이드바 탭이 강조됩니다. OSC 9/99/777 시퀀스와 `cmux notify` CLI를 지원하고, `Cmd+Shift+U`로 가장 최근 미확인 알림으로 이동합니다.
- **세로·가로 탭 사이드바**: 워크스페이스별로 git 브랜치, 연결된 PR 상태/번호, 작업 디렉터리, 리스닝 포트, 최근 알림 문구를 보여줍니다.
- **스크립팅 가능한 내장 브라우저**: agent-browser에서 포팅한 API로 접근성 트리 스냅샷, 클릭, 폼 입력, JS 실행을 할 수 있습니다.
- **CLI·소켓 API**: 워크스페이스 생성, 분할, 키 입력 전송, 화면 읽기를 자동화할 수 있습니다. `cmux ssh`로 원격 작업도 가능합니다.
- **세션 복원·Claude Code Teams**: 레이아웃과 에이전트 세션을 복원하고, 팀원 에이전트를 네이티브 split으로 띄웁니다.

### 사용 시나리오
Claude Code, Codex, OpenCode, Gemini CLI 등 여러 에이전트 세션을 동시에 돌리면서 어느 쪽이 사용자 확인을 기다리는지 한눈에 파악해야 할 때 씁니다. 에이전트가 브라우저 pane에서 개발 서버를 직접 검증하게 하거나, SSH로 원격 호스트의 에이전트를 제어하는 데에도 적합합니다.

### 기술 스택
- Swift + AppKit 기반 네이티브 앱이며 Electron/Tauri는 쓰지 않습니다.
- libghostty로 GPU 가속 렌더링을 하고, 기존 `~/.config/ghostty/config`를 그대로 읽습니다.
- Sparkle 자동 업데이트, Unix 소켓 API, `cmux.json` 설정을 사용합니다.
- 라이선스는 GPL-3.0-or-later이고, 서버 구성요소(`web/`)는 BSL 1.1입니다.

### 주목 이유
Star가 27,797개에 이릅니다. 병렬 코딩 에이전트 워크플로가 확산되면서 "에이전트 멀티태스킹 관리"가 새로운 도구 영역으로 떠올랐습니다. cmux는 특정 워크플로를 강제하지 않는 "primitive" 철학과 네이티브 성능을 내세워 이 수요를 잡았습니다. iOS 앱(베타)과 Cloud VM 계획도 관심을 키우고 있습니다.

### 실용성 평가
DMG나 Homebrew(`brew install --cask cmux`)로 바로 설치할 수 있고, 자동 업데이트와 Nightly 빌드도 있어 성숙도가 높은 편입니다. 다만 다음 점에 주의해야 합니다.
- macOS 전용입니다.
- 세션 복원은 레이아웃과 에이전트 resume 명령을 재구성하는 방식이며, 실행 중인 프로세스 상태를 유지하지는 않습니다. 이 용도에는 `cmux local-tmux`가 필요합니다.
- GPL 라이선스라 기업이 쓰거나 재배포할 때는 조건을 확인해야 합니다. GitHub 메타데이터에는 라이선스가 NOASSERTION으로 표시됩니다.

---

## 3. [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)

> A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings

- **Stars**: 25,908
- **Language**: JavaScript
- **License**: MIT

### 한줄 요약
cloudflare/security-audit-skill은 코딩 에이전트를 보안 감사자로 바꿔, 격리된 에이전트들이 6단계 감사를 수행하고 독립 검증된 기계 판독형 결과를 산출하는 Skill입니다.

### 주요 기능
- **6단계 감사 워크플로**: 정찰 → 커버리지 기반 헌팅 → 후보 검증 → 구조화 출력 → 독립 레코드 검증 → 리포트 생성.
- **적대적 검증**: 취약점을 찾은 에이전트와 검증하는 에이전트를 분리하고, 새 verifier가 반증을 시도합니다.
- **구조화된 판정**: `confirmed`, `needs_validation`, `rejected` 세 가지 verdict를 `findings.json`에 기록하고 `report-schema.json`으로 검증합니다.
- **도메인별 공격 클래스**: 메모리 안전성, AI/LLM, 웹 프로토콜·인증, 클라이언트, 공급망, 클라우드, RPC, 데이터 격리 등 10개 이상의 문서를 제공합니다.
- **누적 실행**: 이전 ledger와 findings를 재활용해 반복 실행 시 커버리지를 넓힙니다.

### 사용 시나리오
- 자사 저장소를 대상으로 "security audit this codebase" 한 줄로 전체 감사를 돌릴 때.
- 특정 디렉터리(`./src`)의 취약점만 집중 점검할 때.
- 감사 결과를 `REPORT.md`, `FINDINGS-DETAIL.md`, `NEEDS-VALIDATION.md`로 받아 보안팀과 공유할 때.
- 주기적으로 반복 실행해 누락된 영역을 보완할 때.

### 기술 스택
- 대부분 Markdown 프롬프트 문서와 JSON Schema로 구성되고, 검증기는 의존성 없는 Node.js(`.cjs`) 스크립트(`validate-findings.cjs`, `validate-coverage-ledger.cjs`)입니다.
- 언어는 JavaScript이고 라이선스는 MIT입니다.
- 병렬 서브 에이전트와 tool use를 지원하는 모델이 필요하고, `npx skills add`로 설치합니다.
- 아키텍처 특징은 `architecture.md`와 `coverage-ledger.json` 기반의 오케스트레이션입니다.

### 주목 이유
Cloudflare가 블로그 "Build your own vulnerability harness"에서 소개한 취약점 발굴 하네스의 출발점이 된 Skill이며, 현재 Star가 25,908개입니다. AI 에이전트 기반 보안 감사와 에이전트 Skill 생태계가 함께 주목받는 흐름에 맞물려 있습니다. README는 단일 실행이 반복 실행 전체 취약점의 약 절반만 찾는다고 밝혀, 반복 실행의 가치를 강조합니다.

### 실용성 평가
설치와 사용이 간단해 바로 시험해 볼 수 있습니다. 다만 대상 코드를 실행하려면 네트워크 차단, 환경변수 allowlist, 자원 제한, 쓰기 경로 제한을 갖춘 OS 수준 샌드박스가 필수입니다. 샌드박스가 없으면 해당 항목은 `needs_validation`으로 남습니다. 다수의 서브 에이전트를 쓰므로 토큰 비용이 클 수 있습니다. 결과는 사람이 재검토해야 하고, 반복 실행이 필요하다는 점도 감안해야 합니다.

---

## 4. [KhazP/vibe-coding-prompt-template](https://github.com/KhazP/vibe-coding-prompt-template)

> Templates and workflow for generating PRDs, Tech Designs, and MVP and more using LLMs for AI IDEs

- **Stars**: 3,129
- **Language**: TypeScript
- **Topics**: ai-agents, ai-workflow, beginner-friendly, chatgpt, claude-code, code-quality, cursor, developer-tools, gemini, llm, llm-tools, mvp-development, nodejs, npm, project-management, prompt-engineering, technical-design, typescript, vibe-coding, workflow-automation
- **License**: MIT

### 한줄 요약
KhazP/vibe-coding-prompt-template은 아이디어를 리서치, PRD, 기술 설계, 에이전트 설정 문서로 단계별로 바꿔 주는 4개의 프롬프트 템플릿과 `npx vibeworkflow` CLI를 제공하는 "바이브 코딩" 워크플로우 프로젝트입니다.

### 주요 기능
- **4단계 프롬프트**: Part 1 딥리서치, Part 2 PRD(MVP), Part 3 Tech Design, Part 4 에이전트 설정 노트로 구성됩니다. 각 프롬프트는 자체 완결형이라 별도 설치가 필요 없습니다.
- **Handoff Context와 JSON 메타데이터**: 문서에 이 정보를 담아 채팅이나 AI 도구를 바꿔도 결정 사항이 이어집니다.
- **에이전트 지침 파일 생성**: `AGENTS.md`, `MEMORY.md`, `REVIEW-CHECKLIST.md`, `agent_docs/*`, `CLAUDE.md`, `.cursor/rules` 등을 만들어 줍니다.
- **선택형 CLI와 스킬**: `npx vibeworkflow`로 저장된 문서에서 프로젝트를 스캐폴딩합니다. 기존 파일은 보존하고, `doctor`로 설정을 점검합니다.
- **문서와 예제**: Reading List, Reddit to AI 예제와 AI 기능 패턴, 보안 가이드를 제공합니다.

### 사용 시나리오
- 비개발자나 초보자가 아이디어만으로 MVP 범위를 정하고 Cursor, Claude Code 등으로 구현을 시작할 때 씁니다.
- 1인 개발자가 ChatGPT, Claude, Gemini에서 기획한 뒤 코딩 에이전트에 일관된 컨텍스트를 넘길 때 씁니다.
- AI 빌더로 만든 프로토타입을 자체 코드베이스로 옮기기 전에 점검할 때 씁니다.

### 기술 스택
- 언어는 TypeScript(Node.js)이고, CLI는 npm 패키지 `vibeworkflow`로 배포됩니다.
- 핵심은 코드가 아니라 Markdown 프롬프트와 문서 계약(document contract)입니다.
- 도구 중립적인 구조로 Claude, Gemini, ChatGPT, Cursor, VS Code 어댑터를 지원합니다.
- 라이선스는 MIT입니다.

### 주목 이유
- 현재 Stars는 3,129개입니다.
- 코드를 직접 짜기보다 AI 에이전트에 맥락 문서(`AGENTS.md`, `MEMORY.md`)를 주는 방식이 표준처럼 자리 잡고 있어 시의성이 높습니다.
- "바이브 코딩"의 약점인 계획 부재와 컨텍스트 유실을 문서화 워크플로우로 보완합니다.
- vibeworkflow.app 등 실제 프로젝트에 사용된 사례가 있습니다.

### 실용성 평가
- 프롬프트를 복사해 바로 쓸 수 있어 진입장벽이 낮습니다. CLI 없이도 동작합니다.
- 결과물 품질은 사용하는 LLM과 사용자의 답변에 좌우됩니다.
- README도 `doctor`는 설정만 점검하고 빌드와 동작은 "Not checked"로 남는다고 밝힙니다. 따라서 실제 검증은 사용자가 직접 해야 합니다.
- 프롬프트가 길어 토큰 비용이 들 수 있습니다.
- 대규모나 복잡한 시스템보다 MVP나 소규모 프로젝트에 적합합니다.

---

## 5. [xpf0000/FlyEnv](https://github.com/xpf0000/FlyEnv)

> Native local development environment for Windows, macOS & Linux. A modern alternative to XAMPP, MAMP, Laragon and Laravel Herd, with runtimes, databases, web servers, local sites, HTTPS, AI coding tools and MCP.

- **Stars**: 3,267
- **Language**: TypeScript
- **Topics**: dev-environment, developer-tools, development-environment, docker-alternative, docker-alternatives, laragon-alternative, laravel-herd-alternative, linux, local-development, mamp-alternative, mcp, mcp-server, mysql, nginx, nodejs, php, postgresql, python, redis, xampp-alternative
- **License**: BSD-3-Clause

### 한줄 요약
FlyEnv는 Windows, macOS, Linux에서 PHP·Node.js·Python 등 런타임과 DB, 웹 서버, 로컬 사이트, AI 코딩 도구를 컨테이너 없이 네이티브로 한 곳에서 관리하는 데스크톱 앱입니다. XAMPP, MAMP, Laragon, Laravel Herd의 현대적 대안을 표방합니다.

### 주요 기능
- **다양한 런타임 관리**: PHP, Node.js, Python, Java, Go, .NET, Rust, Bun, Deno 등을 프로젝트별로 버전 전환할 수 있습니다.
- **DB·서버·인프라 서비스**: MySQL, MariaDB, PostgreSQL, MongoDB, Redis, Nginx, Apache, Caddy, RabbitMQ, Elasticsearch, MinIO 등을 지원합니다.
- **로컬 사이트와 HTTPS**: `myapp.test` 같은 로컬 도메인, MkCert 인증서, 리버스 프록시를 설정할 수 있습니다.
- **AI/MCP 통합**: Claude Code, Codex, OpenCode, Copilot CLI 등을 관리하고, 내장 FlyEnv MCP Server로 서비스·설정·로그·생명주기 제어를 AI 클라이언트에 노출합니다.
- **워크플로 그룹화**: 서비스와 프로젝트를 묶어 재사용 가능한 시작 구성으로 저장합니다.

### 사용 시나리오
Laravel(PHP+MySQL+Redis+Nginx+HTTPS)이나 Django(Python+PostgreSQL), ERPNext, Gitea 같은 스택을 Docker 없이 로컬에 빠르게 구성할 때 적합합니다. 여러 프로젝트가 서로 다른 PHP·Node 버전을 요구하는 경우에도 쓸 수 있습니다. AI 코딩 도구가 로컬 환경 상태를 직접 조회하고 제어하게 하는 용도로도 사용할 수 있습니다.

### 기술 스택
TypeScript 기반 데스크톱 앱이며, `yarn install`과 `yarn run dev`로 개발 환경을 구성합니다. 빌드와 배포는 GitHub Actions로 하고, Windows 코드 서명은 SignPath가 제공합니다. 라이선스는 BSD-3-Clause입니다.

### 주목 이유
최신 버전은 v4.20.0이며 Star는 3,267개입니다. 로컬 개발 환경 도구에 MCP와 AI 코딩 CLI 관리 기능을 결합해 "AI-ready" 환경을 내세운 점이 트렌드와 맞습니다. Laragon이나 Herd가 가진 OS·언어 제약을 넘는 크로스 플랫폼 범용성도 관심을 끄는 요인으로 보입니다.

### 실용성 평가
설치 패키지(exe, dmg, deb, rpm)와 `brew install flyenv`를 제공해 바로 써 볼 수 있고, 버전 4.20대라 성숙도도 높은 편입니다. 다만 지원 범위가 매우 넓어 개별 서비스의 안정성은 검증이 필요합니다. 네이티브 실행이라 Docker 같은 프로덕션 동일성은 보장되지 않으므로, 재현성이 중요한 작업에는 Docker와 병행하는 편이 안전합니다.

---
