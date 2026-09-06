# Weekly OSS Radar - 2026-09-07

> Auto-generated on 2026-09-07 05:02 KST

---

## 1. [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)

> Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.

- **Stars**: 47,422
- **Language**: JavaScript
- **Topics**: claude, codex, marketing
- **License**: MIT

### 한줄 요약
`marketingskills`는 Claude Code, OpenAI Codex, Cursor 등 AI 에이전트에 CRO·SEO·카피라이팅·분석·성장 전략 업무를 수행하는 전문 워크플로를 추가하는 MIT 라이선스 기반 스킬 모음입니다.

### 주요 기능
- `product-marketing`을 공통 맥락으로 삼아 제품·고객·포지셔닝을 일관되게 반영합니다.
- CRO, 광고, 이메일, SEO, 가격 전략, 고객 조사 등 40개 이상의 마케팅 스킬을 제공합니다.
- 스킬끼리 상호 참조해 `copywriting → cro → ab-testing`처럼 연속적인 업무 흐름을 구성합니다.
- `npx skills`, Claude Code Plugin, Git submodule, SkillKit 등 다양한 설치 방식을 지원합니다.
- Claude Code, OpenAI Codex, Cursor, Windsurf 및 Agent Skills spec 호환 에이전트에서 사용할 수 있습니다.

### 사용 시나리오
기술 마케터나 초기 창업자가 랜딩 페이지 전환율을 개선하고, 홈페이지 문구를 작성하며, GA4 이벤트를 설계하거나 SEO 진단·광고 소재 생성·제품 출시 계획을 자동화할 때 적합합니다. 필요한 스킬만 설치할 수 있어 기존 개발 프로젝트에 마케팅 전문 지식을 단계적으로 도입하기에도 좋습니다.

### 기술 스택
주요 표기 언어는 JavaScript이며, 실제 핵심 자산은 에이전트가 읽는 Markdown 기반 `SKILL.md`와 공유 컨텍스트 구조입니다. Node.js 기반 `npx skills` 설치 도구와 Claude Code Plugin 체계를 지원하며, 스킬 간 의존 관계를 활용하는 모듈형 아키텍처를 채택했습니다. 라이선스는 MIT입니다.

### 주목 이유
현재 **47,422 stars**를 확보한 대형 프로젝트로, 코딩 에이전트의 활용 범위가 개발을 넘어 마케팅 실행으로 확장되는 흐름을 대표합니다. 특히 v2.0에서 17개 스킬의 명칭을 정리하고 `page-cro`와 `form-cro`를 `cro`로 통합해 구조와 탐색성을 개선한 점도 관심 요인입니다.

### 실용성 평가
Markdown 스킬 중심이라 설치 후 즉시 활용하기 쉽고 지원 업무 범위도 넓어 실용성이 높습니다. 다만 결과 품질은 제품 맥락과 입력 데이터의 정확성에 좌우되며, 산출물은 전문가 검토가 필요합니다. v1.x 사용자는 중복된 이전 명칭 폴더를 직접 정리해야 하고, Verified Partner 연동은 핵심 스킬과 분리되어 있지만 상업적 이해관계를 확인한 뒤 선택하는 것이 좋습니다.

---

## 2. [llvm/llvm-project](https://github.com/llvm/llvm-project)

> The LLVM Project is a collection of modular and reusable compiler and toolchain technologies.

- **Stars**: 40,180
- **Language**: LLVM
- **License**: NOASSERTION

### 한줄 요약
LLVM은 고성능 컴파일러, 최적화기, 링커, 표준 라이브러리와 런타임 환경을 구축할 수 있는 모듈형·재사용형 컴파일러 인프라 프로젝트입니다.

### 주요 기능
- LLVM IR(중간 표현)을 처리해 bitcode와 object file로 변환합니다.
- assembler, disassembler, bitcode analyzer, optimizer를 제공합니다.
- Clang을 통해 C, C++, Objective-C, Objective-C++ 컴파일을 지원합니다.
- libc++ C++ 표준 라이브러리와 LLD linker를 함께 개발합니다.
- 새로운 언어 프런트엔드와 아키텍처별 백엔드를 구축할 기반을 제공합니다.

