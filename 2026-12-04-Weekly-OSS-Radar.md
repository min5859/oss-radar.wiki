# Weekly OSS Radar - 2026-12-04

> Auto-generated on 2026-12-04 05:03 KST

---

## 1. [gitkb/meta](https://github.com/gitkb/meta)

> Meta makes multi-repo architectures feel like monorepos — without the downsides of monorepos.

- **Stars**: 2,235
- **Language**: JavaScript
- **Topics**: agent-skill, agentic-workflow, distributed-systems, git, meta, monorepo, productivity, repo, repository, repository-management, software-tools, version-control
- **License**: MIT

### 한줄 요약
`gitkb/meta`는 `.meta.yaml` 하나로 여러 독립 Git 레포를 모노레포처럼 한 번에 clone·실행·조회할 수 있게 해 주는 Rust 기반 멀티레포 관리 CLI입니다.

### 주요 기능
- **일괄 명령 실행**: `meta git status`, `meta exec -- npm test`처럼 모든 레포에서 명령을 (병렬로도) 실행합니다.
- **태그·경로 필터링**: `--tag`, `--include`, `--exclude`로 대상 레포를 고르고, `--recursive`/`--all`로 중첩된 meta 레포까지 다룹니다.
- **의존성 추적**: `provides`와 `depends_on`으로 영향 분석과 위상 정렬 기반 빌드 순서를 지원합니다.
- **플러그인 시스템**: `meta-<word>` 실행 파일을 어떤 언어로든 작성할 수 있습니다. 플러그인은 실행 계획만 반환하고, Loop Engine이 실제로 실행합니다.
- **AI 에이전트 통합**: MCP 서버(`meta-mcp`), Claude Code·Codex용 skills(`meta init skills`), `--json` 출력, 쿼리 DSL(`dirty:true AND tag:backend`)을 제공합니다.

### 사용 시나리오
- 백엔드·프론트엔드·공용 라이브러리가 레포별로 나뉜 조직에서 신규 팀원이 `meta git clone` 한 번으로 전체 환경을 구성할 때 씁니다.
- 대규모 리팩터링 전에 전체 레포를 커밋해 두고, `--dry-run`으로 미리 확인한 뒤 일괄 적용할 때 씁니다.
- 공용 라이브러리 변경이 어떤 서비스에 영향을 주는지 분석할 때 씁니다.
- AI 코딩 에이전트가 여러 레포에 걸친 작업을 자율적으로 수행하게 할 때 씁니다.

### 기술 스택
- 핵심은 Rust 워크스페이스(8개 crate)입니다. `meta_cli`, `loop_lib`, `meta_core`, `meta_plugin`, `meta_git_cli`, `meta_mcp` 등으로 구성됩니다. GitHub 언어 표기가 JavaScript인 것은 일부 스크립트나 설치 파일 때문으로 보입니다.
- 구조는 Loop Engine, Meta CLI(라우터), Plugins의 3계층입니다.
- 플러그인과는 JSON 파일로 요청과 응답을 주고받습니다. 프로세스가 격리되고 셸을 거치지 않아 인자 주입 위험을 줄였습니다.
- 라이선스는 MIT입니다.

### 주목 이유
- 별 2,235개로 이번 주 주목받고 있습니다.
- AI 에이전트가 여러 레포를 넘나들며 일하는 agentic workflow가 늘면서, "에이전트 친화적 멀티레포 도구"라는 포지션이 시의성을 가집니다.
- MCP와 agent-skill을 처음부터 지원한 점이 차별점입니다.
- submodule의 불편함과 JS 중심 모노레포 도구(Nx, Lerna)의 한계를 모두 피하는 언어 중립성도 장점입니다.

