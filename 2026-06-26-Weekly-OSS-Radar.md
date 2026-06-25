# Weekly OSS Radar - 2026-06-26

> Auto-generated on 2026-06-26 05:02 KST

---

## 1. [opendatalab/MinerU](https://github.com/opendatalab/MinerU)

> Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows.

- **Stars**: 69,418
- **Language**: Python
- **Topics**: ai4science, document-analysis, docx, extract-data, layout-analysis, ocr, parser, pdf, pdf-converter, pdf-extractor-llm, pdf-extractor-pretrain, pdf-extractor-rag, pdf-parser, pptx, python, xlsx
- **License**: NOASSERTION

### 한줄 요약
MinerU는 PDF, 이미지, DOCX, PPTX, XLSX 같은 복잡한 문서를 LLM·RAG·Agent 워크플로에 바로 넣을 수 있는 Markdown/JSON으로 변환하는 Python 기반 문서 파싱 엔진입니다.

### 주요 기능
- PDF, 이미지, DOCX, PPTX, XLSX 입력을 Markdown, JSON, 중간 표현 포맷으로 변환
- 수식은 LaTeX, 표는 HTML로 추출하고 제목·문단·목록·이미지 구조를 보존
- 스캔 문서, 손글씨, 다단 레이아웃, 깨진 PDF를 감지해 OCR 처리
- VLM + OCR dual engine으로 109개 언어 OCR 지원
- CLI, FastAPI, Gradio WebUI, REST API, Docker, MCP Server, LangChain/LlamaIndex/Dify 등과 연동

### 사용 시나리오
논문, 보고서, 계약서, 슬라이드, 스프레드시트 등 비정형 문서를 RAG 지식베이스로 만들거나, 사내 문서 검색·자동 요약·정보 추출 파이프라인을 구축할 때 유용합니다. Cursor, Claude Desktop, Windsurf 같은 AI Coding Tools에는 MCP Server로 붙일 수 있고, 대량 문서 처리는 `mineru-router`와 비동기 API로 멀티 GPU 환경에 배치할 수 있습니다.

### 기술 스택
주 언어는 Python이며 `mineru[all]` 패키지로 설치합니다. 백엔드는 `pipeline`, `vlm-engine`, `hybrid-engine`, `*-http-client`로 나뉘며, `vLLM`, `SGLang`, `LMDeploy` 같은 OpenAI API 호환 서버와 연동됩니다. Python 3.10~3.13, Linux/Windows/macOS를 지원하고, CPU 실행도 가능하지만 고정밀 VLM 계열은 GPU와 최소 8GB VRAM이 필요합니다.

### 주목 이유
GitHub Stars 69,418개 규모의 대형 문서 AI 프로젝트이며, 2026/06/18 3.4 release에서 `pipeline` 백엔드 OCR 모델을 `PP-OCRv6`로 업그레이드해 OmniDocBench v1.6 기준 OCR 정확도를 약 11% 개선했습니다. OCR 처리 속도도 약 100% 향상되어 대량 문서와 OCR-heavy 워크로드에서 실용성이 커졌습니다. 직전 3.3 release에서는 Hybrid `effort=medium`이 플랫폼별로 약 35%~220% 속도 개선을 제공했습니다.

### 실용성 평가
바로 써볼 수 있는 온라인 Web App, HuggingFace/ModelScope demo, CLI가 모두 있어 진입 장벽은 낮습니다. 정확도도 OmniDocBench v1.6 기준 `pipeline` 86.47, `hybrid` 95.39(high), `vlm` 95.30으로 높습니다. 다만 라이선스가 Apache 2.0 기반의 MinerU Open Source License에 추가 조건이 있는 형태라 상업 적용 전 검토가 필요하고, 복잡한 레이아웃·손글씨·비권장 환경에서는 결과 품질과 설치 호환성을 반드시 샘플 문서로 검증해야 합니다.

---

## 2. [NanmiCoder/MediaCrawler](https://github.com/NanmiCoder/MediaCrawler)

> 小红书笔记 | 评论爬虫、抖音视频 | 评论爬虫、快手视频 | 评论爬虫、B 站视频 ｜ 评论爬虫、微博帖子 ｜ 评论爬虫、百度贴吧帖子 ｜ 百度贴吧评论回复爬虫  | 知乎问答文章｜评论爬虫

