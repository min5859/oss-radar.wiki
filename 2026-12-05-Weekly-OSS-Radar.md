# Weekly OSS Radar - 2026-12-05

> Auto-generated on 2026-12-05 05:02 KST

---

## 1. [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin)

> Bitcoin Core integration/staging tree

- **Stars**: 90,977
- **Language**: C++
- **Topics**: bitcoin, c-plus-plus, cryptocurrency, cryptography, p2p
- **License**: MIT

### 한줄 요약
Bitcoin Core는 Bitcoin P2P 네트워크에 연결해 블록과 트랜잭션을 완전 검증하는 레퍼런스 풀노드 소프트웨어로, 지갑과 GUI도 선택적으로 포함합니다.

### 주요 기능
- Bitcoin P2P 네트워크에서 블록과 트랜잭션을 내려받아 전체 검증(full validation)
- 지갑 기능 내장(선택 빌드)
- Qt 기반 GUI 제공(선택 빌드, GUI는 별도 `bitcoin-core/gui` 저장소에서 개발)
- C++ 유닛 테스트(`ctest`)와 Python 기반 회귀·통합 테스트(`test_runner.py`)
- Transifex를 통한 번역 관리

### 사용 시나리오
- 제3자를 신뢰하지 않고 직접 풀노드를 운영해 거래를 검증하려는 개인이나 기업
- 거래소, 결제 서비스, 지갑 서비스의 백엔드 노드
- 프로토콜 연구, 합의 규칙 분석, 오픈소스 기여와 코드 리뷰
- 바로 쓰려면 소스 빌드 대신 https://bitcoincore.org/en/download/ 의 바이너리를 받으면 됩니다.

### 기술 스택
- 언어: C++ (테스트 도구는 Python)
- 빌드: CMake 기반(`build/` 디렉터리, `ctest` 사용)
- 구조: P2P 네트워킹, 합의 검증, 지갑, GUI가 모노트리 구조로 한 저장소에 통합됨
- CI: Windows, Linux, macOS에서 모든 PR을 테스트
- 토픽: cryptography, p2p, cryptocurrency
- 라이선스: MIT

### 주목 이유
README에는 이번 주 급부상한 특정 이슈가 없습니다. 다만 Stars가 90,977개로, 암호화폐 분야 최대 규모의 오픈소스입니다. 암호화폐 시장과 자기 수탁(self-custody), 풀노드 운영에 대한 관심이 이어지면서 꾸준히 주목받는 것으로 보입니다. 이번 주의 구체적 트렌드는 README만으로는 확인할 수 없습니다.

### 실용성 평가
- 성숙도: 매우 높음. 사실상 Bitcoin의 표준 구현체입니다.
- 사용: 공식 릴리스 태그나 바이너리를 쓰는 것이 안전합니다. `master` 브랜치는 정기적으로 빌드·테스트되지만 안정성이 보장되지 않습니다.
- 주의점: 보안이 중요한 프로젝트라 리뷰와 테스트가 병목이며, PR 처리에 시간이 걸립니다. 번역은 GitHub PR이 아니라 Transifex로만 받습니다. GUI 저장소는 개발 목적이 아니면 fork하지 않아야 합니다.

---

## 2. [Infisical/infisical](https://github.com/Infisical/infisical)

> Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.

- **Stars**: 31,258
- **Language**: TypeScript
- **Topics**: acme, agents, ai-agents, certificate-management, devsecops, environment-variables, kubernetes, open-source, pam, pki, postgres, private-ca, privileged-access-management, secret-management, secret-manager, secrets, secrets-management, security, security-tools, vault
- **License**: NOASSERTION

### 한줄 요약
Infisical은 시크릿, 인증서, 키, 특권 접근(PAM), AI 에이전트 접근을 한 곳에서 관리하는 오픈소스 보안 인프라 플랫폼입니다. 현재 Stars는 31,258개이고 언어는 TypeScript입니다.

