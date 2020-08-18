1 获取用户评论列表（{{url}}/api/user/comment/getList）

请求方式： POST
是否登陆： true

请求参数：

|参数名称     |是否必填	  |是否加入验签	  |参数说明|
|------      |--------   |----------      |------- |
|sign	     |N	         |N	          |签名    |
|page        |Y          |Y               |当前页  |
|size        |Y          |Y               |每页数  |
|pid         |N          |Y               |帖子id  |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
    "count": 2,
    "data": [
        {
            "id": 2,
            "post_id": 2,
            "post_title": "21312",
            "content": "fsfasdfa",
            "parent_id": 1,
            "status": 0,
            "next_count": 0,
            "fabolus_number": 0,
            "parent_user_id": 0,
            "parent_user_nickname": "",
            "path": "",
            "created_at": "2020-06-27 17:46:52",
            "updated_at": "2020-06-27 17:46:52",
            "t_u_id": 0,
            "uInfo": {
                "mobile": "15670660962",
                "nickname": "etVII8",
                "photo":   "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon"
            }
        },
        {
            "id": 1,
            "post_id": 1,
            "post_title": "标题1121",
            "content": "评论内容",
            "parent_id": 0,
            "status": 0,
            "next_count": 0,
            "fabolus_number": 0,
            "parent_user_id": 0,
            "parent_user_nickname": "",
            "path": "",
            "created_at": "2020-06-27 17:05:24",
            "updated_at": "2020-06-27 17:05:24",
            "t_u_id": 1,
            "uInfo": {
                "mobile": "15670660962",
                "nickname": "etVII8",
                "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon"
            },
            "tuInfo": {
                "mobile": "13955255409",
                "nickname": "申请昵称",
                "photo": "https://ns-strategy.cdn.bcebos.com/ns-strategy/upload/fc_big_pic/part-00092-3414.jpg"
                }
            }
        ]
    }
    } }

2 用户删除评论（{{url}}/api/user/post/del）

请求方式： POST
是否登陆： true

请求参数：

|参数名称    |是否必填   |是否加入验签	|参数说明 |
|--------   |--------  |----------      |--------|
|sign	     |N	       |  N	        |签名    |
|post_id     |Y        |   Y            |帖子id  |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

3 用户关注/取消关注（{{url}}/api/user/user/follow）

请求方式： POST
是否登陆： true

请求参数：

|参数名称    |是否必填	|是否加入验签	 |参数说明                     |
|-------     |---------|-------------|----------------------------|
|sign	     | Y	   |   N	     |签名                        |
|follow_id   |Y        |   Y         |关注用户id                   |
|action_type |Y        |   Y         |行为：add:关注  del：取消关注 |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

3 用户收藏帖子列表（http://{{url}}/api/user/userOperate/posts）

请求方式： POST
是否登陆： true

请求参数：

|参数名称       |是否必填	|是否加入验签	|参数说明                            |
|------------  |---------- |----------- |-----------------------------------|
|sign	       |Y	       | N	        |签名                               |
|action_type   |Y          | Y          |1:点赞 2收藏 3举报  4 5 6对应相反操作|
|type          |Y          | Y          |1:帖子 2 评论                      |

返回结果 

    当type=1时 
    {
    "code": 0,
    "msg": "ok",
    "data": {
    "count": 1,
    "data": [
        {
            "user_nickname": "申请昵称",
            "user_photo": "https://ns-strategy.cdn.bcebos.com/ns-strategy/upload/fc_big_pic/part-00092-3414.jpg",
            "post_title": "标题1121",
            "post_content": "标题1121",
            "p_create_at": "2020-06-16 13:11:19",
            "created_at": "2020-06-28 16:36:17"
            }
        ]
    }
    }

    当type=2时 
    {
    "code": 0,
    "msg": "ok",
    "data": {
    "count": 1,
    "data": [
        {
            "user_nickname": "申请昵称",
            "user_photo": "https://ns-strategy.cdn.bcebos.com/ns-strategy/upload/fc_big_pic/part-00092-3414.jpg",
            "content": "评论内容",
            "c_created_at": "2020-06-27 17:05:24",
            "created_at": "2020-06-30 01:13:36"
            }
        ]
    }
    }

4 用户被点赞帖子及评论列表（http://{{url}}/api/user/userOperate/fabolus）

请求方式： POST
是否登陆： true

请求参数：

|参数名称       |是否必填	|是否加入验签	|参数说明                            |
|--------------|-----------|-----------|------------------------------------|
|sign	       |Y	       |N	        |签名                               |
|action_type   |Y          |Y           |1:点赞 2收藏 3举报  4 5 6对应相反操作|
|type          |Y          |Y           |1:帖子 2 评论  3综合                |
|page          |           |            |                                   |
|sie           |           |            |                                   |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
    "count": 1,
    "data": [
        {
            "nickname": "申请昵称", //点赞人昵称
            "photo": "https://ns-strategy.cdn.bcebos.com/ns-strategy/upload/fc_big_pic/part-00092-3414.jpg",
            "title": "标题1121",   //评论title为空
            "content": "标题1121", //内容 ，取前30个汉字
            "c_create_at": "2020-06-16 13:11:19", //帖子或评论创建时间
            "created_at": "2020-06-28 16:36:17",   //点赞时间
            "type": 1,   //1:帖子 2:评论
            }
        ]
    }
    }

5 回复我的列表（http://{{url}}/api/user/user/replyComments）

请求方式： POST
是否登陆： true

请求参数：

|参数名称       |是否必填	|是否加入验签	 |参数说明  |
|--------------|-----------|------------|----------|
|sign	       |Y	       |N	         |签名     |
|page          |           |             |         |
|sie           |           |             |         |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
    "count": 2,
    "data": {
        "comments": {
            "title": "",
            "p_created_at": "",
            "content": "fsfasdfa",
            "nickname": "etVII8",
            "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon",
            "created_at": "2020-06-27 17:46:52"
        },
        "posts": [
            {
                "title": "标题1121",
                "p_created_at": "2020-06-16 13:11:19",
                "content": "评论内容",
                "nickname": "etVII8",
                "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon",
                "created_at": "2020-06-27 17:05:24"
                }
            ]
        }
    }
    }

———————-社区中心——————————–

6 精华页--置顶帖子及分类列表（http://{{url}}/api/community/pList）

请求方式： GET
是否登陆： true

请求参数：

|参数名称       |是否必填	|是否加入验签	 |参数说明|
|------------- |---------- |----------- |--------|
|sign	       |Y	       |N	        |签名    |
|page          |           |            |        |
|sie           |           |            |        |

