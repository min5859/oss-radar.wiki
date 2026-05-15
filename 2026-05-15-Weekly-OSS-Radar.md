# Weekly OSS Radar - 2026-05-15

> Auto-generated on 2026-05-15 09:04 KST

---

## 1. [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy)

> Display and control your Android device

- **Stars**: 141,316
- **Language**: C
- **Topics**: android, c, ffmpeg, libav, mirroring, recording, screen, sdl2
- **License**: Apache-2.0

### 한줄 요약
USB 또는 Wi-Fi로 연결된 Android 기기의 화면을 PC에서 실시간으로 미러링하고 제어할 수 있는 고성능 오픈소스 도구.

---

### 주요 기능
- **화면 미러링 및 제어**: USB·TCP/IP 무선 연결을 통해 Android 기기 화면을 30~120fps, 1920×1080 이상 해상도로 PC에 표시하고 키보드·마우스로 제어
- **오디오 포워딩**: Android 11(API 30) 이상에서 기기 오디오를 PC로 실시간 전송
- **화면·카메라 녹화**: H.265 등 코덱으로 화면 또는 기기 카메라를 MP4 파일로 녹화
- **가상 디스플레이 및 웹캠 변환**: 기기 내 별도 가상 디스플레이 생성, Linux에서 V4L2를 통해 Android 카메라를 PC 웹캠으로 노출
- **HID 시뮬레이션 및 게임패드 지원**: 물리 키보드·마우스·게임패드를 USB HID 방식으로 시뮬레이션, OTG 모드에서는 USB 디버깅 없이도 제어 가능

---

### 사용 시나리오
- **개발/QA**: Android 앱을 PC에서 직접 조작·테스트, 화면 녹화로 버그 재현 영상 확보
- **발표·강의**: 스마트폰 화면을 대형 모니터나 프로젝터에 실시간 투사
- **모바일 게임**: 게임패드를 연결해 Android 게임을 PC에서 쾌적하게 플레이
- **원격 지원**: 가족·동료의 Android 기기를 네트워크 경유로 원격 제어
- **콘텐츠 제작**: 전면 카메라를 V4L2 웹캠으로 변환해 화상회의·스트리밍에 활용

---

### 기술 스택
- **언어**: C (네이티브, 의존성 최소화)
- **주요 의존성**: FFmpeg/libav(인코딩·디코딩), SDL2(렌더링·입력 처리), ADB(Android 연결)
- **아키텍처**: PC 측 클라이언트 + Android 측 소형 서버(APK)가 ADB 터널로 통신하는 구조. 기기에 영구 설치물 없음, root 불필요
- **플랫폼**: Linux, Windows, macOS 모두 지원
- **라이선스**: Apache-2.0

---

### 주목 이유
2026년 5월 기준 **GitHub 스타 141,316개**로 전체 저장소 최상위권에 위치한 스테디셀러 프로젝트다. 최근 **v4.0** 메이저 버전이 출시되며 가상 디스플레이, 카메라 미러링, 게임패드 지원 등 기능이 대폭 확장됐다. Android 기기를 PC의 보조 입력 장치로 활용하는 수요가 증가하고, 화상회의·스트리밍 시장 성장과 맞물려 웹캠 변환 기능이 재조명받고 있다.

---

### 실용성 평가
**즉시 사용 가능**한 성숙한 프로젝트다. Android 5.0(API 21) 이상이면 동작하고, 설치는 패키지 매니저 한 줄(`brew install scrcpy`, `scoop install scrcpy` 등)로 끝난다. 지연 시간 35~70ms, 기동 시간 약 1초로 실용 수준에서 충분하다. 주의할 점은 USB 디버깅 활성화가 기본 전제 조건이며, Xiaomi 등 일부 기기에서 입력 제어를 위한 추가 보안 옵션 설정이 필요할 수 있다. 오디오 포워딩은 Android 11 미만에서 미지원이며, V4L2 웹캠 기능은 Linux 한정이다. 전반적으로 완성도가 매우 높고 커뮤니티도 활발해 실무 투입 리스크가 낮다.

