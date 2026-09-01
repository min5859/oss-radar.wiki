# Weekly OSS Radar - 2026-09-02

> Auto-generated on 2026-09-02 05:02 KST

---

## 1. [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

> A collection of DESIGN.md files analysis by popular brand design systems. Drop one into your project and let coding agents generate a matching UI.

- **Stars**: 112,575
- **Topics**: awesome-list, design-md, design-system, design-tokens, figma, google-stitch, landing-page, vibe-coding, vibe-design, vibecoding
- **License**: MIT

### 한줄 요약
VoltAgent/awesome-design-md는 유명 브랜드 73곳의 디자인 시스템을 AI 코딩 에이전트가 이해할 수 있는 `DESIGN.md`로 정리해, 일관된 UI 생성을 돕는 MIT 라이선스 컬렉션입니다.

### 주요 기능
- Claude, Vercel, Figma, Stripe, Apple, Tesla 등 실제 서비스의 디자인 언어 73종 제공
- 색상 팔레트, 타이포그래피, 컴포넌트 상태, 간격·그리드, 그림자 체계를 구조화
- 반응형 동작, 권장·금지 패턴, Agent Prompt Guide까지 포함
- 각 디자인에 `preview.html`과 `preview-dark.html`을 제공해 시각적으로 검토 가능
- 별도 Figma 내보내기나 JSON 변환 없이 프로젝트 루트에 복사해 즉시 사용

### 사용 시나리오
새 랜딩 페이지나 SaaS 화면을 만들 때 원하는 브랜드의 `DESIGN.md`를 프로젝트에 넣고, AI 에이전트에 해당 디자인 언어를 따르도록 지시할 수 있습니다. 초기 디자인 시스템 구축 시간을 줄이거나, vibe coding 과정에서 여러 화면의 색상·서체·컴포넌트 일관성을 유지하는 데 특히 유용합니다.

### 기술 스택
핵심 산출물은 LLM이 직접 읽기 좋은 Markdown이며, 시각 검증용 HTML 파일이 함께 제공됩니다. Google Stitch가 제안한 DESIGN.md 형식을 확장해 총 9개 분석 영역으로 구성했습니다. 실행 라이브러리나 빌드 도구에 의존하지 않는 정적 문서 중심 구조이므로 Claude, Cursor, Google Stitch 등 다양한 AI 도구와 결합할 수 있습니다.

### 주목 이유
112,575 stars를 확보한 대규모 큐레이션으로, AI가 단순히 코드를 생성하는 단계를 넘어 브랜드 수준의 시각적 일관성까지 재현하려는 흐름과 맞닿아 있습니다. AI UI 생성에서 반복되는 획일적 결과를 디자인 토큰과 명시적 규칙으로 보완한다는 점, 최신 브랜드부터 1990년대 복고 웹까지 폭넓게 다룬다는 점이 관심을 끄는 핵심 요인입니다.

### 실용성 평가
설치 과정 없이 파일을 복사하는 방식이라 즉시 적용하기 쉽고 MIT 라이선스로 활용 범위도 넓습니다. 다만 내용은 공개 웹사이트를 분석해 추출한 비공식 자료이며 정확성이나 최신성이 보증되지 않습니다. 특정 브랜드와 유사한 결과물을 상업적으로 사용할 때는 상표·디자인 권리도 별도로 검토해야 합니다.

---

## 2. [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)

> Open-source AI job search: scan job portals, evaluate listings into a structured A-H report with a global 1-5 score, tailor your CV, track applications — runs locally in your AI coding CLI (Claude Code, Codex, OpenCode, Antigravity…)

- **Stars**: 69,738
- **Language**: JavaScript
- **Topics**: ai, ai-agent, anthropic, ats, automation, beginner-friendly, career, careerops, claude, claude-code, cli, first-timers-only, golang, good-first-issue, interview-prep, job-application, job-hunting, job-search, open-source, resume
- **License**: MIT

### 한줄 요약
career-ops는 AI 코딩 CLI를 활용해 채용 공고 탐색·적합도 평가·맞춤형 이력서 생성·지원 현황 관리를 로컬에서 통합하는 오픈소스 구직 운영 시스템입니다.

