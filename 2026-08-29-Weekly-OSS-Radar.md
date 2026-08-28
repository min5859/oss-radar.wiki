# Weekly OSS Radar - 2026-08-29

> Auto-generated on 2026-08-29 05:02 KST

---

## 1. [abi/screenshot-to-code](https://github.com/abi/screenshot-to-code)

> Drop in a screenshot and convert it to clean code (HTML/Tailwind/React/Vue)

- **Stars**: 75,477
- **Language**: Python
- **License**: MIT

### 한줄 요약
스크린샷·Figma 디자인·화면 녹화를 입력하면 AI가 이를 분석해 실행 가능한 웹 프론트엔드 코드로 변환하는 MIT 라이선스 오픈소스 프로젝트입니다.

### 주요 기능
- 이미지 기반 UI를 HTML/CSS, Tailwind, React, Vue, Bootstrap, Ionic 코드로 생성합니다.
- 웹사이트 화면 녹화에서 동작 흐름을 파악해 기능성 프로토타입을 제작합니다.
- Gemini, GPT, Claude 모델을 지원하며 여러 모델의 결과를 비교할 수 있습니다.
- Gemini로 원본 로고·이미지를 추출하고 Replicate로 이미지 생성·편집 및 배경 제거를 수행합니다.
- Playwright와 Chromium을 이용해 생성 페이지를 렌더링하고 시각적으로 검증합니다.

### 사용 시나리오
디자이너의 목업이나 기존 서비스 화면을 빠르게 프로토타입으로 옮길 때 유용합니다. 프론트엔드 개발자는 반복적인 마크업 작업을 줄이고, 레거시 화면 재구축이나 디자인 시안 비교의 출발점으로 활용할 수 있습니다.

### 기술 스택
Python 기반 FastAPI 백엔드와 React/Vite 프론트엔드로 구성되며, 패키지 관리는 Poetry와 pnpm을 사용합니다. 모델 연동에는 OpenAI·Anthropic·Gemini API가 사용되고, 이미지 처리에는 Replicate, 미리보기 자동화에는 Playwright/Chromium이 활용됩니다. Docker Compose 실행도 지원합니다.

### 주목 이유
75,477 stars를 확보한 대형 프로젝트로, 멀티모달 AI를 실제 UI 개발 과정에 연결한다는 점이 돋보입니다. 특히 Gemini 3 계열, GPT-5.5·GPT-5.4 Mini, Claude Opus 4.6·4.8 등 최신 모델 선택지와 화면 녹화 변환, 자체 시각 검증 기능은 최근 확산되는 AI 기반 프론트엔드 자동화 흐름을 잘 반영합니다.

### 실용성 평가
호스팅 서비스는 즉시 시험할 수 있고 로컬 설치와 Docker도 제공되어 접근성이 높습니다. 다만 최소 1개의 모델 API 키가 필요하며, 높은 정확도를 위해 Gemini와 Replicate가 권장되므로 사용 비용과 외부 서비스 의존성을 고려해야 합니다. 생성 코드는 반응형 동작, 접근성, 보안, 유지보수성을 사람이 반드시 검토해야 하지만, 프로토타이핑과 초안 제작 용도로는 성숙도와 실용성이 높은 편입니다.

---

## 2. [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra)

> Ghidra is a software reverse engineering (SRE) framework

- **Stars**: 73,278
- **Language**: Java
- **Topics**: disassembler, reverse-engineering, software-analysis
- **License**: Apache-2.0

### 한줄 요약
Ghidra는 미국 NSA Research Directorate가 개발·유지하는 오픈소스 소프트웨어 역공학(SRE) 프레임워크로, 다양한 플랫폼의 컴파일된 코드를 심층 분석할 수 있는 통합 도구입니다.