---

## 2. [garrytan/gstack](https://github.com/garrytan/gstack)

> Use Garry Tan's exact Claude Code setup: 23 opinionated tools that serve as CEO, Designer, Eng Manager, Release Manager, Doc Engineer, and QA

- **Stars**: 96,720
- **Language**: TypeScript
- **License**: MIT

### 한줄 요약
Claude Code를 CEO·디자이너·엔지니어링 매니저·QA·보안 책임자 등 23개 전문가 역할로 구성된 가상 엔지니어링 팀으로 전환해주는 오픈소스 슬래시 커맨드 모음집.

---

### 주요 기능
- **스프린트 파이프라인 자동화**: `/office-hours` → `/plan-ceo-review` → `/plan-eng-review` → `/review` → `/qa` → `/ship` 순서로 "생각 → 계획 → 구현 → 검토 → 테스트 → 배포"를 일관된 워크플로우로 연결
- **실제 브라우저 기반 QA**: `/qa`와 `/browse`가 실제 Chromium을 제어해 클릭·스크린샷·버그 수정·회귀 테스트 자동 생성까지 수행
- **멀티 에이전트 협업**: `/pair-agent`로 OpenClaw·Codex·Cursor 등 타사 AI 에이전트와 동일 브라우저를 공유하는 크로스 에이전트 조율, `/codex`로 OpenAI Codex CLI의 독립적 2차 코드 리뷰
- **디자인 시스템 일체화**: `/design-shotgun`으로 GPT Image 기반 목업 4~6종 비교 탐색 후 `/design-html`이 React·Svelte·Vue를 감지해 프로덕션급 HTML/CSS 생성 (30KB, 무의존성)
- **보안·안전 내장**: `/cso`가 OWASP Top 10 + STRIDE 위협 모델링 수행, 프롬프트 인젝션 방어를 위한 22MB ML 분류기 + Claude Haiku 트랜스크립트 검증 이중 레이어 탑재

---

### 사용 시나리오
- **솔로 창업자·기술 CEO**: 파트타임으로 60일 내 프로덕션 서비스 3개·기능 40개 이상 출시한 Garry Tan(Y Combinator CEO)의 실제 워크플로우를 그대로 복제할 때
- **10~15개 병렬 스프린트 운영**: Conductor 등으로 Claude Code 세션을 병렬 실행할 때 각 에이전트가 "어느 단계에서 멈춰야 하는지"를 알도록 구조를 제공
- **인증이 필요한 QA 자동화**: `$B handoff`로 CAPTCHA·MFA 벽을 사람이 해결한 뒤 `$B resume`으로 에이전트가 이어받는 브라우저 핸드오프 시나리오
- **팀 표준화**: `--team` 모드로 레포에 gstack을 커밋하면 팀원 전체가 Claude Code 세션 시작 시 자동 업데이트(시간당 1회 제한)

---

### 기술 스택
- **언어**: TypeScript (Bun v1.0+ 런타임)
- **브라우저 자동화**: Playwright 기반 Chromium, Chrome DevTools Protocol(CDP) 직접 접근 허용 목록제
- **영속 메모리**: GBrain(PGLite 로컬 또는 Supabase), MCP 서버로 등록해 `gbrain search`·`gbrain put_page` 툴 제공
- **멀티 호스트 지원**: Claude Code 외 Codex CLI·Cursor·OpenCode·Factory Droid·Kiro·Hermes 등 10종 AI 코딩 에이전트에 설치 가능 (호스트별 TypeScript 설정 1개)
- **아키텍처 특징**: 모든 스킬이 Markdown 슬래시 커맨드, 23개 전문가 역할이 설계 문서를 공유 컨텍스트로 전달하는 파이프라인 구조

---

