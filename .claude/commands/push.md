---
description: 현재 브랜치의 변경을 commit한 뒤 원격에 push합니다
allowed-tools:
  Bash(git add:*), Bash(git commit:*), Bash(git status:*), Bash(git diff:*),
  Bash(git branch --show-current), Bash(git log --oneline:*), Bash(git
  remote:*), Bash(git push:*), Bash(git rev-list:*)
---

## 현재 상태

- 브랜치: !`git branch --show-current`
- upstream:
  !`git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>/dev/null || echo "없음"`
- 원격: !`git remote`
- 변경 파일: !`git status --short -uall | head -50`
- 변경 규모: !`git diff --stat HEAD 2>/dev/null | tail -20`
- push 안 된 커밋 수: !`git rev-list --count HEAD --not --remotes`
- 최근 커밋 형식: !`git log --oneline -5 2>/dev/null`

## 할 일

1. "원격"이 비어 있으면 "원격 저장소가 없습니다."라고 출력하고 끝냅니다.
2. "변경 파일"이 있으면 commit합니다. 규칙은 `.claude/commands/commit.md`와
   같습니다.
   - "변경 파일"이 50줄이면 목록이 잘렸을 수 있습니다. add하지 말고 멈춘 뒤 `.gitignore` 확인을 요청합니다.
   - `git add -A`를 실행합니다. `.env`, `*.pem`, `credentials*` 같은 비밀 파일이
     목록에 있으면 add하지 말고 멈춘 뒤 알립니다.
   - 메시지는 `<prefix>: <한 일>` 한 줄입니다. prefix는 `feat` `fix` `docs`
     `debug` `db` `api` `test` `refactor` `chore` `style` 중 하나입니다.
   - 한 일은 한국어 한 줄, 50자 이내, 마침표 없이 씁니다. 본문과 Co-Authored-By
     줄은 붙이지 않습니다.
   - `git commit -m "<메시지>"`를 실행합니다.
3. 변경이 없고 "push 안 된 커밋 수"가 0이며 upstream이 있으면 "push할 커밋이
   없습니다."라고 출력하고 끝냅니다.
4. push합니다.
   - upstream이 있으면 `git push`를 실행합니다.
   - upstream이 "없음"이면 `git push -u origin <브랜치>`를 실행합니다.
5. push가 rejected(non-fast-forward)로 실패하면 멈추고 오류 한 줄을 보고합니다.
   pull, rebase, force push는 하지 않습니다.
6. 결과를 한 줄로 보고합니다: `<브랜치> -> <원격 브랜치> (<커밋 수>개)`
   - 커밋 수는 "push 안 된 커밋 수"입니다. 2단계에서 커밋했으면 1을 더합니다. 다시 조회하지 않습니다.

## 토큰 절약 규칙

- 전체 `git diff`, `git show`, `git log -p`를 실행하지 않습니다.
- 파일을 Read로 열지 않습니다. 경로와 `--stat`만으로 판단합니다.
- 경로만으로 목적을 알 수 없을 때만 `git diff HEAD -- <파일> | head -40`을 파일
  한 개에 한 번 실행합니다.
- 위에 주입된 상태를 다시 조회하지 않습니다.
- `git push` 출력은 마지막 줄과 오류 줄만 봅니다.
- 실행 전후 설명, 변경 요약, 다음 단계 제안을 출력하지 않습니다.
- `--force`, `--force-with-lease`를 쓰지 않습니다. 새 브랜치를 만들지 않습니다.
