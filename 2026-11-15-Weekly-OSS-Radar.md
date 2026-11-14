# Weekly OSS Radar - 2026-11-15

> Auto-generated on 2026-11-15 05:02 KST

---

## 1. [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)

> AG-UI: the Agent-User Interaction Protocol. Bring Agents into Frontend Applications.

- **Stars**: 17,295
- **Language**: TypeScript
- **Topics**: ag-ui-protocol, agent-frontend, agent-ui, agentic-workflow, ai-agents
- **License**: MIT

### 한줄 요약
AG-UI는 AI 에이전트 백엔드를 프론트엔드 애플리케이션과 연결하기 위한 오픈소스 이벤트 기반 경량 프로토콜입니다. CopilotKit 팀이 주도하며 MIT 라이선스로 공개되어 있습니다.

### 주요 기능
- 스트리밍을 지원하는 실시간 에이전트 채팅
- 에이전트와 UI 사이의 양방향 상태 동기화(shared state)
- Generative UI와 구조화된 메시지
- 프론트엔드 도구(tool) 연동과 실시간 컨텍스트 보강
- Human-in-the-loop 협업

### 사용 시나리오
- 웹이나 모바일 앱에 LangGraph, CrewAI, Google ADK 등으로 만든 에이전트를 붙여 챗 UI와 동적 UI를 구성할 때
- 에이전트 실행 중 사용자의 승인이나 수정을 받는 워크플로를 만들 때
- Slack, Microsoft Teams, 터미널 등 여러 클라이언트에서 같은 에이전트 백엔드를 재사용할 때
- 새로운 에이전트 프레임워크용 통합을 직접 개발할 때

### 기술 스택
- 주 언어는 TypeScript이며 `@ag-ui/core` 패키지를 npm으로 배포합니다.
- 에이전트 백엔드가 약 16종의 표준 이벤트를 내보내는 구조입니다. SSE, WebSocket, webhook 등 어떤 전송 방식도 쓸 수 있고, 느슨한 이벤트 형식 매칭을 지원하는 미들웨어 계층이 있습니다.
- 참조 HTTP 구현과 기본 커넥터를 제공합니다.
- 커뮤니티 SDK는 Kotlin, Go, Dart, Java, Rust, Ruby, C++, .NET 등이 있습니다.
- `npx create-ag-ui-app`으로 프로젝트를 바로 생성할 수 있습니다.

### 주목 이유
- Star가 17,295개이고 Trendshift 배지가 붙어 있습니다.
- MCP는 에이전트에 도구를 주고, A2A는 에이전트끼리 통신하게 하며, AG-UI는 에이전트를 사용자 앱에 연결합니다. 이렇게 에이전트 프로토콜 스택의 한 축을 맡고 있습니다.
- Microsoft Agent Framework, Google ADK, AWS Strands, Mastra, Pydantic AI, Amazon Bedrock AgentCore 등 주요 플랫폼이 지원합니다.
- Claude Agent SDK, MCP Apps, Oracle Agent Spec 같은 최신 생태계도 지원 대상에 들어갑니다.

### 실용성 평가
- 지원 프레임워크가 넓고 Dojo 데모, 문서, `create-ag-ui-app` 스캐폴딩이 있어 바로 시도하기 쉽습니다.
- 가장 성숙한 조합은 CopilotKit 클라이언트와 LangGraph, CrewAI, ADK 같은 1st party 및 파트너 통합입니다.
- OpenAI Agents SDK, AWS Bedrock Agents, Nim, Flowise, Langflow 통합은 아직 진행 중입니다.
- 커뮤니티 SDK는 품질과 문서 수준이 제각각일 수 있어 사전 검증이 필요합니다.
- CopilotKit 중심의 생태계이므로 벤더 의존도와 프로토콜 변경 가능성을 고려해야 합니다.

---

## 2. [betterleaks/betterleaks](https://github.com/betterleaks/betterleaks)

> Find leaked secrets everywhere.

