# Weekly OSS Radar - 2026-08-21

> Auto-generated on 2026-08-21 05:02 KST

---

## 1. [e2b-dev/awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents)

> A list of AI autonomous agents

- **Stars**: 29,588
- **Topics**: agent, ai, artificial-intelligence, autogpt, autonomous-agents, awesome, babyagi, copilot, gpt, gpt-4, gpt-engineer, openai, python
- **License**: NOASSERTION

### 한줄 요약

`e2b-dev/awesome-ai-agents`는 자율형 AI agent와 assistant 프로젝트를 오픈소스·비공개 제품으로 구분해 정리한 큐레이션 목록입니다.

### 주요 기능

- General purpose, Coding, Multi-agent, Productivity, Data analysis 등 분야별 AI agent를 탐색할 수 있습니다.
- AutoGPT, BabyAGI, AutoGen, Aider, ChatDev 등 대표 프로젝트의 특징과 활용 기술을 요약합니다.
- 각 항목에 GitHub, 문서, 논문, 데모, 커뮤니티 링크를 함께 제공합니다.
- 웹 UI에서는 카테고리와 사용 사례를 기준으로 제품을 필터링할 수 있습니다.
- PR과 제출 양식을 통해 커뮤니티가 신규 프로젝트를 추가할 수 있습니다.

### 사용 시나리오

AI agent 생태계를 조사하거나 개발 목적에 맞는 프레임워크를 비교할 때 유용합니다. 예를 들어 코딩 agent, 업무 자동화 도구, 다중 agent 연구 플랫폼을 빠르게 선별하고 원본 저장소·논문·문서로 이동할 수 있습니다. 시장 조사, 기술 검토, 경쟁 제품 분석의 출발점으로도 적합합니다.

### 기술 스택

실행형 애플리케이션이 아니라 Markdown·HTML 기반의 Awesome List이므로 고유한 프로그래밍 언어나 런타임 의존성은 사실상 없습니다. 저장소의 핵심 구조는 프로젝트 설명, 카테고리, 이미지, 관련 링크로 구성되며, E2B 웹 UI 및 Code Interpreter SDK로 연결됩니다. 수록 프로젝트들은 Python, TypeScript, Next.js, FastAPI, LangChain, VectorDB, OpenAI GPT 계열 등 다양한 기술을 사용합니다.

### 주목 이유

29,588 Stars를 확보한 대규모 큐레이션 저장소로, 급증하는 autonomous agent 생태계를 한곳에서 조망할 수 있다는 점이 강점입니다. GPT-4 기반 자동화에서 Multi-agent 협업, 코딩·과학·생산성 특화 agent로 관심이 세분화되는 흐름과 맞물려 지속적으로 참고 가치가 높습니다.

### 실용성 평가

별도 설치 없이 즉시 활용할 수 있어 탐색성과 접근성은 뛰어납니다. 다만 완전한 목록이 아니며 일부 설명과 버전 정보가 오래되었을 가능성이 있으므로 실제 도입 전 원본 저장소의 최근 커밋, 보안성, 라이선스를 확인해야 합니다. 이 저장소 자체의 라이선스도 `NOASSERTION`이므로 콘텐츠 재사용 시 권리 조건을 별도로 검토하는 것이 안전합니다.

---

## 2. [PostHog/posthog](https://github.com/PostHog/posthog)

> :hedgehog: PostHog is the leading platform for building self-driving products. Our developer tools – AI observability, analytics, session replay, flags, experiments, error tracking, logs, and more – capture all the context agents need to diagnose problems, uncover opportunities, and ship fixes. Steer it all from Slack, web, desktop, or the MCP.

- **Stars**: 37,939
- **Language**: Python
- **Topics**: ab-testing, ai-analytics, analytics, cdp, data-warehouse, experiments, feature-flags, javascript, product-analytics, python, react, session-replay, surveys, typescript, web-analytics
- **License**: NOASSERTION

### 한줄 요약

PostHog는 제품 분석부터 AI observability, 오류 진단, 기능 배포까지 한곳에서 처리하며 AI agent가 개선안과 PR까지 제안하는 오픈소스 제품 개발 플랫폼입니다.

### 주요 기능

