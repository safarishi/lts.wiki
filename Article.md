## 文章列表

    GET /api/articles

### 请求参数

### 权限要求

    暂无

### 返回结果

|部分参数|说明|
|:----|:----|
| picture_news | 首页图片信息 |
| thumbnail_url | 图片url地址 |
| article_list.column_id | 栏目id |
| article_list.column_name | 栏目名称 |
| article_list.articles.origin | 来源 |
| article_list.articles.author | 作者 |

    {
        "picture_news": [
            {
                "id": 1,
                "title": "标题",
                "thumbnail_url": "图片 url",
                "origin": "origin",
                "author": "Mr.demo",
                "created_at": "2015-10-14 10:19:03"
            },
            {
                "id": 2,
                "title": "标题",
                "thumbnail_url": "图片 url",
                "origin": "origin",
                "author": "Mr.demo",
                "created_at": "2015-10-14 10:19:03"
            },
            {
                "id": 3,
                "title": "标题",
                "thumbnail_url": "图片 url",
                "origin": "origin",
                "author": "Mr.demo",
                "created_at": "2015-10-14 10:19:03"
            }
        ],
        "article_list": [
            {
                "column_id": 1,
                "column_name": "栏目名称",
                "articles": [
                    {
                        "id": 11,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    },
                    {
                        "id": 12,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    },
                    {
                        "id": 13,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    }
                ]
            },
            {
                "column_id": 2,
                "column_name": "栏目名称",
                "articles": [
                    {
                        "id": 11,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    },
                    {
                        "id": 14,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    },
                    {
                        "id": 15,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    }
                ]
            },
            {
                "column_id": 3,
                "column_name": "栏目名称",
                "articles": [
                    {
                        "id": 11,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    },
                    {
                        "id": 14,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    },
                    {
                        "id": 15,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    }
                ]
            },
            {
                "column_id": 4,
                "column_name": "栏目名称",
                "articles": [
                    {
                        "id": 11,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    },
                    {
                        "id": 14,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    },
                    {
                        "id": 15,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    }
                ]
            },
            {
                "column_id": 5,
                "column_name": "栏目名称",
                "articles": [
                    {
                        "id": 11,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    },
                    {
                        "id": 14,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    },
                    {
                        "id": 15,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    }
                ]
            },
            {
                "column_id": 6,
                "column_name": "栏目名称",
                "articles": [
                    {
                        "id": 11,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    },
                    {
                        "id": 14,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    },
                    {
                        "id": 15,
                        "title": "文章标题",
                        "thumbnail_url": "图片 地址",
                        "origin": "origin",
                        "author": "Mr.han",
                        "created_at": "2015-10-14 10:19:03"
                    }
                ]
            }
        ]
    }

## 文章详情

    GET /api/articles/{id}

### 请求参数

### 权限要求

    暂无

### 返回结果

