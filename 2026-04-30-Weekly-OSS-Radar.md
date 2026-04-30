# Weekly OSS Radar - 2026-04-30

> Auto-generated on 2026-04-30 14:43 KST

---

## 1. [openclaw/openclaw](https://github.com/openclaw/openclaw)

> Your own personal AI assistant. Any OS. Any Platform. The lobster way. 🦞 

- **Stars**: 366,478
- **Language**: TypeScript
- **Topics**: ai, assistant, crustacean, molty, openclaw, own-your-data, personal
- **License**: MIT

### 한줄 요약
OpenClaw는 WhatsApp, Telegram, Discord 등 20개 이상의 메시징 채널에서 동작하는, 자신의 기기에서 직접 실행하는 오픈소스 개인용 AI 어시스턴트이다.

---

### 주요 기능

- **멀티채널 인박스**: WhatsApp, Telegram, Slack, Discord, Signal, iMessage, LINE, WeChat, QQ 등 22개 이상의 채널을 단일 Gateway로 통합 관리
- **로컬 퍼스트 Gateway**: 세션, 채널, 도구, 이벤트를 단일 제어 평면에서 운영 — 클라우드 의존 없이 항상 실행 상태 유지
- **음성 인터페이스**: macOS/iOS에서 Voice Wake(웨이크워드) 지원, Android에서 지속적 음성 모드 지원(ElevenLabs 또는 시스템 TTS)
- **멀티에이전트 라우팅**: 인바운드 채널·계정별로 격리된 에이전트(워크스페이스)에 라우팅 가능, Docker/SSH 샌드박스 지원
- **Live Canvas + 자동화**: 에이전트 주도형 시각적 워크스페이스(A2UI)와 cron 기반 자동화, Webhook, Gmail Pub/Sub 연동

---

### 사용 시나리오

- **개인 비서**: 평소 쓰는 Telegram이나 iMessage에서 AI에게 질문하고, 일정 관리·검색·코드 실행 등을 처리
- **홈 자동화**: launchd/systemd 데몬으로 상시 실행, cron 기반 정기 작업(이메일 요약, 리포트 생성 등) 자동화
- **팀/그룹 봇**: Slack·Discord 그룹에서 DM 페어링 보안 정책을 적용한 채 팀 전용 AI 봇으로 운용
- **개발자 도구**: `openclaw agent --message "Ship checklist" --thinking high` 형태로 CLI에서 AI 에이전트를 직접 호출하여 개발 워크플로에 통합

---

### 기술 스택

- **언어**: TypeScript (Node.js 22.14+ / 24 권장, tsx로 직접 실행 가능)
- **패키지 매니저**: npm, pnpm, bun 모두 지원 (빌드는 pnpm 권장)
- **아키텍처**: Gateway(제어 평면) + 채널 어댑터 + 노드(iOS/Android 동반 앱) 3계층 구조, WebSocket 기반 RPC 프로토콜
- **AI 모델**: OpenAI, 기타 다수 프로바이더 지원 (플래그십 모델 권장)
- **스폰서**: OpenAI, GitHub, NVIDIA, Vercel, Convex 등 주요 기업 후원
- **라이선스**: MIT

---

### 주목 이유

Star 수 **366,478개**는 GitHub 전체 역대 최상위권에 해당하는 수준으로, 2025~2026년 "AI 에이전트의 개인화·로컬화" 트렌드를 정확히 겨냥한 프로젝트다. ChatGPT·Claude 등 클라우드 AI 서비스의 프라이버시 우려가 커지면서 "own-your-data" 키워드가 강하게 공명하고 있으며, 메시징 앱을 그대로 AI 인터페이스로 전환한다는 접근이 기술 장벽을 낮춰 광범위한 사용자층에 어필하고 있다. ClawHub(스킬 레지스트리)라는 생태계 구축도 장기 성장 동력이다.

---

### 실용성 평가

- **즉시 사용 가능성**: `npm install -g openclaw@latest && openclaw onboard --install-daemon` 한 줄로 시작 가능, 온보딩 마법사가 단계별 안내 제공
- **성숙도**: stable/beta/dev 세 채널을 운영하며, OpenAI·GitHub·NVIDIA 등이 스폰서로 참여한 만큼 지속성은 높음. 커뮤니티 기여자 수도 200명 이상
- **주의점**: 실제 메시징 서비스(WhatsApp 등)의 비공식 연동은 서비스 약관 이슈가 있을 수 있음. 그룹·공개 채널에 노출 시 반드시 샌드박스 모드(`sandbox.mode: "non-main"`)와 DM 페어링 정책을 설정해야 하며, `openclaw doctor` 명령으로 보안 설정 점검이 권장됨. Windows는 WSL2를 통해서만 지원

