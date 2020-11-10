# 社区
1 社区首页（{{url}}/api/community/getContent）

请求方式： GET
是否登陆： true

请求参数：

|参数名称    |是否必填   |是否加入验签 |参数说明 |
|--------   |--------  |----------|--------|
| category_id |N       |  N	  |分类id    |
| order_type  |Y       |   Y      |1:热度 2最新发帖 3最早发帖 4最新回复  |
| page       |Y        |   Y      |        |
| size       |Y        |   Y      |        |
| is_refine  |Y        |   Y      | 加精    |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "title": [
            {
                "id": 1,
                "name": "全部"
            },
            {
                "id": 2,
                "name": "天下杂谈"
            },
            {
                "id": 3,
                "name": "足球天地"
            }
        ],
        "banner": [
            {
                "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/c03c737c7502cb12.png",
                "url": "www.baidu.com",
                "type": 1, //1:帖子 根据下方id直接跳转 2:广告 跳上方url 3资讯 根据下方id直接跳转
                "id": 1,
                "title": "999999"
            },
            {
                "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/c03c737c7502cb12.png",
                "url": "www.baidu.com",
                "type": 1,
                "id": 1,
                "title": "999999"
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
                "id": 72,
                "user_id": 4,
                "title": "科恩最",
                "content": "科普文",
                "img": null,
                "imgs": null,
                "created_at": "2020-08-09 20:12:09",
                "hit": 0,
                "fabolus_number": 0,
                "respon_number": 0,
                "collect_number": 0,
                "userInfo": {
                    "id": 4,
                    "nickname": "cokMark07",
                    "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/b57075a366d9c6b7.jpg"
                },
                "is_follow": false,
                "is_collect": false,
                "lasted_resp": "2020-08-09 20:12:09",
                "is_fabolus": false,
                "is_me": false,
                "cat_name": "天下杂谈",
                "cat_id": 2
            }
           
        ],
        "count": 1
    }
}

2 搜索（{{url}}/api/community/getContentByKeyWord）

请求方式： GET
是否登陆： true

请求参数：

|参数名称    |是否必填   |是否加入验签 |参数说明 |
|--------   |--------  |----------|--------|
| key_word |     N     |  N	  |关键字    |
| type     |     N     |  N	  |1：全部 2帖子 3资讯 4赛事 5用户|
| page |     N     |  N	  |    |
| size |     N     |  N	  |    |


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "format_posts": [],
        "format_matches": [
            {
                "home_team_name": "蒂皮塔帕",
                "home_team_logo": "https://cdn.sportnanoapi.com/football/team/e760c892e5b26ce0f9d39165c54eb298.png",
                "away_team_name": "雅利",
                "away_team_logo": "https://cdn.sportnanoapi.com/football/team/9680f6bdcaae3886932672d284bd28d9.png",
                "group_num": null,
                "round_num": null,
                "competition_type": 0,
                "competition_name": "尼拉乙",
                "competition_color": null,
                "match_time": "05:00",
                "format_match_time": "2020-10-05 05:00",
                "user_num": 32,
                "match_id": 3463677,
                "is_start": false,
                "status_id": 8,
                "is_interest": false,
                "neutral": 0,
                "competition_id": 3142,
                "note": "",
                "home_scores": "[0,0,0,3,7,0,0]",
                "away_scores": "[0,0,0,2,3,0,0]",
                "steamLink": "",
                "line_up": false,
                "mlive": true,
                "home_win": 3
            }
        ],
        "information": [
            {
                "id": 1,
                "title": "穆里尼奥变成了瓜迪奥拉 却输在没有变回自己",
                "img": "https://n.sinaimg.cn/sports/transform/141/w547h394/20200302/d87b-iqfqmat3185417.jpg",
                "is_fabolus": false,
                "fabolus_number": 0,
                "respon_number": 0,
                "competition_id": 356,
                "created_at": "2020-09-23 13:37:35",
                "competition_name": "哈萨克斯坦超级联赛"
            }
        ],
        "users": [
            {
                "id": 1,
                "nickname": "申请昵称",
                "photo": "https://ns-strategy.cdn.bcebos.com/ns-strategy/upload/fc_big_pic/part-00092-3414.jpg",
                "fans_count": 5,
                "is_follow": false
            }
        ]
    }
}

3 关注（{{url}}/api/community/myFollowUserPosts）

请求方式： GET
是否登陆： true

请求参数：

|参数名称 |是否必填   |是否加入验签 |参数说明 |
|-------|--------  |----------|--------|
|page   |--------  |----------|页码|
|size   |--------  |----------|每页数据|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "data": [
            {
                "id": 113,
                "user_id": 30,
                "title": "Yrryhg",
                "content": "Ffghh\n\n\n\nGyuiiii",
                "img": null,
                "imgs": [],
                "created_at": "2020-09-15 19:16:38",
                "hit": 0,
                "fabolus_number": 0,
                "respon_number": 0,
                "collect_number": 0,
                "userInfo": {
                    "id": 30,
                    "nickname": "mark",
                    "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/0e01c054f0f8efad.jpg"
                },
                "is_follow": true,
                "is_collect": false,
                "lasted_resp": "2020-09-15 19:16:38",
                "is_fabolus": false,
                "is_me": false,
                "cat_name": "全部",
                "cat_id": 1
            }
        ],
        "count": 1
    }
}

4 发帖（{{url}}/api/community/postAdd）

请求方式： GET
是否登陆： true

请求参数：

|参数名称    |是否必填   |是否加入验签 |参数说明|
|--------   |-------- |----------|--------|
| content   |   Y     |    N	  |内容    |
| title     |   Y     |    N	  |标题    |
| cat_id    |   Y     |    N	  |分类    |
| is_save   |   Y     |    N	  |是否保存 |
| imgs      |   Y     |    N	  |图片    |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
}

5 热搜榜（{{url}}/api/community/hotSearch）

请求方式： GET
是否登陆： true

请求参数：

|参数名称    |是否必填   |是否加入验签 |参数说明|
|--------   |-------- |----------|--------|

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": [
        {
            "content": "变形金刚大战美猴王",
            "type": 1,  //1:帖子 2资讯 3比赛 根据下方id点击跳转
            "id": 1
        },
        {
            "content": "哥斯拉智斗猪八戒",
            "type": 1,
            "id": 1
        },
        {
            "content": "国足赢得大力神杯",
            "type": 1,
            "id": 1
        },
        {
            "content": "张飞怒斩潘金莲",
            "type": 1,
            "id": 1
        },
        {
            "content": "霸道总裁之魔教教主",
            "type": 1,
            "id": 1
        }
    ]
}

6 帖子详情（{{url}}/api/community/detail）

请求方式： GET
是否登陆： true

请求参数：

|参数名称    |是否必填   |是否加入验签 |参数说明|
|--------   |-------- |----------|--------|
| post_id   |   Y     |    N	  |帖子id    |
| page   |   Y     |    N	  |    |
| size   |   Y     |    N	  |帖子id    |
| order_type   |   Y     |    N	  |1:热度（回复数 默认）2:最早发帖 3:最新发帖 4:最新回复    |
| only_author  |   Y     |    N	  |0/1    |


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "basic": {
            "id": 1,
            "user_id": 1,
            "title": "999999",
            "content": "内容223123123123\n\t\t\t\t\t\t\t\t\n\t\t\t\t\t\t\t\t",
            "img": "https://t8.baidu.com/it/u=3571592872,3353494284&fm=79&app=86&size=h300&n=0&g=4n&f=jpeg?sec=1595922789&t=f6a691e56c290dff1a27ee34afbb2c88",
            "imgs": [
                "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/37e1e9e01586030a.jpg"
            ],
            "created_at": "2020-06-16 13:11:19",
            "hit": null,
            "fabolus_number": 103,
            "respon_number": 37,
            "collect_number": 2,
            "user_info": {
                "id": 1,
                "nickname": "申请昵称",
                "photo": "https://ns-strategy.cdn.bcebos.com/ns-strategy/upload/fc_big_pic/part-00092-3414.jpg",
                "level": 1,
                "is_offical": 0
            },
            "is_follow": false,
            "is_collect": false,
            "lasted_resp": "2020-09-07 19:37:37",
            "is_fabolus": true,
            "is_me": false,
            "cat_name": "全部",
            "cat_id": 1,
            "is_refine": 0
        },
        "comment": [
            {
                "comment_id": 1,
                "user_info": {
                    "id": 4,
                    "mobile": "17343214247",
                    "nickname": "cokMark07",
                    "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/b57075a366d9c6b7.jpg",
                    "level": 1,
                    "is_offical": 0
                },
                "is_follow": false,
                "content": "5omA5b6X5Yiw55qE5omA",
                "child_comment_list": [
                    {
                        "id": 17,
                        "post_id": 102,
                        "post_title": "加加看",
                        "post_content": "魔装学园",
                        "parent_id": 3,
                        "parent_content": "5omA5b6X5Yiw55qE5omA",
                        "content": "c2Rmc2Rmc2Rm",
                        "created_at": "2020-10-05 16:21:01",
                        "fabolus_number": 0,
                        "is_fabolus": false,
                        "user_info": {
                            "id": 4,
                            "mobile": "17343214247",
                            "nickname": "cokMark07",
                            "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/b57075a366d9c6b7.jpg",
                            "level": 1,
                            "is_offical": 0
                        },
                        "is_follow": false,
                        "respon_number": 0,
                        "top_comment_id": 1,
                        "t_u_info": {
                            "id": 2,
                            "mobile": "15670660963",
                            "nickname": "etVII8",
                            "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350",
                            "level": 1,
                            "is_offical": 0
                        }
                    },
                    {
                        "id": 5,
                        "post_id": 102,
                        "post_title": "加加看",
                        "post_content": "魔装学园",
                        "parent_id": 1,
                        "parent_content": "5omA5b6X5Yiw55qE5omA",
                        "content": "5Y2V5aOw6YGT",
                        "created_at": "2020-09-07 19:44:05",
                        "fabolus_number": 1,
                        "is_fabolus": false,
                        "user_info": {
                            "id": 4,
                            "mobile": "17343214247",
                            "nickname": "cokMark07",
                            "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/b57075a366d9c6b7.jpg",
                            "level": 1,
                            "is_offical": 0
                        },
                        "is_follow": false,
                        "respon_number": 0,
                        "top_comment_id": 1,
                        "t_u_info": {
                            "id": 4,
                            "mobile": "17343214247",
                            "nickname": "cokMark07",
                            "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/b57075a366d9c6b7.jpg",
                            "level": 1,
                            "is_offical": 0
                        }
                    }
                ],
                "child_comment_count": 3,
                "is_fabolus": false,
                "fabolus_number": 1,
                "created_at": "2020-09-07 19:37:32"
            }
        ],
        "count": 1
    }
}

7 帖子回复列表（{{url}}/api/community/getAllChildComments）

请求方式： GET
是否登陆： true

请求参数：

|参数名称    |是否必填   |是否加入验签 |参数说明|
|--------   |-------- |----------|--------|
|comment_id |-------- |----------|回复或评论id|
|page       |    Y    |    N     |        |
|size       |    Y    |    N     |        |
 
