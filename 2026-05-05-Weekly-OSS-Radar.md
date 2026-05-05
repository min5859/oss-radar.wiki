# Weekly OSS Radar - 2026-05-05

> Auto-generated on 2026-05-05 09:04 KST

---

## 1. [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)

> A complete AI agency at your fingertips - From frontend wizards to Reddit community ninjas, from whimsy injectors to reality checkers. Each agent is a specialized expert with personality, processes, and proven deliverables.

- **Stars**: 92,609
- **Language**: Shell
- **License**: MIT

### 한줄 요약
Claude Code, Cursor, GitHub Copilot 등 주요 AI 코딩 도구에 즉시 설치할 수 있는 100개 이상의 전문화된 AI 에이전트 프롬프트 컬렉션이다.

---

### 주요 기능
- **다중 도구 지원**: Claude Code, GitHub Copilot, Gemini CLI, Cursor, Aider, Windsurf, Kimi Code 등 10개 이상의 AI 도구에 통합 설치 스크립트(`install.sh`) 제공
- **광범위한 전문 에이전트 라인업**: Engineering(백엔드, 프론트엔드, DevOps, 보안, 임베디드, 스마트컨트랙트 등 28종), Marketing(중국 플랫폼 특화 포함 26종), Sales, Design, Testing 등 13개 Division에 100개 이상의 에이전트 정의
- **프로덕션 수준의 프롬프트**: 각 에이전트 파일(`.md`)에 고유 페르소나, 핵심 워크플로우, 코드 예시를 포함한 성과 지표까지 담아 단순 프롬프트 템플릿이 아닌 실무 수준 지침 제공
- **멀티 에이전트 오케스트레이션**: `Agents Orchestrator` 에이전트로 여러 전문 에이전트를 조합해 복잡한 프로젝트를 분업 처리 가능
- **단일 스크립트 설치**: `./scripts/install.sh --tool claude-code` 한 줄로 전체 에이전트를 해당 도구의 에이전트 디렉토리에 배포

---

### 사용 시나리오
- **스타트업 MVP 개발**: Frontend Developer → Backend Architect → Rapid Prototyper → Reality Checker 순으로 에이전트를 순차 활성화해 각 단계별 전문가 수준의 지침을 얻음
- **중국 시장 진출**: Douyin Strategist, Xiaohongshu Specialist, Baidu SEO Specialist, WeChat 에이전트 등 중국 플랫폼 특화 에이전트를 묶어 현지화 전략 수립
- **프로덕션 장애 대응**: Incident Response Commander 에이전트를 활성화해 체계적인 장애 대응 프로세스와 포스트모템 작성 가이드 획득
- **게임 개발**: Unity, Unreal Engine, Godot, Roblox Studio별 전담 에이전트를 통해 엔진별 최적 패턴과 아키텍처 결정 지원

---

### 기술 스택
- **언어**: Shell(Bash) — `install.sh`, `convert.sh` 등 배포 자동화 스크립트
- **에이전트 정의 형식**: Markdown(`.md`) — Claude Code의 CLAUDE.md 규격 및 각 도구별 포맷으로 변환
- **의존성**: 별도 런타임 없음. 각 AI 도구의 에이전트/커스텀 지침 디렉토리에 파일을 복사하는 구조
- **아키텍처 특징**: 도구 종속성 없는 텍스트 기반 에이전트 정의를 `convert.sh`로 각 플랫폼 포맷으로 변환하는 어댑터 패턴

---

### 주목 이유
Claude Code의 Sub-agents 기능 출시와 맞물려, 전문화된 에이전트 정의 수요가 급증한 시점에 등장했다. AI 코딩 도구가 단순 코드 완성에서 "에이전트 팀 운영" 패러다임으로 전환되는 흐름 속에서, 검증된 에이전트 프롬프트를 즉시 조달할 수 있는 오픈소스 레지스트리 역할을 한다. Reddit 스레드에서 시작해 커뮤니티 기여로 규모가 확장된 점도 신뢰도를 높이며, **92,609개의 star**는 AI 개발자 커뮤니티의 실질적 수요를 반증한다.

---

