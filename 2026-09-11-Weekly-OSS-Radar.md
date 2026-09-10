# Weekly OSS Radar - 2026-09-11

> Auto-generated on 2026-09-11 05:03 KST

---

## 1. [conwnet/github1s](https://github.com/conwnet/github1s)

> One second to read GitHub code with VS Code.

- **Stars**: 23,290
- **Language**: TypeScript
- **Topics**: agent, ai, ide, vscode
- **License**: MIT

### 한줄 요약
GitHub 저장소 주소의 `github` 뒤에 `1s`만 붙이면, 별도 설치 없이 브라우저에서 VS Code 형태로 소스 코드를 탐색할 수 있는 웹 기반 코드 뷰어입니다.

### 주요 기능
- GitHub URL을 `github1s.com`으로 바꾸는 것만으로 저장소를 즉시 VS Code 인터페이스에서 열람
- 파일 트리, 코드 검색 등 익숙한 IDE 방식의 저장소 탐색 지원
- `gitlab1s.com`, `npmjs1s.com`을 통한 GitLab 및 npm 콘텐츠 열람 지원
- OAuth token을 브라우저에 저장해 비공개 GitHub 저장소 접근 가능
- Gitpod 연동으로 파일 편집, Docker 실행, Pull Request 생성 등 클라우드 개발 환경 전환 지원

### 사용 시나리오
대규모 저장소의 구조를 빠르게 파악하거나, 코드 리뷰 전에 여러 파일을 오가며 구현을 조사할 때 유용합니다. 로컬 clone 없이 오픈소스 코드를 살펴보거나 모바일·공용 PC에서 저장소를 확인하는 용도로도 적합합니다. 단순 열람을 넘어 수정이 필요하면 Gitpod으로 이어서 작업할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 VS Code의 웹 빌드를 기반으로 브라우저 IDE 경험을 제공합니다. Node.js와 npm으로 빌드하고, 개발 시 `watch` 모드와 전체 VS Code 빌드를 지원합니다. Prettier를 사용하며 Gitpod과 VS Code Dev Container 기반 개발 환경도 제공합니다. 라이선스는 MIT입니다.

### 주목 이유
23,290 Stars를 확보한 대표적인 브라우저 코드 탐색 도구로, 주소에 `1s`를 추가한다는 단순하고 기억하기 쉬운 사용성이 강점입니다. `agent`, `ai`, `ide`, `vscode` 토픽과 맞물려 AI 에이전트용 코드 조사와 웹 IDE 수요가 커지는 흐름에서도 활용 가치가 높습니다. 다만 제공 정보만으로 이번 주의 실제 Star 증가량이나 급상승 여부까지 확인할 수는 없습니다.

### 실용성 평가
공개 저장소 열람은 즉시 사용할 수 있고 진입 장벽도 매우 낮습니다. 다수의 브라우저 확장과 23,290 Stars는 높은 인지도와 검증 수준을 보여줍니다. 다만 완전한 개발 환경은 Gitpod 등 외부 서비스가 필요하며, 비공개 저장소 사용 시 OAuth token을 브라우저에 보관하므로 공유 기기와 토큰 권한 범위에 주의해야 합니다.

---

## 2. [vercel-labs/skills](https://github.com/vercel-labs/skills)

> The open agent skills tool - npx skills

- **Stars**: 31,061
- **Language**: TypeScript
- **License**: MIT

### 한줄 요약
`vercel-labs/skills`는 여러 AI 코딩 에이전트에서 재사용 가능한 Agent Skills를 검색·설치·실행·관리하는 오픈 생태계용 TypeScript CLI입니다.

### 주요 기능
- `npx skills add`로 GitHub, GitLab, 일반 Git URL, 로컬 경로와 직접 다운로드 URL에서 Skill 설치
- `use` 명령으로 설치 없이 Skill 프롬프트를 생성하거나 Claude Code 등 지원 에이전트를 대화형 실행
- `list`, `find`, `update`, `remove`, `init`을 통한 Skill 전체 생명주기 관리
- OpenCode, Claude Code, Codex, Cursor를 포함해 79개가량의 에이전트별 경로 자동 감지
- 프로젝트·전역 범위, symlink·복사 방식, private repository 인증과 CI용 비대화형 설치 지원