返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "fatherComment": {
            "id": 1,
            "post_id": 1,
            "post_title": "999999",
            "post_content": "内容223123123123\n\t\t\t\t\t\t\t\t\n\t\t\t\t\t\t\t\t",
            "parent_id": 0,
            "parent_content": "",
            "content": "所得到的所",
            "created_at": "2020-09-07 19:37:32",
            "fabolus_number": 1,
            "is_fabolus": false,
            "userInfo": {
                "id": 4,
                "mobile": "17343214247",
                "nickname": "cokMark07",
                "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/b57075a366d9c6b7.jpg",
                "level": 1
            },
            "is_follow": false,
            "respon_number": 4,
            "top_comment_id": 0,
            "tuInfo": {
                "id": 4,
                "mobile": "17343214247",
                "nickname": "cokMark07",
                "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/b57075a366d9c6b7.jpg",
                "level": 1
            }
        },
        "childComment": [
            {
                "id": 17,
                "post_id": 102,
                "post_title": "加加看",
                "post_content": "魔装学园",
                "parent_id": 3,
                "parent_content": "所得到的所",
                "content": "sdfsdfsdf",
                "created_at": "2020-10-05 16:21:01",
                "fabolus_number": 0,
                "is_fabolus": false,
                "userInfo": {
                    "id": 4,
                    "mobile": "17343214247",
                    "nickname": "cokMark07",
                    "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/b57075a366d9c6b7.jpg",
                    "level": 1
                },
                "is_follow": false,
                "respon_number": 0,
                "top_comment_id": 1,
                "tuInfo": {
                    "id": 2,
                    "mobile": "15670660963",
                    "nickname": "etVII8",
                    "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350",
                    "level": 1
                }
            },
            {
                "id": 5,
                "post_id": 102,
                "post_title": "加加看",
                "post_content": "魔装学园",
                "parent_id": 1,
                "parent_content": "所得到的所",
                "content": "单声道",
                "created_at": "2020-09-07 19:44:05",
                "fabolus_number": 1,
                "is_fabolus": false,
                "userInfo": {
                    "id": 4,
                    "mobile": "17343214247",
                    "nickname": "cokMark07",
                    "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/b57075a366d9c6b7.jpg",
                    "level": 1
                },
                "is_follow": false,
                "respon_number": 0,
                "top_comment_id": 1,
                "tuInfo": {
                    "id": 4,
                    "mobile": "17343214247",
                    "nickname": "cokMark07",
                    "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/b57075a366d9c6b7.jpg",
                    "level": 1
                }
            },
            {
                "id": 3,
                "post_id": 102,
                "post_title": "加加看",
                "post_content": "魔装学园",
                "parent_id": 1,
                "parent_content": "所得到的所",
                "content": "的跨境电商国家大事",
                "created_at": "2020-09-07 19:43:46",
                "fabolus_number": 1,
                "is_fabolus": false,
                "userInfo": {
                    "id": 4,
                    "mobile": "17343214247",
                    "nickname": "cokMark07",
                    "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/b57075a366d9c6b7.jpg",
                    "level": 1
                },
                "is_follow": false,
                "respon_number": 0,
                "top_comment_id": 1,
                "tuInfo": {
                    "id": 2,
                    "mobile": "15670660963",
                    "nickname": "etVII8",
                    "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350",
                    "level": 1
                }
            },
            {
                "id": 2,
                "post_id": 1,
                "post_title": "999999",
                "post_content": "内容223123123123\n\t\t\t\t\t\t\t\t\n\t\t\t\t\t\t\t\t",
                "parent_id": 1,
                "parent_content": "所得到的所",
                "content": "胜多负少大",
                "created_at": "2020-09-07 19:37:37",
                "fabolus_number": 1,
                "is_fabolus": false,
                "userInfo": {
                    "id": 4,
                    "mobile": "17343214247",
                    "nickname": "cokMark07",
                    "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/b57075a366d9c6b7.jpg",
                    "level": 1
                },
                "is_follow": false,
                "respon_number": 0,
                "top_comment_id": 1,
                "tuInfo": {
                    "id": 2,
                    "mobile": "15670660963",
                    "nickname": "etVII8",
                    "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350",
                    "level": 1
                }
            }
        ],
        "count": 4
    }
}


8 用户发表评论（{{url}}/api/community/doComment）

请求方式： GET
是否登陆： true

请求参数：

|参数名称    |是否必填   |是否加入验签 |参数说明|
|--------   |-------- |----------|--------|
|parent_id |    Y    |    Y     |回复或评论id|
|post_id       |    Y    |    N     |        |
|content       |    Y    |    N     |        |
|top_comment_id |    Y   |    N     |        |

 返回结果
 {
    "code": 0,
    "msg": "ok",
    "data": null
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


4资讯详情（{{url}}/api/information/informationInfo）

请求方式： GET
是否登陆： true

请求参数：

|参数名称    |是否必填   |是否加入验签 |参数说明 |
|--------   |--------  |----------|--------|
| information_id |N    |  N	  |资讯文章id|
| order_type |N    |  N	  |0:最热 1:最早 2最新|

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "information_info": {
            "id": 1,
            "admin_id": 0,
            "title": "穆里尼奥变成了瓜迪奥拉 却输在没有变回自己",
            "status": 1,
            "content": "热刺开场的343\n　　，",
            "hit": 4,
            "fabolus_number": 0,
            "created_at": "2020-09-23 13:37:35",
            "updated_at": "2020-09-23 13:37:35",
            "respon_number": 0,
            "img": "https://n.sinaimg.cn/sports/transform/141/w547h394/20200302/d87b-iqfqmat3185417.jpg",
            "competition_id": 356,
            "collect_number": 0,
            "is_report": 0,
            "match_id": 3421936
        },
        "comments": [
            {
                "id": 1,
                "information_id": 1,
                "user_id": 33,
                "content": "很好",
                "parent_id": 0,
                "status": 1,
                "respon_number": 12,
                "fabolus_number": 2,
                "top_comment_id": 0,
                "created_at": "2020-09-27 16:57:11",
                "updated_at": "2020-09-27 16:57:11",
                "t_u_id": 32
            }
        ],
        "count": 1,
        "relate_match": {
            "home_team_name": "瓜亚基尔",
            "home_team_logo": "https://cdn.sportnanoapi.com/football/team/6d064d1f345472d9d6bf47a5d0cc0d71.png",
            "away_team_name": "国家报队",
            "away_team_logo": "https://cdn.sportnanoapi.com/football/team/eed5c3c3c14be4180be2114f1eda1890.png",
            "group_num": 0,
            "round_num": 15,
            "competition_type": 1,
            "competition_name": "厄瓜甲秋",
            "competition_color": "#feca06",
            "match_time": "04:00",
            "format_match_time": "2020-10-03 04:00",
            "user_num": 50,
            "match_id": 3421936,
            "is_start": false,
            "status_id": 1,
            "is_interest": false,
            "neutral": 0,
            "competition_id": 478,
            "note": "",
            "home_scores": "[0,0,0,0,-1,0,0]",
            "away_scores": "[0,0,0,0,-1,0,0]",
            "steamLink": "",
            "line_up": false,
            "mlive": false,
            "home_win": 0
        }
    }
}

5 操作（{{url}}/api/information/informationOperate）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|
| type    |N         |  N	|1，2，3点赞/收藏/举报，4，5，6对应取消    |
| item_type |N       |  N	|1:帖子，2：帖子评论，3：资讯，4：资讯评论 5 直播间发言   |
| item_id |N         |  N	|要操作的id    |
| author_id |N       |  N	|作者id #单独举报用户 author_id=0   |
| content |N         |  N	|举报原因  |
| remark  |N         |  N	|举报说明  |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

6 发表资讯评论（{{url}}/api/information/informationComment）

请求方式： POST
是否登陆： true

请求参数：

|参数名称            |是否必填   |是否加入验签 |参数说明 |
|--------           |--------  |----------|--------|
| information_id    |N         |  N	  |资讯id     |
| top_comment_id    |N         |  N	  |顶级评论id  |
| parent_id         |N         |  N	  |要回复的id  |
| content           |N         |  N	  |评论内容    |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

7 资讯详情（{{url}}/api/information/informationInfo）

请求方式： GET
是否登陆： true

请求参数：

|参数名称            |是否必填   |是否加入验签 |参数说明 |
|--------           |--------  |----------|--------|
| information_id    |N         |  N	  |资讯id     |


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": 
        "information_info": {
            "id": 1,
            "admin_id": 0,
            "title": "穆里尼奥变成了瓜迪奥拉 却输在没有变回自己",
            "status": 1,
            "content": "热刺开场的343\n　　三中卫，戴尔居中，动），钉在那里作为支柱；坦甘加与桑切斯一左一右，穆帅解释“因为他们是我们速度？",
            "hit": 10,
            "fabolus_number": 0,
            "created_at": "2020-09-23 13:37:35",
            "updated_at": "2020-09-23 13:37:35",
            "respon_number": 0,
            "img": "https://n.sinaimg.cn/sports/transform/141/w547h394/20200302/d87b-iqfqmat3185417.jpg",
            "competition_id": 356,
            "collect_number": 0,
            "is_report": 0,
            "match_id": 3421936
        },
        "comments": {
            "id": 1,
            "content": "很好",
            "respon_number": 12,
            "fabolus_number": 2,
            "user_info": {
                "id": 33,
                "nickname": "OpAOEP",
                "photo": "https://www.gravatar.com/avatar/bfffbe5993454b1c23b6b7cc09d9d580?s=120&d=identicon"
            },
            "child_data": [
                {
                    "id": 2,
                    "content": "s d f",
                    "user_info": {
                        "id": 33,
                        "nickname": "OpAOEP",
                        "photo": "https://www.gravatar.com/avatar/bfffbe5993454b1c23b6b7cc09d9d580?s=120&d=identicon"
                    },
                    "t_u_info": {
                        "id": 33,
                        "nickname": "OpAOEP",
                        "photo": "https://www.gravatar.com/avatar/bfffbe5993454b1c23b6b7cc09d9d580?s=120&d=identicon"
                    }
                },
                {
                    "id": 3,
                    "content": "是的发送到发送",
                    "user_info": {
                        "id": 32,
                        "nickname": "BzTkrh",
                        "photo": "https://www.gravatar.com/avatar/abbf678ca9e65442f58c84ea5dc9e31a?s=120&d=identicon"
                    },
                    "t_u_info": {
                        "id": 33,
                        "nickname": "OpAOEP",
                        "photo": "https://www.gravatar.com/avatar/bfffbe5993454b1c23b6b7cc09d9d580?s=120&d=identicon"
                    }
                }
            ]
        },
        "count": 0,
        "relate_match": {
            "match_id": 3421936,
            "competition_id": 478,
            "competition_name": "厄瓜甲秋",
            "home_team_name": "瓜亚基尔",
            "away_team_name": "国家报队",
            "format_match_time": "2020-10-03 04:00"
        }
    }

8 发表评论（{{url}}/api/information/informationComment）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|
| information_id |  N   |  N	|资讯id    |
| top_comment_id |  N   |  N	|一级评论id   |
| parent_id      |  N   |  N	|回复id    |
| t_u_id         |  N   |  N	|回复人id    |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

9 二级评论（{{url}}/api/information/informationChildComment）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|
| information_id |  N   |  N	|资讯id    |
| top_comment_id |  N   |  N	|一级评论id   |
| parent_id      |  N   |  N	|回复id    |
| t_u_id         |  N   |  N	|回复人id    |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": [
        {
            "id": 3,
            "content": "是的发送到发送",
            "fabolus_number": 0,
            "user_info": {
                "id": 32,
                "nickname": "BzTkrh",
                "photo": "https://www.gravatar.com/avatar/abbf678ca9e65442f58c84ea5dc9e31a?s=120&d=identicon"
            },
            "t_user_info": {
                "id": 2,
                "nickname": "etVII8",
                "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350"
            }
        },
        {
            "id": 2,
            "content": "s d f",
            "fabolus_number": 0,
            "user_info": {
                "id": 33,
                "nickname": "OpAOEP",
                "photo": "https://www.gravatar.com/avatar/bfffbe5993454b1c23b6b7cc09d9d580?s=120&d=identicon"
            },
            "t_user_info": {
                "id": 2,
                "nickname": "etVII8",
                "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350"
            }
        }
    ]
    }