- **Stars**: 2,988
- **Language**: Go
- **Topics**: cicd, credentials, developer-tools, devops, devsecops, dynamic-analysis, git, github, gitleaks, go, golang, sast, secret, secrets, secrets-detection, secrets-management, secrets-scanning, security, security-tools, static-analysis
- **License**: MIT

### 한줄 요약
Betterleaks는 Gitleaks 원저자가 포함된 팀이 만든, 설정이 유연하고 빠른 Go 기반 시크릿 스�anner로, 탐지·검증·분석·폐기까지 지원합니다.

### 주요 기능
- **다양한 소스 스캔**: 파일시스템, Git, GitHub, GitLab, Hugging Face, S3(Cloudflare R2 포함), 컨테이너 이미지, stdin, URL을 지원합니다.
- **Expr 기반 설정**: `prefilter`, `filter`, `validate`, `analyze`를 Expr로 정의해 오탐을 줄이고 규칙을 유연하게 작성할 수 있습니다.
- **시크릿 검증·분석·폐기**: `-v`로 자격증명이 유효한지 확인하고, `-a`로 신원과 권한(capabilities)까지 파악합니다. 폐기(revoke)는 명시적으로 실행할 때만 동작합니다.
- **BPE 필터링**: BPE 토큰화로 자연어 오탐을 걸러냅니다.
- **빠른 성능**: ahocorasick 키워드 필터, re2, 기본 병렬 설정(`4 * GOMAXPROCS`)을 사용합니다.

### 사용 시나리오
- CI/CD 파이프라인에서 커밋이나 PR에 유출된 API 키를 차단할 때 씁니다.
- GitHub 조직 전체나 GitLab 그룹의 이슈, PR, 릴리스, Actions 로그를 점검할 때 씁니다.
- 유출된 토큰이 아직 유효한지, 어떤 권한을 가졌는지 확인해 대응 우선순위를 정할 때 씁니다.
- Go SDK로 사내 보안 도구에 탐지 엔진을 내장할 때 씁니다.

### 기술 스택
- 언어는 Go이고 라이선스는 MIT입니다.
- 규칙은 TOML로 정의하며 Expr(expr-lang)로 로직을 표현합니다.
- 탐지에는 re2 정규식, ahocorasick, BPE 토큰화를 조합합니다.
- 소스는 모듈식 구조여서 새로 추가하기 쉽습니다.
- Homebrew, Docker(`ghcr.io/betterleaks/betterleaks:v2`), `go install`로 설치할 수 있습니다.

### 주목 이유
Gitleaks의 사실상 후속작으로, 원저자가 참여했다는 신뢰도가 큽니다. 현재 star는 2,988개입니다. 단순 탐지를 넘어 검증, 분석, 폐기까지 이어지는 흐름이 최근 시크릿 보안 트렌드와 맞습니다. Aikido Security가 개발을 후원하고, MegaLinter, CodeRabbit, Nhost, Chezmoi 같은 프로젝트가 이미 도입했습니다.

### 실용성 평가
- `main` 브랜치는 v2 개발 중이며, 첫 정식 v2 릴리스 전에는 패키지 매니저와 Docker `latest`가 v1을 제공할 수 있습니다. v2는 release candidate 안내를 따라야 합니다.
- v1에서 옮길 때는 CLI, 설정, 리포트가 바뀌므로 v2 migration guide를 확인해야 합니다.
- 운영 환경에서는 업스트림 기본 설정을 직접 확장하지 말고 자체 config를 관리하는 편이 안전합니다.
- 검증(`-v`)과 분석(`-a`)은 외부 provider로 HTTP 요청을 보내므로, 사용 전에 정책과 네트워크 영향을 검토해야 합니다.
- 전반적으로 문서와 예제가 충실해 도입 장벽은 낮은 편입니다.

---

## 3. [Syngnat/GoNavi](https://github.com/Syngnat/GoNavi)

