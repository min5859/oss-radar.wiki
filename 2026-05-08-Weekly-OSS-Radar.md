# Weekly OSS Radar - 2026-05-08

> Auto-generated on 2026-05-08 09:03 KST

---

## 1. [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)

> 利用AI大模型，一键生成高清短视频 Generate short videos with one click using AI LLM.

- **Stars**: 56,888
- **Language**: Python
- **Topics**: ai, automation, chatgpt, moviepy, python, shortvideo, tiktok
- **License**: MIT

### 한줄 요약
주제나 키워드 하나만 입력하면 AI가 스크립트·영상 소재·자막·배경음악을 자동 생성해 고화질 숏폼 영상을 원클릭으로 만들어주는 Python 기반 자동화 도구.

---

### 주요 기능
- **AI 스크립트 자동 생성**: 주제 키워드만 입력하면 LLM이 영상 대본을 작성; 직접 커스텀 입력도 지원
- **멀티 LLM 연동**: OpenAI, DeepSeek, Google Gemini, Moonshot, Azure, Ollama 등 12개 이상 LLM 프로바이더 지원
- **자동 자막·TTS**: edge(빠름) / whisper-large-v3(고품질) 두 가지 자막 생성 방식과 다국어 음성 합성(Azure TTS 포함) 실시간 미리듣기
- **무료 고화질 소재 자동 수집**: 저작권 없는 영상 소재 자동 다운로드, 로컬 소재 사용도 가능; 9:16(1080×1920) · 16:9(1920×1080) 출력 지원
- **Web UI + REST API 이중 인터페이스**: Streamlit 기반 웹 대시보드와 FastAPI 기반 API 서버(Swagger 문서 제공), 배치 생성 지원

---

### 사용 시나리오
- TikTok·YouTube Shorts·Instagram Reels용 숏폼 콘텐츠를 대량으로 반자동 제작해야 하는 1인 크리에이터
- 마케팅 팀이 제품 소개·이벤트 홍보 영상을 빠르게 여러 버전으로 A/B 테스트할 때
- 뉴스·블로그 글을 영상 콘텐츠로 자동 변환해 멀티채널 배포하는 미디어 스타트업
- 교육 플랫폼에서 주제별 강의 예고편을 자동으로 생성·업로드하는 파이프라인 구축

---

### 기술 스택
- **언어**: Python 3.11 (uv 의존성 관리, `pyproject.toml` + `uv.lock`)
- **핵심 라이브러리**: MoviePy(영상 편집), faster-whisper(로컬 자막), Streamlit(Web UI), FastAPI(API 서버), ImageMagick(자막 렌더링), ffmpeg(인코딩)
- **아키텍처**: MVC 구조; Web UI와 API 서버가 분리된 이중 인터페이스 — Streamlit(:8501), FastAPI(:8080)
- **배포**: Docker Compose 원클릭 배포, Windows 일괄 실행 패키지, Google Colab 노트북 제공
- **하드웨어**: GPU 없이도 동작(클라우드 LLM+TTS 사용 시); GPU 4GB+ 권장(로컬 whisper 및 배치 처리)

---

### 주목 이유
GitHub Stars **56,888개**로 Trendshift 인기 저장소에 등재될 만큼 폭발적 성장을 기록했다. 숏폼 영상 플랫폼(TikTok, YouTube Shorts)이 전 세계 콘텐츠 소비의 중심으로 부상하면서 "영상 자동화" 수요가 급증한 시점과 정확히 맞물렸다. DeepSeek 등 저비용 중국산 LLM의 부상으로 API 비용 없이도 로컬에서 완전 자동화 파이프라인 구성이 가능해진 것도 재주목 계기로 작용하고 있다.

---

### 실용성 평가
- **성숙도**: v1.2.6 릴리스, MIT 라이선스, Docker 배포 지원, 문서화 충실 — 프로덕션 실험 투입 수준
- **즉시 사용 가능성**: Windows 일괄 실행 패키지와 Google Colab 노트북 덕분에 개발 환경 없이도 10분 내 체험 가능
- **주의점**: ① ImageMagick 보안 정책·ffmpeg 경로 설정 등 초기 환경 구성 오류가 잦다 ② whisper-large-v3 모델 약 3GB 별도 다운로드 필요 ③ 영상 소재 API(Pexels 등) 키 발급 필수 ④ 경로에 한글·공백 포함 시 오류 발생 주의

