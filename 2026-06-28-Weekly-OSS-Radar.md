# Weekly OSS Radar - 2026-06-28

> Auto-generated on 2026-06-28 05:02 KST

---

## 1. [anomalyco/opencode](https://github.com/anomalyco/opencode)

> The open source coding agent.

- **Stars**: 179,636
- **Language**: TypeScript
- **License**: MIT

### 한줄 요약
OpenCode는 터미널과 데스크톱에서 사용할 수 있는 오픈소스 AI coding agent로, 개발 작업을 AI 에이전트에게 맡기거나 코드베이스를 분석하도록 돕는 도구입니다.

### 주요 기능
- `build` agent: 기본 개발 에이전트로 파일 수정과 명령 실행을 포함한 전체 개발 작업 수행
- `plan` agent: 읽기 전용 분석 모드로, 낯선 코드베이스 탐색과 변경 계획 수립에 적합
- `general` subagent: 복잡한 검색이나 다단계 작업을 내부적으로 처리하며 `@general`로 호출 가능
- 터미널 UI와 Desktop App(BETA)을 모두 제공
- npm, Homebrew, Scoop, Chocolatey, Pacman, Nix, mise 등 다양한 설치 경로 지원

### 사용 시나리오
OpenCode는 기존 프로젝트에 기능을 추가하거나 버그를 수정할 때, 먼저 `plan` agent로 코드 구조를 파악하고 이후 `build` agent로 실제 변경을 수행하는 흐름에 적합합니다. 터미널 중심으로 일하는 개발자는 CLI에서 바로 사용할 수 있고, 비개발자나 GUI를 선호하는 사용자는 macOS, Windows, Linux용 Desktop App을 통해 접근할 수 있습니다. 대규모 코드베이스에서 관련 파일을 찾거나 여러 단계의 조사 작업이 필요한 경우 `general` subagent를 활용할 수 있습니다.

### 기술 스택
주 언어는 TypeScript이며, 패키지는 `opencode-ai`라는 npm 패키지로 배포됩니다. 설치는 `curl -fsSL https://opencode.ai/install | bash`, `npm i -g opencode-ai@latest`, `brew install anomalyco/tap/opencode` 등으로 가능하며, Desktop App은 macOS Apple Silicon/Intel, Windows x64, Linux `.deb`, `.rpm`, `.AppImage`를 지원합니다. 라이선스는 MIT입니다.

### 주목 이유
AI coding agent 시장이 Claude Code, Cursor, Codex 등으로 빠르게 확장되는 가운데, OpenCode는 “open source AI coding agent”를 전면에 내세운 대안입니다. GitHub Stars가 179,636개로 매우 높고, 다국어 README와 Discord 커뮤니티, npm 버전 배지, 릴리스 기반 데스크톱 배포까지 갖춰 커뮤니티 확산 속도가 빠른 프로젝트로 보입니다.

### 실용성 평가
즉시 설치해 실험하기 쉬운 편이며, CLI와 Desktop App을 모두 제공한다는 점에서 접근성이 좋습니다. 다만 Desktop App은 BETA로 명시되어 있어 안정성이 중요한 업무 환경에서는 CLI 중심으로 검증하는 것이 안전합니다. 또한 0.1.x 이전 버전은 제거 후 설치하라는 안내가 있어, 기존 사용자는 업그레이드 시 버전 충돌에 주의해야 합니다.

---

## 2. [wandb/openui](https://github.com/wandb/openui)

> OpenUI let's you describe UI using your imagination, then see it rendered live.

- **Stars**: 22,431
- **Language**: TypeScript
- **Topics**: ai, generative-ai, html-css-javascript, tailwindcss
- **License**: Apache-2.0

### 한줄 요약
OpenUI는 자연어로 원하는 UI를 설명하면 LLM이 HTML 기반 화면을 실시간으로 생성하고, 이를 React·Svelte·Web Components 등으로 변환할 수 있게 해주는 오픈소스 UI 생성 도구입니다.