> High-performance multi-data-source database client — ~30MB, AI & MCP ready, zero Electron bloat. | 高性能多数据源数据库客户端：约 30MB，AI 与 MCP 就绪，告别 Electron 膨胀。

- **Stars**: 2,093
- **Language**: TypeScript
- **Topics**: ai, cross-platform, database-client, database-gui, desktop-app, developer-tools, golang, kafka, mcp, model-context-protocol, mongodb, mqtt, mysql, oracle-database, postgresql, react, redis, sql-client, typescript, wails
- **License**: Apache-2.0

### 한줄 요약
GoNavi는 Go와 시스템 WebView(Wails)로 만든 약 20~26MB급 크로스플랫폼 데이터베이스 클라이언트입니다. MCP와 멀티 프로바이더 AI를 기본으로 지원하고, Electron을 쓰지 않습니다.

### 주요 기능
- **AI 어시스턴트**: OpenAI, Gemini, Claude, OpenAI 호환 API를 지원합니다. 스키마를 컨텍스트로 붙이고 슬래시 명령으로 SQL 생성, 설명, 최적화, 리뷰를 할 수 있습니다.
- **MCP 연동**: Claude Code, Codex 등 로컬 CLI를 원클릭으로 연결하고, 원격 에이전트용 Streamable HTTP도 지원합니다. 비밀번호는 호스트 밖으로 나가지 않습니다.
- **대용량 데이터 처리**: 가상화 DataGrid, 셀 편집, 배치 CRUD, 트랜잭션 제출/롤백, CSV·XLSX·JSON·Markdown 내보내기를 제공합니다.
- **폭넓은 데이터 소스**: MySQL, PostgreSQL, Oracle, Redis, Kafka, MQTT, Milvus 등은 기본 내장입니다. MongoDB, ClickHouse, OceanBase 등 40종 이상은 선택 드라이버 에이전트로 설치합니다.
- **운영 기능**: SSH 터널, SQL 감사 센터, 웹 서버 모드, 독립 실행 CLI, Docker/K8s/Helm 배포를 지원합니다.

### 사용 시나리오
여러 종류의 DB와 MQ, 벡터 DB를 하나의 GUI로 다루는 개발자나 DBA에게 맞습니다. AI 코딩 에이전트에 스키마 도구를 안전하게 제공해야 할 때도 쓸 수 있습니다. 웹 서버 모드로 팀 내부에 브라우저 기반 DB 클라이언트를 배포하거나, CLI로 쿼리와 내보내기를 자동화하는 용도도 가능합니다.

### 기술 스택
- Go 1.26, Wails v3 (v2는 fallback), React 18, TypeScript, Vite, Ant Design 5, Zustand, Monaco Editor를 사용합니다.
- Go 코어가 감사, 동기화, MCP HTTP, 웹 서버를 담당하고 프런트엔드는 시스템 WebView에서 동작합니다.
- 라이선스는 Apache-2.0입니다.

### 주목 이유
Stars는 2,093개이고 최신 버전은 v0.9.8입니다. "DB GUI + MCP/에이전트" 조합이 현재 AI 에이전트 트렌드와 맞고, Electron 대비 경량이라는 점이 눈에 띕니다. 중국 국산 DB(Dameng, Kingbase 등) 지원도 차별점입니다.

### 실용성 평가
- 릴리스 바이너리(macOS, Windows, Linux)를 바로 쓸 수 있고 기능 범위도 넓습니다.
- 아직 0.x 버전이라 선택 드라이버의 성숙도는 편차가 있을 수 있습니다.
- 설치 크기가 작다는 것과 메모리 사용량은 별개입니다. 유휴 상태 RSS가 Linux 기준 메인 약 429MB, WebKit 헬퍼 포함 약 765MB입니다.
- 웹 서버 모드를 인터넷에 직접 노출하면 안 되고, 리버스 프록시와 HTTPS가 필요합니다.
- Windows는 WebView2 Runtime이 필요하고, macOS는 서명과 공증이 아직 완료되지 않았습니다.
- 문서와 커뮤니티는 중국어 중심입니다.

