# Weekly OSS Radar - 2026-08-17

> Auto-generated on 2026-08-17 05:02 KST

---

## 1. [amruthpillai/reactive-resume](https://github.com/amruthpillai/reactive-resume)

> A one-of-a-kind resume builder that keeps your privacy in mind. Completely secure, customizable, portable, open-source and free forever. Try it out today!

- **Stars**: 40,557
- **Language**: TypeScript
- **Topics**: ai, better-auth, dsh-plugin, hacktoberfest, javascript, react, resume-builder, self-hosted, tailwindcss, tanstack-start, typescript
- **License**: MIT

### 한줄 요약

Reactive Resume은 개인정보 보호와 데이터 소유권을 중심으로 설계된 무료 오픈소스 이력서 제작·공유·자체 호스팅 플랫폼입니다.

### 주요 기능

- 입력과 동시에 결과를 확인하는 실시간 미리보기와 드래그 앤 드롭 섹션 편집
- 전문 템플릿 15종, A4·Letter 규격, 색상·글꼴·간격·스타일 규칙 사용자화
- PDF·JSON·DOCX 내보내기와 JSON Resume 형식 가져오기
- OpenAI·Google Gemini·Anthropic Claude 기반 AI 기능 및 다국어 지원
- 고유 링크 공유, Passkey·2단계 인증, 데이터 완전 삭제와 자체 호스팅

### 사용 시나리오

취업 준비자는 계정 없이 템플릿을 선택해 이력서를 빠르게 만들고 PDF로 제출할 수 있습니다. 여러 직무에 맞춘 이력서를 관리하거나 링크로 공유하는 용도에도 적합합니다. 개인정보를 외부 서비스에 맡기기 어려운 개인·기업·교육기관은 Docker로 내부 인프라에 배포해 데이터와 인증 체계를 직접 통제할 수 있습니다.

### 기술 스택

TypeScript와 Node.js 기반이며, TanStack Start·React 19·Vite를 중심으로 구성됩니다. PostgreSQL과 Drizzle ORM, ORPC, Better Auth, Tailwind CSS, Base UI, Zustand, TanStack Query를 사용합니다. v5.1.0부터 `@react-pdf/renderer`가 브라우저에서 PDF를 생성하므로 Browserless·Chromium·외부 출력 서비스가 필요 없습니다. 파일 저장에는 선택적으로 S3 호환 SeaweedFS를 사용할 수 있습니다.

### 주목 이유

GitHub Star 40,557개를 확보한 대표적인 오픈소스 이력서 도구로, AI 연동과 self-hosted 수요를 동시에 충족합니다. 광고·추적·숨은 비용이 없는 MIT 라이선스 프로젝트라는 점과 클라이언트 측 PDF 생성으로 배포 구조를 단순화한 변화가 최근 개인정보 보호형 생산성 도구 흐름과 맞닿아 있습니다.

### 실용성 평가

공식 웹 서비스는 즉시 사용할 수 있고, 자체 운영도 `docker compose up -d`로 시작할 수 있어 실용성이 높습니다. 다양한 내보내기 형식, 문서화, 커뮤니티와 정기적인 이슈 분류 체계를 갖춰 성숙도도 높은 편입니다. 다만 자체 호스팅 시 PostgreSQL 운영, 백업, 보안 업데이트는 사용자가 책임져야 하며, AI 기능은 외부 모델의 API 정책·비용·개인정보 전송 범위를 별도로 확인해야 합니다.

---

## 2. [basecamp/omarchy](https://github.com/basecamp/omarchy)

> Beautiful, Modern & Opinionated Linux

- **Stars**: 25,297
- **Language**: Shell
- **License**: MIT

### 한줄 요약
Omarchy는 DHH가 개발한, 개발 생산성과 세련된 데스크톱 경험을 강조하는 현대적이고 강한 기본 철학을 지닌 Linux 배포판입니다.

### 주요 기능
- Themes, top bar, hotkeys를 통합해 일관된 데스크톱 환경 제공
- Unified Clipboard, reminders, text extraction·dictation 지원
- screenshots·screen recording과 idle·screensaver 설정 내장
- Terminal, Neovim, AI 도구, GUI·TUI 및 개발 도구 사전 구성
- Omarchy CLI, dotfiles, shell plugins를 통한 사용자화와 운영 지원