---

## 2. [n8n-io/n8n](https://github.com/n8n-io/n8n)

> Fair-code workflow automation platform with native AI capabilities. Combine visual building with custom code, self-host or cloud, 400+ integrations.

- **Stars**: 186,167
- **Language**: TypeScript
- **Topics**: ai, apis, automation, cli, data-flow, development, integration-framework, integrations, ipaas, low-code, low-code-platform, mcp, mcp-client, mcp-server, n8n, no-code, self-hosted, typescript, workflow, workflow-automation
- **License**: NOASSERTION

### 한줄 요약
n8n은 400개 이상의 통합과 네이티브 AI 기능을 갖춘 기술 팀 전용 워크플로우 자동화 플랫폼으로, 비주얼 빌더와 커스텀 코드를 자유롭게 조합할 수 있다.

---

### 주요 기능
- **코드 + 노코드 하이브리드**: 비주얼 인터페이스와 JavaScript/Python 코드, npm 패키지를 자유롭게 혼용 가능
- **AI 네이티브 워크플로우**: LangChain 기반 AI 에이전트 워크플로우를 자체 데이터·모델과 결합해 구성
- **MCP 클라이언트/서버 지원**: Model Context Protocol을 클라이언트와 서버 양방향으로 지원, AI 도구 생태계와 긴밀히 연동
- **400+ 통합 + 900+ 템플릿**: Slack, Google Sheets, GitHub, OpenAI 등 광범위한 서비스 연결 및 즉시 사용 가능한 워크플로우 템플릿 제공
- **완전한 셀프호스팅**: Docker 또는 npm 한 줄 실행으로 자체 서버에 배포, 데이터 주권 완전 보장

---

### 사용 시나리오
- **AI 파이프라인 구축**: LLM 호출 → 결과 가공 → Notion/Slack 전송을 코드 없이 시각적으로 연결
- **개발 운영 자동화**: GitHub PR 이벤트 감지 → 슬랙 알림 → Jira 티켓 생성 자동화
- **데이터 ETL 처리**: 여러 SaaS의 데이터를 주기적으로 수집해 데이터베이스에 적재
- **고객 지원 자동화**: 인바운드 이메일 분류 → 담당자 배정 → 자동 응답 워크플로우

---

### 기술 스택
- **언어**: TypeScript (풀스택)
- **런타임**: Node.js
- **아키텍처**: 노드 기반 DAG(방향성 비순환 그래프) 워크플로우 엔진, 이벤트 드리븐
- **배포**: Docker, npx, 클라우드(n8n.cloud) 지원
- **라이선스**: Fair-code (Sustainable Use License) — 소스 공개이나 상업적 재판매 제한

---

### 주목 이유
**186,167 stars**로 GitHub 전체 상위권에 위치한 프로젝트로, 2025~2026년 AI 에이전트 열풍과 맞물려 재조명받고 있다. 특히 **MCP(Model Context Protocol) 클라이언트·서버 지원**을 토픽에 명시한 점이 눈에 띄는데, Claude·GPT 등 LLM 생태계와의 직접 연동 허브로 포지셔닝하는 전략이 트렌드와 정확히 맞아떨어진다. Zapier·Make 대비 "코드를 쓸 수 있는 개발자"를 명확한 타깃으로 삼아 차별화에 성공했다.

---

### 실용성 평가
**즉시 사용 가능** 수준. `npx n8n` 한 줄로 로컬 실행이 가능하고, 프로덕션용 Docker 배포 가이드도 잘 정비되어 있다. 버전은 활발히 업데이트 중이며 커뮤니티 포럼도 대규모로 운영된다.

**주의점**: Fair-code 라이선스는 오픈소스 OSI 인증이 아니므로, n8n 기반 SaaS 재판매는 별도 엔터프라이즈 라이선스 계약이 필요하다. 자체 AI 파이프라인·내부 도구 용도로는 제약 없이 사용할 수 있다. 노드 수가 많아질수록 워크플로우 관리 복잡도가 올라가므로 팀 수준의 네이밍 컨벤션과 버전 관리가 필요하다.