### 주요 기능
- 자연어 프롬프트로 UI 컴포넌트 생성 및 실시간 렌더링
- 생성된 HTML을 React, Svelte, Web Components 등으로 변환
- OpenAI, Groq, Gemini, Anthropic Claude, Cohere, Mistral 등 다양한 LLM 연동
- LiteLLM을 통한 커스텀 모델 및 OpenAI Compatible endpoint 지원
- Docker, Docker Compose, Codespaces, Gitpod 기반 실행 환경 제공

### 사용 시나리오
OpenUI는 제품 디자이너나 프론트엔드 개발자가 초기 UI 아이디어를 빠르게 시각화할 때 유용합니다. 예를 들어 “SaaS 대시보드용 설정 페이지”, “모바일 온보딩 화면”, “TailwindCSS 기반 가격표 컴포넌트”처럼 설명하면 즉시 결과를 확인하고 수정 요청을 반복할 수 있습니다. 내부 툴, 프로토타입, 디자인 시스템 실험, LLM 기반 UI 워크플로우 검증에 특히 적합합니다.

### 기술 스택
주 언어는 TypeScript이며, 토픽은 ai, generative-ai, html-css-javascript, tailwindcss입니다. 프론트엔드와 백엔드가 분리된 구조이고, 백엔드는 Python으로 실행됩니다. 로컬 실행은 `uv sync --frozen --extra litellm` 후 `python -m openui`로 가능하며, 기본 포트는 `7878`입니다. Docker 이미지는 `ghcr.io/wandb/openui`를 사용합니다. 라이선스는 Apache-2.0입니다.

### 주목 이유
GitHub Stars가 22,431개에 달하는 점에서 이미 높은 관심을 받은 프로젝트입니다. v0처럼 프롬프트 기반 UI 생성을 제공하지만, 오픈소스로 공개되어 자체 모델, 로컬 Ollama, LiteLLM 프록시, 사내 환경에 맞춘 확장이 가능하다는 점이 차별점입니다. 생성형 AI가 코드 작성뿐 아니라 UI 설계와 프로토타이핑 영역으로 확장되는 흐름과 잘 맞습니다.

### 실용성 평가
즉시 사용 가능성은 높은 편입니다. Docker 실행 명령만으로 `http://localhost:7878`에서 테스트할 수 있고, OpenAI나 Anthropic API key가 있으면 바로 활용할 수 있습니다. 다만 README에서도 “v0와 비슷하지만 덜 polished”하다고 밝히고 있어, 상용 디자인 품질이나 안정적인 코드 생성을 기대하기보다는 빠른 실험·초안 제작 도구로 보는 것이 적절합니다. 로컬 모델 사용 시 성능 저하와 이미지 지원 모델 제약에도 주의해야 합니다.

---

## 3. [Bash-it/bash-it](https://github.com/Bash-it/bash-it)

> A community Bash framework.

- **Stars**: 15,108
- **Language**: Shell
- **Topics**: bash, bash-alias, bash-completion, bash-configuration, bash-hacks, bash-prompt, productivity, shell, terminal, themes
- **License**: MIT

### 한줄 요약
Bash-it은 Bash 사용자를 위한 커뮤니티 기반 Shell 프레임워크로, 자동완성·테마·alias·plugin·custom function을 체계적으로 관리하게 해주는 도구입니다.

### 주요 기능
- Bash용 autocompletion, aliases, themes, plugins, custom functions 제공
- `~/.bashrc`와 `~/bin`에 흩어진 스크립트를 Bash-it 구조로 정리
- `bash-it doctor`로 OS, Bash version, 설정 파일, 활성 컴포넌트 진단
- 검색 명령으로 컴포넌트를 찾고 enable/disable 가능
- 설치 시 기존 `~/.bashrc` 백업 및 custom config file 위치 지정 지원

### 사용 시나리오
Bash를 매일 쓰는 개발자, DevOps 엔지니어, 터미널 중심 작업자가 반복 명령어와 alias, prompt theme, completion을 한곳에서 관리할 때 유용합니다. 특히 macOS처럼 기본 Bash가 오래된 환경에서도 대부분 동작하도록 설계되어 있어, zsh 대신 Bash를 유지하려는 사용자에게 적합합니다.

