# Trade Data API

### Common Request

#### GET /common/currencys  获取所有币种

请求参数: 无

响应数据:
```
{
	"status": "ok",
	"data": [
		[
			"usd",
			"USDollar"
		],
		[
			"btc",
			"Bitcoin"
		]
	]
}
```
返回数据说明：
```
     币种列表
```
#### GET /common/symbols    获取所有交易对

请求参数: 无

响应数据:
```
{
	"status": "ok",
	"data": [
		{
			"baseCurrency": "BTC",
			"quoteCurrency": "BTC",
			"pricePrecision": "8",
			"amountPrecision": "0",
			"symbolPartition": "btc"
		},
		{
			"baseCurrency": "BTC",
			"quoteCurrency": "EUR",
			"pricePrecision": "2",
			"amountPrecision": "4",
			"symbolPartition": "btc"
		}
	]
}
```
返回数据说明：
```
     baseCurrency : 基础币种
     quoteCurrency : 计价币种
     pricePrecision : 价格精度位数
     amountPrecision : 数量精度位数
     symbolPartition : 交易区
```
#### GET /common/timestamp  获取系统时间戳

请求参数: 无

响应数据:
```
{
	"status": "ok",
	"data": 1533195913499
}
```
返回数据说明：
```
     data : 时间戳
```
### Account Request

#### GET /account/info

请求参数: 无

响应数据:
```
{
	"status": "ok",
	"data": {
		"accountName": "yukai0625@qq.com",
		"lang": "zh_CN",
		"accountStatus": "正常"
	}
}
```
返回数据说明：
```
     accountName : 账户名
     lang : 语言
     accountStatus : 用户状态(正常，冻结，注销)
```
### Fund Request
#### GET /fund/pureSpotAsset    纯正现货账户资产

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| currency    | false  | string | currency  |   | btc, usd...|

响应数据:
```
{
	"status": "ok",
	"data": [
		{
			"amount": 0,
			"currency": "BTC",
			"frozenAmount": 0,
			"usableAmount": 0
		}
	]
}
```
返回数据说明：
```
    currency : 币种
    amount : 帐号余额
    frozenAmount : 冻结余额
    usableAmount : 可用余额
```
#### GET /fund/leveragedSpotAsset   杠杆现货账户资产

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | false  | string | symbol  |   | btc2usd...|

响应数据:
```
{
	"status": "ok",
	"data": [
		{
			"currency": "USD",
			"amount": 10.2,
			"frozenAmount": 0,
			"loanAmount": 0,
			"markAvailableAmount": 6.8,
			"realAvailableAmount": 6522.1
		},
		{
			"currency": "BTC",
			"amount": 4.5,
			"frozenAmount": 0,
			"loanAmount": 0,
			"markAvailableAmount": 14.8465,
			"realAvailableAmount": 22.4163
		}
	]
}
```
返回数据说明：
```
    currency : 币种
    amount : 帐号余额
    frozenAmount : 冻结余额
    loanAmount : 借贷金额
    markAvailableAmount : 标记余额
    realAvailableAmount : 实际可用余额
```

#### GET /fund/leveragedAccountInfo

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | false  | string | symbol  |   | btc2usd...|

响应数据:
```
{
	"status": "ok",
	"data": {
	    "accountFundAsset":"10.2",
	    "accountPositionValue":"0.1089",
	    "explosionPrice":"0.0000",
	    "profitAndLoss":"-0.0011"
	}
}
```
返回数据说明：
```
     accountFundAsset : 账户净值
     accountPositionValue : 当前持仓(USD)
     explosionPrice : 预估强平价
     profitAndLoss : 当周盈亏
```

#### GET /fund/withdraw

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -------  | -----  |  ----------- |
| address    | true  | string | 提币地址  |   | |
| currency    | true  | string | 币种  |   |  |
| amount    | true  | string | 提币数量  |   |  |
| trade_pwd    | true  | string | 资金密码  |   |  |

响应数据:
```
{
	"status": "ok",
	"data": "24356797644"
}
```
返回数据说明：
```
     data : 提币ID
```
#### GET /fund/withdraw_cancel

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| withdrawId    | true  | string | 提现申请ID  |   | btc2usd ...|

响应数据:
```
{
	"status": "ok",
	"data": ""
}
```
返回数据说明：
```
    data : 提币ID
```
#### GET /fund/withdraw_records     提币记录

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| currency    | true  | string | 币种  |   | btc, usd...|
| page    | false  | Integer | 当前页码  | 1  |  |
| rows    | false  | Integer | 每页条数  | 10  |  |