- **Stars**: 52,713
- **Language**: Python
- **License**: NOASSERTION

### 한줄 요약
MediaCrawler는 小红书, 抖音, 快手, B站, 微博, 百度贴吧, 知乎 등 중국 주요自媒体 플랫폼의 게시물·영상·댓글 데이터를 수집하는 Python 기반 멀티플랫폼 크롤러입니다.

### 주요 기능
- 키워드 검색, 지정 게시물 ID, 지정 창작자 홈 기반 데이터 수집 지원
- 7개 플랫폼 모두에서 댓글 및 二级评论 수집 가능
- Playwright와 Chrome CDP 모드를 활용해 로그인 상태와 Cookie를 재사용
- CSV, JSON, JSONL, Excel, SQLite, MySQL 등 다양한 저장 방식 지원
- WebUI를 통해 플랫폼, 로그인 방식, 수집 타입, 로그 확인을 시각적으로 조작 가능

### 사용 시나리오
중국 소셜·콘텐츠 플랫폼의 공개 데이터를 기반으로 여론 분석, 댓글 분석, 콘텐츠 트렌드 조사, 경쟁 채널 모니터링, 연구용 데이터셋 구축을 할 때 유용합니다. 예를 들어 小红书 키워드 검색 결과와 댓글을 수집해 소비자 반응을 분석하거나, B站·抖音 영상 댓글을 모아 주제별 워드클라우드를 만들 수 있습니다.

### 기술 스택
주 언어는 Python이며, 브라우저 자동화에는 Playwright를 사용합니다. 기본 실행 방식은 기존 Chrome에 연결하는 CDP 모드로, Chrome 버전은 >=144를 요구합니다. 抖音과 知乎 등 일부 기능에는 Node.js >=16.0.0이 필요합니다. 패키지 관리는 uv 사용을 권장하며, WebUI는 `uvicorn api.main:app --port 8080 --reload`로 실행됩니다.

### 주목 이유
GitHub Stars가 52,713개에 달할 정도로 관심이 큰 프로젝트이며, 중국 주요 콘텐츠 플랫폼을 한 도구에서 폭넓게 다룬다는 점이 강점입니다. JS 역공학 없이 브라우저 로그인 상태와 JS 표현식을 활용해 서명 파라미터를 얻는 접근은 복잡한 크롤링 진입 장벽을 낮춥니다. Trendshift 배지도 포함되어 있어 최근 오픈소스 관심 흐름에서도 노출되고 있습니다.

### 실용성 평가
학습·연구 목적의 공개 데이터 수집 도구로는 즉시 활용성이 높습니다. 다만 README가 명시하듯 상업적 사용과 대규모 크롤링은 금지되어 있으며, 법적 책임은 사용자에게 있습니다. 라이선스 정보도 `NOASSERTION`으로 명확하지 않아 재사용 전 확인이 필요합니다. 또한 Pro 버전에 断点续爬, 多账号+IP代理池, Playwright 제거, Linux 지원 개선 등이 강조된 점을 보면 오픈소스 버전은 운영 안정성보다 학습용 성격이 더 강합니다.

---

## 3. [nylas/nylas-mail](https://github.com/nylas/nylas-mail)

> :love_letter: An extensible desktop mail app built on the modern web.  Forks welcome!

- **Stars**: 24,741
- **Language**: JavaScript
- **Topics**: babel, electron, email, flux, javascript, linux, macos, nylas-mail, productivity, react, windows
- **License**: MIT

### 한줄 요약
Nylas Mail은 Electron, React, Flux 기반으로 만든 확장 가능한 오픈소스 데스크톱 메일 클라이언트입니다.

### 주요 기능
- macOS, Linux, Windows를 겨냥한 크로스플랫폼 데스크톱 메일 앱
- 플러그인 시스템을 통해 Translate, Quick Replies, Emoji Keyboard, Phishing Detection 등 기능 확장
- CSS 기반 테마 구조로 Dark, Ubuntu, Taiga 및 다양한 커뮤니티 테마 적용 가능
- 로컬 client-sync와 cloud-* 패키지를 포함한 전체 메일 클라이언트/백엔드 소스 공개
- GitHub 관련 사이드바, PGP, Todoist, Evernote 등 커뮤니티 플러그인 생태계 지원

