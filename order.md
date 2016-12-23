## 订单

### 1 获取订单列表

|url|方法|说明|
|:---:|:--:|:--:|
|/order/pageList|GET|获取订单列表|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|owner|int|0|所有者，0-店铺，1-消费者|
|userType|int|1| 1表示批发商  其他值表示酒店|
|status|str|0|订单状态筛选,wait_buyer_confirm_goods-待收货，wait_seller_send_goods-待发货，wait_buyer_pay-待付款，trade_success-已付款，trade_finished-交易完成，trade_canceled-拒收货|
|from|str|0|2015-02-01 11:12:13|
|to|str|0|2015-02-01 11:12:13|
|returnFields|str|0|返回字段名称，用逗号分割，支持：productPrice-第一个商品的价格，productName-第一个商品名字,productImage-第一个商品主图,productType-第一个商品规格,productQty-商品总数量,productUnit-单位|
|pn|int|0|分页ID，默认为1|
|ps|int|0|每页显示数量，默认为10|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "total": 2,
        "orders": [
        {
            "orderId": 127302188,
            "orderNo": "7821637839173",
            "statusCode": "complete",
            "shipStatus":0, // 0 - no shipping, 1 - is shipping
            "statusLabel": "已完成",
            "customerName": "",
            "subtotalCost": 29.90,
            "shipCost": 5.00,
            "totalCost": 34.90,
            "createTime": 123768264000,
            "storeName": "供应商A",
            "updateTime": 123768264000
        }
        ]
    }
}
```

### 2 订单详情

|url|方法|说明|
|:---:|:--:|:--:|
|/order/findOne/:id|GET|获取订单列表|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|id|int|1|订单id|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "orderId": 127302188,
        "orderNo": "7821637839173",
        "statusCode": "complete",
        "statusLabel": "已完成",
        "customerId": 52361,
        "subtotalCost": 29.90,
        "shipCost": 5.00,
        "totalCost": 34.90,
        "itemCount": 1,
        "createTime": 123768264000,
        "updateTime": 123768264000,
        "items":[{
        	"amount": 1,
        	"discount": 0,
        	"image": "http://ecimg.oss-cn-hangzhou.aliyuncs.com/16030813374944e3193c.gif",
        	"itemId": 5331,
        	"name": "刘行你真好意思发，哎。。。。",
        	"price": 0.1,
        	"productId": 684,
        	"qrCodeId": "3cf2300a-e40c-11e5-abb4-a0999b04e4c7",
        	"realTotal": 0.1,
        	"returnedAmount": 0,
        	"sku": "xtb_1457415532568",
                "unit": "斤",
                "status":1,
        	"totalPrice": 0.1       
        }],
        "customer": {
            "name": "Zhang Kai",
            "phone": "13681356546",
            "email": "hello@gmail.com",
            "address": "上海浦东新区博霞路22号",
            "postcode": "201700",
            "message": ""
        },
        "shipinfo": [{
            "id":11,
            "address":"花果山水帘洞",
            "postcode":"123456",
            "receiver":"球球",
            "code": "zhongtong",
            "name": "中通快递",
            "trackNumber": "361966164643",
            "shipCost":1.1,
            "items": [{
                "product":"金箍棒",
                "sku":"1001",
                "price":1.01,
                "qty":1,
                "total":122.1
             }],
            "createAt":123456789,    // 运单创建时间
            "incrementId":"10000121"  // 运单号
        }],
        "storeinfo": { //[StoreInfo]
            "siteId": 213,
            "storeId": 12,
            "storeName": "店铺名称",
            "siteName": "商圈名陈"
        },
        "receiveAddrs" : [{ // 收货地址
            "name":"zhangsan",
            "postcode":"789456",
            "address":"zhangjiang",
            "hotelName":"酒店1",
            "telephone":"78945612"
        }],
        "history": [{ // 订单历史
            "createdAt":123,
            "comment":"WOW",
            "status":"待发货"
        }]
    }
}
```
### 3 根据二维码ID查询所属的订单

