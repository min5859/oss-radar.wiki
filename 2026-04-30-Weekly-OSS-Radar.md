# Weekly OSS Radar - 2026-04-30

> Auto-generated on 2026-04-30 14:21 KST

---

## 1. [soxoj/maigret](https://github.com/soxoj/maigret)

> 🕵️‍♂️ Collect a dossier on a person by username from 3000+ sites

- **Stars**: 20,385
- **Language**: Python
- **Topics**: blueteam, cli, cybersecurity, identification, infosec, investigation, namechecker, open-source, osint, osint-framework, osint-python, pentesting, python, python3, reconnaissance, redteam, scraping, sherlock, social-network, socmint
- **License**: MIT

### 한줄 요약
사용자명 하나만으로 3,000개 이상의 사이트에서 계정을 탐색하고 프로필 정보를 자동 수집하는 OSINT 도구.

---

### 주요 기능
- **3,000+ 사이트 동시 탐색**: 기본 실행 시 트래픽 상위 500개 사이트 검색, `-a` 옵션으로 전체 스캔 가능
- **재귀적 검색**: 발견된 계정 페이지에서 다른 사용자명/ID를 추출해 연쇄적으로 검색 수행
- **다양한 출력 포맷**: HTML, PDF, XMind, JSON(ndjson/simple), CSV, TXT, D3 인터랙티브 그래프 지원
- **블록 우회**: CAPTCHA, 검열, WAF 차단을 감지하고 부분적으로 우회; Tor/I2P/프록시 라우팅 지원
- **내장 웹 UI**: 결과를 그래프로 시각화하는 웹 인터페이스 및 Python 라이브러리로 임베딩 가능

---

### 사용 시나리오
- **보안 감사/침투 테스트**: 대상 인물의 온라인 발자국(digital footprint)을 레드팀 정찰 단계에서 파악
- **블루팀 방어**: 조직 구성원의 노출된 계정 현황을 점검해 소셜 엔지니어링 공격 위험도 평가
- **저널리즘·독립 조사**: 공인 또는 사기 피의자의 SNS 계정 연결망 파악
- **사이버범죄 수사 지원**: 범죄자의 닉네임 재사용 패턴 추적 (Social Links Crimewall 등 상용 도구도 Maigret 기반)

---

### 기술 스택
- **언어**: Python 3.10+
- **주요 의존성**: 비동기(async) 아키텍처 기반으로 대량 HTTP 요청 처리, `socid_extractor` 라이브러리로 프로필 데이터 추출
- **배포 방식**: PyPI 패키지, Docker 이미지(`CLI` / `web` 두 가지 variant), Windows 단독 실행 EXE, Google Cloud Shell/Colab/Replit 클라우드 환경 지원
- **사이트 DB**: GitHub에서 24시간 주기로 자동 업데이트, 오프라인 시 내장 DB 폴백
- **라이선스**: MIT (상업적 이용 무제한, 단 상용 daily-updated DB는 별도 유료)

---

### 주목 이유
Stars **20,385개**로 OSINT 도구 중 최상위권에 위치하며, `sherlock`의 후계 격으로 평가받는 프로젝트다. 2025~2026년 들어 AI 기반 신원 추적 우려가 커지면서 방어적 OSINT 도구에 대한 관심이 함께 증가했고, 특히 API 키 없이도 즉시 실행 가능한 점이 보안 연구자 커뮤니티에서 꾸준히 공유되고 있다. Telegram 봇(`@maigret_search_bot`)으로 설치 없이 시연 가능해 진입 장벽이 낮다는 점도 확산 요인이다.

---

### 실용성 평가
- **즉시 사용 가능**: `pip install maigret && maigret 사용자명` 두 줄로 바로 실행 가능, 성숙도 높음
- **성숙도**: 다수의 상용 OSINT 플랫폼이 실제로 채택한 검증된 프로젝트
- **주의점**: 사이트별 차단 정책 변경으로 간헐적 403/타임아웃 발생 (TROUBLESHOOTING.md 참고 권장); GDPR·CCPA 등 개인정보보호법 적용 여부를 반드시 확인해야 하며, 무단 타인 추적에 사용 시 법적 책임은 사용자에게 있음

---

## 2. [iv-org/invidious](https://github.com/iv-org/invidious)

> Invidious is an alternative front-end to YouTube

