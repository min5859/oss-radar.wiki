# Weekly OSS Radar - 2026-06-16

> Auto-generated on 2026-06-16 05:02 KST

---

## 1. [krahets/hello-algo](https://github.com/krahets/hello-algo)

> 《Hello 算法》：动画图解、一键运行的数据结构与算法教程。支持简中、繁中、English、日本語，提供 Python, Java, C++, C, C#, JS, Go, Swift, Rust, Ruby, Kotlin, TS, Dart 等代码实现

- **Stars**: 126,849
- **Language**: Java
- **Topics**: algo, algorithm, algorithms, book, data-structure, data-structures, data-structures-and-algorithms, dsa, education, leetcode, programming
- **License**: NOASSERTION

### 한줄 요약
Hello 算法은 애니메이션 도해와 실행 가능한 예제 코드로 데이터 구조와 알고리즘을 쉽게 학습하도록 만든 오픈소스 입문서입니다.

### 주요 기능
- 배열, 연결 리스트, 트리, 그래프, 정렬, 탐색 등 DSA 핵심 개념을 애니메이션과 그림으로 설명
- Python, Java, C++, C, C#, JavaScript, Go, Swift, Rust, Ruby, Kotlin, TypeScript, Dart 등 다양한 언어 예제 제공
- 예제 코드를 한 번에 실행할 수 있어 개념 학습과 구현 연습을 함께 진행 가능
- 简体中文, 繁體中文, English, 日本語, Русский 등 다국어 문서 지원
- PDF, EPUB 다운로드와 웹 기반 온라인 읽기 제공

### 사용 시나리오
알고리즘을 처음 배우는 학생, 코딩 테스트를 준비하는 개발자, LeetCode 풀이 전에 기초를 정리하려는 학습자에게 적합합니다. 특히 추상적인 자료구조 동작을 텍스트만으로 이해하기 어려운 초보자가 시각 자료와 실행 코드로 학습할 때 유용합니다.

### 기술 스택
주요 언어 표기는 Java이며, 저장소에는 Python, Java, C++, Go, JavaScript 등 여러 언어의 알고리즘 구현이 포함됩니다. 콘텐츠는 웹 문서와 릴리스용 PDF/EPUB 형태로 제공되며, 교육용 문서, 애니메이션 이미지, 실행 가능한 코드 예제를 결합한 구조입니다.

### 주목 이유
Stars가 126,849개에 달하는 대형 교육용 오픈소스 프로젝트로, 알고리즘 학습 수요가 꾸준한 개발자 커뮤니티에서 강한 인지도를 갖고 있습니다. “애니메이션 도해 + 다국어 + 다언어 코드” 조합은 기존 알고리즘 교재보다 접근성이 높고, AI 시대에도 기본 CS 역량을 보완하려는 흐름과 잘 맞습니다.

### 실용성 평가
즉시 학습 자료로 활용하기 좋고, 초보자 친화적인 설명과 실행 코드가 강점입니다. 다만 라이선스는 GitHub 메타데이터상 NOASSERTION으로 표시되지만 README에는 CC BY-NC-SA 4.0이 명시되어 있어 상업적 재사용 전에는 조건 확인이 필요합니다. 실무 라이브러리라기보다 교육 콘텐츠에 가까우며, 심화 알고리즘 연구보다는 입문과 복습에 가장 적합합니다.

---

## 2. [Raphire/Win11Debloat](https://github.com/Raphire/Win11Debloat)

> A simple, lightweight PowerShell script that allows you to remove pre-installed apps, disable telemetry, as well as perform various other changes to declutter and customize your Windows experience. Win11Debloat works for both Windows 10 and Windows 11.

- **Stars**: 47,938
- **Language**: PowerShell
- **Topics**: automated, bloatware, bloatware-removal, cleanup, cli, debloat, debloater, interactive, optimize, powershell, powershell-script, privacy, ps1, registry-tweaks, tweaks, windows, windows-10, windows-11, windows10, windows11
- **License**: MIT

### 한줄 요약
Win11Debloat은 Windows 10/11에서 기본 앱 제거, telemetry 비활성화, UI 정리, privacy tweak을 자동화하는 경량 PowerShell 스크립트입니다.

