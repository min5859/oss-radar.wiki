# Weekly OSS Radar - 2026-11-12

> Auto-generated on 2026-11-12 05:02 KST

---

## 1. [TheAlgorithms/Java](https://github.com/TheAlgorithms/Java)

> All Algorithms implemented in Java

- **Stars**: 66,955
- **Language**: Java
- **Topics**: algorithm, algorithm-challenges, algorithms, algorithms-datastructures, data-structures, hacktoberfest, java, search, sort, sorting-algorithms
- **License**: MIT

### 한줄 요약
TheAlgorithms/Java는 다양한 알고리즘과 자료구조를 교육 목적으로 Java로 구현해 모아 둔 MIT 라이선스 오픈소스 저장소입니다(Stars 66,955).

### 주요 기능
- 정렬, 탐색, 그래프, 동적 계획법, 수학 등 광범위한 알고리즘 구현을 제공합니다.
- 스택, 큐, 트리, 힙 같은 자료구조 구현을 포함합니다.
- GitHub Actions 빌드와 codecov 커버리지 배지를 통해 CI와 테스트 품질을 관리합니다.
- `DIRECTORY.md`에 전체 알고리즘 목록을 정리해 탐색하기 쉽습니다.
- Gitpod 원클릭 환경과 Discord 커뮤니티로 실행과 기여의 진입 장벽을 낮췄습니다.

### 사용 시나리오
- 코딩 테스트나 기술 면접을 준비하며 알고리즘 구현 방식을 참고할 때 씁니다.
- 대학 강의나 스터디에서 알고리즘 원리를 코드로 확인할 때 씁니다.
- Hacktoberfest 등에서 오픈소스 첫 기여를 연습할 때 씁니다.
- 특정 알고리즘을 직접 구현하기 전에 참고 코드로 활용할 때 씁니다.

### 기술 스택
- 언어는 Java이고, 빌드와 테스트 자동화는 GitHub Actions 워크플로우를 사용합니다.
- 코드 커버리지는 codecov로 측정합니다.
- 알고리즘별로 독립된 클래스를 두는 구조이며, 외부 의존성을 최소화한 학습 중심 설계입니다.
- 토픽은 algorithm, data-structures, sorting-algorithms, hacktoberfest 등입니다.

### 주목 이유
Hacktoberfest 시즌 이후에도 기여가 꾸준히 이어지고 있습니다. 코딩 테스트와 알고리즘 학습 수요가 계속되는 가운데, TheAlgorithms 조직의 다국어 프로젝트 중 대표 격으로 star 66,955개를 기록해 장기간 상위권을 유지합니다. Gitpod, Discord 같은 기여 환경도 잘 갖춰져 있습니다.

### 실용성 평가
- 학습과 참고용으로는 바로 쓸 수 있고 성숙도도 높습니다(MIT 라이선스, CI 및 커버리지 관리).
- README에 명시된 대로 교육 목적 구현이라 Java 표준 라이브러리보다 비효율적일 수 있습니다. 프로덕션에서는 표준 라이브러리나 검증된 라이브러리를 쓰는 편이 좋습니다.
- 라이브러리 형태의 배포나 안정적인 API를 제공하지 않으므로, 필요한 코드를 참고하거나 복사해 쓰는 방식이 적합합니다.

---

## 2. [Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)

> Gentle Shell is a Pi-native workspace for AI-assisted development, bringing parallel coding agents, live tasks, Git diffs, persistent memory, and permission controls into one terminal interface. Powered by Gentle AI and Organic Driven Development (ODD).

- **Stars**: 2,264
- **Language**: TypeScript
- **Topics**: agent-harness, agent-skills, ai-agents, ai-coding, ai-coding-agent, code-review, coding-agents, developer-tools, gentle-ai, gentle-shell-package, llm, mcp, openspec, pi, pi-coding-agent, rdd, sdd, spec-driven-development, subagents, tdd
- **License**: MIT

