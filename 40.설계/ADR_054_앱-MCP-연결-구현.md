---
title: ADR-054 - 앱 MCP 연결 구현
path:  euta-workspace / 40.설계 / ADR-054 앱 MCP 연결 구현
ref:
---

# ADR-054 - 앱 MCP 연결 구현

> 상태: 채택 (2026-12-15) · 단계 19 (19-1 앱 MCP 제공 · 19-2 외부 AI 연결 · 19-3 `get_run` 판정) · 설계: [SPEC_앱-MCP](SPEC_앱-MCP.md) · 관련: [ADR-008](ADR_008_MCP-서버-도구-설계.md) · [ADR-012](ADR_012_앱-로컬-서버-라이브-스토어.md) · [ADR-015](ADR_015_앱-AI-채팅-Agent-SDK.md) · [ADR-051](ADR_051_실행-판정-구현.md) · [ADR-052](ADR_052_실행-판정-앱-구현.md)

## 결정

### 연결 방식 (앱 MCP 엔드포인트)

1. **로컬 소켓 + 첫 줄 토큰** — macOS · Linux = 유닉스 소켓, Windows = named pipe(`\\.\pipe\euta-mcp-<무작위>`). 소켓 파일은 OS 임시 폴더 아래 본인 전용 폴더(`mkdtemp`, 0700)에 둔다. macOS 유닉스 소켓 경로 상한(약 104바이트) 때문이며, 앱 데이터 폴더 경로는 개발 · E2E 에서 이 상한을 넘는다.
2. **접속 정보 파일** `<앱 데이터 폴더>/mcp-endpoint.json` = `{ protocol: 1, address, token, pid }`, 권한 0600. 앱을 켤 때마다 새 토큰(32바이트). 앱 종료(`will-quit`, 동기) 때 소켓 · 소켓 폴더 · 정보 파일 삭제(정보 파일은 토큰이 자기 것일 때만). 같은 데이터 폴더로 이미 떠 있는 앱이 있으면(기존 주소에 접속됨) 나중 앱은 엔드포인트를 열지 않는다.
3. **핸드셰이크** — 중계가 `EUTA-MCP 1 <token>\n` 을 보내고 앱이 `OK\n` 또는 `ERR <이유>\n`(그 뒤 닫음)으로 답한다. 비교는 `timingSafeEqual`, 첫 줄 512바이트 · 5초 제한. 이후 연결은 MCP stdio 형식(줄 단위 JSON-RPC) 그대로.
4. **연결마다 `McpServer` 하나** — `@modelcontextprotocol/server` 2.x(엔진과 같은 버전, 앱 의존성에 추가) + `StdioServerTransport(소켓 입력, 소켓)`. 엔진 stdio 서버와 같은 직접 `connect` 방식.

### 중계 명령 (stdio)

5. **`src/main/app-mcp/mcp-relay.cjs`** — 의존성 없는 CommonJS. electron-vite 메인 빌드가 고정 이름 `out/main/mcp-relay.cjs` 로 내보낸다(rollup `emitFile`). electron-vite `?asset` 가져오기는 이름에 내용 해시가 붙어 업데이트마다 등록 경로가 바뀌므로 쓰지 않는다. 패키징본은 `scripts/package.mjs` `asarUnpack` 에 `out/main/mcp-relay.cjs` 를 넣고, 메인은 경로의 `app.asar` 를 `app.asar.unpacked` 로 바꿔 쓴다.
6. **실행** — `<앱 실행 파일> <중계> --user-data <앱 데이터 폴더>` + `ELECTRON_RUN_AS_NODE=1`. 별도 Node 설치가 필요 없다. 클라이언트 설정에는 실행 파일 · 중계 · 데이터 폴더 경로만 남고 토큰은 남지 않는다.
7. **앱이 꺼져 있을 때** — 정보 파일 없음 · 주소 접속 실패 · 거절이면 stderr 에 이유를 쓰고, 클라이언트의 첫 요청에 JSON-RPC 오류(`-32000`, "euta 앱이 꺼져 있습니다. 앱을 켠 뒤 다시 연결하세요 (…)")로 답한 뒤 종료 코드 1. 연결 중 앱이 끝나면 받은 내용을 다 내보낸 뒤 종료 코드 0.

### 도구 조립