- **Stars**: 19,470
- **Language**: Crystal
- **Topics**: agplv3, hacktoberfest, invidious, libre, video, watch, youtube, youtube-video
- **License**: AGPL-3.0

### 한줄 요약
Invidious는 YouTube의 오픈소스 대체 프론트엔드로, 광고·추적 없이 영상을 시청할 수 있는 자기 호스팅 가능한 웹 애플리케이션이다.

---

### 주요 기능
- **광고·추적 완전 차단**: Google 공식 API를 사용하지 않으며, JavaScript 없이도 동작하여 추적 스크립트 자체가 실행되지 않음
- **Google 계정 독립 구독 관리**: YouTube 계정 없이 채널 구독·알림을 자체 계정으로 관리하고, YouTube/NewPipe/FreeTube와 구독·시청 기록을 상호 import/export 가능
- **오디오 전용 모드**: 모바일 백그라운드 재생 지원으로 팟캐스트·음악 청취 용도로 활용 가능
- **개발자 API 제공**: 서드파티 앱이 Invidious를 백엔드로 활용할 수 있는 공개 REST API 존재
- **다국어 지원 및 커스터마이징**: Weblate 기반 커뮤니티 번역, 라이트/다크 테마, 홈페이지 커스터마이징 지원

---

### 사용 시나리오
- **개인 프라이버시 강화**: Google의 시청 이력 수집을 원하지 않는 사용자가 공개 인스턴스를 통해 즉시 사용
- **자기 호스팅 환경**: 가정용 서버나 VPS에 직접 배포하여 가족·소규모 커뮤니티용 YouTube 프록시로 운영
- **네트워크 제한 우회**: YouTube 접근이 제한된 환경에서 Invidious 인스턴스를 통해 콘텐츠 접근
- **앱 개발**: 공개 API를 활용하여 YouTube 데이터를 소비하는 모바일·데스크톱 앱 개발 (Yattee, FreeTube 등이 실제로 활용 중)

---

### 기술 스택
- **언어**: Crystal (Ruby 문법과 유사한 컴파일형 언어, 고성능·저메모리 특성)
- **라이선스**: AGPLv3 (자기 호스팅 시에도 소스 공개 의무)
- **아키텍처**: Google 공식 YouTube API를 우회하는 자체 스크래핑 레이어 + PostgreSQL 백엔드
- **배포**: Docker Compose 기반 설치 지원, 공개 인스턴스 목록(instances.invidious.io) 운영
- **CI**: GitHub Actions 기반 자동 빌드·테스트

---

### 주목 이유
2025~2026년 들어 Google의 YouTube 광고 차단기 탄압 강화와 함께 프라이버시 친화적 대안에 대한 수요가 급증하고 있다. YouTube Premium 가격 인상 및 광고 스킵 불가 정책 확대가 맞물리면서, Invidious는 Star 19,470개를 보유한 대표적인 대안으로 재조명받고 있다. 또한 "Humane Tech" 운동과 탈중앙화 인터넷(Fediverse) 트렌드와도 궤를 같이하며 지속적인 커뮤니티 성장세를 보인다.

---

### 실용성 평가
- **즉시 사용 가능성**: 공개 인스턴스(instances.invidious.io)를 통해 설치 없이 바로 사용 가능하며, Privacy Redirect 브라우저 확장과 연동하면 YouTube URL이 자동으로 리다이렉트됨
- **성숙도**: 수년간 활발히 유지보수된 프로젝트로, 커뮤니티 번역·서드파티 앱 생태계가 형성된 성숙 단계
- **주의점**: Google이 주기적으로 YouTube 내부 API 구조를 변경할 경우 일시적으로 동작 불능 상태가 발생할 수 있음. 자기 호스팅 시 Crystal 런타임 및 PostgreSQL 관리 지식 필요. AGPLv3 라이선스이므로 상업적 활용 시 소스 공개 의무 확인 필수.

---

## 3. [lukilabs/craft-agents-oss](https://github.com/lukilabs/craft-agents-oss)

- **Stars**: 5,407
- **Language**: TypeScript
- **License**: Apache-2.0

### 한줄 요약
**Craft Agents**는 Claude Agent SDK를 기반으로 한 멀티 LLM 데스크톱 AI 에이전트 앱으로, MCP 서버·REST API·로컬 파일 연동과 세션 관리를 하나의 GUI에서 제공한다.