### 한줄 요약
Gentle Shell은 Pi 코딩 에이전트 위에서 동작하는 TypeScript 기반 터미널 워크스페이스입니다. 병렬 서브에이전트, 실시간 Git diff, 권한 제어를 하나의 인터페이스로 묶고, ODD(Organic Driven Development) 워크플로를 제공합니다. MIT 라이선스이며 star는 2,264개입니다.

### 주요 기능
- **Gentle Agents**: 서브에이전트를 별도 프로세스로 실행합니다. 모델, 토큰, 비용, 경과 시간을 라이브 카드로 보여 주고, `alt+a`로 전체 뷰를 엽니다.
- **Gentle Changes**: 세션과 서브에이전트 worktree의 미커밋 변경을 한곳에 모아 보여 줍니다. `alt+g`로 diff 뷰어를 엽니다.
- **권한 모드**: Normal, Auto, YOLO를 제공합니다. YOLO에서도 파괴적 작업은 확인을 요구합니다.
- **프로필·모델 라우팅**: 역할별 모델을 지정하고, 사용량 한도나 인증 오류가 나면 fallback 모델로 전환합니다.
- **기타**: 명령 팔레트(`alt+k`), 사용량 모니터링, 오디오 알림, 로컬 음성 입력, 디자인 생성 기능이 있습니다.

### 사용 시나리오
- 여러 에이전트에 작업을 나눠 맡기고, 각자 남긴 변경을 한 화면에서 검토할 때 씁니다.
- 장시간 자율 작업을 돌리면서 파괴적 작업만 확인받고 싶을 때 씁니다.
- 세션이 중단돼도 기능 문서와 메모리로 작업을 이어 가고 싶을 때 씁니다.
- 고위험 변경(데이터 마이그레이션 등)을 독립 verifier로 검증할 때 씁니다.

### 기술 스택
- TypeScript, Node.js, pnpm 기반이며 Pi 패키지로 배포됩니다. 현재 npm 패키지명은 `gentle-pi`입니다.
- 오케스트레이터가 읽기 전용 explorer, 병렬 writer, 독립 verifier를 작업 이유에 따라 나눠 호출하는 구조입니다.
- Engram 메모리, MCP, OpenSpec, SDD/TDD와 연동됩니다. 자체 `nan` 모델 provider도 포함합니다.

### 주목 이유
AI 코딩 에이전트가 터미널 CLI에서 멀티 에이전트 오케스트레이션과 통제 중심 워크스페이스로 옮겨 가는 흐름에 맞는 프로젝트입니다. 벤치마크를 근거로 한 비례적 라우팅을 내세웁니다. 3줄 버그 수정은 335초에서 77초로, 비용은 $0.339에서 $0.105로 줄었다고 합니다. 단, 각 셀은 n=1입니다. Codex CLI와의 블라인드 비교에서는 매번 첫 라운드에 승인됐다고 합니다. 다만 큰 작업은 약 3배 느렸습니다(17.5~17.9분 vs 6.1분).

### 실용성 평가
- 설치 방법이 다양합니다. macOS, Windows, Linux용 더블클릭 인스톨러와 npm 설치를 지원합니다.
- 기능 범위가 넓고 문서가 풍부해서 성숙도는 높아 보입니다.
- 주의할 점이 있습니다. Pi에 종속되고, 제품명(gentle-shell)과 패키지명(gentle-pi)이 달라 혼란스러울 수 있습니다. 설정이 복잡하고 개념(ODD, RDD 등)이 많아 학습 비용이 큽니다. Auto 모드는 추가 추론 비용이 들고 샌드박스가 아닙니다. 벤치마크는 자체 측정이며 표본이 작습니다.

---

## 3. [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills)

> 1,310 professional Agent Skills for Claude, Claude Duet, ChatGPT, Gemini, Cursor & Codex: PRDs, postmortems, leases, medical bills, payroll checks, morning briefs. 21 skills built for always-on agents like Claude Duet. Plain markdown, MIT, in Anthropic's plugin directory. Free in-browser or npx pm-claude-skills add.