### 사용 시나리오
메일 클라이언트 자체를 바로 쓰기보다는 Electron 기반 생산성 앱 구조, React/Flux 플러그인 아키텍처, 테마 시스템, 메일 동기화 설계를 연구할 때 유용합니다. 데스크톱 앱을 확장 가능한 플랫폼으로 설계하려는 팀에게 참고 사례가 됩니다.

### 기술 스택
주 언어는 JavaScript이며 Stars는 24,741개입니다. 핵심 스택은 Electron, React, Flux이고, 개발 환경은 Node 6, npm, Redis를 전제로 합니다. 구조는 `isomorphic-core`, `client-app`, `client-sync`, `cloud-api`, `cloud-core`, `cloud-workers` 등 패키지형 모노레포에 가깝습니다. 클라우드 기능은 Redis, Postgres 등을 포함한 마이크로서비스 배포가 필요합니다.

### 주목 이유
Nylas Mail은 2015년에 오픈소스화되어 2017년까지 유지된 프로젝트로, 현재 레포지토리는 archived 상태이며 더 이상 공식 유지보수되지 않습니다. 그럼에도 Electron 앱을 플러그인 가능한 플랫폼으로 만든 초기 대표 사례이고, Mailspring 및 Nylas Mail Lives 같은 fork로 영향이 이어진다는 점에서 역사적 가치가 큽니다.

### 실용성 평가
최신 메일 클라이언트로 즉시 채택하기에는 부적합합니다. Node 6 기반이고 공식 지원이 중단되었으며, Snooze, Send Later 같은 일부 기능은 cloud-* 인프라를 직접 운영해야 합니다. 실사용 목적이라면 README가 권장하듯 Mailspring 같은 활발한 fork를 검토하는 편이 낫고, 이 저장소는 아키텍처 학습과 레거시 Electron/React 앱 분석용으로 보는 것이 적절합니다.

---

## 4. [IceWhaleTech/CasaOS](https://github.com/IceWhaleTech/CasaOS)

> CasaOS - A simple, easy-to-use, elegant open-source Personal Cloud system.

- **Stars**: 34,718
- **Language**: Go
- **Topics**: casaos, docker, golang, home-automation, home-cloud, home-server, iot, raspberry, self-hosted, vuejs
- **License**: Apache-2.0

### 한줄 요약
CasaOS는 집 안의 서버, Raspberry Pi, NUC, ZimaBoard 등을 개인 클라우드로 쉽게 운영하게 해주는 Go 기반 open-source Personal Cloud 시스템입니다.

### 주요 기능
- 홈 서버 환경에 맞춘 직관적인 UI 제공
- Nextcloud, HomeAssistant, AdGuard, Jellyfin, *arr 계열 앱을 App Store에서 one-click 설치
- Docker 생태계의 100,000개 이상 앱 설치 지원
- 드라이브와 파일을 시각적으로 관리하는 WYSIWYG 방식 제공
- 리소스 사용량, 앱 상태 등을 보여주는 system/app widgets 지원

### 사용 시나리오
CasaOS는 NAS나 홈 서버를 직접 운영하고 싶지만 Linux, Docker, 네트워크 설정에 익숙하지 않은 사용자에게 적합합니다. 오래된 PC, Raspberry Pi, Intel NUC, ZimaBoard에 설치해 개인 파일 저장소, 미디어 서버, 홈 자동화 허브, 광고 차단 DNS, self-hosted 앱 플랫폼으로 활용할 수 있습니다. 소규모 팀이나 크리에이터가 SaaS 비용을 줄이고 데이터를 직접 소유하려는 경우에도 유용합니다.

### 기술 스택
주요 언어는 Go이며, 토픽 기준으로 Docker, Vue.js, home-server, IoT, self-hosted 생태계와 밀접합니다. amd64/x86-64, arm64, armv7을 지원하고 Debian 12, Ubuntu Server 20.04, Raspberry Pi OS에서 공식 테스트되었습니다. 설치는 `curl -fsSL https://get.casaos.io | sudo bash` 같은 one-liner 방식입니다.

