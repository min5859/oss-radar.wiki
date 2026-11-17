# Weekly OSS Radar - 2026-11-18

> Auto-generated on 2026-11-18 05:03 KST

---

## 1. [bostrot/wslmanager](https://github.com/bostrot/wslmanager)

> GUI for the Windows Subsystem for Linux — and native Linux/macOS VMs on Mac. Install, back up, move and configure distros without CLI flags; AI assistant with tools, MCP server for agents, remote WSL over SSH.

- **Stars**: 4,064
- **Language**: Dart
- **Topics**: ai, developer-tools, docker, flutter, gui, llm, macos, mcp, model-context-protocol, rootfs, turnkey, virtual-machine, virtualization, windows, windows-subsystem-for-linux, wsl, wsl2
- **License**: NOASSERTION

### 한줄 요약
**WSL Manager(WSL Distro Manager)**는 Windows의 WSL을 GUI로 관리하고, macOS에서는 Apple Virtualization 기반 네이티브 Linux/macOS VM까지 다루는 Flutter(Dart) 오픈소스 앱입니다. Pro 티어에서는 AI 어시스턴트와 MCP 서버를 제공합니다.

### 주요 기능
- **배포판 관리**: 내장 카탈로그 또는 자체 rootfs로 설치할 수 있습니다. 복사, 이름 변경, 드라이브 이동, 백업, 삭제와 가상 디스크 압축을 지원합니다. Docker 이미지를 배포판처럼 쓸 수도 있습니다. Docker 자체는 필요하지 않습니다.
- **설정 GUI**: systemd, automount, 기본 사용자, `.wslconfig`(메모리·프로세서·네트워크 등), 디스크 마운트를 파일 편집 없이 설정합니다.
- **작업 환경 연동**: Windows Terminal, VS Code, Explorer 연동과 SSH 기반 원격 WSL 관리를 지원합니다. 스니펫 실행, 호스트명 자동 등록(`ssh ubuntu.wsl`), 9개 언어 지원도 포함됩니다.
- **macOS VM (beta)**: ISO, 클라우드 이미지, 복원 이미지로 VM을 생성합니다. cloud-init으로 SSH를 자동 설정합니다.
- **Pro 기능**: 도구를 호출하는 AI 에이전트 채팅, 샌드박스 AI, 작업 큐, MCP 서버(`127.0.0.1:59133/mcp`), 웹 대시보드(포트 59134, QR 접속)를 제공합니다.

### 사용 시나리오
여러 WSL 환경을 오가는 개발자가 `wsl.exe` 옵션을 외우지 않고 백업, 이전, 복제를 처리할 때 쓸 수 있습니다. 또 Claude Desktop이나 Claude Code, opencode 같은 MCP 클라이언트로 WSL을 자동 조작하게 하거나, 일회용 샌드박스 배포판에서 AI 에이전트를 안전하게 실행할 때도 유용합니다. Mac 사용자는 Linux VM을 같은 UI로 관리할 수 있습니다.

### 기술 스택
- Flutter(Dart) 데스크톱 앱입니다.
- macOS에서는 Swift 헬퍼 `vmctl`이 Virtualization.framework를 구동합니다. 이 헬퍼에는 서명과 entitlement가 필요합니다.
- MCP는 streamable HTTP(loopback, bearer 토큰)로 제공하고, `mcp-remote`로 stdio 클라이언트와 연결합니다.
- AI는 OpenAI 호환 엔드포인트(Ollama, LiteLLM 등)에 사용자의 키를 입력해 사용합니다.
- 웹 대시보드는 Cloudflare Tunnel로 외부에 공개할 수 있습니다.

### 주목 이유
Stars는 약 4,064개입니다. 단순한 WSL 관리 GUI에서 출발해 **MCP 서버와 AI 에이전트로 WSL을 직접 조작**하는 방향으로 확장했고, 에이전트 도구 생태계 트렌드와 맞물려 주목받고 있습니다. 또 macOS VM 지원으로 크로스 플랫폼 가상화 관리 도구로 영역을 넓혔습니다. Microsoft Store, winget, Scoop, Homebrew 등 배포 채널도 폭넓습니다.

