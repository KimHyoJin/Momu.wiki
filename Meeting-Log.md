### 2018.01.17
###### 사용할 언어(프레임워크)/데이터베이스 결정 : Django/MongoDB
###### 개발할 feature 및 역할 분담
- 회원가입/로그인 : 종혁
- 친구 찾기 및 친구 추가 : 주보
- 텍스트 게시글 업로드 : 효진
- 피드 구성 : 유혁
###### coding convention 결정
###### DB 설계
- content table<br>
{<br>
&nbsp;&nbsp;&nbsp;&nbsp;"user_id" : 유저 id,<br>
&nbsp;&nbsp;&nbsp;&nbsp;"content_id" : 게시글 id,<br>
&nbsp;&nbsp;&nbsp;&nbsp;"type" : 게시글 타입,<br>
&nbsp;&nbsp;&nbsp;&nbsp;"timestamp" : 시간,<br>
&nbsp;&nbsp;&nbsp;&nbsp;"likers" : [ "user_id", ...],<br>
&nbsp;&nbsp;&nbsp;&nbsp;"likers_num" : int<br>
}

- video table<br>
{<br>
&nbsp;&nbsp;&nbsp;&nbsp;"content_id" : 게시글 id,<br>
&nbsp;&nbsp;&nbsp;&nbsp;"path" : 동영상 경로<br>
}

- image table<br>
{<br>
&nbsp;&nbsp;&nbsp;&nbsp;"content_id" : 게시글 id,<br>
&nbsp;&nbsp;&nbsp;&nbsp;"path" : 이미지 경로<br>
}

- text table<br>
{<br>
&nbsp;&nbsp;&nbsp;&nbsp;"content_id" : 게시글 id,<br>
&nbsp;&nbsp;&nbsp;&nbsp;"text" : 텍스트<br>
}


- following table<br>
{<br>
&nbsp;&nbsp;&nbsp;&nbsp;"user_id" : users.user_id,<br>
&nbsp;&nbsp;&nbsp;&nbsp;"following" : [ user_id, user_id, ... ]<br>
}

- follower table<br>
{<br>
&nbsp;&nbsp;&nbsp;&nbsp;"user_id" : users.user_id,<br>
&nbsp;&nbsp;&nbsp;&nbsp;"followers" : [ user_id, user_id, ... ]<br>
}

- user table<br>
{<br>
&nbsp;&nbsp;&nbsp;&nbsp;"user_id" : 유저 key,<br>
&nbsp;&nbsp;&nbsp;&nbsp;"name" : 이름,<br>
&nbsp;&nbsp;&nbsp;&nbsp;~~~~<br>
}