---

## 2. [docling-project/docling](https://github.com/docling-project/docling)

> Get your documents ready for gen AI

- **Stars**: 59,352
- **Language**: Python
- **Topics**: ai, convert, document-parser, document-parsing, documents, docx, html, markdown, pdf, pdf-converter, pdf-to-json, pdf-to-text, pptx, tables, xlsx
- **License**: MIT

### 한줄 요약
PDF, DOCX, PPTX 등 다양한 문서 형식을 AI 파이프라인에 바로 투입할 수 있는 구조화된 데이터로 변환해주는 오픈소스 문서 파싱 라이브러리.

---

### 주요 기능
- **다형식 문서 파싱**: PDF, DOCX, PPTX, XLSX, HTML, LaTeX, WAV/MP3, WebVTT, 이미지(PNG/TIFF/JPEG) 등 사실상 모든 비정형 문서 포맷 지원
- **고급 PDF 이해**: 페이지 레이아웃, 읽기 순서, 표 구조, 수식, 차트(막대·파이·꺾은선) 자동 인식 및 구조화
- **다양한 출력 형식**: Markdown, HTML, JSON, DocTags(arXiv 논문 형식) 등 다운스트림 용도에 맞춘 내보내기
- **LLM 프레임워크 네이티브 연동**: LangChain, LlamaIndex, Crew AI, Haystack과 플러그앤플레이 통합, MCP 서버도 제공
- **완전 로컬 실행**: 에어갭 환경·민감 데이터 처리를 위한 오프라인 모드 및 OCR 지원

---

### 사용 시나리오
- **RAG 파이프라인 구축**: 사내 PDF 매뉴얼·계약서를 Markdown/JSON으로 변환하여 벡터 DB에 인덱싱
- **금융 보고서 자동 분석**: XBRL 재무 보고서 파싱 후 LLM으로 요약·비교 분석
- **회의록·강의 자료 처리**: WebVTT 자막 파일이나 MP3 음성을 텍스트로 변환 후 요약
- **특허·논문 데이터 파이프라인**: USPTO 특허 XML, JATS 학술 논문 스키마 직접 파싱

---

### 기술 스택
- **언어**: Python 3.10 이상 (3.9 지원은 v2.70.0에서 종료)
- **주요 의존성**: Pydantic v2, 패키지 관리는 `uv`, 린팅은 `ruff`
- **AI 모델**: IBM의 GraniteDocling(258M 파라미터 VLM), ASR 모델, 자체 레이아웃 모델 **Heron**(신규 기본값)
- **아키텍처**: `DocumentConverter` 중심의 파이프라인 구조, CLI와 Python API 동시 제공, MCP 서버 내장
- **플랫폼**: macOS·Linux·Windows, x86_64·arm64 모두 지원

---

### 주목 이유
- **59,000+ stars**로 문서 파싱 카테고리에서 사실상 표준 라이브러리 지위 확보
- RAG·에이전틱 AI 붐과 맞물려 "PDF를 LLM에 어떻게 먹이느냐" 문제의 가장 완성도 높은 솔루션으로 부상
- IBM Research Zurich 출신의 프로젝트가 **LF AI & Data Foundation** 공식 프로젝트로 편입되며 거버넌스 신뢰도 상승
- 최근 MCP 서버 지원 추가로 Claude, Cursor 등 AI 에디터와의 통합이 쉬워져 재조명

---

### 실용성 평가
**즉시 사용 가능**, `pip install docling` 한 줄로 설치되며 CLI도 제공하여 진입 장벽이 낮다. arXiv 논문 기반 기술 보고서(2408.09869)가 공개되어 있어 내부 동작 원리 검증도 가능하다. 다만 VLM 파이프라인(`--pipeline vlm`) 사용 시 GPU 메모리와 추론 시간 비용이 상당하며, 복잡한 수식·화학 구조 인식은 아직 "Coming soon" 상태다. 프로덕션 수준의 PDF 파이프라인이 필요한 팀에게는 현시점 최선의 오픈소스 선택지.

---

## 3. [mem0ai/mem0](https://github.com/mem0ai/mem0)

