# Weekly OSS Radar - 2026-06-08

> Auto-generated on 2026-06-08 05:02 KST

---

## 1. [opencv/opencv](https://github.com/opencv/opencv)

> Open Source Computer Vision Library

- **Stars**: 88,021
- **Language**: C++
- **Topics**: c-plus-plus, computer-vision, deep-learning, image-processing, opencv
- **License**: Apache-2.0

### 한줄 요약
OpenCV는 이미지 처리, Computer Vision, Deep Learning 기반 시각 인식 기능을 제공하는 대표적인 오픈소스 C++ 라이브러리입니다.

### 주요 기능
- 이미지·비디오 입력 처리, 필터링, 변환, 특징 추출 등 기본 Computer Vision 기능 제공
- 객체 탐지, 추적, 카메라 보정, 3D 재구성 같은 고급 비전 알고리즘 지원
- Deep Learning 모델 추론을 위한 DNN 모듈과 다양한 백엔드 연동
- `opencv_contrib`를 통한 추가 알고리즘 및 실험적 기능 확장
- 문서, Q&A forum, Courses 등 학습·운영 리소스 제공

### 사용 시나리오
OpenCV는 제품 검사 자동화, CCTV 영상 분석, 로봇 비전, AR/VR, 의료 영상 전처리, OCR 전처리, 자율주행 인식 파이프라인 등 시각 데이터를 다루는 거의 모든 영역에서 활용할 수 있습니다. Python 프로토타입부터 C++ 기반 고성능 프로덕션 시스템까지 이어가기 좋습니다.

### 기술 스택
주 언어는 C++이며, 레포지토리 기준 Stars는 88,021개입니다. 라이선스는 Apache-2.0으로 상업적 사용에도 비교적 유리합니다. 핵심 저장소는 OpenCV 본체이고, 추가 기능은 `opencv_contrib`에서 관리됩니다. 공식 문서는 OpenCV 4.x 기준으로 제공되며, 테스트와 문서 포함을 요구하는 기여 가이드가 명확합니다.

### 주목 이유
AI 애플리케이션이 텍스트 중심에서 이미지·영상·멀티모달 처리로 확장되면서, 안정적인 Computer Vision 기반 라이브러리의 중요성이 다시 커지고 있습니다. OpenCV는 오래된 프로젝트지만 여전히 `computer-vision`, `deep-learning`, `image-processing` 분야의 사실상 표준 도구이며, 대규모 커뮤니티와 공식 교육·포럼·서비스 생태계를 유지하고 있다는 점이 강점입니다.

### 실용성 평가
즉시 사용 가능한 성숙한 라이브러리입니다. 문서와 예제가 풍부하고 C++, Python 등 여러 환경에서 활용성이 높습니다. 다만 기능 범위가 매우 넓어 초심자는 필요한 모듈을 찾는 데 시간이 걸릴 수 있고, 최신 Deep Learning 프레임워크 전용 기능은 PyTorch, TensorFlow, ONNX Runtime 등과 역할을 나눠 설계하는 것이 좋습니다.

---

## 2. [TapXWorld/ChinaTextbook](https://github.com/TapXWorld/ChinaTextbook)

> 所有小初高、大学PDF教材。

- **Stars**: 72,410
- **Language**: Roff

### 한줄 요약
TapXWorld/ChinaTextbook는 중국의 초등·중등·고등·대학 PDF 교재를 한곳에 모아 공개 접근성을 높이려는 교육 자료 아카이브입니다.

### 주요 기능
- 초등학교부터 대학교까지 수학 중심 PDF 교재 링크와 원본 파일 제공
- 人教版 등 중국 교과서 자료를 학년·과목·출판사별 디렉터리로 정리
- GitHub 100MB 업로드 제한을 피하기 위한 분할 PDF와 병합 도구 안내
- 해외 화교 가정과 정보 접근성이 낮은 학습자를 위한 무료 자료 접근 경로 제공
- Telegram 커뮤니티를 통한 업데이트와 자료 공유 채널 운영

### 사용 시나리오
중국 교육과정을 따라가야 하는 학생, 학부모, 해외 거주 중국어권 가정, 교육 연구자에게 유용합니다. 예를 들어 초등 수학 1학년 상·하권부터 중학교 7~9학년, 고등 수학, 대학의 高等数学·线性代数·离散数学·概率论 자료까지 빠르게 찾아볼 수 있습니다. GitHub 체크아웃 방식으로 해외에서도 비교적 안정적으로 대용량 PDF 자료를 받을 수 있다는 점도 실용적입니다.

