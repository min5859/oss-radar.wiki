# Weekly OSS Radar - 2026-08-14

> Auto-generated on 2026-08-14 05:02 KST

---

## 1. [unslothai/unsloth](https://github.com/unslothai/unsloth)

> Local UI to run and train LLMs and diffusion models, including Qwen3.8, Kimi K3, MiniMax-H3, Gemma 4, DeepSeek-V4, FLUX and more.

- **Stars**: 70,974
- **Language**: Python
- **Topics**: agent, chatgpt, deepseek, fine-tuning, gemma, gemma3, gpt-oss, image-generation, llama, llm, llms, openai, qwen, reinforcement-learning, self-hosted, stable-diffusion, text-to-speech, tts, ui, unsloth
- **License**: Apache-2.0

### 한줄 요약
Unsloth는 LLM·확산·음성·임베딩 모델을 로컬에서 실행하고, 적은 GPU 메모리로 빠르게 파인튜닝·배포할 수 있는 통합 AI 플랫폼입니다.

### 주요 기능
- LLM, diffusion, TTS, embedding 모델의 로컬 추론·학습을 지원합니다.
- LoRA, QLoRA, full fine-tuning, GRPO, DPO, FP8 등 다양한 학습 방식을 제공합니다.
- 일반 LLM 파인튜닝은 최대 2배 빠르고 VRAM 사용량은 최대 70% 적으며, MoE 학습은 최대 12배 빠릅니다.
- OpenAI·Anthropic 호환 API와 MCP를 통해 Claude Code, Codex 등 외부 에이전트를 로컬 모델에 연결합니다.
- GGUF, NVFP4, FP8 내보내기와 PDF·CSV·DOCX 기반 데이터셋 생성을 지원합니다.

### 사용 시나리오
민감한 데이터를 외부 API로 보내지 않고 사내 문서용 RAG나 코딩 에이전트를 구축할 때 유용합니다. 소비자용 GPU에서 Llama, Qwen, Gemma, DeepSeek 계열을 파인튜닝하거나 이미지·TTS 모델을 실험한 뒤, OpenAI 호환 API로 기존 애플리케이션에 연결할 수 있습니다. 무료 Colab·Kaggle Notebook은 별도 장비 없이 학습을 검증하는 데 적합합니다.

### 기술 스택
핵심 언어는 Python이며 PyTorch, Hugging Face Transformers·TRL, Triton kernel, llama.cpp, MLX 등을 활용합니다. Desktop은 Tauri 기반이고 Studio는 웹 UI로 제공됩니다. CPU와 NVIDIA·AMD·Intel GPU, Apple Silicon, Vulkan 및 multi-GPU 환경을 폭넓게 지원합니다.

### 주목 이유
70,974개의 star를 확보한 대형 프로젝트로, 최근 AMD 학습 지원, MCP 제어, 로컬 에이전트 연동, DeepSeek-V4·Gemma 4·Qwen3.6 지원이 잇달아 추가됐습니다. 특히 로컬 AI와 에이전트 생태계가 결합되는 흐름에서 속도·메모리 효율과 사용 편의성을 동시에 제공한다는 점이 주목받고 있습니다.

### 실용성 평가
Desktop v0.1.701-beta와 설치 스크립트, Docker, 풍부한 Notebook이 제공돼 즉시 시험할 수 있습니다. 다만 하드웨어별 PyTorch·ROCm·Vulkan 호환성을 확인해야 하며 Studio는 Beta입니다. 공개 터널 사용 시 API key 유출과 코드 실행 권한에 주의해야 합니다. Core는 Apache-2.0, Studio UI 등 일부 구성요소는 AGPL-3.0이므로 상용 배포 전 라이선스 범위를 검토해야 합니다.

---

## 2. [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills)

> Agent skills for Obsidian. Teach your agent to use Obsidian CLI and open formats including Markdown, Bases, JSON Canvas.

- **Stars**: 45,612
- **Topics**: agents, agentskills, bases, claude, clawdbot, cli, codex, defuddle, hermes, jsoncanvas, markdown, md, obsidian, openclaw, opencode, skills
- **License**: MIT

### 한줄 요약

Obsidian의 개방형 포맷과 CLI를 Claude Code, Codex, OpenCode 같은 AI 에이전트가 정확하게 다루도록 지원하는 Agent Skills 모음입니다.

