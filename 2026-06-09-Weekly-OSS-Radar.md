# Weekly OSS Radar - 2026-06-09

> Auto-generated on 2026-06-09 05:02 KST

---

## 1. [Pythagora-io/gpt-pilot](https://github.com/Pythagora-io/gpt-pilot)

> The first real AI developer

- **Stars**: 33,746
- **Language**: Python
- **Topics**: ai, codegen, coding-assistant, developer-tools, gpt-4, research-project
- **License**: NOASSERTION

### 한줄 요약
GPT Pilot은 LLM이 개발자와 단계적으로 협업해 전체 애플리케이션을 생성·디버깅·문서화하도록 설계된 Python 기반 AI 개발 에이전트입니다.

### 주요 기능
- VS Code extension과 CLI를 통해 앱 생성 워크플로우 실행
- Product Owner, Specification Writer, Architect, Developer, Reviewer, Debugger 등 역할별 agent 구조 제공
- 요구사항 질문, 기술 스택 선정, 작업 분해, 코드 작성, 리뷰, 디버깅, 문서화까지 순차 처리
- SQLite 기본 지원 및 PostgreSQL 선택 지원
- 기존 프로젝트를 `--project`, `--step` 옵션으로 이어서 진행하거나 특정 단계로 되돌릴 수 있음

### 사용 시나리오
새로운 웹앱이나 내부 도구의 초기 구현을 빠르게 만들고 싶은 개발자가 활용하기 좋습니다. 사용자는 앱 이름과 설명을 입력하고, GPT Pilot은 부족한 요구사항을 질문한 뒤 기술 스택과 작업 단위를 정해 코드를 작성합니다. 완전 자동 개발보다는 개발자가 검토·피드백하는 pair programming 방식에 가깝습니다.

### 기술 스택
주 언어는 Python이며 Python 3.9+가 필요합니다. 기본 데이터베이스는 SQLite이고, `asyncpg`, `psycopg2` 설치 시 PostgreSQL도 사용할 수 있습니다. LLM provider는 `openai`, `anthropic`, `groq`를 지원하며 Azure와 OpenRouter는 `openai` 설정을 통해 사용할 수 있습니다. 생성 코드는 `workspace` 아래 앱 이름별 폴더에 저장됩니다.

### 주목 이유
33,746 stars를 보유한 대형 codegen 프로젝트이며, `ai`, `codegen`, `coding-assistant`, `developer-tools`, `gpt-4` 토픽과 맞물려 AI coding agent 흐름을 대표합니다. 단순 autocomplete나 PR 메시지 보조가 아니라 “앱을 실제로 만드는 AI developer companion”을 지향한다는 점이 차별점입니다. README에는 Y Combinator 및 Trendshift 배지도 포함되어 있어 커뮤니티 관심도 역시 높습니다.

### 실용성 평가
아이디어 검증용 앱, 기능 초안, 내부 자동화 도구 제작에는 바로 실험해볼 만합니다. 다만 README에 “This repo is not being maintained anymore”라고 명시되어 있어 신규 도입 시 주의가 필요합니다. 현재는 Pythagora VS Code extension의 core technology 성격이 강하며, 운영 프로젝트에 적용하려면 생성 코드 품질, 보안, 의존성, telemetry 설정을 개발자가 반드시 검토해야 합니다.

---

## 2. [roboflow/supervision](https://github.com/roboflow/supervision)

> We write your reusable computer vision tools. 💜

- **Stars**: 42,262
- **Language**: Python
- **Topics**: classification, coco, computer-vision, deep-learning, hacktoberfest, image-processing, instance-segmentation, low-code, machine-learning, metrics, object-detection, oriented-bounding-box, pascal-voc, python, pytorch, tensorflow, tracking, video-processing, yolo
- **License**: MIT

### 한줄 요약
roboflow/supervision은 객체 탐지·분류·세그멘테이션 모델 위에 데이터셋 처리, 시각화, 추적, 영상 분석 기능을 붙여 빠르게 computer vision 애플리케이션을 만들 수 있게 해주는 Python 툴킷입니다.

