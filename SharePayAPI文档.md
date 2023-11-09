![](https://raw.githubusercontent.com/shareP188/document/4f1c785ca9adeb9f672d7cf5722ac6d8568916ee/logo.svg)

# 加密规则
**1.将所有需要签名的字段按照 ASCII 码从小到大进行排序，并按照 key=value&key=value 的格式拼接字符串，最后在字符串后面拼接商户密钥用 &key=x 进行拼接，生成待签名 signStr 字符串。**

**2.对生成的 signStr 字符串进行 MD5 签名，得到小写签名值。**

**3.除了 sign 以外所有不为空的参数都需要参与签名。**

**加密示例**

**加密前串排序如下：**
goods_name=test&mch_id=MTE4MDAxMDAx&mch_order_no=AA20230411130974&mch_return_msg=test&notify_url=https://localhost:8080/notify&order_date=2023-04-13 13:09:00&page_url=https://wwww.baidu.com&pay_type=YS_INR_IN&trade_amount=100&key=3db8ef6650b247f6be3e1937a19143f6



**加密结果：**
e5f9c44e66422faf8331d42b715091df


# 代收下单
**接口请求地址：/pay/create**

**请求方式：POST**

**请求头：application/x-www-form-urlencoded**


**参数定义如下**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|mch_id|商户号|String|Y|平台分配唯一|
|notify_url|异步通知地址|String|Y|不超过 200 字节,支付成功后发起,不能携带参数|
|page_url|同步跳转地址|String|N|不超过 200 字节,支付成功后跳转地址,不能携带参数|
|mch_order_no|商家订单号|String|Y|保证每笔订单唯一|
|pay_type|支付类型|String|Y|请查阅商户后台通道编码|
|trade_amount|交易金额|String|Y|当地货币  精确到元|
|order_date|订单时间|String|Y|时间格式(北京时间) yyyy-MM-dd HH:mm:ss|
|bank_code|银行代码|String|N|网银通道必填，其他类型一定不能填该参数|
|goods_name|商品名称|String|Y|不超过 50 字节|
|mch_return_msg|透传参数|String|N|不超过200字节|
|payer_phone|手机号码|String|N|付款人手机号码,肯尼亚代收必填(手机号前需加上国际区号,例:254798371123|
|sign|签名|String|Y|不参与签名|

**请求参数签名串（bank_code只有网银通道才需要，其他通道一定不能填）:**
goods_name=test&mch_id=MTE4MDAxMDAx&mch_order_no=AA20230411130974&mch_return_msg=test&notify_url=https://localhost:8080/notify&order_date=2023-04-13 13:09:00&page_url=https://wwww.baidu.com&pay_type=YS_INR_IN&trade_amount=100&key=3db8ef6650b247f6be3e1937a19143f6

**请求参数示例：**
参数值为空不参与签名也不需要提交该参数

```
{goods_name=test, mch_id=MTE4MDAxMDAx, mch_order_no=AA20230411130974, mch_return_msg=test, notify_url=https://localhost:8080/notify, order_date=2023-04-13 13:09:00, page_url=https://wwww.baidu.com, pay_type=YS_INR_IN, trade_amount=100, sign=e5f9c44e66422faf8331d42b715091df}

```

**同步返回**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|code|响应码|String|Y|SUCCESS：响应成功,FAIL:响应失败|
|message|响应说明|String|Y|响应说明|
|code为SUCCESS才返回下列值|
|sign|签名|String|Y|不参与签名|
|mchId|商户号|String|Y|商户号|
|mchOrderNo|商家订单号|String|Y|商家订单号|
|oriAmount|实际金额|String|Y|实际金额，与订单金额一致|
|tradeAmount|订单金额|String|Y|订单金额|
|orderDate|订单时间|String|Y|订单时间|
|orderNo|平台转账单号|String|Y|平台转账单号|
|tradeResult|下单状态|String|Y|1下单成功，其他失败|
|payUrl|付款链接|String|Y|付款链接|

同步响应JSON参数：
 ``` 
 {
  "sign": "e90c35905184da738ef45d5caecf288a",
  "code": "SUCCESS",
  "tradeResult": "1",
  "tradeMsg": "request success",
  "mchId": "MTMxMTcyMjEx",
  "mchOrderNo": "20231103212029062373",
  "tradeAmount": "101",
  "orderDate": "2023-11-03 21:20:29",
  "orderNo": "3000004773",
  "payUrl": "https://www.baidu.com&tradeAmount"
} 

 ```



**同步响应签名校验源串示例：**
code=SUCCESS&mchId=MTMxMTcyMjEx&mchOrderNo=20231103212029062373&message=request success&orderDate=2023-11-03 21:20:29&orderNo=3000004773&payUrl=https://www.baidu.com&tradeAmount=101&tradeResult=1&key=af9b1992d9b34a9abd8bb5ce2595f2c8


# 代收通知
**订单在支付成功之后，会发送异步支付成功的通知，支付结果需根据后台通知为准。**
**异常未收到通知，平台会按照规律重复发送通知，成功之后是连续发 8 次的。**
**异步通知在处理成功之后需要向平台返回“success”，平台收到 success 后将不会再发送通知。**


**代收通知参数**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|tradeResult|订单状态|String|Y|1：支付成功|
|mchId|商户号|String|Y||
|mchOrderNo|商家订单号|String|Y||
|amount|交易金额|String|Y|交易金额|
|orderDate|订单时间|String|Y||
|orderNo|平台支付订单号|String|Y|
|merRetMsg|透传参数|String|N|下单时未提交则无需参与签名|
|sign|签名|String|Y|不参与签名|

**例如，返回数据post的form形式**

```

{tradeResult=1, amount=100.00, mchId=MTMxMTcyMjEx, orderNo=3000004751, mchOrderNo=AA20230411130976, merRetMsg=test, sign=7283b846f26612337cf5407eb333ecfa, orderDate=2023-09-28 21:40:18}

```

**代收异步通知签名校验源串示例：**
amount=100.00&mchId=MTMxMTcyMjEx&mchOrderNo=AA20230411130976&merRetMsg=test&orderDate=2023-09-28 21:40:18&orderNo=3000004751&tradeResult=1&key=af9b1992d9b34a9abd8bb5ce2595f2c8


# 代付下单

**接口请求地址：/pay/remit**

**请求方式：POST**

**请求头：application/x-www-form-urlencoded**

**请求参数**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|sign|签名|String|Y|不参与签名|
|mch_id|商户代码|String|Y|平台分配唯一|
|mch_transferId|商家转账订单号|String|Y|保证每笔订单唯一|
|transfer_amount|转账金额|String|Y|以当地货币  精确到元|
|apply_date|申请时间|String|Y|时间格式 （北京时间）：yyyy-MM-dd HH:mm:ss|
|bank_code|收款银行代码|String|Y|详见商户后台银行代码表|
|receive_name|收款银行户名|String|Y|银行户名|
|receive_account|收款银行账号|String|Y|银行账号(巴西PIX代付填对应的类型账号)|
|remark|备注|String|N|印度代付必填IFSC码，（哥伦比亚、厄瓜多尔、埃及、澳大利亚填写证件号码），秘鲁必填CCI码|
|back_url|异步通知地址|String|N|若填写则需参与签名,不能携带参数|
|receiver_telephone|收款人手机号码|String|N|若填写则需参与签名(肯尼亚、加纳、埃及代付必填)|
|以下参数仅**巴西PIX代付、加纳代付、玻利维亚代付、危地马拉代付**需要填写|
|document_type|密钥类型|String|N|PIX填写(CPF,CNPJ,PHONE, EMAIL,EVP)**请注意！！！账号是CPF税号这里就填CPF、是手机号就填PHONE、是邮箱就填EMAIL！！！**<br><br>**加纳**手机号代付填写运营商，常用运营商：MTN、Vodafone、AirtelTigo大小写敏感(可根据实际情况传值)<br>注：加纳手机号代付银行编码(bank_code)填写GHSMTN <br><br>危地马拉 Monetaria、Ahorro、Préstamo、Tarjeta de crédito 这是必须的|
|document_id|巴西证件号码|String|N|** 巴西代付 填 CPF 账号** <br><br>**加纳银行代付**填写身份证号码（必填）<br><br>  **玻利维亚代付** 收款人身份证号CI|
|以下参数仅欧美代付需要填写|
|aba|美国金融机构识别码|String|N|ABA中转号码，也称为ABA路由或路由传输号码，用于识别特定的美国金融机构，并出现在标准支票上。它是每个银行的9位数字地址|
|bank_address|银行地址|String|N|银行地址|
|user_address|收款人地址|String|N|收款人地址|

**特别提醒**
- PIC代付所需参数为(document_id)
- PIX代付所需参数为(document_id、document_type)
- 银行卡代付所需参数为(account_digit、document_id、document_type、account_type)
- 加纳手机号代付额外所需参数为(document_type、receiver_telephone)
- 加纳银行代付额外所需参数为(document_id、receiver_telephone)
- 玻利维亚代付银行代付额外所需参数为(document_id)
- 危地马拉代付银行代付额外所需参数为(document_type)

**请求参数签名串(如果非必填参数，只要提交的也要参与签名):**
apply_date=2023-08-23 11:33:59&back_url=http://www.baidu.com/notify.jsp&bank_code=IDPT0001&mch_id=MTMxMTcyMjEx&mch_transferId=20201201113326&receive_account=12345678901010106&receive_name=testmay&remark=IFSC0234567&transfer_amount=20&key=af9b1992d9b34a9abd8bb5ce2595f2c8

**请求参数示例**

```
{bank_code=IDPT0001, apply_date=2023-08-23 11:33:59, receive_account=12345678901010106, transfer_amount=20, back_url=20201201113319, receive_name=testmay, sign=c896803b8d8c1e9a756cd8d5a1810af9, remark=IFSC0234567, mch_id=MTMxMTcyMjEx, mch_transferId=20201201113326}

```

**代付请求同步响应返回 json 数据**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|code|响应码|String|Y|SUCCESS：响应成功,FAIL:响应失败|
|message|响应信息|String|Y|响应信息|
|以下参数只有响应成功才有值|
|sign|签名|String|Y|不参与签名|
|mchId|商户代码|String|Y|商户代码|
|merTransferId|商家转账单号|String|Y|商家转账单号|
|transferAmount|转账金额|String|Y|转账金额|
|applyDate|订单时间|String|Y|订单时间|
|tradeNo|平台转账单号|String|Y|平台转账单号|
|tradeResult|是否转账成功状态|String|Y|详见附录代付结果|

**例如，返回数据**

 ``` 
 {
  "sign": "444cb4e0a50e6ffd81c051c45d5bc46f",
  "code": "SUCCESS",
  "mchId": "MTMxMTcyMjEx",
  "merTransferId": "20201201113326",
  "transferAmount": "20",
  "applyDate": "2023-08-23 11:33:59",
  "tradeNo": "41350002112",
  "tradeResult": "0",
  "message": created
} 

 ```

# 代付通知

**- 代付成功之后，会发送异步代付成功的通知，代付结果需根据后台通知为准。**
**- 异常未收到通知，平台会按照规律重复发送通知，成功之后是连续发 8 次的。**
**- 异步通知在处理成功之后需要向平台返回“success”，平台收到 success 后将不会再发送通知。**


**代付通知参数**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|tradeResult|订单状态|String|Y|1:代付成功<br/>2:代付失败,以该状态码判断实际代付状态|
|merTransferId|商家转账单号|String|Y|代付使用的转账单号|
|merNo|商户代码|String|Y|平台分配唯一|
|tradeNo|平台订单号|String|Y|平台唯一|
|transferAmount|代付金额|String|Y|元为单位保留俩位小数|
|applyDate|订单时间|String|Y|订单时间|
|code|回调状态|String|Y|默认SUCCESS,此值不代表实际业务状态|
|sign|签名|String|N|不参与签名|

**例如，返回数据post的form形式**

```
{tradeResult=1, code=SUCCESS, merTransferId=20201201113326, merNo=MTMxMTcyMjEx, tradeNo=41350002112, transferAmount=20.00, sign=2da7aa7254e6dba80d1a24a38b00fd5c, applyDate=2023-08-23 11:33:59}

```

**代付异步通知签名校验源串示例：**
applyDate=2023-08-23 11:33:59&code=SUCCESS&merNo=MTMxMTcyMjEx&merTransferId=20201201113326&tradeNo=41350002112&tradeResult=1&transferAmount=20.00&key=af9b1992d9b34a9abd8bb5ce2595f2c8


# 代付查询

**接口请求地址：/query/remit**

**请求方式：POST**

**请求头：application/x-www-form-urlencoded**

**在代付成功未收到后台通知可调用此接口进行代付支付状态查询**
**一般发起时间在代付发起之后的2-3分钟之后进行查询，频率为5分钟一次请求**

**请求参数**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|sign|签名|String|Y|不参与签名|
|mch_id|商户代码|String|Y|平台分配唯一|
|mch_transferId|商家转账单号|String|Y|代付使用的转账单号|

**请求参数签名源串**
mch_id=MTMxMTcyMjEx&mch_transferId=20201201113319&key=af9b1992d9b34a9abd8bb5ce2595f2c8

**请求参数示例**

```
{sign=1dd9587d0265263f4b52888349bdf1fa, mch_id=MTMxMTcyMjEx, mch_transferId=20201201113319}

```

**代付查询同步响应返回 json 数据**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|code|响应码|String|Y|SUCCESS：响应成功,FAIL:响应失败|
|message|响应信息|String|Y|响应信息|
|以下参数只有响应成功才有值|
|mchId|商户号|String|Y|
|merTransferId|商家转账单号|String|Y|
|transferAmount|转账金额|String|Y|
|tradeResult|业务结果|String|Y|0:申请成功<br/>1:转账成功<br/>2:转账失败<br/>3:转账拒绝<br/>4:处理中|
|applyDate|申请时间|String|Y|
|tradeNo|平台转账单号|String|Y|
|sign|签名|String|Y|不参与签名|

**例如，返回数据**

 
 ``` 
 {
  "mchId": "MTMxMTcyMjEx",
  "mchTransferId": "20201201113319",
  "transferAmount": 20.00,
  "applyDate": "2023-08-23 11:33:59",
  "code": "SUCCESS",
  "tradeResult": 0,
  "tradeNo": "41350002109",
  "sign": "5290906b5c74c8618e4284e006ced5a7",
  "message": query success
} 

 ```

**代付查询签名校验源串示例：**
applyDate=2023-08-23 11:33:59&code=SUCCESS&mchId=MTMxMTcyMjEx&mchTransferId=20201201113319&message=query success&tradeNo=41350002109&tradeResult=0&transferAmount=20.00&key=af9b1992d9b34a9abd8bb5ce2595f2c8

# 余额查询
**接口请求地址：/query/account**

**请求方式：POST**

**请求头：application/x-www-form-urlencoded**

**请求参数**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|sign|签名|String|Y|不参与签名|
|mch_id|商户代码|String|Y|平台分配唯一|

**请求参数签名源串**
mch_id=MTMxMTcyMjEx&key=af9b1992d9b34a9abd8bb5ce2595f2c8

**请求参数示例**
```
{sign=4c3c55186bd3cea017e54ba0f2d3ebef, mch_id=MTMxMTcyMjEx}

```

**余额查询请求同步响应返回 json 数据**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|code|响应状态|String|Y|SUCCESS：响应成功,FAIL:响应失败|
|message|响应信息|String|Y|响应信息|
|以下参数只有响应成功才有值|
|sign|签名|String|Y|不参与签名|
|mchId|商家号|String|Y|平台唯一分配|
|amount|总金额|String|Y|商户总金额|
|frozenAmount|冻结金额|String|Y|商户冻结金额|
|availableAmount|可用金额|String|Y|商户可用金额|

**例如，返回数据**

 ``` 
 {
  "mchId": "123123666",
  "amount": 855,
  "frozenAmount": 53,
  "availableAmount": 802,
  "respCode": "SUCCESS",
  "signType": "MD5",
  "sign": "73c6f66aaaa40bae61be1f80d9505da8",
  "errorMsg": null
} 

 ```

**余额查询签名校验源串示例：**
amount=11560.00&availableAmount=10916.00&code=SUCCESS&frozenAmount=644.00&mchId=MTMxMTcyMjEx&message=query success&key=af9b1992d9b34a9abd8bb5ce2595f2c8