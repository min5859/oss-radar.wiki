# Weekly OSS Radar - 2026-05-01

> Auto-generated on 2026-05-01 09:03 KST

---

## 1. [f/prompts.chat](https://github.com/f/prompts.chat)

> f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the community. Free and open source — self-host for your organization with complete privacy.

- **Stars**: 161,256
- **Language**: HTML
- **Topics**: ai, artificial-intelligence, awesome-list, chatgpt, chatgpt-prompts, claude, gemini, gpt, gpt-4, llm, machine-learning, nextjs, open-source, openai, prompt-engineering, prompts, prompts-chat, typescript
- **License**: NOASSERTION

### 한줄 요약
ChatGPT, Claude, Gemini 등 모든 AI 모델에서 사용할 수 있는 세계 최대 규모의 오픈소스 프롬프트 라이브러리.

---

### 주요 기능
- **커뮤니티 프롬프트 공유**: 누구나 프롬프트를 제출·검색·수집할 수 있는 웹 플랫폼 (prompts.chat/prompts)
- **셀프 호스팅**: `npx prompts.chat new <name>` 한 줄로 조직 내 전용 프롬프트 라이브러리를 독립 배포 가능 (GitHub/Google/Azure AD 인증 지원)
- **MCP 서버 연동**: AI 도구에서 MCP(Model Context Protocol) 서버로 직접 프롬프트를 호출할 수 있는 통합 제공
- **Claude Code 플러그인**: `/plugin install prompts.chat@prompts.chat` 명령으로 Claude Code 내에서 직접 사용 가능
- **인터랙티브 프롬프트 엔지니어링 가이드**: 25개 이상 챕터의 무료 교육 북 (chain-of-thought, few-shot learning, AI 에이전트 기법 포함)

---

### 사용 시나리오
- 마케터·기획자가 업무 특화 프롬프트를 검색하여 즉시 ChatGPT나 Claude에 적용
- 기업 내부에서 셀프 호스팅으로 사내 프롬프트 자산을 프라이빗하게 관리
- AI 에이전트 파이프라인 개발 시 MCP 서버로 연결해 프롬프트를 동적으로 불러오는 자동화 구축
- 프롬프트 엔지니어링을 처음 배우는 학습자가 인터랙티브 북을 통해 단계적으로 기법 습득

---

### 기술 스택
- **언어**: TypeScript, HTML (Next.js 기반 프론트엔드)
- **데이터 포맷**: `prompts.csv`, `PROMPTS.md`, Hugging Face Dataset으로 멀티포맷 배포
- **배포**: Docker 지원, `npx` CLI 원클릭 스캐폴딩
- **인증**: GitHub OAuth, Google, Azure AD 선택 가능
- **외부 연동**: MCP 서버(원격/로컬), Claude Code 플러그인, CLI(`npx prompts.chat`)
- **아키텍처 특징**: 프롬프트 콘텐츠(CC0)와 소스코드(MIT)를 분리 라이선싱하여 데이터 재활용 자유도 최대화

---

### 주목 이유
2022년 12월 최초 프롬프트 라이브러리로 시작해 현재 **161,256 stars**를 보유한 GitHub 대표 프로젝트다. 최근 리브랜딩(`Awesome ChatGPT Prompts` → `prompts.chat`)과 함께 MCP 서버·Claude Code 플러그인 등 **AI 에코시스템 통합 기능**을 대폭 추가하면서 단순 awesome-list에서 실용 인프라로 진화하고 있다. ChatGPT에 국한되지 않고 Claude, Gemini, Llama, Mistral까지 멀티 LLM 지원을 전면에 내세운 점이 현재 다중 모델 시대 트렌드와 맞아떨어진다. OpenAI 공동창업자 Greg Brockman, Wojciech Zaremba, Hugging Face CEO Clement Delangue 등이 공개적으로 언급했으며, Harvard·Columbia 대학 교육 자료에도 인용되었다.

---