返回结果

    {
    "code": 0,
    "msg": "ok",
    "data": {
    "posts": {
        "data": [
            {
                "id": 2,
                "user_id": 2,
                "title": "1231",
                "content": "是段落分明撒了快递放那点上课；f\n\t\t\t\t\t\t\t\t",
                "img": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http%3A%2F%2Ft7.baidu.com%2Fit%2Fu%3D3616242789%2C1098670747%26fm%3D79%26app%3D86%26f%3DJPEG%3Fw%3D900%26h%3D1350",
                "created_at": "2020-06-16 14:21:45",
                "hit": 22,
                "fabolus_number": 110,
                "respon_number": 0,
                "userInfo": {
                    "id": 2,
                    "nickname": "etVII8",
                    "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon"
                },
                "is_follow": false,
                "is_collect": true,
                "lasted_resp": "2020-07-05 21:18:56"，
                "imgs": [
                        "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/37e1e9e01586030a.jpg",
                        "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/37e1e9e01586030a.jpg"
                    ],
            },
            {
                "id": 3,
                "user_id": 2,
                "title": "标题1121",
                "content": "内容223123123123\n\t\t\t\t\t\t\t\t\n\t\t\t\t\t\t\t\t",
                "img": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=996d231db12b916ba1a058856b6f959a&imgtype=0&src=http%3A%2F%2Ft8.baidu.com%2Fit%2Fu%3D1484500186%2C1503043093%26fm%3D79%26app%3D86%26f%3DJPEG%3Fw%3D1280%26h%3D853",
                "created_at": "2020-07-09 17:09:13",
                "hit": 0,
                "fabolus_number": 0,
                "respon_number": 0,
                "userInfo": {
                    "id": 2,
                    "nickname": "etVII8",
                    "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon"
                },
                "is_follow": false,
                "is_collect": false,
                "lasted_resp": ""
            },
            {
                "id": 1,
                "user_id": 1,
                "title": "标题1121",
                "content": "内容223123123123\n\t\t\t\t\t\t\t\t\n\t\t\t\t\t\t\t\t",
                "img": "https://t8.baidu.com/it/u=3571592872,3353494284&fm=79&app=86&size=h300&n=0&g=4n&f=jpeg?sec=1595922789&t=f6a691e56c290dff1a27ee34afbb2c88",
                "created_at": "2020-06-16 13:11:19",
                "hit": 12,
                "fabolus_number": 334,
                "respon_number": 12,
                "userInfo": {
                    "id": 1,
                    "nickname": "申请昵称",
                    "photo": "https://ns-strategy.cdn.bcebos.com/ns-strategy/upload/fc_big_pic/part-00092-3414.jpg"
                },
                "is_follow": true,
                "is_collect": false,
                "lasted_resp": "2020-07-09 17:40:32"
            }
        ],
        "count": 3
    },
    "cats": {
        "data": [
            {
                "id": 1,
                "name": "赛事板块",
                "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/c03c737c7502cb12.png",
            },
            {
                "id": 2,
                "name": "生活板块",
                "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/13a7d3a14d1cb827.png",
            }
        ],
        "count": 2
    }
    }
    }

7 精华页--精华帖子列表及系统公告（http://{{url}}/api/community/mess）

请求方式： GET
是否登陆： true

请求参数：

|参数名称| 是否必填	|是否加入验签	|参数说明|
|-------|----------|------------|-------|
|sign	| Y	       |N           |签名   |
|page   |          |            |       |
|sie    |          |            |       ||

返回结果

    {

    "code": 0,
    "msg": "ok",
    "data": {
    "refine_posts": {
        "data": [
            {
                "id": 18,
                    "user_id": 1,
                    "title": "123456",
                    "content": "帖子内容沙发上看纽芬兰省康纳利咖啡能少了",
                    "img": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http%3A%2F%2Ft7.baidu.com%2Fit%2Fu%3D3616242789%2C1098670747%26fm%3D79%26app%3D86%26f%3DJPEG%3Fw%3D900%26h%3D1350",
                    "imgs": [],
                    "created_at": "2020-07-22 18:10:21",
                    "hit": 1,
                    "fabolus_number": 76,
                    "respon_number": 22,
                    "collect_number": 5,
                    "userInfo": {
                        "id": 1,
                        "nickname": "申请昵称",
                        "photo": "https://ns-strategy.cdn.bcebos.com/ns-strategy/upload/fc_big_pic/part-00092-3414.jpg"
                    },
                    "is_follow": false,
                    "is_collect": false,
                    "lasted_resp": "2020-08-04 23:19:09",
                    "is_fabolus": false,
                    "is_me": false,
                    "cat_name": "生活板块",
                    "cat_id": 2
            }
        ],
        "count": 1
    },
    "mess": {
        "title": "测试公告1",
        "content": "测试公告",
        "created_at": "2020-05-13 10:55:20"
        }
    }
    }

8 我的关注列表（http://{{url}}/api/community/followings）

请求方式： GET
是否登陆： true

请求参数：

|参数名称      |是否必填	|是否加入验签	 |参数说明                 |
|-------------|-----------|-------------|-------------------------|
|uid          |N          |              |用户id                  |
|sign	      |Y	  |N	         |签名                    |
|type         |Y           |Y            |1:关注列表  不为1粉丝列表 |

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
    "data": [
            {
            "id": 3,
            "nickname": "昵称",
            "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon",
            "follow_time": "2020-07-21",
            "is_follow": true，
            "is_me":true,
        },
        {
            "id": 1,
            "nickname": "申请昵称",
            "photo": "https://ns-strategy.cdn.bcebos.com/ns-strategy/upload/fc_big_pic/part-00092-3414.jpg",
            "follow_time": "2020-07-21",
            "is_follow": true,
            "is_me" : false
        }
    ],
    "count": 2
    }
    }

9 查看帖子详情（http://{{url}}/api/user/post/detail）

请求方式： POST
是否登陆： true

请求参数：

|参数名称      |是否必填|是否加入验签	|参数说明|
|-------------|-------|------------|-------|
|sign	      |Y	  |N	       |签名   |
|page         |       |            |       |
|size         |       |            |       |
|id           |Y      |Y           |帖子id |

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
        "created_at": "2020-06-16 13:11:19",
        "hit": 12,
        "fabolus_number": 327,
        "respon_number": 12,
        "collect_number": 0,
        "userInfo": {
            "id": 1,
            "nickname": "申请昵称",
            "photo": "https://ns-strategy.cdn.bcebos.com/ns-strategy/upload/fc_big_pic/part-00092-3414.jpg"
        },
        "is_follow": true,
        "is_collect": false,
        "lasted_resp": "2020-07-09 17:40:32",
        "is_fabolus": true,
        "is_me": false,
        "cat_name": "赛事板块",
        "cat_id": 1,
        "imgs": [
                    "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/37e1e9e01586030a.jpg",
                    "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/37e1e9e01586030a.jpg"
                ],
    },
    "comment": {
        "data": [
            {
                "content": "评论内容",
                "id": 1,
                "created_at": "2020-06-27 17:05:24",
                "fabolus_number": 0,
                "is_fabolus": false,
                "userInfo": {
                    "id": 2,
                    "mobile": "15670660962",
                    "nickname": "etVII8",
                    "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon"
                },
                "is_follow": false,
                "respon_number": 0
            },
            {
                "content": "用户发表评论",
                "id": 4,
                "created_at": "2020-07-09 17:33:40",
                "fabolus_number": 0,
                "is_fabolus": false,
                "userInfo": {
                    "id": 2,
                    "mobile": "15670660962",
                    "nickname": "etVII8",
                    "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon"
                },
                "is_follow": false,
                "respon_number": 0
            }
        ],
        "count": 2
    }
    }
    }

