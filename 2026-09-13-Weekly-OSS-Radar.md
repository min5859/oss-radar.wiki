# Weekly OSS Radar - 2026-09-13

> Auto-generated on 2026-09-13 05:02 KST

---

## 1. [reactive-resume/reactive-resume](https://github.com/reactive-resume/reactive-resume)

> A one-of-a-kind resume builder that keeps your privacy in mind. Completely secure, customizable, portable, open-source and free forever. Try it out today!

- **Stars**: 42,533
- **Language**: TypeScript
- **Topics**: agent-skills, ai, dsh-plugin, hacktoberfest, javascript, mcp-server, react, resume-builder, self-hosted, typescript
- **License**: MIT

### 한줄 요약
Reactive Resume은 개인정보 보호와 데이터 소유권을 중시하며, 이력서 작성·공유·내보내기와 자체 호스팅을 지원하는 무료 오픈소스 이력서 제작 도구입니다.

### 주요 기능
- 입력 내용을 즉시 반영하는 실시간 미리보기와 drag-and-drop 섹션 정렬
- 15개 템플릿, A4·Letter 용지, 색상·글꼴·간격·Style Rules 맞춤 설정
- PDF·JSON·DOCX 내보내기와 JSON Resume 형식 가져오기
- OpenAI·Google Gemini·Anthropic Claude 기반 AI 연동 및 다국어 지원
- 고유 링크 공유, Passkey·2단계 인증, 데이터 완전 삭제와 self-hosting 지원

### 사용 시나리오
구직자는 계정 없이 템플릿을 선택해 빠르게 이력서를 만들고 PDF로 제출할 수 있습니다. 여러 직무에 맞춘 이력서를 관리하거나 JSON으로 데이터를 백업·이전하는 용도에도 적합합니다. 개인정보나 사내 정책이 중요한 개인·조직은 Docker로 자체 서버에 배포해 외부 추적 없이 운영할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 TanStack Start, React 19, Vite, Node.js 기반입니다. PostgreSQL과 Drizzle ORM을 사용하고, ORPC로 type-safe RPC를 구성했습니다. 인증은 Better Auth, UI는 Tailwind CSS와 Base UI, 상태 관리는 Zustand와 TanStack Query가 담당합니다. v5.1.0부터 `@react-pdf/renderer`로 PDF를 클라이언트에서 생성해 Browserless·Chromium 의존성을 제거했습니다.

### 주목 이유
GitHub Star 42,533개를 확보한 대형 프로젝트로, AI 기능과 self-hosted 생산성 도구에 대한 관심을 함께 흡수하고 있습니다. 최근 저장소가 `reactive-resume/reactive-resume`으로 이전되고 v5.3.0 이미지가 AMD64·ARM64용으로 재빌드되면서 다시 주목받을 계기가 생겼습니다. Docker Hub 경로는 기존 `amruthpillai/reactive-resume`을 유지합니다.

### 실용성 평가
공식 웹 서비스는 즉시 사용할 수 있고 Docker Compose 배포도 간단해 실용성이 높습니다. MIT 라이선스, 광고·추적·숨은 비용 없음, 데이터 내보내기는 강점입니다. 다만 자체 호스팅에서는 PostgreSQL과 선택적 SeaweedFS 운영, 업그레이드 및 보안 관리가 필요하며, 저장소 이전에 따른 이미지 경로 차이를 배포 설정에서 확인해야 합니다.

---

## 2. [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube)

- **Stars**: 33,198
- **Language**: Batchfile
- **License**: NOASSERTION

### 한줄 요약
Windows에서 WinDivert와 zapret의 트래픽 우회 기법을 활용해 Discord·YouTube 등 특정 서비스의 DPI 기반 접속 제한을 완화하는 실행 스크립트 모음입니다.

### 주요 기능
- `ALT`, `FAKE` 등 여러 우회 전략을 Batchfile 형태로 제공해 네트워크 환경별로 시험할 수 있습니다.
- `service.bat`에서 전략 자동 시작 등록, 서비스 제거, 상태 확인, 업데이트 및 진단을 수행합니다.
- `Game Filter`와 `IPSet Filter`로 게임·서비스별 TCP/UDP 트래픽 적용 범위를 조절합니다.
- 도메인·IP 목록과 제외 목록을 사용자가 직접 확장할 수 있습니다.
- Discord 캐시 정리, hosts 갱신, DPI 검사 등 문제 해결 도구를 포함합니다.