### 실용성 평가
- 기능과 문서가 상당히 성숙했습니다. 설정 검증 규칙이 엄격하고, prune 시 데이터 손실을 방지하는 안전장치도 있습니다.
- 다만 릴리스 빌드(curl, Homebrew)는 main보다 뒤처져 있습니다. 최신 기능은 rustup과 C 툴체인으로 소스 빌드해야 합니다.
- 의존성 그래프 시각화와 GUI는 아직 로드맵 단계입니다.
- 토큰이 포함된 repo URL은 평문으로 저장됩니다. credential helper를 쓰는 편이 안전합니다.
- 기존 `repo`나 submodule 기반 워크플로에서 옮기려면 학습 비용이 있습니다. 먼저 소규모 워크스페이스로 시험해 보는 것을 권합니다.

---

## 2. [amebalabs/TRex](https://github.com/amebalabs/TRex)

> Copy any text on your screen, stop retyping.

- **Stars**: 1,967
- **Language**: Swift
- **Topics**: macos, ocr, productivity, screenshot, swift, textrecognition, tools
- **License**: MIT

### 한줄 요약
TRex는 화면의 어떤 텍스트든 스크린샷을 찍듯 영역을 선택하면 OCR로 인식해 클립보드에 복사해 주는 macOS 메뉴바 앱입니다.

### 주요 기능
- **오프라인 OCR**: 모든 기능이 인터넷 없이 동작하며, 인식 언어를 설정할 수 있고 사용자 단어 목록도 지원합니다.
- **QR 코드·바코드 인식**: QR 코드에서 읽은 URL을 바로 열 수 있습니다.
- **전역 단축키와 메뉴바 UI**: 별도 창 없이 메뉴바에서만 동작하며, 메뉴바 아이콘은 숨길 수 있습니다.
- **자동화 액션**: Shortcuts.app 실행, 텍스트 속 URL 감지 후 열기, 사용자 정의 URL scheme 호출을 지원합니다.
- **CLI·URL scheme**: `trex://capture` 등 URL scheme과 CLI 도구를 제공합니다.

### 사용 시나리오
선택할 수 없는 PDF나 이미지 속 텍스트를 복사할 때, YouTube 영상이나 Zoom 화면 공유에 나온 코드·문구를 가져올 때 유용합니다. Alfred 워크플로나 Raycast Script Command와 연동하면 키보드만으로 캡처할 수 있습니다. 또 Shortcuts와 연결해 "캡처 → 번역/저장" 같은 자동화 흐름을 만들 수 있습니다.

### 기술 스택
- 언어는 **Swift**이고, macOS 네이티브 앱입니다(macOS Big Sur 11.0 이상).
- 의존성으로 Sindre Sorhus의 `LaunchAtLogin`과 `KeyboardShortcuts`를 사용합니다.
- 라이선스는 **MIT**입니다.
- 앱이 UI 없이 메뉴바와 환경설정만 갖는 경량 구조이고, 외부 연동은 URL scheme과 CLI로 처리합니다.

### 주목 이유
Star는 **1,967개**입니다. 화면 속 텍스트를 즉시 추출하는 생산성 도구에 대한 수요가 커졌습니다. 로컬에서 처리해 프라이버시에 유리하다는 점도 주목받는 이유로 보입니다. Alfred·Raycast·Shortcuts 같은 macOS 자동화 생태계와 잘 맞고, SwiftBar 제작사 amebalabs가 만든 앱이라는 신뢰도도 있습니다.

### 실용성 평가
App Store, GitHub Releases, Homebrew(`brew install --cask trex`)로 바로 설치할 수 있어 즉시 쓸 수 있습니다. 앱 자체가 단순하고 성숙도도 높은 편입니다. 다만 macOS 전용이라 Windows나 Linux에서는 쓸 수 없습니다. App Store 버전은 유료입니다. OCR 정확도는 macOS 내장 인식 엔진에 좌우되므로, 손글씨나 복잡한 레이아웃에서는 오인식이 있을 수 있습니다.

---

## 3. [huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)

