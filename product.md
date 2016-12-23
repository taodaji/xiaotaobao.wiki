## 商品

### 1 获取商品分类列表

|url|方法|说明|
|:---:|:--:|:--:|
|/product/findCategoryList|GET|获取商品分类列表|

#### 返回值
```js
{
	"err": 0,
	"msg": "success",
	"data": [{
		"typeId":1,
		"categoryId":1,
		"categoryName":"手机",
        "children":[
            {"typeId": 14, "categoryId": 14, "categoryName": "有叶蔬菜", "children":[]…},
            {"typeId": 15, "categoryId": 15, "categoryName": "无叶蔬菜", "children":[]…},
            {"typeId": 16, "categoryId": 16, "categoryName": "含豆蔬菜", "children":[]…},
            {"typeId": 17, "categoryId": 17, "categoryName": "豆制品", "children":[]…},
            {"typeId": 18, "categoryId": 18, "categoryName": "米面", "children":[]…},
            {"typeId": 19, "categoryId": 19, "categoryName": "其他蔬菜", "children":[]…}
        ]
	}]
}
```

### 2 根据商品名称查询商品列表

|url|方法|说明|
|:---:|:--:|:--:|
|/product/findListByName/:name|GET|获取商品列表|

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
			"entityId": 12,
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
### 3 获取单位列表

|url|方法|说明|
|:---:|:--:|:--:|
|/product/unitList|GET|获取单位列表|

#### 请求参数


#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": [
    {"id": "1克", "name": "1克"}
    {"id": "1斤", "name": "1斤"}
           ]
        ]
    }
}
```
### 4 创建商品

|url|方法|说明|
|:---:|:--:|:--:|
|/product/save|POST|创建商品|


#### 请求参数

|参数名 | 类型 |必须(1是/0否)|说明 |
|:----:|:------:|:-:|:------:|
|name   |str   |1|名称|
|commodityId   |int   |1|名称id|
|unit   |str   |1|单位|
|store|int   |1|商铺|
|categoryId   |int   |1|商品分类|
|typeId  |int   |1|商品类型ID|
|price|float   |1|价格|
|gallery|str|1|附图，最多3张，最少1张，用逗号分割，用逗号分割，第一张主图|
|description|str   |1|商品描述|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "id":123
    }
}
```

### 5 创建子商品

|url|方法|说明|
|:---:|:--:|:--:|
|/product/:id/sub|POST|创建子商品|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)|说明 |
|:----:|:------:|:-:|:------:|
|site    |int   |1|站点标识|
|store   |int   |1|商店标识|
|stock   |int   |1|库存|
|sku     |str   |1|商家货号|
|parentId|int   |1|父商品ID, isMulti==1时有效, 0表示该商品为父商品, 子商品继承父商品的属性|
|attributes|json|1|子商品的属性是个数组结构,如{'color':{'price':21,'value':51}}|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "id":123
    }
}
```

### 6 更新商品

|url|方法|说明|
|:---:|:--:|:--:|
|/product/update|PUT|更新简单商品或者主商品|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:----:|:------:|:-:|:------:|
|entityId   |str   |1|商品Id|
|name   |str   |0|名称|
|commodityId|int|0|名称Id|
|store   |int   |1|商铺Id|
|price|float   |0|价格|
|unit|str   |0|单位|
|gallery|str|0|图片|
|categoryId   |int   |0|商品分类|
|typeId  |int   |0|商品类型ID|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "id":123
    }
}
```
### 7 更新子商品

|url|方法|说明|
|:---:|:--:|:--:|
|/product/:parentId/sub/:id|PUT|更新子商品|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)|说明 |
|:----:|:------:|:-:|:------:|
|site    |int   |1|站点标识|
|store   |int   |1|商店标识|
|stock   |int   |0|库存|
|sku     |str   |0|商家货号|
|attributes|json|0|商品可配置属性,如{'color':{'value':1,'price':0.21}}|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 8 下架商品

|url|方法|说明|
|:---:|:--:|:--:|
|/product/takeDown/:storeId/:productId|GET|下架商品|


#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```

### 9 获取商品详情

|url|方法|说明|
|:---:|:--:|:--:|
|/product/findOne/:id|GET|获取商品详情|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)|说明 |
|:--------:|:------:|:-:|:------:|
|id      |long     |1|需要获取的商品ID|

#### 返回值
```
{
    "err":  0,
    "msg":  "",
    "data": {
        "entityId": 4,
        "name": "西红柿",
        "categoryId": 10,
        "categoryName": "蔬菜",
        "gallery":[
        "http://sp-img.oss-cn-shanghai.aliyuncs.com/160613163915c8cf5f65.jpeg"
        ],
        "stock": 999990,
        "unit": "斤",
        "price": 0.1,
        "status": 1,
        "description": "default desc",
        "store": 6,
        "storeName": "南水北调"
    }
}
```

### 10 检查商品数据

|url|方法|说明|
|:---:|:--:|:--:|
|/product/:id/checkParams|GET|检查商品数据是否合法|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:--------:|:------:|:-:|:------:|
|site      |int     |1|站点标识|
|store   |int     |1|商店标识|
|sku      |str     |0|检查是否存在sku，用,分隔|

#### 返回值
```js
{
    "err":  0,
    "msg":  "success"
}
```

### 11 获取买家商品列表

|url|方法|说明|
|:---:|:--:|:--:|
|/product/buy|GET|获取商品列表|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|store|int|0|店铺Id|
|categoryId|int|0|分类ID|
|name|str|0|商品名称|
|sort|str     |0|按属性排序方式。属性-值 键值对方式按属性进行排序。值0表示升序 1 表示降序{'price':0}.已支持的排序：创建时间-createTime;价格-price；库存-stock;销量：qty;分类中的顺序：position|
|pn|int     |1|第几页|
|ps|int     |1|获取的数量|

#### 返回值
```js
{
	"err": 0,
	"msg": "success",
	"data": {
		"total": 2,
		"items": [{
			"id": 1,
			"name": "商品名称",
			"storeName": "店铺名称",
			"price": 1.00,
			"image": "http://xxx/xxx.img",
			"stock": 99,
			"createTime": 1234567890
		}]
	}
}
```

