# Weekly OSS Radar - 2026-05-22

> Auto-generated on 2026-05-22 09:03 KST

---

## 1. [Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide)

> Java 面试 & 后端通用面试指南，覆盖计算机基础、数据库、分布式、高并发、系统设计与 AI 应用开发

- **Stars**: 155,810
- **Language**: JavaScript
- **Topics**: agent, ai, context-engineering, deepseek, interview, java, mcp, mysql, redis, redisson, skills, springai, system-design
- **License**: Apache-2.0

### 한줄 요약
Java 백엔드 개발자를 위한 면접 준비 및 CS 기초 지식을 총망라한 중국 최대 규모의 오픈소스 학습 가이드.

### 주요 기능
- **Java 심층 학습**: 기초·컬렉션·IO·동시성·JVM·신규 버전(Java 8~25) 완전 정리
- **CS 기초 체계화**: 운영체제, 네트워크, 자료구조, 알고리즘을 면접 관점에서 정리
- **데이터베이스 집중**: MySQL 인덱스·트랜잭션·로그, Redis 자료구조·클러스터, MongoDB 포함
- **시스템 설계 가이드**: 분산 시스템, 고성능(메시지 큐, 부하분산), 고가용성 아키텍처 패턴 정리
- **AI 개발 가이드 신설**: LLM, Agent, RAG, MCP 등 AI 엔지니어링 실전 내용 추가 (Spring AI 2.0 기반)

### 사용 시나리오
- 중국 빅테크(BAT, 바이트댄스 등) 면접을 준비하는 Java 백엔드 취준생
- Spring Boot/JVM 내부 동작을 체계적으로 정리하고 싶은 현직 개발자
- Redis·MySQL·Kafka 등 인프라 기술 면접 답변을 빠르게 숙지해야 하는 상황
- AI 애플리케이션(RAG, MCP) 개발에 입문하는 Java 백엔드 개발자

### 기술 스택
- **주 언어**: Markdown 기반 문서 (GitHub 언어 분류는 JavaScript)
- **온라인 뷰어**: VuePress 기반 정적 사이트 (javaguide.cn)
- **커버 범위**: Java 8~25, Spring Boot, MySQL, Redis, Kafka, RocketMQ, ZooKeeper, Docker, Spring AI

### 주목 이유
Stars **155,810개**로 GitHub 전체 기술 교육 분야 최상위권. 2026년 현재 AI 관련 콘텐츠(LLM·Agent·MCP·Claude Code·Codex)를 별도 AIGuide 레포로 분기하면서 재주목받고 있음. Spring Boot 4.0 + Java 21 + Spring AI 2.0 기반의 RAG 면접 플랫폼 실전 프로젝트도 함께 공개해 단순 이론서에서 실습 플랫폼으로 진화 중.

### 실용성 평가
한국 개발자에게는 **직접 사용보다 참고 자료**로 적합하다. 내용이 중국어로 작성되어 있어 언어 장벽이 있지만, JVM·동시성·MySQL MVCC 등의 심층 설명 품질은 영문 문서에 비해서도 우수한 편이다. Java 버전별 신규 기능을 Java 25까지 꾸준히 업데이트하고 있어 최신성이 유지된다. AI 파트는 최근 추가된 만큼 아직 분량이 적으나, Spring AI 생태계 추종자라면 주시할 만하다. 라이선스는 Apache-2.0이므로 내용 참조·번역·2차 활용이 자유롭다.

---

## 2. [trimstray/the-book-of-secret-knowledge](https://github.com/trimstray/the-book-of-secret-knowledge)

> A collection of inspiring lists, manuals, cheatsheets, blogs, hacks, one-liners, cli/web tools and more.

- **Stars**: 222,416
- **Topics**: awesome, awesome-list, bsd, cheatsheets, devops, guidelines, hacking, hacks, howtos, linux, lists, manuals, one-liners, pentesters, resources, search-engines, security, security-researchers, sysops
- **License**: MIT

### 한줄 요약
시스템 관리자, DevOps, 보안 연구자를 위한 CLI 도구·치트시트·매뉴얼·원라이너를 망라한 초대형 큐레이션 지식 저장소.

