# Weekly OSS Radar - 2026-08-27

> Auto-generated on 2026-08-27 05:02 KST

---

## 1. [browser-use/browser-use](https://github.com/browser-use/browser-use)

> 🌐 Make websites accessible for AI agents. Automate tasks online with ease.

- **Stars**: 110,856
- **Language**: Python
- **Topics**: ai-agents, ai-tools, browser-automation, browser-use, llm, playwright, python
- **License**: MIT

### 한줄 요약
Browser Use는 LLM 기반 AI agent가 사람처럼 웹페이지를 열고 클릭·입력·양식 작성·데이터 추출을 수행하도록 지원하는 Python 브라우저 자동화 프레임워크입니다.

### 주요 기능
- 자연어로 작업을 지시하면 페이지 탐색, 버튼 클릭, 텍스트 입력, 양식 제출 등을 자동 실행합니다.
- 웹사이트에서 구조화된 데이터를 추출해 CSV 등으로 내보낼 수 있습니다.
- OpenAI, Anthropic, Google 및 자체 `bu-*` 모델을 지원하며 원하는 LLM을 선택할 수 있습니다.
- 사용자 정의 도구, 시스템 프롬프트, 구조화 출력과 세밀한 브라우저 제어를 제공합니다.
- Cloud 환경에서는 프록시 순환, CAPTCHA 대응, 영구 파일시스템·메모리, 1,000개 이상의 연동을 지원합니다.

### 사용 시나리오
채용 지원서 자동 작성, 상품 가격 비교, 웹 데이터 수집, 반복적인 모니터링, 웹 서비스 QA 등에 적합합니다. 일회성 작업은 CLI skill로 처리하고, 예약 실행·병렬 수집이나 제품 내 기능처럼 반복 가능한 자동화는 Python 라이브러리로 구현할 수 있습니다.

### 기술 스택
주 언어는 Python이며 Python 3.11 이상에서 `pip` 또는 `uv`로 설치합니다. 비동기 `Agent` 실행 구조를 사용하고 Playwright 기반 브라우저 자동화와 LLM의 의사결정을 결합합니다. 로컬 오픈소스 실행과 REST API 기반 완전 관리형 Cloud 방식을 모두 제공하며 라이선스는 MIT입니다.

### 주목 이유
110,856 Stars를 확보한 대표적인 AI browser agent 프로젝트로, 생성형 AI가 대화형 답변을 넘어 실제 웹 작업을 수행하는 흐름과 맞닿아 있습니다. 공개 벤치마크는 실제 브라우저 작업 100개를 다루며, 장기 웹 작업 200개를 평가하는 Odysseys leaderboard에서 평균 87.4%로 1위를 기록했다고 소개합니다. 자체 최적화 모델은 일반 모델보다 평균 3~5배 빠른 작업 완료를 표방합니다.

### 실용성 평가
문서와 예제가 충실하고 설치 절차가 간단해 PoC나 개인 자동화에는 즉시 활용하기 좋습니다. 다만 LLM API 비용과 결과의 비결정성, 로그인 정보 보호, 사이트 이용약관을 고려해야 합니다. CAPTCHA·탐지 회피와 대규모 병렬 실행은 로컬 구성보다 유료 Cloud 의존도가 높으며, 중요한 제출·결제 작업에는 사람의 최종 확인 절차가 필요합니다.

---

## 2. [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)

> Turn any AI agent into an AI Scientist. The #1 Agent Skills library for science, used by 175,000+ scientists worldwide. 163 ready-to-use validated skills plus 100+ scientific databases covering biology, chemistry, medicine, and drug discovery. Compatible with Cursor, Claude Code, Codex, Pi, Antigravity, and the open Agent Skills standard.

- **Stars**: 34,665
- **Language**: Python
- **Topics**: agent-skills, ai-scientist, bioinformatics, chemoinformatics, claude, claude-skills, claudecode, clinical-research, computational-biology, data-analysis, drug-discovery, genomics, materials-science, metabolomics, proteomics, scientific-computing, scientific-visualization
- **License**: MIT

