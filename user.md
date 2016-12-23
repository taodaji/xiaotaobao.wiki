## 用户

### 1 授权

|url|方法|说明|
|:---:|:--:|:--:|
|/user/:platform/auth|GET|授权，支持wechat|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|code    |int   |1|微信获得auth_token的code|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
    }
}
```

### 2 完善个人信息（注册店铺）

|url|方法|说明|
|:---:|:--:|:--:|
|/user/:platform|POST|完善个人信息（注册店铺），支持wechat|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|phone    |str   |1|手机号|
|storeName    |str   |1|店铺名字|

#### 错误码
|错误号|说明|
|:---:|:--|
|1001|已经注册|
|1002|手机号不合法|
|1003|店铺名字不合法|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
    }
}
```

### 3 用户信息

|url|方法|说明|
|:---:|:--:|:--:|
|/user/|GET|用户信息|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "nickname":"zenk",
        "headimgurl": "http://wx.qlogo.cn/mmopen/NiaKIa1qo2YdcWoYb9Hh1c5IIBh90S9uicGJ6zAJGxU1qfLKu7wiaFjLaD6PcqckDNF5c848uFR1S0dahlogQvmTw/0",
        "appid":"wx285b2a86c00a1a90",
        "phone":"13524789088",
        "country": "中国",
        "province":"上海",
        "city":"上海",
        "store":1,
        "storeName":"店铺名字"
    }
}
```
### 4 用户注销

|url|方法|说明|
|:---:|:--:|:--:|
|/user/logout/:uniqueId|GET|用户信息|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|uniqueId|str|1|微信中是unionId,IOS和Android中是deviceId|
#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```