### 실용성 평가
- **즉시 사용 가능**: Claude Code 사용자라면 `./scripts/install.sh --tool claude-code` 한 줄로 바로 적용 가능하며, 수동으로 특정 `.md` 파일만 복사해도 작동
- **성숙도**: 활발한 PR 기여(`PRs Welcome` 뱃지), MIT 라이선스, 다중 도구 지원 스크립트 등으로 보아 활발히 관리되는 프로젝트
- **주의점**: 에이전트 품질이 기여자마다 일정하지 않을 수 있으며, 중국 플랫폼 특화 에이전트처럼 도메인 전문성이 필요한 항목은 실제 전문가 검토 없이 무비판적으로 적용 시 오류 가능성이 있음. 또한 에이전트 수가 많아 프로젝트별 적합한 에이전트를 선별하는 큐레이션 작업이 필요하다.

---

## 2. [hoppscotch/hoppscotch](https://github.com/hoppscotch/hoppscotch)

> Open-Source API Development Ecosystem • https://hoppscotch.io • Offline, On-Prem & Cloud • Web, Desktop & CLI • Open-Source Alternative to Postman, Insomnia

- **Stars**: 79,098
- **Language**: TypeScript
- **Topics**: api, api-client, api-rest, api-testing, developer-tools, graphql, http, http-client, pwa, rest, rest-api, spa, testing, testing-tools, tools, vue, vuejs, websocket
- **License**: MIT

### 한줄 요약
Postman·Insomnia의 오픈소스 대안으로, REST·GraphQL·WebSocket·MQTT 등 다양한 프로토콜을 지원하는 경량 API 개발 생태계.

---

### 주요 기능
- **다중 프로토콜 지원**: HTTP REST(GET/POST/PUT/PATCH/DELETE 등 커스텀 메서드 포함), GraphQL, WebSocket, Server-Sent Events, Socket.IO, MQTT를 단일 도구에서 처리
- **Pre/Post 스크립트**: 요청 전후에 JavaScript 코드를 실행하여 환경변수 설정, 동적 헤더 삽입, 응답 검증 자동화 가능
- **팀 협업 & 워크스페이스**: 역할 기반 접근 제어(RBAC), 무제한 공유 컬렉션, 클라우드 실시간 동기화로 팀 단위 API 설계·테스트 지원
- **PWA + 데스크탑 앱 + CLI**: 브라우저에서 즉시 사용 가능하고 Windows/Linux/macOS 네이티브 앱과 CI/CD 연동용 CLI(`hoppscotch-cli`)까지 제공
- **CORS 우회 프록시 & 브라우저 확장**: 내장 프록시 서버와 Firefox/Chrome 확장으로 CORS 문제 없이 비-HTTPS 엔드포인트도 테스트 가능

---

### 사용 시나리오
- **개인 개발자**: Postman 유료 플랜 없이 로컬·오프라인에서 API 디버깅, 10개 이상 언어의 코드 스니펫 자동 생성으로 빠른 프로토타이핑
- **팀 단위 API 설계**: 공유 컬렉션과 환경변수 동기화로 프런트엔드·백엔드 팀이 동일한 엔드포인트 명세를 실시간 공유
- **기업 온프레미스 배포**: Self-hosting 지원으로 데이터가 외부로 나가지 않아야 하는 금융·의료 도메인에 적합 (Enterprise 에디션에서 SSO/OIDC 지원)
- **CI/CD 파이프라인**: `hoppscotch-cli`를 GitHub Actions 등에 통합하여 API 회귀 테스트 자동화

---

### 기술 스택
- **언어**: TypeScript (Vue.js 3 기반 SPA), 모노레포 구조
- **프레임워크**: Vue.js, Nuxt(일부), Tailwind CSS
- **플랫폼**: PWA(Service Worker), Electron 기반 데스크탑 앱, Node.js CLI
- **인증**: GitHub·Google·Microsoft OAuth, 이메일, SSO/OIDC(Enterprise)
- **라이선스**: MIT (Self-hosted 무료, Enterprise 기능은 유료)

---

### 주목 이유
79,000 Star를 넘어서며 GitHub 전체 상위권을 유지 중인 프로젝트로, Postman이 2023년 무료 플랜의 팀 기능을 제한한 이후 오픈소스 대안 수요가 급증했다. 최근에는 오프라인 모드 강화와 데스크탑 앱 정식 출시, 그리고 Self-hosting 문서 개선이 맞물려 개인·기업 모두에서 이전 사례가 늘고 있다. "Vendor Lock-in 없는 API 도구"라는 키워드가 개발자 커뮤니티에서 꾸준히 회자되고 있다.

---