> Self-evolving second brain with 35 AI skills, 10 agents, and people CRM. Closed-loop harness: a V-model verification lifecycle where the worker never grades its own homework. Plus paired anti-slop design skills for marketing and product UI. Works with Claude Code, Cursor, Kiro, Gemini CLI, Codex.

- **Stars**: 1,559
- **Language**: Python
- **Topics**: agent-loop, agent-plugins, agent-skills, agentic, ai-agents, claude-code, closed-loop, cursor, garry-tan, gbrain, gstack, knowledge-management, loop-engineering, obsidian, people-crm, productivity, second-brain, self-evolving, verification-harness, worker-agents
- **License**: MIT

### 한줄 요약
COG는 Obsidian·Git·마크다운 파일만으로 동작하며, 49개 AI 스킬과 10개 에이전트로 스스로 진화하는 "세컨드 브레인" 프레임워크입니다(⭐1,559, MIT).

### 주요 기능
- **49개 스킬**: braindump, daily-brief, weekly-checkin, knowledge-consolidation 등 개인 지식 관리부터 PM 워크플로(PRD·릴리스 노트)까지 지원합니다.
- **워커/검증 에이전트 구조**: Sonnet 기반 워커 6개가 데이터 수집과 파일 작업을 맡고, 검증 에이전트 4개가 결과물을 독립적으로 확인합니다. 작업자가 자기 결과를 채점하지 않습니다.
- **Closed-loop 검증 하니스**: 기준 분해, 구현, 검증으로 이어지는 V-model을 따르며 opt-in 방식입니다.
- **People CRM**: 언급 횟수에 따라 프로필이 Tier 3, 2, 1로 단계적으로 확장됩니다.
- **유지보수와 디자인 스킬**: `/dream` 점검 패스, `taste-skill`, `product-ui-taste` 등이 있습니다.

### 사용 시나리오
- 매일 생각과 URL을 기록하고, 뉴스 브리핑을 받고, 주간·월간 패턴을 분석할 때 씁니다.
- GitHub, Linear, Slack, PostHog를 묶은 팀 브리핑이 필요한 PM이나 엔지니어링 리드에게 맞습니다.
- 장기 목표를 여러 세션에 걸쳐 검증하며 진행할 때(`ultragoal`) 씁니다.

### 기술 스택
- 언어는 Python이며, 실체는 `SKILL.md`와 에이전트 정의 같은 마크다운 중심 구조입니다.
- 데이터베이스나 벡터 인덱스 없이 폴더, grep, 링크로 노트를 찾습니다.
- Claude Code, Cursor, Kiro, Gemini CLI, Codex, Antigravity를 지원합니다. Agent Plugins 표준(`plugin.json`)도 따르고, 배포 전에는 `validate-agent-surface.sh`로 검증합니다.

### 주목 이유
Garry Tan의 gstack·gbrain에서 영감을 받았습니다. 에이전트 스킬, 루프 엔지니어링, 검증 하니스가 지금 AI 에이전트 커뮤니티의 화제이고, COG는 이를 개인 지식 관리에 적용했습니다. 여러 에이전트에서 쓸 수 있고 v3.18까지 활발히 업데이트되는 점도 관심을 끕니다.

### 실용성 평가
- 클론 후 온보딩만 실행하면 약 2분 안에 쓸 수 있고, `update-cog`로 개인 콘텐츠는 건드리지 않고 업데이트할 수 있습니다.
- 스킬이 많아 학습 부담이 크고, 상시 로드되는 컨텍스트 비용이 듭니다.
- 의미 기반 검색이나 다중 작성자 공유에는 맞지 않는다고 README가 직접 밝힙니다.
- Kiro와 Gemini는 핵심 7개 기능만 지원합니다.
- 팀 스킬은 `gh`와 MCP 연동이 필요합니다.

---

## 4. [LingCore/WinShun](https://github.com/LingCore/WinShun)