### 사용 시나리오
Windows 환경에서 Secure DNS만으로 Discord 음성 채팅이나 YouTube 접속 문제가 해결되지 않을 때 여러 우회 전략을 비교할 수 있습니다. 동작하는 전략을 찾은 뒤 Windows 서비스로 등록해 자동 실행하거나, 특정 게임과 도메인에만 선택적으로 적용하는 용도에 적합합니다.

### 기술 스택
주 언어는 Batchfile이며 핵심 트래픽 처리는 `zapret-winws`와 WinDivert 드라이버가 담당합니다. 설정별 실행 스크립트, 도메인 목록, IPSet, hosts 파일을 조합하는 Windows 중심 구조입니다. 저장소 메타데이터의 라이선스는 `NOASSERTION`이지만 README와 `LICENSE.txt`는 MIT 배포를 명시하므로 실제 사용 전 포함 바이너리의 개별 라이선스도 확인해야 합니다.

### 주목 이유
Star 33,198개를 확보한 대규모 실사용 프로젝트로, Discord·YouTube 접속 제한에 대응하려는 Windows 사용자의 수요가 높은 점이 주목됩니다. 다양한 전략과 상세한 러시아어 문제 해결 문서, 지속적으로 바뀌는 DPI 탐지 방식에 대응하는 업데이트 체계도 확산 요인입니다. 다만 제공 정보만으로 이번 주 Star 증가량까지 판단할 수는 없습니다.

### 실용성 평가
릴리스 압축파일과 메뉴형 스크립트가 있어 즉시 시험할 수 있지만, 관리자 권한과 네트워크 기본 지식이 필요합니다. 우회 전략은 통신사와 시점에 따라 갑자기 작동하지 않을 수 있으며 `ipset any`는 정상 사이트나 게임 연결까지 방해할 수 있습니다. WinDivert가 백신에서 `RiskTool`로 탐지될 수 있으므로 무조건 예외 처리하기보다 공식 릴리스의 해시와 출처를 검증해야 합니다. 또한 지역 법률·서비스 약관 준수 여부를 사용자가 확인해야 합니다.

---

## 3. [yuliskov/SmartTube](https://github.com/yuliskov/SmartTube)

> Browse media content with your own rules on Android TV

- **Stars**: 33,169
- **Language**: Java
- **Topics**: android, android-tv, android-tv-box, java, kotlin, retrofit2, rxjava-android
- **License**: MIT

### 한줄 요약
SmartTube는 Android TV와 TV Box에서 광고성 UI 없이 다양한 미디어 콘텐츠를 탐색·재생할 수 있는 무료 오픈소스 TV 전용 클라이언트입니다.

### 주요 기능
- SponsorBlock 연동으로 스폰서, 인트로, 아웃트로 등의 구간을 선택적으로 자동 건너뜁니다.
- 최대 8K, 60fps, HDR 재생과 AV1·VP9·AVC 코덱 선택을 지원합니다.
- 재생 속도 조절, Picture-in-Picture, 라이브 채팅, 버튼 맞춤 설정 기능을 제공합니다.
- Google Services 없이 사용할 수 있으며 TV 코드 방식의 모바일 캐스팅을 지원합니다.
- 내장 업데이터를 통해 변경 내역 확인과 새 버전 설치를 안내합니다.

### 사용 시나리오
Android TV, Google TV, NVIDIA Shield, Chromecast with Google TV 또는 구형 FireTV에서 공식 앱보다 단순하고 시청 중심적인 환경을 원하는 경우 적합합니다. SponsorBlock을 활용해 반복 구간을 줄이거나, 기기 성능과 네트워크 환경에 맞춰 코덱·해상도·버퍼를 세밀하게 조정하려는 사용자에게 특히 유용합니다.