### 주요 기능
- **광범위한 카테고리 커버리지**: CLI Tools, GUI Tools, Web Tools, 네트워크, 컨테이너/오케스트레이션, 해킹/침투 테스트, Shell One-liners 등 15개 이상의 챕터로 구성
- **보안 특화 리소스**: nmap, masscan, RustScan, sslyze, testssl.sh, Lynis 등 보안 감사·스캐닝 도구 수백 종 수록
- **Shell 생산성 도구**: 원라이너, Shell 트릭, Shell 함수, tmux/zsh 플러그인 등 실무 즉시 적용 가능한 스니펫 제공
- **웹 보안 레퍼런스**: SSL/TLS 테스트 도구, CSP 검증기, 인증서 투명성 모니터링 서비스 등 온라인 도구 큐레이션
- **커뮤니티 기여 모델**: PR 기반 오픈 기여 구조로 꾸준히 업데이트되며 RSS/Atom 피드로 신규 항목 추적 가능

### 사용 시나리오
Linux/BSD 서버 운영 중 낯선 진단 명령어가 필요할 때 즉시 참조하거나, 침투 테스트 준비 시 도구 선택지를 빠르게 탐색하는 데 활용된다. 신규 DevOps 엔지니어 온보딩 자료로도 적합하며, SSL 설정 강화 작업 시 한 페이지에서 모든 검증 도구를 찾을 수 있다.

### 기술 스택
- **언어/형식**: 순수 Markdown + HTML (코드 없음, 콘텐츠 저장소)
- **라이선스**: MIT
- **구조**: 단일 README 기반 목차(TOC) 네비게이션, 섹션별 앵커 링크
- **기여 인프라**: GitHub PR 워크플로우, OpenCollective 후원 연동

### 주목 이유
222,416 stars로 GitHub 전체 상위 0.01% 수준의 레포지토리다. AI 도구 홍수 속에서도 검증된 CLI/보안 도구 레퍼런스에 대한 수요는 꾸준하며, DevSecOps 트렌드 확산으로 시스템 관리자와 개발자 경계가 흐려지면서 이런 통합 레퍼런스의 가치가 재조명되고 있다. 커뮤니티가 지속적으로 갱신하는 "살아있는 문서" 형태도 강점이다.

### 실용성 평가
**즉시 활용 가능**하며 별도 설치나 설정이 전혀 필요 없다. 성숙도는 최상위 수준으로 수년간 커뮤니티 검증을 거쳤다. 다만 항목 수가 방대해 처음 접하면 탐색이 부담스러울 수 있고, 일부 링크는 `*` 표시로 일시 불가 상태임을 명시하고 있다. 북마크 또는 팀 위키에 등록해두고 필요 시 참조하는 방식이 가장 효과적이다.

---

## 3. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

> Chrome DevTools for coding agents

- **Stars**: 40,472
- **Language**: TypeScript
- **Topics**: browser, chrome, chrome-devtools, debugging, devtools, mcp, mcp-server, puppeteer
- **License**: Apache-2.0

### 한줄 요약
AI 코딩 에이전트가 Chrome DevTools의 전체 기능(디버깅, 성능 분석, 브라우저 자동화)을 MCP 프로토콜을 통해 직접 활용할 수 있게 해주는 공식 Google 오픈소스 MCP 서버.

---

### 주요 기능
- **브라우저 자동화**: Puppeteer 기반으로 클릭, 폼 입력, 드래그, 파일 업로드 등 10종의 입력 자동화 도구 제공
- **성능 분석**: Chrome DevTools 트레이스 기록, CrUX 실사용자 데이터 결합, Lighthouse 감사까지 통합 제공
- **고급 디버깅**: 네트워크 요청 조회, 콘솔 로그(소스맵 스택 포함), 스크린샷, DOM 스냅샷, 힙 스냅샷 분석(5종 메모리 도구)
- **다중 클라이언트 지원**: Claude Code, Cursor, VS Code Copilot, Gemini CLI, Windsurf 등 15개 이상의 AI 코딩 도구와 즉시 연동
- **유연한 연결 방식**: 자체 Chrome 실행, 원격 디버깅 포트 연결(`--browser-url`), WebSocket 직접 연결, 자동 연결(`--autoConnect`) 모두 지원

---

### 사용 시나리오
- **웹 성능 최적화 자동화**: "이 페이지 성능 분석해줘"라는 프롬프트 하나로 에이전트가 직접 Chrome을 열고 트레이스를 기록해 개선점을 제시
- **E2E 테스트 자동 생성**: 에이전트가 실제 브라우저에서 시나리오를 직접 실행하며 실패 지점을 디버깅
- **메모리 누수 탐지**: 힙 스냅샷 도구를 활용해 에이전트가 JS 메모리 문제를 자율적으로 추적
- **CI 환경 헤드리스 자동화**: `--headless --isolated` 모드로 격리된 임시 프로파일에서 반복 테스트

---