### 실용성 평가
핵심 WSL 관리 기능은 2021년부터 개발된 만큼 성숙했고 즉시 쓸 수 있습니다. 다만 주의할 점이 있습니다.
- AI, MCP, 웹 대시보드는 **유료(Pro, 일회성 라이선스)**입니다.
- macOS VM과 Turnkey/LXC 컨테이너는 beta 또는 experimental 단계입니다.
- 웹 대시보드를 Cloudflare Tunnel로 공개하면 토큰만이 보호 수단입니다. 그런데 이 대시보드는 명령 실행이 가능하므로 링크 관리에 신경 써야 합니다.
- 라이선스는 README에 GPL-3.0으로 적혀 있지만 GitHub 메타데이터는 NOASSERTION입니다. 상용 활용 전에 확인이 필요합니다.
- 1인 프로젝트라서 장기 유지보수 리스크가 있습니다.

---

## 2. [lennney/stop-that-shit](https://github.com/lennney/stop-that-shit)

> Stop That Shit（别再造史了）｜面向 Codex/GPT 场景的多平台 Hook + Skill Guard：拦截 AI coding agent 无需求的哈希、校验和与任务范围膨胀。 A multi-platform Hook + Skill Guard for AI coding agents in Codex/GPT workflows: stop unrequested hashes, checksums, and task-scope creep.

- **Stars**: 3,973
- **Language**: JavaScript
- **Topics**: agent-skills, ai-agents, ai-coding, claude-code, codex, codex-cli, codex-plugin, developer-tools, guardrails, hermes-agent, local-first, opencode, overengineering, scope-control, yagni
- **License**: MIT

### 한줄 요약
lennney/stop-that-shit은 Codex, Claude Code 같은 AI 코딩 에이전트가 요청하지 않은 해시·체크섬 생성이나 작업 범위 확장을 하지 못하게 막는 Hook + Skill Guard입니다. 라이선스는 MIT입니다.

### 주요 기능
- **SHIT 4원칙**: Scope creep(범위 팽창), Hashing & hypothetical hardening(불필요한 방어 코드), Intent violation(의도 위반), Task thrashing(같은 작업 반복)을 기준으로 에이전트의 과잉 행동을 판단합니다.
- **Guard 차단**: `review`, `answer`, `monitor` 모드에서 파일 쓰기를 막고, 의존성 추가는 확인을 요청합니다. `agents=N` 예산을 넘는 subagent 실행과 hash 연산도 막으며, `files=` 밖의 경로 쓰기도 차단합니다.
- **지시어 기반 계약**: `$stop-that-shit review|change|watch -- ...` 형태로 작업 경계를 지정합니다. `deps=allow`, `hash=allow` 같은 예외 옵션도 있습니다.
- **STSS(Stop That Shit Slop)**: 에이전트 출력과 문서의 방어적 군더더기 문장을 줄이는 별도 Skill입니다. `rewrite`와 `audit` 모드가 있습니다.
- **다중 플랫폼 지원**: Codex, Claude Code, OpenCode, Hermes Agent CLI, Pi, Oh My Pi를 지원합니다.

### 사용 시나리오
- 파일 내보내기만 요청했는데 에이전트가 아무도 읽지 않는 SHA-256 파일을 함께 만드는 경우, 이를 차단합니다.
- "읽기 전용 리뷰"를 요청했는데 에이전트가 코드를 수정하려는 경우에 막습니다.
- 설정 마이그레이션처럼 호출부와 테스트까지 필요한 작업은 `change` 모드로 완결성 있게 처리하게 합니다.
- `AGENTS.md`에 "하지 마라" 규칙을 계속 추가하는 방식을 대체합니다.

### 기술 스택
- 언어는 JavaScript(Node.js 18+)입니다. Pi 0.84.4는 Node.js 22.19+가 필요합니다.
- 구조는 판단 로직을 담은 Skill, 도구 호출 전 검사를 하는 Guard, 호스트별 Adapter로 나뉩니다.
- local-first로 동작합니다. Runtime 이벤트에는 코드나 대화 본문을 저장하지 않습니다.
- 현재 버전은 0.2.5입니다. 검증 대상은 Pi `0.84.4`와 Oh My Pi `18.4.4`이고, OpenCode는 1.18.18 이상이 필요합니다.

### 주목 이유
- Star가 3,973개로 높습니다.
- AI 코딩 에이전트의 과잉 설계와 범위 이탈이 실무의 공통 불만이 되면서 guardrails, scope-control, YAGNI 같은 주제에 관심이 모이고 있습니다.
- "에이전트 감독 비용"을 도구로 줄이겠다는 접근과, 유머러스한 네이밍·README 서사가 확산에 도움이 된 것으로 보입니다.
- 여러 에이전트 플랫폼을 동시에 지원한다는 점도 강점입니다.

