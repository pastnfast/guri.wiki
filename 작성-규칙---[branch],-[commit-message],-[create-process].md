## branch 이름 작성 규칙
   - issue number - issue name
   - ex) 16-defining-development-rules

## branch 전략
- github flow를 따른다.

### [branch 종류] 내용 기준 /제목

branch 종류

1) **main branch, develop branch**

> * main
>    - 제품으로 출시될 수 있는 branch
>    - 사용자에게 배포 가능한 상태만 관리한다.

> * develop 
>    - 다음 출시 버전을 개발하는 branch
>    - 기능 개발을 위해 다수의 branch를 병합하기 위해 사용한다.
>    - 모든 기능이 추가되고 버그가 수정되어 배포 가능한 안정적인 상태일 경우,
>    - develop branch를 main branch로 병합한다.

2) **feature branch**

> * feature
>    - 새로운 기능 개발 및 버그 수정이 필요할 때마다 develop branch부터 나눈다.
>    - 개발이 완료되면 develop branch로 merge 하여 다른 사람들과 공유한다.

3) **release branch**
> * release
>    - 이번 출시 버전을 준비하는 branch

4) **fix branch**
> * fix
>    - develop branch에서 발생한 버그를 수정하는 branch

***

내용 기준

* new     - 새 기능 추가를 목적으로 한 branch
* main    - 제품으로 출시될 수 있는 branch
* release - 이번 출시 버전을 준비하는 branch
* fix     - develop branch에서 발생한 버그를 수정하는 branch

***

## commit message

[#issue number>] [behavior(upper case)] message

ex. [#16] [FIX] 개발 규칙 오타 수정
   - 되도록 한글 사용
   - 첫 줄은 최대한 간단하게 사용
   - 첫 줄 이후는 추가적인 부가 설명 필요 시에만 작성

***

## 개발 프로세스

> 1. issue 생성
> 2. issue 기반 branch 생성
> 3. issue와 관련된 feature 개발 완료
>    - 개인별 repo or branch에서는 각자 스타일에 맞춰서 commit 
> 4. merge commit 생성 시(PR) commit message 규칙에 맞춰서 squash merge를 위해 commit history 단장
> 5. PR이 주요 branch로 merge되기 위한 조건
>    - 최소 2명의 review의 승인
>    - CI로 인한 build success
>    - test case 작성 - optional
> 6. merge 후 feature branch 제거
> 7. issue close
