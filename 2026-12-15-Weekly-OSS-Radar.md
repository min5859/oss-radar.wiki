# Weekly OSS Radar - 2026-12-15

> Auto-generated on 2026-12-15 05:02 KST

---

## 1. [openai/openai-cookbook](https://github.com/openai/openai-cookbook)

> Examples and guides for using the OpenAI API

- **Stars**: 78,062
- **Language**: Jupyter Notebook
- **Topics**: chatgpt, gpt-4, openai, openai-api
- **License**: MIT

### 한줄 요약
`openai/openai-cookbook`은 OpenAI API로 흔한 작업을 처리하는 예제 코드와 가이드를 모은 공식 레포지토리입니다. 현재 star는 78,062개입니다.

### 주요 기능
- Jupyter Notebook 기반의 실행 가능한 예제 모음(대부분 Python이며, 개념은 다른 언어에도 적용 가능)
- OpenAI API를 쓰는 일반적인 작업별 가이드
- [cookbook.openai.com](https://cookbook.openai.com)에서 예제를 탐색할 수 있는 웹사이트
- `OPENAI_API_KEY` 환경변수나 `.env` 파일로 인증하는 방식 안내
- 외부 도구·강의 등 관련 리소스 링크 큐레이션

### 사용 시나리오
- OpenAI API를 처음 쓰는 개발자가 동작하는 샘플을 복사해 빠르게 프로토타입을 만들 때
- chatgpt, gpt-4 기반 기능(대화, 텍스트 처리 등)을 서비스에 붙이기 전에 구현 패턴을 참고할 때
- 팀 내 학습 자료나 워크숍 실습 자료로 노트북을 활용할 때

### 기술 스택
- 언어: Jupyter Notebook(주력), Python 코드 중심
- 의존성: OpenAI API 계정과 API 키가 필요하며, 예제별로 필요한 라이브러리가 다를 수 있습니다.
- 구조: 노트북 중심의 예제 컬렉션이고 웹사이트로 함께 제공됩니다.
- 라이선스: MIT
- 토픽: chatgpt, gpt-4, openai, openai-api

### 주목 이유
star가 78,062개로 매우 많은 대표적인 LLM 학습 자료입니다. OpenAI API 활용이 계속 늘면서 공식 예제의 수요도 꾸준합니다. 이번 주 급증 요인은 README만으로는 알 수 없고, 새 예제가 추가됐을 가능성이 있습니다. 이 부분은 확인이 필요합니다.

### 실용성 평가
- 즉시 사용: 가능합니다. API 키만 설정하면 노트북을 바로 실행할 수 있습니다.
- 성숙도: 공식 레포이고 MIT 라이선스이며 커뮤니티 규모도 커서 높은 편입니다.
- 주의점: 실행하면 API 비용이 발생합니다. API가 자주 바뀌므로 일부 예제는 최신 버전과 맞지 않을 수 있습니다. 완성된 라이브러리가 아니라 참고용 예제 모음이므로 운영 환경에는 직접 보강해 써야 합니다.

---

## 2. [qbittorrent/qBittorrent](https://github.com/qbittorrent/qBittorrent)

> qBittorrent BitTorrent client

- **Stars**: 42,560
- **Language**: C++
- **Topics**: bittorrent, bittorrent-client, c-plus-plus, crossplatform, torrent, torrent-client
- **License**: NOASSERTION

### 한줄 요약
qBittorrent는 C++/Qt로 작성되고 libtorrent-rasterbar(Arvid Norberg 개발)를 엔진으로 쓰는 크로스플랫폼 오픈소스 BitTorrent 클라이언트입니다.

### 주요 기능
- libtorrent 기반의 빠르고 안정적인 토렌트 다운로드·시딩
- Unicode 지원과 다양한 부가 기능(README 기준 "many features")
- DB-IP의 IP to Country Lite 데이터베이스(CC BY 4.0)로 피어 국가를 식별
- Windows·macOS·Linux를 지원하는 크로스플랫폼 GUI
- v3.3.4부터 소스 tarball과 바이너리에 PGP 서명(키 4096R/5B7CC9A2)을 적용해 배포물 무결성을 검증

### 사용 시나리오
- 광고나 번들 소프트웨어가 없는 오픈소스 토렌트 클라이언트가 필요한 개인 사용자
- 리눅스 ISO, 오픈소스 배포판, 대용량 공개 데이터셋을 P2P로 내려받고 공유하는 경우
- 서버나 NAS 환경에서 장기간 시딩을 돌리는 경우
- 여러 OS에서 같은 도구를 일관되게 쓰고 싶은 팀이나 커뮤니티

### 기술 스택
- 언어: C++, GUI 프레임워크: Qt
- 핵심 의존성: libtorrent-rasterbar
- 빌드·CI: GitHub Actions(ci_ubuntu 워크플로)
- 라이선스: GitHub에서는 NOASSERTION으로 표시됩니다. 정확한 조건은 COPYING 파일에서 확인해야 합니다.
- Stars 42,560, 토픽은 bittorrent, torrent-client, crossplatform 등입니다.

### 주목 이유
README만으로는 이번 주에 갑자기 주목받는 계기를 알 수 없습니다. 신규 프로젝트의 급등이 아니라 오랜 기간 쌓인 신뢰로 42,560 stars에 이른 대표 BitTorrent 클라이언트입니다. 플랫폼 종속이나 광고 문제가 있는 상용 클라이언트의 대안으로 꾸준히 수요가 있고, 서명된 릴리스를 제공하는 점도 보안 측면에서 평가받는 것으로 보입니다.

### 실용성 평가
- 즉시 사용 가능: 오랜 기간 쓰인 성숙한 프로젝트이며, 설치 방법은 INSTALL 파일에 있습니다.
- 지원 채널이 잘 갖춰져 있습니다. 공식 사이트, wiki, 포럼, 버그 트래커, IRC(#qbittorrent, irc.libera.chat)가 있습니다.
- 주의점: 소스 빌드 시 Qt와 libtorrent 버전 호환성을 확인해야 합니다. 라이선스는 NOASSERTION이므로 재배포나 상용 활용 전에 COPYING을 검토하세요. 저작권이 있는 콘텐츠의 불법 공유는 법적 책임이 따를 수 있습니다.
- 서명 키를 확인하고 공식 배포처에서만 내려받는 것을 권장합니다.

---

## 3. [CodebuffAI/freebuff](https://github.com/CodebuffAI/freebuff)

> Free unlimited AI coding agent for desktop, terminal (CLI), browser, and full-stack app deployment — plus Buffy personal AI assistant. Used by 1M+ developers.

- **Stars**: 14,707
- **Language**: TypeScript
- **Topics**: ai-agent, ai-coding-agent, app-builder, autonomous-agents, cli, code-generation, coding-agent, deepseek, desktop-app, developer-tools, free, full-stack, mcp, open-source, pair-programming, personal-ai-assistant, terminal, unlimited, vibe-coding, web-development
- **License**: Apache-2.0

### 한줄 요약
Freebuff는 광고로 운영비를 충당해 구독, 신용카드, API 키 없이 무제한으로 쓸 수 있는 오픈소스 AI 코딩 에이전트입니다. 데스크톱, CLI, 브라우저, 모바일에서 쓸 수 있고, 풀스택 앱 배포까지 지원합니다. 현재 GitHub star는 14,707개이고 라이선스는 Apache-2.0입니다.

### 주요 기능
- 9개의 전문 서브에이전트가 컨텍스트 수집, 계획, 구현, 리뷰를 나눠 맡습니다. 턴 단위 undo도 지원합니다.
- DeepSeek V4.1 Flash(1M 컨텍스트), Solar Pro 4 등 여러 모델을 무료 무제한으로 제공합니다.
- Desktop(macOS, Windows, Linux), CLI(`npm install -g freebuff`), 브라우저 워크스페이스, iOS/Android 앱을 지원합니다.
- 미리보기, 프로덕션 배포, 도메인, 인증, DB를 갖춘 Website & App Builder가 있습니다.
- Gmail, Slack, Notion, GitHub와 연동되는 개인 비서 Buffy가 있습니다. 로컬 Claude Code·Codex 탭, ChatGPT 구독, MCP 서버도 연결할 수 있습니다.

### 사용 시나리오
- 터미널에서 기존 프로젝트의 파일 탐색, 수정, 검증을 자동화할 때 씁니다.
- git worktree로 격리한 에이전트 여러 개를 병렬로 돌려 기능을 동시에 개발할 때 씁니다.
- 설치 없이 브라우저에서 웹사이트나 앱을 만들어 바로 배포할 때 씁니다.
- 비용 부담 없이 vibe coding을 시도하는 개인이나 학생에게 맞습니다.

### 기술 스택
- Bun 기반 TypeScript 모놀리포입니다.
- 멀티 에이전트 오케스트레이션, 도구, SDK를 갖춘 프레임워크 위에서 동작하며, `@codebuff/sdk`로 커스텀 에이전트를 만들 수 있습니다.
- 로컬 개발에는 Docker와 `.env.local`이 필요합니다.
- Gemini 3.1 Flash Lite는 파일 탐색과 리서치 같은 보조 작업에 내부적으로 쓰입니다.
- 일부 모델은 양자화(`Q8_0`) 빌드로 서빙될 수 있습니다.

### 주목 이유
- "사용자 100만 명 이상", "Opus 5급 벤치마크 성능"을 내세워 무료 AI 코딩 도구로 관심을 모으고 있습니다.
- Cursor, Claude Code 같은 구독형 도구와 달리 광고 기반 무료 모델을 택해, 비용 문제를 겪는 개발자들의 수요에 맞습니다.
- Y Combinator 투자를 받은 Codebuff 팀이 만들었고, 코딩, 배포, 개인 비서까지 제품군을 넓히는 추세입니다.

### 실용성 평가
- `npm install -g freebuff` 한 줄로 바로 시작할 수 있어 진입 장벽이 낮습니다.
- 사용자 규모와 제품군을 보면 성숙도는 높은 편입니다.
- 주의할 점이 있습니다. 메시지, 에이전트 트레이스, 파일이 서비스 운영과 광고 개인화, 광고 모델 학습에 쓰일 수 있습니다. 민감한 코드를 다루기 전에 Privacy Policy를 확인하세요.
- 벤치마크 성능은 README의 자체 주장이므로, 실제 프로젝트에서 직접 검증해 보는 것이 좋습니다.
- 무료 모델은 서비스 정책에 따라 바뀔 수 있습니다.

---

## 4. [horizon-rust/horizon](https://github.com/horizon-rust/horizon)

> Minecraft 26.3 rewritten in Rust.

- **Stars**: 12,720
- **Language**: Rust
- **Topics**: game-engine, gamedev, linux, minecraft, minecraft-java, reimplementation, rust, voxel, vulkan, wgpu
- **License**: NOASSERTION

### 한줄 요약
Horizon은 Minecraft: Java Edition 26.3을 Rust로 처음부터 다시 구현한 클라이언트·서버로, 기존 월드와 서버를 그대로 쓸 수 있습니다.

### 주요 기능
- **바닐라 호환**: 생존·창작·하드코어 모드와 모든 차원을 지원합니다. 지형, 몹, 주민, 레드스톤도 바닐라와 같고 기존 세이브를 그대로 열 수 있습니다.
- **멀티플레이**: 바닐라 서버, Horizon 서버, LAN에서 플레이할 수 있고 초대 코드로 월드를 공유할 수 있습니다. 서버 직접 호스팅도 가능합니다.
- **자체 모드 시스템**: 줌, 미니맵 같은 모드와 셰이더 팩을 지원하고, 모드 카탈로그와 모드 API를 제공합니다.
- **바닐라 이상의 기능**: 최대 1,024청크 렌더링, HDR, 컨트롤러 지원, 그래픽 프리셋, 동적 조명을 제공합니다.
- **전용 서버**: 고성능, 낮은 메모리 사용량, 거의 즉시 시작하는 서버 소프트웨어입니다.

### 사용 시나리오
- Sodium 등 최적화 모드를 여러 개 얹은 Java 에디션보다 빠른 클라이언트가 필요할 때 쓸 수 있습니다.
- 친구들과 월드를 공유하거나 가벼운 전용 서버를 운영할 때 쓸 수 있습니다.
- Rust로 Minecraft 모드를 만들거나 게임 엔진 구조를 공부할 때도 유용합니다.

### 기술 스택
Rust로 작성했고 그래픽은 Vulkan과 wgpu 기반입니다. 토픽은 game-engine, voxel, reimplementation입니다. Minecraft 파일은 배포하지 않습니다. 사용자가 가진 정품 26.3에서 에셋을 빌드하는 방식입니다. 지원 플랫폼은 Windows(x64/ARM64), macOS 12+, Linux x86-64입니다. 라이선스는 LGPL v3 이상이고, 과거 MIT 코드는 MIT로 유지됩니다. GitHub 라이선스 감지는 NOASSERTION입니다.

### 주목 이유
Star가 **12,720개**에 이르러 큰 관심을 받고 있습니다. Rust 재구현이라는 흐름에 Minecraft의 인지도가 겹쳤고, 성능 수치가 눈에 띕니다. 제작사 벤치마크 기준(Ryzen 7 9800X3D, RTX 5080)으로 모드 적용 Java 대비 **시작 속도 3.5배**, **FPS 38% 향상**을 내세웁니다.

### 실용성 평가
런처가 제공되어 바로 설치할 수 있고, Open Collective 후원과 스폰서가 있어 프로젝트 기반도 탄탄합니다. 다만 다음 점에 주의해야 합니다.
- 정품 Minecraft Java 26.3이 필요합니다.
- 성능 수치는 개발팀이 직접 측정한 것이라 환경에 따라 다를 수 있습니다.
- Mojang/Microsoft 비공식 프로젝트이므로 EULA와 상표 문제가 있을 수 있습니다.
- 기존 Java 모드와는 호환되지 않아 Horizon 전용 모드로 옮겨야 합니다.
- 공식 배포처(playhorizon.dev, Releases) 외의 다운로드는 피해야 합니다.

---

## 5. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

- **Stars**: 1,532
- **Language**: Rust
- **Topics**: ai, ai-agents, automation, claude-code, cli, codex, coding-agents, gemini-cli, grok, llm, overnight, productivity, rust, tokens
- **License**: MIT

### 한줄 요약
sleepytoken은 구독형 AI 코딩 에이전트의 남은 사용량을 밤새 활용합니다. 사용자의 노트와 에이전트 세션에서 아이디어를 뽑아 스펙을 만들고 구현까지 자동으로 진행하는 Rust 기반 CLI입니다(★1,532, MIT).

### 주요 기능
- **Mine/Pick**: Claude, Codex, Gemini 세션, Markdown·Org 노트, TODO 주석, GitHub 이슈, Notion·Linear·Jira에서 아이디어를 수집하고 순위를 매겨 그날 밤 작업을 선정합니다.
- **Grill**: 에이전트가 스스로 질문하고 노트를 근거로 답해 `SPEC.md`를 만듭니다. 근거 없는 답은 `Source: guess`로 표시합니다.
- **병렬 빌드와 인수인계**: 한 에이전트가 한도에 도달하면 `NOTES.md`를 통해 다른 에이전트가 작업을 이어받고, 윈도우가 리셋되면 원래 에이전트가 복귀합니다.
- **아침 리포트**: `REPORT.md`와 `replay` 명령으로 밤사이 진행 내용을 확인합니다.

### 사용 시나리오
퇴근 전 `sleepytoken run --until 07:30`을 실행해 두면, 미뤄 둔 사이드 프로젝트나 리서치, 자기 저장소의 수정 작업이 밤새 진행됩니다. `pin`으로 특정 작업을 다음 날 밤 큐에 넣을 수도 있습니다. 코드뿐 아니라 문서나 게시글 초안도 만들 수 있습니다.

### 기술 스택
Rust로 작성된 네이티브 바이너리(macOS·Linux·Windows)이며 brew, npm, cargo로 설치합니다. 내장 SQLite로 OpenCode DB를 읽고, 설정은 `~/.sleepytoken/config.toml`을 사용합니다. Claude Code, Codex, Gemini CLI, Cursor, Copilot 등 약 15종의 CLI를 헤드리스로 실행하며, 각 작업 폴더는 독립된 git 저장소로 체크포인트 커밋이 남습니다. 절전 방지에는 `caffeinate`, `systemd-inhibit` 등을 사용합니다.

### 주목 이유
구독형 AI 사용량이 리셋 시 소멸한다는 점에 착안했고, 코딩 에이전트가 널리 보급된 흐름과 맞물려 Trendshift 일간 트렌딩에 올랐습니다. 여러 에이전트를 조율하는 오케스트레이션과 "자는 동안 일하는 에이전트"라는 컨셉이 관심을 끌고 있습니다.

### 실용성 평가
설치와 실행이 간단하고 기존 로그인을 그대로 써서 추가 비용이 없습니다(유료 초과 사용을 꺼 둔 경우). 노트 내용은 `[redacted]` 처리 후 일부만 전송되고, `git push`는 차단되며 작업 폴더 밖으로 나가지 않는 안전장치가 있습니다. 다만 `yolo`나 `--force` 같은 자동 승인 모드로 동작하므로 처음에는 `--dry-run`으로 확인하는 편이 좋습니다. 노트 품질에 따라 결과가 크게 달라지고, 밤새 노트북을 켜 두고 전원을 연결해야 합니다. 프로젝트가 아직 초기 단계(v1.x)여서 성숙도는 검증이 필요합니다.

---
