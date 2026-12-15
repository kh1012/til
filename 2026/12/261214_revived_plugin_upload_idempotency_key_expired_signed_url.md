---
type: "content"
domain: "backend"
category: "build-infra"
topic: "삭제 뒤 되살린 플러그인을 같은 idempotency key로 다시 올리면 만료된 signed URL이 담긴 완료 티켓을 돌려받아 업로드가 실패하던 문제"
updatedAt: "2026-12-14"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "plugin-builder"
  - "plugin-sync"
  - "idempotency-key"
  - "signed-url"
  - "ac-0129"
  - "revived-plugin"

relatedCategories:
  - "build-infra"
---

# 삭제 뒤 되살린 플러그인을 같은 idempotency key로 다시 올리면 만료된 signed URL이 담긴 완료 티켓을 돌려받아 업로드가 실패하던 문제

> plugin-builder 의 플러그인 동기화(`apps/builder/server/adapters/remote/plugin-sync.ts`)에서, 지운 플러그인을 같은 내용으로 되살려 다시 올릴 때 idempotency key 가 그대로였다. 서버는 그 key 로 "이미 끝난 업로드"의 티켓을 그대로 돌려줬는데, 그 티켓의 signed URL 은 이전 업로드가 끝나며 이미 만료된 뒤였다. PUT 은 그 URL 로 보내지니 실패했다.

## 배경

- AC-0129 는 Windows 에서 플러그인 동기화를 재현 시험하던 중 발견됐다. 지운 플러그인을 되살려 같은 내용으로 다시 올리는 시나리오에서 업로드가 반복해서 실패했다(market-off 처리로 떨어짐).
- idempotency key 는 원래 같은 요청을 두 번 보내도 서버가 중복 처리하지 않게 하려고 쓴다. 문제는 "같은 key = 같은 결과를 돌려준다"가 "그 결과가 지금도 쓸 수 있다"를 보장하지 않는다는 점이었다. 서버는 완료된 업로드의 티켓을 캐시해 두고 같은 key 로 요청이 오면 그 캐시를 그대로 돌려주는데, 티켓 안의 signed URL 에는 자체 만료 시각이 있다.

## 핵심 내용

### 원인

- 되살린 플러그인이 같은 idempotency key 로 다시 업로드를 요청 → 서버가 이전에 끝난 업로드의 티켓(완료 처리됨, signed URL 만료됨)을 그대로 응답 → 클라이언트가 그 URL 로 PUT → 2xx 아님(`SignedRefusal`).
- "같은 key 로 재시도하면 안전하다"는 idempotency 의 일반 전제가, "티켓에 시효가 있는 signed URL" 이라는 이 시스템의 특수 사정과 부딪힌 경우다.

### 고친 방법

- 되살아난 플러그인의 서버 ID 를 `Set` 에 담아 추적한다. 되살아난 것으로 확인되면 첫 시도부터 기존 idempotency key 를 쓰지 않고 `${key}-${Date.now().toString(36)}` 처럼 시각을 붙인 새 key 를 써서 새 티켓(새 signed URL)을 받는다.
- `putSigned` 호출에 try-catch 를 둘러, `SignedRefusal` 이 나면(새 key 를 썼는데도 그 사이 다시 만료된 경우 포함) 한 번 더 새 key 로 재시도한다.
- 업로드가 끝나면 그 플러그인 ID 를 `Set` 에서 지운다.
- 되살림 여부와 무관하게, 받은 티켓이 만료까지 60초 안쪽으로 임박한("lapsed") 경우도 같은 새 key 재시도 경로를 탄다.

### 이 상태를 어디서 들고 있을지의 트레이드오프

- 이 되살림 `Set` 은 엔진이 아니라 **어댑터 인스턴스**에 둬서, 동기화 한 주기(cycle) 동안만 산다. 엔진은 `pickAdapters`(`remoteAdaptersOf`)로 `ready()` 를 부를 때마다 어댑터를 새로 만들기 때문에, 이 상태는 자동으로 주기마다 비워진다.
- 버린 대안: 되살림 여부를 `engine.ts` 의 `steps.ts` 를 거쳐 업로드 단계까지 끌고 가는 것. `steps.ts` 가 이미 300줄 목표에 닿아 있어 업로드 요청 모양까지 바꾸며 늘리고 싶지 않았다.
- 그래서 다음 주기에서 같은 되살림 플러그인이 또 실패하면 `Set` 상태 없이도 `SignedRefusal` try-catch 재시도가 같은 역할을 한다. "한 주기 안의 첫 시도만 최적화하고, 주기를 넘나드는 idempotency 는 lapsed 감지 + 재시도가 맡는다"로 책임을 나눈 결정이다.

## 정리

- idempotency key 재사용이 안전하려면 "서버가 같은 응답을 돌려준다"뿐 아니라 "그 응답 안의 자원이 아직 유효하다"까지 같이 봐야 한다. signed URL 처럼 자체 만료 시각을 가진 값이 응답에 끼어 있으면, 캐시된 완료 티켓이라도 그대로 못 쓸 수 있다.
- 상태(이 경우 되살림 추적 `Set`)를 어디에 둘지 고를 때, "그 상태가 없어도 커버되는 경로가 이미 있는가"를 먼저 물었다. try-catch 재시도가 cross-cycle 케이스를 이미 받쳐주고 있었기 때문에, `Set` 은 어댑터 생애주기에 맞춰 가볍게 둘 수 있었다 — 상태를 영구히 들고 있지 않아도 정확성이 깨지지 않는다.
