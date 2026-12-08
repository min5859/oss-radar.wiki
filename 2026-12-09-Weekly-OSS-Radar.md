# Weekly OSS Radar - 2026-12-09

> Auto-generated on 2026-12-09 05:02 KST

---

## 1. [prettier/prettier](https://github.com/prettier/prettier)

> Prettier is an opinionated code formatter.

- **Stars**: 52,620
- **Language**: JavaScript
- **Topics**: angular, ast, css, flow, formatter, graphql, html, javascript, json, jsx, less, markdown, prettier, printer, scss, typescript, vue, yaml
- **License**: MIT

### 한줄 요약
Prettier는 코드를 파싱한 뒤 자체 규칙과 최대 줄 길이에 맞춰 다시 출력해 일관된 스타일을 강제하는 opinionated 코드 포맷터입니다. (52,620 stars, MIT, JavaScript)

### 주요 기능
- JavaScript, TypeScript, Flow, JSX, JSON을 지원합니다.
- CSS, SCSS, Less와 HTML, Vue, Angular 포맷팅을 지원합니다.
- GraphQL, Markdown, YAML을 지원하고, 플러그인으로 다른 언어까지 확장할 수 있습니다.
- AST 기반으로 코드를 재출력하며 최대 줄 길이를 고려해 필요하면 줄바꿈합니다.
- 에디터 저장 시 실행, pre-commit hook, CI(`--list-different`) 연동을 지원합니다.

### 사용 시나리오
- 팀 전체의 코드 스타일을 통일하고, 코드 리뷰에서 스타일 지적을 없앨 때 씁니다.
- 에디터 저장 시 자동 포맷팅으로 개인 작업 흐름을 정리할 때 씁니다.
- pre-commit hook이나 CI에서 포맷 위반을 차단할 때 씁니다.
- 프런트엔드 프로젝트에서 JS, CSS, HTML, Markdown 등 여러 형식을 하나의 도구로 처리할 때 씁니다.

### 기술 스택
- 언어는 JavaScript이고 npm 패키지(`prettier`)로 배포됩니다.
- 파서로 입력을 AST로 변환한 뒤, 자체 printer가 규칙에 따라 코드를 다시 출력하는 구조입니다.
- 언어별 파서와 printer를 분리해 plugin 방식으로 확장할 수 있습니다.
- CLI와 API를 모두 제공하고, 웹 Playground에서 바로 체험할 수 있습니다.

### 주목 이유
- 이번 주 급상승한 신규 프로젝트라기보다, 이미 표준으로 자리 잡은 도구가 꾸준히 주목받는 경우입니다. README만으로는 이번 주 이슈나 릴리스를 확인할 수 없습니다.
- 주간 npm 다운로드 배지와 "code style: prettier" 배지가 널리 쓰이고 있어 생태계 영향력이 큽니다.
- AI 코딩 도구가 늘면서 생성 코드를 일관되게 정리하는 포맷터의 필요성이 커지는 흐름과도 맞닿아 있습니다. 다만 이 부분은 일반적인 맥락에서의 추정입니다.

### 실용성 평가
- 즉시 도입할 수 있습니다. `npm install`로 설치하고 에디터나 hook에 연결하면 됩니다.
- 성숙도가 매우 높습니다. CI와 Codecov 배지가 있고, 다수 프로젝트에서 사용됩니다.
- opinionated 도구라 세부 스타일 커스터마이징에는 한계가 있습니다. 팀 합의 없이 도입하면 기존 코드에 대규모 diff가 생길 수 있습니다.
- ESLint 같은 린터와 함께 쓸 때는 규칙 충돌을 조정해야 합니다.

---

## 2. [helm/helm](https://github.com/helm/helm)

> The Kubernetes Package Manager

- **Stars**: 30,697
- **Language**: Go
- **Topics**: chart, charts, cncf, helm, kubernetes
- **License**: Apache-2.0

### 한줄 요약
Helm은 사전 구성된 Kubernetes 리소스 묶음인 Chart를 통해 Kubernetes 애플리케이션의 설치와 관리를 간소화하는 "Kubernetes용 패키지 매니저"입니다.

