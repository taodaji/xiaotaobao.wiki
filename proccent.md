### 1 处理中心账户名验重

|url|方法|说明|
|:---:|:--:|:--:|
|/proccent/checkAccount/:account |GET|处理中心账户名验重|


#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 2 处理中心名称验重

|url|方法|说明|
|:---:|:--:|:--:|
|/proccent/checkCenterName/:centerName|GET|处理中心名称验重|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 3 注册处理中心

|url|方法|说明|
|:---:|:--:|:--:|
|/proccent/register|POST|注册处理中心|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|username|string|1|处理中心用户名|
|password|string|1|登录密码|
|phoneNumber|string|1|处理中心电话号码|
|realname|string|1|真实姓名|
|centerName|string|1|处理中心名称|
|provinceId|int|1|省区域ID|
|provinceName|string|1|省名称|
|cityId|int|1|市区域ID|
|cityName|string|1|市名称|
|marketIds|string|1|市场IDs（用半角逗号隔开）|
|remarks|string|1|备注|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 4 处理中心子账号注册

|url|方法|说明|
|:---:|:--:|:--:|
|/proccent/subUser/create|POST|处理中心子账号注册|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|parentId|int|1|子帐号的父处理中心用户ID|
|subAccountNo|str|1|子帐号的用户名|
|subPassword|str|1|子帐号的密码|
|remarks|id|1|子帐号的父处理中心用户ID|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 5 处理中心登录

|url|方法|说明|
|:---:|:--:|:--:|
|/proccent/login|POST|处理中心登录|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|account|str|1|处理中心用户名称|
|password|str|1|处理中心用户密码|
|uniqueId|str|1|微信中是unionId,IOS和Android中是deviceId|
|pushToken|str|1|推送token|
|sourceType|str|1|手机来源类型:wechat,ios,android|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
		"id": 2,
		"createTime": "2016-03-21 15:11",
		"updateTime": "2016-03-21 15:11",
		"status": 0,
		"username": "Charles",
		"password": "96e79218965eb72c92a549dd5a330112",
		"phoneNumber": "17701618907",
		"realname": "胡斌",
		"centerName": "襄阳处理中心",
		"provinceId": 3,
		"provinceName": "安徽",
		"cityId": 36,
		"cityName": "安庆",
		"markCode": "27198570ef3411e5a0d3932413dc5176_Charles",
		"flag": 1,
		"remarks": null,
		"userType": 2,
		"marketIds": "1,2",
		"marketNames": "东大胡同12,花鸟市场"
    }
}
```

### 6 处理中心用户修改密码

|url|方法|说明|
|:---:|:--:|:--:|
|/proccent/password/modify|PUT|处理中心用户修改密码|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|uniqueId|str|1|微信中是unionId,IOS和Android中是deviceId|
|account|str|1|处理中心账户|
|oldPassword|str|1|处理中心旧密码|
|newPassword|str|1|处理中心新密码|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 7 修改真实姓名或手机号信息

|url|方法|说明|
|:---:|:--:|:--:|
|/proccent/update|PUT|修改真实姓名或手机号信息|

#### 请求参数（name和address必须填一个）

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|proccentId|int|1|ID|
|realname|string|0|名称|
|phoneNumber|string|0|号码|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 8 获取处理中心管理列表

|url|方法|说明|
|:---:|:--:|:--:|
|/proccent/findList|GET|获取处理中心管理列表|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": [{
      "createTime": "2016-03-21T07:11:38.000Z",
      "updateTime": "2016-03-21T07:11:38.000Z",
      "status": 0,
      "username": "Charles",
      "password": "96e79218965eb72c92a549dd5a330112",
      "phoneNumber": "17701618907",
      "realname": "胡斌",
      "centerName": "襄阳处理中心",
      "provinceId": 3,
      "provinceName": "安徽",
      "cityId": 36,
      "cityName": "安庆",
      "markCode": "27198570ef3411e5a0d3932413dc5176",
      "flag": 1,
      "remarks": null,
      "id": 2,
      "marketIds": "1,2,3",
      "marketNames": "东大胡同,花鸟市场,青鸟飞鱼"
    }]
}
```
### 9 根据处理中心ID查出一条处理中心信息

|url|方法|说明|
|:---:|:--:|:--:|
|/proccent/findOne/:id|GET|根据记录ID查询|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
      "createTime": "2016-03-21T07:11:38.000Z",
      "updateTime": "2016-03-21T07:11:38.000Z",
      "status": 0,
      "username": "Charles",
      "password": "96e79218965eb72c92a549dd5a330112",
      "phoneNumber": "17701618907",
      "realname": "胡斌",
      "centerName": "襄阳处理中心",
      "provinceId": 3,
      "provinceName": "安徽",
      "cityId": 36,
      "cityName": "安庆",
      "markCode": "27198570ef3411e5a0d3932413dc5176",
      "flag": 1,
      "remarks": null,
      "id": 2,
      "marketIds": "1,2,3",
      "marketNames": "东大胡同,花鸟市场,青鸟飞鱼"
    }
}
```

### 10 处理中心的子用户列表

|url|方法|说明|
|:---:|:--:|:--:|
|/proccent/subUser/list/:markCode|GET|处理中心的子用户列表|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|markCode|str|1|处理中心的标志码|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": [{
		"createTime": "2016-03-21T07:11:38.000Z",
		"updateTime": "2016-03-21T07:11:38.000Z",
		"status": 0,
		"username": "Hello3",
		"password": "96e79218965eb72c92a549dd5a330112",
		"phoneNumber": "17701618907",
		"realname": "胡斌",
		"centerName": "襄阳处理中心",
		"provinceId": 3,
		"provinceName": "安徽",
		"cityId": 36,
		"cityName": "安庆",
		"markCode": "27198570ef3411e5a0d3932413dc5176",
		"flag": 2,
		"remarks": "WGR HERH",
		"id": 3
    }]
}
```
### 11 批量删除管理中心子用户

|url|方法|说明|
|:---:|:--:|:--:|
|/proccent/subUser/delete/:subUserIds|GET|批量删除管理中心子用户|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|subUserIds|str|1|处理中心IDs(多个ID用半角逗号隔开)|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
