# Weekly OSS Radar - 2026-05-11

> Auto-generated on 2026-05-11 09:04 KST

---

## 1. [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)

> 🪨 why use many token when few token do trick — Claude Code skill that cuts 65% of tokens by talking like caveman

- **Stars**: 57,475
- **Language**: JavaScript
- **Topics**: ai, anthropic, caveman, claude, claude-code, llm, meme, prompt-engineering, skill, tokens
- **License**: MIT

### 한줄 요약
Claude Code를 포함한 30개 이상의 AI 에이전트에서 출력 토큰을 평균 65% 절감하는 "원시인 말투" 프롬프트 압축 스킬.

---

### 주요 기능
- **다단계 압축 모드**: `lite`(군더더기 제거) · `full`(기본 원시인 말투) · `ultra`(전보체) · `wenyan`(한문체) 4가지 레벨 지원
- **caveman-compress**: `CLAUDE.md` 등 메모리 파일을 원시인 문체로 재작성해 입력 토큰도 평균 46% 절감
- **caveman-shrink**: MCP 미들웨어로 외부 MCP 서버의 tool description 자체를 압축
- **cavecrew**: 조사/빌드/리뷰 역할로 나뉜 서브에이전트 세트로 메인 컨텍스트 수명 연장
- **caveman-stats**: 세션별·누적 토큰 절약량과 USD 환산액을 실시간 집계, Claude Code 상태바에 표시

---

### 사용 시나리오
API 비용이 발생하는 Claude Code 헤비 유저가 `/caveman` 한 줄로 응답 토큰을 3분의 1 수준으로 줄일 때 가장 효과적이다. CI/CD 파이프라인에서 반복 실행되는 에이전트, 긴 `CLAUDE.md`를 매 세션 로드하는 팀, 또는 OpenClaw처럼 Slack·Telegram에 24시간 연결된 자동화 에이전트에서도 누적 절감 효과가 크다. 코드 설명이나 PR 리뷰처럼 장황한 자연어 응답이 많은 워크플로우에서 최대 87%까지 절감된 사례가 벤치마크에 기록되어 있다.

---

### 기술 스택
- **언어**: JavaScript (Node.js ≥ 18 필요)
- **설치 방식**: curl 원라이너(macOS/Linux/WSL) 또는 PowerShell(Windows), 약 30초 소요
- **지원 에이전트**: Claude Code, Codex, Gemini, Cursor, Windsurf, Cline, GitHub Copilot 외 30종 이상
- **아키텍처**: 에이전트별 스킬 파일(SKILL.md/CLAUDE.md)을 드롭하는 방식 + 세션 시작 시 훅으로 플래그 파일을 써서 자동 활성화. MCP 레이어(`caveman-shrink`)를 통한 tool description 압축도 지원

---

### 주목 이유
Star 57,475개를 기록하며 2026년 상반기 Claude Code 생태계에서 가장 빠르게 성장한 서드파티 스킬 중 하나다. 2026년 3월 arXiv 논문("Brevity Constraints Reverse Performance Hierarchies in Language Models")이 "간결한 응답 제약이 일부 벤치마크에서 정확도를 26포인트 향상"시킨다고 발표하면서 "토큰 절감 = 품질 저하"라는 통념에 반박하는 근거가 생겼다. API 과금 민감도가 높아지는 트렌드와 맞물려 밈적 접근(원시인 말투)이 바이럴 확산의 기폭제가 됐다.

---

### 실용성 평가
**즉시 사용 가능**: 설치는 원라이너 한 줄이고, Claude Code에서는 세션 자동 활성화까지 지원한다. 벤치마크는 실제 Claude API 토큰 카운트 기반이며 재현 스크립트(`benchmarks/`, `evals/`)도 공개되어 신뢰도가 높다. 다만 출력 토큰만 압축하므로 thinking/reasoning 토큰에는 효과 없고, 태스크 유형에 따라 절감률이 22~87%로 편차가 크다는 점은 감안해야 한다. MIT 라이선스로 상업 프로젝트 적용도 자유롭다.

