## 图片

### 1 上传图片

|url|方法|说明|
|:---:|:--:|:--:|
|/image/upload|POST|上传图片|


#### 请求参数

|参数名 | 类型 |必须(1是/0否)|说明 |
|:----:|:------:|:-:|:------:|
|image    |str   |1|图片名字|

#### 返回值
```js
{
    "err": 0,
    "msg": "success",
    "data": "http://ecimg.oss-cn-hangzhou.aliyuncs.com/1508280954290e3263c0.png"
}
```