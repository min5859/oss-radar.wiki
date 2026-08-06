# Weekly OSS Radar - 2026-08-07

> Auto-generated on 2026-08-07 05:02 KST

---

## 1. [google/guava](https://github.com/google/guava)

> Google core libraries for Java

- **Stars**: 51,601
- **Language**: Java
- **Topics**: guava, java
- **License**: Apache-2.0

### 한줄 요약
Guava는 Google이 개발한 Java 핵심 라이브러리 모음으로, 컬렉션·동시성·I/O·문자열·해싱 등 반복적인 개발 작업을 안정적인 API로 단순화한다.

### 주요 기능
- `Multimap`, `Multiset`, 불변 컬렉션 등 Java 표준 컬렉션을 보완하는 자료구조 제공
- 그래프 처리와 동시성 프로그래밍을 위한 고수준 API 지원
- I/O, 문자열, 해싱, 원시 타입 처리에 필요한 범용 유틸리티 포함
- JRE와 Android 환경에 맞춘 별도 배포판 제공
- 비실험 API의 장기적인 바이너리 호환성 보장

### 사용 시나리오
복잡한 컬렉션 변환, 불변 데이터 모델, 캐시·비동기 작업, 파일 처리, 문자열 검증 등이 필요한 Java 서버와 라이브러리에 적합하다. Android 호환성이 필요하면 `33.6.0-android`, 일반 Java 환경에서는 `33.6.0-jre`를 선택할 수 있다.

### 기술 스택
주 언어는 Java이며 Apache-2.0 라이선스로 배포된다. JRE 배포판은 JDK 8 이상을 요구하고, Android 배포판은 API level 24에서도 테스트된다. Maven 좌표는 `com.google.guava:guava`이며, 런타임 연결에 `failureaccess:1.0.3`이 필요하다. Maven과 Gradle을 모두 지원하고 Linux·Windows의 여러 OpenJDK 버전에서 검증된다.

### 주목 이유
51,601 Stars를 확보한 Java 생태계의 대표적인 기반 라이브러리로, Google 내부뿐 아니라 수많은 외부 프로젝트에서 활용된다. 최신 README 기준 버전은 `33.6.0`이며, Java 8 호환성과 Android 지원을 유지하면서 꾸준히 관리된다는 점에서 이번 주에도 살펴볼 가치가 높다.

### 실용성 평가
성숙도와 실전 검증 수준이 높아 즉시 도입하기 좋다. 다만 `@Beta` API는 변경·삭제될 수 있으므로 공개 라이브러리에서는 Guava Beta Checker 사용을 권장한다. 객체의 직렬화 형식은 장기 호환이 보장되지 않으며, 신뢰할 수 없는 입력을 방어하는 보안 경계로 사용해서도 안 된다.

---

## 2. [goauthentik/authentik](https://github.com/goauthentik/authentik)

> The authentication glue you need.

- **Stars**: 23,020
- **Language**: Python
- **Topics**: authentication, authentik, authorization, kubernetes, oauth2, oauth2-client, oauth2-server, oidc, oidc-client, oidc-provider, proxy, reverse-proxy, saml, saml-idp, saml-sp, security, sso
- **License**: NOASSERTION

### 한줄 요약
authentik은 소규모 홈랩부터 대규모 Kubernetes 클러스터까지 지원하는 self-hosted 오픈소스 Identity Provider(IdP) 및 SSO 플랫폼이다.

### 주요 기능
- SAML, OAuth2/OIDC, LDAP, RADIUS 등 다양한 인증·인가 프로토콜 지원
- 여러 애플리케이션의 로그인과 사용자 계정을 하나의 SSO 환경으로 통합
- IdP뿐 아니라 proxy·reverse proxy 기반의 기존 서비스 인증 연동 제공
- Docker Compose, Kubernetes Helm Chart, AWS CloudFormation 등 다양한 배포 방식 지원
- 엔터프라이즈 환경에서 Okta, Auth0, Entra ID, Ping Identity 대체 가능

### 사용 시나리오
홈랩이나 사내 도구의 계정을 통합하거나, 여러 웹 서비스 앞에 중앙 인증 계층을 구축할 때 적합하다. 조직에서는 외부 SaaS IdP 의존도와 비용을 줄이면서 자체 인프라에서 사용자·접근 정책을 관리할 수 있다. 대규모 환경은 Kubernetes로 확장하고, 소규모 테스트 환경은 Docker Compose로 빠르게 구성할 수 있다.

### 기술 스택
주 언어는 Python이며, 웹 관리 화면과 core·web·outpost로 분리된 빌드 구조를 갖는다. Docker 컨테이너를 기본 배포 단위로 사용하고 Kubernetes, Helm, AWS CloudFormation을 지원한다. 인증 표준을 중심으로 각 애플리케이션과 연결되는 확장형 아키텍처가 특징이다.