### 주요 기능
- Ultralytics, Transformers, MMDetection, Inference, RF-DETR 등 다양한 모델 출력을 `sv.Detections`로 연결하는 모델 비종속 인터페이스 제공
- BoxAnnotator 등 커스터마이즈 가능한 annotator로 탐지 결과를 이미지·영상에 시각화
- COCO, YOLO, Pascal VOC 형식의 데이터셋 로드·분할·병합·저장·변환 지원
- ByteTrack 기반 tracking, zone counting, dwell time analysis, speed estimation 같은 실시간 영상 분석 워크플로우 지원
- Colab, Hugging Face Spaces, 문서, cookbooks, cheatsheet 등 학습·실험 리소스 제공

### 사용 시나리오
YOLO나 RF-DETR로 탐지한 결과를 바로 시각화하거나, 매장 대기 시간 분석, 교통량·차량 속도 추정, 특정 구역 체류 시간 측정 같은 영상 분석 서비스를 빠르게 만들 때 유용합니다. 또한 여러 포맷의 detection dataset을 병합하거나 COCO에서 YOLO로 변환하는 데이터 준비 파이프라인에도 적합합니다.

### 기술 스택
주 언어는 Python이며 Python>=3.9 환경에서 `pip install supervision`으로 설치합니다. OpenCV, Pillow, PyTorch/TensorFlow 계열 모델 생태계와 함께 쓰이며, Ultralytics, Transformers, MMDetection, Roboflow Inference, RF-DETR 같은 외부 라이브러리와의 connector 구조가 핵심입니다. 라이선스는 MIT입니다.

### 주목 이유
이 레포지토리는 GitHub Stars 42,262개를 기록한 대형 computer vision 오픈소스 프로젝트입니다. 최근 AI 애플리케이션 개발에서 모델 자체보다 “모델 결과를 어떻게 제품 기능으로 연결할 것인가”가 중요해지면서, annotation, tracking, dataset conversion, real-time video processing을 한 번에 제공하는 Supervision의 실용성이 커지고 있습니다.

### 실용성 평가
즉시 사용성이 높습니다. 설치가 단순하고 예제 코드가 짧으며, 데이터셋 처리부터 시각화·추적까지 현업에서 반복적으로 필요한 기능을 잘 묶었습니다. 다만 실제 운영에서는 선택한 모델의 성능, 영상 처리 속도, optional dependency 호환성, Roboflow API KEY가 필요한 Inference 연동 여부를 확인해야 합니다. 성숙도와 문서화 수준은 높은 편입니다.

---

## 3. [luongnv89/claude-howto](https://github.com/luongnv89/claude-howto)

> A visual, example-driven guide to Claude Code — from basic concepts to advanced agents, with copy-paste templates that bring immediate value.

- **Stars**: 35,683
- **Language**: Python
- **Topics**: claude-code, guide, tutorial
- **License**: MIT

### 한줄 요약
`claude-howto`는 Claude Code를 초보 사용부터 agents, hooks, skills, MCP, plugins까지 실전 워크플로로 익히게 해주는 시각적 튜토리얼형 가이드입니다.

### 주요 기능
- Claude Code 기능을 10개 모듈로 나눈 단계별 학습 경로 제공
- Slash Commands, Memory, Skills, Subagents, MCP, Hooks, Plugins 등 copy-paste 템플릿 포함
- Mermaid diagrams로 내부 동작과 조합 방식을 시각적으로 설명
- `/self-assessment`, `/lesson-quiz hooks` 같은 자기진단 기반 학습 지원
- EPUB 생성, 테스트, 보안 스캔, 문서 기여 가이드까지 포함

### 사용 시나리오
Claude Code를 설치했지만 실제 생산성 워크플로로 확장하지 못한 개발자나 팀에 적합합니다. 예를 들어 코드 리뷰 자동화, 팀 온보딩, CI/CD 자동화, 문서 생성, 보안 감사, DevOps pipeline, 대규모 refactoring 같은 작업을 Claude Code 기능 조합으로 구성할 때 바로 참고할 수 있습니다. 15분 안에 slash command를 복사해 써보고, 11~13시간 학습 경로를 따라 고급 기능까지 확장하는 방식입니다.

