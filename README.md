# Git·GitHub 연습장

**텍스트 파일을 수정하며 Git과 GitHub의 기본 작업을 연습한 개인 실습 저장소입니다.**

[커밋 이력 보기](https://github.com/unknownamed/Git-GitHub-playground/commits/master/)

## 저장소 구성

| 파일 | 역할 |
| --- | --- |
| [content.txt](content.txt) | 파일 변경 실습용 텍스트 |
| [test.txt](test.txt) | 추가 변경 실습용 텍스트 |

이 저장소에는 실행 프로그램이 없습니다. 파일 변경과 커밋 기록을 살펴보는 연습용 자료입니다.

## test.txt의 두 버전을 직접 비교하기

`test.txt`는 내용 자체보다 수정한 과정을 관찰하기 위한 파일입니다. 이 파일에 남은 기록에는 `second test`와 `div에 새로운 커밋`이 있습니다. 뒤쪽 커밋의 변경 내역을 보면 두 번째 줄의 `dddddd2`가 빠졌습니다. 최종 파일만 열면 누가 어느 시점에 그 줄을 바꿨는지 알기 어렵지만, 파일 경로를 기준으로 커밋을 좁히면 전후 내용을 함께 읽을 수 있습니다.

`git log --oneline -- test.txt`로 이력의 범위를 정하고 `git show 3ade49e -- test.txt`로 해당 변경을 펼쳐 볼 수 있습니다. `--` 뒤에 파일명을 두면 README를 정리한 커밋이 섞이지 않아 원래 실습을 따라가기 쉽습니다. [파일별 커밋 이력](https://github.com/unknownamed/Git-GitHub-playground/commits/master/test.txt) · [두 줄의 실제 변경 내역](https://github.com/unknownamed/Git-GitHub-playground/commit/3ade49eaf282f8ea9ae22c72d1df985f7bdc51ab)

## 확인 방법

```bash
git clone https://github.com/unknownamed/Git-GitHub-playground.git
cd Git-GitHub-playground
git log --oneline --graph --all
git show <커밋ID>
```

## 관련 학습 자료

- [명령어별 실습 기록](https://github.com/unknownamed/Git-practice)
- [Git·GitHub 빠른 참고 가이드](https://github.com/unknownamed/Git-GitHub-Quick-Reference-Guide)
