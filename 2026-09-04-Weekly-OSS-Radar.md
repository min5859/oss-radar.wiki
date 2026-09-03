# Weekly OSS Radar - 2026-09-04

> Auto-generated on 2026-09-04 05:02 KST

---

## 1. [max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)

> Worktrunk is a CLI for Git worktree management, designed for parallel AI agent workflows

- **Stars**: 6,826
- **Language**: Rust
- **Topics**: agents, claude-code, codex, developer-tools, git, worktrees
- **License**: NOASSERTION

### 한줄 요약

Worktrunk는 여러 AI 코딩 에이전트가 서로 충돌하지 않도록 Git worktree의 생성·전환·병합·정리를 간소화한 Rust 기반 CLI입니다.

### 주요 기능

- `wt switch`, `wt list`, `wt merge`, `wt remove`로 worktree 전체 수명주기를 관리합니다.
- Claude Code·Codex를 각 worktree에서 실행해 5~10개 이상의 작업을 병렬화할 수 있습니다.
- 생성·병합 전후 hook으로 의존성 설치, 개발 서버 실행 등 로컬 절차를 자동화합니다.
- diff 기반 LLM 커밋 메시지, squash·rebase·fast-forward 병합, 자동 정리를 지원합니다.
- 대화형 선택기, PR checkout, CI 상태·브랜치 요약, 빌드 캐시 복사와 worktree별 포트 할당을 제공합니다.

### 사용 시나리오

여러 기능 개발과 버그 수정을 Claude Code나 Codex에 동시에 맡길 때 작업별 독립 디렉터리를 빠르게 만들 수 있습니다. 개발자는 `wt switch -c -x claude feature-a`처럼 브랜치 생성과 에이전트 실행을 한 번에 처리하고, 완료 후 `wt merge main`으로 커밋 생성부터 병합·정리까지 이어갈 수 있습니다. 다수 PR을 검토하거나 각 브랜치에 별도 개발 서버가 필요한 환경에도 적합합니다.

### 기술 스택

핵심 구현 언어는 Rust이며 Homebrew, Cargo, Winget, Arch Linux, Conda/Pixi로 배포됩니다. Git worktree를 기반으로 경로 템플릿, shell integration, hook·alias 확장 구조를 제공하고 GitHub CLI와 GitLab CLI 흐름도 연계합니다. CI와 Codecov가 공개되어 있으나 구체적인 의존성 및 현재 버전은 제공된 정보만으로 확인하기 어렵습니다.

### 주목 이유

출시 첫해에 6,826 Stars를 확보했으며, README는 이를 가장 인기 있는 Git worktree 관리자라고 소개합니다. 장시간 자율 실행이 가능한 AI 에이전트를 병렬 운용하려는 수요가 늘면서, Git 기본 명령의 번거로운 worktree UX를 직접 해결한다는 점이 성장 동력입니다. `agents`, `claude-code`, `codex` 토픽도 최근 agentic coding 흐름과 정확히 맞닿아 있습니다.

### 실용성 평가

설치 경로와 문서, 핵심·고급 워크플로가 잘 갖춰져 있어 즉시 도입하기 좋습니다. 특히 반복적인 worktree 관리 비용을 크게 줄일 수 있습니다. 다만 자동 병합·정리 명령은 브랜치 정책과 hook을 먼저 시험 저장소에서 검증해야 하며, 저장소 메타데이터의 라이선스는 `NOASSERTION`인 반면 README에는 `MIT OR Apache-2.0`으로 표시되어 배포·재사용 전 실제 라이선스 파일 확인이 필요합니다.

---

## 2. [averygan/reclip](https://github.com/averygan/reclip)

> Download videos from almost any website. Lightweight, self-hosted media downloader with a clean web UI.

- **Stars**: 8,305
- **Language**: HTML
- **License**: MIT

### 한줄 요약
ReClip은 YouTube, TikTok, Instagram 등 1,000개 이상의 사이트에서 영상과 음원을 내려받을 수 있는 경량 셀프호스팅 웹 도구입니다.

