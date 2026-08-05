# Weekly OSS Radar - 2026-08-06

> Auto-generated on 2026-08-06 05:02 KST

---

## 1. [vercel/next.js](https://github.com/vercel/next.js)

> The React Framework

- **Stars**: 141,503
- **Language**: JavaScript
- **Topics**: blog, browser, compiler, components, hybrid, nextjs, node, react, server-rendering, ssg, static, static-site-generator, universal, vercel
- **License**: MIT

### 한줄 요약
Next.js는 최신 React 기능과 Rust 기반 빌드 도구를 결합해 고성능 풀스택 웹 애플리케이션을 개발하는 Vercel의 프레임워크다.

### 주요 기능
- 서버 렌더링(SSR), 정적 사이트 생성(SSG), 하이브리드 렌더링 지원
- React 기반 UI와 서버 기능을 하나의 프로젝트에서 구현
- Rust 기반 JavaScript 도구를 통한 빠른 빌드와 개발 환경 제공
- 블로그부터 대규모 서비스까지 대응하는 라우팅·컴파일·최적화 기능
- 공식 문서, Learn Next.js 과정, Showcase 및 활발한 커뮤니티 제공

### 사용 시나리오
검색 노출과 초기 표시 속도가 중요한 기업 홈페이지, 콘텐츠 중심 블로그, 전자상거래, SaaS 대시보드 등에 적합하다. 페이지별로 정적 생성과 서버 렌더링을 조합해야 하거나 React를 이용해 프론트엔드와 서버 로직을 통합하려는 팀에 특히 유용하다.

### 기술 스택
주요 언어는 JavaScript이며 React와 Node.js 생태계를 기반으로 한다. 컴파일과 빌드 성능을 높이기 위해 Rust 기반 도구를 통합했고, 컴포넌트 중심 구조와 서버 렌더링·정적 생성·범용 실행을 지원한다. 라이선스는 상업적 활용이 가능한 MIT다. README에는 구체적인 현재 버전이나 성능 수치가 명시되어 있지 않다.

### 주목 이유
141,503개의 star를 확보한 대표적인 React 프레임워크로, 이미 세계적인 대기업들이 사용하고 있다. 풀스택 React와 서버 렌더링 수요가 계속 확대되는 가운데 Vercel의 지속적인 개발, 대규모 사용자층, Rust 기반 도구를 통한 빌드 성능 강화가 꾸준한 관심의 배경이다.

### 실용성 평가
문서, 학습 과정, 사례 모음, GitHub Discussions, Discord가 잘 갖춰져 있어 즉시 도입 가능한 성숙한 프로젝트다. `good first issue`도 제공해 기여 진입 장벽이 낮다. 다만 기능과 렌더링 모델이 빠르게 발전하므로 버전별 변경 사항을 확인해야 하며, 보안 취약점은 공개 issue가 아닌 Vercel의 책임 있는 공개 절차로 신고해야 한다.

---

## 2. [foss42/apidash](https://github.com/foss42/apidash)

> API Dash is a beautiful AI-powered open-source cross-platform (Desktop & Mobile) API Client built using Flutter which can help you easily create & customize your HTTP & GraphQL API requests, visually inspect responses and generate API integration code. A lightweight alternative to postman/insomnia.

- **Stars**: 2,868
- **Language**: Dart
- **Topics**: api, api-client, api-testing, dart, developer-tools, flutter, flutter-apps, flutter-desktop, graphql, graphql-api, graphql-client, gssoc, hacktoberfest, http-client, http-requests, postman, rest-api, server-sent-events, websocket
- **License**: Apache-2.0

### 한줄 요약

API Dash는 Flutter로 제작된 AI 기반 오픈소스 크로스플랫폼 API Client로, HTTP·GraphQL 요청 작성부터 응답 확인과 연동 코드 생성까지 지원하는 Postman·Insomnia의 경량 대안이다.

### 주요 기능

