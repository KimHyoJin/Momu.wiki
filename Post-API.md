## upload post
### Request
| Method  | URL  |
|---|---|
| POST  |  /api/post/upload  |
### Param
| Name |  Value |
|---|---|
| userId  | user's uniq id |
| text | the text of post |
| type | type of post |
| path | the path of post's content. it exist when type involves image or video |

#### type
0 : text
1 : image
2 : video

ex) type = 3 : image + video

#### Response
~~~json
{
    "code" : 200,
    "message" : "success",
    "result" : {
        "post_id" : 0
    }
}
~~~