- **Stars**: 1,540
- **Language**: JavaScript
- **Topics**: agent-skills, ai-agents, ai-tools, anthropic, chatgpt, claude, claude-code, claude-duet, claude-skills, cursor, developer-tools, gemini, llm, mcp, mcp-server, proactive-agents, product-management, productivity, prompt-engineering, skills
- **License**: MIT

### 한줄 요약
**pm-claude-skills**는 PRD 작성, 사후 분석(postmortem), 임대차 계약서 해석 같은 전문 업무를 AI 어시스턴트가 시니어 수준으로 수행하도록 가르치는 plain-markdown `SKILL.md` 라이브러리입니다. MIT 라이선스이며 Claude, ChatGPT, Gemini, Cursor, Codex에서 쓸 수 있습니다.

### 주요 기능
- **대규모 스킬 라이브러리**: README 본문 기준 1,374개 스킬을 제공합니다. 레포 설명에는 1,310개로 적혀 있어 수치가 서로 다릅니다. 각 스킬에는 프레임워크, 출력 템플릿, 품질 체크, 안티패턴이 들어 있습니다.
- **간편 설치**: `npx pm-claude-skills add` 한 줄로 설치합니다. Claude Code 플러그인, MCP 서버, 호스팅 브로커, REST API도 지원합니다.
- **167개 번들**: 기획·데이터·GTM·CS·의사결정·계약서 해석·구직 등 직무별로 묶여 있습니다.
- **Duet 대응 스킬 21개**: Claude Duet 같은 상시 구동 에이전트용입니다. 브리프를 짧고 출처 있게 쓰고, 발송·결제·삭제 전에는 반드시 승인을 요청합니다.
- **다국어 지원**: 번역본이 11개 언어, 201개이며 한국어 README도 있습니다.

### 사용 시나리오
- 고객 인터뷰 노트를 넣으면 PRD, 리스크 레지스터, 이해관계자 업데이트를 한 번에 받을 수 있습니다.
- 임대차 계약서, 의료비 청구서, 급여 점검 등 일반인의 문서 해석에도 쓸 수 있습니다.
- 팀 단위로 직무별 스타터 템플릿을 도입하거나, 소규모 사업자가 Stripe·Xero 등을 아침마다 감시하게 할 수 있습니다.

### 기술 스택
- 언어는 JavaScript(Node.js CLI)이며, 스킬 자체는 의존성 없는 markdown 파일입니다.
- MCP 서버(로컬 및 Cloudflare Workers 호스팅 브로커), REST API, Python 패키지(`pm-skills`)를 제공합니다.
- CI에서 SkillCheck(L3 게이트), 보안 감사, 중복 검사, 프롬프트 인젝션 스위트(적대적 문서 15개)를 실행합니다.

### 주목 이유
- Stars는 **1,540**입니다. 최신 릴리스는 v84.0.0입니다.
- Anthropic 공식 플러그인 디렉터리에 등록되어 있습니다.
- 상시 구동 proactive agent(Claude Duet, OpenAI Dots) 흐름에 맞춰 Duet 전용 스킬과 인젝션 드릴, 가짜 앱 샌드박스를 내놓았습니다.
- 에이전트 스킬 생태계가 커지는 시점에 지역별 팩과 다국어 지원으로 범위를 넓히고 있습니다.

### 실용성 평가
- 설치와 제거가 텍스트 파일 복사·삭제 수준이라 부담이 적습니다. 텔레메트리는 기본적으로 꺼져 있습니다.
- 다만 고위험으로 분류된 183개 스킬 중 전문가 검토를 받은 것은 **0개**입니다. 법률·의료·금융 문서는 참고용으로만 쓰세요.
- 평가 점수가 있는 스킬은 399개(평균 4.6/5)뿐이고, 나머지는 검증되지 않았습니다.
- Duet 스킬은 Duet에서 실제 테스트된 적이 없다고 스스로 밝히고 있습니다.
- README에 `Chat: TODO`가 남아 있고 스킬 수 표기가 일관되지 않는 등 문서 정리가 덜 되어 있습니다.