- `GET`, `POST`, `PUT`, `PATCH`, `DELETE` 등 HTTP 요청과 GraphQL, SSE/Streaming, AI API 테스트를 지원한다.
- Postman·Insomnia·cURL·OpenAPI·HAR 컬렉션을 가져오고, 요청을 폴더와 컬렉션으로 관리할 수 있다.
- JSON·XML·YAML뿐 아니라 이미지, PDF, 영상, 음성 등 다양한 MIME 응답을 앱에서 직접 미리 보고 다운로드한다.
- DashBot을 통해 요청 디버깅, 문서·코드 생성을 수행하며, cURL·Dart·JavaScript·Python·Rust·Swift 등 20여 개 언어·라이브러리 조합의 연동 코드를 생성한다.
- 데이터를 로컬 디스크에 저장하고 HAR로 내보낼 수 있어 외부 서버에 요청 정보를 보관하지 않아도 된다.

### 사용 시나리오

백엔드 API를 빠르게 호출·검증하거나, Flutter 앱에서 사용할 Dart 코드를 생성하고, 이미지·PDF를 반환하는 멀티미디어 API를 시각적으로 점검할 때 유용하다. 기존 Postman 컬렉션을 가져와 데스크톱과 iOS/iPad 환경에서 이어서 작업하려는 개발팀에도 적합하다.

### 기술 스택

주요 언어는 Dart이며 Flutter 기반의 단일 코드베이스로 macOS, Windows, Linux, iOS/iPad를 지원한다. 요청·응답 처리, 로컬 영속화, 컬렉션 구조, 다중 Code Generator와 local/cloud LLM 기반 DashBot을 결합한 구조다. 라이선스는 Apache-2.0이며 현재 README에 소개된 최신 버전은 v0.5.0이다.

### 주목 이유

2,868 Stars를 확보했고 Trendshift에 등재됐으며, GSoC 2025 참여에 이어 GSoC 2026 아이디어·지원 안내와 주간 미팅을 공개해 기여 생태계가 활발하다. AI 보조 기능과 멀티미디어 응답 미리보기는 기존 API Client와 차별화되는 요소다.

### 실용성 평가

HTTP·GraphQL 중심 업무에는 즉시 활용할 수준이지만, macOS·Windows·Linux 배포 링크가 아직 개발용 설치 안내이며 WebSocket·MQTT·gRPC는 미지원 이슈로 남아 있다. 핵심 기능은 충분히 실용적이나 조직 도입 전 인증정보 관리, 대규모 컬렉션 안정성, 미지원 프로토콜 여부를 검증하는 것이 좋다.

---

## 3. [teaql/teaql-agent-kit](https://github.com/teaql/teaql-agent-kit)

> A model-mediated harness for reliable agentic software development.

- **Stars**: 2,803
- **Topics**: agentic-coding, ai-coding, code-generation, coding-agent, ddd, developer-tools, domain-driven-design, java, rust, semantic-guardrails, semantic-modeling, teaql
- **License**: MIT

### 한줄 요약

TeaQL Agent Kit은 요구사항과 코드 사이에 실행 가능한 KSML 도메인 모델과 결정론적 검증 단계를 배치해, 코딩 에이전트의 개발 과정을 통제·감사하는 모델 중심 하네스입니다.

### 주요 기능

- 요구사항을 KSML 중간 표현으로 저장해 사람과 도구가 함께 검토·수정
- 모델 오류·경고·개선안을 결정론적으로 평가하고 수리 지침 제공
- 검증된 모델에서 Java·Rust용 타입 안전 도메인 API와 작업공간 생성
- 조회 목적·설명, 쓰기 감사 사유, `UserContext` 등 런타임 정책 강제
- 컴파일·테스트·정책 검사·실행 결과를 연결한 증거 기반 완료 절차 제공

### 사용 시나리오

DDD 기반 업무 시스템을 AI 코딩 에이전트로 구현하면서 도메인 구조와 데이터 변경을 엄격히 관리할 때 적합합니다. Android, Compose Desktop, Spring Boot, Quarkus, Micronaut, CLI·TUI 애플리케이션뿐 아니라 Linux `/proc` 같은 외부 기능도 타입화된 경계로 다룰 수 있습니다. 사람은 모델을 병렬 검토하고, 에이전트는 생성·구현·시험을 계속 진행할 수 있습니다.

