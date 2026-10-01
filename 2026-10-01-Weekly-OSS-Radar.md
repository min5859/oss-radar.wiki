# Weekly OSS Radar - 2026-10-01

> Auto-generated on 2026-10-01 20:03 KST

---

## 1. [earendil-works/pi](https://github.com/earendil-works/pi)

> AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI

- **Stars**: 111,086
- **Language**: TypeScript
- **License**: MIT

### 한줄 요약
Pi(Pi Agent Harness)는 TypeScript로 작성된 멀티 프로바이더 LLM API, 에이전트 런타임, TUI, 코딩 에이전트 CLI를 아우르는 AI 에이전트 툴킷이다.

### 주요 기능
- **@earendil-works/pi-ai**: OpenAI, Anthropic, Google 등 여러 LLM 프로바이더를 통합한 단일 API 제공
- **@earendil-works/pi-agent-core**: 툴 호출(tool calling)과 상태 관리를 지원하는 에이전트 런타임
- **@earendil-works/pi-coding-agent**: 터미널에서 바로 쓸 수 있는 자가 확장형(self-extensible) 인터랙티브 코딩 에이전트 CLI
- **@earendil-works/pi-tui**: 차등 렌더링(differential rendering)을 지원하는 터미널 UI 라이브러리
- 그 외 chord(애플리케이션 구성 런타임), pi-durable(대화·작업·문서 런타임), pi-telemetry(벤더 중립 텔레메트리) 등 모노레포 내 다수 패키지 제공

### 사용 시나리오
개발자가 로컬 터미널에서 LLM 기반 코딩 에이전트를 직접 실행해 코드 작성·리팩터링·디버깅을 자동화하고 싶을 때, 또는 자체 AI 에이전트 제품을 만들며 멀티 프로바이더 LLM 호출과 에이전트 루프를 처음부터 구현하지 않고 재사용하고 싶을 때 활용할 수 있다. Slack/챗 자동화가 필요하면 자매 프로젝트 `pi-chat`과 연계 가능하다.

### 기술 스택
- 언어: TypeScript, npm 모노레포 구조(패키지별 분리: ai, agent, coding-agent, tui, durable, telemetry, chord)
- 빌드/테스트: `npm run build`, `npm run check`(lint/format/type check), `test.sh`
- 라이선스: MIT
- 공급망 보안 강화: 의존성 정확 버전 고정(`save-exact`), `min-release-age=2`, lockfile 보호, `npm ci --ignore-scripts`, `npm audit signatures` 등 npm 공급망 공격 대응 체계를 상세히 구축

### 주목 이유
111,086개의 star를 보유한 대형 프로젝트로, 자체 호스팅 가능한 코딩 에이전트 CLI를 npm 패키지(`@earendil-works/pi-coding-agent`)로 공개하며 빠르게 생태계를 확장 중이다. 특히 npm 공급망 보안에 대한 매우 구체적이고 체계적인 정책(의존성 핀 고정, lockfile 보호, 서명 검증)을 공개해 공급망 공격이 빈번한 현재 트렌드와 맞닿아 있고, 오픈소스 에이전트 세션 데이터를 Hugging Face에 공개 공유하는 커뮤니티 활동도 눈에 띈다.

### 실용성 평가
`npm install`만으로 설치해 즉시 사용할 수 있고, 공식 standalone 바이너리 빌드 스크립트까지 제공해 실무 적용 장벽이 낮다. 다만 README에 명시된 대로 **기본 권한 시스템(파일시스템·프로세스·네트워크 격리)이 없어** 실행 사용자의 권한으로 그대로 동작하므로, Docker/Gondolin/OpenShell 등 별도 샌드박싱 없이 프로덕션이나 민감한 환경에서 쓰기엔 주의가 필요하다. 신규 기여자의 이슈/PR이 기본적으로 자동 종료되는 등 커뮤니티 운영 정책도 다소 엄격한 편이다.

---

## 2. [openbq-org/OpenBB](https://github.com/openbq-org/OpenBB)

> Open Data Platform for analysts, quants and AI agents.

- **Stars**: 73,730
- **Language**: Python
- **Topics**: ai, crypto, derivatives, economics, equity, finance, fixed-income, machine-learning, openbb, options, python, quantitative-finance, stocks
- **License**: NOASSERTION

