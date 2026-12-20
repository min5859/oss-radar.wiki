# Weekly OSS Radar - 2026-12-21

> Auto-generated on 2026-12-21 05:02 KST

---

## 1. [google-research/harness2](https://github.com/google-research/harness2)

- **Stars**: 30,787
- **Language**: Python
- **License**: Apache-2.0

### 한줄 요약
google-research/harness2(Harness²)는 모델 가중치를 바꾸지 않고, 에이전트를 둘러싼 시스템인 harness를 재귀적으로 개선하는 플러그 앤 플레이 프레임워크입니다. Apache-2.0 라이선스이며 Python으로 작성됐습니다.

### 주요 기능
- **Task-level recursion**: 현재 태스크의 실행 harness를 Propose–Probe–Compose 단계로 다듬습니다. 편집안을 제안하고, 같은 태스크에서 효과를 검증한 뒤, 실행 간 행동 차이를 바탕으로 합성합니다. 정답 피드백은 필요 없습니다.
- **Harnessing-level recursion**: 태스크마다 채택된 harness와 근거 있는 교훈을 persistent improvement harness에 누적해 이후 개선에 활용합니다.
- **8가지 편집 컴포넌트**: system prompt, guardrails, memory, tool guidance, subagents, skills, scripts, plugins.
- **병렬·순차 재귀**: `--k K --mode parallel|sequential`로 탐색 폭과 깊이를 조절합니다.
- **실행기와 벤치마크**: OpenCode(기본)와 Codex(`--substrate cx`) 실행기를 지원합니다. 벤치마크는 JobBench, LAB, WorkBuddy-Bench입니다.

### 사용 시나리오
- 에이전트 harness 자동 최적화를 연구하거나 재현하는 경우
- 법률·사무·웹·코드 등 전문 업무용 에이전트의 프롬프트와 도구 구성을 태스크별로 자동 개선하려는 경우
- 모델 교체나 재학습 없이 성능을 올리고 싶은 경우
- `harness2-demo`로 모델 자격 증명 없이 두 재귀 모드를 시험해 보는 경우

### 기술 스택
- Python 3.12, uv, Linux 환경이 필요합니다.
- 모델 기반 실행에는 Node.js 20+, Google Cloud CLI(Vertex AI)가 필요합니다. LAB은 Pandoc과 Poppler, WorkBuddy는 Docker를 추가로 씁니다.
- CLI는 `harness2`, `harness2-setup`, `harness2-check`, `harness2-judge`, `harness2-report`로 구성됩니다.
- 결과는 `runs/`에 저장되며, 같은 명령을 다시 실행하면 이어서 진행됩니다. 이 resume 구조는 멱등성을 갖춘 설계입니다.

### 주목 이유
- Stars가 **30,787**로 매우 많고, Google Research가 공개했다는 점이 큽니다.
- 논문(arXiv 2610.14224)에 따르면 단 한 번의 Harness² 단계로 GLM-5와 Gemini 3.5 Flash가 기본 harness보다 좋아졌습니다. 최대 향상 폭은 WorkBuddy-Bench +11.5점, JobBench +4.5점, LAB partial pass rate +11.8%p입니다.
- "모델이 아니라 harness를 최적화한다"는 최근 에이전트 트렌드를 자기개선 루프로 구체화한 사례입니다.

### 실용성 평가
- 로컬 데모는 자격 증명 없이 바로 실행할 수 있습니다.
- 모델 기반 벤치마크는 API 비용이 들고 환경 구성이 복잡합니다. 연구용 성격이 강해 프로덕션에 바로 쓰기는 어렵습니다.
- 주의할 점이 있습니다. 실행기의 네트워크 접근이 제한되지 않고 Codex는 sandbox가 꺼진 채 실행됩니다. 평가 시에는 벤치마크 정답 유출을 막도록 네트워크 제한을 직접 설정해야 합니다.
- 공식 지원 제품이 아니며(Not an officially supported Google product), 보안 보상 프로그램 대상도 아닙니다.

---

## 2. [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit)

> A toolkit and curated directory for Claude Code: 317 plugins, 136 agents, 42 curated + 156 community skills, 42 commands, 20 hooks, 15 rules, 7 templates, 17 MCP configs, 122 companion apps, and 166 ecosystem tools.

- **Stars**: 2,920
- **Language**: JavaScript
- **Topics**: ai-agents, awesome-list, claude, claude-code, claude-code-hooks, claude-code-plugin, claude-code-skills, claudecode, claudecode-hooks, developer-tools, mcp, model-context-protocol, plugins, skills
- **License**: Apache-2.0

