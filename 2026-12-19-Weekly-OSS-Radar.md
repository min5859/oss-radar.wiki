# Weekly OSS Radar - 2026-12-19

> Auto-generated on 2026-12-19 05:02 KST

---

## 1. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

> Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola.

- **Stars**: 10,461
- **Language**: Rust
- **Topics**: ai-notetaker, byok, gpui, local-first, mcp, meeting-notes, notetaking, open-source, privacy, rust, sqlite, typescript, whisper
- **License**: MIT

### 한줄 요약
**anarlog**는 회의에 봇을 보내지 않고 기기 오디오를 직접 캡처해 로컬 SQLite에 노트를 저장하는, Granola의 오픈소스(MIT) 대안 AI 회의 노트 앱입니다. 이전 이름은 Hyprnote입니다.

### 주요 기능
- **봇 없는 녹음**: 기기 오디오를 직접 캡처하므로 참가자 목록에 나타나지 않습니다.
- **로컬 전사**: Soniqo·Apple Speech(실시간, Apple Silicon)와 Whisper(배치, Apple Silicon/Windows/Linux)를 지원합니다.
- **BYOK**: 자체 API 키를 쓰거나 Ollama, LM Studio 같은 OpenAI 호환 로컬 서버로 요약과 채팅을 처리합니다.
- **CLI + MCP 서버**: `anarlog mcp` 명령으로 에이전트가 로컬 회의 DB를 검색하고 읽을 수 있습니다. 포트를 열지 않고 데이터도 외부로 보내지 않습니다.
- **Markdown 내보내기**와 선택형 Pro(CloudSync, 공유, 호스팅 AI) 기능이 있습니다.

### 사용 시나리오
- 개인정보가 민감한 사내 회의나 고객 미팅을 클라우드에 올리지 않고 기록하려는 경우
- Zoom, Meet, Teams 회의를 봇 없이 조용히 기록하려는 경우
- Claude 같은 MCP 클라이언트로 과거 회의 내용을 질의하려는 경우

### 기술 스택
- 언어: Rust(GPUI 기반 네이티브 UI)와 TypeScript(웹, 공유 패키지)
- 저장소: 로컬 SQLite. 클라우드 쪽은 Supabase를 씁니다.
- 구조: `apps/desktop-gpui`, `apps/cli`, `apps/api`, `crates/*` 등 모노레포입니다.
- 요구 사항: Node 22 이상, pnpm 11.1.1
- 2.0은 Tauri/WebView에서 GPUI로 전환했습니다. macOS 기준 콜드 런치는 4,404.8ms에서 248.7ms로, 유휴 메모리는 985.1MiB에서 52.2MiB로 줄었습니다.

### 주목 이유
- Star가 **10,461개**입니다. 프라이버시와 local-first 흐름, MCP 에이전트 연동 수요가 겹칩니다.
- GPUI 전환으로 성능이 크게 개선됐습니다.
- Granola, Otter와의 비교를 README에 투명하게 공개했습니다. 2026년 12월 기준으로 확인한 내용이라고 밝히고 있습니다.

### 실용성 평가
- macOS 15 이상에서는 `brew install --cask anarlog`로 바로 설치해 쓸 수 있습니다.
- Windows와 Linux 빌드는 **베타**입니다.
- Intel Mac은 실시간 온디바이스 전사를 지원하지 않습니다.
- SOC 2, ISO 27001, HIPAA 인증은 없습니다. 선택형 클라우드는 미국에서 운영됩니다.
- GitHub Issues와 Discussions는 꺼져 있어 Discord로만 문의할 수 있습니다.
- `enterprise/` 디렉터리는 상용 라이선스입니다.

---

## 2. [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)

> A Dynamic Island and a glass dock (taskbar replacement) for Windows 11: music, calendar, file shelf, clipboard and more. One small file, written in Rust.

- **Stars**: 1,566
- **Language**: Rust
- **Topics**: customization, desktop-app, direct2d, dock, dynamic-island, notch, notch-app, open-source, productivity, ricing, rust, taskbar, taskbar-replacement, windows, windows-11, windows-customization
- **License**: MIT

### 한줄 요약
PixelPerch는 Windows 11 화면 상단에 Dynamic Island 스타일의 알약형 UI와, 작업 표시줄을 대체하는 유리 질감 독(dock)을 띄워 주는 Rust 기반 오픈소스 앱(MIT, 약 3MB)입니다.

