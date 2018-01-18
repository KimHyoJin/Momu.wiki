# Database
using MongoDB
## Content DB
~~~json
{ 
    "user_id" : "user id",
     "content_id" : "post id", 
    "text" : "text in post ",
    "post_type" : "post type",
    "timestamp" : "timestamp for post",
    "likers" : [ "user_id", ... ],
    "likers_num" : "int"
 }
~~~