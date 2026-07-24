# Weekly OSS Radar - 2026-07-25

> Auto-generated on 2026-07-25 05:02 KST

---

## 1. [Lordog/dive-into-llms](https://github.com/Lordog/dive-into-llms)

> 《动手学大模型Dive into LLMs》系列编程实践教程

- **Stars**: 44,968
- **Language**: Jupyter Notebook

### 한줄 요약
Lordog/dive-into-llms는 대형언어모델(LLM)을 실습 중심으로 배우도록 구성된 무료 프로그래밍 튜토리얼 모음입니다.

### 주요 기능
- LLM 미세조정, 배포, API 호출, Prompting, Chain-of-Thought 실습 제공
- 지식 편집, 모델 워터마크, Jailbreak, LLM Steganography 등 안전·보안 주제 포함
- 수학 추론, GUI Agent, Agent Safety, RLHF 안전 정렬까지 최신 LLM 연구 주제 확장
- 각 장마다 PDF 강의자료, README 튜토리얼, Jupyter Notebook 실습 스크립트 제공
- Huawei Ascend 커뮤니티와 연계한 《大模型开发全流程》 공익 과정 추가

### 사용 시나리오
LLM을 처음 접하는 학생, 연구자, 개발자가 개념 학습에 그치지 않고 직접 코드를 실행하며 모델 미세조정, 추론, 배포, 안전성 실험을 해보고 싶을 때 유용합니다. 대학 수업 보조자료, 연구실 온보딩, LLM 프로젝트 설계 전 사전 학습 자료로 쓰기 좋습니다.

### 기술 스택
주 언어는 Jupyter Notebook이며, 튜토리얼은 PDF 강의자료, Markdown 문서, Notebook 실습 파일로 구성됩니다. 프로젝트는 Shanghai Jiao Tong University의 자연어처리·AI 안전 관련 강의에서 확장되었고, 일부 과정은 Huawei Ascend 기반 소프트웨어·하드웨어 환경을 다룹니다.

### 주목 이유
Stars가 44,968개에 달할 정도로 이미 큰 관심을 받은 LLM 교육형 오픈소스입니다. 2025년 6월 6일 업데이트에서 수학 추론, GUI Agent, LLM Alignment, Steganography 등 최근 LLM 생태계의 핵심 주제를 보강했고, Huawei Ascend와 함께 초급·중급·고급 과정까지 확장한 점이 주목됩니다. 단순한 개념 설명보다 “动手学”, 즉 직접 해보는 실습형 접근이 강점입니다.

### 실용성 평가
즉시 학습 자료로 활용하기 좋고, 각 장이 강의자료·튜토리얼·스크립트로 연결되어 실습 진입 장벽이 낮습니다. 다만 README 기준 상태가 `building`, 버전이 `v0.1.0`이므로 완성형 교재라기보다 계속 확장 중인 교육 프로젝트로 보는 것이 적절합니다. 중국어 자료 중심이라 한국어 사용자는 번역 부담이 있을 수 있고, 일부 실습은 특정 모델·API·Ascend 환경 의존성을 확인해야 합니다.

---

## 2. [yorukot/superfile](https://github.com/yorukot/superfile)

> Pretty fancy and modern terminal file manager

- **Stars**: 19,438
- **Language**: Go
- **Topics**: bubbletea, cli, file-manager, filemanager, filesystem, golang, hacktoberfest, linux-app, terminal-app, terminal-based, tui
- **License**: MIT

### 한줄 요약
superfile은 Go로 만든 현대적인 터미널 기반 파일 매니저로, `spf` 명령 하나로 그래픽 UI에 가까운 파일 탐색 경험을 TUI에서 제공하는 프로젝트입니다.

### 주요 기능
- 터미널 안에서 파일 탐색, 이동, 복사, 삭제 등 일반 파일 작업 수행
- Linux, macOS, Windows 지원, 단 Windows는 아직 완전 지원 단계는 아님
- Plugin과 Theme 시스템을 통해 기능과 외형 커스터마이징 가능
- Hotkeys 설정 지원, vim/nvim 사용자용 키맵 변경 안내 제공
- GitHub 최신 release를 확인하는 자동 업데이트 알림 기능 제공

### 사용 시나리오
superfile은 GUI 파일 매니저를 열기 어려운 서버 환경, SSH 세션, 개발자 터미널 워크플로에서 유용합니다. 예를 들어 프로젝트 디렉터리 구조를 빠르게 훑거나, CLI 작업 중 파일을 정리하거나, vim/nvim·tmux 중심 환경에서 마우스 없이 파일을 관리할 때 적합합니다. 기존 `ranger`, `nnn`, `lf` 같은 터미널 파일 매니저를 쓰던 사용자에게 더 세련된 시각적 경험을 제공하는 대안이 될 수 있습니다.