### 기술 스택

핵심은 XML 형태의 KSML, `SKILL.md` 기반 에이전트 절차, 모델 평가기와 Generation Service입니다. 생성 대상은 Java와 Rust이며 SQLite, PostgreSQL, MySQL 등을 지원합니다. 타입 쿼리, 관계 그래프, 감사 가능한 영속화, capability sandbox를 결합하고, 생성 라이브러리와 편집 가능한 업무 코드를 분리합니다. 저장소 자체는 애플리케이션보다 하네스 명세와 참조 구현에 가깝고 MIT 라이선스입니다.

### 주목 이유

현재 2,803 stars를 확보했으며 agentic-coding, semantic-guardrails, DDD 흐름이 만나는 프로젝트입니다. 단순한 prompt-to-code 대신 모델 검증→타입 계약 생성→제약된 구현이라는 구조를 제시해, AI 코딩의 신뢰성과 감사 가능성 문제에 구체적으로 대응한다는 점이 주목할 만합니다.

### 실용성 평가

Agent Skill은 `npx skills add teaql/teaql-agent-kit --skill build-teaql-app`으로 바로 설치할 수 있고 Java·Rust 실행 예제도 제공됩니다. 다만 두 런타임의 성숙도와 기능 범위가 다르며, `/latest/` 서비스는 변경될 수 있습니다. Generation Service 의존성, KSML 학습 비용, 생성 코드 재생성 경계를 먼저 검증해야 하므로 소규모 시범 도입 후 운영 적용하는 편이 안전합니다.

---

## 4. [ever-co/ever-gauzy](https://github.com/ever-co/ever-gauzy)

> Ever® Gauzy™ - Open Business Management Platform (ERP/CRM/HRM/ATS/PM) - https://gauzy.co

- **Stars**: 4,246
- **Language**: TypeScript
- **Topics**: accounting, billing, bookkeeping, crm, crm-platform, erp, expenses, hr, human-resources, invoices, invoicing, issue-tracker, payroll, productivity, project-management, salary, team-management, time-tracker, time-tracking, timetracking
- **License**: AGPL-3.0

### 한줄 요약
Ever Gauzy는 ERP·CRM·HRM·ATS·프로젝트 관리와 근무시간 추적을 하나로 통합한 TypeScript 기반 오픈소스 비즈니스 관리 플랫폼이다.

### 주요 기능
- 직원·계약자 관리, 온보딩, 휴가 승인, 급여·성과·근무시간 추적
- CRM, 영업 파이프라인, 고객·리드·공급업체 및 일정 관리
- 프로젝트·작업·목표·KPI·OKR 관리와 생산성 모니터링
- 회계, 청구서, 견적, 결제, 수입·지출 및 재고·공급망 관리
- Headless APIs, 역할·권한, 다국어·다중 통화, 데이터 가져오기·내보내기 제공

### 사용 시나리오
에이전시나 원격 팀은 프로젝트별 작업시간과 비용을 계산하고 청구서까지 연결할 수 있다. 중소기업은 인사·영업·회계 도구를 하나로 통합할 수 있으며, 플랫폼 사업자는 Headless APIs를 이용해 자체 웹·모바일 UI를 구축할 수 있다. Desktop Timer는 스크린샷과 활동 기록이 필요한 계약자 관리에도 적합하다.

### 기술 스택
주 언어는 TypeScript이며, 백엔드는 Node.js·NestJS, 프런트엔드는 Angular·RxJS·Ngx-admin으로 구성된다. Nx·Lerna 기반 모노레포 구조와 TypeORM·MikroORM·Knex를 사용한다. SQLite로 빠르게 시험할 수 있고 운영 환경에는 PostgreSQL 14 이상, Docker·Kubernetes가 권장된다. Redis, OpenSearch, MinIO, Jitsu, Cube, Zipkin 등으로 확장 가능한 인프라 구성을 지원한다.