### 사용 시나리오
컴파일러나 정적 분석 도구를 개발하거나, 특정 CPU·가속기용 코드 생성 및 최적화 파이프라인을 구현할 때 활용할 수 있습니다. C/C++ 프로젝트의 빌드 도구 체인을 구성하고, LLVM IR 수준에서 프로그램을 분석·변환하거나, 자체 프로그래밍 언어의 실행 환경을 개발하는 경우에도 적합합니다.

### 기술 스택
GitHub 표시 기준 주 언어는 LLVM이며, 핵심 구조는 Clang frontend, LLVM IR 기반 optimizer와 backend, LLD linker, libc++로 구성됩니다. 여러 도구와 라이브러리를 단일 저장소에서 관리하는 대규모 monorepo 형태이며, 소스 빌드와 기여 절차는 별도 공식 문서로 제공합니다. OpenSSF Scorecard와 Best Practices 배지를 적용하고 libc++ 적합성 테스트를 자동화하고 있습니다.

### 주목 이유
현재 약 **40,180 stars**를 확보한 대표적인 컴파일러 생태계로, 다양한 언어와 플랫폼의 기반 기술로 사용된다는 점에서 지속적으로 주목받습니다. AI 가속기, 이기종 컴퓨팅, 새로운 언어 및 하드웨어 최적화 수요가 커지면서 재사용 가능한 compiler infrastructure의 중요성도 함께 높아지고 있습니다. 다만 제공 정보만으로 이번 주의 구체적인 star 증가량이나 특정 화제의 원인까지 확인하기는 어렵습니다.

### 실용성 평가
산업 현장에서 이미 폭넓게 활용되는 성숙한 프로젝트로 즉시 도입할 수 있지만, 전체 소스 빌드는 규모가 크고 컴파일러 내부 구조에 대한 높은 이해가 필요합니다. 필요한 component만 선택하고 공식 Getting Started 문서를 따르는 것이 좋습니다. 제공된 메타데이터의 라이선스는 **NOASSERTION**이므로, 실제 배포 전 각 component의 라이선스와 예외 조항을 반드시 별도로 확인해야 합니다.

---

## 3. [openai/skills](https://github.com/openai/skills)

> Skills Catalog for Codex

- **Stars**: 25,565
- **Language**: Python

### 한줄 요약

`openai/skills`는 Codex가 반복 작업에 활용할 지침·스크립트·리소스를 배포하던 Agent Skills 카탈로그이며, 현재는 `openai/plugins`로 대체된 저장소입니다.

### 주요 기능

- 특정 작업 수행법을 폴더 단위의 재사용 가능한 Skill로 패키징
- `.system`, `.curated`, `.experimental`로 Skill의 배포 단계 구분
- `$skill-installer`를 통한 이름 또는 GitHub URL 기반 설치 지원
- 지침뿐 아니라 실행 스크립트와 참고 자료를 함께 제공
- Agent Skills 개방형 표준에 기반한 이식성과 재사용성 지향

### 사용 시나리오

개인이나 팀이 코드 리뷰, 계획 수립, 문서 처리 같은 반복 업무를 표준화하여 Codex에 적용할 때 참고할 수 있습니다. 과거 Skill의 구조와 설치 방식을 조사하거나 기존 환경을 유지보수하는 용도에도 유용합니다. 다만 신규 Skill을 추가하려면 이 저장소보다 `openai/plugins`와 공식 `Build plugins` 가이드를 사용해야 합니다.

### 기술 스택