### 주목 이유
GitHub Star **23,020개**를 확보한 성숙한 프로젝트로, 보안·데이터 주권과 SaaS 비용 절감을 중시하는 self-hosted 인프라 흐름에 부합한다. 특히 다양한 레거시·현대 인증 프로토콜을 한 제품에서 처리하고, 홈랩부터 엔터프라이즈까지 포괄한다는 점이 지속적인 관심의 배경이다.

### 실용성 평가
공식 설치 문서와 여러 배포 옵션이 준비되어 있어 즉시 도입 가능한 수준이다. 다만 인증 시스템은 장애 시 전체 서비스 접근에 영향을 주므로 운영 환경에서는 고가용성, 백업, 업그레이드 및 보안 정책을 먼저 설계해야 한다. 저장소 정보에는 라이선스가 `NOASSERTION`으로 표시되지만, README상 core는 **MIT**, 문서는 **CC BY-SA 4.0**, Enterprise 기능은 별도 라이선스이므로 사용 범위를 확인해야 한다.

---

## 3. [requestly/requestly](https://github.com/requestly/requestly)

> Community hub for Requestly API Client — bugs, feature requests, and roadmap. The privacy-first Postman alternative.

- **Stars**: 6,747
- **Topics**: api-client, api-testing, developer-tools, git-sync, graphql, grpc, open-source, postman-alternative, privacy-first, rest-api, websocket
- **License**: NOASSERTION

### 한줄 요약
Requestly API Client는 로컬 저장·Git Sync·Self-hosting을 지원해 데이터 통제권을 보장하는 privacy-first Postman 대안이다.

### 주요 기능
- REST API 요청을 저장하고 반복 테스트하는 Playground 제공
- 요청 전·응답 후 실행되는 Pre & Post Scripts 지원
- cURL, Postman, OpenAPI 형식의 간편한 Import/Export 제공
- Schema introspection과 자동 완성을 갖춘 GraphQL 테스트 지원
- API Collections의 Git Sync 및 클라우드가 필요 없는 Local Workspaces 지원

### 사용 시나리오
Postman에서 기존 Collections를 한 번에 이전하거나, 보안 정책상 API 명세와 인증 정보를 외부 클라우드에 저장할 수 없는 팀에 적합하다. 개발자는 로컬에서 REST·GraphQL API를 테스트하고 Git 기반 코드 리뷰 방식으로 Collections를 협업할 수 있다. 최대 10명의 협업자는 무료로 이용할 수 있으며, 조직은 Team Projects 또는 On-prem 배포를 선택할 수 있다.

### 기술 스택
Git-native 구조를 중심으로 로컬 파일, 팀 동기화, Self-hosted 환경을 지원한다. macOS Apple Silicon·Intel, Windows, Linux용 데스크톱 클라이언트를 제공하며 REST, GraphQL, cURL, Postman, OpenAPI 생태계와 연동된다. 다만 실제 API Client는 closed-source이므로 구현 언어, 내부 의존성, 성능 수치는 공개되지 않았다.

### 주목 이유
6,747 Stars를 확보했으며, API 데이터 주권과 벤더 종속 회피 수요가 커지는 흐름에서 “가볍고 Git 친화적인 Postman 대안”이라는 위치가 뚜렷하다. 기존 HTTP Interceptor 중심 프로젝트에서 API Client로 투자 방향을 확장한 점도 관심 요인이다.

### 실용성 평가
주요 OS용 다운로드와 문서, Import 기능이 마련돼 있어 즉시 도입하기 쉽다. SSO, SAML, Audit Logs 등 Enterprise 기능도 제공한다. 다만 이 저장소는 버그·기능 요청·Roadmap을 위한 Community Hub이며 제품 소스는 포함하지 않는다. 저장소는 GNU AGPLv3이지만 API Client 자체는 proprietary software이므로, 오픈소스 제품으로 오해하지 말고 라이선스와 배포 조건을 별도로 검토해야 한다.

---

## 4. [FlorianBruniaux/claude-code-ultimate-guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide)

> The most comprehensive Claude Code guide: agentic workflows, hooks, skills, MCP servers, quizzes, and production-ready templates. 430K+ lines.

- **Stars**: 5,677
- **Language**: Python
- **Topics**: agentic-coding, ai-assistant, ai-coding, ai-pair-programming, ai-security, anthropic, best-practices, claude, claude-code, claude-code-guide, claude-code-tutorial, cli-tool, coding-assistant, cursor-alternative, developer-tools, llm, mcp-servers, prompt-engineering, tutorial, vibe-coding
- **License**: CC-BY-SA-4.0

### 한줄 요약
Claude Code의 기본 개념부터 agentic workflow, 보안, MCP, TDD·SDD·BDD까지 체계적으로 학습하고 실무에 적용할 수 있는 종합 가이드입니다.

### 주요 기능
- 약 700페이지·430K+ lines 규모의 문서와 7개 모듈, 48개 Mermaid 다이어그램 제공
- Agent, Skill, Hook 등을 포함한 275개 실전 템플릿과 473문항 퀴즈 제공
- 17개 도구와 13개 slash command를 갖춘 `npx` 기반 MCP Server 지원
- 28개 CVE와 655개 악성 Skill 패턴을 추적하는 보안 위협 데이터베이스 운영
- 개발자뿐 아니라 Tech Lead, CTO, PM, DevOps 등 역할별 학습 경로 제공