### 한줄 요약
Scientific Agent Skills는 범용 AI 에이전트에 과학 데이터 조회·분석·시각화·문서화 능력을 추가하는 오픈소스 연구용 스킬 라이브러리입니다.

### 주요 기능
- 생물정보학, 신약 개발, 임상 연구, 재료과학 등 163개 과학·연구 스킬 제공
- PubChem, ChEMBL, UniProt, COSMIC 등 100개 이상의 과학 데이터베이스 연동
- RDKit, Scanpy, scikit-learn, PyTorch Lightning 등 70개 이상의 Python 패키지별 검증된 워크플로 제공
- Cursor, Claude Code, Codex, Gemini CLI 등 Agent Skills 표준 지원 도구와 호환
- 스킬별 `SKILL.md`, 코드 예제, 참조 자료 및 스크립트 테스트 제공

### 사용 시나리오
EGFR 억제제 후보 탐색, 단일세포 RNA-seq 분석, 다중 오믹스 바이오마커 발굴, 분자 도킹, 변이 근거 검토, 논문 조사와 연구 보고서 작성 같은 복합 작업을 AI 에이전트에 맡길 때 유용합니다. `npx skills add`나 `gh skill install`로 전체 또는 특정 스킬만 설치할 수 있으며, 데이터가 민감하다면 K-Dense BYOK를 통해 로컬 연구 환경을 구성할 수 있습니다.

### 기술 스택
주요 언어는 Python이며 저장소 도구는 Python 3.13 이상과 `uv`를 요구합니다. Agent Skills 및 Agent Plugins 1.0.0 규격을 따르는 `plugin.json`·`skills/` 구조이고, 개별 스킬이 외부 API와 과학 패키지를 조합합니다. CI에서 구조 검사, 링크 확인, 스크립트 테스트와 보안 스캔을 수행하며 라이선스는 MIT, 현재 표기 버전은 2.64.0입니다.

### 주목 이유
GitHub Star 34,665개와 전 세계 175,000명 이상의 과학자 사용을 내세울 만큼 채택 규모가 큽니다. 특정 에이전트 전용이던 구성을 개방형 표준으로 확장하고, 40개 이상의 모델을 선택할 수 있는 K-Dense BYOK까지 공개해 로컬 AI 과학자 생태계라는 최근 흐름에 부합합니다.

### 실용성 평가
문서와 설치 경로가 잘 갖춰져 있어 연구 보조 업무에는 즉시 적용하기 좋습니다. 다만 README 안에서 전체 스킬 수가 161개와 163개로 혼재하므로 버전별 구성을 확인해야 합니다. 커뮤니티 스킬은 임의 코드 실행과 외부 전송 위험이 있어 필요한 항목만 설치하고 `SKILL.md`와 보안 보고서를 검토해야 합니다. 특히 임상·의료 결과는 연구용 초안으로만 사용하고 전문가 검증을 거쳐야 합니다.

---

## 3. [agentrhq/webcmd](https://github.com/agentrhq/webcmd)

> The Browser Infra that learns and cuts token spend by upto 90%

- **Stars**: 1,579
- **Language**: JavaScript
- **Topics**: ai-agents, browser-automation, browser-use, cli, developer-tools, playwright, self-learning-ai
- **License**: Apache-2.0

### 한줄 요약
Webcmd는 웹 탐색 경험을 재사용 가능한 명령으로 학습·컴파일해 AI agent의 브라우저 자동화 비용과 불확실성을 줄이는 self-learning browser infra입니다.

### 주요 기능
- 실제 브라우저에서 탐색·클릭·입력·데이터 추출·네트워크 호출 캡처를 수행합니다.
- 관찰한 페이지, 상태, 작업 흐름, API, 실패 요인과 fallback 경로를 sitemap memory로 축적합니다.
- 반복 작업을 구조화된 출력을 제공하는 `webcmd <site>` CLI adapter로 변환합니다.
- Profile을 cookie jar로 사용하고, 독립된 Session을 통해 여러 agent의 병렬 작업을 지원합니다.
- 기존 adapter를 확장해 충분히 안정화된 작업을 최소한의 탐색과 토큰으로 실행합니다.