### 주목 이유
2026년 3월 Andrej Karpathy가 "12월 이후 사실상 코드 한 줄도 직접 타이핑하지 않았다"는 발언이 촉발한 **AI 에이전트 1인 팀 혁명** 논의의 한복판에서 등장했다. Y Combinator CEO라는 저자의 공신력, 그리고 2013년 대비 논리적 코드 변경량 **810배**라는 구체적 수치가 화제를 모았다. Stars **96,720개**는 단순 호기심이 아닌 실용적 수요를 반영한다. OpenClaw(247K stars)와의 네이티브 연동, 그리고 "솔로 빌더가 팀 20명과 경쟁"이라는 AI 코딩 트렌드의 상징적 프로젝트로 자리매김했다.

---

### 실용성 평가
**즉시 사용 가능**, MIT 라이선스, 프리미엄 티어 없음. 설치는 `git clone` 한 줄 + `./setup` 30초로 완료되며 Claude Code만 있으면 된다. v0.19 기준으로 `/ship` 자동 문서 업데이트, 연속 체크포인트 모드, 크로스 모델 벤치마크 등이 안정화돼 성숙도는 높다. **주의점**: Bun v1.0+ 필수이고, 브라우저 자동화(`/browse`)는 Playwright Chromium 다운로드(~400MB)가 선행된다. 텔레메트리는 기본 비활성화이나, GBrain 연동 시 Supabase 계정 또는 Personal Access Token이 필요하다. 10개 이상 병렬 세션을 실제로 운용하려면 Claude API 비용과 Conductor 같은 세션 관리 도구가 추가로 필요하다.

---

## 3. [Gitlawb/openclaude](https://github.com/Gitlawb/openclaude)

> runs anywhere. uses anything

- **Stars**: 26,685
- **Language**: TypeScript
- **Topics**: ai, ai-agent, ai-tools, cli, coding
- **License**: NOASSERTION

### 한줄 요약
OpenClaude는 Claude Code에서 파생된 오픈소스 코딩 에이전트 CLI로, Anthropic 외 다양한 AI 모델 프로바이더(OpenAI, Gemini, Ollama 등)를 하나의 터미널 워크플로로 통합하여 사용할 수 있게 해주는 도구다.

---

### 주요 기능
- **멀티 프로바이더 지원**: OpenAI 호환 API, Gemini, GitHub Models, Ollama, Codex OAuth, Atomic Chat 등 다양한 백엔드를 `/provider` 명령으로 전환 가능
- **에이전트 라우팅**: `~/.openclaude.json` 설정으로 Explore, Plan, general-purpose 등 에이전트 유형별로 서로 다른 모델·엔드포인트 할당 가능 (비용 최적화)
- **완전한 코딩 에이전트 워크플로**: Bash 실행, 파일 읽기/쓰기/편집, grep, glob, MCP, 슬래시 커맨드, 스트리밍 출력 등 Claude Code의 핵심 기능 유지
- **Headless gRPC 서버 모드**: `localhost:50051`에서 gRPC 서비스로 구동하여 CI/CD 파이프라인이나 외부 앱과 통합 가능
- **웹 검색 내장**: 비-Anthropic 모델에서 DuckDuckGo 기반 WebSearch 무료 제공, Firecrawl API 키 설정 시 JS 렌더링 페이지도 처리

---

### 사용 시나리오
- **비용 절감이 중요한 팀**: Plan 에이전트는 GPT-4o, Explore 에이전트는 DeepSeek-v4-flash 등으로 라우팅하여 성능·비용 균형 최적화
- **로컬 추론 선호 개발자**: Ollama + qwen2.5-coder:7b 조합으로 API 키 없이 완전 로컬 코딩 에이전트 구성
- **Anthropic 구독 없는 사용자**: Claude Code와 동일한 UX로 OpenAI, Gemini 등 원하는 프로바이더로 작업
- **CI/CD 자동화**: gRPC 서버 모드로 외부 파이프라인에서 에이전트 기능을 프로그래매틱하게 호출

---

### 기술 스택
- **언어**: TypeScript (빌드 도구: Bun)
- **아키텍처**: Claude Code 코드베이스 fork → 멀티 프로바이더 추상화 레이어 추가
- **프로토콜**: gRPC (bidirectional streaming), OpenAI `/v1` 호환 인터페이스
- **주요 의존성**: ripgrep (시스템 설치 필요), Bun 런타임, 옵션으로 Firecrawl
- **배포**: npm 패키지(`@gitlawb/openclaude`), VS Code 확장, Android 설치 지원

