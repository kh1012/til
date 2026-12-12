---
type: "content"
domain: "backend"
category: "build-infra"
topic: "Windows에서 죽은 프로세스가 쥔 파일 핸들 때문에 FAST 임시 정리가 막힌 문제를 lab-first-digest의 기존 재시도 패턴을 꺼내 쓴 수정"
updatedAt: "2026-12-11"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "plugin-builder"
  - "windows-eperm"
  - "temp-cleanup"
  - "async-retry"
  - "pattern-reuse"
  - "regression-test"

relatedCategories:
  - "build-infra"
  - "testing"
---

# Windows에서 죽은 프로세스가 쥔 파일 핸들 때문에 FAST 임시 정리가 막힌 문제를 lab-first-digest의 기존 재시도 패턴을 꺼내 쓴 수정

> plugin-builder의 FAST 모드(`fast-ask.ts`)는 모델 호출이 끝나면 임시 디렉터리(`pb-fast-*`)를 `rmSync(cwd, {recursive, force})`로 지운다. Windows 11 배포판(0.89.0)에서 FAST가 과도하게 오래 걸린다는 BUILDER-363 신고가 들어왔고, 원인은 taskkill로 죽인 모델 프로세스가 여전히 그 디렉터리의 파일 핸들을 쥐고 있어 `rmSync`가 `EPERM`으로 실패하는 것이었다. 2026-12-11 수정은 새 해법을 짜지 않고, 같은 문제를 이미 풀어 둔 `lab-first-digest.ts`의 패턴(`removeTree` 재시도 + 시작 시 지연 정리)을 공용 모듈로 뽑아 FAST 쪽에도 그대로 적용했다.

## 배경

- `fast-ask.ts`는 `mkdtempSync`로 `pb-fast-*` 임시 디렉터리를 만들고, 답이 끝나는 `finish()`와 에러 처리 `.catch()` 두 자리에서 동기 `rmSync`로 지운다.
- Windows에서 모델 프로세스를 `taskkill`로 강제 종료해도 그 프로세스가 쥐고 있던 파일 핸들이 바로 풀리지 않는다. 이 상태에서 `rmSync`를 부르면 `EPERM`이 난다.
- 문제는 에러가 나는 것 자체가 아니라, 동기 `rmSync`가 재시도하는 동안 이벤트 루프를 막는다는 것이었다. 수정 전 코드로 같은 시험을 돌리면 8초 타임아웃으로 두 테스트가 죽고, `.catch()` 쪽의 `rmSync`는 EPERM을 그대로 던져 처리되지 않은 에러로 튀었다.

## 핵심 내용

### 같은 문제를 이미 다른 모듈이 풀어 놓았다

- `scripts/remove-tree.mjs`의 `removeTree()`는 `EPERM`·`EBUSY`·`ENOTEMPTY`·`EMFILE`·`ENFILE`을 재시도 대상으로 잡고 `[100, 400, 1500]ms` 지수 백오프로 최대 세 번 다시 지운다. 모듈 주석에 "Windows는 다른 프로그램이 쥔 파일도 `EPERM`으로 낸다"고 이미 적혀 있었다.
- `lab-first-digest.ts`는 1차 검수용 `pb-first-*` 임시 디렉터리를 지울 때 이미 이 `removeTree()`를 쓰고 있었다. 지우기 실패하면 에러를 다시 던지지 않고 로그만 남기고, 서버가 다시 뜰 때 `tidyFirstLeftovers()`가 1시간 넘은 디렉터리를 찾아 한 번 더 지운다.
- `fast-ask.ts`의 `EPERM` 문제는 이 패턴과 정확히 같은 문제였다. 새 알고리즘을 짤 필요 없이, 같은 지연 정리 구조를 FAST 쪽 이름(`FAST_TMP_HEAD`, `pb-fast-*`)에 맞춰 복사하면 끝나는 문제였다.

### 비차단과 지연 정리를 나눈 세 겹 구조