### 기술 스택
주 언어는 Python이며, 저장소 자체는 Claude Code 설정 파일, Markdown tutorial, shell hook scripts, MCP configs, subagent definitions, plugin bundles 중심으로 구성됩니다. 테스트는 pytest, Ruff, Bandit, mypy를 사용하며, `uv run scripts/build_epub.py`로 Mermaid diagram이 포함된 EPUB ebook도 생성할 수 있습니다.

### 주목 이유
이 프로젝트는 GitHub `#1 Trending` 배지를 내세우고 있으며, Stars가 35,683개에 달합니다. Claude Code 2.1+ 생태계가 빠르게 확장되는 흐름 속에서 공식 문서가 기능 reference에 가까운 반면, 이 저장소는 v2.1.160, June 2026 기준으로 실전 템플릿과 학습 순서를 제공한다는 점이 강점입니다.

### 실용성 평가
MIT 라이선스라 개인·팀·회사 프로젝트에 바로 적용 가능하고, 15분 quick start부터 1시간 essential setup까지 진입 장벽이 낮습니다. 다만 Claude Code 버전 변화에 민감한 자료이므로 현재 명시된 호환 버전인 Claude Code 2.1+, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 4.5 기준을 확인해야 합니다. 실전성은 높지만, 팀 도입 시 MCP credentials, hooks 보안, 민감정보 commit 방지 같은 운영 규칙을 함께 정해야 합니다.

---

## 4. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

> AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web - then synthesizes a grounded summary

- **Stars**: 34,124
- **Language**: Python
- **Topics**: ai-prompts, ai-skill, bluesky, claude, claude-code, clawhub, deep-research, hackernews, instagram, openclaw, polymarket, recency, reddit, research, social-media, tiktok, trends, twitter, web-search, youtube
- **License**: MIT

### 한줄 요약
`mvanhorn/last30days-skill`은 Reddit, X, YouTube, HN, Polymarket, GitHub 등 최근 30일의 분산된 소셜·웹 신호를 병렬 검색해 AI가 근거 기반 요약으로 합성하는 리서치용 Agent Skill입니다.

### 주요 기능
- Reddit upvote, X like, YouTube transcript, TikTok engagement, Polymarket odds 등 참여 기반 신호를 통합 검색
- 주제 입력 전 관련 인물, GitHub repo, subreddit, handle, hashtag를 자동 해석하는 v3 intelligent search 제공
- 동일 이슈가 여러 소스에 흩어진 경우 cross-source cluster merging으로 하나의 사건으로 병합
- `/last30days OpenAI --competitors`처럼 경쟁사 비교를 자동 확장하고 병렬 분석
- HTML brief 출력, ELI5 mode, GitHub person-mode, Best Takes 등 실무형 리포트 기능 제공

### 사용 시나리오
회의 전 특정 인물이나 회사의 최근 활동을 파악하거나, 신제품·오픈소스 도구·AI 트렌드에 대해 커뮤니티 반응을 빠르게 조사할 때 유용합니다. 예를 들어 README는 Peter Steinberger 분석에서 최근 OpenAI Codex 합류, GitHub PR 23개, 85% merge rate 같은 정보를 여러 소스에서 결합한다고 설명합니다. 콘텐츠 제작, 세일즈 콜 준비, 여행 정보 조사, 도구 비교, 프롬프트 리서치에도 활용할 수 있습니다.

### 기술 스택
주 언어는 Python이며 Python 3.12+ 기반입니다. YouTube 수집에는 `yt-dlp`, X 검색에는 vendored Bird client와 Node.js, TikTok·Instagram·Threads·Pinterest 등에는 ScrapeCreators API를 사용합니다. Claude Code, Codex, Cursor, Copilot, Gemini CLI 등 50개 이상 Agent Skills host에서 설치 가능하며, Claude Code는 marketplace 설치를 권장합니다. 라이선스는 MIT입니다.

### 주목 이유
이 레포는 Stars 34,124개를 기록했고, README 상단에 GitHub Trending “#1 Repository Of The Day” 배지가 표시되어 있습니다. AI 검색이 단순 웹 문서 검색에서 벗어나 Reddit 댓글, X 반응, YouTube transcript, Polymarket 확률처럼 실시간성과 참여도가 높은 신호를 결합하는 흐름과 맞닿아 있습니다. 특히 v3에서 단일 패스 비교가 기존 12분 이상 걸리던 “CLI vs MCP” 분석을 약 3분으로 줄였다는 점도 눈에 띕니다.

