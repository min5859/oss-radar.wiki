# Weekly OSS Radar - 2026-11-14

> Auto-generated on 2026-11-14 05:02 KST

---

## 1. [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma)

> A fancy self-hosted monitoring tool

- **Stars**: 93,785
- **Language**: JavaScript
- **Topics**: docker, monitor, monitoring, responsive, self-hosted, selfhosted, single-page-app, socket-io, uptime, uptime-monitoring, webapp, websocket
- **License**: MIT

### 한줄 요약
Uptime Kuma는 HTTP, TCP, Ping, DNS, Docker 컨테이너 등을 감시하고 장애를 알려 주는, 세련된 UI의 셀프호스팅 모니터링 도구입니다(MIT 라이선스, JavaScript).

### 주요 기능
- HTTP(s), TCP, Keyword, JSON Query, Websocket, Ping, DNS Record, Push, Steam Game Server, Docker Container 등 다양한 모니터링 유형을 지원합니다.
- Telegram, Discord, Slack, Gotify, Pushover, Email(SMTP) 등 90개 이상의 알림 서비스를 연동할 수 있습니다.
- 최소 20초 간격으로 점검하고, Ping 차트와 인증서 정보를 제공합니다.
- 여러 개의 상태 페이지를 만들 수 있고, 각 페이지를 특정 도메인에 매핑할 수 있습니다.
- 다국어 UI, 프록시, 2FA를 지원합니다.

### 사용 시나리오
- Uptime Robot 같은 SaaS 대신 자체 서버에서 웹 서비스와 API 가용성을 감시할 때 씁니다.
- 홈랩이나 사내 서비스 장애를 Slack이나 Telegram으로 즉시 받아 볼 때 적합합니다.
- 고객에게 공개하는 상태 페이지를 자체 도메인으로 운영할 때 쓸 수 있습니다.
- SSL 인증서 만료를 사전에 확인할 때도 유용합니다.

### 기술 스택
- 프론트엔드는 Vue 3와 Vite.js, Bootstrap 5로 만든 SPA입니다.
- 백엔드는 Node.js(20.4 이상)이며, REST API 대신 Socket.IO(WebSocket) 기반으로 실시간 통신합니다.
- Docker 이미지(`louislam/uptime-kuma:2`)로 배포하는 것을 권장합니다. 비Docker 환경에서는 pm2로 실행할 수 있습니다.
- 데이터는 `/app/data` 볼륨에 저장합니다.

### 주목 이유
- Star가 93,785개로, 셀프호스팅 모니터링 분야에서 사실상 표준으로 자리 잡았습니다.
- v2 Docker 이미지가 나오고 활발히 커밋되면서 관심이 이어지고 있습니다.
- 클라우드 SaaS에서 벗어나 셀프호스팅으로 옮기는 흐름이 계속되고 있습니다.
- Atlas Cloud 후원과 Open Collective, GitHub Sponsors 후원도 받고 있습니다.

### 실용성 평가
- `docker compose up -d` 한 번으로 3001 포트에 바로 실행할 수 있어 도입 장벽이 낮고, 성숙도도 높습니다.
- NFS 같은 파일시스템은 지원하지 않으므로 로컬 디렉터리나 볼륨을 써야 합니다.
- FreeBSD, Replit, Heroku는 지원하지 않습니다.
- 외부에 노출할 때는 `127.0.0.1` 바인딩과 리버스 프록시를 쓰는 편이 안전합니다.
- 비공식 사이트(uptimekuma.co)를 조심해야 하며, PR과 이슈가 많아 처리가 느릴 수 있습니다.
- 단일 인스턴스 구조여서 대규모 분산 모니터링에는 한계가 있습니다.

---

## 2. [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox)

> Secure, Fast, and Extensible Sandbox runtime for AI agents.

- **Stars**: 17,277
- **Language**: Go
- **Topics**: aaif, ai, ai-agent, ai-infra, kubernetes, sandbox
- **License**: Apache-2.0

### 한줄 요약
OpenSandbox는 AI 에이전트가 코드 실행, 명령 실행, 파일 관리, 브라우저·데스크톱 조작을 격리된 환경에서 할 수 있게 해 주는 오픈소스 샌드박스 런타임입니다. 자체 인프라에서 Docker나 Kubernetes로 운영할 수 있습니다. (Apache-2.0, ★17,277, Go)

