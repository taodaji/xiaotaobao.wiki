## 直接下单

### 1 获取采购模板数据

|url|方法|说明|
|:---:|:--:|:--:|
|/commodity/category/list|GET|获取采购模板数据|

#### 返回值
```js
{
	"err": 0,
	"data":[{
		"id": 1,
		"categoryId": 14,
		"name": "姜",
		"unit": "斤"
		},{
		"id": 2,
		"categoryId": 14,
		"name": "蒜米",
		"unit": "斤"
	}],
	"msg": "success"
}
```

### 2 匹配商品ID的店铺商品明细

|url|方法|说明|
|:---:|:--:|:--:|
|/commodity/:commodityIds/products|GET|匹配商品ID的店铺商品明细|

#### 请求参数

|参数名|类型|必须(1是/0否)|说明|
|:---:|:--:|:--:|:--:|
|commodityId|int|1|商品名称ID|

#### 返回值
```js
{
	"err": 0,
	"msg": "success"
	"data": [{
			"commodityId": 23,
			"items": []
		}, {
			"commodityId": 32,
			"items": [{
				"commodityId": 32,
				"lableText": "风生水起-0.2",
				"price": 0.2,
				"productId": 6,
				"storeId": 3,
				"storeName": "风生水起"
		}]
	}]
}
```

### 3 根据商品分类查询对应的商品名称

|url|方法|说明|
|:---:|:--:|:--:|
|/commodity/:categoryId/list|GET|根据商品分类查询对应的商品名称|

#### 请求参数

|参数名|类型|必须(1是/0否)|说明|
|:---:|:--:|:--:|:--:|
|categoryId |int|1|商品分类ID|

#### 返回值
```js
{
"err": 0,
"msg": "success"
"data": [{
		"categoryId": 10,
		"id": 23,
		"name": "娃娃菜",
		"unit": "斤"
	} ,{
		"categoryId": 10,
		"id": 24,
		"name": "油麦菜",
		"unit": "斤"
	}]
}
```

### 4 根据商品分类查询对应的有店铺销售的商品名称

|url|方法|说明|
|:---:|:--:|:--:|
|/commodity/:categoryId/onSaleList|GET|根据商品分类查询对应的有店铺销售的商品名称|

#### 请求参数

|参数名|类型|必须(1是/0否)|说明|
|:---:|:--:|:--:|:--:|
|categoryId |int|1|商品分类ID|

#### 返回值
```js
{
"err": 0,
"msg": "success"
"data": [{
		"categoryId": 10,
		"id": 23,
		"name": "娃娃菜",
		"unit": "斤"
	} ,{
		"categoryId": 10,
		"id": 24,
		"name": "油麦菜",
		"unit": "斤"
	}]
}
```
### 5 修改商品标签属性

|url|方法|说明|
|:---:|:--:|:--:|
|/commodity/update|PUT|修改商品标签|

#### 请求参数

|参数名|类型|必须(1是/0否)|说明|
|:---:|:--:|:--:|:--:|
|commodityId |int|1|商品分类ID|
|options |str|1|可选数量|
|unit |str|1|单位|
|sortIndex |str|1|顺序|

#### 返回值
```js
{
"err": 0,
"msg": "success"
"data": 
}
```

### 6 下订单

|url|方法|说明|
|:---:|:--:|:--:|
|/purchase/quickToOrder|POST|下订单|

#### 请求参数

|参数名|类型|必须(1是/0否)|说明|
|:---:|:--:|:--:|:--:|
|userId|int|1|用户ID|
|items|str|1|订单明细（productId-qty,productId-qty,productId-qty）|
|consignee|str|1|收货人|
|contactPhone|str|1|收货人联系号码|
|addressId|str|1|收货人联系地址ID|
|addressInfo|str|1|收货人联系地址详细|
|paymentCode|str|1|支付方式：支付宝支付：alipay_payment，微信支付：wechat_payment|

