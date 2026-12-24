---
type: "content"
domain: "devops"
category: "build-infra"
topic: "pr(Mac) 채널 배포는 같은 범위·버전·커밋의 dv 배포 기록이 정확히 일치해야 통과하고, Windows(follow) 는 dv 기록 대신 macOS 빌드 자체만 본다"
updatedAt: "2026-12-23"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "plugin-builder"
  - "arena-tag-nightly"
  - "deploy-promote"
  - "AC-0303"
  - "release-gate"
  - "dv-pr-channel"

relatedCategories:
  - "build-infra"
---

# pr(Mac) 채널 배포는 같은 범위·버전·커밋의 dv 배포 기록이 정확히 일치해야 통과하고, Windows(follow) 는 dv 기록 대신 macOS 빌드 자체만 본다

> plugin-builder 의 Nightly 태그 절차(`arena-tag-nightly` 스킬)로 9190 범위에 pr 를 올리던 중, dv 배포 기록이 없어 빌드 전에 멈추는 자리를 만났다. 세 배포 채널(dv · pr(Mac) · Windows follow)이 서로 다른 조건으로 막혀 있는 구조이고, 그 근거는 AC-0303 결정 10-3 로 코드 주석에도 그대로 남아 있다.

## 배경

- Nightly 버전을 올릴 때 차례는 버전 올리기 → PR 병합 → 태그 → (다른 자리에서) 배포다. 태그를 단 뒤 dv Nightly 를 먼저 올리고, 같은 버전으로 pr(Mac) Nightly 를 올리려 했다.
- pr 빌드가 "같은 범위 dv로 낸 적이 없는 버전입니다" 메시지와 함께 빌드 전에 멈췄다. dv를 먼저 올려야 하는 이유와, Windows(follow) 는 왜 같은 검사에 걸리지 않는지가 처음엔 분명하지 않았다.

## 핵심 내용

### 배포 채널마다 다른 조건

| 9190 배포 | 필요한 것 |
|---|---|
| dv | 태그만 있으면 됨 |
| pr(Mac) | 태그 + 같은 범위·같은 버전·같은 커밋의 dv 배포 기록 |
| Windows(follow) | 같은 자리에 먼저 올라간 macOS 배포. dv 기록은 보지 않음 |

### 코드 위치

- `apps/builder/scripts/deploy.promote.plan.ts`
  - `promoteSourceOf(scope)`(20행) — pr 배포의 원천 자리를 항상 "같은 범위의 dv"로 고정한다. 다른 범위의 dv 기록으로는 대신할 수 없다.
  - `judgePromote(opts)`(25~60행) — dv 기록 사본(`dvCopy`)이 없거나, 버전이 다르거나, 채널·범위가 요청한 `source`와 다르면(47행 조건) 실패 처리한다. 범위·버전·커밋이 모두 일치해야 통과한다.
  - 51행의 에러 메시지: `` `같은 범위 dv(${source})로 낸 적이 없는 버전입니다(${version}). dv 기록 사본이 없습니다: ${at}` ``
  - 이 판정은 `deploy.promote.ts`(9190 경로)와 `deploy.s3.promote.ts`(S3 경로) 양쪽에서 호출된다.
  - Windows(follow) 쪽은 `deploy.follow.plan.ts`/`deploy.follow.s3.plan.ts`에 따로 있고, dv 기록이 아니라 "같은 자리에 먼저 올라간 macOS 빌드"가 있는지만 확인한다.
- 설계 근거는 `deploy.promote.plan.ts`(12행), `deploy.s3.promote.ts`(31행), `deploy.ts`(47·62행), `deploy.promote.ts`(19~20행) 등 여러 파일의 주석에 "배포 계획 P4 · R2, AC-0303 결정 10-3"로 반복해서 남아 있다.

### 이렇게 막아 둔 이유

- dv 에서 실제로 확인한 버전만 pr(Mac) 로 내보내기 위한 게이트다. dv 기록을 건너뛰고 pr 를 바로 올리는 경로는 코드상 없다 — `promoteSourceOf` 가 소스를 고정하고 있어서, 호출하는 쪽에서 임의로 다른 범위나 "기록 없음"을 넘길 수 없다.
- 9190 에서만 dv 단계를 건너뛰는 변형을 만들 수는 있지만, 그러면 dv 에서 확인하지 않은 버전이 pr 로 나갈 수 있어 지금은 하지 않는다.

## 정리

- 배포 채널이 여럿일 때, "같은 버전이니 다른 채널도 통과하겠지"는 코드 레벨에서 검증되는 가정이 아닐 수 있다. 이번 경우 pr 는 dv 기록의 범위·버전·커밋 전부를 정확히 비교하는 `judgePromote` 를 거치는데, Windows follow 는 아예 다른 조건(앞서 올라간 macOS 빌드)으로 판정한다 — 같은 "다음 채널로 넘기기"처럼 보여도 내부 게이트 함수가 채널마다 다르면 동작도 달라진다.
- 결정 근거(AC-0303 10-3)가 에러 메시지 문자열만이 아니라 관련된 모든 파일의 주석에 반복해서 적혀 있었다. 나중에 "왜 이렇게 막아뒀지"를 코드만 보고 되짚을 수 있게, 설계를 바꿀 때 근거를 주석으로 남기는 방식이 실제로 도움이 됐다.
