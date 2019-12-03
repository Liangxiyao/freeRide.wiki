## <a name="userLogin">更新用户信息(/user/update)</a>
### 1.描述
更新用户信息
### 2.Get请求
http://{host}/user/info

名称 | 类型 | 是否必选 |描述
---|---|---|---
token|string|必填|用户token
nickName|string|必填|昵称
headUrl|string|必填|头像地址
mobile|string|必填|手机号
### 3.HTTP返回业务结果
名称 | 类型 | 是否必选 |描述
---|---|---|---
code|	int|	是|	为0代表成功
message|string|	是|	描述
res| object| 是 | 响应结果

### 4.示例报文
```

```