# 社区
1 社区首页（{{url}}/api/community/getContent）

请求方式： GET
是否登陆： true

请求参数：

|参数名称    |是否必填   |是否加入验签 |参数说明 |
|--------   |--------  |----------|--------|
| category_id |N       |  N	  |分类id    |
| order_type  |Y       |   Y      |1:热度 2最新发帖 3最早发帖 4最新回复  |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "title": [
            {
                "id": 1,
                "name": "全部",
                "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/7b509adbc150f572.png",
                "status": 1,
                "created_at": "2020-09-24 13:29:25",
                "content_imgs": "[{\"img\":\"http:\/\/live-broadcast-system.oss-cn-hongkong.aliyuncs.com\/c03c737c7502cb12.png\",\"url\":\"www.baidu.com\"},{\"img\":\"http:\/\/live-broadcast-system.oss-cn-hongkong.aliyuncs.com\/c03c737c7502cb12.png\",\"url\":\"www.baidu.com\"}]",
                "annoucement_id": null
            },
            {
                "id": 2,
                "name": "天下杂谈",
                "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/7b509adbc150f572.png",
                "status": 1,
                "created_at": "2020-07-21 16:19:50",
                "content_imgs": "[{\"img\":\"http:\/\/live-broadcast-system.oss-cn-hongkong.aliyuncs.com\/c03c737c7502cb12.png\",\"url\":\"www.baidu.com\"},{\"img\":\"http:\/\/live-broadcast-system.oss-cn-hongkong.aliyuncs.com\/c03c737c7502cb12.png\",\"url\":\"www.baidu.com\"}]",
                "annoucement_id": null
            },
            {
                "id": 3,
                "name": "足球天地",
                "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/a44ba45c104c60dc.png",
                "status": 1,
                "created_at": "2020-07-04 17:22:54",
                "content_imgs": "[{\"img\":\"http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/91969aef4a891373.png\",\"url\":\"www.baidu.com\"}]",
                "annoucement_id": "[1,2]"
            }
        ],
        "banner": [
            {
                "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/c03c737c7502cb12.png",
                "url": "www.baidu.com"
            },
            {
                "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/c03c737c7502cb12.png",
                "url": "www.baidu.com"
            }
        ],
        "top_posts": [
            {
                "id": 3,
                "title": "标题1121"
            },
            {
                "id": 32,
                "title": "标题123456"
            },
            {
                "id": 2,
                "title": "1231"
            }
        ],
        "normal_posts": [
            {
                "id": 68,
                "title": "我94196",
                "imgs": null,
                "content": "我是测试数据",
                "fabolus_number": 0,
                "collect_number": 0,
                "respon_number": 0,
                "created_at": "2020-08-09 20:05:14"
            },
            {
                "id": 69,
                "title": "我是嗯",
                "imgs": null,
                "content": "919191199",
                "fabolus_number": 0,
                "collect_number": 0,
                "respon_number": 0,
                "created_at": "2020-08-09 20:06:06"
            },
            {
                "id": 77,
                "title": "我会一直2",
                "imgs": "null",
                "content": "你体重额回一下锤子",
                "fabolus_number": 0,
                "collect_number": 0,
                "respon_number": 0,
                "created_at": "2020-08-10 20:36:50"
            },
            {
                "id": 83,
                "title": "5181919doggy",
                "imgs": "[\"http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/a72a85c32e1f20e1.jpg\"]",
                "content": "突突突突",
                "fabolus_number": 0,
                "collect_number": 0,
                "respon_number": 0,
                "created_at": "2020-08-10 22:35:17"
            },
            {
                "id": 85,
                "title": "我会一直2",
                "imgs": "[\"http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/1435304d24146c00.jpg\"]",
                "content": "111212121",
                "fabolus_number": 0,
                "collect_number": 0,
                "respon_number": 0,
                "created_at": "2020-08-10 22:38:16"
            }
        ],
        "count": 5
    }
}

2 搜索（{{url}}/api/community/getContentByKeyWord）

请求方式： GET
是否登陆： true

请求参数：

|参数名称    |是否必填   |是否加入验签 |参数说明 |
|--------   |--------  |----------|--------|
| key_word |N       |  N	  |关键字    |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "format_posts": [],
        "format_matches": [
            {
                "match_id": "3416888",
                "competition_short_name_zh": 捷丙C,
                "home_team_name_zh": "多马日利采",
                "away_team_name_zh": "皮耳森B队",
                "match_time": "1970-01-01 08:00:00"
            }
        ],
        "information": [],
        "users": []
    }
}

# 资讯
1 主题栏（{{url}}/api/information/titleBar）

请求方式： GET
是否登陆： true

请求参数：

|参数名称    |是否必填   |是否加入验签 |参数说明 |
|--------   |--------  |----------|--------|
| key_word |N       |  N	  |关键字    |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": [
        {
            "competition_id": 356,
            "short_name_zh": "头条",
            "type": 1
        },
        {
            "competition_id": 542,
            "short_name_Zh": "中超",
            "type": 0
        },
        {
            "competition_id": 46,
            "short_name_Zh": "欧冠杯",
            "type": 0
        },
        {
            "competition_id": 491,
            "short_name_Zh": "亚冠杯",
            "type": 0
        },
        {
            "competition_id": 491,
            "short_name_Zh": "亚冠杯",
            "type": 0
        },
        {
            "competition_id": 45,
            "short_name_Zh": "欧洲杯",
            "type": 0
        },
        {
            "competition_id": 120,
            "short_name_Zh": "西甲",
            "type": 0
        },
        {
            "competition_id": 129,
            "short_name_Zh": "德甲",
            "type": 0
        },
        {
            "competition_id": 142,
            "short_name_Zh": "法甲",
            "type": 0
        },
        {
            "competition_id": 108,
            "short_name_Zh": "意甲",
            "type": 0
        },
        {
            "competition_id": 567,
            "short_name_Zh": "日职联",
            "type": 0
        },
        {
            "competition_id": 590,
            "short_name_Zh": "澳超",
            "type": 0
        },
        {
            "competition_id": 491,
            "short_name_Zh": "亚冠杯",
            "type": 0
        },
        {
            "competition_id": 491,
            "short_name_Zh": "亚冠杯",
            "type": 0
        }
    ]
    }