8. **연결 상태 = 열린 프로젝트 하나.** 도구는 연결 때 모두 등록한다: 엔진 15개 + `list_files` · `read_file` · `save_script` + `get_recording` + TC 5개 + `list_projects` · `open_project`. `open_project` 전 호출 = `isError` + "먼저 open_project 로 프로젝트를 여세요" + 프로젝트 목록.
9. **`open_project`** — 프로젝트는 id · 이름 · 대소문자 무시 이름 · 유일한 이름 일부 순으로 찾는다. 환경을 주지 않으면 기본 환경. 조립은 `ProjectService.mcpContext` → `createAppTools(source 'mcp')`. `mcpContext` 는 채팅의 `chatContext` 와 같은 내부 함수(`aiContext`)를 쓴다 — 실행 폴더 · 기준 이미지 · 환경 변수 · 비밀값 · `restrictSecrets` · 허용 도메인 · 클라우드 규칙(AI 가 읽은 버전 기준 충돌, 보내기 대기열)이 채팅과 같다. 다시 부르면 이전 프로젝트에서 연 브라우저 세션을 닫고 전환한다.
    - 클라우드 프로젝트: 앱에서 열려 있지 않으면 변경 구독(feed)이 없어, `open_project` 때 접근 재확인 + 작업 사본 따라잡기(`resync`, 15초 상한)를 먼저 한다(`CloudService.catchUp`). 오프라인이면 그대로 진행하며 저장은 원래대로 서버 버전 검사를 받는다.
10. **도구 설명** — 설명에 작업 폴더 경로 · 실행 기본값이 들어 있어, 열기 전에는 `<앱 데이터>/projects/<project>/scripts` 자리 표시로 등록하고 `open_project` 때 열린 프로젝트의 설명으로 바꾼 뒤 `notifications/tools/list_changed` 를 한 번 보낸다.
11. **리소스 · 안내문** — 엔진과 같은 `euta://docs/dsl-cheatsheet` · `euta://schema/script.json` 제공. 서버 안내문(instructions) = "list_projects → open_project 먼저" 한 줄 + 엔진 안내문.
12. **출처 표시** — run.json `meta.source = mcp`, Live 등록 출처 `mcp`(앱이 직접 등록한 실행 폴더는 신뢰). Live · History · 작업 로그 필터의 `mcp` 출처 표시 이름을 `MCP` · `외부 MCP` 에서 `외부 AI` 로 바꿨다 — 엔진 단독 MCP 가 이벤트로 알려 온 실행(같은 `mcp` 출처)도 같은 이름.
13. **작업 로그** — 행위자 `mcp`, 요약에 "(외부 AI — <clientInfo 이름>)": 실행 시작 · 종료, 스크립트 추가 · 수정, TC 변환(`set_tc_conversion`). 스크립트 이력의 행위자는 `ai` 그대로(디스크 형식 유지), 클라우드 저장 출처도 기존 `ai_mcp`. TC 변환 로그에는 열 채팅이 없으므로 `chatId` 를 넣지 않는다.
14. **TC 항목 붙잡기** — `get_tc` 가 대기열 항목을 '변환 중'으로 표시할 때 연결 키(`mcp-<앱 실행마다 고유>-<번호>`)를 쓰고, 연결 종료 · 프로젝트 전환 때 채팅 턴 종료와 같은 처리로 풀어 준다.

### 실행 판정 (`get_run`, 19-3)

15. 엔진 공용 핸들러 `get_run` 에 `verdict` 추가 — 끝난 실행만(실행 중 · 열린 세션 제외). 순서: 실행 폴더의 `verdict.json` → 호출하는 쪽 판정 함수(`EutaToolsOptions.judge`) → `judgeRun(runDir)`(문맥 없음). 엔진은 쓰지 않는다(읽기 전용 도구 유지). 판정 실패는 생략.
    - 앱(채팅 · 앱 MCP)은 판정 함수로 `ProjectVerdicts.judge`(프로젝트 문맥: 공통 준비 · 사전 조건 · 첫 확인, `verdict.json` 기록, 실행 종료 때 판정과 같은 대기열)를 넘긴다. `run_script` 직후의 `get_run` 이 실행 종료 판정보다 먼저 와도 History 와 같은 판정이 나온다.