### 주요 기능
- 사전 설치된 bloatware 앱을 일괄 제거하고 대부분 Microsoft Store를 통해 재설치 가능
- telemetry, diagnostic data, activity history, targeted ads, Windows Spotlight 등 privacy 관련 기능 비활성화
- Microsoft Copilot, Windows Recall, Click to Do, Edge/Paint/Notepad의 AI 기능 비활성화
- Start Menu, Taskbar, File Explorer, Context Menu, Windows Update 설정을 사용자 취향에 맞게 조정
- CLI 파라미터, Windows Audit mode, 다른 사용자 프로필 적용, Sysprep mode 지원

### 사용 시나리오
새 Windows PC를 세팅할 때 기본 앱과 광고성 요소를 빠르게 제거하거나, 조직 내 표준 Windows 이미지를 만들 때 유용합니다. 개인 사용자는 PowerShell에서 `& ([scriptblock]::Create((irm "https://debloat.raphi.re/")))` 한 줄로 실행할 수 있고, 관리자나 power user는 CLI 옵션과 Sysprep mode를 이용해 신규 사용자 프로필까지 일괄 적용할 수 있습니다.

### 기술 스택
주요 언어는 PowerShell이며, 별도 설치 없이 `.ps1` 스크립트와 `Run.bat` 방식으로 동작합니다. Windows Registry tweak, 앱 제거, 정책성 설정 변경을 조합한 구조이며, MIT 라이선스로 공개되어 있습니다. 현재 GitHub Stars는 47,938개이고, 토픽은 `windows-11`, `powershell`, `debloat`, `privacy`, `registry-tweaks` 등입니다.

### 주목 이유
Windows 11에 Copilot, Recall, 추천 콘텐츠, 광고성 UI가 계속 추가되면서 “깨끗한 Windows 환경”에 대한 수요가 커지고 있습니다. Win11Debloat은 단순 앱 제거를 넘어 AI 기능 차단, Edge 광고 제거, Start Menu/Search/Taskbar 정리까지 포괄해 최근 Windows privacy 및 productivity 흐름과 잘 맞습니다.

### 실용성 평가
즉시 사용성은 높습니다. 빠른 실행 방식, 수동 실행 방식, 고급 PowerShell 방식이 모두 제공되고, 변경 되돌리기 문서도 준비되어 있습니다. 다만 OS 동작을 바꾸는 스크립트이므로 관리자 권한 실행 전 설정을 신중히 확인해야 하며, 기업 환경에서는 그룹 정책이나 보안 정책과 충돌 가능성을 검토하는 것이 좋습니다.

---

## 3. [topoteretes/cognee](https://github.com/topoteretes/cognee)

> Cognee is the open-source AI memory platform for agents. Give your AI agents persistent long-term memory across sessions with a self-hosted knowledge graph engine.

- **Stars**: 17,840
- **Language**: Python
- **Topics**: agent-memory, agent-skills, ai, ai-agents, ai-memory, cognitive-architecture, cognitive-memory, context-engineering, contributions-welcome, good-first-issue, good-first-pr, graph-database, graph-rag, help-wanted, knowledge, knowledge-graph, memory-management, open-source, vector-database
- **License**: Apache-2.0

### 한줄 요약
Cognee는 AI agent가 세션을 넘어 장기 기억을 유지하도록 문서와 데이터를 knowledge graph와 vector search 기반 메모리로 변환하는 오픈소스 AI memory 플랫폼입니다.

### 주요 기능
- `remember`, `recall`, `forget`, `improve` 4개 API로 agent 메모리 저장·검색·삭제·개선 지원
- 다양한 형식의 데이터를 수집해 self-hosted knowledge graph로 지속 구축
- vector embeddings, graph reasoning, ontology generation을 결합한 Graph RAG 제공
- Claude Code plugin, OpenClaw plugin, Python SDK, CLI, local UI 지원
- session memory와 permanent graph memory를 분리해 빠른 캐시와 장기 기억을 함께 제공

