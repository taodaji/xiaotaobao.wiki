##  酒店

### 1 验证酒店存在

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/checkAccount/:account|GET|验证酒店存在|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "exist":1 //0:不存在,1:已存在
    }
}
```

### 2 验证酒店名称存在

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/checkHotelName/:hotelName|GET|验证酒店名称存在|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
    }
}
```

### 3 酒店注册

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/register|POST|酒店注册|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|account|str|1|用户名|
|password|str|1|密码|
|realname|str|1|真实姓名|
|phoneNumber|str|1|手机号|
|hotelName|str|1|店铺名字|
|regionId|int|1|省|
|cityId|int|1|市|
|hotelAddress|int|1|详细地址|

#### 错误码
|错误号|说明|
|:---:|:--|
|1201|已经注册|
|1202|手机号不合法|
|1203|酒店名字不合法|
|1204|用户名不合法|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```

### 4 酒店登录

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/login|POST|酒店登录|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|uniqueId|str|1|微信中是unionId,IOS和Android中是deviceId|
|account|str|1|用户名|
|password|str|1|密码|
|pushToken|str|1|推送token|
|sourceType|str|1|手机来源类型:wechat,ios,android|

#### API路径 /customer/customer/login


#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {  
        "entityId": 274,
        "createTime": "2016-06-01 13:45",
        "username": "hotel_huanghou",
        "realname": "皇后",
        "hotelName": "皇后大道东",
        "phoneNumber": "13520418141",
        "provinceId": 13,
        "cityId": 193,
        "hotelAddress": "",
        "isActive": 1,
        "userType": 0,
        "markCode": "cb190460261211e6bcbe49a05e126e27_hotel_huanghou",
        "flag": 1,
        "remarks": ""
    }  
}
```
### 5 根据ID查询一条信息

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/findOne/:id|GET|根据ID查询一条信息|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|id|int|1|酒店用户ID|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
		"entityId": 172,
		"createTime": "2016-01-04 10:41",
		"accountNo": "Charles",
		"username": "希尔顿",
		"phoneNumber": "17701618907",
		"hotelName": "Hilton",
		"region": "湖北省-襄阳市",
		"address": "钻石大道968号上天商城3楼308",
		"isActive": 0,
		"userType": 1
    }
}
```
### 6 获取认证过的酒店用户

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/pageList/certified|GET|获取认证的酒店用户|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|pn|int|1|页数|
|ps|int|1|条数|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
		"pn": 1,
		"ps": 23,
		"total": 23,
		"data": [{
			"entityId": 172,
			"createTime": "2016-01-04 10:41",
			"accountNo": "Charles",
			"username": "希尔顿",
			"phoneNumber": "17701618907",
			"hotelName": "Hilton",
			"region": "湖北省-襄阳市",
			"address": "钻石大道968号上天商城3楼308",
			"isActive": 0,
			"userType": 1
		}]
    }
}
```
### 7 获取待认证的酒店用户

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/pageList/notCertified|GET|获取待认证的酒店用户|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|pn|int|1|页数|
|ps|int|1|条数|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
		"pn": 1,
		"ps": 23,
		"total": 23,
		"data": [{
			"entityId": 172,
			"createTime": "2016-01-04 10:41",
			"accountNo": "Charles",
			"username": "希尔顿",
			"phoneNumber": "17701618907",
			"hotelName": "Hilton",
			"region": "湖北省-襄阳市",
			"address": "钻石大道968号上天商城3楼308",
			"isActive": 0,
			"userType": 1
		}]
    }
}
```
### 8 注册过的酒店用户通过认证

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/doCertificate/:id|GET|认证酒店用户|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|id|int|1|酒店ID|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```

### 9 酒店删除

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/delete|GET|酒店删除|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|customerId|int|1|酒店ID|
|flag|int|1|酒店flag|
|markCode|str|1|酒店markCode|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 10 酒店子用户创建

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/subUser/create|POST|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|parentId    |int   |1|父ID|
|subAccountNo    |str   |1|子账户|
|subPassword    |str   |1|子账户密码|
|remarks    |str   |0|备注|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
    }
}
```

### 11 更新密码

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/password/modify|PUT|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|uniqueId    |str   |1||
|account    |str   |1|账户|
|oldPassword    |str   |1|旧密码|
|newPassword    |str   |1|新密码|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
    }
}
```
### 12 酒店子用户列表

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/subUser/list/:markCode|GET|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|markCode    |str   |1|

#### 返回值
```js
{
	"err": 0,
	"msg": "success",
	"data": [{  
		"entityId": 232,
		"createTime": "2016-05-10 10:59",
		"username": "hotel_201601_01",
		"realname": "",
		"hotelName": "海天盛筵",
		"phoneNumber": "13524028144",
		"provinceId": 13,
		"cityId": 193,
		"address": "地址未被编辑",
		"isActive": 1,
		"userType": 0,
		"markCode": "58221240f6f011e59983313c8667cd63_hotel_201601",
		"flag": 2,
		"remarks": "子帐号201601"
	}]  
}
```
### 13 批量删除酒店子用户

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/subUser/delete/:subUserIds|GET|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|subUserIds    |str   |1|子用户IDs(多个ID用半角逗号隔开)|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {  
    }  
}
```
### 14 修改酒店名称或电话号码或详细地址

|url|方法|说明|
|:---:|:--:|:--:|
|/customer/update|PUT|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|entityId    |str   |0|entityId|
|phoneNumber    |str   |0|电话号码|
|hotelName    |str   |0|酒店名称|
|hotelAddress    |str   |0|酒店详细地址|
|realname    |str   |0|真实姓名|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {  
    }  
}
```