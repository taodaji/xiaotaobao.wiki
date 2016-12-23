## 收货地址

### 1 添加收货地址

|url|方法|说明|
|:---:|:--:|:--:|
|/address/save|POST|添加收货地址|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|provinceId|int|1|省|
|cityId|int|1||城市|
|countyId|int|0|区县|
|street|str|1|街道地址|
|consignee|str|1|联系人名字|
|phoneNumber|str|1|电话|
|hotelName|str|1|酒店名称|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```

### 2 修改收货地址

|url|方法|说明|
|:---:|:--:|:--:|
|/address/update|PUT|修改收货地址|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|addressId|int|1|地址id|
|provinceId|int|0|省|
|cityId|int|0|城市|
|countyId|int|0|区县|
|street|str|0|街道地址|
|consignee|str|0|联系人名字|
|phoneNumber|str|0|电话|
|hotelName|str|1|酒店名称|

#### 返回值
```js
{
    "err": 0,
    "msg": "empty site id"
}
```

### 3 删除收货地址

|url|方法|说明|
|:---:|:--:|:--:|
|/address/delete/:addressId|GET|删除收货地址|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|addressId|int|1|地址id|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```

### 4 认证通过的收获地址

|url|方法|说明|
|:---:|:--:|:--:|
|/address/list/certified|GET|认证通过的收获地址|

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
	"data": [{
		"addressId": 10,
		"createTime": "2016-03-31 10:51",
		"updateTime": "2016-03-31 10:48",
		"consignee": "Charles",
		"phoneNumber": "17701618907",
		"provinceId": 13,
		"provinceName": "湖北",
		"cityId": 193,
		"cityName": "襄樊",
		"countyId": 1610,
		"countyName": "襄城区",
		"street": "24213213",
		"customerId": 215,
		"hotelBoss": "刘行",
                "isActive":1,
		"hotelName": "珍珠港"
	}]
}
```
### 5 待认证的收货地址

|url|方法|说明|
|:---:|:--:|:--:|
|/address/list/uncertified|GET|待认证的收货地址|

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|pn|int|1|页数|
|ps|int|1|条数|

#### 返回值
```js
{
	"err": 0,
	"msg": "success",
	"data": [{
		"addressId": 10,
		"createTime": "2016-03-31 10:51",
		"updateTime": "2016-03-31 10:48",
		"consignee": "Charles",
		"phoneNumber": "17701618907",
		"provinceId": 13,
		"provinceName": "湖北",
		"cityId": 193,
		"cityName": "襄樊",
		"countyId": 1610,
		"countyName": "襄城区",
		"street": "24213213",
		"customerId": 215,
		"hotelBoss": "刘行",
                "isActive":0,
		"hotelName": "珍珠港"
	}]
}
```
### 6 酒店地址认证

|url|方法|说明|
|:---:|:--:|:--:|
|/address/doCertificate/:addressId|GET|酒店地址认证|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|addressId|int|1|地址id|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 7 地址详情

|url|方法|说明|
|:---:|:--:|:--:|
|/address/findOne/:addressId/:isActive|GET|地址详情|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|

#### 返回值
```js
{
	"err": 0,
	"msg": ""
	"data": {
		"addressId": 10,
		"createTime": "2016-03-31 10:51",
		"updateTime": "2016-03-31 10:48",
		"consignee": "Charles",
		"phoneNumber": "17701618907",
		"provinceId": 13,
		"provinceName": "湖北",
		"cityId": 193,
		"cityName": "襄樊",
		"countyId": 1610,
		"countyName": "襄城区",
		"street": "24213213",
		"customerId": 215,
		"hotelBoss": "刘行",
		"hotelName": "珍珠港"
	}
}
```

### 8 当前用户所有地址列表

|url|方法|说明|
|:---:|:--:|:--:|
|/address/list/all|GET|地址列表|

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
	"data": [{
		"addressId": 10,
		"createTime": "2016-03-31 10:51",
		"updateTime": "2016-03-31 10:48",
		"consignee": "Charles",
		"phoneNumber": "17701618907",
		"provinceId": 13,
		"provinceName": "湖北",
		"cityId": 193,
		"cityName": "襄樊",
		"countyId": 1610,
		"countyName": "襄城区",
		"street": "24213213",
		"customerId": 215,
		"hotelBoss": "刘行",
                "isActive":1,
		"hotelName": "珍珠港"
	}]
}
```