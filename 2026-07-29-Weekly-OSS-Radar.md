# Weekly OSS Radar - 2026-07-29

> Auto-generated on 2026-07-29 05:02 KST

---

## 1. [pascalorg/editor](https://github.com/pascalorg/editor)

> Create and share 3D architectural projects.

- **Stars**: 18,556
- **Language**: TypeScript
- **License**: MIT

### 한줄 요약
Pascal Editor는 React Three Fiber와 WebGPU 기반으로 3D 건축 프로젝트를 만들고 공유할 수 있는 오픈소스 3D building editor입니다.

### 주요 기능
- Site → Building → Level → Wall/Slab/Zone/Item 구조의 건축 장면 모델링 지원
- Wall, Slab, Ceiling, Roof, Item 등 노드별 geometry system 제공
- Zustand 기반 scene store, IndexedDB persist, Zundo undo/redo 50단계 지원
- `@pascal-app/core`, `viewer`, `editor`, `nodes` 패키지로 분리된 확장형 구조
- Plugin manifest를 통해 커스텀 node, renderer, placement tool, panel 추가 가능

### 사용 시나리오
웹 기반 건축 에디터, 공간 배치 도구, 실내 구성 프로토타입, 3D 뷰어가 필요한 SaaS 제품에 활용할 수 있습니다. 예를 들어 사용자가 브라우저에서 벽을 그리고, 층을 전환하며, 문·창문·가구 같은 item을 배치하는 인터랙티브 설계 도구를 만들 때 기반 런타임으로 적합합니다.

### 기술 스택
주 언어는 TypeScript이며 Stars는 18,556개, 라이선스는 MIT입니다. React 19, Next.js 16, Three.js WebGPU renderer, React Three Fiber, Drei, Zustand, Zod, Zundo, three-bvh-csg를 사용합니다. 저장소는 Turborepo monorepo이며 `apps/editor`와 `packages/core`, `viewer`, `editor`, `nodes`, `ui`로 구성됩니다. 패키지 설치는 `@pascal-app/core`, `@pascal-app/viewer`, `@pascal-app/editor`, `@pascal-app/nodes` 조합으로 이뤄집니다.

### 주목 이유
브라우저 3D 편집기가 WebGPU, React 19, Next.js 16 같은 최신 프론트엔드 스택과 결합되는 흐름에 잘 맞습니다. 단순 3D viewer가 아니라 dirty node 기반 geometry 갱신, scene registry, spatial grid manager, plugin architecture까지 갖춘 점이 눈에 띕니다. Trendshift 배지도 포함되어 있어 최근 GitHub 관심 증가가 있었던 프로젝트로 보입니다.

### 실용성 평가
즉시 개발 환경을 실행할 수 있도록 `bun install`, `bun dev`, `localhost:3002` 흐름이 문서화되어 있고, 런타임 패키지도 npm 배포 형태로 제공됩니다. 다만 README 기준으로 내부 구조가 빠르게 진화 중인 편이며, WebGPU와 Next.js 16 의존성이 있어 브라우저 호환성, 빌드 환경, API 안정성은 검증이 필요합니다. 3D 건축 편집기를 직접 구현하려는 팀에는 출발점으로 실용성이 높습니다.

---

## 2. [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)

> A skill for your coding agent to stop it from burying the answer. ADHD-friendly output.

- **Stars**: 12,588
- **Language**: Python
- **Topics**: adhd, claude-, claude-code-plugin, claude-skills, developer-tools, productivity
- **License**: MIT

### 한줄 요약
`ayghri/i-have-adhd`는 Claude Code와 Codex 같은 코딩 에이전트의 답변을 더 짧고 행동 중심적으로 바꿔주는 ADHD-friendly 출력 스타일 skill/plugin입니다.

### 주요 기능
- 답변 첫머리에 바로 다음 행동을 제시
- 여러 단계 작업은 번호 목록으로 정리
- 불필요한 서론, 장황한 설명, “Hope this helps!” 같은 마무리 문구 제거
- 매 턴 현재 상태와 구체적인 다음 단계를 명확히 표시
- Claude Code, Codex 등 코딩 에이전트에 plugin/skill 형태로 설치 가능

