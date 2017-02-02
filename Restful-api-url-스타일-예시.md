## Restful api url 스타일
* 기본 crud에 대한 스타일을 표준화하고, 추가 기능에 대한 url만 고민하는 것도 좋은 선택
* 기존 url을 다음 스타일로 리팩토링한다.

--예시--
* /users(GET), index() : 목록
* /users/new(GET), form() : 생성 폼
* /users(POST), create() : 생성
* /users/{id}(GET), show() : 상세 보기
* /users/{id}/edit(GET), edit() : 수정 폼
* /users/{id}(PUT), update() : 수정
* /users/{id}(DELETE), delete() : 삭제