### 주목 이유
CasaOS는 GitHub Stars 34,718개를 기록한 성숙한 홈 클라우드 프로젝트입니다. 개인 데이터 소유권, edge computing, 저가형 개인 서버, self-hosted AI assistant 흐름이 강해지면서 “집 안의 클라우드” 수요와 잘 맞습니다. 특히 Docker 앱을 비전문가도 쉽게 설치하게 만드는 접근이 최근 홈랩·개인 인프라 트렌드와 연결됩니다.

### 실용성 평가
Apache-2.0 라이선스, 활발한 커뮤니티, Discord와 GitHub Discussions, 15명의 all-contributors 표기가 있어 실제 사용 기반은 탄탄합니다. Debian 12가 권장 환경이고 Ubuntu, Raspberry Pi OS도 테스트되어 즉시 도입 가능성이 높습니다. 다만 Alpine, OpenWrt, ArchLinux는 “Not Fully Tested Yet”로 표시되어 운영 안정성이 중요한 환경에서는 공식 지원 OS를 쓰는 편이 안전합니다.

---

## 5. [rowboatlabs/rowboat](https://github.com/rowboatlabs/rowboat)

> Open-source AI coworker, with memory

- **Stars**: 15,056
- **Language**: TypeScript
- **Topics**: agents, agents-sdk, ai, ai-agents, ai-agents-automation, chatgpt, claude-code, claude-cowork, generative-ai, llm, multiagent, opeani, open-source, orchestration, productivity
- **License**: Apache-2.0

### 한줄 요약
Rowboat은 이메일·회의록·메모를 로컬 Markdown 지식 그래프로 축적하고, 그 맥락을 바탕으로 문서 작성·회의 준비·업무 실행을 돕는 오픈소스 AI coworker입니다.

### 주요 기능
- Gmail, Google Calendar, Rowboat meeting notes, Fireflies에서 업무 맥락 수집
- Obsidian-compatible Markdown vault에 장기 지식 그래프 저장
- 회의 준비, 이메일 초안, 문서·PDF deck 생성 지원
- Live notes로 사람·회사·주제·시장 동향을 자동 추적
- Ollama, LM Studio, hosted model 등 BYO model 구성 지원
- MCP와 Composio.dev를 통해 Slack, Linear/Jira, GitHub, Exa 등 외부 도구 확장

### 사용 시나리오
분기 로드맵 발표 자료를 만들거나, 특정 인물과의 회의 전에 과거 결정·미해결 질문·관련 이메일 스레드를 요약해야 할 때 유용합니다. 업무 중 생긴 결정사항과 follow-up을 Markdown vault에 남기고, 이후 이메일 작성이나 문서 생성 시 같은 맥락을 반복 설명하지 않고 활용할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 Apache-2.0 라이선스입니다. 핵심 구조는 local-first desktop AI assistant에 가깝고, 지식 저장소는 plain Markdown과 backlinks를 사용하는 Obsidian-compatible vault입니다. Google 연동, Deepgram 음성 입력, ElevenLabs 음성 출력, Exa web search, MCP server, Composio tools를 선택적으로 붙일 수 있습니다.

### 주목 이유
Rowboat은 현재 GitHub Stars 15,056개를 기록하고 있으며, “Open-source AI coworker, with memory”라는 방향성이 최근 AI agent와 personal knowledge graph 흐름에 잘 맞습니다. 단순 RAG 검색이 아니라 시간이 지날수록 누적되는 장기 업무 기억을 로컬에서 관리한다는 점이 차별점입니다.

### 실용성 평가
Mac/Windows/Linux용 다운로드가 제공되어 바로 시도할 수 있고, 데이터가 로컬 Markdown으로 저장되어 투명성과 이식성이 좋습니다. 다만 Gmail/Calendar 설정, 음성·검색·외부 도구용 API key, MCP 구성 등은 사용 목적에 따라 별도 설정이 필요합니다. 개인 생산성 도구로는 실용성이 높지만, 조직 단위 배포 전에는 보안 정책과 Google OAuth 설정을 검토해야 합니다.

---