10 查看帖子二级评论（http://{{url}}/api/user/post/childComments）

请求方式： GET
是否登陆： true

请求参数：

|参数名称    |是否必填	|是否加入验签	 |参数说明 |
|-----------|----------|-------------|--------|
|sign	    |Y	       |N	         |签名    |
|page       |          |             |        |
|size       |          |             |        |
|comment_id |Y         |Y            |父评论id |

返回结果

    {
    "code": 0,
    "msg": "ok",
    "data": {
    "fatherComment": {
        "id": 64,
        "parent_id": 18,
        "parent_content": "帖子内容沙发上看纽芬兰省康纳利咖啡能少了",
        "parent_type": 0,
        "content": "dfsdfsdfds",
        "created_at": "2020-07-27 11:38:08",
        "fabolus_number": 0,
        "is_fabolus": false,
        "userInfo": {
            "id": 4,
            "mobile": "17343214246",
            "nickname": "cokPlM",
            "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/747aed148822402a.png"
        },
        "is_follow": false,
        "respon_number": 1,
        "tuInfo": {
            "id": 1,
            "mobile": "13955255409",
            "nickname": "申请昵称",
            "photo": "https://ns-strategy.cdn.bcebos.com/ns-strategy/upload/fc_big_pic/part-00092-3414.jpg"
        }
    },
    "childComment": [
        {
            "id": 65,
            "parent_id": 64,
            "parent_content": "dfsdfsdfds",
            "parent_type": 64,
            "content": "sdfdssfdsfssdfs",
            "created_at": "2020-07-27 11:38:22",
            "fabolus_number": 0,
            "is_fabolus": false,
            "userInfo": {
                "id": 4,
                "mobile": "17343214246",
                "nickname": "cokPlM",
                "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/747aed148822402a.png"
            },
            "is_follow": false,
            "respon_number": 0,
            "tuInfo": {
                "id": 4,
                "mobile": "17343214246",
                "nickname": "cokPlM",
                "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/747aed148822402a.png"
            }
        }
    ],
    "count": 1
    }
    }

11 帖子操作（http://{{url}}/api/user/post/operate）

请求方式： POST
是否登陆： true

请求参数：

|参数名称      |是否必填	|是否加入验签	|参数说明                     |
|-------------|------------|------------|----------------------------|
|post_id      |Y           |Y           |帖子id                      |
|comment_id   |Y           |Y           |评论id                      |
|type         |Y           |Y           |操作类型 1:点赞 2收藏 3举报  |
|content      |Y           |Y           |举报内容                     |
|report_type  |N           |N           |举报类型 //‘[1,2]’          |

返回结果

    {
    "code": 0,
    "msg": "操作成功",
    "data": null
    }

12 帖子转载（http://{{url}}/api/user/post/reprint）

请求方式： POST
是否登陆： true

请求参数：

|参数名称       |是否必填	|是否加入验签	|参数说明|
|--------------|-----------|-----------|--------|
|post_id       | Y         |Y          |帖子id  |

返回结果

    {
    "code": 0,
    "msg": "操作成功",
    "data": null
    }

13 帖子评论（http://{{url}}/api/user/post/comment）

请求方式： POST
是否登陆： true

请求参数：

|参数名称       |是否必填	|是否加入验签	|参数说明                        |
|--------------|----------|-------------|-------------------------------|
|post_id       |Y         |Y            |帖子id                         |
|comment_id    |N         |             |评论id，无comment_id默认评论帖子|
|content       |Y         |             |评论内容 64长度                 |
|top_comment_id|N         |             |一级评论id                     |

返回结果

    {
    "code": 0,
    "msg": "操作成功",
    "data": null
    }

14 发布帖子（{{url}}/api/user/post/add）

请求方式： POST
是否登陆： true

请求参数：

|参数名称       |是否必填	|是否加入验签	|参数说明                  |
|--------------|----------|-------------|-------------------------|
|title         |Y         |             |帖子标题                  |
|cat_id        |Y         |             |帖子分类                  |
|content       |Y         |             |帖子内容，长度1024         |
|is_save       |Y         |             |是否保存草稿箱，0:否 1:是   |
|pid           |N         |             |帖子id                    |
|imgs          |N         |             |帖子配图 json化数组         |

返回结果

    {
    "code": 0,
    "msg": "操作成功",
    "data": null
    }

15 oss上传文件（http://{{url}}/api/user/ossUpload）

请求方式： POST
是否登陆： true

请求参数：

|参数名称       |是否必填|是否加入验签 |参数说明| 
|--------------|-------|------------|--------|
|file          |Y      |            |上传图片 |
|type          |Y      |            |图片类型 可选：avatar, system, option, other|

返回结果

    {
    "code": 0,
    "msg": "",
    "data": {
       "imgUrl": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/83c8860232c599e8.jpeg"
    }
    }

16 个人中心（http://{{url}}/api/user/myCenter）

请求方式： GET
是否登陆： true

请求参数：

|参数名称       |是否必填	|是否加入验签	|参数说明           |
|--------------|----------|------------|-------------------|
|uid           |N         |            |用户id             |
|type          |N         |            |1:帖子 2评论 3 收藏 |
|page          |          |            |                   |
|size          |          |            |                   |

