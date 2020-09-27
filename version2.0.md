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

2 头条栏（{{url}}/api/information/titleContent）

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
        "banner": [
            {
                "img": "http://k.sinaimg.cn/n/sports/2_ori/dfic/49d350e9/122/w1024h698/20200922/20ed-izmihnu1111484.jpg/w170h115hdp.jpg",
                "title": "穆里尼奥变成了瓜迪奥拉 却输在没有变回自己",
                "information_id": 1
            },
            {
                "img": "http://n.sinaimg.cn/sports/630/w360h270/20200922/27ca-izmihnu1140882.jpg",
                "title": "国米昂首晋级欧联16强 孔蒂实验4后卫战术大获成功",
                "information_id": 2
            }
        ],
        "matches": [
            {
                "home_team_name": "奥基捷佩斯",
                "home_team_logo": "https://cdn.sportnanoapi.com/football/team/0cdeb1ea76b968c9b9147db96e1c6f6f.png",
                "away_team_name": "阿拉木图凯拉特",
                "away_team_logo": "https://cdn.sportnanoapi.com/football/team/0e9d1039cd1b7234fa5ff84aeb1d2764.png",
                "group_num": 0,
                "round_num": 11,
                "competition_type": 1,
                "competition_name": "哈萨超",
                "competition_color": null,
                "match_time": "18:00",
                "format_match_time": "2020-09-27 18:00",
                "user_num": 47,
                "match_id": 3295838,
                "is_start": false,
                "status_id": 1,
                "is_interest": false,
                "neutral": 0,
                "competition_id": 356,
                "note": "",
                "home_scores": "[0,0,0,0,0,0,0]",
                "away_scores": "[0,0,0,0,0,0,0]",
                "steamLink": "",
                "line_up": false,
                "mlive": true,
                "home_win": 0
            },
            {
                "home_team_name": "阿斯塔纳",
                "home_team_logo": "https://cdn.sportnanoapi.com/football/team/187d257d16fe8258e549af16bfae34f6.png",
                "away_team_name": "捷迪苏",
                "away_team_logo": "https://cdn.sportnanoapi.com/football/team/d170d88f6e60eeee57486405474e1f9f.png",
                "group_num": 0,
                "round_num": 11,
                "competition_type": 1,
                "competition_name": "哈萨超",
                "competition_color": null,
                "match_time": "20:15",
                "format_match_time": "2020-09-27 20:15",
                "user_num": 31,
                "match_id": 3295842,
                "is_start": false,
                "status_id": 1,
                "is_interest": false,
                "neutral": 0,
                "competition_id": 356,
                "note": "",
                "home_scores": "[0,0,0,0,0,0,0]",
                "away_scores": "[0,0,0,0,0,0,0]",
                "steamLink": "",
                "line_up": false,
                "mlive": true,
                "home_win": 0
            }
        ],
        "information": {
            "list": [
                {
                    "id": 2,
                    "title": "国米昂首晋级欧联16强 孔蒂实验4后卫战术大获成功",
                    "img": "http://cms-bucket.ws.126.net/2020/0228/67458887p00q6efqi00qqc000o100h0c.png?imageView&thumbnail=550x0",
                    "respon_number": 0,
                    "hit": 0,
                    "fabolus_number": 0,
                    "competition_id": 356,
                    "competition_short_name_zh": "哈萨超"
                },
                {
                    "id": 1,
                    "title": "穆里尼奥变成了瓜迪奥拉 却输在没有变回自己",
                    "img": "https://n.sinaimg.cn/sports/transform/141/w547h394/20200302/d87b-iqfqmat3185417.jpg",
                    "respon_number": 0,
                    "hit": 0,
                    "fabolus_number": 0,
                    "competition_id": 356,
                    "competition_short_name_zh": "哈萨超"
                }
            ],
            "count": 2
        }
    }
}

3 各赛事主页（{{url}}/api/information/competitionContent）

请求方式： GET
是否登陆： true

请求参数：

|参数名称    |是否必填   |是否加入验签 |参数说明 |
|--------   |--------  |----------|--------|
| competition_id |N       |  N	  |赛事id    |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "matches": [
            {
                "home_team_name": "奥基捷佩斯",
                "home_team_logo": "https://cdn.sportnanoapi.com/football/team/0cdeb1ea76b968c9b9147db96e1c6f6f.png",
                "away_team_name": "阿拉木图凯拉特",
                "away_team_logo": "https://cdn.sportnanoapi.com/football/team/0e9d1039cd1b7234fa5ff84aeb1d2764.png",
                "group_num": 0,
                "round_num": 11,
                "competition_type": 1,
                "competition_name": "哈萨超",
                "competition_color": null,
                "match_time": "18:00",
                "format_match_time": "2020-09-27 18:00",
                "user_num": 33,
                "match_id": 3295838,
                "is_start": false,
                "status_id": 1,
                "is_interest": false,
                "neutral": 0,
                "competition_id": 356,
                "note": "",
                "home_scores": "[0,0,0,0,0,0,0]",
                "away_scores": "[0,0,0,0,0,0,0]",
                "steamLink": "",
                "line_up": false,
                "mlive": true,
                "home_win": 0
            },
            {
                "home_team_name": "阿斯塔纳",
                "home_team_logo": "https://cdn.sportnanoapi.com/football/team/187d257d16fe8258e549af16bfae34f6.png",
                "away_team_name": "捷迪苏",
                "away_team_logo": "https://cdn.sportnanoapi.com/football/team/d170d88f6e60eeee57486405474e1f9f.png",
                "group_num": 0,
                "round_num": 11,
                "competition_type": 1,
                "competition_name": "哈萨超",
                "competition_color": null,
                "match_time": "20:15",
                "format_match_time": "2020-09-27 20:15",
                "user_num": 33,
                "match_id": 3295842,
                "is_start": false,
                "status_id": 1,
                "is_interest": false,
                "neutral": 0,
                "competition_id": 356,
                "note": "",
                "home_scores": "[0,0,0,0,0,0,0]",
                "away_scores": "[0,0,0,0,0,0,0]",
                "steamLink": "",
                "line_up": false,
                "mlive": true,
                "home_win": 0
            }
        ],
        "information": {
            "list": [
                {
                    "id": 2,
                    "title": "国米昂首晋级欧联16强 孔蒂实验4后卫战术大获成功",
                    "fabolus_number": 0,
                    "respon_number": 0,
                    "img": "http://cms-bucket.ws.126.net/2020/0228/67458887p00q6efqi00qqc000o100h0c.png?imageView&thumbnail=550x0"
                },
                {
                    "id": 1,
                    "title": "穆里尼奥变成了瓜迪奥拉 却输在没有变回自己",
                    "fabolus_number": 0,
                    "respon_number": 0,
                    "img": "https://n.sinaimg.cn/sports/transform/141/w547h394/20200302/d87b-iqfqmat3185417.jpg"
                }
            ],
            "count": 2
        }
    }
}