### 주요 기능
- **Island 탭**: 음악(싱크 가사 지원), 검색(Alt+Space), 클립보드 기록, 노트, 캘린더·자연어 미리알림("call mum 6pm"), 파일 선반(file shelf), 알림, Quick Controls 등을 제공합니다.
- **Dock**: 작업 표시줄 대체 기능입니다. 고정·실행 앱, 창 라이브 미리보기, 트레이 아이콘, 4방향 배치, 다중 모니터를 지원합니다.
- **파일 변환**: 이미지, 오디오, 비디오, PDF, Office 문서를 로컬에서 변환합니다.
- **기타**: Space 키 파일 미리보기, 화면 시간 통계, 스크린샷, 13개 언어(한국어 포함)를 지원합니다.

### 사용 시나리오
- 음악 재생과 볼륨을 조절하고 알림을 확인하는 일을 상단 바 한 곳에서 처리하고 싶을 때 씁니다.
- 폴더 간에 파일을 옮길 때 임시 보관함으로 씁니다.
- Google Calendar, Outlook, Todoist 일정을 한 화면에서 보고 싶을 때 씁니다.
- OLED 화면의 번인을 줄이기 위해 UI를 숨기고 싶을 때, 또는 Windows 꾸미기(ricing)에 씁니다.

### 기술 스택
- Rust로 작성했고, Direct2D로 UI를 직접 그립니다.
- 설정은 `config.toml`에 저장합니다. 그 밖의 데이터도 모두 로컬 `data` 폴더에 저장하며, 일부는 암호화합니다.
- 알림을 읽기 위해 자체 인증서로 서명한 작은 패키지를 함께 설치합니다.
- 외부 통신은 GitHub(업데이트), Open-Meteo, LRCLIB 등 필요한 경우로 한정되고, 계정과 추적은 없습니다.
- 업데이트는 프로젝트 자체 키로 서명한 파일만 받아들입니다.

### 주목 이유
Stars는 1,566개입니다. macOS의 Dynamic Island, notch 앱 스타일을 Windows에서 구현한 것이 인기 요인입니다. 가볍고(메모리 15~40MB) 프라이버시를 중시하는 점도 반응이 좋습니다. 1.3.0이 가장 안정적인 버전이며, 약 주 1회 업데이트합니다. Microsoft Store 버전은 1.99 USD 유료로 바뀌지만, GitHub 버전은 계속 무료입니다.

### 실용성 평가
설치형(Setup.exe), 포터블 zip, Store 세 가지 방식으로 바로 쓸 수 있고 활발히 유지보수되고 있습니다. 다만 다음 사항에 주의해야 합니다.
- 인증서가 유료가 아니어서 SmartScreen 경고가 뜨고, Smart App Control이 켜져 있으면 설치가 차단될 수 있습니다.
- 알림 기능을 쓰려면 관리자 권한 승인이 필요합니다.
- 문서 변환에는 Office 또는 LibreOffice가 필요합니다.
- Windows 11 전용입니다.
- 작업 표시줄을 대체하는 앱이라, 사용 전에 복구 방법(우클릭 메뉴)을 알아 두는 편이 좋습니다.

---

## 3. [unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog)

> Open, Multi-modal Catalog for Data & AI

- **Stars**: 3,906
- **Language**: Java
- **Topics**: apache-iceberg, apache-spark, catalog-managed-tables, delta-lake, iceberg-rest-catalog, unity-catalog
- **License**: Apache-2.0

### 한줄 요약
Unity Catalog는 테이블, 파일, 함수, AI 모델, 에이전트, MCP 같은 데이터·AI 자산을 하나의 인터페이스로 관리하는 오픈소스 범용 카탈로그입니다. LF AI & Data 재단의 샌드박스 프로젝트이며 Apache-2.0 라이선스입니다.

### 주요 기능
- **통합 거버넌스**: 정형 데이터부터 비정형 자산, 에이전트, MCP까지 한 곳에서 관리, 감사, 보안 설정합니다.
- **멀티 포맷·멀티 엔진**: Delta Lake, Iceberg, Hudi(UniForm), Parquet, JSON, CSV를 지원합니다. DuckDB 등 여러 엔진에서 읽을 수 있습니다.
- **개방형 API**: OpenAPI 스펙을 제공하며 Hive metastore API, Iceberg REST catalog API와 호환됩니다.
- **Unity Ontology(프로토타입, 1.0 예정)**: Pages, Snippets, Domains, RDF/OWL 상호 변환을 제공하고, 내장 MCP 엔드포인트로 AI 에이전트에 컨텍스트를 공급합니다.
- **CLI·UI·Docker 제공**: 서버를 로컬에서 바로 띄워 볼 수 있습니다.

