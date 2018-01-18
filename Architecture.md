# Database
using MongoDB
## Post DB
~~~json
{ 
    "user_id" : userId,
     "content_id" : postId,     
    "text" : text in post     
    "post_type" : postType,     
    "timestamp" : timestamp for post,     
    "likers" : [ "user_id", ...],     
    "likers_num" : int
 }
~~~


# ETC
coding convention : https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/