### 실용성 평가
**즉시 사용 가능 수준.** 웹에서 별도 설치 없이 바로 프롬프트를 검색·복사할 수 있고, CLI와 MCP 연동도 `npx` 한 줄로 진입 장벽이 낮다. 40개 이상의 학술 인용과 Hugging Face 최다 좋아요 데이터셋 지위가 신뢰도를 뒷받침한다. 다만 라이선스가 `NOASSERTION`으로 표기되어 있어(실제로는 MIT + CC0 이중 라이선스) 상업적 활용 전 LICENSE 파일 직접 확인 필요. 셀프 호스팅 시 인증 설정이 다소 복잡할 수 있으며, 커뮤니티 제출 프롬프트의 품질 편차가 있으므로 기업 도입 시 내부 큐레이션 프로세스를 병행하는 것이 권장된다.

---

## 2. [x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)

> FULL Augment Code, Claude Code, Cluely, CodeBuddy, Comet, Cursor, Devin AI, Junie, Kiro, Leap.new, Lovable, Manus, NotionAI, Orchids.app, Perplexity, Poke, Qoder, Replit, Same.dev, Trae, Traycer AI, VSCode Agent, Warp.dev, Windsurf, Xcode, Z.ai Code, Dia & v0. (And other Open Sourced) System Prompts, Internal Tools & AI Models

- **Stars**: 136,463
- **Topics**: ai, bolt, cluely, copilot, cursor, cursorai, devin, github-copilot, lovable, open-source, perplexity, replit, system-prompts, trae, trae-ai, trae-ide, v0, vscode, windsurf, windsurf-ai
- **License**: GPL-3.0

### 한줄 요약
Cursor, Claude Code, Windsurf, Devin 등 주요 AI 코딩 도구 및 AI 서비스 30종 이상의 내부 시스템 프롬프트와 모델 정보를 수집·공개한 리버스 엔지니어링 컬렉션 레포지토리.

---

### 주요 기능
- **시스템 프롬프트 공개**: Cursor, Claude Code, Windsurf, Replit, Lovable, Devin AI, Manus, Perplexity, v0 등 30여 종의 AI 도구 내부 지시문 원문 제공
- **AI 모델 정보 수집**: 각 서비스가 사용하는 내부 AI 모델 식별자 및 설정값 노출
- **내부 툴 명세**: Augment Code, Kiro, Warp.dev 등의 내부 도구 정의 및 함수 스펙 포함
- **지속적 업데이트**: 최신 업데이트 기준 2026년 3월이며, 신규 서비스 추가와 기존 항목 갱신이 꾸준히 이루어짐
- **커뮤니티 채널 운영**: LeaksLab Discord 서버를 통해 제보 및 논의 진행

---

### 사용 시나리오
- AI 도구를 개발 중인 스타트업이 경쟁사 프롬프트 설계 방식을 벤치마킹할 때
- 프롬프트 엔지니어링 연구자가 실제 상용 서비스의 시스템 프롬프트 패턴을 학습·분석할 때
- AI 보안 연구자가 프롬프트 인젝션 취약점 및 추출 공격 벡터를 연구할 때
- AI 에이전트 또는 코딩 어시스턴트를 직접 구현하려는 개발자가 참고 자료로 활용할 때

---

### 기술 스택
- **언어**: 별도 코드 없음 — 순수 텍스트 파일(Markdown, JSON, 일반 텍스트) 컬렉션
- **구조**: 서비스별 디렉터리로 구성된 정적 문서 저장소
- **라이선스**: GPL-3.0 (배포 시 동일 라이선스 유지 의무)
- **특이사항**: 크립토 후원 주소 및 밈코인(Solana 기반) 링크가 포함되어 있어 금전적 동기가 혼재

---

### 주목 이유
136,000+ Star를 돌파하며 GitHub 트렌드 상위권을 지속 유지 중이다. AI 코딩 도구 시장이 폭발적으로 성장하면서 Cursor, Windsurf, Claude Code 등 경쟁 제품 간 프롬프트 설계 차별화에 대한 관심이 높아졌고, "블랙박스"였던 상용 AI의 내부 동작 원리를 들여다볼 수 있다는 점에서 개발자 커뮤니티의 호기심을 자극했다. Trendshift 뱃지를 획득할 만큼 가파른 성장세를 보이고 있다.

---

