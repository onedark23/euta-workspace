---
title: SPEC - 앱 MCP
path:  euta-workspace / 40.설계 / SPEC - 앱-MCP
ref: PLAN 결정 "전문 모드 연동"(2026-12-15 변경) · PLAN 단계 19 · ADR-008 · ADR-012 · ADR-015 · SPEC_클라우드-MCP
---

# SPEC - 앱 MCP

> 상태: **확정 · 구현 완료(개발 빌드 검증) (2026-12-15)** — 사용자 결정: 앱이 켜져 있을 때 앱이 MCP 를 제공 · 등록 대상 Claude Code + Codex · 로컬 앱과 클라우드 MCP 확장 동시 진행. 구현: [ADR-054](ADR_054_앱-MCP-연결-구현.md). 패키징본 검증 남음.

## 목적

- 사용자가 자기 PC 의 Claude Code · Codex 에서 euta 앱의 기능 대부분을 MCP 도구로 쓴다. 앱 AI 채팅과 같은 도구를 같은 규칙으로 제공한다.
- 사용자가 따로 설치하지 않는다. 앱 설정 화면의 [연결] 버튼이 공식 CLI 명령으로 등록한다.

## 구성

| 구성 요소 | 내용 |
|---|---|
| 앱 MCP 엔드포인트 | 앱 메인 프로세스가 연다. 이 PC 안에서만 접속하는 로컬 연결(로컬 소켓 · named pipe 또는 `127.0.0.1`, 방식은 ADR-054), 앱을 켤 때마다 새 토큰. 접속 정보(주소 · 토큰)는 앱 데이터 폴더의 접속 정보 파일(본인만 읽기)에 쓰고 앱 종료 때 지움 |
| 중계 명령 (stdio) | Claude Code · Codex 가 띄우는 명령. 앱 실행 파일을 Node 모드(`ELECTRON_RUN_AS_NODE=1`)로 실행해 중계 스크립트를 돌림 → 접속 정보 파일을 읽어 앱 MCP 엔드포인트로 그대로 전달. Node.js 별도 설치 없음 |
| 등록 | 앱 설정 "외부 AI 연결 (MCP)" 의 [연결] → `claude mcp add -s user euta …` · `codex mcp add euta …` 실행. 클라이언트 설정에는 실행 파일 경로 · 중계 스크립트 경로 · 앱 데이터 폴더 경로만 남고 토큰은 남지 않음 |

- stdio 중계를 쓰는 이유: Codex 는 HTTP 서버의 토큰을 환경변수로만 받는다(`codex mcp add --url … --bearer-token-env-var`). 두 클라이언트를 같은 방식으로 등록하고, 켤 때마다 바뀌는 접속 주소 · 토큰을 클라이언트 설정에 남기지 않는다.
- **앱이 꺼져 있으면** 중계 명령이 "euta 앱이 꺼져 있습니다. 앱을 켠 뒤 다시 연결하세요" 오류로 끝난다. 클라이언트에는 연결 실패로 보인다.

## 앱 설정 — 외부 AI 연결 (MCP)

| 항목 | 규칙 |
|---|---|
| 위치 | 앱 설정 화면, 카드 "외부 AI 연결 (MCP)" |
| 행 | Claude Code · Codex 각 1행. 클라이언트 이름 + 상태 + 버튼 |
| 상태 | 연결됨 · 연결 안 됨 · 다른 설정의 `euta` 가 있음 · 다시 연결 필요(앱 위치가 바뀜) · CLI 없음(PATH 에 `claude`/`codex` 없음, 설치 안내 1줄) |
| 버튼 | [연결] · [연결 해제] · [바꾸기](다른 설정의 `euta` 를 이 앱 설정으로 교체, 확인 대화상자). 테두리 있는 버튼(아이콘 + 글자, 툴팁) |
| 실행 명령 | 공식 `claude mcp add/remove/get` · `codex mcp add/remove/get` 만. 사용자 범위(`-s user`). 클라이언트 설정 파일을 직접 고치지 않음 |
| 보조 표시 | 등록되는 명령 1줄(작게) · 플러그인의 `euta` 서버가 함께 있으면 도구가 두 벌 보인다는 안내 |

## 도구

> 이름 · 입력 · 결과 모양은 엔진 MCP 도구([ADR-008](ADR_008_MCP-서버-도구-설계.md))와 앱 AI 채팅 도구([ADR-015](ADR_015_앱-AI-채팅-Agent-SDK.md))를 그대로 따른다.