### 기술 스택
- **언어**: TypeScript
- **핵심 의존성**: Puppeteer(브라우저 제어), Chrome DevTools Protocol(CDP), MCP SDK
- **지원 환경**: Node.js LTS, Chrome 현재 안정 버전 이상(일부 기능은 Chrome 144+/149+ 필요)
- **아키텍처**: stdio 기반 MCP 서버 + CLI 이중 인터페이스, 카테고리별 도구 on/off 플래그로 slim 모드 구성 가능

---

### 주목 이유
40,472 stars라는 폭발적인 수치는 MCP 생태계가 급격히 성숙하는 2025~2026년 흐름을 정확히 반영한다. ChromeDevTools 공식 조직에서 관리하는 만큼 신뢰도가 높고, AI 에이전트가 단순한 텍스트 처리를 넘어 **실제 브라우저를 조작**하는 "컴퓨터 사용(Computer Use)" 패러다임의 핵심 인프라로 부상하고 있다. Google이 직접 CrUX API 연동과 사용 통계를 수집하는 등 장기 지원 의지를 보이고 있으며, Gemini CLI의 Extensions 형태로도 배포되어 Google 전체 AI 생태계와의 통합이 진행 중이다.

---

### 실용성 평가
`npx -y chrome-devtools-mcp@latest` 한 줄로 즉시 사용 가능한 수준의 성숙도를 갖추고 있다. Claude Code, Cursor, VS Code 등 주요 AI 도구 모두 공식 연동 가이드가 정비되어 있어 진입 장벽이 매우 낮다. 다만 **보안 주의점**이 명확하다: 원격 디버깅 포트 활성화 시 동일 머신의 모든 프로세스가 브라우저를 제어할 수 있으며, MCP 클라이언트에게 브라우저의 모든 데이터가 노출된다. 또한 Google이 기본값으로 사용 통계를 수집하므로, 민감한 환경에서는 `--no-usage-statistics` 플래그 설정이 필수다. 프로덕션 CI 파이프라인보다는 개발 단계 디버깅 및 에이전트 기반 테스트 자동화에 즉각 도입할 수 있는 도구다.

---

## 4. [multica-ai/multica](https://github.com/multica-ai/multica)

> The open-source managed agents platform. Turn coding agents into real teammates — assign tasks, track progress, compound skills.

- **Stars**: 30,707
- **Language**: Go
- **License**: NOASSERTION

### 한줄 요약
코딩 에이전트를 실제 팀원처럼 관리하는 오픈소스 AI 에이전트 플랫폼으로, 이슈 할당·진행 추적·스킬 재사용을 자동화한다.

### 주요 기능
- **에이전트 팀원화** — 이슈를 에이전트에게 동료처럼 할당하면 자율적으로 코드 작성, 진행 보고, 블로커 리포팅까지 수행
- **Squads(분대)** — 에이전트 그룹에 리더를 두고 작업을 위임하는 계층적 라우팅; `@FrontendTeam` 단위로 할당 가능
- **자율 실행** — 큐 → 클레임 → 시작 → 완료/실패의 전체 태스크 라이프사이클을 WebSocket 실시간 스트리밍으로 관리
- **재사용 가능한 Skills** — 해결한 작업(배포, 마이그레이션, 코드 리뷰 등)이 팀 공용 스킬로 축적
- **멀티 런타임 지원** — Claude Code, Codex, GitHub Copilot CLI, Cursor Agent, Gemini, Kiro CLI 등 11종 에이전트 CLI 자동 감지

### 사용 시나리오
소규모 스타트업에서 2명의 엔지니어가 GitHub 이슈를 에이전트에 할당해 20명 팀처럼 운영하는 상황에 적합하다. 야간 배포 자동화, PR 리뷰 위임, 반복적인 마이그레이션 작업을 에이전트 팀원에게 넘기고 진행 현황을 보드에서 한눈에 확인할 수 있다.

### 기술 스택
- **백엔드**: Go 1.26+ (Chi 라우터, sqlc, gorilla/websocket)
- **프론트엔드**: Next.js 16 (App Router)
- **데이터베이스**: PostgreSQL 17 + pgvector (벡터 검색으로 스킬 유사도 매칭 추정)
- **에이전트 런타임**: 로컬 데몬이 PATH의 CLI 자동 감지 후 실행
- **셀프호스팅**: Docker + GHCR 이미지 지원, `--with-server` 플래그로 원클릭 배포