16. 결과 크기 — `verdict` · `reason` · `stepId` · `step` · `blockedBy`(`stepId` · `name`) · `target` · `candidates`(최대 3) · `firstCheck` · `note` 만. 오류 문장(`failures[]` 와 중복) · `judgedAt` · 묶음 키는 뺀다. 키 순서는 `status` 바로 뒤.

### 등록 (외부 AI 연결, 19-2)

17. **공식 명령만** — Claude Code: `claude mcp add -s user euta -e ELECTRON_RUN_AS_NODE=1 -- <실행 파일> <중계> --user-data <폴더>` · `claude mcp remove -s user euta` · `claude mcp get euta`. Codex: `codex mcp add euta --env ELECTRON_RUN_AS_NODE=1 -- …` · `codex mcp remove euta` · `codex mcp get euta --json`. Codex 동작 근거는 `codex-rs/cli/src/mcp_cmd.rs`(add 는 같은 이름을 덮어씀, remove 는 없어도 종료 코드 0, get 은 없으면 오류). Claude 는 이 PC 의 2.1 에서 확인(add 는 같은 이름이 있으면 실패, remove 는 없으면 실패).
18. **상태 판정은 `get` 출력만** 본다(클라이언트 설정 파일을 읽지 않음). Claude 의 `Args:` 는 공백으로 이어 붙인 한 줄이라(경로의 공백과 구분 불가) 나누지 않고, 기대 인자를 같은 방식으로 이은 문자열과 비교한다.
    - 연결됨 = 실행 파일 · 인자 · `ELECTRON_RUN_AS_NODE=1` · 사용자 범위 일치
    - 다시 연결 필요 = 중계 파일 이름이 같고 `--user-data <이 앱 데이터 폴더>` 로 끝나지만 위치가 다름(앱을 옮김)
    - 다른 설정 = 그 밖(엔진 단독 수동 등록, 다른 설치본 등)
19. **`claude mcp get` 실행 위치** — 신뢰한 폴더에서는 등록 서버를 띄워 점검하므로 앱 데이터 폴더를 작업 폴더로 실행한다(점검 생략, "Not checked"). 시간 제한 30초. stdout 만 해석하고 stderr 는 오류 문장에만 쓴다(codex 가 stderr 에 안내를 낼 수 있음). 화면은 열 때 · 버튼 뒤 · [다시 확인] 때만 확인한다(주기 확인 없음).
20. **버튼** — 연결 안 됨: [연결] · 연결됨: [연결 해제] · 다시 연결 필요: [연결](이 앱의 옛 등록 제거 후 추가) + [연결 해제] · 다른 설정: [바꾸기](확인 대화상자 → remove → add) · CLI 없음: 설치 안내 1줄. 등록 명령 1줄을 작게 표시. CLI 찾기는 터미널 패널과 같은 `findExecutable`(로그인 셸 PATH 보정 뒤).
21. **Windows** — npm 의 `.cmd` shim 은 셸 없이 바로 실행할 수 없어 `cmd.exe /d /s /c` 로 실행. Windows 실기 검증은 하지 않았다.

### 테스트 장치

22. E2E(`EUTA_E2E=1`)에서는 CLI 를 `EUTA_E2E_MCP_CLI_DIR` 에서만 찾는다(없으면 CLI 없음). 테스트가 실제 claude · codex 와 사용자 설정을 건드리지 못하게 하는 장치이며, E2E 앱은 `CLAUDE_CONFIG_DIR` · `CODEX_HOME` 도 임시 폴더로 둔다. 가짜 CLI = `e2e/fake-mcp-cli.cjs`(호출 기록 · 실제 출력 형식 재현).

## 검증

