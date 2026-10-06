# Weekly OSS Radar - 2026-10-07

> Auto-generated on 2026-10-07 05:02 KST

---

## 1. [superplanehq/superplane](https://github.com/superplanehq/superplane)

> Open source factory for one-shot engineering

- **Stars**: 7,709
- **Language**: Go
- **Topics**: agent-orchestration, agentic-workflows, ai-agents, ai-coding, ai-software-engineering, developer-tools, go, react, self-hosted, software-factory, workflow-automation
- **License**: NOASSERTION

### 한줄 요약
SuperPlane은 백로그의 고신뢰 이슈를 AI 코딩 에이전트로 처리해 검증된 리뷰 대기 상태의 Pull Request로 만들어 주는 오픈소스 "소프트웨어 팩토리"입니다.

### 주요 기능
- **Factory/Work order/Line 모델**: 작업을 work order로 기록하고, 여러 단계(line)로 구성된 자동화 라인에서 처리합니다.
- **백로그 자동 평가**: 에이전트가 높은 신뢰도로 처리할 수 있는 이슈를 지속적으로 선별하고, 모호하거나 판단이 필요한 작업은 사람에게 남깁니다.
- **가드레일과 피드백 루프**: 모든 실행에 동일한 워크플로 수준의 규칙을 적용합니다. 실패하면 실행 맥락과 함께 에이전트에게 되돌려 보냅니다.
- **내구성 있는 실행**: 이벤트 히스토리, 실행 상태, 산출물을 보존하므로 재시도 후에도 중단된 지점부터 재개할 수 있습니다. 비용도 추적합니다.
- **폭넓은 통합**: Claude, Cursor, OpenAI, GitHub, GitLab, Semaphore, AWS, Datadog, PagerDuty, Slack 등을 Canvas에서 트리거와 액션으로 조합합니다.

### 사용 시나리오
- 반복적인 버그 수정이나 소규모 개선 이슈를 에이전트가 PR까지 만들고, 엔지니어는 리뷰만 담당하는 경우
- CI 결과, 승인 절차, 알림(Slack 등)을 하나의 시각화된 파이프라인으로 묶는 경우
- 사내 보안 정책상 온프레미스(self-hosted)에서 모델을 직접 선택해 운영해야 하는 팀

### 기술 스택
- 주 언어는 **Go**이고 프런트엔드는 **React**를 사용합니다.
- Docker 기반 개발 환경을 쓰며, Canvas 기반 워크플로 엔진 위에 에이전트 오케스트레이션을 얹은 구조입니다.
- 클라우드와 온프레미스 배포를 모두 지원합니다. 라이선스는 Apache 2.0이지만, GitHub 메타데이터에는 NOASSERTION으로 표시됩니다.

### 주목 이유
- 현재 **7,709 stars**를 기록하고 있습니다.
- 단순한 코드 생성을 넘어 "에이전트 오케스트레이션과 소프트웨어 팩토리"로 AI 코딩의 흐름이 옮겨가는 시점에 나온 프로젝트입니다.
- 토픽도 agentic-workflows, ai-software-engineering 등 현재 가장 뜨거운 키워드에 집중되어 있습니다.
- 사람이 단계마다 프로젝트 매니저 역할을 하지 않아도 된다는 점을 앞세웁니다.

### 실용성 평가
- 문서, Discord, 클라우드 앱(app.superplane.com)이 갖춰져 있고 활발히 운영되는 것으로 보입니다.
- README에는 버전과 성능 수치가 없고 설치 방법도 자세히 나오지 않습니다. 도입 전에 공식 Docs를 확인해야 합니다.
- 자동화 품질은 이슈 품질, CI 테스트 커버리지, 가드레일 설정에 좌우됩니다.
- 에이전트 호출 비용과 보안(레포 접근 권한) 검토가 필요하므로, 우선 소규모 레포에서 파일럿하는 것을 권장합니다.

---

## 2. [deepseek-ai/DeepGEMM](https://github.com/deepseek-ai/DeepGEMM)

> DeepGEMM: clean and efficient BLAS kernel library on GPU