|部分参数|说明|
|:----|:----|
| is_starred | 文章是否被收藏标志位 |
| hot_comments.favours | 评论被点赞次数 |
| hot_comments.is_favoured | 评论是否被点赞标志位 |

    {
        "article": {
            "id": 1,
            "title": "文章标题",
            "origin": "来源",
            "author": "作者",
            "created_at": "2015-08-11 13:22:49",
            "thumbnail_url": "缩略图地址",
            "content": "<p>文章内容</p>",
            "is_starred": false
        },
        "related_articles": [
            {
                "id": 2,
                "thumbnail_url": "图片地址",
                "title": "文章标题",
                "origin": "来源",
                "author": "作者",
                "created_at": "2015-08-11 13:22:49"
            },
            {
                "id": 3,
                "thumbnail_url": "图片地址",
                "title": "文章标题",
                "origin": "来源",
                "author": "作者",
                "created_at": "2015-08-11 13:22:49"
            }
        ],
        "hot_comments": [
            {
                "_id": {
                    "$id": "56398af3408d3b280c00002f"
                },
                "content": "评论的内容",
                "created_at": "2015-10-14 10:55:08",
                "favours": 8,
                "is_favoured": true,
                "user": {
                    "_id": {
                        "$id": "56398af3408d3b280c00002f"
                    },
                    "display_name": "用户昵称",
                    "avatar_url": "用户头像地址"
                },
                "article": {
                    "id": 1,
                    "thumbnail_url": "图片地址",
                    "title": "文章标题",
                    "origin": "文章来源",
                    "author": "作者",
                    "created_at": "2015-08-11 13:22:49"
                },
                "replies": [
                    {
                        "_id": {
                            "$id": "56399d11408d3b240c00002e"
                        },
                        "created_at": "2015-08-31 16:46:23",
                        "content": "评论回复内容",
                        "user": {
                            "_id": {
                                "$id": "56398af3408d3b280c00002f"
                            },
                            "display_name": "用户昵称",
                            "avatar_url": "用户头像地址"
                        }
                    },
                    {
                        "_id": {
                            "$id": "56399d11408d3b240c00002e"
                        },
                        "created_at": "2015-08-31 16:46:23",
                        "content": "评论回复内容",
                        "user": {
                            "display_name": "来自火星的用户",
                            "avatar_url": "用户头像"
                        }
                    }
                ]
            },
            {
                "_id": {
                    "$id": "56398af3408d3b280c00002f"
                },
                "content": "文章评论内容",
                "created_at": "2015-10-14 10:55:08",
                "favours": 8,
                "is_favoured": false,
                "user": {
                    "_id": {
                        "$id": "56398af3408d3b280c00002f"
                    },
                    "display_name": "用户昵称",
                    "avatar_url": "用户头像地址"
                },
                "article": {
                    "id": 2,
                    "thumbnail_url": "图片地址",
                    "title": "文章标题",
                    "origin": "文章来源",
                    "author": "作者",
                    "created_at": "2015-08-11 13:22:49"
                },
                "replies": [
                    {
                        "_id": {
                            "$id": "56398af3408d3b280c00002f"
                        },
                        "created_at": "2015-08-31 16:46:23",
                        "content": "评论回复内容",
                        "user": {
                            "_id": {
                                "$id": "56398af3408d3b280c00002f"
                            },
                            "display_name": "用户昵称",
                            "avatar_url": "用户头像地址"
                        }
                    }
                ]
            }
        ]
    }

## 文章评论

    POST /api/articles/{id}/comments

### 请求参数

|名称|格式|说明|
|:----|:----|:----|
| content | string | **必填**，内容 |

### 权限要求

    暂无

### 返回结果1-登录用户

    {
        "_id": {
            "$id": "5639aa7c408d3b280c000031"
        },
        "content": "评论内容",
        "created_at": "2015-08-16 22:40:31",
        "user": {
            "_id": {
                "$id": "56398af3408d3b280c00002f"
            },
            "display_name": "用户昵称",
            "avatar_url": "用户头像地址"
        }
    }

### 返回结果2-匿名用户

    {
        "id": 1,
        "content": "评论内容",
        "created_at": "2015-08-16 22:40:31",
        "user": {
            "display_name": "用户昵称",
            "avatar_url": "用户头像地址"
        }
    }

## 文章评论列表

    GET /api/articles/{id}/comments

### 请求参数

### 权限要求

    暂无

### 返回结果