### 사용 시나리오
고객지원 agent가 과거 상담, 결제, 제품 이력을 기억해 반복 문의를 해결하거나, SQL Copilot이 전문가의 쿼리 패턴과 schema reasoning을 재사용해 junior analyst를 돕는 상황에 적합합니다. Claude Code에 연결하면 `SessionStart`, `PostToolUse`, `UserPromptSubmit`, `PreCompact`, `SessionEnd` hook을 통해 작업 맥락을 자동 저장하고 다음 세션에 다시 불러올 수 있습니다.

### 기술 스택
주 언어는 Python이며 Python 3.10~3.14를 지원합니다. 설치는 `uv pip install cognee` 또는 `pip install cognee`로 가능하고, LLM 연동은 `LLM_API_KEY`와 provider 설정을 통해 처리합니다. 핵심 구조는 knowledge graph, vector database, graph reasoning, cognitive-science 기반 ontology generation이며, Cognee Cloud 또는 Modal, Railway, Fly.io, Render, Daytona 배포 구성을 제공합니다.

### 주목 이유
AI agent 개발에서 단기 context window 한계를 보완하는 persistent memory와 context engineering 수요가 커지고 있습니다. Cognee는 GitHub Stars 17,840개, Apache-2.0 라이선스, `agent-memory`, `graph-rag`, `knowledge-graph`, `ai-agents` 등 명확한 트렌드 토픽을 갖고 있으며, 2025년 arXiv 논문 “Optimizing the Interface Between Knowledge Graphs and LLMs for Complex Reasoning”까지 공개해 연구 기반 신뢰도를 높였습니다.

### 실용성 평가
즉시 실험 가능한 수준입니다. README 기준 몇 줄의 Python 코드와 CLI로 저장·검색 흐름을 실행할 수 있고, managed Cognee Cloud와 self-host 옵션을 모두 제공합니다. 다만 실제 운영에서는 LLM API key, graph/vector 저장소 구성, tenant isolation, audit, 비용 관리가 필요하며, agent memory 품질은 입력 데이터 정제와 ontology 설계에 크게 좌우될 수 있습니다.

---

## 4. [BasedHardware/omi](https://github.com/BasedHardware/omi)

> AI that sees your screen, listens to your conversations and tells you what to do

- **Stars**: 12,794
- **Language**: Dart
- **Topics**: ai, app, bci, c, flutter, friend, mobile, necklace, nextjs, omi, personas, python, smartglasses, summary, transcription, wearable
- **License**: MIT

### 한줄 요약
Omi는 화면과 대화를 실시간으로 기록·전사·요약하고, 기억 기반 AI 채팅까지 제공하는 오픈소스 개인용 “세컨드 브레인” 플랫폼입니다.

### 주요 기능
- macOS, 모바일, 웨어러블에서 화면·대화·오디오를 지속적으로 캡처
- 실시간 transcription, 요약, action item 생성
- 사용자가 보고 들은 내용을 기억하는 AI chat 제공
- Omi Wearable, Omi Glass, BLE 기반 하드웨어 연동
- REST API, Python SDK, Swift SDK, React Native SDK, MCP Server 제공

### 사용 시나리오
회의, 통화, 리서치, 개발 작업, 일상 대화를 자동으로 기록하고 나중에 “그때 무슨 이야기를 했는지”, “내가 해야 할 일이 무엇인지”를 AI에게 물어보는 용도에 적합합니다. 개인 생산성 도구, 회의 비서, 웨어러블 기반 라이프로그, 커스텀 AI assistant 앱 개발에도 활용할 수 있습니다.

### 기술 스택
주 언어는 Dart이며 모바일 앱은 Flutter, macOS 앱은 Swift/SwiftUI와 Rust backend, 서버는 Python/FastAPI/Firebase 기반입니다. Deepgram으로 STT를 처리하고, Firestore, Redis, LLMs, WebSocket, GPU 기반 VAD·Diarizer를 조합합니다. 펌웨어는 nRF·Zephyr·C, Omi Glass는 ESP32-S3·C, AI Personas는 Next.js로 구성됩니다.

