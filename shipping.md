## 物流

### 1 运送方式

|url|方法|说明|
|:---:|:--:|:--:|
|/shipping|GET|运送方式|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": {
        "shippingRate": [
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

### 2 快递公司

|url|方法|说明|
|:---:|:--:|:--:|
|/shipping/carrier|GET|快递公司|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|pn|int|1|第一页，从1开始|
|ps|int|1|每页数量，最大500|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": { 
            "id": 901,
            "code": "shentong",
            "companyname": "申通快递",
            "shortname": "申通",
            "popularity": 5,
            "tel": "95543",
            "comurl": "http:www.sto.cn",
            "imageUrl":"http:www.baidu.com",
            "size":"10*10"
    }
}
```

### 3 添加运送方式

|url|方法|说明|
|:---:|:--:|:--:|
|/shipping/add|POST|添加运送方式|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|site|int|1| |
|store|int|1| |
|price|float|1|全国运费|
|freeCost|float|1|免运费订单额度|
|type|int|0||

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    
}
```

### 4 修改运送方式

|url|方法|说明|
|:---:|:--:|:--:|
|/shipping/update|POST|修改运送方式|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|site|int|1| |
|store|int|1| |
|price|float|1|全国运费|
|freeCost|float|1|免运费订单额度|
|code|str|1|运送方式代码|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    
}
```