# Weekly OSS Radar - 2026-12-20

> Auto-generated on 2026-12-20 05:02 KST

---

## 1. [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)

> "Vibe-Trading: Your Personal Trading Agent"

- **Stars**: 40,597
- **Language**: Python
- **Topics**: ai-agent, algorithmic-trading, backtesting, fintech, llm, mcp, multi-agent, python, quantitative-finance, trading
- **License**: MIT

### 한줄 요약
HKUDS/Vibe-Trading은 백테스트, 페이퍼 트레이딩, 멀티 에이전트 리서치, 브로커 연동을 하나의 명령(`pip install vibe-trading-ai`)으로 LLM 에이전트에 부여하는 Python 기반 개인 트레이딩 에이전트 플랫폼입니다. 라이선스는 MIT입니다.

### 주요 기능
- **백테스트·Alpha Zoo**: 팩터 랭킹, 다음 시가 체결, 거래량 상한, 수수료·슬리피지 반영 (Backtest V2)
- **Paper/Shadow Account**: 실제 주문 없이 전략 성과를 추적하고 본인 매매일지와 비교
- **Desk(멀티 에이전트 리서치)**: 리드 에이전트가 전문가에게 작업을 배분하고 근거를 인용해 보고서 생성
- **브로커 연동**: IBKR, OpenAlgo 등 20개 커넥터, 읽기 전용 모드와 실행 내역 조회 지원
- **메모리·알림**: `~/.vibe-trading/memory/` 파일 기반 투자 논거 관리, Telegram/Discord/이메일 알림

### 사용 시나리오
개인 투자자가 매매일지를 전략으로 변환해 여러 시장에서 백테스트하거나, 미국 주식 팩터 포트폴리오를 Paper 계좌로 검증할 때 씁니다. 포트폴리오 비중 변화 알림, 낙폭 발생 시 자동 리서치, SEC 공시 분석 등 퀀트 리서치 업무에도 쓸 수 있습니다.

### 기술 스택
Python 3.11+, FastAPI 백엔드, React 19 프론트엔드를 사용합니다. CLI, REST API, MCP 서버를 모두 제공하며 25개 데이터 소스를 지원하는 로컬 데이터 게이트웨이가 있습니다. 에이전트 커널은 `thread.jsonl` 기반 재생 가능 세션 구조이고, 도구는 필요할 때 로딩합니다(16K 컨텍스트에서 입력 43% 절감). Swarm 코드는 Seatbelt, bwrap, Landlock 샌드박스에서 실행됩니다. 스킬은 87개입니다.

### 주목 이유
Star가 **40,597개**이고 GitHub topic 순위는 Backtesting 1위, Algorithmic Trading 3위, Quantitative Finance 4위입니다. 2026-12-19에 v0.1.21을 릴리스했고 12월 한 달간 거의 매일 기능을 업데이트했습니다. AI 에이전트와 핀테크 결합 트렌드를 타고 있으며 arXiv 기술 보고서(2611.24845)도 공개했습니다.

### 실용성 평가
PyPI로 바로 설치할 수 있고 문서와 릴리스 관리가 활발해 성숙도가 높습니다. 다만 변경이 매우 빠르고 v0.1.x 단계라 하위 호환성이 깨질 수 있습니다. 세션 업그레이드 전에는 `~/.vibe-trading/sessions` 백업이 필요합니다. 자동 실행은 LLM 비용을 발생시키고, 실거래 연동은 권한과 리스크를 신중히 설정해야 합니다. 백테스트 결과는 투자 판단의 근거가 될 수 없고 생존 편향 등 한계가 있습니다. Desk는 아직 프리뷰입니다.

---

## 2. [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)

> HexStrike AI MCP Agents is an advanced MCP server that lets AI agents (Claude, GPT, Copilot, etc.) autonomously run 150+ cybersecurity tools for automated pentesting, vulnerability discovery, bug bounty automation, and security research. Seamlessly bridge LLMs with real-world offensive security capabilities.

- **Stars**: 15,637
- **Language**: Python
- **Topics**: 0x4m4, ai, ai-agents, ai-cybersecurity, ai-hacking, ai-penetration-testing, ai-security-tool, artificial-intelligence, ctf-tools, generative-ai, hexstrike, kali-linux, kali-tools, llm, llm-integration, mcp, mcp-server, mcp-tools, pentesting, pentesting-tools
- **License**: MIT

### 한줄 요약
HexStrike AI는 Claude, GPT, Copilot 같은 LLM 에이전트가 MCP(Model Context Protocol)를 통해 150개 이상의 보안 도구를 자율적으로 실행하게 해 주는 침투 테스트 자동화 서버입니다. 현재 star는 15,637개이고 MIT 라이선스입니다.