### 실용성 평가
- **성숙도**: 프로덕션 수준. 수년간 활발히 유지보수되고 있으며 GitHub Actions CI, 변경 이력(CHANGELOG), 기여 가이드라인이 완비되어 있음
- **즉시 사용 가능 여부**: `hoppscotch.io`에서 설치 없이 즉시 사용 가능. Self-hosting은 Docker 기반으로 비교적 간단하나 DB 설정이 필요
- **주의점**: 일부 고급 기능(SSO, 어드민 대시보드 인사이트)은 Enterprise 에디션 한정. 대용량 팀 환경에서는 Self-hosted 인프라 운영 비용을 고려해야 하며, CLI는 아직 Postman Newman 대비 생태계가 작음

---

## 3. [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)

> 🙌 OpenHands: AI-Driven Development

- **Stars**: 72,618
- **Language**: Python
- **Topics**: agent, artificial-intelligence, chatgpt, claude-ai, cli, developer-tools, gpt, llm, openai
- **License**: NOASSERTION

### 한줄 요약
LLM(대규모 언어 모델)을 활용해 코드 작성·디버깅·배포까지 소프트웨어 개발 전 과정을 자율적으로 수행하는 오픈소스 AI 에이전트 플랫폼.

---

### 주요 기능
- **Software Agent SDK**: 에이전트를 코드로 정의하고 로컬 또는 클라우드에서 수천 개 병렬 실행 가능한 Python 라이브러리
- **CLI 모드**: Claude Code·Codex와 유사한 경험으로 터미널에서 바로 AI 에이전트 구동 (Claude, GPT, 기타 LLM 지원)
- **Local GUI**: REST API + React SPA 기반 로컬 실행 환경으로 Devin·Jules와 유사한 UI 제공
- **Cloud 및 Enterprise**: 멀티유저, RBAC, Slack/Jira/Linear 연동, Kubernetes 자체 호스팅까지 지원하는 엔터프라이즈 배포 옵션
- **SWE-bench 77.6점**: 실제 GitHub 이슈 자동 해결 능력을 측정하는 업계 표준 벤치마크에서 최고 수준 성능 달성

---

### 사용 시나리오
- 백로그에 쌓인 GitHub 이슈를 에이전트에게 할당해 자동으로 PR 생성
- 새 기능 스펙만 작성하면 에이전트가 코드 작성 → 테스트 → 수정까지 반복 수행
- 레거시 코드베이스 리팩터링·마이그레이션 작업을 병렬 에이전트로 대규모 처리
- Jira 티켓이 생성되면 Slack 알림과 함께 에이전트가 자동으로 구현 착수하는 CI/CD 파이프라인 구성

---

### 기술 스택
- **언어**: Python (코어), TypeScript/React (GUI 프론트엔드)
- **LLM 지원**: Claude, GPT-4o, Gemini, Minimax 등 멀티 LLM
- **인프라**: Docker 기반 샌드박스 실행 환경, Kubernetes 엔터프라이즈 배포
- **아키텍처**: 에이전트 루프(관찰 → 계획 → 행동) 패턴, REST API + WebSocket 이벤트 스트리밍, Theory-of-Mind 모듈 별도 제공
- **라이선스**: MIT (코어), 소스 공개 제한 (enterprise/ 디렉터리)

---

### 주목 이유
GitHub Stars 72,618개를 기록하며 AI 코딩 에이전트 분야에서 가장 빠르게 성장 중인 오픈소스 프로젝트 중 하나다. 2025년 들어 Devin·Claude Code·Codex 등 상용 AI 개발 도구가 시장을 주도하는 가운데, OpenHands는 완전 오픈소스(MIT) 대안으로 포지셔닝하며 TikTok·Netflix·Apple·NVIDIA·Google 등 대형 기업 엔지니어들의 신뢰를 얻고 있다. SWE-bench 77.6점은 현재 공개된 에이전트 중 최상위권 수치로, 단순 코드 자동완성을 넘어 실제 이슈 해결 능력을 검증받았다는 점에서 차별화된다.

---

### 실용성 평가
- **성숙도**: 프로덕션 수준. arXiv 논문 발표, 엔터프라이즈 고객 보유, 활발한 컨트리뷰터 생태계
- **즉시 사용 가능 여부**: CLI는 `pip install` 수준으로 빠르게 시작 가능. Cloud 버전은 GitHub/GitLab 계정만 있으면 무료 체험 가능 (Minimax 모델 기준)
- **주의점**: enterprise/ 디렉터리는 소스 공개이나 1개월 이상 운영 시 라이선스 구매 필요. LLM API 비용은 별도 발생하며, 자율 에이전트 특성상 의도치 않은 코드 변경·커밋에 대한 검토 프로세스가 필수