|部分参数|说明|
|:----|:----|
| lists.favours | 评论被点赞次数 |
| lists.is_favoured | 评论是否被点赞标志位 |
| extras.favours | 评论被点赞次数 |
| extras.is_favoured | 评论是否被点赞标志位 |

    {
        "lists": [
            {
                "_id": {
                    "$id": "56398af3408d3b280c00002f"
                },
                "content": "评论内容",
                "created_at": "2015-08-25 14:25:05",
                "favours": 8,
                "is_favoured": false,
                "user": {
                    "_id": {
                        "$id": "56398af3408d3b280c00002f"
                    },
                    "display_name": "用户昵称",
                    "avatar_url": "用户头像地址"
                },
                "article": {
                    "id": 1,
                    "thumbnail_url": "图片地址",
                    "title": "文章标题",
                    "origin": "文章来源",
                    "author": "文章作者",
                    "created_at": "2015-08-11 13:22:49"
                }
            },
            {
                "_id": {
                    "$id": "56398af3408d3b280c00002f"
                },
                "content": "评论内容",
                "created_at": "2015-08-25 14:25:05",
                "favours": 8,
                "is_favoured": true,
                "user": {
                    "display_name": "用户昵称",
                    "avatar_url": "用户头像地址"
                },
                "article": {
                    "id": 1,
                    "thumbnail_url": "图片地址",
                    "title": "文章标题",
                    "origin": "文章来源",
                    "author": "文章作者",
                    "created_at": "2015-08-11 13:22:49"
                },
                "replies": [
                    {
                        "id": 2,
                        "created_at": "2015-08-25 16:07:04",
                        "content": "评论回复内容",
                        "user": {
                            "display_name": "用户昵称",
                            "avatar_url": "用户头像地址"
                        }
                    },
                    {
                        "id": 3,
                        "created_at": "2015-08-25 16:07:04",
                        "content": "评论回复内容",
                        "user": {
                            "_id": {
                                "$id": "56398af3408d3b280c00002f"
                            },
                            "display_name": "用户昵称",
                            "avatar_url": "用户头像地址"
                        }
                    }
                ]
            }
        ],
        "extras": [
            {
                "_id": {
                    "$id": "56398af3408d3b280c00002f"
                },
                "content": "评论内容",
                "created_at": "2015-08-25 14:25:05",
                "favours": 8,
                "is_favoured": false,
                "user": {
                    "_id": {
                        "$id": "56398af3408d3b280c00002f"
                    },
                    "display_name": "用户昵称",
                    "avatar_url": "用户头像地址"
                },
                "article": {
                    "id": 1,
                    "thumbnail_url": "图片地址",
                    "title": "文章标题",
                    "origin": "文章来源",
                    "author": "文章作者",
                    "created_at": "2015-08-11 13:22:49"
                },
                "replies": [
                    {
                        "id": 2,
                        "created_at": "2015-08-25 16:07:04",
                        "content": "评论回复内容",
                        "user": {
                            "display_name": "用户昵称",
                            "avatar_url": "用户头像地址"
                        }
                    }
                ]
            },
            {
                "_id": {
                    "$id": "56398af3408d3b280c00002f"
                },
                "content": "评论内容",
                "created_at": "2015-08-25 14:25:05",
                "favours": 8,
                "is_favoured": false,
                "user": {
                    "display_name": "用户昵称",
                    "avatar_url": "用户头像地址"
                },
                "article": {
                    "id": 1,
                    "thumbnail_url": "图片地址",
                    "title": "文章标题",
                    "origin": "文章来源",
                    "author": "文章作者",
                    "created_at": "2015-08-11 13:22:49"
                },
                "replies": [
                    {
                        "_id": {
                            "$id": "56398af3408d3b280c00002f"
                        },
                        "created_at": "2015-08-25 16:07:04",
                        "content": "评论回复内容",
                        "user": {
                            "display_name": "用户昵称",
                            "avatar_url": "用户头像地址"
                        }
                    }
                ]
            }
        ]
    }

### 文章搜索

    GET /api/search/articles

### 请求参数

|名称|格式|说明|
|:----|:----|:----|
| q | string | **可选**，搜索关键词 |
| page | number | **可选**，第几页数据，默认值: 1 |
| per_page | number | **可选**，每页显示数据条目，默认值: 20 |

### 权限要求

    暂无

