# Weekly OSS Radar - 2026-07-05

> Auto-generated on 2026-07-05 05:02 KST

---

## 1. [immich-app/immich](https://github.com/immich-app/immich)

> High performance self-hosted photo and video management solution.

- **Stars**: 105,549
- **Language**: TypeScript
- **Topics**: backup-tool, flutter, google-photos, google-photos-alternative, javascript, mobile-app, nestjs, nodejs, photo-gallery, photos, photos-management, self-hosted, svelte, sveltekit, typescript, videos
- **License**: AGPL-3.0

### 한줄 요약
Immich는 Google Photos 대안을 지향하는 고성능 self-hosted 사진·동영상 관리 솔루션입니다.

### 주요 기능
- 모바일·웹에서 사진과 동영상 업로드, 보기, 다운로드 지원
- 모바일 앱 기반 자동 백업, 백그라운드 백업, 선택 앨범 백업 제공
- 중복 asset 방지, RAW 포맷, LivePhoto/MotionPhoto, 360도 이미지 표시 지원
- EXIF·지도 메타데이터, 객체·얼굴·CLIP 기반 검색 제공
- multi-user, shared albums, public sharing, partner sharing, OAuth, API Keys 지원

### 사용 시나리오
개인이나 가족이 iCloud Photos, Google Photos 같은 상용 클라우드 대신 NAS, 홈서버, VPS에 사진 보관소를 직접 운영할 때 적합합니다. 스마트폰 사진을 자동 백업하고, 웹에서 앨범을 정리하며, 얼굴 인식·지도·메타데이터 검색으로 대규모 미디어 라이브러리를 탐색할 수 있습니다. 여러 사용자를 초대해 가족 앨범이나 공유 앨범을 운영하는 용도에도 잘 맞습니다.

### 기술 스택
주 언어는 TypeScript이며, 토픽 기준으로 Svelte/SvelteKit 웹 프론트엔드, NestJS·Node.js 백엔드, Flutter 모바일 앱 구조를 사용합니다. 사진·동영상 asset 관리, 메타데이터 처리, 얼굴 인식과 CLIP 검색 같은 ML 기반 기능을 포함한 풀스택 아키텍처입니다. 라이선스는 AGPL-3.0입니다.

### 주목 이유
Stars 105,549개 규모의 대형 오픈소스 프로젝트로, self-hosted와 privacy-first 흐름 속에서 Google Photos alternative 대표 주자로 자리 잡았습니다. README가 한국어를 포함한 다국어 문서를 제공하고, demo 서버와 공식 문서, roadmap을 갖춘 점도 커뮤니티 성숙도를 보여줍니다.

### 실용성 평가
즉시 도입 가능한 수준의 기능 폭을 갖췄지만, README의 경고처럼 소중한 사진·동영상은 반드시 3-2-1 backup 전략을 병행해야 합니다. self-hosted 특성상 서버 운영, 저장소 용량, 백업, 업데이트 관리 부담이 있으며, AGPL-3.0 라이선스 조건도 서비스화 전에 확인해야 합니다.

---

## 2. [WEIFENG2333/VideoCaptioner](https://github.com/WEIFENG2333/VideoCaptioner)

> 🎬 卡卡字幕助手 | VideoCaptioner - 基于 LLM 的智能字幕助手 - 视频字幕生成、断句、校正、字幕翻译全流程处理！- A powered tool for easy and efficient video subtitling.

- **Stars**: 15,214
- **Language**: Python
- **Topics**: ai, subtitle, translate, video-subtile
- **License**: GPL-3.0

### 한줄 요약
VideoCaptioner는 음성 인식부터 자막 최적화, 번역, 영상 합성까지 한 번에 처리하는 Python 기반 LLM 자막 제작 도구입니다.

### 주요 기능
- `faster-whisper`, `whisper-api`, `bijian`, `jianying`, `whisper-cpp` 기반 음성-자막 변환
- LLM을 활용한 자막 단락 분리, 문장 보정, 의미 기반 최적화
- `bing`, `google`, `llm` 번역을 통한 다국어 자막 생성
- SRT 자막을 영상에 소프트/하드 방식으로 합성
- YouTube, B站 등 온라인 영상 다운로드 및 전체 파이프라인 자동 처리

