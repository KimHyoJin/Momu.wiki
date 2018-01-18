# Database
using MongoDB

## User DB
~~~json
{
    "user_id" : "user id",
    "name" : "name",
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
    "followers" : [ "user_id", "user_id", ... ]
}
~~~


## Post DB
~~~json
{ 
    "user_id" : "user id",
     "post_id" : "post id", 
    "text" : "text in post ",
    "post_type" : "post type",
    "timestamp" : "timestamp for post",
    "likers" : [ "user_id", ... ],
    "likers_num" : "int"
 }
~~~

## Video DB
~~~json
{
    "post_id" : "post id",
    "path" : "video path"
}
~~~

## Image DB
~~~json
{
    "post_id" : "post id",
    "path" : "image path"
}
~~~