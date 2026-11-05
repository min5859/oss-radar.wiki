# Weekly OSS Radar - 2026-11-06

> Auto-generated on 2026-11-06 05:02 KST

---

## 1. [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)

> Browser automation CLI for AI agents

- **Stars**: 45,786
- **Language**: Rust
- **License**: Apache-2.0

### 한줄 요약
**agent-browser**는 AI 에이전트가 셸 명령 한 줄씩 브라우저를 조작할 수 있게 해 주는 Rust 기반 네이티브 브라우저 자동화 CLI입니다. 페이지를 접근성 트리(accessibility tree)로 읽고, 요소를 참조(ref)로 지정해 동작시킵니다.

### 주요 기능
- `snapshot`: 페이지를 간결한 텍스트로 변환하고 요소마다 `@e1` 같은 ref를 부여합니다. `click @e1`처럼 ref로 바로 조작할 수 있습니다.
- 백그라운드 데몬: 첫 명령에서 데몬이 시작되고 CDP(Chrome DevTools Protocol)로 브라우저를 제어합니다. 명령 사이에도 브라우저가 유지되고, `--session`별로 데몬이 분리됩니다.
- 다양한 엔진과 환경: Chrome for Testing이 기본이고, Lightpanda·Obscura 엔진, iOS Simulator, Browserbase·Browserless·Kernel 같은 클라우드 브라우저를 지원합니다.
- 풍부한 명령 세트: 탐색, 입력, 스크린샷, PDF, 녹화, 네트워크, 트레이스, 프로파일러 등을 제공합니다.
- 에이전트 통합: 버전에 맞는 skills(`skills get core`)와 MCP 서버(`agent-browser mcp`)를 제공합니다.

### 사용 시나리오
- Claude Code나 Cursor 같은 코딩 에이전트가 웹 폼 입력, 데이터 수집, 로그인 흐름을 자동으로 수행할 때
- 에이전트가 웹앱 UI를 직접 확인하며 E2E 테스트를 하거나 디버깅할 때
- Vercel Sandbox나 클라우드 브라우저에서 헤드리스 자동화를 돌릴 때

### 기술 스택
- 언어는 Rust(네이티브 CLI)이고, 대시보드와 배포 패키지는 Node.js/pnpm 기반입니다.
- CDP 기반 데몬-클라이언트 구조입니다.
- macOS(ARM64/x64), Linux(glibc/musl), Windows x64용 바이너리를 npm으로 배포합니다.
- 라이선스는 Apache-2.0입니다.

### 주목 이유
Star 수가 **45,786개**에 달합니다. AI 에이전트가 브라우저를 직접 다루는 흐름이 커지면서, Playwright 같은 기존 도구보다 토큰 효율이 좋은 접근성 트리 방식과 셸 한 줄 호출 방식이 주목받고 있습니다. Vercel Labs 프로젝트라는 신뢰도와 skills.sh, MCP 연동도 관심을 끄는 요인입니다.

### 실용성 평가
`npm install -g agent-browser`와 `agent-browser install`만으로 바로 쓸 수 있고, 문서와 skills도 잘 갖춰져 있습니다. 다만 Vercel **Labs** 실험 제품이라 API가 바뀔 수 있습니다. ref는 DOM이 바뀌면 무효가 되므로 다시 snapshot을 찍어야 합니다. 에이전트에 로그인 정보나 쿠키를 다루게 할 때는 auth vault, 도메인 allowlist 같은 보안 기능을 반드시 설정해야 합니다. 소스 빌드에는 Node.js 24 이상과 pnpm 11 이상이 필요합니다.

---

## 2. [illacloud/illa-builder](https://github.com/illacloud/illa-builder)

> Low-code platform allows you to build business apps, enables you to quickly create internal tools such as dashboard, crud app, admin panel, crm, cms, etc. Supports PostgreSQL, MySQL, Supabase, GraphQL, MongoDB, MSSQL, Rest API, Hugging Face, Redis, etc. Automate workflows with schedule or webhook. Open source Retool. 

- **Stars**: 12,345
- **Language**: TypeScript
- **Topics**: aiagent, app-builder, crud-application, developer-tool, developer-tools, gui, hacktoberfest, internal-development, internal-tool, internal-tools, low-code, low-code-development-platform, lowcode, react, self-hosted, typescript
- **License**: Apache-2.0

### 한줄 요약
ILLA Builder는 내부 도구(대시보드, CRUD 앱, 어드민 패널, CRM, CMS 등)를 빠르게 만들 수 있게 해 주는 오픈소스 로우코드 플랫폼으로, "오픈소스 Retool"을 표방합니다.

