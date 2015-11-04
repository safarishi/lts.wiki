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
        "_id": {
            "$id": "5639ae8a408d3b280c000032"
        },
        "password": "$2y$10$Uho5N0IY7rTwmQFeNI6AV..7tj0hBBbQFi51xTw4sVEI3bUth7QU.",
        "avatar_url": "用户头像",
        "email": "邮箱",
        "created_at": "2015-11-04 15:06:50",
        "updated_at": "2015-11-04 15:06:50"
    }

### 用户登录

    POST /api/oauth/access_token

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
        "access_token": "Fg54Vv7yMaKcA6NmU6PY2NS1RV8ucTPcjaLDyhfa",
        "token_type": "Bearer",
        "expires_in": 3600
    }

## 用户退出

    DELETE /api/oauth/invalidate_token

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
        "_id": {
            "$id": "5639ae8a408d3b280c000032"
        },
        "password": "$2y$10$Uho5N0IY7rTwmQFeNI6AV..7tj0hBBbQFi51xTw4sVEI3bUth7QU.",
        "avatar_url": "用户头像",
        "email": "邮箱",
        "created_at": "2015-11-04 15:06:50",
        "updated_at": "2015-11-04 15:06:50"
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

|部分参数|说明|
|:----|:----|
| favours | 评论被点赞次数 |
| is_favoured | 评论是否被点赞标志位 |

    [
        {
            "_id": {
              "$id": "5639aa7c408d3b280c000031"
            },
            "created_at": "2015-08-25 14:25:05",
            "favours": 3,
            "is_favoured": false,
            "content": "评论内容",
            "article": {
                "id": 2,
                "thumbnail_url": "文章缩略图地址",
                "title": "文章标题",
                "origin": "文章来源",
                "author": "文章作者",
                "created_at": "2015-08-11 13:22:49"
            },
            "replies": [
                {
                    "id": 33,
                    "created_at": "2015-08-31 13:24:27",
                    "content": "评论回复内容",
                    "user": {
                        "_id": {
                          "$id": "5638aa8a408d3bb02f00002c"
                        },
                        "avatar_url": "用户头像地址",
                        "display_name": "用户昵称"
                    }
                },
                {
                    "id": 34,
                    "created_at": "2015-08-31 13:24:27",
                    "content": "评论回复内容",
                    "user": {
                        "avatar_url": "用户头像地址",
                        "display_name": "用户昵称"
                    }
                }
            ]
        },
        {
            "id": 29,
            "created_at": "2015-08-25 14:25:05",
            "favours": 3,
            "is_favoured": false,
            "content": "评论内容",
            "article": {
                "id": 2,
                "thumbnail_url": "文章缩略图地址",
                "title": "文章标题",
                "origin": "文章来源",
                "author": "文章作者",
                "created_at": "2015-08-11 13:22:49"
            },
            "replies": [
                {
                    "id": 33,
                    "created_at": "2015-08-31 13:24:27",
                    "content": "评论回复内容",
                    "user": {
                        "_id": {
                          "$id": "5638aa8a408d3bb02f00002c"
                        },
                        "avatar_url": "用户头像地址",
                        "display_name": "用户昵称"
                    }
                },
                {
                    "id": 34,
                    "created_at": "2015-08-31 13:24:27",
                    "content": "评论回复内容",
                    "user": {
                        "avatar_url": "用户头像地址",
                        "display_name": "用户昵称"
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
            "thumbnail_url": "文章缩略图地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
        },
        {
            "id": 2,
            "thumbnail_url": "文章缩略图地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
        },
        {
            "id": 2,
            "thumbnail_url": "文章缩略图地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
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
        "_id": {
            "$id": "5639ae8a408d3b280c000032"
        },
        "password": "$2y$10$Uho5N0IY7rTwmQFeNI6AV..7tj0hBBbQFi51xTw4sVEI3bUth7QU.",
        "avatar_url": "头像地址",
        "display_name": "用户昵称",
        "email": "邮箱",
        "company": "单位",
        "created_at": "2015-11-04 15:06:50",
        "updated_at": "2015-11-04 15:06:50"
    }