주 언어는 Python이며, 각 Skill은 지침 파일과 선택적인 스크립트·리소스로 구성됩니다. Codex가 폴더를 탐색해 필요한 기능을 불러오는 플러그인형 구조이고, curated 및 experimental Skill 설치는 `$skill-installer`가 담당합니다. 라이선스는 저장소 전체에 단일하게 명시되지 않고 각 Skill 디렉터리의 `LICENSE.txt`에서 개별 확인해야 합니다.

### 주목 이유

Star 25,565개를 확보해 Agent Skill 생태계에 대한 높은 관심을 보여 줍니다. 특히 Codex의 확장 방식이 독립 Skill 저장소에서 통합 Plugin 체계로 전환되는 시점이라는 점에서, 기존 설계 사례와 생태계 변화 방향을 파악할 자료로 주목할 만합니다. 다만 제공 정보만으로 이번 주의 정확한 Star 증가량은 확인할 수 없습니다.

### 실용성 평가

예제와 과거 Skill을 살펴보는 참고 자료로는 즉시 활용할 수 있지만, README가 명시하듯 저장소는 deprecated 상태입니다. 신규 도입이나 장기 운영에는 적합하지 않으며 `openai/plugins`로 이전하는 편이 안전합니다. 설치 후 Codex 재시작이 필요하고, experimental Skill은 안정성과 호환성을 별도로 검증해야 합니다.

---

## 4. [Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)

> Gentle-AI configures the AI coding agents you already use: Claude Code, Cursor, OpenCode, Codex, Pi, and more. Choose persistent memory, Spec-Driven Development, curated skills, MCP servers, personas, and optional bounded review. Open source, no agent lock-in.

- **Stars**: 6,312
- **Language**: Go
- **Topics**: agent-skills, ai-agents, ai-coding, claude-code, code-review, codex, coding-agents, copilot, cursor, developer-tools, golang, llm, mcp, opencode, persistent-memory, spec-driven-development
- **License**: MIT

### 한줄 요약

Gentle-AI는 Claude Code, Cursor, Codex 등 기존 AI 코딩 에이전트에 영구 메모리, 개발 워크플로, 도구와 검증 체계를 통합하는 오픈소스 환경 구성 도구입니다.

### 주요 기능

- Engram을 통해 세션이 바뀌어도 설계 결정, 오류 수정, 프로젝트 맥락을 유지합니다.
- Claude Code, OpenCode, Cursor, Codex, Gemini CLI 등 다양한 에이전트의 네이티브 설정을 지원합니다.
- 선택형 Spec-Driven Development(SDD)로 탐색·명세·설계·구현·검증 과정을 구조화합니다.
- Receipt-Driven Development(RDD)로 변경 내용을 고정하고 Risk·Resilience·Readability·Reliability 관점의 검토 근거를 남깁니다.
- Context7 MCP, Skills, Persona, 권한 보호 규칙, 모델 라우팅을 프리셋 또는 개별 구성으로 설치합니다.

### 사용 시나리오

AI 에이전트가 매 세션 프로젝트 규칙을 다시 학습하는 문제를 줄이거나, 팀원마다 다른 도구를 사용하면서도 공통 개발 방식을 적용할 때 적합합니다. 복잡한 기능은 SDD로 계획하고, 중요한 변경은 선택형 RDD로 검증할 수 있습니다. 단, AI 에이전트 자체를 설치하는 제품은 아닙니다.

### 기술 스택

핵심 CLI는 Go로 구현됐으며 안정 버전은 `v2.6.0`, 요구 버전은 Go `1.25.10+`입니다. 설치 과정에는 Node.js `18+`, npm, Git `2.38+`가 필요합니다. macOS·Linux·Windows를 지원하고, TUI와 전역·워크스페이스 설정 파일을 중심으로 각 에이전트에 Skills, MCP, Persona 등을 배포합니다. 라이선스는 MIT입니다.

### 주목 이유

현재 Star `6,312개`를 확보했으며, 특정 에이전트에 종속되지 않고 여러 AI 코딩 도구를 하나의 운영 방식으로 묶는다는 점이 강점입니다. 단순 프롬프트 모음에서 벗어나 영구 메모리, 에이전트 위임, 명세 기반 개발, 증거 기반 검토까지 다루어 최근의 AI 개발환경 표준화 수요와 맞닿아 있습니다.