### 주요 기능
- **실시간 협업**: 여러 사용자가 동시에 앱을 함께 편집합니다.
- **자동화(Automate)**: 스케줄이나 webhook으로 워크플로를 실행하고, 여러 서비스를 연결합니다.
- **다양한 데이터 소스**: PostgreSQL, MySQL, Supabase, GraphQL, MongoDB, MSSQL, REST API, Hugging Face, Redis 등을 지원합니다.
- **드래그 앤 드롭 UI**: 차트, 테이블, 폼 등 수십 개의 컴포넌트를 쓸 수 있습니다. 겹친 컴포넌트는 위치가 자동 조정됩니다.
- **셀프호스팅**: Docker, docker-compose, k8s로 배포할 수 있습니다.

### 사용 시나리오
- 운영팀이 DB에 연결해 관리자 페이지나 CRUD 도구를 빠르게 만들 때
- 사내 데이터를 시각화하는 대시보드를 구축할 때
- 보안상 외부 SaaS를 쓰기 어려워 Retool 대안을 직접 운영해야 할 때
- AI 에이전트나 Hugging Face 연동을 포함한 내부 도구를 만들 때

### 기술 스택
- 언어는 TypeScript이고 React 기반입니다.
- UI는 자체 디자인 시스템인 ILLA Design을 사용합니다.
- 번역은 Crowdin으로 자동 관리하며, 라이선스는 Apache-2.0입니다.
- 클라우드 SaaS(ILLA Cloud)와 셀프호스팅을 함께 제공하는 구조입니다. 셀프호스팅은 ILLA CLI로 배포합니다.

### 주목 이유
Stars는 12,345개입니다. AI 에이전트와 내부 도구 자동화에 대한 관심이 커지면서, 오픈소스 로우코드와 셀프호스팅 Retool 대안이 다시 주목받고 있습니다. 토픽에 `aiagent`가 포함된 점과 hacktoberfest 참여도 노출을 늘린 요인으로 보입니다. 다만 이 내용은 README와 토픽에서 추정한 것이며, 이번 주 star 증가의 직접 원인은 README만으로 확인되지 않습니다.

### 실용성 평가
Apache-2.0 라이선스에 Docker/k8s 배포를 지원해 도입 장벽은 낮은 편입니다. 다만 README에는 "10개 이상의 DB/API를 곧 추가할 예정"이라는 문구가 남아 있어 문서가 최신이 아닐 수 있습니다. 기본 계정(root/password)은 배포 후 반드시 변경해야 합니다. 프로덕션 도입 전에는 커넥터 지원 범위, 릴리스 활동성, 커뮤니티 규모를 확인하길 권합니다.

---

## 3. [lz4/lz4](https://github.com/lz4/lz4)

> Extremely Fast Compression algorithm

- **Stars**: 12,332
- **Language**: C
- **Topics**: c, compression, lz4
- **License**: NOASSERTION

### 한줄 요약
LZ4는 코어당 500 MB/s 이상의 압축 속도와 수 GB/s의 압축 해제 속도를 내는, C로 작성된 초고속 무손실 압축 알고리즘 및 라이브러리입니다.

### 주요 기능
- 기본 압축 속도는 770 MB/s, 압축 해제 속도는 4950 MB/s입니다. Core i7-9700K 단일 스레드, Silesia Corpus 기준(v1.11.0)입니다.
- "acceleration" 인자로 압축 비율과 속도의 균형을 동적으로 조절할 수 있습니다.
- LZ4_HC는 압축 비율을 2.717까지 높입니다. 이때 압축 속도는 40 MB/s이며, 압축 해제 속도(4800 MB/s)는 거의 유지됩니다.
- API와 CLI(`-D`)에서 딕셔너리 압축을 지원합니다. 입력 파일의 마지막 64 KB만 사용하며, Zstandard Dictionary Builder와 함께 쓰면 작은 파일의 압축 성능이 크게 향상됩니다.
- 블록 포맷과 프레임 포맷이 명세화되어 있어 구현 간 상호운용이 가능합니다.

### 사용 시나리오
- DB, 스토리지, 파일시스템에서 실시간으로 압축·해제할 때 씁니다.
- 네트워크 전송이나 로그 스트리밍처럼 CPU 부담을 최소화하면서 대역폭을 줄이고 싶을 때 씁니다.
- 게임 에셋 로딩처럼 빠른 해제 속도가 중요한 곳에 씁니다.
- 작은 데이터가 많은 환경에서는 딕셔너리 압축을 함께 씁니다.