10 二级评论（{{url}}/api/information/getCategoryInformation）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "banner": [
            {
                "img": "http://k.sinaimg.cn/n/sports/2_ori/dfic/49d350e9/122/w1024h698/20200922/20ed-izmihnu1111484.jpg/w170h115hdp.jpg",
                "title": "sdfgdgd",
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
                "home_team_name": "彼得罗巴甫尔基锡沙尔",
                "home_team_logo": "https://cdn.sportnanoapi.com/football/team/878deb199becd0f4e22d97df1fe90689.png",
                "away_team_name": "卡伊萨尔",
                "away_team_logo": "https://cdn.sportnanoapi.com/football/team/403bd68b4370ee76b7bfb01aa793fd02.png",
                "group_num": 0,
                "round_num": 11,
                "competition_type": 1,
                "competition_name": "哈萨超",
                "competition_color": "",
                "match_time": "16:00",
                "format_match_time": "2020-09-28 16:00",
                "user_num": 21,
                "match_id": 3295840,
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
                "home_win": 0,
                "matching_time": 0,
                "matching_info": null
            },
            {
                "home_team_name": "卡拉干达矿工",
                "home_team_logo": "https://cdn.sportnanoapi.com/football/team/7d7e431fc196682b785b0558b77d182a.png",
                "away_team_name": "卡斯比阿克套",
                "away_team_logo": "https://cdn.sportnanoapi.com/football/team/31daa109ef7da84540384c59ec0d446f.png",
                "group_num": 0,
                "round_num": 11,
                "competition_type": 1,
                "competition_name": "哈萨超",
                "competition_color": "",
                "match_time": "19:00",
                "format_match_time": "2020-09-28 19:00",
                "user_num": 32,
                "match_id": 3295839,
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
                "home_win": 0,
                "matching_time": 0,
                "matching_info": null
            }
        ],
        "information": {
            "list": [
                {
                    "id": 2,
                    "title": "国米昂首晋级欧联16强 孔蒂实验4后卫战术大获成功",
                    "img": "http://cms-bucket.ws.126.net/2020/0228/67458887p00q6efqi00qqc000o100h0c.png?imageView&thumbnail=550x0",
                    "status": 1,
                    "is_fabolus": false,
                    "fabolus_number": 2,
                    "respon_number": 27,
                    "competition_id": 356,
                    "created_at": "2020-09-23 13:42:20",
                    "is_title": true,
                    "competition_short_name_zh": "哈萨超",
                    "user_info": {
                        "id": 1,
                        "nickname": "123",
                        "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon",
                        "level": 1,
                        "is_offical": 0
                    }
                }
            ],
            "count": 1
        }
    }
    }


# 数据中心

1 FIFA排名（{{url}}/api/footBall/FIFAMaleRank）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|
| region_id |  N   |  N	|区域id，1-欧洲足联、2-南美洲足联、3-中北美洲及加勒比海足协、4-非洲足联、5-亚洲足联、6-大洋洲足联    |
| is_male |  N   |  N	|0:女子 1:男子   |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": [
        {
            "team": {
                "id": 10316,
                "name_zh": "比利时",
                "name_zht": "比利時",
                "name_en": "Belgium",
                "country_logo": "https://cdn.sportnanoapi.com/football/team/f40723ed94042ea9ea36bfb5ad4157b2.png",
                "logo": "https://cdn.sportnanoapi.com/football/team/632c33ade10c9de84bd856bc9e46c6ac.png"
            },
            "region_id": 1,
            "ranking": 1,
            "points": 1773,
            "previous_points": 1765,
            "position_changed": 0
        },
        {
            "team": {
                "id": 10234,
                "name_zh": "法国",
                "name_zht": "法國",
                "name_en": "France",
                "country_logo": "https://cdn.sportnanoapi.com/football/team/8eb4b4c01bf3375828c5494c2f6e7685.png",
                "logo": "https://cdn.sportnanoapi.com/football/team/c25d791bcb75569e9e2538e6c88dcad4.png"
            },
            "region_id": 1,
            "ranking": 2,
            "points": 1744,
            "previous_points": 1733,
            "position_changed": 0
        }
    ]
    }

2 热门赛事（{{url}}/api/footBall/getHotCompetition）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": [
        {
            "competition_id": 356,
            "logo": "https://cdn.sportnanoapi.com/football/competition/b2db315c601e35550890342833f2b693.png",
            "short_name_zh": "哈萨超"
        },
        {
            "competition_id": 82,
            "logo": "https://cdn.sportnanoapi.com/football/competition/f2dbd92de6199ae5dc117da8e8b9a892.png",
            "short_name_zh": "英超"
        },
        {
            "competition_id": 542,
            "logo": "https://cdn.sportnanoapi.com/football/competition/74ef1042c6c061f558f409876602732d.png",
            "short_name_zh": "中超"
        },
        {
            "competition_id": 46,
            "logo": "https://cdn.sportnanoapi.com/football/competition/b8412e60d779eb9cf46470f647f577d3.png",
            "short_name_zh": "欧冠杯"
        },
        {
            "competition_id": 491,
            "logo": "https://cdn.sportnanoapi.com/football/competition/eeaae676a32150e5c6a65edb83e30f12.png",
            "short_name_zh": "亚冠杯"
        },
        {
            "competition_id": 491,
            "logo": "https://cdn.sportnanoapi.com/football/competition/eeaae676a32150e5c6a65edb83e30f12.png",
            "short_name_zh": "亚冠杯"
        },
        {
            "competition_id": 45,
            "logo": "https://cdn.sportnanoapi.com/football/competition/4e6bd9eef20776ce9bc8d9e5f75faa10.png",
            "short_name_zh": "欧洲杯"
        },
        {
            "competition_id": 120,
            "logo": "https://cdn.sportnanoapi.com/football/competition/dde8fd9247f1b892a08a4ef769c36d8e.png",
            "short_name_zh": "西甲"
        },
        {
            "competition_id": 129,
            "logo": "https://cdn.sportnanoapi.com/football/competition/0c6a25cd746e802296d9064b4504179d.png",
            "short_name_zh": "德甲"
        },
        {
            "competition_id": 142,
            "logo": "https://cdn.sportnanoapi.com/football/competition/6fe1471b3c52fce159dfbf6c6732b8ed.png",
            "short_name_zh": "法甲"
        },
        {
            "competition_id": 108,
            "logo": "https://cdn.sportnanoapi.com/football/competition/33c884ec265d678a52a6d39c596daa74.png",
            "short_name_zh": "意甲"
        },
        {
            "competition_id": 567,
            "logo": "https://cdn.sportnanoapi.com/football/competition/119610dfee9d6d9992acb1cb2238dc5a.png",
            "short_name_zh": "日职联"
        },
        {
            "competition_id": 590,
            "logo": "https://cdn.sportnanoapi.com/football/competition/4011ab715f934c5861951024a586b1af.png",
            "short_name_zh": "澳超"
        },
        {
            "competition_id": 491,
            "logo": "https://cdn.sportnanoapi.com/football/competition/eeaae676a32150e5c6a65edb83e30f12.png",
            "short_name_zh": "亚冠杯"
        },
        {
            "competition_id": 491,
            "logo": "https://cdn.sportnanoapi.com/football/competition/eeaae676a32150e5c6a65edb83e30f12.png",
            "short_name_zh": "亚冠杯"
        }
    ]
    }

3 国家分类（{{url}}/api/footBall/CategoryCountry）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": [
        {
            "category_id": 1,
            "category_name_zh": "国际",
            "country": []
        },
        {
            "category_id": 2,
            "category_name_zh": "欧洲",
            "country": [
                {
                    "country_id": 1,
                    "name_zh": "英格兰",
                    "logo": "https://cdn.sportnanoapi.com/football/country/abe7fa07f4a5fe57b27dfb63c6c445d4.png"
                },
                {
                    "country_id": 43,
                    "name_zh": "亚美尼亚",
                    "logo": "https://cdn.sportnanoapi.com/football/country/f595404e89879ec34891288baa366699.png"
                },
                {
                    "country_id": 44,
                    "name_zh": "黑山",
                    "logo": "https://cdn.sportnanoapi.com/football/country/74a94a3bd93504baaa56aad8fcaca574.png"
                },
                {
                    "country_id": 45,
                    "name_zh": "马耳他",
                    "logo": "https://cdn.sportnanoapi.com/football/country/99e7b1e30266cdd19c21a05fef4942fe.png"
                },
                {
                    "country_id": 46,
                    "name_zh": "卢森堡",
                    "logo": "https://cdn.sportnanoapi.com/football/country/de274048f6f46c1de2c4f521236e6fde.png"
                },
                {
                    "country_id": 47,
                    "name_zh": "法罗群岛",
                    "logo": "https://cdn.sportnanoapi.com/football/country/787bd087d0301ef5a8a1de27d419ee5e.png"
                },
                {
                    "country_id": 48,
                    "name_zh": "格鲁吉亚",
                    "logo": "https://cdn.sportnanoapi.com/football/country/f2b6151103eb60802f6e86fa4cf27c8a.png"
                },
                {
                    "country_id": 49,
                    "name_zh": "阿塞拜疆",
                    "logo": "https://cdn.sportnanoapi.com/football/country/f102845a5631d533dce03496a982b961.png"
                },
                {
                    "country_id": 50,
                    "name_zh": "北马其顿",
                    "logo": "https://cdn.sportnanoapi.com/football/country/b9169163dfef163286252e4e022dd03d.png"
                },
                {
                    "country_id": 51,
                    "name_zh": "安道尔",
                    "logo": "https://cdn.sportnanoapi.com/football/country/aebf0bf9cac14406ce07c80f625322ed.png"
                },
                {
                    "country_id": 121,
                    "name_zh": "圣马力诺",
                    "logo": "https://cdn.sportnanoapi.com/football/country/dc9ef490d6b9e104f0fee41b8f867aed.png"
                },
                {
                    "country_id": 133,
                    "name_zh": "科索沃",
                    "logo": "https://cdn.sportnanoapi.com/football/country/7dae6baab778a12616ef0ed38c44831e.png"
                },
                {
                    "country_id": 177,
                    "name_zh": "直布罗陀",
                    "logo": "https://cdn.sportnanoapi.com/football/country/4a97da40259f29cdfda5aa7666136d20.png"
                },
                {
                    "country_id": 220,
                    "name_zh": "列支敦士登",
                    "logo": "https://cdn.sportnanoapi.com/football/country/af21fbb7b78e62b0c225aa2b6161d24d.png"
                }
            ]
        },
        {
            "category_id": 3,
            "category_name_zh": "美洲",
            "country": [
                {
                    "country_id": 52,
                    "name_zh": "阿根廷",
                    "logo": "https://cdn.sportnanoapi.com/football/country/9d57532591487b78cc400b6e82373d29.png"
                },
                {
                    "country_id": 53,
                    "name_zh": "巴西",
                    "logo": "https://cdn.sportnanoapi.com/football/country/eb7c280265f0a3af4776e6de74c3d195.png"
                },
                {
                    "country_id": 54,
                    "name_zh": "美国",
                    "logo": "https://cdn.sportnanoapi.com/football/country/c0209e5502baf617931c34360dda75eb.png"
                },
                {
                    "country_id": 55,
                    "name_zh": "智利",
                    "logo": "https://cdn.sportnanoapi.com/football/country/b44bac835334a1317c6811fc84a4accb.png"
                },
                {
                    "country_id": 56,
                    "name_zh": "墨西哥",
                    "logo": "https://cdn.sportnanoapi.com/football/country/30ae25775a43ff0a134da747fc144f56.png"
                },
                {
                    "country_id": 152,
                    "name_zh": "安提瓜和巴布达",
                    "logo": "https://cdn.sportnanoapi.com/football/country/cd7d41da74ff5f95c1f4722f8d3fc122.png"
                },
                {
                    "country_id": 157,
                    "name_zh": "阿鲁巴",
                    "logo": "https://cdn.sportnanoapi.com/football/country/e32f50f2283cf448d1e4919c60b89a8f.png"
                },
                {
                    "country_id": 238,
                    "name_zh": "特克斯和凯科斯群岛",
                    "logo": "https://cdn.sportnanoapi.com/football/country/68c15c8a110975b15a1c3dc1bf493a1f.png"
                },
                {
                    "country_id": 239,
                    "name_zh": "安圭拉",
                    "logo": "https://cdn.sportnanoapi.com/football/country/27feedf9a043d7f9d18d70188649180d.png"
                },
                {
                    "country_id": 240,
                    "name_zh": "巴哈马",
                    "logo": "https://cdn.sportnanoapi.com/football/country/deb0f7183be4c063f9d37ce73f158064.png"
                }
            ]
        },
        {
            "category_id": 4,
            "category_name_zh": "亚洲",
            "country": [
                {
                    "country_id": 69,
                    "name_zh": "中国",
                    "logo": "https://cdn.sportnanoapi.com/football/country/10e39b80cf9e9e75d73249ecfdb5dc8b.png"
                },
                {
                    "country_id": 70,
                    "name_zh": "日本",
                    "logo": "https://cdn.sportnanoapi.com/football/country/540a705806803adfb774f0662ed7e2e2.png"
                },
                {
                    "country_id": 71,
                    "name_zh": "韩国",
                    "logo": "https://cdn.sportnanoapi.com/football/country/64260cf3c4cc111860fbc0507c5b68f0.png"
                },                {
                    "country_id": 210,
                    "name_zh": "瓦努阿图",
                    "logo": "https://cdn.sportnanoapi.com/football/country/ad87e29ac7cb4ad518d10eb842d69daa.png"
                },
                {
                    "country_id": 212,
                    "name_zh": "巴布亚新几内亚",
                    "logo": "https://cdn.sportnanoapi.com/football/country/07ab895c2093fbdcee30cc7eb7169778.png"
                },
                {
                    "country_id": 223,
                    "name_zh": "库克",
                    "logo": "https://cdn.sportnanoapi.com/football/country/e8ff02e7df08e41e0d4d27481a5ba7a4.png"
                },
                {
                    "country_id": 224,
                    "name_zh": "美属萨摩亚",
                    "logo": "https://cdn.sportnanoapi.com/football/country/b767f71551bb1f465965f52e6f72e503.png"
                },
                {
                    "country_id": 229,
                    "name_zh": "萨摩亚",
                    "logo": "https://cdn.sportnanoapi.com/football/country/7c0deb2284d6f6c3fa0cf6a6817d2605.png"
                },
                {
                    "country_id": 233,
                    "name_zh": "汤加",
                    "logo": "https://cdn.sportnanoapi.com/football/country/91dc9b42b8872fd71d58ad6f04893e76.png"
                }
            ]
        },
        {
            "category_id": 6,
            "category_name_zh": "非洲",
            "country": [
                {
                    "country_id": 92,
                    "name_zh": "南非",
                    "logo": "https://cdn.sportnanoapi.com/football/country/6e560b5e81ca2d02c5c2fed1e91dc855.png"
                },
                {
                    "country_id": 93,
                    "name_zh": "尼日利亚",
                    "logo": "https://cdn.sportnanoapi.com/football/country/cb1a88d9f9f42926c3dbb8ff2fa465f6.png"
                },
                {
                    "country_id": 94,
                    "name_zh": "摩洛哥",
                    "logo": "https://cdn.sportnanoapi.com/football/country/b5f2c199911a9db263be9ba1d0a776a7.png"
                },
                {
                    "country_id": 95,
                    "name_zh": "突尼斯",
                    "logo": "https://cdn.sportnanoapi.com/football/country/dc04c085ac94da7cf83efd7ecbbb131b.png"
                },
                {
                    "country_id": 96,
                    "name_zh": "阿尔及利亚",
                    "logo": "https://cdn.sportnanoapi.com/football/country/757e67d49de41ba76b3555a10b9924ef.png"
                },
                {
                    "country_id": 97,
                    "name_zh": "埃及",
                    "logo": "https://cdn.sportnanoapi.com/football/country/6ac7cd4ff3c0fcbfd2b494706284a02f.png"
                },
                {
                    "country_id": 235,
                    "name_zh": "索马里",
                    "logo": "https://cdn.sportnanoapi.com/football/country/5b5a7d76e73b4c3557f98d8a3ba3ab3b.png"
                }
            ]
        },
        {
            "category_id": 7,
            "category_name_zh": "沙滩",
            "country": []
        }
    ]
    }