### 주요 기능

- `obsidian-markdown`: wikilinks, embeds, callouts, properties 등 Obsidian Flavored Markdown 작성·편집
- `obsidian-bases`: `.base` 파일의 views, filters, formulas, summaries 생성·수정
- `json-canvas`: `.canvas` 파일의 nodes, edges, groups, connections 관리
- `obsidian-cli`: Obsidian vault 조작과 plugin·theme 개발 작업 지원
- `defuddle`: 웹페이지의 불필요한 요소를 제거하고 깨끗한 Markdown으로 추출해 토큰 사용량 절감

### 사용 시나리오

AI 에이전트로 Obsidian vault의 노트를 자동 정리하거나, 문서 간 wikilink를 연결하고 properties를 일괄 수정할 때 유용합니다. 수집한 웹 자료를 Markdown으로 정제해 저장하거나, Bases 기반 대시보드와 JSON Canvas 지식 지도를 자동 생성하는 작업에도 활용할 수 있습니다. Obsidian plugin·theme 개발 과정에서 CLI 작업을 위임하는 용도로도 적합합니다.

### 기술 스택

실행 애플리케이션보다는 `SKILL.md` 중심의 지침 패키지이며, Agent Skills specification을 따릅니다. 주요 대상 포맷은 Markdown, Obsidian Bases, JSON Canvas이고 Obsidian CLI 및 Defuddle과 연동합니다. Marketplace 명령이나 `npx skills`로 설치할 수 있으며 Claude Code, Codex, OpenCode를 지원합니다. 라이선스는 MIT이고, 대표 프로그래밍 언어는 별도로 표시되지 않았습니다.

### 주목 이유

45,612 stars를 확보한 대형 프로젝트로, 개인 지식 관리와 AI 에이전트 자동화가 결합되는 흐름을 직접 겨냥합니다. 특정 에이전트에 종속되지 않고 Claude Code, Codex, OpenCode에서 재사용할 수 있다는 점과, Markdown뿐 아니라 Bases·JSON Canvas·CLI까지 Obsidian 생태계를 폭넓게 지원한다는 점이 주목 요인입니다.

### 실용성 평가

설치 방식과 에이전트별 경로가 명확해 즉시 적용하기 쉽고, 개방형 포맷을 사용해 데이터 종속 위험도 낮습니다. 다만 실제 품질은 사용하는 에이전트의 지시 준수 능력과 Obsidian CLI 환경에 좌우됩니다. OpenCode는 내부 `skills/`만 복사하지 말고 저장소 전체를 지정된 구조로 clone해야 하며, 설치 후 재시작이 필요합니다.

---

## 3. [repowise-dev/repowise](https://github.com/repowise-dev/repowise)

> Codebase intelligence for AI and humans: code health scores, auto-generated docs, git analytics, dead code detection, and architectural decisions via MCP.

- **Stars**: 5,719
- **Language**: Python
- **Topics**: ai, code-complexity, code-health, code-intelligence, code-quality, dead-code, developer-tools, documentation, git-analytics, mcp, open-source, python, refactoring, static-analysis, technical-debt
- **License**: AGPL-3.0

### 한줄 요약
repowise는 코드베이스를 한 번 색인해 AI 코딩 에이전트와 개발자에게 의존성, 문서, Git 이력, 코드 건강도, 변경 위험을 제공하는 로컬 중심 코드 인텔리전스 플랫폼입니다.

### 주요 기능
- 18개 언어의 AST를 분석해 파일·심볼 의존성 그래프와 호출 관계, 실행 흐름을 구축합니다.
- 49개 결정론적 탐지기로 파일별 코드 건강도를 1~10점으로 평가하고 구체적인 리팩터링 계획을 제안합니다.
- Git 이력에서 hotspot, 소유권, co-change, bus factor, 버그 수정 이력을 분석합니다.
- 자동 생성 Wiki와 아키텍처 결정을 관리하며, Claude Code·Codex·Cursor 등에 작업 중심 MCP 도구 10개를 제공합니다.
- `distill`, PR Bot, 영향 테스트 분석으로 명령 출력과 변경 검토 비용을 줄입니다.