### 사용 시나리오
영상 제작자, 강의 운영자, 번역가, 유튜버가 긴 영상에서 자막을 자동 생성하고 자연스럽게 다듬은 뒤 외국어 자막까지 만들 때 유용합니다. 예를 들어 `videocaptioner process video.mp4 --target-language ja`처럼 한 명령으로 전사, 최적화, 번역, 합성 과정을 이어서 실행할 수 있습니다. 무료 ASR과 무료 번역 기능은 API Key 없이 바로 사용할 수 있어 개인 사용자도 진입 장벽이 낮습니다.

### 기술 스택
주요 언어는 Python이며, CLI와 GUI 데스크톱 앱을 함께 제공합니다. 설치는 `pip install videocaptioner`로 가능하고, 개발 환경은 `uv sync`, `uv run videocaptioner`, `pyright`, `pytest` 흐름을 사용합니다. LLM 연동은 OpenAI 호환 API를 기준으로 하며 `gpt-4o-mini`, Claude, Gemini, DeepSeek, SiliconCloud 같은 서비스와 연결할 수 있습니다. 구성 우선순위는 `명령행 인자 > VIDEOCAPTIONER_* 환경변수 > 설정 파일 > 기본값`입니다.

### 주목 이유
현재 GitHub Stars가 15,214개에 달하고, `ai`, `subtitle`, `translate`, `video-subtile` 토픽을 가진 실용형 AI 영상 도구입니다. 최근 영상 현지화, 숏폼 재가공, 자동 번역 수요가 커지는 흐름에서 “음성 인식 → 자막 단락화 → LLM 보정 → 번역 → 영상 합성”을 하나의 워크플로로 묶은 점이 강점입니다. Claude Code Skill까지 제공해 AI 코딩 환경에서 바로 영상 처리를 호출할 수 있는 점도 눈에 띕니다.

### 실용성 평가
설치 즉시 CLI와 GUI를 모두 사용할 수 있고, 무료 기능은 별도 설정이 필요 없어 실용성이 높습니다. 다만 LLM 기반 자막 최적화와 고품질 번역은 API Key 및 비용이 필요할 수 있습니다. 라이선스는 GPL-3.0이므로 상용 제품에 통합할 때는 배포 조건을 반드시 검토해야 합니다. 전체적으로 개인 제작자부터 자동화 파이프라인을 원하는 개발자까지 바로 시험해볼 만한 성숙한 도구입니다.

---

## 3. [gruntwork-io/terragrunt](https://github.com/gruntwork-io/terragrunt)

> Terragrunt is a flexible orchestration tool that allows Infrastructure as Code written in OpenTofu/Terraform to scale.

- **Stars**: 9,690
- **Language**: Go
- **Topics**: aws, cli, developer-tools, devops, opentofu, terraform
- **License**: MIT

### 한줄 요약
Terragrunt는 OpenTofu/Terraform 기반 Infrastructure as Code를 대규모 환경에서 더 쉽게 오케스트레이션하고 운영하도록 돕는 Go 기반 CLI 도구입니다.

### 주요 기능
- OpenTofu/Terraform 코드 실행을 여러 모듈·환경 단위로 구조화하고 조율
- 대규모 IaC 운영을 위한 Terragrunt Scale 문서와 워크플로 제공
- 중복 설정을 줄이고 공통 인프라 패턴을 재사용하기 쉽게 지원
- OpenTofu `>=1.6.0`, Terraform `>=0.12.0` 호환
- 문서, Discord 커뮤니티, Gruntwork 상용 지원 채널 제공

### 사용 시나리오
여러 AWS 계정, 리전, 환경(dev/stage/prod)에 Terraform 또는 OpenTofu 코드를 나눠 운영하는 팀에 적합합니다. 예를 들어 플랫폼 팀이 VPC, EKS, IAM, 데이터베이스 같은 공통 인프라 모듈을 관리하고, 서비스 팀이 이를 환경별로 반복 배포해야 할 때 Terragrunt로 실행 순서와 설정 재사용을 체계화할 수 있습니다.

