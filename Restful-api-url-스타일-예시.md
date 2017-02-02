## Restful api url 스타일
* 기본 crud에 대한 스타일을 표준화하고, 추가 기능에 대한 url만 고민하는 것도 좋은 선택
* 기존 url을 다음 스타일로 리팩토링한다.

--예시--

###UserController.java
* /users(GET), index() : 목록
* /users/new(GET), form() : 생성 폼
* /users(POST), create() : 생성
* /users/{id}(GET), show() : 상세 보기
* /users/{id}/edit(GET), edit() : 수정 폼
* /users/{id}(PUT), update() : 수정
* /users/{id}(DELETE), delete() : 삭제

###IssueController.java
* /issue(GET), index() : 목록
* /issue/new(GET), form() : 생성 폼
* /issue(POST), create() : 생성
* /issue/{id}(GET), show() : 상세 보기
* /issue/{id}/edit(GET), edit() : 수정 폼
* /issue/{id}(PUT), update() : 수정
* /issue/{id}(DELETE), delete() : 삭제

###LabelController.java
* /label(GET), index() : 목록
* /label/new(GET), form() : 생성 폼
* /label(POST), create() : 생성
* /label/{id}(GET), show() : 상세 보기
* /label/{id}/edit(GET), edit() : 수정 폼
* /label/{id}(PUT), update() : 수정
* /label/{id}(DELETE), delete() : 삭제

###MilestoneController.java
* /milestone(GET), index() : 목록
* /milestone/new(GET), form() : 생성 폼
* /milestone(POST), create() : 생성
* /milestone/{id}/edit(GET), edit() : 수정 폼
* /milestone/{id}(PUT), update() : 수정
* /milestone/{id}(DELETE), delete() : 삭제

###CommentController.java
* /comment(GET), index() : 목록
* /comment/new(GET), form() : 생성 폼
* /comment(POST), create() : 생성
* /comment/{id}/edit(GET), edit() : 수정 폼
* /comment/{id}(PUT), update() : 수정
* /comment/{id}(DELETE), delete() : 삭제