4 获取国家赛事（{{url}}/api/footBall/competitionByCid）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|
| country_id |--------  |----------|国家id|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": [
            {
                "competition_id": 82,
                "short_name_zh": "英超",
                "logo": "https://cdn.sportnanoapi.com/football/competition/f2dbd92de6199ae5dc117da8e8b9a892.png"
            },
            {
                "competition_id": 83,
                "short_name_zh": "英冠",
                "logo": "https://cdn.sportnanoapi.com/football/competition/349caefc8ea220e4e840776502a67d90.png"
            },
            {
                "competition_id": 84,
                "short_name_zh": "英甲",
                "logo": "https://cdn.sportnanoapi.com/football/competition/89d1cc40d46c553cb311b8220bfa3d5d.png"
            },
            {
                "competition_id": 85,
                "short_name_zh": "英乙",
                "logo": "https://cdn.sportnanoapi.com/football/competition/67a530b2c82340aa15d70578e506deb2.png"
            },
            {
                "competition_id": 86,
                "short_name_zh": "英议联",
                "logo": "https://cdn.sportnanoapi.com/football/competition/2127bc70f795b4c63e961bd222d34a68.png"
            },
            {
                "competition_id": 87,
                "short_name_zh": "英议南",
                "logo": "https://cdn.sportnanoapi.com/football/competition/7e3e7d2c62732af4e66748d2b38cfb41.png"
            },
            {
                "competition_id": 88,
                "short_name_zh": "英议北",
                "logo": "https://cdn.sportnanoapi.com/football/competition/30e96c51dde16caf81ee7a618fa263b2.png"
            },
            {
                "competition_id": 89,
                "short_name_zh": "英南超",
                "logo": "https://cdn.sportnanoapi.com/football/competition/4ba807160c5db596c605e059a8bca5b2.png"
            },
            {
                "competition_id": 90,
                "short_name_zh": "英北超",
                "logo": "https://cdn.sportnanoapi.com/football/competition/a35b25ad8363009ac2b8af3dc18e96a8.png"
            },
            {
                "competition_id": 91,
                "short_name_zh": "英依超",
                "logo": "https://cdn.sportnanoapi.com/football/competition/0692f7bb514ccb0bd0992246847c787d.png"
            },
            {
                "competition_id": 92,
                "short_name_zh": "英女超",
                "logo": "https://cdn.sportnanoapi.com/football/competition/ec179924df6700eaed539cbff44936ab.png"
            },
            {
                "competition_id": 93,
                "short_name_zh": "英女南",
                "logo": "https://cdn.sportnanoapi.com/football/competition/79f654761c4326cd0d1ba45f20ad4d80.png"
            },
            {
                "competition_id": 94,
                "short_name_zh": "英女北",
                "logo": "https://cdn.sportnanoapi.com/football/competition/e8308e55e4dfa61a7c52eade0e9c83c0.png"
            },
            {
                "competition_id": 95,
                "short_name_zh": "英女冠",
                "logo": "https://cdn.sportnanoapi.com/football/competition/3dd892a355348a60ad19464c52232207.png"
            },
            {
                "competition_id": 96,
                "short_name_zh": "英U21",
                "logo": "https://cdn.sportnanoapi.com/football/competition/c616f80b214bcf23743a7d604184e010.png"
            },
            {
                "competition_id": 97,
                "short_name_zh": "英乙U21",
                "logo": "https://cdn.sportnanoapi.com/football/competition/9b12aff7744422e0e85d7efd1182ba9c.png"
            },
            {
                "competition_id": 98,
                "short_name_zh": "英足总杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/4e0f9af9ecbdd7de756b878c30543b9d.png"
            },
            {
                "competition_id": 99,
                "short_name_zh": "英联杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/c8031a66205fd6de7caaf5fd5032cbab.png"
            },
            {
                "competition_id": 100,
                "short_name_zh": "英锦赛",
                "logo": "https://cdn.sportnanoapi.com/football/competition/5eb17b502f66733b3561a2ae344540c6.png"
            },
            {
                "competition_id": 101,
                "short_name_zh": "英挑杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/3fc20ca64df62c3f3ac177abd84328dc.png"
            },
            {
                "competition_id": 102,
                "short_name_zh": "英青杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/6ac4f6d1b0155666138fb80313bb3551.png"
            },
            {
                "competition_id": 103,
                "short_name_zh": "英社盾",
                "logo": "https://cdn.sportnanoapi.com/football/competition/effc8d37f6bf3679381766be912486ac.png"
            },
            {
                "competition_id": 104,
                "short_name_zh": "英斯盾",
                "logo": "https://cdn.sportnanoapi.com/football/competition/f1366a0bd07ad16f43f030f92f4e384c.png"
            },
            {
                "competition_id": 105,
                "short_name_zh": "英女足总",
                "logo": "https://cdn.sportnanoapi.com/football/competition/bce9d0b4824cf4845904a6b9ca3064a7.png"
            },
            {
                "competition_id": 106,
                "short_name_zh": "英女联杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/00a9b6752ec2edbc557cfbe831f76748.png"
            },
            {
                "competition_id": 107,
                "short_name_zh": "英女杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/7e7e69ea3384874304911625ac34321c.jpg"
            },
            {
                "competition_id": 1110,
                "short_name_zh": "英U23",
                "logo": "https://cdn.sportnanoapi.com/football/competition/f26f07e04057682051b61580da8b82eb.png"
            },
            {
                "competition_id": 1126,
                "short_name_zh": "英乙U23",
                "logo": "https://cdn.sportnanoapi.com/football/competition/859a1129dbb8e60d3a6711d1aa54e457.png"
            },
            {
                "competition_id": 1148,
                "short_name_zh": "英U23杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/e0b3816ec3328511c798e07a58f57387.png"
            },
            {
                "competition_id": 1255,
                "short_name_zh": "慈善盾",
                "logo": "https://cdn.sportnanoapi.com/football/competition/28fd1705c6b01795a383c483677061c4.png"
            },
            {
                "competition_id": 1273,
                "short_name_zh": "英后南",
                "logo": "https://cdn.sportnanoapi.com/football/competition/1fb6cd3325cd93da22be8e4a148a377a.png"
            },
            {
                "competition_id": 1291,
                "short_name_zh": "英后北",
                "logo": "https://cdn.sportnanoapi.com/football/competition/388a0d5cb12a2a33a3b7be735f0e01e9.png"
            },
            {
                "competition_id": 1326,
                "short_name_zh": "英胜利盾",
                "logo": "https://cdn.sportnanoapi.com/football/competition/d9d0b24893a80863e08a80d5fd5a6ff7.png"
            },
            {
                "competition_id": 1440,
                "short_name_zh": "TOTE杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/a8d0a13cf02dbeff5a77904b45377355.png"
            },
            {
                "competition_id": 1471,
                "short_name_zh": "TOTE联",
                "logo": "https://cdn.sportnanoapi.com/football/competition/464224945ebc72ff641083a1f12cbebd.png"
            },
            {
                "competition_id": 1498,
                "short_name_zh": "TOTE甲东",
                "logo": "https://cdn.sportnanoapi.com/football/competition/ab281ce9c4c92b5c898fde2399dad8f8.png"
            },
            {
                "competition_id": 1499,
                "short_name_zh": "TOTE甲西",
                "logo": "https://cdn.sportnanoapi.com/football/competition/49fdf705d9d5ec79e1ef7f50552c7ccd.png"
            },
            {
                "competition_id": 1518,
                "short_name_zh": "TOTE甲中",
                "logo": "https://cdn.sportnanoapi.com/football/competition/8ad91fe2fcbee907f9b6321e201305e7.png"
            },
            {
                "competition_id": 1537,
                "short_name_zh": "英后附",
                "logo": "https://cdn.sportnanoapi.com/football/competition/ae491abc9dccc7111868a27c7e01a5cf.png"
            },
            {
                "competition_id": 1586,
                "short_name_zh": "英南甲",
                "logo": "https://cdn.sportnanoapi.com/football/competition/91291eb0f175fd4f57438eb0b7fba0d9.png"
            },
            {
                "competition_id": 1692,
                "short_name_zh": "英后杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/ca5c286df0472e178029f5e3c0fa917b.png"
            },
            {
                "competition_id": 1715,
                "short_name_zh": "英依联甲",
                "logo": "https://cdn.sportnanoapi.com/football/competition/8bfc24178a1da80f42ecc5fcc554098f.png"
            },
            {
                "competition_id": 1763,
                "short_name_zh": "英后备",
                "logo": "https://cdn.sportnanoapi.com/football/competition/230f4304258ecb7d1898b26f78a77614.png"
            },
            {
                "competition_id": 1779,
                "short_name_zh": "英北挑杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/e8c69ef923ed1260caef2481c91cf878.png"
            },
            {
                "competition_id": 1792,
                "short_name_zh": "英南杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/606dd2bb69c5f279437336f09a1f49a0.png"
            },
            {
                "competition_id": 1810,
                "short_name_zh": "英南联杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/667c975384374dc0eb2f7a70817c7f8e.png"
            },
            {
                "competition_id": 1824,
                "short_name_zh": "英北甲",
                "logo": "https://cdn.sportnanoapi.com/football/competition/d2b7bf0d9a2ebd7423a3053f017568dc.png"
            },
            {
                "competition_id": 1844,
                "short_name_zh": "英郡杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/eed0835e6ffd017e5248368e2aa77b9c.png"
            },
            {
                "competition_id": 1910,
                "short_name_zh": "EFL杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/6520236b0df83bd30d9bc6095ca372d4.png"
            },
            {
                "competition_id": 1911,
                "short_name_zh": "英南甲东",
                "logo": "https://cdn.sportnanoapi.com/football/competition/d5f160cf7c7989f41d98f4628a5605c7.png"
            },
            {
                "competition_id": 2099,
                "short_name_zh": "英依杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/1aac3c0886ca16d9621d4fbdeac809f9.png"
            },
            {
                "competition_id": 2161,
                "short_name_zh": "英U18",
                "logo": "https://cdn.sportnanoapi.com/football/competition/0f0825a117eaaf04744624c74b84b2ed.png"
            },
            {
                "competition_id": 2182,
                "short_name_zh": "英南甲西",
                "logo": "https://cdn.sportnanoapi.com/football/competition/5fd24f1f66c9b45032b82778367dc91b.png"
            },
            {
                "competition_id": 2183,
                "short_name_zh": "英郡联",
                "logo": "https://cdn.sportnanoapi.com/football/competition/d5c9038c671f5eb79963e3512ee3905e.png"
            },
            {
                "competition_id": 2737,
                "short_name_zh": "英U21杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/f1e6906909f5cdcb353a961e5c9064d7.png"
            },
            {
                "competition_id": 2914,
                "short_name_zh": "英南超中",
                "logo": "https://cdn.sportnanoapi.com/football/competition/f6ba2d1671ef84a7d1a2cc11291c7017.png"
            },
            {
                "competition_id": 2930,
                "short_name_zh": "曼市杯",
                "logo": "https://cdn.sportnanoapi.com/football/competition/bdd491f627a0896fb75290cbfb8c6b8f.png"
            }
        ]
    }

 5 赛事详情（{{url}}/api/footBall/competitionInfo）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|
