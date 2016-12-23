## 上下游

### 1 获取上游

|url|方法|说明|
|:---:|:--:|:--:|
|/follow/following|GET|获取上游|


#### 请求参数

|参数名 | 类型 |必须(1是/0否)|说明 |
|:----:|:------:|:-:|:------:|
|pn|int|0|第几页，默认1|
|ps|int|0|每页数量,默认10|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "total": 2,
        "collect": [
            {
                "id": 1,//唯一标识
                "customeId": 1,
                "customerName": "消费者用户名",
                "siteId": 1,
                "siteName": "商圈名称",
                "storeId": 1,
                "storeName": "店铺名称",
                "createdAt":1234567890
            }
        ]
    }
}
```