---

## 2. [google-research/google-research](https://github.com/google-research/google-research)

> Google Research

- **Stars**: 37,875
- **Language**: Jupyter Notebook
- **Topics**: ai, machine-learning, research
- **License**: Apache-2.0

### 한줄 요약
Google Research가 발표한 AI·머신러닝 연구 프로젝트 코드를 하나의 모노레포에 집약한 공식 오픈소스 컬렉션.

---

### 주요 기능
- **다양한 연구 구현체 제공**: BERT, T5, MoCo 등 수백 개의 논문 구현 코드를 서브디렉터리 단위로 제공
- **데이터셋 공개**: CC BY 4.0 라이선스 하에 연구용 데이터셋을 동봉하여 재현 실험이 가능
- **Jupyter Notebook 기반 튜토리얼**: 주요 언어가 Jupyter Notebook인 만큼 인터랙티브한 실험·시연 환경 제공
- **Apache 2.0 소스 라이선스**: 상업적 용도를 포함한 자유로운 활용 허용
- **서브디렉터리 단위 독립 구조**: 필요한 프로젝트만 선택적으로 다운로드 가능해 거대한 레포 전체를 클론할 필요 없음

---

### 사용 시나리오
- 논문을 읽고 해당 연구의 공식 구현 코드를 바로 실행해보고 싶은 ML 연구자
- Google의 최신 AI 기법(예: 강화학습, NLP, 컴퓨터 비전)을 사내 프로젝트에 적용하려는 엔지니어
- 대학원·연구소에서 baseline 모델로 Google Research 코드를 참조해야 하는 경우
- Colab이나 Jupyter 환경에서 최신 딥러닝 실험을 빠르게 프로토타이핑하려는 개발자

---

### 기술 스택
| 항목 | 내용 |
|------|------|
| 주요 언어 | Jupyter Notebook, Python |
| 프레임워크 | TensorFlow, JAX, PyTorch (프로젝트마다 상이) |
| 의존성 | 서브디렉터리별 독립적인 `requirements.txt` 보유 |
| 아키텍처 | 수백 개 프로젝트가 독립적으로 공존하는 **모노레포** 구조 |
| 라이선스 | 소스 Apache-2.0 / 데이터셋 CC BY 4.0 |

레포 자체에는 중앙 빌드 시스템이 없으며, 각 서브 프로젝트가 독립적인 의존성과 실행 방법을 갖는다.

---

### 주목 이유
Stars **37,875개**를 보유한 이 레포는 Google DeepMind 통합 이후에도 Google Research 산하 논문들의 공식 릴리스 창구로 기능하고 있다. 2025~2026년 들어 Gemini 관련 부속 연구, 효율적 트랜스포머 아키텍처, 멀티모달 학습 실험 코드가 지속적으로 추가되면서 AI 연구 커뮤니티의 참조 레포로서 중요도가 높아지고 있다. 특히 오픈소스 LLM 생태계가 확대됨에 따라 Google의 연구 방법론을 직접 검토하려는 수요가 늘어난 것이 재조명의 배경이다.

---

### 실용성 평가
| 항목 | 평가 |
|------|------|
| 즉시 사용 가능 여부 | △ (프로젝트마다 편차 큼) |
| 성숙도 | 중~상 (논문 재현 수준, 프로덕션 미보장) |
| 문서화 수준 | 서브디렉터리별 상이 — 일부는 상세, 일부는 최소화 |
| 주의점 | TensorFlow 1.x 기반의 오래된 코드가 혼재; 의존성 충돌 가능성 있음. 레포 전체 클론 시 수십 GB 이상이므로 shallow clone 또는 서브디렉터리 단위 다운로드 권장 |

연구 목적의 **재현 실험·학습용**으로는 즉시 활용 가능하나, 프로덕션 투입 전에는 의존성 버전 고정과 코드 상태 확인이 필수다.

---

## 3. [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)

> Spec-driven development (SDD) for AI coding assistants.

