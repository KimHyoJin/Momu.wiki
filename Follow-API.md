## Member API list
* [Search Friend](https://github.com/KimHyoJin/Momu/wiki/Follow-API#search-friend)
* [Follow a friend](https://github.com/KimHyoJin/Momu/wiki/Follow-API#follow-friend)
* [Unfollow a friend](https://github.com/KimHyoJin/Momu/wiki/Follow-API#unfollow-friend)

## Search Friend
### Request
| Method  | URL  |
|---|---|
| POST  |  /api/follow/search  |
### Param
| Name |  Value |
|---|---|
| friend_id( or friend_name) | friend's id( or friend's name) |
### Response
~~~json
{
    "code" : 200,
    "message" : "success",
    "result" : {
        "friend_id" : "friend's id",
        "friend_name" : "friend's name"
    }
}
~~~

## Follow a friend
### Request
| Method  | URL  |
|---|---|
| POST  | /api/follow/follow |
### Param
| Name |  Value |
|---|---|
| user_id | user's id |
| friend_id | friend's id |
### Response
~~~json
{
    "code" : 200,
    "message" : "success"
}
~~~


## Unfollow a friend
### Request
| Method  | URL  |
|---|---|
| POST | /api/follow/unfollow |
### Param
| Name |  Value |
|---|---|
| user_id | user's id |
| friend_id | friend's id |
### Response
~~~json
{
    "code" : 200,
    "message" : "success"
}
~~~