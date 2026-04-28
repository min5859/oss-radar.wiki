# Weekly OSS Radar - 2026-04-28

> Auto-generated on 2026-04-28 23:43 KST

---

## 1. [public-apis/public-apis](https://github.com/public-apis/public-apis)

> A collective list of free APIs

- **Stars**: 427,680
- **Language**: Python
- **Topics**: api, apis, dataset, development, free, list, lists, open-source, public, public-api, public-apis, resources, software
- **License**: MIT

### 한줄 요약
개발자들이 무료로 사용할 수 있는 공개 API를 카테고리별로 정리한 커뮤니티 큐레이션 목록집으로, GitHub 역사상 가장 많은 Star를 받은 레포지토리 중 하나입니다.

---

### 주요 기능
- **50개 이상의 카테고리**에 걸쳐 수백 개의 무료 공개 API를 체계적으로 분류 및 목록화
- 각 API마다 **인증 방식(apiKey / OAuth / 없음), HTTPS 지원 여부, CORS 지원 여부**를 한눈에 확인 가능
- Animals, Anime, Blockchain, Cryptocurrency, Finance, Machine Learning 등 실용~취미 분야까지 포괄
- **커뮤니티 기여 기반**으로 지속 갱신되며, Pull Request를 통해 누구나 새 API 추가 가능
- APILayer 파트너십을 통해 검증된 상용 API(IPstack, Marketstack, Weatherstack 등)도 함께 소개

---

### 사용 시나리오
- **사이드 프로젝트 시작 시**: 별도 백엔드 없이 Cat Facts, RandomDog, Studio Ghibli API 등으로 빠르게 프로토타입 구성
- **해커톤**: 제한 시간 내에 쓸 수 있는 인증 불필요 API를 즉시 탐색
- **학습용 토이 프로젝트**: 날씨, 환율, 주식 등 실제 데이터를 다루며 API 연동 연습
- **스타트업 MVP**: 결제(Square), 이메일(Mailchimp), 인증(Auth0) 등 핵심 인프라를 외부 API로 빠르게 대체
- **보안 연구/CTF**: AbuseIPDB, VirusTotal, URLScan.io 등 위협 인텔리전스 API 레퍼런스 확인

---