|url|方法|说明|
|:---:|:--:|:--:|
|/order/detail/findByQrCodeId|GET|根据二维码ID查询所属的订单|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|qrCodeId|str|1|二维码ID|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "orderId": 127302188,
        "orderNo": "7821637839173",
        "statusCode": "complete",
        "statusLabel": "已完成",
        "customerId": 52361,
        "subtotalCost": 29.90,
        "shipCost": 5.00,
        "totalCost": 34.90,
        "itemCount": 1,
        "createTime": 123768264000,
        "updateTime": 123768264000,
        "items":[{
        	"amount": 1,
        	"discount": 0,
        	"image": "http://ecimg.oss-cn-hangzhou.aliyuncs.com/16030813374944e3193c.gif",
        	"itemId": 5331,
        	"name": "刘行你真好意思发，哎。。。。",
        	"price": 0.1,
        	"productId": 684,
        	"qrCodeId": "3cf2300a-e40c-11e5-abb4-a0999b04e4c7",
        	"realTotal": 0.1,
        	"returnedAmount": 0,
        	"sku": "xtb_1457415532568",
                "unit": "斤",
                "status":1,
        	"totalPrice": 0.1       
        }],
        "customer": {
            "name": "Zhang Kai",
            "phone": "13681356546",
            "email": "hello@gmail.com",
            "address": "上海浦东新区博霞路22号",
            "postcode": "201700",
            "message": ""
        },
        "shipinfo": [{
            "id":11,
            "address":"花果山水帘洞",
            "postcode":"123456",
            "receiver":"球球",
            "code": "zhongtong",
            "name": "中通快递",
            "trackNumber": "361966164643",
            "shipCost":1.1,
            "items": [{
                "product":"金箍棒",
                "sku":"1001",
                "price":1.01,
                "qty":1,
                "total":122.1
             }],
            "createAt":123456789,    // 运单创建时间
            "incrementId":"10000121"  // 运单号
        }],
        "storeinfo": { //[StoreInfo]
            "siteId": 213,
            "storeId": 12,
            "storeName": "店铺名称",
            "siteName": "商圈名陈"
        },
        "receiveAddrs" : [{ // 收货地址
            "name":"zhangsan",
            "postcode":"789456",
            "address":"zhangjiang",
            "hotelName":"酒店1",
            "telephone":"78945612"
        }],
        "history": [{ // 订单历史
            "createdAt":123,
            "comment":"WOW",
            "status":"待发货"
        }]
    }
}
```

### 4 获取订单的outtradeNo

|url|方法|说明|
|:---:|:--:|:--:|
|/order/payment/getOutTradeNo/:orderId|GET|获取订单的outtradeNo|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
    data:"fjdsogje"      //outTradeNo
}
```

### 5 发货

|url|方法|说明|
|:---:|:--:|:--:|
|/order/:id/send|PUT|发货|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|id|long|1|订单id|
|carrier|str|0|快递公司code|
|companyName|str|0|快递公司名字|
|trackNo|str|0|快递单号|
|message|str|0|备注|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```

### 6 创建订单(小淘宝不是这个接口)

|url|方法|说明|
|:---:|:--:|:--:|
|/order/|POST|创建订单|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|store|int|1|店铺ID|
|storeName|str|1|店铺名称|
|productId|long|1|商品ID|
|count|int|1|数量|
|addressId|long|1|用户地址ID|
|shipMethod |str|0|运送方式|
|payMethod |str|0|支付方式|
|comment|str|0|用户留言|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 7 商品绑定二维码

|url|方法|说明|
|:---:|:--:|:--:|
|/order/item/bindQrCode|PUT|商品绑定二维码|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|storeId|int|1|店铺Id|
|orderItemId|int|1|订单商品|
|productId|int|1|商品ID|
|qrCodeId|str|1|二维码对应ID|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {}
}
```
### 8 检查二维码ID是否已使用

|url|方法|说明|
|:---:|:--:|:--:|
|/order/qcCode/check/:qrCodeId|GET|检查二维码是否已使用|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|qrCodeId|str|1|二维码对应ID|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": true
}
```

### 9 支付方式

|url|方法|说明|
|:---:|:--:|:--:|
|/order/paymethod|GET|支付方式|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "payments": [
            {
                "method":"货到付款",
                "code":"1"
            }
        ]
    }
}
```

### 10 微信预支付