### 주요 기능
- **150+ 보안 도구 통합**: Nmap, Nuclei, SQLMap, Ghidra, Hashcat, Prowler 등을 네트워크, 웹, 클라우드, 바이너리, CTF, OSINT 영역으로 나누어 제공합니다.
- **12+ 자율 AI 에이전트**: IntelligentDecisionEngine, BugBountyWorkflowManager, CTFWorkflowManager, CVEIntelligenceManager, AIExploitGenerator 등이 있습니다.
- **지능형 의사결정 엔진**: 대상 분석, 도구 선택, 파라미터 최적화, 공격 체인 탐색을 맡습니다.
- **Browser Agent**: Selenium 기반 headless Chrome으로 DOM 분석, 스크린샷, 트래픽 모니터링을 수행합니다.
- **운영 기능**: 스마트 캐싱, 프로세스 관리 API, 실시간 대시보드, 오류 복구 기능이 있습니다.

### 사용 시나리오
허가받은 침투 테스트, 버그 바운티 정찰 자동화(서브도메인 열거, 취약점 스캔), CTF 문제 풀이, 클라우드·컨테이너 보안 점검, 보안 리포트 생성에 쓸 수 있습니다. Claude Desktop, Cursor, VS Code Copilot, Roo Code 등 MCP 클라이언트에서 `hexstrike_mcp.py`를 연결해 사용합니다.

### 기술 스택
Python 3.8+ 기반입니다. `hexstrike_server.py`는 기본 포트 8888에서 Flask 방식의 REST API(`/api/command`, `/api/intelligence/*` 등)를 제공합니다. `hexstrike_mcp.py`는 FastMCP로 이 API를 감싸는 브리지입니다. 실제 보안 도구는 서버에 별도로 설치해야 하며, Kali Linux 환경이 권장됩니다.

### 주목 이유
"LLM 에이전트 + MCP + 공격적 보안"이라는 흐름에 맞는 프로젝트입니다. AI 해킹 자동화에 대한 관심과 논쟁이 커지면서 15,000개 이상의 star를 모았습니다. 또 v7.0(250+ 도구, Docker, 데스크톱 클라이언트) 출시 예고도 관심을 끌고 있습니다.

### 실용성 평가
설치는 간단하지만 개별 보안 도구를 직접 설치해야 하므로 준비 작업이 많습니다. README의 성능 수치(탐지율 98.7%, 오탐률 2.1%, 최대 144배 속도 향상)는 근거와 검증 방법이 없는 마케팅성 수치라 그대로 믿기 어렵습니다. 보안 면에서는 AI가 임의 명령을 실행할 수 있으므로 격리된 VM에서 써야 하고, 서버 인증도 기본으로 제공되지 않습니다. 허가받은 대상에만 사용해야 하며, 법적·윤리적 책임이 따릅니다.

---

## 3. [seemoo-lab/openhaystack](https://github.com/seemoo-lab/openhaystack)

> Build your own 'AirTags' 🏷 today! Framework for tracking personal Bluetooth devices via Apple's massive Find My network.

- **Stars**: 14,886
- **Language**: Swift
- **Topics**: airtag, apple, bluetooth, find-my, location-tracker, macos, microbit, offline-finding, reverse-engineering
- **License**: AGPL-3.0

### 한줄 요약
OpenHaystack은 직접 만든 Bluetooth 기기(micro:bit, ESP32, Linux 등)를 Apple의 Find My 네트워크로 추적할 수 있게 해 주는, TU Darmstadt SEEMOO 연구소의 오픈소스 프레임워크입니다. 14,886 star를 받았고 Swift로 작성됐습니다.

### 주요 기능
- 자체 "AirTag" 제작: P-224 타원곡선 키 쌍을 생성합니다. 개인키는 macOS 키체인에 저장하고, 공개키는 기기에 배포합니다.
- macOS 앱에서 위치 보고서를 내려받아 복호화한 뒤, 지도에 가장 최근 위치를 표시합니다.
- 펌웨어 배포를 지원합니다. nRF51(micro:bit v1)과 ESP32는 앱에서 바로 배포할 수 있고, Linux HCI는 스크립트로 배포합니다.
- OpenHaystack Mobile(Flutter, Android/iOS)을 제공합니다. 단, 위치 조회에는 Mac에서 돌리는 프록시 서버가 필요합니다.
- Apple Mail 플러그인이 Mail의 entitlement를 이용해 비공개 API로 위치 보고서를 받아옵니다.

### 사용 시나리오
열쇠고리나 가방에 micro:bit 또는 ESP32를 붙여 분실 방지용 추적 태그로 씁니다. 노트북 같은 Bluetooth 기기에 통합해 위치를 추적할 수도 있습니다. 보안·프라이버시 연구자가 Find My 오프라인 파인딩의 동작을 실험하는 용도로도 쓸 수 있습니다.

