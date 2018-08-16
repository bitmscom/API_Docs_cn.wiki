# Signing_API_Requests

## 安全认证

目前关于apikey申请和修改，请在“API管理”页面进行相关操作。其中ApiKey为API 访问密钥，PrivateKey为用户对请求进行签名的密钥（仅申请时可见）。

**重要提示：这两个密钥与账号安全紧密相关，无论何时都请勿向其它人透露。**

## 合法请求结构

请求参数主要包含两部分: 业务参数和公共参数。
1. 公共参数包含

## 签名运算



## 安全认证

目前关于apikey申请和修改，请在“API管理”页面进行相关操作。其中ApiKey为API 访问密钥，PrivateKey为用户对请求进行签名的密钥（仅申请时可见）。

**重要提示：这两个密钥与账号安全紧密相关，无论何时都请勿向其它人透露。**

## 合法请求结构
基于安全考虑，除行情API 外的 API 请求都必须进行签名运算。一个合法的请求由业务参数和公共参数.两部分组成如下：

### 公共请求参数

* 编码格式(charset) : 请求使用的编码格式，仅支持UTF-8
* 内容加密密钥(encrypt_key) : aes密钥, 随机值
* API密钥(api_key) : 用户API密钥
* 数据格式(format) : 仅支持JSON
* 版本(version) : 调用的接口版本，固定为：1.0
* 签名类型(sign_type) : 签名类型，默认RSA256签名
* 时间戳(timestamp) : 发送请求的时间,精确到毫秒
* 业务参数加密串(content) : 由业务参数转换为json之后，aes加密得到.
* 签名串(sign) : 签名计算得出的值，用于确保签名有效和未被篡改, sign不参与签名.

### 业务参数
* 业务参数(content) : 业务请求参数，最大长度不限，除公共参数外所有请求参数都必须放在这个参数中且通过AES加密后传递

## 签名运算和业务参数加密

1. 业务参数加密。下面以下单请求为例

	1 ) 获取业务参数的json字符串

		contentJson = "{"symbol":"btc2usd","type":"limit","direct":"sell","amount":0.001,"price":5000}"

	2 ) 获取content参数
	
    将业务参数进行AES加密，并得到content值。
    请一定注意：对于GET请求，content参数和公共参数一样放在请求头上,对于POST请求，content参数放入body中。

		AES加密密钥: encrypt = "123456789";
		AES加密类型: encryptType = "AES";
		content加密后得到: encryptContent = "czfWA+2oJG4MQIUh4brHDfsGbCFkGQjlDRaO6++BVY4XFaNEU8tt0LJmkTSrdz+MJdE2w8UZYxBDRQKFi0wq42phXT7wOOl3U4zDIrjgyZQ=";
		对加密得到的字符串进行编码得到: query=czfWA%2B2oJG4MQIUh4brHDfsGbCFkGQjlDRaO6%2B%2BBVY4XFaNEU8tt0LJmkTSrdz%2BMJdE2w8UZYxBDRQKFi0wq42phXT7wOOl3U4zDIrjgyZQ%3D
		最后对上面得到的字符串序列化得到content参数 : content: {99, 111, 110, 116, 101, 110, 116, 61 more}
		
