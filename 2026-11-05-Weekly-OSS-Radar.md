# Weekly OSS Radar - 2026-11-05

> Auto-generated on 2026-11-05 05:02 KST

---

## 1. [kortix-ai/CompanyOS](https://github.com/kortix-ai/CompanyOS)

> Kortix CompanyOS – the open-source operating system for your company. Multiplayer AI agents, your company as code, sovereign on your infrastructure or ours.

- **Stars**: 20,378
- **Language**: TypeScript
- **Topics**: ai, ai-agents, company-as-code, company-operating-system, company-os, companyos, llm, open-source, self-hosted
- **License**: NOASSERTION

### 한줄 요약
Kortix CompanyOS는 이벤트로 시작하는 상시 가동 AI 에이전트를 클라우드에서 병렬로 실행하고, 회사의 에이전트·스킬·메모리를 하나의 git 레포로 관리하는 오픈소스 "회사용 운영체제"입니다.

### 주요 기능
- **Always on / Event-driven**: 세션마다 독립된 클라우드 컴퓨터를 쓰고, 유휴 15~20분 뒤 sleep 상태가 됩니다. 스케줄·서명된 webhook·커넥터 이벤트가 오면 전체 히스토리를 유지한 채 깨어납니다.
- **My Kortix + Swarms**: 대화 상대는 단일 에이전트이고, 작업은 백그라운드의 전문 에이전트에게 위임됩니다. 하나의 설정으로 수천 개의 에이전트를 병렬 실행할 수 있습니다.
- **Company as code**: `kortix.yaml`과 하나의 git 레포로 agents, skills, rules, connectors를 선언하고 관리합니다.
- **Connectors**: 3,000+ 앱과 MCP, OpenAPI, GraphQL을 지원합니다. 도구별로 Allow/Ask/Block을 설정하고, 자격 증명은 서버에만 보관합니다.
- **Outcomes + Apps**: 목표를 정하면 별도의 verifier 세션이 완료를 검증할 때까지 에이전트가 반복 수행합니다. 사내 앱도 직접 빌드하고 호스팅합니다.

### 사용 시나리오
주간 커밋 요약 후 change request 자동 생성, 이슈 자동 분류·수정(Kortix 자체 사례), 매출 대시보드 제작, 리서치 어시스턴트 구축, AWS 비용 최적화 등에 쓸 수 있습니다. Slack·Teams·이메일로 팀 전체가 같은 에이전트와 메모리를 공유합니다. 보안 요구가 큰 기업은 VPC나 온프렘에 self-host할 수 있습니다.

### 기술 스택
TypeScript 모노레포(pnpm)이며 `apps/` 아래에 web, api, cli, desktop-electron, mobile, sandbox가 있습니다. 에이전트 하네스는 오픈소스 **pi** 기반이고, `@kortix/sdk`·React hooks·REST API·`kortix` CLI를 제공합니다. 배포는 Docker Compose 단일 스택이고, 샌드박스는 기본값이 Platinum입니다. LLM 게이트와 SAML 2.0 SSO, SCIM 2.0, 프로젝트별 키 암호화를 갖췄습니다.

### 주목 이유
Star가 **20,378개**입니다. "단일 채팅 세션"에서 "이벤트 기반 상시 에이전트 군집"으로 넘어가는 흐름, 곧 agent harness·멀티플레이어 AI·company-as-code라는 트렌드에 정확히 맞습니다. 사람의 승인(change request)을 거치는 거버넌스와 sovereign(self-host) 포지셔닝이 기업 수요와도 맞닿아 있습니다.

### 실용성 평가
`kortix init`과 `kortix ship` 세 단계로 시작할 수 있고, 클라우드 가입이나 self-host로 바로 써볼 수 있습니다. SOC 2 Type I을 확보했고 실제 도입 사례도 제시합니다. 다만 주의할 점이 있습니다.
- 라이선스가 NOASSERTION이어서 상용 사용 전에 확인이 필요합니다.
- white-label은 Platinum을 독점 컴퓨트 제공자로 쓰도록 요구합니다.
- self-host도 Docker Hub 이미지를 받아야 해서 완전 폐쇄망용은 아닙니다.
- 구조가 복잡하고 신생 프로젝트라 운영 안정성은 검증이 더 필요합니다.