### 사용 시나리오
macOS나 Windows에서 Linux로 옮기면서도 완성도 높은 기본 환경을 원하는 개발자에게 적합합니다. 새 장비에 개발 환경을 빠르게 구축하거나, 키보드 중심 워크플로와 Neovim·Terminal·AI 도구를 하나의 체계로 사용하려는 경우 유용합니다. Dual Boot, unattended install, Windows VM, gaming 관련 안내도 있어 다양한 전환 방식에 대응합니다.

### 기술 스택
주요 언어는 Shell이며, 시스템 설치·설정·업데이트를 스크립트와 Omarchy CLI 중심으로 자동화하는 구조입니다. dotfiles와 shell plugins를 통해 구성을 확장하며, 배포판 사용법은 `manual/` 디렉터리를 단일 원본으로 관리합니다. MIT License로 공개되어 있습니다. README에는 구체적인 버전과 성능 수치가 제시되지 않았습니다.

### 주목 이유
현재 **25,297 Stars**를 기록해 개발자 중심 Linux 환경에 대한 높은 관심을 보여줍니다. DHH라는 인지도 높은 창작자, 세련된 디자인, 즉시 활용 가능한 개발 도구 구성, macOS·Windows 사용자를 겨냥한 전환 경험이 결합된 점이 확산 요인으로 보입니다. 최근에는 AI 개발 도구까지 포함한 통합형 작업 환경 수요와도 잘 맞습니다.

### 실용성 평가
개발용 데스크톱을 빠르게 마련하려는 사용자라면 즉시 검토할 가치가 있습니다. 52개 항목으로 구성된 매뉴얼에는 설치부터 보안, snapshot, 하드웨어 인증, 문제 해결까지 폭넓게 정리되어 성숙도가 높아 보입니다. 다만 “opinionated” 배포판인 만큼 기존 Linux 설정을 세밀하게 유지하려는 사용자에게는 충돌 가능성이 있으며, 설치 전 hardware compatibility, backup, Dual Boot 절차를 확인하는 것이 안전합니다.

---

## 3. [cactus-compute/needle](https://github.com/cactus-compute/needle)

> 14MB foundation model for tiny devices; phones, wearables, smart home, and robots.

- **Stars**: 6,475
- **Language**: Python
- **Topics**: cactus, gemini, gemma, llm, on-device-ai
- **License**: MIT

### 한줄 요약
Needle 2는 스마트폰·웨어러블·스마트홈·로봇 같은 초소형 기기에서 도구 호출과 구조화 추출을 수행하는 45M 매개변수 온디바이스 모델입니다.

### 주요 기능
- 전체 가중치를 단일 14MB 바이너리에 내장하며, 약 28MB RAM으로 세션을 실행합니다.
- 함수 시그니처와 설명을 바탕으로 도구를 선택·실행하고 결과를 구조화된 JSON으로 반환합니다.
- JSON Schema 기반 byte-level grammar로 매 토큰을 제한해 잘못된 인자 형식을 줄입니다.
- 학습된 confidence head가 응답 신뢰도를 제공하며, 임계값 미달 요청을 상위 시스템으로 넘길 수 있습니다.
- 대규모 도구 목록에서 관련도 높은 5개만 선택하고, 256-token sliding window로 메모리 사용량을 일정하게 유지합니다.

### 사용 시나리오
네트워크 연결이 불안정하거나 개인정보를 외부 서버로 보낼 수 없는 환경에 적합합니다. 스마트홈 명령 해석, 로봇 제어, 웨어러블 음성 인터페이스, 문서·청구서 필드 추출 등에 활용할 수 있습니다. `@needle.tool` 데코레이터로 기존 Python 함수를 연결하거나 Pydantic 모델을 지정해 형식화된 데이터를 바로 얻을 수 있습니다.