### 기술 스택
- 언어는 C이고, 헤더는 `lz4.h`(블록), `lz4hc.h`(고압축), `lz4frame.h`(프레임)로 나뉩니다.
- 빌드는 Makefile을 기본으로 하며 CMake, Meson, Visual Studio, vcpkg도 지원합니다. 병렬 빌드(`-j#`)와 staged install도 됩니다.
- 라이브러리는 BSD 2-Clause, `lz4` CLI는 GPL-2.0-or-later 라이선스입니다. GitHub 메타데이터에는 NOASSERTION으로 표시됩니다.
- Java, C#, Python, Perl, Ruby 등 여러 언어로 포팅된 버전이 있습니다.

### 주목 이유
- 저장소 star가 12,332개로, 압축 분야의 대표적인 고전 프로젝트입니다.
- README 벤치마크가 최신 비교 대상(Zstandard 1.5.7, zlib-ng 2.3.3, zlib 1.3.2)으로 갱신되어 있습니다. 이번 주 주목받은 이유가 이 갱신인지는 README만으로 확인할 수 없습니다.
- 멀티코어와 RAM 속도 한계에 근접하는 성능이 데이터 집약적 워크로드 트렌드와 맞습니다.

### 실용성 평가
- 대부분의 Linux 배포판 패키지 매니저로 바로 설치할 수 있고, 안정성과 성숙도가 매우 높아 프로덕션에 즉시 쓸 수 있습니다.
- 압축률이 Zstandard -1(2.896)보다 낮아 속도 우선 용도에 적합합니다. 압축률이 중요하면 Zstandard를 고려해야 합니다.
- CLI와 라이브러리의 라이선스가 다르므로 배포 시 확인해야 합니다.

---

## 4. [JiaFeiMiao-K-Cat/DiscImageStudio](https://github.com/JiaFeiMiao-K-Cat/DiscImageStudio)

- **Stars**: 7,185
- **Language**: C#
- **License**: GPL-3.0

### 한줄 요약
Disc Image Studio는 이미지를 CD·DVD·단층 BD-R의 물리 계층 제약에 맞는 데이터로 변환합니다. 이 데이터를 어떤 기록형 광드라이브로 굽더라도 디스크 표면에 육안으로 보이는 그림이 나타납니다. 이 프로젝트는 C#(.NET 10)으로 작성했고, 현재 Star는 7,185개입니다.

### 주요 기능
- **디스크 데이터 생성**: CD는 WAV+CUE 또는 RAW 트랙, DVD는 ISO, 단층 BD-R 25GB는 UDF 2.01 ISO를 만듭니다.
- **GUI 디자인 도구**: 레이어 캔버스로 배치하고, 디더링·감마·밝기·그레이 단계를 조정한 뒤 미리보기에서 투영 결과를 확인합니다.
- **보조 보정(Calibration)**: 디스크 사진으로 내외곽 반지름과 트랙 피치 분포를 추정합니다. 3차 트랙 피치 파라미터를 적용하면 방사선의 휘어짐이 줄어듭니다.
- **즉시 스트리밍 굽기(실험적)**: Windows IMAPI2로 전체 이미지를 저장하지 않고 생성과 동시에 굽습니다.
- **혼합 디스크와 프리셋**: 파일 영역을 함께 기록할 수 있고, 브랜드별 디스크 프리셋을 제공합니다.

### 사용 시나리오
- 공연·전시·기념용 CD, DVD, BD에 로고나 사진을 새긴 맞춤 디스크를 만들 때 씁니다.
- 디스크 표면에 그림이 보이는 데이터 디스크를 만들 때 씁니다.
- 광디스크 물리 모델과 ECC·인코딩을 연구하거나 실험할 때 씁니다.
- Linux·macOS에서는 CLI로 이미지만 생성하고, 실제 굽기는 다른 굽기 소프트웨어에 맡길 수 있습니다.

### 기술 스택
- **언어·런타임**: C#, .NET 10, WPF GUI입니다. Release 패키지는 .NET 런타임을 포함합니다.
- **모듈 구조**: Core, Cd, Dvd, BluRay, Iso, Burning, Imaging, ImageIO, Cli 등으로 나뉩니다. DVD NRZI 제약 해결 엔진은 별도로 분리했습니다.
- **구현 범위**: BD-R은 17PP/ECC와 3T/6T 매핑을 구현했습니다. 표준은 ECMA-394, 267, 359와 ISO/IEC 30190을 참조했습니다.
- **라이선스**: GPL-3.0-or-later입니다. CD 인터리빙 코드는 CDImage에서 포팅했습니다.

### 주목 이유
이 프로젝트는 광디스크라는 틈새 분야에 3종 매체 지원, 보정 워크플로, 현대적인 GUI를 결합했습니다. 작업 결과가 눈에 보여 SNS에서 퍼지기 쉽습니다. 레트로·메이커 문화가 되살아나는 흐름과도 맞닿아 있습니다. 7개 언어로 문서를 제공하고 Linux·macOS CLI도 배포하기 시작했습니다. 그 덕분에 단기간에 7,000개 이상의 Star를 얻었습니다.

