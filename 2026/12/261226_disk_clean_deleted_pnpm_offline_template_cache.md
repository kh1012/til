---
type: "content"
domain: "devops"
category: "build-infra"
topic: "disk-clean 스크립트가 pnpm 오프라인 설치용 템플릿 사본을 지워 공유 store가 비고, 뒤이은 오프라인 설치가 ERR_PNPM_NO_OFFLINE_TARBALL로 깨진 문제"
updatedAt: "2026-12-26"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "disk-clean"
  - "pnpm-store-prune"
  - "offline-install"
  - "ERR_PNPM_NO_OFFLINE_TARBALL"
  - "plugin-builder"
  - "tmp-cleanup"

relatedCategories:
  - "build-infra"
  - "testing"
---

# disk-clean 스크립트가 pnpm 오프라인 설치용 템플릿 사본을 지워 공유 store가 비고, 뒤이은 오프라인 설치가 ERR_PNPM_NO_OFFLINE_TARBALL로 깨진 문제

> `~/.claude/skills/disk-clean/disk-clean.py`는 `$TMPDIR`의 오래된 항목을 지워 디스크를 확보한다. 이 스크립트가 `kit-install`·`plugin-builder-kit-install`(e2e 시험이 오프라인으로 다시 쓰는 템플릿 설치 사본)까지 지우고 뒤이어 `pnpm store prune`이 돌면, 그 사본만 참조하던 패키지가 공유 store에서 함께 지워진다. 다음 시험이 같은 템플릿을 오프라인으로 설치하려 하면 store에 tarball이 없어 `ERR_PNPM_NO_OFFLINE_TARBALL`로 깨진다. 2026-12-26 새벽 05:24 vitest 22건이 이 경로로 실패했다.

## 배경

- plugin-builder e2e 시험은 매번 새로 `pnpm install`을 돌리는 대신, 한 번 설치해 둔 템플릿 사본(`kit-install`, `plugin-builder-kit-install`)을 오프라인 모드로 복사해 쓴다. 템플릿 lock 파일(`pnpm-lock.yaml`)은 12월 6일 이후 바뀌지 않았고, 새 버전이 추가될 때마다 디렉터리가 하나씩 늘어 버전당 약 237MB를 차지한다.
- disk-clean은 04:30 launchd로 매일 돌며 `$TMPDIR`의 임시 디렉터리를 지운다. 이 사본들이 "오래된 임시 파일"처럼 보여 삭제 대상에 들어가 있었다.
- 사본을 지운 것 자체로는 바로 터지지 않는다. 문제는 그 뒤 `pnpm store prune`이 "참조하는 쪽이 없는 패키지"를 공유 store에서 지우는 단계에서 생긴다. 사본이 사라져 참조가 끊긴 패키지가 store에서도 함께 지워지면, 다음 오프라인 설치는 network 접근 없이 그 패키지를 받아올 방법이 없다.

## 핵심 내용

### 삭제 두 단계가 겹쳐야 터지는 문제라 재현이 늦게 됨

- disk-clean이 사본만 지우고 끝났다면 다음 테스트가 그 사본을 다시 만들며 넘어갔을 것이다. 깨지는 조건은 "사본 삭제 → 그 사이에 `pnpm store prune` 실행 → 참조 끊긴 패키지가 store에서도 삭제"까지 겹쳐야 한다.
- 이 때문에 증상(vitest 22건 실패, `ERR_PNPM_NO_OFFLINE_TARBALL`)과 원인(disk-clean의 TMP_SKIP 목록)이 로그상 멀리 떨어져 있었다. 실패 로그만 보면 pnpm 설치 실패로 보이지, disk-clean이 몇 시간 전에 지운 파일 때문이라는 연결이 바로 안 보인다.

### 고침: 지우지 말아야 할 이름을 skip 목록에 추가

- `TMP_SKIP` 정규식에 `kit-install`, `plugin-builder-kit-install`을 추가해 두 디렉터리를 삭제 대상에서 제외했다(`disk-clean.py:41-42`).
- SKILL.md에 "이 사본은 시험이 오프라인으로 다시 쓰는 템플릿 설치 사본이라 지우면 안 된다"는 근거를 남겼다. 다음에 디스크 정리 범위를 넓힐 사람이 같은 실수를 반복하지 않도록 지운 이유가 아니라 지우면 안 되는 이유를 코드 옆에 적어 둔 것.

## 정리

- "오래된 임시 파일을 지운다"는 규칙은 그 파일이 다른 도구의 상태(여기서는 pnpm 공유 store의 참조 카운트)와 묶여 있는지를 모른 채 적용하면 위험하다. 디렉터리 이름만 보고 지울지 정하지 말고, 그 디렉터리를 참조하는 다른 프로세스·캐시가 있는지부터 확인해야 한다.
- 증상과 원인이 시간상 멀리 떨어진 버그(새벽 정리 → 몇 시간 뒤 시험 실패)는 로그 하나만 봐서는 안 잡힌다. 정리 스크립트가 지운 것과 그 뒤 실패한 시험의 시각을 나란히 놓고 봐야 연결이 보인다.
