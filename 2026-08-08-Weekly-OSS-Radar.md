# Weekly OSS Radar - 2026-08-08

> Auto-generated on 2026-08-08 05:03 KST

---

## 1. [jdx/mise](https://github.com/jdx/mise)

> dev tools, env vars, task runner

- **Stars**: 32,034
- **Language**: Rust
- **License**: MIT

### 한줄 요약
`mise`는 개발 도구 버전, 환경 변수, 빌드·테스트·배포 작업을 하나의 `mise.toml`로 통합 관리하는 Rust 기반 개발 환경 CLI입니다.

### 주요 기능
- Node.js, Python, Go, Terraform, CMake 등 수백 가지 도구의 설치와 버전 전환
- 프로젝트 디렉터리별 환경 변수 및 `.env` 파일 자동 로드
- 빌드, 테스트, lint, 배포 작업을 선언하고 의존 관계에 따라 실행
- 로컬 shell, 새 checkout, CI 환경에서 동일한 개발 설정 재현
- shim 없이 실제 실행 파일 경로를 사용하며 특정 버전을 `mise exec`로 즉시 실행

### 사용 시나리오
여러 프로젝트에서 서로 다른 Node.js·Python 버전을 사용하거나, 신규 팀원이 복잡한 개발 환경을 빠르게 구성해야 할 때 유용합니다. 예를 들어 Terraform과 AWS CLI 버전, `AWS_REGION` 같은 환경 변수, 검증·계획·배포 절차를 한 파일에 정의한 뒤 `mise install`과 `mise run deploy`만으로 동일한 작업 흐름을 재현할 수 있습니다. 로컬과 CI의 도구 버전 차이로 발생하는 오류를 줄이는 데도 적합합니다.

### 기술 스택
핵심 구현 언어는 Rust이며 MIT 라이선스로 배포됩니다. 설정에는 TOML 형식의 `mise.toml`을 사용하고 Bash, Zsh, Fish, PowerShell과 연동됩니다. 도구 관리자, 환경 변수 로더, 의존성 기반 task runner를 단일 CLI로 결합한 구조입니다. README 기준 최신 예시 버전은 `2026.8.2`이며 macOS ARM64 빌드도 제공합니다.

### 주목 이유
GitHub Star **32,034개**를 확보한 대형 개발 도구로, 언어별 버전 관리자와 `.env` 로더, task runner를 각각 설치해야 하는 부담을 하나로 줄입니다. 특히 `2026.8.2`가 2026년 8월 4일 공개된 것으로 제시되어 최근에도 빠르게 업데이트되고 있으며, 재현 가능한 개발 환경과 로컬·CI 설정 통합 수요에 잘 맞습니다.

### 실용성 평가
문서, cookbook, CI, Discord와 GitHub Discussions 기반 지원 채널이 갖춰져 있어 즉시 도입 가능한 성숙한 프로젝트입니다. 다만 `curl https://mise.run | sh` 설치 방식은 보안 정책에 따라 스크립트를 먼저 검토해야 하며, 기존 `asdf`, `nvm`, `direnv`, `Makefile`과 역할이 겹치는 조직은 설정 이전 비용과 plugin별 호환성을 사전에 확인하는 편이 좋습니다.

---

## 2. [pranshuparmar/witr](https://github.com/pranshuparmar/witr)

> Why is this running? Trace any process, port, container, or file back to what started it - CLI + TUI.

- **Stars**: 19,625
- **Language**: Go
- **Topics**: cli, containers, devops, docker, freebsd, go, golang, incident-response, kubernetes, linux, macos, monitoring, observability, process-management, sysadmin, systemd, terminal, troubleshooting, tui, windows
- **License**: Apache-2.0

### 한줄 요약
witr는 실행 중인 프로세스·포트·컨테이너·파일을 PID로 연결해, 무엇이 어떤 경로로 시작했는지 인과관계를 추적하는 CLI 및 TUI 진단 도구다.