### 사용 시나리오
대규모 또는 낯선 저장소에서 AI 에이전트가 관련 파일과 변경 영향 범위를 빠르게 파악하도록 할 때 유용합니다. 기술 부채 우선순위 선정, dead code 정리, PR 위험 검토, 신규 개발자 온보딩, 여러 저장소 간 API 계약 확인에도 활용할 수 있습니다.

### 기술 스택
Python 기반 CLI이며 tree-sitter와 Git 데이터를 이용해 정적·이력 분석을 수행합니다. Leiden community, PageRank, LCOM4, McCabe complexity, Rabin-Karp clone detection 등을 활용하며, 로컬 대시보드와 MCP 서버를 함께 제공합니다. 핵심 색인은 LLM 호출 없이 동작하고 PyPI에서 설치할 수 있으며 라이선스는 AGPL-3.0입니다.

### 주목 이유
GitHub Stars 5,719개를 확보한 가운데 AI 코딩 에이전트의 반복적인 코드 탐색 비용을 실측 수치로 공략한 점이 돋보입니다. 공개 벤치마크에서 파일 탐색 coverage 0.876, 에이전트 출력 token 31.6% 절감, commit 문맥 token 97% 절감을 제시합니다. 코드 건강도의 ROC AUC도 21개 저장소·9개 언어에서 0.737로 보고했습니다.

### 실용성 평가
`pip install repowise` 후 API key 없이 약 5분 내 시작할 수 있어 즉시 적용성이 높고, 코드가 외부로 나가지 않아 private repository에도 적합합니다. 다만 Django 색인에 366.8초가 걸려 비교 도구보다 느리며, 일부 의미 검색과 고품질 서술형 문서에는 별도 embedder 또는 LLM이 필요합니다. 네트워크 서비스로 수정판을 제공할 경우 AGPL-3.0 의무도 검토해야 합니다.

---

## 4. [smicallef/spiderfoot](https://github.com/smicallef/spiderfoot)

> SpiderFoot automates OSINT for threat intelligence and mapping your attack surface.

- **Stars**: 20,612
- **Language**: Python
- **Topics**: attacksurface, cti, cybersecurity, footprinting, hacking, information-gathering, information-security, infosec, intelligence-gathering, osint, osint-framework, osint-reconnaissance, osint-tool, pentesting, python, recon, security-tools, threat-intelligence, threatintel
- **License**: MIT

### 한줄 요약
SpiderFoot는 200개 이상의 모듈을 연계해 위협 인텔리전스 수집과 외부 공격 표면 탐색을 자동화하는 Python 기반 OSINT 프레임워크입니다.

### 주요 기능
- IP, 도메인, CIDR, ASN, 이메일, 전화번호, 사용자명, 암호화폐 주소 등 다양한 대상을 조사합니다.
- 200개 이상의 모듈이 publisher/subscriber 방식으로 데이터를 교환하며 연관 정보를 확장합니다.
- Web UI와 CLI를 모두 제공하고 결과를 CSV, JSON, GEXF로 내보낼 수 있습니다.
- YAML 기반 correlation engine과 기본 제공 규칙 37개로 수집 정보의 관계와 위험 신호를 분석합니다.
- SHODAN, VirusTotal, Censys, HaveIBeenPwned 등 외부 서비스와 Nmap, Nuclei, DNSTwist 같은 도구를 연동합니다.

### 사용 시나리오
보안팀은 조직의 도메인과 IP를 기준으로 노출된 하위 도메인, 클라우드 버킷, 열린 포트, 유출 계정 및 악성 평판을 점검할 수 있습니다. Red Team이나 침투 테스트 담당자는 대상의 인프라와 관련 계정을 사전 정찰하고, CTI 분석가는 여러 공개 데이터 소스에서 수집한 단서를 연결해 조사 범위를 확장할 수 있습니다. 반드시 소유하거나 명시적으로 허가받은 자산에만 능동 스캔 기능을 사용해야 합니다.

### 기술 스택
주 언어는 Python 3이며 최소 Python 3.7이 필요합니다. SQLite를 저장소로 사용하고 내장 웹 서버, CLI, 시각화, TOR 연동, Dockerfile을 제공합니다. 모듈 간 이벤트 전달 구조와 YAML 규칙 기반 상관분석 엔진을 결합했으며 MIT 라이선스로 배포됩니다.

