## 平台相关

### 1 获取js sdk配置信息

|url|方法|说明|
|:---:|:--:|:--:|
|/platform/jssdkconfig|GET|获取js sdk配置信息|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|appid|str|0|appid|
|url|str|1|当前网页的URL，不包含#及其后面部分|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "timestamp": 1441093967,
        "nonceStr": "202036315881",
        "signature": "1dd865efadc84a5465f3e34d235b6511aac5122e",
        "appId": "wx285b2a86c00a1a90"
    }
}
```
### 2 平台登录

|url|方法|说明|
|:---:|:--:|:--:|
|/platform/login|POST|平台登录|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|uniqueId|str|1|微信中是unionId,IOS和Android中是deviceId|
|account|str|1|用户名|
|password|str|1|密码|
|pushToken|str|1|推送token|
|sourceType|str|1|手机来源类型:wechat,ios,android|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {  
        "id":1,
        "userType": 3,
        "username": "admin",
        "realname": "管理员",
        "phoneNumber": "default",
        "password": 999999
    }  
}
```