> Win顺：免费开源的 Windows 快速搜索启动器。双击 Ctrl，拼音秒搜文件、全文搜索 Word/Excel/PDF、剪贴板历史（代替 Win+V）、对话框搜索、任务栏搜索、插件、AI 助手 MCP。Free Windows search launcher: pinyin file search, full-text search, clipboard history, MCP server. Everything/Listary alternative.

- **Stars**: 1,458
- **Language**: C++
- **Topics**: chinese, clipboard-history, clipboard-manager, cpp, everything, file-search, full-text-search, launcher, listary, mcp, mcp-server, ntfs, ocr, pinyin, productivity, qt6, search, windows
- **License**: MIT

### 한줄 요약
Win顺(WinShun)은 `Ctrl`을 두 번 누르면 NTFS MFT를 직접 읽어 만든 인덱스로 파일·문서 내용·앱·클립보드 기록을 한 번에 검색하는, MIT 라이선스의 무료 오픈소스 Windows 검색 런처입니다.

### 주요 기능
- **초고속 파일 검색**: NTFS 주 파일 테이블(MFT)을 읽어 300만 개 이상의 파일 인덱스를 몇 초 만에 만들고, 검색 한 번에 수 ms가 걸립니다. 병음 전체 철자와 첫 글자 검색도 지원합니다.
- **전문 검색**: Word, Excel, PPT, PDF, WPS와 코드의 내용을 검색합니다. 정규식도 쓸 수 있습니다.
- **클립보드 기록**: `Win+V`를 대체하며 텍스트, 이미지, 파일을 저장합니다.
- **대화상자·탐색기·작업 표시줄 통합**: "열기/저장" 대화상자 검색, `Ctrl+G` 폴더 이동, 작업 표시줄 검색창을 제공합니다.
- **플러그인과 AI 연동**: 번역, OCR, 스크린샷, 마우스 제스처 등 플러그인을 쓸 수 있습니다. MCP 서버와 `ws` CLI로 Claude, Cursor 같은 AI가 파일을 읽기 전용으로 검색할 수 있습니다.

### 사용 시나리오
문서가 수만 개 쌓인 업무 PC에서 "연간 보고서"를 `ndbg` 같은 병음 약어로 찾을 때 씁니다. 파일명이 기억나지 않아 내용 일부로 PDF나 Word를 찾을 때도 씁니다. 복사 기록을 다시 불러오거나, AI 코딩 도구에 로컬 파일 검색 능력을 붙일 때도 유용합니다.

### 기술 스택
C++와 Qt 6.8 이상(권장 6.12), CMake, Ninja로 빌드하고 Visual Studio 2022를 사용합니다. 관리자 권한의 별도 "인덱스 서비스"가 MFT와 USN 변경 로그를 읽고, 일반 권한의 UI 프로세스가 검색을 담당합니다. 플러그인은 `plugin.json`이나 Python, PowerShell, C++ SDK로 작성합니다. 인덱스 메모리는 100만 개 파일당 약 30MB입니다. 설치 방법은 설치판, 포터블판, Scoop, WinGet이 있습니다.

### 주목 이유
Star는 1,458개이고 최신 버전은 0.64.0입니다. 0.61부터 0.64까지 빠르게 릴리스되고 있습니다. Everything과 Listary의 대안이라는 포지셔닝, 중국어 병음 최적화, MCP 서버와 AI 에이전트 Skill(`npx skills add`) 지원이 최근의 AI 도구 연동 트렌드와 맞물려 관심을 끌고 있습니다.

### 실용성 평가
Windows 10/11 64비트 전용이고 활발히 유지보수되어 바로 쓸 수 있습니다. 데이터는 로컬에만 저장하고 외부 전송 항목은 끌 수 있습니다. 다만 UI와 문서가 중국어 중심이고 영어 UI는 지원합니다. 코드 서명이 없어 SmartScreen 경고가 뜨며, 전체 디스크 인덱싱에는 관리자 권한의 서비스가 필요합니다. 버전이 0.x대여서 안정성은 계속 지켜봐야 합니다.