- 이벤트 기반 Product analytics와 Web analytics로 전환율, 매출, Web Vitals, 사용자 행동을 분석합니다.
- Session replay, Error tracking, Logs를 결합해 오류·rage click·실패한 쿼리의 원인을 추적합니다.
- Feature flags와 Experiments를 통해 특정 사용자에게 기능을 점진 배포하고 통계적 효과를 검증합니다.
- Data warehouse 및 Data pipelines로 Stripe·HubSpot 등의 데이터를 연결하고 25개 이상의 도구나 webhook으로 전송합니다.
- Self-driving mode와 AI observability로 LLM trace·generation·latency·비용을 수집하고, 문제 조사 보고서와 수정 PR을 생성합니다.

### 사용 시나리오

스타트업이나 제품팀이 여러 분석 SaaS를 조합하지 않고 사용자 행동 측정, 세션 재현, A/B test, 설문, 장애 대응을 통합할 때 적합합니다. LLM 애플리케이션의 비용과 응답 지연을 관찰하거나 Claude Code·Cursor 등 MCP 호환 agent에서 PostHog 데이터를 조회하는 용도로도 활용할 수 있습니다.

### 기술 스택

주요 언어는 Python이며 JavaScript·TypeScript·React를 함께 사용하는 monorepo 구조입니다. 웹 snippet, API와 함께 Next.js, Vue, React Native, Flutter, Android, iOS, Node, PHP, Ruby 등 다양한 SDK를 제공합니다. Docker 기반 Linux self-hosting을 지원하며 권장 메모리는 4GB입니다.

### 주목 이유

GitHub Star 37,939개를 확보한 성숙한 프로젝트로, 최근 AI agent가 제품 데이터를 바탕으로 문제를 진단하고 직접 수정하는 흐름에 맞춰 Self-driving mode, AI observability, Slack·Desktop·MCP 연동을 전면에 내세웠습니다. 전통적인 analytics를 agent 실행 맥락으로 확장한 점이 특히 주목할 만합니다.

### 실용성 평가

PostHog Cloud는 월 100만 events, 5천 recordings, 100만 flag requests, 10만 exceptions, 1,500 survey responses까지 무료여서 즉시 도입하기 쉽습니다. 오픈소스 hobby 배포는 월 약 10만 events 규모가 권장 한계이며 공식 지원이나 보장이 없습니다. 저장소는 기본적으로 MIT expat license지만 `ee` 디렉터리는 별도 라이선스이므로 완전한 FOSS가 필요하면 `posthog-foss`를 선택해야 합니다.

---

## 3. [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover)

> Strip multi-vendor AI provenance marks: Unicode text hygiene, statistical rewrite hooks, and C2PA/metadata from PNG/JPEG/SVG/PDF/DOCX/HTML/MD

- **Stars**: 15,973
- **Language**: Python
- **Topics**: agent-skill, ai, c2pa, claude, provenance, synthid, watermark
- **License**: MIT

### 한줄 요약
watermarks-remover는 사용자가 소유한 텍스트·이미지·문서에서 AI provenance 표시, 보이지 않는 Unicode 문자, C2PA 및 각종 메타데이터를 탐지·정리하는 Python 기반 도구입니다.

### 주요 기능
- Unicode 제어 문자, 특수 공백, bidi·tag 문자 등 편집형 텍스트 흔적을 결정론적으로 제거합니다.
- 통계적 토큰 워터마크에 대응하는 Layer B 재작성과 MarkLLM·keyed-Gumbel 기반 검증을 지원합니다.
- PNG, JPEG, SVG, PDF, DOCX, HTML, Markdown, MP4 등 다양한 형식에서 C2PA·EXIF·XMP·문서 속성을 정리합니다.
- `/inspect`, `/detect`, `/clean` 및 batch 처리를 제공하는 HTTP API와 OpenAPI 3.0.3 명세를 포함합니다.
- 선택적으로 reverse-SynthID 점수화, CtrlRegen·MarkDiffusion 기반 이미지 재생성 실험을 연동합니다.

### 사용 시나리오
직접 제작하거나 정당한 권한을 가진 문서를 외부에 배포하기 전 개인정보성 메타데이터와 비정상 Unicode를 점검하거나, 대량 파일 정제 기능을 내부 서비스·AI agent workflow에 통합할 때 적합합니다. 워터마크 제거는 출처 은폐나 권리 침해가 아닌 합법적인 개인정보 보호·콘텐츠 위생 목적으로만 사용해야 합니다.

