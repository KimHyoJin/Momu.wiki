## Member API list
* [Sign In](https://github.com/KimHyoJin/Momu/wiki/Member-API#sign-in)
* [Sign Up](https://github.com/KimHyoJin/Momu/wiki/Member-API#sign-up)
* [Get Member Info](https://github.com/KimHyoJin/Momu/wiki/Member-API#get-member-info)
* [Check Redundant Id](https://github.com/KimHyoJin/Momu/wiki/Member-API#check-redundatn-id)

## Sign In
### Request
| Method  | URL  |
|---|---|
| POST  |  /api/member/signin  |
### Param
| Name |  Value |
|---|---|
| user_id  | user's uniq id |
| user_name | user's name |
| passwd | user's password (encryption) |
| prof_path| path of profile image (default image) |

### Response
~~~json
{
    "code" : 200,
    "message" : "success",
    "result" : {
        status : "error info or success"  
    }
}
~~~

## Sign Up
### Request
| Method  | URL  |
|---|---|
| POST  |  /api/member/signup |
### Param
| Name |  Value |
|---|---|
| user_id  | user's uniq id |
| passwd | user's password (encryption) |

### Response
~~~json
{
    "code" : 200,
    "message" : "success",
    "result" : {
        status : "error info or success"  
    }
}
~~~


## Get Member Info
### Request
| Method  | URL  |
|---|---|
| GET |  /api/member/info&userId={userId}  |

### Response
~~~json
{
    "code" : 200,
    "message" : "success"
}
~~~


## Check Redundant Id
### Request
| Method  | URL  |
|---|---|
| GET |  /api/member/check&userId={userId}  |

### Response
~~~json
{
    "code" : 200,
    "message" : "success"
}
~~~