### 주요 기능
- **Fast Sandbox 런타임**: Kubernetes에서 고밀도 샌드박스를 제공합니다. Firecracker 기반 생성 시간은 직렬 기준 P50 64ms, 동시 10개 기준 P99 125.4ms입니다. 메모리와 디스크 상태를 보존하는 pause/resume도 지원합니다.
- **통합 Lifecycle API**: Docker 로컬 실행에서 Kubernetes 배포까지 같은 API로 다룹니다. 리소스 풀과 배치 생성은 에이전트 평가와 RL 학습에 쓸 수 있습니다.
- **네트워크 제어**: 인바운드는 통합 ingress 게이트웨이로, 아웃바운드는 샌드박스별 egress 정책으로 제어합니다.
- **Credential Vault**: 실제 자격 증명을 샌드박스에 노출하지 않고 에이전트가 외부 서비스를 호출할 수 있습니다.
- **다양한 SDK·CLI·MCP**: Python, Java/Kotlin, TS/JS, C#, Go SDK와 `osb` CLI, MCP 서버(`opensandbox-mcp`)를 제공합니다.

### 사용 시나리오
- Claude Code, Codex CLI 같은 코딩 에이전트를 격리 환경에서 실행합니다.
- LLM이 생성한 코드를 Code Interpreter SDK로 안전하게 실행하고 데이터를 분석합니다.
- Playwright·Chrome·Desktop 환경으로 웹 자동화나 테스트를 합니다.
- 트라이얼마다 별도 샌드박스를 띄우는 에이전트 평가(Harbor)와 RL 학습 환경에 씁니다.

### 기술 스택
핵심은 Go이고, 서버와 SDK는 Python(`uvx opensandbox-server`)으로 제공됩니다. 런타임은 Docker와 Kubernetes(operator)를 지원하며, Firecracker microVM으로 강한 격리를 제공합니다. 정의된 샌드박스 프로토콜(specs)을 따라 커스텀 런타임을 붙일 수 있는 확장형 구조입니다. 이미지는 Docker Hub, GHCR, Alibaba ACR에 배포됩니다.

### 주목 이유
AI 에이전트가 확산되면서 안전한 코드 실행 인프라 수요가 커졌습니다. 이 프로젝트는 Agentic AI Foundation(AAIF) 프로젝트로 편입되었고 Trendshift에도 올랐으며, star가 17,000개를 넘었습니다. 밀리초 단위 생성 성능과 자체 호스팅 가능성이 SaaS형 샌드박스의 대안으로 주목받고 있습니다.