### 주목 이유
GitHub Star 20,612개를 확보했고 2012년부터 개발된 장수 프로젝트입니다. 단순 정보 수집기를 넘어 공격 표면 관리와 위협 인텔리전스를 한 도구에서 다루며, 200개 이상의 통합과 37개 상관 규칙을 제공한다는 점이 강점입니다. 공급망 보안과 인터넷 노출 자산 관리의 중요성이 커지는 흐름에서 다시 살펴볼 가치가 높습니다.

### 실용성 평가
안정 버전은 v4.0이며 설치 절차와 문서, Web UI가 갖춰져 있어 즉시 시험할 수 있습니다. 다만 일부 모듈은 API 키나 유료 서비스가 필요하고, `master`는 미검증 기능을 포함할 수 있으므로 운영 환경에서는 패키지 릴리스를 권장합니다. 대규모 스캔에서는 외부 API 제한, 오탐 검토, 개인정보 및 관련 법규 준수가 필요합니다.

---

## 5. [maildev/maildev](https://github.com/maildev/maildev)

> :mailbox: SMTP Server + Web Interface for viewing and testing emails during development.

- **Stars**: 5,986
- **Language**: TypeScript
- **Topics**: developer-tools, development, docker, mailcatcher, maildev, nodejs, nodemailer, smtp, smtp-server, testing
- **License**: MIT

### 한줄 요약
MailDev는 개발 중 발송되는 이메일을 실제 수신자에게 보내지 않고 로컬 SMTP 서버에서 포착해 Web UI로 확인·검증하는 TypeScript 기반 이메일 테스트 도구입니다.

### 주요 기능
- 기본 `1025` 포트에서 SMTP 메일을 수신하고 `1080` 포트의 React Web UI에서 HTML·텍스트·헤더·첨부파일을 확인합니다.
- WebSocket을 통해 새 메일을 실시간으로 표시하며, 반응형 이메일을 가변 크기 미리보기로 테스트할 수 있습니다.
- REST API와 Node.js API를 제공하고, 메일 저장 디렉터리·HTTPS·인증·최대 메시지 크기(기본 50MB)를 설정할 수 있습니다.
- 외부 SMTP로 선택적 Relay 또는 규칙 기반 Auto Relay를 지원합니다.
- MCP 서버를 통해 Claude, Cursor, Codex 등 AI agent가 메일 검색, 인증 링크·토큰 추출, 전달 상태 확인을 수행할 수 있습니다.

### 사용 시나리오
회원가입 인증, 비밀번호 재설정, 주문 알림처럼 이메일이 포함된 기능을 개발할 때 유용합니다. Node.js뿐 아니라 Django, Rails, Spring Boot의 SMTP 대상만 MailDev로 지정하면 실제 발송 없이 내용과 레이아웃을 안전하게 검증할 수 있습니다. Docker에서는 `maildev/maildev` 이미지를 실행해 CI나 팀 개발 환경에도 쉽게 연결할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며 v3는 pnpm workspaces 기반 monorepo입니다. `core`, `smtp`, `api`, `ui`, `mcp`, `cli` 패키지로 분리되어 있고 React, Fastify, Tailwind CSS, `smtp-server`, `mailparser`, WebSocket을 활용합니다. 라이선스는 MIT이며 TypeScript 5.0을 지원합니다.

### 주목 이유
GitHub Stars 5,986개를 확보한 검증된 개발 도구가 v3.0 release candidate에서 전체 구조와 코드를 재작성했습니다. 특히 AI agent가 인증 메일을 직접 탐색할 수 있는 MCP 통합은 자동화된 E2E 테스트 흐름과 맞물려 다시 주목받을 만한 변화입니다.

### 실용성 평가
npm 전역 설치나 Docker 명령 하나로 즉시 사용할 수 있고 프레임워크 종속성도 낮아 실용성이 높습니다. 다만 v3는 아직 RC 단계이므로 운영적인 안정성이 중요하면 README 권고대로 최신 v2를 사용하는 편이 안전합니다. Relay 설정 시 실제 메일이 발송될 수 있으므로 수신자 제한 규칙과 SMTP 자격 증명 관리에도 주의해야 합니다.

---