---

### 주요 기능
- **멀티세션 인박스**: 세션을 Todo → In Progress → Needs Review → Done 워크플로로 관리하며, 플래그 지정·아카이브 기능 포함
- **소스 연결 자동화**: "add Linear as a source"처럼 자연어 한 줄로 MCP 서버·REST API·로컬 파일시스템을 설정(설정 파일 없이 에이전트가 직접 처리)
- **멀티 LLM 지원**: Anthropic(Claude), Google AI Studio(Gemini), ChatGPT Plus(Codex OAuth), GitHub Copilot, OpenRouter, Ollama 등 동시 연결 가능
- **이벤트 기반 자동화(Automations)**: cron 스케줄, 레이블 변경, 세션 상태 전환 등 다양한 이벤트로 에이전트 세션을 자동 트리거
- **헤드리스 서버 모드**: 원격 Linux VPS에서 서버를 띄우고 데스크톱 앱을 씬 클라이언트로 연결—장시간 작업을 여러 기기에서 공유

---

### 사용 시나리오
- 매일 오전 9시 GitHub 이슈를 자동 집계하고 요약 세션을 생성하는 **데일리 스탠드업 자동화**
- 슬랙·Linear·Gmail 등 여러 서비스를 단일 UI에서 에이전트가 동시 참조하는 **크로스 서비스 리서치**
- 강력한 VPS에서 무거운 코드 분석을 돌리면서 노트북에서는 UI만 보는 **원격 컴퓨팅 워크플로**
- OpenAPI 스펙이나 스크린샷을 붙여넣으면 에이전트가 설정하는 **커스텀 API 빠른 연동**

---

### 기술 스택
- **언어**: TypeScript (전체)
- **런타임**: Bun
- **데스크톱**: Electron + React (Vite + shadcn/ui + Tailwind CSS v4)
- **AI 백엔드**: `@anthropic-ai/claude-agent-sdk` (Claude/Anthropic 계열) + Pi SDK (Google·OpenAI·Copilot 계열) 이중 구조
- **빌드**: esbuild(메인 프로세스) + Vite(렌더러)
- **보안**: AES-256-GCM 암호화 크리덴셜 파일 저장, 로컬 MCP 서브프로세스 환경변수 격리
- **아키텍처**: `apps/` (CLI, Electron) + `packages/core`, `packages/shared` 모노레포

---

### 주목 이유
Anthropic이 Claude Agent SDK를 공개한 직후 등장한 가장 완성도 높은 오픈소스 GUI 클라이언트 중 하나다. CLI 중심의 Claude Code와 달리 **비개발자도 진입 가능한 데스크톱 앱 형태**이며, craft.do 팀이 "Craft Agents로만 Craft Agents를 개발한다"고 밝혀 에이전트 네이티브 워크플로의 실현 가능성을 실증하고 있어 커뮤니티의 관심이 집중됐다. 5,407 stars를 단기간에 획득했다.

---

### 실용성 평가
- **즉시 사용 가능성**: macOS/Linux 원라인 설치(`curl ... | bash`) 또는 소스 빌드 모두 지원. Anthropic API 키만 있으면 바로 시작 가능
- **성숙도**: 프로덕션 팀이 내부 도구로 이미 사용 중이며 Google OAuth 셋업, TLS 지원, Docker 이미지, 21단계 통합 테스트 등 운영 레벨 기능이 갖춰져 있음
- **주의점**: Slack·Microsoft OAuth는 빌드 시 `.env`로 직접 Client ID/Secret을 주입해야 해 셀프호스팅 시 추가 설정 필요. Google OAuth도 사용자가 직접 GCP 프로젝트를 생성해야 함. "Craft"·"Craft Agents"는 Craft Docs Ltd 트레이드마크여서 상업적 리브랜딩 불가

---

## 4. [ComposioHQ/awesome-codex-skills](https://github.com/ComposioHQ/awesome-codex-skills)

> A curated list of practical Codex skills for automating workflows across the Codex CLI and API.

- **Stars**: 4,928
- **Language**: Python
- **Topics**: awesome, awesome-lists, awesome-resources, codex, codex-cli, codex-skills, coding-agent-skills, coding-agents, gpt-5-1-codex, gpt-5-codex, llm, skills