### 사용 시나리오
Hacker News·Reddit·PubMed 자료 조사, X 북마크 수집, LinkedIn 메시지 요약, 쇼핑몰 가격·재고 비교처럼 반복적인 웹 작업에 적합합니다. 처음에는 Playwright-style 프로그램으로 사이트를 탐색하고, 이후 학습된 sitemap과 adapter command를 재사용해 같은 경로를 매번 다시 추론하지 않도록 만들 수 있습니다. 로그인 상태가 필요한 서비스는 이름이 지정된 Profile로 처리할 수 있습니다.

### 기술 스택
주 언어는 JavaScript이며 Node.js 20.6 이상이 필요합니다. npm의 `@agentrhq/webcmd` 패키지로 설치하고, 사이트별 기능은 plugin catalog에서 adapter를 별도로 검색·설치하는 구조입니다. 핵심 아키텍처는 live browser control, sitemap memory, CLI authoring, 기존 CLI 확장의 4단계 계층이며, 브라우저 실행에는 sandboxed Playwright-style code를 사용합니다. 라이선스는 Apache-2.0입니다.

### 주목 이유
현재 1,579 stars를 확보했으며, AI browser agent의 반복 탐색 비용을 최대 90% 줄인다는 방향성이 돋보입니다. 100개 과제로 구성된 BU Bench V1 비교에서 정확도 67%, 완료 과제당 추정 controller 비용 $0.255, 평균 9.8 agent turns를 기록해 비교 대상 중 가장 높은 정확도와 가장 낮은 비용·turn 수를 제시했습니다.

### 실용성 평가
로컬 CLI와 browser session, plugin 체계가 제공되어 즉시 시험할 수 있고 반복 업무일수록 효용이 큽니다. 다만 사이트별 adapter를 별도로 설치하거나 직접 보완해야 하며, 웹 UI 변경 시 command 수리가 필요할 수 있습니다. 벤치마크는 동일한 Pi controller·CloakBrowser 환경의 제한된 비교이므로 실제 비용 절감률은 작업에 따라 달라집니다. Webcmd Cloud는 아직 active development 단계로 안정적 운영 환경에는 신중한 검증이 필요합니다.

---

## 4. [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills)

> ConardLi's open-source Skills collection, featuring web design, knowledge retrieval, image generation, and more.

- **Stars**: 10,872
- **Language**: CSS
- **Topics**: agent, claude, gpt-image-2, rag, skills, web-design
- **License**: MIT

### 한줄 요약
Garden Skills는 Claude Code, Cursor, Codex 등 여러 AI 코딩 에이전트에서 재사용할 수 있는 실전형 Agent Skills 5종을 모은 MIT 라이선스 컬렉션입니다.

### 주요 기능
- `web-video-presentation`: Vite·React·TypeScript 기반 16:9 프레젠테이션 제작, 23개 테마와 TTS 연동 지원
- `web-design-engineer`: 6개 디자인 방향과 25개 스타일 레시피를 활용한 웹 UI 설계·검증
- `gpt-image-2`: 18개 시각 카테고리, 79개 프롬프트 템플릿, 160개 이상의 공개 사례 제공
- `kb-retriever`: Markdown·PDF·Excel 로컬 지식베이스를 최대 5회 탐색해 근거 중심 답변 생성
- `beautiful-article`: 다양한 원문을 10개 기사 유형과 11개 테마로 편집해 HTML 또는 PDF로 제작

### 사용 시나리오
AI 에이전트로 랜딩 페이지나 대시보드를 만들고, 발표 자료를 영상용 웹 화면으로 구성하거나, 이미지 생성 프롬프트를 표준화할 때 유용합니다. 사내 문서 검색, 보고서·튜토리얼의 읽기 좋은 기사 변환에도 활용할 수 있습니다.

### 기술 스택
주 언어 표시는 CSS이며, 각 Skill은 표준 `SKILL.md`와 선택적 `references`, `scripts`, `assets`로 구성됩니다. React, Vite, TypeScript, Babel, Python의 `pdfplumber`·`pandas`, OpenAI 호환 이미지 API와 다양한 TTS provider를 활용합니다. `npx skills`, Claude Code marketplace, Release ZIP, 수동 복사, Git submodule 설치를 지원합니다.