---

## 2. [MichaelCade/90DaysOfDevOps](https://github.com/MichaelCade/90DaysOfDevOps)

> This repository started out as a learning in public project for myself and has now become a structured learning map for many in the community. We have 3 years under our belt covering all things DevOps, including Principles, Processes, Tooling and Use Cases surrounding this vast topic. 

- **Stars**: 30,329
- **Language**: Shell
- **Topics**: ansible, backup, containers, devops, iac, kubernetes, networking, terraform
- **License**: NOASSERTION

### 한줄 요약
90DaysOfDevOps는 Michael Cade가 2022년 1월 1일에 "learning in public" 방식으로 시작한 프로젝트입니다. 지금은 DevOps의 원칙, 프로세스, 도구를 체계적으로 학습할 수 있는 커뮤니티 기반 학습 로드맵이 되었습니다.

### 주요 기능
- **DevOps (2022)**: 90일 일정에 약 11만 단어 분량의 학습 콘텐츠로 구성됩니다. 작성은 저자가 했고, 커뮤니티가 번역·교정·보강했습니다.
- **DevSecOps (2023)**: 2022년에 다루지 못한 보안 주제를 다룹니다. 커뮤니티 전문가들의 관점도 담겼습니다.
- **Community Edition (2024)**: 커뮤니티 세션 91개를 YouTube로 공유하며, 다양한 미디어 형태의 자료를 제공합니다.
- **폭넓은 토픽**: Ansible, Terraform, Kubernetes, 컨테이너, 네트워킹, 백업, IaC 등을 포함합니다.
- **벤더 중립**: 특정 벤더의 후원 없이 무료·커뮤니티·오픈소스 소프트웨어만 사용합니다.

### 사용 시나리오
- DevOps 입문자가 90일 커리큘럼으로 자기 주도 학습을 할 때 사용할 수 있습니다.
- 개발자가 Kubernetes, Terraform 같은 인프라 도구의 기초를 정리할 때 도움이 됩니다.
- 팀이나 스터디 그룹이 사내 교육 자료나 스터디 로드맵으로 쓸 수 있습니다.
- 학습 중 찾은 자료를 PR로 기여하며 커뮤니티에 참여할 수 있습니다.

### 기술 스택
소프트웨어가 아니라 Markdown 문서 중심의 학습 저장소입니다. GitHub 언어 통계에는 Shell이 주 언어로 표시되며, 실습 스크립트가 포함된 것으로 보입니다. 별도의 런타임 의존성은 없고, 연도별 문서(`2022.md`, `2023.md`, `2024.md`)와 웹사이트(90daysofdevops.com)로 구성됩니다.

### 주목 이유
Star가 **30,329개**에 이릅니다. DevOps, 클라우드 네이티브, IaC에 대한 수요가 꾸준하고, "learning in public" 문화가 확산된 덕에 장기간 관심을 받는 것으로 보입니다. 3년간 이어진 커뮤니티 기여와 다국어 번역도 신뢰도를 높입니다. 다만 이번 주에 갑자기 주목받은 이유는 README만으로는 확인되지 않습니다.

### 실용성 평가
- **즉시 활용 가능**: 설치할 것 없이 문서만 읽으면 됩니다. 무료이고 입문자 친화적입니다.
- **성숙도**: 3년간 3개 에디션이 쌓였습니다. 다만 2022년 콘텐츠는 도구 버전이 오래되었을 수 있습니다.
- **주의점**: 저자도 밝히듯 DevOps의 모든 영역을 다루지는 않습니다.
- **라이선스**: CC BY-NC-SA 4.0이라 상업적 이용이 제한됩니다. GitHub 라이선스 표기는 NOASSERTION입니다. 사내 교육용으로 쓰기 전에 조건을 확인해야 합니다.

