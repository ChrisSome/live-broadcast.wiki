1. 进入房间（ws://8.210.195.192:9504?token=a90398e116e5fc9dc48e7dccd27676c6&roomId=2）

 请求方式： POST
 是否登陆： true
 请求参数：
 参数名称    是否必填	参数说明
 token      Y           用户token
 roomId     Y           房间/比赛编号                 
返回结果 {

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
                    "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon"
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