### 사용 시나리오
팀 공통 코드 리뷰 규칙이나 배포 절차를 `SKILL.md`로 관리해 프로젝트에 배포하거나, 개인이 여러 코딩 에이전트에서 동일한 전문 지침을 공유할 때 적합합니다. 필요한 Skill만 일회성으로 실행할 수 있어 설치 전 검증이나 CI/CD 자동화에도 유용합니다.

### 기술 스택
주 언어는 TypeScript이며 `npx`로 실행되는 Node.js CLI 구조입니다. Skill은 YAML frontmatter의 `name`, `description`과 Markdown 지침으로 구성됩니다. Git credential helper, GitHub CLI, SSH를 순차 활용하며 Agent Skills specification을 기반으로 폭넓은 호환성을 제공합니다. 직접 다운로드는 기본 10MiB, 압축 해제 결과는 25MiB·1,000개 파일로 제한됩니다.

### 주목 이유
31,061 Stars를 확보한 MIT 라이선스 프로젝트로, 에이전트마다 흩어진 확장 지침을 하나의 설치·검색 규약으로 연결합니다. AI 코딩 도구가 다양해지면서 프롬프트와 작업 절차의 이식성·재사용성이 중요해진 흐름에 정확히 부합하며, Vercel Labs가 운영하는 `skills.sh` 생태계와의 연계도 확산에 힘을 보탭니다.

### 실용성 평가
별도 설치 없이 `npx`로 즉시 시험할 수 있고, 공개·비공개 저장소와 다수 에이전트를 지원해 실무 적용성이 높습니다. 다만 Skill은 에이전트 행동을 지시하는 코드성 자산이므로 출처와 `SKILL.md` 내용을 검토해야 합니다. 에이전트별 `allowed-tools`, hooks 등 지원 차이가 있으며, 익명 telemetry가 기본 수집되므로 필요하면 `DISABLE_TELEMETRY=1` 또는 `DO_NOT_TRACK=1`을 설정해야 합니다.

---

## 3. [JustVugg/colibri](https://github.com/JustVugg/colibri)

> Run frontier MoE models on hardware you already own — pure C, zero deps, experts streamed from disk. Tiny engine, immense model. 🐦

- **Stars**: 27,397
- **Language**: C
- **License**: Apache-2.0

### 한줄 요약
Colibrì는 VRAM·RAM·NVMe를 하나의 메모리 계층으로 활용해 744B~2.8T 규모의 초대형 MoE 모델을 일반 소비자 하드웨어에서 구동하는 순수 C 추론 엔진입니다.

### 주요 기능
- 필요한 expert만 디스크에서 읽는 스트리밍 방식으로 메모리 요구량 절감
- CPU, CUDA, Metal, Vulkan 및 NUMA를 아우르는 이기종 실행 지원
- LRU 캐시, 학습형 hot-store, 선행 라우팅 예측을 이용한 expert 배치 최적화
- `coli chat`, `coli serve`, `coli web`과 OpenAI 호환 API·웹 대시보드 제공
- GLM-5.2/5.3, Kimi K3, DeepSeek V4 Flash, Qwen3.6 등 8개 모델 계열 지원

### 사용 시나리오
대형 GPU 서버나 외부 API 없이 로컬에서 frontier급 오픈 모델을 실험하려는 연구자에게 적합합니다. 25GB RAM 개발 장비부터 다중 GPU 워크스테이션까지 활용할 수 있으며, 사내 데이터 기반의 비공개 추론, expert 라우팅 연구, 저장장치·캐시·추측 디코딩 성능 실험에도 유용합니다.

### 기술 스택
엔진은 모델 계열별 단일 C 파일과 공용 헤더로 구성되며 BLAS와 런타임 Python 의존성이 없습니다. safetensors 직접 읽기, OpenMP, 비동기 I/O, `O_DIRECT`, 다중 SSD 스트라이핑을 지원합니다. GLM-5.2 기준 dense 영역 약 9.9GB는 RAM에 두고, 19,456개 expert 약 370GB는 NVMe에서 필요할 때 불러옵니다. MLA KV 상태는 57배 압축됩니다.