> Universal memory layer for AI Agents

- **Stars**: 55,018
- **Language**: Python
- **Topics**: agents, ai, ai-agents, application, chatbots, chatgpt, genai, llm, long-term-memory, memory, memory-management, python, rag, state-management
- **License**: Apache-2.0

### 한줄 요약
AI 에이전트와 챗봇에 장기 기억(long-term memory) 기능을 부여하는 범용 메모리 레이어 라이브러리.

---

### 주요 기능
- **다층 메모리 관리**: 사용자(User), 세션(Session), 에이전트(Agent) 단위로 상태를 독립적으로 저장·관리
- **멀티 시그널 검색**: 시맨틱 검색 + BM25 키워드 매칭 + 엔티티 링킹을 병렬 융합하는 하이브리드 검색
- **신규 알고리즘 (2026년 4월)**: 단일 LLM 호출로 메모리를 추출하는 ADD-only 방식 도입, LoCoMo 91.6점 / LongMemEval 93.4점 달성
- **세 가지 배포 모드**: 로컬 라이브러리(`pip install mem0ai`), 셀프 호스팅(Docker), 클라우드 플랫폼(app.mem0.ai) 중 선택 가능
- **광범위한 통합**: LangGraph, CrewAI, Claude Code, Cursor 등 주요 AI 개발 도구와 연동 지원

---

### 사용 시나리오
- **고객 지원 챗봇**: 이전 문의 이력과 사용자 선호도를 기억해 반복 설명 없이 맥락 유지
- **개인화 AI 어시스턴트**: 대화가 축적될수록 사용자 취향(다크 모드, vim 설정 등)을 학습해 맞춤 응답
- **의료·헬스케어**: 환자 선호도와 과거 상담 이력을 저장해 지속적인 케어 제공
- **자율 에이전트 파이프라인**: 에이전트가 수행한 액션을 사실(fact)로 저장해 다음 실행 시 참조

---

### 기술 스택
- **언어**: Python (주), TypeScript/JavaScript (npm SDK 제공)
- **임베딩 모델**: 기본값 `text-embedding-3-small` (OpenAI), 하이브리드 검색 최적화 시 Qwen 600M 이상 권장
- **LLM**: 기본값 `gpt-5-mini` (OpenAI), 다양한 LLM 교체 지원
- **NLP 확장**: spaCy (`en_core_web_sm`) 기반 엔티티 추출 및 BM25 키워드 검색
- **아키텍처 특징**: 단일 패스(single-pass) 메모리 추출, 에이전틱 루프 없이 1회 LLM 호출로 처리 완료

---

### 주목 이유
55,000개 이상의 GitHub Star를 보유한 Y Combinator S24 출신 프로젝트로, 2026년 4월 새 메모리 알고리즘 발표가 큰 화제를 모았다. 기존 대비 LoCoMo +20점, LongMemEval +26점이라는 대폭 향상된 벤치마크 수치와 함께 arXiv 논문도 공개되어 학술·산업 양쪽에서 주목받고 있다. 특히 1M~10M 토큰 규모의 프로덕션 환경 평가(BEAM)를 공개 벤치마크로 제시한 점이 차별화 요소다.

---

### 실용성 평가
**즉시 사용 가능**. `pip install mem0ai` 한 줄로 로컬 테스트가 가능하며, 예제 코드가 간결해 기존 OpenAI 기반 프로젝트에 빠르게 통합할 수 있다. 클라우드 플랫폼은 운영 부담 없이 프로덕션 투입이 가능하고, Docker 기반 셀프 호스팅도 지원해 데이터 주권이 중요한 환경에도 적합하다. 다만, 하이브리드 검색의 전체 성능을 끌어내려면 spaCy 모델 다운로드와 고성능 임베딩 모델 설정이 필요하며, 신규 알고리즘(v3)으로 마이그레이션 시 공식 가이드 확인이 필수다. Apache-2.0 라이선스로 상업적 활용에 제약이 없다.

---

## 4. [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)

> omo; the best agent harness - previously oh-my-opencode

- **Stars**: 56,440
- **Language**: TypeScript
- **Topics**: ai, ai-agents, amp, anthropic, chatgpt, claude, claude-code, claude-skills, cursor, gemini, ide, openai, opencode, orchestration, tui, typescript
- **License**: NOASSERTION