### 기술 스택
주요 언어는 Go이며, CLI 중심의 DevOps 도구입니다. 토픽은 `aws`, `cli`, `developer-tools`, `devops`, `opentofu`, `terraform`이고 라이선스는 MIT입니다. Terraform 생태계뿐 아니라 OpenTofu를 공식적으로 지원한다는 점이 현재 IaC 시장 흐름과 잘 맞습니다.

### 주목 이유
이 레포지토리는 GitHub Stars 9,690개를 보유한 성숙한 프로젝트이며, README에서 **Terragrunt v1.0 출시**를 강조하고 있습니다. Terraform 라이선스 변화 이후 OpenTofu 채택이 늘어나는 상황에서, 양쪽을 모두 지원하는 오케스트레이션 도구라는 점이 다시 주목받을 만합니다.

### 실용성 평가
즉시 실무 적용 가능한 수준의 프로젝트입니다. 공식 문서, Getting Started, Scale 가이드, 커뮤니티와 상용 지원까지 갖춰져 있어 조직 도입 장벽이 낮습니다. 다만 기존 Terraform 구조가 단순한 소규모 프로젝트라면 Terragrunt 도입이 오히려 운영 복잡도를 늘릴 수 있으므로, 다중 환경·다중 모듈 관리 필요성이 명확할 때 사용하는 것이 적절합니다.

---

## 4. [superset-sh/superset](https://github.com/superset-sh/superset)

> Code Editor for the AI Agents Era - Run an army of Claude Code, Codex, etc. on your machine

- **Stars**: 12,257
- **Language**: TypeScript
- **Topics**: agentic-ai, ai-agents, claude-code, cli, codex, coding-agents, cursor-agent, desktop-app, developer-tools, electron, git-worktree, llm, mcp, opencode, orchestration, parallel-agents, terminal, tui, vibe-coding, worktrees
- **License**: NOASSERTION

### 한줄 요약
Superset은 Claude Code, OpenAI Codex CLI, Cursor Agent 같은 CLI 기반 코딩 에이전트를 여러 git worktree에서 병렬 실행·관리하는 macOS용 AI 코드 에디터입니다.

### 주요 기능
- 10개 이상의 coding agent를 동시에 실행하는 Parallel Execution
- 작업마다 별도 branch와 working directory를 만드는 Worktree Isolation
- 에이전트 상태 모니터링, 알림, 변경사항 리뷰 흐름 제공
- 내장 terminal, diff viewer, editor로 빠른 검토와 수정 지원
- Workspace Presets로 환경 설정, 의존성 설치, setup/teardown 자동화
- Claude Code, Codex CLI, Cursor Agent, Gemini CLI, OpenCode 등 다양한 CLI agent 지원

### 사용 시나리오
여러 기능 개발, 버그 수정, 리팩터링, 문서 작업을 동시에 AI agent에게 맡기고 싶은 개발팀이나 개인에게 적합합니다. 예를 들어 한 worktree에서는 Codex가 테스트를 보강하고, 다른 worktree에서는 Claude Code가 UI 변경을 구현하며, 또 다른 작업에서는 Cursor Agent가 리팩터링을 수행하도록 병렬 운영할 수 있습니다. 각 작업이 격리되어 있어 충돌을 줄이고, 준비된 변경만 diff viewer로 검토해 IDE나 terminal로 넘길 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며, 데스크톱 앱은 Electron 기반입니다. UI는 React와 Tailwind CSS를 사용하고, 개발·빌드에는 Bun v1.0+, Turborepo, Vite, Biome이 쓰입니다. 데이터 계층에는 Drizzle ORM, Neon, tRPC가 언급됩니다. 로컬 개발은 Docker 기반 Postgres + Electric stack을 `setup.local.sh`로 띄우며, Git 2.20+, GitHub CLI `gh`, Caddy가 필요합니다.

### 주목 이유
AI coding agent가 Claude Code, Codex CLI, Cursor Agent처럼 CLI 중심으로 확산되면서 “에이전트를 하나씩 쓰는” 단계에서 “여러 에이전트를 동시에 지휘하는” 워크플로가 중요해지고 있습니다. Superset은 이 흐름에 맞춰 parallel agents, git worktree, orchestration을 전면에 내세우며, GitHub Stars 12,257개를 기록할 만큼 개발자 관심을 받고 있습니다.

