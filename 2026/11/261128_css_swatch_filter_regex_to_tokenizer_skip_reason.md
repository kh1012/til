---
type: "content"
domain: "backend"
category: "css"
topic: "테마 미리보기용 CSS 필터를 정규식 하나에서 토큰 단위 파서로 바꾸고, 규칙별로 걸러진 이유를 줄 번호와 함께 남긴 결정"
updatedAt: "2026-11-28"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "css"
  - "tokenizer"
  - "shadow-dom"
  - "sanitization"
  - "theme-preview"

relatedCategories:
  - "typescript"
---

# 테마 미리보기용 CSS 필터를 정규식 하나에서 토큰 단위 파서로 바꾸고, 규칙별로 걸러진 이유를 줄 번호와 함께 남긴 결정

> `server/lib/swatch-components.ts`의 `scopeComponents`는 사용자 테마의 `components.css`를 플러그인 미리보기(shadow root)에 안전하게 넣기 전에 걸러낸다. 전에는 정규식 하나(백틱이나 `url(`)에 걸리면 파일 전체를 말없이 뺐다. TS2에서 이걸 토큰 단위로 블록을 순회하며 규칙별로 통과/탈락을 가르고, 탈락한 규칙마다 줄 번호와 이유를 남기는 방식으로 바꿨다.

## 배경

견본(Components 탭)과 플러그인 미리보기는 같은 `components.css`를 서로 다른 검사 결과로 받고 있었다. 정규식 검사를 통과한 CSS만 미리보기에 실렸는데, 검사에 걸리면 파일 전체가 통째로 빠지고 이유도 남지 않았다. 그 결과 견본은 부모 테마 모양으로, 플러그인 미리보기는 사용자 테마 모양으로 서로 다르게 보였고, 사용자는 왜 자기 CSS가 안 먹히는지 알 수 없었다.

## 핵심 내용

**토큰 단위 순회로 바꿨다**: `swatch-walk.ts`의 `skip`/`items`/`clean`/`outside`/`splitList`가 `theme/css-tokens.ts`의 `stringEnd`/`isEscape`/`escapeAt`을 호출해, 브라우저 CSS 파서와 같은 지점에서 주석·따옴표·이스케이프를 건너뛰며 구문을 분할한다. 이 덕에 따옴표 문자열 안의 이스케이프(`content:"\2713"`)나 `data:` URL처럼 안전한 패턴과, `&` 없는 중첩 규칙(그 안의 `@media`/`@supports`/`@container`, 중첩 `@keyframes`)처럼 지원 가능한 패턴을 구분해 살릴 수 있게 됐다 — 정규식 하나로는 이 구분이 안 됐다.

**판정을 파일 단위가 아니라 규칙 단위로 내린다**: `scopeComponents`가 먼저 `checkComponents`로 전체 사전 검사를 하고(여기서 실패하면 파일 전체가 한 이유로 빠짐), 통과하면 `scopeRules`가 블록 하나씩 돌며 `blockBad`(선택자·헤더의 위험 문자)와 `bodyBad`(`:host`/`:scope` 중첩, 지원 안 하는 at-rule, `:root` 안의 중첩 규칙)로 각 블록을 판정한다. `scopeSelector`는 선택자를 `.ks-root` 스코프로 좁히거나, 바깥을 가리키는 선택자(`>`, `+`, `~`로 시작)는 거부한다.

**탈락 이유를 타입으로 고정했다**: `SwatchReason`이 `nesting`/`escape`/`angle`/`selector`/`root-nested`/`font-face`/`at-rule`/`keyframes`(+ 사전 검사 쪽의 `syntax`)로 유니온 타입이고, `SwatchSkip`이 `{ reason, line, name? }`로 줄 번호와 at-rule 이름까지 남긴다. 이 이유가 `swatch-notes.ts`를 거쳐 `ThemeSwatchBand`(경고 밴드)와 Composites 탭의 각 조각 아래에 한 줄씩 노출된다. 한 파일에서 보여줄 수 있는 이유 개수는 `SWATCH_SKIP_MAX = 20`으로 상한을 둬 밴드가 끝없이 길어지지 않게 했다.

## 정리

정규식 하나로 전체를 거르는 방식은 구현이 간단한 대신 두 가지를 못 한다 — 안전한 패턴과 위험한 패턴을 세밀하게 가르지 못하고, 어디가 왜 빠졌는지 사용자에게 알려줄 수 없다. 토큰 단위로 블록을 순회하도록 바꾸면 이 둘을 같이 얻는다. 판정 단위를 파일에서 규칙으로 낮추는 선택이 핵심이었고, 그 대신 판정 결과를 구조화된 타입(`SwatchReason`/`SwatchSkip`)으로 고정해야 UI까지 일관되게 이어진다.
