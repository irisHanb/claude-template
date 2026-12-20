---
description: commit과 push를 순서대로 실행한 뒤 PR을 만듭니다
argument-hint: "[base 브랜치]"
allowed-tools:
  Skill(commit), Skill(push), Bash(git add:*), Bash(git commit:*), Bash(git
  status:*), Bash(git diff:*), Bash(git branch --show-current), Bash(git log
  --oneline:*), Bash(git remote:*), Bash(git push:*), Bash(gh pr view:*),
  Bash(gh pr create:*), Bash(gh repo view:*), Bash(git fetch:*)
---

## 현재 상태

- 현재 브랜치(head): !`git branch --show-current`
- 인자: $ARGUMENTS
- 기본 브랜치:
  !`gh repo view --json defaultBranchRef -q .defaultBranchRef.name 2>/dev/null || echo "알 수 없음"`
- 열린 PR:
  !`gh pr view --json url,state -q '.state + " " + .url' 2>/dev/null || echo "없음"`
- 변경 파일: !`git status --short`

## 할 일

1. base 브랜치를 정합니다.
   - 인자가 있으면 base는 인자 값입니다.
   - 인자가 없으면 base는 "기본 브랜치"입니다. "알 수 없음"이면 멈추고 알립니다.
   - base가 현재 브랜치와 같으면 "head와 base가 같습니다."라고 출력하고
     끝냅니다.
2. "변경 파일"이 있으면 Skill 도구로 `commit`을 호출하고 그 지시를 그대로
   따릅니다.
3. Skill 도구로 `push`를 호출하고 그 지시를 그대로 따릅니다. commit이나 push가
   멈추면 여기서도 멈춥니다.
4. "열린 PR"이 `OPEN`으로 시작하면 새로 만들지 않고 그 URL만 출력하고 끝냅니다.
5. PR 내용을 정합니다.
   - 커밋 목록: `git fetch -q origin <base> && git log --oneline origin/<base>..HEAD`를 한 번 실행합니다. fetch는 원격에서 merge된 커밋이 목록에 섞이지 않게 합니다.
   - 제목: 커밋이 한 개면 그 메시지를 씁니다. 여러 개면 같은 `<prefix>: <한 일>`
     형식으로 한 줄로 요약합니다.
   - 본문: `## 변경 사항` 아래에 커밋 목록을 `- <메시지>` 형식으로 나열합니다.
     다른 내용은 쓰지 않습니다.
6. `gh pr create --base <base> --head <현재 브랜치> --title "<제목>" --body "<본문>"`을
   실행합니다.
7. 결과를 한 줄로 보고합니다: `<head> -> <base> <PR URL>`

## 토큰 절약 규칙

- commit과 push의 규칙은 Skill로 불러온 지시를 따릅니다. 두 파일을 Read로 열지
  않습니다.
- commit을 이미 실행했으면 push 단계의 commit은 건너뜁니다.
- 전체 `git diff`, `git show`, `git log -p`를 실행하지 않습니다.
- 위에 주입된 상태를 다시 조회하지 않습니다.
- `gh` 출력은 URL과 오류 줄만 봅니다.
- 실행 전후 설명, 변경 요약, 다음 단계 제안을 출력하지 않습니다.
- PR을 merge하지 않습니다. `--force` push를 하지 않습니다.