### 기술 스택
- 언어: macOS 앱은 Swift, 모바일 앱은 Flutter(Dart), 펌웨어는 C 계열입니다.
- 암호: BLE 광고로 공개키를 송출하면 주변 iPhone이 이 공개키로 위치를 암호화해 Apple 서버에 업로드합니다. 보고서는 종단간 암호화되어 있어 개인키 없이는 복호화할 수 없습니다.
- 라이선스: AGPL-3.0.

### 주목 이유
AirTag 같은 서드파티 추적 태그에 대한 관심과 Find My 네트워크 개방 논의 속에서 다시 주목받고 있습니다. 근거가 된 논문은 PoPETs 2021에 실렸고, CVE-2020-9986 취약점 발견으로 이어졌습니다. 14,886 star로 이 분야의 대표 프로젝트입니다.

### 실용성 평가
- 성숙도: README가 직접 "실험적이고 미완성"이라고 밝힙니다. 요구 사양은 macOS 11(Big Sur)입니다.
- 설치 부담: 설치할 때 Gatekeeper를 일시적으로 해제해야 하고(`spctl --master-disable`), 비공개 API에 의존합니다. 따라서 Apple 정책 변경 시 동작이 깨질 수 있습니다.
- 프라이버시 위험: 펌웨어가 고정 공개키를 송출합니다. 그래서 주변 기기가 이 태그를 추적할 수 있고, 악용 가능성도 있습니다.
- 운영 환경: 프로덕션이 아니라 연구·취미용으로 쓰는 것이 적합합니다.

---

## 4. [KettuAI/Kettu](https://github.com/KettuAI/Kettu)

> Beauty is productivity. Claude Code, Codex, OpenCode, Pi and 40+ more coding agents, side by side in one window.

- **Stars**: 1,522
- **Language**: TypeScript
- **Topics**: agent-client-protocol, agentic-coding, ai-agents, ai-coding, claude-code, codex, coding-agents, desktop-app, developer-tools, gemini-cli, gui, linux, macos, mcp, opencode, productivity, windows
- **License**: AGPL-3.0

### 한줄 요약
Kettu는 Claude Code, Codex, OpenCode, Pi 등 51개 코딩 에이전트를 한 창에서 나란히 실행하고 관리하는 데스크톱 워크벤치(TypeScript, AGPL-3.0, ★1,522)입니다.

### 주요 기능
- **멀티 에이전트 통합**: 기존 CLI와 구독, 커스텀 API provider를 재사용합니다. 최대 9개 분할 패널을 지원하고, Git worktree 자동 생성, 컨텍스트 hand-off, fork, 실행 중 steering도 제공합니다.
- **승인 및 구조화된 결정**: 구문 강조된 파일 diff와 위험 명령어를 실행 전에 검토합니다. 에이전트의 다단계 질문에는 카드 형태로 답합니다.
- **통합 사이드 패널**: 파일, diff, Git, 세션별 터미널, 세션 보드, 사이드 채팅, 아티팩트(문서·슬라이드·PDF·Office 미리보기)를 한곳에서 봅니다. 내장 브라우저와 모바일 기기 제어, computer use도 포함합니다.
- **Workflows, Routines, Marketplace**: 사람 검토 게이트가 있는 멀티 에이전트 플로우차트와 반복 작업 스케줄링을 지원합니다. 플러그인, 스킬, MCP 서버를 Marketplace에서 설치해 모든 에이전트가 공유합니다.
- **모바일·웹 원격 접속**: iOS, Android, HarmonyOS, `app.kettu.sh`에서 접속하며, LAN, SSH, self-hosted relay로 종단간 암호화(E2EE) 통신을 합니다.

### 사용 시나리오
여러 코딩 에이전트의 결과를 나란히 비교하거나, 병렬 작업을 worktree로 분리해 진행할 때 유용합니다. 원격 개발 서버나 Docker 환경의 에이전트를 휴대폰에서 승인·모니터링하는 용도로도 쓸 수 있습니다.

### 기술 스택
TypeScript 기반 Electron형 데스크톱 앱으로 보이며, macOS, Windows, Linux를 지원합니다. Claude Code, Codex, OpenCode, Pi, Cline, DeepSeek Harness, ZCode는 네이티브로 연동합니다. 나머지 44개는 Agent Client Protocol(ACP)로 연동합니다. 헤드리스 daemon과 Docker 이미지가 있고, Go로 작성된 relay 서버가 있습니다. 모바일은 SwiftUI와 Kotlin으로 작성된 네이티브 앱입니다.