| competition_id |--------  |----------|赛事id|
| type |--------  |----------|0基本信息  1积分榜 2比赛 3最佳球员 4最佳球队|
| stage_id |--------  |----------|阶段id（联赛）|
| round_id |--------  |----------|轮次|

 6 球队详情（{{url}}/api/footBall/teamInfo）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|
| team_id |--------  |----------|球队id：10183|
| type |--------  |----------|1:球队基本资料 2积分榜 3赛程 4数据 5阵容|
| season_id |--------  |----------|赛季id|

7国家队排名（{{url}}/api/footBall/FIFAMaleRank）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|
| region_id |--------  |----------|区域id，1-欧洲足联、2-南美洲足联、3-中北美洲及加勒比海足协、4-非洲足联、5-亚洲足联、6-大洋洲足联|
| is_male |--------  |----------|是否男足 1是 2否|

8 球员详情（{{url}}/api/footBall/getPlayerInfo）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|
| player_id |--------  |----------|球员id|
| season_id |--------  |----------|赛季id|
| type |--------  |----------|1基本资料 2数据|

9 球队转入转出球员（{{url}}/api/footBall/teamChangeClubHistory）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|
| type |--------  |----------|1:转入 2:转出|
| team_id |--------  |----------|球队id|
| page |--------  |----------| |
| size |--------  |----------| |

10 热搜赛事（{{url}}/api/footBall/hotSearchCompetition）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|

11 搜索（{{url}}/api/footBall/contentByKeyWord）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|
|key_word |--------  |----------|--------|

12 根据国家获取赛事（{{url}}/api/footBall/getCompetitionByCountry）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|
|category_id |--------  |----------|分类id|
|country_id |--------  |----------|国家id|

13 根据大洲获取赛事（{{url}}/api/footBall/getContinentCompetition）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|-------- |--------  |----------|--------|
|category_id |--------  |----------|洲id|


 {
    "code": 0,
    "msg": "ok",
    "data": [
        {
            "competition_id": 1,
            "short_name_zh": "世界杯",
            "logo": "https://cdn.sportnanoapi.com/football/competition/3901a01c4d76ef57fa641b37bf09d297.png"
        },
        ]
    }


# 用户
1 用户登录（{{url}}/api/user/doLogin）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|--------  |--------  |----------|--------|
| type   |  N   |  N	|1手机号短信登录 2手机号密码登录 |
| mobile |  N   |  N	|手机号   |
| code |  N   |  N	|短信验证码   |
| password |  N   |  N	|密码  |
| cid |  N   |  N	|手机凭证  |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "id": 1,
        "nickname": 1,
        "photo": 1,
        "point": 1,
        "level": 1,
        "is_offical": 1,
        "mobile": 1,
        "notice_setting": 1,
        "wx_name": 1,
    }
    }

2 用户关注（{{url}}/api/user/userFollow）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|--------  |--------  |----------|--------|
| follow_id   |  N   |  N	|关注用户id |
| action_type |  N   |  N	|add/del   |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

3 用户退出登录（{{url}}/api/user/doLogout）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|--------  |--------  |----------|--------|
| fd   |  N   |  N	|socket连接id |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

4 发送短信（{{url}}/api/user/userSendSmg）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|--------  |--------  |----------|--------|
| type   |  N   |  N	|1 未登录时（登录 注册 忘记密码） 2 登录时（改绑手机号） |
| mobile   |  N   |  N	|手机号 |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

5 注册（{{url}}/api/user/logon）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|--------  |--------  |----------|--------|
| nickname   |  N   |  N	|昵称|
| mobile   |  N   |  N	|手机号 |
| password   |  N   |  N	|密码 |
| mobile_code   |  N   |  N	|手机验证码 |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "id": 1,
        "nickname": 1,
        "photo": 1,
        "point": 1,
        "level": 1,
        "is_offical": 1,
        "mobile": 1,
        "notice_setting": 1,
        "wx_name": 1,
    }
    }

6 忘记密码（{{url}}/api/user/forgetPass）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|--------  |--------  |----------|--------|
| mobile   |  N   |  N	|手机号 |
| password   |  N   |  N	|密码 |
| phone_code   |  N   |  N	|手机验证码 |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

7 微信登录（{{url}}/api/user/wxLogin）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|--------  |--------  |----------|--------|
| mobile   |  N   |  N	|手机号 |
| password   |  N   |  N	|密码 |
| phone_code   |  N   |  N	|手机验证码 |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "id": 1,
        "nickname": 1,
        "photo": 1,
        "point": 1,
        "level": 1,
        "is_offical": 1,
        "mobile": 1,
        "notice_setting": 1,
        "wx_name": 1,
    }
    }

8 检查验证码（{{url}}/api/user/checkPhoneCode）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|--------  |--------  |----------|--------|
| code   |  N   |  N	|验证码 |


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "id": 1,
        "nickname": 1,
        "photo": 1,
        "point": 1,
        "level": 1,
        "is_offical": 1,
        "mobile": 1,
        "notice_setting": 1,
        "wx_name": 1,
    }
    }

9 绑定微信（{{url}}/api/user/thirdLogin）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|--------  |--------  |----------|--------|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "wx_photo": '',
        "wx_name": '',
        "third_wx_unionid": '',
        "photo": '
     }
    }

10 解绑微信（{{url}}/api/user/unBindWx）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|--------  |--------  |----------|--------|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": true
    }

11 上传（{{url}}/api/user/ossUpload）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签 |参数说明 |
|--------  |--------  |----------|--------|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "imgUrl": '',
       
    }
    }



# 个人中心
1 用户设置（{{url}}/api/user/userSetting）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
| type    |    Y    |  N	|类型 1比赛设置 2推送设置 3隐私设置   |
| notice     |    Y    |  N	|比赛设置 {"only_notice_my_interest":1,"start":1,"goal":1,"over":1,"read_card":1,"yellow_card":1,"show_time_axis":1}
    |
| push     |    Y    |  N	|推送设置 {"start":1,"goal":1,"over":1,"open_push":1,"information":1}   |
| private     |    Y    |  N	|隐私设置 see_my_post((1所有 2我关注的 3我的粉丝 4仅自己)) see_my_post_comment(1所有 2我关注的 3我的粉丝 4仅自己) see_my_information_comment(1所有 2我关注的 3我的粉丝 4仅自己)    |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "start": 1,
        "goal": 1,
        "over": 1,
        "only_my_interest": 1
    }
    }

2 个人中心首页（{{url}}/api/user/UserCenter）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "user_info": {
            "id": 33,
            "nickname": "OpAOEP",
            "photo": "https://www.gravatar.com/avatar/bfffbe5993454b1c23b6b7cc09d9d580?s=120&d=identicon",
            "level": 1,
            "is_offical": 0
            },
        "fans_count": 0,
        "follow_count": 0,
        "fabolus_count": 4
        }
    }

3 修改密码（{{url}}/api/user/changePassword）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|new_pass  |    Y    |----------|  新密码 |
|phone_code  |    Y    |----------|  验证码 |
|mobile  |    Y    |----------|  手机号 |



返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

4 修改个人信息（{{url}}/api/user/editUser）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|nickname  |    Y    |          |  昵称   |
|photo     |    Y    |          |  头像   |
|old_password     |    Y    |          |  旧密码   |
|new_password     |    Y    |          |  新密码   |
|mobile     |    Y    |          |  手机号   |
|code     |    Y    |          |  验证码   |
|type     |    Y    |          |  1:昵称 2头像 3密码 4手机号  |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

5 收藏夹（{{url}}/api/user/userBookMark）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|key_word  |    Y    |          |  关键字   |
|type     |    Y    |          |  1:帖子 2资讯  |
|page     |    Y    |          | |
|size     |    Y    |          |    |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

6 修改个人信息（{{url}}/api/user/editUser）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|nickname  |    Y    |          |   |
|photo  |    Y    |          |   |
|old_password  |    Y    |          |   |
|new_password  |    Y    |          |   |
|mobile  |    Y    |          |   |
|type     |    Y    |          |  1 昵称 2头像 3密码 4绑定手机号  |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

7 草稿箱（{{url}}/api/user/drafts）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|page  |    Y    |          |   |
|size  |    Y    |          |   |


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "data": [
            {
                "id": 19,
                "user_id": 2,
                "title": "帖子标题2",
                "status": 4,
                "is_top": 0,
                "content": "帖子内容沙发上看纽芬兰省康纳利咖啡能少了帖子内容沙发上看纽芬兰省康纳利咖啡能少了",
                "remark": "",
                "hit": 2,
                "fabolus_number": 100,
                "created_at": "2020-07-22 18:10:21",
                "updated_at": "2020-07-22 18:10:21",
                "respon_number": 18,
                "img": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http%3A%2F%2Ft7.baidu.com%2Fit%2Fu%3D3616242789%2C1098670747%26fm%3D79%26app%3D86%26f%3DJPEG%3Fw%3D900%26h%3D1350",
                "cat_id": 2,
                "is_refine": 0,
                "collect_number": 6,
                "imgs": null,
                "last_respon_time": null
            },
            {
                "id": 5,
                "user_id": 2,
                "title": "帖子标题7777",
                "status": 4,
                "is_top": 1,
                "content": "帖子内容沙发上看纽芬兰省康纳利咖啡能少了帖子内容沙发上看纽芬兰省康纳利咖啡能少了",
                "remark": "",
                "hit": 26,
                "fabolus_number": 101,
                "created_at": "2020-07-22 15:12:53",
                "updated_at": "2020-07-22 15:12:53",
                "respon_number": 16,
                "img": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http%3A%2F%2Ft7.baidu.com%2Fit%2Fu%3D3616242789%2C1098670747%26fm%3D79%26app%3D86%26f%3DJPEG%3Fw%3D900%26h%3D1350",
                "cat_id": 2,
                "is_refine": 1,
                "collect_number": 6,
                "imgs": "[\"http:\/\/live-broadcast-system.oss-cn-hongkong.aliyuncs.com\/37e1e9e01586030a.jpg\",\"http:\/\/live-broadcast-system.oss-cn-hongkong.aliyuncs.com\/37e1e9e01586030a.jpg\"]",
                "last_respon_time": null
            }
        ],
        "count": 2
    }
    }

