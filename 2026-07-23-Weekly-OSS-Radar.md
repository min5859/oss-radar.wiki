# Weekly OSS Radar - 2026-07-23

> Auto-generated on 2026-07-23 00:41 KST

---

## 1. [owainlewis/awesome-artificial-intelligence](https://github.com/owainlewis/awesome-artificial-intelligence)

> A curated list of Artificial Intelligence (AI) courses, books, video lectures and papers.

- **Stars**: 15,394
- **Language**: Python
- **Topics**: ai, artificial-intelligence, deep-learning, intelligent-machines, intelligent-systems, machine-intelligence, machine-learning, neural-network, reinforcement-learning, statistical-learning, unsupervised-learning
- **License**: MIT

### 한줄 요약
`awesome-artificial-intelligence`는 생성형 AI와 agentic systems를 배우고 실제 제품으로 구현하려는 개발자를 위한 선별형 AI 학습·구축 리소스 모음입니다.

### 주요 기능
- AI 기초, Deep Learning, NLP, Reinforcement Learning 관련 대표 도서·강의·논문 정리
- LLM 애플리케이션, RAG, tool use, agent 설계, evals, observability 자료 큐레이션
- Claude Code, Codex CLI, Gemini CLI, Aider, OpenHands 등 coding agent 도구 비교 학습에 유용한 링크 제공
- `CURATION.md` 기반으로 품질 기준을 두고 매주 자동 검토 후 human review를 거치는 유지보수 흐름
- OpenAI, Anthropic, Google, Microsoft, Hugging Face 등 주요 생태계의 실전 가이드 연결

### 사용 시나리오
AI 엔지니어링을 처음 체계화하려는 개발자가 학습 로드맵으로 쓰기 좋습니다. 예를 들어 Transformer, RAG, LoRA, RLHF, DPO 같은 핵심 개념을 논문으로 따라가고, 이후 OpenAI Cookbook, LangGraph, Pydantic AI, Langfuse, vLLM 등을 통해 실제 LLM 서비스 개발·평가·배포까지 확장할 수 있습니다. 팀 차원에서는 내부 AI 교육 커리큘럼이나 기술 스터디 자료 목록의 출발점으로 활용할 수 있습니다.

### 기술 스택
레포지토리 언어는 `Python`으로 표시되지만, 핵심 산출물은 코드 라이브러리라기보다 Markdown 기반 curated list입니다. 주제는 `ai`, `machine-learning`, `deep-learning`, `reinforcement-learning`, `neural-network`, `unsupervised-learning` 등으로 구성되어 있으며, 라이선스는 `MIT`입니다. 구조적으로는 학습 자료, 시스템 구축 자료, agentic software engineering 자료를 계층적으로 나눈 문서형 저장소입니다.

### 주목 이유
Stars `15,394`개 규모의 오래된 AI 큐레이션 레포가 최근 생성형 AI, agent framework, coding agent, evals, observability 중심으로 방향을 재정비한 점이 눈에 띕니다. 단순 “AI 링크 모음”이 아니라 개발자가 AI 시스템을 build and ship 하는 데 필요한 최신 실무 자료를 선별한다는 점에서, LLM 애플리케이션과 에이전트 개발 수요 증가와 맞물립니다.

### 실용성 평가
즉시 사용성은 높습니다. 설치 없이 README만으로 학습 경로를 잡을 수 있고, 각 항목이 3~5줄 설명보다 짧고 명확해 빠르게 탐색할 수 있습니다. 다만 실제 프레임워크 비교, 코드 예제, 벤치마크를 직접 제공하는 프로젝트는 아니므로 실행 가능한 샘플을 기대하면 부족합니다. 성숙도는 star 수와 MIT 라이선스, 주간 검토 정책을 고려할 때 양호하지만, “opinionated” 리스트인 만큼 특정 도구 선택에는 별도 검증이 필요합니다.

---

## 2. [theonedev/onedev](https://github.com/theonedev/onedev)

> The Unified and Autonomous Development Platform

- **Stars**: 15,109
- **Language**: Java
- **Topics**: ai, ci-cd, devops, git, kanban, packages, self-hosted, workspaces
- **License**: MIT

### 한줄 요약
OneDev는 Git 저장소, 코드 리뷰, 이슈, Kanban, CI/CD, 패키지 레지스트리, AI 개발 에이전트 워크플로를 한곳에 통합한 self-hosted DevOps 플랫폼입니다.

