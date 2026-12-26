---
type: "content"
domain: "backend"
category: "security"
topic: "같은 보안 리뷰에서 나온 두 문제 — 잠긴 Key 파일 삭제가 서버에 반영 안 됨, PowerShell 복사 코드가 LF 뿐이면 줄 순서가 뒤집힘"
updatedAt: "2026-12-25"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "plugin-builder"
  - "AC-0477"
  - "security-review"
  - "file-lock"
  - "powershell"
  - "crlf"

relatedCategories:
  - "backend"
  - "devops"
---

# 같은 보안 리뷰에서 나온 두 문제 — 잠긴 Key 파일 삭제가 서버에 반영 안 됨, PowerShell 복사 코드가 LF 뿐이면 줄 순서가 뒤집힘

> plugin-builder 의 Windows 구현(AC-0477, Task 3w) 보안 리뷰에서 중요도 "important" 로 묶인 두 문제. 서로 다른 영역(Key 삭제, 클립보드 복사)이지만 둘 다 "파일 · 문자열 하나의 상태 변화가 다른 곳에 그대로 전달될 거라는 가정"이 깨진 사례다. 같은 커밋(`98dfdd7713`)에서 함께 고쳤다.

## 배경

- Task 3w(Windows 구현) 보안 리뷰에서 전체 5건(중요 2 · 경미 3) 가운데 중요 2건을 확인했다.
- 하나는 Key 파일 삭제 경합, 하나는 PowerShell 클립보드 복사의 줄바꿈 문제. 둘 다 "정상 경로에서는 안 보이고, Windows 의 특정 조건(파일 잠금, 옛 콘솔)에서만 드러나는" 유형이다.

## 핵심 내용

### 1. 파일이 잠긴 동안 Key 를 지우면, 서버는 지운 걸 모른다

- `apps/builder/electron/account-key.ts` — Windows 의 백신 같은 프로세스가 Key 파일을 잠그고 있으면(`EBUSY`) `remove()` 가 실제 파일 삭제에 실패한다.
- 기존 동작은 파일 삭제가 끝나야 서버에 "이 Key 없음"을 알리는 구조였다. 삭제가 막히면 서버는 계속 예전 Key 가 있다고 믿고 그걸 쓴다 — 사용자는 지웠다고 생각하는데 서버 쪽은 살아있는 상태.
- 고친 동작: 실제 파일 삭제 성공 여부와 상관없이 **삭제 요청이 들어오면 서버에 바로 `null` 을 민다.** 지우지 못한 계정은 `left` 맵에 남겨 반복 재시도 주기(`again()`/`store.sweep()`)마다 다시 삭제를 시도한다. 나중에 잠금이 풀려 파일이 다시 읽히더라도, 이미 `null` 로 민 Key 를 되살리지 않는다.
- 회귀 시험(`anthropic-key-main.test.ts`): "잠긴 동안 지우면 바로 거두고 받을 때까지 다시 넘긴다. 파일이 다시 읽혀도 되살아나지 않는다(AC-0477)" — 읽기·삭제 양쪽에 `EBUSY` 를 흉내 내고, 서버가 `null` 을 반복해서 받는지, 파일이 실제로 다시 읽혀도 Key 가 돌아오지 않는지를 확인한다.

### 2. PowerShell 에 복사한 코드가 LF 뿐이면, 옛 콘솔에서 줄 순서가 뒤집힌다

- `apps/builder/shell/src/run/tool-api/api-flow.ts` 의 코드 복사 처리:

```js
// Windows 의 옛 콘솔 창은 붙여 넣은 글의 줄을 CRLF 로 나눈다. LF 만 있으면 줄의 차례가 뒤집힐 수 있다
const text = now.lang === "ps" ? code.replaceAll("\n", "\r\n") : code;
```

- 코드 자체(JSON 페이로드의 값)는 그대로 두고, `lang === "ps"`(PowerShell) 인 경우에만 클립보드에 넣는 텍스트의 줄바꿈을 CRLF 로 바꾼다. 다른 언어는 건드리지 않는다.
- PowerShell 5.1 이 기본으로 쓰는 줄바꿈이 CRLF 라서, 복사한 코드가 LF 만 가지고 있으면 옛(레거시) 콘솔 창이 줄 순서를 뒤집어 보여준다 — 내용은 안 바뀌지만 화면에서는 줄이 거꾸로 붙여진다.
- 시험(`code.win32.test.ts`): "복사한 코드의 줄 끝은 CRLF 다. 본문은 같은 값이다" — CRLF 로 바꾼 뒤에도 JSON 본문 값 자체는 같다는 것까지 함께 확인한다.

## 정리

- 두 버그 모두 "이 상태 변화는 한 곳에서만 일어나고 끝난다"는 가정이 Windows 의 특수한 조건(파일 잠금, 레거시 콘솔) 아래서 깨진 경우다. Key 삭제는 파일 I/O 성공과 상태 전파를 분리하지 않아서, 줄바꿈은 언어별 대상 환경(콘솔)의 기본값을 신경 쓰지 않아서 생겼다.
- 고치는 방향도 같은 패턴: **파일 삭제 성공 여부와 서버 상태 전파를 분리**하고, **클립보드에 들어가는 문자열은 받는 언어·환경의 관례(PowerShell=CRLF)에 맞춰 따로 바꾼다.** 둘 다 "원래 값은 안 바꾸고, 전달 경로만 그 경로에 맞게 조정한다"는 공통 전략을 썼다.
