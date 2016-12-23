### 1 根据店铺id获取卖家商品列表

|url|方法|说明|
|:---:|:--:|:--:|
|/store/:storeId/products|GET|获取商品列表|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|pn|int|0|第几页|
|ps|int|0|获取的数量|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
    	"total": 2,
      	"items": [{
      		"createTime": 1464761467000,
			"id": 12,
			"image": "http://ecimg.oss-cn-hangzhou.aliyuncs.com/160601141106e696e7a1.jpeg",
			"name": "瓜",
			"price": 45,
			"qrCodeId": "3cfcd3f4-e40c-11e5-94f8-a0999b04e4c7"
			"qtyInCart": 2,
			"stock": 999997,
			"store": 3,
			"storeName": "湘北丫丫叻",
			"unit": "箱"      
     	}]
    }
}
```
### 2 卖家根据名称搜索商品

|url|方法|说明|
|:---:|:--:|:--:|
|/store/:storeId/products/search|GET|卖家根据名称搜索商品|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|pn|int|0|第几页|
|ps|int|0|获取的数量|
|name|int|0|输入的商品名称|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
    	"total": 2,
      	"items": [{
      		"createTime": 1464761467000,
			"id": 12,
			"image": "http://ecimg.oss-cn-hangzhou.aliyuncs.com/160601141106e696e7a1.jpeg",
			"name": "瓜",
			"price": 45,
			"qrCodeId": "3cfcd3f4-e40c-11e5-94f8-a0999b04e4c7"
			"qtyInCart": 2,
			"stock": 999997,
			"store": 3,
			"storeName": "湘北丫丫叻",
			"unit": "箱"      
     	}]
    }
}
```
### 3 验证店铺名称存在

|url|方法|说明|
|:---:|:--:|:--:|
|/store/checkName/:name|GET|验证店铺名称存在|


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

### 4 验证批发商账号存在

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/checkAccount/:account|GET|验证批发商存在|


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

### 5 注册

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/register|POST|注册|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|account|str|1|用户名|
|password|str|1|密码|
|storeName|str|1|商铺名称|
|phoneNumber|str|1|手机号|
|realname|str|1|真实姓名|
|marketId|int|1|所属市场|


#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 6 注册子用户

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/subUser/create|POST|注册|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|parentId|int|1|父用户ID|
|subAccountNo|str|1|用户名|
|subPassword|str|1|密码|
|remarks|str|0|备注|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```

### 7 批发商登录

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/login|POST|批发商登录|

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
        "entityId":1,
        "accountCode":"loveyou",
        "token": "72886A2375512B",
        "createTime": 23749836563756,
        "expireTime": 23417643433323,
        "firstname":"sam",
        "lastname":"jhon",
        "email":"123@qq.com",
        "phone":"15825256366",
        "weixin":"15825256366",
        "qq":"15825256366",
        "groupCode":"注册用户",
        "createdAt":"2015-02-06 02:20:27",
        "siteName":"斐讯电子商城",
        "source":0,//0:注册用户
        "store":2,
        "isActive":0,
        "nickName":"昵称",
        "enterpriseCode":"tuancan-001",
        "lastActive":"2015-02-06 02:20:27从192.168.1.2",
        "lastLoginTime":"2015-02-06 02:20:27"
    }  
}
```

### 8 获取市场商铺

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/getStore|GET|获取市场商铺|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|marketId|int|1|所属市场|