### 주목 이유
30,707 stars를 단기간에 달성하며 AI 에이전트 오케스트레이션 분야의 주목주로 부상했다. 2025~2026년 "Agentic AI" 트렌드에서 기존 도구들이 단일 에이전트 실행에 머물던 반면, Multica는 **멀티 에이전트 협업 + 조직 관리 레이어**를 오픈소스로 제공하는 첫 번째 포지셔닝이다. 이름 자체가 1960년대 시분할 OS인 Multics에서 영감을 받아 "AI 시대의 팀 시분할"이라는 철학적 서사를 갖춘 점도 화제를 모았다.

### 실용성 평가
CI 배지가 존재하고 Homebrew tap, 설치 스크립트, Windows PowerShell 지원까지 갖춰 설치 경험은 성숙하다. 다만 라이선스가 NOASSERTION(미확인)이어서 상업적 이용 전 라이선스 원문 확인이 필수다. Go 1.26+, Node.js v20+, pnpm v10.28+ 등 최신 런타임 요구사항이 높고, pgvector 의존성으로 인해 기존 PostgreSQL 설정 변경이 필요할 수 있다. 클라우드 SaaS와 셀프호스팅 모두 지원하므로 보안 민감 팀도 도입 가능하다. 현재 초기 성장 단계로 API 안정성 보장은 아직 미지수이므로 프로덕션 도입 시 버전 고정 운영을 권장한다.

---

## 5. [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)

> Official, Anthropic-managed directory of high quality Claude Code Plugins.

- **Stars**: 22,353
- **Language**: Python
- **Topics**: claude-code, mcp, skills

### 한줄 요약
Anthropic이 직접 관리하는 Claude Code 공식 플러그인 마켓플레이스로, MCP 서버·슬래시 커맨드·에이전트 등 고품질 플러그인을 중앙 디렉토리 형태로 제공하는 레포지토리.

---

### 주요 기능
- **공식 플러그인 디렉토리**: `/plugins`(Anthropic 자체 개발)와 `/external_plugins`(서드파티·커뮤니티) 두 트랙으로 분리 관리
- **원클릭 설치**: `/plugin install {plugin-name}@claude-plugins-official` 명령 또는 `/plugin > Discover` UI로 즉시 설치 가능
- **표준화된 플러그인 구조**: `.claude-plugin/plugin.json`, `.mcp.json`, `commands/`, `agents/`, `skills/` 디렉토리로 구성되는 명세 정의
- **품질·보안 심사**: 외부 플러그인은 submission form을 통한 심사 과정을 거쳐 등재
- **MCP 기반 확장**: Model Context Protocol 서버를 통해 Claude Code의 도구 범위를 무제한 확장

---

### 사용 시나리오
- Claude Code 사용자가 Notion, Google Drive, Gmail 등 외부 서비스를 MCP 플러그인으로 연동할 때
- 팀·조직이 내부 전용 슬래시 커맨드나 에이전트를 패키징하여 동료와 공유할 때
- 파트너사가 자사 서비스를 Claude Code 생태계에 공식 등재하여 배포 채널을 확보할 때

---

### 기술 스택
- **주 언어**: Python (플러그인 구현체), JSON (메타데이터·설정)
- **핵심 프로토콜**: MCP(Model Context Protocol) — Anthropic이 정의한 도구 연동 표준
- **아키텍처**: 메타데이터 중심 디렉토리 패턴. 각 플러그인이 `plugin.json`으로 선언적 정의, Claude Code 런타임이 동적 로드
- **배포 채널**: Claude Code CLI의 `/plugin` 서브시스템과 직접 통합

---

### 주목 이유
22,353 star를 기록하며 Claude Code 플러그인 생태계가 본격 확장 국면에 진입했음을 보여준다. Claude Code가 IDE 확장 형태를 넘어 플러그인 마켓플레이스를 갖추기 시작하면서, VS Code Extension Marketplace나 JetBrains Plugin Repository와 유사한 포지셔닝을 확보하려는 시도로 읽힌다. MCP 표준이 업계에 빠르게 확산되는 가운데, Anthropic이 공식 디렉토리를 통해 품질 기준을 선점하려는 전략적 움직임이다.

---

### 실용성 평가
**즉시 활용 가능**: `/plugin install` 한 줄로 설치가 완료되어 진입 장벽이 낮다. 단, Anthropic의 주의 문구처럼 MCP 서버가 로컬 환경에 접근할 수 있으므로 외부 플러그인은 출처 확인이 필수다. 현재 레포지토리 자체는 디렉토리·메타데이터 저장소 성격이 강하고, 개별 플러그인 품질은 각 플러그인 홈페이지에서 별도 검증해야 한다. 성숙도는 초기 단계지만 Anthropic 직접 관리라는 점에서 내부 플러그인(`/plugins`)의 안정성은 신뢰할 수 있다.

---