### 주요 기능
- Artifact Hub 등에서 공개된 Helm Chart를 검색해 Kubernetes에 바로 배포
- 자체 애플리케이션을 Chart로 패키징해 공유
- 템플릿 렌더링 기반의 재현 가능한 빌드와 manifest 관리
- 릴리스 단위의 설치, 업그레이드, 롤백 등 수명주기 관리
- 로컬 디스크나 원격 Chart 저장소에서 Chart를 가져와 사용

### 사용 시나리오
- 클러스터에 데이터베이스나 모니터링 스택 같은 오픈소스를 한 번에 설치할 때
- 환경(dev/staging/prod)별로 값만 바꿔 같은 애플리케이션을 반복 배포할 때
- CI/CD 파이프라인에서 Kubernetes 배포를 자동화하고 릴리스 이력을 관리할 때
- 사내 서비스를 Chart로 만들어 팀 간에 표준화해 공유할 때

### 기술 스택
- 언어: Go (Apache-2.0 라이선스, 모듈 경로 `helm.sh/helm/v4`)
- 구조: 클라이언트 CLI 형태로 로컬, CI/CD 등 어디서든 실행됩니다. 템플릿을 렌더링해 Kubernetes API와 직접 통신합니다.
- Chart 구성: `Chart.yaml`(패키지 설명)과 하나 이상의 Kubernetes manifest 템플릿
- 토픽: chart, charts, cncf, helm, kubernetes

### 주목 이유
Stars는 약 30,697개이며, CNCF 프로젝트로서 Kubernetes 생태계의 사실상 표준 패키지 매니저입니다. 현재 Helm v4가 `main` 브랜치에서 안정 릴리스로 개발되고 있습니다. Helm v3는 `dev-v3`에서 유지보수 모드로 전환되어 버그 수정은 2026년 7월 8일까지, 보안 수정은 2026년 11월 11일까지만 제공됩니다. 그래서 v3에서 v4로의 마이그레이션이 이슈가 되고 있습니다. OpenSSF Scorecard, CII Best Practices 배지도 갖추고 있습니다.

### 실용성 평가
- 즉시 사용: Homebrew, Chocolatey, Winget, Scoop, Snap 등 다양한 패키지 매니저로 설치하면 바로 쓸 수 있습니다.
- 성숙도: 매우 높습니다. 대규모 커뮤니티, 풍부한 문서, 주간 개발자 미팅이 있고 프로덕션 사용 사례가 많습니다.
- 주의점: v3는 보안 수정 종료 시점(2026년 11월 11일)이 이미 지났으므로 v4 전환 계획이 필요합니다. 복잡한 템플릿은 가독성과 디버깅이 어려울 수 있고, 사용하는 Chart의 품질과 보안은 별도로 검증해야 합니다.

---

## 3. [goharbor/harbor](https://github.com/goharbor/harbor)

> Harbor is a CNCF graduated open-source container registry to manage container images and other OCI artifacts securely with policies, role-based access control, vulnerability scans and signing.

- **Stars**: 29,986
- **Language**: Go
- **Topics**: cloud-native, cncf, cncf-project, container, container-management, container-registry, containers, docker, hacktoberfest, helm, kubernetes, registry
- **License**: Apache-2.0

### 한줄 요약
Harbor는 컨테이너 이미지와 Helm chart 같은 OCI 아티팩트를 정책, 접근 제어, 취약점 스캔, 서명으로 안전하게 관리하는 CNCF graduated 오픈소스 컨테이너 레지스트리입니다.

### 주요 기능
- **RBAC**: 'project' 단위로 이미지와 chart에 대한 사용자별 권한을 분리합니다.
- **정책 기반 복제(replication)**: repository, tag, label 필터로 여러 레지스트리 사이에서 이미지를 동기화합니다. 오류가 나면 자동으로 재시도합니다.
- **취약점 스캔**: 이미지를 정기적으로 스캔하고, 취약한 이미지는 배포하지 못하도록 정책으로 막을 수 있습니다.
- **인증 연동**: LDAP/AD와 OIDC를 지원하며 SSO도 가능합니다.
- **운영 기능**: 가비지 컬렉션, 감사 로그, 웹 포털, Swagger 기반 RESTful API를 제공합니다.

### 사용 시나리오
- 사내 프라이빗 레지스트리를 구축해 빌드·실행 환경 가까이에 이미지를 두면 전송 효율이 좋아집니다.
- 멀티 데이터센터나 하이브리드/멀티 클라우드 환경에서 이미지를 복제해 고가용성과 부하 분산을 확보할 수 있습니다.
- CI/CD 파이프라인에서 취약점 스캔과 서명을 거쳐 배포 가능한 이미지만 통과시키는 공급망 보안 게이트로 쓸 수 있습니다.
- 감사 로그가 필요한 규제 환경에서 이미지 접근 이력을 추적할 수 있습니다.

