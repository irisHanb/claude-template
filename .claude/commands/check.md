---
description: 문법(타입) 검사, lint, 테스트를 실행하고 결과를 한 줄로 보고합니다
argument-hint: "[실행할 검사 명령]"
allowed-tools: Bash(CI=true:*), Bash(echo:*), Bash(grep:*), Bash(tail:*), Bash(npm run:*), Bash(npm test:*), Bash(pnpm:*), Bash(yarn:*), Bash(bun:*), Bash(node_modules/.bin/tsc:*), Bash(ruff:*), Bash(mypy:*), Bash(pytest:*), Bash(cargo:*), Bash(go:*), Bash(make:*)
---

## 현재 상태

- 인자: $ARGUMENTS
- 감지 파일: !`ls package.json tsconfig.json pnpm-lock.yaml yarn.lock bun.lock bun.lockb pyproject.toml setup.cfg requirements.txt Cargo.toml go.mod Makefile 2>/dev/null`
- package.json scripts: !`sed -n '/"scripts"/,/}/p' package.json 2>/dev/null | head -20`
- Makefile 타깃: !`grep -oE '^(check|lint|test|typecheck)[a-z-]*:' Makefile 2>/dev/null`
- 설치된 도구: !`command -v ruff pytest mypy cargo go 2>/dev/null; ls node_modules/.bin/tsc 2>/dev/null`
- mypy 설정: !`grep -l '\[tool.mypy\]\|\[mypy\]' pyproject.toml setup.cfg mypy.ini 2>/dev/null`

## 할 일

1. 인자가 있으면 감지를 건너뛰고 인자 전체를 명령 하나로 실행합니다. 단계 이름은 `custom`입니다.
2. 인자가 없으면 생태계 하나를 고릅니다. 아래 순서에서 처음 맞는 하나만 씁니다.
   Makefile(타깃 있을 때) → package.json → Cargo.toml → go.mod → Python(pyproject.toml, setup.cfg, requirements.txt)
3. 고른 생태계의 단계별 명령을 정합니다. 명령이 없거나 "설치된 도구"에 없는 단계는 건너뜁니다.

| 생태계 | typecheck | lint | test |
|---|---|---|---|
| Makefile | `make typecheck` | `make lint` | `make test` (타깃 있는 것만) |
| package.json | `typecheck`/`type-check` script, 없고 tsconfig.json과 `node_modules/.bin/tsc`가 있으면 `node_modules/.bin/tsc --noEmit` | `lint` script | `test` script |
| Cargo.toml | `cargo check -q` | `cargo clippy -q -- -D warnings` | `cargo test -q` |
| go.mod | `go build ./...` | `go vet ./...` | `go test ./...` |
| Python | `mypy .` ("mypy 설정"이 있을 때만) | `ruff check .` (구문 오류 포함) | `pytest -q` |

   - Node 패키지 매니저는 lock 파일로 정합니다: pnpm-lock.yaml → `pnpm`, yarn.lock → `yarn`, bun.lock/bun.lockb → `bun`, 없으면 `npm run`.
   - `npx`는 쓰지 않습니다. 패키지를 내려받으려다 멈출 수 있습니다.
4. 정할 명령이 하나도 없으면 아래 한 줄만 출력하고 끝냅니다.
   `검사 명령을 찾지 못했습니다. 실행할 명령을 알려 주십시오 (예: /check npm test)`
5. typecheck → lint → test 순서로 실행합니다. 각 명령은 아래 형식으로 한 번만 실행합니다. watch 모드를 막으려고 `CI=true`를 붙입니다.
   `CI=true <명령> > "${TMPDIR:-/tmp}/check.log" 2>&1; echo "exit=$?"; grep -m5 -iE 'error|fail' "${TMPDIR:-/tmp}/check.log"; tail -15 "${TMPDIR:-/tmp}/check.log"`
6. `exit=0`이 아니면 그 단계에서 멈춥니다. 다음 단계는 실행하지 않습니다.
7. 보고는 한 줄만 합니다.
   - 모두 통과: `check pass`
   - 실패: `check fail | <단계> | <명령> | <핵심 원인>`
   - 핵심 원인: 첫 오류의 `파일:줄 메시지`, 또는 실패한 테스트 이름과 기대값/실제값. 오류가 여러 개면 첫 오류 뒤에 `외 N건`을 붙입니다.

## 토큰 절약 규칙

- 명령을 다시 실행하지 않습니다. 원인은 `grep -m5`와 `tail -15` 결과로만 판단합니다.
- 소스 파일을 Read로 열지 않습니다. 고치지 않습니다.
- 미리 넣은 상태를 다시 조회하지 않습니다.
- 보고 줄 외에 설명, 요약, 수정 제안을 출력하지 않습니다.
