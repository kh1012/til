---
type: "content"
domain: "devops"
category: "performance"
topic: "claude-mem observer의 field 압축 단계가 base64 스크린샷을 그대로 LLM 압축 호출에 실어 보내 cache 토큰의 87%를 소모한 문제"
updatedAt: "2026-12-30"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "claude-mem"
  - "observer"
  - "base64"
  - "field-optimizer"
  - "cache-token"
  - "worker-service"

relatedCategories:
  - "build-infra"
  - "testing"
---

# claude-mem observer의 field 압축 단계가 base64 스크린샷을 그대로 LLM 압축 호출에 실어 보내 cache 토큰의 87%를 소모한 문제

> claude-mem observer는 tool 출력이 16,000자를 넘으면 field-optimizer의 압축 호출로 넘긴다. 이 압축 로직에 base64 전용 처리가 없어서, Read로 읽은 이미지나 playwright 스크린샷의 100KB+ base64 문자열이 그대로 LLM 호출 payload에 섞여 들어갔다. 42분 구간에서 이미지 압축 호출 110건이 텍스트 압축 호출 24건보다 47배 많은 토큰(분당 258,991 대 5,500)을 썼고, 이미지는 전체 관찰의 54%에 불과했지만 cache 토큰의 87%(69.3M/79.9M)를 차지했다.

## 배경

- claude-mem은 세션의 tool 호출을 observer가 관찰·요약해 `~/.claude-mem/claude-mem.db`에 저장한다. 관찰 필드가 커지면 `field-optimizer.ts`가 LLM 한 번 호출로 80% 축소를 목표로 압축한다(`EO()`/`SO()` 함수, 타임아웃 180초).
- 이 압축 프롬프트는 파일 경로·식별자·에러 코드는 보존하고 반복·상투구는 지우도록 설계돼 있지만, base64 문자열을 다른 텍스트와 구분하는 로직이 없다. 이미지·스크린샷도 똑같이 "텍스트"로 취급해 압축 호출에 통째로 넘어간다.
- `Read`는 기본 스킵 목록(`CLAUDE_MEM_SKIP_TOOLS`: ListMcpResourcesTool, SlashCommand, Skill, TodoWrite, AskUserQuestion)에 없어서 이미지 파일을 읽을 때마다 base64가 그대로 관찰에 실린다. `CLAUDE_MEM_MEDIA_INFERENCE_ENABLED`는 기본 false라 옵저버 모델로 이미지 추론을 보내지는 않지만, 그 설정은 field 압축 단계에는 적용되지 않는다 — 이미지 추론과 field 압축은 별개의 경로다.
- quota 쿨다운 뒤 큐에 쌓인 관찰(1,156건, 전체의 54%)이 한꺼번에 처리되면서 하루 주기로 5시간짜리 사용량 폭증이 반복되고 있었다. 설치된 버전은 13.24.1(2026-09-06)로, 당시 최신인 18.1.2(2026-12-29)보다 100일 이상 뒤처져 있었다.

## 핵심 내용

### 측정으로 드러난 비용 구조

- 이미지 압축 호출 1건당 평균 약 99,000토큰, 텍스트 압축 호출 1건당 약 9,600토큰 — 7배 차이.
- 42분 구간: 이미지 호출 110건이 10,877,636토큰(분당 258,991), 텍스트 호출 24건이 231,005토큰(분당 5,500). 이미지:텍스트 토큰 소모 비율 47:1.
- 1,156건의 이미지 관찰이 69.3M cache 토큰을 생성 — 관찰 수로는 54%지만 토큰으로는 87%. 이미지 1건당 텍스트 1건보다 6.5배 비쌈.
- playwright 스크린샷(전체 페이지 캡처)은 100K+ 문자로 특히 커서 압축 호출이 절반 가까이 타임아웃되고 축소 없는 단순 truncation으로 넘어갔다 — 압축을 시도하는 비용만 내고 압축 효과는 못 받는 경우.

### 고침: 압축 로직이 아니라 직렬화 단계에서 base64를 끊음

- `field-optimizer.ts`의 압축 로직 자체를 고치지 않고, `worker-service.cjs`의 로깅 함수(`Tme`)에 `__omitB64` 패치를 넣어 `JSON.stringify` 시점에 2,000자 넘는 base64 문자열을 `[base64 omitted: N chars]`로 바꿨다. 133,792자 payload가 86자로 줄었다.
- 패치 직후 측정: 압축 토큰이 분당 258,991 → 9,087(96.5% 감소), 이미지 압축 호출은 0건. 97%였던 "base64 포함 관찰 파일" 비율도 0%로 떨어짐.
- 패치는 임시방편이라 18.1.2로 업그레이드하며 `TOP_OF_MIND`·`TOP_OF_MIND_LAYER3`·`AUTO_UPDATE`·`MEDIA_CAPTURE_ENABLED`를 모두 false로, `CLAUDE_MEM_OBSERVER_ACCOUNT`를 `'session'`으로 설정. 업그레이드 전 DB를 `~/.claude-mem/backups/pre-18.1.2-261230`에 백업했고, 마이그레이션 시험에서 관찰 117,780건·요약 11,189건이 그대로 보존되는 것을 확인한 뒤 적용했다.
- 업스트림 18.1.2의 `src/sdk/prompts.ts`에는 `stripImagePayloadsFromField`가 이미 들어 있어서, 설치돼 있던 13.24.1(9월)에는 없던 기능이 그 사이 업스트림에 추가돼 있었다는 것도 확인됨. 플러그인을 업데이트만 했어도 겪지 않았을 문제.

## 정리

- "압축 단계가 있으니 큰 데이터는 알아서 줄어들 것"이라는 가정이 틀렸다. field-optimizer의 압축은 반복·상투구를 줄이는 텍스트 요약이지, base64 같은 비정형 바이너리 데이터를 다루도록 설계되지 않았다. 압축이 있다는 사실과 압축이 그 데이터 종류에 맞게 동작한다는 사실은 별개로 확인해야 한다.
- 설정값(`CLAUDE_MEM_MEDIA_INFERENCE_ENABLED: false`)이 이미지 관련 비용을 전부 막아준다고 믿기 쉽지만, 그 설정은 옵저버 모델로의 이미지 추론 경로 하나만 막을 뿐 field 압축이라는 다른 경로는 건드리지 않는다. 비용이 발생하는 경로가 여러 개면 설정 하나로 다 막혔는지 각 경로별로 따로 확인해야 한다.
- 4개월 묵은 플러그인 버전 차이가 이미 업스트림에서 고쳐진 문제를 로컬에서 다시 겪게 만들었다. 토큰 사용량이 비정상적으로 보일 때는 로컬 패치부터 찾기 전에 설치된 버전과 최신 버전의 변경 이력부터 비교하는 편이 빠를 수 있다.