---

### 주목 이유
Claude Code가 2025년 초 급부상하면서 그 UX와 에이전트 아키텍처에 대한 수요가 폭발적으로 증가했다. 그러나 Claude Code는 Anthropic 모델 전용이라는 제약이 있어, 다른 프로바이더를 쓰는 개발자들의 갈증이 컸다. OpenClaude는 이 공백을 정면으로 파고든 fork로, **26,685 star**라는 수치가 해당 수요를 방증한다. AI 에이전트 CLI 도구가 개발자 필수 도구로 자리잡는 흐름 속에서 "프로바이더 종속 없는 Claude Code 경험"이라는 포지셔닝이 주목을 이끌고 있다.

---

### 실용성 평가
- **성숙도**: Claude Code 코드베이스 기반이라 핵심 기능의 신뢰도는 높으나, 프로바이더별 동작 차이(특히 소형 로컬 모델의 멀티스텝 툴 루프 불안정)가 존재
- **즉시 사용 가능 여부**: `npm install -g @gitlawb/openclaude` 한 줄로 설치 가능하며, OpenAI 또는 Ollama 설정은 환경변수 3개로 완료 — 진입 장벽 낮음
- **주의점**: Anthropic 공식 프로젝트가 아닌 커뮤니티 fork임을 명확히 인지해야 하며, `settings.json` 내 `api_key`가 평문 저장되므로 버전 관리에 커밋하지 않도록 주의 필요. 라이선스 표기가 `NOASSERTION`으로 되어 있어 엔터프라이즈 도입 전 LICENSE 파일 직접 확인 권장.

---

## 4. [ruvnet/RuView](https://github.com/ruvnet/RuView)

> π RuView turns commodity WiFi signals into real-time spatial intelligence, vital sign monitoring, and presence detection — all without a single pixel of video.

- **Stars**: 55,943
- **Language**: Rust
- **Topics**: agentic-ai, densepose, esp32, firmware, mcu, mincut, monitoring, pose-estimation, rf, self, self-learning, spatial-intelligence, wifi, wifi-hacking, wifi-security, world-model
- **License**: MIT

### 한줄 요약
WiFi 신호의 물리적 교란을 분석해 카메라 없이 벽 너머 사람의 존재·자세·호흡·심박수를 실시간으로 감지하는 엣지 AI 플랫폼.

---

### 주요 기능

- **비접촉 생체신호 모니터링**: 호흡수(6~30 BPM), 심박수(40~120 BPM)를 WiFi Channel State Information(CSI)만으로 측정
- **카메라 없는 자세 추정(Pose Estimation)**: Carnegie Mellon의 *DensePose From WiFi* 연구 기반, 17개 COCO 키포인트 추출 — 카메라 감독 없이 학습 가능
- **벽 투과 존재 감지**: Fresnel 구역 기하학과 다중경로 모델링으로 최대 5m 깊이까지 탐지, 감지 지연 0.012ms
- **60개 WASM 엣지 모듈**: 수면 무호흡, 낙하 감지, 침입 탐지, 소매 고객 동선 등 13개 카테고리를 ESP32 위에서 클라우드 없이 실행
- **자가 학습 SNN**: 스파이킹 신경망(Spiking Neural Network)이 30초 이내에 새 환경에 적응, Ed25519 위트니스 체인으로 측정값 암호 증명

---

### 사용 시나리오

- **요양원·병원**: 낙상 알림, 수면 중 호흡 모니터링 — 웨어러블 착용 거부 환자에게 적합
- **스마트 빌딩**: 실제 재실 여부 기반 HVAC·조명 자동 제어로 에너지 15~30% 절감
- **리테일**: GDPR 카메라 규제 없이 고객 체류 히트맵·대기열 길이 실시간 측정
- **수색·구조(WiFi-Mat)**: 30cm 콘크리트 투과, 잔해 속 생존자 호흡 신호 감지
- **스마트 홈**: $8짜리 ESP32-S3 노드 2~3개로 벽 너머 방별 존재 감지 및 자동화 트리거