### 주요 기능
- 디스어셈블, 어셈블, 디컴파일, 제어 흐름 그래프 등 고급 바이너리 분석 기능 제공
- 다양한 프로세서 명령어 집합과 실행 파일 형식 지원
- Windows, macOS, Linux에서 대화형 GUI와 자동화 모드 모두 실행 가능
- Java 또는 Python 기반 사용자 스크립트와 확장 컴포넌트 개발 지원
- 복잡한 분석 프로젝트의 확장성과 여러 분석가의 협업을 고려한 구조 제공

### 사용 시나리오
악성코드의 동작 분석, 취약점 연구, 출처를 알 수 없는 바이너리 조사, 레거시 프로그램 구조 복원 등에 적합합니다. 보안 연구자는 디컴파일 결과와 그래프를 활용해 공격 흐름을 추적할 수 있고, 조직은 스크립트 및 PyGhidra를 이용해 반복적인 바이너리 분석을 자동화할 수 있습니다.

### 기술 스택
주요 언어는 Java이며 Apache-2.0 라이선스로 배포됩니다. 공식 실행판에는 64비트 JDK 21이 필요하고, 개발 빌드는 JDK 25, Gradle 9.1.0 이상, Python 3.9~3.14와 플랫폼별 C/C++ 도구 체인을 사용합니다. Eclipse용 GhidraDev와 Visual Studio Code 연동을 제공하며, 모듈·스크립트·확장 중심의 아키텍처를 갖췄습니다.

### 주목 이유
73,278 Stars를 확보한 대표적인 역공학 프로젝트로, 상용 분석 도구에 대응할 만큼 폭넓은 기능과 확장성을 무료로 제공합니다. NSA가 실제 사이버보안 임무에서 축적한 분석 역량, 자동화 친화적인 PyGhidra, 활발한 공개 개발 생태계가 이번 주에도 지속적인 관심을 끄는 핵심 배경입니다.

### 실용성 평가
공식 배포 ZIP을 내려받아 `ghidraRun`을 실행하면 바로 사용할 수 있어 실용성과 성숙도가 매우 높습니다. 다만 기능이 방대해 초기 학습 곡선이 가파르고, 대형 바이너리 분석에는 충분한 메모리와 처리 시간이 필요합니다. 일부 버전에는 알려진 보안 취약점이 있으므로 도입 전에 Security Advisories를 확인하고 최신 공식 릴리스를 사용하는 것이 중요합니다.

---

## 3. [Natively-AI-assistant/natively-cluely-ai-assistant](https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant)

> Natively — Free open-source AI meeting assistant, interview copilot, and note taker. The best alternative to Cluely, Otter, Granola, Final Round AI, Fireflies, and Interview Coder. Real-time transcription, AI meeting notes, lecture recording, local RAG, BYOK, and stealth mode. Runs locally. No subscriptions. No data breaches.

- **Stars**: 2,373
- **Language**: TypeScript
- **Topics**: ai, ai-assistant, cheating, claude-code, claude-skills, cluely, cluely-alternative, cluely-clone, developer-tools, final-round-ai, interview, interviewcoder, llm, meeting-assistant, moltbook, moltbot, open-source, openclaw, trending, trending-repositories
- **License**: NOASSERTION

### 한줄 요약
Natively는 회의·강의·면접의 음성을 실시간으로 기록하고 맥락 기반 답변과 노트를 제공하는 로컬 우선 데스크톱 AI assistant입니다.

### 주요 기능
- 시스템 음성과 마이크를 분리 수집하고, Whisper 계열 ONNX 모델로 기기 내 실시간 전사를 지원합니다.
- GPT, Claude, Gemini, Groq 등 BYOK 방식과 Ollama·LocalAI 기반 완전 오프라인 실행을 제공합니다.
- 대화의 rolling context, 화면 OCR, PDF·DOCX·TXT 참조, SQLite 기반 local RAG로 답변을 생성합니다.
- 회의 기록 검색·내보내기, 9개 persona mode, Chrome Browser Companion과 Auto Answer Beta를 포함합니다.
- macOS·Windows용 overlay와 화면 공유 시 노출을 줄이는 stealth mode를 제공합니다.