### 기술 스택
주 언어는 Java이며 Kotlin도 함께 사용합니다. Android TV 중심의 Gradle 멀티 모듈 구조로 보이며 Retrofit2와 RxJava Android를 활용합니다. Android 4.3 이상을 지원하지만 빌드에는 OpenJDK 14 이하가 필요합니다. MIT 라이선스로 공개되어 있으며 GitHub Stars는 33,169개입니다.

### 주목 이유
TV용 비공식 미디어 클라이언트 중 3만 개 이상의 Star를 확보한 대형 프로젝트로, 광고 없는 화면과 SponsorBlock, 8K·HDR 지원이 꾸준한 관심을 이끌고 있습니다. 특히 2025년 10월 이후 출시되는 일부 FireTV가 Android 대신 VegaOS를 채택하면서 기기 호환성 변화가 중요한 이슈입니다.

### 실용성 평가
지원 기기에서는 APK 설치 후 바로 활용할 수 있고 beta·stable 배포 및 내장 업데이트도 제공되어 실용성이 높습니다. 다만 스마트폰, Tizen, webOS, Apple TV는 지원하지 않으며 댓글·음성 검색·캐스팅은 공식 앱보다 불안정할 수 있습니다. 최근 개발 환경 악성코드 감염으로 일부 빌드와 공개 키가 영향을 받았을 가능성이 공지됐으므로, 기존 권한을 철회하고 반드시 새 공개 키로 검증된 GitHub 또는 F-Droid 공식 배포본만 설치하는 것이 안전합니다.

---

## 4. [vxcontrol/pentagi](https://github.com/vxcontrol/pentagi)

> Fully autonomous AI Agents system capable of performing complex penetration testing tasks

- **Stars**: 23,342
- **Language**: Go
- **Topics**: ai-agents, ai-security-tool, anthropic, autonomous-agents, golang, gpt, graphql, multi-agent-system, offensive-security, open-source, openai, penetration-testing, penetration-testing-tools, react, security-automation, security-testing, security-tools, self-hosted
- **License**: MIT

### 한줄 요약

PentAGI는 전문 보안 도구와 다중 AI Agent를 결합해 복잡한 침투 테스트 과정을 자율적으로 계획·실행·보고하는 MIT 라이선스 기반 Self-hosted 플랫폼입니다.

### 주요 기능

- Docker Sandbox에서 nmap, Metasploit, sqlmap 등 20개 이상의 보안 도구를 격리 실행합니다.
- Researcher·Developer·Executor 등 전문 Agent가 조사, 공격 계획, 검증 작업을 분담합니다.
- OpenAI, Anthropic, Gemini, AWS Bedrock, Ollama, DeepSeek 등 10개 이상의 LLM Provider와 Custom endpoint를 지원합니다.
- PostgreSQL·pgvector 장기 기억과 선택적 Graphiti·Neo4j Knowledge Graph로 과거 결과와 관계 정보를 활용합니다.
- REST·GraphQL API, 웹 UI, 취약점 보고서, Grafana·Prometheus 계열 관측 기능을 제공합니다.

### 사용 시나리오

보안 엔지니어가 허가된 시스템의 공격 표면을 조사하고 취약점 탐색·재현·보고서 작성을 자동화할 때 적합합니다. 반복적인 사내 보안 점검, 연구용 공격 기법 검증, 폐쇄망에서 Local LLM을 이용한 테스트에도 활용할 수 있습니다. 다만 사전 정의된 캠페인을 수행하는 CALDERA형 BAS나 완성된 adversary emulation 제품은 아닙니다.

### 기술 스택

핵심 Backend와 REST·GraphQL API는 Go, Frontend는 React·TypeScript로 구성됩니다. PostgreSQL·pgvector, 비동기 Task Queue, Docker 기반 실행 계층을 중심으로 한 Microservices 구조이며, 선택적으로 Graphiti·Neo4j, Langfuse·ClickHouse·Redis·MinIO, OpenTelemetry·Grafana·VictoriaMetrics·Jaeger·Loki를 결합합니다. 저장소의 주 언어는 Go이고 라이선스는 MIT입니다.

### 주목 이유