### 주목 이유
코딩 에이전트가 난립하면서 이를 하나의 UI로 묶는 "에이전트 오케스트레이션 GUI"의 수요가 커졌습니다. 51개 에이전트 지원, ACP·MCP 표준 활용, 모바일과 E2EE 원격 제어가 차별점입니다. 개발 생태계가 활발해 기여자가 100명 이상입니다.

### 실용성 평가
macOS는 서명과 공증이 되어 있고 Homebrew로 설치할 수 있어 바로 쓸 수 있습니다. Windows 설치 파일은 서명되지 않았고, iOS는 TestFlight 베타 단계입니다. 대화 telemetry는 없지만, 다운로드 통계는 버전, OS, 지역, IP를 수집합니다. 라이선스가 AGPL-3.0이므로 사내 수정 배포 시 주의가 필요하며, 스폰서 광고가 README에 포함되어 있습니다.

---

## 5. [furybee/chrome-tab-modifier](https://github.com/furybee/chrome-tab-modifier)

> Tabee: rename, re-icon, pin, group and mute Chrome tabs automatically with URL rules. Free and open source.

- **Stars**: 707
- **Language**: TypeScript
- **Topics**: browser, browser-extension, browser-extensions, chrome, chrome-extension, chrome-extensions, favicon, open-source, productivity, rename-tabs, tab-groups, tab-manager, tabs
- **License**: MIT

### 한줄 요약
Tabee(구 Tab Modifier)는 URL 규칙에 따라 Chrome 탭의 제목·아이콘·고정·그룹·음소거 등을 자동으로 바꿔 주는 무료 MIT 오픈소스 확장 프로그램입니다.

### 주요 기능
- **탭 이름 변경**: `{title}`, CSS 선택자, URL·제목 캡처 그룹(`$1`, `@1`)을 지원합니다. 우클릭 "Rename Tab"으로 빠르게 바꿀 수도 있습니다.
- **아이콘 변경**: 색상 bullet, Chrome 아이콘, emoji, 이미지 URL, 붙여넣은 이미지를 쓸 수 있습니다.
- **탭 자동 제어**: 자동 pin, 탭 그룹 지정, 음소거, 닫기 방지, 중복 탭 닫기(Unique)를 지원합니다.
- **부가 기능**: Tab Hive(비활성 탭 자동 종료·복원), Spot Search(`Alt+Shift+E`), 창 병합, 경량 모드, JSON 가져오기/내보내기가 있습니다.
- **매칭 방식**: contains, starts with, ends with, exact, regex를 지원하며, ReDoS 위험 패턴은 차단합니다.

### 사용 시나리오
웹 개발자가 localhost, staging, production 탭을 `[LOCAL]`, `[STAGING]`, `[PROD]` 접두사와 색상 아이콘으로 구분할 때 씁니다. Gmail이나 문서 탭을 항상 pin하거나, YouTube를 자동 음소거하거나, GitHub 저장소 탭에 `repo by user` 정보를 붙이는 데도 쓸 수 있습니다. Workona나 OneTab 같은 세션 관리자와 함께 써도 됩니다. 복원된 탭에 규칙이 다시 적용되기 때문입니다.

### 기술 스택
- 언어는 TypeScript입니다.
- Node 20+ 기반으로 빌드하며 `.nvmrc`는 24입니다.
- Chrome 확장 구조(content script, `chrome.storage.local`)를 씁니다.
- CI에서 ClamAV, Gitleaks, 의존성 감사, 테스트 커버리지를 검사합니다.
- 규칙은 "처음 일치한 규칙" 하나만 적용하는 단순한 규칙 기반 설계입니다.

### 주목 이유
Tab Modifier에서 Tabee로 리브랜딩하면서 Tab Hive, Spot Search, 창 병합 같은 기능을 추가했고, 7개 언어 웹사이트와 가이드도 정비했습니다. 현재 Star는 707개입니다. Chrome Web Store 사용자는 약 6,000명이고 평점은 4.9/5(39개 평가)입니다. 탭 과부하와 생산성 도구, 개인정보를 수집하지 않는 로컬 중심 도구에 대한 관심이 배경으로 보입니다.

### 실용성 평가
Chrome Web Store에서 바로 설치할 수 있고 계정·광고·유료 플랜이 없어, 즉시 쓸 수 있는 성숙도 높은 도구입니다. 다만 다음 제약이 있습니다.
- `chrome://` 페이지에서는 동작하지 않고, `file://`은 별도 권한을 허용해야 합니다.
- 로컬 아이콘 경로를 쓸 수 없습니다.
- 모든 사이트 접근 권한이 필요합니다.
- 기기 간 규칙 동기화가 없어 수동으로 내보내고 가져와야 합니다.
- Firefox와 Safari는 지원하지 않고, Edge와 Opera는 정식 지원이 아직입니다.

---