返回结果

    {
    "code": 0,
    "msg": "ok",
    "data": {
    "id": 2,
    "nickname": "etVII8",
    "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon",
    "fansCount": 2,
    "followingCount": 2,
    "postCount": 4,
    "postList": [
        {
            "id": 19,
            "user_id": 2,
            "title": "帖子标题2",
            "content": "帖子内容沙发上看纽芬兰省康纳利咖啡能少了帖子内容沙发上看纽芬兰省康纳利咖啡能少了",
            "img": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http%3A%2F%2Ft7.baidu.com%2Fit%2Fu%3D3616242789%2C1098670747%26fm%3D79%26app%3D86%26f%3DJPEG%3Fw%3D900%26h%3D1350",
            "created_at": "2020-07-22 18:10:21",
            "hit": 2,
            "fabolus_number": 2,
            "respon_number": 2,
            "collect_number": 5,
            "userInfo": {
                "id": 2,
                "nickname": "etVII8",
                "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon"
            },
            "is_follow": false,
            "is_collect": false,
            "lasted_resp": "2020-07-22 18:10:21",
            "is_fabolus": false,
            "is_me": true,
            "cat_name": "生活板块",
            "cat_id": 2,
            "imgs": [
                        "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/37e1e9e01586030a.jpg",
                        "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/37e1e9e01586030a.jpg"
                    ],
        },
        {
            "id": 5,
            "user_id": 2,
            "title": "帖子标题7777",
            "content": "帖子内容沙发上看纽芬兰省康纳利咖啡能少了帖子内容沙发上看纽芬兰省康纳利咖啡能少了",
            "img": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http%3A%2F%2Ft7.baidu.com%2Fit%2Fu%3D3616242789%2C1098670747%26fm%3D79%26app%3D86%26f%3DJPEG%3Fw%3D900%26h%3D1350",
            "created_at": "2020-07-22 15:12:53",
            "hit": 2,
            "fabolus_number": 4,
            "respon_number": 2,
            "collect_number": 5,
            "userInfo": {
                "id": 2,
                "nickname": "etVII8",
                "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon"
            },
            "is_follow": false,
            "is_collect": false,
            "lasted_resp": "2020-07-22 15:12:53",
            "is_fabolus": false,
            "is_me": true,
            "cat_name": "生活板块",
            "cat_id": 2
        },
        {
            "id": 3,
            "user_id": 2,
            "title": "标题1121",
            "content": "内容223123123123\n\t\t\t\t\t\t\t\t\n\t\t\t\t\t\t\t\t",
            "img": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=996d231db12b916ba1a058856b6f959a&imgtype=0&src=http%3A%2F%2Ft8.baidu.com%2Fit%2Fu%3D1484500186%2C1503043093%26fm%3D79%26app%3D86%26f%3DJPEG%3Fw%3D1280%26h%3D853",
            "created_at": "2020-07-09 17:09:13",
            "hit": 0,
            "fabolus_number": 0,
            "respon_number": 0,
            "collect_number": 0,
            "userInfo": {
                "id": 2,
                "nickname": "etVII8",
                "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon"
            },
            "is_follow": false,
            "is_collect": false,
            "lasted_resp": "2020-07-09 17:09:13",
            "is_fabolus": false,
            "is_me": true,
            "cat_name": "赛事板块",
            "cat_id": 1
        },
        {
            "id": 2,
            "user_id": 2,
            "title": "1231",
            "content": "是段落分明撒了快递放那点上课；f\n\t\t\t\t\t\t\t\t",
            "img": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http%3A%2F%2Ft7.baidu.com%2Fit%2Fu%3D3616242789%2C1098670747%26fm%3D79%26app%3D86%26f%3DJPEG%3Fw%3D900%26h%3D1350",
            "created_at": "2020-06-16 14:21:45",
            "hit": 22,
            "fabolus_number": 110,
            "respon_number": 0,
            "collect_number": 0,
            "userInfo": {
                "id": 2,
                "nickname": "etVII8",
                "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon"
            },
            "is_follow": false,
            "is_collect": false,
            "lasted_resp": "2020-07-05 21:18:56",
            "is_fabolus": false,
            "is_me": true,
            "cat_name": "赛事板块",
            "cat_id": 1
        }
    ],
    "collectCount": 0,
    "collectList": [
         {
            "content": "评论内容",
            "id": 1,
            "created_at": "2020-06-27 17:05:24",
            "fabolus_number": 1,
            "is_fabolus": true,
            "userInfo": {
                "id": 2,
                "mobile": "15670660962",
                "nickname": "etVII8",
                "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon"
            },
            "is_follow": false,
            "respon_number": 0
        }
      ],
    "commentCount": 0,
    "commentsList": [],
    "isMe": true
    }
    }

17 关注列表（http://{{url}}/api/user/myFollowUserPosts）

请求方式： GET
是否登陆： true

请求参数：

|参数名称       |是否必填	|是否加入验签	|参数说明 |
|--------------|----------|------------|---------|
|page          |          |            |         |
|size          |          |            |         ||

返回结果

    {
    "code": 0,
    "msg": "ok",
    "data": {
    "data": [
        {
            "id": 5,
            "user_id": 2,
            "title": "帖子标题7777",
            "content": "帖子内容沙发上看纽芬兰省康纳利咖啡能少了帖子内容沙发上看纽芬兰省康纳利咖啡能少了",
            "img": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http%3A%2F%2Ft7.baidu.com%2Fit%2Fu%3D3616242789%2C1098670747%26fm%3D79%26app%3D86%26f%3DJPEG%3Fw%3D900%26h%3D1350",
            "imgs": [
                        "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/37e1e9e01586030a.jpg",
                        "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/37e1e9e01586030a.jpg"
                    ],
            "created_at": "2020-07-22 15:12:53",
            "hit": 2,
            "fabolus_number": 101,
            "respon_number": 16,
            "collect_number": null,
            "userInfo": {
                        "id": 2,
                        "nickname": "etVII8",
                        "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350"
                    },
            "is_follow": false,
            "is_collect": false,
            "lasted_resp": "2020-08-05 00:28:18",
            "is_fabolus": false,
            "is_me": false,
            "cat_name": "生活板块",
            "cat_id": 2
        },
       
        
    ],
    "count": 1
    }
    }

18 用户修改个人信息（http://{{url}}/api/user/edit-user）

请求方式： POST
是否登陆： true

请求参数：

|参数名称          |是否必填	|是否加入验签	|参数说明        |
|-----------------|-----------|------------|---------------|
|photo            |N          |            |头像            |
|nickname         |N          |            |昵称            |
|mobile           |N          |            |手机号          |