### 사용 시나리오
- 여러 엔진(Spark, DuckDB 등)이 같은 테이블 메타데이터를 공유하는 레이크하우스 환경에서 중앙 카탈로그로 씁니다.
- AI 에이전트에 접근 권한이 필터링된 비즈니스 용어와 지식을 MCP로 제공합니다.
- 벤더 종속 없이 데이터와 AI 자산의 권한 및 감사 체계를 구축합니다.

### 기술 스택
- 주 언어는 Java입니다. 빌드는 sbt, 코드 포맷은 google-java-format 1.28.0을 씁니다.
- JDK 17 이상이 필요하고, 17·21·25에서 테스트됩니다.
- 서버와 CLI는 Java 17, 클라이언트와 커넥터는 Java 11을 타깃으로 합니다.
- UI는 Node/Bun 기반이고, Delta Kernel Java로 Delta 테이블을 읽습니다.
- Ontology 커넥터는 Python(`ai/knowledge`)으로 작성됩니다.
- 토픽은 apache-iceberg, apache-spark, delta-lake, iceberg-rest-catalog 등입니다.

### 주목 이유
Star는 3,906개입니다. 데이터 카탈로그가 AI 에이전트용 컨텍스트 계층(ontology, MCP)으로 확장되는 흐름에 맞닿아 있습니다. AWS, Google Cloud, Azure, NVIDIA, Salesforce, dbt Labs, DuckDB, LangChain 등 대형 생태계 파트너가 지원하는 점도 주목받는 이유입니다. Iceberg REST catalog 호환으로 개방형 카탈로그 경쟁에서도 관심을 받고 있습니다.

### 실용성 평가
로컬 체험은 `bin/start-uc-server`와 Docker Compose로 쉽게 할 수 있습니다. 다만 README에 API가 계속 변하고 있어 안정적이라고 가정하면 안 된다고 적혀 있습니다. 프로젝트도 아직 샌드박스 단계입니다. Ontology는 `ontology` 브랜치의 프로토타입이어서 프로덕션 도입에는 1.0 정식 릴리스를 기다리는 편이 안전합니다. PoC나 기술 검증에는 적합합니다.

---

## 4. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

> Cinematic launch films and motion design from code, directed by your coding agent.

- **Stars**: 3,808
- **Language**: TypeScript
- **Topics**: agent-skills, claude-code, claude-skills, launch-video, motion-design, remotion
- **License**: MIT

### 한줄 요약
Cinetic v3는 코딩 에이전트(Claude Code, Codex 등)가 브리프만으로 스크립트 작성, 애니메이션, 음악 컷 편집, export 검수까지 수행해 런치 영상과 수정 가능한 소스 코드를 함께 만들어 주는 모션 디자인 스킬입니다.

### 주요 기능
- **Cinetic Studio 스킬**: 런치, 기능 데모, 제품 업데이트, 설명 영상을 에이전트가 직접 연출합니다.
- **8가지 compositing 효과**: 실행 가능한 예제, 마스크, 타이밍 가이드를 제공합니다.
- **타이포그래피·VFX**: baseline, outline, 자간을 측정해 글자 모션을 정밀하게 처리합니다.
- **로컬 도구**: 스크립트 리허설, 음악 청취룸, 나란히 비교 재생, `tempo.py` 페이스 분석, export 검사를 지원합니다.
- **Cinetic 2 Remotion kit**: 기존 프로젝트와 호환됩니다.

### 사용 시나리오
- 번역기 신규 기능의 20초 데모 영상 제작
- "왜 매달 일식이 없는가" 같은 무음 설명 영상 제작
- 페이지 에디터 출시 필름 제작
- 예제 `examples/jump`에서 `ink = "Cobalt"`를 `"Coral"`로 바꾸고 단일 프레임을 렌더링해 결과 확인
- 참고 영상의 타이밍과 움직임을 분석하되 아트워크는 독자적으로 제작

### 기술 스택
- 언어: TypeScript(레포 주 언어), 로컬 도구는 Python 3.10+
- 의존성: FFmpeg(libx264, ffprobe), numpy, scipy, skia-python, uharfbuzz, opencv-python-headless
- 구조: `skills/cinetic-studio`(SKILL.md와 references), `scripts`, `examples`, `evals`
- 기본 출력: 1920×1080, 60fps. 렌더러는 Remotion 외 다른 것도 사용할 수 있습니다.
- 배포: `npx skills add`, Codex·Claude Code 플러그인 마켓플레이스, v3.0.0 ZIP/`.skill` 파일

### 주목 이유
Stars는 3,808개입니다. 에이전트 스킬 생태계(agent-skills, claude-skills)가 커지는 흐름 속에서, 코드로 영상을 만드는 방식(Remotion)과 결합했습니다. 결과물이 영상 파일에 그치지 않고 편집 가능한 소스로 남는다는 점이 차별점입니다. 60초 v3 런치 필름이 쇼케이스 역할을 합니다.