### 한줄 요약
OpenBB(Open Data Platform, ODP)는 분산된 금융·경제 데이터를 한 번만 연결하면 Python, Excel, REST API, MCP 서버 등 여러 환경에서 동시에 소비할 수 있게 해주는 오픈소스 데이터 통합 레이어입니다.

### 주요 기능
- **Connect once, consume everywhere**: 하나의 데이터 연동으로 Python 환경, OpenBB Workspace/Excel, AI 에이전트용 MCP 서버, REST API에 동시 노출
- `pip install openbb` 설치 후 `obb.equity.price.historical("AAPL")` 같은 간단한 호출로 주식·암호화폐·파생상품·경제지표·채권 등 데이터를 DataFrame으로 즉시 조회
- `openbb-api` 명령으로 FastAPI(Uvicorn) 기반 로컬 백엔드 서버 구동 가능 (`127.0.0.1:6900`)
- `openbb-cli`로 커맨드라인에서 데이터 조회 지원
- OpenBB Workspace(엔터프라이즈 UI)와 연동해 애널리스트용 시각화 대시보드 및 AI 에이전트 통합 지원

### 사용 시나리오
퀀트·애널리스트가 여러 유료/공공 데이터 소스를 각각 따로 연동하지 않고 하나의 통합 인터페이스로 주가, 옵션, 채권, 경제 지표를 조회해 리서치 노트북이나 백테스트 파이프라인을 구축할 때, 또는 AI 코파일럿·리서치 대시보드에 실시간 금융 데이터를 연결할 때 유용합니다.

### 기술 스택
- 언어: Python (3.10~3.14 지원)
- 아키텍처: FastAPI/Uvicorn 기반 API 서버 + 모듈형 데이터 커넥터 구조
- 배포: PyPI 패키지(`openbb`, `openbb-cli`), Dev Containers·Codespaces·Google Colab 환경 지원
- 라이선스: Apache License 2.0

### 주목 이유
73,730개의 star를 보유한 대형 핀테크 오픈소스 프로젝트로, 기존 "OpenBB Terminal" 중심에서 AI 에이전트 시대에 맞춰 MCP 서버 통합과 "데이터 플랫폼(ODP)"으로 포지셔닝을 전환한 점이 금융 AI 에이전트 생태계 확장 흐름과 맞물려 재조명받고 있습니다.

### 실용성 평가
`pip install openbb`만으로 즉시 사용 가능할 정도로 성숙도가 높고 PyPI 패키지로 안정적으로 배포되지만, README에 명시된 바와 같이 데이터 정확성에 대한 보증이 없고 실거래 활용 시 리스크 고지가 있어 투자 의사결정에는 별도 검증이 필요합니다. 라이선스가 `NOASSERTION`으로 표기되어 있으나 실제로는 Apache 2.0이므로 상업적 활용 전 라이선스 조건을 재확인하는 것이 좋습니다.

---

## 3. [HunxByts/GhostTrack](https://github.com/HunxByts/GhostTrack)

> Useful tool to track location or mobile number

- **Stars**: 16,322
- **Language**: Python
- **Topics**: cybersecurity, fyp, hacking, hacking-tool, indonesia, information, information-gathering, ip-geolocation, linux, osint, osint-python, osint-tool, pentesting, phone-number, python, python-hacking, termux, termux-hacks, termux-tool

### 한줄 요약
GhostTrack은 IP 주소, 휴대폰 번호, 사용자명을 통해 위치 및 신상 정보를 추적하는 Python 기반 OSINT(정보 수집) 도구입니다.

### 주요 기능
- **IP Tracker**: IP 주소 기반 위치 추적, `seeker` 도구와 연동해 타겟 IP 확보 가능
- **Phone Tracker**: 휴대폰 번호로 통신사, 지역 등 관련 정보 조회
- **Username Tracker**: 소셜 미디어상의 사용자명으로 계정 정보 검색
- 메뉴 기반의 간단한 CLI 인터페이스 제공
- Linux(Debian 계열)와 Termux(안드로이드) 환경 모두 지원