### 주요 기능
- 프로세스의 부모 계보를 따라 systemd, launchd, cron, SSH, PM2, shell 등 실제 실행 주체를 식별한다.
- 포트·파일·컨테이너를 소유 프로세스에 연결하며 Docker, Podman, Kubernetes/crictl, LXC 계열과 FreeBSD jail을 지원한다.
- 실시간 TUI에서 프로세스, 포트, 컨테이너, 파일 잠금을 검색·정렬하고 종료, 일시정지, renice 같은 작업을 수행한다.
- `--short`, `--tree`, `--json`, `--verbose`와 혼합 다중 입력을 제공하며, 자동화에 활용할 수 있는 0~5의 명확한 종료 코드를 반환한다.

### 사용 시나리오
장애 대응 중 정체불명의 포트가 열린 이유를 찾거나, 종료해도 재시작되는 서비스의 supervisor를 추적할 때 유용하다. 운영 서버의 고아 프로세스, 공개 인터페이스 바인딩, 과도한 메모리 사용, 삭제된 실행 파일도 빠르게 점검할 수 있다.

### 기술 스택
Go로 구현된 Apache-2.0 프로젝트이며 단일 정적 바이너리로 배포된다. Linux는 `/proc`, macOS·FreeBSD는 `ps`, `lsof`, `sysctl` 등을 사용하고 Windows는 PowerShell이나 WMI 없이 Win32 API를 직접 호출한다. 모든 대상을 PID 중심으로 정규화한 뒤 실행 계보와 서비스·컨테이너·Git 작업 디렉터리 문맥을 결합하는 구조다.

### 주목 이유
GitHub 19,625 stars를 확보했고 Trendshift, Product Hunt, Hacker News에서 노출되며 관심이 급증했다. 여러 시스템 도구의 출력을 사람이 조합하던 문제를 한 명령과 시각적 TUI로 해결하고, Linux부터 Windows까지 폭넓게 지원한다는 점이 DevOps·관측성 흐름과 맞닿아 있다.

### 실용성 평가
Homebrew, APT, Winget, Conda, npm 등 설치 경로가 풍부해 즉시 도입하기 좋고 JSON 출력도 CI·모니터링에 적합하다. 다만 일부 상세 정보는 관리자 권한이 필요하며 macOS SIP, Windows 보호 프로세스, 플랫폼별 파일 잠금·환경변수 제한 때문에 결과가 불완전할 수 있다. 진단 보조 도구로는 성숙도가 높지만 표시된 인과관계가 일부 best-effort 추론임을 감안해야 한다.

---

## 3. [google/skills](https://github.com/google/skills)

> Agent Skills for Google products and technologies

- **Stars**: 16,166
- **Language**: Python
- **Topics**: google, googlecloud, skills
- **License**: Apache-2.0

### 한줄 요약

Google 제품과 Google Cloud 업무를 AI 에이전트가 정확히 수행하도록 돕는 공식 Agent Skills 모음입니다.

### 주요 기능

- 인증·온보딩부터 솔루션 아키텍처 설계까지 Google Cloud 도입 절차를 안내합니다.
- Gemini API, Agent Platform, RAG, 모델 배포·튜닝·평가 등 AI/ML 작업을 지원합니다.
- GKE 구축, 확장, 네트워킹, 보안, 관측성, 장애 대응을 세분된 Skill로 제공합니다.
- BigQuery, AlloyDB, Spanner, Cloud SQL 등 데이터베이스·분석 서비스의 활용 지침을 포함합니다.
- Claude Code, Codex, Antigravity CLI용 플러그인과 MCP server 연동 방식을 제공합니다.

### 사용 시나리오

개발자는 `npx skills add google/skills`로 필요한 Skill만 선택해 설치한 뒤, AI 코딩 에이전트에 Google Cloud 운영 지식을 부여할 수 있습니다. 예를 들어 GKE 배포 Manifest 생성, Cloud Logging 쿼리 작성, 비용 최적화, Gemini 기반 에이전트 구축, 장애 진단 같은 복잡한 작업을 표준화하는 데 적합합니다. 광고·Analytics API 연동이나 기업용 RAG 아키텍처 설계에도 활용할 수 있습니다.

