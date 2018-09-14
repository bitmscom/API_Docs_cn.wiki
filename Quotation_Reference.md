# 行情API

#### GET /api/v1/allTicker 获取全行情

请求参数: (无)

响应数据:
```
{
	"btc2usd" : {
	     "ask":"33.16",
	     "bid":"33.15",
	     "change":"0.001",
	     "high":"34.15",
	     "idxAvg":"6353.00000000",
	     "last":"33.15",
	     "low":"32.05",
             "name":"BTC",
	     "timestamp":1526578798,
	     "volume":"10532696.39199642"
	}
	//更多币对的行情
}
```
返回数据说明：
```
	ask : 卖一价
	bid:买一价
	change:涨跌幅
	high:最高价
	idxAvg:指数均价
	last:最新成交价
	low:最低价
	name:币种名称
	timestamp:时间戳
	volume:24小时成交量(张)
```
请求响应示例:
```
/* GET /api/v1/allTicker */
"btc2usd" : {
        "ask":"33.16",
        "bid":"33.15",
        "change":"0.001",
        "high":"34.15",
        "idxAvg":"6353.00000000",
        "last":"33.15",
        "low":"32.05",
        "name":"BTC",
        "timestamp":1526578798,
        "volume":"10532696.39199642"
    }
```

#### GET /api/v1/ticker 获取实时行情
请求参数:

| 参数名称   | 是否必须  | 数据类型      | 描述    | 取值范围   |
| ------------ | ----- | ------ | -----  | ----------- |
| symbol    | true  | string | 交易对  | btc2usd...|

响应数据:
```
{
	"ask": "33.16",
	"bid": "33.15",
	"change": "0.001",
	"high": "34.15",
	"idxAvg": "6353.00000000",
	"last": "33.15",
	"low": "32.05",
	"timestamp": 1526578798,
	"volume": "10532696.39199642"
}
```
返回数据说明:

```
	ask : 卖一价
	bid:买一价
	change:涨跌幅
	high:最高价
	idxAvg:指数均价
	last:最新成交价
	low:最低价
	timestamp:时间戳
	volume:成交量(最近的24小时)
```
请求响应示例:
```
/* GET /api/v1/ticker?symbol=btc2usd */
{
	"ask": "33.16",
	"bid": "33.15",
	"change": "0.001",
	"high": "34.15",
	"idxAvg": "6353.00000000",
	"last": "33.15",
	"low": "32.05",
	"timestamp": 1526578798,
	"volume": "10532696.39199642"
}
```

#### GET /api/v1/depth 获取 Depth 数据

请求参数:

| 参数名称   | 是否必须  | 数据类型      | 描述    | 取值范围   |
| ------  | ----- | ------ | ------  |-------  |
| symbol     | true  | string | 交易对   | btc2usd... |

响应数据:
```
{
	"asks": [
		[792, 5],
		[789.68, 0.018],
		[788.99, 0.042]
	],
	"bids": [
		[787.1, 0.35],
		[787, 12.071],
		[786.5, 0.014],
		[786.2, 0.38]
	]
}
```

返回数据说明:
```
  asks :卖方深度[价格, 委单量(张)]
  bids :买方深度[价格, 委单量(张)]
```
请求响应示例:
```
/* GET /api/v1/depth?symbol=btc2usd */
{
	"asks": [
		[792, 5],
		[789.68, 0.018],
		[788.99, 0.042]
	],
	"bids": [
		[787.1, 0.35],
		[787, 12.071],
		[786.5, 0.014],
		[786.2, 0.38]
	]
}
```

#### GET /api/v1/trades 获取 Trades 数据
请求参数:

| 参数名称   | 是否必须  | 数据类型      | 描述    | 取值范围   |
| ------  | ----- | ------ | ------  |-------  |
| symbol     | true  | string | 交易对   | btc2usd... |


响应数据:
```
[
	{
		"amount": "733.0000",
		"direction": "buy",
		"price": "0.00000202",
		"timestamp": 1527054357569
	}
]
```

返回数据说明:
```
   amount: 成交量(张)
   direction: 买卖类型
   price: 成交价
   timestamp: 时间戳
```
请求响应示例:
```
/* GET /api/v1/trades?symbol=btc2usd */
[
	{
		"amount": "733.0000",
		"direction": "buy",
		"price": "0.00000202",
		"timestamp": 1527054357569
	}
]
```

#### GET /api/v1/kline 获取K线数据
请求参数:

| 参数名称   | 是否必须  | 数据类型      | 描述    | 取值范围   |
| ------  | ----- | ------ | ------  |-------  |
| symbol     | true  | string | 交易对   | btc2usd... |
| type       | true  | string | K线类型 | 1m, 5m, 15m, 30m, day, hour |

响应数据:
```
[
	{
		"amount": "609.0000",
		"close": "0.00000201",
		"open": "0.00000201",
		"high": "0.00000203",
		"low": "0.00000201",
		"volume": "0.0012",
		"timestamp": "1527060660000"
	}
]
```

返回数据说明:
```
   amount: 成交量(张)
   close: 收盘价
   open: 开盘价
   high: 最高价
   low: 最低价
   volume: 成交额
   timestamp: k线时间戳
```
请求响应示例:
```
/* GET /api/v1/kline?type=1m&symbol=btc2usd */
[
	{
		"amount": "609.0000",
		"close": "0.00000201",
		"open": "0.00000201",
		"high": "0.00000203",
		"low": "0.00000201",
		"volume": "0.0012",
		"timestamp": "1527060660000"
	},
	//更多K线的行情
]
```