현재 23,342 Stars를 확보했으며, AI Agent와 Offensive Security를 실제 운영형 Self-hosted 제품으로 결합했다는 점이 돋보입니다. 특히 소형 모델에서 Execution Monitoring과 Task Planning을 켜면 테스트 기준 결과 품질이 2배 향상된다고 제시해 Local LLM·폐쇄망 보안 자동화 흐름과 맞닿아 있습니다. 대신 실행 시간과 Token 사용량은 2~3배 증가합니다.

### 실용성 평가

Docker Compose와 대화형 Installer를 제공해 시험 도입은 비교적 쉽지만 최소 2 vCPU, RAM 4GB, 디스크 20GB가 필요합니다. 일부 감독 기능은 Beta이고 성능은 LLM 품질과 Provider 비용에 좌우됩니다. 자율 Agent에 Host Docker socket을 연결하면 시스템 장악 위험이 있으므로, 운영 환경에서는 별도 Worker Node와 TLS로 보호된 dind 구성이 필수적입니다. 반드시 명시적 허가를 받은 대상에만 사용해야 합니다.

---

## 5. [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn)

> Vibe Coding 从入门到精通教程｜AI 结对编程工作流｜Prompt、Skill、Workflow、上下文管理、codex实战指南

- **Stars**: 16,180
- **Language**: Python
- **Topics**: ai, ai-agent, ai-agents, ai-coding, ai-programming, chinese, claude-code, codex, cursor, developer-tools, gemini-cli, glue-coding, prompt-engineering, prompts, skills, tutorial, vibe-coding, workflow
- **License**: MIT

### 한줄 요약
`vibe-coding-cn`은 Prompt·Skill·Context·Quality Gate·Git을 결합해 아이디어를 검증 가능한 제품으로 발전시키는 중국어 Vibe Coding 실전 지식 저장소입니다.

### 주요 기능
- 입문자부터 팀까지 활용할 수 있는 단계별 AI 결 pair 프로그래밍 학습 경로 제공
- Codex CLI, Claude Code, Cursor, Gemini CLI의 설정 및 실전 워크플로 안내
- 요구사항 정의→계획→구현→테스트→리뷰→회고로 이어지는工程闭环 제시
- 재사용 가능한 Prompt·Skill과 지속적 Context 관리 체계 제공
- 테스트, CI, 타입, schema, 링크 검사 등 Quality Gate를 통한 AI 결과 검증

### 사용 시나리오
비개발자가 자연어로 아이디어를 프로토타입화하거나, 개발자가 AI Agent와 함께 기능을 점진적으로 구현할 때 적합합니다. 조직에서는 `AGENTS.md`, 구현 계획, Git 이력과 자동화 검사를 조합해 AI 개발 표준을 수립하는 참고 자료로 활용할 수 있습니다.

### 기술 스택
주 언어는 Python이며 Python 3.8+ 기반 검증·문서 변환 스크립트, Makefile, Node.js 22+, `markdownlint-cli`, GitHub Actions를 사용합니다. `docs`, `research`, `prompts`, `skills`, `tools`, `assets`로 관심사를 나눈 문서 중심 아키텍처이며, 고정 서버나 배포 애플리케이션은 제공하지 않습니다. 라이선스는 MIT입니다.

### 주목 이유
16,180 Stars를 확보했으며 `ai-coding`, `codex`, `claude-code`, `prompt-engineering`, `skills` 등 현재 관심이 높은 주제를 하나의 중국어 학습 체계로 묶었습니다. 단순 Prompt 모음이 아니라 독립 검토, 기존 도구 재사용, 품질 문턱까지 다룬다는 점이 Vibe Coding의 신뢰성 문제와 맞물려 주목받을 만합니다.

### 실용성 평가
문서, 설치 설정, 점검 스크립트와 CI가 있어 학습 자료나 팀 가이드로 즉시 활용할 수 있습니다. 다만 실행 가능한 단일 제품보다는 지속적으로 수정되는 방법론 저장소에 가깝고, 일부 모델명·권장 도구·로드맵은 시점에 따라 빠르게 낡을 수 있습니다. 중국어 중심 자료라는 접근성 제약과 AI 출력의 오류 가능성을 고려해 핵심 절차는 공식 문서와 실제 테스트로 재검증해야 합니다.

---