---

### 기술 스택

| 항목 | 내용 |
|------|------|
| 언어 | Rust 1.85+ (`no_std`, `wasm32-unknown-unknown`) |
| 펌웨어 | ESP32-S3 전용 (ESP32-C3·초기 ESP32 미지원 — 단일 코어 불가) |
| 런타임 | WASM3(MCU), Docker 멀티아치(amd64/arm64) |
| AI 백본 | RuVector(어텐션·그래프 압축), Cognitum Seed(kNN·벡터 스토어) |
| 신호처리 | Hampel 필터, SpotFi, BVP, 스펙트로그램, 6채널 TDM 멀티스태틱 퓨전 |
| 테스트 | 1,463개 통과, 엣지 모듈 609개 |
| 배포 옵션 | Docker(시뮬레이션), ESP32 단독($9), Cognitum Seed 풀 스택($140) |

---

### 주목 이유

2026년 5월 기준 **55,943 stars**로 급격히 주목받는 배경에는 세 가지 트렌드가 맞물린다. 첫째, GDPR·HIPAA 등 영상 프라이버시 규제 강화로 카메라 대체 솔루션 수요가 폭발적으로 증가했다. 둘째, ESP32-S3($8~9)의 보급으로 WiFi CSI 기반 센싱의 진입 장벽이 연구실 밖으로 크게 낮아졌다. 셋째, Carnegie Mellon의 원조 DensePose From WiFi 논문(2022)이 학계 화제를 모은 이후 처음으로 실용 수준의 오픈소스 구현체가 등장했다는 점이 커뮤니티의 폭발적 관심을 끌었다.

---

### 실용성 평가

**Beta 소프트웨어**로, 즉시 프로덕션 투입에는 주의가 필요하다.

- **긍정적**: Docker 이미지 하나로 시뮬레이션 즉시 실행 가능, 하드웨어 없이도 파이프라인 검증 가능
- **주의점 1 — 정확도**: 카메라 없는 학습의 자세 추정 정확도는 PCK@20 약 2.5%에 불과. 카메라 감독 학습 목표(PCK@20 35%+)는 데이터 수집·평가 단계가 아직 미완료
- **주의점 2 — 하드웨어 제약**: ESP32-C3·원본 ESP32 미지원. 단일 노드의 공간 해상도 제한으로 2노드 이상 권장
- **주의점 3 — API 안정성**: 펌웨어·API 모두 변경 가능성 명시, 장기 프로젝트 도입 시 버전 고정 필수

기술 데모·연구·PoC 목적으로는 즉시 활용 가능하며, 의료·산업 프로덕션 환경에는 정확도 파이프라인 완성 후 재평가를 권장한다.

---

## 5. [flipped-aurora/gin-vue-admin](https://github.com/flipped-aurora/gin-vue-admin)

> 🚀Vite+Vue3+Gin拥有AI辅助的基础开发平台，企业级业务AI+开发解决方案，内置mcp辅助服务，内置skills管理，支持TS和JS混用。它集成了JWT鉴权、权限管理、动态路由、显隐可控组件、分页封装、多点登录拦截、资源权限、上传下载、代码生成器、表单生成器和可配置的导入导出等开发必备功能。

- **Stars**: 24,673
- **Language**: Go
- **Topics**: admin, ai, casbin, claw, element-ui, gin, gin-admin, gin-vue-admin, go, go-admin, golang, gorm, i18n, jwt, mcp, skills, vibecoding, vue, vue-admin, vue3
- **License**: Apache-2.0

### 한줄 요약
Go(Gin) 백엔드와 Vue 3 프론트엔드를 결합한 풀스택 엔터프라이즈 어드민 플랫폼으로, AI 보조 코드 생성과 MCP 통합을 특징으로 하는 개발 기반 프레임워크.

---