#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
		store:[{
            "store": 1,
            "site": 1,
            "code": "testcode",
            "rootCategory": 1,
            "name": "斐讯数码商店",
            "isActive": 1,
            "url": "http://www.hello.com?site=234234" //
        }]
    }
}
```

### 9 根据ID查询一条信息

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/findOne/:id|GET|根据ID查询一条信息|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|id|int|1|批发商ID|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
		"entityId": 356,
		"createTime": "2015-12-23 10:30",
		"accountNo": "ceshi1234",
		"phoneNumber": "18656004515",
		"realname": "呵呵",
		"site": 73,
		"store": 202,
		"storeName": "",
		"storePics": "http://ecimg.oss-cn-hangzhou.aliyuncs.com/160315154928c4439b01.jpeg",
		"storeAddr": "东大街234号",
		"isActive": 1,
		"markCode": "",
		"userType": 1
    }
}
```
### 10 获取认证的批发商用户

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/pageList/certified|GET|获取认证的批发商用户|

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
		"items": [{
			"entityId": 356,
			"createTime": "2015-12-23 10:30",
			"accountNo": "ceshi1234",
			"username": "13524028153",
			"phoneNumber": "18656004515",
			"realname": "呵呵",
			"site": 73,
			"store": 202,
			"storeName": "",
			"storePics": "http://ecimg.oss-cn-hangzhou.aliyuncs.com/160315154928c4439b01.jpeg",
			"storeAddr": "东大街234号",
			"isActive": 1,
			"markCode": "",
			"userType": 1
		}]
    }
}
```
### 11 获取待认证的批发商用户

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/pageList/notCertified|GET|获取待认证的批发商用户|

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
		"items": [{
			"entityId": 356,
			"createTime": "2015-12-23 10:30",
			"accountNo": "ceshi1234",
			"username": "13524028153",
			"phoneNumber": "18656004515",
			"realname": "呵呵",
			"site": 73,
			"store": 202,
			"storeName": "",
			"storePics": "http://ecimg.oss-cn-hangzhou.aliyuncs.com/160315154928c4439b01.jpeg",
			"storeAddr": "东大街234号",
			"isActive": 1,
			"markCode": "",
			"userType": 1
		}]
    }
}
```
### 12 注册的批发商用户通过认证

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/doCertificate/:id/:storeId|GET|注册的批发商用户通过认证|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 13 批发商获取子用户列表

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/subUser/list/:markCode|GET|批发商获取子用户列表|

#### 请求参数

|参数名|类型|必须(1是/0否)|说明|
|:------:|:------:|:------:|:------:|
|markCode|str|1|标识符|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
		"entityId": 389,
		"createTime": "2016-03-18 11:45",
		"accountNo": "CharlesSub",
		"phoneNumber": "",
		"realname": "",
		"site": 73,
		"store": 214,
		"storeName": "东北人家",
		"storePics": "http://ecimg.oss-cn-hangzhou.aliyuncs.com/160315154928c4439b01.jpeg",
		"storeAddr": "东大街234号",
		"isActive": 1,
		"markCode": "1f364110ecbe11e5a838a0999b04e4c7_Charles",
		"userType": 1
    }
}
```

### 14 批量删除批发商子用户

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/subUser/delete/:subUserIds|GET|批量删除批发商子用户|

#### 请求参数

|参数名|类型|必须(1是/0否)|说明|
|:------:|:------:|:------:|:------:|
|subUserIds|str|1|子用户IDs(多个ID用半角逗号隔开)|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 15 更新密码

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/password/modify|PUT|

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
### 16 修改店铺名称或电话号码

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/update|PUT|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|entityId    |str   |1|id|
|phoneNumber    |str   |0|电话号码|
|storeName    |str   |0|批发商名称|
|realname    |str   |0|真实名称|
|storePics    |str   |0|多个店铺照片以英文逗号隔开|
#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {  
    }  
}
```

### 17 批发商销售金额等信息

|url|方法|说明|
|:---:|:--:|:--:|
|/supplier/storeFund/statistics|GET|

#### 返回值
```js
{
    "err": 0,
    "msg": "success", 
      "data":{
        "allAttentions": 0,
        "allPendingOrder": 4,
        "extraField":{
            "balance":{
                "alipay_trade_finished": 0,//已结算金额
                "todayBalance": 0, //今日销售金额
                "alipay_trade_success": 0 //待结算金额
            }
        },
        "newAttention": 0,
        "pendingOrder": 0
    }
}
```