### 주목 이유
27,397 stars를 확보했으며, 모델 전체를 고속 메모리에 적재해야 한다는 통념 대신 “가중치용 JIT”이라는 접근을 제시합니다. 버전 v1.10.2 기준 744B 모델을 실행하며, 6× RTX 5090에서 5.8~6.8 tok/s, 128GB CPU 장비에서 약 1.8 tok/s를 측정했습니다. 성능뿐 아니라 토큰 정확성과 모델 의미 보존을 우선한다는 점도 돋보입니다.

### 실용성 평가
Apache-2.0 라이선스와 사전 빌드 배포본, 진단·튜닝 도구를 갖춰 즉시 시험할 수 있습니다. 다만 GLM-5.2 모델만 약 372GB가 필요하고, 25GB 장비에서는 0.05~0.1 tok/s에 불과합니다. 실험적 최적화가 많고 속도 SLA도 없으므로 운영 서비스보다는 연구·개인 실험에 더 적합하며, SSD 특성과 캐시 상태별 실측이 필수입니다.

---

## 4. [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view)

> A spy satellite simulator in your browser, except the data is real. Live open source spatial intelligence on a photorealistic 3D globe.

- **Stars**: 23,693
- **Language**: JavaScript
- **Topics**: 3d-globe, cesium, flight-tracking, geospatial, geospatial-intelligence, gis, osint, photogrammetry, satellite-tracking, spatial-intelligence, webgl, worldview
- **License**: NOASSERTION

### 한줄 요약
God's Eye View는 항공기·선박·위성·지진·교통·공공 카메라 등 공개 데이터를 사실적인 3D 지구본에 통합한 로컬 우선 오픈소스 공간정보(OSINT/GEOINT) 시뮬레이터입니다.

### 주요 기능
- 11,000대 이상의 실시간 항공기, 군용기, 선박과 838개 위성 카탈로그를 추적합니다.
- 총 13개 레이어로 지진, 화재, 우주 발사, 교통, 자전거, 라디오와 약 800개 CCTV를 시각화합니다.
- Cockpit 추적, 250km 주변 Contacts, 3D 항공기 모델과 이동 궤적을 제공합니다.
- CRT·NVG·FLIR 등 GLSL 센서 효과와 군사용 HUD, 탐지 오버레이를 지원합니다.
- OpenAI Realtime API 기반 음성 명령 28개로 검색·질의·주석·카메라 연출을 수행합니다.

### 사용 시나리오
항공·해양·재난 상황을 한 화면에서 탐색하거나 ISS 궤도와 로켓 발사를 교육용으로 재현할 수 있습니다. 연구자와 개발자는 독립 모듈로 구성된 데이터 레이어를 교체해 자체 공간정보 대시보드나 시연용 프로토타입을 만들 수 있습니다. API 키 없이도 대부분의 핵심 기능을 체험할 수 있습니다.

### 기술 스택
Vanilla JavaScript, CesiumJS, Vite, WebGL·GLSL을 사용하며 별도 프레임워크가 없습니다. SGP4 위성 궤도 계산, 지형 보간, 15~30초 단위 실시간 데이터 보간과 dead reckoning을 적용합니다. Node.js 24.14.0 이상 또는 26.x가 권장되며, 측정된 Chrome 콜드 스타트 중앙값은 1.86초입니다.

### 주목 이유
23,693 Stars를 확보했고 2026년 8월 GitHub Trending 일간·주간 1위를 기록했습니다. YouTube 500만 회 이상, 전체 소셜 미디어 2,500만 회 이상의 노출을 얻은 영상 프로젝트가 실제 소스와 함께 공개되면서 공간정보·AI 에이전트·오픈데이터 결합 흐름의 대표 사례로 부상했습니다.