- **Stars**: 8,646
- **Language**: Cuda
- **License**: MIT

### 한줄 요약
DeepGEMM은 DeepSeek이 공개한 MIT 라이선스의 CUDA 커널 라이브러리입니다. FP8/FP4/BF16 GEMM, Mega MoE, MQA 스코어링 등 최신 LLM의 핵심 연산을 하나의 코드베이스로 제공합니다.

### 주요 기능
- **GEMM 커널**: FP8/FP4/BF16 dense GEMM과 MoE용 grouped GEMM(contiguous·masked 레이아웃), 가중치 gradient용 K-grouped GEMM을 지원합니다.
- **Mega MoE**: EP dispatch, linear 1·2, SwiGLU, EP combine을 하나의 mega-kernel로 융합합니다. NVLink 통신과 텐서 코어 연산을 겹쳐 실행합니다.
- **MQA 스코어링 커널**: DeepSeek V3.2 lightning indexer용 `fp8_fp4_mqa_logits`(prefill)와 paged 버전(decoding)을 제공합니다.
- **DeepJIT**: 모든 커널을 런타임에 컴파일하므로 설치 시 CUDA 컴파일이 필요 없습니다.
- 그 외 HyperConnection, Sparse Indexer, PDL, 결정적(deterministic) 모드를 지원합니다.

### 사용 시나리오
- MoE 모델의 학습 forward/backward와 추론(prefill, CUDA graph를 쓰는 decoding)에서 expert GEMM을 가속할 때 씁니다.
- DeepEP의 low-latency 커널 출력을 입력으로 받아 연결할 수 있습니다.
- 커널 코드가 간결해서 NVIDIA GPU 커널 최적화 기법을 공부하는 자료로도 좋습니다.

### 기술 스택
- 언어는 CUDA/C++20이고 Python 바인딩과 PyTorch(2.3 이상, Mega MoE는 2.9 이상)를 사용합니다.
- CUTLASS/CuTe의 개념만 빌려 쓰고 무거운 템플릿 의존은 피했습니다.
- SM90/SM100 GPU와 CUDA 12.9 이상이 필요합니다.
- SM90은 FP32 스케일링 팩터를, SM100은 packed UE8M0 스케일링 팩터를 사용합니다.
- 이전 릴리스(2025.04, H800 기준)에서 최대 **1550 TFLOPS**를 달성했습니다.

### 주목 이유
- Star가 **8,646개**입니다.
- 2026.09.10 업데이트에서 Sparse Indexer, Mega Gate, Mega mHC가 추가됐습니다.
- 2026.09.30 업데이트에서 locality domain 최적화와 Ascend 버전(DeepGEMM-Ascend) 공개가 이어졌습니다.
- FP4와 MoE 통신·연산 융합이 LLM 인프라의 주요 흐름이어서 관심이 큽니다.

### 실용성 평가
- Hopper/Blackwell 급 GPU 환경이라면 `install.sh`로 바로 쓸 수 있고, 성능도 전문가 튜닝 라이브러리와 대등하거나 더 낫다고 주장합니다.
- 입력 전치와 FP8 캐스팅은 사용자가 직접 처리해야 합니다.
- SM90은 NT 레이아웃만 지원하고, Mega MoE는 멀티프로세스와 symmetric memory 설정이 필요합니다.
- 하드웨어와 버전 요구사항이 까다로워서 범용 BLAS 대체재로 쓰기는 어렵습니다.
- DeepSeek 계열 모델과 대규모 MoE 환경에서 가장 효과적입니다.

---

## 3. [morluto/rea](https://github.com/morluto/rea)

> Reverse engineer anything with agents, from app behavior down to native binaries.

- **Stars**: 8,434
- **Language**: TypeScript
- **Topics**: agent-skills, ai-agent-tools, ai-agents, binary-analysis, cli, coding-agents, cordis, ctf, decompiler, disassembler, dsh, dsh-plugin, ghidra, hopper, mcp, mcp-server, model-context-protocol, reverse-engineering, reverse-engineering-tools, static-analysis
- **License**: MIT

