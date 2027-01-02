---
type: "content"
domain: "frontend"
category: "testing"
topic: "테스트가 화면 문구 원문을 그대로 검사해 한국어 문구로 바뀌자 깨진 문제"
updatedAt: "2027-01-01"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "i18n testing"
  - "localized copy assertion"
  - "test fragility"
  - "text.ai-use.ko.ts"
  - "past-view.test.ts"
  - "AC-0633"

relatedCategories:
  - "testing"
  - "i18n"
---

# 테스트가 화면 문구 원문을 그대로 검사해 한국어 문구로 바뀌자 깨진 문제

> Arena "오늘" 화면의 `past-view.test.ts`가 168개 테스트 중 1개만 실패했다. 원인은 테스트가 사용량 한도 초과 오류의 영문 문구 "Usage limit reached"를 그대로 기대값으로 박아 뒀는데, 실제 화면은 이미 `text.ai-use.ko.ts`의 한국어 안내 문구를 반환하고 있었기 때문이다.

## 배경

- AC-0633 "오늘" 다음 할 일 규칙 검증 작업 중 `today-step` 규칙 테스트(차례별 표시 조건, 해 본 사람 제외, 모르는 경우 처리, 7일 재표시, 하루 한 차례 제한)를 새로 작성해 돌렸다.
- 19개 파일 168개 테스트 가운데 167개가 통과했고, `past-view.test.ts`의 "시간이 다 된 것, 로그인, 받은 이유, 모르는 이유가 다르다" 케이스 1건만 실패했다.

## 핵심 내용

### 실패 원인

- `past-view.test.ts`는 `failTextOf({status:"error", problem:"result-error", detail:"Usage limit reached"})` 호출 결과가 영문 문구 "Usage limit reached"를 포함하는지 확인한다.
- 실제 반환값은 `shell/src/text.ai-use.ko.ts` 13행에 정의된 한국어 문구 "Claude 구독 사용량을 모두 사용해 응답하지 못했습니다. 초기화된 뒤 다시 보내거나 다른 실행 방식을 고르세요."였다.
- 문구를 고르는 경로는 `failTextOf` → `make-error.ts`의 `problemText`(run-problem-text) → `DOORS` 맵("agent-login", "ai-notice")으로 입구 차단 사유를 `MakeFail`로 바꾸는 구조다. 테스트가 작성된 시점 이후 이 경로의 출력 문구 정책이 영문에서 한국어 안내문으로 바뀌었는데, 테스트 기대값은 갱신되지 않았다.
- 테스트가 실패한 이유가 실제 버그(오류 처리 로직이 깨짐)가 아니라, 기대값이 지금 문구 정책을 따라가지 못해서라는 점은 실패 로그만 보고는 바로 구분되지 않았다 — `make-error.ts`와 `text.ai-use.ko.ts`를 같이 읽어야 "로직은 맞고 문구만 바뀌었다"는 결론이 나왔다.

## 정리

- 사용자에게 보이는 실제 문구(특히 번역 대상인 한국어 문구)를 테스트 기대값에 그대로 박아 두면, 카피만 바뀌어도 로직과 무관하게 테스트가 깨진다. 오류 종류를 구분하려면 문구 대신 `problem` 코드("result-error" 같은 안정적인 키)나 문구 함수가 어떤 DOORS 항목을 선택했는지를 검사하는 편이 문구 변경에 덜 취약하다.
- 이 테스트처럼 영문 문구를 기대값으로 쓴 코드가 남아 있다는 것 자체가, 화면 문구가 영문에서 한국어로 바뀐 시점에 테스트를 같이 갱신하지 않았다는 신호다. 문구 정책(카피)을 바꾸는 커밋은 해당 문구를 기대값으로 쓰는 테스트 검색(grep)까지 같이 포함해야 한다.
- 실패를 마주쳤을 때 "테스트 기대값을 지금 문구로 맞출지, 문구 자체를 되돌릴지"는 로직 문제가 아니라 카피 정책 문제이므로, 고치기 전에 그 문구가 의도한 변경인지부터 확인해야 한다.