### 주요 기능
- 커밋 단위의 언어 인식 코드 검색, 심볼 탐색, 정규식 기반 빠른 검색
- 코드·diff 어디서나 토론, 변경 제안, coverage와 CI/CD 문제 주석 표시
- GUI 기반 CI/CD as code, Kubernetes·agent 기반 대규모 executor, 웹 터미널 디버깅
- 이슈 워크플로, 자동 Kanban, service desk, time tracking, dashboard 제공
- Built-in AI, Workspaces, TOD CLI/skills로 AI agent가 이슈 구현, PR 리뷰, CI 실패 수정 지원

### 사용 시나리오
GitHub Enterprise, GitLab, Jira, Jenkins, package registry를 별도로 운영하기 부담스러운 팀이 단일 self-hosted 플랫폼으로 개발 흐름을 통합할 때 적합합니다. 특히 내부망·보안 요구가 있는 조직, 소규모 서버로 DevOps 스택을 운영하려는 스타트업, AI coding agent를 브라우저 기반 dev container와 연결해 issue-to-PR 자동화를 실험하려는 팀에 유용합니다.

### 기술 스택
주 언어는 Java이며 MIT 라이선스입니다. Git hosting, issue tracker, CI/CD executor, package registry, dashboard, AI assistant, workspace를 단일 서버 제품으로 묶은 구조입니다. README 기준 1 core 2GB 메모리 장비에서도 중간 규모 프로젝트를 운영할 수 있다고 설명하며, 5년 이상 실사용으로 안정성을 강조합니다.

### 주목 이유
theonedev/onedev는 Stars 15,109개를 보유한 성숙한 프로젝트이며, 토픽도 ai, ci-cd, devops, git, kanban, packages, self-hosted, workspaces로 최근 개발 플랫폼 트렌드와 맞닿아 있습니다. 특히 “AI Teammates”, Claude Code, Codex, OpenCode 같은 terminal agent를 서버 workspace에서 실행하는 방향은 AI-native DevOps 수요와 잘 맞습니다.

### 실용성 평가
즉시 도입 가능한 완성형 플랫폼에 가깝고, 코드 관리부터 배포 자동화까지 범위가 넓습니다. 다만 GitHub/GitLab 생태계와 달리 플러그인·외부 연동 규모는 사전 검증이 필요합니다. 조직 전체 개발 흐름을 옮기는 도구인 만큼, 먼저 작은 프로젝트에서 CI/CD, 권한 규칙, 백업, HA 구성을 검증하는 방식이 현실적입니다.

---

## 3. [Flow-Launcher/Flow.Launcher](https://github.com/Flow-Launcher/Flow.Launcher)

> :mag: Quick file search & app launcher for Windows with community-made plugins

- **Stars**: 15,229
- **Language**: C#
- **Topics**: alfred, application-launcher, desktop, finder, flow-launcher, hacktoberfest, keyboard-launcher, launcher, launchy, listary, plugins, portable, productivity, productivity-tools, raycast, search, spotlight, windows, wox
- **License**: MIT

### 한줄 요약
Flow Launcher는 Windows에서 앱, 파일, 북마크, 웹 검색, 시스템 명령을 빠르게 실행할 수 있는 C# 기반 오픈소스 런처입니다.

### 주요 기능
- 앱, 파일, 파일 내용 검색을 지원하며 Everything 및 Windows Index와 연동
- 브라우저 북마크, URL, 웹 검색, YouTube·Twitter 등 다양한 검색 대상 지원
- shutdown, lock, settings 같은 Windows 시스템 명령 실행
- 계산기, Shell/PowerShell 명령 실행, 관리자 권한 실행 지원
- Plugin Store와 커뮤니티 플러그인을 통한 기능 확장

### 사용 시나리오
Windows에서 키보드 중심으로 작업하는 개발자나 파워유저에게 적합합니다. 기본 단축키인 `Alt+Space`로 검색창을 열고 앱 실행, 파일 탐색, 폴더 이동, 웹 검색, 계산, 시스템 설정 접근을 한곳에서 처리할 수 있습니다. Open/Save As 대화상자에서 파일 경로로 바로 이동하는 Dialog Jump, 파일을 Explorer나 Discord로 끌어놓는 Drag & Drop 기능도 반복 작업을 줄이는 데 유용합니다.