### 기술 스택
주 언어는 Go이며, 토픽상 `bubbletea`, `cli`, `terminal-app`, `tui`, `filesystem`을 중심으로 구성된 터미널 UI 애플리케이션입니다. 실행 바이너리는 `spf`이고, macOS/Linux는 설치 스크립트 또는 직접 빌드, Windows는 Powershell, Winget, Scoop 설치를 지원합니다. 라이선스는 MIT입니다.

### 주목 이유
현재 GitHub Stars가 **19,438개**로 이미 상당한 관심을 받은 프로젝트입니다. 개발자 생산성 도구와 터미널 기반 앱에 대한 수요가 계속 커지는 흐름 속에서, superfile은 “예쁜 modern terminal file manager”라는 명확한 포지션을 잡고 있습니다. Homebrew 설치 수, GitHub release 다운로드 배지, Discord 커뮤니티, Ko-fi 후원 링크까지 갖춰 단순 실험작보다는 커뮤니티 기반 오픈소스 도구로 성장 중인 점도 눈에 띕니다.

### 실용성 평가
즉시 사용 가능성은 높은 편입니다. macOS/Linux는 원라인 설치가 가능하고, Windows도 Winget/Scoop 경로가 마련되어 있습니다. 다만 Windows는 “Not fully supported yet”로 명시되어 있어 주 사용 환경이 Windows라면 일부 기능이나 안정성 이슈를 감안해야 합니다. 자동 업데이트 체크는 편리하지만 원하지 않으면 `auto_check_update`를 false로 꺼야 합니다. 전체적으로 터미널 중심 개발자에게 실용적인 도구이며, 테마·플러그인·핫키 문서가 있는 점에서 장기 사용에도 적합합니다.

---

## 3. [cporter202/API-mega-list](https://github.com/cporter202/API-mega-list)

> This GitHub repo is a powerhouse collection of APIs you can start using immediately to build everything from simple automations to full-scale applications. One of the most valuable API lists on GitHub—period. 💪

- **Stars**: 7,325
- **Language**: JavaScript
- **Topics**: ai-tools, api, api-collection, api-directory, api-list, apify, artificial-intelligence, automation, awesome-list, data-collection, developer-resources, developer-tools, ecommerce, lead-generation, mcp, open-source, public-apis, real-estate, social-media, web-scraping

> *분석 생성에 실패하여 레포 설명을 표시합니다.*

This GitHub repo is a powerhouse collection of APIs you can start using immediately to build everything from simple automations to full-scale applications. One of the most valuable API lists on GitHub—period. 💪

---

## 4. [omnigent-ai/omnigent](https://github.com/omnigent-ai/omnigent)

> Omnigent is an open-source AI agent framework and meta-harness: orchestrate Claude Code, Codex, Cursor, Pi, and custom agents — swap harnesses without rewriting, enforce policies and sandboxing, and collaborate in real time from any device.

- **Stars**: 7,713
- **Language**: Python
- **Topics**: agent-framework, agent-governance, agent-orchestration, agents, ai, ai-agent, ai-agents, claude-code, codex, coding-agents, developer-tools, llm, ml, multi-agent, python, sandbox
- **License**: Apache-2.0

### 한줄 요약
Omnigent는 Claude Code, Codex, Cursor, OpenCode, Pi 등 여러 AI coding agent를 하나의 공통 계층에서 실행·교체·감독·협업할 수 있게 해주는 Python 기반 오픈소스 meta-harness입니다.

### 주요 기능
- Claude Code, Codex, Cursor, OpenCode, Hermes, Pi 및 YAML로 정의한 custom agent를 동일한 세션에서 오케스트레이션
- 터미널, 브라우저, 휴대폰, macOS desktop app 간 세션 동기화 및 실시간 협업 지원
- Modal, Daytona, E2B, Kubernetes, Databricks 등 cloud sandbox에서 agent 실행
- 정책 기반 거버넌스: shell 실행, 파일 수정, tool 사용, 비용 한도 등을 승인·차단·제한
- 팀원이 live session을 공유하거나 co-drive, fork 방식으로 이어서 작업 가능

### 사용 시나리오
여러 AI coding agent를 비교·조합해 개발 업무를 자동화하려는 팀에 적합합니다. 예를 들어 Claude Code가 구현한 diff를 Codex가 리뷰하게 하거나, 작업을 여러 sub-agent에 나눠 병렬 처리할 수 있습니다. 로컬 노트북뿐 아니라 서버나 cloud sandbox에서 agent를 실행하고, 모바일 브라우저로 진행 상황을 확인하는 워크플로에도 맞습니다.

### 기술 스택
주 언어는 Python이며 Python 3.12+가 필요합니다. 설치는 `uv tool install omnigent`, `pip install omnigent`, Homebrew, 또는 `install_oss.sh`로 가능합니다. Node.js 22 LTS 이상, `npm`, `git`, `tmux`가 주요 전제 조건이며 Linux에서는 `bubblewrap`, macOS에서는 `seatbelt` sandbox를 활용합니다. 라이선스는 Apache-2.0이고, 현재 상태는 README 기준 `alpha`입니다.

