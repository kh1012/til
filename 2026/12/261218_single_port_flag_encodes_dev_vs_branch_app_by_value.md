---
type: "content"
domain: "devops"
category: "build-infra"
topic: "pnpm arena:dev 의 --remote-debugging-port · --new-port 두 플래그를 --port [N] 하나로 묶으며, 값 자체로 dev 앱과 브랜치 앱을 가른 설계"

updatedAt: "2026-12-18"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "plugin-builder"
  - "pnpm-scripts"
  - "cli-flags"
  - "cdp-port"
  - "electron-dev"
  - "argument-design"

relatedCategories:
  - "build-infra"
---

# pnpm arena:dev 의 --remote-debugging-port · --new-port 두 플래그를 --port [N] 하나로 묶으며, 값 자체로 dev 앱과 브랜치 앱을 가른 설계

> `pnpm arena:dev --remote-debugging-port=9520 --dev-login` 처럼 Chrome DevTools 포트를 지정하려면 플래그를 두 개(`--remote-debugging-port`, 둘째 dev 앱을 띄우려면 `--new-port`) 외워야 했다. AC-0335 작업에서 이 둘을 `--port [N]` 한 플래그로 합치며, "dev 앱이냐 브랜치 앱이냐"를 별도 플래그가 아니라 **넘긴 값이 고정 dev 포트(9520)와 같은지**로 갈랐다.

## 배경

- 기존에는 CDP(Chrome DevTools Protocol) 디버깅 포트를 고르는 방법이 두 갈래였다 — 기본 dev 앱은 `--remote-debugging-port=9520`, 에이전트 작업용으로 두 번째 앱을 띄우려면 `--new-port`(서버·미리보기·shell 포트 셋을 100씩 더해 가며 빈 묶음을 자동으로 고름)를 따로 써야 했다.
- 사용자가 `pnpm arena:dev --remote-debugging-port=9520 --dev-login` 명령을 보여주며 "`--port [port]`, port 없으면 빈 포트, 아규먼트로 간단하게 해줄 수 있나"라고 요청했다. 플래그 두 개와 그 조합 규칙을 매번 기억하지 않아도 되게 하자는 것이 목표였다.

## 핵심 내용

### 값으로 모드를 가르는 `takePort` / `portArgs`

- `scripts/lib/port-arg.mjs`에 `takePort(argv)`를 추가했다. `--port`, `--port N`, `--port=N` 세 형태를 받아 `{ on, port, rest }`를 돌려준다. 숫자가 없으면 `port: null`.
- `portArgs()`가 실제 분기를 결정한다:
  - `--port 9520`(dev 앱 고정 포트 `DEV_CDP`와 같음) → `--remote-debugging-port=9520`으로만 바뀜. 기존 "기본 dev 앱" 경로와 동일.
  - `--port N`(9520이 아닌 값) → `--new-port --remote-debugging-port=N`으로 바뀜. 기존 "둘째 앱" 경로와 동일.
  - `--port`(숫자 없음) → `freeCdpPort()`가 `devPortCandidates()`로 다른 브랜치가 쓰는 포트(`git config branch.<브랜치>.devport`)를 비키고, 서버·미리보기·shell 셋이 모두 비어 있는 가장 작은 포트 묶음을 골라 브랜치 앱 경로로 띄움.
- 즉 "어떤 앱을 띄울지"를 플래그 이름이 아니라 **값이 잘 알려진 상수(DEV_CDP)와 같은지**로 판정한다 — 플래그는 하나지만 의미는 값에 실려 있다.

### 충돌 방지와 호환

- `portArgs()`는 `rest`에 `--remote-debugging-port=`나 `--new-port`가 이미 섞여 있으면 바로 에러를 던진다. 새 플래그와 옛 플래그를 같이 쓰면 포트 지정이 겹쳐서 던져지는 것을 막기 위함.
- `--port` 자체는 Electron 프로세스로 넘기지 않는다 — CLI 인자를 소비해서 CDP 플래그로 바꿔 치환하는 역할만 한다.

## 정리

- 플래그를 줄이고 싶을 때 선택지는 "플래그 하나 + 분기 로직"과 "플래그 여러 개 유지"만이 아니다. 이번처럼 **값 자체에 의미를 싣고, 코드에서 그 값을 알려진 상수와 비교해 분기**하는 방법도 있다 — 단 그 상수(DEV_CDP = 9520)가 사용자에게도 익숙한 고정값일 때만 직관적이다.
- 값으로 모드를 가르는 설계는 "이 값이 두 모드 어디에도 안 걸리면 애매해진다"는 위험이 있다. 여기서는 포트 범위 검증(`1024 ~ 65535`)과 옛 플래그와의 동시 사용 금지로 애매한 경우를 아예 에러로 막아, 분기가 항상 명확하게 둘 중 하나로 떨어지게 했다.
- 자동으로 빈 값을 고르는 길(`--port`만 줬을 때)을 분기 중 하나로 넣을 때는, "이미 쓰이고 있는 범위"를 어떻게 아는지가 핵심이다 — 여기서는 실행 중 프로세스를 보는 대신 `git config`에 박아 둔 브랜치별 포트 표(`devport`)를 읽어, 아직 뜨지 않은 다른 브랜치의 자리까지 미리 비켜 갔다.