### 주요 기능
- 공고와 CV를 비교해 A~H 구조의 분석 보고서와 종합 1~5점 적합도 점수를 생성합니다.
- Greenhouse, Ashby, Lever 등 55개 이상의 채용 보드 모듈과 100개 이상의 사전 설정 기업을 검색합니다.
- ATS 키워드를 반영한 맞춤형 CV와 커버레터를 HTML·Playwright 기반 PDF로 제작합니다.
- 여러 공고를 하위 에이전트로 병렬 평가하고 Markdown 기반 트래커에서 중복·상태·지원 결과를 관리합니다.
- 기업 조사, 담당자 탐색, 면접 대비, 연봉 협상, 거절 패턴 및 허위·재게시 공고 분석을 지원합니다.

### 사용 시나리오
수백 개 공고에 무차별 지원하기보다 자신의 경력과 목표에 맞는 소수의 기회를 선별할 때 유용합니다. 사용자는 공고 URL이나 JD를 입력해 평가 보고서, 맞춤 CV, 트래커 항목을 만들고, 고득점 공고를 대상으로 기업 조사와 면접 준비까지 이어갈 수 있습니다. 프로젝트는 4.0/5 미만 공고에는 지원하지 않을 것을 권고하며, 실제 제출과 전송은 사용자가 최종 결정합니다.

### 기술 스택
주요 언어는 JavaScript이며 Node.js 기반 명령과 Playwright 자동화로 스캔 및 PDF 생성을 수행합니다. 대시보드 TUI는 Go, Bubble Tea, Lipgloss로 구성됩니다. 데이터 계층은 Markdown·YAML·TSV 파일 중심이며, Claude Code, Codex, OpenCode, Antigravity CLI, Qwen 등 Agent Skill Standard 호환 CLI를 실행 계층으로 사용합니다. MIT License로 공개되어 있습니다.

### 주목 이유
69,738개의 star를 확보했으며, 제작자가 실제로 740개 이상의 공고를 평가하고 100개 이상의 맞춤 CV를 생성해 채용에 성공한 사례를 기반으로 합니다. Product Hunt 노출과 WIRED·Business Insider 소개, Trendshift 순위에 더해 AI 에이전트가 개발 도구를 넘어 개인 업무 전반으로 확장되는 흐름과 맞물려 주목받고 있습니다.

### 실용성 평가
`npx @santifer/career-ops init`으로 시작할 수 있어 진입 장벽은 낮고 기능 범위도 상당히 넓습니다. 다만 초기 평가는 사용자 맥락이 부족해 부정확할 수 있으므로 CV, 경력 서사, 선호 조건을 충분히 제공해야 합니다. AI의 환각, 채용 사이트 이용약관, 개인정보가 선택한 AI 제공자에게 전달되는 점을 확인하고, 모든 결과와 제출 내용은 반드시 직접 검토해야 합니다.

---

## 3. [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills)

> Academic Research Skills for Claude Code: research → write → review → revise → finalize

- **Stars**: 44,800
- **Language**: Python
- **Topics**: academic-pipeline, academic-writing, ai-research, claude, claude-code, literature-review, peer-review, prompt-engineering
- **License**: NOASSERTION

### 한줄 요약
Claude Code에서 문헌 조사부터 논문 작성·동료평가·수정·최종화까지 전 과정을 사람의 판단 아래 지원하는 학술 연구용 AI Skill 모음입니다.

### 주요 기능
- 13-agent 심층 조사, PRISMA 체계적 문헌고찰, Semantic Scholar 기반 참고문헌 검증
- 12-agent 논문 작성, 문체 보정, 인용 형식 변환, LaTeX·DOCX·PDF 출력 지원
- 7-agent 다관점 동료평가와 Devil’s Advocate 기반 논리·방법론 검토
- 10단계 파이프라인 및 Stage 2.5·4.5 필수 무결성 게이트 운영
- 선택형 claim-level 인용 감사, 재현성 메타데이터, 수정 이력 추적 제공

### 사용 시나리오
연구 질문 구체화, 선행연구 조사, 논문 개요 작성, 초안 검토, 인용 검증, 심사 의견 대응이 필요한 연구자에게 적합합니다. `/ars-plan`으로 소크라테스식 설계를 시작하거나 `/ars-lit-review`로 문헌고찰을 바로 수행할 수 있습니다. 단, 실험 자체는 실행하지 않으므로 외부 실험 결과와 연구자의 판단이 필요합니다.