---

## 5. [Dpro-at/Girru](https://github.com/Dpro-at/Girru)

> Open-source AI desktop assistant — run local or remote LLMs with privacy-first design and zero setup required.

- **Stars**: 1,493
- **Language**: TypeScript
- **Topics**: ai-agent, ai-agents, ai-assistant, ai-assistant-offline, ai-automation, ai-memory, ai-memory-system, cross-platform, desktop-app, developer-tools, encrypted-storage, memory, open-source, productivity, self-hosted
- **License**: MIT

### 한줄 요약
Girru(구 Agent Player)는 여러 AI 에이전트, 모델, 도구, 프로젝트를 하나의 작업공간과 통합 메모리로 묶는 오픈소스 데스크톱 "Agent OS"입니다. 현재 star는 1,493개이고 라이선스는 MIT입니다.

### 주요 기능
- **통합 메모리**: 프로젝트, 사람, 작업별로 구조화된 버전 관리 메모리를 제공합니다. 하이브리드 검색(키워드+임베딩)과 지식 그래프를 쓰고, `qwen3-embedding:0.6b` 로컬 모델 기준 100만 건을 36ms에 검색합니다.
- **에이전트 팀 운영**: 부서·전문 분야·성격·권한을 에이전트별로 설정하고, 로컬 코디네이터가 작업을 위임합니다. 회의 기능과 3D 아바타, 음성도 지원합니다.
- **다양한 모델 연결**: OpenAI, Anthropic, Google, Ollama 같은 로컬 모델을 지원합니다. Claude Code, Codex 같은 기존 구독도 연결할 수 있습니다.
- **코딩 도구 연동**: `AGENTS.md`와 MCP 서버로 Claude Code, Codex, Cursor, Copilot이 같은 메모리를 공유합니다.
- **채널·확장**: Telegram, WhatsApp, Discord, Slack, Email 연동과 Girru Store(앱, MCP, 스킬)를 제공합니다.

### 사용 시나리오
개발자나 프리랜서 팀이 고객사 시스템 디버깅과 유지보수, 온라인 스토어 응대, SNS 콘텐츠 생산을 에이전트에 나눠 맡길 수 있습니다. 여러 AI 코딩 도구 사이에서 프로젝트 맥락을 반복 설명하지 않아도 되고, 민감한 업무는 로컬 모델만으로 처리할 수도 있습니다.

### 기술 스택
TypeScript 기반 크로스플랫폼 데스크톱 앱(macOS, Windows, Linux)과 백엔드로 구성됩니다. Android와 iPhone은 출시 예정입니다. 로컬 임베딩 검색, MCP, 암호화 저장소, 소유자 범위 접근 제어, 승인 게이트가 특징입니다. 야간(01~06시) 유휴 시간에 메모리를 정리하는 작업도 있습니다.

### 주목 이유
AI 에이전트 협업과 장기 메모리가 올해의 핵심 트렌드이고, Girru는 그 두 흐름을 로컬 우선과 프라이버시 중심으로 묶었습니다. 최근 1.4.6~1.4.8 버전에서 메모리 속도(첫 응답 825ms→66ms)와 시점별 사실 검색 정확도를 개선했습니다. 구독 재사용 방식도 비용 면에서 관심을 끌었습니다.

### 실용성 평가
macOS, Windows, Linux 설치본이 [girru.dev](https://girru.dev/)에서 제공되어 바로 써볼 수 있습니다. 다만 메모리 수치는 대부분 생성 데이터로 로컬에서 측정한 값이라 환경에 따라 다를 수 있습니다. 회의 기능, GenVR, 로보틱스, 전자회로 연동은 개발 중이거나 로드맵 단계입니다. 규정 준수도 인증이 아닌 설계 목표입니다. 1인 중심 프로젝트라 장기 유지 여부는 확인이 필요합니다.

---