---

## 3. [The-PR-Agent/pr-agent](https://github.com/The-PR-Agent/pr-agent)

> 🚀 PR Agent: The Original Open-Source PR Reviewer. This project is not the Qodo free tier.

- **Stars**: 14,659
- **Language**: Python
- **Topics**: ai, anthropic, code-review, coding-assistant, devtools, ollama, openai, pull-request, pull-requests
- **License**: MIT

### 한줄 요약
The-PR-Agent/pr-agent는 Pull Request를 LLM으로 자동 리뷰·요약·개선 제안해 주는 오픈소스 AI 코드 리뷰 에이전트입니다. Star는 14,659개이고 라이선스는 MIT입니다.

### 주요 기능
- `/describe`: PR 제목, 설명, 변경 요약을 자동으로 생성합니다.
- `/review`: PR을 리뷰하고 잠재적 문제를 짚어 줍니다.
- `/improve`: 코드 개선 제안을 제시합니다.
- `/ask`: PR 내용에 대해 자유 형식으로 질의응답합니다.
- `/similar_issue`: 저장소에서 유사한 이슈를 찾습니다.
- 각 도구는 LLM 호출 1회(약 30초)로 동작하고, PR Compression 전략으로 큰 PR도 처리합니다.

### 사용 시나리오
- GitHub Action 워크플로 파일(`pr-agent.yml`)을 추가해 PR이 열리거나 갱신될 때마다 자동 리뷰를 돌릴 수 있습니다.
- 로컬에서 `pip install "pr-agent[github]"`로 설치한 뒤 `pr-agent --pr_url <URL> review`로 실행할 수 있습니다.
- GitLab, BitBucket, Azure DevOps, Gitea 환경에서는 webhook이나 Docker로 자체 호스팅해 사내 리뷰 자동화에 쓸 수 있습니다.

### 기술 스택
- 언어는 Python이고, 설정은 `configuration.toml`로 관리합니다.
- LiteLLM을 통해 OpenAI GPT, Anthropic Claude, Google Gemini, DeepSeek, Mistral, Ollama, Bedrock, Vertex AI, OpenRouter 등 다양한 모델을 쓸 수 있습니다.
- JSON 기반 프롬프트로 리뷰 항목과 동작을 커스터마이징할 수 있습니다.
- Git provider SDK는 선택 extras(`pr-agent[all]`)로 설치합니다.
- 배포 방식은 CLI, GitHub Actions, Docker, 웹훅입니다.

### 주목 이유
- Qodo가 PR-Agent를 오픈소스 커뮤니티에 기증했고, 현재는 PR-Agent org에서 커뮤니티가 소유·운영합니다. 첫 외부 maintainer는 Naor(@naorpeled)이며, 오픈소스 재단으로의 이관도 진행 중입니다.
- 문서가 docs.pr-agent.ai로 이전되었고 Docker 이미지는 `pragent/pr-agent`(0.34.2 이상)로 옮겨졌습니다.
- AI 코드 리뷰 수요가 커지는 가운데 벤더 종속 없이 직접 운영할 수 있다는 점이 관심을 끕니다.