### 기술 스택
주요 언어는 C#이며, Windows 데스크톱 앱으로 개발되었습니다. README 기준 target framework는 `.NET 9`이고, 개발 환경은 Visual Studio 2022 v17.12+ 및 .NET 9 SDK를 요구합니다. UI 라이브러리는 `iNKORE.UI.WPF.Modern`을 사용합니다. 플러그인은 .NET, F#, Python, Node.js, JavaScript 등으로 만들 수 있어 확장성이 높습니다.

### 주목 이유
Flow Launcher는 15,229 stars를 보유한 성숙한 Windows 생산성 도구입니다. macOS의 Alfred, Raycast, Spotlight와 유사한 경험을 Windows에 제공한다는 점에서 꾸준히 수요가 있습니다. `application-launcher`, `productivity-tools`, `plugins`, `windows`, `spotlight` 같은 토픽과 맞물려, AI 도구와 개발 생산성 도구가 늘어나는 흐름 속에서 “모든 작업의 진입점” 역할을 하는 런처의 가치가 다시 커지고 있습니다.

### 실용성 평가
즉시 사용 가능성이 높습니다. Windows 10+ Installer, Portable Version, `winget`, `scoop`, `choco` 설치를 모두 지원하고, MIT 라이선스라 개인·상업 환경 모두 부담이 적습니다. 다만 Windows 전용 도구이며, 최초 설치 시 코드 서명 문제로 Windows 보안 경고가 표시될 수 있습니다. 플러그인 생태계가 강점인 만큼, 플러그인 품질과 보안은 사용자가 선별해야 합니다.

---

## 4. [xcanwin/KeepChatGPT](https://github.com/xcanwin/KeepChatGPT)

> 这是一款提高ChatGPT的数据安全能力和效率的插件。并且免费共享大量创新功能，如：自动刷新、保持活跃、数据安全、取消审计、克隆对话、言无不尽、净化页面、展示大屏、拦截跟踪、日新月异、明察秋毫等。让我们的AI体验无比安全、顺畅、丝滑、高效、简洁。

- **Stars**: 14,899
- **Language**: JavaScript
- **Topics**: ai, chatgpt, datasecurity, openai, userscript
- **License**: GPL-2.0

### 한줄 요약
KeepChatGPT는 ChatGPT 웹 사용 중 발생하는 오류, 중단, 추적, 민감정보 노출 문제를 줄이고 생산성 기능을 추가하는 JavaScript 기반 UserScript 플러그인입니다.

### 주요 기능
- 자동 새로고침·Keep Alive로 `NetworkError`, `Something went wrong`, `Conversation not found` 같은 오류 빈도 완화
- `데이터 안전` 기능으로 입력·붙여넣기 단계에서 이름, ID, 이메일, 도메인 등 민감정보를 정규식 기반으로 자동 탈민감 처리
- `클론 대화`, `言无不尽` 기능으로 기존 프롬프트 재편집과 긴 응답 이어받기 과정을 단축
- `净化页面`, `展示大屏`, `明察秋毫`, `日新月异`로 ChatGPT UI를 정리하고 대화 가독성·사이드바 탐색성을 개선
- `拦截跟踪`으로 ChatGPT 페이지의 추적·분석성 네트워크 요청 일부를 차단

### 사용 시나리오
ChatGPT를 장시간 업무용으로 사용하는 개발자, 기획자, 연구자가 잦은 세션 오류나 응답 중단 때문에 작업 흐름이 끊길 때 유용합니다. 특히 회사명, 계정명, 이메일, 내부 URL 같은 민감정보를 프롬프트에 실수로 포함할 가능성이 있는 환경에서 사전 필터링 도구로 활용할 수 있습니다. Tampermonkey 기반이라 데스크톱뿐 아니라 Firefox 기반 HarmonyOS/Android, Safari+Stay 조합의 iOS에서도 사용할 수 있습니다.

### 기술 스택
주 언어는 JavaScript이며, README 기준 JavaScript `>= ES13`, 개발 환경에는 Python `>= 3.11` 표기가 있습니다. 배포 형태는 `KeepChatGPT.user.js` 단일 UserScript이고, 개발 모드는 `npm install`, `npm run dev` 후 `127.0.0.1:8888`에서 스크립트를 로드하는 구조입니다. 라이선스는 `GPL-2.0`입니다.

### 주목 이유
이 레포는 `ai`, `chatgpt`, `datasecurity`, `openai`, `userscript` 토픽을 가진 ChatGPT 보조 도구이며 GitHub Stars가 `14,899`개로 높습니다. 생성형 AI 사용이 일상화되면서 “더 안정적인 웹 사용”, “개인정보·업무정보 보호”, “반복 조작 자동화” 수요가 커진 흐름과 맞닿아 있습니다. README는 추적 요청이 새로고침당 `50~100`개 발생하고 그중 `15~65`개가 추적·분석성이라고 주장하며, 이런 문제의식이 관심을 끈 것으로 보입니다.