### 실용성 평가
- 설치 후 기본 상태는 `OBSERVING`입니다. 명시적 지시어를 써야 `ARMED`가 되어 차단이 시작됩니다.
- 공개된 18개 Bad/Good 판정 케이스와 Codex/GPT-5.6 대조 실행 기록이 있지만, 실제 작업에서의 효과는 별도로 검증해야 합니다.
- Guard는 거부 응답을 반환할 뿐, 실제 실행 차단은 호스트에 달려 있습니다. 보안 격리는 sandbox가 담당해야 합니다.
- 0.2.x 초기 버전이므로 설치 시 태그를 고정하고 Hook 목록을 검토한 뒤 도입하는 것이 좋습니다.
- README는 중국어 중심이며 영어와 한국어 버전이 있습니다.

---

## 3. [Ataraxy-Labs/sem](https://github.com/Ataraxy-Labs/sem)

> Semantic version control => entity-level diffs, blame, and impact analysis on top of git. 28 languages via tree-sitter. Built for coding agents.

- **Stars**: 3,456
- **Language**: Rust
- **Topics**: ai-agents, code-intelligence, coding-agents, developer-tools, git, llm-tools, semantic-diff, tree-sitter, typescript, version-control
- **License**: Apache-2.0

### 한줄 요약
Ataraxy-Labs/sem은 tree-sitter로 코드를 파싱해 줄 단위가 아니라 함수·클래스·메서드 같은 엔티티 단위로 diff, blame, 영향 분석을 해주는, Git 위에서 동작하는 시맨틱 버전 관리 도구입니다. 코딩 에이전트용으로 설계되었습니다.

### 주요 기능
- **엔티티 단위 diff**: `sem diff`는 이름 변경과 이동을 감지하고 구조 해시로 공백·주석 같은 형식 변경을 구분합니다.
- **탐색·영향 분석**: `sem find`, `sem grep`, `sem impact`로 정의 위치, 호출자, 의존 대상, 영향받는 테스트를 찾습니다.
- **검증·리뷰 보조**: `sem check`는 컴파일러, 타입체커, 린터, 테스트를 변경 영향 범위만 다시 실행하고 통과·실패·판단 불가를 반환합니다. `sem certify`는 커밋 범위의 리뷰 인증서를 만듭니다.
- **히스토리·그래프**: `sem history`로 핫스팟과 co-change 쌍을 보고, `sem graph`로 모듈, 데이터플로, 의존성 그래프를 봅니다.
- **MCP 서버**: `sem mcp`로 위 기능을 에이전트용 툴로 제공합니다.

### 사용 시나리오
- AI 에이전트가 파일 전체를 읽는 대신 `sem_find`의 context 모드로 필요한 함수와 호출 관계만 받아 토큰을 절약합니다.
- PR 리뷰에서 변경된 함수와 영향받는 호출자·테스트를 확인합니다.
- GitHub Action을 붙여 PR마다 엔티티 diff 코멘트를 자동으로 남깁니다.
- `sem config setup`으로 `git diff` 출력을 엔티티 diff로 교체합니다.

### 기술 스택
- 언어: Rust(stable)
- 주요 의존성: tree-sitter(네이티브), git2, rayon, xxhash
- 구조: SQLite 엔티티 캐시와 mmap 기반 쿼리 인덱스를 쓰며, 별도 데몬은 없습니다.
- 지원 범위: README 기준 32개 언어와 JSON, YAML, TOML, Markdown 같은 데이터 포맷을 지원합니다. 레포 설명에는 28개 언어로 적혀 있습니다.
- 라이브러리 `sem-core`는 crates.io로 배포되며, 계열 도구 weave와 inspect가 사용합니다.

### 주목 이유
Star는 3,456개입니다. 코딩 에이전트가 늘면서 줄 단위 diff 대신 코드 구조를 이해하는 도구가 필요해졌고, 이 프로젝트가 그 흐름에 맞습니다. MCP와 Claude Code 훅을 지원하고 Trendshift에도 올라 있어 관심이 커지고 있습니다. 또한 Ataraxy Labs의 에이전트 네이티브 개발 인프라 스택(weave, inspect, opensessions)의 핵심 구성요소입니다.