### 한줄 요약
OpenAI Codex CLI/API에서 즉시 활용할 수 있는 실용적인 스킬 모음집으로, 코딩 자동화부터 회의록 정리·Slack 연동까지 폭넓은 워크플로우를 커버하는 큐레이션 리스트.

---

### 주요 기능
- **스킬 설치 자동화**: `skill-installer` 스크립트로 GitHub 경로를 지정하면 `~/.codex/skills/`에 원클릭 설치 가능
- **1,000+ 앱 연동**: Composio CLI를 통해 Slack, GitHub, Notion, Linear, Jira 등 외부 서비스와 실제 액션 수행
- **개발 자동화**: PR 리뷰, CI 실패 수정, Sentry 트리아지, 대규모 코드 마이그레이션 등 개발 사이클 전반 커버
- **문서·생산성**: 회의록 요약·액션 아이템 추출, 이력서 맞춤화, 변경 이력(Changelog) 자동 생성
- **데이터·분석**: Datadog 로그 필터링, LangSmith 데이터 조회, 경쟁사 광고 분석 등 데이터 파이프라인 연결

---

### 사용 시나리오
- Codex CLI로 코드 리뷰 중 `gh-fix-ci` 스킬을 사용해 GitHub Actions 실패를 자동 진단·수정
- 회의 후 녹취 텍스트를 `meeting-notes-and-actions` 스킬에 넣어 담당자 태그된 액션 아이템 즉시 생성
- `connect` 스킬과 Composio CLI를 연동해 Codex 세션에서 Slack 메시지 발송, Notion 페이지 작성 등을 코드 없이 처리
- `codebase-recon` 스킬로 낯선 레포지토리의 핫스팟·버그 집중 파일을 git 히스토리 분석만으로 파악

---

### 기술 스택
- **주 언어**: Python (설치 스크립트)
- **스킬 형식**: Markdown(`SKILL.md`) + YAML 프론트매터, 필요 시 `scripts/`, `references/`, `assets/` 디렉터리 추가
- **의존성**: Codex CLI(`~/.codex/skills/` 경로 규칙), Composio CLI(외부 앱 연동 시), 각 스킬별 선택적 MCP 서버
- **아키텍처 특징**: 메타데이터(name/description)만 상시 로드하고 스킬 본문은 트리거 후 로딩하는 **점진적 컨텍스트 공개(progressive disclosure)** 방식으로 토큰 소비 최소화

---

### 주목 이유
OpenAI가 2025년 Codex CLI를 공개한 직후 커뮤니티 기반 스킬 생태계가 폭발적으로 성장하는 시점에 등장한 레포지토리다. GPT-5.1/5 Codex 모델과 연계되어 "코딩 에이전트에 행동 능력을 부여"하는 패러다임이 주목받고 있으며, **4,928 stars**를 단기간에 확보하며 awesome-lists 중 가장 빠른 성장세를 보이고 있다. 단순 텍스트 생성을 넘어 실제 SaaS 앱 액션을 수행하는 에이전트 스킬 패턴이 트렌드의 핵심이다.

---

### 실용성 평가
- **즉시 활용 가능**: Codex CLI 설치 후 Python 스크립트 한 줄로 개별 스킬 설치 가능, 진입 장벽 낮음
- **성숙도**: 레포지토리 자체는 초기 단계(라이선스 미지정)이나 개별 스킬 품질 편차 있음 — 공식 ComposioHQ 제공 스킬(20여 개)은 안정적, 외부 기여 스킬은 검증 필요
- **주의점**: Composio CLI 연동 스킬은 외부 서비스 인증 필요, 일부 스킬은 특정 유료 플랜 요구 가능성 있음. 스킬 폴더 내 불필요한 문서가 컨텍스트 낭비로 이어질 수 있어 설치 전 `SKILL.md` 직접 확인 권장

---

## 5. [CJackHwang/ds2api](https://github.com/CJackHwang/ds2api)

> Deepseek to API: A lightweight, high-performance full-stack middleware converting client protocols to universal APIs. Supports multi-account rotation, compiled binaries, Vercel Serverless, and Docker. Compatible with Google, Claude, and OpenAI API formats.

- **Stars**: 2,796
- **Language**: Go
- **Topics**: api, claude-api, deepseek, deepseek-api, docker, freeapi, go, openai-api, proxy, proxy-server, react, vercel, vercel-deployment, zeabur
- **License**: AGPL-3.0

