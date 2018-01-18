## upload post
### Request
| Method  | URL  |
|---|---|
| POST  |  /api/post/upload  |
### Param
| Name |  Value |
|---|---|
| writer_id  | user's uniq id |
| text | the text of post |
| content | content of post |

#### content
| Name |  Value |
|---|---|
| type  | type of content |
| path | path of content |

##### type
0 : text
1 : image
2 : video

ex) type = 3 : image + video


### Response
~~~json
{
    "code" : 200,
    "message" : "success",
    "result" : {
        "post_id" : 0
    }
}
~~~

## modify post
### Request
| Method  | URL  |
|---|---|
| POST  |  /api/post/modify  |
### Param
| Name |  Value |
|---|---|
| post_id  | post Id to modify |
| modifier_id | modifier's user Id |
| text | text of post |
| content | content of post |

#### content
| Name |  Value |
|---|---|
| type  | type of content |
| path | path of content |

##### type
0 : text
1 : image
2 : video

ex) type = 3 : image + video

### Response
~~~json
{
    "code" : 200,
    "message" : "success"
}
~~~


## delete post
### Request
| Method  | URL  |
|---|---|
| GET  |  /api/post/delete&postId={postId}  |

### Response
~~~json
{
    "code" : 200,
    "message" : "success"
}
~~~
