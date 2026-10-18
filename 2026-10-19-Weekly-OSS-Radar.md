# Weekly OSS Radar - 2026-10-19

> Auto-generated on 2026-10-19 05:02 KST

---

## 1. [mlabonne/llm-course](https://github.com/mlabonne/llm-course)

> Course to get into Large Language Models (LLMs) with roadmaps and Colab notebooks.

- **Stars**: 83,950
- **Topics**: course, large-language-models, llm, machine-learning, roadmap
- **License**: Apache-2.0

### 한줄 요약
`mlabonne/llm-course`는 LLM(대규모 언어 모델)을 처음 배우는 사람을 위한 무료 학습 로드맵입니다. 로드맵과 Colab 노트북, 참고 자료를 하나로 묶었고, Stars는 83,950개입니다.

### 주요 기능
- **3단계 커리큘럼**: LLM Fundamentals(수학·Python·신경망·NLP, 선택), LLM Scientist(모델 구축), LLM Engineer(애플리케이션 구축·배포)로 나뉩니다.
- **Colab 노트북 모음**: Unsloth, ORPO, DPO, QLoRA, Axolotl 파인튜닝과 GGUF, GPTQ, EXL2 양자화 실습을 제공합니다.
- **원클릭 도구**: LLM AutoEval, LazyMergekit, LazyAxolotl, AutoQuant, AutoAbliteration, AutoDedup 등이 있습니다.
- **주제별 참고 자료**: 사전학습, 후속 학습 데이터셋, SFT, 선호 정렬(DPO·GRPO·PPO), 평가, 양자화, 모델 병합, 멀티모달, test-time compute를 다룹니다.

### 사용 시나리오
- LLM 입문자가 학습 순서를 정할 때 로드맵으로 씁니다.
- 개발자가 무료 Colab 환경에서 Llama 3.1 파인튜닝이나 모델 양자화를 직접 따라 해 볼 때 씁니다.
- 팀이 사내 LLM 학습 커리큘럼을 설계하거나 주제별 추천 자료를 찾을 때 씁니다.

### 기술 스택
실행 가능한 코드 레포가 아니라 문서와 노트북 중심 레포라서 주 언어 항목은 비어 있습니다. 내용은 PyTorch, Hugging Face TRL, Unsloth, Axolotl, DeepSpeed/FSDP, llama.cpp, mergekit, lm-evaluation-harness 등 생태계 도구를 중심으로 구성됩니다. 라이선스는 Apache-2.0입니다.

### 주목 이유
LLM 학습 수요가 계속 커지면서 입문 로드맵의 가치도 높아졌습니다. README는 GRPO와 RL 기반 추론 모델, test-time compute, 양자화 같은 최신 흐름을 반영합니다. 저자 Maxime Labonne이 이 내용을 바탕으로 *LLM Engineer's Handbook*을 공동 집필했고, DeepWiki 링크로 확장판도 제공합니다. 이런 점이 꾸준한 관심으로 이어진 것으로 보입니다.

### 실용성 평가
- **즉시 활용**: 설치가 필요 없고 Colab 링크를 바로 열 수 있어 접근성이 높습니다.
- **성숙도**: Stars가 83,950개로 커뮤니티 검증이 충분하고, 주제 범위가 넓습니다.
- **주의점**: 일부 노트북은 Llama 2나 Mistral-7b 시절 예제라서 라이브러리 버전 변화로 수정이 필요할 수 있습니다. 심층 이론보다는 링크 큐레이션 성격이 강하므로, 깊이 있는 학습에는 각 참고 자료를 따로 봐야 합니다. 제공된 README는 LLM Engineer 섹션 도입부에서 잘려 있어, 그 뒷부분(RAG, 배포 등)은 확인하지 못했습니다.

---

## 2. [mahmoud/awesome-python-applications](https://github.com/mahmoud/awesome-python-applications)

> 💿 Free software that works great, and also happens to be open-source Python. 

- **Stars**: 18,100
- **Language**: Jupyter Notebook
- **Topics**: application, audio, education, game, graphics, gui, productivity, python, science, video

### 한줄 요약
`mahmoud/awesome-python-applications`는 실제 배포되어 사용되는 오픈소스 Python 애플리케이션 **426개**를 주제별로 정리한 큐레이션 목록입니다. 현재 star는 **18,100개**입니다.