### 한줄 요약
OpenCode 기반의 멀티 AI 에이전트 오케스트레이션 플러그인으로, Claude, GPT, Gemini, Kimi 등 여러 모델을 단일 워크플로에서 협력시켜 코딩 작업을 자동화한다.

---

### 주요 기능

- **`ultrawork` 명령어**: 한 단어 입력으로 Sisyphus, Hephaestus, Prometheus 등 전문 에이전트 팀 전체가 병렬 가동되며, 완료 판정 전까지 자동으로 재시도
- **Hash-Anchored Edit Tool (Hashline)**: 각 코드 라인에 `LINE#ID` 형태의 콘텐츠 해시를 부여해 수정 전 파일 변경 여부를 검증. 실험 결과 편집 성공률 6.7% → 68.3% 향상
- **LSP + AST-Grep 통합**: `lsp_rename`, `lsp_diagnostics`, 25개 언어 AST 패턴 기반 리팩토링을 에이전트가 직접 수행
- **Skill-Embedded MCP**: Exa(웹 검색), Context7(공식 문서), Grep.app(GitHub 코드 검색) 등 MCP 서버를 태스크 범위에 맞게 온디맨드 기동하여 컨텍스트 창 낭비 방지
- **`/init-deep`**: 프로젝트 디렉터리 계층 전반에 `AGENTS.md` 파일을 자동 생성해 에이전트가 범위별 컨텍스트를 자동 참조

---

### 사용 시나리오

- ESLint 경고 8,000건을 하루 만에 일괄 정리하는 것처럼 대규모 코드 품질 개선 작업
- 45,000줄짜리 Tauri 앱을 하룻밤 사이 SaaS 웹 앱으로 마이그레이션하는 대형 리팩토링
- Cursor 구독 없이 ChatGPT($20) + Kimi Code($19) + GLM($10) 구독 조합으로 Claude Code 수준의 에이전트 작업 대체
- 복잡한 기능 구현 시 Prometheus가 인터뷰 방식으로 요구사항을 정리한 후 코딩 착수

---

### 기술 스택

- **언어**: TypeScript (저자 본인은 TypeScript 비전문가이며 OpenCode로 99% 빌드)
- **베이스**: OpenCode 플러그인 아키텍처 위에 구축, `opencode.json` 플러그인 배열에 등록
- **지원 모델**: claude-opus-4-7, kimi-k2.6, glm-5.1, gpt-5.4, gpt-5.5 등 멀티 프로바이더
- **배포**: npm(`oh-my-opencode` / `oh-my-openagent` 이중 퍼블리시), CLI 바이너리 제공
- **부가 도구**: Tmux 통합, PostHog 익명 텔레메트리(비활성화 가능), JSONC 설정 파일

---

### 주목 이유

