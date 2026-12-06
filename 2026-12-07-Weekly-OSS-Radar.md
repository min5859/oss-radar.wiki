# Weekly OSS Radar - 2026-12-07

> Auto-generated on 2026-12-07 05:02 KST

---

## 1. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

> Autonomous Hacking Agent for Red Team

- **Stars**: 7,681
- **Language**: Python
- **Topics**: agent, ai, ai-penetration-testing, autonomous-exploit-testing, cybersecurity, generative-ai, hacking, langchain, langgraph, llm, pentest, pentesting
- **License**: Apache-2.0

### 한줄 요약
Decepticon은 실제 공격자처럼 정찰부터 익스플로잇, 권한 상승, 횡이동, C2까지 kill chain 전체를 자율적으로 수행하는 Red Team용 AI 해킹 에이전트입니다. (Python, Apache-2.0, Star 7,681)

### 주요 기능
- **16개 전문 에이전트**: 정찰, 익스플로잇, 사후 침투, 취약점 연구, AD·Cloud·스마트 컨트랙트·리버싱 등 kill chain 단계별로 나뉩니다. 목표마다 새 컨텍스트 윈도우를 사용합니다.
- **OPPLAN 기반 공격 수행**: 오케스트레이터가 OPPLAN을 읽고 상황에 맞춰 피벗하거나 기법을 연계합니다.
- **인터랙티브 셸 지원**: tmux 세션과 프롬프트 자동 감지로 `msfconsole`, `sliver-client`, `evil-winrm` 같은 대화형 도구를 다룹니다.
- **Kali 샌드박스 격리**: `sandbox-net`과 `decepticon-net`을 분리했습니다. Neo4j 지식 그래프에 공격 체인을 저장합니다.
- **다양한 모델 지원**: eco/max/test 프로필과 fallback 체인을 제공합니다. Anthropic, OpenAI, Gemini, Ollama 등을 쓸 수 있습니다.

### 사용 시나리오
사내 승인을 받은 모의해킹, Red Team 훈련, 보안 연구에 쓸 수 있습니다. MCP 서버로 Claude Code·Codex에 연동하거나 `pip install decepticon` SDK로 자체 오케스트레이터를 만들 수도 있습니다. 공격 결과를 방어 개선으로 연결하는 "Offensive Vaccine" 루프도 계획 중입니다.

### 기술 스택
Python 기반이며 LangChain, LangGraph, Deep Agents, LiteLLM을 사용합니다. 인프라는 Docker Compose로 PostgreSQL, Neo4j, Skillogy를 띄우고, BloodHound CE, Sliver C2, REA/Ghidra는 `ops_start`로 필요할 때만 실행합니다. CLI/TUI는 Ink와 Bubble Tea로 만들었습니다.

### 주목 이유
XBOW validation-benchmarks에서 **102/104 (98.08%)** 를 기록했고, Strix, PentestGPT 등 다른 AI 펜테스트 에이전트와의 비교 자료도 공개했습니다. 단순 스캐너 래퍼가 아니라는 점을 내세웁니다. Trendshift에도 올랐습니다. AI 기반 자율 공격 에이전트가 주목받는 흐름 속에서 Rust로 전면 이식하고 데스크톱 앱을 준비 중이라는 로드맵도 관심을 끕니다.

### 실용성 평가
`curl` 설치 후 `decepticon onboard`로 바로 시작할 수 있고 문서도 충실합니다. 다만 Docker 환경이 필요하고 LLM API 비용이 듭니다. Rust 이식 때문에 현재 OSS CLI/TUI 구조가 바뀔 수 있으며, main의 일부 기능은 아직 미배포 상태입니다. **서면 승인을 받은 시스템에만** 사용해야 하며, 무단 사용은 불법입니다.

---

## 2. [RinDig/icm-architect](https://github.com/RinDig/icm-architect)

> Agent skill: design any process, idea, or problem into an ICM workspace (folder structure as agent architecture), or restructure an existing folder into one

- **Stars**: 7,091
- **Language**: Python
- **License**: MIT

### 한줄 요약
RinDig/icm-architect는 어떤 프로세스나 아이디어, 기존 폴더를 **ICM(Interpretable Context Methodology) 워크스페이스**로 설계하거나 재구조화해 주는 에이전트 스킬입니다. ICM은 폴더 구조를 에이전트 아키텍처로 쓰는 방법론입니다.

