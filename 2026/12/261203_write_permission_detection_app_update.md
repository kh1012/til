---
type: "content"
domain: "backend"
category: "electron"
topic: "쓰기 권한 없는 폴더의 앱 업데이트를 replace 단계가 아니라 pre-flight에서 막은 설계"
updatedAt: "2026-12-03"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "electron auto-update"
  - "write permission"
  - "accessSync"
  - "release-update-main"
  - "pre-flight check"

relatedCategories:
  - "electron"
  - "desktop-app"
---

# 쓰기 권한 없는 폴더의 앱 업데이트를 replace 단계가 아니라 pre-flight에서 막은 설계

> 같은 "쓰기 권한 없음"이라도 원인 폴더에 따라 처리를 다르게 분기해야 했다.

## 배경

- `/Applications/Adobe Creative Cloud` 폴더에 설치된 Plugin Builder가 업데이트 중 `Permission denied`로 반복 실패한다는 사용자 보고가 들어왔다.
- admin 인증 다이얼로그 없이 조용히 실패하는 게 문제였다. 원인은 번들을 교체하는 시점이 아니라 그 전, 부모 폴더의 쓰기 권한에 있었다.

## 핵심 내용

### 원인

- macOS에서 앱 번들을 새 버전으로 바꾸려면 부모 폴더에 쓰기 권한이 있어야 한다.
- `/Applications/Plugin Builder.app`은 교체 시 admin 인증을 띄울 수 있지만, `/Applications/Adobe Creative Cloud` 같은 다른 벤더가 만든 폴더는 그 인증 경로를 타지 않고 그냥 실패한다.

### 해결: pre-flight 체크 + 폴더별 분기

- `releaseInstallTarget()`에 다운로드를 시작하기 전 쓰기 권한을 확인하는 단계를 추가했다. `accessSync(path, W_OK)`로 검사하는 `canWrite()` 헬퍼를 만들고, 검사 대상 폴더를 `InstallTargetDeps`로 주입해 테스트에서 교체할 수 있게 했다.
- 분기는 세 갈래다.
  - `/Applications/Plugin Builder.app`: 부모 폴더가 쓰기 불가여도 예외로 통과시킨다. 교체 시점에 admin 인증을 시도하는 기존 경로를 그대로 쓴다.
  - `~/Applications`: 보통 쓰기 가능하므로 정상 진행.
  - 그 외(`/Applications/Adobe Creative Cloud` 등): pre-flight에서 `not-writable`로 막고 다운로드 자체를 시작하지 않는다.
- 새 타입 `InstallTargetWhy`에 `not-writable` 이유를 추가하고, 막힐 때 사용자에게 보여주는 안내를 "쓰기 권한이 없는 폴더에 있는 앱이라 바꿀 수 없습니다. Plugin Builder를 응용 프로그램 폴더로 옮긴 뒤 다시 열어 주세요"로 썼다.
- translocated, 읽기 전용 볼륨, 환경변수 오버라이드, Windows 경로 같은 기존 분기는 그대로 두고 손대지 않았다.

### 테스트

- mock 기반 테스트로 Adobe Creative Cloud 시나리오(not-writable), `~/Applications`(정상), `/Applications/Plugin Builder.app` 예외, 기존 분기 불변을 각각 확인했다.
- 실제 파일시스템을 쓰는 통합 테스트도 추가했다. `mkdtempSync`로 임시 폴더를 만들고 `chmodSync(0o555)`로 실제로 쓰기를 막아 `not-writable` 판정이 나오는지 검증한다. macOS가 아니거나 root로 실행 중이면(`process.getuid?.() === 0`) 권한 제약이 의미 없으므로 건너뛴다.

## 정리

- 같은 "쓰기 권한 없음" 에러라도, 그 폴더가 자기 앱의 설치 폴더(admin 인증 가능)인지 다른 벤더의 폴더(인증 경로 없음)인지에 따라 처리를 분기해야 조용한 반복 실패를 막을 수 있다.
- 에러를 교체 시점에 일단 던지고 보는 대신, 다운로드 전 pre-flight에서 검사해 막으면 사용자에게 더 빨리, 더 명확한 안내를 줄 수 있다.