### 실용성 평가
macOS 사용자는 바로 다운로드해 실험할 수 있지만 Windows/Linux 빌드는 아직 제공되지 않습니다. 라이선스는 README 기준 Elastic License 2.0이며, 메타데이터상 라이선스는 NOASSERTION으로 표시되어 도입 전 확인이 필요합니다. CLI agent와 git worktree를 이미 활용하는 고급 개발자에게 실용성이 높고, 팀 표준 워크플로에 넣기 전에는 agent별 인증, 비용, 변경 검토 프로세스를 정리해야 합니다.

---

## 5. [streetwriters/notesnook](https://github.com/streetwriters/notesnook)

> A fully open source & end-to-end encrypted note taking alternative to Evernote.

- **Stars**: 14,219
- **Language**: TypeScript
- **Topics**: asp-net-core, dotnet-core, electron, foss, hacktoberfest, note-managment, note-taking, note-taking-app, notebook, notes, notes-app, open-source, opensource, privacy, productivity, react, react-native, reactjs, self-hosted
- **License**: GPL-3.0

### 한줄 요약
Notesnook은 Evernote의 대안으로 설계된 GPL-3.0 라이선스의 완전 오픈소스, end-to-end encrypted 노트 앱입니다.

### 주요 기능
- `XChaCha20-Poly1305`와 `Argon2` 기반 온디바이스 암호화
- Web, Desktop, Android/iOS를 모두 지원하는 크로스플랫폼 클라이언트
- Web clipper, editor, theme, logger, crypto 등 기능별 패키지를 갖춘 monorepo 구조
- `libsodium` 기반 암호화 래퍼와 브라우저/Node.js 양쪽 지원
- Evernote 등 다른 노트 앱에서 데이터 가져오기를 지원하는 Importer 제공

### 사용 시나리오
Notesnook은 개인 메모, 업무 기록, 연구 노트, 민감한 아이디어 정리처럼 노트 내용의 프라이버시가 중요한 상황에 적합합니다. 특히 클라우드 동기화 편의성은 필요하지만 서비스 운영자가 내용을 볼 수 없는 zero knowledge 방식의 노트 앱을 원하는 사용자에게 맞습니다. Web, Electron desktop, React Native mobile 클라이언트를 모두 제공하므로 여러 기기에서 동일한 경험을 유지하기 쉽습니다.

### 기술 스택
주 언어는 TypeScript이며, 기존 JavaScript 코드가 점진적으로 TypeScript로 이전되는 하이브리드 상태입니다. 프론트엔드는 React 기반이고, 모바일은 React Native, 데스크톱은 Electron을 사용합니다. 패키지 관리는 NPM을 사용하며 Yarn이나 PNPM은 사용하지 않습니다. 구조적으로 `apps/web`, `apps/desktop`, `apps/mobile`과 `packages/core`, `packages/crypto`, `packages/editor`, `packages/sodium` 등이 분리된 monorepo입니다.

### 주목 이유
Notesnook은 GitHub Stars 14,219개를 보유한 성숙한 privacy/productivity 계열 프로젝트입니다. 최근 생산성 앱 시장에서는 Notion, Evernote, Obsidian류 도구가 널리 쓰이지만, 데이터 소유권과 암호화 투명성에 대한 요구도 함께 커지고 있습니다. Notesnook은 “privacy가 convenience를 희생하지 않아도 된다”는 방향을 내세우며 전체 클라이언트 코드를 공개해 신뢰성을 높인 점이 돋보입니다.

### 실용성 평가
실사용 관점에서 즉시 검토할 만한 프로젝트입니다. Web, desktop, mobile, web clipper까지 갖추고 있어 단순 실험용 앱보다는 완성형 서비스에 가깝습니다. 다만 self-hosted 토픽이 붙어 있더라도 README 기준으로 이 저장소는 주로 클라이언트 코드 중심이며, 서버 운영 방식이나 전체 배포 구성은 별도 문서를 확인해야 합니다. GPL-3.0 라이선스이므로 상업적 재사용이나 제품 통합 시 라이선스 의무도 주의해야 합니다.

---
