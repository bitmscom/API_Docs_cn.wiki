# WebSocket API Reference

## 订阅 Ticker 数据 ticker.$symbol

```
{
  "channel": "ticker.btc2usd"
}
```

| 参数名称         | 是否必须  | 类型     | 描述                | 默认值   | 取值范围                                     |
| ------------ | ----- | ------ | ----------------- | ----- | ---------------------------------------- |
| symbol       | true  | string | 交易对                |       | btc2usd... |

正确订阅例子：

```
{
    "channel":" ticker.btc2usd",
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

订阅成功返回数据的例子：
```
{
    "channel":" ticker.btc2usd",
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
    "channel":" ticker.btc2usd",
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

data 说明：
```
 bid	           买一价	               String
 high	          最高价        	       String
 last	          最新成交价	            String
 low	           最低价	               String
 ask	           卖一价	               String
 timestamp	     时间戳	               String
 change	        涨跌幅	               String
 volume	        成交量(最近的24小时)	   String
 change	        涨跌幅	                String
```

## 订阅 Depth 数据 depth.$symbol

成功建立和 WebSocket API 的连接之后，向 Server 发送如下格式的数据来订阅数据：
```
{
  "channel": "depth.$symbol"
}
```

| 参数名称         | 是否必须  | 类型     | 描述                | 默认值   | 取值范围                                     |
| ------------ | ----- | ------ | ----------------- | ----- | ---------------------------------------- |
| symbol       | true  | string | 交易对                |       | btc2usd...... |


正确订阅例子
```
{
  "channel": "depth.btc2usd"
}
```

订阅成功返回数据的例子
```
{
    "channel":" depth.btc2usd",
    "data":{
        "asks":[
            ["1.88","2.025"],
            ["2.5","2.4"],
            ["3","12.203"]
        ],
        "bids":[
            ["2","17.234"],
            ["1.01","6"],
            ["0.88","3"]
        ],
    }
}
```

之后每当 depth 有更新时，client 会收到数据，例子
```
{
    "channel":" depth.btc2usd",
    "data":{
        "asks":[
            ["1.88","2.025"],
            ["2.5","2.4"],
            ["3","12.203"]
        ],
        "bids":[
            ["2","17.234"],
            ["1.01","6"],
            ["0.88","3"]
        ],
    }
}
```

字段说明
```
  bids([string, string]):买方深度
  asks([string, string]):卖方深度
```

## 订阅 Trades 数据 trades.$symbol

```
{
  "channel": "trades.btc2usd"
}
```

| 参数名称         | 是否必须  | 类型     | 描述                | 默认值   | 取值范围                                     |
| ------------ | ----- | ------ | ----------------- | ----- | ---------------------------------------- |
| symbol       | true  | string | 交易对                |       | btc2usd.... |

正确订阅例子：

```
{
  "channel": "trade.btc2usd"
}
```

订阅成功返回数据的例子：
```
{
    "channel":" trades.btc2usd ",
    "data":[
        {"amount":"10.0000","direction":"buy","price":"0.15","timestamp":"1526342400000"},
        {"amount":"10.0000","direction":"buy","price":"0.15","timestamp":"1526342400000"}
    ]
}
```

之后每当 Trade 有更新时，client 会收到数据，例子：

```
{
    "channel":" trades.btc2usd ",
    "data":[
        {"amount":"10.0000","direction":"buy","price":"0.15","timestamp":"1526342400000"},
        {"amount":"10.0000","direction":"buy","price":"0.15","timestamp":"1526342400000"}
    ]
}
```

data 说明：
```
  amount	     成交量	    string
  direction	     买卖类型	  string
  price	         成交价	    string
  timestamp	     时间戳	    string
```


## 订阅 KLine 数据 kline.$type.$symbol

成功建立和 WebSocket API 的连接之后，向 Server 发送如下格式的数据来订阅数据：
```
{
  "channel": "kline.$type.$symbol"
}
```

| 参数名称         | 是否必须  | 类型     | 描述                | 默认值   | 取值范围                                     |
| ------------ | ----- | ------ | ----------------- | ----- | ---------------------------------------- |
| symbol       | true  | string | 交易对                |       | btc2usd...... |
| type       | true  | string | K线周期          |       | 1m, 5m, 15m, 30m, day, hour |

**正确订阅的例子**

正确订阅
```
{
  "channel": "kline.1m.btc2usd"
}
```

订阅成功返回数据的例子
```
{
    "channel":"kline.1m.btc2usd",
    "data":[
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37", "volume":"995.37","timestamp":"1490337840000"},
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37","volume":"995.37","timestamp":"1490337840000"},
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37","volume":"995.37","timestamp":"1490337840000"}
     ]
}
```

之后每当 KLine 有更新时，client 会收到数据，例子
```
{
    "channel":"kline.1m.btc2usd",
    "data":[
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37", "volume":"995.37","timestamp":"1490337840000"},
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37","volume":"995.37","timestamp":"1490337840000"},
      {"amount":"995.37","close":"995.37","open":"995.37","high":"995.37","low":"995.37","volume":"995.37","timestamp":"1490337840000"}
     ]
}
```
data 说明：
```
  amount	        成交量	        string
  close	         收盘价	        string
  open	          开盘价	        string
  high	          最高价        	string
  low	           最低价	        string
  volume	        成交额	        string
  timestamp	     k线时间戳	     string

```

**错误订阅的例子**

错误订阅(错误的 symbol)
```
{
}
```

订阅失败返回数据的例子
```
{
}
```