### 실용성 평가
**즉시 활용 가능하나 법적·윤리적 주의가 필요하다.** 프롬프트 엔지니어링 참고자료로서의 실용 가치는 높지만, 각 서비스의 이용약관 및 지식재산권 침해 가능성이 존재한다. 수록된 프롬프트의 최신성을 보장하기 어렵고(서비스 업데이트로 이미 변경됐을 가능성), 저장소 운영자가 크립토 후원을 적극 유도하는 구조여서 콘텐츠의 신뢰도를 독립적으로 검증하기 어렵다. **보안 팀이나 프롬프트 연구 목적으로는 유용하나, 상업적 활용 전 법률 검토가 권고된다.**

---

## 3. [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners)

> 21 Lessons, Get Started Building with Generative AI 

- **Stars**: 110,051
- **Language**: Jupyter Notebook
- **Topics**: ai, azure, chatgpt, dall-e, generative-ai, generativeai, gpt, language-model, llms, microsoft-for-beginners, openai, prompt-engineering, semantic-search, transformers
- **License**: MIT

### 한줄 요약
Microsoft가 제작한 Generative AI 입문자를 위한 21개 레슨 구성의 체계적인 오픈소스 교육 커리큘럼.

---

### 주요 기능
- **21개 단계별 레슨**: "Learn" 개념 수업과 "Build" 실습 수업으로 이원화되어 이론과 실습을 균형 있게 구성
- **Python·TypeScript 이중 예제 코드**: 두 가지 언어로 실습 코드를 제공하여 백엔드·프론트엔드 개발자 모두 접근 가능
- **다중 API 지원**: Azure OpenAI Service, GitHub Marketplace Model Catalog, OpenAI API 세 가지 경로 중 선택하여 실습 가능
- **50개 이상 언어 번역**: GitHub Actions 기반 자동 번역 파이프라인을 통해 한국어 포함 50개 이상 언어를 지원
- **심화 주제 커버리지**: RAG, Vector Database, Function Calling, AI Agents, Fine-Tuning, SLM, Mistral, Meta 모델까지 최신 트렌드 망라

---

### 사용 시나리오
- **개발자 온보딩**: LLM 개념이 전혀 없는 개발자가 Prompt Engineering부터 AI 에이전트 구축까지 순서대로 학습하는 자기 주도 학습 과정
- **사내 교육**: Azure OpenAI를 도입한 기업에서 팀 전체에 Generative AI 기초를 교육할 때 커리큘럼으로 활용
- **프로토타입 개발**: 각 레슨의 실습 코드를 베이스라인 삼아 RAG 검색 앱, 챗봇, 이미지 생성 앱 등을 빠르게 프로토타이핑

---

### 기술 스택
- **주 언어**: Jupyter Notebook (Python), TypeScript
- **지원 플랫폼**: Azure OpenAI Service, OpenAI API, Hugging Face
- **인프라**: GitHub Actions 기반 자동 번역(CO-OP TRANSLATOR), sparse checkout으로 번역 파일 제외 가능
- **라이선스**: MIT — 상업적 활용·포크 모두 자유
- **.NET 에디션 별도 운영**: `generative-ai-for-beginners-dotnet` 레포지토리로 C# 개발자 전용 버전도 존재

---

### 주목 이유
GitHub 스타 **11만 51개(110,051)**로 마이크로소프트 교육 레포 중 최상위권에 위치한다. AI 에이전트·MCP 등 2025년 핵심 트렌드 주제가 레슨 17에 포함되면서 최근 재조명되고 있으며, 관련 자매 레포(`ai-agents-for-beginners`, `mcp-for-beginners`)와 생태계를 이루는 점이 주목받고 있다. Azure AI Foundry Discord 커뮤니티와 연결되어 있어 학습 후 즉시 실무 커뮤니티로 진입할 수 있는 동선도 강점이다.

---

