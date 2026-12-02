---
type: "content"
domain: "backend"
category: "api"
topic: "Naver 검색 API 약관이 AI 처리를 금지해 LLM 요약 설계를 규칙 기반 집계로 바꾼 결정"
updatedAt: "2026-12-01"

satisfaction:
  score: 0
  reason: ""

keywords:
  - "naver api hub"
  - "검색 api 이용약관"
  - "llm 요약"
  - "데이터 파이프라인"
  - "real-estate-feeds"

relatedCategories:
  - "data"
  - "llm"
---

# Naver 검색 API 약관이 AI 처리를 금지해 LLM 요약 설계를 규칙 기반 집계로 바꾼 결정

> 외부 API를 가져올 수 있다는 것과 그 결과를 LLM에 넣어도 된다는 것은 별개의 문제다.

## 배경

- `real-estate-feeds` 프로젝트에서 뉴스·블로그·카페 검색 결과를 Claude로 요약해 부동산 뉴스 브리프를 만들 계획이었다.
- 구현에 들어가기 전 Naver API HUB 이용약관을 확인하면서 설계를 막는 제약을 발견했다.

## 핵심 내용

### 약관 제약

- Naver 검색 API(블로그, 뉴스, 카페, 웹, 이미지, 지식iN, 지역, 검색어트렌드)는 2026-09-07부터 적용되는 약관으로 검색 결과를 AI 입력, 학습, 모델 개선, 평가, AI 결과 노출에 쓰는 것을 금지한다.
- 서드파티 제공, 검색 결과 자체의 수익화도 금지 대상이다.
- display-only(AI 처리 없이 링크만 노출)에 대한 예외 조항은 명시돼 있지 않다.
- 약관이 바뀐 배경: Naver가 검색 데이터를 전략 자산으로 보고, 자체 AI Tab 서비스를 내놓으면서 생성형 AI 확산에 대한 경쟁 우위를 지키려는 의도로 추정.

### 대응: 설계 전환

- Claude 요약 설계를 접고 키워드 집계 중심의 규칙 기반 처리로 바꿨다.
  - Naver API HUB(블로그/뉴스/카페) 결과는 키워드 빈도 집계로 이슈를 식별하고, 감성 비율은 키워드 출현 빈도로 추정한다(새 텍스트 생성 없음).
  - 화면에는 원문 스니펫과 링크만 노출한다.
  - 정부 보도자료(data.go.kr `policyNewsService2` API), YouTube 댓글(옵션)로 소스를 보강한다.
  - Claude 연동은 정책 콘텐츠에 한정한 유료 옵션으로만 조건부 검토하고, 2단계 범위에는 포함하지 않는다.

### 부가로 겹친 API 이전

- Naver 검색 API 자체가 2026-06-25에 API HUB로 이전되면서 인증 방식도 바뀌었다.
- 기존 NCP 계정의 IAM 키(`ncp_iam_*`)는 API HUB에서 401을 반환한다. HUB 안에서 앱을 등록해 발급받은 Client ID/Secret만 동작한다.
- 도메인(`openapi.naver.com` → `naverapihub.apigw.ntruss.com`), 검색 경로, 인증 헤더(`X-Naver-Client-Id` → `X-NCP-APIGW-API-KEY-ID`)도 모두 바뀌었다. 응답 구조(`total`, `items`)는 그대로다.
- 쿼터: 검색류 월 775,000건 통합 한도, 키당 초당 50회. 현재 무료지만 유료 전환 가능성이 약관에 명시돼 있다.

## 정리

- 외부 검색 API를 LLM 파이프라인에 끼워 넣기 전에 이용약관의 "AI 처리 금지" 조항을 먼저 확인해야 한다. 가져올 수 있는 데이터와 LLM에 넣어도 되는 데이터는 다른 질문이다.
- 약관 위반 리스크를 피하는 대안은 완전한 규칙 기반 처리(키워드 집계, 원문 링크 노출)로 전환하는 것. AI 요약이 꼭 필요한 영역(정책 콘텐츠)만 범위를 좁혀 별도 유료 레이어로 분리한다.
