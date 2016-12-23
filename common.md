## 通用信息

### 1 获取省市信息

|url|方法|说明|
|:---:|:--:|:--:|
|/common/regionList/provincesAndCities|GET|获取省市信息|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |


#### 返回值
```js
{
    "err": 0,
    "data":[
        {"id": 2, "name": "北京", "pid": 1},
        {"id": 3, "name": "安徽", "pid": 1}],
    "msg": "success"
}
```

### 2 根据市id获取区信息

|url|方法|说明|
|:---:|:--:|:--:|
|/common/regionList/getCountiesByCityId/:cityId|GET|获取区信息|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |


#### 返回值
```js
{
    "err": 0,
    "data":[
        {"id": 1143, "name": "双桥区", "pid": 141},
        {"id": 1144, "name": "双滦区", "pid": 141}],
    "msg": "success"
}
```

### 3 保存一个搜索关键词

|url|方法|说明|
|:---:|:--:|:--:|
|/common/searchHistory/add/:uniqueId/:keyword|GET|保存一个搜索关键词|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:---:|:--:|:--:|:--:|
|uniqueId|str|1|微信中是unionId,IOS和Android中是deviceId|
|keyword|str|1|关键词|


#### 返回值
```js
{
    "err": 0,
    "data":{},
    "msg": "success"
}
```

### 4 获取用户的全部搜索历史

|url|方法|说明|
|:---:|:--:|:--:|
|/common/searchHistory/findList/:uniqueId|GET|获取用户的全部搜索历史|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:---:|:--:|:--:|:--:|
|uniqueId|str|1|微信中是unionId,IOS和Android中是deviceId|


#### 返回值
```js
{
    "err": 0,
    "data":["aa", "ss"],
    "msg": "success"
}
```
### 5 清除用户的全部搜索历史

|url|方法|说明|
|:---:|:--:|:--:|
|/searchHistory/clear/:uniqueId|GET|清除用户的全部搜索历史|

#### 请求参数

|参数名 | 类型 |必须(1是/0否)| 说明 |
|:---:|:--:|:--:|:--:|
|uniqueId|str|1|微信中是unionId,IOS和Android中是deviceId|


#### 返回值
```js
{
    "err": 0,
    "data":{},
    "msg": "success"
}
```