### 기술 스택
일반적인 소프트웨어 프로젝트라기보다 GitHub 저장소 기반의 정적 자료 아카이브입니다. 표시 언어는 Roff로 잡혀 있지만 핵심 콘텐츠는 PDF와 Markdown README이며, 대용량 파일은 `pdf.1`, `pdf.2`처럼 35MB 단위로 분할됩니다. 병합에는 별도 도구인 `mergePDFs-windows-amd64.exe`와 ChinaTextbook-tools 릴리스를 사용합니다.

### 주목 이유
Stars가 72,410개에 달할 정도로 관심이 매우 큽니다. 교육 자료의 무료 접근, 지역 간 교육 격차 완화, 해외 화교 자녀의 중국 교육과정 학습이라는 목적이 명확하고, 최근 오픈 교육 리소스와 공공 자료 아카이빙에 대한 관심과도 맞닿아 있습니다. README는 일부 자료가 사적으로 판매되거나 워터마크가 붙는 문제를 지적하며, 이를 공개 저장소로 모아 접근 장벽을 낮추겠다는 문제의식을 드러냅니다.

### 실용성 평가
즉시 활용성은 높습니다. 링크 구조가 단순하고 PDF 중심이라 별도 설치 없이 자료 열람이 가능합니다. 다만 라이선스가 명시되어 있지 않아 재배포·상업적 활용·기관 사용에는 법적 검토가 필요합니다. 또한 대용량 분할 파일은 병합 절차가 필요하고, 교재 최신성·출처·저작권 상태를 사용자가 직접 확인해야 합니다. 교육 참고용 개인 활용에는 유용하지만, 공식 교재 배포 채널을 대체한다고 보기는 어렵습니다.

---

## 3. [Fosowl/agenticSeek](https://github.com/Fosowl/agenticSeek)

> Fully Local Manus AI. No APIs, No $200 monthly bills. Enjoy an autonomous agent that thinks, browses the web, and code for the sole cost of electricity. 🔔 Official updates only via twitter @Martin993886460 (Beware of fake account)

- **Stars**: 26,467
- **Language**: Python
- **Topics**: agentic-ai, agents, ai, autonomous-agents, deepseek-r1, llm, llm-agents, voice-assistant
- **License**: GPL-3.0

### 한줄 요약
AgenticSeek는 Manus AI의 로컬 대안을 지향하는 Python 기반 자율 AI 에이전트로, 웹 탐색·코딩·작업 계획을 클라우드 없이 개인 장비에서 실행한다.

### 주요 기능
- 로컬 LLM 기반 실행: Ollama, LM Studio, OpenAI-compatible local server를 통해 100% 로컬 구성이 가능
- 자율 웹 브라우징: 검색, 정보 추출, 웹 폼 입력 등 브라우저 작업을 자동 수행
- 코딩 에이전트: Python, C, Go, Java 등으로 코드 작성·디버깅·실행 지원
- 작업 분해와 에이전트 라우팅: 요청을 분석해 적절한 에이전트를 선택하고 복잡한 작업을 단계별로 처리
- 음성 기능: CLI 중심의 speech-to-text, text-to-speech 기능을 실험적으로 제공

### 사용 시나리오
API 비용이나 데이터 외부 전송을 피하면서 개인 비서형 AI를 쓰고 싶은 개발자에게 적합하다. 예를 들어 로컬 파일을 읽어 후보 문서를 비교하거나, 웹에서 카페·뉴스·API 정보를 조사해 파일로 정리하거나, 간단한 프로그램을 생성·실행하는 식의 자동화에 활용할 수 있다. `WORK_DIR`로 지정한 로컬 작업 폴더와 상호작용할 수 있어 개인용 연구·개발 보조 도구로도 쓸 수 있다.

### 기술 스택
주요 언어는 Python이며 Stars는 26,467개, 라이선스는 GPL-3.0이다. Docker Compose 기반으로 searxng, redis, frontend, backend를 함께 실행하며, 웹 UI는 `http://localhost:3000/`에서 제공된다. 로컬 LLM은 Ollama, LM Studio, llama.cpp 계열 OpenAI-compatible API를 지원하고, 선택적으로 OpenAI, Google Gemini, Deepseek, Hugging Face, TogetherAI, OpenRouter, MiniMax 같은 외부 API도 사용할 수 있다.