### 한줄 요약
**morluto/rea**(REA, Reverse Engineer Anything)는 AI 에이전트가 네이티브 바이너리, Electron/JavaScript 앱, .NET 어셈블리, 웹사이트를 리버스 엔지니어링할 수 있게 해 주는 MIT 라이선스의 MCP 서버 겸 CLI입니다. 현재 star는 8,434개입니다.

### 주요 기능
- **네이티브 바이너리 분석**: Hopper, Ghidra 12.1.4, IDA Pro(ida-pro-mcp 어댑터)를 provider로 선택해 디컴파일, 어셈블리, xref, 콜그래프를 얻습니다.
- **JavaScript/Electron 정적 분석**: 앱을 실행하지 않고 모듈, IPC 채널, source map을 매핑합니다. Hopper나 Ghidra는 필요하지 않습니다.
- **다양한 대상 지원**: .NET CIL 메타데이터, Android APK(JADX), 펌웨어(Binwalk/Unblob), CDP 기반 브라우저 관찰을 지원합니다.
- **Evidence 번들**: 모든 결론에 근거, 한계, 신뢰도를 함께 저장합니다. 번들을 내보내거나 가져오거나 비교할 수 있습니다.
- **MCP 도구 약 125개**: 도구는 12개 계열로 나뉘며, 6개의 안내형 워크플로 프롬프트도 제공합니다.

### 사용 시나리오
- 소스가 없는 앱의 기능(예: 오프라인 검색)이 어떻게 동작하는지 파악한 뒤, 내 프로젝트에 TypeScript와 SQLite로 재구현할 때 씁니다.
- 인증, 저장, 업데이트, 네트워크 흐름을 복원하거나 문서화되지 않은 포맷을 분석할 때 씁니다.
- CTF나 의심스러운 동작을 추적할 때도 쓸 수 있습니다. 문자열이나 심볼에서 구현 코드까지 따라갑니다.

### 기술 스택
- **언어/런타임**: TypeScript, Node.js 22.19 이상(또는 24.11 이상, 26 이상), npm 패키지 `rea-agents` v4.1.0
- **구조**: CLI와 MCP가 같은 워크플로를 공유하며, 대상에 묶인 세션 라우터와 deep-provider 레지스트리를 둡니다.
- **provider와 클라이언트**: Hopper, Ghidra, IDA, Playwright/CDP, JADX를 연동합니다. Claude Code, Codex, Cursor, Gemini CLI 등 12종 이상의 에이전트를 지원합니다.
- **플랫폼**: macOS 12 이상, Ubuntu 24.04 이상, Fedora 41 이상, Arch Linux를 지원합니다. Windows Ghidra는 실험적입니다.

### 주목 이유
- 코딩 에이전트와 MCP 생태계가 커지면서 "에이전트에게 리버싱을 맡긴다"는 컨셉이 주목받고 있습니다. Trendshift 배지와 Discord 커뮤니티도 있습니다.
- `npx rea-agents setup` 한 줄로 설치되고, 분석이 로컬에서 실행된다는 점도 장점입니다.
- 토픽에 agent-skills, ghidra, mcp가 포함되어 있어 AI와 보안 도구 두 흐름에 모두 걸쳐 있습니다.

### 실용성 평가
- **즉시 사용**: JavaScript/Electron 정적 분석은 `npx` 한 줄로 바로 쓸 수 있습니다.
- **네이티브 분석**: Hopper(데모 모드는 제한 있음), Ghidra, IDA를 별도로 설치해야 합니다. IDA는 자체 보유가 전제입니다.
- **성숙도**: CI, 문서 자동 검증, 버전 고정 등 관리 수준은 높습니다. 다만 Windows 지원과 일부 provider 조합은 검증이 제한적입니다.
- **주의점**: 저장소 main이 npm 릴리스보다 앞서 있을 수 있습니다. 디컴파일 결과는 원본 소스가 아니라 의사코드입니다. 리버싱에는 라이선스와 법적 검토가 필요합니다.

---

## 4. [Tianyu199509/DeskBox](https://github.com/Tianyu199509/DeskBox)

> A free, open-source Windows desktop organizer with native-feeling WinUI 3 widgets.