### 한줄 요약
`rohitg00/awesome-claude-code-toolkit`은 Claude Code용 플러그인 317개, 에이전트 136개, 스킬, 커맨드, 훅 등을 한곳에 모은 큐레이션 디렉터리 겸 툴킷입니다. star는 2,920개이고 라이선스는 Apache-2.0입니다.

### 주요 기능
- **플러그인 카탈로그**: 번들 플러그인과 커뮤니티 플러그인 317개를 GitHub star 순으로 정리했습니다. 예: claude-mem(35,900+ stars), wshobson/agents(31,300+ stars).
- **에이전트·스킬·커맨드**: 번들 에이전트 136개, 스킬 42개(커뮤니티 스킬 156개 별도 목록), 커맨드 42개를 제공합니다.
- **훅·규칙·템플릿**: 훅 스크립트 20개, 규칙 15개, 템플릿 7개, MCP 설정 17개, 컨텍스트 5개를 담고 있습니다.
- **생태계 목록**: Companion 앱·GUI 122개와 생태계 도구 166개를 정리했습니다.
- **간편 설치**: `/plugin marketplace add rohitg00/awesome-claude-code-toolkit` 한 줄로 설치하거나 수동 clone으로 설치할 수 있습니다.

### 사용 시나리오
- Claude Code를 처음 도입하는 팀이 프로젝트에 스킬 하나만 먼저 적용해 보는 경우
- 메모리 유지, 토큰 절감, 보안 훅, 멀티 에이전트 오케스트레이션 등 필요한 기능을 가진 플러그인을 찾는 경우
- 사용량 분석(ccusage), 세션 관리, 코드 리뷰 자동화 같은 워크플로 도구를 비교하고 고르는 경우
- 자신이 만든 플러그인을 등록해 노출하려는 경우(PR 환영)

### 기술 스택
- 주 언어는 JavaScript이고, 내용은 대부분 Markdown 기반 카탈로그와 설정 파일입니다(README 기준 파일 642개).
- Claude Code의 plugin marketplace, skills, hooks, MCP(Model Context Protocol) 규격을 따릅니다.
- 소프트웨어라기보다 "awesome list + 번들 리소스" 구조입니다. 개별 플러그인은 각자 Go, Rust, Python, Node.js 등으로 구현되어 있습니다.

### 주목 이유
Claude Code 생태계가 빠르게 커지면서 플러그인·스킬·훅이 난립해 이를 한곳에서 찾고 비교하려는 수요가 큽니다. 이 레포는 Trendshift 배지에 오를 만큼 주목받고 있고, 2026년 12월에도 활발히 갱신되고 있습니다. 메모리, 비용 최적화, 안전 훅, 멀티 에이전트 같은 최신 흐름이 한눈에 보입니다. 또 같은 저자의 pro-workflow(1,800+ stars)도 소개합니다.

### 실용성 평가
- **즉시 사용 가능**: 마켓플레이스 한 줄 설치로 시작할 수 있고, 스킬 하나만 골라 써도 됩니다.
- **성숙도**: 큐레이션 품질은 좋지만 star 2,920개로 아직 신생 단계입니다. 개별 항목은 제3자 프로젝트라 품질과 라이선스(예: PolyForm Noncommercial)가 제각각입니다.
- **주의점**: 훅과 플러그인은 코드 실행 권한을 갖습니다. 설치 전에 소스를 검토해야 하고, star 수 등 수치는 시점에 따라 달라질 수 있습니다.

---

## 3. [google/GNM](https://github.com/google/GNM)

> An open ecosystem of parametric human models and perception stacks, starting with GNM Head.

- **Stars**: 3,975
- **Language**: Python
- **Topics**: 3dmm, digital-human, gnm, parametric-model
- **License**: Apache-2.0

### 한줄 요약
google/GNM은 사람 머리·얼굴을 정밀하게 표현하는 파라메트릭 3D 통계 모델(GNM Head)과, 이미지·영상에서 이를 추정하는 perception 스택(GNM Prediction)을 묶은 Apache-2.0 오픈소스 생태계입니다.

### 주요 기능
- **GNM Head**: 정체성(identity), 표정, 머리 자세를 분리해 세밀하게 제어하는 3D 머리 모델이며, 눈동자·치아·혀 같은 내부 해부 구조도 포함합니다.
- **멀티 프레임워크 백엔드**: NumPy, JAX, PyTorch, TensorFlow를 지원하고, 의미 기반 파라미터 샘플링을 제공합니다.
- **GNM Prediction**: 제약 없는 RGB 이미지와 단안(monocular) 영상을 3D GNM Head 메시로 변환하는 추론·최적화 도구입니다.
- **시각화**: Mitsuba 기반의 메시·스튜디오·OpenXR 아바타 렌더러를 제공합니다.
- **체크포인트 로딩**: Kaggle 등 원격 소스에서 체크포인트를 받아 올 수 있습니다.

