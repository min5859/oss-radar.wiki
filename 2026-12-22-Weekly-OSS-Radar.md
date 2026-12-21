# Weekly OSS Radar - 2026-12-22

> Auto-generated on 2026-12-22 05:02 KST

---

## 1. [MengTo/Skills](https://github.com/MengTo/Skills)

> Agent skills for designers and builders using Codex, Claude, Cursor, and other AI coding agents. At DesignCode, I teach courses on using AI tools to build apps and games.

- **Stars**: 12,198
- **Language**: HTML
- **License**: MIT

### 한줄 요약
**MengTo/Skills**는 디자이너와 빌더가 Codex, Claude Code, Cursor 같은 AI 코딩 에이전트에 `SKILL.md` 파일을 넘겨 랜딩 페이지, 3D 씬, 게임, 영상을 만들 수 있게 하는 오픈소스 스킬 라이브러리입니다. (MIT, Star 12,198, 주 언어 HTML)

### 주요 기능
- **310개 스킬, 12개 카테고리**: 3D, 웹 디자인, 게임 개발, 일러스트, 영상 편집, 워크플로 등을 다룹니다.
- **실제 프로젝트 기반 스킬**: Exuvia, Folvra, Saltmere, Cloud Pass 같은 랜딩 페이지와 *Rain Hollow*, *Alderford* 같은 게임에서 추출했습니다.
- **Three.js 중심의 시각 효과 스킬**: Rain Glass 굴절, Particle Dissolve, Scroll Fisheye 같은 효과와 보스전, 절차적 던전 같은 게임 로직을 포함합니다.
- **실행 가능한 데모**: 스킬마다 `demo/index.html`과 `PROMPT.md`(재현·리믹스 프롬프트)를 둘 수 있습니다.
- **제작 워크플로 스킬**: 프로젝트 히스토리 기록, YouTube 튜토리얼 기획, Shorts 제작까지 지원합니다.

### 사용 시나리오
- 랜딩 페이지에 비 맺힌 유리 버튼이나 잉크 호버 같은 고급 인터랙션을 넣을 때 해당 `SKILL.md`를 에이전트에 지정합니다.
- 브라우저 기반 ARPG나 픽셀 소울라이크 게임의 전투, VFX, 캐릭터 리깅을 구현할 때 씁니다.
- 완성한 프로젝트를 튜토리얼 영상이나 쇼츠로 정리할 때 씁니다.
- 팀의 디자인·에이전트 작업 지침을 재사용 가능한 절차 문서로 표준화할 때 참고합니다.

### 기술 스택
- 언어는 HTML·JavaScript이고 Three.js, GSAP, 셰이더가 핵심입니다. 일부 스킬은 Blender와 Tripo3D 같은 외부 도구를 함께 씁니다.
- 구조는 `agent-skills/<category>/<skill>/` 폴더 계약입니다. `SKILL.md`가 필수이고 `references/`, `assets/`, `scripts/`, `demo/`는 선택입니다.
- Markdown 기반이라 에이전트에 종속되지 않습니다.

### 주목 이유
- "스킬을 프롬프트 자산으로 관리한다"는 흐름과 Codex, Claude Code, Cursor의 스킬·에이전트 생태계 확산이 맞물렸습니다.
- 저자가 DesignCode 강사로서 결과물(GIF, 라이브 데모)을 함께 공개해 설득력이 높습니다.
- 12월 중 Kyoto Machiya, Bellwater, Exuvia 등 신규 스킬이 거의 매일 추가되고 있습니다.

### 실용성 평가
- 클론 후 `SKILL.md`를 지정하면 바로 쓸 수 있고, 데모를 먼저 확인할 수 있어 진입 장벽이 낮습니다.
- 다만 일부 스킬은 GPT-6.2 Astra, Seedream, Muse Video, HeyGen, RunPod 같은 유료 외부 도구를 전제로 합니다.
- 결과물 품질은 사용하는 모델에 크게 좌우됩니다.
- 스킬 수가 많고 변화가 빨라 필요한 것만 골라 쓰는 편이 좋습니다.
- README 일부(영상 편집 섹션)가 잘려 있어 전체 구성은 저장소에서 직접 확인해야 합니다.

