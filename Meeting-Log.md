### 2018.01.17
###### 사용할 언어(프레임워크)/데이터베이스 결정 : Django/MongoDB
###### 개발할 feature 및 역할 분담
- 회원가입/로그인 : 종혁
- 친구 찾기 및 친구 추가 : 주보
- 텍스트 게시글 업로드 : 효진
- 피드 구성 : 유혁
###### coding convention 결정
###### DB 설계
- content table
content table
{
    "user_id" : 유저 id,
    "content_id" : 게시글 id,
    "type" : 게시글 타입,
    "timestamp" : 시간,
    "likers" : [ "user_id", ...],
    "likers_num" : int
}

- following table
following table
{
    "user_id" : users.user_id,
    "following" : [ user_id, user_id, ... ]
}

- follower table
follower table
{
    "user_id" : users.user_id,
    "followers" : [ user_id, user_id, ... ]
}

- user table
user table
{
     "user_id" : 유저 key,
    "name" : 이름,
}