#### 返回值
```js
{
	"err": 0,
	"data": {},
	"msg": "success"
}
```

### 7 获取快速下单订单列表

|url|方法|说明|
|:---:|:--:|:--:|
|/purchase/findPendingOrderList|GET|获取快速下单订单列表|

#### 返回值
```js
{
	"err": 0,
	"msg": "success"
	"data": {
        "commodityIds": "23,32",
        "commodityNames": "娃娃菜,包菜",
        "commodityTotal": 2,
        "orders": [
            {
                "addressId": 1,
                "addressInfo": "湖北 襄阳 襄城区 东大街99号",
                "consignee": "东方小白",
                "contactPhone": "18845155600",
                "customerId": 1,
                "id": 1,
                "items": [
                    {
                        "commodityId": 23,
                        "id": 1,
                        "name": "娃娃菜",
                        "orderId": 1,
                        "qty": 9,
                        "unit": "斤"
                    },
                    {
                        "commodityId": 32,
                        "id": 2,
                        "name": "包菜",
                        "orderId": 1,
                        "qty": 7,
                        "unit": "斤"
                    }
                ],
                "serialNumber": "FD123124124"
            }
        ],
        "weightInfo": "9,7",
        "weightTotal": 16
    }
}
```

### 8 获取提交采购前的订单处理信息

|url|方法|说明|
|:---:|:--:|:--:|
|/purchase/getOrderInfoToPurchase/orderIds|GET|获取提交采购前的订单处理信息|

#### 请求参数

|参数名|类型|必须(1是/0否)|说明|
|:---:|:--:|:--:|:--:|
|orderIds|str|1|订单ID（多个订单用半角逗号隔开）|

#### 返回值
```js
{
    "data": [
        {
            "buyers": [
                {
                    "addressId": 1,
                    "commodityId": 23,
                    "commodityName": "娃娃菜",
                    "customerId": 1,
                    "qty": 9,
                    "unit": "斤"
                },
                {
                    "addressId": 1,
                    "commodityId": 23,
                    "commodityName": "娃娃菜",
                    "customerId": 1,
                    "qty": 10,
                    "unit": "斤"
                }
            ],
            "commodityId": 23,
            "commodityName": "娃娃菜(斤)",
            "commodityTotal": 19,
            "stores": [
                {
                    "commodityId": 23,
                    "lableText": "风生水起-12",
                    "price": 12,
                    "productId": 8,
                    "storeId": 3,
                    "storeName": "风生水起"
                },
                {
                    "commodityId": 23,
                    "lableText": "风生水起-1.2",
                    "price": 1.2,
                    "productId": 7,
                    "storeId": 3,
                    "storeName": "风生水起"
                }
            ]
        }
    ],
    "err": 0,
    "msg": "success"
}
```
### 9 查询某用户的快速下单订单列表

|url|方法|说明|
|:---:|:--:|:--:|
|/purchase/findHotelOrderList|GET|查询某用户的快速下单订单列表|

#### 返回值
```js
{
    "data": [
        {
            "addressId": 2,
            "addressInfo": "湖北 襄阳 襄城区 东大街99号",
            "consignee": "东方小白",
            "contactPhone": "18845155600",
            "customerId": 1,
            "id": 17,
            "items": [
                {
                    "commodityId": 23,
                    "id": 43,
                    "name": "娃娃菜",
                    "orderId": 17,
                    "qty": 1,
                    "unit": "斤"
                },
                {
                    "commodityId": 32,
                    "id": 44,
                    "name": "包菜",
                    "orderId": 17,
                    "qty": 1,
                    "unit": "斤"
                }
            ],
            "serialNumber": null
        }
    ],
    "err": 0,
    "msg": "success"
}
```
### 10 提交采购

|url|方法|说明|
|:---:|:--:|:--:|
|/purchase/doPurchase|GET|提交采购|

#### 返回值
```js
{
	"err": 0,
	"data": true,
	"msg": "success"
}