### 기술 스택
주요 언어는 Shell이며, Bash 3.2+와 97% 호환됩니다. 다만 일부 복잡한 plugin은 Bash 5 기능이 필요할 수 있고, 구버전 Bash에서는 해당 모듈 실행을 막아 오류를 예방합니다. 설치는 `git clone --depth=1 https://github.com/Bash-it/bash-it.git ~/.bash_it` 후 `~/.bash_it/install.sh` 실행으로 끝납니다.

### 주목 이유
Bash-it/bash-it은 15,108 stars를 보유한 성숙한 Bash 생산성 프로젝트입니다. oh-my-zsh 스타일의 편의성을 Bash 생태계에 제공한다는 점에서 꾸준히 수요가 있으며, `bash`, `productivity`, `terminal`, `themes`, `bash-completion` 같은 토픽과 맞물려 CLI 작업 효율화 흐름에 잘 맞습니다.

### 실용성 평가
MIT 라이선스라 개인·상업 프로젝트 모두 부담 없이 사용할 수 있고, 문서와 진단 도구가 갖춰져 즉시 도입하기 쉽습니다. 다만 Shell 초기화 파일을 수정하므로 설치 전 기존 `~/.bashrc` 구조를 확인하는 것이 좋습니다. Bash 환경을 적극적으로 커스터마이징하는 사용자에게는 실용성이 높지만, 이미 zsh/oh-my-zsh를 표준으로 쓰는 팀이라면 전환 이점은 제한적입니다.

---

## 4. [keycloak/keycloak](https://github.com/keycloak/keycloak)

> Open Source Identity and Access Management For Modern Applications and Services

- **Stars**: 35,228
- **Language**: Java
- **Topics**: keycloak, oidc, saml
- **License**: Apache-2.0

### 한줄 요약
Keycloak은 최신 애플리케이션과 서비스에 인증, 권한 관리, 사용자 관리를 추가할 수 있는 오픈소스 Identity and Access Management 플랫폼입니다.

### 주요 기능
- OIDC, SAML 기반 Single Sign-On 및 표준 인증 프로토콜 지원
- 사용자 저장, 로그인 처리, 세션 관리 등 인증 기능을 애플리케이션 밖으로 분리
- user federation, strong authentication, user management 제공
- fine-grained authorization으로 세밀한 접근 제어 구성 가능
- Docker 이미지와 `bin/kc.[sh|bat] start-dev` 명령을 통한 빠른 개발 환경 실행

### 사용 시나리오
Keycloak은 여러 웹 애플리케이션, API, 내부 도구를 운영하면서 공통 로그인과 권한 체계를 통합해야 할 때 적합합니다. 예를 들어 SaaS 서비스에서 고객별 사용자 관리, 관리자 권한 분리, SSO 연동이 필요하거나, 기업 내부 시스템에서 LDAP/IdP 연동과 중앙 인증 서버가 필요한 경우 사용할 수 있습니다. 애플리케이션마다 직접 비밀번호 저장, 로그인 정책, 토큰 발급을 구현하지 않아도 되는 점이 핵심 가치입니다.

### 기술 스택
주요 언어는 Java이며, 서버와 Java adapters를 중심으로 구성됩니다. 인증 표준으로는 토픽에 명시된 `oidc`, `saml`을 핵심으로 사용합니다. 배포 방식은 공식 배포판 다운로드 후 실행하거나 `quay.io/keycloak/keycloak` Docker 이미지로 실행할 수 있습니다. 관련 생태계로 Keycloak Client, Keycloak QuickStarts, Keycloak Node.js Connect가 제공되며, Keycloak Operator는 Artifact Hub에도 등록되어 있습니다.

### 주목 이유
Keycloak은 GitHub Stars 35,228개를 보유한 성숙한 IAM 프로젝트로, Apache-2.0 라이선스와 CNCF 커뮤니티 기반 운영, OpenSSF Best Practices, CLOMonitor, OpenSSF Scorecard 같은 보안·거버넌스 지표를 README 전면에 내세웁니다. 인증과 접근 제어는 AI 서비스, 멀티테넌트 SaaS, 내부 플랫폼에서 계속 중요해지는 영역이며, OIDC/SAML 표준 기반의 검증된 오픈소스 대안이라는 점에서 꾸준히 주목받고 있습니다.