### 사용 시나리오
온라인 회의에서 실시간 회의록과 후속 이메일 초안을 만들거나, 강의·세미나를 녹취하고 자료에 근거한 질의응답을 수행할 때 유용합니다. 고객 상담, 영업 통화, 발표 중 답변 보조에도 활용할 수 있습니다. 면접·코딩 평가 지원 기능도 있지만, 채용기관의 규정과 상대방 동의 없이 사용하는 행위는 부정행위나 개인정보 침해가 될 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 v2.8.7 기준 Electron 43, TypeScript 7, Node.js 22.6+, Rust native audio capture를 사용합니다. ONNX·CoreML·Metal·DirectML로 STT를 가속하고, SQLite와 sqlite-vec로 로컬 vector search를 구성합니다. macOS 12 이상과 Windows 10/11을 지원하며 Linux는 지원하지 않습니다.

### 주목 이유
GitHub star 2,373개를 확보했고, README 기준 조회수 180만 회·사용자 9,000명 이상·DAU 700명 이상을 내세우고 있습니다. 구독형 회의 AI와 달리 로컬 저장, BYOK, 500ms 미만 지연시간, 무료 개인 사용을 결합한 점이 AI assistant·privacy·local inference 흐름과 맞물려 관심을 끈 것으로 보입니다.

### 실용성 평가
설치 빌드와 다양한 provider 연동이 갖춰져 있어 개인 사용자는 즉시 시험할 수 있습니다. 다만 성능·보안·사용자 수는 프로젝트가 제시한 수치이며 독립 검증이 필요합니다. OS 권한, API 비용과 초기 키 설정도 고려해야 합니다. 또한 일반적인 OSI 오픈소스 라이선스가 아니라 Natively Personal Use Source License이므로 상업적 이용·재배포 전에 LICENSE 조건을 반드시 확인해야 합니다.

---

## 4. [bradygaster/squad](https://github.com/bradygaster/squad)

> Squad: AI agent teams for any project

- **Stars**: 3,137
- **Language**: TypeScript
- **Topics**: ai, cli, copilot, developer-tools, github-copilot, multi-agent, typescript
- **License**: MIT

### 한줄 요약

Squad는 GitHub Copilot을 기반으로 역할별 AI 에이전트 팀을 구성하고, 프로젝트 안에 지식과 의사결정 기록을 지속적으로 축적하는 인간 주도형 개발 도구입니다.

### 주요 기능

- frontend·backend·tester·lead 등 전문 에이전트를 구성해 여러 작업을 병렬 수행
- `.squad/`에 팀 구성, 결정, 작업 이력과 학습 내용을 저장해 세션 간 맥락 유지
- GitHub Issues·PR 자동 분류와 실행을 지원하는 Ralph Watch 모드 제공
- CLI 17종과 TypeScript SDK를 통한 팀 관리, 확장 도구, hook 및 보안 정책 지원
- `git-notes`·orphan branch 기반 상태 저장과 JSON 내보내기·가져오기 지원

### 사용 시나리오

신규 서비스에서 frontend, backend, 테스트 작업을 동시에 진행하거나, 기존 저장소의 이슈 분류와 반복 작업을 자동화할 때 적합합니다. 사람이 우선순위와 승인 권한을 유지하면서 에이전트별 결과와 의사결정 과정을 Git으로 검토하려는 팀에도 유용합니다.

### 기술 스택

주 언어는 TypeScript이며 `@bradygaster/squad-sdk`와 `@bradygaster/squad-cli`로 구성된 npm workspaces 모노레포입니다. GitHub Copilot CLI, GitHub CLI, esbuild, changesets를 활용하며 Node.js 22.5.0 이상과 npm 10.0.0 이상이 필요합니다. Microsoft Agent Framework 연동용 `.NET` 패키지 `Squad.Agents.AI`도 `0.1.0-preview`로 제공됩니다.

### 주목 이유