**⭐ 56,440 stars**로 AI 코딩 도구 분야에서 이례적인 성장세를 기록 중이다. Anthropic이 oh-my-openagent의 전신인 oh-my-opencode를 이유로 OpenCode를 차단했다는 주장([트윗 원문](https://x.com/thdxr/status/2010149530486911014))이 커뮤니티에서 화제가 됐으며, "Claude Code는 훌륭한 감옥"이라는 도발적 문구가 벤더 종속 탈피 움직임과 맞물려 확산됐다. GPT-5.4/5.5, Kimi K2.6 등 2025~2026년 신규 모델을 빠르게 통합해 최신 모델 성능 경쟁을 실시간으로 반영한다는 점도 주목 요인이다.

---

### 실용성 평가

**즉시 사용 가능하나 진입 장벽 존재.** OpenCode 설치가 전제 조건이며, 모델 설정(어떤 구독을 쓸지)을 처음 구성할 때 약간의 학습이 필요하다. 단, 설치 자체는 LLM 에이전트에 설치 가이드 URL을 붙여넣는 방식으로 자동화되어 있다. npm 패키지명이 `oh-my-opencode`에서 `oh-my-openagent`로 전환 중인 과도기여서 설정 파일명 혼용에 주의해야 한다. 기본 텔레메트리가 활성화되어 있으므로 프라이버시에 민감한 환경에서는 `OMO_SEND_ANONYMOUS_TELEMETRY=0` 설정이 필수다. Google, Microsoft, Vercel 등 대형 기업 사용자 사례가 명시되어 있어 성숙도는 상당 수준이지만, 라이선스가 SUL-1.0(비표준)이므로 상업적 용도 도입 전 확인이 필요하다.

---

## 5. [MemPalace/mempalace](https://github.com/MemPalace/mempalace)

> The best-benchmarked open-source AI memory system. And it's free.

- **Stars**: 51,464
- **Language**: Python
- **Topics**: ai, chromadb, llm, mcp, memory, python
- **License**: MIT

### 한줄 요약
대화 내용을 원문 그대로 저장·검색하는 로컬 우선(local-first) AI 메모리 시스템으로, API 키 없이 96.6% 검색 재현율을 달성한 오픈소스 프로젝트.

---

### 주요 기능
- **원문 보존 저장**: 요약·추출·패러프레이징 없이 대화 내용을 그대로 저장하며, 의미 기반 시맨틱 검색으로 재현
- **구조화된 인덱스**: palace(전체) → wing(인물·프로젝트) → room(토픽) → drawer(원본 콘텐츠) 계층으로 검색 범위를 좁힐 수 있음
- **플러그인 가능한 백엔드**: 기본값은 ChromaDB이며, `base.py` 인터페이스만 구현하면 다른 벡터 스토어로 교체 가능
- **29개 MCP 도구**: palace 읽기/쓰기, 지식 그래프 연산, 에이전트 다이어리 관리를 MCP 프로토콜로 노출
- **지식 그래프**: SQLite 기반 시간적 엔티티-관계 그래프(유효 기간 창, 타임라인 지원) 내장

---

### 사용 시나리오
- **Claude Code 세션 지속성**: 30일 세션 만료 전 대화 전체를 palace에 저장하고, 다음 세션에서 `wake-up` 명령으로 컨텍스트 복원
- **프로젝트 지식 누적**: 코드베이스를 `mine` 명령으로 인덱싱해 "왜 GraphQL로 전환했는가" 같은 맥락 질문에 즉답
- **멀티 에이전트 메모리 공유**: 각 전문 에이전트에 독립적인 wing과 diary를 부여해 상호 디스커버리 가능
- **오프라인 RAG 파이프라인**: 외부 API 없이 로컬 임베딩 모델만으로 완결된 검색 증강 생성 구현

---

### 기술 스택
- **언어**: Python 3.9+
- **벡터 스토어**: ChromaDB (기본값, 교체 가능)
- **지식 그래프 스토리지**: SQLite
- **임베딩**: 로컬 모델 (~300 MB), API 불필요
- **프로토콜**: MCP (Model Context Protocol) — Claude Code, Gemini CLI 등 호환 도구 지원
- **설치**: `pip install mempalace` 단일 명령, 버전 3.3.3

---

### 주목 이유
Claude Code 세션이 30일 후 만료된다는 사실이 커뮤니티에 재조명되면서 "AI 메모리 지속성" 문제가 부각됐고, MemPalace가 그 해결책으로 급부상했다. 51,464개 star는 수일 내 급등한 수치로 추정되며, MCP 생태계 확산과 맞물려 로컬 AI 에이전트 인프라 수요가 높아진 트렌드와 정확히 맞닿아 있다. LongMemEval 기준 raw 96.6% (R@5)는 외부 API·LLM 없이 달성한 수치로, 벤치마크 재현 명령까지 저장소에 포함해 신뢰도를 높였다.

---

### 실용성 평가
- **즉시 사용 가능**: `pip install` 후 3개 명령으로 동작하는 낮은 진입 장벽
- **성숙도**: v3.3.3, MIT 라이선스, 벤치마크·CHANGELOG·CONTRIBUTING 문서 완비로 프로덕션 근접 수준
- **주의점**: 공식 도메인 외 `mempalace.tech` 등 사칭 사이트가 존재해 악성코드 배포 위험이 있으므로 GitHub/PyPI 공식 경로로만 설치할 것. 로컬 디스크에 전체 대화가 원문 저장되므로 민감 정보 포함 여부를 사전 검토해야 하며, 기본 임베딩 모델 다운로드(~300 MB)와 ChromaDB 초기 설정 비용이 발생한다.

---