### 返回结果

    [
        {
            "id": 1,
            "thumbnail_url": "图片地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
        },
        {
            "id": 2,
            "thumbnail_url": "图片地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
        },
        {
            "id": 3,
            "thumbnail_url": "图片地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
        }
    ]

## 文章评论点赞

    PUT /api/articles/{id}/comments/{comment_id}/favours

### 请求参数

### 权限要求

    登录用户

### 返回结果

|部分参数|说明|
|:----|:----|
| article_comment_id | 文章评论id |
| favours | 评论被点赞次数 |

    {
        "article_comment_id": "5634def6c581b9382c00002f",
        "favours": 1
    }

## 文章评论取消点赞

    DELETE /api/articles/{id}/comments/{comment_id}/favours

### 请求参数

### 权限要求

    登录用户

### 返回结果

|部分参数|说明|
|:----|:----|
| article_comment_id | 文章评论id |
| favours | 评论被点赞次数 |

    {
        "article_comment_id": "5634def6c581b9382c00002f",
        "favours": 0
    }

## 文章收藏

    PUT /api/articles/{id}/stars

### 请求参数

### 权限要求

    登录用户

### 返回结果

    {
        "_id": {
            "$id": "5638aa8a408d3bb02f00002c"
        },
        "created_at": "2015-08-16 22:27:25"
    }

## 文章取消收藏

    DELETE /api/articles/{id}/stars

### 请求参数

### 权限要求

    登录用户

### 返回结果

    Status: 204 No Content

## 更多文章

    GET /api/more_articles/{column_id}

### 请求参数

### 权限要求

    暂无

### 返回结果

    [
      {
        "column_id": "15",
        "column_name": "栏目名称",
        "articles": [
          {
            "id": "27911",
            "thumbnail_url": "图片地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
          },
          {
            "id": "27778",
            "thumbnail_url": "图片地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
          },
          {
            "id": "27763",
            "thumbnail_url": "图片地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
          }
        ]
      },
      {
        "column_id": "72",
        "column_name": "栏目名称",
        "articles": [
          {
            "id": "43460",
            "thumbnail_url": "图片地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
          },
          {
            "id": "43344",
            "thumbnail_url": "图片地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
          },
          {
            "id": "43214",
            "thumbnail_url": "图片地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
          }
        ]
      },
      {
        "column_id": "73",
        "column_name": "栏目名称",
        "articles": [
          {
            "id": "27703",
            "thumbnail_url": "图片地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
          },
          {
            "id": "27518",
            "thumbnail_url": "图片地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
          },
          {
            "id": "27517",
            "thumbnail_url": "图片地址",
            "title": "文章标题",
            "origin": "文章来源",
            "author": "文章作者",
            "created_at": "2015-08-11 13:22:49"
          }
        ]
      }
    ]


## 文章评论回复

    POST /api/articles/{id}/comments/{comment_id}/replies

### 请求参数

|名称|格式|说明|
|:----|:----|:----|
| content | string | **必填**，内容 |

### 权限要求

    登录用户

### 输出参数

### 返回结果

    {
        "_id": {
            "$id": "5638aa8a408d3bb02f00002c"
        },
        "user": {
            "_id": {
                "$id": "56398af3408d3b280c00002f"
            },
            "display_name": "用户昵称",
            "avatar_url": "用户头像地址"
        },
        "created_at": "2015-08-16 23:03:54",
        "content": "回复内容"
    }

## 文章评论匿名回复

    POST /api/articles/{id}/comments/{comment_id}/anonymous_replies

### 请求参数

|名称|格式|说明|
|:----|:----|:----|
| content | string | **必填**，内容 |

### 权限要求

    暂无

### 输出参数

### 返回结果

    {
        "_id": {
            "$id": "5638aa8a408d3bb02f00002c"
        },
        "user": {
            "display_name": "用户昵称",
            "avatar_url": "用户头像地址"
        },
        "created_at": "2015-08-16 23:03:54",
        "content": "回复内容"
    }