### 기술 스택
주 언어는 Python이며 core 기능은 Python 3.10+ 표준 라이브러리만으로 실행됩니다. CLI와 경량 HTTP service를 중심으로 구성되며 Docker Compose도 제공합니다. PDF 완전 정리에는 qpdf, 보조 메타데이터 제거에는 exiftool, C2PA 검사에는 c2patool을 선택적으로 사용합니다. 라이선스는 MIT이고 최신 릴리스는 v0.5.0입니다.

### 주목 이유
15,973 Stars를 확보했으며 Claude, Gemini/SynthID, OpenAI 및 open-LLM 계열을 하나의 파이프라인에서 다루는 폭넓은 형식 지원이 돋보입니다. AI 생성물 provenance와 개인정보 메타데이터에 대한 관심이 커진 가운데 agent skill, API, 실험용 탐지 harness까지 제공한다는 점이 확산 요인으로 보입니다.

### 실용성 평가
Unicode·일반 메타데이터 정리는 즉시 활용 가능한 수준이지만, 통계적·픽셀 워터마크 제거는 best-effort입니다. 공식 vendor detector와 키가 없으면 제거 성공을 보장할 수 없고, Layer B는 문체와 정확도를 훼손할 수 있습니다. CtrlRegen 등은 약 10GB 모델 다운로드와 GPU가 권장되며, 외부 구성요소의 라이선스와 보안 취약 의존성도 별도로 확인해야 합니다.

---

## 4. [AprilNEA/OpenLogi](https://github.com/AprilNEA/OpenLogi)

> ⚡️A native, local-first alternative to Logitech Options+, written in Rust 🦀 — remap buttons, DPI, and SmartShift over HID++. No account, no telemetry.

- **Stars**: 11,647
- **Language**: Rust
- **Topics**: dpi, gpui, hid, hidpp, local-first, logitech, logitech-mouse, logitech-options, mouse-remapping, mx-master, privacy, rust, smartshift
- **License**: Apache-2.0

### 한줄 요약
OpenLogi는 Logitech Options+를 대체해 마우스·키보드·웹캠을 로컬에서 제어하는 Rust 기반의 오픈소스 장치 관리 도구입니다.

### 주요 기능
- Logi Bolt, Unifying, Bluetooth, 유선 연결을 지원하며 배터리 잔량과 충전 상태를 표시합니다.
- 버튼 재매핑, 앱별 프로필, 방향별 제스처와 8슬롯 Actions Ring을 제공합니다.
- DPI 프리셋, SmartShift 감도·휠 모드, 장치별 스크롤 반전을 설정할 수 있습니다.
- 키보드 F-key 재매핑, 문자열 입력, 키 조합, 다단계 작업과 일부 장치의 RGB 조명을 지원합니다.
- Logitech UVC 웹캠의 줌·초점·노출·색온도 등을 하드웨어에 직접 적용합니다.

### 사용 시나리오
Logitech 주변기기를 사용하면서 계정, 텔레메트리, 무거운 백그라운드 프로그램을 피하고 싶을 때 적합합니다. 개발자는 앱마다 버튼과 제스처를 자동 전환하거나 TOML 설정을 여러 컴퓨터에 동기화하고, CLI로 반복 작업을 자동화할 수 있습니다. Linux에서 Options+와 유사한 기능이 필요한 경우에도 특히 유용합니다.

### 기술 스택
핵심 언어는 Rust이며 네이티브 UI에 GPUI, 장치 통신에 HID++와 UVC, 설정에 단일 TOML 파일을 사용합니다. GUI와 장치 I/O를 담당하는 백그라운드 agent가 분리된 구조입니다. macOS 13 이상, Linux, Windows 11을 지원하며 Linux 패키지는 x86_64와 arm64로 제공됩니다. 코드는 MIT 또는 Apache-2.0 중 선택 가능한 이중 라이선스입니다.

### 주목 이유
현재 **11,647 Stars**를 확보했으며 Trendshift 등재와 활발한 커밋 활동도 확인됩니다. local-first와 개인정보 보호 수요, Linux를 포함한 크로스 플랫폼 지원, Logitech 생태계의 폐쇄성을 보완한다는 점이 빠른 관심의 배경입니다.