### 기술 스택

주 언어는 Python이며, 핵심 자산은 Agent Skills 규격에 맞춘 Markdown 기반 지침과 플러그인 구성입니다. Google Cloud CLI, Gemini API, GKE, BigQuery, Firebase, Google Ads API 등 여러 Google 서비스와 연결됩니다. 기능별 Skill을 독립 디렉터리로 나눈 모듈형 구조이며 Apache-2.0 라이선스로 복사·수정·배포할 수 있습니다.

### 주목 이유

16,166 Stars를 확보한 Google 공식 저장소로, 범용 AI 에이전트가 실제 클라우드 업무를 수행하도록 만드는 “재사용 가능한 Skill” 생태계의 확산을 보여줍니다. 특히 단순 문서 검색을 넘어 배포·관측·보안·비용 관리까지 에이전트 실행 지식으로 패키징했고, Codex와 Claude Code를 함께 지원한다는 점이 시의성 높습니다.

### 실용성 평가

설치 명령과 방대한 기능 목록이 제공돼 즉시 시험할 수 있으며, Google Cloud 중심 조직에서는 반복 작업의 품질과 일관성을 높일 가능성이 큽니다. 다만 현재 활발히 개발 중이므로 Skill 내용과 인터페이스가 변경될 수 있습니다. 실제 운영에서는 생성된 명령과 설정을 검토하고, IAM 권한·비용·보안 정책을 별도로 검증해야 합니다.

---

## 4. [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex)

> Universal provider proxy for OpenAI Codex & Claude Code — use any LLM (Claude, Gemini, Grok, DeepSeek, Ollama…) with Codex CLI, App, SDK, and Claude Code

- **Stars**: 8,360
- **Language**: TypeScript
- **Topics**: ai-gateway, ai-tools, anthropic, chatgpt, claude, claude-code, codex, codex-cli, deepseek, developer-tools, gemini, grok, kiro, llm, llm-proxy, ollama, openai, openrouter, proxy, typescript
- **License**: MIT

### 한줄 요약
opencodex는 Codex·Claude Code·Claude Desktop·Grok Build를 다양한 LLM 제공자와 연결하는 TypeScript 기반 로컬 프록시다.

### 주요 기능
- Claude, Gemini, Grok, DeepSeek, Kimi, Qwen, Ollama 등 40개 이상의 제공자와 OpenAI 호환 엔드포인트를 지원한다.
- Responses API를 스트리밍, 도구 호출, 추론 토큰, 이미지까지 양방향 변환한다.
- 장애 조치·가중 라운드 로빈을 제공하는 Combos와 모델별 sub-agent 라우팅을 지원한다.
- ChatGPT 계정 풀을 사용량과 상태에 따라 자동 배분하며, 기존 대화는 시작 계정에 고정한다.
- 웹 대시보드에서 제공자, OAuth, 모델, 요청 로그와 캐시 토큰을 관리한다.

### 사용 시나리오
기존 Codex 또는 Claude Code의 사용 경험을 유지하면서 비용, 성능, 개인정보 요건에 따라 모델을 교체할 때 유용하다. 팀에서는 여러 API와 ChatGPT 계정을 단일 게이트웨이로 통합하고, 장애 시 대체 모델로 전환할 수 있다. Ollama를 연결하면 로컬 모델 기반 개발 환경도 구성할 수 있다.

### 기술 스택
주 언어는 TypeScript이며 Node.js 18 이상에서 동작하고, 배포 패키지에는 Bun 런타임이 포함된다. macOS·Linux·Windows를 지원하며 launchd, systemd, Task Scheduler로 서비스화할 수 있다. 기본 주소는 `127.0.0.1:10100`이고 외부 바인딩 시 bearer token을 강제한다. 라이선스는 MIT다.

### 주목 이유
8,360 Stars를 확보한 이 프로젝트는 AI 코딩 도구의 화면과 작업 흐름은 유지하면서 기반 모델만 자유롭게 바꾸려는 수요를 직접 겨냥한다. 멀티모델 경쟁, 로컬 LLM 확산, API 비용 최적화 흐름 속에서 40개 이상의 제공자, 계정 풀, failover, sub-agent까지 한 도구로 묶은 점이 주목받을 만하다.

