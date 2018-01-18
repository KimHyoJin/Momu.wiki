## Feed API list
* [Upload Post](https://github.com/KimHyoJin/Momu/wiki/Post-API#upload-post)
* [Modify Post](https://github.com/KimHyoJin/Momu/wiki/Post-API#modify-post)
* [Delete Post](https://github.com/KimHyoJin/Momu/wiki/Post-API#delete-post)

## Upload Post
### Request
| Method  | URL  |
|---|---|
| POST  |  /api/post/upload  |
### Param
| Name |  Value |
|---|---|
| writer_id  | user's uniq id |
| text | the text of post |
| contents_path | Array of content's path |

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

## Modify Post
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
| content_path | Array of contents' path |

### Response
~~~json
{
    "code" : 200,
    "message" : "success"
}
~~~


## Delete Post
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