### 실용성 평가
- **성숙도**: Version 3까지 진행된 프로덕션급 커리큘럼으로 완성도가 높음
- **즉시 활용 가능 여부**: Azure 계정 또는 OpenAI API 키만 있으면 당일 실습 시작 가능. GitHub Codespaces를 통한 브라우저 실습도 지원
- **주의점**: 레슨별 API 비용이 발생하므로 Azure 무료 크레딧 또는 GitHub Models(무료 티어) 활용을 권장. 번역 파일 포함 시 클론 용량이 매우 크므로 sparse checkout 사용 필수
- **한계**: 입문용 커리큘럼인 만큼 프로덕션 수준의 아키텍처 패턴이나 성능 최적화 내용은 다루지 않음

---

## 4. [langgenius/dify](https://github.com/langgenius/dify)

> Production-ready platform for agentic workflow development.

- **Stars**: 139,767
- **Language**: TypeScript
- **Topics**: agent, agentic-ai, agentic-framework, agentic-workflow, ai, automation, gemini, genai, gpt, gpt-4, llm, low-code, mcp, nextjs, no-code, openai, orchestration, python, rag, workflow
- **License**: NOASSERTION

### 한줄 요약
프로토타입부터 프로덕션까지 AI 에이전트·워크플로우를 시각적으로 개발·배포할 수 있는 오픈소스 LLM 앱 개발 플랫폼이다.

---

### 주요 기능
- **비주얼 워크플로우 빌더**: 드래그앤드롭 캔버스에서 복잡한 AI 워크플로우를 코드 없이 설계·테스트
- **광범위한 모델 지원**: GPT-4, Mistral, Llama3 등 수십 개 추론 공급자의 수백 가지 LLM을 단일 인터페이스로 통합
- **RAG Pipeline**: PDF·PPT 등 문서 수집부터 벡터 검색·검색 증강 생성까지 올인원 파이프라인 제공
- **에이전트 프레임워크**: LLM Function Calling / ReAct 기반 에이전트 정의 + Google Search, DALL·E, WolframAlpha 등 50개 이상 내장 툴
- **LLMOps & 관찰성**: 운영 로그·성능 모니터링, Opik·Langfuse·Arize Phoenix 등 외부 관찰성 도구 연동

---

### 사용 시나리오
- 사내 문서를 RAG로 연결한 **기업용 AI 챗봇** 구축 (법무·HR·IT 헬프데스크)
- 고객 문의 → 분류 → 응답 생성 → CRM 기록의 **자동화 에이전트 워크플로우** 구현
- 개발팀이 직접 Backend-as-a-Service API를 호출해 기존 서비스에 AI 기능을 **빠르게 임베드**
- 데이터 과학자가 여러 LLM 모델의 프롬프트 성능을 Prompt IDE에서 **비교·실험**

---

### 기술 스택
- **언어**: TypeScript(프론트엔드, Next.js), Python(백엔드)
- **배포**: Docker Compose 단일 명령 기동, Kubernetes Helm Chart, Terraform(Azure/GCP), AWS CDK(EKS/ECS) 지원
- **아키텍처**: 프론트엔드·백엔드·워커를 분리한 마이크로서비스 구조, PostgreSQL 데이터 소스, Grafana 메트릭 연동
- **프로토콜**: OpenAI API 호환 모델 인터페이스, MCP(Model Context Protocol) 지원
- **라이선스**: Apache 2.0 기반 Dify 자체 오픈소스 라이선스(추가 조건 포함)

---

### 주목 이유
2026년 현재 **Stars 139,767개**로 LLM 앱 플랫폼 카테고리에서 최상위권을 유지 중이다. "에이전틱 AI(agentic AI)"가 단순 챗봇을 넘어 실제 업무 자동화 도구로 주목받는 흐름과 정확히 맞물리며, MCP 토픽이 추가되면서 Anthropic의 Model Context Protocol 생태계와도 통합 가능성이 부각되고 있다. Linux Foundation의 건강도(LFX Health Score) 측정 대상 프로젝트로도 편입되어 오픈소스 거버넌스 면에서 신뢰도가 높아진 점도 기업 채택을 가속하고 있다.

---

### 실용성 평가
- **즉시 사용 가능**: `docker compose up -d` 한 줄로 로컬 환경 기동, Dify Cloud 샌드박스에서 GPT-4 200회 무료 제공
- **성숙도**: 활발한 월별 커밋, 수천 건의 이슈 처리, 18개 언어 문서화로 프로덕션 투입 수준의 성숙도
- **주의점**: 라이선스가 순수 Apache 2.0이 아닌 자체 조건 추가본이므로 상업적 재배포·화이트라벨 서비스 구축 시 라이선스 조항 검토 필수. 최소 CPU 2코어·RAM 4GiB 이상의 서버 사양 필요.

