---
type: "content"
domain: "backend"
category: "security"
topic: "OAuth MCP drop 라우트의 이름 검증 누락으로 CLI 인자 주입 가능"
updatedAt: "2026-12-22"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "argument-injection"
  - "cli-wrapper"
  - "oauth"
  - "mcp"
  - "input-validation"
  - "security-review"

relatedCategories:
  - "backend"
  - "architecture"
---

# OAuth MCP drop 라우트 — 이름 검증 누락이 CLI 인자 주입으로 이어진 경위

> 같은 MCP 연결 기능 안에서 login 라우트는 이름을 패턴 검증하고 drop 라우트는 하지 않아, MCP 이름 자리에 `--settings=/path` 같은 문자열을 넣으면 `claude mcp remove` 가 그대로 CLI 옵션으로 읽는다

## 배경

plugin-builder 의 AC-0423(MCP OAuth 로그인) 구현을 보안 리뷰하던 중 발견한 문제. `/api/mcp-link/drop` 라우트는 사용자가 등록 해제할 MCP 이름을 받아 내부에서 `claude mcp remove <name>` 을 실행한다. 같은 모듈의 login 라우트는 이름을 `ITEM_NAME_PATTERN` 으로 검증하는데, drop 라우트는 이 검증을 거치지 않고 이름 문자열을 그대로 자식 프로세스 명령에 넘긴다.

## 핵심 내용

### 문제가 생기는 경로

- MCP 이름은 사용자가 입력하는 문자열 — 등록할 때는 검증하지만, 해제할 때 쓰는 이름은 요청 바디에서 그대로 읽는다
- `claude mcp remove <name>` 을 자식 프로세스로 실행할 때 `<name>` 자리에 `--settings=/path/to/hijack.json` 같은 값이 들어가면, `claude` CLI 는 이를 MCP 이름이 아니라 자신의 전역 옵션으로 해석한다
- 결과적으로 MCP 이름 하나 전달하는 자리를 통해 CLI 의 다른 동작(설정 파일 경로 변경 등)을 끌어낼 수 있다

### 같은 기능 안에서 검증이 갈린 이유

- login 라우트는 새 이름을 등록하는 경로라서 처음부터 이름 패턴(`ITEM_NAME_PATTERN`)을 거친다
- drop 라우트는 "이미 존재하는 걸 지우는 것"이라는 전제로 짜여서, 들어오는 이름이 이미 검증된 값일 거라 가정하고 별도 검증을 넣지 않았다
- 같은 모듈에서 들어오고 나가는 두 라우트의 입력 신뢰 수준이 다르게 설계된 것이 원인 — "이 값은 이미 검증됐을 것"이라는 가정은 호출 경로가 하나 더 생기는 순간 깨진다

### 함께 발견된 인접 문제

같은 리뷰에서 같이 나온, 구조가 비슷한 문제 둘:
- `claude mcp get`/`logout` 이 CLI 출력의 Scope 줄을 읽지 않아, 로컬 등록이 없을 때 같은 이름의 user-scope 서버로 착각하고 logout 을 호출하면 사용자의 개인 Claude Code 인증 토큰까지 지워진다
- OAuth 등록을 계정별이 아니라 공유 디렉터리(`mcp-link/`)에 저장해서, 같은 OS 사용자 아래 다른 Arena 계정 둘이 같은 이름·URL 로 등록하면 토큰이 서로 덮어써진다

세 문제 모두 "내부적으로 생성한 값이니 안전할 것"이라는 가정이 경계(다른 라우트, 다른 계정)를 넘을 때 깨진 사례다.

## 정리

- 같은 리소스를 다루는 라우트가 여럿이면, 입력 검증은 리소스 단위가 아니라 **각 라우트 진입점마다** 다시 건다 — 한쪽에서 검증했다고 다른 쪽도 안전하다고 가정하지 않는다
- 사용자 입력 문자열을 자식 프로세스 명령에 넘길 때는 그 문자열이 CLI 옵션 형태(`-`로 시작)가 될 수 있는지부터 막는다
- 보안 리뷰에서 비슷한 패턴(검증 비대칭, 스코프 미확인, 공유 저장소)이 한 기능 안에서 세 번 반복됐다 — 한 기능을 빠르게 확장할 때 자주 나오는 실수 묶음으로 기억해둘 것