### 주요 기능
- **코드 생성기**: AI가 데이터 구조를 설계하면 1분 안에 프론트엔드·백엔드 CRUD 코드를 자동 생성
- **권한 관리**: JWT 인증 + Casbin 기반의 세밀한 역할(Role)/API/메뉴 3단계 권한 제어
- **동적 라우팅 및 메뉴**: 역할별로 런타임에 사이드바 메뉴와 라우트가 자동 재구성
- **MCP 통합**: AI 편집기(Cursor 등)와 연동되는 내장 MCP 서버로 자연어 기반 백오피스 조작 지원
- **표단/폼 생성기**: Variant Form 기반 드래그앤드롭 폼 빌더와 파일 분할 업로드(청크 업로드) 내장

---

### 사용 시나리오
- **중소 규모 SaaS 백오피스**: 회원·콘텐츠·주문 관리 어드민을 단기간에 구축해야 할 때 보일러플레이트로 활용
- **ERP/내부 관리 시스템**: Casbin 정책 기반 다중 부서 권한 분리가 필요한 기업 내부 도구
- **AI 드리븐 개발(Vibe Coding)**: Cursor/Claude 같은 AI 편집기와 MCP로 연결해 "사용자 테이블 만들어줘" 수준의 자연어 명령으로 어드민 화면까지 완성
- **학습용 풀스택 레퍼런스**: Go + Vue 3 아키텍처, RBAC 구현, Swagger 문서화 등을 실전 코드로 학습하려는 개발자

---

### 기술 스택
| 영역 | 선택 |
|------|------|
| 백엔드 언어 | Go 1.22+ |
| 웹 프레임워크 | Gin 1.9.1 |
| ORM | GORM 1.25.2 (MySQL 5.7+ InnoDB) |
| 캐시 | Redis (다중 로그인 제한, JWT 블랙리스트) |
| 권한 | JWT + Casbin |
| 프론트엔드 | Vue 3.3.4 + Vite + Element Plus 2.3.8 |
| 상태관리 | Pinia (Vuex 대체) |
| 설정/로그 | Viper + fsnotify (YAML 핫리로드) + Zap |
| API 문서 | Swagger (swaggo/swag) |
| AI 연동 | 내장 MCP 서버, Skills 관리 |

아키텍처는 전형적인 계층형(api → service → model) 구조이며, TS/JS 혼용을 공식 지원한다.

---

### 주목 이유
2025년 MCP(Model Context Protocol) 생태계 확산과 맞물려 **AI 편집기와 직접 연동되는 어드민 프레임워크**라는 포지셔닝이 주목받고 있다. 토픽에 `vibecoding`, `mcp`, `skills`가 추가된 것은 최근 업데이트 방향을 상징적으로 보여준다. GitHub Stars **24,673개**로 중화권 Go 생태계에서 사실상 표준 어드민 스캐폴딩 위치를 차지하고 있으며, Trendshift 랭킹에도 이름을 올리고 있다. "AI가 구조를 설계 → 코드 자동 생성 → 권한 자동 배정"이라는 워크플로가 Vibe Coding 트렌드와 정확히 부합한다.

---

### 실용성 평가
**성숙도**: 높음. 수년간 운영된 프로젝트로 온라인 데모(`demo.gin-vue-admin.com`), 공식 문서, Bilibili 강의 영상까지 풀 세트 지원.

**즉시 사용 가능 여부**: 로컬 기동은 `go run .` + `npm run serve` 수준으로 낮은 진입 장벽. 단, Go 1.22와 Node 18.16 이상 환경 필요.

**주의점**:
- 상업적 이용 시 Apache 2.0 준수 + **저작권 표기 의무**. 저작권 제거는 별도 유료 라이선스 구매 필요
- 무료 기술 지원 없음(유료 지원만 제공)
- 플러그인 마켓(`plugin.gin-vue-admin.com`) 생태계가 있으나 유료 플러그인 다수
- MCP/AI 기능은 최신 추가분이라 프로덕션 안정성 검증이 더 필요할 수 있음

---