---

## 4. [Piebald-AI/tweakcc](https://github.com/Piebald-AI/tweakcc)

> Customize Claude Code's system prompts, create custom toolsets, input pattern highlighters, themes/thinking verbs/spinners, customize input box & user message styling, support AGENTS.md, unlock private/unreleased features, and much more.  Supports both native/npm installs on all platforms.

- **Stars**: 2,610
- **Language**: TypeScript
- **Topics**: agentic, anthropic, bun, claude-code, claude-code-native, claude-code-system-prompts, claude-code-themes, claude-code-ui, command-line, configuration, customization, developer-tools, personalization, refined-claude-code, styling, system-prompts, terminal, themes, token-counter, tweak
- **License**: MIT

### 한줄 요약
**tweakcc**는 Claude Code의 시스템 프롬프트, 테마, UI, 툴셋 등을 커스터마이즈할 수 있게 해주는 CLI 도구입니다. Claude Code의 `cli.js`와 네이티브 바이너리를 패치하는 방식으로 동작합니다.

### 주요 기능
- **시스템 프롬프트 편집**: 17개 내장 도구 설명, 서브에이전트, 유틸리티 프롬프트를 마크다운 파일로 수정합니다.
- **UI 커스터마이징**: HSL/RGB 색상 선택기로 만드는 테마, thinking verb, 스피너 애니메이션, 입력창과 사용자 메시지 스타일, 입력 패턴 하이라이터를 지원합니다.
- **툴셋과 세션 관리**: `/toolset` 명령과 `/title`, `/rename` 세션 이름 지정을 제공합니다.
- **숨은 기능 해제와 확장**: AGENTS.md 지원, 세션 메모리 해제, `opusplan[1m]` 모델 별칭을 추가합니다. MCP 시작 최적화로 시작 속도가 약 50% 빨라집니다.
- **4.0.0 신기능**: npm API, 샌드박스 스크립트 패치(`adhoc-patch`), 원격 config(`--config-url`), `unpack`/`repack` 명령이 추가되었습니다.

### 사용 시나리오
- Claude Code의 말투나 동작 규칙을 팀 방침에 맞게 시스템 프롬프트로 조정할 때 씁니다.
- 터미널 환경에 맞춰 테마와 스피너를 꾸밀 때 씁니다.
- 공유 Gist의 config를 `--apply`로 적용해 팀 설정을 통일할 때 씁니다.
- 직접 만든 패치를 npm 패키지나 스크립트로 배포할 때 씁니다.

### 기술 스택
- **TypeScript**, npm 패키지(`npx tweakcc`)이고 라이선스는 MIT입니다.
- Ink/React 기반 TUI를 사용합니다.
- 네이티브 Bun 바이너리는 **node-lief**(LIEF 바인딩)로 JS를 추출해 패치한 뒤 다시 패킹합니다. Apple Silicon 애드혹 서명도 지원합니다.
- 설정은 `~/.tweakcc/config.json`에 저장되며, Windows, macOS, Linux와 Nix를 지원합니다.

### 주목 이유
- 현재 **2,610 stars**를 기록하고 있습니다.
- Claude Code 사용자가 늘면서 에이전트 CLI를 개인화하려는 수요가 커졌습니다.
- 4.0.0에서 API, 원격 설정, AGENTS.md 지원이 추가되었습니다.
- 업데이트로 패치가 덮어써지는 문제를 해결하는 SessionStart 훅과 `keepPatchedBinaryOnUpdate`가 추가되었습니다.
- 별도 레포(claude-code-system-prompts)로 버전별 프롬프트 변경 이력도 제공합니다.

