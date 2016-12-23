##  市场

### 1 获取市场列表

|url|方法|说明|
|:---:|:--:|:--:|
|/market/|GET|授权，支持wechat|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|regionId|int|0|省份|
|cityId|int|0|城市|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
		"regionId":1,
		"cityId":10,
		"market":[{
			"marketId":1,
			"marketName":"XXX批发市场"
		}]
	}
}
```


### 2 获取市场中商铺列表

|url|方法|说明|
|:---:|:--:|:--:|
|/market/store|GET|获取市场商铺|

#### API URL
[/store/store/find]()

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
		"list": [  // [StoreInfo]
            {
                "store": 1,
                "site": 1,
                "groupId":1,
                "siteName": "商圈名称",
                "code": "mystore",
                "name": "斐讯数码商店",
                "contactName": "联系人姓名",
                "isActive": 0,
                "createTime": 123123123123,
				"extraFields":{ //[Object]
					//"logoImageUrl":"www.baidu.image.png"
				}
            }
        ]
    }
}
```

### 3 创建市场

|url|方法|说明|
|:---:|:--:|:--:|
|/market/create|POST|创建市场|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|name|string|1|市场名称|
|address|string|1|市场地址|
|provinceId|int|1|省区域ID|
|provinceName|string|1|省名称|
|cityId|int|1|市区域ID|
|cityName|string|1|市名称|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
      "name": "John",
      "address": "襄阳处理中心",
      "province_id": 3,
      "province_name": "安徽",
      "city_id": 36,
      "city_name": "安庆",
      "entityId": 2
    }
}
```
### 4 修改市场信息

|url|方法|说明|
|:---:|:--:|:--:|
|/market/update|PUT|修改市场信息|

#### 请求参数（name和address必须填一个）

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|marketId|int|1|市场记录ID|
|name|string|0|市场名称|
|address|string|0|市场地址|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```

### 5 查询所有的市场

|url|方法|说明|
|:---:|:--:|:--:|
|/market/findAll|GET|查询所有的市场|


#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": [{
      "entityId": "1",
      "name": "John",
      "address": "襄阳处理中心",
      "province_id": 3,
      "province_name": "安徽",
      "city_id": 36,
      "city_name": "安庆"
    },{
      "entityId": "2",
      "name": "John",
      "address": "襄阳处理中心",
      "province_id": 3,
      "province_name": "安徽",
      "city_id": 36,
      "city_name": "安庆"
    }]
}
```

### 6 根据区域查询市场

|url|方法|说明|
|:---:|:--:|:--:|
|/market/findListByRegion|GET|根据区域查询市场|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|provinceId|int|1|省区域ID|
|cityId|int|1|市区域ID|
|type|int|1|查找类型（值为1时查询所有，为2查询绑定为3查询未绑定）|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": [{
      "entityId": "1",
      "name": "John",
      "address": "襄阳处理中心",
      "province_id": 3,
      "province_name": "安徽",
      "city_id": 36,
      "city_name": "安庆"
    },{
      "entityId": "2",
      "name": "John",
      "address": "襄阳处理中心",
      "province_id": 3,
      "province_name": "安徽",
      "city_id": 36,
      "city_name": "安庆"
    }]
}
```

### 7 根据市场ID查询一个市场

|url|方法|说明|
|:---:|:--:|:--:|
|/market/findOne/:id|GET|根据市场ID查询一个市场|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|id|int|1|市场ID|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
      "entityId": 1,
      "name": "John",
      "address": "襄阳处理中心",
      "province_id": 3,
      "province_name": "安徽",
      "city_id": 36,
      "city_name": "安庆"
    }
}
```
### 8 根据区域检查市场名称是否重复

|url|方法|说明|
|:---:|:--:|:--:|
|/market/checkNameWithRegion|GET|验重|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|marketName|string|1|市场名称|
|provinceId|int|1|省区域ID|
|cityId|int|1|市区域ID|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": []
}
```

### 9 根据市场记录ID查询市场下的所有店铺信息

|url|方法|说明|
|:---:|:--:|:--:|
|/market/:marketId/stores|GET|验重|


#### 返回值
```js
{
  "msg": "success",
  "data": [
    {
      "code": "Charles5",
      "contactName": "",
      "createTime": 1457339888000,
      "groupId": 346,
      "isActive": 1,
      "name": "Hilton5",
      "site": 73,
      "siteName": "小淘宝",
      "store": 346,
      "logoImageUrl": ""
    },
    {
      "code": "Charles4",
      "contactName": "",
      "createTime": 1457337113000,
      "groupId": 345,
      "isActive": 1,
      "name": "Hilton4",
      "site": 73,
      "siteName": "小淘宝",
      "store": 345,
      "logoImageUrl": ""
    }
  ],
  "err": 0
}
```

### 10 根据市场Id查询商品列表

|url|方法|说明|
|:---:|:--:|:--:|
|/market/:marketId/products|GET|获取商品列表|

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
	"total": 78,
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