- **Stars**: 46,705
- **Language**: TypeScript
- **Topics**: ai, context-engineering, engineering, planning, prd, sdd, sdlc, spec, spec-driven-development, specification
- **License**: MIT

### 한줄 요약
AI 코딩 어시스턴트가 코드를 작성하기 전에 사양(Spec)에 합의하도록 강제하는 경량 Spec 주도 개발(SDD) 프레임워크.

---

### 주요 기능
- **`/opsx:propose`** 명령 하나로 제안서(proposal.md), 요구사항 명세(specs/), 기술 설계(design.md), 작업 체크리스트(tasks.md)를 자동 생성
- **아티팩트 기반 워크플로우** — 각 변경사항이 독립 폴더로 관리되어 AI와 인간이 구현 전에 합의점을 명문화
- **25개 이상 AI 도구 지원** — Claude Code, Cursor, Windsurf 등 주요 AI 어시스턴트와 슬래시 커맨드로 통합
- **아카이브 시스템** — 완료된 변경사항을 타임스탬프 폴더로 자동 정리, 스펙 이력 보존
- **프로파일 기반 설정** — `openspec config profile`로 워크플로우 복잡도를 팀 규모에 맞게 조절 가능

---

### 사용 시나리오
- AI에게 "다크 모드 추가해줘"라고 채팅하는 대신 `/opsx:propose add-dark-mode`를 실행해 구체적인 스펙 문서를 먼저 확정한 뒤 구현에 들어가는 방식으로, AI의 예측 불가능한 해석을 방지할 때
- 여러 기능을 병렬 개발하는 팀에서 각 기능별 스펙 폴더를 독립 관리해 컨텍스트 충돌 없이 AI 어시스턴트를 투입할 때
- 기존 레거시 프로젝트(brownfield)에 AI 코딩을 도입할 때 기존 코드 맥락을 스펙으로 문서화(`/opsx:onboard`)하여 AI의 이해도를 높일 때

---

### 기술 스택
- **언어**: TypeScript (Node.js 20.19.0+ 필수)
- **배포**: npm 패키지(`@fission-ai/openspec`), pnpm/yarn/bun/nix 지원
- **아키텍처**: CLI 도구 + AI 어시스턴트용 슬래시 커맨드 파일 주입 방식. `openspec init`이 프로젝트에 AI 지시 파일을 생성하고, `openspec update`로 갱신
- **의존성**: 경량 설계로 별도 서버나 클라우드 의존 없음, 로컬 파일 시스템 기반

---

### 주목 이유
2025년 Context Engineering 트렌드의 핵심 흐름과 정확히 맞닿아 있다. AI 코딩 어시스턴트가 범용화되면서 "어떻게 코드를 생성하느냐"보다 "AI에게 무엇을 어떻게 전달하느냐"가 품질을 결정한다는 인식이 확산 중이다. GitHub의 Spec Kit, AWS의 Kiro 등 대형 플레이어들이 같은 문제를 공략하고 있음에도 **46,705 stars**를 달성한 것은 "가볍고 유연하다"는 포지셔닝이 개발자에게 유효하게 먹혔다는 방증이다. AWS Kiro의 IDE 종속성, GitHub Spec Kit의 무거운 설정에 대한 피로감이 이 프로젝트로 유입을 만든 구조다.

---

### 실용성 평가
- **성숙도**: npm 공개 패키지 배포 중, CI 배지 및 Discord 커뮤니티 운영, MIT 라이선스로 즉시 도입 가능
- **즉시 사용 여부**: `npm install -g @fission-ai/openspec && openspec init` 두 줄로 시작. 진입 장벽 낮음
- **주의점**: 고추론 모델(Opus 4.5, GPT 5.2 권장) 없이는 스펙 품질이 저하될 수 있으며, 컨텍스트 위생(context hygiene) 관리를 사용자가 직접 챙겨야 함. 커뮤니티 스키마 생태계는 아직 초기 단계

---

## 4. [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks)

> Extracted system prompts from ChatGPT (GPT-5.5 Thinking), Claude (Opus 4.7, Opus 4.6, Sonnet 4.6, Claude Code), Gemini (3.1 Pro, 3 Flash, Gemini CLI), Grok (4.3 beta), Perplexity, and more. Updated regularly.