### 실용성 평가
설치 경로가 GitHub raw UserScript로 단순해 즉시 사용은 쉽습니다. 다만 ChatGPT 웹 UI와 네트워크 동작에 강하게 의존하므로 OpenAI의 프론트엔드 변경에 따라 깨질 수 있습니다. 또한 `取消审计`처럼 정책 회피로 해석될 수 있는 기능은 계정 위험과 서비스 약관 측면에서 주의가 필요합니다. 실무에서는 UI 개선·민감정보 탈민감·오류 완화 기능 중심으로 제한적으로 쓰는 편이 현실적입니다.

---

## 5. [YishenTu/claudian](https://github.com/YishenTu/claudian)

> An Obsidian plugin that embeds Claude Code/Codex as an AI collaborator in your vault

- **Stars**: 14,253
- **Language**: TypeScript
- **Topics**: claude-code, codex, ide, obsidian, obsidian-plugin, productivity
- **License**: MIT

### 한줄 요약
Claudian은 Obsidian vault 안에서 Claude Code, Codex, Grok, Opencode, Pi 같은 AI 코딩 에이전트를 직접 실행해 노트 파일을 읽고, 쓰고, 수정하게 해주는 TypeScript 기반 Obsidian 플러그인입니다.

### 주요 기능
- 사이드바 채팅으로 AI 에이전트와 대화하며 vault 전체 파일 검색·편집·생성 가능
- 선택한 텍스트를 hotkey로 바로 수정하는 Inline Edit와 word-level diff preview 제공
- `/` Slash Commands, `$` Skills, `@mention`으로 파일·subagent·MCP server·외부 디렉터리 참조 지원
- `Shift+Tab` Plan Mode로 구현 전 탐색·설계·승인 흐름 제공
- 여러 chat tab, conversation history, fork, resume, compact 등 장기 작업 흐름 지원

### 사용 시나리오
개발 노트, 연구 메모, 지식 베이스를 Obsidian에서 관리하는 사용자가 vault를 그대로 AI 작업 공간으로 쓰고 싶을 때 유용합니다. 예를 들어 문서 리팩터링, 코드 스니펫 정리, 프로젝트 README 초안 작성, 여러 노트에 흩어진 요구사항 검색, MCP server와 연동한 외부 도구 호출 등을 Obsidian을 떠나지 않고 처리할 수 있습니다.

### 기술 스택
주요 언어는 TypeScript이며, Obsidian v1.7.2 이상에서 동작하는 데스크톱 전용 플러그인입니다. 아키텍처는 `core`의 provider-neutral runtime과 `providers/claude`, `providers/codex`, `providers/grok`, `providers/opencode`, `providers/pi` 어댑터로 분리되어 있습니다. Claude는 Claude Code CLI, Codex는 Codex CLI, Grok은 Grok Build, Pi는 RPC adaptor를 사용하며 MCP는 stdio, SSE, HTTP 연결을 지원합니다. i18n은 10개 locale을 포함합니다.

### 주목 이유
Stars 14,253개를 기록한 점이 가장 눈에 띕니다. Obsidian은 개인 지식 관리 도구로 강력한 생태계를 갖고 있고, Claude Code와 Codex 같은 에이전트형 CLI가 개발자 워크플로에 빠르게 확산되는 흐름과 잘 맞습니다. Claudian은 단순 챗봇 플러그인이 아니라 vault를 실제 working directory로 취급해 파일 read/write, bash, multi-step workflow를 연결한다는 점에서 “AI IDE를 노트 앱 안으로 가져오는” 트렌드를 보여줍니다.

### 실용성 평가
Community Plugins에서 설치할 수 있고 GitHub Release의 `main.js`, `manifest.json`, `styles.css` 수동 설치도 지원해 진입 장벽은 낮습니다. MIT 라이선스라 개인·상업적 활용 모두 부담이 적습니다. 다만 Claude CLI 경로, Node.js PATH, provider별 인증 환경변수 설정이 필요할 수 있고, Codex·Grok·Opencode·Pi 지원은 “live but still need more testing”으로 명시되어 있어 팀 업무에 바로 도입할 때는 provider별 안정성을 먼저 검증하는 편이 좋습니다.

---