---

## 4. [hiyouga/LlamaFactory](https://github.com/hiyouga/LlamaFactory)

> Unified Efficient Fine-Tuning of 100+ LLMs & VLMs (ACL 2024)

- **Stars**: 70,924
- **Language**: Python
- **Topics**: agent, ai, deepseek, fine-tuning, gemma, gpt, instruction-tuning, large-language-models, llama, llama3, llm, lora, moe, nlp, peft, qlora, quantization, qwen, rlhf, transformers
- **License**: Apache-2.0

### 한줄 요약
100개 이상의 LLM/VLM을 코드 없이 통합 파인튜닝할 수 있는 올인원 프레임워크로, ACL 2024에 채택된 학술적 검증까지 받은 도구다.

---

### 주요 기능
- **제로코드 파인튜닝**: CLI와 Gradio 기반 Web UI(LLaMA Board)를 통해 코드 작성 없이 파인튜닝 실행 가능
- **100+ 모델 지원**: LLaMA, Qwen3, DeepSeek-R1, Gemma 3, GPT-OSS, Llama 4 등 주요 LLM/VLM을 Day 0~1 수준으로 즉시 지원
- **다양한 학습 방식**: Full-tuning, LoRA, QLoRA(2/3/4/5/6/8-bit), OFT부터 RLHF 기반 PPO/DPO/KTO/ORPO/SimPO까지 망라
- **최신 알고리즘 통합**: GaLore, BAdam, APOLLO, Muon, DoRA, PiSSA 등 최신 최적화 기법 내장
- **고속 추론 지원**: vLLM(270% 속도 향상), SGLang 백엔드 연동 및 OpenAI 호환 API 제공

---

### 사용 시나리오
- **도메인 특화 모델 제작**: 의료, 금융, 법률 등 특정 도메인 데이터로 오픈소스 LLM을 파인튜닝해 전용 어시스턴트 구축
- **멀티모달 모델 조정**: Qwen2.5-VL, InternVL3, Llama 4 등을 이미지·영상·오디오 데이터로 파인튜닝
- **에이전트·툴 사용 능력 부여**: Glaive Function Calling 데이터셋으로 도구 호출 능력을 학습시켜 에이전트 파이프라인에 투입
- **소규모 GPU 환경**: FSDP+QLoRA로 2×24GB GPU에서 70B 모델 파인튜닝, Unsloth으로 24GB 내 56K 컨텍스트 학습

---

### 기술 스택
- **언어**: Python 3.11+
- **핵심 의존성**: PyTorch 2.x, HuggingFace Transformers/PEFT/TRL/Accelerate, DeepSpeed, bitsandbytes
- **아키텍처 특징**: YAML/JSON 기반 단일 설정 파일로 전체 학습 파이프라인 제어, Gradio UI와 CLI가 동일 백엔드 공유, vLLM/SGLang을 추론 워커로 플러그인 방식 연결
- **인프라**: Docker 공식 이미지 제공, Colab·PAI-DSW·SageMaker HyperPod 등 클라우드 환경 직접 지원, ModelScope·Modelers Hub에서 모델 다운로드 지원

---

### 주목 이유
GitHub Star 70,900+, ACL 2024 논문 인용 1,000+회를 기록한 상태에서 2025년 들어 Qwen3(4월), Llama 4(4월), DeepSeek-R1(1월), Gemma 3(3월) 등 굵직한 신모델이 연달아 출시되면서 Day 0/1 지원 대응 속도가 다시 한번 주목받고 있다. Amazon, NVIDIA, Aliyun 같은 빅테크가 실제 프로덕션에 채택한 사례가 공개되면서 엔터프라이즈 신뢰도도 높아졌다. 또한 KTransformers 연동으로 "2×RTX 4090 + CPU로 1,000억 파라미터 모델 파인튜닝"이라는 극한의 효율 사례가 화제가 됐다.

---

### 실용성 평가
**성숙도**: 매우 높음. 2년 이상 지속 업데이트, 엄격한 CI 테스트, Docker 공식 이미지, 풍부한 예제 파일 제공으로 프로덕션 투입 가능 수준이다.

**즉시 활용 가능성**: Colab 무료 노트북 한 클릭으로 Llama 3를 T4 GPU에서 파인튜닝할 수 있어 진입 장벽이 매우 낮다.

**주의점**: 지원 모델이 많은 만큼 특정 모델 조합에서는 `transformers` 버전 고정이 필요한 경우가 있으며, 최신 기능은 반드시 최신 코드를 pull 후 재설치해야 반영된다. Python 3.11 이상, PyTorch 2.0 이상이 필수 요건이다.