8 消息中心（{{url}}/api/user/messageCenter）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|page  |    Y    |          |   |
|size  |    Y    |          |   |
|type     |    Y    |          |0:首页 显示各种消息的未读数量  1 系统消息（默认） 2赞 3评论回复 4关注消息  |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "data": [
            {
                "created_at": "2020-09-09 22:24:17",
                "post_info": {
                    "id": 1,
                    "title": "999999",
                    "created_at": "2020-06-16 13:11:19"
                },
                "content": "您发布的帖子【合法呃呃呃】包含敏感词，已打回草稿袭，请检查",
                "status": 0
            },
            {
                "created_at": "2020-09-09 22:26:36",
                "post_info": [],
                "content": "您发布的帖子【来咯哦哦】包含敏感词，已打回草稿袭，请检查",
                "status": 0
            }
        ],
        "count": 2
    }
    }

9 删除（{{url}}/api/user/delItem）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|page  |    Y    |          |   |
|size  |    Y    |          |   |
|type     |    Y    |          |  1 帖子 2帖子评论 3资讯评论  |
|item_id     |    Y    |          |   |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

10 读消息（{{url}}/api/user/readMessage）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|message_id  |    Y    |          | 消息id  |
|type     |    Y    |          |  1 单独某条消息 2一键已读  |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

11 关注及粉丝列表（{{url}}/api/user/myFollowings）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|uid  |    Y    |          | 用户id  |
|type     |    Y    |          |  1 关注列表 2粉丝列表  |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": 
        {
        "data": [
            {
                "is_follow": true,
                "is_me": false,
                "id": 2,
                "nickname": "etVII8",
                "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350",
                "level": null,
                "is_offical": null
            },
            {
                "is_follow": true,
                "is_me": false,
                "id": 3,
                "nickname": "昵称",
                "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon",
                "level": null,
                "is_offical": null
            },
            {
                "is_follow": true,
                "is_me": false,
                "id": 4,
                "nickname": "cokMark07",
                "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/b57075a366d9c6b7.jpg",
                "level": null,
                "is_offical": null
            },
            {
                "is_follow": true,
                "is_me": false,
                "id": 33,
                "nickname": "OpAOEP",
                "photo": "https://www.gravatar.com/avatar/bfffbe5993454b1c23b6b7cc09d9d580?s=120&d=identicon",
                "level": null,
                "is_offical": null
            }
        ],
        "count": 4
    }
    }

12 任务列表（{{url}}/api/user/getAvailableTask）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "user_info": {
            "id": 30,
            "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/0e01c054f0f8efad.jpg",
            "level": 1,
            "is_offical": 0,
            "point": 120
        },
        "task_list": {
            "1": {
                "id": 1,
                "name": "每日签到",
                "status": 1,
                "times_per_day": 1,
                "points_per_time": 100,
                "done_times": 0
            },
            "2": {
                "id": 2,
                "name": "社区发帖",
                "status": 1,
                "times_per_day": 5,
                "points_per_time": 5,
                "done_times": 0
            },
            "3": {
                "id": 3,
                "name": "评论回帖",
                "status": 1,
                "times_per_day": 5,
                "points_per_time": 5,
                "done_times": 0
            },
            "4": {
                "id": 4,
                "name": "分享好友",
                "status": 1,
                "times_per_day": 5,
                "points_per_time": 10,
                "done_times": 0
            }
        },
        "d_value": 380,
        "t_value": 500
    }
    }

13 签到与分享任务（{{url}}/api/user/userDoTask）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|task_id  |-------- |----------|任务id|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

14 用户详情页（{{url}}/api/community/userFirstPage）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|type  |-------- |----------|1发帖 2回帖 3资讯评论|
|user_id  |Y |----------|--------|
|page  |-------- |----------|--------|
|size  |-------- |----------|--------|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "is_me": true,
        "is_follow": false,
        "list": {
            "data": [
                {
                    "id": 116,
                    "user_id": 30,
                    "title": "这是测试帖子",
                    "content": "苍井空",
                    "img": null,
                    "imgs": [
                        "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/753567c7fd0151ad.jpg"
                    ],
                    "created_at": "2020-10-07 18:56:41",
                    "hit": 1,
                    "fabolus_number": 2,
                    "respon_number": 0,
                    "collect_number": 1,
                    "user_info": {
                        "id": 30,
                        "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/0e01c054f0f8efad.jpg",
                        "nickname": "mark",
                        "level": 1,
                        "is_offical": 0
                    },
                    "is_follow": false,
                    "is_collect": false,
                    "lasted_resp": "2020-10-07 18:56:41",
                    "is_fabolus": true,
                    "is_me": true,
                    "cat_name": "足球天地",
                    "cat_id": 3,
                    "is_refine": 0
                },
                {
                    "id": 114,
                    "user_id": 30,
                    "title": "啊咯几个普通了",
                    "content": "额发几个骨头我",
                    "img": null,
                    "imgs": [
                        "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/3f296049cee976de.jpg"
                    ],
                    "created_at": "2020-10-07 12:05:21",
                    "hit": 0,
                    "fabolus_number": 1,
                    "respon_number": 0,
                    "collect_number": 1,
                    "user_info": {
                        "id": 30,
                        "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/0e01c054f0f8efad.jpg",
                        "nickname": "mark",
                        "level": 1,
                        "is_offical": 0
                    },
                    "is_follow": false,
                    "is_collect": false,
                    "lasted_resp": "2020-10-07 12:05:21",
                    "is_fabolus": true,
                    "is_me": true,
                    "cat_name": "足球天地",
                    "cat_id": 3,
                    "is_refine": 0
                }
            ],
            "count": 2
        }
    }
    }

15 用户基本信息（{{url}}/api/community/userInfo）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|user_id  |-------- |----------|--------|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "id": 30,
        "nickname": "mark",
        "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/0e01c054f0f8efad.jpg",
        "level": 1,
        "point": 425,
        "is_offical": 0,
        "fans_count": 0,
        "follow_count": 4,
        "is_me": true,
        "is_follow": false,
        "item_total": {
            "post_total": 2,
            "comment_total": 39,
            "information_comment_total": 1
        }
    }
    }

15 违规记录（{{url}}/api/user/foulCenter）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|page  |-------- |----------|--------|
|size |-------- |----------|--------|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "list": [
            {
                "item_type": 1,  //1帖子 2帖子评论 3资讯 4资讯评论 5直播间发言
                "item_id": 32, //
                "post_title": "标题123456",
                "created_at": "2020-10-09 16:49:59",
                "res_item": 1, //item处理结果 1删除
                "res_user": 1, //user处理结果 1禁言 2封禁
                "last_time": "2020-10-31 00:00:00"  //解封时间
            }
        ],
        "count": 1
    }
    }

16 积分明细（{{url}}/api/user/getPointList）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|page  |-------- |----------|--------|
|size |-------- |----------|--------|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        {
        "list": [
            {
                "id": 2,
                "task_name": "每日签到",
                "type": 1,
                "point": 100,
                "created_at": "2020-09-25"
            },
            {
                "id": 1,
                "task_name": "每日签到",
                "type": 1,
                "point": 100,
                "created_at": "2020-09-24"
            }
        ],
        "total": 2
    }
    }

17 违规详情（{{url}}/api/user/foulItemInfo）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|operate_id  |-------- |----------|违规记录编号|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "item_id":1 
        "item_type": 1,
        "content": "这条评论违规了"
    }
    }

18 常见问题（{{url}}/api/community/normalProblemList）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|operate_id  |-------- |----------|违规记录编号|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": [
        {
            "id": 1,
            "title": "如何修改登录手机号或密码？",
            "content": "您好，很抱歉给您造成困扰！\n\n修改登录手机号码或密码的具体方法为：在APP中点击“我的”→“设置”→“个人资料”→“手机号/修改密码”",
            "created_at": "2020-10-18 20:33:03",
            "updated_at": "2020-10-18 20:33:03"
        },
        {
            "id": 2,
            "title": "如何举报？怎么正确使用举报功能？",
            "content": "如在社区内发现违反 夜猫社区规则 的内容或账号：\n\n举报帖子：找到需要举报的帖子页面里的 “举报” 按钮，发起举报。\n\n举报用户：找到需要举报的用户右上角的 “...” 按钮，发起举报。\n\n\n\n举报后的内容将由夜猫社区管理团队依据夜猫社区规则对举报的内容进行处理，我们将尽快完成对举报内容的处理",
            "created_at": "2020-10-18 20:33:25",
            "updated_at": "2020-10-18 20:33:25"
        },
        {
            "id": 3,
            "title": "遇到bug、数据错误、闪退、卡顿等",
            "content": "您好，很抱歉影响您的正常使用！您可以点击下方 “点击提交反馈” 按钮进行反馈，并请详细描述您遇到的问题，我们会及时处理。",
            "created_at": "2020-10-18 20:34:07",
            "updated_at": "2020-10-18 20:34:07"
        },
        {
            "id": 4,
            "title": "我的账号被禁言/封禁了，怎么办？",
            "content": "您好，若您存在违反夜猫体育《社区规则》的行为，我们将会给予您相应的禁言/账号封禁的处罚。\n\n\n\n若您被禁言了，请在 我的 - 帮助与反馈 - 违规记录 里查看您被禁言的时间，到期系统会自动解封禁言状态。\n\n\n\n若您的账号被封禁了，很抱歉的通知您，夜猫体育对于一切严重违反管理规定的行为绝不姑息，账号一旦封禁，不予解封，请您严格遵守相关规定，谢谢合作！",
            "created_at": "2020-10-18 20:34:24",
            "updated_at": "2020-10-18 20:34:24"
        }
    ]
    }

19 用户反馈（{{url}}/api/user/userFeedBack）

请求方式： POST
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|content  |-------- |----------| 反馈内容|
|img  |-------- |----------| 图片地址|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

