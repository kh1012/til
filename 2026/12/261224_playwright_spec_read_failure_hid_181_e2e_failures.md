---
type: "content"
domain: "devops"
category: "build-infra"
topic: "Playwright 가 spec 하나를 못 읽으면 실행이 전부 멈춰, e2e 181개가 \"main 기존 실패\"로 숨겨졌다"
updatedAt: "2026-12-24"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "plugin-builder"
  - "AC-0457"
  - "playwright"
  - "test-run"
  - "notRun"
  - "contract-dist"

relatedCategories:
  - "build-infra"
---

# Playwright 가 spec 하나를 못 읽으면 실행이 전부 멈춰, e2e 181개가 "main 기존 실패"로 숨겨졌다

> plugin-builder 의 12-24 밤 판(main post-merge e2e)에서 spec 파일 하나가 모듈을 import 하지 못해 Playwright 실행 자체가 멈췄다. 그 판에서 하나도 돌지 못한 e2e 181개가 "main 기존 실패"로 기록돼, 그 뒤로 실제로 깨진 시험이 있어도 병합을 막지 못하는 상태가 이어졌다.

## 배경

- `test-run.mjs` 는 main 판에서 새로 나온 실패를 `test-cache/known-failures.json` 에 기존 실패로 쌓아 두고, 이후 PR 시험이 그 목록에 있는 실패를 "기존 실패"로 넘긴다(배포를 막지 않음).
- 12-24 밤 판에서 spec 하나가 export 를 읽지 못했다. Playwright 는 spec 목록 가운데 하나를 읽지 못하면 그 실행 전체를 멈추는 동작이라, 그 판에 포함된 e2e 181개가 전부 돌지 못한 채 끝났다.
- 이 181개가 `failures` 로 기록되면서 known-failures 에 그대로 쌓였다. 이후 PR 시험에서 이 spec 들이 실제로 깨져도 known-failures 에 있는 "기존 실패"로 분류돼 병합을 막지 않는 상태가 됐다.

## 핵심 내용

### notRun 과 failures 의 구분

- 읽지 못했거나 도구가 멈춰 **하나도 돌지 못한 시험**은 `failures` 가 아니라 `notRun` 에 이유와 함께 따로 적는다(`docs/session-rules.md` 39~41행).
- main 판에서 notRun 시험은 그 시험의 앞 판 실패를 그대로 이어 간다(판단 보류) — 돌지 못했다는 사실만으로 "지금 실패"라고 단정하지 않는다.
- 브랜치(PR) 판에서는 다르다: main 기준에 그 spec 이 있어도 notRun 이면 새 실패로 막는다. 읽지 못한 상태로 넘어가는 것 자체가 그 브랜치의 인프라 문제일 수 있기 때문.

### 코드 위치

- `tools/oc/unread-specs.mjs` — Playwright 가 하나도 돌지 못한 판에서 `--list` 로 spec 목록을 반씩 갈라가며 읽지 못하는 spec 을 찾는다(상한 `READ_MAX` 40). 찾은 뒤 나머지 spec 은 다시 돌린다.
- `tools/oc/main-red.mjs` — notRun 시험을 새 실패와 같은 알림 줄에 "돌지 못한 시험 N" 으로 따로 센다. failures 집계와 섞이지 않는다.
- `apps/builder/shell/contract-source.test.ts` — 이번 12-24 사고를 회귀 시험으로 남긴 케이스("e2e 시험 코드도 같은 원본을 읽는다"). e2e 의 `tsconfig.json` paths 가 vitest·vite 와 같은 원본 경로를 가리키는지 확인한다.

### 같은 날 겹친 원인: 계약 꾸러미 dist 가 낡아 있었다

- spec 을 못 읽은 원인 자체는 `packages/builder-contract` 의 `dist` 가 원본보다 오래된 상태였던 것. 잠금 파일이 그대로면 `pnpm install` 이 `prepare` 를 돌리지 않아 dist 를 새로 빌드하지 않는다.
- e2e 시험 코드는 `apps/builder/e2e/tsconfig.json` 의 paths 로 원본을 바로 읽지만, dist 를 읽는 다른 코드 경로가 낡은 dist 를 읽다가 export 를 찾지 못했다.
- `tools/oc/contract-dist.mjs` 가 mtimeMs 비교로 dist 가 낡았으면 시험 전에 새로 빌드한다. test-run 이 시험 앞에 자동으로 부르고, 손으로 맞출 때는 `node tools/oc/contract-dist.mjs`.

## 정리

- "하나도 못 돌았다"와 "돌려봤더니 졌다"를 같은 칸에 적으면, 외부 요인(spec 못 읽음, 도구 멈춤)으로 생긴 공백이 그대로 "기존 실패" 로 굳어 이후의 진짜 실패를 가려 버린다. notRun 을 failures 와 분리한 것은 이 혼동을 막는 조치다.
- main 판과 브랜치 판에서 notRun 을 다르게 다루는 것도 의도적이다 — main 은 "판단 보류(앞 기록 유지)", 브랜치는 "막음(그 브랜치 책임)". 같은 상태라도 어느 쪽 시험이냐에 따라 안전한 기본값이 반대다.
- 원인 조사 없이 넘어갔으면 181개짜리 구멍이 이후 계속 "기존 실패"로 묻혔을 것 — spec 수가 많을수록 이상 신호(한 판에서 갑자기 수백 개가 실패로 잡힘)를 놓치기 쉬웠던 사례.
