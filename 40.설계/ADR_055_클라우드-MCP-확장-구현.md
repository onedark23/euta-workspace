---
title: ADR-055 - 클라우드 MCP 확장 구현
path:  euta-workspace / 40.설계 / ADR-055 클라우드 MCP 확장 구현
ref: PLAN_euta-cloud C11 · SPEC_클라우드-MCP(2026-12-15 확장) · ADR-028 · ADR-051 · ADR-052
---

# ADR-055 - 클라우드 MCP 확장 구현

> 상태: 채택 (2026-12-15) · 단계 C11 · 설계: [SPEC_클라우드-MCP](SPEC_클라우드-MCP.md) · 바탕: [ADR-028](ADR_028_클라우드-MCP-구현.md)(원격 MCP) · [ADR-051](ADR_051_실행-판정-구현.md)(판정 엔진) · [ADR-052](ADR_052_실행-판정-앱-구현.md)(앱 판정)

## 결정

1. **판정 계산 = 러너가 `euta judge`, 서버가 준비 단계 보정.** 서버에서 `judgeRun` 을 직접 부르지 않는다.
   - 근거: `judgeRun` 은 실패 단계의 대상 근거를 DOM 스냅샷에서 읽을 때 Chromium 을 띄운다. 서버 이미지는 브라우저 없이 엔진을 설치한다(`PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1`, Dockerfile 주석 "never launches a browser"). 서버에서 부르면 배포본에서 실패한 실행마다 예외가 나고, 로컬 테스트는 엔진 링크의 브라우저로 통과해 드러나지 않는다.
   - 러너: 엔진이 `failed` · `error` 로 끝나고 `run.json` 이 있으면 `euta judge <run-dir> --json` 을 엔진과 같은 정제 환경으로 실행(상한 90초, 넘으면 프로세스 그룹 종료, 판정 중에는 heartbeat 로 임대 유지). 출력은 문자열 값마다 러너의 비밀값 마스킹을 거쳐 `verdict.json` 으로 실행 폴더에 쓰고 결과 파일과 함께 올린다. 판정 실패는 경고 로그만 남기고 실행 결과에 영향 없음.
   - 서버: 종료 보고(`finish`) 때 `verdict.json` 을 읽고, 프로젝트의 준비 단계 키(삭제되지 않은 스크립트의 현재 버전, K = 3 — 앱과 같음)로 `judgeRun` 의 준비 규칙을 적용(`services/verdict.ts` `withSetupGroups`): 실패 단계의 맨 위 단계 키가 준비 키이고 그룹이 `role: check` 가 아니면 `blocked` + `blockedBy`, `reason` · `note` 제거, 대상 근거 유지. 러너에는 프로젝트 스크립트가 없어서 이 보정만 서버가 한다.
   - 판정 형식은 엔진 `RunVerdict` 그대로.
2. **저장 = `runs.verdict` jsonb**(마이그레이션 `0006_run_verdict`, null 허용). `failed` · `error` 로 끝난 실행만 저장하고, 끝난 상태가 취소 · 시간 초과로 바뀌면 저장하지 않는다. 결과 파일이 만료돼도 남는다. `passed` 는 상태에서 `{ verdict: "passed" }` 로 만든다.
3. **도구 출력**
   - `get_run`: 판정 전체 + 세트의 `children` 마다 짧은 판정.
   - `list_runs`: 실행마다 짧은 판정(`verdict` · `reason` · `stepId` · `step` · `blockedBy` 의 단계 · 이름 · `firstCheck`). 후보 · 대상 명세는 `get_run` 에서만.
   - 판정이 없으면 `verdict: null` + `verdictNote`: 아직 끝나지 않음 · 판정 대상 아님(시간 초과 · 취소 · 중단 · 건너뜀) · 러너가 판정을 올리지 않음(판정 기능 이전 실행 · 판정 실패) · 결과 파일 만료 · 세트(항목별은 `children`).
4. **판정 기능 이전 실행은 계산하지 않음** — 서버에서 다시 계산하려면 브라우저가 필요(결정 1). 결과 파일이 있어도 `null` + 사유.
   - 로컬 실행 올리기(`local_upload`)는 앱이 판정한 `verdict.json`([ADR-052](ADR_052_실행-판정-앱-구현.md))이 폴더에 있으면 그대로 저장(앱의 준비 단계 키로 계산된 값). 없으면 `null` + "올린 로컬 실행 폴더에 판정이 없음".