### 실용성 평가
- 설정 없이 어떤 Git 저장소에서든 바로 쓸 수 있습니다. 설치는 brew, cargo, npm, winget, Docker를 지원하고, 테스트는 900개 이상이며 최신 릴리스는 v0.23.x입니다.
- 주의점 1: GNU Parallel의 `sem` 바이너리와 이름이 충돌하므로 PATH나 alias를 확인해야 합니다.
- 주의점 2: 클라우드 기능은 opt-in이지만 코드 전송 범위를 확인해야 합니다.
- 주의점 3: 아직 0.x 버전이라 명령 체계가 바뀔 수 있습니다. 실제로 구 명령을 새 verb로 개편한 이력이 있습니다.
- 주의점 4: README에 라이선스가 MIT와 Apache-2.0으로 혼재 표기되어 있어 확인이 필요합니다.

---

## 4. [Folkbench/folkbench](https://github.com/Folkbench/folkbench)

> AI API 中转站推荐与评测：中转站排行榜、中转站检测、Claude / GPT / Gemini 中转站对比 · AI API relay rankings · Folkbench Switch for Claude Code, Codex & Gemini CLI

- **Stars**: 3,953
- **Language**: TypeScript
- **Topics**: ai-coding, aider, api-gateway, api-relay, benchmark, claude, claude-code, codex, data-security, deepseek, developer-tools, gemini, gemini-cli, llm, llm-benchmark, model-evaluation, openai-api, opencode, rust, tauri
- **License**: NOASSERTION

### 한줄 요약
Folkbench는 AI API 중계 서비스(中转站, relay)의 가용률·안정성·가격을 공개 랭킹으로 비교하고, 선택한 노선을 Claude Code·Codex·Gemini CLI 등에 한 번에 적용해 주는 Tauri(Rust) 기반 데스크톱 클라이언트 "Folkbench Switch"를 함께 제공하는 프로젝트입니다.

### 주요 기능
- **공개 랭킹/스냅샷**: 모델별(Claude Fable 5.1, Opus 5.5, GPT 6.1 Sol, DeepSeek V4.1 Flash, Grok 4.7 등) 가용률·안정성·지연·세션 비용을 일일 스냅샷으로 공개합니다. 2026-11-16 기준 117개 프로브 결과와 12개 사이트를 집계했고, 일치율은 95.5%(7715/8080)입니다.
- **"降智"(모델 성능 저하) 모니터링**: 동일 모델을 여러 노선에서 호출해 신원 확인 프로브 일치율, 토큰 수, 모델 지문을 비교합니다.
- **Switch 클라이언트**: 공급자의 Base URL과 API Key를 저장하고, 설정 diff를 미리 본 뒤 적용합니다. 조합 프로필, 트레이 빠른 전환, Codex 공식 OAuth 자격 증명 보관·복원도 지원합니다.
- **로컬 프라이버시 마스킹**: 로컬 프록시가 API Key·이메일·공인 IP를 플레이스홀더로 치환했다가 응답에서 복원합니다.
- **지원 도구**: Claude Code, Codex, Gemini CLI, Aider, OpenCode, Kimi CLI 등을 지원합니다.

### 사용 시나리오
중국어권 개발자가 저렴한 API 중계 서비스를 고를 때 가용률과 가격을 비교하고, 소액으로 시험해 본 뒤 Claude Code나 Codex 설정을 한 번에 바꾸는 상황에 맞습니다. 여러 도구의 설정 파일(`~/.claude/settings.json`, `~/.codex/config.toml` 등)을 수동으로 편집하는 수고도 줄여 줍니다.

### 기술 스택
TypeScript(웹/모노레포)와 Tauri + Rust(`apps/switch/`) 조합입니다. 지원 플랫폼은 macOS(Apple Silicon/Intel)와 Windows x64입니다. 클라이언트 코드는 Apache-2.0이고, 레포 전체 라이선스는 NOASSERTION입니다. 데이터는 별도 레포 `folkbench-data`에 일일 아카이브로 보관합니다.

### 주목 이유
Claude Code와 Codex 같은 코딩 에이전트가 확산되면서 중계 API 수요가 커졌고, 모델 바꿔치기와 먹튀 위험에 대한 검증 수요도 함께 커졌습니다. 현재 star는 3,953개입니다. 평가와 설정 전환을 하나로 묶은 점이 차별점입니다.