---

## 2. [NVIDIA/garak](https://github.com/NVIDIA/garak)

> the LLM vulnerability scanner

- **Stars**: 11,722
- **Language**: Python
- **Topics**: ai, llm-evaluation, llm-security, security-scanners, vulnerability-assessment
- **License**: Apache-2.0

### 한줄 요약
NVIDIA의 `garak`은 LLM 및 LLM 기반 애플리케이션이 의도하지 않은 방식으로 실패하도록 만들 수 있는지 점검하는 오픈소스 취약점 스캐너입니다. nmap이나 Metasploit의 LLM 버전이라고 보면 됩니다.

### 주요 기능
- 190개 이상의 probe로 환각, 데이터 유출, 프롬프트 인젝션, 허위 정보, 유해 콘텐츠 생성, 탈옥(jailbreak) 등을 점검합니다.
- 플러그인 구조는 generator, probe, detector, buff, harness/evaluator로 나뉩니다. buff는 인코딩, 패러프레이즈, 번역으로 프롬프트를 변형합니다.
- Hugging Face, Ollama, llama.cpp 같은 로컬 모델을 지원합니다. OpenAI, Anthropic, Bedrock, NIM 등 API 모델과 LangChain, NeMo Guardrails 같은 프레임워크도 지원합니다. REST/WebSocket 엔드포인트도 대상으로 삼을 수 있습니다.
- probe마다 OWASP LLM Top 10, AVID, CWE, EU AI Act 태그가 붙어 있습니다. `--spec tag:owasp:llm01`로 실행하고 `--taxonomy`로 결과를 분류할 수 있습니다.
- 결과는 `garak.log`, JSONL 리포트, hit log로 남습니다.

### 사용 시나리오
- 서비스 출시 전에 자사 챗봇이나 RAG 앱을 레드팀 방식으로 점검할 때 씁니다.
- 모델을 교체하거나 가드레일을 도입한 뒤 취약점이 늘었는지 회귀 테스트할 때 씁니다.
- OWASP나 EU AI Act 같은 규제 항목에 맞춰 보안 평가 근거를 만들 때 씁니다.
- 연구자가 새 probe나 detector 플러그인을 개발해 공격 기법을 실험할 때 씁니다.

### 기술 스택
- Python이고 라이선스는 Apache-2.0입니다. Python 3.11~3.14를 지원하며 `pip install -U garak`으로 설치합니다.
- Linux, macOS, Windows에서 CI 테스트를 합니다.
- 모든 플러그인이 `base.py`의 기본 클래스를 상속하는 구조라 확장이 쉽습니다. 기본 실행 모드는 `probewise` harness입니다.
- 모델 파일 같은 대용량 자원은 저장소 밖(Hugging Face Hub 등)에 둡니다.

### 주목 이유
LLM 에이전트와 앱이 실서비스에 확산되면서 프롬프트 인젝션과 탈옥 같은 AI 보안 검증 수요가 빠르게 늘고 있습니다. garak은 이 분야의 대표 도구입니다. 현재 star는 11,722개이고, 최근에는 `agent_breaker`, `goat`, `fitd` 같은 에이전트·적응형 공격 probe가 추가되었습니다. 2024년 arXiv 논문과 DEF CON 발표도 있습니다.

### 실용성 평가
- CLI 한 줄로 바로 실행할 수 있고 문서와 커뮤니티(Discord)도 갖춰져 있어 도입 장벽이 낮습니다.
- NVIDIA가 관리하고 CI가 있어 성숙도는 높은 편입니다.
- 기본값이 모든 활성 probe를 실행하는 것이라 API 비용과 시간이 많이 들 수 있습니다. 처음에는 `--spec`으로 범위를 좁히는 것이 좋습니다.
- 탐지 결과에는 오탐과 미탐이 있을 수 있습니다. 보안 검증을 대체하지 말고 보조 수단으로 쓰세요.

---

## 3. [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

>  A high-performance distributed file system designed to address the challenges of AI training and inference workloads. 

- **Stars**: 11,523
- **Language**: C++
- **Topics**: ai-infra, distributed-file-system, erasure-coding, kvcache, rdma
- **License**: MIT