### 사용 시나리오
보안 연구원이나 침투 테스트(pentesting) 수행자가 OSINT(공개 정보 수집) 조사 과정에서 특정 IP, 전화번호, 소셜 계정에 대한 기초 정보를 빠르게 수집할 때 활용됩니다. 사이버보안 교육, CTF 실습, 모바일 환경(Termux)에서의 해킹 학습용 도구로도 자주 사용됩니다.

### 기술 스택
- **언어**: Python 3
- **의존성**: `requirements.txt`로 관리되는 외부 패키지 (pip3 설치)
- **아키텍처**: 단일 스크립트(`GhostTR.py`) 기반 메뉴형 CLI 구조, 외부 OSINT 도구(`seeker`)와의 선택적 연동 지원
- 설치 방법은 Linux(`apt-get`)와 Termux(`pkg`) 두 가지로 안내

### 주목 이유
**16,322개**의 star를 보유하며, `osint`, `hacking-tool`, `termux`, `information-gathering` 등 보안·해킹 커뮤니티에서 꾸준히 인기 있는 토픽을 다수 포함합니다. 최신 버전은 `2.2`로, 특히 인도네시아(`indonesia`) 지역 보안 커뮤니티와 FYP(졸업과제, `fyp`) 프로젝트에서 많이 참조되며, 설치가 간단해 Termux 기반 모바일 해킹 학습 수요와 맞물려 꾸준한 관심을 받고 있습니다.

### 실용성 평가
설치 및 사용법이 매우 간단해 **즉시 실행 가능**하지만, README가 짧고 코드 내부 구조나 API 상세 설명이 부족해 성숙도는 중간 수준입니다. 라이선스 정보가 명시되어 있지 않아 상업적 활용 시 주의가 필요합니다. 또한 OSINT/추적 도구 특성상 **합법적 범위 내 사용**(본인 소유 자산 점검, 승인된 침투테스트 등)으로 한정해야 하며, 타인에 대한 무단 추적은 법적 문제를 야기할 수 있습니다.

---

## 4. [NVIDIA/OpenShell](https://github.com/NVIDIA/OpenShell)

> OpenShell is the safe, private runtime for autonomous AI agents.

- **Stars**: 13,918
- **Language**: Rust
- **License**: Apache-2.0

### 한줄 요약
NVIDIA가 공개한 OpenShell은 자율 AI 에이전트가 파일·네트워크·API에 접근할 때 커널 수준 샌드박싱과 정책 기반 통제로 안전하게 실행할 수 있게 해주는 Rust 기반 런타임입니다.

### 주요 기능
- 커널 레벨 격리: 에이전트별 샌드박스에서 파일 접근, 시스템 콜, 네트워크 연결을 커널 단계에서 통제
- 정책(Policy) 기반 권한 선언: 각 에이전트가 접근 가능한 리소스를 명시적으로 선언하고 강제
- 자격증명(Credential) 보호: 에이전트는 실제 크리덴셜을 볼 수 없으며, 승인된 엔드포인트로 가는 요청에만 자동 주입
- 정책 변경 사전 검증(Formal Verification): 새 정책이 승인되기 전 위험한 권한 확장(예: 새 호스트 접근, 새 API 호출)을 자동 탐지해 사람 검토를 요구
- Python, TypeScript, Go, Rust용 SDK 및 Kubernetes/Helm 배포 지원, CLI 설치형 Agent Skills 제공

### 사용 시나리오
자율 코딩 에이전트(OpenCode 등)에게 파일 읽기, 패키지 설치, API 호출 권한을 부여해야 하지만 전체 시스템 접근은 막아야 하는 경우, 또는 다수의 AI 에이전트 플릿을 운영하면서 각 에이전트의 네트워크·자격증명 접근을 세밀하게 통제하고 감사해야 하는 엔터프라이즈/인프라 환경에 적합합니다.

### 기술 스택
- 주 언어: Rust (게이트웨이, 슈퍼바이저, 샌드박스 커널 제어 구현)
- 지원 플랫폼: Linux, macOS(Apple Silicon), Windows(WSL2, 실험적) — Docker/Podman 또는 호스트 가상화 필요
- 아키텍처: 게이트웨이(제어 플레인) - 슈퍼바이저 - 샌드박스 3계층 구조, Kubernetes Helm 배포 지원(CNI의 NetworkPolicy 강제 필요)
- 배포 형태: PyPI(`openshell`), npm, Go module, Cargo crate 등 멀티 언어 SDK 제공

