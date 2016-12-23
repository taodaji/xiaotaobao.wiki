
### 购物车

### 1 添加商品到购物车

|url|方法|说明|
|:---:|:--:|:--:|
|/cart/add|post|添加商品到购物车|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|storeId|int|0|店铺ID|
|productId|int|1|商品ID|
|qty|int|1|商品数量|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 2 查询购物车信息

|url|方法|说明|
|:---:|:--:|:--:|
|/cart/find|get|查询购物车|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|productIds|str|0|商品ids(多个用半角逗号隔开)|
#### 返回值
```js
{
	"err": 0,
	"msg": "success",
	"data": {
		"totalCost": 30,//购物车的总价
		"totalQty": 1,//购物车商品数量总计
		"quoteId": 413,//购物车ID
		"selectedIds": "738",//购物车所有商品的ID汇总
		"mapping": {//购物车中productId和itemId的映射
			"738": 1016
		},
		"storeItems": [{
			"storeId": 272,
			"storeName": "哈哈",
			"totalCost": 30,
			"totalQty": 1
			"items": [{
				"description": "",
				"imageUrl": "http://ecimg.oss-cn-hangzhou.aliyuncs.com/160428111726675e9fe8.jpeg",
				"itemId": 1016,
				"name": "猪尾巴",
				"price": 30,
				"productId": 738,
				"productType": "simple",
				"qty": 1,
				"siteId": 0,
				"sku": "xtb_1461813448287",
				"sonProductId": 0,
				"status": 1,
				"storeCode": "haha",
				"storeId": 272,
				"storeName": "哈哈",
				"totalCost": 30
			}]
		}]
	}
}
```
### 3 修改购物车中的某个商品

|url|方法|说明|
|:---:|:--:|:--:|
|/cart/update|post|修改购物车中的某个商品|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|storeId|int|0|店铺ID|
|productId|int|1|商品ID|
|quoteId|int|1|购物车ID|
|itemId|int|1|商品在购物车的ID|
|qty|int|1|商品数量|
#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 4 删除购物车中的某个商品

|url|方法|说明|
|:---:|:--:|:--:|
|/cart/:quoteId/delete/:itemIds |get|删除购物车中的某个商品|

#### 请求参数


#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