### 기술 스택
- **언어**: Python (검증 스크립트 및 자동화 도구)
- **형식**: Markdown 테이블 기반의 정적 문서 — 별도 서버 불필요
- **연계 프로젝트**: [public-api](https://github.com/davemachado/public-api) — 이 목록 자체를 REST API로 제공하는 별도 레포
- **라이선스**: MIT
- **아키텍처 특징**: 코드베이스보다 데이터(Markdown) 중심이며, CI로 링크 유효성 검사를 수행하는 구조

---

### 주목 이유
- **427,680 Stars**로 GitHub 전체 레포지토리 Top 5 안에 드는 초대형 커뮤니티 자산
- AI/LLM 붐으로 Machine Learning, Text Analysis 카테고리 API 수요가 급증하면서 재조명
- 신규 개발자 유입이 늘어나는 시기마다 "어디서 API를 찾지?"라는 질문의 정규 답변으로 반복 바이럴
- 2024~2025년 바이브코딩(vibe coding) 트렌드와 맞물려, 빠른 프로토타이핑 도구로 재소환되는 빈도 증가

---

### 실용성 평가
- **즉시 사용 가능**: 별도 설치 없이 Markdown을 읽는 것만으로 사용 가능하며 진입 장벽이 전혀 없음
- **성숙도**: 수년간 수천 명의 컨트리뷰터가 관리한 성숙한 자료로, 신뢰도 높음
- **주의점**: 일부 API는 링크가 만료되거나 정책이 변경되었을 수 있어, 실제 사용 전 공식 문서 재확인 필수. 목록 자체는 API의 기능이나 안정성을 보증하지 않으므로 프로덕션 도입 전 별도 검증 과정이 필요함. CORS가 `Unknown`으로 표기된 항목은 브라우저 직접 호출 시 사전 테스트 권장.

---

## 2. [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books)

> :books: Freely available programming books

- **Stars**: 386,427
- **Language**: Python
- **Topics**: books, education, hacktoberfest, list, resource
- **License**: CC-BY-4.0

### 한줄 요약
프로그래밍 관련 무료 학습 자료(전자책, 강의, 팟캐스트 등)를 40개 이상의 언어로 분류·정리한 GitHub 최대 규모의 큐레이션 목록.

---

### 주요 기능
- **다국어 도서 목록**: 영어를 포함해 한국어, 중국어, 일본어 등 40개 이상 언어별로 분류된 무료 프로그래밍 전자책 링크 제공
- **주제별·언어별 이중 분류**: 프로그래밍 언어별(`free-programming-books-langs.md`)과 주제별(`free-programming-books-subjects.md`)로 영어 도서를 별도 정리
- **부가 학습 자료**: 무료 온라인 강의, 인터랙티브 튜토리얼, 팟캐스트·스크린캐스트, 치트시트, 코딩 플레이그라운드까지 포괄
- **동적 검색 사이트**: GitHub Pages 기반 정적 사이트 및 별도 검색 웹앱(`ebookfoundation.github.io/free-programming-books-search/`)을 통한 빠른 탐색
- **커뮤니티 기여 시스템**: Hacktoberfest 참여, `good first issue` 태그 등으로 신규 기여자 유입을 적극 장려

---

### 사용 시나리오
- 비용 없이 특정 언어(Python, Rust, Go 등)나 주제(알고리즘, 머신러닝 등)의 학습 자료를 찾는 개발자
- 모국어(한국어·일본어·중국어 등)로 된 프로그래밍 학습 자료가 필요한 비영어권 입문자
- Hacktoberfest 기간에 오픈소스 기여 경험을 쌓고 싶은 초보 contributor
- 팀 온보딩 시 무료 레퍼런스 자료 링크를 일괄 공유하려는 기술 리더

---

### 기술 스택
- **주 언어**: Python (링크 유효성 검사 등 자동화 스크립트)
- **콘텐츠 형식**: Markdown 파일 (수백 개의 `.md` 파일로 구성)
- **배포**: GitHub Pages (정적 사이트 + 검색 앱)
- **라이선스**: CC BY 4.0 (출처 표시 조건의 자유 이용)
- **아키텍처**: 코드베이스 없이 Markdown 문서 + Python 검증 스크립트의 단순한 구조로 유지보수 부담 최소화

---

### 주목 이유
GitHub 전체 Star 순위 최상위권에 위치한 **386,427 Stars**로, 단순한 링크 목록임에도 전 세계 개발자들의 지속적인 기여로 꾸준히 성장 중이다. 2025년 Hacktoberfest 공식 참여 레포로 선정되어 매년 10월마다 수백 건의 PR이 몰리며 갱신된다. AI 학습 붐으로 무료 자료 수요가 높아진 것도 재조명의 배경이다.

---

### 실용성 평가
- **즉시 활용 가능**: 별도 설치·설정 없이 GitHub 또는 검색 사이트에서 바로 탐색 가능
- **성숙도**: 10년 이상 운영된 검증된 자료집으로 안정성 최상급
- **주의점**: 링크 품질이 일정하지 않아 외부 링크 만료·이동이 발생할 수 있음; 특정 분야(최신 AI/LLM 자료 등)는 업데이트 주기가 느릴 수 있으므로 최신 자료는 별도 확인 권장

---

## 3. [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer)

> Learn how to design large-scale systems. Prep for the system design interview.  Includes Anki flashcards.

- **Stars**: 345,599
- **Language**: Python
- **Topics**: design, design-patterns, design-system, development, interview, interview-practice, interview-questions, programming, python, system, web, web-application, webapp
- **License**: NOASSERTION

### 한줄 요약
대규모 시스템 설계 원리를 체계적으로 학습하고 기술 면접을 준비할 수 있는 오픈소스 학습 자료 모음집.

---

### 주요 기능
- **시스템 설계 이론 정리**: CAP theorem, 일관성 패턴, 가용성 패턴, DNS, CDN, 로드 밸런서, 캐시, 데이터베이스 등 핵심 개념을 장단점 포함하여 체계적으로 서술
- **실전 면접 문제 + 풀이 제공**: Pastebin, Twitter 타임라인, 웹 크롤러, AWS 수백만 사용자 확장 등 8개 이상의 시스템 설계 문제와 코드·다이어그램 포함 솔루션 수록
- **객체지향 설계 문제**: 해시맵, LRU 캐시, 주차장 등 OOP 설계 문제를 Jupyter Notebook 형태로 제공
- **Anki 플래시카드**: 시스템 설계 핵심 개념을 간격 반복(spaced repetition) 방식으로 암기할 수 있는 `.apkg` 덱 3종 제공
- **단계별 학습 가이드**: 짧은/중간/긴 면접 준비 기간별로 맞춤 학습 로드맵 제시

---

### 사용 시나리오
- Google, Meta, Amazon 등 빅테크 기술 면접을 앞두고 시스템 설계 파트를 집중적으로 준비하는 개발자
- 주니어에서 시니어로 성장하며 대규모 아키텍처 사고방식을 체계적으로 쌓고 싶은 엔지니어
- 사내 스터디나 대학 강의에서 분산 시스템·확장성 개념을 가르치는 교육 자료로 활용
- Anki 앱을 이용해 출퇴근길에 핵심 개념을 반복 학습하는 용도

---

### 기술 스택
- **언어**: Python (솔루션 코드 및 Jupyter Notebook)
- **형식**: Markdown 문서 + `.ipynb` 노트북 + Anki `.apkg` 덱
- **아키텍처 특징**: 단일 레포지토리 안에 이론 문서, 코드 솔루션(`solutions/` 폴더), 플래시카드 리소스가 모두 통합된 모노레포 구조; 커뮤니티 번역(20개 이상 언어)을 GitHub Issues 기반으로 관리

---

### 주목 이유
Stars **345,599개**로 GitHub 전체에서 손꼽히는 최다 스타 레포지토리 중 하나다. AI·클라우드 붐으로 빅테크 채용이 다시 활발해지면서 시스템 설계 면접 준비 수요가 꾸준히 증가하고 있다. 특히 LLM 시대에도 분산 시스템 기초 지식(일관성, 가용성, 샤딩 등)은 여전히 면접의 핵심 주제로 남아 있어 이 레포의 참조 가치가 유지되고 있다.

---

### 실용성 평가
**즉시 활용 가능**하며 성숙도가 매우 높다. 다만 일부 섹션은 "개발 중(under development)" 상태로 표시되어 있어 객체지향 설계 파트는 완성도가 상대적으로 낮다. 주의점은 최신 기술 트렌드(예: 서비스 메시, 쿠버네티스 기반 오케스트레이션)보다는 검증된 고전적 시스템 설계 원칙에 집중되어 있어, 최신 클라우드 네이티브 아키텍처를 추가로 학습할 필요가 있다. 라이선스가 `NOASSERTION`으로 명확하지 않으므로 상업적 재배포 시 주의가 필요하다.

---

## 4. [microsoft/VibeVoice](https://github.com/microsoft/VibeVoice)

> Open-Source Frontier Voice AI

- **Stars**: 44,060
- **Language**: Python
- **License**: MIT

### 한줄 요약
Microsoft가 공개한 오픈소스 프론티어 음성 AI 모델 패밀리로, 장시간 음성 인식(ASR)과 텍스트 음성 변환(TTS)을 단일 패스로 처리하는 것이 특징이다.

---

### 주요 기능
- **VibeVoice-ASR (7B)**: 최대 60분 분량의 오디오를 단일 패스로 처리하며, 화자 분리(Who)·타임스탬프(When)·내용(What)을 동시에 출력하는 구조화된 전사 제공. 50개 이상 언어 지원, 사용자 정의 Hotword 기능 포함
- **VibeVoice-TTS (1.5B)**: 최대 90분, 4명의 화자가 등장하는 장편 대화 음성 생성. 영어·중국어·크로스링구얼 지원 (ICLR 2026 Oral 채택). 단, 악용 사례 발생으로 코드가 저장소에서 제거된 상태
- **VibeVoice-Realtime (0.5B)**: ~300ms 첫 발화 지연의 실시간 스트리밍 TTS. 약 10분 분량의 장문 생성 지원, 9개 언어 및 11종 영어 스타일 음성 실험적 제공
- **vLLM 추론 지원**: ASR 모델에 vLLM 백엔드를 연동하여 고속 추론 가능
- **파인튜닝 코드 공개**: ASR 모델 파인튜닝 코드 제공으로 도메인 특화 커스터마이징 가능

---

### 사용 시나리오
- 회의 녹음을 업로드하여 발언자별·시간대별 자동 회의록 생성
- 팟캐스트·강의 영상의 다중 화자 자막 자동 생성
- 실시간 TTS가 필요한 음성 어시스턴트나 내레이션 서비스 구축
- 도메인 특화 음성 인식(의료, 법률 용어 등)을 위한 파인튜닝 파이프라인 구성

---

### 기술 스택
- **언어**: Python
- **기반 모델**: Qwen2.5 1.5B (TTS/Realtime), 7B 규모 LLM (ASR)
- **핵심 혁신**: 7.5 Hz 초저 프레임레이트 연속 음성 토크나이저(Acoustic + Semantic), Next-Token Diffusion 프레임워크 (LLM + Diffusion Head 결합)
- **추론 백엔드**: vLLM 지원, Hugging Face Transformers 네이티브 통합 (ASR)
- **라이선스**: MIT
- **배포**: Hugging Face Hub 가중치 공개, Google Colab 데모 제공

---

### 주목 이유
2026년 1월 VibeVoice-ASR 공개 이후 44,060 Star를 기록하며 Trendshift 상위권에 올랐다. Hugging Face Transformers 공식 통합(2026년 3월)으로 설치·사용 진입 장벽이 크게 낮아졌다. 기존 Whisper 계열이 짧은 청크 단위로 분할 처리하는 한계를 64K 토큰 단일 패스로 극복했다는 점, 그리고 Microsoft Research 급의 모델이 MIT 라이선스로 완전 공개된다는 점이 커뮤니티의 관심을 집중시켰다. TTS 부문은 ICLR 2026 Oral 채택으로 학술적 신뢰도도 확보했다.

---

### 실용성 평가
- **ASR**: Hugging Face Transformers로 즉시 사용 가능하며 성숙도가 높다. vLLM 지원으로 프로덕션 배포도 현실적이다. 단, 7B 모델이므로 GPU 메모리 요구량(최소 16GB 권장)에 유의해야 한다.
- **Realtime TTS**: 0.5B로 경량화되어 실험적 사용에 적합하나, 일부 화자·언어는 아직 실험 단계다.
- **TTS (1.5B)**: 악용 사례로 인해 코드가 저장소에서 삭제된 상태라 현재 직접 사용 불가. 가중치는 Hugging Face에 남아 있으나 공식 지원이 중단된 것으로 보인다.
- **공통 주의사항**: 딥페이크·사칭 등 오용 가능성이 명시적으로 경고되어 있으며, 상용 서비스 적용 전 충분한 검증을 권고한다. 기반 모델(Qwen2.5)의 편향·오류가 그대로 상속될 수 있다.

---

## 5. [mattpocock/skills](https://github.com/mattpocock/skills)

> Skills for Real Engineers. Straight from my .claude directory.

- **Stars**: 35,078
- **Language**: Shell
- **License**: MIT

### 한줄 요약
Claude Code, Codex 등 AI 코딩 에이전트의 실패 패턴을 해결하기 위해 설계된 실용적인 슬래시 커맨드 스킬 컬렉션.

---

### 주요 기능
- **`/grill-me` / `/grill-with-docs`**: 구현 전 에이전트가 사용자를 집중 인터뷰해 요구사항 미스얼라인먼트를 방지
- **`/tdd`**: 실패 테스트 우선 작성 → 수정 → 리팩터링의 red-green-refactor 루프 자동화
- **`/diagnose`**: 재현 → 최소화 → 가설 → 계측 → 수정 → 회귀 테스트 순으로 버그를 구조적으로 디버깅
- **`/improve-codebase-architecture`**: `CONTEXT.md`와 ADR(Architecture Decision Records)을 기반으로 설계 퇴행을 주기적으로 감지·개선
- **`/caveman`**: 불필요한 설명을 제거해 토큰 사용량을 약 75% 절감하는 초압축 통신 모드

---

### 사용 시나리오
- 새 기능 구현 전 `/grill-with-docs`로 도메인 언어(Ubiquitous Language)를 정리하고 에이전트와 공유 용어집을 구축할 때
- 에이전트가 반복적으로 의도와 다른 코드를 생성할 때 `/tdd`로 피드백 루프를 고정하고 싶을 때
- 빠른 AI 코딩으로 코드베이스가 빠르게 복잡해졌을 때 `/improve-codebase-architecture`로 주기적 설계 점검이 필요할 때
- GitHub 이슈를 수직 슬라이스 단위로 분해해 팀 협업을 구조화할 때 (`/to-issues`)

---

### 기술 스택
- **언어**: Shell (설치 스크립트), Markdown (SKILL.md 정의 파일)
- **설치**: `npx skills@latest add mattpocock/skills` 단일 커맨드
- **아키텍처**: 각 스킬은 독립적인 `SKILL.md` 파일로 정의되며 Claude Code, Codex 등 모델에 무관하게 동작하는 프롬프트 기반 설계
- **의존성**: 없음 — 에이전트의 슬래시 커맨드 기능만 활용

---

### 주목 이유
2025년 AI 코딩 에이전트 붐과 함께 "바이브 코딩(vibe coding)" 방식의 한계가 드러나기 시작했다. GSD, BMAD, Spec-Kit 같은 전체 프로세스 장악형 프레임워크에 대한 반발로, 작고 조합 가능한 원자 단위 스킬이 주목받고 있다. `mattpocock`은 Total TypeScript 창시자로 개발자 커뮤니티에서 높은 신뢰를 받고 있으며, 뉴스레터 구독자 6만 명 기반의 영향력이 빠른 확산을 이끌었다. 35,000+ stars는 AI 에이전트 보조도구 중 이례적인 수치다.

---

### 실용성 평가
**즉시 사용 가능** — 30초 설치, 별도 서버·API 키·설정 파일 없음. Claude Code 사용자라면 `npx` 한 줄로 바로 적용된다. 스킬 자체가 Markdown 파일이라 내용을 직접 수정해 프로젝트에 맞게 커스터마이징하기 쉽다.

**성숙도**: 초기 단계지만 각 스킬이 독립 파일이라 부분 채택이 안전하다. `/grill-me`와 `/tdd`는 범용성이 높아 바로 투입 가능하며, `/migrate-to-shoehorn`처럼 특정 라이브러리 종속 스킬은 해당 스택 사용자만 유효하다.

**주의점**: 스킬의 품질이 에이전트의 프롬프트 준수 능력에 의존하므로 모델 버전에 따라 결과가 달라질 수 있다. CONTEXT.md와 ADR을 지속적으로 관리하지 않으면 `/grill-with-docs`나 `/improve-codebase-architecture`의 효과가 반감된다.

---