### 주목 이유
10,872 Stars를 확보했으며, Agent Skills를 특정 모델에 종속하지 않고 Claude Code·Cursor·Codex·Gemini CLI·OpenCode에서 재사용하려는 흐름과 맞닿아 있습니다. 단순 프롬프트 모음이 아니라 디자인 레시피, 실행 스크립트, 검증 절차까지 제공한다는 점이 차별점입니다.

### 실용성 평가
문서와 설치 경로가 잘 갖춰져 있어 즉시 시험할 수 있습니다. 주요 버전은 `web-design-engineer` v1.3.0, `web-video-presentation` v1.2.2, `gpt-image-2` v1.0.4이며, 일부는 초기 버전이므로 운영 환경에서는 Release ZIP과 SHA-256으로 버전을 고정하는 편이 안전합니다. 외부 API·CLI의 인증, 비용, 호환성도 사전에 확인해야 합니다.

---

## 5. [argilla-io/argilla](https://github.com/argilla-io/argilla)

> Argilla is a collaboration tool for AI engineers and domain experts to build high-quality datasets

- **Stars**: 5,085
- **Language**: Python
- **Topics**: active-learning, ai, annotation-tool, developer-tools, gpt-4, human-in-the-loop, langchain, llm, machine-learning, mlops, natural-language-processing, nlp, rlhf, text-annotation, text-labeling, weak-supervision, weakly-supervised-learning
- **License**: Apache-2.0

### 한줄 요약
Argilla는 AI 엔지니어와 도메인 전문가가 협업해 NLP·LLM·멀티모달 모델용 고품질 데이터셋을 구축하고 지속적으로 개선하는 오픈소스 데이터 주석 플랫폼입니다.

### 주요 기능
- 텍스트 분류, NER, RAG 평가, preference tuning, text-to-image 등 다양한 AI 작업의 human feedback 수집
- 필터, AI 피드백 제안, semantic search를 활용한 효율적인 데이터 탐색·라벨링
- Python SDK와 UI를 결합한 데이터셋 생성, 레코드 등록, 주석 워크플로우 제공
- human-in-the-loop 기반의 지속적 평가와 모델 개선 지원
- Hugging Face Spaces를 통한 간편한 서버 배포 및 Hugging Face 생태계 연동

### 사용 시나리오
AI 팀이 도메인 전문가와 함께 고객 문의를 분류하거나 학습 데이터의 오류를 교정할 때 적합합니다. RAG 응답 평가, RLHF·DPO용 선호도 데이터 구축, 다중 레이블 분류 검증에도 활용할 수 있습니다. 실제로 Red Cross의 난민 요청 분류, Loris.ai의 고객 지원 모델 검증, Prolific의 연구 데이터 수집 등에 사용됐습니다.

### 기술 스택
주 언어는 Python이며 `pip install argilla`로 SDK를 설치합니다. Argilla Server와 API 기반 client-server 구조를 사용하고, `datasets` 라이브러리 및 Hugging Face Spaces와 연동됩니다. 데이터 필드·질문·가이드라인을 코드로 정의하는 programmatic workflow가 핵심입니다. 라이선스는 Apache-2.0입니다.

### 주목 이유
GitHub Star 5,085개를 확보한 검증된 프로젝트로, 생성형 AI 확산과 함께 데이터 품질, human-in-the-loop, RAG 평가, preference tuning의 중요성이 커진 흐름에 부합합니다. UltraFeedback 정제본과 Intel Orca DPO 데이터셋처럼 실제 모델 성능 개선 사례도 갖췄습니다.

### 실용성 평가
문서와 Python SDK, UI, 무료 Hugging Face Spaces 배포 경로가 제공돼 즉시 시험할 수 있으며 코드베이스도 성숙하고 안정적입니다. 다만 원저자들이 새로운 프로젝트로 이동해 신규 기능 개발은 중단됐고, 앞으로는 버그 수정과 패치 중심으로 유지됩니다. 장기 도입 전에는 유지보수 참여도, 보안 패치 속도, 자체 운영 역량을 확인하는 것이 좋습니다.

---