# 赛事
1 进行中比赛列表（{{url}}/api/footBall/matchListPlaying）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
            "user_interest_count": 1,
            "list": [
                {
                "home_team_name": "天津泰达",
                "home_team_logo": "https://cdn.sportnanoapi.com/football/team/fccf303a6d76b8dd04d4a6f65897065c.png",
                "away_team_name": "河南建业",
                "away_team_logo": "https://cdn.sportnanoapi.com/football/team/c84767fc76b33511a0ad4120e8ba672c.png",
                "group_num": 0,
                "round_num": 0,
                "competition_type": 1,
                "competition_name": "中超",
                "competition_color": "",
                "match_time": "15:30",
                "format_match_time": "2020-11-10 15:30",
                "user_num": 48,
                "match_id": 3475091,
                "is_start": true,
                "status_id": 3,
                "is_interest": false,
                "neutral": 1,
                "competition_id": 542,
                "note": "9-10名排位赛",
                "home_scores": "[0,0,0,0,2,0,0]",
                "away_scores": "[0,0,0,1,4,0,0]",
                "steamLink": "http://www.miguvideo.com/mgs/website/prd/sportLive.html?mgdbId=120000121478",
                "line_up": false,
                "mlive": true,
                "home_win": 0,
                "matching_time": 0,
                "matching_info": {
                    "signal_count": {
                        "goal": [],
                        "corner": [
                            {
                                "time": 5,
                                "type": 2,
                                "data": "5' - 5分钟，河南建业获得本场第1个角球",
                                "position": 2,
                                "main": 1
                            },
                            {
                                "time": 5,
                                "type": 2,
                                "data": "5' - 第2个角球 - (河南建业)",
                                "position": 2,
                                "main": 1
                            },
                            {
                                "time": 14,
                                "type": 2,
                                "data": "14' - 第3个角球 - (河南建业)",
                                "position": 2,
                                "main": 1
                            },
                            {
                                "time": 14,
                                "type": 2,
                                "data": "14' - 河南建业 首先达到3个角球",
                                "position": 2,
                                "main": 0
                            },
                            {
                                "time": 15,
                                "type": 2,
                                "data": "15' - 第4个角球 - (天津泰达)",
                                "position": 1,
                                "main": 1
                            },
                            {
                                "time": 33,
                                "type": 2,
                                "data": "33' - 第5个角球 - (天津泰达)",
                                "position": 1,
                                "main": 1
                            },
                            {
                                "time": 40,
                                "type": 2,
                                "data": "40' - 第6个角球 - (河南建业)",
                                "position": 2,
                                "main": 1
                            }
                        ],
                        "yellow_card": [
                            {
                                "time": 26,
                                "type": 3,
                                "data": "26' - 第1张黄牌，裁判出示了本场比赛的第一张黄牌，给了(河南建业)",
                                "position": 2,
                                "main": 1
                            }
                        ],
                        "red_card": []
                    },
                    "match_trend": {
                        "count": 2,
                        "per": 45,
                        "data": [
                            [
                                60,
                                56,
                                -60,
                                -68,
                                -86,
                                32,
                                -100,
                                0,
                                0,
                                -100,
                                34,
                                -60,
                                -78,
                                -70,
                                70,
                                0,
                                -100,
                                -20,
                                -28,
                                -44,
                                -12,
                                0,
                                0,
                                0,
                                0,
                                100,
                                32,
                                66,
                                100,
                                -100,
                                0,
                                100,
                                32,
                                38,
                                56,
                                46,
                                -8,
                                -60,
                                -48,
                                32,
                                -34,
                                -48,
                                32,
                                26,
                                16,
                                -60
                            ],
                            [
                                0,
                                0,
                                0,
                                0,
                                0,
                                0
                            ]
                        ]
                    },
                    "match_id": 3475091,
                    "time": 0,
                    "status": 3,
                    "match_stats": [
                        {
                            "type": 25,
                            "home": 47,
                            "away": 53
                        },
                        {
                            "type": 24,
                            "home": 10,
                            "away": 10
                        },
                        {
                            "type": 23,
                            "home": 23,
                            "away": 38
                        },
                        {
                            "type": 22,
                            "home": 2,
                            "away": 3
                        },
                        {
                            "type": 21,
                            "home": 1,
                            "away": 1
                        }
                    ],
                    "score": {
                        "home": [
                            0,
                            0,
                            0,
                            0,
                            2,
                            0,
                            0
                        ],
                        "away": [
                            0,
                            0,
                            0,
                            1,
                            4,
                            0,
                            0
                        ]
                    }
                }
            },
            ]
        }
    }


2 进行中比赛列表（{{url}}/api/footBall/matchListPlaying）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|time  |-------- |----------| 2020-11-10|


返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": [
                {
                "home_team_name": "天津泰达",
                "home_team_logo": "https://cdn.sportnanoapi.com/football/team/fccf303a6d76b8dd04d4a6f65897065c.png",
                "away_team_name": "河南建业",
                "away_team_logo": "https://cdn.sportnanoapi.com/football/team/c84767fc76b33511a0ad4120e8ba672c.png",
                "group_num": 0,
                "round_num": 0,
                "competition_type": 1,
                "competition_name": "中超",
                "competition_color": "",
                "match_time": "15:30",
                "format_match_time": "2020-11-10 15:30",
                "user_num": 48,
                "match_id": 3475091,
                "is_start": true,
                "status_id": 3,
                "is_interest": false,
                "neutral": 1,
                "competition_id": 542,
                "note": "9-10名排位赛",
                "home_scores": "[0,0,0,0,2,0,0]",
                "away_scores": "[0,0,0,1,4,0,0]",
                "steamLink": "http://www.miguvideo.com/mgs/website/prd/sportLive.html?mgdbId=120000121478",
                "line_up": false,
                "mlive": true,
                "home_win": 0,
                "matching_time": 0,
                "matching_info": {
                    "signal_count": {
                        "goal": [],
                        "corner": [
                            {
                                "time": 5,
                                "type": 2,
                                "data": "5' - 5分钟，河南建业获得本场第1个角球",
                                "position": 2,
                                "main": 1
                            },
                            {
                                "time": 5,
                                "type": 2,
                                "data": "5' - 第2个角球 - (河南建业)",
                                "position": 2,
                                "main": 1
                            },
                            {
                                "time": 14,
                                "type": 2,
                                "data": "14' - 第3个角球 - (河南建业)",
                                "position": 2,
                                "main": 1
                            },
                            {
                                "time": 14,
                                "type": 2,
                                "data": "14' - 河南建业 首先达到3个角球",
                                "position": 2,
                                "main": 0
                            },
                            {
                                "time": 15,
                                "type": 2,
                                "data": "15' - 第4个角球 - (天津泰达)",
                                "position": 1,
                                "main": 1
                            },
                            {
                                "time": 33,
                                "type": 2,
                                "data": "33' - 第5个角球 - (天津泰达)",
                                "position": 1,
                                "main": 1
                            },
                            {
                                "time": 40,
                                "type": 2,
                                "data": "40' - 第6个角球 - (河南建业)",
                                "position": 2,
                                "main": 1
                            }
                        ],
                        "yellow_card": [
                            {
                                "time": 26,
                                "type": 3,
                                "data": "26' - 第1张黄牌，裁判出示了本场比赛的第一张黄牌，给了(河南建业)",
                                "position": 2,
                                "main": 1
                            }
                        ],
                        "red_card": []
                    },
                    "match_trend": {
                        "count": 2,
                        "per": 45,
                        "data": [
                            [
                                60,
                                56,
                                -60,
                                -68,
                                -86,
                                32,
                                -100,
                                0,
                                0,
                                -100,
                                34,
                                -60,
                                -78,
                                -70,
                                70,
                                0,
                                -100,
                                -20,
                                -28,
                                -44,
                                -12,
                                0,
                                0,
                                0,
                                0,
                                100,
                                32,
                                66,
                                100,
                                -100,
                                0,
                                100,
                                32,
                                38,
                                56,
                                46,
                                -8,
                                -60,
                                -48,
                                32,
                                -34,
                                -48,
                                32,
                                26,
                                16,
                                -60
                            ],
                            [
                                0,
                                0,
                                0,
                                0,
                                0,
                                0
                            ]
                        ]
                    },
                    "match_id": 3475091,
                    "time": 0,
                    "status": 3,
                    "match_stats": [
                        {
                            "type": 25,
                            "home": 47,
                            "away": 53
                        },
                        {
                            "type": 24,
                            "home": 10,
                            "away": 10
                        },
                        {
                            "type": 23,
                            "home": 23,
                            "away": 38
                        },
                        {
                            "type": 22,
                            "home": 2,
                            "away": 3
                        },
                        {
                            "type": 21,
                            "home": 1,
                            "away": 1
                        }
                    ],
                    "score": {
                        "home": [
                            0,
                            0,
                            0,
                            0,
                            2,
                            0,
                            0
                        ],
                        "away": [
                            0,
                            0,
                            0,
                            1,
                            4,
                            0,
                            0
                        ]
                    }
                }
            },
        ]
       
    }


3 赛果列表（{{url}}/api/footBall/matchResult）  同上

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|time  |-------- |----------| 2020-11-10|

4 用户关注比赛列表（{{url}}/api/footBall/userInterestMatchList）  同上

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|


5 直播间公告（{{url}}/api/footBall/matchInfo）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|



    {
    "code": 0,
    "msg": "ok",
    "data": "直播间公告测试"
    }

6 直播间各项数据（{{url}}/api/footBall/getClashHistory）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|match_id  |-------- |----------|--------|



    {
    "code": 0,
    "msg": "ok",
    "data": {
        "intvalRank": [],
        "historyResult": [],
        "recentResult": [],
        "history": [],
        "homeRecent": [
            {
                "home_team_name": "拉瓦纳",
                "home_team_logo": "https://cdn.sportnanoapi.com/football/team/ec69c1726973501913b9ed8fa94319b5.jfif",
                "away_team_name": "利阿达",
                "away_team_logo": "https://cdn.sportnanoapi.com/football/team/f59aa5982112da40fecf15c515cf0105.png",
                "group_num": 0,
                "round_num": 0,
                "competition_type": 3,
                "competition_name": "球会友谊",
                "competition_color": "",
                "match_time": "00:25",
                "format_match_time": "2020-09-17 00:25",
                "user_num": 41,
                "match_id": 3450522,
                "is_start": false,
                "status_id": 8,
                "is_interest": false,
                "neutral": 0,
                "competition_id": 24,
                "note": "",
                "home_scores": "[0,0,0,0,0,0,0]",
                "away_scores": "[1,0,0,0,0,0,0]",
                "steamLink": "",
                "line_up": false,
                "mlive": true,
                "home_win": 2,
                "matching_time": 0,
                "matching_info": null
            },
            {
                "home_team_name": "拉瓦纳",
                "home_team_logo": "https://cdn.sportnanoapi.com/football/team/ec69c1726973501913b9ed8fa94319b5.jfif",
                "away_team_name": "奥维多B队",
                "away_team_logo": "https://cdn.sportnanoapi.com/football/team/cdb87521b32537248030bb66af1df89a.png",
                "group_num": 0,
                "round_num": 0,
                "competition_type": 3,
                "competition_name": "球会友谊",
                "competition_color": "",
                "match_time": "18:00",
                "format_match_time": "2020-09-12 18:00",
                "user_num": 38,
                "match_id": 3448244,
                "is_start": false,
                "status_id": 8,
                "is_interest": false,
                "neutral": 0,
                "competition_id": 24,
                "note": "",
                "home_scores": "[0,0,0,0,2,0,0]",
                "away_scores": "[1,0,0,0,8,0,0]",
                "steamLink": "",
                "line_up": false,
                "mlive": true,
                "home_win": 2,
                "matching_time": 0,
                "matching_info": null
            }
        ],
        "awayRecent": [],
        "homeRecentSchedule": [
            {
                "home_team_name": "拉瓦纳",
                "home_team_logo": "https://cdn.sportnanoapi.com/football/team/ec69c1726973501913b9ed8fa94319b5.jfif",
                "away_team_name": "奥维多B队",
                "away_team_logo": "https://cdn.sportnanoapi.com/football/team/cdb87521b32537248030bb66af1df89a.png",
                "group_num": 0,
                "round_num": 0,
                "competition_type": 3,
                "competition_name": "球会友谊",
                "competition_color": "",
                "match_time": "18:00",
                "format_match_time": "2020-09-12 18:00",
                "user_num": 25,
                "match_id": 3448244,
                "is_start": false,
                "status_id": 8,
                "is_interest": false,
                "neutral": 0,
                "competition_id": 24,
                "note": "",
                "home_scores": "[0,0,0,0,2,0,0]",
                "away_scores": "[1,0,0,0,8,0,0]",
                "steamLink": "",
                "line_up": false,
                "mlive": true,
                "home_win": 2,
                "matching_time": 0,
                "matching_info": null
            },
            {
                "home_team_name": "拉瓦纳",
                "home_team_logo": "https://cdn.sportnanoapi.com/football/team/ec69c1726973501913b9ed8fa94319b5.jfif",
                "away_team_name": "利阿达",
                "away_team_logo": "https://cdn.sportnanoapi.com/football/team/f59aa5982112da40fecf15c515cf0105.png",
                "group_num": 0,
                "round_num": 0,
                "competition_type": 3,
                "competition_name": "球会友谊",
                "competition_color": "",
                "match_time": "00:25",
                "format_match_time": "2020-09-17 00:25",
                "user_num": 42,
                "match_id": 3450522,
                "is_start": false,
                "status_id": 8,
                "is_interest": false,
                "neutral": 0,
                "competition_id": 24,
                "note": "",
                "home_scores": "[0,0,0,0,0,0,0]",
                "away_scores": "[1,0,0,0,0,0,0]",
                "steamLink": "",
                "line_up": false,
                "mlive": true,
                "home_win": 2,
                "matching_time": 0,
                "matching_info": null
            }
        ],
        "awayRecentSchedule": []
    }
}