### 실용성 평가
즉시 사용성은 높은 편입니다. Reddit, HN, Polymarket, GitHub는 zero config로 동작하고, X·YouTube·TikTok 등은 브라우저 세션이나 API key 설정으로 확장됩니다. README 기준 1,012개 테스트가 통과했다고 밝혀 성숙도도 어느 정도 확인됩니다. 다만 여러 플랫폼 API, 인증, ScrapeCreators·OpenRouter 같은 유료 또는 외부 의존성이 있어 장기 운영 시 비용과 rate limit, 소스별 수집 안정성을 관리해야 합니다.

---

## 5. [browserbase/stagehand](https://github.com/browserbase/stagehand)

> The SDK For Browser Agents

- **Stars**: 23,022
- **Language**: TypeScript
- **Topics**: agents, ai, llms, playwright, puppeteer, selenium
- **License**: MIT

### 한줄 요약
Stagehand는 자연어와 TypeScript 코드를 함께 사용해 브라우저 자동화를 더 유연하고 안정적으로 만드는 AI Browser Automation Framework입니다.

### 주요 기능
- `act()`로 “stagehand repo를 클릭해” 같은 자연어 기반 단일 브라우저 액션 실행
- `agent()`로 여러 단계가 필요한 웹 탐색·작업 자동 수행
- `extract()`와 `zod` 스키마를 활용한 구조화 데이터 추출
- AI 액션을 실행 전 미리 확인하고 반복 가능한 동작은 캐싱
- 웹사이트 변경으로 자동화가 깨졌을 때 AI를 다시 호출하는 self-healing 지원

### 사용 시나리오
Stagehand는 Selenium, Playwright, Puppeteer처럼 세밀한 코드 제어가 필요하지만, 모든 UI selector를 직접 관리하기 어려운 상황에 적합합니다. 예를 들어 GitHub에서 최신 PR 정보를 가져오거나, 낯선 SaaS 화면을 탐색해 특정 데이터를 추출하거나, 내부 운영 도구의 반복 작업을 자동화할 때 사용할 수 있습니다. 명확한 단계는 코드로 고정하고, 변동성이 큰 화면 탐색은 자연어로 처리할 수 있다는 점이 핵심입니다.

### 기술 스택
주요 언어는 TypeScript이며, 브라우저 제어에는 CDP 기반 엔진을 사용합니다. README 예시는 `zod`를 통한 스키마 검증형 추출을 보여주며, Playwright, Puppeteer, Selenium 계열 자동화의 대안 또는 보완재로 포지셔닝됩니다. 설치는 `npx create-browser-app`으로 시작할 수 있고, 소스 빌드는 `pnpm install`, `pnpm run build`, `pnpm run example` 흐름을 따릅니다. LLM provider API key와 Browserbase credentials가 있으면 가장 잘 동작합니다.

### 주목 이유
browserbase/stagehand는 GitHub Stars 23,022개를 기록한 MIT 라이선스 프로젝트로, `agents`, `ai`, `llms`, `playwright`, `puppeteer`, `selenium` 토픽과 맞닿아 있습니다. 최근 AI agent가 실제 웹을 조작하는 수요가 커지면서, 순수 LLM agent의 예측 불가능성과 전통적 자동화 코드의 유지보수 부담 사이를 메우는 도구로 주목받고 있습니다.

### 실용성 평가
프로덕션 자동화를 목표로 설계된 점이 강점입니다. 자연어만으로 모든 것을 맡기는 방식이 아니라, 반복 가능한 워크플로는 캐시하고 정확한 부분은 코드로 작성하게 해 비용과 안정성을 함께 고려합니다. 다만 LLM provider와 Browserbase 설정이 필요할 수 있고, AI 기반 액션은 웹사이트 구조 변화나 모델 응답 품질에 영향을 받을 수 있으므로 핵심 업무에는 preview, 캐싱, 예외 처리를 함께 설계하는 것이 좋습니다.

---