### 주요 기능
- yt-dlp가 지원하는 1,000개 이상의 사이트에서 미디어 다운로드
- 영상은 MP4, 음원은 MP3 형식으로 저장
- 화질과 해상도 선택 및 미리보기 이미지 제공
- 여러 URL을 한 번에 처리하는 일괄 다운로드와 자동 중복 제거
- 프레임워크나 빌드 과정 없이 동작하는 반응형 웹 UI

### 사용 시나리오
개인 소장이나 오프라인 감상이 허용된 영상·음원을 내려받을 때 적합합니다. 여러 링크를 한꺼번에 입력하고 각각의 정보를 확인한 뒤 원하는 화질로 개별 저장하거나 전체 다운로드할 수 있습니다. 로컬 PC뿐 아니라 개인 서버나 NAS에 Docker로 배포해 가족 또는 소규모 팀이 사용하는 전용 다운로드 화면으로도 구성할 수 있습니다.

### 기술 스택
백엔드는 Python 3.8+와 Flask로 구현됐으며 핵심 코드가 단일 Python 파일 약 150줄로 구성됩니다. 프런트엔드는 Vanilla HTML/CSS/JavaScript 단일 파일이고 별도 빌드 단계가 없습니다. 실제 다운로드와 형식 변환은 yt-dlp와 ffmpeg가 담당합니다. Python 의존성은 Flask와 yt-dlp 두 개뿐이며, 기본 포트는 8899입니다. 라이선스는 MIT입니다.

### 주목 이유
8,305 Stars를 확보한 배경에는 복잡한 설치형 프로그램이나 광고가 많은 웹 서비스 대신, 직접 통제할 수 있는 간결한 셀프호스팅 대안을 제공한다는 점이 있습니다. 특히 1,000개 이상 사이트 지원, 일괄 처리, MP3 추출을 하나의 깔끔한 UI에 담으면서도 백엔드를 약 150줄로 유지한 점이 최근의 경량·개인정보 중심 도구 흐름과 잘 맞습니다.

### 실용성 평가
macOS에서는 Homebrew, Linux에서는 ffmpeg와 pip, 또는 Docker만으로 바로 실행할 수 있어 도입 난도가 낮습니다. 구조가 단순하고 MIT 라이선스라 수정과 자체 배포도 쉽습니다. 다만 다운로드 가능 여부는 각 사이트 변경에 영향을 받으므로 yt-dlp를 꾸준히 갱신해야 합니다. 또한 개인 용도를 전제로 하며, 저작권과 플랫폼 이용약관을 확인해야 하고 외부 공개 시에는 인증·접근 제어를 별도로 마련하는 편이 안전합니다.

---

## 3. [kucherenko/jscpd](https://github.com/kucherenko/jscpd)

> Copy/paste detector for source code. 220+ languages, Rust engine, SARIF/HTML/badge reporters, GitHub Action, MCP server for AI agents.

- **Stars**: 6,139
- **Language**: Rust
- **Topics**: ai, cli, clones-detection, code-duplication, code-quality, coding-agents, copy-paste, copy-paste-detection, cpd, developer-tools, dry, duplicates, github-action, linter, mcp, rust, sarif, skills, static-analysis, typescript
- **License**: MIT

### 한줄 요약

jscpd는 Rabin-Karp 알고리즘 기반으로 224개 소스 형식에서 복제 코드를 탐지하고, CI와 AI 에이전트 워크플로까지 지원하는 Rust 정적 분석 도구입니다.

### 주요 기능

- JavaScript·TypeScript를 비롯한 224개 형식과 Vue SFC, Svelte, Astro 등의 교차 형식 복제를 탐지합니다.
- SARIF, HTML, JSON, Code Climate, OpenMetrics, AI 등 15종의 리포터를 제공합니다.
- baseline을 기준으로 새로 발생한 복제만 검사해 기존 기술 부채를 유지하면서 회귀를 차단할 수 있습니다.
- GitHub Action, Docker, Homebrew, Nix, npm, Cargo를 통한 설치와 8개 플랫폼용 사전 빌드 바이너리를 지원합니다.
- 내장 MCP 서버와 토큰 사용량을 약 79% 줄인 AI 리포터로 코딩 에이전트와 연동됩니다.