2. 生成签名

	1 ) 获取请求参数json
	
	注意：这边加签使用的content为encryptContent的值
	
		String requestJson = 
		{
			"charset": "UTF-8",
			"encrypt_key": "123456789",
			"api_key": "8z4N6PF7qPD2VisGCgr5CkNzsWpzZRAevgfdTWLmXIeqVtRmfy1wWY4EcblG2hEF",
			"format": "JSON",
			"version": "1.0",
			"sign_type": "RSA2",
			"timestamp": "1533718828",
			"content": "GErJ7UkNuYyLLUfrtcUI8acYb+C3VBC0e1Eo8rNtNIq0KskWz2bbh3x2U8K7R06bl6ckrd+unm0Ku/LpcCbdByAyrOhxDJx07WwX8TGZvlbQCWYa3Rhh2Fe+yB8QEG0rOplMvhxocAz8NEcfLFHfHjHULsbJqnPn2tl3u5fL79Co9PRSEg/m9SiWcF2KwQJ3XLNypvQ1wfPN/CFitdSAsZ8HfVXtxGOL6DxEfN+nevsEhRawW6+Jfzs0iDQmJi/llSJzEP8LWZm7h6fBitF+zFrN3s5aLFaXQl7vUxKlNvQZTQyySNvTOhlK5oT4SlU/yXmFBDOlL6GNuNXf7Emv5g=="
		}
		
	2 ) 	获取加签字符串
	
	按照键值对中Key的首字母升序排序,键值对之间使用'='拼接, 多个键值对使用'&'拼接
		
		signContent = "api_key=pFNxpvdQuq9Unv23bhtQVMqI9ybuh3pH9YXf28dRY5MoKP20L74ra3cxgZFrwG13
                      &charset=UTF-8
                      &content=czfWA+2oJG4MQIUh4brHDfsGbCFkGQjlDRaO6++BVY4XFaNEU8tt0LJmkTSrdz+MJdE2w8UZYxBDRQKFi0wq42phXT7wOOl3U4zDIrjgyZQ=
                      &encrypt_key=123456789
                      &format=json
                      &sign_type=RSA2
                      &timestamp=1534382890014
                      &version=1.0"
	    
	3 ) 进行RSA256签名
	
	签名密钥(PrivateKey)
	
		MIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQCJMYcuisA/5w1Mmzj25SQCqBEdVQwi/Px85lcKk4js0loMYvh24dR1W9HcD87tf4U172zj/eIZ2L5EZdsGpfNmOrg35Ru6ZCIKaOabKcusqgsMugSZoIKrbPlgdVlFTEvZmVTFEiDgCjYSUl2Jv52uH4L9hCGX3DoWce4Ab1BqEGgGK7WjDaBv+w3FYa2jncf29dTHGGrf+6f/rUpA2YCSKjy5VOYGlD2OuIFgw36f3BDWgwhqTOXNshFRZ2SUmeFXDFLWk3MdMasAqBlho8zwAdxBuBzCQQG8VqyBLhYg2VR6HxjM/8rb8xFY2dOLp8E0lZNYbFm2yghcUTAUSRj9AgMBAAECggEAOqq0TQHGbk0mkcC63lFkUcJ+9xUcSIX4joyNYhdu8R6OpUdZSrUNflYSatFTwpnKZCMLZH93xWe7DVKlE7W5XNj1V+mgLteM+viazHVWBHL+oKWXO/64ggfqqAXmc8zJjraT2mYDKusS7kjMeRA4pHITOMfc+aySJnD3vrXbJE9Uysvp3L2Dzu653XxsF40HMNRy/o3ld1IFZQjgJ91K8/3HNBRlYyJPJLEdqfSjYoaH24Mdhkm14D6ab6ReZmF/Gx5jVVofo4DSwzeZaSf7u3ohtQa8A0EWJptYYDg5aPdCGU3PeT2oLDJ0P2wcA64BihCt1X/FdKYVQy5S/Csd/QKBgQDuZGTDStJ/PWRg/vmH8fguM9JXrDTbtSf8wHoJ4Lwfs9LFzwyQHtc7aRbsS7TXkCFBFqr6AzhQsVQ3rb1XRYaOd5WWlR/zqqc+OJ6ZxhEixpTNCGCAotPJMTxK6H3NKaNdp7xsOyw3CJmGE4LaZeHZXi76DGxaxjUgc1LYphwOiwKBgQCTU6Hol4pG38lpL3i2We8zhynZGb+BIBIidp4y5R783kxmjmQg0ZI4Cq5zLHB2vxuNu4YEZX95qVQ08pJUK0cMkQ5gXOo/wSsCsyIzvLNsOW5mjOACRGAnkJRPtvSdsDNeio0NUJXStc/C4lD6FMqd+5hkmzXoxnA4xKHONFMvlwKBgQDnE71waAieeb3hH4Z1NiEhd+3+OdiK15DJOTGSfZsdB8vZHhfJY3uyBO3JYqELCpSRaQ2WhqSB40IFLo4IGEaTtmrzqd1s7hBrCasC17EoimEWVXZlem/b57PP0IiQ5DmMwNit+LWlKtrV0ffXB0bi0p6qlnw5iUNaDy9Q/cLYfQKBgHZGDNRSXCM741D7WFhkaOEgIJt2zUQXgBeEzMolILR2rjUjGQUz2cP950D1KzBZigBFzHhZF3aPVtfO6WSC/d370ePQlAosxJ+9Obb5Rb2beaMAc5G+XMdGjZpVUZoKa6L5bfWDfVQUu79DuyiZanRcGGKkLCo8rLkWOqP1Y9bvAoGBANS+3uuLO+Q0aC22MRPHLBTVJXR7iwSA1AWU7YxRHWnQXAOEV7iSlPRZLjanQWmqIS4JjlNDOkfLShJLRlcqGF3TdTm5sOQOyYmOEKYHaqEiG3uvxFoYsRXubBtCuJMvsiFnQgmSszfRbB4rojTYgiyMPdcyKW5AvfLKmaMay7Hj
		
	得到签名计算结果后进行Base64编码
	
		GqVFB0ytwEz2Y3uFbluGxDm/AB+STRc1jLzRUS5iaxnm403wgkAHtPjbMvwOM/nOvWzS1Ae5CqcXXd4b0PFN1+UH+uHhoFQwkxjyJ4TTzQZcKGylYvnEML666Y0bt4+TBc/f6AvtokKpdY26KWZ9sgQpIGAVkE63tI5SGWBUt5NdMX+BII5C2NXKumvO1g9GXr0gMPFgvgitiNvca5PKAC4kV8lp3/n3GujqeTg7q2IKZAvbAhKRcpG0+KQhuZOa3RHzecS0Wxk/RZiGEgRHUJqncr1LjzATBuVUspEWG8NNf+DJ7S0SMLsmQIZS+uf+w6j49AB3VyN+KjK18NRoxQ==
		
	获取请求URL
		
		https://api.bitms.com/api/v1/order/orders?
		charset=UTF-8
        &encrypt_key=123456789
        &api_key=pFNxpvdQuq9Unv23bhtQVMqI9ybuh3pH9YXf28dRY5MoKP20L74ra3cxgZFrwG13
        &sign=GqVFB0ytwEz2Y3uFbluGxDm%2FAB%2BSTRc1jLzRUS5iaxnm403wgkAHtPjbMvwOM%2FnOvWzS1Ae5CqcXXd4b0PFN1%2BUH%2BuHhoFQwkxjyJ4TTzQZcKGylYvnEML666Y0bt4%2BTBc%2Ff6AvtokKpdY26KWZ9sgQpIGAVkE63tI5SGWBUt5NdMX%2BBII5C2NXKumvO1g9GXr0gMPFgvgitiNvca5PKAC4kV8lp3%2Fn3GujqeTg7q2IKZAvbAhKRcpG0%2BKQhuZOa3RHzecS0Wxk%2FRZiGEgRHUJqncr1LjzATBuVUspEWG8NNf%2BDJ7S0SMLsmQIZS%2Buf%2Bw6j49AB3VyN%2BKjK18NRoxQ%3D%3D
        &version=1.0
        &sign_type=RSA2
        &timestamp=1534382890014
        &format=json
		
	下单为POST请求，将content添加进body中则可以发送请求获取返回结果
	
	    {
        	"status": "ok",
        	"data": "32456743343"
        }