- **Stars**: 39,988
- **Topics**: ai, ai-transparency, anthropic, chatgpt, claude, claude-code, gemini, generative-ai, gpt-5, grok, large-language-models, llm, openai, perplexity, prompt-engineering, system-prompt, system-prompts, xai
- **License**: MIT

### 한줄 요약
ChatGPT, Claude, Gemini, Grok 등 주요 AI 챗봇의 시스템 프롬프트를 수집·공개하는 커뮤니티 주도 아카이브.

---

### 주요 기능
- **다중 플랫폼 시스템 프롬프트 수집**: OpenAI(GPT-5.5 Thinking, Codex), Anthropic(Claude Opus 4.7, Claude Code), Google(Gemini 3.1 Pro, Gemini CLI), xAI(Grok 4.3 Beta) 등 주요 AI 서비스의 내부 지시문 망라
- **정기적 업데이트**: 신규 모델 출시 시 빠르게 수집·추가하며, 2026년 5월 기준 GPT-5.3 Codex Spark까지 포함
- **바리에이션별 세분화**: 동일 모델도 API 버전, 웹앱 버전, 도구 포함/미포함, 페르소나(Friendly/Pragmatic) 등으로 구분하여 제공
- **오픈 컨트리뷰션**: PR을 통해 누구나 새로운 시스템 프롬프트를 제출 가능하며 MIT 라이선스로 자유롭게 활용 가능
- **공식 vs 유출 비교**: Anthropic 공식 문서 프롬프트와 실제 서비스 프롬프트를 별도 분류하여 제공

---

### 사용 시나리오
- **프롬프트 엔지니어링 연구**: 상용 AI가 어떤 제약·역할·형식 지시를 받는지 분석하여 자체 에이전트 설계에 활용
- **AI 투명성 감시**: 각 회사가 모델에 어떤 가이드라인을 심어두는지 파악하고 편향·검열 구조 비교
- **경쟁 모델 벤치마킹**: 동일 태스크에서 GPT vs Claude vs Gemini의 시스템 지시 구조 차이를 파악해 도구 선택 기준으로 삼음
- **보안·레드팀 연구**: 시스템 프롬프트 구조를 이해하여 탈옥(jailbreak) 방어 및 공격 패턴 연구

---

### 기술 스택
- **언어**: 별도 코드 없음 — 순수 Markdown(`.md`) 파일 저장소
- **구조**: 제조사별 디렉터리(`Anthropic/`, `OpenAI/`, `Google/`, `xAI/`, `Misc/`) 분류 체계
- **배포**: GitHub 네이티브(이슈·PR 기반 커뮤니티 운영), Trendshift 배지로 성장 추적
- **라이선스**: MIT — 상업적 이용·재배포 모두 허용

---

### 주목 이유
Stars **39,988개**로 단기간에 급성장했으며, Trendshift 트렌딩 레포지토리에 등재되어 있다. GPT-5.5, Claude Opus 4.7, Grok 4.3 Beta 등 2026년 상반기 주요 플래그십 모델이 연이어 출시되면서 "AI 블랙박스" 투명성에 대한 관심이 최고조에 달한 시점과 맞물렸다. Claude Code, Gemini CLI 등 **코딩 에이전트 시장이 폭발적으로 확대**되면서 개발자들이 이들의 내부 지시 구조를 파악하려는 수요가 급증한 것이 직접적인 동인이다.

---

### 실용성 평가
**즉시 활용 가능**하며 별도 설치나 환경 구성이 불필요하다. GitHub에서 파일을 직접 열람하면 된다. 다만 몇 가지 주의점이 있다.