5. **첫 확인(`firstCheck`) 계산 안 함** — `passedBefore` 는 앞선 실행 폴더가 필요하고 러너에는 없음.
6. **예약 도구** — `routes/schedules.ts` 의 POST · PATCH · DELETE 본문을 `createSchedule` · `updateSchedule` · `deleteSchedule`(ctx, principal, project, …)로 옮겨 REST 와 MCP 가 함께 쓴다(동작 변경 없음).
   - 같은 검사: 공유 스키마 · 대상 · 환경 존재 · 주기(cron 해석 · 최소 10분 간격) · 같은 권한(`schedule.manage` = 편집자 이상, 토큰 권한과 좁은 쪽) · 같은 작업 로그(행위자 "AI — <토큰 주인> (<토큰 이름>)").
   - MCP 입력: 대상은 스크립트 경로 또는 세트 이름 · id, 환경 · 예약은 이름 또는 id. 예약 이름은 유일하지 않아 같은 이름이 여럿이면 id 요구.
   - 바꿀 수 있는 항목은 SPEC 대로 이름 · 대상 · 환경 · 주기 · 켜기/끄기. 시간 제한 · 실패 시 재실행은 웹 · 앱에서.
   - 하루 상한은 웹과 같이 예약이 돌 때 적용(넘으면 `skipped`). 만들 때 따로 검사하지 않음.
7. **`update_environment`** — `routes/environments.ts` PATCH 본문을 `updateEnvironment` 로 옮겨 함께 쓴다.
   - 입력 스키마는 `environment` · `name` · `vars` 만. 기본 `z.object` 는 모르는 키를 조용히 버려 AI 가 주소를 바꿨다고 오해할 수 있으므로 이 도구만 `looseObject` 로 받아, 다른 키(`baseUrl` · `allowedDomains` · `credentials` · `makeDefault` 등)가 있으면 `FIELD_NOT_ALLOWED` 도구 오류를 돌려주고 아무것도 바꾸지 않는다.
   - `vars` 는 PATCH 와 같이 전체 교체(도구 설명에 `get_project` 로 먼저 읽기 안내). 변수 이름 규칙 · 자격증명처럼 보이는 이름 거절은 공유 스키마 그대로.
   - 공유 `environmentUpdateSchema` 는 `vars` 가 없으면 `{}` 로 채우므로 MCP 는 `vars` 를 받았을 때만 넘긴다.
8. **오류 문구** — `NAME_TAKEN` → "이름 중복 — …". 주기 간격 위반 등은 기존 `VALIDATION_FAILED`("입력 오류 — runs must be at least 10 minutes apart …").
9. **설명 문구** — `list_schedules` 의 "web/app only" 제거, `get_project` · `get_run` · `list_runs` · 서버 안내문(instructions)에 판정 · 예약 · 환경 범위 추가. `MCP_TOOL_NAMES` 18개.

## 검증

| 구분 | 내용 | 결과 |
|---|---|---|
| 단위 | `test/verdict.test.ts` — 준비 그룹 실패 → 막힘(근거 유지 · `reason` 제거), 다른 단계 · `role: check` · 준비 키 없음 · 없는 단계 · 원문 없음 · 통과는 그대로 | 2건 통과 |
| MCP 스모크 | `test/mcp.test.ts` 11 → 14건 — 도구 18개 · 쓰기 7개 `readOnlyHint=false` · `update_environment` 입력 속성 4개 / 판정: 러너 판정 + 스크립트 3개 공통 그룹 → 막힘, 자기 확인 단계 실패 유지, 통과, `verdict.json` 없음 → null + 사유, 취소 → "판정 대상 아님", 결과 파일 만료 후 유지, `list_runs` 짧은 판정 / 예약: 만들기 · 이름으로 수정 · 끄기(다음 시각 없음) · 켜기 · 삭제, 5분 간격 · 없는 스크립트 · 없는 환경 · 대상 둘 · 잘못된 시각 거절, 읽기 토큰 · 보기 역할 거절, 작업 로그 행위자 / 환경: 변수 · 이름 변경(이름만 바꿔도 변수 유지), 주소 · 허용 도메인 · 테스트 계정 · 기본 환경 키 거절, 자격증명 같은 변수 이름 거절, 이름 중복, 읽기 토큰 · 보기 역할 거절, 주소 · 허용 도메인 · 클라우드 실행 가능 · 테스트 계정 암호문 · 변경 시각 · 기본 환경이 그대로, 작업 로그 / 모든 도구 결과 · 서버 로그에 테스트 계정 값 · 거절된 계정 값 0건 | 통과 |
| 마이그레이션 | `test/migration-0006.test.ts` — 0005 까지 적용한 DB 에 실행 1건을 넣고 0006 적용 → `verdict` jsonb null 허용, 기존 값 유지 · `verdict` null | 통과 |
| 러너 E2E | `packages/runner/test/mcp-e2e.test.ts` +1 — 실제 러너 + 엔진(Chromium) + 픽스처 사이트, 버튼 이름이 다른 스크립트 → `failed` · `wording` · 단계 3 · 후보 "로그인", `list_runs` 짧은 판정, 결과 · 로그에 계정 값 0건. 기존 통과 실행의 `list_runs` 판정 `passed` | 통과 |
| 로컬 올리기 | `test/local-upload.test.ts` +1 — 실패 실행 폴더의 `verdict.json` 저장, 통과 실행은 저장 안 함 | 통과 |
| 전체 | `pnpm -r typecheck` · euta-cloud vitest 37 파일 373건(`fdc3999` 기준) | 통과 |
| 플러그인 | `npm test` 12건 · `claude plugin validate`(임시 `CLAUDE_CONFIG_DIR`) | 통과 |