### 사용 시나리오
개발자가 AI 코딩 도구를 사용할 때 긴 설명 속에서 핵심 지시사항을 찾느라 시간을 쓰는 경우에 유용합니다. 예를 들어 버그 수정, 테스트 실패 분석, 리팩터링 지시처럼 “무엇을 먼저 해야 하는지”가 중요한 작업에서 답변을 `npm test` 실행, 특정 파일 수정, 실패 로그 공유처럼 즉시 실행 가능한 형태로 압축해 줍니다.

### 기술 스택
주 언어는 Python으로 표시되어 있으며, Claude Code plugin, Claude Skills, Codex plugin 생태계를 대상으로 합니다. 설치는 Claude Code 기준 `claude plugin marketplace add ayghri/i-have-adhd`, Codex 기준 `codex plugin marketplace add ayghri/i-have-adhd --ref main` 명령으로 진행합니다. 핵심 동작은 `skills/i-have-adhd/SKILL.md`에 정의된 10개 규칙 기반 출력 스타일 적용입니다.

### 주목 이유
이 레포지토리는 Stars 12,588개를 기록하고 있으며, `developer-tools`, `productivity`, `claude-code-plugin`, `claude-skills` 토픽을 포함합니다. AI 코딩 에이전트 사용이 늘어나면서 “정답은 있는데 너무 늦게 나온다”는 불편이 커졌고, 이 프로젝트는 그 문제를 아주 구체적인 UX 규칙으로 해결합니다.

### 실용성 평가
MIT 라이선스라 부담 없이 사용할 수 있고, 로컬 클론 없이 plugin marketplace로 설치할 수 있어 도입 장벽이 낮습니다. 규칙도 10개로 단순해 커스터마이징이 쉽습니다. 다만 기능 자체는 모델 성능을 높이는 도구라기보다 출력 형식을 강제하는 skill이므로, 복잡한 설계 검토나 깊은 배경 설명이 필요한 상황에서는 답변이 지나치게 압축될 수 있습니다.

---

## 3. [getagentseal/codeburn](https://github.com/getagentseal/codeburn)

> Free, local tool to track AI coding token usage and cost across 31 tools and agents (Claude Code, Cursor, Codex, Gemini and more), by model, project, and task. npx codeburn

- **Stars**: 8,996
- **Language**: TypeScript
- **Topics**: ai-coding, claude-code, cli, codex, cost-tracking, cursor-ide, developer-tools, menubar, observability, terminal-ui, token-usage, web-dashboard
- **License**: MIT

### 한줄 요약
CodeBurn은 Claude Code, Cursor, Codex, Gemini 등 AI 코딩 도구의 토큰 사용량과 비용을 로컬에서 추적·분석하는 TypeScript 기반 오픈소스 비용 관측 도구입니다.

### 주요 기능
- 36개 AI 도구와 agent의 세션 파일을 읽어 모델·프로젝트·작업별 토큰과 비용을 집계
- `npx codeburn`, `codeburn web`, macOS Menubar, Desktop 앱 등 4가지 UI 제공
- `optimize`로 반복 읽기, 비효율적 설정, unused MCP server, bloated `CLAUDE.md` 같은 낭비 패턴 탐지
- `compare`로 모델별 one-shot rate, retry rate, cost per edit 등 실사용 효율 비교
- `guard`로 Claude Code 세션 비용 soft cap `$5`, hard cap `$15` 같은 예산 제한 적용

### 사용 시나리오
AI 코딩 도구를 여러 개 쓰는 개발자가 “이번 달 비용이 왜 늘었는지”, “어떤 프로젝트와 모델이 비용을 태웠는지”, “대화·탐색·실제 코드 수정 중 어디에 토큰이 쓰였는지”를 확인할 때 유용합니다. 팀이나 개인이 Claude Code, Codex, Cursor를 병행하면서 비용 최적화와 모델 선택 기준을 세우는 데도 적합합니다.