### 주목 이유
AgenticSeek가 주목받는 핵심 이유는 “Fully Local Manus AI”라는 명확한 포지셔닝이다. Manus류 자율 에이전트에 대한 관심이 커지는 흐름 속에서, 월 $200 수준의 구독료나 API 종속 없이 전기료만으로 실행한다는 메시지가 강하다. README에서도 GitHub Trending에 오른 뒤 예상보다 크게 성장했다고 밝히며, agentic-ai, autonomous-agents, deepseek-r1, voice-assistant 같은 토픽이 최근 로컬 AI 에이전트 트렌드와 잘 맞물린다.

### 실용성 평가
즉시 실험해볼 수는 있지만 초기 프로토타입 성격이 강하다. Python 3.10.x, Docker Engine, Docker Compose가 필요하고, 로컬 LLM을 제대로 쓰려면 최소 14B 모델용 12GB VRAM, 권장 32B 모델용 24GB 이상 VRAM이 요구된다. 웹 브라우징, 폼 입력, 음성 인식, 에이전트 라우팅은 아직 불안정할 수 있으며, README도 “zero roadmap, zero funding”을 명시한다. 다만 개인정보 보호와 로컬 실행을 중시하는 고급 사용자에게는 충분히 매력적인 프로젝트다.

---

## 4. [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template)

> Clone any website with one command using AI coding agents

- **Stars**: 16,524
- **Language**: TypeScript
- **Topics**: ai, ai-agents, ai-tools, automation, boilerplate, claude, claude-code, clone, developer-tools, nextjs, react, reverse-engineering, shadcn-ui, skills, tailwindcss, template, typescript, web-scraping, website-clone
- **License**: MIT

### 한줄 요약
JCodesMore/ai-website-cloner-template는 AI coding agent로 임의의 웹사이트를 분석해 Next.js 16 기반 코드베이스로 재구성하는 웹사이트 클로닝 템플릿입니다.

### 주요 기능
- `/clone-website <target-url>` 한 번으로 대상 사이트의 화면, 디자인 토큰, 에셋, 상호작용을 조사
- 색상, 폰트, 이미지, 비디오, SEO 에셋을 추출해 프로젝트 구조에 반영
- `docs/research/components/`에 컴포넌트별 CSS 값, 상태, 반응형 규칙, 동작 명세 생성
- git worktree 기반 병렬 builder agent로 섹션·컴포넌트별 구현 분산
- 원본 사이트와 visual diff를 수행해 조립 및 QA까지 진행

### 사용 시나리오
WordPress, Webflow, Squarespace 등으로 만든 기존 사이트를 직접 소유한 팀이 Next.js로 이전할 때 유용합니다. 운영 중인 사이트는 남아 있지만 원본 저장소가 사라졌거나, 레거시 스택을 현대화해야 하는 경우에도 빠르게 출발점을 만들 수 있습니다. 또한 실제 프로덕션 사이트의 레이아웃, 애니메이션, 반응형 구현을 학습하려는 개발자에게도 분석용 템플릿으로 활용할 수 있습니다.

### 기술 스택
주요 언어는 TypeScript이며, Next.js 16 App Router, React 19, TypeScript strict 모드를 사용합니다. UI는 shadcn/ui, Radix primitives, Tailwind CSS v4, oklch design tokens 기반이고, 기본 아이콘은 Lucide React를 사용하되 클로닝 과정에서 추출 SVG로 대체될 수 있습니다. Node.js 24+가 필요하며 Docker 실행도 지원합니다.

### 주목 이유
이 프로젝트는 GitHub star 16,524개를 기록한 MIT 라이선스 템플릿으로, AI agent를 단순 코드 생성이 아니라 “웹사이트 역공학 파이프라인”에 적용했다는 점이 돋보입니다. Claude Code Opus 4.7을 권장하지만 Codex CLI, Cursor, GitHub Copilot, Gemini CLI, Cline, Aider 등 다양한 agent를 지원해 최근 AI 기반 개발 자동화 흐름과 잘 맞습니다.