7 比赛阵容（{{url}}/api/footBall/lineUpDetail）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|match_id  |-------- |----------| 3475633 |


    {
    "code": 0,
    "msg": "ok",
    "data": {
        "home": {
            "firstPlayers": [
                {
                    "player_id": 82452,
                    "name": "本·杜津斯基",
                    "logo": "https://cdn.sportnanoapi.com/football/player/093d69daa884e464eb2c6aed9e4c1ae9.png",
                    "position": "G",
                    "shirt_number": 1
                },
                {
                    "player_id": 1309254,
                    "name": "德鲁",
                    "logo": "",
                    "position": "D",
                    "shirt_number": 2
                },
                {
                    "player_id": 1163834,
                    "name": "路易斯·费尔南德斯",
                    "logo": "",
                    "position": "D",
                    "shirt_number": 19
                },
                {
                    "player_id": 1309253,
                    "name": "奥斯特勒",
                    "logo": "",
                    "position": "D",
                    "shirt_number": 6
                },
                {
                    "player_id": 1317715,
                    "name": "路易斯·霍尔",
                    "logo": "",
                    "position": "D",
                    "shirt_number": 3
                },
                {
                    "player_id": 1309257,
                    "name": "罗伯茨",
                    "logo": "",
                    "position": "M",
                    "shirt_number": 7
                },
                {
                    "player_id": 1309251,
                    "name": "阿什比",
                    "logo": "",
                    "position": "M",
                    "shirt_number": 4
                },
                {
                    "player_id": 1309255,
                    "name": "费尔特",
                    "logo": "",
                    "position": "M",
                    "shirt_number": 8
                },
                {
                    "player_id": 1309256,
                    "name": "麦克艾克伦",
                    "logo": "",
                    "position": "M",
                    "shirt_number": 10
                },
                {
                    "player_id": 1317719,
                    "name": "刘易斯·科伊尔",
                    "logo": "",
                    "position": "F",
                    "shirt_number": 15
                },
                {
                    "player_id": 1105164,
                    "name": "哈维·布莱伯利",
                    "logo": "",
                    "position": "F",
                    "shirt_number": 14
                }
            ],
            "alternatePlayers": [
                {
                    "player_id": 1123544,
                    "name": "雅各布·班克罗夫特",
                    "logo": "",
                    "position": "M",
                    "shirt_number": 12
                },
                {
                    "player_id": 1309261,
                    "name": "欧乌苏",
                    "logo": "",
                    "position": "M",
                    "shirt_number": 11
                },
                {
                    "player_id": 1182017,
                    "name": "巴勃罗·马丁内斯",
                    "logo": "",
                    "position": "D",
                    "shirt_number": 5
                },
                {
                    "player_id": 1151868,
                    "name": "亚历克斯·格兰瑟姆",
                    "logo": "",
                    "position": "G",
                    "shirt_number": 13
                },
                {
                    "player_id": 1317869,
                    "name": "丹·纳伊勒",
                    "logo": "",
                    "position": "M",
                    "shirt_number": 17
                },
                {
                    "player_id": 1309259,
                    "name": "乔治",
                    "logo": "",
                    "position": "M",
                    "shirt_number": 18
                },
                {
                    "player_id": 1309258,
                    "name": "本尼恩",
                    "logo": "",
                    "position": "F",
                    "shirt_number": 9
                }
            ],
            "teamName": "牛津城",
            "teamLogo": "https://cdn.sportnanoapi.com/football/team/c5c53759e4dd1bfe8b3dcfec37d0ea72.png"
        },
        "away": {
            "firstPlayers": [
                {
                    "player_id": 48115,
                    "name": "乔纳森·米切尔",
                    "logo": "http://cdn.sportnanoapi.com/football/player/6605bd06368aea630aa97174a41f0d98.png",
                    "position": "G",
                    "shirt_number": 13
                },
                {
                    "player_id": 1137232,
                    "name": "卢卡·拉契奇",
                    "logo": "http://cdn.sportnanoapi.com/football/player/d89bf1185233e815728cf91e1b71469e.png",
                    "position": "D",
                    "shirt_number": 15
                },
                {
                    "player_id": 1161741,
                    "name": "弗雷泽·霍斯弗",
                    "logo": "http://cdn.sportnanoapi.com/football/player/ae3d00ca393e2ad340ce942d245bf113.png",
                    "position": "D",
                    "shirt_number": 6
                },
                {
                    "player_id": 17575,
                    "name": "乔·马丁",
                    "logo": "http://cdn.sportnanoapi.com/football/player/a71c2cede92d400fc5976d9a14c65af8.png",
                    "position": "D",
                    "shirt_number": 3
                },
                {
                    "player_id": 18747,
                    "name": "马克·马歇尔",
                    "logo": "http://cdn.sportnanoapi.com/football/player/58734e30068395e237353c2b33a4b4f6.png",
                    "position": "M",
                    "shirt_number": 45
                },
                {
                    "player_id": 1179470,
                    "name": "里奇·科波亚",
                    "logo": "",
                    "position": "M",
                    "shirt_number": 11
                },
                {
                    "player_id": 41109,
                    "name": "萨姆.霍斯金斯",
                    "logo": "http://cdn.sportnanoapi.com/football/player/c6076d4efc3366340eb62d082a3ad389.png",
                    "position": "M",
                    "shirt_number": 7
                },
                {
                    "player_id": 99163,
                    "name": "克里斯托弗·米西洛",
                    "logo": "http://cdn.sportnanoapi.com/football/player/d13e52a846960dc76d2ffc51ded66928.png",
                    "position": "M",
                    "shirt_number": 27
                },
                {
                    "player_id": 114079,
                    "name": "摩根·罗伯茨",
                    "logo": "",
                    "position": "M",
                    "shirt_number": 19
                },
                {
                    "player_id": 1225769,
                    "name": "卡莱布·楚科梅卡",
                    "logo": "http://cdn.sportnanoapi.com/football/player/5bbaa6bc3f3cb618807261708892ddcd.png",
                    "position": "F",
                    "shirt_number": 30
                },
                {
                    "player_id": 1110216,
                    "name": "阿什利·本尼",
                    "logo": "http://cdn.sportnanoapi.com/football/player/f0a1ed0c9bb10c4b6c916fdaec58d68b.png",
                    "position": "F",
                    "shirt_number": 22
                }
            ],
            "alternatePlayers": [
                {
                    "player_id": 1317861,
                    "name": "里基·福尔摩斯",
                    "logo": "",
                    "position": "F",
                    "shirt_number": 21
                },
                {
                    "player_id": 1317862,
                    "name": "迪伦·贝里",
                    "logo": "",
                    "position": "G",
                    "shirt_number": 35
                },
                {
                    "player_id": 45022,
                    "name": "瑞安·沃森",
                    "logo": "http://cdn.sportnanoapi.com/football/player/e0f2a894cdbe313326127608bafe3c88.png",
                    "position": "M",
                    "shirt_number": 8
                },
                {
                    "player_id": 82673,
                    "name": "哈利·史密斯",
                    "logo": "http://cdn.sportnanoapi.com/football/player/fcff273a15d5ffcd39a6e712338ed494.jpg",
                    "position": "F",
                    "shirt_number": 9
                },
                {
                    "player_id": 35646,
                    "name": "迈克尔·哈里曼",
                    "logo": "http://cdn.sportnanoapi.com/football/player/8887c5023e694fad86d380e8d161ab53.png",
                    "position": "D",
                    "shirt_number": 2
                },
                {
                    "player_id": 36740,
                    "name": "丹尼·罗斯",
                    "logo": "http://cdn.sportnanoapi.com/football/player/2304834983ecc35a998aa2aac2b113dc.png",
                    "position": "F",
                    "shirt_number": 29
                },
                {
                    "player_id": 14148,
                    "name": "尼基·亚当斯",
                    "logo": "http://cdn.sportnanoapi.com/football/player/7f0d6b1310d093a1c48a43894f347ec7.png",
                    "position": "M",
                    "shirt_number": 10
                }
            ],
            "teamName": "北安普敦",
            "teamLogo": "https://cdn.sportnanoapi.com/football/team/f63df1951baf0385aa208509823b00db.png"
        }
    }
    }

8 赛事列表（{{url}}/api/footBall/competitionList）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|



    {
    "code": 0,
    "msg": "ok",
    "data": {
        "hot": [
            {
                "competition_id": 45,
                "short_name_zh": "欧洲杯",
                "is_notice": true
            },
            {
                "competition_id": 47,
                "short_name_zh": "欧联杯",
                "is_notice": true
            },
            {
                "competition_id": 542,
                "short_name_zh": "中超",
                "is_notice": true
            }
        ],
        "F": [
            {
                "competition_id": 195,
                "short_name_zh": "芬超",
                "is_notice": true
            },
            {
                "competition_id": 1940,
                "short_name_zh": "芬丙",
                "is_notice": true
            },
            {
                "competition_id": 3053,
                "short_name_zh": "斐济女联",
                "is_notice": true
            },
            {
                "competition_id": 1746,
                "short_name_zh": "菲律甲",
                "is_notice": true
            }
        ],
        "G": [
            {
                "competition_id": 486,
                "short_name_zh": "哥斯甲",
                "is_notice": true
            },
            {
                "competition_id": 385,
                "short_name_zh": "格鲁甲",
                "is_notice": true
            },
            {
                "competition_id": 386,
                "short_name_zh": "格鲁乙",
                "is_notice": true
            }
        ],
        "H": [
            {
                "competition_id": 356,
                "short_name_zh": "哈萨超",
                "is_notice": true
            },
            {
                "competition_id": 357,
                "short_name_zh": "哈萨甲",
                "is_notice": true
            }
        ],
        "J": [
            {
                "competition_id": 2984,
                "short_name_zh": "加拿职",
                "is_notice": true
            }
        ],
        "K": [
            {
                "competition_id": 1785,
                "short_name_zh": "卡塔乙",
                "is_notice": true
            }
        ],
        "L": [
            {
                "competition_id": 2979,
                "short_name_zh": "老挝超",
                "is_notice": true
            }
        ],
        "M": [
            {
                "competition_id": 2115,
                "short_name_zh": "墨女超",
                "is_notice": true
            },
            {
                "competition_id": 465,
                "short_name_zh": "墨西超",
                "is_notice": true
            },
            {
                "competition_id": 457,
                "short_name_zh": "美职业",
                "is_notice": true
            }
        ],
        "Z": [
            {
                "competition_id": 1928,
                "short_name_zh": "中台联",
                "is_notice": true
            },
            {
                "competition_id": 543,
                "short_name_zh": "中甲",
                "is_notice": true
            }
        ]
    }
    }

 9 关注赛事（{{url}}/api/footBall/interestCompetition）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|competition_id  |-------- |----------|--------|



    {
    "code": 0,
    "msg": "ok",
    "data":  true
    }

# 其他
 1 热更新和审核检测接口（{{url}}/api/system/hotreload）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|
|version  |-------- |----------|版本号|
|phone_type  |-------- |----------|机型|


    {
    "code": 0,
    "msg": "ok",
    "data":  {
        "is_new": 1,
        "accoucement": {
            "id": 1,
            "title": "公告标题",
            "content": "公告内容",
            "created_at": "2020-07-26 12:16:56"
        },
        "shield_live": true,
        "wgt_url": "http://download.yemaoty.cn/WGT/__UNI__0AC1311.wgt"
    }
    }

 2 获取开屏广告接口（{{url}}/api/system/adImgs）

请求方式： GET
是否登陆： true

请求参数：

|参数名称   |是否必填   |是否加入验签|参数说明 |
|--------  |-------- |----------|--------|


    {
    "code": 0,
    "msg": "ok",
    "data":  
        "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/e44e1023d520f507.jpg",
        "url": "https://www.baidu.com",
        "countDown": 3,
        "is_force": false,
        "is_open": false
    }
    }