### 기술 스택
주 언어는 TypeScript이며 npm 패키지로 `npx codeburn` 실행을 지원합니다. Node.js 22.13+가 필요하고, Cursor와 OpenCode 데이터 처리를 위해 `better-sqlite3`를 자동 설치합니다. 가격 정보는 LiteLLM에서 가져와 24시간 캐시하며, CLI/TUI, 로컬 web dashboard, MCP server, native macOS SwiftUI menubar 앱, GNOME extension까지 포함한 로컬 우선 아키텍처입니다.

### 주목 이유
현재 Stars 8,996개, MIT 라이선스의 개발자 도구로, AI coding 비용이 실제 예산 항목이 된 흐름과 맞물립니다. 특히 Claude Code, Cursor, Codex처럼 agent형 도구 사용이 늘면서 단순 총액 청구서가 아니라 task, model, project 단위의 관측 가능성이 중요해졌고, “아무것도 업로드하지 않고 로컬 세션 파일만 읽는다”는 점이 민감한 코드베이스 사용자에게 매력적입니다.

### 실용성 평가
즉시 사용성은 높습니다. 설치 없이 `npx codeburn`으로 시작할 수 있고, web dashboard는 `npx codeburn web`, macOS 메뉴바는 `codeburn menubar`로 접근 가능합니다. 다만 Node.js 22.13+와 지원 도구의 로컬 세션 데이터가 필요하며, 비용 계산은 LiteLLM 가격표와 각 provider의 로그 형식 정확도에 의존합니다. README 기준 desktop 최신 배포는 `0.9.19`로 보이며, 기능 범위가 넓은 만큼 먼저 `doctor`, `overview`, `optimize --dry-run` 중심으로 검증하는 것이 좋습니다.

---

## 4. [bradautomates/claude-video](https://github.com/bradautomates/claude-video)

> Give Claude the ability to watch any video. /watch downloads, extracts frames, transcribes, hands it all to Claude.

- **Stars**: 11,946
- **Language**: Python
- **License**: MIT

### 한줄 요약
`bradautomates/claude-video`는 Claude가 YouTube, TikTok, Loom, 로컬 동영상 등을 프레임과 자막 기반으로 “보고 듣게” 해주는 `/watch` Agent Skill입니다.

### 주요 기능
- `yt-dlp`로 YouTube, TikTok, X, Instagram, Loom 등 다양한 URL과 `.mp4`, `.mov`, `.mkv`, `.webm` 로컬 파일 처리
- `ffmpeg`로 장면 전환 또는 keyframe 기반 프레임 추출
- 원본 captions 우선 사용, 없으면 Groq `whisper-large-v3` 또는 OpenAI `whisper-1`로 음성 전사
- `transcript`, `efficient`, `balanced`, `token-burner` 4가지 detail mode 제공
- 중복 프레임 제거, 특정 시간 구간 `--start` / `--end`, 해상도 조절 등 토큰 비용 최적화

### 사용 시나리오
콘텐츠 제작자는 경쟁 영상의 훅, 구성, 메시지를 빠르게 분석할 수 있고, 개발자는 버그 재현 화면 녹화를 Claude에게 보여 문제 지점을 찾게 할 수 있습니다. 긴 강의나 제품 발표 영상을 요약하거나, 특정 시점의 화면 변화와 발화를 함께 확인하는 데도 유용합니다.

### 기술 스택
주 언어는 Python이며, 핵심 런타임은 `yt-dlp`, `ffmpeg`, 표준 라이브러리 기반 스크립트로 구성됩니다. 전사는 native captions를 먼저 사용하고, fallback으로 Groq 또는 OpenAI Whisper API를 호출합니다. Claude Code plugin, Codex/Cursor/Copilot/Gemini CLI용 Agent Skills, claude.ai용 `.skill` 번들을 모두 지원합니다.

### 주목 이유
Stars가 **11,946**개로 이미 높은 관심을 받고 있으며, Claude 같은 coding agent가 텍스트와 코드뿐 아니라 동영상 맥락까지 다루려는 흐름과 맞닿아 있습니다. 특히 화면 녹화, 제품 데모, 강의, 숏폼 콘텐츠 분석은 기존 LLM 워크플로에서 약한 지점이었고, 이를 `/watch` 명령 하나로 보완한다는 점이 강점입니다.