### 사용 시나리오

대규모 또는 monorepo 코드베이스에서 반복 구현을 찾아 리팩터링 후보를 선별하거나, Pull Request마다 중복률 임계값을 검사하는 품질 게이트로 활용할 수 있습니다. GitHub Code Scanning에는 SARIF 결과를 올리고, GitLab에는 Code Climate 리포트를 전달할 수 있습니다. AI 에이전트는 MCP를 통해 코드 조각이 기존 코드와 중복되는지 즉시 확인할 수 있습니다.

### 기술 스택

v5는 Rust 기반 자체 실행 바이너리이며, 탐지 핵심은 Rabin-Karp rolling hash입니다. `cpd-core`, `cpd-tokenizer`, `cpd-finder`, `cpd-reporter`로 책임을 분리한 crate 구조를 사용하고 병렬 처리는 기본적으로 모든 CPU 코어를 활용합니다. v4 TypeScript 엔진은 별도 브랜치에서 유지됩니다.

### 주목 이유

GitHub Star 6,139개, npm 월간 다운로드 1,000만 회 이상, 약 5,000개 의존 저장소를 확보한 검증된 도구입니다. 특히 v5의 Rust 전환과 MCP·Agent Skills 추가는 빠른 정적 분석을 AI 개발 흐름에 결합하려는 최근 수요와 맞닿아 있습니다. 벤치마크에서는 547개 파일 자료군 중 347개 파일을 84ms에 처리했습니다.

### 실용성 평가

MIT 라이선스이며 설치 선택지가 다양해 즉시 도입하기 좋습니다. Super Linter, MegaLinter, Codacy 등 실제 활용 사례도 풍부해 성숙도가 높습니다. 다만 언어별 토큰화와 기본 임계값에 따라 탐지 결과가 달라질 수 있으므로, 도입 전 제외 경로와 baseline을 조정하고 탐지 수보다 실제 복제 라인과 오탐 여부를 함께 검토하는 것이 좋습니다.

---

## 4. [linearmouse/linearmouse](https://github.com/linearmouse/linearmouse)

> The mouse and trackpad utility for Mac.

- **Stars**: 6,780
- **Language**: Swift
- **Topics**: acceleration, cursor, mac, macos, mouse, productivity, scrolling, sensitivity, utility
- **License**: MIT

### 한줄 요약
LinearMouse는 macOS에서 마우스와 트랙패드의 포인터 움직임, 가속도, 감도, 스크롤 동작을 사용자 취향에 맞게 조정하는 오픈소스 입력 장치 유틸리티입니다.

### 주요 기능
- macOS 기본 설정만으로 세밀하게 다루기 어려운 포인터 속도와 감도를 조절합니다.
- 마우스 가속도를 제어해 보다 선형적이고 예측 가능한 커서 움직임을 제공합니다.
- 스크롤 동작을 조정해 외장 마우스와 트랙패드 사용 경험을 개선합니다.
- Crowdin 기반 다국어 번역과 GitHub 기여 절차를 지원합니다.
- 공식 배포 페이지와 GitHub Releases를 통해 DMG 설치 파일을 제공합니다.

### 사용 시나리오
Windows나 Linux에서 사용하던 마우스를 Mac에 연결했을 때 포인터 가속과 스크롤 감각이 낯선 경우 유용합니다. 정밀한 커서 제어가 필요한 디자이너·개발자, 외장 마우스와 트랙패드를 함께 사용하는 사용자, macOS 기본 설정의 제한을 보완하려는 생산성 중심 사용자에게 적합합니다.

### 기술 스택
주요 언어는 **Swift**이며 macOS용 네이티브 애플리케이션으로 구성됩니다. 포인터 감도 변경 방식은 **Mac Mouse Fix**에서 영감을 받았습니다. 배포는 GitHub Releases의 `LinearMouse.dmg`를 통해 이뤄지고, 번역은 Crowdin과 로컬라이즈 문자열 파일을 활용합니다. 소스는 **MIT License**로 공개되어 수정과 재배포가 비교적 자유롭습니다.