### 주목 이유
GitHub Star 4,246개를 확보했고 Trendshift 활동 지표에 등재된 대형 통합 업무 플랫폼이다. 최근 Ever Works와 React·Next.js 기반 Ever Teams가 생태계에 추가되면서 Gauzy의 Headless APIs 활용 범위도 넓어졌다. 여러 SaaS를 조합하던 흐름에서 자체 호스팅 가능한 통합 ERP·HRM 수요가 커지는 점도 주목 요소다.

### 실용성 평가
Docker Compose와 데모, Windows·macOS·Linux용 앱이 있어 체험은 즉시 가능하다. 다만 SaaS는 아직 Alpha이며 전체 로컬 빌드는 오래 걸리고 운영 구성도 복잡하다. README의 라이선스 안내에는 Community·Small Business·Enterprise 조건이 별도로 제시되므로, AGPL-3.0 표기만 믿지 말고 실제 배포·상업 이용 전 `LICENSE.md`를 반드시 확인해야 한다.

---

## 5. [tuist/tuist](https://github.com/tuist/tuist)

> Your platform team, as a service

- **Stars**: 5,759
- **Language**: Swift
- **Topics**: gradle, ios, objective-c, productivity, scalability, swift, xcode
- **License**: NOASSERTION

### 한줄 요약

Tuist는 Xcode 프로젝트 관리부터 빌드·테스트 최적화와 배포 전 분석까지 통합한 Swift 앱 개발용 가상 플랫폼 팀 서비스다.

### 주요 기능

- 선언적 설정을 기반으로 관리하기 쉬운 Xcode 프로젝트를 자동 생성한다.
- content-addressable cache로 로컬과 CI 환경의 빌드 결과를 공유해 빌드 시간을 줄인다.
- 변경된 파일의 영향 범위를 계산해 필요한 테스트만 선택적으로 실행한다.
- Swift Package Index 패키지의 의존성 해석을 Registry로 가속한다.
- Build insights, Bundle insights, Previews를 통해 성능 분석과 앱 공유를 지원한다.

### 사용 시나리오

모듈이 많고 빌드 시간이 긴 iOS·macOS 프로젝트, 여러 개발자와 CI가 동일한 캐시를 공유해야 하는 팀, 복잡한 `.xcodeproj` 충돌을 줄이려는 조직에 적합하다. 기존 프로젝트에는 `mise x tuist@latest -- tuist init`으로 도입할 수 있으며, 링크 하나로 테스트용 앱을 공유하는 내부 QA 흐름에도 활용할 수 있다.

### 기술 스택

주요 언어는 Swift이며 Xcode, Objective-C, Swift Package 생태계와 통합된다. 저장소는 CLI, Swift 기반 iOS·macOS 앱, Rust 기반 분산 캐시 메시 서비스 Kura, 문서와 Handbook을 포함한 monorepo 구조다. 프로젝트 생성·캐시·테스트·분석 기능이 하나의 플랫폼으로 연결된 점이 특징이다.

### 주목 이유

GitHub Stars 5,759개와 다수 기업의 실제 사용 사례를 확보해 성숙한 Apple 개발 도구로 평가된다. 최근 모바일 조직이 빌드 비용, CI 대기 시간, 프로젝트 확장성 문제를 플랫폼 엔지니어링으로 해결하려는 흐름과 맞물린다. 향후 Android, React Native, Flutter로 확장하겠다는 방향도 관심을 높이는 요소다.

### 실용성 평가

문서, 예제, 커뮤니티와 즉시 실행 가능한 설치 경로가 있어 Swift 팀은 바로 시험할 수 있다. 특히 대규모 프로젝트일수록 효과가 크지만, 소규모 앱에는 설정과 인프라 운영 비용이 과할 수 있다. 캐시와 일부 플랫폼 기능의 운영 조건을 사전에 확인해야 하며, 저장소 라이선스가 `NOASSERTION`으로 표시되어 있으므로 상업적 도입 전 구성 요소별 라이선스를 검토하는 것이 안전하다.

---