返回结果

    {
    {
    "code": 0,
    "msg": "",
    "data": {
       "id": 2,
       "nickname": "etVII8",
       "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon",
       "mobile": "15670660962"
    }
    }

19 退出登录（http://{{url}}/api/user/logout）

请求方式： GET
是否登陆： true

请求参数：

参数名称          是否必填	是否加入验签	参数说明

返回结果

    {
    {
    "code": 0,
    "msg": "",
    "data": null
    }

20 用户消息列表（http://{{url}}/api/user/logout）

请求方式： GET
是否登陆： true

请求参数：

|参数名称          |是否必填	|是否加入验签	|参数说明|
|-----------------|-----------|------------|--------|
|page             |           |            |        |
|size             |           |            |        ||

返回结果

    type == 1 or type == 2 {

    "code": 0,
    "msg": "ok",
    "data": {
    "data": [
        {
            "id": 1,
            "title": "测试公告1",
            "content": "测试公告",
            "status": 1,    //0:未读 1:已读
            "admin_id": 1,
            "created_at": "2020-05-13 10:55:20",
            "updated_at": "2020-05-13 10:55:20",
            "user_id": 2
        }
    ],
    "count": 1
    }
    } type == 3 {

    "code": 0,
    "msg": "ok",
    "data": {
    "data": [
        {
            "uid": 4,
            "nickname": "cokPlM",
            "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/747aed148822402a.png",
            "title": "标题1121",
            "content": "标题1121",
            "post_id": 3,
            "comment_id": 0,
            "created_at": "2020-07-26 20:28:50"
        },
        {
            "uid": 4,
            "nickname": "cokPlM",
            "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/747aed148822402a.png",
            "title": "1231",
            "content": "1231",
            "post_id": 2,
            "comment_id": 0,
            "created_at": "2020-07-26 11:54:46"
        },
        {
            "uid": 2,
            "nickname": "etVII8",
            "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350",
            "title": "",
            "content": "用户发表评论12",
            "post_id": 0,
            "comment_id": 5,
            "created_at": "2020-07-24 00:22:30"
        },
        {
            "uid": 2,
            "nickname": "etVII8",
            "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350",
            "title": "",
            "content": "fsfasdfa",
            "post_id": 0,
            "comment_id": 2,
            "created_at": "2020-07-24 00:22:01"
        },
        {
            "uid": 2,
            "nickname": "etVII8",
            "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350",
            "title": "",
            "content": "评论内容",
            "post_id": 0,
            "comment_id": 1,
            "created_at": "2020-07-24 00:20:17"
        }
    ],
    "count": 5
    }
    } type == 4 {

    "code": 0,
    "msg": "ok",
    "data": {
    "data": [
        {
            "id": 1,
            "parent_id": 1,
            "parent_content": "内容223123123123\n\t\t\t\t\t\t\t\t\n\t\t\t\t\t\t\t\t",
            "parent_type": 0,
            "content": "评论内容",
            "created_at": "2020-06-27 17:05:24",
            "fabolus_number": 1,
            "is_fabolus": true,
            "userInfo": {
                "id": 2,
                "mobile": "15670660962",
                "nickname": "etVII8",
                "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350"
            },
            "is_follow": false,
            "respon_number": 0
        },
        {
            "id": 15,
            "parent_id": 8,
            "parent_content": "post评论",
            "parent_type": 8,
            "content": "post评论给8评论1",
            "created_at": "2020-07-23 23:53:23",
            "fabolus_number": 0,
            "is_fabolus": false,
            "userInfo": {
                "id": 2,
                "mobile": "15670660962",
                "nickname": "etVII8",
                "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350"
            },
            "is_follow": false,
            "respon_number": 0
        }
    ],
    "count": 2
    }
    }

21 用户消息详情（http://{{url}}/api/user/messInfo）

请求方式： GET
是否登陆： true

请求参数：

|参数名称          |是否必填	|是否加入验签	|参数说明 |
|-----------------|-----------|------------|--------|
|mid              |Y          |            |消息详情 |

返回结果

    {
    "code": 0,
    "msg": "ok",
    "data": {
    "title": "测试公告1",
    "content": "测试公告",
    "created_at": "2020-05-13 10:55:20"
    }
    }

22 用户草稿箱（http://{{url}}/api/user/drafts）

请求方式： GET
是否登陆： true

请求参数：

|参数名称 |是否必填	|是否加入验签	|参数说明|
|--------|---------|-----------|--------|
|page    |         |           |        |
|size    |         |           |        ||

返回结果

    {
    "code": 0,
    "msg": "ok",
    "data": {
    "data": [
        {
            "id": 2,
            "user_id": 2,
            "title": "1231",
            "status": 5,
            "is_top": 1,
            "content": "是段落分明撒了快递放那点上课；f\n\t\t\t\t\t\t\t\t",
            "remark": "",
            "hit": 22,
            "fabolus_number": 109,
            "created_at": "2020-06-16 14:21:45",
            "updated_at": "2020-06-23 17:04:46",
            "is_reprint": 0,
            "respon_number": 2,
            "img": "",
            "cat_id": 1,
            "is_refine": 1,
            "collect_number": 1
        }
    ],
    "count": 1
    } 
    }

23 分类帖子列表（http://{{url}}/api/user/postCat）

请求方式： GET
是否登陆： true

请求参数：

|参数名称          |是否必填	|是否加入验签	|参数说明     |
|-----------------|-----------|------------|-------------|
|cat_id           |Y          |            |分类id       |
|type             |N          |            |1:精华 0:全部 ||

返回结果 

    {
    "code": 0,
    "msg": "ok",
    "data": {
    "postList": [
        {
            "id": 37,
            "user_id": 4,
            "title": "所发生的电风扇",
            "content": "[object Object]",
            "img": null,
            "created_at": "2020-07-27 14:27:53",
            "hit": 0,
            "fabolus_number": 1,
            "respon_number": 0,
            "collect_number": 0,
            "userInfo": {
                "id": 4,
                "nickname": "cokPlM",
                "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/17d12b79eea26287.png"
            },
            "is_follow": false,
            "is_collect": false,
            "lasted_resp": "2020-07-27 14:27:53",
            "is_fabolus": false,
            "is_me": false,
            "cat_name": "赛事板块",
            "cat_id": 1,
            "imgs": [
                        "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/37e1e9e01586030a.jpg",
                        "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/37e1e9e01586030a.jpg"
                    ],
        },
        {
            "id": 32,
            "user_id": 2,
            "title": "标题123456",
            "content": "内容123456内容123456内容123456内容123456内容123456内容123456内容123456内容123456内容123456内容123456内容123456内容123456内容123456内容123456",
            "img": null,
            "created_at": "2020-07-27 13:18:35",
            "hit": 0,
            "fabolus_number": 0,
            "respon_number": 0,
            "collect_number": 0,
            "userInfo": {
                "id": 2,
                "nickname": "etVII8",
                "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350"
            },
            "is_follow": false,
            "is_collect": false,
            "lasted_resp": "2020-07-27 13:18:35",
            "is_fabolus": false,
            "is_me": true,
            "cat_name": "赛事板块",
            "cat_id": 1
        },
        {
            "id": 3,
            "user_id": 2,
            "title": "标题1121",
            "content": "内容223123123123\n\t\t\t\t\t\t\t\t\n\t\t\t\t\t\t\t\t",
            "img": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=996d231db12b916ba1a058856b6f959a&imgtype=0&src=http%3A%2F%2Ft8.baidu.com%2Fit%2Fu%3D1484500186%2C1503043093%26fm%3D79%26app%3D86%26f%3DJPEG%3Fw%3D1280%26h%3D853",
            "created_at": "2020-07-09 17:09:13",
            "hit": 0,
            "fabolus_number": 1,
            "respon_number": 2,
            "collect_number": 1,
            "userInfo": {
                "id": 2,
                "nickname": "etVII8",
                "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350"
            },
            "is_follow": false,
            "is_collect": false,
            "lasted_resp": "2020-07-26 20:47:43",
            "is_fabolus": false,
            "is_me": true,
            "cat_name": "赛事板块",
            "cat_id": 1
        },
        {
            "id": 1,
            "user_id": 1,
            "title": "999999",
            "content": "内容223123123123\n\t\t\t\t\t\t\t\t\n\t\t\t\t\t\t\t\t",
            "img": "https://t8.baidu.com/it/u=3571592872,3353494284&fm=79&app=86&size=h300&n=0&g=4n&f=jpeg?sec=1595922789&t=f6a691e56c290dff1a27ee34afbb2c88",
            "created_at": "2020-06-16 13:11:19",
            "hit": 12,
            "fabolus_number": 328,
            "respon_number": 27,
            "collect_number": 1,
            "userInfo": {
                "id": 1,
                "nickname": "申请昵称",
                "photo": "https://ns-strategy.cdn.bcebos.com/ns-strategy/upload/fc_big_pic/part-00092-3414.jpg"
            },
            "is_follow": true,
            "is_collect": true,
            "lasted_resp": "2020-07-24 00:14:26",
            "is_fabolus": false,
            "is_me": false,
            "cat_name": "赛事板块",
            "cat_id": 1
        }
    ],
    "pcount": 4,
    "catInfo": {
        "imgs": [
            {
                "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/c03c737c7502cb12.png",
                "url": "www.baidu.com"
            },
            {
                "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/c03c737c7502cb12.png",
                "url": "www.baidu.com"
            }
        ],
        "id": 1,
        "name": "赛事板块",
        "annoucement": [
            {
                "id": 1,
                "title": "公告标题",
                "content": "公告内容",
                "url": "baidu.com"
            },
            {
                "id": 2,
                "title": "标题2",
                "content": "是否撒的方式打发撒风",
                "url": null
            }
        ]
    }
    }
    }

24 消息中心（http://{{url}}/api/user/messageCenter）

请求方式： GET
是否登陆： true

请求参数：

|参数名称 |是否必填	|是否加入验签|参数说明|
|--------|---------|----------|--------|
|type    |N        |        |消息类型 1:我的通知 2:系统消息 3:赞我的 4:回复我的||

返回结果：

    type == 1  or type == 2
    {
    "code": 0,
    "msg": "ok",
    "data": {
    "data": [
        {
            "id": 1,
            "title": "测试标题",
            "content": "你的帖子未通过审核，点击重新编辑",
            "status": 0,
            "admin_id": 1,
            "created_at": "2020-05-13 10:55:20",
            "updated_at": "2020-05-13 10:55:20",
            "user_id": 2,
            "type": 1,
            "post_id": 1,
            "comment_id": 0
        }
    ],
    "count": 1
    }
    } type == 3 {

    "code": 0,
    "msg": "ok",
    "data": {
    "data": [
        {
            "uid": 4,
            "nickname": "cokPlM",
            "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/747aed148822402a.png",
            "title": "标题1121",
            "content": "标题1121",
            "post_id": 3,
            "comment_id": 0,
            "created_at": "2020-07-26 20:28:50"
        },
        {
            "uid": 4,
            "nickname": "cokPlM",
            "photo": "http://live-broadcast-avatar.oss-cn-hongkong.aliyuncs.com/747aed148822402a.png",
            "title": "1231",
            "content": "1231",
            "post_id": 2,
            "comment_id": 0,
            "created_at": "2020-07-26 11:54:46"
        },
        {
            "uid": 2,
            "nickname": "etVII8",
            "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350",
            "title": "",
            "content": "用户发表评论12",
            "post_id": 0,
            "comment_id": 5,
            "created_at": "2020-07-24 00:22:30"
        },
        {
            "uid": 2,
            "nickname": "etVII8",
            "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350",
            "title": "",
            "content": "fsfasdfa",
            "post_id": 0,
            "comment_id": 2,
            "created_at": "2020-07-24 00:22:01"
        },
        {
            "uid": 2,
            "nickname": "etVII8",
            "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350",
            "title": "",
            "content": "评论内容",
            "post_id": 0,
            "comment_id": 1,
            "created_at": "2020-07-24 00:20:17"
        }
    ],
    "count": 5
    }
    } type == 4 {

    "code": 0,
    "msg": "ok",
    "data": {
    "data": [
        {
            "id": 1,
            "parent_id": 1,
            "parent_content": "内容223123123123\n\t\t\t\t\t\t\t\t\n\t\t\t\t\t\t\t\t",
            "parent_type": 0,
            "content": "评论内容",
            "created_at": "2020-06-27 17:05:24",
            "fabolus_number": 1,
            "is_fabolus": true,
            "parent_title": '123',
            "userInfo": {
                "id": 2,
                "mobile": "15670660962",
                "nickname": "etVII8",
                "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350"
            },
            "is_follow": false,
            "respon_number": 0
        },
        {
            "id": 15,
            "parent_id": 8,
            "parent_content": "post评论",
            "parent_type": 8,
            "content": "post评论给8评论1",
            "created_at": "2020-07-23 23:53:23",
            "fabolus_number": 0,
            "parent_title": '123',
            "is_fabolus": false,
            "userInfo": {
                "id": 2,
                "mobile": "15670660962",
                "nickname": "etVII8",
                "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350"
            },
            "is_follow": false,
            "respon_number": 0
        }
    ],
    "count": 2
    }
    }

25 消息数量（{{url}}/api/user/messageCount）

请求方式： GET
是否登陆： true

请求参数：

|参数名称 |是否必填	|是否加入验签	|参数说明|
|---------|--------|------------|------------------------------------------|
|type     |N       |        |消息类型 1:我的通知 2:系统消息 3:赞我的 4:回复我的||

返回结果：

    {
    "code": 0,
    "msg": "ok",
    "data": {
       "total": 10,
       "read": "3",
       "unread": "7"
    }
    }

26 用户反馈（{{url}}/api/user/userFeedBack）

请求方式： POST
是否登陆： true

请求参数：

|参数名称    |是否必填	|是否加入验签	|参数说明             |
|-----------|---------|-------------|-------------------|
|content    |Y        |             |反馈内容            |
|mobile     |N        |             |用户手机号 不填可默认||

返回结果：
    
    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

27 评论详情（{{url}}/api/user/commentInfo）

请求方式： POST
是否登陆： true

请求参数：

|参数名称      |是否必填	|是否加入验签	|参数说明|
|-------------|-----------|------------|--------|
|comment_id   |Y          |            |评论id  ||

返回结果：

    {
    "code": 0,
    "msg": "ok",
    "data": {
        "id": 1,
        "parent_id": 1,
        "parent_content": "内容223123123123\n\t\t\t\t\t\t\t\t\n\t\t\t\t\t\t\t\t",
        "parent_type": 0,
        "content": "评论内容",
        "created_at": "2020-06-27 17:05:24",
        "fabolus_number": 1,
        "is_fabolus": true,
        "userInfo": {
            "id": 2,
            "mobile": "15670660962",
            "nickname": "etVII8",
            "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350"
        },
        "is_follow": false,
        "respon_number": 0
        }
    }

28 用户登录（{{url}}/api/user/doLogin）

请求方式： GET
是否登陆： true

请求参数：

|参数名称 |是否必填	|是否加入验签	|参数说明|
|---------|--------|------------|------------------------------------------|
|mobile   |Y       |            |登录手机号|
|code     |Y       |            |手机验证码|
|cid      |Y       |            |登录手机凭证||

返回结果：

    {
    "code": 0,
    "msg": "OK",
    "data": {
        "id": 2,
        "mobile": "15670660962",
        "nickname": "etVII8",
        "password_hash": null,
        "photo": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1595328071987&di=4485e169139960c60842d6556c7e0eb1&imgtype=0&src=http://t7.baidu.com/it/u=3616242789,1098670747&fm=79&app=86&f=JPEG?w=900&h=1350",
        "wx_photo": "",
        "wx_name": "",
        "third_wx_openid": "",
        "sign_at": "2020-07-31 13:58:27",
        "status": 1,
        "is_online": 0,
        "created_at": "2020-06-23 17:36:55",
        "updated_at": "2020-06-23 17:36:55",
        "pre_nickname": "123",
        "pre_photo": "http://tupian.qqw21.com/article/UploadPic/2020-6/2020622256230483.jpg",
        "pre_status": 1,
        "pre_mobile": "15670660963",
        "token": "8de09e5939103345cefe2d4f3245a5f9",
        "userSetting": {
            "id": 7,
            "user_id": 25,
            "goatNotice": 0,
            "goatPopup": 0,
            "created_at": "2020-08-08 00:46:36",
            "updated_at": "2020-08-08 00:46:36",
            "redCardNotice": 0,
            "followUser": 1,
            "followMatch": 0,
            "nightModel": 0
        },
    }
    }

29 用户设置（{{url}}/api/user/userSetting）

请求方式： POST
是否登陆： true

请求参数：

|参数名称       |是否必填   |是否加入验签   |参数说明            |
|--------------|---------|-------------|-------------------|
|goatNotice    |Y        |             |进球提示音     0/1   |
|goatPopup     |Y        |             |进球弹框|
|redCardNotice |Y        |             |红牌提示音|
|followUser    |Y        |             |关注用户提示|
|followMatch   |Y        |             |关注比赛提示|
|nightModel    |Y        |             |夜间模式||

返回结果：
    
    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

30 三方登录（{{url}}/api/user/thirdLogin）

请求方式： POST
是否登陆： true

请求参数：

|参数名称       |是否必填   |是否加入验签   |参数说明            |
|--------------|---------|-------------|-------------------|
|access_token  |Y        |             |access_token |
|open_id       |Y        |             |open_id||

返回结果：
    
    {
    "code": 0,
    "msg": "ok",
    "data": {
            "wx_photo":"",
            "wx_name": "",
            "third_wx_unionid": "",  //base64加密
        }
    }

31 热更新（{{url}}/api/system/hotreload）

请求方式： POST
是否登陆： false

请求参数：

|参数名称       |是否必填   |是否加入验签   |参数说明            |
|--------------|---------|-------------|-------------------|
|package_name  |Y        |             |包名                ||

返回结果：
    
    {
    "code": 0,
    "msg": "ok",
    "data": {
        "is_new": false,
        "package_name": "https://service.dcloud.net.cn/build/download/39aacb90-d941-11ea-8035-edc3c035bd2a",
        "accoucement": {
            "id": 1,
            "title": "公告标题",
            "content": "公告内容",
            "created_at": "2020-07-26 12:16:56"
        }
    }
    }

32 广告页（{{url}}/api/system/adImgs）

请求方式： POST
是否登陆： true

请求参数：

|参数名称       |是否必填   |是否加入验签   |参数说明         |
|--------------|----------|--------------|----------------|

返回结果：

    {
    "code": 0,
    "msg": "ok",
    "data": {
                "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/e44e1023d520f507.jpg",
                "url": "https://www.baidu.com",
                "countDown": 3
        }
    }

33 广告（{{url}}/api/system/advertisement）

请求方式： POST
是否登陆： false

请求参数：

|参数名称       |是否必填   |是否加入验签   |参数说明            |
|--------------|---------|-------------|-------------------|
|cat_id        |Y        |             |分类名              |

返回结果：
    
    {
    "code": 0,
    "msg": "ok",
    "data": {
        {
            "id": 3,
            "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/e44e10",
            "cat_id": 1,
            "status": 1,
            "url": "www.baidu.com"
        }
    }
    }

33 比赛列表（{{url}}/api/footBall/getMatchList）

请求方式： GET
是否登陆： false

请求参数：

|参数名称       |是否必填   |是否加入验签   |参数说明            |
|--------------|---------|-------------|-------------------|

返回结果：
    
    {
    "code": 0,
    "msg": "ok",
    "data": {
        {
            "id": 3,
            "img": "http://live-broadcast-system.oss-cn-hongkong.aliyuncs.com/e44e10",
            "cat_id": 1,
            "status": 1,
            "url": "www.baidu.com"
        }
    }
    }

34 用户关注赛事（{{url}}/api/user/interestCompetition）

请求方式： POST
是否登陆： YES

请求参数：

|参数名称       |是否必填   |是否加入验签   |参数说明            |
|--------------|---------|-------------|-------------------|
| competition_id        |Y        |    |分类名 [1,2]        |

返回结果：
    
    {
    "code": 0,
    "msg": "ok",
    "data": null
    }

34 用户关注赛事列表（{{url}}/api/footBall/competitionList）

请求方式： POST
是否登陆： YES

请求参数：

|参数名称       |是否必填   |是否加入验签   |参数说明            |
|--------------|---------|-------------|-------------------|

返回结果：
    
    {
    "code": 0,
    "msg": "ok",
    "data": {
        "hot": [
            {
                "competition_id": 45,
                "short_name_zh": "欧洲杯",
                "is_notice": false
            },
            {
                "competition_id": 47,
                "short_name_zh": "欧联杯",
                "is_notice": false
            }
        ],
        "A": [
            {
                "competition_id": 3099,
                "short_name_zh": "澳威北后备",
                "is_notice": false
            },
            {
                "competition_id": 1961,
                "short_name_zh": "澳黄后备",
                "is_notice": false
            },
            {
                "competition_id": 3109,
                "short_name_zh": "澳昆后备",
                "is_notice": false
            },
            {
                "competition_id": 598,
                "short_name_zh": "澳昆超",
                "is_notice": false
            },
            {
                "competition_id": 1858,
                "short_name_zh": "澳昆U20",
                "is_notice": false
            },
            {
                "competition_id": 3083,
                "short_name_zh": "澳达超",
                "is_notice": false
            },
            {
                "competition_id": 1878,
                "short_name_zh": "澳威北超",
                "is_notice": false
            },
            {
                "competition_id": 2996,
                "short_name_zh": "澳阳超",
                "is_notice": false
            },
            {
                "competition_id": 1869,
                "short_name_zh": "澳西甲",
                "is_notice": false
            },
            {
                "competition_id": 730,
                "short_name_zh": "埃及超",
                "is_notice": false
            },
            {
                "competition_id": 3014,
                "short_name_zh": "爱沙U19",
                "is_notice": false
            },
            {
                "competition_id": 228,
                "short_name_zh": "爱超",
                "is_notice": false
            },
            {
                "competition_id": 221,
                "short_name_zh": "奥丙西",
                "is_notice": false
            },
            {
                "competition_id": 1726,
                "short_name_zh": "奥丁",
                "is_notice": false
            },
            {
                "competition_id": 229,
                "short_name_zh": "爱甲",
                "is_notice": false
            },
            {
                "competition_id": 1759,
                "short_name_zh": "爱尔高联",
                "is_notice": false
            }
        ],
        "B": [
            {
                "competition_id": 447,
                "short_name_zh": "巴波联",
                "is_notice": false
            },
            {
                "competition_id": 178,
                "short_name_zh": "比U21",
                "is_notice": false
            },
            {
                "competition_id": 282,
                "short_name_zh": "冰岛乙",
                "is_notice": false
            },
            {
                "competition_id": 1782,
                "short_name_zh": "冰岛U19",
                "is_notice": false
            },
            {
                "competition_id": 1985,
                "short_name_zh": "1985",
                "is_notice": false
            },
            {
                "competition_id": 284,
                "short_name_zh": "冰岛杯",
                "is_notice": false
            },
            {
                "competition_id": 469,
                "short_name_zh": "巴拉甲",
                "is_notice": false
            },
            {
                "competition_id": 436,
                "short_name_zh": "巴西乙",
                "is_notice": false
            },
            {
                "competition_id": 1821,
                "short_name_zh": "巴丙",
                "is_notice": false
            }
        ],
        "D": [
            {
                "competition_id": 1675,
                "short_name_zh": "德堡州联",
                "is_notice": false
            }
        ],
        "E": [
            {
                "competition_id": 238,
                "short_name_zh": "俄超",
                "is_notice": false
            },
            {
                "competition_id": 478,
                "short_name_zh": "厄瓜甲秋",
                "is_notice": false
            }
        ],
        "F": [
            {
                "competition_id": 195,
                "short_name_zh": "芬超",
                "is_notice": false
            },
            {
                "competition_id": 1940,
                "short_name_zh": "芬丙",
                "is_notice": false
            },
            {
                "competition_id": 1816,
                "short_name_zh": "法戊",
                "is_notice": false
            }
        ],
        "G": [
            {
                "competition_id": 486,
                "short_name_zh": "哥斯甲",
                "is_notice": false
            },
            {
                "competition_id": 385,
                "short_name_zh": "格鲁甲",
                "is_notice": false
            },
            {
                "competition_id": 386,
                "short_name_zh": "格鲁乙",
                "is_notice": false
            }
        ],
        "H": [
            {
                "competition_id": 356,
                "short_name_zh": "哈萨超",
                "is_notice": false
            }
        ],
        "J": [
            {
                "competition_id": 2984,
                "short_name_zh": "加拿职",
                "is_notice": false
            }
        ],
        "K": [
            {
                "competition_id": 1785,
                "short_name_zh": "卡塔乙",
                "is_notice": false
            }
        ],
        "L": [
            {
                "competition_id": 2979,
                "short_name_zh": "老挝超",
                "is_notice": false
            }
        ],
        "M": [
            {
                "competition_id": 2115,
                "short_name_zh": "墨女超",
                "is_notice": false
            },
            {
                "competition_id": 458,
                "short_name_zh": "美乙",
                "is_notice": false
            },
            {
                "competition_id": 465,
                "short_name_zh": "墨西超",
                "is_notice": false
            },
            {
                "competition_id": 2846,
                "short_name_zh": "蒙古超",
                "is_notice": false
            },
            {
                "competition_id": 471,
                "short_name_zh": "秘鲁甲",
                "is_notice": false
            },
            {
                "competition_id": 721,
                "short_name_zh": "摩洛超",
                "is_notice": false
            },
            {
                "competition_id": 466,
                "short_name_zh": "墨西乙",
                "is_notice": false
            },
            {
                "competition_id": 1929,
                "short_name_zh": "美超",
                "is_notice": false
            },
            {
                "competition_id": 457,
                "short_name_zh": "美职业",
                "is_notice": false
            }
        ],
        "N": [
            {
                "competition_id": 717,
                "short_name_zh": "南非甲",
                "is_notice": false
            },
            {
                "competition_id": 716,
                "short_name_zh": "南非超",
                "is_notice": false
            },
            {
                "competition_id": 202,
                "short_name_zh": "挪甲",
                "is_notice": false
            },
            {
                "competition_id": 203,
                "short_name_zh": "挪乙",
                "is_notice": false
            }
        ],
        "O": [
            {
                "competition_id": 53,
                "short_name_zh": "欧青U19",
                "is_notice": true
            }
        ],
        "Q": [
            {
                "competition_id": 24,
                "short_name_zh": "球会友谊",
                "is_notice": true
            }
        ],
        "R": [
            {
                "competition_id": 185,
                "short_name_zh": "瑞典超甲",
                "is_notice": false
            },
            {
                "competition_id": 187,
                "short_name_zh": "瑞典乙",
                "is_notice": false
            },
            {
                "competition_id": 192,
                "short_name_zh": "瑞典杯",
                "is_notice": false
            },
            {
                "competition_id": 226,
                "short_name_zh": "瑞士甲",
                "is_notice": false
            }
        ],
        "S": [
            {
                "competition_id": 3121,
                "short_name_zh": "斯里总统杯",
                "is_notice": false
            },
            {
                "competition_id": 277,
                "short_name_zh": "斯伐杯",
                "is_notice": false
            }
        ],
        "W": [
            {
                "competition_id": 674,
                "short_name_zh": "乌兹超",
                "is_notice": false
            },
            {
                "competition_id": 1736,
                "short_name_zh": "乌拉乙",
                "is_notice": false
            }
        ],
        "X": [
            {
                "competition_id": 120,
                "short_name_zh": "西甲",
                "is_notice": false
            },
            {
                "competition_id": 126,
                "short_name_zh": "西超杯",
                "is_notice": false
            }
        ],
        "Y": [
            {
                "competition_id": 1788,
                "short_name_zh": "印尼甲",
                "is_notice": false
            },
            {
                "competition_id": 625,
                "short_name_zh": "伊朗甲",
                "is_notice": false
            }
        ]
    }
    }