### 실용성 평가
Switch는 Beta 단계이며 설치 파일은 Releases에서 받을 수 있습니다. 다만 주의할 점이 큽니다.
- README가 직접 밝히듯 랭킹에는 **스폰서 등급과 운영 가중치가 반영**되고 일부 데이터는 **전시용 샘플**입니다. 순위를 객관적 벤치마크로 보기 어렵습니다.
- 스냅샷은 재현 가능성을 보장하지 않습니다.
- 중계 서비스에는 프롬프트와 데이터가 전달되므로 대규모 충전과 민감 정보 전송을 피해야 합니다.

Switch 자체는 유용하지만, 랭킹은 참고용으로만 쓰는 것이 안전합니다.

---

## 5. [compozy/compozy](https://github.com/compozy/compozy)

> An operating system for AI agents. The autonomous control plane for your agents: see and steer every Claude Code, Codex, and Cursor session. Always-on agents check in on their own, and you step in only when one needs you.

- **Stars**: 2,885
- **Language**: Go
- **Topics**: acp, agent-client-protocol, agent-orchestration, ai-agents, automation, claude-code, cli, codex, coding-agents, cursor, developer-tools, golang, local-first, mcp
- **License**: MIT

### 한줄 요약
**compozy/compozy**(CompozyOS)는 Claude Code, Codex, Cursor 등 여러 AI 코딩 에이전트 세션을 하나의 로컬 데몬에서 관리하고 조율하는 "AI 에이전트용 운영체제"이자 자율 제어 플레인입니다.

### 주요 기능
- **세션 보드**: 모든 세션을 Needs you / Working / Waiting / In review / Done으로 분류합니다. worktree, PR, 승인(approval), 핸드오프를 지원합니다.
- **Always-on 에이전트**: 스케줄에 따라 스스로 점검(check-in)하고, 사람의 결정이 필요할 때만 알립니다. 변화가 없으면 모델 호출 비용이 들지 않습니다.
- **Loops**: 목표, 검증, 종료 조건을 갖춘 자동 실행 계약입니다. 반복 횟수 상한이 있고, 사람 승인 게이트와 7가지 종료 상태(done, blocked, exhausted 등)를 제공합니다.
- **자동화**: 스케줄, 런타임 트리거, 서명된 webhook으로 에이전트 작업을 실행하고 모든 실행을 기록합니다.
- **확장성**: Marketplace, Go/TypeScript SDK, MCP, 확장(extension)을 지원합니다.

### 사용 시나리오
새 GitHub 이슈를 에이전트가 자동 분류하고 처리안을 제안하면 사람이 선택합니다. 스펙을 슬라이스로 나눠 각각 별도 worktree에서 병렬 구현시킬 수 있습니다. 리뷰어와 구현자 에이전트가 변경이 깨끗해질 때까지 반복하게 할 수도 있습니다. 평일 08:30 브리핑 예약이나 민감한 도구 호출 전 승인 요구에도 쓸 수 있습니다.

### 기술 스택
- **언어**: Go 단일 바이너리 데몬. 모노레포에는 Bun, React(웹 UI), Electron(데스크톱)이 포함됩니다.
- **통신**: 에이전트 CLI와는 ACP(Agent Client Protocol)로 연결하고, 외부와는 HTTP/SSE, UDS, MCP로 통신합니다.
- **저장소**: 로컬 SQLite
- **지원 대상**: Claude Code, Codex, Cursor Agent, Gemini CLI, OpenCode 등 15개 연동
- **라이선스**: MIT

### 주목 이유
병목이 모델 성능에서 "여러 에이전트 세션 관리"로 옮겨가는 흐름을 정면으로 다룹니다. 에이전트 오케스트레이션, ACP, local-first 트렌드와 맞물려 **Star 2,885개**를 기록하고 있습니다. 새 에이전트를 만드는 대신 기존 CLI와 구독을 그대로 활용하는 점도 매력입니다.

### 실용성 평가
macOS, Linux, Windows에서 curl, Homebrew, npm, Go로 설치할 수 있고 문서와 서명된 설치 프로그램이 갖춰져 있어 시작하기 쉽습니다. 다만 README가 "현재 경험은 기술적(터미널, 로컬 데몬, config.toml)"이라고 밝히므로 개발자용입니다. 앱용 SDK는 실험 단계라 데몬 버전을 맞춰 고정해야 합니다. v0.2는 EOL이어서 기존 사용자는 마이그레이션 가이드를 확인해야 합니다. Profiles는 보안 경계가 아니므로 주의하세요.

---
