# Weekly OSS Radar - 2026-11-28

> Auto-generated on 2026-11-28 05:02 KST

---

## 1. [nvdv/vprof](https://github.com/nvdv/vprof)

> Visual profiler for Python

- **Stars**: 3,970
- **Language**: Python
- **Topics**: cpu-flame-graph, d3, developer-tools, javascript, profiler, python, stats, visualization
- **License**: BSD-2-Clause

### 한줄 요약
vprof는 Python 프로그램의 실행 시간과 메모리 사용량을 웹 브라우저에서 인터랙티브하게 시각화해 주는 프로파일러입니다.

### 주요 기능
- **CPU flame graph (`c`)**: 소스 실행 중 CPU 사용을 flame graph로 보여 줍니다. Windows에서는 지원되지 않습니다(이슈 #62).
- **내장 프로파일러 (`p`)**: Python 내장 프로파일러 결과를 시각화합니다.
- **메모리 그래프 (`m`)**: 실행 후 CPython GC가 추적하는 잔존 객체와, 각 라인 실행 후의 프로세스 메모리 사용량을 보여 줍니다.
- **코드 히트맵 (`h`)**: 실행된 코드의 라인별 실행 시간과 실행 횟수를 표시합니다.
- **원격 모드와 파일 저장**: `vprof -r`로 함수 단위 프로파일링을 하고, `--output-file`과 `--input-file`로 결과를 JSON으로 저장하고 다시 열 수 있습니다.

### 사용 시나리오
- 느린 스크립트의 병목 함수를 찾을 때 `vprof -c cmh script.py`처럼 모드를 조합해 한 번에 확인합니다.
- 메모리 누수가 의심될 때 `m` 모드로 실행 후 남은 객체를 점검합니다.
- 서버 코드의 특정 함수만 `runner.run(...)`으로 프로파일링하고, 결과는 `vprof -r`로 띄운 브라우저 탭에서 봅니다.
- 프로파일 결과를 JSON으로 저장해 팀원과 공유하거나 나중에 비교합니다.

### 기술 스택
- **언어**: Python 3.10+ 백엔드와 JavaScript 프런트엔드(D3 기반 시각화).
- **도구**: 빌드와 의존성 관리에 `uv`와 `npm`을 쓰며, 의존성은 `pyproject.toml`과 `package.json`에 정의되어 있습니다.
- **구조**: Python이 프로파일링 데이터를 수집해 로컬 서버로 전달하고, 브라우저가 이를 렌더링하는 구조입니다.
- **품질 도구**: pylint, mypy, 단위 테스트와 e2e 테스트를 사용합니다.
- **라이선스**: BSD-2-Clause

### 주목 이유
Star가 약 3,970개이고 토픽은 cpu-flame-graph, d3, profiler, visualization입니다. README에는 "활발히 개발 중"이라고 적혀 있습니다. Python 3.10+와 `uv` 기반 빌드로 현대화된 점이 눈에 띕니다. 성능 최적화와 관측 도구에 대한 관심이 이어지면서 CLI만으로 쓰는 프로파일러보다 시각적인 도구가 다시 주목받는 흐름이 있습니다. 다만 이 흐름은 README에서 직접 확인한 내용이 아니라 제 추정입니다.

### 실용성 평가
- **즉시 사용**: `pip install vprof` 또는 `uv tool install vprof` 후 `vprof -c <config> <src>` 한 줄로 바로 쓸 수 있습니다.
- **성숙도**: 프로젝트가 오래되었고 PyPI에 배포되어 있습니다. 다만 README가 일부 기능이 기대대로 동작하지 않을 수 있다고 명시합니다.
- **주의점**: CPU flame graph는 Windows에서 쓸 수 없습니다. 소스에서 빌드하려면 `npm`이 필요합니다. 대규모 프로덕션 환경의 상시 프로파일링보다는 개발 단계의 로컬 분석에 적합합니다.

---

## 2. [RMvdesi/obsidian-prism](https://github.com/RMvdesi/obsidian-prism)

> Optical UI, damped-spring choreography, 512K shallow-water vial, pixel mascots & dual-mode thought suite for Antigravity (GPL-3.0)

- **Stars**: 2,914
- **Language**: JavaScript
- **Topics**: antigravity, desktop-customization, developer-tools, gplv3, optical-ui, spring-animation, theme, ui-theme, webgl2
- **License**: GPL-3.0

### 한줄 요약
Obsidian Prism은 Google Antigravity 데스크톱 클라이언트에 광학 UI 테마, 스프링 애니메이션, 512K 컨텍스트 시험관(vial), 픽셀 마스코트, 사고 과정 번역 기능을 더하는 비공식 GPL-3.0 커뮤니티 플러그인입니다. (⭐ 2,914, JavaScript, 현재 v1.0.8-beta.5)

### 주요 기능
- **4가지 팔레트**: 다크 2종(obsidian, warm)과 라이트 2종(crystal, alabaster)을 제공하며 시스템 설정에 따라 자동 전환합니다.
- **512K 컨텍스트 vial**: 입력창 옆에서 컨텍스트 사용량을 실시간으로 보여 줍니다. 5시간·주간 이중 윈도우 쿼터와 소진 예측도 확인할 수 있습니다.
- **추론 레벨 슬라이더**: 모델 메뉴에 들어가며, Orchestrator를 선택하면 크리스탈 형태로 바뀝니다.
- **사고 과정 번역**: 기계 번역과 OpenAI 호환 스트리밍 번역을 지원하고, HTTP/SOCKS5 프록시도 쓸 수 있습니다. 세션 제목 번역과 원클릭 진단도 포함됩니다.
- **픽셀 마스코트와 Beta 기능**: Clawd 등 마스코트로 5단 쌓기 놀이를 할 수 있습니다. 커스텀 이미지·영상 배경화면과 Chat 모드도 Beta로 제공합니다.

### 사용 시나리오
Antigravity를 매일 쓰는 개발자가 긴 세션의 토큰·쿼터 소비를 시각적으로 관리하고 싶을 때 쓸 수 있습니다. 영어 사고 과정을 중국어나 한국어 등으로 읽고 싶을 때도 맞습니다. 대용량 영상·PDF·CSV를 사이드바 뷰어로 바로 열어 보고 싶거나, 다크 테마로 눈의 피로를 줄이고 싶을 때도 유용합니다.

### 기술 스택
- 순수 JavaScript를 쓰며 런타임 npm 의존성이 없습니다.
- WebGL2 셰이더, CSS Custom Highlight API, CDP(`--remote-debugging-port=0`)를 통한 프런트엔드 주입 방식입니다.
- 로컬 데몬(127.0.0.1 전용), Windows용 C# 설치기, macOS용 Swift 설치기를 사용합니다.
- UI 언어는 9개를 지원하며, 설정 항목은 54개입니다.
- 모듈형 마이크로커널 구조이고 LZSS 번들 방식을 씁니다.

### 주목 이유
Antigravity의 v2.33.0+ 사용자층이 커지면서 UI 커스터마이징 수요가 늘었고, 이 프로젝트는 그 흐름을 타고 있습니다. 쿼터 텔레메트리와 사고 과정 번역이라는 실용 기능을 감성적인 비주얼과 함께 제공한다는 점이 관심을 끈 것으로 보입니다. 여러 MIT 상위 프로젝트를 통합한 점도 한 요인입니다.

### 실용성 평가
- **설치**: Windows `.exe`와 macOS Universal `.dmg` 설치기를 제공하므로 비교적 쉽습니다. 소스에서는 `npm run install:plugin`으로 설치할 수 있습니다.
- **성숙도**: 아직 베타 단계입니다. 배경화면과 Chat 모드는 실험적 기능입니다.
- **주의점**:
  - 미서명 빌드라 SmartScreen이나 Gatekeeper 경고가 뜹니다.
  - 호스트 UI를 주입하는 방식이라 Antigravity 업데이트 때 깨지거나 재실행이 필요할 수 있습니다.
  - GPL-3.0에 NOTICE 표기 의무가 있어, 파생물 배포 시 주의해야 합니다.
  - Google과 무관한 비공식 프로젝트입니다.

---

## 3. [mateodelnorte/meta](https://github.com/mateodelnorte/meta)

> tool for turning many repos into a meta repo. why choose many repos or a monolithic repo, when you can have both with a meta repo?

- **Stars**: 2,234
- **Language**: JavaScript
- **Topics**: git, meta, productivity, repository, repository-utilities
- **License**: MIT

### 한줄 요약
`meta`는 여러 개의 Git 저장소를 하나의 "meta repo"로 묶어 관리하는 Node.js CLI 도구입니다. monorepo와 multi-repo의 장점을 함께 얻을 수 있습니다.

### 주요 기능
- `meta git clone` 한 줄로 meta repo와 모든 자식 저장소를 한 번에 클론합니다.
- `meta exec "<명령>"`으로 모든 프로젝트, 또는 `--include-only`로 지정한 일부에 임의의 명령을 실행합니다. `--parallel`로 병렬 실행도 지원합니다.
- `meta npm install`, `meta yarn install`, `meta git status`처럼 plugin이 일반 명령을 감싸 줍니다. `meta git update`는 로컬에 없는 저장소만 골라 클론합니다.
- `meta project migrate`로 monorepo의 하위 디렉터리를 git 히스토리를 유지한 채 개별 저장소로 분리합니다.
- `.meta` JSON 파일에 자식 저장소를 기록하고 `.gitignore`를 자동으로 갱신합니다.

### 사용 시나리오
- 여러 앱과 서비스로 구성된 제품 팀이 `meta git clone` 후 `make onboard`로 동일한 개발 환경을 구성할 수 있습니다. 루트에 `docker-compose`나 `Makefile`을 두어 시크릿 수집과 서비스 실행도 통합할 수 있습니다.
- 여러 모듈로 이루어진 라이브러리를 개발할 때 `meta npm link --all`로 Lerna와 비슷한 개발 경험을 얻으면서, 모듈별 릴리스 주기는 따로 유지할 수 있습니다.
- 레거시 monorepo를 단계적으로 multi-repo로 전환할 때 사용할 수 있습니다.

### 기술 스택
- 언어는 JavaScript(Node.js)이고, 라이선스는 MIT입니다. `npm i -g meta`로 설치합니다.
- commander.js 기반 plugin 구조이며, 이름이 `meta-`로 시작하는 npm 모듈이 plugin이 됩니다.
- 하위 실행 엔진은 `loop`/`meta-loop`입니다. 기본 포함 plugin은 meta-init, meta-project, meta-git, meta-exec 등이고, meta-gh와 meta-npm 등은 별도로 설치합니다.
- git submodule이나 subtree를 쓰지 않고 일반 git 저장소를 그대로 사용합니다.

### 주목 이유
Star가 2,234개입니다. monorepo와 polyrepo 논쟁이 계속되고, 여러 저장소를 다루는 AI 에이전트와 플랫폼 엔지니어링 환경이 늘면서 저장소 묶음 관리 도구가 다시 주목받는 맥락으로 보입니다. 다만 README만으로는 이번 주 급등의 직접 원인을 확인할 수 없습니다.

### 실용성 평가
- 설치와 사용법이 단순하고 plugin이 풍부해서 바로 써볼 수 있습니다. 소규모 팀의 온보딩 자동화에 특히 유용합니다.
- README의 배지가 Travis CI와 David DM 등 구형 서비스 중심이라 유지보수 활성도는 확인이 필요합니다.
- 버전 간 의존성 갱신은 자동화되지 않아서 Renovate나 Dependabot 같은 도구를 따로 써야 합니다.
- 대규모 monorepo 전용 도구(Nx, Bazel 등)가 제공하는 빌드 캐싱이나 의존성 그래프 기능은 없습니다.

---

## 4. [elvisun/newsjack](https://github.com/elvisun/newsjack)

> The open-source skills that turn your agent into a full PR team.

- **Stars**: 1,727
- **Language**: Go
- **Topics**: agents, marketing, productivity, skills
- **License**: MIT

### 한줄 요약
Newsjack(elvisun/newsjack)은 Claude Code, Codex, Hermes, OpenClaw 같은 AI 에이전트를 PR(홍보) 팀처럼 동작하게 만드는 오픈소스 스킬 모음과 CLI입니다. 현재 Star는 1,727개입니다.

### 주요 기능
- **Detect**: `/newsjack-detector`, `/news-search`, `/coverage-tracker` 등으로 뉴스 기회를 탐지하고, 기사 신선도를 검증하고, 키워드 커버리지를 추적합니다.
- **Act**: `/angle-generator`, `/headline-generator`, `/crisis-holding`, `/fact-check`, `/find-journalists`, `/press-clip`, `/coverage-reel` 등으로 피칭 앵글, 헤드라인, 위기 대응 문구, 언론 리스트, 보도 클립 PDF를 만듭니다.
- **Strategize**: `/pr-strategist`, `/pr-calendar`, `/newsworthiness-check`로 PR 전략과 6개월 캘린더를 짜고 뉴스 가치를 판단합니다.
- **AI visibility(AEO/GEO)**: `/ai-answer-audit`, `/citation-foodchain` 등 7개 이상의 스킬로 AI 답변 속 브랜드 정보의 정확도를 점검하고 개선합니다.
- 스킬 이름을 직접 호출하거나, 자연어로 요청하면 에이전트가 알맞은 스킬을 고릅니다.

### 사용 시나리오
에이전시 비용이 부담스러운 창업자가 직접 PR을 하는 경우에 쓸 수 있습니다. 소규모 마케팅 팀이나 여러 계정을 운영하는 PR 에이전시가 일일 뉴스 모니터링, 기자 적합도 검증, 피치 초안 작성, 위기 대응 준비, 언론 성과 리포트 제작을 자동화하는 용도로도 맞습니다.

### 기술 스택
- 언어는 Go입니다. 핵심은 에이전트가 읽는 순수 Markdown 스킬이고, 여기에 작은 CLI(`~/.newsjack/bin/newsjack`)가 붙습니다.
- `curl -fsSL newsjack.sh | bash`로 설치하며, npm 패키지(`npm i -g newsjack@latest`)로도 설치할 수 있습니다.
- `press-clip`과 `coverage-reel`은 Playwright로 Chrome/Edge를 구동합니다.
- 뉴스 검색, PR 캘린더, 기자 정보 보강 등 일부 스킬은 Medialyst 연동(OAuth 또는 `newsjack login`)이 필요합니다.
- Claude 플러그인 마켓플레이스 형태로도 배포되며, 라이선스는 MIT입니다.

### 주목 이유
에이전트 스킬 생태계가 확산되면서, 코딩 이외의 직무(PR·마케팅)를 에이전트 스킬로 패키징하는 흐름이 뜨고 있습니다. 여기에 AI 답변에 브랜드가 어떻게 노출되는지 관리하는 AEO/GEO 수요가 겹쳤습니다. 한 줄 설치와 "프롬프트 복사" 방식의 낮은 진입장벽도 주목받는 이유입니다.

### 실용성 평가
Claude Code와 Codex 같은 로컬 에이전트에서는 바로 쓸 수 있고, 스킬 상당수는 설치 후 곧바로 동작합니다. 다만 다음 점은 주의해야 합니다.
- 뉴스 검색과 기자 DB 같은 핵심 기능은 Medialyst 계정에 의존하고, AI 답변 기능은 유료 플랜이 필요합니다.
- 모니터링 설정과 PDF·영상 제작은 로컬 에이전트 전용이고, 소비자용 ChatGPT에서는 제한 모드로만 동작합니다.
- 결과물의 품질은 LLM에 좌우되므로 발송 전 사람의 검토(법무 확인 포함)가 필요합니다.

---

## 5. [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)

> Terminal session manager for AI coding agents. One TUI for Claude, Gemini, OpenCode, Codex, and more.

- **Stars**: 1,316
- **Language**: Go
- **Topics**: ai-agent, ai-agents, ai-coding-assistant, aider, bubble-tea, claude-code, cli, codex, developer-tools, discord, gemini-cli, golang, mcp, productivity, session-manager, terminal, tmux, tui
- **License**: MIT

### 한줄 요약
Agent Deck은 Claude Code, Codex, Gemini CLI, OpenCode 등 여러 AI 코딩 에이전트 세션을 하나의 터미널 TUI에서 관리하고, 각 에이전트가 작업 중인지, 대기 중인지, 완료됐는지 보여주는 Go 기반 세션 매니저입니다.

### 주요 기능
- **통합 세션 관리**: 여러 AI 에이전트를 한 화면에서 실행하고 `Enter`로 접속, `Ctrl+Q`로 분리합니다.
- **상태 표시**: 각 세션의 working / waiting / done 상태를 실시간으로 보여줍니다.
- **워크트리·샌드박스**: git worktree와 Docker sandbox를 지원하고, 세션 그룹, 포크, 아카이브, 검색(`/`)을 제공합니다.
- **Conductor·Watcher**: 휴대폰 등에서 여러 에이전트를 원격으로 운영할 수 있습니다. 웹 UI(`agent-deck web`)와 원격 머신도 지원합니다.
- **MCP·스킬 관리와 비용 대시보드**: `agent-deck usage`로 비용과 쿼터를 확인합니다.

### 사용 시나리오
- 여러 프로젝트에서 Claude Code와 Codex를 동시에 돌리면서 어느 세션이 입력을 기다리는지 한눈에 확인할 때 씁니다.
- 브랜치별 git worktree로 병렬 작업을 분리하고 싶을 때 씁니다.
- 외부 어시스턴트(Hermes, OpenClaw, ChatGPT 등)를 `agent-deck connect`로 연결해 세션을 읽기 전용으로 모니터링하게 할 때 씁니다.
- 서버나 원격 머신의 에이전트를 웹 UI로 관리할 때 씁니다.

### 기술 스택
- **언어**: Go 1.26.11
- **라이브러리**: TUI는 Bubble Tea, 세션 유지는 tmux를 기반으로 합니다.
- **플랫폼**: macOS, Linux, Windows(WSL)
- **설치**: `install.sh` 스크립트 또는 Homebrew(`asheshgoplani/tap/agent-deck`)
- **라이선스**: MIT
- 단일 바이너리 CLI 구조이며 MCP를 연동합니다.

### 주목 이유
Claude Code, Codex, Gemini CLI 같은 코딩 에이전트가 늘면서 여러 에이전트를 병렬로 돌리는 워크플로가 보편화되고 있습니다. 이 프로젝트는 그 과정에서 생기는 세션 관리와 상태 파악 문제를 tmux 기반 TUI로 해결합니다. 현재 star는 1,316개이고 Discord 커뮤니티도 활발합니다. 어시스턴트가 스스로 연결하게 하는 셋업 프롬프트 방식도 눈에 띕니다.

### 실용성 평가
- **즉시 사용 가능**: 한 줄 설치 후 `agent-deck launch . -c claude`로 바로 시작할 수 있습니다.
- **성숙도**: 문서(가이드, CLI·설정 레퍼런스, FAQ)와 CHANGELOG가 잘 갖춰져 있고 릴리스도 꾸준합니다. 다만 star 1천여 개 규모의 비교적 신생 프로젝트입니다.
- **주의점**: tmux에 의존하고, 지원 에이전트가 많은 만큼 에이전트별 상태 감지 정확도는 직접 확인해야 합니다. 외부 어시스턴트 연결은 기본이 읽기 전용이므로, 쓰기 권한은 신중히 부여해야 합니다.

---