### 주요 기능
- **Build 모드**: 사용자가 설명한 작업에서 단계, 검증 항목, 고정 요소와 실행별 요소를 추출합니다. 그다음 가장 작은 형태의 워크스페이스를 스캐폴딩합니다.
- **Restructure 모드**: 기존 폴더, 레포, vault를 감사합니다. 파일을 catalog, contract, factory, product, dead로 분류하고 참조 관계를 파악합니다. 이전 맵을 승인받은 뒤 이전하고 검증합니다.
- **5가지 형태**: Pipeline, Record library, Knowledge bundle, Context map, System map이 있고 서로 중첩할 수 있습니다. 모두 sequence, shelf, catalog 세 가지 기본 요소로 구성됩니다.
- **단계별 check와 walk test**: 각 단계는 사람, 스크립트, 소형 모델 중 하나로 검증합니다. 메모리가 없는 에이전트가 파일만으로 상황을 파악하고 작업하고 보고할 수 있는지 최종 확인합니다.
- **보조 스크립트**: 링크와 경로 검증, 워크스페이스 그래프 시각화, 인덱스 생성, 인용문 출처 검증을 제공합니다.

### 사용 시나리오
- 반복 업무(리서치, 콘텐츠 제작 등)를 번호가 매겨진 단계별 폴더로 구조화해 단일 에이전트가 수행하게 할 때
- 어수선한 문서 vault나 레포를 에이전트가 탐색하기 쉬운 구조로 정리할 때
- 녹취록과 리서치 자료로 지식 번들을 만들고 인용문을 원문과 대조 검증할 때
- 사람이 폴더만 열어도 시스템 상태를 알 수 있어야 하는 협업 환경

### 기술 스택
- 언어: Python 3(표준 라이브러리만 사용). 스크립트는 선택 사항입니다.
- 형식: Agent Skills 오픈 포맷(`SKILL.md`, `references/`, `assets/templates/`, `scripts/`)
- 산출물은 순수 폴더와 markdown이고, 진입 파일은 `AGENTS.md`입니다. 특정 벤더에 종속되지 않습니다.
- 호환 에이전트: Codex, Gemini CLI, Hermes Agent, Claude Code, Cursor, GitHub Copilot 등

### 주목 이유
Star가 **7,091개**로 높습니다. 멀티 에이전트 프레임워크 대신 파일 구조와 markdown만으로 컨텍스트를 관리하자는 흐름과 맞닿아 있습니다. 같은 이름의 논문(arXiv 2603.16021)이 뒷받침하고, 여러 에이전트가 공통으로 쓰는 Agent Skills 표준의 확산도 관심을 키운 배경으로 보입니다.

### 실용성 평가
MIT 라이선스이고 폴더를 복사하면 바로 쓸 수 있어 도입 장벽이 낮습니다. 스크립트가 표준 라이브러리만 쓰므로 의존성 부담도 없습니다. 다만 결과물의 품질은 사용하는 모델의 이해도에 좌우되고, 방법론 자체가 비교적 새로워 장기 검증 사례는 부족합니다. 소규모에서 먼저 적용해 보고 확장하는 방식을 권합니다.

---

## 3. [gnekt/My-Brain-Is-Full-Crew](https://github.com/gnekt/My-Brain-Is-Full-Crew)

> Built by a PhD with ADHD who couldn't make any other Obsidian second brain stick. You dump thoughts in chat and 8 AI agents + 14 skills organize your vault, links, meetings, email and deadlines on Claude Code, Codex CLI, Antigravity CLI and OpenCode, in any language.

- **Stars**: 3,941
- **Language**: Shell
- **Topics**: adhd, agent-skills, ai-agents, antigravity, brain-dump, claude-code, codex-cli, knowledge-management, llm-agents, markdown, mcp, multi-agent, obsidian, opencode, para-method, personal-knowledge-management, pkm, productivity, second-brain, zettelkasten
- **License**: NOASSERTION

### 한줄 요약
My-Brain-Is-Full-Crew는 채팅에 생각을 던져 놓기만 하면 8개의 AI 에이전트와 14개의 스킬이 Obsidian(또는 일반 Markdown) vault의 노트 정리, 링크 연결, 회의록, 이메일, 마감일 관리를 대신해 주는 "세컨드 브레인" 자동화 도구입니다.

### 주요 기능
- **8개 전문 에이전트**: Architect(구조 설계), Scribe(노트 작성), Sorter(인박스 분류), Seeker(검색), Connector(위키링크·MOC), Librarian(유지보수), Transcriber(회의 전사), Postman(Gmail·Hey·Google Calendar 연동)
- **14개 스킬**: `/onboarding`, `/inbox-triage`, `/email-triage`, `/weekly-agenda`, `/deadline-radar`, `/vault-audit` 등
- **안전장치**: `confidence`와 `previous_location` 메타데이터, `Meta/agent-log.md` 기록으로 롤백을 지원하고, `private: true` 노트는 LLM 요약에서 제외
- **커스텀 에이전트**: `/create-agent`로 코드 없이 도메인 특화 에이전트 생성
- **다국어 지원**: 사용자가 쓰는 언어로 응답