### 실용성 평가
`npm install -g @bitkyc08/opencodex`와 `ocx start`만으로 시험할 수 있어 도입 장벽이 낮고, 대시보드·진단 명령·백그라운드 서비스·원상복구 기능도 갖췄다. 다만 독립 커뮤니티 프로젝트이며 공식 제휴 제품이 아니다. 특히 Anthropic 등은 제3자 프록시 사용을 제한할 수 있으므로 약관과 계정 정지 위험을 확인해야 한다. 실험과 개인 개발에는 즉시 활용 가능하지만, 운영 환경에서는 인증 토큰, 장애 조치 정책, 제공자별 약관을 먼저 검증하는 편이 안전하다.

---

## 5. [braedonsaunders/codeflow](https://github.com/braedonsaunders/codeflow)

> Paste any GitHub URL → interactive architecture map. See how files connect, find what breaks if you change something. No install, no accounts — runs entirely in your browser.

- **Stars**: 4,876
- **Language**: HTML
- **Topics**: architecture, browser-based, code-analysis, codebase-visualization, d3js, dependency-graph, developer-tools, github-api, single-file, visualization
- **License**: MIT

### 한줄 요약
CodeFlow는 GitHub URL이나 로컬 폴더를 입력하면 파일 관계, 변경 영향도, 보안 위험을 브라우저에서 즉시 시각화하는 오픈소스 코드베이스 분석 도구다.

### 주요 기능
- D3.js 기반 의존성 그래프로 파일 연결 구조를 탐색하고, 특정 파일 변경 시 영향을 받는 범위(Blast Radius)를 계산한다.
- git 이력 기반 Code Ownership·활동 Heatmap과 PR Impact Analysis를 제공한다.
- 하드코딩된 비밀정보, SQL injection, 위험한 `eval()` 및 운영 코드의 디버그 구문을 탐지한다.
- 순환 의존성, 결합도, dead code, 보안 문제를 종합해 A~F Health Score를 산출한다.
- 분석 결과를 JSON, Markdown, SVG, PDF 등으로 내보내고 GitHub Action 카드로 README에 자동 갱신할 수 있다.

### 사용 시나리오
새 코드베이스에 합류한 개발자가 전체 구조와 담당자를 빠르게 파악하거나, 리팩터링·코드 리뷰 전에 변경 파급 범위를 확인할 때 유용하다. 외부 업로드가 곤란한 사내·개인 프로젝트도 로컬 폴더를 열어 오프라인으로 분석할 수 있으며, Obsidian vault의 Wiki-Link 관계 시각화에도 활용 가능하다.

### 기술 스택
주 언어는 HTML이며 단일 정적 웹 앱 구조다. React 18, D3.js 7, Babel과 Tree-sitter WASM을 `vendor/`에 고정해 별도 빌드나 `npm install` 없이 실행한다. JavaScript, TypeScript, Python, Rust, C/C++ 등 30종 이상의 언어를 지원하며, 브라우저에서 GitHub API를 직접 호출한다.

### 주목 이유
설치·계정·백엔드 없이 URL 하나로 아키텍처를 보여주는 낮은 진입장벽과 개인정보 보호 중심 설계가 강점이다. 현재 **4,876 stars**를 확보했으며, 코드 시각화뿐 아니라 보안·변경 영향·저장소 상태까지 한 화면에 결합해 AI 코딩 시대의 빠른 코드 이해 수요와 맞닿아 있다.

### 실용성 평가
공개 저장소는 즉시 사용 가능하고 MIT License라 도입 부담도 낮다. 다만 미인증 GitHub API는 시간당 60회, Token 사용 시 5,000회로 제한된다. 분석은 정적·휴리스틱 방식이므로 dynamic import나 런타임 참조를 놓칠 수 있어, 대규모 변경이나 보안 감사의 최종 판단 도구보다는 초기 탐색과 보조 검증에 적합하다.

---
