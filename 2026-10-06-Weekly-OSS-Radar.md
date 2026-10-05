# Weekly OSS Radar - 2026-10-06

> Auto-generated on 2026-10-06 05:02 KST

---

## 1. [shadcn-ui/ui](https://github.com/shadcn-ui/ui)

> Composable, accessible components with thoughtful defaults. Build your own component library with code you can customize, extend, and make your own.

- **Stars**: 125,158
- **Language**: TypeScript
- **Topics**: ai, base-ui, components, gen-ui, generative-ai, generative-ui, laravel, nextjs, radix-ui, react, react-aria, react-aria-components, shadcn, tailwindcss, tanstack, ui, vite
- **License**: MIT

### 한줄 요약
shadcn/ui는 npm 패키지로 설치하는 방식이 아니라, 접근성 좋고 커스터마이즈하기 쉬운 React 컴포넌트 코드를 프로젝트에 직접 복사해 쓰는 오픈소스 컴포넌트 컬렉션입니다. 이 코드를 바탕으로 자신만의 컴포넌트 라이브러리를 만들 수 있습니다.

### 주요 기능
- **Open Code 방식**: 컴포넌트 소스를 프로젝트에 직접 가져와 자유롭게 수정·확장할 수 있습니다.
- **접근성 중심 설계**: Radix UI, Base UI, React Aria 등 헤드리스 프리미티브를 기반으로 합니다.
- **Tailwind CSS 스타일링**: 합리적인 기본값을 제공하며 테마 변경이 쉽습니다.
- **다양한 프레임워크 지원**: Next.js, Vite, TanStack, Laravel 등에서 사용할 수 있습니다.
- **AI·Generative UI 연계**: `ai`, `gen-ui`, `generative-ui` 토픽이 보여 주듯 AI가 UI를 생성하는 흐름에 맞춰져 있습니다.

### 사용 시나리오
- 사내 디자인 시스템을 빠르게 구축할 때
- 스타트업 MVP나 대시보드, 어드민 UI를 단기간에 만들 때
- 외부 라이브러리 종속 없이 UI 코드를 완전히 소유하고 싶을 때
- AI 코딩 도구가 일관된 컴포넌트를 생성하도록 기반 코드로 활용할 때

### 기술 스택
- 언어는 TypeScript이고, 라이선스는 MIT입니다.
- React와 Tailwind CSS를 사용하며, 프리미티브는 Radix UI, Base UI, React Aria 중에서 고를 수 있습니다.
- 문서 사이트는 `apps/v4`에 있는 모노레포 구조로 보입니다.
- CLI로 컴포넌트를 추가하는 레지스트리 방식을 쓰는 것으로 추정됩니다. 다만 제공된 README에는 이 내용이 없습니다.

### 주목 이유
Star가 125,158개로 오픈소스 UI 프로젝트 중 최상위권입니다. "라이브러리가 아니라 코드를 소유한다"는 철학이 널리 퍼졌고, 여러 프리미티브 라이브러리와 프레임워크를 지원하게 되면서 사용 범위가 넓어졌습니다. 또한 Generative UI와 AI 코딩 에이전트가 널리 쓰이면서, 소스가 열려 있어 AI가 다루기 쉬운 구조가 주목받는 것으로 보입니다.

