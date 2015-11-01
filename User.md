## 用户注册

    POST /api/users

### 请求参数

|名称|格式|说明|
|:----|:----|:----|
| client_id | string | **必填**，app key |
| client_secret | string | **必填**，app secret |
| email | string | **必填**，邮箱 |
| password | string | **必填**，密码 |
| password_confirmation | string | **必填**，确认密码 |

### 权限要求

    暂无

### 返回结果

    {
        "id": 4,
        "name": "safari shi",
        "avatar_url": "4/4.png",
        "email": "sshsfl@yeah.net",
        "gender": "女",
        "company": ""
    }

### 用户登录

    POST /api/oauth/access-token

### 请求参数

|名称|格式|说明|
|:----|:----|:----|
| client_id | string | **必填**，app key |
| client_secret | string | **必填**，app secret |
| grant_type | string | **必填**，认证方式（固定值password） |
| username | string | **必填**，用户名（邮箱地址） |
| password | string | **必填**，密码 |

### 权限要求

    暂无

### 返回结果

    {
        "access_token": "iaCRb0Y3fu7pK8WOStopNNR1AvQVJSyNeoAK7cs6",
        "token_type": "Bearer",
        "expires_in": 7200,
        "refresh_token": "npQzTIT2KZHWxsCQFB5EUtpsOl6WMm3ygpqkRxrg"
    }

## 用户退出

    DELETE /api/oauth/invalidate-token

### 请求参数

### 权限要求

    登录用户

### 返回结果

    Status: 204 No Content

## 获取当前用户的信息

    GET /api/user

### 请求参数

### 权限要求

    登录用户

### 返回结果

    {
        "id": 4,
        "name": "safari shi",
        "avatar_url": "4/4.png",
        "email": "sshsfl@yeah.net",
        "gender": "女",
        "company": ""
    }

## 我的评论

    GET /api/user/comments

### 请求参数

|名称|格式|说明|
|:----|:----|:----|
| page | number | **可选**，第几页数据，默认值: 1 |
| per_page | number | **可选**，每页显示数据条目，默认值: 20 |

### 权限要求

    登录用户

### 返回结果

    [
        {
            "id": 27,
            "created_at": "2015-08-25 14:25:05",
            "favours": 3,
            "is_favoured": false,
            "content": "赞同本文的观点",
            "article": {
                "id": 2,
                "thumbnail_url": "../web/mycompass/images/TMP/TMP2.png",
                "title": "国际干散货运输市场2016年展望",
                "origin": "国际航运研究中心2",
                "author": "韩军b",
                "created_at": "2015-08-11 13:22:49"
            },
            "replies": [
                {
                    "id": 33,
                    "created_at": "2015-08-31 13:24:27",
                    "content": "aaaaa哎",
                    "user": {
                        "id": 4,
                        "name": "safari shi",
                        "avatar_url": "4/4.png",
                        "email": "sshsfl@yeah.net",
                        "gender": "女",
                        "company": ""
                    }
                },
                {
                    "id": 34,
                    "created_at": "2015-08-31 13:24:27",
                    "content": "aaaaa哎",
                    "user": {
                        "name": "safari shi",
                        "avatar_url": "4/4.png"
                    }
                }
            ]
        },
        {
            "id": 29,
            "created_at": "2015-08-25 14:25:05",
            "favours": 3,
            "is_favoured": false,
            "content": "赞同本文的观点",
            "article": {
                "id": 2,
                "thumbnail_url": "../web/mycompass/images/TMP/TMP2.png",
                "title": "国际干散货运输市场2016年展望",
                "origin": "国际航运研究中心2",
                "author": "韩军b",
                "created_at": "2015-08-11 13:22:49"
            },
            "replies": [
                {
                    "id": 33,
                    "created_at": "2015-08-31 13:24:27",
                    "content": "aaaaa哎",
                    "user": {
                        "id": 4,
                        "name": "safari shi",
                        "avatar_url": "4/4.png",
                        "email": "sshsfl@yeah.net",
                        "gender": "女",
                        "company": ""
                    }
                },
                {
                    "id": 34,
                    "created_at": "2015-08-31 13:24:27",
                    "content": "aaaaa哎",
                    "user": {
                        "name": "safari shi",
                        "avatar_url": "4/4.png"
                    }
                }
            ]
        }
    ]

