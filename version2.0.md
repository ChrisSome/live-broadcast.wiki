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
            "content": "热刺开场的343\n　　三中卫，戴尔居中，用的是他的不乱跑（实际也跑不动），钉在那里作为支柱；坦甘加与桑切斯一左一右，穆帅解释“因为他们是我们速度最快的后卫”，三中卫宽度不够，左右两人常要横向弥补两侧的空位，需要速度。\n\n　　左边翼用的是本-戴维斯，效果较差，他速度不算快，是典型的左后卫而非左边翼，踢四后卫时落位防守还凑合，但踢边翼，他跑上跑下的能力不足，进攻贡献为零，撑不起一条边。但热刺实在没人可用，塞塞尼翁太嫩，要有个切尔西的阿隆索就解决问题了。对比一下右翼的奥利耶，一人撑一条边，能跑能冲的特点被释放出来，莽人就用他的莽劲，这场表现至少不算差。\n\n　　中前卫的选人和搭配思路也很清楚。温克斯+洛塞尔索，这是热刺控与传最好的两个中前卫。343阵型，又是高位压迫踢法，中场能控住球不丢是关键，否则一旦丢球，中后场人数少，大片空当留给对手打反击（下半时这个命门就暴露出来了）。前45分钟，温克斯与洛塞尔索，加上后撤的阿里或小卢卡斯，令热刺中场运转不错，基本把狼队压住了，六成控球率，机会也不少。\n\n\n343的优势是前场点多，第一球，禁区内三点齐发拿下进球\n　　343的威力在于，一旦能控住球，队形压上去，前场攻击点多的优势就体现出来了，对方禁区附近戳着我的三个前锋，来回穿插，容易出机会。热刺第一个进球，三前锋都参与了，小卢卡斯前点没抢到，阿里中路跟进射门，贝尔温后点补射得手，这就是343的长处，禁区里点多，对手不好防。\n\n　　可以说，上半时的热刺让人眼前一亮：原来穆帅也可以不保守啊，也可以这么主动啊，343追求控制，还是高位压迫打法，这思路简直和瓜迪奥拉如出一辙啊。顺带说一句，曼城其实更适合这么踢，他们个体能力更强，控球更稳，打弱队时这么踢，往往有碾压效果。\n传控优势，却输了\n　　但热刺最后怎么就输了呢？\n\n　　输在穆里尼奥没能审时度势，没能及时的“做回自己”。\n\n　　343高压打法有利有弊，弊端是体能消耗大，一旦跑动跟不上了，阵型不再紧凑，那么后场人数少、两个边路身后空虚的弱点就容易被放大。狼队上半时被限制很严的魔鬼筋肉人特劳雷，下半场活跃起来了，若塔和希门尼斯带球向前一突十几米的镜头也多起来了，为什么？因为热刺阵型松了，尤其中场线4个人，上去--回来、上去--回来，往返次数一多，真有点跑不动了。\n\n\n第三个丢球，中场线跑不回来了\n　　仔细看第三个丢球，到最后干脆就是三打三，若塔突破时，中场温克斯和洛塞尔索溜达着都没往回追，左翼戴维斯刚顶上去，想回也回不来。一旦中场线不能提供保护，热刺三中卫就成了命门，单拎出来，这几位个人能力真不行，戴尔跑不动且动作缓慢笨拙（上半时丢球因他解围踢空），坦甘加经验不足关键时容易慌，桑切斯也不是独当一面的人物，这样的三中卫，在没有保护的情况下对上狼队个人能力出色的三前锋，怎能不出纰漏？\n\n热刺中卫个人能力真不行\n　　穆里尼奥赛后总结败因时说了两点：“很长时间段，我们没有侵略性（aggression）和残忍性（ruthlessness），我们太温柔了（too nice）……狼队的个人能力给了我们麻烦。”没有侵略性是说逼抢放松了，太温柔不够残忍是说该犯规时没犯规（穆帅还举例说狼队内维斯铲小卢卡斯、登东克尔最后一分钟铲球吃黄牌，“这才是该有的方式”），结果让狼队的个人能力释放了出来。\n\n　　唯独没说自己的原因。\n\n　　穆里尼奥下半时的临场指挥，反应确实慢了。跑不动、逼不住的苗头逐渐显现出来，但穆帅却一直在观望，直到被反超为3比2，到76分钟才开始换人变阵。\n\n　　晚了。\n\n　　也许穆帅本来是这样打算的，下半时先看一看，到60分钟左右再调整，但狼队57分钟就扳平了比分，这打乱了穆帅的整体规划，想赢下三分的欲望太强，干扰了他的临场判断，以至于咬牙硬挺这套343，希望进一个再收兵，却忽视了场上越来越明显的松散迹象。\n\n　　如果有时光机，穆帅也许会想回到下半时开场时，把这套攻击型343变一变，调整为以守为主、收缩防线的策略。板凳上有阿尔德韦雷尔德、维尔通亨和恩东贝莱，由攻变守是有棋子可用的。这不也是穆里尼奥最擅长的吗？在下半时做回自己，踢得保守一点，不给狼队冲起来的空间，结果会不会有所不同？",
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
| report_type |N     |  N	|1:帖子，2：帖子评论，3：资讯评论，4：用户    |
| item_id |N         |  N	|要操作的id    |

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

7 发表评论（{{url}}/api/information/informationComment）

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
    "data": null
    }

8 二级评论（{{url}}/api/information/informationChildComment）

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