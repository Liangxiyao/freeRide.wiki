## <a name="freeRideDetail">顺风车订单详情(/freeRide/detail)</a>
### 1.描述
获取顺风车订单详细信息
### 2.Get请求
http://{host}/freeRide/detail

名称 | 类型 | 是否必选 |描述
---|---|---|---
id|int|必填|订单ID
### 3.HTTP返回业务结果
名称 | 类型 | 是否必选 |描述
---|---|---|---
code|	int|	是|	为0代表成功
message|string|	是|	描述
res| object| 是 | 响应结果

### 4.示例报文
```
{
    "code": 0,
    "message": "success",
    "res": {
        "addressType": 2,
        "createTime": "2019-05-04 22:49:10",
        "createUser": 1,
        "destination": "三门峡",
        "id": 1,
        "mark": "123",
        "mobile": "18601380221",
        "orderStatus": 1,
        "orderType": 1,
        "seatCount": 4,
        "startPlace": "北京",
        "startTime": "2019-05-04 22:11:00"
    }
}
```