- shared · web 변경 없음 → 웹 E2E 생략. 배포(dev 클러스터) · 실제 Claude Code 연결 1회(PLAN C11 완료 기준)는 하지 않음.

## 대안

| 대안 | 제외 이유 |
|---|---|
| 서버에서 `judgeRun` + 서버 이미지에 Chromium 설치 | 이미지 수백 MB 증가 · 메모리 상한 1Gi 서버 파드에서 브라우저 실행 · 배포 설정 변경 필요 |
| 서버에서 스냅샷 없이 `judgeRun`(`run.json` 만 복사) | 대상 근거(값 다름 · 문구 다름 · 대상 없음 · 구조)가 빠져 판정이 실행 상태 반복 수준 |
| 준비 단계 키를 러너에 넘겨 러너가 전부 계산 | 클레임 응답(공유 타입) 변경 + CLI 에 키 입력 옵션 추가(엔진 변경) 필요. 서버 보정이 더 작음 |
| 조회 때마다 판정 계산 | 결과 파일 만료 후 판정이 사라지고 조회가 느려짐 |
| `update_environment` 를 기본 `z.object` 로(모르는 키 버림) | 주소를 넘긴 AI 가 바뀐 줄 알 수 있음. 명확한 거절이 SPEC 의도 |

## 한계 · 후속

- 첫 확인(`firstCheck`) 표시 없음, 판정 기능 이전 실행은 판정 없음.
- 결과 파일의 `verdict.json` 은 러너 판정(준비 단계 보정 전)이라 `get_artifact` 로 읽은 값과 `get_run` 의 판정이 다를 수 있음(막힘 보정). 기준은 `get_run`.
- 웹 화면 · REST `RunDto` 에는 판정을 아직 싣지 않음(MCP 만).
- `judge` 명령이 없는 옛 엔진으로 만든 러너 이미지는 판정을 올리지 않음(경고 로그, `verdictNote`). 러너 이미지는 엔진과 함께 다시 빌드 필요.
- 준비 단계 키는 실패한 실행이 끝날 때마다 프로젝트 스크립트를 모두 읽어 계산(앱의 1분 캐시 없음). 스크립트 수가 크게 늘면 캐시 검토.
- 기존 REST 동작: PATCH `/environments/:envId` 에 `vars` 를 빼고 보내면 공유 스키마 기본값 때문에 변수가 비워짐. 웹 화면은 항상 `vars` 를 보내 드러나지 않음. 이번 변경에서는 고치지 않음.

## 커밋

- euta-cloud `feeae0d`(예약 · 환경 변경 공유 함수, 동작 변경 없음) · `e056ddb`(판정 · 예약 · 환경 도구, 마이그레이션, 러너 판정, 테스트) · `fdc3999`(판정 중 임대 유지 · 문자열 값 마스킹 · 로컬 올리기 판정)
- euta-claude-plugin `6b4d0dc`(README "euta cloud 연결" · skill `cloud-test-script`)