### 실용성 평가
Homebrew와 DMG, DEB·RPM·Arch 패키지, MSI로 설치할 수 있어 바로 시험하기 좋습니다. 다만 아직 활발히 개발 중인 불안정 단계로 기능과 설정 형식이 바뀔 수 있으며, Logi Options+와 HID++ 접근이 충돌하므로 동시에 실행하면 안 됩니다. Windows 지원은 macOS보다 새롭고 Linux 앱별 프로필은 X11/XWayland로 제한됩니다. 로고와 브랜드 자산은 코드 라이선스 대상이 아니라는 점도 주의해야 합니다.

---

## 5. [Tencent/AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard)

> A full-stack AI Red Teaming platform securing AI ecosystems via Agent Scan, Skills Scan, MCP scan, AI Infra scan and LLM jailbreak evaluation.

- **Stars**: 4,886
- **Language**: Python
- **Topics**: agent, agent-security, ai-infra, ai-red-teaming, ai-security, llm, llm-evaluation, llm-jailbreak, llm-security, mcp-scan, openclaw-security, prompt-injection, prompt-security, scanner, security, security-tools, skill-scanner, skills-security, vulnerability
- **License**: Apache-2.0

### 한줄 요약
Tencent Zhuque Lab이 개발한 A.I.G는 AI Agent, MCP Server, Agent Skill, AI 인프라와 LLM의 보안 위험을 통합 점검하는 오픈소스 AI Red Teaming 플랫폼입니다.

### 주요 기능
- Agent Scan으로 Dify·Coze 등 다양한 플랫폼의 Agent 워크플로와 권한 오용, 데이터 유출 위험을 평가합니다.
- MCP Server 및 Agent Skill의 소스 코드·원격 URL을 분석해 Prompt Injection, Tool Poisoning 등 14개 주요 위험군을 탐지합니다.
- Ollama, ComfyUI, vLLM, n8n 등 100개 이상 AI 구성요소를 식별하고 2,000개 이상의 CVE 규칙과 대조합니다.
- Many-Shot, PAIR, GOAT, ActorAttack 등 단일·다중 턴 공격으로 LLM Jailbreak 내성을 비교 평가합니다.
- Model fingerprinting, Claude Signature 검증과 API relay black-box audit 기능을 제공합니다.

### 사용 시나리오
기업 내부 AI 서비스의 배포 전 보안 점검, Agent·MCP·Skill 공급망 감사, CI/CD 보안 게이트 구축, LLM 모델 교체 전 Jailbreak 비교 평가에 적합합니다. 웹 UI와 API뿐 아니라 `aig-skill-scan` 등의 독립 CLI를 제공해 자동화 파이프라인에도 연결할 수 있습니다.

### 기술 스택
주 언어는 Python이며 일부 통합 CLI에는 Go를 사용합니다. Docker Compose 기반의 웹·API 서비스와 확장형 Plugin 구조로 구성되고, 취약점·지문·평가 데이터는 YAML 및 데이터셋 형태로 확장됩니다. Linux, macOS, Windows를 지원하며 Apache-2.0으로 배포됩니다.

### 주목 이유
4,886 Stars를 확보한 가운데 2026년 8월 17일 v4.5.2가 공개됐습니다. `.pyc` 우회와 charset smuggling 방어, MCP 동적 모드 RCE 차단, SkillJack 연구, 2,000개 이상의 CVE 규칙이 추가됐습니다. SkillTrustBench에서 Claude Opus 4.6 기준 F1 0.9848·Recall 0.9974를 기록한 점도 경쟁력을 보여줍니다.

### 실용성 평가
Docker 20.10+, RAM 4GB+, 디스크 10GB+ 환경이면 `localhost:8088`에서 빠르게 시험할 수 있어 즉시 활용성이 높습니다. 다만 인증 기능이 없으므로 공용 네트워크에 노출하면 안 되며, 자동 탐지 결과는 오탐·누락 가능성을 고려해 전문가 검증을 병행해야 합니다. 상용 제품에 통합할 때는 LICENSE·NOTICE 유지와 Tencent Zhuque Lab 출처 표기 조건도 확인해야 합니다.

---