### 기술 스택
- 언어는 Go이고, 라이선스는 Apache-2.0입니다.
- Docker Distribution을 확장한 구조이며, 배포는 Docker Compose(docker 20.10.10+, docker-compose 1.18.0+), Helm Chart(Kubernetes), Harbor Operator로 할 수 있습니다.
- 스캐너, 복제, OIDC는 어댑터 방식으로 확장합니다.
- OCI Distribution 적합성 테스트를 통과했습니다.

### 주목 이유
- 현재 star는 29,986개로 3만 개에 근접했습니다.
- v2.15.0부터 릴리스 아티팩트에 Cosign 서명을 적용했습니다. 이는 소프트웨어 공급망 보안 강화라는 최근 트렌드와 맞닿아 있습니다.
- 위 내용은 README 기준입니다. 이번 주 급등 요인을 보여 주는 근거는 README에 없습니다.
- 격주로 커뮤니티 미팅을 열고, OpenSSF Scorecard와 CII Best Practices 배지를 달고 있습니다. 활발히 관리되는 프로젝트라는 신호입니다.

### 실용성 평가
- CNCF graduated 프로젝트이고 2019년 Cure53 보안 감사를 받았으며, 도입 사례(ADOPTERS)도 많아 프로덕션 도입 성숙도가 높습니다.
- 데모 서버(demo.goharbor.io)로 먼저 써 볼 수 있습니다.
- `main` 브랜치는 불안정할 수 있으므로 반드시 정식 릴리스를 사용해야 합니다.
- 여러 컴포넌트로 구성되어 운영 부담이 있고, 스토리지·DB 설계와 가비지 컬렉션 정책을 사전에 계획해야 합니다.

---

## 4. [grafana/loki](https://github.com/grafana/loki)

> Like Prometheus, but for logs.

- **Stars**: 29,476
- **Language**: Go
- **Topics**: cloudnative, grafana, hacktoberfest, logging, loki, prometheus
- **License**: AGPL-3.0

### 한줄 요약
Grafana Loki는 로그 본문 대신 라벨만 인덱싱하는 방식으로, "로그를 위한 Prometheus"를 표방하는 수평 확장형·고가용성·멀티 테넌트 로그 집계 시스템입니다.

### 주요 기능
- **라벨 기반 인덱싱**: 로그 전문(full-text) 인덱싱을 하지 않고 압축된 비정형 로그와 메타데이터만 저장하므로 운영이 단순하고 비용이 낮습니다.
- **Prometheus 라벨 호환**: 같은 라벨로 메트릭과 로그를 오가며 조회할 수 있습니다.
- **Kubernetes 친화적**: Pod 라벨 같은 메타데이터를 자동으로 수집·인덱싱합니다.
- **유연한 배포**: 단일 바이너리(monolith)부터 마이크로서비스까지 지원하고, 멀티 테넌시도 지원합니다.
- **부속 도구**: LogCLI, Loki Canary, Docker Driver 등을 제공합니다.

### 사용 시나리오
- Kubernetes 클러스터의 Pod 로그를 중앙에 모아 장애 조사에 활용합니다.
- Grafana 대시보드에서 메트릭 이상 징후를 확인한 뒤, 같은 라벨로 해당 시점의 로그를 바로 조회합니다.
- 비용에 민감한 대규모 로그 저장소를 구축할 때 쓸 수 있습니다.
- Loki Canary로 로그 유실 여부를 모니터링할 수 있습니다.

### 기술 스택
- 언어는 Go이고, 라이선스는 AGPL-3.0입니다. 일부 구성요소는 Apache-2.0 예외가 적용됩니다.
- 표준 스택은 Alloy(수집 에이전트), Loki(저장·쿼리), Grafana(시각화) 3개로 구성됩니다.
- Promtail은 feature complete 상태가 되어 개발이 Alloy로 이전되었습니다.
- 로컬에서는 `go build ./cmd/loki`로 의존성 없이 단독 실행할 수 있습니다.