### 기술 스택
주 언어는 Python이며 Claude Code의 plugin·skill·hook·slash command 구조를 활용합니다. 핵심 기능은 prompt-driven 방식이라 Python 없이도 작동하지만, 쓰기 범위 guard와 일부 검증 기능에는 Python이 필요합니다. Pandoc, tectonic, VLM, Semantic Scholar API 및 선택형 cross-model 검증을 연동합니다.

### 주목 이유
44,800 Stars를 확보했고 최신 버전은 v3.21.1입니다. 단순 논문 자동생성보다 인간 참여형 연구를 강조하며, 인용 환각·frame-lock·sycophancy 같은 생성형 AI의 구조적 위험을 명시적인 품질 게이트로 다룬다는 점이 돋보입니다. 전체 논문 파이프라인 예상 비용도 약 4~6달러로 제시합니다.

### 실용성 평가
설치가 간단하고 실제 산출물·위험 문서·검증 절차가 풍부해 즉시 시험할 수 있는 성숙한 도구입니다. 다만 일부 검사는 LLM 기반이어서 데이터 진위나 재현성을 보장하지 않으며, 실시간 reviewer calibration도 아직 연결되지 않았습니다. GitHub 메타데이터는 라이선스를 `NOASSERTION`으로 표시하지만 README는 비상업용 `CC BY-NC 4.0`을 명시하므로, 특히 상업적 사용 전 라이선스를 반드시 확인해야 합니다.

---

## 4. [The-Vibe-Company/quivr](https://github.com/The-Vibe-Company/quivr)

> Opiniated RAG for integrating GenAI in your apps 🧠   Focus on your product rather than the RAG. Easy integration in existing products with customisation!  Any LLM: GPT4, Groq, Llama. Any Vectorstore: PGVector, Faiss. Any Files. Anyway you want.

- **Stars**: 39,445
- **Language**: Python
- **Topics**: ai, api, chatbot, chatgpt, database, docker, framework, frontend, groq, html, javascript, llm, openai, postgresql, privacy, rag, react, security, typescript, vector
- **License**: NOASSERTION

### 한줄 요약
Quivr는 문서 수집부터 검색·재정렬·답변 생성까지 처리해, 애플리케이션에 맞춤형 RAG를 빠르게 통합할 수 있게 해주는 Python 기반 프레임워크입니다.

### 주요 기능
- OpenAI, Anthropic, Mistral, Gemma 및 Ollama 로컬 모델 등 다양한 LLM 지원
- PDF, TXT, Markdown을 비롯한 여러 파일 형식 처리와 사용자 정의 파서 확장
- `quivr-core` 설치 후 약 5줄의 코드로 문서 수집과 질의응답 구성
- YAML로 검색·대화 이력·reranker·LLM 설정 및 워크플로 노드 조정
- Megaparse 연동, 인터넷 검색과 외부 도구 추가를 통한 RAG 확장

### 사용 시나리오
사내 문서 검색, 개인 지식 저장소, 고객지원 챗봇, 제품 매뉴얼 질의응답처럼 비정형 자료에 근거한 AI 기능을 기존 서비스에 넣을 때 적합합니다. 기본 `Brain.from_files()` API로 빠르게 검증한 뒤 검색 전략과 모델을 제품 요구사항에 맞춰 확장할 수 있습니다.

### 기술 스택
주 언어는 Python이며 Python 3.10 이상이 필요합니다. `pip install quivr-core`로 설치하며, `Brain`을 중심으로 파일 수집·검색·생성을 추상화합니다. 워크플로는 `START → filter_history → rewrite → retrieve → generate_rag → END` 형태의 노드 구조이고, 예시 설정은 Cohere `rerank-multilingual-v3.0`, 상위 5개 청크, 최대 입력 4,000토큰, 대화 이력 10회를 사용합니다. 저장소 토픽상 React·TypeScript·PostgreSQL·PGVector·Faiss·Docker 생태계와도 연관됩니다.

