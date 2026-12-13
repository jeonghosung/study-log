# Git & VS Code 작업 메모

## 1. 기본 작업 흐름
- `git status`: 현재 변경된 파일과 스테이징 상태 확인
- `git add <파일명 또는 .>`: 커밋할 변경 사항을 스테이징 영역에 추가
- `git commit -m "메시지"`: 스테이징된 변경 사항을 로컬 저장소에 기록
- `git push`: 로컬 커밋을 원격 저장소(GitHub)에 반영

## 2. 브랜치와 실수 방지 메모
- 새 작업이나 실험을 분리할 때는 `git checkout -b <브랜치명>`(또는 `git switch -c <브랜치명>`)으로 브랜치를 나누는 편이 안전하다.
- `git push` 전에 `git pull`로 원격 변경 사항을 먼저 받아오면 충돌(conflict) 상황을 줄일 수 있다.

## 3. VS Code 활용 팁
- `Ctrl + P` (`Cmd + P`): 파일 이름으로 빠르게 열기
- `Ctrl + Shift + P` (`Cmd + Shift + P`): 명령 팔레트 열기
- `Ctrl + ~` (`Cmd + ~` 또는 하단 패널 전환): 터미널 열기/닫기

## 4. 커밋 및 동기화 점검 습관
- 작업 시작 전 `git pull`로 원격 저장소 상태를 먼저 동기화하고, 커밋 후에는 `git status`와 `git push`로 반영 여부를 확인한다.