- **Stars**: 6,367
- **Language**: C#
- **Topics**: desktop-cleanup, desktop-organizer, desktop-widget, desktop-widgets, dotnet10, file-management, file-organization, file-organizer, open-source, productivity, tray-app, windows, windows-11, windows-app-sdk, windows-desktop, windows-tool, winui, winui-3, winui3
- **License**: GPL-3.0

### 한줄 요약
DeskBox는 Explorer를 대체하지 않고 실제 폴더 기반 위젯으로 바탕화면 파일을 정리해 주는, WinUI 3 기반의 무료 오픈소스 Windows 데스크톱 정리 도구입니다. 현재 버전은 1.5.5, star는 6,367개입니다.

### 주요 기능
- **폴더 기반 파일 위젯**: 일반 폴더를 백엔드로 쓰는 위젯을 만들거나 기존 폴더를 이동 없이 매핑합니다. 스택, 그룹, 수동·규칙 기반 정렬과 드래그 앤 드롭을 지원합니다.
- **데스크톱 자동 정리**: 카테고리별 미리보기 후 정리하고, 새 파일이 생기면 자동으로 정리하는 옵션도 있습니다.
- **부가 위젯**: Todo, Quick Capture(Markdown 메모), 날씨(MSN, Open-Meteo), 음악 컨트롤, Glance(날짜·음력)를 제공합니다.
- **통합 검색**: Everything의 로컬 인덱스를 IPC로 연동해 파일, 앱, 설정, 메모, Todo를 한 번에 검색합니다.
- **캡슐 모드와 멀티 모니터 레이아웃**: 위젯을 캡슐로 접을 수 있고, 모니터 구성별로 레이아웃을 따로 저장해 복원합니다. 1.5.5부터는 WebDAV 클라우드 백업도 지원합니다.

### 사용 시나리오
- 파일이 어지럽게 쌓인 바탕화면을 Stardock Fences처럼 구역별로 정리하고 싶을 때 씁니다.
- 작업 폴더, 다운로드 폴더, 프로젝트 폴더를 위젯으로 바탕화면에 상시 노출해 빠르게 접근할 수 있습니다.
- 멀티 모니터나 도킹 환경에서 모니터 구성별로 배치를 유지해야 할 때 유용합니다.
- 할 일, 메모, 날씨, 검색을 별도 앱 없이 바탕화면 한 곳에서 처리할 수 있습니다.

### 기술 스택
- C#, WinUI 3, .NET 10 Native AOT, Windows App SDK 2.4로 구성됩니다.
- Shell 연동 계층은 Rust 네이티브 DLL로 구현했습니다.
- x64와 ARM64를 지원하고, 개인 런타임을 번들한 Inno Setup 오프라인 설치 파일을 제공합니다.
- 데이터는 로컬 우선으로 저장합니다. 12개 언어를 지원하고 라이선스는 GPL-3.0입니다.

### 주목 이유
- 오래된 상용 도구(Fences)를 대체할 최신 Fluent 스타일의 무료 오픈소스라는 점이 호응을 얻어 6천 개 이상의 star를 모았습니다. HelloGitHub에도 소개되었습니다.
- 1.5.x 릴리스에서 드래그 앤 드롭 호환성, 핫키 자동 복구, 메모리 절감, 클라우드 백업이 잇따라 개선되며 활발히 유지보수되고 있습니다.

### 실용성 평가
- Windows 10 21H2 이상에서 쓸 수 있고, Windows 11에서 시각 효과를 가장 잘 누릴 수 있습니다. 릴리스가 활발해 성숙도는 높은 편입니다.
- 주의점이 몇 가지 있습니다. 설치 파일에 코드 서명이 없어 SHA256 해시를 확인하는 것이 좋습니다. 1인 개발 프로젝트이고 외부 PR을 받지 않습니다. 파일 검색에는 Everything을 따로 설치해야 합니다. README에는 1.5.5가 "릴리스 준비 중"이라고 되어 있어, 다운로드 링크가 열렸는지 확인해야 합니다.

---

## 5. [superdesigndev/treg](https://github.com/superdesigndev/treg)