---

## 3. [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)

> AutoGPT is the vision of accessible AI for everyone, to use and to build on. Our mission is to provide the tools, so that you can focus on what matters.

- **Stars**: 183,892
- **Language**: Python
- **Topics**: agentic-ai, agents, ai, artificial-intelligence, autonomous-agents, claude, gpt, llama-api, llm, openai, python
- **License**: NOASSERTION

### 한줄 요약
AI 에이전트를 직접 설계·배포·운영할 수 있는 오픈소스 자율 에이전트 플랫폼으로, GPT/Claude/LLaMA 등 다양한 LLM을 연결해 복잡한 워크플로우를 자동화한다.

---

### 주요 기능
- **Agent Builder**: 블록 연결 방식의 로우코드 인터페이스로 커스텀 에이전트 설계 가능
- **멀티 LLM 지원**: OpenAI GPT, Anthropic Claude, Meta LLaMA API 등 주요 모델을 모두 연결
- **지속 실행(Continuous Agents)**: 외부 트리거(예: Reddit 업데이트, YouTube 신규 영상)에 반응해 에이전트가 상시 동작
- **Marketplace**: 사전 구성된 에이전트 라이브러리를 즉시 선택해 실행 가능
- **모니터링 & 벤치마크**: 에이전트 성능 측정 도구(`agbenchmark`)와 실시간 대시보드 내장

---

### 사용 시나리오
- **콘텐츠 자동화**: Reddit 트렌딩 토픽 감지 → 쇼트폼 영상 자동 생성 파이프라인 구축
- **소셜 미디어 운영**: YouTube 신규 영상 자동 전사 → 핵심 인용구 추출 → SNS 게시 자동화
- **기업 내부 워크플로우**: 반복적인 데이터 수집·정리·보고 작업을 에이전트로 위임
- **AI 에이전트 개발**: Forge 툴킷을 활용해 자체 에이전트 프레임워크를 빠르게 프로토타입

---

