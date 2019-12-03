## <a name="freeRideList">顺风车订单列表(/freeRide/list)</a>
### 1.描述
获取首页顺风车订单列表
### 2.Get请求
http://{host}/freeRide/list

名称 | 类型 | 是否必选 |描述
---|---|---|---
type|int|选填|订单类型(0:全部,1:车找人,2:人找车)
start|string|选填|起始地
end|string|选填|目的地
### 3.HTTP返回业务结果
名称 | 类型 | 是否必选 |描述
---|---|---|---
code|	int|	是|	为0代表成功
message|string|	是|	描述
totalCount | int | 是 | 总数
hasNextPage | bool| 是 | 是否有下一页
items|	List<freeRide>|	是|	订单列表

### 4.示例报文
```
{
    "code": 0,
    "hasNextPage": false,
    "items": [
        {
            "addressType": 2,
            "createTime": "2019-05-05 04:31:37",
            "createUser": 1,
            "destination": "北京",
            "id": 2,
            "mark": "111111111111",
            "mobile": "18601380221",
            "orderStatus": 1,
            "orderType": 1,
            "seatCount": 2,
            "startPlace": "三门峡",
            "startTime": "2020-05-11 10:11:00"
        }
    ],
    "message": "",
    "totalCount": 1
}
```