3,137개의 star를 확보했으며, 단순 역할극형 챗봇이 아니라 에이전트별 독립 문맥과 영속적 지식을 파일로 관리한다는 점이 차별점입니다. multi-agent 개발, GitHub Copilot 자동화, 인간 승인 중심의 거버넌스가 결합돼 최근 AI 코딩 도구의 협업·병렬 실행 흐름과 맞닿아 있습니다.

### 실용성 평가

MIT 라이선스이고 기본 preset으로 빠르게 도입할 수 있어 실험용 프로젝트에는 즉시 적용 가능합니다. 다만 현재 Alpha 단계이며 API와 CLI가 릴리스 사이에 변경될 수 있고, SDK-first 모드와 `.NET` 패키지도 실험적입니다. `--yolo` 실행은 다수의 도구 호출을 자동 승인하므로 민감한 저장소에서는 권한과 변경 내용을 반드시 검토해야 합니다.

---

## 5. [hey-api/hey-api](https://github.com/hey-api/hey-api)

> 👨‍🚀 Turn API specifications into production-ready SDKs, validators, mocks, and more. 20+ plugins. Millions of weekly npm downloads. Used by Vercel, OpenCode, PayPal, AWS, Autodesk, and many more.

- **Stars**: 5,322
- **Language**: TypeScript
- **Topics**: api-client, code-generation, codegen, developer-tools, openapi, python, sdk, sdk-generator, swagger, typescript
- **License**: MIT

### 한줄 요약
Hey API는 OpenAPI 명세를 TypeScript·Python용 SDK, 검증 스키마, Query Hook 등 실제 서비스에 바로 적용할 수 있는 코드로 변환하는 MIT 라이선스 기반 코드 생성 생태계입니다.

### 주요 기능
- 모든 OpenAPI 명세를 입력받아 컴파일 가능한 SDK와 타입을 생성합니다.
- Fetch API, Axios, Angular, Next.js, Nuxt, HTTPX 등 다양한 HTTP client를 지원합니다.
- Zod schema, TanStack Query hook, Pydantic model을 포함한 20개 이상의 plugin을 제공합니다.
- plugin 기반 구성을 통해 생성 결과와 워크플로를 세밀하게 확장할 수 있습니다.
- `spec-types`에서 OpenAPI와 JSON Schema용 TypeScript 정의를 제공합니다.

### 사용 시나리오
백엔드의 OpenAPI 명세를 프론트엔드·모바일·Python 서비스에서 사용할 타입 안전한 SDK로 자동 변환할 때 유용합니다. API 변경 때마다 client, validator, model을 수작업으로 동기화하는 비용을 줄일 수 있으며, CI/CD에 연결해 명세 변경과 코드 생성을 일관되게 관리할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 여러 package를 관리하는 monorepo 구조입니다. 핵심 package는 TypeScript 생성을 담당하는 `openapi-ts`와 Python SDK·Pydantic model을 만드는 `openapi-python`입니다. Node.js 22 이상에서 실행되며, plugin 중심 아키텍처와 npm 배포 방식을 사용합니다.

### 주목 이유
GitHub Star 5,322개와 주간 수백만 회 규모의 npm 다운로드를 기록하고 있으며 Vercel, OpenCode, PayPal, AWS, Autodesk 등에서 활용됩니다. 타입 안전성 요구와 OpenAPI 기반 자동화가 확산되는 가운데, SDK뿐 아니라 validation과 데이터 조회 계층까지 한 번에 생성한다는 점이 경쟁력입니다.

### 실용성 평가
기업 사용 사례, 지속적인 CI, MIT License를 갖춰 실무 도입 가능성이 높습니다. 특히 TypeScript·Python 중심 조직이라면 즉시 효과를 기대할 수 있습니다. 다만 Node.js 22 이상이 필요하며, 복잡한 명세에서는 생성 결과와 plugin 호환성을 사전에 검증하고 자동 생성 코드를 직접 수정하지 않는 운영 원칙을 마련해야 합니다.

---