---

## 4. [jhlee0409/claude-code-history-viewer](https://github.com/jhlee0409/claude-code-history-viewer)

> Desktop app and web server to browse, search and analyze your AI coding assistant history — Claude Code, Codex CLI, GitHub Copilot, Gemini CLI, Cursor, OpenCode and more. 100% offline.

- **Stars**: 2,312
- **Language**: TypeScript
- **Topics**: ai-coding-assistant, chat-history, claude, claude-code, codex, conversation-history, copilot-cli, cursor, desktop-app, developer-tools, gemini-cli, github-copilot, offline-first, opencode, react, rust, session-viewer, tauri
- **License**: MIT

### 한줄 요약
Claude Code, Codex CLI, Gemini CLI, Cursor 등 31개 AI 코딩 어시스턴트의 대화 기록을 하나의 데스크톱 앱 또는 헤드리스 웹 서버에서 탐색·검색·분석하는 100% 오프라인 히스토리 뷰어입니다.

### 주요 기능
- **멀티 프로바이더 통합**: Claude Code, GitHub Copilot, Gemini CLI, Codex CLI, Cursor, Cline, Aider, OpenCode 등 31종의 세션을 한 화면에서 필터링하고 비교합니다.
- **글로벌 검색**: 모든 프로바이더의 대화를 한 번에 검색하며, 결과에 소속 대화 정보가 함께 표시됩니다.
- **분석 대시보드**: 토큰 통계(과금 기준/대화 기준), 비용 내역, 프로바이더 분포, Skill·Subagent 사용량을 보여줍니다.
- **Session Board / Recent Edits**: 여러 세션을 시각적으로 분석하고, 파일 수정 이력을 확인해 복원할 수 있습니다.
- **Server Mode(WebUI)**: `cchv-server --serve`로 브라우저에서 접근하며(기본 포트 3727), SSE 실시간 갱신과 토큰·계정 인증을 지원합니다.

### 사용 시나리오
여러 AI 코딩 도구를 병행하는 개발자가 과거 프롬프트나 해법을 찾거나, 도구별 토큰 사용량과 비용을 비교할 때 유용합니다. VPS나 Docker에 서버를 띄워 원격에서 조회할 수도 있습니다. `--export` 플래그로 SSH/CI 환경에서 HTML·JSON 리포트를 만들 수 있고, 세션 resume 명령을 복사해 작업을 이어갈 수도 있습니다.

### 기술 스택
- 백엔드: Rust + Tauri v2
- 프론트엔드: React 19, TypeScript, Tailwind CSS, Zustand, Vite
- i18next 기반 5개 언어 지원
- JSONL, SQLite, Zstd 압축 JSON 등 다양한 로컬 저장 포맷을 프로바이더별 파서로 읽습니다.
- 서버 바이너리에 프론트엔드가 내장되어 단일 파일로 배포됩니다.
- 라이선스는 MIT입니다.

### 주목 이유
AI 코딩 도구가 난립하면서 도구별로 흩어진 대화 기록을 통합 관리하려는 수요가 커졌습니다. Star는 2,312개이고 최신 v1.32.0까지 릴리스가 빠르게 이어지고 있습니다. 최근에는 Z Code, Grok CLI, Kilo Code 등 신규 도구 지원을 즉시 추가했고, 프롬프트 간 이동과 미니맵 같은 UX도 개선했습니다. 텔레메트리가 없는 로컬 우선 방식도 장점입니다.

### 실용성 평가
macOS(.dmg, Homebrew), Windows, Linux(AppImage) 설치 파일이 제공되어 바로 쓸 수 있고, 릴리스 주기와 CI(Rust 테스트)로 보아 성숙도도 높은 편입니다. 다만 서버 모드는 로컬 파일을 네트워크에 노출하므로 인증을 켜 두고 `127.0.0.1` 바인딩을 권장합니다. v1.30.0 이전 버전에는 보안 권고(GHSA)가 있어 업그레이드가 필요합니다. 일부 프로바이더(Trae 등)는 리버스 엔지니어링 기반의 실험적 지원이며, 공식 Docker 예시는 Claude·Codex·OpenCode만 마운트합니다.