### 한줄 요약
deepseek-ai/3FS(Fire-Flyer File System)는 최신 SSD와 RDMA 네트워크를 활용해 AI 학습·추론 워크로드에 맞춘 고성능 분산 파일 시스템입니다. 현재 Star는 11,523개, 언어는 C++, 라이선스는 MIT입니다.

### 주요 기능
- **분리형 아키텍처**: 수천 개 SSD의 처리량과 수백 개 스토리지 노드의 네트워크 대역폭을 합칩니다. 애플리케이션은 데이터 위치를 신경 쓰지 않고 접근할 수 있습니다.
- **강한 일관성**: CRAQ(Chain Replication with Apportioned Queries)를 구현했습니다. 이번 `vnext` 브랜치에는 **erasure coding(EC)** 지원이 추가되었습니다.
- **파일 인터페이스**: FoundationDB 기반의 stateless 메타데이터 서비스를 제공합니다. 기존 파일 API를 그대로 쓸 수 있습니다.
- **고성능 I/O**: FUSE와 USRBIO(user-space ring-based I/O)를 지원하고, 네이티브 파일시스템·blob 클라이언트도 있습니다.
- **전용 KVCache 클라이언트**: 기존에는 KVCache를 일반 파일로 저장했습니다. 새 클라이언트는 chunk API로 스토리지 서비스에 직접 접근합니다.

### 사용 시나리오
- 데이터 분석 파이프라인의 중간 산출물을 계층적 디렉터리로 관리할 때 씁니다.
- 프리페치나 셔플 없이 학습 샘플에 랜덤 액세스하는 데이터로더로 쓸 수 있습니다.
- 대규모 학습의 병렬 체크포인트 저장소로 쓸 수 있습니다.
- LLM 추론용 KVCache를 DRAM 대신 SSD에 저장해 비용을 줄일 때 씁니다.

### 기술 스택
- 주 언어는 C++(clang-18)이고, Rust(WebUI, trash_cli)와 Python 바인딩도 포함됩니다.
- 메타데이터 저장소는 FoundationDB(x86_64 7.1.11, ARM64 7.3.68)입니다. 빌드에는 CMake, Ninja, Docker 빌드 환경(Ubuntu 24.04)을 씁니다.
- 컴포넌트는 `storage_main`, `meta_main`, `mgmtd_main`, `hf3fs_fuse_main`, `ec_worker_main` 등으로 나뉩니다.
- 모니터링은 ClickHouse와 Grafana로 합니다.

### 주목 이유
- 실제 운영 수치를 공개했습니다. 240노드 클러스터는 읽기 평균 0.96 TiB/s, 최대 4.67 TiB/s를 냅니다.
- 300노드 KVCache 전용 클러스터는 약 100 PiB를 저장합니다. 읽기 평균은 6.3 TiB/s(최대 10.8 TiB/s)이고, 중앙값 읽기 지연은 14.7 ms, 캐시 히트율은 약 95~97.6%입니다.
- 추론 KVCache 저장소가 AI 인프라의 핵심 과제로 떠오르는 흐름과 맞물려 주목받고 있습니다.
- EC와 전용 KVCache 클라이언트가 추가되어 스토리지 효율이 좋아졌습니다.

### 실용성 평가
- 대규모 프로덕션 검증 사례가 있어 성숙도는 높습니다.
- 도입 장벽은 높습니다. RDMA 네트워크, NVMe SSD, FoundationDB가 필요하고, x86_64는 AVX2, ARM64는 LSE를 요구합니다.
- 풀 빌드에는 RAM 약 32 GiB와 디스크 60 GiB가 필요합니다. 단일 호스트 Docker Compose 데모로 먼저 체험할 수 있습니다.
- `std::shuffle` 구현 차이로 바이너리가 호환되지 않을 수 있습니다. `HF3FS_SHUFFLE_METHOD`를 클러스터 전체에서 일관되게 유지해야 합니다.
- `vnext` 브랜치의 EC 기능은 `main`보다 새로우므로 프로덕션 도입 전에 검증이 필요합니다.

---