### 실용성 평가

바이너리 설치 후 `gentle-ai`와 `gentle-ai doctor`로 바로 구성·진단할 수 있어 실사용 진입 장벽은 낮습니다. 백업, 복원, 서명 검증, CI 기반 다중 플랫폼 지원도 갖춰 성숙도가 높은 편입니다. 다만 기존 에이전트와 필수 런타임은 별도로 설치해야 하며, 업그레이드 뒤에는 반드시 `gentle-ai sync`를 실행해야 합니다. RDD는 기본 비활성화이므로 필요한 팀만 비용과 절차를 검토해 활성화하는 것이 좋습니다.

---

## 5. [Stremio/stremio-web](https://github.com/Stremio/stremio-web)

> Stremio - Freedom to Stream

- **Stars**: 13,425
- **Language**: JavaScript
- **Topics**: hacktoberfest, stremio
- **License**: GPL-2.0

### 한줄 요약
Stremio Web은 애드온 기반 콘텐츠 탐색부터 재생·자막·기기 동기화까지 브라우저에서 제공하는 Stremio의 공식 오픈소스 미디어 센터 UI입니다.

### 주요 기능
- 애드온 카탈로그를 통해 영화·시리즈·채널을 통합 탐색
- 계정 기반 라이브러리 및 ‘Continue Watching’ 상태의 기기 간 동기화
- Chromecast 전송과 키보드 중심의 영상 재생 제어
- 애드온·로컬 자막 지원 및 자막 스타일 사용자화
- 50개 이상 언어와 독립 실행 가능한 PWA 설치 지원

### 사용 시나리오
별도 데스크톱 앱 없이 웹 브라우저에서 여러 미디어 카탈로그를 한곳에 모아 탐색하고 시청할 때 적합합니다. 여러 기기를 오가며 감상 기록을 유지하거나 Chromecast로 TV에 영상을 전송할 수 있습니다. 개발자는 `stremio-addon-sdk`로 만든 애드온을 실제 UI에서 시험하거나 Stremio 생태계에 기여하는 용도로 활용할 수 있습니다.

### 기술 스택
UI는 JavaScript 기반 React 애플리케이션입니다. 핵심 상태 계산과 애드온 프로토콜·동기화는 Rust로 작성된 `stremio-core`를 WebAssembly로 컴파일해 Web Worker에서 실행하며, 재생 계층은 `stremio-video`가 환경별 플레이어 구현을 선택합니다. 개발 환경은 Node.js 22 이상과 pnpm 11 이상이 필요하고, 개발 서버는 기본적으로 `localhost:8080`에서 동작합니다. Docker 빌드도 지원합니다.

### 주목 이유
13,425개의 GitHub Star를 확보한 대형 미디어 프로젝트로, 웹 UI와 Rust/WASM 코어를 분리한 실용적인 아키텍처가 돋보입니다. PWA, Chromecast, 50개 이상 언어, 확장 가능한 애드온 생태계는 브라우저 기반 미디어 소비와 크로스 디바이스 경험이라는 흐름에 잘 맞습니다. `Hacktoberfest` 토픽과 `good first issue`도 신규 기여자의 접근성을 높입니다.

### 실용성 평가
공식 웹 앱이 운영 중이고 빌드·테스트·린트·Docker 절차가 제공되어 즉시 사용하거나 로컬 개발을 시작하기 좋습니다. 2017~2026년 동안 이어진 프로젝트라는 점에서도 성숙도가 높습니다. 다만 콘텐츠 가용성과 재생 품질은 애드온 및 실행 환경에 따라 달라질 수 있으며, 도입·배포 전 애드온의 신뢰성, 콘텐츠 이용 권한, GPL-2.0 라이선스 의무를 확인해야 합니다.

---