### 사용 시나리오
논문, 회의, 이메일, 떠오르는 아이디어가 쌓여 폴더와 태그를 직접 관리하기 버거운 연구자나 ADHD 성향 사용자에게 맞습니다. 채팅에 메모를 던지면 자동으로 정리되고, 회의 녹음은 구조화된 노트로 바뀌며, 주간 일정과 마감일도 받아볼 수 있습니다. 기존 vault는 폴더명을 바꾸지 않고 매핑해서 사용할 수 있습니다.

### 기술 스택
- 언어: Shell(설치·업데이트 스크립트 `launchme.sh`, `updateme.sh`) 중심, 에이전트와 스킬은 Markdown 프롬프트
- 단일 소스(`agents/`, `skills/`, `hooks/`, `mcp/`)를 어댑터로 컴파일해 **Claude Code, Codex CLI, Antigravity CLI, OpenCode** 4개 플랫폼의 네이티브 파일을 생성
- 외부 연동: Google Workspace CLI(`gws`), Hey CLI, MCP(`@griches/apple-contacts-mcp`)
- `bash tests/run.sh`로 어댑터 단위 테스트와 다국어 트리거 eval 실행

### 주목 이유
Star가 3,941개에 이릅니다. 멀티 에이전트와 Agent Skills를 PKM(개인 지식관리)에 적용한 사례이고, 여러 CLI 에이전트 플랫폼을 동시에 지원한다는 점이 최근 흐름과 맞습니다. "정리를 직접 하지 않는 세컨드 브레인"이라는 개발자의 실제 사연도 공감을 얻고 있습니다.

### 실용성 평가
설치가 `git clone` 후 스크립트 한 번이라 진입 장벽이 낮고, 테스트와 롤백 장치가 있어 성숙도는 괜찮은 편입니다. 다만 다음 사항에 주의해야 합니다.
- 노트를 자동으로 수정하므로 vault 백업이 필수입니다.
- 라이선스가 GitHub 메타데이터에는 NOASSERTION으로, README에는 MIT로 표기되어 있어 확인이 필요합니다.
- 이메일·캘린더 연동은 별도 CLI 설정이 필요합니다.
- 의료·법률·금융 분야의 에이전트는 기여가 제한됩니다.

---

## 4. [okwasniewski/MiniSim](https://github.com/okwasniewski/MiniSim)

> MacOS menu bar app for launching iOS  and Android 🤖 emulators

- **Stars**: 3,219
- **Language**: Swift
- **Topics**: android, developer-tools, hacktoberfest, ios, menubar, menubar-app, swift, utilities
- **License**: MIT

### 한줄 요약
MiniSim은 macOS 메뉴 바에서 iOS 시뮬레이터와 Android 에뮬레이터를 바로 실행하고 관리할 수 있는 Swift/AppKit 기반 경량 유틸리티입니다. (MIT 라이선스, ⭐ 3,219)

### 주요 기능
- **iOS 시뮬레이터 관리**: 실행, 기기 UDID·이름 복사, 시뮬레이터 삭제
- **Android 에뮬레이터 관리**: Cold boot, 오디오 없이 실행(블루투스 헤드폰 끊김 방지), 접근성(a11y) 토글, 기기 이름·ADB id 복사
- **글로벌 단축키**: <kbd>⌥ + ⇧ + e</kbd>로 메뉴 호출
- **Accessibility API 기반 기기 포커스**와 실행 중인 기기 표시
- 기본 실행 플래그 설정, Raycast 확장 지원

### 사용 시나리오
React Native, Flutter, 네이티브 모바일 개발자가 Xcode나 Android Studio를 열지 않고 테스트 기기를 빠르게 띄울 때 유용합니다. 여러 기기를 오가며 UDID나 ADB id를 복사해 CLI 명령에 붙여넣거나, 사용하지 않는 시뮬레이터를 정리하는 작업에도 적합합니다. 또 Raycast 사용자는 런처에서 바로 기기를 실행할 수 있습니다.

### 기술 스택
- **언어/프레임워크**: Swift, AppKit (100% 네이티브)
- **내부 동작**: `xcrun`(iOS)과 Android SDK `emulator`(Android) 명령으로 기기 목록을 조회하고 실행
- **배포**: GitHub Releases, Homebrew Cask (`brew install --cask minisim`), Raycast 확장
- 메뉴 바 앱 구조로 메모리·CPU 부담이 작습니다.

### 주목 이유
모바일 개발 환경에서 무거운 IDE를 거치지 않고 개발 도구를 가볍게 쓰려는 흐름과 맞닿아 있습니다. 토픽에 `hacktoberfest`, `developer-tools`, `menubar-app`이 포함되어 있어 커뮤니티 기여가 활발하고, Raycast 연동으로 생산성 도구 사용자층까지 확장되고 있습니다. 다만 README만으로는 이번 주 star 증가량을 확인할 수 없습니다.