### 한줄 요약
DeepSeek 웹 대화 능력을 OpenAI, Claude, Gemini 호환 API로 변환해주는 Go 기반 경량 풀스택 미들웨어.

---

### 주요 기능
- **다중 API 포맷 호환**: OpenAI(`/v1/chat/completions`), Claude(`/anthropic/v1/messages`), Gemini(`/v1beta/models/*`) 세 가지 API 규격을 단일 서버로 동시 지원
- **멀티 계정 풀링 및 자동 순환**: DeepSeek 계정을 여러 개 등록해 자동 토큰 갱신 및 라운드로빈 분배, 계정당 in-flight 상한 + 대기 큐 기반 동시성 제어
- **PoW(Proof-of-Work) 자체 구현**: DeepSeek의 HashV1 PoW를 순수 Go로 구현, 밀리초 단위 응답 보장
- **Tool Calling 방어 처리**: 코드 블록 외부에서만 도구 호출 인식, DSML/XML 구조 변환 및 누설 방지 처리
- **다양한 배포 옵션**: 컴파일된 바이너리 직접 실행, Docker, Vercel Serverless, Zeabur 원클릭 배포 모두 지원

---

### 사용 시나리오
- **비용 절감 목적 대체 백엔드**: 유료 OpenAI/Anthropic API 대신 DeepSeek 계정을 사용해 Claude Code, Cursor, OpenWebUI 등 기존 클라이언트를 그대로 연결
- **다중 사용자 팀 내부 프록시**: 조직 내에서 DeepSeek 계정 풀을 공유하고 API 키로 접근을 통제하는 사내 AI 게이트웨이
- **Vercel Serverless 경량 배포**: 서버 없이 Vercel에 배포해 개인 AI API 엔드포인트를 무료로 운영
- **LangChain/LlamaIndex 등 프레임워크 연동**: OpenAI 호환 엔드포인트로 기존 AI 애플리케이션 코드 변경 없이 DeepSeek 모델 사용

---

### 기술 스택
- **언어**: Go (백엔드 전체, Python 런타임 불필요), React (WebUI 관리 콘솔)
- **라우터**: chi + 미들웨어 체인 (RequestID, RealIP, Logger, Recoverer, CORS)
- **배포**: Docker/GHCR, Vercel Node Runtime(SSE 스트리밍), Zeabur, systemd
- **아키텍처 특징**: PromptCompat 내핵을 통해 OpenAI/Claude/Gemini 요청을 DeepSeek 웹 프로토콜로 통합 변환; 긴 히스토리는 파일 분할 업로드로 처리; Admin REST API로 런타임 설정 핫 업데이트 지원

---

### 주목 이유
2025년 초 DeepSeek V3/R1 모델 공개 이후 DeepSeek 웹 계정을 무료 또는 저비용 API로 활용하려는 수요가 폭발적으로 증가했다. DS2API는 이 니즈를 정면으로 겨냥해 Trendshift 트렌딩에 등재될 만큼 빠른 스타 성장을 보였다 (현재 **2,796 stars**). 특히 Claude Code, Codex CLI 등 최신 AI 코딩 도구들이 OpenAI/Anthropic API 규격을 요구하는 환경에서, 비용 없이 동일한 워크플로를 유지하고 싶은 개발자들의 관심을 끌고 있다.

---

### 실용성 평가
- **즉시 사용 가능성**: 컴파일된 바이너리 릴리스가 7개 플랫폼(linux/amd64·arm64·armv7, darwin/amd64·arm64, windows/amd64·arm64)에 제공되며 Docker 이미지도 GHCR에 배포되어 진입 장벽이 낮다.
- **성숙도**: v4.x 기준으로 모듈화 아키텍처, Admin WebUI, 헬스체크 엔드포인트, CI/CD 자동 빌드까지 갖춰 개인 프로젝트 수준을 넘어선 완성도를 보인다.
- **주의점**: README에 명시된 대로 **역공학 기반 구현**이므로 DeepSeek 서비스 약관 위반 소지가 있고, 계정 정지·데이터 손실 위험이 있다. AGPL-3.0 라이선스로 상업적 사용 시 소스 공개 의무가 발생하며, 저자도 상업 사용 전 별도 서면 허가를 요구하고 있어 **개인 실험·내부 검증 용도로만 사용**을 권장한다.

---
