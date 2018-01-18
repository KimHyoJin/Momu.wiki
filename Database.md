# Database
using MongoDB

## User DB
~~~json
{
    "user_id" : "user id",
    "name" : "name",
    "prof_path" : "path of profile image",
    ~~~~
}
~~~

## Following DB
~~~json
{
    "user_id" : "user.user_id",
    "following" : [ "user_id", "user_id", ... ]
}
~~~

## Follower DB
~~~json
{
    "user_id" : "users.user_id",
    "follower" : [ "user_id", "user_id", ... ]
}
~~~


## Post DB
~~~json
{ 
    "user_id" : "user id",
     "post_id" : "post id", 
    "text" : "text in post ",
    "contents_path" : ["path of content 1", "path of content 2", ... ],
    "timestamp" : "timestamp for post",
    "likers" : [ "user_id", ... ],
    "likers_num" : "int"
 }
~~~