### 기술 스택
주 언어는 Python이며 MIT 라이선스로 공개됐습니다. 모델은 Hadamard MLP, GQA attention, engram key-value memory, multi-lane hyper-connections를 결합한 Simple Attention Network 구조입니다. Cactus Quants의 CQ2-bit 압축을 사용하고, LoRA 미세조정은 JAX 기반으로 NVIDIA CUDA와 Apple Silicon Metal을 지원합니다.

### 주목 이유
GitHub Star 6,475개를 확보했으며, FunctionGemma 270M·LFM2.5 230M·Apple FM과 비교해 일부 벤치마크에서 우위를 주고받으면서도 크기는 약 5~70배 작다는 점이 돋보입니다. 클라우드 LLM 중심 흐름에서 벗어나 저비용·저지연·개인정보 보호형 온디바이스 AI 수요에 직접 대응합니다.

### 실용성 평가
`pip install cactus-needle`만으로 시작하고 엔진을 최초 1회 내려받은 뒤 오프라인 추론할 수 있어 도입 장벽은 낮습니다. Playground, 데이터 합성, LoRA 학습, `.cact` 내보내기까지 제공해 실험과 배포 흐름도 갖췄습니다. 다만 45M 규모와 256-token 문맥 제한상 범용 추론보다는 명확히 정의된 도구 호출에 적합하며, 실제 제품에서는 confidence 임계값 설정과 도메인별 정확도 검증이 필요합니다.

---

## 4. [cordiverse/cordis](https://github.com/cordiverse/cordis)

> Meta-Framework of Spatiotemporal Composability

- **Stars**: 4,648
- **Language**: TypeScript
- **Topics**: effect, framework, nodejs, plugin
- **License**: MIT

### 한줄 요약

Cordis는 서비스와 플러그인의 생성·연결·해제 시점 및 적용 범위를 함께 관리하는 **시공간 조합성(Spatiotemporal Composability)** 중심의 TypeScript 메타 프레임워크입니다.

### 주요 기능

- 시간에 따라 변하는 서비스 생명주기와 의존 관계를 구조적으로 조합합니다.
- 특정 컨텍스트나 범위에만 기능을 적용하는 공간적 격리를 지원합니다.
- 플러그인 기반으로 기능을 확장하고 Node.js 애플리케이션의 모듈화를 돕습니다.
- `effect` 개념을 활용해 리소스 등록과 정리를 생명주기에 맞춰 다룰 수 있습니다.
- 상위 프레임워크가 자체 플러그인 시스템과 실행 모델을 구축할 수 있는 기반을 제공합니다.

### 사용 시나리오

플러그인의 활성화 범위와 종료 시점을 세밀하게 통제해야 하는 Node.js 프레임워크, 봇 플랫폼, 개발 도구에 적합합니다. 요청·세션·테넌트별로 서로 다른 서비스를 주입하거나, 플러그인 제거 시 이벤트와 리소스를 함께 정리해야 하는 시스템에서도 활용할 수 있습니다. 일반 애플리케이션보다는 확장 가능한 플랫폼이나 프레임워크를 설계할 때 가치가 큽니다.

### 기술 스택

주 언어는 TypeScript이며 Node.js와 플러그인 중심 구조를 지향합니다. 핵심 설계는 전통적인 의존성 주입을 넘어 서비스의 유효 범위와 생명주기를 함께 표현하는 방식입니다. 관련 이론은 논문 *A Programming Paradigm for Spatiotemporal Composability*에 정리되어 있으며, MIT 라이선스로 공개되어 있습니다.

### 주목 이유

현재 **4,648 Stars**를 확보해 비교적 실험적인 메타 프레임워크임에도 높은 관심을 받고 있습니다. 최근의 모듈형 AI 도구, 플러그인 생태계, 장기 실행 에이전트처럼 동적으로 기능을 결합·해제해야 하는 흐름과 잘 맞고, 단순한 코드 재사용을 넘어 “언제, 어디서 기능이 유효한가”를 모델링한다는 점이 차별점입니다.

### 실용성 평가

