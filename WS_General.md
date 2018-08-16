# 请求与订阅说明


### 1. 访问地址

> bitms: wss://api.bitms.com/ws/v1

### 2. channel格式

订阅数据和请求数据都要使用 `channel`，`channel` 的语法如下：

| channel 类型      | channel 语法                     | 描述                                       |
| ------------- | ---------------------------- | ---------------------------------------- |
| Ticker        | ticker.$symbol        |                                          |
| Depth         | depth.$symbol                |                                          |
| Trade         | trade.$symbol                |                                          |
| KLine         | kline.$type.$symbol | $type 可选值：{ 1m, 5m, 15m, 30m, day, hour } |

* `$symbol` 为币种，可选值： { btc2usd..... }

### 3. 订阅数据(sub/pub) 

#### 订阅数据的格式

成功建立和 WebSocket API 的连接之后，向 Server 发送如下格式的数据来订阅数据：
```
{
  "channel": "ticker.biex2eth"
}
```

**正确订阅的例子**

正确订阅：
```
{
  "channel": "ticker.btc2usd"
}
```
* `"channel"` 的值为 **channel** ，请参考 `"2. channel格式"` 的 **channel 格式**

订阅成功返回数据的例子：
```
{
    "channel":" ticker.biex2eth",
    "data":{
        "ask":2478.5,
        "bid":2478.3,
        "high":2555,
        "low":2466,
        "last":2478.51,
        "change":0.002,
        "timestamp":1411718074965,
        "volume":49020.30
     }
}
```

之后每当 Ticker 有更新时，client 会收到数据，例子：
```
{
    "channel":" ticker.biex2eth",
    "data":{
        "ask":2478.5,
        "bid":2478.3,
        "high":2555,
        "low":2466,
        "last":2478.51,
        "change":0.002,
        "timestamp":1411718074965,
        "volume":49020.30
     }
}
```
字段说明: 

```
  bid	          买一价	              String
  high	         最高价	              String
  last	         最新成交价	           String
  low	          最低价	               String
  ask	          卖一价	               String
  timestamp	    时间戳	               String
  change	       涨跌幅	               String
  volume	       成交量(最近的24小时)	   String
  change	       涨跌幅	               String

```


**错误订阅的例子**

错误订阅（错误的 symbol）：
```
{
}
```

订阅失败返回数据的例子：
```
{
}
```

订阅失败返回数据的例子：
```
{
}
```