### 실용성 평가
`uvx` 명령 몇 줄로 Docker에서 바로 시험해 볼 수 있고, 문서·예제·다국어 SDK가 잘 갖춰져 있으며 OpenSSF 배지와 E2E·K8s nightly CI도 있습니다. 다만 현재 umbrella 릴리스는 이미지 서명·provenance 검증에 공백이 있어(이슈 #2463), 프로덕션에서는 digest 고정이 필요합니다. Firecracker 성능 수치는 Kubernetes 환경 전제이므로 운영 난이도를 감안해야 합니다.

---

## 3. [openai/codex-security](https://github.com/openai/codex-security)

> OpenAI's Codex Security CLI and TypeScript SDK for finding, validating, and fixing security vulnerabilities. npm: https://www.npmjs.com/package/@openai/codex-security

- **Stars**: 13,032
- **Language**: TypeScript
- **Topics**: ai-security, application-security, cli, code-scanning, codex, codex-security, cybersecurity, devsecops, nodejs, npm, openai, sdk, security, typescript, vulnerability-scanning
- **License**: Apache-2.0

### 한줄 요약
`openai/codex-security`는 코드의 보안 취약점을 찾고, 검증하고, 패치까지 돕는 OpenAI 공식 CLI(`cs`)이자 TypeScript SDK(`@openai/codex-security`)입니다.

### 주요 기능
- 레포 전체, 지정 경로(`--path`), Git diff(`--diff origin/main`) 단위로 스캔합니다. Deep 모드는 Standard 스캔을 반복하고 결과를 중복 제거해서 반환합니다.
- 후보 취약점을 검증하고, 패치를 생성하고, 기존 수정이 제대로 됐는지 확인합니다.
- `SECURITY.md` 초안 작성과 threat model 저장·내보내기(`cs export`)를 지원합니다.
- 서드파티 스캐너 결과를 가져오고, Linear·Jira·GitHub 이슈 연동, SARIF/JSON/CSV 내보내기를 지원합니다.
- GitHub Actions, Docker 기반 bulk scan으로 CI와 여러 레포 자동화를 지원합니다.

### 사용 시나리오
- 개발자가 릴리스 전에 `cs scan .`으로 로컬 레포를 점검합니다.
- PR마다 `--diff`로 변경분만 스캔하는 DevSecOps 파이프라인을 구성합니다.
- 보안팀이 여러 레포를 bulk scan하고, 심각도 기준과 담당자 추천으로 트리아지합니다.
- Codex 세션에서 플러그인으로 "인증/인가 중심으로 스캔해줘"처럼 요청합니다.

### 기술 스택
- TypeScript(Node.js 22.13+, 24.x, 26.x)와 Python 3.10+ 조합이며, 라이선스는 Apache-2.0입니다.
- 모델 provider로 OpenAI, Amazon Bedrock, OpenRouter, Fireworks AI, Cheaper Inference를 지원합니다.
- 스캔 이력과 findings는 로컬 state 디렉터리(`CODEX_SECURITY_STATE_DIR`)에 저장합니다. 로컬 `serve` 대시보드는 제거됐습니다.

### 주목 이유
Star가 13,032개에 이를 정도로 빠르게 관심을 모으고 있습니다. AI 코딩 에이전트가 코드를 대량으로 생산하는 흐름에서, 취약점 탐지·검증·수정을 자동화하는 "AI 보안" 도구가 부상하고 있습니다. OpenAI가 직접 CLI, SDK, GitHub Action, 플러그인을 한 번에 공개한 점이 주목받는 배경입니다.

### 실용성 평가
설치가 `npm install --global @openai/codex-security`와 `cs login` 두 단계로 간단하고, CI용 Action 예제도 제공돼 바로 시도할 수 있습니다. 다만 아래 사항은 주의가 필요합니다.
- OpenAI 로그인이나 API 키(`OPENAI_API_KEY`)가 필요하고, 스캔 비용이 발생합니다. 예제 워크플로는 스캔당 약 $5 한도를 쓰며, 진행 중인 요청은 이 한도를 넘을 수 있습니다.
- 일부 사이버 보안 요청과 보호된 findings는 Trusted Access for Cyber 승인이 필요합니다.
- 리포트의 제외 범위와 커버리지 한계를 직접 확인해야 하고, 자동 패치는 사람이 리뷰해야 합니다.

---

## 4. [backnotprop/plannotator](https://github.com/backnotprop/plannotator)

> The workspace to stay in the loop and on top of agents - shape, decide, plan, annotate, review code, share with team, and send all feedback to agents with one click. 

- **Stars**: 10,379
- **Language**: TypeScript
- **Topics**: agents, claude-code, code-review, codex, obsidian, opencode, pi-mono, plan-mode, skills
- **License**: Apache-2.0

### 한줄 요약
Plannotator는 Claude Code, Codex, Gemini CLI, OpenCode, Pi 등 AI 코딩 에이전트의 계획·문서·diff를 브라우저에서 주석으로 검토하고, 피드백을 에이전트에 한 번에 돌려보내는 로컬 리뷰 도구입니다(Star 10,379, TypeScript, Apache-2.0).

### 주요 기능
- **계획/문서 주석**: 에이전트의 plan, spec, Markdown, HTML 아티팩트에 주석을 달고 승인 또는 거부합니다. 거부하면 구조화된 피드백이 에이전트로 전달됩니다.
- **코드 리뷰**: 로컬 변경분과 GitHub PR, GitLab MR을 diff 뷰어로 리뷰합니다. Git, GitButler, Jujutsu, Perforce를 지원합니다.
- **Plannotator Inbox**: 여러 에이전트가 남긴 질문, 파일, 리뷰 요청을 한 창에 모읍니다. 에이전트 세션을 붙잡아 두지 않고 답할 수 있습니다.
- **AI 내장**: Ask AI와 AI 리뷰 에이전트를 지원합니다.
- **연동**: Obsidian, Bear, Notion 저장과 VS Code 확장을 지원합니다. 터미널용으로 Herdr Annotate와 TUI도 있습니다.

### 사용 시나리오
에이전트가 plan mode에서 계획을 내면 브라우저가 자동으로 열려, 계획의 일부를 수정하거나 승인할 수 있습니다. 에이전트가 만든 변경분을 PR처럼 줄 단위로 리뷰해 수정을 요청하는 용도로도 쓸 수 있습니다. 여러 에이전트를 동시에 돌릴 때는 Inbox에서 결정 사항을 한꺼번에 처리하기에 좋습니다. 팀 공유는 암호화 링크 방식이며, 이 방식은 deprecated 예정이고 Workspaces로 옮겨 가는 중입니다.

### 기술 스택
TypeScript 기반 Bun 모노레포입니다. `bun build --compile`로 단일 바이너리를 만들고, 에이전트별 hook, plugin, MCP로 연동합니다. UI는 단일 HTML로 빌드되어 로컬 서버에서 제공됩니다. 공유 링크는 AES-256-GCM으로 암호화되며, 릴리스에는 SLSA provenance와 CycloneDX SBOM이 포함됩니다.

### 주목 이유
AI 에이전트가 늘고 자율성이 커지면서 사람이 중간에 개입하는 human-in-the-loop 검토 계층의 수요도 커졌습니다. 이번에 나온 Inbox 기능이 멀티 에이전트 작업의 병목인 결정·피드백 처리를 겨냥하고 있습니다. 10개 가까운 에이전트를 폭넓게 지원한다는 점도 주목받는 요인입니다.

### 실용성 평가
설치는 `curl` 한 줄이면 끝나고 에이전트 설정까지 자동으로 해 줍니다. 텔레메트리는 없지만, 화면을 로드할 때마다 GitHub에서 최신 릴리스를 확인하며 이를 끌 수 있는 설정은 없습니다. 원격 모드에서는 로그인 없이 `0.0.0.0`에 열리므로 포트 노출에 주의해야 합니다. 기능이 빠르게 늘고 있어 변동이 잦을 수 있고, 링크 공유는 deprecated 방향입니다. 개인과 소규모 팀이 바로 쓰기에는 충분히 성숙한 편입니다.

---

## 5. [tailscale/tailcat](https://github.com/tailscale/tailcat)

> like netcat, but over Tailscale's data plane, without Tailscale's control plane

- **Stars**: 9,368
- **Language**: Go
- **License**: BSD-3-Clause

### 한줄 요약
**tailcat**은 Tailscale 계정이나 control plane 없이 Tailscale의 데이터 플레인(magicsock, WireGuard, DERP)만 사용해, netcat처럼 두 머신을 암호화된 P2P 터널로 연결하는 Go 기반 CLI/라이브러리입니다.

### 주요 기능
- **netcat식 stdin/stdout 파이프**: 서버가 출력하는 짧은 `tc...` 주소를 클라이언트에 전달하면 연결됩니다.
- **포트 노출과 포워딩**: `serve`, `forward`, `browse`, `socks`, `exit-node`를 지원합니다.
- **SSH, 파일 전송, 명령 실행**: 공개키 인증 SSH, `no-auth-ssh`, SFTP 기반 `cp`/`ls`/`recv`, inetd 방식 `exec`를 제공합니다.
- **네트워크 진단**: iperf 유사 `perf`와 `ping --until-direct`를 제공합니다.
- **키 관리**: 임시 키가 기본값이고, `genkey`로 저장 키를 만들 수 있습니다. PSK로 post-quantum 보호를 지원하고, DNS TXT 레코드로 주소를 공개할 수도 있습니다.

### 사용 시나리오
- 포트 개방 없이 사설 서버에 SSH로 접속할 때
- NAT 뒤 장비의 adb, 웹, DB 포트를 임시로 공유할 때
- 계정 없이 파일을 주고받거나 두 호스트 간 처리량을 측정할 때
- Go 앱에 P2P 터널을 내장할 때
- 브라우저(WASM) 데모로 파일이나 텍스트를 보낼 때

### 기술 스택
Go 모듈이며 라이선스는 BSD-3-Clause입니다. 사용자 공간 WireGuard, magicsock(STUN·disco 홀펀칭), gVisor netstack, DERP 릴레이로 구성됩니다. 주소는 CBOR을 base64로 인코딩한 형태입니다. TUN 장치나 root 권한이 필요 없습니다. 배포는 deb/rpm, Homebrew, Scoop, Snap, Nix, AUR, conda-forge, 컨테이너 이미지로 가능합니다.

### 주목 이유
Tailscale이 2026년 8월 TailscaleUp 콘퍼런스에서 오픈소스로 공개했고, 현재 star는 **9,368개**입니다. 2023년 "derpcat"으로 시작한 프로젝트입니다. "Tailscale without Tailscale"이라는 콘셉트와 netcat, ngrok 대체 수요가 맞물려 관심을 끌고 있습니다.

### 실용성 평가
설치가 간단하고 기능이 풍부해 임시 연결 용도로는 바로 쓸 수 있습니다. 다만 README가 API, CLI, 와이어 포맷의 안정성을 보장하지 않는다고 밝히고 있습니다. 공개 DERP 릴레이는 속도 제한이 있고 SLA가 없으며, 언제든 접근이 취소될 수 있습니다. 안정적으로 쓰려면 자체 DERP를 운영해야 합니다. 주소가 곧 비밀 자격 증명이므로 특히 주의해야 합니다. `no-auth-ssh` 주소나 DNS TXT에 공개한 주소는 `--allow`나 `--ssh-authorized-keys` 없이 쓰면 위험합니다. 프로덕션보다는 개인 개발과 운영 보조 도구로 적합합니다.

---