### 실용성 평가
- **즉시 사용 가능**: Homebrew 한 줄로 설치할 수 있고, 기능 범위가 명확하며 MIT 라이선스입니다.
- **성숙도**: 3천 star 이상이고 문서(`docs`)와 Raycast 확장이 있어 안정적인 편입니다.
- **주의점**: macOS 전용입니다. Xcode와 Android Studio(SDK)가 제대로 설치되어 있어야 동작하며, 포커스 기능은 macOS 접근성 권한이 필요합니다. 이미 IDE 중심으로 작업하는 개발자에게는 효용이 제한적일 수 있습니다.

---

## 5. [200ok-ch/organice](https://github.com/200ok-ch/organice)

> An implementation of Org mode without the dependency of Emacs - built for mobile and desktop browsers

- **Stars**: 2,713
- **Language**: JavaScript
- **Topics**: emacs, org-mode, productivity, progressive-web-app, project-management
- **License**: AGPL-3.0

### 한줄 요약
organice는 Emacs 없이 모바일·데스크톱 브라우저에서 Org mode 파일을 편집하고 Dropbox, GitLab, Forgejo, WebDAV와 동기화하는 백엔드 없는 PWA 프런트엔드 앱입니다.

### 주요 기능
- Emacs 없이 Org mode를 구현했습니다. 헤드라인, TODO, 테이블, 타임스탬프, Agenda, 검색, Task List, Refile, Capture Templates를 지원합니다.
- Dropbox, GitLab, Forgejo(Codeberg 등), WebDAV(Nextcloud, ownCloud 등)와 동기화합니다. Forgejo는 변경마다 커밋을 남깁니다.
- PWA와 IndexedDB 캐시로 오프라인에서도 편집할 수 있습니다. 변경분은 온라인이 되면 동기화되고, 서버 파일과 충돌하면 pull/push/취소 중에서 고를 수 있습니다.
- Solarized, One, Gruvbox, Smyck 등 라이트·다크 테마를 제공하며, OS의 `prefers-color-scheme` 설정을 따릅니다.
- 여러 파일을 대상으로 하는 기능을 파일별 설정으로 조정할 수 있습니다.

### 사용 시나리오
- 외출 중 스마트폰에서 할 일을 빠르게 캡처하거나 Agenda를 확인할 때 씁니다.
- Emacs를 쓰지 않는 사용자가 Org 형식으로 노트와 프로젝트를 관리할 때 씁니다.
- Docker나 정적 호스팅으로 직접 배포해, 데이터를 자기 백엔드에만 두는 프라이버시 중심 환경에서 씁니다.

### 기술 스택
- React, Redux, Parcel, Immutable.js로 만들었고 언어는 JavaScript입니다.
- 검색 문법은 pegjs로 만들었습니다.
- 테스트는 Jest, React Testing Library, Playwright E2E를 씁니다.
- Org 파서는 자체 구현입니다. 파싱 후 재출력해도 원본이 바뀌지 않는 것을 품질 목표로 두고 있습니다. 별도로 EBNF 기반 `org-parser`도 개발 중입니다.
- 배포는 Docker(포트 5000), FTP, Heroku를 지원하며, 라이선스는 AGPL-3.0입니다.

### 주목 이유
Star는 2,713개입니다. 로컬 우선과 셀프호스팅, 프라이버시를 중시하는 흐름 속에서 Org mode를 모바일로 가져온다는 점이 눈에 띕니다. 최근에는 Forgejo 백엔드와 IndexedDB 기반 오프라인 저장소 같은 기능이 추가됐습니다. 이를 보면 프로젝트가 활발히 유지보수되고 있다고 볼 수 있습니다. 다만 이번 주에 주목받은 구체적인 계기는 README만으로는 확인되지 않습니다.

### 실용성 평가
- 공개 인스턴스(organice.200ok.ch)가 있어 바로 써 볼 수 있습니다. 서버에 데이터를 저장하지 않고 분석 도구도 쓰지 않습니다.
- README에 따르면 1만 줄 규모의 파일도 문제없이 동작합니다.
- 알려진 제약이 있습니다. 첫 헤드라인 이전의 내용은 편집할 수 없고, 지원하는 in-buffer 설정이 제한적입니다. elisp 기반 커스터마이징도 지원하지 않습니다.
- 여러 기기에서 동시에 편집하면 충돌할 수 있으므로 버전 관리를 권장합니다.
- 셀프호스팅 Forgejo는 CORS 설정이 필요합니다.

---
