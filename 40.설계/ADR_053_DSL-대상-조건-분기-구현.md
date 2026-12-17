---
title: ADR - 053 DSL 대상 조건 · 화면 분기 구현
path:  euta-workspace / 40.설계 / ADR - 053 DSL-대상-조건-분기-구현
ref: SPEC_스크립트-안정화 · SPEC_test-script-dsl · ADR-051
---

# ADR - 053 DSL 대상 조건 · 화면 분기 구현

## 상태

채택 (2026-12-01). [SPEC_스크립트-안정화](SPEC_스크립트-안정화.md) 18-2 의 엔진 · 앱 구현 세부.

## 결정

- **대상 조건은 Playwright 로케이터에 1:1 로 옮긴다.** `resolveTarget` 이 `within` 을 먼저 풀어 그 로케이터를 기준으로 기본 대상을 찾고, `hasText` · `has` 는 `locator.filter({ hasText })` · `filter({ has })`, 상태는 `getByRole` 옵션(`checked` · `selected` · `pressed` · `expanded`), `nth` 는 마지막. `has` 대상은 페이지 기준으로 만들어 넘긴다(Playwright 가 후보 요소 안에서 찾는다).
- **스키마**: `within` · `has` 는 대상 스키마를 다시 쓰는 재귀(zod getter). 상태 키는 `role` 과 함께만(`name` 과 같은 규칙). JSON Schema 출력도 재귀 그대로.
- **`describeTarget` 은 기존 대상 문장을 바꾸지 않는다** — 새 키가 있을 때만 `within(...)` · `hasText="..."` · `has(...)` · ` selected=true` 를 붙인다. 결과 기록 · 판정 비교가 옛 문장에 기대고 있기 때문.
- **`expect.state`**: 요소 하나의 상태를 `evaluate` 로 읽는다 — 체크 상자 · 라디오는 `checked` 속성(property), `<option>` 은 `selected`, 그 밖은 `aria-*="true"`. 다른 DOM 조건처럼 `timeout` 까지 재시도. 상태가 다르면 실패(`ExpectationFailure`)이고, 18-1 판정에서 대상이 있으므로 「실패(값)」.
- **`branch`**: 실행기 안에서 `poll`(100ms 간격)로 경우를 순서대로 확인해 첫 경우를 고른다. 고른 경우의 단계는 그룹과 같은 `runSequence`(실패 뒤 나머지 건너뜀)로 돌리고 id 는 `N.k.m`. 결과 `StepResult.branch = { case, when }`. 경우가 실행된 분기만 그룹처럼 컨테이너(실행 요약 · MCP 실패 목록에서 빼고 스크린샷 없음) — 맞는 경우가 없으면 분기 자체가 실패(건너뜀) 단계로 집계되고 스크린샷을 남긴다. 안 맞으면 `otherwise: error` → 실패, `skip` → 건너뜀(오류 문장 남김).
- **단계를 도는 곳 모두**가 `branch.cases[].steps` 를 본다: 검증(`validateStep` — 정확한 경로), 클라우드 비밀값 위치 규칙 · OS 입력 검사, `needsOsInput`, 선택자 점검(`collectTargets` — 경우의 `when` 대상은 점검하지 않음: 고르지 않은 경우의 화면은 원래 없다), 실행 결과 ↔ 원문 매핑(`runStepInfo` · 판정 `rawAt` — `N.k.m` 의 k 로 경우 선택), 판정 묶음 키(`canonStep`), MCP 실패 요약. YAML 다시 쓰기(`rewriteScript`)는 `branch` 를 잎 단계로 다뤄 주석까지 그대로 유지된다(단위 테스트).
- **판정**: 맨 위 그룹의 `role` 이 추정보다 먼저 — `setup` → 막힘, `check` → 추정이 준비여도 확인으로 판정. 구조 대상 판단(`isStructuralTarget`)은 대상 자신 또는 `within` · `has` 가 CSS 이면 구조. 대상이 0개일 때 (1) 상태 조건을 뺀 대상이 있으면 실패(값, note "element found in another state") (2) `within` 범위가 없으면 범위를 대상으로 문구 · 없음 · 구조 판정(note "scope (within) not found"). 실패한 단계가 `branch` 자체(맞는 화면 없음)면 대상 근거 없음 → 실패(기타).
- **구조 선택자 경고**: 엔진 `structuralTargetWarnings(script)` — 확인 단계(`expect` 의 대상 조건 · `wait.for` · `branch.when`)의 CSS(중첩 포함). 앱 `save_script` 결과와 엔진 MCP `validate_script` 결과에 `warnings` 로(없으면 키 없음). 저장 · 유효 판정은 바꾸지 않는다.
- **표시**: 한글 문장 — 대상 앞에 범위(“'에셋 관리' 대화상자 안 '확인' 버튼”), 상태 형용사(“선택된 '폰트' 탭”), 뒤에 포함(“('홍길동' 포함)”, “('삭제' 버튼 있는)”). `expect.state` 는 “'이미지' 탭 선택된 상태”. `branch` 는 “화면 분기: 먼저 보이는 화면에 따라 (경우 N개)” + 경우마다 한 줄(`details`, 단계를 한 카드로 보이는 화면도 읽히게) + 자식(`children`). 묶음은 “묶음: (준비) …”. 보고서 HTML 은 그룹 옆 “준비” · “확인” 배지, 분기 단계에 “(분기: N번 — 조건)”. 앱 아이콘은 `Split`.
- **AI 지침**: 엔진 MCP cheatsheet · 앱 AI 기본 지침(대상 규칙 한 줄) · TC 변환 지침(`role` · `branch` · 데이터 값 고정 금지) · 시연 녹화 정리 · 플러그인 `write-test-script` 스킬.

