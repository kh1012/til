---
type: "content"
domain: "backend"
category: "build-infra"
topic: "pnpm 스크립트 접두사를 builder: 에서 arena: 로 바꾸자 커밋 메시지 정규식으로 판 올림 커밋을 찾던 병합 자동화 두 곳이 깨진 경위"
updatedAt: "2026-12-17"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "plugin-builder"
  - "pnpm-scripts"
  - "merge-automation"
  - "post-merge-docs"
  - "whats-new"
  - "regex"
  - "rename"

relatedCategories:
  - "build-infra"
---

# pnpm 스크립트 접두사를 builder: 에서 arena: 로 바꾸자 커밋 메시지 정규식으로 판 올림 커밋을 찾던 병합 자동화 두 곳이 깨진 경위

> plugin-builder PR #2248 이 `package.json` 의 pnpm 스크립트 23개를 `builder:*` 에서 `arena:*` 접두사로 한 번에 바꿨다. 이 바꿈은 이름만 고치는 일로 보였지만, 판 올림(version bump) 커밋 메시지가 `chore(builder): x.y.z` 형식을 그대로 쓰고 있었고, 병합 자동화 스크립트 두 곳이 그 문자열을 정규식으로 그대로 찾고 있었다. 스크립트 이름을 바꾼 커밋부터 그 두 정규식이 더는 매치하지 않았다.

## 배경

- AC-0301 작업으로 Windows 백엔드와 Mac 앱의 명령 이름을 `arena:` 로 통일했다. `builder:*` 별칭은 두지 않기로 했다 — 0.97.2 버전부터는 `arena:*` 만 쓴다.
- 판 올림 커밋은 `chore(builder): 0.97.1` 같은 메시지로 자동으로 만들어지는데, 이 메시지 접두사는 pnpm 스크립트 이름이 아니라 **커밋 메시지 포맷**이다. 스크립트 이름을 바꿀 때 이 커밋 메시지 포맷도 같이 `chore(arena):` 로 바뀌었다.

## 핵심 내용

### 깨진 자리 두 곳

- `tools/oc/post-merge-docs.mjs` 의 `skipReason()`(70번째 줄) — 판 올림 커밋을 자동 병합 처리에서 건너뛰려고 `/^chore\(builder\): \d+\.\d+\.\d+$/` 로 매치하고 있었다. `arena:` 로 바뀐 커밋 메시지는 이 정규식에 걸리지 않아, 판 올림 커밋이 더는 건너뛰어지지 않았다.
- `apps/builder/scripts/whats-new.mjs` 의 `bumpCommits()`(229번째 줄) — git 로그에서 최근 판 올림 커밋 두 개를 찾아 두 버전 사이 변경 내역을 뽑는 함수. `grep '^chore(builder): [0-9]'` 로 찾고 있었는데, 같은 이유로 새 커밋을 못 찾는다.
- 두 곳 다 "스크립트 이름을 바꾼다"는 작업 범위 밖에 있던, 커밋 메시지 문자열에 대한 숨은 의존이었다.

### 고친 방법

- `skipReason()`: `/^chore\(builder\): \d+\.\d+\.\d+$/` → `/^chore\((?:arena|builder)\): \d+\.\d+\.\d+$/`. 캡처가 필요 없으니 `(?:...)` 비캡처 그룹으로 alternation 만 추가했다.
- `bumpCommits()`: `grep '^chore(builder): [0-9]'` → `grep -E '^chore\((arena|builder)\): [0-9]'`. alternation 을 쓰려면 extended regex(`-E`) 플래그가 필요해서 같이 추가했다.
- 두 곳 다 **옛 형식을 빼지 않고 더했다** — 전환 기간 동안 PR #2248 이전 커밋(`chore(builder):`)과 이후 커밋(`chore(arena):`) 을 둘 다 인식해야 과거 이력을 읽는 기능(릴리즈 노트, 자동 병합 스킵)이 끊기지 않는다.

## 정리

- 이름 바꾸기(rename)는 "그 이름을 쓰는 곳을 코드에서 찾아 바꾸면 끝"이 아니다. 이번처럼 **커밋 메시지**, **로그 문자열**, **정규식 리터럴**처럼 코드 밖의 텍스트 포맷에 그 이름이 굳어 있을 수 있고, 이런 자리는 import/함수 호출처럼 타입 체커나 빌드가 잡아주지 않는다.
- 특히 자동화 스크립트가 커밋 메시지나 로그를 정규식으로 파싱하고 있으면, 그 정규식이 지금 어떤 이름에 묶여 있는지가 코드 리뷰 때 바로 안 보인다. 이름을 바꾸는 PR 에서는 `grep -rn "builder:" tools/ scripts/` 처럼 **스크립트 이름이 아니라 그 이름이 만들어내는 산출물(커밋 메시지, 로그 머리말)까지 넓혀서** 찾아야 한다.
- 전환기 호환은 새 형식과 옛 형식을 OR 로 더하는 쪽이, 옛 형식을 한 번에 지우는 쪽보다 안전하다 — 과거 커밋 이력을 읽는 기능은 전환 시점 이전 데이터도 계속 다뤄야 하기 때문이다.