### 실용성 평가
Pinokio 또는 `npm ci`로 즉시 실행할 수 있어 학습·탐색·데모에는 완성도가 높습니다. 다만 데이터에는 지연·누락·추정값이 포함되며 운영·항법·재난 대응에는 사용할 수 없습니다. 유료 API 비용과 키 노출 방지, 공급자별 라이선스를 확인해야 합니다. README는 MIT License를 명시하지만 제공된 저장소 메타데이터는 `NOASSERTION`이므로 실제 `LICENSE` 파일도 확인하는 것이 안전합니다.

---

## 5. [nashsu/llm_wiki](https://github.com/nashsu/llm_wiki)

> LLM Wiki is a cross-platform desktop application that turns your documents into an organized, interlinked knowledge base — automatically. Instead of traditional RAG (retrieve-and-answer from scratch every time), the LLM incrementally builds and maintains a persistent wiki from your sources。

- **Stars**: 18,000
- **Language**: TypeScript
- **License**: NOASSERTION

### 한줄 요약
LLM Wiki는 문서와 웹 자료를 LLM으로 분석해 서로 연결된 영구적 개인 위키를 자동 구축·갱신하는 크로스플랫폼 데스크톱 앱입니다.

### 주요 기능
- PDF·Office·EPUB/MOBI·이미지·웹 클립을 수집하고, 2단계 LLM 분석으로 출처가 명시된 위키 페이지를 생성합니다.
- `[[wikilink]]`, 4개 신호 기반 연관도, Louvain 군집 탐지로 지식 그래프와 지식 공백을 시각화합니다.
- 키워드·그래프·선택형 LanceDB 벡터 검색을 결합하며, 벡터 검색 시 회수율이 58.2%에서 71.4%로 향상됐습니다.
- Tavily·SerpApi·SearXNG 기반 Deep Research, Chrome Web Clipper, Agent Skills와 로컬 MCP Server를 지원합니다.
- SHA256 캐시, 장애 복구형 작업 큐, 폴더 자동 감시와 연쇄 삭제로 지식 저장소를 지속 관리합니다.

### 사용 시나리오
논문·업무 문서·전자책·웹 자료가 흩어진 연구자나 개발자가 자료를 프로젝트에 넣으면 자동으로 요약, 개념·인물 페이지, 상호 링크가 생성됩니다. 이후 Chat으로 출처 기반 답변을 얻거나 Graph Insights에서 고립된 주제와 예상 밖 연결을 발견하고, Deep Research로 부족한 내용을 보완할 수 있습니다. 생성된 디렉터리는 Obsidian vault로도 활용할 수 있습니다.

### 기술 스택
Tauri v2의 Rust 백엔드와 React 19·TypeScript·Vite 프런트엔드로 구성됩니다. UI는 shadcn/ui와 Tailwind CSS v4, 편집기는 Milkdown, 그래프는 sigma.js·graphology·ForceAtlas2를 사용합니다. 상태 관리는 Zustand, 선택형 벡터 저장소는 LanceDB이며 OpenAI·Anthropic·Google·Ollama·Custom provider를 지원합니다. 빌드에는 Node.js 20+, Rust 1.88+, protoc이 필요합니다.

### 주목 이유
Karpathy의 LLM Wiki 패턴을 실제 완성형 앱으로 확장했고 약 18,000 stars를 확보했습니다. 매번 답을 새로 합성하는 전통적 RAG 대신 지식을 한 번 편집해 누적 관리한다는 접근이 개인 지식 관리와 로컬 AI Agent 흐름에 잘 맞습니다. MCP, Agent Skills, 멀티모달 수집까지 결합한 점도 최근 Agent 생태계에서 주목받을 만합니다.

### 실용성 평가
macOS·Windows·Linux용 설치 파일이 있어 즉시 시험할 수 있고, 영속 큐·재시도·프로젝트 이전 기능도 갖춰 활용도는 높습니다. 다만 LLM 및 검색 provider 비용과 개인정보 전송 범위를 확인해야 하며, 벡터 검색은 기본 비활성화입니다. 저장소 메타데이터의 라이선스는 `NOASSERTION`이지만 README는 GNU GPL v3.0으로 명시하므로 배포·수정 전 LICENSE 원문을 확인해야 합니다.

---