| 도구 | 내용 |
|---|---|
| `list_projects` | 앱 프로젝트 목록(이름 · id · 로컬/클라우드 · 환경 이름 · 기본 환경) |
| `open_project` | 프로젝트(이름 또는 id) · 환경(이름, 없으면 기본 환경) → 이 연결의 작업 프로젝트 · 환경 지정. 다시 부르면 전환 |
| 엔진 도구 | `validate_script` · `run_script` · `list_runs` · `get_run` · `get_screenshot` · `get_artifact` · `get_schema` · `session_*` 6개 · `get_page_map` · `check_script_targets` — 열린 프로젝트 · 환경 기준(실행 폴더 · 기준 이미지 · 환경 변수 · 비밀값) |
| 작업 폴더 | `list_files` · `read_file` · `save_script` — 열린 프로젝트의 `scripts/` 안. 저장은 스크립트 이력에 남음 |
| 시연 녹화 | `get_recording` |
| TC 문서 | `get_tc_doc` · `get_tc` · `get_tc_import` · `save_tc_extraction` · `set_tc_conversion` |
| 판정 | `get_run` 결과에 판정(통과 · 실패 · 막힘 · 확인 못 함 + 근거, ADR-051) 포함 — 엔진 공용 핸들러라 앱 AI 채팅 · 엔진 단독 MCP 에도 같이 적용 |

- `open_project` 전에 프로젝트 도구를 부르면 `isError` + "먼저 open_project 로 프로젝트를 여세요" + 프로젝트 목록.
- 테스트 세트 실행 · 예약 · 프로젝트 · 환경 · 비밀값 편집은 이번 범위 밖(앱 화면에서).

## 보안

- 앱 MCP 엔드포인트: 이 PC 안에서만 접속 · 연결마다 토큰 검사(HTTP 를 쓰면 ADR-012 로컬 서버와 같은 루프백 주소 · Host 헤더 검사도). 접속 정보 파일 권한은 본인만 읽기.
- 비밀값: 값은 앱 안에서만 쓰고 도구 결과에는 `***`. 실행은 `restrictSecrets` + 환경의 허용 도메인(SPEC_프로젝트-관리 "secrets 규칙")을 켠다 — 앱 AI 채팅과 같음.
- 쓰기 범위: 열린 프로젝트의 `scripts/` 안만. 비밀값 파일은 `read_file` 로 읽을 수 없음.
- 도구 승인: 앱 AI 채팅의 deny-by-default 게이트는 앱 채팅 전용이다. 외부 클라이언트의 도구 승인은 그 클라이언트의 권한 확인을 따른다.
- AI 연동 금지선: 앱은 공식 `claude mcp` · `codex mcp` 명령만 실행한다. 자격증명 · 클라이언트 설정 파일을 읽거나 고치지 않는다.

## 작업 로그 · Live

- MCP 로 시작한 실행 · 세션은 Live · History 에 출처 "외부 AI" + 프로젝트로 표시.
- `save_script` · 실행 · `set_tc_conversion` 은 프로젝트 작업 로그에 "외부 AI — <클라이언트 이름>"(MCP `initialize` 의 clientInfo)으로 기록.

## 완료 기준 (검증)

- 단위: 중계(앱 꺼짐 오류 · 메시지 전달 · 진행 알림 전달) · 앱 MCP 엔드포인트(토큰 · 루프백 · 도구 목록 · `open_project` 전 거절 · 프로젝트 전환 · 비밀값 평문 0건) · `get_run` 판정.
- E2E(개발 빌드): 가짜 `claude` · `codex` 로 [연결] · [연결 해제] · [바꾸기] 명령 인자와 상태 표시 + 화면 캡처 확인. MCP 클라이언트로 중계 명령 실행 → `list_projects` → `open_project` → `run_script` → Live 에 "외부 AI" 표시.
- 실제 Claude Code(격리 설정)에 [연결] → `claude mcp list` 에서 Connected.
- 패키징본 E2E: 로컬 서명 인증서 준비 후(단계 18 남은 항목과 같은 전제).

## Change Log

### 2026-12-15 — 구현 (ADR-054) · 구현하며 달라진 점

- 연결: macOS · Linux 는 유닉스 소켓(경로 길이 상한 때문에 OS 임시 폴더 아래 본인 전용 폴더), Windows 는 named pipe. 연결 첫 줄로 토큰 확인, 연결마다 MCP 서버 하나. 접속 정보 파일만 앱 데이터 폴더.
- 설정 카드: [다시 확인] 추가, "다시 연결 필요" 상태에서는 [연결] · [연결 해제]. 등록 명령 · 지금 등록된 내용은 "등록 명령 보기" 로 접어 둠(경로는 보조 표시). 플러그인 중복 안내는 감지 없이 항상 표시.
- 앱이 꺼져 있을 때 클라이언트에는 연결 실패(`CONNECTION_CLOSED`)로 보이고, 안내 문장은 JSON-RPC 오류 · MCP 로그에 남음.
- 엔진 단독 MCP 가 알려 온 실행의 출처 표시도 "MCP" → "외부 AI".
- 앱에서 열려 있지 않은 클라우드 프로젝트를 `open_project` 로 열면 접근을 다시 확인하고 작업 사본을 따라잡은 뒤 염.
- `get_run` 판정은 앱의 프로젝트 기준 판정(준비 단계 묶음 포함)을 먼저 씀.
- 앱은 Claude Code 의 사용자 범위 등록만 다룸 — local 범위에 `euta` 가 있으면 [바꾸기] 뒤에도 "다른 설정" 으로 남음.

### 2026-12-15 — 초안 · 확정 (사용자 결정 3건 반영)