## 4. [scenario-labs/skills](https://github.com/scenario-labs/skills)

> Get production-ready images, video, audio, and 3D from any AI agent: skills that pick the right model, price before spending, and keep characters and brands consistent through the Scenario MCP, plus expert teams that drive Blender, Maya, ZBrush, Unreal, and Unity.

- **Stars**: 5,575
- **Language**: Python
- **Topics**: 3d-models, agent-skills, ai-agents, ai-art, blender, claude-code, claude-skills, codex, game-assets, game-development, generative-ai, image-generation, maya, mcp, model-context-protocol, skills-sh, unity, unreal-engine, video-generation, zbrush
- **License**: MIT

### 한줄 요약
scenario-labs/skills는 Claude Code, Cursor, Codex 등 70개 이상의 AI 코딩 에이전트가 Scenario MCP 서버를 통해 이미지·비디오·오디오·3D 콘텐츠를 만들 수 있게 해 주는 Agent Skills 모음입니다. DCC 툴과 게임 엔진을 직접 조작하는 전문가 팀 스킬도 함께 들어 있습니다.

### 주요 기능
- **생성 스킬 90여 개**: 이미지, 비디오, 오디오, 텍스처, 스카이박스, 3D 에셋을 다룹니다. 모델 선택, 사전 가격 산정(dry-run), 레퍼런스 처리가 스킬에 포함되어 있습니다.
- **일관성 유지**: `scenario-consistency`, `scenario-identity-library`, `scenario-model-training`으로 캐릭터·브랜드·스타일을 세트 전체에서 유지합니다.
- **모델 패밀리 가이드**: GPT Image, Seedream, Veo, Kling, Seedance, Meshy, Rodin, ElevenLabs 등의 모드와 비용을 다룹니다.
- **품질 관리**: Quality Gate, refine-loop, 모델 비교(bake-off)로 결과물을 검증하고 반복 개선합니다.
- **Expert tools**: ZBrush, Blender, Maya, 3ds Max, Unreal, Unity, Godot, Roblox Studio, After Effects를 구동하는 전문가 스킬 팀입니다.

### 사용 시나리오
- 게임 스프라이트, 타일셋, 텍스처, 스카이박스 제작
- 제품 사진 기반 광고, UGC 영상, 모바일 게임 UA 광고, 플레이어블 광고 제작
- 만화와 웹툰, 뮤직비디오, ChatGPT 펫 제작
- 팀 단위 모델 접근 제어와 지출 관리