## 我的收藏

    GET /api/user/stars

### 请求参数

|名称|格式|说明|
|:----|:----|:----|
| page | number | **可选**，第几页数据，默认值: 1 |
| per_page | number | **可选**，每页显示数据条目，默认值: 20 |

### 权限要求

    登录用户

### 返回结果

    [
        {
            "id": 2,
            "thumbnail_url": "../web/mycompass/images/TMP/TMP2.png",
            "title": "国际干散货运输市场2016年展望",
            "origin": "国际航运研究中心",
            "author": "韩军",
            "created_at": "2015-08-11 13:22:49"
        },
        {
            "id": 2,
            "thumbnail_url": "../web/mycompass/images/TMP/TMP2.png",
            "title": "国际干散货运输市场2016年展望",
            "origin": "国际航运研究中心",
            "author": "韩军",
            "created_at": "2015-08-11 13:22:49"
        },
        {
            "id": 2,
            "thumbnail_url": "../web/mycompass/images/TMP/TMP2.png",
            "title": "国际干散货运输市场2016年展望",
            "origin": "国际航运研究中心",
            "author": "韩军",
            "created_at": "2015-08-11 13:22:49"
        }
    ]

## 我的消息

    GET /api/user/informations

### 请求参数

|名称|格式|说明|
|:----|:----|:----|
| page | number | **可选**，第几页数据，默认值: 1 |
| per_page | number | **可选**，每页显示数据条目，默认值: 20 |

### 权限要求

    登录用户

### 返回结果

    [
        {
            "id": 23,
            "created_at": "2015-10-15 10:31:41",
            "user": {
                "id": 4,
                "name": "safari shi",
                "avatar_url": "4/4.png",
                "email": "sshsfl@yeah.net",
                "gender": "女",
                "company": ""
            },
            "content_info": {
                "reply": "reply to you",
                "comment": {
                    "id": 12,
                    "created_at": "2015-10-15 10:35:16",
                    "content": "need to importance",
                    "owner": {
                        "id": 4,
                        "name": "safari shi",
                        "avatar_url": "4/4.png",
                        "email": "sshsfl@yeah.net",
                        "gender": "女",
                        "company": ""
                    },
                    "article_id": 2
                }
            }
        },
        {
            "id": 24,
            "created_at": "2015-10-15 10:31:41",
            "user": {
                "name": "safari shi",
                "avatar_url": "4/4.png"
            },
            "content_info": {
                "reply": "favour at you",
                "comment": {
                    "id": 12,
                    "created_at": "2015-10-15 10:35:16",
                    "content": "need to importance",
                    "owner": {
                        "id": 4,
                        "name": "safari",
                        "avatar_url": "4/4.png",
                        "email": "sshsfl@yeah.net",
                        "gender": "男",
                        "company": ""
                    },
                    "article_id": 3
                }
            }
        },
        {
            "id": 34,
            "created_at": "2015-10-15 10:40:24",
            "user": {
                "id": 0,
                "name": "root",
                "avatar_url": "4/4.png",
                "email": "sshsfl@yeah.net",
                "gender": "男",
                "company": ""
            },
            "content_info": {
                "system": "this is sys info"
            }
        }
    ]

## 修改用户个人信息

    POST /api/user

### 请求参数

|名称|格式|说明|
|:----|:----|:----|
| avatar_url | string | **可选**，头像 |
| email | string | **可选**，邮箱 |
| display_name | string | **可选**，姓名 |
| gender | string | **可选**，性别 |
| company | string | **可选**，工作单位 |

### 权限要求

    登录用户

### 请求示例

    POST /v2/user HTTP/1.1
    Host: SERVER.EXAMPLE.COM
    Cache-Control: no-cache
    Content-Type: application/x-www-form-urlencoded

### 输出参数

### 返回结果

    {
        "id": 2,
        "name": "safarishi",
        "avatar_url": "avatar url",
        "email": "safarishi@rootant.com",
        "gender": "男",
        "company": "pt",
        "created_at": "2015-08-21 14:57:58",
        "updated_at": "2015-08-21 14:58:05"
    }