| 범위 | 내용 | 결과 |
| --- | --- | --- |
| 엔진 | `tools.test`: `get_run` 판정(통과 · 문구 다름 + 후보 · 호출하는 쪽 판정 함수 우선 · `verdict.json` 우선 · 축약 · 키 순서) / `mcp.test`: stdio 서버 `get_run` 통과 판정, 실행 중 세션은 판정 없음 | mcp-server 22건 통과, 타입체크 통과 |
| 앱 단위 | `app-mcp.test` 12건: 중계(앱 꺼짐 JSON-RPC 오류 · 죽은 주소) · 엔드포인트(정보 파일 0600 · 틀린 토큰 거절 · 종료 뒤 파일 · 소켓 삭제) · 중계를 거친 도구 목록(JSON 스키마) · `open_project` 전 거절 + 목록 · 열기 · 설명 갱신(`list_changed`) · `save_script` · `run_script`(진행 알림) · Live 출처 `mcp` · 작업 로그 "외부 AI — euta-unit" · `get_run` 판정(통과 · 실패 = 앱의 `verdict.json`) · TC(`get_tc` 붙잡기 · `set_tc_conversion` 로그 · 프로젝트를 떠나면 풀림) · 프로젝트 전환 · 비밀값 평문 0건 · 등록(출력 해석 · stderr 안내가 섞인 codex 출력 · 상태 · 명령 인자 · 바꾸기 · 다시 연결 · CLI 없음) | 앱 단위 전체 27 파일 258건 통과, 타입체크 통과 |
| 앱 E2E (개발 빌드) | `mcp.spec`: 가짜 claude · codex 로 [연결] · [연결 해제] · [바꾸기] 명령 인자, 상태 5종, 화면 캡처 6건(`test-results/screens/mcp-1` ~ `mcp-6`). [연결]이 등록한 명령 그대로 MCP 클라이언트 실행 → `list_projects` → `open_project` → `save_script` → `run_script`(픽스처 로그인, 비밀값) → Live "외부 AI" · History "이 PC · 외부 AI" · 작업 로그 "외부 AI — euta-e2e", 비밀값 0건, 앱 종료 뒤 같은 명령이 "euta 앱이 꺼져 있습니다" | `mcp.spec` 통과(약 13초). 전체 E2E(최종 코드) 15건 중 14건 통과, `cloud-runs.spec` 1건은 준비 단계(docker compose DB 기동) 240초 초과로 실패 — 직후 docker 데몬이 꺼져 있어 다시 돌리면 건너뜀. 같은 기능의 첫 커밋 시점 전체 실행에서는 15건 모두 통과(10.4분) |
| 실제 Claude Code | `CLAUDE_CONFIG_DIR` 임시 폴더 + 개발 앱 실행 중 공식 `claude mcp add` → `claude mcp list` "Connected", `claude mcp get` 동일. 앱 종료 뒤 "Failed to connect" | 확인. 신뢰하지 않은 폴더에서는 "Not checked" 라서 검사 스크립트가 임시 설정에 작업 폴더 신뢰 표시를 직접 넣었다(앱 코드와 무관) |
| 패키징본 E2E | 로컬 서명 인증서 준비 전 | 미실시 |

- Claude Code 는 앱이 꺼져 있을 때 `claude mcp list` 에 "Failed to connect — CONNECTION_CLOSED" 로 보인다. 중계의 안내 문장은 JSON-RPC 오류 · stderr(클라이언트 MCP 로그)에 남는다.

## 대안

- **127.0.0.1 HTTP(Streamable HTTP) 직접 등록** — Codex 는 HTTP 서버 토큰을 환경변수 이름으로만 받아(`--bearer-token-env-var`) 켤 때마다 바뀌는 토큰을 쓸 수 없고, 앱이 꺼져 있을 때 이유를 알릴 수 없어 제외. 소켓 · 파이프는 다른 사용자와 브라우저(DNS rebinding)가 닿지 않아 Host 검사도 필요 없다.
- **고정 토큰을 클라이언트 설정에 기록** — 설정 파일에 비밀이 남아 제외.
- **소켓을 앱 데이터 폴더에** — macOS 경로 상한 초과(개발 · E2E 경로)로 제외.
- **중계를 별도 Node 로 실행** — 사용자 PC 에 Node 가 없을 수 있어 제외.
- **열기 전에는 `list_projects` · `open_project` 만 보이고, 열면 도구 추가** — 목록 변경 알림을 반영하지 않는 클라이언트에서는 도구가 보이지 않아 제외. 모든 도구를 미리 등록하고 거절 응답으로 안내.
- **엔진 `@euta/mcp-server` 에 서버 생성 함수를 내보내 재사용** — 앱 전용 규칙(열기 전 거절, 프로젝트 전환)이 엔진으로 새고 엔진 공개 범위가 커져 제외. 도구 핸들러만 공유.
- **`serveStdio`(2.x 의 프로토콜 버전 선택 진입점)** — 엔진 stdio 서버와 동작이 달라질 수 있어 같은 직접 연결 방식을 유지. 최신 프로토콜 버전 클라이언트 지원은 엔진과 함께 바꾼다.