### 사용 시나리오
디지털 휴먼과 아바타 제작, 영상 속 얼굴 모션 캡처, 3DMM 기반 컴퓨터 비전·생성 AI 연구, 합성 얼굴 데이터 생성, XR 캐릭터 리타기팅에 쓸 수 있습니다. 상업적 이용도 가능한 라이선스입니다.

### 기술 스택
Python 3.12 이상(3.12, 3.13에서 테스트)으로 작성됐습니다. 렌더링은 Mitsuba와 Dr.Jit(기본 `llvm_ad_rgb` CPU 백엔드, NVIDIA GPU도 선택 가능)를 쓰고, 영상 I/O는 `mediapy`와 ffmpeg를 씁니다. `pip install -e ".[all]"`로 설치하며 `shape`와 `prediction` 패키지가 분리된 구조입니다. CI는 Linux, macOS, Windows에서 돌아갑니다.

### 주목 이유
star가 약 3,975개입니다. 2026-12-17에 perception 스택의 첫 릴리스인 GNM Prediction이 공개됐고, 2026-07에는 GNM Head 기술 보고서(arXiv 2607.23687)가 나왔습니다. Google이 "가장 정확하고 완전한 3D 파라메트릭 인간 모델"을 목표로 전신 모델까지 로드맵에 두고 있어, 3DMM 분야의 오픈 표준 후보로 관심이 높습니다.

### 실용성 평가
문서, 멀티 OS CI, 허용적 라이선스를 갖춰 연구와 프로토타이핑에는 바로 쓸 수 있습니다. 다만 현재는 머리·얼굴 모델 중심이고 전신 모델 등은 아직 로드맵 단계입니다. LLVM, ffmpeg 같은 런타임 의존성을 따로 설치해야 하고, 특히 Windows는 설정이 번거롭습니다. 출시 초기라 API가 바뀔 수 있고, 실시간 용도로 쓰려면 성능 검증이 필요합니다.

---

## 4. [Leonxlnx/unlazy](https://github.com/Leonxlnx/unlazy)

> Anti-laziness skill for AI agents. Core: the Depth Tree method, which splits a task N layers deep and gives every leaf the full time budget of the whole task, so effort multiplies with depth. Grounded in 2025-2026 research on model laziness, underthinking and premature completion.

- **Stars**: 4,718
- **Language**: JavaScript
- **Topics**: ai-agents, claude, claude-code, llm, productivity, prompt-engineering, skill
- **License**: MIT

### 한줄 요약
**unlazy**는 AI 에이전트가 작업을 끝내기도 전에 완료했다고 보고하는 문제를 막으려는 스킬입니다. 실행 가능한 "게이트(gate)" 체크리스트로 완료 여부를 검증하는 방식입니다.

### 주요 기능
- **GATES.md 인수 원장**: 각 게이트에 `CHECK:`(셸 명령), `EXPECT:`(출력 매칭), `EVIDENCE:`를 적습니다. 종료 코드가 0이고 출력이 EXPECT와 일치해야 통과합니다.
- **`gate-check.mjs` 체커**: `--status`(비실행), `--approve`, `--reverify` 모드를 제공합니다. 승인 기록은 `~/.unlazy/approved`에 저장합니다.
- **병렬 오케스트레이션**: `.unlazy/<scope>/` 아래에 PLAN과 leaf/node 원장을 두고, `OWNS:` 경로 리스(lease)로 충돌을 조정합니다. `--jobs N`(1~64)으로 병렬 검사를 켤 수 있습니다.
- **Claude Code Stop 훅(선택)**: 게이트가 미충족이면 종료를 차단하고, 연속 6회 차단 후에는 해제합니다.
- **`gate-lint.mjs`**: 약한 게이트 패턴을 정적으로 점검합니다.

### 사용 시나리오
결제 모듈 리팩터링이나 마이그레이션 경로 전수 검증처럼 크고 다단계인 작업이 대상입니다. `/unlazy tree 5 ...`로 호출하면 작업을 분해하고, 각 결과를 명령으로 재검증한 뒤 근거가 있는 내용만 보고하게 합니다.

### 기술 스택
- 언어는 JavaScript(Node 16 이상)이고 런타임 의존성은 없습니다.
- `SKILL.md`가 핵심이며 `references/`, `templates/`, `scripts/`, `tests/`로 구성됩니다.
- Claude Code, Codex CLI 등을 지원하며 `npx skills add Leonxlnx/unlazy`로 설치합니다. 라이선스는 MIT입니다.

