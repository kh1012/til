---
type: "content"
domain: "devops"
category: "build-infra"
topic: "claude --resume 세션에서 total_cost_usd를 매 턴 더해 비용을 10배 넘게 과대 집계한 오류"
updatedAt: "2026-12-04"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "claude code cli"
  - "total_cost_usd"
  - "--resume"
  - "--output-format json"
  - "cost tracking script"

relatedCategories:
  - "build-infra"
  - "automation"
---

# claude --resume 세션에서 total_cost_usd를 매 턴 더해 비용을 10배 넘게 과대 집계한 오류

> CLI가 응답마다 돌려주는 값이 "이번 턴 비용"이 아니라 "지금까지 누적 비용"이었다. 그걸 모르고 매 응답마다 변수에 더해 나갔더니, 실제 사용액의 10배 넘는 숫자가 나왔다.

## 배경

- Claude Platform의 business credit(구독 한도와 별도)로 Fable 5.2를 실행해 작업을 시키고, 끝나면 비용을 집계해 상한($100) 안에 있는지 확인하는 흐름을 만들었다.
- 처음에는 Claude Code를 백그라운드로 한 번 실행해 끝내는 방식(이력서 웹 앱 구현)을 썼다. 이건 단발 실행이라 `total_cost_usd` 값 하나만 읽으면 끝이라 문제가 없었다.
- 이어서 "본인 터미널에서 API key로 크레딧 대화를 계속 이어 나가고 싶다"는 요청에 맞춰 `~/.claude-credits/brainstorm/talk.sh` + `render.py` 를 만들었다. `claude -p --resume <session-id> --output-format json` 으로 한 턴씩 보내고, 응답의 `total_cost_usd` 를 매번 누적 변수에 더해 로그에 썼다.
- 사용자가 Console의 Billing 페이지에서 "총 비용 $90.52"를 보고 "괜찮은 거 아니냐"고 물었을 때, 스크립트가 보고한 크레딧 대화 비용은 $60.91이었다. 다른 사용 내역을 찾아봐도 그 차이($25.3)의 원인이 안 나왔다.

## 핵심 내용

### 원인

- `claude -p --resume` 로 같은 세션을 이어갈 때 JSON 응답에 들어있는 `total_cost_usd` 는 그 턴 하나의 비용이 아니라 **세션이 시작된 뒤 지금까지의 누적 비용**이다.
- 스크립트는 이 값을 "이번 턴 비용"으로 해석해서 매 응답마다 러닝 합계에 그대로 더했다. 턴이 쌓일수록 이미 포함돼 있던 이전 비용이 몇 번이고 다시 더해지는 구조라, 21턴짜리 대화에서 실제 비용의 몇 배로 부풀려졌다.
- 처음 보고한 "크레딧 대화 $60.91"은 이렇게 과대 집계된 값이었다. 사용자가 "오늘 이전 사용 내역이 있고, 오늘 Console 값은 $5.67"이라고 알려준 시점에 모순이 드러났고, 토큰 수 기준으로 다시 계산해 보니 실제는 그 10분의 1 수준이었다.

### 고친 방식

- `render.py` 에서 매 응답마다 `cost - prev`(이번 응답의 누적값 - 지난 응답의 누적값)로 그 턴의 실비용만 뽑아내고, 세션별 마지막 누적값을 `costs.txt.json` 에 따로 저장해 다음 턴의 `prev` 로 쓰게 고쳤다.
- `--resume` 으로 이어지는 세션이 바뀌면(새 대화 시작 등) 이전 `prev` 가 없거나 더 크므로, `cost >= prev` 일 때만 차이를 쓰고 아니면 `cost` 자체를 그 턴 비용으로 썼다.

## 정리

- CLI나 SDK가 스트리밍/턴 단위로 돌려주는 비용 필드가 "이번 요청 비용"인지 "세션 누적 비용"인지는 필드 이름만 보고 짐작하지 말고 직접 확인해야 한다. `total_cost_usd` 라는 이름은 오히려 누적값이라는 뜻에 더 가까웠다.
- 누적값을 매 턴 또 더하면 오류가 선형이 아니라 턴 수에 비례해서 커진다. 사용자가 다른 경로(Console Billing)로 실제 금액을 봤을 때 처음 발견됐다 — 자체 집계 로직 하나만 믿고 상한을 판단했으면 못 잡았을 오류다.