### 주목 이유
현재 **GitHub Stars 6,780개**를 확보해 macOS 입력 장치 유틸리티 가운데 상당한 관심을 받은 프로젝트입니다. Apple의 트랙패드 중심 설정과 일반 마우스 사용 경험 사이의 간극을 해결하며, `acceleration`, `scrolling`, `sensitivity`, `productivity` 같은 수요가 꾸준한 영역을 다룬다는 점이 강점입니다. 지속적인 번역 참여와 커뮤니티 기여 구조도 확산에 유리합니다.

### 실용성 평가
공식 사이트와 DMG 배포 경로가 마련되어 있어 일반 사용자도 즉시 설치해 볼 수 있는 실용적인 프로젝트입니다. 다만 시스템 입력 동작을 변경하는 도구이므로 macOS 버전별 호환성, 접근성 권한 요구 여부, 다른 마우스 유틸리티와의 충돌 가능성을 확인해야 합니다. README에 구체적인 최신 버전과 지원 macOS 범위가 명시되지 않았으므로 설치 전 Releases와 공식 문서를 확인하는 것이 안전합니다.

---

## 5. [Dicklesworthstone/destructive_command_guard](https://github.com/Dicklesworthstone/destructive_command_guard)

> The Destructive Command Guard (dcg) is for blocking dangerous git and shell commands from being executed by agents.

- **Stars**: 5,898
- **Language**: Rust
- **Topics**: ai-agents, cli, developer-tools, git, rust, safety
- **License**: NOASSERTION

### 한줄 요약
dcg(Destructive Command Guard)는 AI 코딩 에이전트가 실행하려는 파괴적 Git·셸·인프라 명령을 사전에 차단하는 Rust 기반 보안 훅입니다.

### 주요 기능
- `git reset --hard`, `rm -rf`, `DROP TABLE` 등 복구하기 어려운 명령을 실행 전에 차단합니다.
- 데이터베이스, Kubernetes, Docker, AWS·GCP·Azure, Terraform 등을 포괄하는 50개 이상의 보안 팩을 제공합니다.
- heredoc과 `python -c` 같은 인라인 스크립트까지 3단계 파이프라인으로 분석하며, 빠른 경로는 100μs 미만, 전체 처리는 밀리초 이하 지연을 지향합니다.
- 문맥을 구분해 명령 실행은 막되 `grep "rm -rf"` 같은 문자열 검색은 허용합니다.
- `dcg explain`, 일회성 허용 코드, 영구 allowlist, CI 스캔 모드를 지원합니다.

### 사용 시나리오
Claude Code, Codex CLI 0.125.0+, Gemini CLI, Copilot CLI, Cursor 등 자율적으로 터미널을 사용하는 에이전트에 연결해 실수로 작업 파일·Git 이력·운영 데이터·클라우드 자원을 삭제하는 사고를 예방할 수 있습니다. 조직 전용 YAML 보안 팩을 작성해 내부 배포 도구와 운영 정책에도 적용할 수 있습니다.

### 기술 스택
핵심 구현 언어는 Rust이며, SIMD 기반 필터링, 지연 컴파일 정규식, `RegexSet`, 스크립트 추출 및 AST 분석을 결합합니다. Linux, macOS, WSL과 네이티브 Windows를 지원하고 TOML 설정과 JSON 훅 프로토콜을 사용합니다.

### 주목 이유
현재 5,898 Stars를 확보했으며, AI 에이전트의 권한과 자율 실행 범위가 확대되면서 “실행 전 안전장치” 수요에 직접 대응합니다. 여러 주요 에이전트를 하나의 도구로 보호하고 성능과 오탐 제어를 함께 고려한 점이 경쟁력입니다.

### 실용성 평가
간편 설치와 기본 보호 기능 덕분에 즉시 도입하기 좋습니다. 다만 기본값은 `core.filesystem`, `core.git`, `system.disk` 중심이고 대부분의 보안 팩은 직접 활성화해야 합니다. `DCG_BYPASS=1`은 보호를 완전히 해제하므로 신중히 사용해야 하며, 라이선스도 표준 SPDX가 아닌 custom·NOASSERTION 상태이므로 기업 도입 전 조건 검토가 필요합니다.

---