> OpenRouter for agent tools. Join community here: https://discord.gg/6mQYYfFMAn

- **Stars**: 4,346
- **Language**: Python
- **Topics**: agents, api-keys, cli, credentials, developer-tools, dsh-plugin, mcp, proxy, python, registry, secrets
- **License**: NOASSERTION

### 한줄 요약
**treg**는 "에이전트 도구를 위한 OpenRouter"로, 하나의 base URL과 토큰만으로 수천 개의 외부 API 엔드포인트(SEO, 데이터 보강, 스크래핑, 이미지·영상 생성 등)를 호출당 과금으로 쓰게 해 주는 자격증명 프록시 레지스트리입니다.

### 주요 기능
- **도구 카탈로그**: 여러 제공업체의 엔드포인트를 `treg catalog search`로 "작업 기준"으로 검색하고, 가격을 확인한 뒤 `treg call`로 호출합니다. 호출당 약 1센트부터 시작하며, 신규 팀에는 $1.00 무료 크레딧을 줍니다.
- **서버 측 자격증명 주입**: 프록시는 업스트림을 모델링하지 않고 그대로 중계(relay)합니다. 인증 정보는 서버에서 주입하므로 호출자는 키를 갖지 않습니다.
- **팀 도구 공유**: `treg upload`로 `.env` 키(약 80개 제공업체 매칭), CLI(`stripe`, `gh` 등), `SKILL.md` 스킬을 등록하고 `treg run`으로 실행합니다. 이때 자기 키가 treg 키보다 항상 우선이며 미터링되지 않습니다.
- **에이전트 연동**: Claude Code 플러그인, MCP(`/mcp/v2/` Claude 커넥터), `lead-signals`, `make-ugc` 같은 워크플로 스킬을 제공합니다.
- **팀·권한 관리**: owner/admin/member/viewer 역할, 멤버별 도구 접근 제어, 호출 감사 로그, 헬스 체크를 지원합니다.

### 사용 시나리오
Semrush(월 $139)나 Crunchbase(월 $99) 같은 구독 없이 에이전트가 백링크 조회, 이메일 찾기, TikTok 프로필 조회를 한 번만 하고 싶을 때 쓸 수 있습니다. 팀 내에서는 API 키를 직접 나눠 주지 않고 모든 팀원의 에이전트가 같은 도구를 쓰게 할 수 있습니다.

### 기술 스택
- **언어**: Python. 서버는 FastAPI, SQLModel, SQLite 또는 PostgreSQL 기반이며, 패키지 관리는 `uv`를 사용합니다.
- **보안**: Fernet로 저장 시 암호화합니다.
- **구조**: `api.py`가 핵심 로직을 맡고 CLI와 스킬은 얇은 클라이언트입니다. 인증 방식은 `env`, `secret_file`, `oauth`, `cli_auth` 4가지입니다.
- **라이선스**: Apache 2.0에 추가 조건이 붙습니다. GitHub는 이를 NOASSERTION으로 표시합니다.

### 주목 이유
Star가 **4,346개**로 빠르게 늘고 있습니다. 에이전트가 직접 외부 도구를 쓰는 시대에 "모델 라우팅(OpenRouter)의 도구 버전"이라는 직관적인 포지셔닝이 통했고, MCP와 Claude 플러그인 생태계 확산, 에이전트의 키 관리·보안 문제와도 맞물려 있습니다.

### 실용성 평가
호스팅 서비스 treg.to로 바로 써 볼 수 있고, `scripts/dev-local.sh up` 한 줄로 셀프호스팅도 가능합니다. 다만 다음 점에 주의해야 합니다.
- 로드맵에 MCP와 키 관리 강화가 남아 있어 아직 초기 단계입니다.
- 경쟁 호스팅 서비스로의 재배포를 금지하는 라이선스 제약이 있습니다.
- 셀프호스팅 시 `TREG_SECRET_KEY`를 분실하면 저장된 시크릿을 복구할 수 없습니다.
- 서드파티 중계를 거치므로 민감한 데이터는 신중하게 다뤄야 합니다.

---