### 주요 기능
- `projects.yaml` 구조화 데이터에서 [apatite](https://github.com/mahmoud/apatite)로 README를 자동 생성합니다.
- Internet(45), Audio(17), Video(8), AI/ML(4), Graphics(21), Games(10), Dev(187) 등 약 15개 카테고리로 분류합니다.
- 각 항목에 Repo, Home, Docs, Demo, 후원 링크와 플랫폼·프레임워크 태그(`linux`, `server`, `django`, `qt5` 등)를 제공합니다.
- RSS/Atom 피드와 CHANGELOG로 새로 추가된 앱을 추적할 수 있습니다.

### 사용 시나리오
- 실서비스 수준의 Python 앱 구조(Django, Flask, FastAPI, PyQt 등)를 참고하고 싶을 때 씁니다.
- 셀프호스팅 대안(Mealie, Pi-Hole, ArchiveBox 등)을 찾을 때 씁니다.
- 오픈소스 기여 대상을 찾거나 교육 자료로 쓸 수 있습니다.
- 자신의 앱을 목록에 등록해 홍보할 수 있습니다.

### 기술 스택
코드 프로젝트가 아니라 데이터 중심 저장소입니다. GitHub 언어 통계에는 Jupyter Notebook으로 표시되지만 핵심은 YAML 데이터와 Markdown 템플릿입니다. 렌더링은 apatite(Python)가 맡습니다. 데이터가 단일 소스(`projects.yaml`)이므로 README 외 다른 출력 형식으로 확장하기도 쉽습니다. 라이선스는 정보가 제공되지 않았습니다.

### 주목 이유
Python 앱 사례를 모은 대표적인 awesome 목록으로, 장기간 꾸준히 star를 쌓아 왔습니다. 이번 주 급등 요인은 README만으로는 확인되지 않습니다. 다만 Beaver Habits, Mealie 등 최신 셀프호스팅 앱과 Aim, MLflow 같은 AI/ML 도구가 포함돼 있어, 셀프호스팅과 AI 도구에 대한 관심 증가와 맥락이 겹칩니다.

### 실용성 평가
- 설치할 것이 없어 바로 열람할 수 있습니다.
- 일부 항목은 방치됐거나 아카이브 상태입니다(예: Reddit 2017 아카이브, youtube-dl의 옛 `rg3` 주소). 링크가 깨졌을 수 있고 최신성은 항목마다 다릅니다.
- AI/ML 카테고리는 4개뿐이라 최신 AI 프로젝트 탐색용으로는 부족합니다.
- 프로젝트별 품질 평가가 없으므로 도입 전에 직접 검증해야 합니다.

---

## 3. [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)

> Solution for long term memory for agent coding CLIs and to facilitate handoff between different agent vendors

- **Stars**: 10,383
- **Language**: Rust
- **License**: MIT

### 한줄 요약
**ai-memory**는 Claude Code, Codex, Cursor 등 20개 이상의 코딩 에이전트가 하나의 git 기반 마크다운 위키를 공유 메모리로 쓰게 해, 에이전트를 바꿔도 작업 맥락을 이어가게 해 주는 Rust 제작 장기 메모리 서버입니다.

### 주요 기능
- **에이전트 간 핸드오프**: 소유자가 있고 정확히 한 번만 claim되는 타입 프로토콜로 중단 지점, 실패한 시도, 남은 질문을 전달합니다.
- **`ai-memory run`**: 이전 하네스의 네이티브 히스토리를 임시 로컬 프로젝션으로 넘겨 세션 자체를 이어갑니다.
- **자동 캡처**: 라이프사이클 훅이 프롬프트와 툴 호출을 기록하고, 저장 전에 sanitize합니다. 기본 경로는 **LLM 호출 0회**입니다.
- **LLM 없는 메모리 노화**: 티어별 감쇠, 추출형 압축, 중복 병합, 모순 플래그를 지원합니다. 원본은 삭제하지 않고 `restore-page`로 복원할 수 있습니다.
- **팀·멀티머신 공유**: 다중 사용자 인증, 사용자별 기록, 감사 로그를 기본 제공합니다.

### 사용 시나리오
- Claude Code의 쿼터가 소진됐을 때 같은 디렉터리에서 Codex로 전환해 설명 없이 이어가기
- 데스크톱에서 하던 프로젝트를 홈랩 서버를 통해 노트북에서 재개하기
- 팀원들이 한 서버를 바라보며 프로젝트 지식을 공유하기
- 몇 달 치 이력이 있는 기존 프로젝트를 `ai-memory bootstrap`으로 도입하기

### 기술 스택
- **Rust 1.95+** 단일 바이너리이며, MCP/HTTP 서버로 동작합니다. 라이선스는 MIT입니다.
- 진실 원천은 git으로 버전 관리되는 마크다운 위키(`wiki/`)이고, SQLite(FTS5, 엔티티, 임베딩)는 재구축 가능한 파생 인덱스입니다.
- 검색은 FTS5, 엔티티·그래프 이웃, 선택적 벡터를 RRF로 융합합니다.
- 설치 방식은 install.sh, AUR, RPM, Docker, NixOS 모듈, macOS 메뉴바 앱입니다.

### 주목 이유
에이전트 CLI가 난립하면서 벤더 간 컨텍스트 이동이 실제 불편이 됐습니다. 이 프로젝트는 Mem0, Zep, basic-memory 같은 도구의 대안으로, 벡터 DB 없이 사람이 읽고 고칠 수 있는 마크다운 메모리를 내세워 **10,383 stars**를 얻었습니다.

### 실용성 평가
설치가 `install.sh` 후 `ai-memory setup` 두 단계라 바로 쓸 수 있고, 릴리스 체크섬 검증과 문서도 탄탄해 성숙도가 높아 보입니다. 다만 몇 가지 주의할 점이 있습니다.
- Docker 빠른 시작은 인증이 없습니다.
- 네이티브 Windows는 실험적 지원입니다.
- compaction, dedup, "dream" 같은 기능은 기본 꺼짐입니다.
- 지원 에이전트가 많아 에이전트별 지원 수준 차이를 확인해야 합니다.

---

## 4. [Kruk2/jasna](https://github.com/Kruk2/jasna)

> Video restoration tool

- **Stars**: 2,345
- **Language**: Python
- **License**: AGPL-3.0

### 한줄 요약
Jasna는 영상과 이미지의 모자이크를 GPU로 탐지해 복원하는 무료 영상 복원 도구입니다. GUI 앱과 CLI를 모두 제공하며 라이선스는 AGPL-3.0입니다(Stars 2,345, Python).

### 주요 기능
- 영상 속 모자이크 영역만 찾아 복원하며, 나머지 화면은 건드리지 않습니다.
- 복원 모델 두 가지를 제공합니다. 빠른 **BasicVSR++**(무료)와 느리지만 디테일이 풍부한 **LTX**(후원자 전용, NVIDIA 전용)입니다.
- **Segment Editor**로 원하는 구간만 미리보기하며 복원할 수 있습니다.
- VR180 영상과 정지 이미지(SD 1.5, 후원자용)를 지원합니다.
- **Video Player**로 파일을 만들지 않고 복원 영상을 실시간으로 볼 수 있습니다.

### 사용 시나리오
모자이크가 적용된 영상이나 이미지를 로컬 GPU로 복원할 때 씁니다. 폴더 단위로 일괄 처리할 수 있고, 스트리밍(브라우저나 Stash)으로 감상할 수도 있습니다. RunPod나 Vast 같은 클라우드 GPU에서도 실행할 수 있습니다. CLI 예시는 `jasna --input input.mp4 --output output.mkv`입니다.

### 기술 스택
- 전 과정이 GPU에서 실행됩니다. 디코딩은 NVDEC/AMF, 인코딩은 NVENC/AMF를 씁니다.
- 처리 순서는 탐지(`rfdetr-v6`), 추적과 클립 분할, 256x256 BasicVSR++ 복원, 선택적 2차 복원(UNet 4x, RTX Super Res, Topaz TVAI), 블렌딩, 인코딩입니다.
- LTX는 diffusion 모델 기반의 4-pass 방식입니다.
- 오디오는 그대로 복사합니다.
- [Lada](https://codeberg.org/ladaapp/lada)에서 영감을 받았고 일부 코드와 모델(`mosaic_restoration_1.2`)을 활용했습니다.

### 주목 이유
Jasna는 Lada 대비 속도 면에서 큰 개선을 보였습니다. RTX 5090에서 3분 22초 영상을 처리하는 데 2160p 기준 Lada가 04:56, Jasna v0.9.1이 01:03으로 약 4.7배 빠릅니다. v0.9.1은 VRAM 사용량도 크게 줄었습니다(2160p 기준 약 7.2GB). 또한 diffusion 기반 LTX와 AMD(ROCm) 지원을 추가해 GPU 기반 영상 복원 트렌드를 반영하고 있습니다.

### 실용성 평가
- NVIDIA GTX 16/RTX 20 시리즈 이상(드라이버 Windows 610+, Linux 580+)이 필요합니다. AMD RX 7000/9000은 실험적 지원입니다.
- 첫 실행 시 GPU별 모델 준비에 15~60분이 걸리므로, 업데이트할 때는 `model_weights` 폴더를 복사해 두는 것이 좋습니다.
- 경로에 비영어 문자가 있으면 안 되고, SSD를 권장합니다.
- UNet 4x와 SD 1.5는 $15 이상, LTX는 $25 후원이 필요합니다. 공식 판매처 외의 라이선스 코드나 수정 파일은 사기이거나 악성코드일 위험이 있으니 GitHub에서만 다운로드해야 합니다.
- 소스 실행으로는 무료 BasicVSR++만 쓸 수 있습니다.

---

## 5. [jazzband/django-silk](https://github.com/jazzband/django-silk)

> Silky smooth profiling for Django

- **Stars**: 4,996
- **Language**: Python
- **Topics**: debug-toolbar, debugging, developer-tools, django, django-middleware, middleware, monitoring, optimization, performance, performance-monitoring, profiling, queries, request-tracking, sql, sql-profiler
- **License**: MIT

### 한줄 요약
**django-silk**는 Django 애플리케이션의 HTTP 요청, SQL 쿼리, Python 코드 실행을 가로채 저장하고 웹 UI(`/silk/`)로 검사할 수 있게 해 주는 실시간 프로파일링 도구입니다. Jazzband 프로젝트이며 MIT 라이선스입니다.

### 주요 기능
- **요청 검사**: 소요 시간, 쿼리 수, 쿼리 소요 시간, 요청·응답 헤더와 본문을 기록합니다.
- **SQL 검사**: 쿼리별 관련 테이블, join 수, 실행 시간, 스택 트레이스를 보여 줍니다. `SILKY_ANALYZE_QUERIES`를 켜면 `EXPLAIN ANALYZE`도 쓸 수 있습니다.
- **Python 프로파일링**: `cProfile` 연동, `.prof` 파일 다운로드(snakeviz 호환), gprof2dot 기반 그래프 시각화를 지원합니다. `@silk_profile` 데코레이터와 컨텍스트 매니저, `SILKY_DYNAMIC_PROFILING`을 통한 런타임 데코레이션도 가능합니다.
- **코드 생성**: 요청을 재현할 수 있는 curl 명령과 Python 코드를 자동 생성합니다.
- **운영 제어**: 인증·권한 설정, 샘플링(`SILKY_INTERCEPT_PERCENT`), 경로 제외, 민감 키 마스킹, 오래된 기록 자동 정리를 지원합니다.

### 사용 시나리오
- 느린 API 엔드포인트에서 N+1 쿼리나 중복 쿼리를 찾아낼 때
- 특정 뷰나 함수 블록의 병목을 `silk_profile`로 측정할 때
- 수정할 수 없는 서드파티 라이브러리 함수를 동적 프로파일링할 때
- 스테이징 환경에서 일부 요청만 샘플링해 성능을 모니터링할 때
- 문제가 된 요청을 curl 명령으로 재현해 디버깅할 때

### 기술 스택
- 언어는 Python이고, 지원 범위는 Python 3.10~3.15, Django 5.2/6.0/6.1입니다.
- Django 미들웨어와 DB 실행 래퍼로 가로채기를 구현하고, 결과는 Django ORM으로 설정된 DB에 저장합니다.
- 프로파일링에는 `cProfile`, gprof2dot, viz.js를 쓰고, 선택 의존성으로 formatting extra가 있습니다.
- 저장소는 `STORAGES`로 교체할 수 있습니다.

### 주목 이유
Star는 **4,996개**로 5천 개 돌파를 앞두고 있습니다. README는 최신 Django 6.x와 Python 3.14/3.15 지원을 명시합니다. 이를 보면 프로젝트가 활발히 유지되고 있다고 볼 수 있습니다. AI 시대에도 백엔드 성능 가시성에 대한 수요가 꾸준하며, Django 생태계에서 debug-toolbar와 함께 대표적인 프로파일링 도구로 자리 잡고 있습니다.

### 실용성 평가
- 설치가 간단합니다. `pip install`, 미들웨어 등록, URL 추가, `migrate`로 끝납니다. 성숙도도 높아 바로 쓸 수 있습니다.
- 미들웨어 순서에 민감합니다. GZip은 Silk보다 앞에 두어야 합니다.
- Python 3.12 이상에서는 `cProfile`이 동시에 실행되지 않아, 다른 프로파일러가 돌고 있으면 프로파일링이 생략됩니다.
- `SILKY_ANALYZE_QUERIES`는 쿼리를 중복 실행할 수 있어 데이터가 변경될 위험이 있습니다.
- 운영 환경에서는 `SILKY_AUTHENTICATION`/`SILKY_AUTHORISATION`을 켜고, 본문 크기 제한과 샘플링을 설정해 오버헤드와 데이터 노출을 관리해야 합니다.

---