### 주목 이유
Stars 7,713개를 기록한 agent-framework / agent-orchestration 프로젝트로, 최근 AI coding agent 생태계의 핵심 문제인 “도구별 종속성”과 “agent governance”를 직접 겨냥합니다. Claude Code, Codex, Cursor 같은 개별 도구가 빠르게 확산되는 상황에서, 이를 바꾸거나 결합해도 워크플로를 다시 짜지 않게 해주는 공통 실행 계층이라는 점이 트렌드와 잘 맞습니다.

### 실용성 평가
기능 범위는 매우 실용적이며 설치, 실행, 배포, 팀 협업, 정책 설정까지 README가 구체적입니다. 다만 status가 `alpha`이므로 프로덕션 팀 환경에서는 sandbox 격리, 권한 정책, telemetry opt-out, Windows degraded mode 같은 제약을 검토해야 합니다. 실험적 agent orchestration이나 내부 개발 자동화 PoC에는 바로 써볼 만합니다.

---

## 5. [yizhiyanhua-ai/fireworks-tech-graph](https://github.com/yizhiyanhua-ai/fireworks-tech-graph)

> Generate production-quality SVG+PNG technical diagrams from natural language. 7 styles, UML support, and AI/Agent workflow patterns.

- **Stars**: 9,360
- **Language**: Python
- **Topics**: agent-workflows, ai, claude-code, developer-tools, diagrams, svg
- **License**: MIT

### 한줄 요약
`fireworks-tech-graph`는 자연어 설명을 기반으로 검증된 SVG/PNG 기술 다이어그램, 오프라인 HTML, GIF 애니메이션까지 생성하는 Codex·Claude Code용 Agent Skill입니다.

### 주요 기능
- 12개 시각 스타일과 14개 UML 다이어그램 타입 지원
- 자연어 입력을 Semantic IR, Route Planner, SVG Build, Validation 단계로 변환
- SVG와 1920px PNG 출력, 오프라인 HTML export, 960px GIF 애니메이션 생성
- C4 Review, Cloud Fabric, Event Transit, Ops Pulse 등 엔지니어링 계약 기반 스타일 제공
- 라벨 충돌, edge crossing, marker integrity, clipping 등을 검증하는 geometry-safe 렌더링 루프

### 사용 시나리오
AI Agent 아키텍처, RAG 파이프라인, Tool Call Flow, Multi-Agent 협업 구조, Kubernetes·Kafka·PostgreSQL 기반 시스템 구성도처럼 문서화가 필요한 기술 구조를 빠르게 시각화할 때 유용합니다. README, Wiki, ADR, 설계 리뷰, 발표 자료에 들어갈 다이어그램을 손으로 draw.io나 Mermaid로 다듬기보다 “Mem0 memory architecture, dark style” 같은 프롬프트로 바로 생성하는 흐름에 적합합니다.

### 기술 스택
주 언어는 Python이며, `scripts/fireworks.py`를 중심으로 validate, render, check, export-html, animate 기능을 제공하는 CLI 구조입니다. SVG 렌더링은 `cairosvg` 또는 `rsvg-convert`를 사용하고, 고품질 PNG·GIF 경로에는 Node.js 18+, Chrome/Chromium, `puppeteer-core`, FFmpeg/FFprobe가 선택적으로 필요합니다. 스키마 기반 Diagram IR, geometry routing, SVG validator, interactive HTML exporter, motion pipeline이 분리되어 있어 단순 프롬프트 예제가 아니라 실행 가능한 생성기·검증기 형태입니다.

### 주목 이유
현재 9,360 stars를 기록한 MIT 라이선스 프로젝트로, `agent-workflows`, `ai`, `claude-code`, `developer-tools`, `diagrams`, `svg` 토픽에 걸쳐 있습니다. AI 코딩 에이전트와 개발 문서 자동화가 확산되는 흐름에서, 단순 이미지 생성이 아니라 “검증 가능한 기술 다이어그램”을 Agent Skill로 제공한다는 점이 차별점입니다. 특히 Codex와 Claude Code 양쪽에서 동일하게 동작하고, 5.75초·115프레임 GIF 같은 구체적 motion contract까지 포함한 점이 실험적이면서도 실용적입니다.

### 실용성 평가
즉시 사용 가능성은 높은 편입니다. 설치 명령, CLI, fixtures, schemas, tests, troubleshooting이 잘 갖춰져 있고 Python 3.9+ 환경에서 기본 SVG/PNG 생성은 비교적 쉽게 시작할 수 있습니다. 다만 GIF나 브라우저 기반 고품질 export는 Puppeteer, Chromium, FFmpeg 의존성이 있어 CI나 사내 환경에서는 세팅 비용이 있습니다. 또한 다이어그램 품질은 프롬프트와 스타일 계약에 영향을 받으므로, 중요한 아키텍처 문서에는 생성 후 visual review와 수정 루프를 함께 운영하는 것이 안전합니다.

---
