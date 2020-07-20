1. 进入房间（ws://8.210.195.192:9504?token=a90398e116e5fc9dc48e7dccd27676c6&roomId=2）

 请求方式： POST
 是否登陆： true
 请求参数：
 参数名称    是否必填	参数说明
 token      Y           用户token
 roomId     Y           房间/比赛编号                 
返回结果 
 {
    "code": 200,
    "msg": "ok",
    "data": {
        "msgType": "info",
        "msgContent": 
          {
                "fd": 1,
                "mid": gnAwTOcZQerqgeH,
                "id": 2,
                "nickname": "etVII8",
                "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon",       
            },
         "uOnline": [
                {
                    "id": "2",
                    "nickname": "etVII8",
                    "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon",
                }
            ]
    }
 }

14. 获取用户评论列表（http://{{url}}/api/user/comment/getList）
 请求方式： POST
 是否登陆： true



 请求参数：
 参数名称    是否必填	是否加入验签	参数说明
 sign	     N	        N	        签名
 page        Y          Y               当前页
 size        Y          Y               每页数
 pid         N          Y               帖子id

返回结果
{
    "code": 200,
    "msg": "ok",
    "data": {
        "msgType": "info",
        "msgContent": 
          {
                "fd": 1,
                "mid": gnAwTOcZQerqgeH,
                "id": 2,
                "nickname": "etVII8",
                "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon",       
            },
         "uOnline": [
                {
                    "id": "2",
                    "nickname": "etVII8",
                    "photo": "https://www.gravatar.com/avatar/f2bd209433d35dc8b070b357b88c9120?s=120&d=identicon",
                }
            ]
    }
 }