响应数据:
```
{
	"status": "ok",
	"data": {
		"list": [
			{
				"address": "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa",
				"amount": 0.0015,
				"createTime": "1533533364393",
				"fee": 0,
				"state": "cancel",
				"txHash":"b7651c91ebfdaaf985c3b72e8f488e352822c4c62ffff6274311dc7a3b523b40"
			}, ...
		],
		"page": {
			"endIndex": 10,
			"hasNextPage": false,
			"hasPreviousPage": false,
			"page": 1,
			"rows": 10,
			"startIndex": 0,
			"totalPage": 1,
			"totalRows": 10
		}
	}
}
```
分页数据说明
```
    endIndex : 记录结束位置
    hasNextPage : 是否有下一页
    hasPreviousPage : 是否有上一页
    page : 当前页数
    rows : 分页大小
    startIndex : 记录开始位置
    totalPage : 总页数
    totalRows : 总数量
```
返回数据说明：
```
    address : 提币地址
    amount : 提币数量
    createTime : 发起时间
    fee : 提币手续费
    state : 提现状态，如下
    txHash : 交易哈希
```
withdraw status:

| value  | description  |
| ------------ |  ----------- |
| noApprove    			| 	无需审核  	|
| auditPending    		| 	待审核  		|
| auditReject    		| 	审核绝对  	|
| checkPending    		| 	待复核  		|
| checkReject    		| 	复核拒绝  	|
| noTransfer    		| 	无需划拨  	|
| unTransfer    		| 	未划拨  		|
| unconfirm    			| 	未确认  		|
| confirm    			| 	已确认  		|

#### GET /fund/deposit_records

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| currency    | true  | string | 币种  |   | btc, usd...|
| page    | false  | Integer | 当前页码  | 1  |  |
| rows    | false  | Integer | 每页条数  | 10  |  |

响应数据:
```
{
	"status": "ok",
	"data": {
		"list": [
			{
				"address": "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa",
				"amount": 0.0015,
				"createTime": "1533533364393",
				"fee": 0,
				"state": "cancel",
				"txHash":"b7651c91ebfdaaf985c3b72e8f488e352822c4c62ffff6274311dc7a3b523b40"
			}, ...
		],
		"page": {
			"endIndex": 10,
			"hasNextPage": false,
			"hasPreviousPage": false,
			"page": 1,
			"rows": 10,
			"startIndex": 0,
			"totalPage": 1,
			"totalRows": 10
		}
	}
}
```
返回数据说明：
```
    address : 提币地址
    amount : 提币数量
    createTime : 发起时间
    fee : 提币手续费
    state : 提现状态，如下
    txHash : 交易哈希
```
### Trade Request

#### GET /order/orders

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | true  | string | 币种  |   | btc2usd ...|
| type    | true  | string | market：市价, limit：限价  |   |  |
| direct    | true  | string | buy:买, sell:卖  |   |  |
| amount    | true  | string | 委托数量  |   |  |
| price    | true  | string | 委托价格  |   |  |

响应数据:
```
{
	"status": "ok",
	"data": "32456743343"
}
```
返回数据说明：
```
    data : 订单ID
```

#### GET /order/order_cancel

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| orderId    | true  | Long | 订单ID  |   |  |

响应数据:
```
{
	"status": "ok",
	"data": "13234212"
}
```
返回数据说明：
```
    data : 订单ID
```
#### GET /order/order_cancel_batch

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| orderId    | true  | List | 订单ID集合，单次不超过50个订单id  |   |  |

响应数据:
```
{
	"status": "ok",
	"data": [
		{
			"result": "success",
			"orderId": 212323432
		},
		{
			"result": "failed",
			"errorMsg": "撤销失败"
		} ...
	]
}
```
返回数据说明：
```
    orderId : 订单ID
    result : 订单状态
    errorMsg : 订单撤销失败时返回的错误提示信息
```
#### GET /order/order_info

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| orderId    | true  | Long | 订单ID |   |  |

响应数据:
```
{
	"status": "ok",
	"data": {
		"accountId": "115692871901777920",
        "orderId": "123239394764132352",
        "price": "9100",
        "source": "api",
        "state": "noDeal",
        "symbol": "btc2usd",
        "type": "limit",
        "direct": "buy",
        "amount": "0.1",
        "dealAmount": "0.01",
        "dealBalance": "910",
        "dealFee": "0.01",
        "finishedTime": "1534210920767",
        "cancelTime": "1534210920800",
        "createTime": "1534210948375"
	}
}
```
返回数据说明：
```
	accountId: 账户ID
    orderId: 订单ID
    price: 订单价格
    source: 订单来源
    state: 订单状态：noDeal 未成交, partialDeal 部分成交, allDeal 全部成交, withDrawed 已撤单
    symbol: 交易对
    type: 订单类型: market, limit
    direct: 订单方向: buy, sell
    amount: 订单数量
    dealAmount: 成交数量
    dealBalance: 成交价格
    dealFee: 成交手续费
    finishedTime: 完成时间
    cancelTime: 撤单时间
    createTime: 创建时间
```
#### GET /order/deal_info

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| orderId    | true  | Long | 订单ID |   |  |