### 실용성 평가
즉시 사용 가능한 `npm install`, `npm run dev`, `npm run check` 흐름과 명확한 프로젝트 구조를 제공해 실험 진입 장벽은 낮습니다. 다만 README가 명시하듯 피싱, 사칭, 타인 디자인 도용, 약관 위반 목적에는 적합하지 않습니다. 결과물 품질은 대상 사이트의 복잡도와 agent 성능에 크게 좌우되므로, 생성 후 사람이 라이선스·브랜드·접근성·반응형 품질을 반드시 검토해야 합니다.

---

## 5. [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills)

> 337 Claude Code skills & agent skills & plugins (30+ Agents, 70+ custom commands, 330+ skills, customizable references, scripts)for Claude Code, Codex, Gemini CLI, Cursor, and 8 more coding agents — engineering, marketing, product, compliance, C-level advisory, research, business operations, commercial & finance, and your daily productivity skills.

- **Stars**: 17,407
- **Language**: Python
- **Topics**: agent-plugins, agent-skills, agentic-ai, ai-coding-agent, anthropic-claude, claude-ai, claude-code, claude-code-plugins, claude-code-skills, claude-skills, codex-skills, coding-agent-plugins, cursor-skills, developer-tools, gemini-cli-skills, openai-codex, openclaw, openclaw-plugins, openclaw-skills, prompt-engineering
- **License**: MIT

### 한줄 요약
`alirezarezvani/claude-skills`는 Claude Code, OpenAI Codex, Gemini CLI, Cursor 등 13개 AI 코딩 도구에서 재사용할 수 있는 338개 agent skills·plugins 라이브러리입니다.

### 주요 기능
- Engineering, DevOps, Security, Product, Marketing, Compliance, Finance 등 16개 도메인의 skill 제공
- Claude Code plugin, Codex skill, Gemini CLI skill, Cursor rules 등 다양한 도구 포맷 지원
- `scripts/convert.sh`로 338개 skills를 9개 AI coding tools용 형식으로 일괄 변환
- 533개 Python CLI 도구 제공, 모두 stdlib-only로 별도 pip 설치 없이 실행 가능
- `skill-security-auditor`로 설치 전 command injection, data exfiltration, prompt injection 위험 점검

### 사용 시나리오
AI 코딩 에이전트에 특정 업무 전문성을 부여하고 싶을 때 유용합니다. 예를 들어 코드 리뷰에는 `pr-review-expert`, 보안 점검에는 `skill-security-auditor`, RAG 설계에는 `rag-architect`, 제품 기획에는 product skills, 마케팅에는 SEO/AEO skills를 붙여 반복 업무를 표준화할 수 있습니다. 팀 단위로 Claude Code를 쓰거나 Codex, Cursor, Windsurf 등을 혼합 사용하는 조직에서는 동일한 skill 세트를 여러 도구에 배포하는 공통 운영 레이어로 활용할 수 있습니다.

### 기술 스택
주 언어는 Python이며, 저장소 기준 Stars는 17,407개, 라이선스는 MIT입니다. 핵심 구조는 `SKILL.md`, `scripts/`, `references/`, `assets/`로 구성된 agentskills.io 스타일 패키지입니다. README 기준 338 skills, 51+ agents, 87+ commands, 533 Python tools, 676 reference docs를 포함합니다. Python 도구는 표준 라이브러리만 사용해 이식성이 높고, Claude Code plugin marketplace, `npx agent-skills-cli`, shell install script, manual copy 방식까지 지원합니다.

### 주목 이유
AI coding agent 생태계가 Claude Code 단일 도구 중심에서 Codex, Gemini CLI, Cursor, OpenCode, Windsurf 등 다중 도구 환경으로 확장되면서, “agent에게 어떤 전문 지식을 어떻게 주입할 것인가”가 중요한 문제로 떠올랐습니다. 이 프로젝트는 단순 prompt 모음이 아니라 보안 감사, CI/CD 생성, MCP server builder, compliance workflow, C-level advisory까지 포괄해 agent 운영 체계에 가까운 형태를 제시합니다.

### 실용성 평가
즉시 사용성은 높은 편입니다. Claude Code는 marketplace 설치가 가능하고, Codex는 `npx agent-skills-cli add`, Gemini CLI는 `gemini-install.sh`로 시작할 수 있습니다. 다만 범위가 매우 넓어 모든 skill의 품질이 균일하다고 가정하기는 어렵습니다. 특히 외부 scripts 실행 전에는 `skill-security-auditor`로 검토하고, 조직 업무에 적용할 때는 필요한 도메인만 선별해 버전 고정과 내부 검수를 거치는 것이 좋습니다.

---