## 고려한 대안

- **상태를 대상 조건으로만** — 상태가 다르면 「대상 없음」이 돼 판정이 틀린다(값이 다른 실패여야 함). `expect.state` 를 따로 둠.
- **`within` 을 CSS 범위 문자열로** — 사용자 기준 대상을 끝까지 쓰자는 목적과 어긋남. 대상 문법 그대로 재귀.
- **`hasText` 정규식 지원** — 3회차에서 정규식이 필요한 건 2건. 기존 `text` 와 해석이 달라져 더하지 않음(남는 사유로 기록).
- **`branch` 를 `wait` 의 확장으로** — 고른 경우에 따라 다른 단계를 실행해야 하므로 별도 단계.
- **편집기 화면에 구조 선택자 경고** — 사람에게는 18-1 판정 「확인 못 함(구조)」 이 이미 같은 정보를 준다(사용자 결정: AI 저장 때만).

## 결과

- 엔진: 단위 `dsl-conditions` 13 · E2E `conditions` 7(픽스처 `/conditions` 두 판 — 구조가 바뀌어도 사용자 기준 대상 통과 · CSS 는 「확인 못 함(구조)」, 상태 다름 → 「실패(값)」, 스냅샷에서 상태 조건 개수 = 실제 화면, `/start` 약관 뜸 · 안 뜸 같은 스크립트 통과, `otherwise`, 명시 `role` 우선) · MCP `validate_script` 경고. 엔진 전체 280 통과(창 띄우는 4개 건너뜀).
- 판정 E2E(약 30회 연속 실행)는 전체 병렬 실행에서 60초를 넘겨 그 테스트만 180초로 늘림(단독 약 60초).
- 앱: `save_script` 경고 단위 테스트, E2E `dsl-182`(준비 묶음 + 분기 + 범위 · 상태 대상 스크립트가 두 판에서 세트 실행 통과, 스크립트 상세 문장 · 캡처 확인).
- 오프라인 측정(3회차 CSS 판정 54건): SPEC 검증 결과 참고.
- 클라우드: 서버 저장 검증 · 러너 · 웹 문장은 엔진 `link:` 라 다시 배포로 받는다(배포 전에는 새 키가 저장 검증에서 거절될 것 — 코드로 확인). 웹 단계 아이콘(`ui/StepIcon`)에 `branch` 한 줄은 아직 없다 — 다시 배포 때 함께.
