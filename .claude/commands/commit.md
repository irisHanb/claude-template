---
description: 현재 브랜치의 변경을 add하고 prefix 붙은 한 줄 메시지로 commit합니다
allowed-tools: Bash(git add:*), Bash(git commit:*), Bash(git status:*), Bash(git diff:*), Bash(git branch --show-current), Bash(git log --oneline:*)
---

## 현재 상태

- 브랜치: !`git branch --show-current`
- 변경 파일: !`git status --short -uall | head -50`
- 변경 규모: !`git diff --stat HEAD 2>/dev/null | tail -20`
- 최근 커밋 형식: !`git log --oneline -5 2>/dev/null`

## 할 일

1. 위 "변경 파일"이 비어 있으면 "커밋할 변경이 없습니다."라고 출력하고 끝냅니다.
   - "변경 파일"이 50줄이면 목록이 잘렸을 수 있습니다. add하지 말고 멈춘 뒤 `.gitignore` 확인을 요청합니다.
2. `git add -A`를 실행합니다. `.env`, `*.pem`, `credentials*` 같은 비밀 파일이 목록에 있으면 add하지 말고 멈춘 뒤 알립니다.
3. 파일 경로와 변경 규모만 보고 메시지를 정합니다. 형식은 `<prefix>: <한 일>` 한 줄입니다.
   - prefix: `feat` `fix` `docs` `debug` `db` `api` `test` `refactor` `chore` `style` 중 하나
   - 한 일은 한국어 한 줄, 50자 이내, 마침표 없이 씁니다.
   - 본문과 Co-Authored-By 줄은 붙이지 않습니다.
4. `git commit -m "<메시지>"`를 실행합니다.
5. 결과를 한 줄로 보고합니다: `<커밋 해시> <메시지>`

## 토큰 절약 규칙

- 전체 `git diff`, `git show`, `git log -p`를 실행하지 않습니다.
- 파일을 Read로 열지 않습니다. 경로와 `--stat`만으로 판단합니다.
- 경로만으로 목적을 알 수 없을 때만 `git diff HEAD -- <파일> | head -40`을 파일 한 개에 한 번 실행합니다.
- 위에 주입된 상태를 다시 조회하지 않습니다.
- 실행 전후 설명, 변경 요약, 다음 단계 제안을 출력하지 않습니다.
- 새 브랜치를 만들지 않고, push하지 않습니다.