### 실용성 평가
- **즉시 사용**: Windows 10 2004 이상에서는 `win-x64.exe`를 바로 실행할 수 있습니다. Linux·macOS는 실험적 CLI만 제공합니다.
- **성숙도**: 즉시 굽기는 실험적이고, 장치·매체별 검증 범위가 제한적입니다.
- **주의점**: 반드시 빈 디스크, 그것도 폐기해도 되는 테스트용 매체로 시험하세요. 굽는 도중 중단되거나 정전되면 디스크를 못 쓰게 될 수 있습니다. 결과의 선명도는 드라이브, 펌웨어, 매체에 따라 크게 달라집니다. BD-R 이중층은 지원하지 않습니다.

---

## 5. [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)

> Auto Ontology is a Python framework for building semantic, graph-based reasoning layers over data. It enables deterministic query generation, better context retrieval, and more explainable AI for LLM and agent workflows.

- **Stars**: 7,035
- **Language**: Python
- **License**: Apache-2.0

### 한줄 요약
NVIDIA/auto-ontology는 기업 메타데이터에서 온톨로지(시맨틱 그래프)를 자동 생성하고, 이를 MCP·CLI·API로 에이전트에 제공해 신뢰할 수 있는 text-to-SQL 답변을 만드는 Apache-2.0 오픈소스 프레임워크입니다.

### 주요 기능
- **Discover**: 메타데이터로 엔터프라이즈 온톨로지를 생성하고, 기존 시맨틱 모델(Apache Ossie YAML)을 가져오거나 내보냅니다.
- **Ground/Validate**: 지표·엔티티·관계의 비즈니스 의미를 에이전트에 제공합니다. 인증된 정의와 lineage로 쿼리를 검증하고, 답변마다 SQL과 처리 단계를 함께 반환합니다.
- **Expose**: FastMCP 서버(`check_answerable`, `ask_question` 등 읽기 전용 도구), REST API(SSE 스트리밍), Web UI를 제공합니다.
- **Learn**: 인증된 수정 사항과 사용 이력을 온톨로지에 반영합니다.
- PostgreSQL, Snowflake, Databricks 등 10개 엔진을 지원하고, 예측형 질문은 KumoRFM으로 라우팅합니다.

### 사용 시나리오
- 매출 같은 지표를 시스템마다 다르게 정의해서 에이전트가 틀린 숫자를 내놓는 문제를 막고 싶을 때 씁니다.
- Cursor나 Claude Desktop에 MCP로 연결해 사내 DB에 자연어로 질의할 때 씁니다.
- 데이터에 없는 질문(예: 광고비)이 들어오면 답할 수 없다고 판단하고 사용자에게 되묻게 할 때 씁니다.

### 기술 스택
- 프런트엔드는 Next.js 16, React 19, Tailwind 4, Better Auth, Prisma로 구성됩니다.
- 백엔드와 수집 워커는 FastAPI(Python 3.12+)와 LangChain입니다.
- 저장소는 PostgreSQL 17과 pgvector이고, 자격 증명 보관용으로 Vault를 선택할 수 있습니다.
- 기본 모델은 NVIDIA NIM입니다. LLM은 `nemotron-3.5-lightning-30b-a3b`, 임베딩과 리랭커는 각각 nemotron-3.5 embed-1b, rerank-8b입니다. 배포는 Docker Compose 또는 Helm으로 합니다.

### 주목 이유
star가 7,035개로 매우 빠르게 늘었습니다. 에이전트형 분석에서 신뢰성이 핵심 병목으로 떠오르는 흐름에 맞춰, NVIDIA가 시맨틱 레이어, MCP, 온톨로지를 결합한 점이 주목받는 이유로 보입니다. BIRD 같은 벤치마크용 평가 레포도 별도로 제공합니다.

### 실용성 평가
Docker Compose 퀵스타트와 샘플 DB(Wide World Importers)가 있어 시도하기는 쉽습니다. 다만 다음 점에 주의해야 합니다.
- 외부 PR을 받지 않아 커뮤니티 기여는 어렵습니다.
- 기본 설정이 NVIDIA API 키에 의존합니다.
- 3001, 3002 포트는 인증이 없어 반드시 사설망에 두어야 합니다.
- KumoRFM을 켜면 테이블 데이터가 외부로 업로드되므로 사전에 데이터 검토가 필요합니다.
- 온톨로지는 사람이 인증하는 과정이 필요해, 운영 도입에는 검증 공수가 듭니다.

---