---

## 5. [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)

> A Claude Code plugin that automatically captures everything Claude does during your coding sessions, compresses it with AI (using Claude's agent-sdk), and injects relevant context back into future sessions.

- **Stars**: 72,003
- **Language**: TypeScript
- **Topics**: ai, ai-agents, ai-memory, anthropic, artificial-intelligence, chromadb, claude, claude-agent-sdk, claude-agents, claude-code, claude-code-plugin, claude-skills, embeddings, long-term-memory, mem0, memory-engine, openmemory, rag, sqlite, supermemory
- **License**: NOASSERTION

### 한줄 요약
Claude Code 코딩 세션 중 AI가 수행한 모든 작업을 자동으로 포착·압축하여 향후 세션에 관련 컨텍스트를 자동 주입해주는 영구 메모리 플러그인.

---

### 주요 기능
- **영구 메모리 지속**: 세션이 종료되거나 재연결되어도 프로젝트 맥락이 유실되지 않고 SQLite에 영속 저장
- **하이브리드 시맨틱 검색**: SQLite FTS5 전문 검색 + ChromaDB 벡터 DB를 결합한 3단계 토큰 절약형 검색 워크플로 (약 10배 토큰 절감)
- **라이프사이클 훅 자동화**: SessionStart, UserPromptSubmit, PostToolUse, Stop, SessionEnd 등 5개 훅으로 사람의 개입 없이 완전 자동 동작
- **웹 뷰어 UI**: `http://localhost:37777` 에서 실시간 메모리 스트림 열람 및 설정 변경 가능
- **MCP 검색 툴**: `search` → `timeline` → `get_observations` 3단계 워크플로로 필요한 관측 데이터만 선택적으로 풀 디테일 조회

---

### 사용 시나리오
- **장기 프로젝트 연속성**: 수일에 걸쳐 진행하는 리팩터링 작업 시, 이전 세션에서 파악한 아키텍처 결정·버그 수정 맥락을 다음 세션이 자동으로 이어받음
- **팀 지식 공유**: OpenClaw 게이트웨이와 연동해 Telegram·Discord·Slack으로 실시간 관측 피드를 브로드캐스트
- **컨텍스트 엔지니어링**: `<private>` 태그로 민감 정보를 저장에서 제외하면서 필요한 컨텍스트만 선택적으로 주입

---

### 기술 스택
- **언어**: TypeScript (Node.js ≥ 18 필수)
- **런타임/프로세스 관리**: Bun (자동 설치)
- **저장소**: SQLite 3 (세션·관측·요약), ChromaDB (벡터 임베딩)
- **Python 패키지 관리**: `uv` (자동 설치, 벡터 검색 용)
- **아키텍처**: 워커 서비스(HTTP API, 포트 37777) + 라이프사이클 훅 6개 스크립트 + MCP 검색 툴 3종 + Claude Agent SDK 기반 AI 압축

---

### 주목 이유
Claude Code의 급격한 성장에 따라 "세션 간 컨텍스트 단절" 문제가 커뮤니티의 핵심 페인포인트로 부상한 시점에 등장했다. Trendshift 뱃지를 달고 **72,003 stars**를 기록하며 GitHub 트렌딩 상위권에 올라 있으며, Gemini CLI·OpenCode 지원을 추가하는 등 Claude Code 이외 AI 코딩 툴로 생태계를 확장하는 행보가 주목을 모으고 있다. `mem0`, `supermemory`, `openmemory` 등 AI 메모리 레이어 트렌드의 Claude Code 특화 구현체라는 포지셔닝도 관심을 끄는 요인이다.

---

### 실용성 평가
- **성숙도**: v6.5.0으로 아키텍처 진화 이력(v3→v5 문서화)이 있어 상당히 안정적임. 의존성 자동 설치로 진입 장벽이 낮음
- **즉시 사용 가능 여부**: `npx claude-mem install` 한 줄이면 설치 완료, 이후 완전 자동 동작
- **주의점**: AGPL-3.0 라이선스이므로 내부 서비스에 수정 배포 시 소스 공개 의무 발생. `ragtime/` 디렉터리는 별도 PolyForm Noncommercial 라이선스로 상업적 사용 불가. 또한 $CMEM 솔라나 토큰과 연계된 커뮤니티 측면은 프로젝트의 장기 방향성에 불확실성 요소로 작용할 수 있음

---