### 실용성 평가
- GitHub Action이나 CLI로 바로 도입할 수 있고, 여러 git provider와 모델을 지원하며 비용도 낮은 편이라 성숙도가 높습니다.
- 주의점이 몇 가지 있습니다.
  - Qodo의 호스팅 상용 서비스와는 별개의 프로젝트입니다.
  - `/help_docs`는 v0.36.1부터 자격 증명 노출 이슈(#2445) 때문에 임시로 비활성화되어 있습니다.
  - 코드가 외부 LLM으로 전송되므로 데이터 프라이버시 정책을 확인해야 합니다.
  - 커뮤니티 운영으로 바뀐 만큼 향후 유지보수 지속성도 지켜볼 필요가 있습니다.

---

## 4. [Thysrael/Horizon](https://github.com/Thysrael/Horizon)

> 📡 Your own AI-powered news radar. Generates daily briefings in English & Chinese. | 用 AI 构建你专属的新闻雷达

- **Stars**: 12,425
- **Language**: Python
- **Topics**: aggregator, feishu-bot, llm, mcp, news, openclaw, python, webhook
- **License**: MIT

### 한줄 요약
Horizon은 RSS, Hacker News, Reddit 등 여러 소스의 뉴스를 수집·필터링·중복 제거한 뒤, AI로 맥락과 커뮤니티 토론까지 덧붙여 영어·중국어 일일 브리핑을 만들어 주는 Python 기반 개인 뉴스 레이더입니다. (MIT, 12,425 stars)

### 주요 기능
- **멀티 소스 수집**: RSS/Atom, Hacker News, Reddit, Telegram, X(Twitter), GitHub, OpenBB, OSS Insight, GDELT, Google News 등 10종을 지원합니다.
- **Profile 기반 평가**: `tech-news`, `tech-blog`, `ai-creator` 같은 프로필별로 점수 기준(threshold)과 출력 형식을 정의하고, 주제 중복을 병합합니다.
- **보강 및 균형 다이제스트**: 웹 검색으로 배경 정보를 보강하고 댓글 요약을 붙입니다. 카테고리별 `limit`과 `max_items`로 특정 주제의 독점을 막습니다.
- **다양한 배포 채널**: GitHub Pages, 이메일(SMTP/IMAP), Feishu/Slack/Discord/DingTalk webhook, WeChat으로 전달합니다.
- **AI 어시스턴트 연동**: MCP 서버와 Agent Skill(`npx skills add Thysrael/Horizon`)을 제공합니다.

### 사용 시나리오
매일 아침 기술 뉴스와 엔지니어링 블로그를 자동으로 요약해 팀 Slack이나 이메일로 받아 보는 경우에 쓸 수 있습니다. GitHub Actions로 일일 브리핑 사이트를 운영하거나, AI 크리에이터가 콘텐츠 소재를 찾는 용도로도 적합합니다.

### 기술 스택
- Python, `uv` 패키지 관리, Docker 지원
- LLM provider: OpenAI, Anthropic Claude, Gemini, DeepSeek, Doubao, MiniMax, Ollama, ChatGPT 로그인 방식
- 설정은 `data/config.json`과 `.env`로 하며, `horizon-wizard` 대화형 설정 도구를 제공합니다.
- `trafilatura` 기반 본문 추출을 쓰고, OpenBB와 Twitter는 선택 extra입니다.
- 소스 → 프로필 라우팅 → 분석·필터·중복 제거 → 보강 → 배포 순서의 파이프라인 구조입니다.

### 주목 이유
Trendshift 일간 트렌딩과 HelloGitHub 추천에 올랐습니다. 정보 과잉 속에서 LLM 큐레이션 수요가 커지고, MCP와 Agent Skill로 에이전트 생태계에 연동되는 흐름과 맞물려 있습니다. 여러 LLM 스폰서 지원과 중국어권 커뮤니티(QQ 그룹)의 활발한 참여도 관심을 키우고 있습니다.

### 실용성 평가
설치가 간단하고(`uv sync`), 마법사와 문서가 잘 갖춰져 있어 바로 써 볼 수 있습니다. 다만 GitHub Actions 템플릿은 기본 비활성이라 직접 설정해야 합니다. LLM API 비용이 들고, PyPI와 정식 릴리스는 아직 계획 단계입니다. Twitter 소스는 Apify와 Playwright 설정이 추가로 필요하고, Docker 이미지는 Playwright를 포함하지 않습니다. 개인이 여가 시간에 유지하는 프로젝트라는 점도 고려해야 합니다.

---

## 5. [FareedKhan-dev/kimi-k3-in-c](https://github.com/FareedKhan-dev/kimi-k3-in-c)

> A 2.78-trillion-parameter Kimi K3 running inference on a single CPU in 8.24 GB of RAM. Portable C99: no BLAS, no framework, no GPU.

- **Stars**: 10,183
- **Language**: C
- **Topics**: avx2, c99, cpu-inference, deep-learning, from-scratch, inference-engine, kimi-k3, linear-attention, llm, llm-inference, machine-learning, memory-efficient, mixture-of-experts, moe, mxfp4, quantization, simd, systems-programming, transformer, zero-dependencies
- **License**: Apache-2.0

### 한줄 요약
2.78조 파라미터의 Kimi K3 모델을 GPU, BLAS, 프레임워크 없이 portable C99만으로 CPU 한 대에서 최소 8.24 GB RAM으로 추론하는 엔진입니다.

### 주요 기능
- **디스크 스트리밍 추론**: 1.56 TB 체크포인트에서 dense trunk(109 GB 패킹)와 routed expert를 필요할 때만 읽어, 메모리를 속도 조절용 "다이얼"로 바꿉니다.
- **MXFP4 expert 직접 연산**: 82,432개 expert(각 17,547,264 bytes)를 4-bit 패킹 상태 그대로 곱셈하고, LRU 캐시로 관리합니다.
- **메모리 프리셋**: `ultra`, `laptop`, `desktop`, `workstation`, `server`, `max`를 제공하며, 모든 프리셋에서 출력이 byte-identical입니다.
- **XTML 채팅 REPL**: 공식 포맷, thinking 모드, 샘플링(PCG32), 히스토리 JSONL을 지원합니다.
- **비트 단위 검증**: PyTorch 레퍼런스와 정확히 일치하는지 확인하는 `make test` 게이트(체크포인트 불필요)를 갖췄습니다.

### 사용 시나리오
- GPU 없이 초거대 MoE 모델의 동작을 직접 재현하고 검증하고 싶을 때
- 추론 엔진, 양자화, 스트리밍 I/O를 공부하는 교육·연구 용도
- 제한된 메모리 환경에서 "느리지만 정확한" 오프라인 추론 실험

### 기술 스택
- **언어**: C99 + OpenMP, libm만 사용(의존성 0). x86-64는 AVX2+FMA, arm64는 NEON을 씁니다.
- **빌드**: GNU make 또는 CMake, GCC ≥ 9 또는 Clang ≥ 10. Python 3.9+는 보조 도구용입니다.
- **아키텍처**: KDA(linear attention), MLA, attention residuals, 896개 중 top-16 expert 라우팅, `O_DIRECT` I/O를 씁니다. 엔진 전체 크기는 176 KB입니다.
- **BLAS를 쓰지 않는 이유**: 덧셈 순서를 고정해 비트 단위로 같은 결과를 내기 위해서입니다.

### 주목 이유
Stars가 10,183개로, "2.78조 모델을 노트북에서"라는 눈길을 끄는 주장과 MoE·CPU 추론·양자화 트렌드가 맞물렸습니다. 버전 1.1.0에서는 macOS, Windows, NEON 포팅과 채팅 모드가 커뮤니티 기여로 추가되었습니다. 라이선스는 Apache-2.0입니다.

### 실용성 평가
- **속도**: 8 GB RAM에서는 토큰당 26.5초, 128 GB 이상에서는 5.6초입니다. 대화형 서비스로는 쓰기 어렵고 개념 증명에 가깝습니다.
- **저장 공간**: 약 1.7 TB의 빠른 NVMe가 필수이고, 다운로드에 수 시간이 걸립니다. 디스크 성능이 곧 속도입니다.
- **성숙도**: CI와 오라클 테스트가 탄탄하지만 텍스트 전용이며 도구, 이미지, 서버 기능은 없습니다.
- **주의점**: 성능 수치는 124코어 EPYC와 NVMe 한 대에서 측정한 결과입니다. 채팅 히스토리에는 추론 과정 전체가 저장되므로 민감 정보로 다뤄야 합니다.

---