### 주목 이유
- Star가 **4,718개**입니다.
- 기존 설명은 Depth Tree 방식 중심이었습니다. 현재 소스(2.1.0)는 실행 가능한 게이트와 승인 모델로 방향이 바뀌었습니다.
- 모델의 laziness, underthinking, 조기 완료 선언(premature completion)에 관한 2025~2026년 연구(Quantifying Laziness, SlopCodeBench, METR 등)를 근거로 삼습니다.

### 실용성 평가
- 2.1.0은 정식 태그 릴리스가 아니므로 특정 커밋에 고정(pin)해 쓰는 편이 안전합니다.
- `CHECK:`는 셸 코드입니다. 승인은 샌드박스가 아니라 동의일 뿐이라서, 실행 전에 모든 명령을 직접 읽어야 합니다.
- 체커는 선언한 명령만 검증하므로 게이트 설계 품질이 성패를 좌우합니다.
- README도 과거 내부 비교 수치는 재현할 수 없다고 인정합니다. 효과가 보장된 벤치마크는 없습니다.
- 대규모 에이전트 작업에는 유용하지만, 소규모 작업에는 절차가 과할 수 있습니다.

---

## 5. [openhackai/OpenHack](https://github.com/openhackai/OpenHack)

> The #1 Open Source Pentest Harness

- **Stars**: 2,748
- **Language**: TypeScript
- **Topics**: agents, ai, cybersecurity, hacking, llm, pentest, sast, security
- **License**: AGPL-3.0

### 한줄 요약
OpenHack은 소스 코드를 리뷰하고 허가된 실행 중 웹앱을 Docker 샌드박스에서 모의해킹하는 로컬 AI 보안 스캐너(v2.1.1, AGPL-3.0, TypeScript, ★2,748)입니다.

### 주요 기능
- **소스 스캔**: 코드베이스를 매핑하고 집중 리뷰를 할당합니다. 후보 취약점마다 반박 검증과 증거 판정을 거치며, 확정된 취약점에는 PoC가 붙습니다.
- **Pentest**: Docker 샌드박스에서 실행 중인 웹앱을 외부에서 테스트합니다. 별도 에이전트가 각 취약점을 재현하고, PoC를 작성해 실행합니다.
- **다양한 Provider**: OpenAI, Anthropic, Morph, OpenRouter, Groq 등 OpenAI 호환 엔드포인트를 지원합니다. Codex와 Claude Code 구독도 쓸 수 있으나, 이 둘은 소스 스캔에서만 가능합니다.
- **대시보드와 CLI**: `127.0.0.1:6969`의 브라우저 대시보드, AI 어시스턴트, 통합 Findings 인박스를 제공합니다. CLI에서는 `--json --fail-on high` 옵션으로 CI에 연동할 수 있습니다.
- **로컬 우선**: 스캔 이력, 발견 사항, 설정을 `~/.openhack`에 저장하며, 계정이 필요 없습니다.

### 사용 시나리오
- 배포 전 자체 코드베이스의 보안 점검
- CI 파이프라인에서 심각도 기준으로 빌드 실패 처리
- 승인받은 스테이징 웹앱의 모의해킹
- 발견 사항을 `Copy for agent`로 코딩 에이전트에 넘겨 수정

### 기술 스택
TypeScript와 Bun 런타임으로 만든 단일 실행 파일이며, 대시보드 에셋이 포함됩니다. Pentest 엔진은 Python으로 작성되어 별도 컨테이너에서 실행됩니다. Pentest는 엔진, 브라우저와 도구가 든 샌드박스, egress 프록시 이렇게 Docker 이미지 3개를 사용합니다. 요청마다 `X-OpenHack-Engagement` 헤더를 붙여 트래픽을 식별할 수 있습니다.

### 주목 이유
AI 에이전트 기반 보안 자동화가 뜨는 흐름에서, 오픈소스이면서 로컬로 동작하는 "Pentest harness"라는 점이 눈에 띕니다. 설치가 `curl | sh` 한 줄이고 macOS 빌드는 서명·공증을 거쳤습니다. 벤치마크를 공개하고 있으며, 최근 MIT에서 AGPL-3.0으로 라이선스를 바꾼 점도 화제가 될 만합니다.

### 실용성 평가
macOS와 Linux는 바로 설치해 쓸 수 있습니다. Windows는 아직 지원하지 않고, Alpine/musl도 미지원입니다. 주의할 점은 다음과 같습니다.
- 소스 발췌본이 외부 AI 제공자에게 전송되므로, 민감 경로는 `.openhackignore`에 등록해야 합니다.
- 스캔 비용은 기본 상한이 $50입니다.
- 결과는 AI 리뷰라서 오탐이나 미탐이 있을 수 있습니다.
- API 키가 평문으로 저장됩니다.
- AGPL 조건을 확인해야 하며, Pentest는 반드시 허가된 대상에만 실행해야 합니다.

---