### 실용성 평가
즉시 사용 가능성이 높습니다. macOS에서는 첫 실행 시 `brew`로 `yt-dlp`와 `ffmpeg` 설치를 자동 처리하고, captions가 있는 공개 영상은 API 비용 없이 처리됩니다. 다만 긴 영상은 기본 `balanced` 모드에서 **100 frames cap** 때문에 시각 정보가 희박해질 수 있어, 10분 이상 영상은 특정 구간으로 재실행하거나 `token-burner`를 써야 합니다. Whisper fallback에는 `GROQ_API_KEY` 또는 `OPENAI_API_KEY`가 필요합니다.

---

## 5. [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill)

> Turn any technical book PDF into a Claude Code skill — ready to study, reference, and use while you work.

- **Stars**: 11,145
- **Language**: Python
- **License**: MIT

### 한줄 요약
book-to-skill은 기술 서적 PDF나 문서 묶음을 Claude Code, GitHub Copilot CLI, Amp에서 바로 불러 쓸 수 있는 Agent Skill로 변환하는 Python 기반 도구입니다.

### 주요 기능
- PDF, EPUB, DOCX, Markdown, HTML, RTF, MOBI/AZW/AZW3 등 다양한 문서 포맷 지원
- 책 전체를 단순 요약하지 않고 `SKILL.md`, chapter 파일, `glossary.md`, `patterns.md`, `cheatsheet.md`로 구조화
- Claude Code, GitHub Copilot CLI, Amp가 읽는 open Agent Skills 표준 지원
- 기존 skill에 새 문서를 fold-in 하여 지식 베이스를 확장 가능
- `python3 scripts/extract.py --check`로 포맷별 extractor 설치 상태 확인

### 사용 시나리오
개발자가 자주 참고하는 기술 서적, 내부 아키텍처 문서, RFC, 논문 묶음, 디자인 시스템 문서를 agent가 필요할 때만 읽는 skill로 바꾸고 싶을 때 유용합니다. 예를 들어 `/designing-data-intensive-apps replication`처럼 특정 주제를 물으면 관련 chapter 요약과 핵심 모델을 기반으로 답하게 만들 수 있습니다.

### 기술 스택
주 언어는 Python이며 MIT 라이선스입니다. PDF 처리에는 `pdftotext`, `pypdf`, `pdfminer.six`, 기술 문서용 `docling`을 선택적으로 사용합니다. EPUB은 `ebooklib`와 `beautifulsoup4`, DOCX는 `python-docx`, MOBI 계열은 Calibre `ebook-convert`를 활용합니다. 구조는 `scripts/extractor/` 아래 포맷별 parser와 dependency 검사, chapter detection, CLI wrapper로 나뉜 모듈형 설계입니다.

### 주목 이유
이 레포는 Stars 11,145개를 기록했고, 2026년 5월 23일 Trendshift에서 `#10 Python Repository of the Day`, 전체 `#25 Repository of the Day`에 올랐습니다. 장문 컨텍스트를 그대로 넣는 방식의 비용 문제와 agent skill 표준 확산이 맞물리면서 주목받은 것으로 보입니다. README는 책 전체를 context에 dump하는 방식 대비 질문 1개 처리에 24×-51× 적은 token을 사용한다고 제시합니다.

### 실용성 평가
반복적으로 참고하는 문서가 있다면 즉시 실용성이 높습니다. 103페이지 기술서 기준 Docling은 164초, `pdftotext`는 0.1초로 문서 성격에 따라 속도와 품질 trade-off가 분명합니다. Think Python 2 변환 비용은 약 $0.88, Pro Git은 약 $1.23로 제시되어 비용 예측도 가능합니다. 다만 chapter 자동 감지는 명시적 `Chapter N` / `Capítulo N` 형식에 의존하므로, 섹션 제목만 있는 책은 수동 탐색이 필요할 수 있습니다.

---