### 주목 이유
39,438개의 star를 확보한 대형 RAG 프로젝트로, 특정 LLM이나 vector store에 종속되지 않는 구성이 강점입니다. 생성형 AI 경쟁의 초점이 단순 채팅에서 사내 데이터 연결과 검색 품질로 이동하면서, 복잡한 RAG 구현을 패키지로 제공하는 Quivr의 실용성이 부각됩니다. 다만 주간 star 증가량은 제공되지 않아 이번 주의 정확한 상승 폭은 판단하기 어렵습니다.

### 실용성 평가
간단한 PoC에는 즉시 사용할 수 있고, YAML 기반 조정과 로컬 모델 지원도 실용적입니다. 반면 운영 환경에서는 검색 품질 평가, 비용·지연시간, 개인정보 보호, 외부 API 장애와 vector store 운영을 별도로 검증해야 합니다. 저장소 정보의 라이선스는 `NOASSERTION`이지만 README는 Apache 2.0을 명시하므로 도입 전 실제 `LICENSE` 파일과 의존성 라이선스를 확인하는 것이 안전합니다.

---

## 5. [browser-use/video-use](https://github.com/browser-use/video-use)

> Edit videos with coding agents

- **Stars**: 22,811
- **Language**: Python
- **License**: MIT

### 한줄 요약
**video-use**는 원본 영상을 폴더에 넣고 coding agent와 대화하면 컷 편집부터 자막·색보정·검수까지 수행해 `final.mp4`를 만드는 100% 오픈소스 AI 영상 편집 도구입니다.

### 주요 기능
- `umm`, `uh`, 말실수와 불필요한 무음 구간을 자동으로 제거합니다.
- 구간별 색보정과 모든 컷 지점의 **30ms 오디오 페이드**를 적용합니다.
- 기본 2단어 UPPERCASE 형식 등 사용자 스타일에 맞춘 자막을 영상에 삽입합니다.
- HyperFrames, Remotion, Manim, PIL 기반 애니메이션을 병렬 sub-agent로 생성합니다.
- 렌더링 후 모든 컷 경계를 자체 평가하며, 문제가 있으면 최대 **3회** 수정·재렌더링합니다.

### 사용 시나리오
인터뷰, 튜토리얼, 여행 영상, 제품 출시 영상처럼 대화 중심의 여러 촬영본을 빠르게 정리할 때 유용합니다. 사용자가 “launch video로 편집해 줘”처럼 요청하면 소스를 조사하고 편집 전략을 제안한 뒤, 승인 후 `<videos_dir>/edit/final.mp4`를 생성합니다. `project.md`에 작업 기억을 남겨 다음 세션에서도 편집 맥락을 이어갈 수 있습니다.

### 기술 스택
주 언어는 **Python**이며 MIT License로 배포됩니다. ffmpeg가 필수이고, 온라인 영상 다운로드에는 yt-dlp를 선택적으로 사용합니다. ElevenLabs Scribe로 단어 단위 타임스탬프, 화자 분리, 웃음·박수 같은 음향 이벤트를 추출합니다. LLM은 영상을 직접 시청하는 대신 약 **12KB**의 `takes_packed.md`와 필요할 때 생성하는 filmstrip·waveform·단어 라벨 PNG를 읽습니다. 이는 30,000프레임을 직접 처리할 때 추정되는 **45M tokens**의 낭비를 줄이는 구조입니다.

### 주목 이유
현재 **22,811 stars**를 확보했으며, Claude Code뿐 아니라 Codex, Hermes, Openclaw 등 shell 접근이 가능한 agent에서 사용할 수 있다는 점이 돋보입니다. 생성형 AI를 단순 콘텐츠 생성이 아니라 실제 미디어 제작 파이프라인과 연결하고, EDL 기반 렌더링과 자동 품질 검수까지 통합했다는 점에서 관심을 끌 만합니다.

### 실용성 평가
설치 후 즉시 활용할 수 있는 수준이지만 ffmpeg와 ElevenLabs API key가 필요하고, 전사 품질과 API 비용에 영향을 받습니다. 대화 중심 영상에는 특히 실용적이지만 복잡한 서사 편집이나 정교한 시각 연출은 사람의 검토가 필요합니다. 자동 실행 전에 전략 승인을 받고 결과를 자체 검수하는 설계는 안정성을 높이며, 빠르게 성장 중인 도구인 만큼 실제 제작 전 원본 보존과 결과 확인이 권장됩니다.

---