---

## 5. [mozilla-ai/any-llm](https://github.com/mozilla-ai/any-llm)

> Communicate with an LLM provider using a single interface

- **Stars**: 2,251
- **Language**: Python
- **Topics**: ai, anthropic, developer-tools, inference, llm, openai, python, text-completion
- **License**: Apache-2.0

### 한줄 요약
`any-llm`은 Mozilla AI가 만든 Python SDK로, 함수 하나(`completion`)로 OpenAI, Anthropic, Mistral, Ollama 등 여러 LLM 제공자를 같은 방식으로 호출하게 해 줍니다.

### 주요 기능
- **통합 인터페이스**: `provider`와 `model` 문자열만 바꾸면 제공자를 전환할 수 있습니다. `mistral:mistral-small-latest` 같은 결합 표기도 지원합니다.
- **공식 SDK 활용**: 제공자 API를 자체 구현하지 않고 각 사의 공식 SDK를 사용해 호환성을 높였습니다.
- **두 가지 사용 방식**: 스크립트용 직접 함수 호출과, 클라이언트를 재사용(connection pooling)하는 `AnyLLM` 클래스를 제공합니다.
- **폭넓은 기능 지원**: streaming, tools, Responses API(`responses`/`aresponses`), `list_models`를 지원합니다.
- **완전한 타입 힌트**: IDE 지원이 좋고 에러 메시지가 명확합니다.

### 사용 시나리오
- 여러 LLM을 비교하거나 벤더 종속성을 줄이고 싶은 서비스 개발
- LiteLLM에서 마이그레이션. import와 모델 문자열(`openai/gpt-4o` → `openai:gpt-4o`)만 바꾸면 되고, API 키와 환경변수는 그대로 씁니다.
- 로컬 Ollama와 클라우드 모델을 오가는 프로토타이핑
- 예산 관리, API 키 관리, 멀티테넌트가 필요하면 별도 게이트웨이 프로젝트 `mozilla-ai/otari`를 함께 사용할 수 있습니다.

### 기술 스택
- Python 3.11+, 라이선스 Apache-2.0
- PyPI 패키지명은 `any-llm-sdk`입니다. `[openai]`, `[mistral,ollama]`, `[all]` 같은 extras로 필요한 제공자만 설치합니다.
- 프록시 서버 없이 라이브러리로 동작하는 framework-agnostic 설계이며, Mozilla의 `any-agent`에서 실제로 사용됩니다.
- CI로 lint, unit test, integration test를 운영합니다.

### 주목 이유
LLM 제공자별 API 차이가 커지면서 경량 추상화 계층의 수요가 늘고 있습니다. LiteLLM은 제공자 인터페이스를 직접 재구현하고, AISuite는 유지보수가 활발하지 않다는 한계가 있습니다. `any-llm`은 그 대안으로 공식 SDK 기반과 프록시 불필요를 내세우며 현재 **2,251 stars**를 기록하고 있습니다. Mozilla 브랜드의 신뢰도와 간단한 LiteLLM 마이그레이션 경로도 관심을 끄는 요인입니다.

### 실용성 평가
- **즉시 사용 가능**: `pip install` 후 환경변수만 설정하면 바로 쓸 수 있고, 문서와 쿡북도 갖춰져 있습니다.
- **성숙도**: 테스트 CI와 내부 프로덕션 사용 사례가 있어 비교적 안정적으로 보입니다. 다만 LiteLLM에 비해 생태계와 지원 제공자 수는 확인이 필요합니다.
- **주의점**: 프로덕션에서는 `AnyLLM` 클래스를 쓰는 편이 효율적입니다. 예산이나 키 관리 같은 게이트웨이 기능은 SDK에 없고 별도 프로젝트가 필요합니다. 제공자별 extras를 설치해야 하며, 모델 ID는 제공자 문서에서 따로 확인해야 합니다.

---