响应数据:
```
{
	"status": "ok",
	"data": [
		{
			"dealId": "123590577030721536",
			"orderId": "123590473188118528",
			"symbol": "btc2usd",
			"dealAmount": "0.01",
			"dealBalance": "90",
			"dealTime": "1534210948533",
			"source": "api",
			"type": "buy"
		},
		...
	]
}
```
返回数据说明：
```
    dealId: 订单成交ID
    orderId: 订单ID
    symbol: 交易对
    dealAmount: 成交数量
    dealBalance: 成交金额
    dealTime: 成交时间
    source: 订单来源
    type: 订单类型
```
#### GET /order/order_current

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | true  | string | 交易对  |   | btc2usd ...|
| page    | false  | Integer | 当前页码  | 1   |   |
| rows    | false  | Integer | 每页条数  | 10  |   |
| direct    | false  | string | 订单方向: buy, sell  |   | |
| type    | false  | string | 订单类型: market, limit  |   |  |

>   如果当前页码和每页条数全部为空则查询全部当前委托

响应数据:
```
{
	"status": "ok",
	"data": {
		"list": [
			{
				"amount": 0.01,
                "createTime": 1533696309128,
                "direct": "sell",
                "dealAmount": 0,
                "dealBalance": 0,
                "dealFee": 0,
                "id": 121431966917595136,
                "price": 19000,
                "source": "api",
                "state": "noDeal,
                "symbol": "btc2usd",
                "type": "limit"
			},
			...
		],
		"page": {
			"endIndex": 10,
			"hasNextPage": false,
			"hasPreviousPage": false,
			"page": 1,
			"rows": 10,
			"startIndex": 0,
			"totalPage": 1,
			"totalRows": 4
		}
	}
}
```
返回数据说明：
```
	amount: 委托数量
    createTime: 订单创建时间
    direct: 订单方向
    dealAmount: 已成交数量
    dealBalance: 已成交总金额
    dealFee: 已成交手续费
    id: 订单ID
    price: 订单价格
    source: 订单来源
    state: 订单状态: noDeal 未成交, partialDeal 部分成交, allDeal 全部成交, withDrawed 已撤单
    symbol: 交易对
    type: 订单类型: market:市价, limit:限价
```
#### GET /order/order_history

请求参数:

| 参数名称   | 是否必须  | 数据类型 | 描述      | 默认值   | 取值范围   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | true  | string | 交易对  |   | btc2usd ...|
| page    | false  | Integer | 当前页码  | 1   |   |
| rows    | false  | Integer | 每页条数  | 10  |   |
| type    | false  | string | 订单类型  |   | market, limit |
| direct    | false  | string | 订单方向  |   | buy, sell |
| states    | false  | string | 订单状态组合，使用’,’分割 。pre-submitted 准备提交, submitted 已提交, partial-filled 部分成交, filled 完全成交, canceled 已撤销  |   | pre-submitted, submitted ...|

响应数据:
```
{
	"status": "ok",
	"data": {
		"list": [
			{
				"amount": 100,
				"createTime": 1533634492074,
				"direct": "buy",
				"dealAmount": 0,
				"dealBalance": 0,
				"dealFee": 0,
				"id": 121172662394294272,
				"price": 10000,
				"source": "web",
				"state": "withDrawed",
				"symbol": "btc2usd",
				"type": "limit"
			},
			...
		],
		"page": {
			"endIndex": 10,
			"hasNextPage": false,
			"hasPreviousPage": false,
			"page": 1,
			"rows": 10,
			"startIndex": 0,
			"totalPage": 1,
			"totalRows": 5
		}
	}
}
```
返回数据说明：
```
    amount: 委托数量
    createTime: 订单创建时间
    direct: 订单方向
    dealAmount: 已成交数量
    dealBalance: 已成交总金额
    dealFee: 已成交手续费
    id: 订单ID
    price: 订单价格
    source: 订单来源
    state: 订单状态: noDeal 未成交, partialDeal 部分成交, allDeal 全部成交, withDrawed 已撤单
    symbol: 交易对
    type: 订单类型: market:市价, limit:限价
```