---

## 5. [langchain-ai/langchain](https://github.com/langchain-ai/langchain)

> The agent engineering platform

- **Stars**: 135,506
- **Language**: Python
- **Topics**: agents, ai, ai-agents, anthropic, chatgpt, deepagents, enterprise, framework, gemini, generative-ai, langchain, langgraph, llm, multiagent, open-source, openai, pydantic, python, rag
- **License**: MIT

### 한줄 요약
LangChain은 LLM 기반 애플리케이션과 AI 에이전트를 구축하기 위한 오픈소스 에이전트 엔지니어링 플랫폼이다.

---

### 주요 기능
- **모델 상호운용성**: OpenAI, Anthropic, Gemini 등 다양한 LLM 제공자를 표준 인터페이스로 추상화하여 손쉽게 교체 가능
- **에이전트 오케스트레이션**: LangGraph와 연계하여 복잡한 멀티스텝 에이전트 워크플로우 구성 지원
- **RAG(검색 증강 생성)**: 벡터 스토어, 리트리버, 외부 데이터 소스와의 통합으로 실시간 데이터 증강 구현
- **방대한 통합 생태계**: 모델, 임베딩, 도구, 벡터 스토어 등 수백 가지 서드파티 통합 컴포넌트 제공
- **프로덕션 관측성**: LangSmith를 통한 에이전트 평가(eval), 디버깅, 배포 파이프라인 지원

---

### 사용 시나리오
- 사내 문서를 벡터 DB에 적재하고 RAG 기반 사내 챗봇을 빠르게 프로토타이핑할 때
- 여러 LLM 제공자를 A/B 테스트하면서 최적 모델을 탐색하는 ML 팀
- 계획(Plan) → 도구 호출 → 서브에이전트 위임을 반복하는 복잡한 Deep Agent 파이프라인 구축 시
- LLM 응답 품질 모니터링과 프롬프트 버전 관리가 필요한 엔터프라이즈 환경

---

### 기술 스택
- **언어**: Python (JS/TS 버전은 LangChain.js로 별도 제공)
- **주요 의존성**: Pydantic (데이터 검증), 각 LLM SDK(openai, anthropic 등)
- **아키텍처**: 모듈형 컴포넌트 기반. `Runnable` 인터페이스로 체이닝, LangGraph는 그래프 기반 상태 머신으로 에이전트 흐름 제어
- **패키지 관리**: pip / uv 지원, 모노레포 구조로 `langchain-core`, `langchain-community`, 제공자별 패키지 분리

---

### 주목 이유
2025년 현재 AI 에이전트 패러다임이 단순 챗봇에서 **자율 멀티에이전트 시스템**으로 급격히 이동하고 있다. LangChain은 최근 Deep Agents(계획·서브에이전트·파일시스템 활용) 및 LangSmith Deployment(장기 실행 상태 유지 워크플로우)를 전면에 내세우며 이 트렌드에 직접 대응하고 있다. GitHub Star **135,506개**는 LLM 프레임워크 중 최상위권으로, 커뮤니티 기여와 통합 패키지 수가 경쟁 프레임워크 대비 압도적이다.

---

### 실용성 평가
- **성숙도**: 높음. MIT 라이선스, 활발한 릴리스 주기, 방대한 문서화와 LangChain Academy(무료 강의) 제공
- **즉시 사용 가능성**: `pip install langchain` 한 줄로 시작 가능. 간단한 LLM 호출부터 복잡한 에이전트까지 진입 장벽이 낮음
- **주의점**: 추상화 레이어가 두껍기 때문에 내부 동작 파악 없이 사용하면 디버깅이 어려울 수 있음. 고성능·저지연이 필요한 프로덕션에서는 LangGraph 수준의 세밀한 제어가 필요하며, 버전 간 API 변경이 잦아 의존성 고정 관리가 중요하다.

---