### 주목 이유
- Star가 29,476개에 달하는 로그 분야의 대표 프로젝트로, 클라우드 네이티브·옵저빙빌리티 트렌드의 중심에 있습니다.
- Promtail에서 Alloy로 수집 에이전트가 전환되는 시기입니다.
- 2026년 3월 16일부터 Helm 차트가 `grafana-community/helm-charts`로 분리되어, 이 변화가 커뮤니티의 관심을 받고 있습니다. 기존 저장소의 차트는 GEL 사용자용으로만 유지됩니다.

### 실용성 평가
- 오랜 기간 검증된 성숙한 프로젝트라 프로덕션에서 바로 쓸 수 있고, ADOPTERS.md에 도입 사례가 있습니다. 공식 문서도 풍부합니다.
- 전문 검색이 필요한 용도에는 한계가 있고, 라벨 설계(카디널리티 관리)가 성능을 좌우합니다.
- AGPL-3.0 라이선스는 상용 서비스에 쓸 때 사전 검토가 필요합니다.
- Helm 차트가 이전되었으므로 배포 시 새 저장소를 확인해야 합니다.

---

## 5. [rancher/rancher](https://github.com/rancher/rancher)

> Complete container management platform

- **Stars**: 26,186
- **Language**: Go
- **Topics**: cattle, containers, docker, kubernetes, orchestration, rancher
- **License**: Apache-2.0

### 한줄 요약
Rancher는 SUSE가 관리하는 오픈소스 컨테이너 관리 플랫폼으로, 여러 환경에 걸친 Kubernetes 클러스터를 한곳에서 운영하고 관리하게 해 줍니다.

### 주요 기능
- 온프레미스, 클라우드, 엣지 등 어디서나 Kubernetes 클러스터를 배포하고 중앙에서 관리합니다.
- Docker 한 줄 명령(`docker run -d ... rancher/rancher`)으로 빠르게 시작할 수 있습니다.
- IT 요구사항(인증, 접근 제어, 정책 등) 충족을 지원하는 엔터프라이즈 운영 기능을 제공합니다.
- DevOps 팀이 셀프서비스로 쓸 수 있는 웹 UI와 API를 제공합니다.
- AWS Marketplace에서 SUSE Rancher for EKS로도 제공됩니다.

### 사용 시나리오
- 여러 클라우드와 데이터센터에 흩어진 Kubernetes 클러스터를 단일 콘솔에서 통합 관리하려는 조직에 맞습니다.
- 운영 환경의 멀티 클러스터를 표준화하고, 팀별 권한을 분리해야 하는 플랫폼 엔지니어링 팀에 적합합니다.
- PoC나 테스트 용도로 로컬 Docker에서 빠르게 띄워 보는 데에도 쓸 수 있습니다.

### 기술 스택
- 주 언어는 Go이고, 라이선스는 Apache-2.0입니다.
- 이 저장소는 패키징용 메타 레포입니다. 코드 대부분을 담고 있으며, 나머지 모듈은 `go.mod`에 정리된 여러 Rancher 프로젝트와 오픈소스 라이브러리에 나뉘어 있습니다.
- 토픽은 kubernetes, docker, containers, orchestration, cattle 등입니다.
- 컨테이너 이미지(`rancher/rancher`)로 배포하며, 빌드는 `docs/build.md`로 커스터마이징합니다.

### 주목 이유
- 현재 안정 버전은 v2.16.0(`rancher/rancher:stable`)이며, 이번 릴리스로 다시 관심을 받고 있습니다.
- star는 26,186개로, 2014년부터 이어 온 대표적인 Kubernetes 관리 플랫폼입니다.
- 멀티 클러스터와 하이브리드 환경이 늘면서 중앙 관리 도구 수요가 계속 커지는 흐름과 맞닿아 있습니다.

### 실용성 평가
- 성숙도가 높고 SUSE가 상용 지원을 하므로 운영 환경에 바로 도입할 수 있습니다.
- 퀵스타트는 `--privileged` 컨테이너 하나로 실행되므로 테스트용으로만 쓰는 편이 좋습니다. 운영 환경에서는 공식 설치 문서의 HA 방식을 따라야 합니다.
- 버전별 OS와 하드웨어 요구사항은 Support Matrix에서 확인해야 합니다.
- README의 일부 링크는 release/v2.8 브랜치를 가리키는 등 최신이 아닙니다. 상세 정보는 공식 문서를 참고하세요.

---
