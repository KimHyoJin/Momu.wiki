## Feed API list
* [Get feeds](https://github.com/KimHyoJin/Momu/wiki/Feed-API#get-feeds)
* [Get a media](https://github.com/KimHyoJin/Momu/wiki/Feed-API#get-a-media)

## Get feeds

Request feeds.  
Feeds are sorted by time stamp with descending order.  
The maximum number of feeds is ten.

### Request
| Method | URL |
|---|---|
| POST | /api/feed/get_feeds |

### Param
| Name | Value |
| --- | --- |
| user_id | requester's user_id |
| page | page number of feeds (default: 0) |

### Response
~~~json
{
    "code" : 200,
    "message" : "success",
    "result" : {
        "posts" : [ { "post" }, { "post" }, ... ]
    }
}
~~~

#### Post
| Name | Value |
|---|---|
| user_id | writer's id |
| user_name | writer's name |
| prof_path | profile image of the writer |
| post_id | post's id |
| text | text in the post |
| contents_path | Sorted array of file paths |
| timestampe | timestamp for the post |
| likers | a list of likers (user_id) |
| likers_num | the number of likers |

## Get a media

Request a media file of a post.

### Request
| Method | URL |
|---|---|
| POST | /api/feed/get_media |

### Param
| Name | Value |
| --- | --- |
| path | path of request |

### Response
~~~json
{
    "code" : 200,
    "message" : "success",
    "result" : {
        "media" : "a file of requested media"
    }
}
~~~