### 1 创建银行账号

|url|方法|说明|
|:---:|:--:|:--:|
|/finance/bankAccount/save|POST|添加银行账号|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|provinceId|int|1|省区域ID|
|provinceName|string|1|省名称|
|cityId|int|1|市区域ID|
|cityName|string|1|市名称|
|storeId|int|1|店铺ID|
|storeName|string|1|店铺名称|
|marketId|int|1|市场ID|
|marketName|string|1|市场名称|
|bankName|string|1|银行名称|
|accountNo|string|1|卡号|
|ownerName|string|1|户名|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 2 修改开户行 银行卡号 户名

|url|方法|说明|
|:---:|:--:|:--:|
|/finance/bankAccount/update|PUT|修改信息|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|entityId|int|1|ID|
|bankName|string|0|开户行|
|accountNo|string|0|银行卡号|
|ownerName|string|0|户名|

#### 返回值
```js
{
    "err": 0,
    "msg": "success"
}
```
### 3 结算记录列表

|url|方法|说明|
|:---:|:--:|:--:|
|/finance/settlementRecord/pageList|GET|结算记录列表|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:------:|:------:|:------:|:------:|
|pn|int|1|页数|
|ps|int|1|条数|

#### 返回值
```js
{
  "err": 0,
  "data":{
 	 "total": 0,
     "pn": 2,
	 "ps": 10,
     "items":[{
        "entityId": 1,
        "createTime": "2016-07-28 17:04",  
        "updateTime": "2016-07-28 17:04", 
        "status": 1,
        "bankAccountId": 2,
        "startTime": "2016-07-22 00:00", //计算开始时间
        "endTime": "2016-07-22 00:00", //结束时间
        "amount": 3.08,  //应结算金额
        "fee": 0.01,  //手续费
        "bankStatement": "fdsg460754655", //银行流水
        "settleTime": "2016-07-22 00:00", //结算时间
        "realAmount": "3.07"  //实际结算金额
     }],
  }
  "msg": "success"
}
```