### 실용성 평가
- `npx tweakcc` 한 줄로 바로 써 볼 수 있고, `--restore`로 원복도 가능합니다.
- 검증 버전은 Claude Code **2.1.162**입니다. 다른 버전에서는 시스템 프롬프트 외 패치가 동작하지 않을 수 있습니다.
- 바이너리를 직접 수정하므로 Claude Code 업데이트 시 재적용이 필요합니다.
- `adhoc-patch`는 백업을 만들지 않고, 외부 스크립트는 악성 코드가 삽입될 수 있으므로 diff를 반드시 검토해야 합니다.
- 비공식 도구라 Anthropic 정책 변경 위험이 있습니다. 개인 환경 커스터마이징 용도로 적합합니다.

---

## 5. [git-town/git-town](https://github.com/git-town/git-town)

> Git branches made easy

- **Stars**: 3,398
- **Language**: Gherkin
- **Topics**: command-line, git, git-flow, productivity, workflow
- **License**: MIT

### 한줄 요약
Git Town은 Git 브랜치의 생성, 동기화, 배포(ship), 정리를 자동화하는 추가 Git 명령어 모음을 제공하는 MIT 라이선스 CLI 도구입니다.

### 주요 기능
- **기본 워크플로 자동화**: `hack`으로 최신 상태의 feature 브랜치를 만들고, `sync`로 기존 브랜치를 갱신하며 이미 배포된 브랜치를 제거합니다. `propose`로 PR/MR도 생성합니다.
- **Stacked changes 지원**: `append`, `prepend`, `detach`, `swap`, `combine`, `set-parent` 등으로 브랜치 스택을 유연하게 관리합니다.
- **동기화 범위 제어**: `contribute`, `observe`, `park`, `prototype`으로 브랜치별 sync 동작을 세밀하게 조정합니다.
- **오류 복구**: `continue`, `skip`, `undo`, `runlog`, `status`로 충돌이나 실수 후 안전하게 이어가거나 되돌립니다.
- **설정 및 편의성**: `init` 시각적 설정 도우미, `offline` 모드, bash/zsh/fish/PowerShell 자동완성을 제공합니다.

### 사용 시나리오
- 여러 개발자가 협업하는 모노레포에서 main 브랜치와 feature 브랜치를 매번 수동으로 rebase/merge하는 수고를 줄일 때
- 큰 변경을 작은 PR 여러 개로 쪼개 스택으로 리뷰받을 때
- Git Flow, GitHub Flow, GitLab Flow, trunk-based 개발 등 팀 워크플로에 맞춰 일관된 브랜치 운영을 하고 싶을 때

### 기술 스택
핵심 구현은 Go로 알려져 있으며, GitHub 언어 통계상 Gherkin이 주 언어로 표시됩니다. 이는 Cucumber 기반 end-to-end 테스트 시나리오가 매우 많기 때문입니다. README의 배지로 보아 e2e(cuke), unit, lint, Windows 테스트 CI를 갖추고 있으며, 문서 사이트는 Netlify로 배포합니다. 토픽은 command-line, git, git-flow, productivity, workflow입니다.

### 주목 이유
현재 star 수는 3,398개입니다. 최근 AI 코딩 에이전트 등으로 브랜치와 PR 생성량이 늘면서, 작은 변경 단위의 stacked changes 워크플로에 대한 관심이 커지고 있습니다. Git Town은 이를 CLI 수준에서 지원하는 성숙한 도구여서 이런 트렌드의 수혜를 받는 것으로 보입니다. 다만 README만으로는 이번 주 급등 원인을 단정할 수 없습니다.

### 실용성 평가
- **즉시 사용 가능**: 설치 문서와 `git town help`, 공식 웹사이트(git-town.com) 문서가 잘 갖춰져 있습니다.
- **성숙도**: 폭넓은 테스트와 다양한 명령어, `undo` 기능이 있어 안정적인 편입니다.
- **주의점**: 명령어가 많아 학습 곡선이 있습니다. 팀 단위로 도입하려면 브랜치 부모 관계 등 설정을 공유해야 합니다. 또한 `sync`나 `ship`처럼 히스토리를 바꾸는 동작은 먼저 개인 레포에서 익힌 뒤 적용하는 것이 안전합니다.

---