### 기술 스택
- **언어**: Python (메인), Node.js (프론트엔드)
- **인프라**: Docker + Docker Compose 기반 컨테이너 오케스트레이션
- **LLM 연동**: OpenAI API, Anthropic Claude, LLaMA API 등 다중 공급자 지원
- **아키텍처**: 프론트엔드(React) ↔ AutoGPT Server ↔ 에이전트 런타임의 3계층 구조, [Agent Protocol](https://agentprotocol.ai/) 표준 채택으로 외부 에이전트와의 호환성 확보
- **라이선스**: `autogpt_platform` 폴더는 Polyform Shield, 나머지(Forge, agbenchmark, Classic) 는 MIT

---

### 주목 이유
2023년 초 "자율 AI 에이전트"라는 개념을 대중화시키며 GitHub 역사상 가장 빠른 속도로 스타를 모은 프로젝트 중 하나로(현재 **183,892 stars**), 이후 단순 스크립트에서 본격 플랫폼으로 진화했다. 2025~2026년 들어 agentic AI 붐이 재점화되면서 클라우드 호스팅 베타 출시 예고, LLaMA API 토픽 추가 등으로 다시 커뮤니티의 관심을 집중시키고 있다. AI 에이전트 프레임워크 경쟁(LangChain, CrewAI 등)에서 브랜드 인지도와 커뮤니티 규모 면에서 여전히 독보적이다.

---

### 실용성 평가
- **성숙도**: Classic 버전은 MIT로 안정적이나 신규 Platform(`autogpt_platform`)은 **클로즈드 베타** 단계로 공개 배포 전
- **즉시 사용 가능 여부**: 셀프호스팅은 원라인 스크립트(`curl ... | bash`)로 빠르게 시작 가능하나, CPU 4코어·RAM 16GB 이상의 사양 요구
- **주의점**: Polyform Shield 라이선스가 적용된 플랫폼 코드는 상업적 SaaS 재판매가 제한됨; 클라우드 호스팅 버전은 아직 대기자 명단 등록 필요
- **커뮤니티**: Discord 회원 수 수십만 명 수준, 활발한 기여자 생태계 보유로 장기 유지보수 리스크는 낮음

---

## 4. [ohmyzsh/ohmyzsh](https://github.com/ohmyzsh/ohmyzsh)

> 🙃   A delightful community-driven (with 2,400+ contributors) framework for managing your zsh configuration. Includes 300+ optional plugins (rails, git, macOS, hub, docker, homebrew, node, php, python, etc), 140+ themes to spice up your morning, and an auto-update tool that makes it easy to keep up with the latest updates from the community.

- **Stars**: 186,612
- **Language**: Shell
- **Topics**: cli, cli-app, oh-my-zsh, oh-my-zsh-plugin, oh-my-zsh-theme, ohmyzsh, plugin-framework, plugins, productivity, shell, terminal, theme, themes, zsh, zsh-configuration
- **License**: MIT

### 한줄 요약
zsh 셸 환경을 300개 이상의 플러그인과 140개 이상의 테마로 손쉽게 꾸밀 수 있는 커뮤니티 기반 설정 관리 프레임워크.

---

### 주요 기능
- **플러그인 생태계**: git, docker, node, python, rails, macOS 등 300개 이상의 내장 플러그인으로 명령어 자동완성 및 alias 즉시 활용
- **테마 시스템**: 140개 이상의 번들 테마(agnoster, robbyrussell 등) 및 외부 테마 지원, `random` 모드로 매 실행마다 랜덤 테마 적용 가능
- **자동 업데이트**: 기본 2주 주기로 업데이트 알림, `zstyle`로 자동/수동/비활성화 모드 선택 가능
- **비동기 git 프롬프트**: 2024년 4월 추가된 실험적 기능으로 git 상태 렌더링 성능 개선
- **커스텀 확장**: `custom/` 디렉터리에 `.zsh` 파일 추가만으로 개인 플러그인·테마 오버라이드 가능

---

### 사용 시나리오
- 개발자가 새 맥북이나 리눅스 서버를 셋업할 때 `curl` 한 줄로 생산성 높은 터미널 환경을 즉시 구성
- git 플러그인의 alias(`gco`, `gst`, `glog` 등)로 반복적인 git 명령어 타이핑 시간 단축
- Docker·Kubernetes 플러그인을 활성화해 컨테이너 관련 명령어 자동완성 확보
- 팀 dotfiles 저장소에 통합하여 신규 팀원 온보딩 표준화

---

### 기술 스택
- **언어**: Shell (zsh 전용, zsh v4.3.9+ 지원, v5.0.8+ 권장)
- **의존성**: curl 또는 wget, git v2.4.11+
- **지원 환경**: macOS, Linux, Android, FreeBSD, Windows(WSL2)
- **아키텍처**: `~/.oh-my-zsh`에 설치되는 단일 디렉터리 구조, `~/.zshrc`의 `plugins=()` 배열로 활성화 플러그인 선언, `zstyle` 기반 설정 시스템으로 세밀한 동작 제어

---

### 주목 이유
GitHub Stars **186,612개**로 Shell 카테고리 사실상 1위 프로젝트이며, 2,400명 이상의 기여자가 참여하는 거대한 커뮤니티를 보유한다. AI 코딩 도구(Claude Code, GitHub Copilot 등)의 보급으로 터미널을 주요 작업 공간으로 삼는 개발자가 늘면서 터미널 생산성 도구 전반에 대한 관심이 다시 높아지고 있다. 특히 비동기 git 프롬프트처럼 성능 개선 작업이 지속되고 있어 오래된 프로젝트임에도 현재진행형 유지보수가 이뤄지고 있다는 점이 재조명되고 있다.

---

### 실용성 평가
**즉시 사용 가능**한 성숙한 프로젝트다. MIT 라이선스로 상업적 활용에도 제약이 없다. 설치는 curl 한 줄로 완료되며, 기존 `.zshrc`는 `.zshrc.pre-oh-my-zsh`로 자동 백업된다.

주의점으로는 플러그인을 과도하게 활성화하면 셸 시작 속도가 눈에 띄게 느려질 수 있으며, 이 경우 `zinit`이나 `zsh4humans` 같은 성능 중심 대안을 검토할 필요가 있다. 비동기 git 프롬프트는 아직 실험적 기능이므로 일부 환경에서 오작동 가능성이 있다. 테마 렌더링에 Powerline Font 또는 Nerd Font가 필요한 경우가 많아 처음 설정 시 별도 폰트 설치가 요구될 수 있다.

---

## 5. [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code)

> The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.

- **Stars**: 170,387
- **Language**: JavaScript
- **Topics**: ai-agents, anthropic, claude, claude-code, developer-tools, llm, mcp, productivity
- **License**: MIT

### 한줄 요약
Claude Code, Codex, Cursor 등 AI 에이전트 하네스의 성능을 극대화하는 종합 최적화 시스템으로, Anthropic 해커톤 우승작이다.

---

### 주요 기능
- **48개 전문 에이전트**: planner, architect, code-reviewer, security-reviewer 등 언어별·역할별 세분화된 서브에이전트 위임 구조
- **182개 Skills**: TDD 워크플로우, 보안 검토, 지속적 학습(instinct 기반), 멀티 플랫폼 패턴 등 도메인별 워크플로우 정의
- **AgentShield 보안 스캐너**: 1,282개 테스트, 102개 정적 분석 룰로 CLAUDE.md, MCP 설정, hooks, 에이전트 정의를 취약점 탐지
- **지속적 학습 v2**: 세션에서 패턴을 자동 추출하여 instinct로 저장하고 신뢰도 점수 기반으로 skill로 진화
- **크로스 하네스 지원**: Claude Code, Codex, Cursor, OpenCode, Gemini에 걸쳐 동일 설정으로 동작하며 12개 언어 생태계 커버

---

### 사용 시나리오
- Claude Code를 매일 사용하는 개발자가 `/ecc:plan`, `/code-review`, `/build-fix` 등으로 반복 작업을 표준화할 때
- AI 에이전트 설정 파일(CLAUDE.md, hooks, MCP configs)의 보안 취약점을 CI 파이프라인에서 자동으로 검사할 때 (`npx ecc-agentshield scan`)
- 팀 단위로 Git 히스토리를 분석해 프로젝트 고유의 코딩 패턴을 skill로 추출·공유할 때
- `/multi-plan`, `/multi-execute`로 복잡한 멀티 에이전트 워크플로우를 PM2 기반으로 오케스트레이션할 때

---

### 기술 스택
- **언어**: JavaScript/TypeScript(메인), Shell, Python, Go, Java, Perl, Rust
- **런타임**: Node.js(크로스 플랫폼 hooks/scripts), Tkinter(대시보드 GUI), SQLite(상태 저장소)
- **패키징**: npm(`ecc-universal`, `ecc-agentshield`), Claude Code Plugin 시스템, GitHub App
- **아키텍처**: Plugin manifest 기반 선택적 설치, hooks.json 트리거 자동화, 언어별 rules 디렉토리 분리, ECC 2.0 alpha에서 Rust 컨트롤 플레인(`ecc2/`) 프로토타입 진행 중

---

### 주목 이유
Star 수 **170,387개**(README 자체는 140K+ 표기)로 AI 에이전트 도구 중 이례적인 성장세다. 2025년 초 Claude Code가 급격히 확산되면서 "어떻게 Claude Code를 더 잘 쓸 것인가"라는 실무적 수요가 폭발했고, Anthropic 공식 해커톤 우승 이력이 신뢰도를 높였다. 2026년 4월 v2.0.0-rc.1에서 Dashboard GUI와 Rust 기반 ECC 2.0 알파를 공개하며 단순 설정 모음에서 에이전트 런타임 플랫폼으로의 전환을 선언한 것이 재주목 계기다.

---

### 실용성 평가
**즉시 활용 가능하나 설치 복잡도 주의.** Plugin 경로와 수동 설치를 혼용하면 중복 동작이 발생하는 것이 가장 흔한 함정이며, 공식 문서도 이를 명시적으로 경고한다. `rules/` 폴더는 플러그인으로 자동 배포되지 않아 수동 복사가 필수다. Claude Code CLI **v2.1.0 이상** 필수. `multi-*` 명령은 별도 `ccg-workflow` 런타임 설치가 필요하다. 997~1,282개의 내부 테스트를 통과한 성숙한 프로젝트이므로 핵심 skill/agent 레이어의 안정성은 높다. 처음 도입 시 plugin 경로 단독 사용 + `rules/common` + 사용 언어 팩 하나만 복사하는 최소 설정으로 시작하는 것을 권장한다.

---