### 실용성 평가
즉시 실험하기 쉽습니다. 로컬에서는 `bin/kc.[sh|bat] start-dev`, 컨테이너 환경에서는 `docker run quay.io/keycloak/keycloak start-dev`로 시작할 수 있습니다. 문서, 사용자 메일링 리스트, CNCF Slack 채널, 보안 취약점 신고 정책도 갖춰져 있어 운영 프로젝트로서의 성숙도가 높습니다. 다만 IAM은 보안 영향도가 큰 핵심 인프라이므로 운영 배포 전 realm, client, token, federation, 백업, 업그레이드 정책을 충분히 검증해야 합니다.

---

## 5. [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)

> AI generates a real, editable PowerPoint from any document — native shapes & animations, speaker notes voiced as audio narration, and the option to follow your own .pptx template, not slide images · by Hugo He

- **Stars**: 32,973
- **Language**: Python
- **Topics**: ai-agent, aippt, office, powerpoint, powerpoint-generation, ppt, pptx, presentation, slide, slides
- **License**: MIT

### 한줄 요약
PPT Master는 PDF·문서·텍스트 등 원본 자료를 AI agent workflow로 분석해 실제 PowerPoint에서 요소별 편집이 가능한 native `.pptx` 덱으로 생성하는 Python 기반 오픈소스 도구입니다.

### 주요 기능
- 문서 입력을 기반으로 이미지가 아닌 DrawingML shapes, text boxes, charts로 구성된 편집 가능한 PowerPoint 생성
- 기존 `.pptx` 템플릿을 재사용해 새 콘텐츠를 채우는 template-fill workflow 지원
- native slide transitions, entrance animations, speaker notes, audio narration 생성 지원
- Claude Code, Cursor, VS Code Copilot, Codex CLI 등 여러 agent 환경에서 동작
- AI image generation과 web image search를 활용한 시각 자료 수집·삽입 지원

### 사용 시나리오
리포트 PDF, 논문, 사업계획서, Q3 실적자료 같은 긴 문서를 발표용 슬라이드로 빠르게 바꾸고 싶을 때 유용합니다. 특히 컨설팅, 리서치, 교육, 세일즈처럼 PowerPoint 후편집이 중요한 업무에서 “초안 생성 → 사람이 디자인·문구 보정” 흐름에 잘 맞습니다. 기존 회사 템플릿에 맞춰 내용을 채우거나, 발표자 노트를 음성 내레이션으로 붙이는 작업에도 활용할 수 있습니다.

### 기술 스택
주 언어는 Python이며 Python 3.10+가 필수입니다. 출력은 Office 2016+에서 열 수 있는 native `.pptx`이며, 프로젝트는 “harness + model = agent” 구조를 강조합니다. 고품질 결과에는 Claude Opus급 대형 컨텍스트 모델과 `gpt-image-2` 조합을 권장하고, GPT, Gemini, Kimi 등도 사용할 수 있습니다. 라이선스는 MIT, 현재 버전은 v2.11.0입니다.

### 주목 이유
AI 발표자료 생성 도구는 많지만 상당수는 슬라이드를 이미지로 굳히거나 웹 기반 덱에 머무릅니다. PPT Master는 “PowerPoint에서 직접 수정 가능한 진짜 PPT”를 내세우며 차별화합니다. GitHub Stars 32,973개, `ai-agent`, `powerpoint-generation`, `pptx`, `presentation` 등 명확한 토픽, Trendshift 배지와 예제 덱 공개가 맞물려 AI agent 기반 생산성 도구 흐름에서 주목도가 높습니다.

### 실용성 평가
즉시 실험 가능한 수준의 문서와 예제가 있으며, `pip install -r requirements.txt` 후 agent 환경에서 사용할 수 있습니다. 다만 README가 명시하듯 완성품을 한 번에 뽑는 “마법 도구”라기보다 반복 보정 가능한 초안을 만드는 workflow에 가깝습니다. 결과 품질은 모델 성능, 입력 자료 품질, 사용자의 PowerPoint 감각에 크게 좌우되며, 저가 모델을 쓰면 후편집 부담이 커질 수 있습니다.

---