### 주목 이유
12794 stars를 기록한 MIT 라이선스 프로젝트로, “AI wearable”, “always-on memory”, “personal AI” 트렌드와 직접 맞닿아 있습니다. README 기준 300,000+ professionals가 신뢰한다고 소개되며, macOS 앱은 `./run.sh --yolo`로 cloud backend에 연결해 빠르게 실행할 수 있습니다. 단순 앱이 아니라 하드웨어, 모바일, 데스크톱, backend, SDK, MCP까지 포함한 풀스택 오픈소스 생태계라는 점이 강점입니다.

### 실용성 평가
즉시 체험은 비교적 쉽지만 macOS 14+, Xcode, Node.js가 필요하고, 전체 로컬 개발은 Rust, Python backend, Firebase, Deepgram 등 외부 서비스 설정이 필요해 난도가 있습니다. 개인정보와 상시 녹음·화면 캡처 특성상 보안·동의·데이터 보관 정책을 반드시 검토해야 합니다. 성숙도는 높아 보이지만 운영 환경 도입 전에는 프라이버시 리스크와 클라우드 의존성을 확인하는 것이 좋습니다.

---

## 5. [alibaba/page-agent](https://github.com/alibaba/page-agent)

> JavaScript in-page GUI agent. Control web interfaces with natural language.

- **Stars**: 18,568
- **Language**: TypeScript
- **Topics**: agent, ai, ai-agents, browser-automation, javascript, mcp, typescript, web
- **License**: MIT

### 한줄 요약
Page Agent는 웹페이지 안에 직접 삽입해 자연어 명령으로 UI를 조작할 수 있게 해주는 TypeScript 기반 in-page GUI agent입니다.

### 주요 기능
- `browser extension`, `python`, `headless browser` 없이 JavaScript만으로 웹페이지 내부에서 동작
- 스크린샷이나 multimodal LLM 없이 text-based DOM manipulation 방식으로 UI 제어
- 사용자가 원하는 LLM을 연결하는 Bring your own LLMs 구조 지원
- Chrome extension을 통한 multi-page task 확장
- 외부 agent client가 브라우저를 제어할 수 있는 MCP Server Beta 제공

### 사용 시나리오
SaaS 제품에 AI Copilot을 빠르게 붙이거나, ERP·CRM·관리자 도구처럼 클릭이 많은 업무 흐름을 “로그인 버튼 클릭해”, “이 폼을 채워줘” 같은 자연어 명령으로 단축할 때 유용합니다. 접근성 관점에서는 voice command나 screen reader와 결합해 웹앱을 자연어 기반으로 사용할 수 있게 만들 수 있습니다.

### 기술 스택
주요 언어는 TypeScript이며 npm 패키지 `page-agent`로 설치할 수 있습니다. 현재 README 기준 CDN 예시는 `page-agent@1.10.0`을 사용합니다. 모델 연동은 OpenAI-compatible API 형태를 지원하며 예시로 `qwen3.5-plus`, DashScope `baseURL`, `apiKey` 설정을 사용합니다. 구조적으로는 클라이언트 측 DOM 처리와 prompt 기반 action 실행에 초점을 두며, `browser-use`의 DOM interaction 패턴을 기반으로 합니다.

### 주목 이유
GitHub Stars가 18,568개에 달하고, 토픽도 `agent`, `ai-agents`, `browser-automation`, `mcp`, `typescript`, `web`에 걸쳐 있어 최근 AI agent와 browser automation 흐름의 교차점에 있습니다. 특히 서버 사이드 자동화보다 제품 내부 AI Copilot과 접근성 개선을 겨냥한다는 점이 차별적입니다.

### 실용성 평가
MIT 라이선스라 도입 장벽이 낮고, 한 줄 CDN 또는 `npm install page-agent`로 빠르게 평가할 수 있습니다. 다만 demo CDN의 free testing LLM API는 기술 평가용이며 약관 동의가 필요합니다. 실제 서비스 적용 시에는 자체 LLM API key, 보안 정책, DOM 변경 안정성, 사용자의 의도 오작동 방지 설계를 함께 검토해야 합니다.

---