|url|方法|说明|
|:---:|:--:|:--:|
|/order/:orderId/:orderNo/wxprepay|GET|支付方式|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|orderId|long|1|订单id|
|orderNo|str|1|订单编号|
|price|double|1|价格|
|appid|str|0|appid|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "orderPrice":12334,
        "payMethod":"wechat",
        "returnCode":"123",
        "msg":"hello, world",
        "data": {
            "appid":"货到付款",
            "timestamp":"18012344232",
            "noncestr":"qweqwefdsafdfcxv",
            "prepay_id":"123@12dfsafds",
            "sign_type":"abc",
            "pay_sign":"sign"
        }
    }
}
```

### 11 结算生成订单

|module|subModule|action|方法|说明|
|:---:|:---:|:---:|:--:|:--:|
|/order/toOrder|POST|结算生成订单|

#### API URL
[/order/cart/toOrder]()

#### 请求参数

|参数名 | 类型 |非空(1是/0否)| 默认值|说明 |
|:----:|:---:|:----------:|:---:|:---:|
|customerId|int|1||用户ID|
|quoteId|int|1||购物车Id|
|addressId|int|1||收货地址Id|
|ip|str|0||用户ip|
|paymentCode|str|1||支付方式|
|shippingAddressInfo|json|1||按商铺生成多个订单。商铺id、运送方式、用户留言[{"productStore":,"shippingMethodCode":,"customerNote":}]|
|productInfo|json|1||商品信息itemId、productId、qty、sonProductId|
|returnFields|str|0||返回字段名称，用逗号分割，支持：订单金额totalCost,创建日期createdAt,订单编号orderNo|
#### 返回值
```js
{
    "err": 0,
    "msg": "success",
	"data":{
		"extraField": { // [Object]   
        }
	}
}
```

### 12 获取订单的状态数据数量

|module|subModule|action|方法|说明|
|:---:|:---:|:---:|:--:|:--:|
|/order/number|GET|获取订单的状态数据数量|


#### 请求参数

|参数名 | 类型 |非空(1是/0否)| 默认值|说明 |
|:----:|:---:|:----------:|:---:|:---:|
|store|int|0||商铺ID 获取商铺的订单的状态数量|
|customerId|int|0||用户ID 获取用户的订单的状态数量|
#### 返回值
```js
{
    "err": 0,
    "msg": "success",
	"data":{
		"status":{
            "wait_seller_send_goods": 197, //待发货
            "trade_canceled": 3,  //已拒绝
            "trade_success": 44,  //待结算
            "wait_buyer_confirm_goods": 56,//待收货
            "trade_finished": 47,  //已完成
            "wait_buyer_pay":5  //待付款
            }
        }
	}
}
```
### 13 运送方式

|url|方法|说明|
|:---:|:--:|:--:|
|/order/shipmethod|GET|运送方式|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|addressId|int|1||收货地址Id|
#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "shippingMethods": [
            {
                "code":"freeshipping_freeshipping",
                "price":10.0,
                "freeCost":100.0,
                "title":"Free"
            }
        ]
    }
}
```
### 14 订单商品入库确定

|url|方法|说明|
|:---:|:--:|:--:|
|/order/item/warehouseInConfirm|GET|订单商品入库确定|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|orderItemId|int|1|订单商品ID|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 15 订单商品出库确定

|url|方法|说明|
|:---:|:--:|:--:|
|/order/item/warehouseOutConfirm|GET|订单商品出库确定|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|orderItemId|int|1|订单商品IDs（多个ID用半角逗号隔开）|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 16 酒店收菜确定订单商品

|url|方法|说明|
|:---:|:--:|:--:|
|/order/item/hotelAccept|GET|酒店收菜确定订单商品|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|orderItemId|int|1|订单商品ID|
|orderId|int|1|订单ID|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 17 酒店收菜拒绝订单商品

|url|方法|说明|
|:---:|:--:|:--:|
|/order/item/hotelRefuse|GET|酒店收菜拒绝订单商品|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|orderItemId|int|1|订单商品ID|
|orderId|int|1|订单ID|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```

### 18 酒店拒收货

|url|方法|说明|
|:---:|:--:|:--:|
|/order/:id/cancel|PUT|酒店拒收货|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|id|int|1|订单ID|
|status|int|1|状态：1|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```

### 19 修改订单商品数量

|url|方法|说明|
|:---:|:--:|:--:|
|/order/detail/updateOrderItemQty|POST|修改订单商品数量|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|orderItemId|int|1|订单商品ID|
|qty|int|1|数量|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```

### 20 删除订单

|url|方法|说明|
|:---:|:--:|:--:|
|/order/delete/:orderIds |get|删除订单|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```