### 실용성 평가
- **즉시 사용 가능**: 문서(https://ui.shadcn.com/docs)가 잘 갖춰져 있고 MIT 라이선스라 상업적으로도 쓸 수 있어 성숙도가 높습니다.
- **주의점**: 코드를 복사해 쓰는 방식이라 업스트림 업데이트를 직접 반영해야 하고, 커스터마이즈가 늘수록 유지보수 부담이 커집니다.
- Tailwind와 React 지식이 필요합니다.
- 제공된 README는 매우 간략하므로 세부 기능은 공식 문서에서 확인해야 합니다.

---

## 2. [boykopovar/AnyPS5](https://github.com/boykopovar/AnyPS5)

> Tool for automatic PS5 executables porting to Linux and Windows

- **Stars**: 4,804
- **Language**: C++
- **Topics**: anyps5, dynamic-library, game-porting, ps5, ps5-tools, spir-v, vulkan
- **License**: GPL-2.0

### 한줄 요약
AnyPS5는 PS5 실행 파일을 에뮬레이션이나 별도 런타임 프로세스 없이 Linux와 Windows 네이티브 형식으로 자동 포팅하는 C++ 기반 도구입니다(GPL-2.0, star 4,804).

### 주요 기능
- **Relinker**: PS5 실행 파일을 대상 OS의 네이티브 실행 형식으로 변환합니다.
- **시스템 PRX 라이브러리 구현**: `core/libs/prx`에 PS5 시스템 라이브러리를 직접 구현해 동적 링크로 연결합니다.
- **셰이더 리컴파일러**: PS5 셰이더를 SPIR-V로 변환하고, 빌드 옵션 `ANYPS5_ENABLE_SPIRV_TOOLS`를 켜면 SPIRV-Tools로 검증합니다.
- **입력 매핑**: SDL 게임 컨트롤러(아날로그 스틱·트리거 포함)를 지원하고, `anyps5-input.ini`로 키보드·마우스를 설정할 수 있습니다.
- **엄격한 오류 처리**: 미지원·예외 상태는 `std::runtime_error`를 던지고 `what()`을 stderr에 출력한 뒤 종료합니다.

### 사용 시나리오
- 합법적으로 확보한 PS5 바이너리를 PC에서 직접 실행해 보려는 상호운용성·연구·보존 목적에 맞습니다.
- 콘솔 시스템 라이브러리나 GPU 셰이더 변환을 연구하는 개발자가 구조를 참고할 수 있습니다.
- 호환성 목록(`docs/user/COMPATIBILITY.md`)에서 검증된 게임을 확인하고 시도해 볼 수 있습니다.

### 기술 스택
- 언어는 C++이고 토픽에 Vulkan, SPIR-V, dynamic-library가 포함됩니다.
- 구조는 에뮬레이터식 가상화 대신 relinker와 네이티브 PRX 구현을 결합한 방식입니다.
- 렌더링은 Vulkan 계열이며 입력 처리는 SDL을 사용합니다.
- 서드파티로 SPIRV-Tools가 포함됩니다.

### 주목 이유
PS5 에뮬레이션은 아직 초기 단계인데, 이 프로젝트는 에뮬레이션 대신 정적·동적 링크 기반 포팅이라는 다른 접근을 택했습니다. 이 점이 주목받아 star 4,800개 가까이 모였습니다. Dreaming Sarah(2D 플랫포머)가 GTX 1050 Ti / i5-7500 환경에서 60fps로 안정 동작한다는 구체적인 결과도 관심을 키웠습니다. 라이브러리와 셰이더 진행률을 보여주는 배지와 진행 지도도 공개되어 있습니다.

### 실용성 평가
- 일반 사용자가 쓰기에는 아직 이릅니다. 시스템 라이브러리 구현률은 현재 프로젝트가 아는 함수 기준이며, 호환 게임도 제한적입니다.
- 미지원 상태를 만나면 곧바로 종료되므로 안정성은 낮습니다.
- 기술 부채 문서(`TechnicalDebt.md`)가 따로 있어 성숙도는 초기 단계입니다.
- 저작권 있는 소프트웨어나 펌웨어는 포함하지 않으므로, 바이너리는 사용자가 합법적으로 준비해야 합니다.
- GPL-2.0 단독 라이선스이므로 파생물 배포 시 조건을 확인해야 합니다.

---

## 3. [tester-army/e2e](https://github.com/tester-army/e2e)

> Next generation e2e testing framework for web and mobile apps.

- **Stars**: 4,493
- **Language**: TypeScript
- **Topics**: e2e, e2e-testing, end-to-end-testing, mobile, mobile-testing, playwright, web
- **License**: Apache-2.0

### 한줄 요약
**tester-army/e2e**는 자연어로 목표를 설명하면 AI 에이전트가 앱을 직접 조작하고, 같은 테스트 안에서 locator와 assertion으로 결과를 검증하는 웹·모바일용 차세대 E2E 테스트 프레임워크입니다.

### 주요 기능
- **자연어 에이전트 스텝**: `agent.act()`와 `agent.assert()`로 "Pro 플랜으로 업그레이드" 같은 목표를 기술합니다.
- **기록·재생(replay)**: 이후 assertion이 검증한 에이전트 스텝은 동작이 기록됩니다. 앱이 바뀌기 전까지 다음 실행에서는 모델 호출 없이 재생됩니다.
- **웹·모바일 통합 지원**: Chromium, Firefox, WebKit(Playwright 기반)과 iOS/Android 시뮬레이터·에뮬레이터(agent-device 기반)를 지원합니다.
- **유연한 모델 선택**: 구독, API key, 로컬 모델을 사용할 수 있습니다. 에이전트 스텝이 없는 테스트는 모델이 필요 없습니다.
- **CI 연동**: `@e2e-dev/github` 리포터가 PR 코멘트로 결과를 게시하고, Kernel·EAS 호스팅 환경도 지원합니다.

### 사용 시나리오
결제·온보딩처럼 UI가 자주 바뀌는 흐름을 셀렉터 유지보수 부담 없이 테스트할 때 유용합니다. PR마다 웹과 모바일 회귀 테스트를 돌리거나, 비개발자도 읽기 쉬운 시나리오 기반 QA를 구축하는 경우에도 쓸 수 있습니다. Vite, Next.js, Expo, SwiftUI 예제가 `examples/`에 있습니다.

### 기술 스택
- 언어: TypeScript, 라이선스: Apache-2.0
- npm 모노레포: `e2e`(SDK·러너·CLI), `@e2e-dev/web`, `@e2e-dev/mobile`, `@e2e-dev/github`, `@e2e-dev/kernel`, `@e2e-dev/eas`, `@e2e-dev/decision`
- 엔진 플러그인 구조이며, 제한된 의미 기반 액션·assertion을 위한 decision-model executor를 둡니다.
- 문서가 npm 패키지에 포함되어 코딩 에이전트가 오프라인으로 읽을 수 있습니다.

### 주목 이유
Star 4,493개로 GitHub Trending(오늘의 레포)에 올랐습니다. AI 에이전트 기반 테스트가 확산되는 흐름 속에서, 매번 LLM을 호출하는 방식의 비용과 불안정성을 "기록 후 재생"으로 줄였다는 점이 차별점입니다. Playwright 생태계와 모바일을 하나의 API로 묶은 점도 주목받는 요인입니다.

### 실용성 평가
`npx e2e init` 한 번으로 설정과 예제 테스트가 생성되어 시작이 쉽습니다. 다만 README에 따르면 **1.0 이전의 활발한 개발 단계**라서 마이너 릴리스 사이에 API와 설정이 바뀔 수 있으니, 핵심 프로덕션 파이프라인에 도입할 때는 버전을 고정하는 것이 좋습니다. 익명 텔레메트리가 기본으로 켜져 있어, 필요하면 `npx e2e telemetry disable` 또는 `E2E_TELEMETRY_DISABLED=1`로 끄세요. 에이전트 스텝은 모델 비용과 비결정성이 따를 수 있으므로 재생 캐시가 얼마나 안정적인지 먼저 검증해 보길 권합니다.

---

## 4. [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym)

> Self-hosted gym & body-weight tracker — plan routines, log workouts (supersets, warm-ups, cardio), see which muscles are trained, fatigued or detrained, import from FitNotes/Strong/Hevy, passkey login. Your data, your server.

- **Stars**: 4,013
- **Language**: JavaScript
- **Topics**: bodyweight, docker, fitness, fitness-tracker, gym, health, mcp, nodejs, passkeys, progressive-web-applications, pwa, react, self-hosted, self-hosting, vite, webauthn, weightlifting, workout-tracker
- **License**: AGPL-3.0

### 한줄 요약
**openGym**은 운동 루틴 계획, 세트 기록, 체중 추적을 자체 서버에서 운영할 수 있는 셀프호스팅 방식의 헬스 트래커로, 패스키 로그인과 `docker compose up` 한 번으로 설치됩니다. 데이터는 사용자가 직접 관리합니다.

### 주요 기능
- **루틴 계획**: 요일별 루틴을 짜고, 애니메이션 시연이 있는 **1,324개** 운동 라이브러리를 쓰며, 슈퍼세트·웜업·드롭세트·디로드를 지원합니다.
- **가이드 세션**: 지난번 중량을 자동 입력하고 휴식 타이머와 PR 감지를 제공하며, 플레이트 계산도 해 줍니다.
- **진행 규칙**: 선형, Greyskull LP, 이중 점진 방식을 지원하고 추정 1RM과 근육 맵(볼륨·회복·미훈련)을 보여 줍니다.
- **데이터 이전**: FitNotes, Strong, Hevy, Apple Health에서 가져오고 JSON으로 내보냅니다.
- **선택 기능**: AI 코치(Anthropic, OpenAI, Gemini, Ollama 등)와 읽기 전용 MCP 서버를 제공합니다. 둘 다 기본값은 꺼짐입니다.

### 사용 시나리오
구독형 앱과 데이터 종속에서 벗어나고 싶은 사용자가 홈서버나 NAS에 올려 폰 PWA로 쓰는 경우에 적합합니다. 기존 Strong/Hevy 기록을 옮겨 오거나, Claude Desktop이 MCP로 훈련 기록을 분석하게 하는 용도로도 쓸 수 있습니다. 서버 없이 쓰려면 Android APK를 설치하면 됩니다.

### 기술 스택
- **프론트엔드**: React 19, Vite, React Router, Zustand
- **백엔드**: 순수 `node:http`, 의존성 2개(`@simplewebauthn/server`, `web-push`), 저장소는 JSON 파일
- **배포**: nginx 웹 컨테이너가 `/api`를 프록시하며, amd64/arm64 이미지를 제공합니다.
- **모바일**: Capacitor로 Android 앱을 빌드합니다.
- **동기화**: 리비전 기반 동기화이며, 충돌 시 409 응답 후 병합합니다.
- **언어**: 17개 언어를 지원합니다.

### 주목 이유
**4,013 star**를 얻었고, 약 2주 단위로 릴리스하며 로드맵(v1.3.10~v1.4.x)이 활발합니다. 셀프호스팅과 프라이버시 선호, 구독 피로감, AI 코치와 MCP 연동 흐름에 맞습니다. Claude Code로 개발했다고 투명하게 밝힌 점도 화제가 됩니다. 라이선스는 **AGPL-3.0**입니다.

### 실용성 평가
Docker로 바로 배포할 수 있고 문서(FAQ, HTTPS, Kubernetes 가이드)와 CI 테스트가 충실해 개인 사용에는 성숙도가 높습니다. 주의할 점은 다음과 같습니다.
- 패스키를 쓰려면 HTTPS 도메인이 필요하고, `RP_ID`/`ORIGIN` 불일치가 가장 흔한 로그인 문제입니다.
- 저장소가 JSON 파일이라 대규모 사용에는 한계가 있으며, v1.4.0에서 DB 전환과 호환성 단절이 예정되어 있습니다.
- 운동 미디어(약 140MB)는 AGPL 대상이 아니고 권리 관계에 분쟁이 있습니다.
- iOS는 PWA로만 쓸 수 있습니다.

---

## 5. [M-Abozaid/esp32-c3-adblock](https://github.com/M-Abozaid/esp32-c3-adblock)

> Pi-hole-class DNS ad-blocker on a $2 ESP32-C3 (no PSRAM): 537k domains as 40-bit FNV-1a hashes in flash, binary-searched. UDP DNS sinkhole + web dashboard. https://youtube.com/shorts/RaxszOUMi8E?feature=share

- **Stars**: 1,266
- **Language**: C++
- **Topics**: adblocker, arduino, dns, dns-sinkhole, esp32, esp32-c3, iot, pi-hole, platformio
- **License**: MIT

### 한줄 요약
**M-Abozaid/esp32-c3-adblock**은 약 $2짜리 ESP32-C3(PSRAM 없음) 위에서 동작하는 Pi-hole 방식의 DNS 광고 차단기로, 차단 목록을 40-bit FNV-1a 해시로 flash에 저장하고 이진 탐색으로 조회합니다.

### 주요 기능
- **hash-in-flash 차단**: 도메인 문자열 대신 5바이트 해시를 정렬해 flash에 저장합니다. 141k 도메인이 0.67 MB를 차지하고 RAM은 약 50 KB만 씁니다. 조회는 flash 읽기 약 18회, WiFi RTT를 포함해 약 10 ms입니다.
- **UDP DNS sinkhole**: 차단 도메인과 그 서브도메인에는 `0.0.0.0`을 응답합니다. 나머지는 upstream resolver로 포워딩합니다.
- **웹 대시보드**: 클라이언트별 차단/허용 통계를 보여 주고, 클라이언트 ban과 커스텀 도메인 추가를 지원합니다. `c3adblock.local`(mDNS)로 접속합니다.
- **OTA 업데이트**: 펌웨어와 블록리스트를 WiFi로 갱신합니다. GitHub Actions가 매주 월요일 기본 리스트를 재빌드해 배포하므로, URL을 한 번 지정해 두면 자동 갱신됩니다.
- **Captive portal WiFi 설정**: 재플래시 없이 폰으로 WiFi를 설정할 수 있습니다.

### 사용 시나리오
- 공유기 뒷면 USB 포트에 꽂아 두고 집 전체의 보조 DNS로 사용합니다.
- 저가 IoT 하드웨어로 광고·트래커를 차단하는 홈 네트워크 구성에 적합합니다.
- 해시 기반 메모리 최적화 기법을 배우려는 임베디드 개발자에게 참고가 됩니다.

### 기술 스택
- 언어는 C++(Arduino 프레임워크)이고, 빌드는 PlatformIO로 합니다.
- 블록리스트 빌드는 Python 스크립트(`build_blocklist.py`)가 담당합니다. hosts, 도메인 목록, AdGuard 규칙 형식을 지원합니다.
- 보안은 HTTP Basic Auth, `X-Requested-With` 헤더 기반 CSRF 방어, OTA 비밀번호로 구성했습니다.
- 라이선스는 MIT, star는 1,266개입니다.

### 주목 이유
Tom's Hardware, XDA Developers, Korben 등에 소개되며 화제가 됐습니다. "537k 도메인을 50 KB RAM으로 처리한다"는 점이 핵심 이유입니다. 비싼 PSRAM이 없어도 된다는 접근이 임베디드·셀프호스팅 커뮤니티의 관심을 끌었습니다. 40-bit 해시는 collision을 억제하면서 flash를 절약하는 절충점입니다. 537k 규모에서 collision은 1건입니다.

### 실용성 평가
- C3 SuperMini에서 테스트됐고, 일반 ESP32도 빌드는 되지만 컴파일만 검증됐습니다.
- 4 MB flash에서는 펌웨어 OTA와 블록리스트가 용량을 나눠 씁니다. OTA를 쓰면 최대 약 250k 도메인이고, 537k 리스트는 OTA 없이 단일 앱 파티션에서만 가능합니다.
- `secrets.h`의 `WEB_PASS`와 `OTA_PASS`는 반드시 직접 설정해야 합니다. HTTP 평문이라 LAN 내 스니핑에는 취약합니다.
- 조회가 flash 읽기 약 18회라 처리량은 제한적입니다. 이는 로드맵의 prefix index로 개선할 예정입니다. DHCP 서버 기능도 아직 없습니다.
- 가정용 보조 DNS로는 즉시 쓸 만하지만, 대규모 환경에는 부적합합니다.

---