### 주목 이유
NVIDIA가 공식적으로 공개한 프로젝트로, "AI 에이전트 보안/샌드박싱"이라는 급부상 트렌드를 정면으로 다룹니다. 13,918 stars를 확보하며 빠르게 주목받고 있고, 최근 0.1.x 버전에서 새로운 격리 프리미티브와 확장 API를 추가하며 안정적 릴리스 체계를 갖추기 시작했다는 점이 커뮤니티 관심을 끌고 있습니다.

### 실용성 평가
설치 스크립트(`curl ... | sh`)와 CLI, Quickstart 문서가 잘 갖춰져 있어 바로 체험 가능하지만, 아직 0.1.x 초기 버전으로 API/정책 포맷이 변경될 가능성이 있어 프로덕션 적용 전 신중한 검증이 필요합니다. Apache-2.0 라이선스로 상업적 사용에 제약이 적고, NVIDIA가 익명 텔레메트리를 기본 수집(옵트아웃 가능)한다는 점은 보안 민감 환경에서 확인이 필요합니다.

---

## 5. [cursor/plugins](https://github.com/cursor/plugins)

> Cursor plugin specification and official plugins

- **Stars**: 9,297
- **Language**: TypeScript

### 한줄 요약
Cursor 에디터용 공식 플러그인(스킬·규칙·MCP 연동) 모음과 그 사양을 정의하는 마켓플레이스 레포지토리입니다.

### 주요 기능
- 80개 이상의 공식 플러그인 제공: 개발자 도구(Thermos, Ralph Loop, Orchestrate 등)부터 Gmail, GitHub, Salesforce, Coinbase 등 다양한 SaaS 연동까지 포함
- 각 플러그인은 `.cursor-plugin/plugin.json` 매니페스트를 가진 독립 디렉토리 구조
- `skills/`(SKILL.md), `rules/`(.mdc), `mcp.json` 등 표준화된 플러그인 구성 요소 지원
- `create-plugin` 플러그인을 통한 신규 플러그인 스캐폴딩·검증 기능
- 루트의 `marketplace.json`이 전체 플러그인을 통합 관리

### 사용 시나리오
Cursor 에이전트에 특화 기능을 추가하고 싶을 때 활용합니다. 예를 들어 PR 리뷰 캔버스로 diff를 시각화하거나, Google Workspace·Slack 유사 도구(Teams, SharePoint)와 연동해 문서·이메일 작업을 자동화하거나, Salesforce·HubSpot 등 CRM 데이터를 에이전트가 직접 조회·갱신하도록 구성하는 등 업무 자동화 전반에 적용 가능합니다.

### 기술 스택
언어는 TypeScript 기반이며, 각 플러그인은 MCP(Model Context Protocol) 서버 정의(`mcp.json`)와 Cursor 전용 규칙 파일(.mdc), 스킬 정의(SKILL.md)로 구성된 모듈형 아키텍처를 취합니다. 전체 구조는 "멀티 플러그인 마켓플레이스" 패턴으로, 루트 매니페스트가 하위 플러그인들을 인덱싱합니다.

### 주목 이유
약 9,297개의 star를 보유하며, Cursor 공식 팀과 Eric Zakariasson, Lauren Tan 등 활발한 기여자들이 지속적으로 플러그인을 추가하고 있습니다. AI 코딩 에이전트 생태계 확장의 핵심 축으로, Grok 음성 기능이나 금융(Robinhood, Coinbase), HR(Ashby, Workable) 등 폭넓은 SaaS 연동이 빠르게 늘어나는 트렌드를 보여줍니다.

### 실용성 평가
Cursor 사용자라면 마켓플레이스에서 즉시 설치해 바로 쓸 수 있는 완성도 높은 공식 플러그인들이며, 각 플러그인에 README·CHANGELOG·LICENSE가 포함되어 유지보수 상태도 양호합니다. 다만 Cursor 에디터 생태계에 종속적이므로 타 IDE에서는 활용이 불가능하며, third-party SaaS 연동은 각 서비스의 API 키·인증 설정이 필요합니다.

---