### 실용성 평가
- 설치는 명령어 한 줄이라 바로 시도할 수 있습니다.
- MIT 라이선스이고 `evals/studio.py`와 CI 검증이 있어 어느 정도 성숙했습니다.
- 주의점:
  - 사운드 카탈로그는 각 녹음의 라이선스가 따로 적용되므로 크레딧을 확인해야 합니다.
  - 런치 필름과 제3자 에셋은 스킬 패키지와 별개입니다.
  - 전체 도구를 쓰려면 Python과 FFmpeg 환경이 필요합니다.
  - 결과 품질은 에이전트의 연출 능력에 좌우됩니다.

---

## 5. [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo)

> PhysicsNeMo is an open-source framework for researching, implementing, training, and deploying state-of-the-art Physics-AI models

- **Stars**: 3,777
- **Language**: Python
- **Topics**: cfd, deep-learning, machine-learning, nvidia-gpu, nvidia-warp, pde, physics, physics-ai, pytorch, scientific-machine-learning, sciml, structural-engineering, weather
- **License**: Apache-2.0

### 한줄 요약
NVIDIA PhysicsNeMo는 물리 AI(Physics ML, SciML) 모델을 연구·학습·배포하기 위한 오픈소스 PyTorch 프레임워크로, 재사용 가능한 라이브러리 컴포넌트와 end-to-end 학습 레시피를 함께 제공합니다.

### 주요 기능
- **PyTorch-native 모델 카탈로그**: FNO, MeshGraphNet, Transolver, GeoTransolver, DoMINO, GraphCast, Pangu-Weather, Diffusion U-Net/DiT, TopoDiff 등을 모두 `torch.nn.Module`로 제공합니다.
- **ShardTensor 도메인 병렬화**: 고해상도 샘플 하나를 여러 GPU에 분할하며 DDP, FSDP2와 함께 쓸 수 있습니다.
- **과학 데이터 표현 지원**: 정규 격자, 메쉬, 포인트 클라우드, 그래프를 구조를 유지한 채 처리하며, GPU 기반 `Mesh`/`DomainMesh`도 포함합니다.
- **도메인별 레시피**: 외부 공력(CFD), 날씨(StormCast), 충돌 해석, 혈류, 데이터센터 열 설계, 금속 소결 등을 다룹니다.
- **코딩 에이전트 스킬**: Codex, Claude Code용 Discover와 ShardTensor 스킬을 제공합니다.

### 사용 시나리오
자동차 공력 해석 surrogate 학습, 지역 기상 예측, 구조물 충돌 시뮬레이션 대체 모델, 데이터센터 기류 실시간 예측, Active Learning 기반 시뮬레이션 데이터 선정, 확산 모델을 이용한 지구물리 역문제 풀이 등에 쓸 수 있습니다.

### 기술 스택
Python/PyTorch 기반이며 CUDA 12/13 백엔드(`pip install "nvidia-physicsnemo[cu13]"`)를 지원하고 NVIDIA Warp, RAPIDS와도 연동됩니다. 구조는 Core/Utils(기반) → Models/Datapipes/Domain-parallel(빌딩 블록) → Examples/Active learning/Diffusion(워크플로) 3계층이며, import-linter로 의존 방향을 강제합니다. 라이선스는 Apache-2.0입니다.

### 주목 이유
Star는 3,777개입니다. 최신 README에서 GeoTransolver, GLOBE, 실험적 AeroJEPA 같은 최신 모델을 추가했고, 에이전트 스킬도 도입했습니다. Physics AI가 CFD, 기상, 제조 분야의 시뮬레이션 가속 수단으로 주목받는 흐름과 NVIDIA 생태계(Earth2Studio, PhysicsNeMo Curator, ALCHEMI) 확장이 맞물려 있습니다.

### 실용성 평가
PyPI 배포, 문서, CI, Codecov, 사전학습 모델(NGC)과 노트북을 갖춰 성숙도가 높고, 바로 설치해 레시피를 적용할 수 있습니다. 다만 대부분 NVIDIA GPU가 전제이고, 레시피를 자기 데이터와 형상에 맞게 조정해야 합니다. `physicsnemo.experimental` API는 변경될 수 있으며, 일부 예제는 외부 데이터셋과 체크포인트를 자동으로 내려받으므로 라이선스와 보안을 직접 검토해야 합니다. PR을 내기 전에는 이슈로 메인테이너와 먼저 협의해야 합니다.

---