### 기술 스택
- 주 언어는 Python이고, 스킬 대부분은 [Agent Skills](https://agentskills.io) 형식의 `SKILL.md` 문서입니다.
- 설치는 `npx skills add scenario-labs/skills`로 하며, 배포 상태를 고정하려면 특정 커밋을 pin할 수 있습니다.
- 생성 스킬은 Scenario MCP 서버(`https://mcp.scenario.com/mcp`)에 OAuth 또는 API key로 연결해 동작합니다.
- Expert tools는 MCP 없이 로컬에 설치된 애플리케이션을 직접 제어합니다.
- release-please 릴리스, CI, OpenSSF Scorecard를 갖추고 있습니다.
- 라이선스는 MIT입니다.

### 주목 이유
- Star가 **5,575개**로, Agent Skills 생태계(skills.sh)가 커지는 흐름을 타고 있습니다.
- 단순한 프롬프트 모음이 아니라, 모델 선택·비용 산정·일관성·품질 검증을 하나의 워크플로로 묶었습니다.
- 에이전트가 Blender나 Unreal 같은 전문 DCC 툴을 직접 다루는 방향이 눈에 띕니다.

### 실용성 평가
- 설치는 간단하며 역할별 설치 가이드(INSTALL.md)와 버전 pin을 지원합니다.
- 생성 스킬은 유료 서비스인 Scenario 계정과 MCP 연결이 필요하므로, 비용(Creative Unit)을 미리 확인해야 합니다.
- 스킬 수가 많아서 필요한 것만 골라 설치하는 편이 좋습니다.
- Expert tools는 각 family README에 검증 범위가 적혀 있으니 확인한 뒤 써야 합니다.
- 특정 벤더에 종속되지만 문서화가 잘 되어 있어 게임·크리에이티브 팀이 바로 도입해 볼 만합니다.

(참고: 입력된 README가 Expert tools 부분에서 잘려 있어 ZBrush 이후 내용은 반영하지 못했습니다.)

---

## 5. [SaarthurR/atticus-mac](https://github.com/SaarthurR/atticus-mac)

> Fast, free voice assistant for your Mac. No API key. Remembers you and learns your shortcuts. Hold ⌃⌥Space and talk.

- **Stars**: 1,010
- **Language**: Python
- **Topics**: claude, claude-code, macos, menubar-app, open-source, productivity, speech-recognition, swift, voice-assistant
- **License**: MIT

### 한줄 요약
Atticus는 `⌃⌥Space`를 누른 채 말하면 창 배치, 파일 검색, 화면 이해, 작업 대행까지 처리해 주는 무료 오픈소스 macOS 음성 비서입니다. API 키는 필요 없고, 기존 Claude/Codex 구독을 그대로 씁니다.

### 주요 기능
- **화면 인식 질의**: 단축키를 누른 채 화면의 일부를 원으로 그려 "이게 뭐야?"라고 물으면 해당 영역을 보고 답합니다.
- **창 배치·앱 제어**: "Spotify는 왼쪽, Chrome은 오른쪽"처럼 말하면 멀티 디스플레이까지 한 번에 정렬합니다.
- **단축 명령 학습**: 처음 요청은 AI가 단계를 파악하고, 같은 요청을 반복하면 AI 없이 즉시 실행합니다. 대화 내용과 사용자 정보는 Memory에 저장됩니다.
- **텍스트 재작성·받아쓰기**: 선택한 텍스트를 어느 앱에서든 다듬고(⌘1–⌘5), `fn` 키로 받아쓰기도 할 수 있습니다.
- **백그라운드 에이전트와 Meeting Copilot**: PDF 변환 같은 큰 작업을 뒤에서 처리하고, 회의 중에는 답변과 메모를 제공합니다.

### 사용 시나리오
작업 중 손을 떼지 않고 "이 코드 뭐가 문제야?"라고 묻거나, 사진 여러 장을 PDF 하나로 만들거나, "평일 8시에 캘린더 요약해 줘" 같은 루틴을 등록할 때 유용합니다. 일정 변경, 쇼핑 검색, 설정 위치 안내에도 쓸 수 있습니다.

### 기술 스택
- 두뇌 역할의 `atticus.py`(Python)와 앱 본체 `Atticus.swift`(핫키, 음성, 오버레이)로 구성됩니다.
- UI는 `ui/` 디렉터리의 웹 기반 오버레이와 설정 페이지입니다.
- 음성 인식은 로컬에서 처리하며 Parakeet v3(기본)와 Whisper를 지원합니다.
- AI 백엔드는 Claude Code, Codex, Devin, Pi, 로컬 모델 중에서 선택하며, 쉬운 요청은 빠른 모델로, 어려운 요청은 강한 모델로 자동 분배합니다.
- 라이선스는 MIT입니다.

### 주목 이유
Star가 1,010개로, 최근 늘어난 "에이전트형 개인 비서" 흐름을 탄 프로젝트입니다. 별도 API 키 없이 기존 구독만으로 동작하고, 사용할수록 빨라지는 학습형 단축 명령이 차별점입니다. Windows 포트(atticus-windows)도 이미 나와 커뮤니티 반응이 큽니다.

### 실용성 평가
설치는 `curl` 한 줄이면 됩니다. 다만 **macOS 26이 필요**해서 대상이 제한적이고, Claude·ChatGPT 등 유료 구독이나 로컬 모델이 있어야 합니다. 화면과 앱을 제어하므로 권한 설정과 보안 검토가 필요합니다. 삭제·전송·구매 전에는 확인을 거치는 안전장치가 있습니다. 음성은 로컬에서 처리되지만 익명 사용 통계가 전송되므로, 원치 않으면 설정에서 꺼야 합니다. 신생 프로젝트라 안정성은 직접 확인하고 쓰는 편이 좋습니다.

---