- `fast-tmp.ts`에 `dropFastDir()`를 새로 만들어, 기존 `REMOVE_RETRY_DELAYS_MS`에 `+3초`·`+5초`를 더 얹은 지연(`FAST_DROP_DELAYS_MS`)으로 재시도한다. 대기는 `pauseLoose()`(`ref: false`인 `sleep`)로 걸어 이벤트 루프를 막지 않는다. 실패해도 던지지 않고 로그만 남긴다 — 답은 임시 디렉터리가 안 지워져도 그대로 끝난다.
- `tidyFastLeftovers()`는 서버가 뜰 때 1시간 넘은 `pb-fast-*` 디렉터리를 찾아 한 번 더 지운다. `fast-gen-routes.ts`의 라우트 팩토리에서 호출한다.
- `leftoversOf()`는 못 지운 항목(심볼릭 링크·읽기 전용 파일·열 수 없는 폴더)을 분류해 한 줄 요약으로 남긴다. 완전히 못 지워도 왜 못 지웠는지는 다음에 볼 수 있다.

### 공용 모듈로 뽑아 중복을 없앴다

- `lab-first-digest.ts`에 있던 `firstLeftovers()`/`tidyFirstLeftovers()`를 `lib/temp-leftovers.ts`로 옮기고 이름을 범용화했다(`leftoversOf`/`tidyTempLeftovers`). `fast-tmp.ts`의 `tidyFastLeftovers()`는 이 공용 함수에 위임한다.
- `remove-tree-async.ts`의 `TreeHands` 타입에 `delays?: readonly number[]`를 더해, 호출하는 쪽이 자기 지연 배열을 넘길 수 있게 했다. 기본값은 그대로 `REMOVE_RETRY_DELAYS_MS`라 기존 호출은 그대로 동작한다.
- 결과로 수정한 파일은 4개, 새로 만든 파일은 4개(`fast-tmp.ts`, `temp-leftovers.ts`와 그 시험 파일들)인데, `lab-first-digest.ts`에서 중복 정리 로직 40줄을 걷어낸 덕에 전체 줄 수는 -26이다.

### 수정 전 코드로 같은 시험을 돌려 버그와 수정 효과를 같이 증명했다

- `fast-ask.cleanup.test.ts`는 `node:fs`의 `rmSync`와 `node:fs/promises`의 `rm`을 모킹해 Windows `EPERM`을 그대로 재현한다.
- 수정 전 코드로 이 시험을 돌리면: 정상 종료 경로와 중단 경로가 각각 8007ms·8005ms에서 타임아웃, 에러 경로는 `EPERM`을 처리하지 않은 예외로 던진다.
- 같은 시험을 수정 후 코드로 돌리면 8개 테스트가 97ms에 전부 통과한다. "고쳤다"는 주장이 수정 전 실패와 수정 후 통과를 같은 시험으로 비교한 결과라서, 재현 조건과 수정 효과가 분리되지 않고 한 쌍으로 남는다.

## 정리

- 버그가 "이 모듈에서 처음 보는 문제"처럼 보여도, 같은 레포 안의 다른 임시 디렉터리 정리 코드가 이미 같은 문제를 풀어 뒀을 수 있다. 새 재시도 로직을 설계하기 전에 `grep`으로 같은 류의 `mkdtempSync`/`rmSync` 쌍을 먼저 찾는 쪽이 — 실제로 `fast-answer.ts`·`fast-index.ts`(2곳)·`fast-update.ts`에도 같은 `rmSync({recursive, force})` 패턴이 남아 있다는 것도 이번 조사에서 같이 드러났다. 이번 수정 범위는 `fast-ask.ts` 하나지만, 같은 위험이 남은 자리를 알고 넘어가는 것과 모르고 넘어가는 것은 다르다.
- "지우지 못해도 던지지 않는다"와 "지우는 시도 자체가 이벤트 루프를 막지 않는다"는 서로 다른 속성이다. 동기 `rmSync`를 `try/catch`로만 감싸면 에러는 삼켜지지만 재시도 대기 중엔 여전히 블로킹된다. `pauseLoose()`처럼 `ref: false` sleep으로 대기를 걸어야 비동기 재시도가 실제로 논블로킹이 된다.
- 수정 전 코드에 같은 시험을 먼저 돌려 실패를 확인하는 단계를 거치면, "지금 통과한다"는 결과가 "원래부터 통과했다"와 구분된다.