### 사용 시나리오
Claude Code 입문자는 8~11시간 분량의 학습 경로와 Cheat Sheet로 핵심 사용법을 익힐 수 있습니다. 숙련자는 Agent·Skill·Hook 선택 기준, context 관리, multi-agent 구성과 CI/CD 통합을 참고해 팀 워크플로를 설계할 수 있습니다. 조직 도입 전에는 MCP 검증 절차와 보안 Hook을 활용해 권한, prompt injection, 데이터 유출 위험을 점검하는 용도로 적합합니다.

### 기술 스택
주 언어는 Python이며 Markdown·YAML 기반 문서, Bash·PowerShell Hook, Mermaid 다이어그램으로 구성됩니다. MCP Server는 Node.js의 `npx`로 실행되며, machine-readable index와 CLI 중심 도구를 제공하는 문서·템플릿·보안 데이터베이스 결합형 구조입니다.

### 주목 이유
5,677 Stars를 확보했고 2026년 7월 29일 기준 v3.41.1까지 갱신됐습니다. 단순 설정 모음과 달리 6개월간의 실전 경험, 방법론별 판단 기준, 대규모 템플릿과 퀴즈, AI 공급망 보안을 함께 다룬다는 점이 agentic coding 확산 흐름과 맞물립니다.

### 실용성 평가
문서와 템플릿은 즉시 활용할 수 있고 분량·업데이트 수준도 높아 성숙한 학습 자료에 가깝습니다. 다만 템플릿을 무검증 복사하기보다 프로젝트 권한과 보안 정책에 맞춰 조정해야 합니다. 일부 성능·오류율·context 임계치 수치는 원 출처와 실제 환경에서 재검증할 필요가 있으며, CC BY-SA 4.0의 저작자 표시와 동일조건변경허락도 준수해야 합니다.

---

## 5. [universal-ctags/ctags](https://github.com/universal-ctags/ctags)

> A maintained ctags implementation

- **Stars**: 7,262
- **Language**: C
- **Topics**: code-analysis, code-completion, code-navigation, code-reading, code-summarization, ctags, developer-tools, tagjumping
- **License**: GPL-2.0

### 한줄 요약
Universal Ctags는 다양한 프로그래밍 언어의 소스 코드에서 함수·클래스·변수 같은 객체를 추출해 편집기와 개발 도구용 인덱스를 생성하는, 지속적으로 유지보수되는 `ctags` 구현체다.

### 주요 기능
- 개선된 C/C++ 파서를 비롯해 폭넓은 프로그래밍 언어를 지원한다.
- 태그 파일을 생성해 코드 탐색, 정의 이동, 자동 완성 및 코드 분석을 돕는다.
- `optlib`을 통해 명령행과 정규 표현식으로 사용자 정의 언어 파서를 만들 수 있다.
- Emacs 형식의 `TAGS` 파일 생성과 실험적 interactive mode를 제공한다.
- Windows 일일 빌드, Unix-like nightly build, macOS Homebrew 패키지를 지원한다.

### 사용 시나리오
대규모 코드베이스를 Vim·Emacs 같은 편집기에서 탐색하거나, IDE 및 정적 분석 도구에 심볼 인덱스를 공급할 때 유용하다. 자체 DSL이나 사내 설정 언어도 `optlib`으로 파서를 정의해 별도의 완전한 파서 개발 없이 태그 탐색을 적용할 수 있다.

### 기술 스택
핵심 구현 언어는 C이며, 빌드는 Autoconf·Automake·GNU make 기반이다. Linux, macOS, Windows 10 WSL을 지원하고 AppVeyor, CircleCI, GitHub Actions, Coverity, Coveralls 및 Valgrind를 활용해 빌드 안정성·정적 분석·테스트 커버리지·메모리 오류를 점검한다. 라이선스는 GPL-2.0이다.

### 주목 이유
7,262개의 GitHub Star를 확보한 성숙한 개발자 도구로, 개발이 중단된 Exuberant Ctags의 계보를 이어가면서 최신 언어 파서와 확장성을 꾸준히 개선하고 있다. AI 코딩 도구와 코드 검색 환경에서도 빠르고 범용적인 심볼 인덱싱 기반 기술의 가치가 커지고 있어 다시 주목할 만하다.

### 실용성 평가
주요 운영체제용 최신 빌드와 상세한 man page가 제공돼 즉시 도입하기 좋다. 다만 고정된 안정 버전보다 daily·nightly build 중심이며, Exuberant Ctags의 `~/.ctags` 대신 `~/.ctags.d/*.ctags`를 사용하고 kind 명명 규칙도 더 엄격하므로 기존 설정 이전 시 호환성 검토가 필요하다. CVE-2022-4515는 2016년 수정으로 영향받지 않는다.

---