### 주요 기능
- **Secrets Management**: 환경별 시크릿 관리, 버전 관리, Point-in-Time Recovery, 자동 Rotation, Dynamic Secrets를 지원합니다. GitHub, Vercel, AWS 등으로 Secret Sync도 할 수 있습니다.
- **Certificate Management / KMS**: 내부 CA와 외부 CA(Let's Encrypt, DigiCert 등)를 지원합니다. ACME, EST, SCEP 등록 방식과 Code Signing을 제공하고, KMS는 KMIP와 암복호화·서명 API를 지원합니다.
- **PAM**: SSO 신원 기반으로 PostgreSQL, SSH, Kubernetes, AD 등에 JIT 접근을 제공합니다. 세션 녹화와 승인 워크플로도 있습니다.
- **Agent Vault**: 프록시가 네트워크 경계에서 실제 자격증명을 주입합니다. 프롬프트 인젝션을 당한 에이전트도 유출할 시크릿이 없습니다.
- **Secret Scanning**: CLI로 140종 이상의 시크릿을 탐지하고 pre-commit hook으로 커밋을 차단합니다.

### 사용 시나리오
개발팀이 `.env` 파일을 중앙 관리하고 Kubernetes Operator로 배포 환경에 자동 주입하는 경우에 쓸 수 있습니다. 사내 PKI를 구축해 인증서 만료를 알림으로 관리하거나, DB·서버 접근을 승인제로 통제하고 세션을 감사하는 경우도 있습니다. Claude Code나 Codex 같은 AI 에이전트에 실제 API 키를 노출하지 않고 외부 API를 호출시키는 경우에도 적합합니다.

### 기술 스택
- 백엔드와 프론트엔드 모두 TypeScript이며, 데이터는 Postgres를 사용합니다.
- Docker Compose와 Kubernetes로 셀프호스팅하거나 Infisical Cloud를 쓸 수 있습니다.
- Node, Python, Go, Java, Rust 등 9개 언어 SDK와 CLI, API를 제공합니다.
- Gateway로 사설망 리소스에 인바운드 개방 없이 접근합니다.
- SSO, LDAP, SCIM과 다양한 머신 인증(AWS, GCP, Azure, OIDC, Kubernetes)을 지원합니다.

### 주목 이유
AI 에이전트가 확산되면서 에이전트의 자격증명 유출과 프롬프트 인젝션 위험이 큰 이슈가 됐습니다. Infisical은 Agent Vault를 내세워 시크릿 관리에서 AI 에이전트 보안까지 영역을 넓혔습니다. 시크릿, PKI, PAM을 하나로 통합하는 흐름과 Cloudsmith 다운로드 695만 건의 채택 규모도 주목받는 배경입니다.

### 실용성 평가
`docker compose`로 로컬에서 바로 실행할 수 있고 문서와 SDK도 풍부해 성숙도가 높습니다. 다만 라이선스가 MIT이지만 `ee` 디렉터리의 엔터프라이즈 기능(일부 PAM, 고급 기능 등)은 유료 라이선스가 필요합니다. GitHub 메타데이터상 라이선스는 NOASSERTION으로 표시되므로 도입 전에 확인해야 합니다. 기능 범위가 넓어 운영 복잡도가 높고, Agent Vault 같은 신기능은 상대적으로 검증 기간이 짧다는 점에 주의해야 합니다.

---

## 3. [Universidade-Livre/ciencia-da-computacao](https://github.com/Universidade-Livre/ciencia-da-computacao)

> 🎓 Um caminho para a educação autodidata em Ciência da Computação!

- **Stars**: 21,273
- **Topics**: awesome-list, brasil, ciencia-da-computacao, computer-science, curriculo, cursos, hacktoberfest
- **License**: MIT

### 한줄 요약
Universidade Brasileira Livre(ULivre)가 운영하는, 브라질 포르투갈어 무료 온라인 강의만으로 컴퓨터과학 학사 수준을 독학할 수 있게 구성한 오픈 커리큘럼 레포입니다(MIT 라이선스, ⭐21,273).

### 주요 기능
- 7단계 필수 과목 구성: 디지털 회로, 이산수학, 자료구조, 알고리즘, 운영체제, 네트워크, AI, 딥러닝, 컴파일러, 양자컴퓨팅 등 35개 과목을 영상 강의와 연결합니다.
- 과목 간 선수과목 의존성 그래프(SVG)와 과목별 추천 도서 목록을 제공합니다.
- 6개 전공 트랙을 제공합니다: Computer Graphics, Embedded, Web Development, Data Science, CyberSecurity, DevOps.
- 학습법 안내(Aprendando a aprender), Git/GitHub 입문, 실습 플랫폼(freeCodeCamp, Exercism, Kaggle, LeetCode 등)을 함께 소개합니다.
- Telegram 커뮤니티와 issue 기반 커리큘럼 개선 프로세스를 운영합니다.

### 사용 시나리오
포르투갈어 사용자가 대학 없이 CS 기초를 체계적으로 쌓고 싶을 때, 현직 개발자가 이론 기초(자료구조, 이산수학, 컴파일러 등)를 보강할 때, 스터디 그룹이 학기별 로드맵으로 쓸 때 유용합니다. 영어 자료에 부담이 있는 학습자에게 특히 적합합니다.

### 기술 스택
코드 프로젝트가 아니라 Markdown 기반 큐레이션 문서입니다(주 언어 없음). 강의는 YouTube, Coursera 등 외부 자원을 링크하고, 커리큘럼은 SBC 2017 참조 문서와 UFRGS 지침을 따릅니다. OSSU computer-science와 유사한 구조이며, 토픽은 awesome-list, computer-science, hacktoberfest 등입니다.

### 주목 이유
21,000개가 넘는 star로 포르투갈어권 최대급 CS 독학 자료입니다. 최근 AI 시대에도 기초 CS 교육의 가치가 다시 주목받고 있고, 2024년판 의존성 그래프와 실습 도구 섹션 등 꾸준한 업데이트가 이어지고 있습니다. 한국어권에는 영어 중심 OSSU의 지역어 버전이 어떤 모습인지 보여 주는 사례입니다.

### 실용성 평가
링크 모음이라 설치 없이 바로 쓸 수 있고 구조도 성숙합니다. 다만 모든 강의가 포르투갈어이므로 언어 장벽이 있고, 외부 링크가 깨질 수 있으며, 참고 도서는 대부분 유료입니다. 일부 강의에는 유료 인증서가 있습니다. 학습 완주에는 높은 자기 규율이 필요하고, 한국어 사용자에게는 구조와 로드맵 참고용으로 가장 가치가 큽니다.

---

## 4. [jo-duchan/tapflow](https://github.com/jo-duchan/tapflow)

> Self-hosted iOS & Android simulator streaming for the whole team

- **Stars**: 2,372
- **Language**: TypeScript
- **Topics**: android, android-emulator, app-testing, appetize-alternative, browserstack-alternative, developer-tools, emulator, flutter, good-first-issue, ios, ios-simulator, mcp, mobile-qa, mobile-testing, open-source, qa-tools, react-native, self-hosted, simulator, testing
- **License**: MIT

### 한줄 요약
tapflow는 Mac에서 돌아가는 iOS Simulator와 Android emulator를 브라우저로 스트리밍해, 팀 누구나 모바일 QA를 할 수 있게 해 주는 셀프호스팅 오픈소스(MIT)입니다. Appetize·BrowserStack의 대안을 표방합니다.

### 주요 기능
- **브라우저 스트리밍**: H.264를 약 30fps로 전송합니다. HTTPS에서는 WebCodecs, 일반 HTTP에서는 WASM(tinyh264) 디코더를 쓰고, 둘 다 안 되면 JPEG로 fallback합니다.
- **WebDriverAgent 없는 iOS 터치 주입**: 터치, 스와이프, 핀치, 클립보드 동기화, 디바이스 오디오, 네트워크 차단 기능을 지원합니다.
- **App Center와 세션 녹화**: `.app.zip`/`.apk`를 업로드해 빌드 상태를 관리하고, 녹화는 72시간 뒤 자동 삭제됩니다.
- **자동화**: Flow Capture, `tapflow flow run`(JUnit 리포트), MCP Server(`@tapflowio/mcp-server`)를 제공합니다. 모두 실험 단계입니다.
- **팀 관리**: 역할(Admin/Developer/QA/Viewer)과 Personal Access Token, REST API를 지원합니다.

### 사용 시나리오
백엔드 개발자, PM, 디자이너가 Xcode 없이 샌드박스 빌드를 확인하거나 화면 크기별 레이아웃을 점검할 때 쓸 수 있습니다. CI에서 빌드를 업로드해 스크린샷을 받거나, Claude Code 같은 LLM 에이전트가 시뮬레이터를 직접 조작하는 QA 자동화에도 쓸 수 있습니다.

### 기술 스택
TypeScript 기반이고 Node.js ≥ 22, pnpm을 사용합니다. 구조는 relay 서버(Linux/Mac, SQLite 사용)와 macOS agent, 브라우저 대시보드로 나뉩니다. 연결은 WebSocket이며, agent가 relay로 outbound 접속하므로 inbound 방화벽 설정이 필요 없습니다. Android 스트리밍에는 scrcpy-server(Apache-2.0)를 포함합니다. Docker 이미지는 relay만 제공합니다.

### 주목 이유
Star는 2,372개이고 v0.x 단계에서 활발히 개발 중입니다. 클라우드 시뮬레이터의 비용과 빌드 외부 업로드 문제 때문에 셀프호스팅 수요가 커졌고, MCP·AI 에이전트 QA라는 트렌드와도 맞습니다. 2026 오픈소스 개발자 대회(한국) 금상(NIPA 원장상)을 받았고, OpenSSF Best Practices 배지도 있습니다.

### 실용성 평가
`npm install -g tapflow`와 `tapflow start` 두 줄로 바로 시작할 수 있고, 문서도 잘 갖춰져 있습니다. 다만 agent는 macOS 26/27과 Xcode 26/27이 필요해 Mac 장비가 있어야 합니다. 아직 v0.x이고 Flow runner와 MCP는 실험 단계라, 핵심 스트리밍 QA부터 도입하는 편이 안전합니다. relay는 계정과 기기 제어를 맡는 신뢰 경계이므로 외부에 노출할 때는 인증과 HTTPS 설정에 주의해야 합니다. 실기기 팜은 아니라서 물리 디바이스 테스트는 대체하지 못합니다.

---

## 5. [andrewyng/openworker](https://github.com/andrewyng/openworker)

- **Stars**: 20,340
- **Language**: Python
- **License**: MIT

### 한줄 요약
Andrew Ng이 공개한 OpenWorker는 일상 업무를 처리하는 AI 코워커 데스크톱 앱과, 이 앱 위에 에이전트 기능을 직접 만들 수 있는 Harness SDK를 함께 제공하는 MIT 라이선스 오픈소스 프로젝트입니다(Star 20,340).

### 주요 기능
- **데스크톱 앱**: 리서치, 문서·스프레드시트·보고서 작성, 코드 리뷰, 보안 점검을 수행합니다.
- **25개 이상의 커넥터**: GitHub, Slack, 이메일, 캘린더를 연동하고 MCP로 도구를 추가할 수 있습니다. Slack에서 `@OpenWorker`를 멘션하면 작업을 위임할 수 있습니다.
- **자동화**: 아침 브리핑이나 주간 리포트 같은 반복 작업을 스케줄링합니다.
- **모델 선택**: OpenAI, Anthropic, Gemini, OpenRouter 같은 클라우드 모델과 Ollama, LM Studio, llama.cpp, vLLM 같은 로컬 모델을 모두 지원합니다.
- **Harness SDK**: `npm install @openworkerai/harness-sdk`로 설치하며, Rust 엔진을 내장해 서브에이전트, 팀, 관측성을 구성할 수 있습니다.

### 사용 시나리오
회의 노트 폴더를 읽어 결정 사항, 미해결 질문, 다음 할 일을 정리한 `brief.md`를 만들 수 있습니다. 보안 팀은 코드와 의존성을 스캔하고 수정안을 재검증하는 데 쓸 수 있습니다. 개발자는 SDK로 자체 데스크톱·웹 앱에 에이전트 기능을 넣을 수 있습니다.

### 기술 스택
- 데스크톱 앱 엔진은 Python 3.10+이며 aisuite 기반입니다.
- UI는 React와 Tauri(Rust) 셸로 만들었고, 음성 입력용 Rust STT 사이드카가 있습니다.
- SDK는 Rust 런타임과 TypeScript로 구성됩니다.
- 보안 계층은 NVIDIA OpenShell 샌드박스, macOS 내장 샌드박스, Windows 격리 계정을 지원합니다.

### 주목 이유
공개 직후 Trendshift 일간 트렌딩에 올랐고 Star가 2만 개를 넘었습니다. AI 분야의 대표 인물인 Andrew Ng이 만들었다는 점이 크게 작용했습니다. 에이전트 도구가 앱과 SDK, 로컬 우선 실행, 승인 기반 거버넌스까지 갖췄다는 점이 최근 트렌드와 맞습니다.

### 실용성 평가
macOS(Apple Silicon)와 Windows 설치 파일이 있고 자동 업데이트도 지원합니다. 다만 아직 오픈 베타입니다. Windows 빌드는 코드 서명이 없어 SmartScreen 경고가 뜹니다. 승인 계층(하드 플로어, 감사 로그, 샌드박스)이 안전장치 역할을 하지만, 자동 승인 모드의 리뷰어 모델은 보장이 아니라 판단이라는 점을 유의해야 합니다. 개발 방향이 내부 로드맵 중심이라 외부 기능 PR은 반려될 수 있습니다.

---