개념과 문제의식은 매력적이며 MIT 라이선스라 도입 장벽도 낮습니다. 다만 README가 명시하듯 현재 **활발히 개발 중이며 API가 안정화되지 않아 예고 없이 변경될 수 있습니다**. 따라서 신규 실험 프로젝트나 프레임워크 프로토타입에는 적용해 볼 만하지만, 안정성이 중요한 운영 환경에서는 버전을 고정하고 변경 내역·문서·테스트 범위를 충분히 확인하는 것이 필요합니다.

---

## 5. [xwmx/nb](https://github.com/xwmx/nb)

> CLI and local web plain text note‑taking, bookmarking, and archiving with linking, tagging, filtering, search, Git versioning & syncing, Pandoc conversion, + more, in a single portable script.

- **Stars**: 8,358
- **Language**: Shell
- **Topics**: archiving, bash, bookmark-manager, bookmarks, cli, command-line, git, knowledge-base, markdown, note-taking, notebook, notes, notes-app, pandoc, productivity, shell, sync, vim, vscode, zettelkasten
- **License**: AGPL-3.0

### 한줄 요약
`nb`는 단일 Bash 스크립트로 동작하며, 평문 기반 노트 작성·북마크 보관·지식 관리·Git 동기화를 통합한 로컬 우선 CLI 및 웹 애플리케이션입니다.

### 주요 기능
- Markdown, Org, LaTeX, AsciiDoc 등 다양한 형식의 노트를 일반 파일로 저장하고 Vim, Emacs, VS Code 등 원하는 편집기로 수정할 수 있습니다.
- 태그, 고정, 폴더, 전체 텍스트·정규식 검색, `[[wiki-style linking]]`, Zettelkasten, 할 일과 작업 관리를 지원합니다.
- Git을 이용해 변경 이력을 자동 기록하고 원격 저장소와 동기화하며, Dropbox 같은 범용 동기화 도구도 활용할 수 있습니다.
- 웹페이지를 정리된 Markdown으로 보관하고, 캐시된 본문 검색과 Wayback Machine 조회를 제공하는 북마크·아카이빙 기능을 갖췄습니다.
- OpenSSL 기반 AES-256 암호화, GPG, Pandoc 변환, 플러그인과 색상 테마를 지원합니다.

### 사용 시나리오
터미널 중심 개발자가 코드 조각과 기술 문서를 빠르게 기록하거나, 개인 위키와 Zettelkasten을 구축할 때 적합합니다. 링크가 사라질 가능성이 있는 자료를 로컬에 보존하고, 여러 장치에서 Git으로 지식 저장소를 동기화하려는 경우에도 유용합니다. 특정 서비스에 데이터를 맡기지 않고 일반 텍스트 파일을 직접 소유하려는 사용자에게 특히 잘 맞습니다.

### 기술 스택
주 언어는 Shell이며 전체 프로그램이 이식 가능한 단일 Bash 스크립트로 구성됩니다. 필수 의존성은 Bash, Git, CLI 편집기이고 Linux·macOS와 WSL, MSYS, Cygwin 환경을 지원합니다. `bat`, `rg`, `pandoc`, `w3m`, `socat` 등은 선택 사항이며 설치 시 기능이 점진적으로 향상되는 구조입니다.

### 주목 이유
GitHub Star 8,358개를 확보한 프로젝트로, 로컬 우선·평문·Git 기반이라는 투명성과 벤더 독립성이 강점입니다. AI 도구 확산으로 개인 지식 관리와 데이터 소유권에 대한 관심이 커진 흐름 속에서, 무거운 SaaS 대신 조합 가능한 CLI 도구를 선호하는 개발자 수요와 잘 맞습니다.

### 실용성 평가
Homebrew, npm, 직접 다운로드 등 설치 경로가 다양하고 핵심 기능은 선택 의존성 없이 사용할 수 있어 즉시 도입하기 좋습니다. 수천 개 항목과 여러 노트북도 고려한 성숙한 도구지만 GUI 중심 사용자에게는 학습 부담이 있습니다. AGPL-3.0 라이선스의 배포 조건을 확인해야 하며, 템플릿이 Bash `eval`로 처리되므로 신뢰할 수 없는 템플릿 실행은 피해야 합니다.

---