- **검증 한계**: 수집 방식이 커뮤니티 제보 기반이므로 일부 프롬프트가 실제와 다르거나 의도적으로 조작된 버전일 가능성을 배제할 수 없다
- **법적 리스크**: 각 AI 서비스의 이용약관상 시스템 프롬프트 추출·공개가 위반 소지가 있을 수 있으며, 이를 프로덕션에 그대로 모방하는 것은 권장되지 않는다
- **빠른 버전 순환**: 모델 업데이트 주기가 빨라 수집된 프롬프트가 수주 내에 구식이 될 수 있다
- **성숙도**: 콘텐츠 아카이브로서는 높은 성숙도지만, 자동화된 검증 파이프라인은 없는 상태다

---

## 5. [streamlit/streamlit](https://github.com/streamlit/streamlit)

> Streamlit — A faster way to build and share data apps.

- **Stars**: 44,531
- **Language**: Python
- **Topics**: data-analysis, data-science, data-visualization, deep-learning, developer-tools, machine-learning, python, streamlit
- **License**: Apache-2.0

### 한줄 요약
Python 스크립트를 단 몇 분 만에 인터랙티브 웹 앱으로 변환해주는 데이터 앱 빌더.

---

### 주요 기능
- **즉시 실행 가능한 UI 컴포넌트**: 슬라이더, 버튼, 입력창 등 위젯을 Python 한 줄로 추가
- **실시간 라이브 편집**: 스크립트 저장 즉시 브라우저에 반영되는 핫 리로드
- **다양한 데이터 시각화**: DataFrame 표시, 차트(matplotlib, plotly, altair 등) 네이티브 지원
- **멀티페이지 앱 구성**: 복잡한 라우팅 없이 파일 기반으로 페이지 분리
- **Community Cloud 무료 배포**: `streamlit.io/cloud`에서 클릭 몇 번으로 공개 배포

---

### 사용 시나리오
- 데이터 사이언티스트가 분석 결과를 비개발자 동료에게 인터랙티브 대시보드로 공유할 때
- ML 모델의 하이퍼파라미터를 슬라이더로 조정하며 결과를 실시간 확인하는 프로토타입 제작
- LLM 기반 챗봇 데모를 빠르게 만들어 팀 내부 시연용 앱으로 배포할 때
- Jupyter Notebook으로 작성된 분석 코드를 웹 리포트 형태로 전환할 때

---

### 기술 스택
- **언어**: Python (프론트엔드 코드 불필요)
- **주요 의존성**: tornado (웹 서버), watchdog (파일 변경 감지), pandas, numpy 연동
- **아키텍처**: 스크립트를 top-to-bottom으로 재실행하는 단순 실행 모델 + 서버-클라이언트 WebSocket 통신
- **확장성**: 커뮤니티 제작 Components(React 기반) 설치로 기능 확장 가능
- **라이선스**: Apache-2.0 (상업적 사용 가능)

---

### 주목 이유
GitHub Stars **44,531개**로 Python 데이터 앱 툴링 생태계에서 사실상 표준 위치를 점유하고 있다. 2024~2025년 생성형 AI 붐과 맞물려 LLM 챗봇·RAG 데모 앱 제작 도구로 급부상했으며, OpenAI·Anthropic 등의 공식 예제 코드에서도 Streamlit을 기본 UI로 채택하는 사례가 늘고 있다. 백엔드/프론트엔드 분리 없이 Python 하나로 완성되는 개발 경험이 AI 엔지니어링 워크플로우와 잘 맞아 지속적인 관심을 받고 있다.

---

### 실용성 평가
- **성숙도**: 프로덕션 수준. `pip install streamlit` 한 줄로 즉시 시작 가능하며 공식 문서가 충실하다.
- **즉시 활용도**: 매우 높음. 기존 Python 분석 코드에 `import streamlit as st` 추가만으로 빠르게 앱화 가능.
- **주의점**: 동시 사용자가 많은 고트래픽 서비스보다는 내부 도구·프로토타입·소규모 공개 앱에 최적화되어 있다. 스크립트 재실행 모델 특성상 상태 관리(`st.session_state`)를 신경 쓰지 않으면 복잡한 앱에서 예상치 못한 동작이 발생할 수 있다. 대규모 엔터프라이즈 배포 시에는 유료 플랜 또는 자체 호스팅이 필요하다.

---
