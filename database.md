## Database 구성
: 각 게시판에서 사용할 기준에 따라 Table 설계

<div align="center">

![database](https://user-images.githubusercontent.com/45550607/83281551-383fb900-a213-11ea-884d-ce49a098a572.png)

</div>

- 회원 가입시 user_db로 자동 등록
- 게시물 작성시 Community 및 Custom에 자동 등록
- 칼로리 계산시 Food_db에서 호출 및 사용

<div align="center">

![database_code](https://user-images.githubusercontent.com/45550607/83281552-383fb900-a213-11ea-8c49-b459fce0392f.png)

</div>