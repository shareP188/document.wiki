![](https://raw.githubusercontent.com/shareP188/document/4f1c785ca9adeb9f672d7cf5722ac6d8568916ee/logo.svg)

# 加密规则
**1.将所有需要签名的字段按照 ASCII 码从小到大进行排序，并按照按照 k=v&k=v 的格式拼接字符串，并在字符串后面拼接商户私钥用 &key=x 进行拼接，生成待签名 queryString 字符串。**

**2.对生成的 queryString 字符串进行 MD5 签名，得到小写签名串。**

**3.除了sign和sign_type以外不为空的参数都需要参与签名(注意：回调以及同步响应的签名方法参数名称为signType)**

**加密示例**

**加密前串排序如下：**
goods_name=test&mch_id=400002002&mch_order_no=1671181335607&notify_url=http://www.baidu.com/&order_date=2022-12-16 17:02:13&pay_type=122&trade_amount=200&version=1.0&key=a3a0b75ae9964c7ab08d8b8125cb6715



**加密结果：**
9f8e1c5bb238c3fc03b656ef47bef874


# 代收下单
**交易请求地址：**

**请求方式**
- POST

**Header：**
|参数名|必选|类型|说明|
| ------------ | ------------ | ------------ | ------------ |
|Content-Type|是|string |application/x-www-form-urlencoded|


**需要直接跳转付款页面，不需要填 version 用post from的形式请求**
**需要返回json数据，务必填上 version=1.0，用curl形式请求**


**参数定义如下**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|version|版本号|String|N|需同步返回JSON 必填，固定值 1.0|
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
|sign_type|签名方式|String|Y|固定值 MD5，不参与签名|
|sign|签名|String|Y|不参与签名|

**请求参数签名串（bank_code只有网银通道才需要，其他通道一定不能填）:**
goods_name=test&mch_id=977977111&mch_order_no=20210422130900&mch_return_msg=test&notify_url=http://mll168.natapp1.cc/paytest/localhostB2C&H5/Notify_Url.jsp&order_date=2021-04-22 13:09:00&page_url=https://wwww.baidu.com&pay_type=101&trade_amount=100&version=1.0&key=xxx

**请求参数：**
参数为空不参与签名也不需要提交该参数
{goods_name=test, mch_id=977977111, mch_order_no=20210422130900, mch_return_msg=test, notify_url=http://mll168.natapp1.cc/paytest/localhostB2C&H5/Notify_Url.jsp, order_date=2021-04-22 13:09:00, page_url=https://wwww.baidu.com, pay_type=101, sign=c387149b46ccf169d83b2a16b2ce1755, sign_type=MD5, trade_amount=100, version=1.0}

**同步返回**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|respCode|响应状态|String|Y|SUCCESS：响应成功 FAIL:响应失败|
|tradeMsg|响应失败原因|String|Y|响应成功时为 request success|
|respCode为SUCCESS才返回下列值|
|signType|签名方式|String|Y|MD5 不参与签名|
|sign|签名|String|Y|不参与签名|
|mchId|商户号|String|Y|商户号|
|mchOrderNo|商家订单号|String	|Y|商家订单号|
|oriAmount|实际金额|String|Y|实际金额，与订单金额一致|
|tradeAmount|订单金额|String|Y|订单金额|
|orderDate|订单时间|String|Y|订单时间|
|orderNo|平台转账单号|String|Y|平台转账单号|
|tradeResult|下单状态|String|Y|1下单成功，其他失败|
|payInfo|付款链接|String|Y|付款链接|

同步响应JSON参数：
 ``` 
 {
  "signType": "MD5",
  "sign": "4ba90c98783a04d2dff2a032148d6d2b",
  "respCode": "SUCCESS",
  "tradeResult": "1",
  "tradeMsg": "request success",
  "mchId": "123456789",
  "mchOrderNo": "2021-04-13 17:32:28",
  "oriAmount": "100",
  "tradeAmount": "100",
  "orderDate": "2021-04-13 17:32:28",
  "orderNo": "300001033",
  "payInfo": "https://www.baidu.com"
} 

 ```



**同步响应签名验证源串形式：**
mchId=123456789&mchOrderNo=2021-04-13 17:32:28&orderDate=2021-04-13 17:32:28&orderNo=300001033&oriAmount=100&payInfo=https://www.baidu.com&respCode=SUCCESS&tradeAmount=100&tradeMsg=request success&tradeResult=1&key=xxx

**注1：(xxx为代收密钥，在商户后台-商户信息可以获取到)**
**注2:（参数为空不参与签名也不需要提交该参数）**

# 代收通知
**订单在支付成功之后，会发送异步支付成功的通知，支付结果需根据后台通知为准。**
**异常未收到通知，平台会按照规律重复发送通知，成功之后是连续发 8 次的。**
**异步通知在处理成功之后需要向平台返回“success”，平台收到 success 后将不会再发送通知。**


**异步通知参数**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|tradeResult|订单状态|String|Y|1：支付成功|
|mchId|商户号|String|Y||
|mchOrderNo|商家订单号|String|Y||
|oriAmount|原始订单金额|String|Y|商家上传的订单金额|
|amount|交易金额|String|Y|实际支付金额|
|orderDate|订单时间|String|Y||
|orderNo|平台支付订单号|String|Y|
|merRetMsg|透传参数|String|N|下单时未提交则无需参与签名|
|signType|签名方式|String|Y|不参与签名|
|sign|签名|String|Y|不参与签名|

**例如，返回数据post的form形式**

amount=50.00&mchId=103001001&mchOrderNo=1685122961&orderDate=2023-05-25 15:25:05&orderNo=7244543042574482&oriAmount=50.00&tradeResult=1&key=a3a0b75ae9964c7ab08d8b8125cb6715


# 代付下单

**代付请求地址:**
**请求方式**
- POST

**Header：**
|参数名|必选|类型|说明|
| ------------ | ------------ | ------------ | ------------ |
|Content-Type|是|string |application/x-www-form-urlencoded|

**返回json数据，用curl形式请求**

**请求参数**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|sign_type|签名方式|String|Y|固定值MD5，不参与签名|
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
|document_id|巴西证件号码|String|N|** 巴西代付 填 CPF 账号** <br><br>**加纳银行代付**填写身份证号码（必填）<br><br>  **玻利维亚代付** 收款人身份证号CI
|
|以下参数仅欧美代付需要填写|
|aba|美国金融机构识别码|String|N|ABA中转号码，也称为ABA路由或路由传输号码，用于识别特定的美国金融机构，并出现在标准支票上。它是每个银行的9位数字地址|
|bank_address |银行地址|String|N|银行地址|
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
apply_date=2020-12-01 11:33:59&back_url=http://www.baidu.com/notify.jsp&bank_code=ABB&mch_id=123456666&mch_transferId=20201201113359&receive_account=12345678901010101&receive_name=testmay&transfer_amount=10000&key=xxx

**代付请求同步响应返回 json 数据**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|respCode|响应状态|String|Y|SUCCESS：响应成功 FAIL:响应失败|
|errorMsg|响应失败原因|String|Y|响应成功时为 null|
|以下参数只有响应成功才有值|
|signType|签名方式|String|Y|MD5 不参与签名|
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
  "signType": "MD5",
  "sign": "cd45a585e2cf3ff687e21dd0e05ced6d",
  "respCode": "SUCCESS",
  "mchId": "123123666",
  "merTransferId": "20190701170443",
  "transferAmount": "50",
  "applyDate": "2019-07-01 17:04:43",
  "tradeNo": "8801029",
  "tradeResult": "0",
  "errorMsg": null
} 

 ```

# 代付通知

**- 代付成功之后，会发送异步代付成功的通知，代付结果需根据后台通知为准。**
**- 异常未收到通知，平台会按照规律重复发送通知，成功之后是连续发 8 次的。**
**- 异步通知在处理成功之后需要向平台返回“success”，平台收到 success 后将不会再发送通知。**


**异步通知参数**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|tradeResult|订单状态|String|Y|1:代付成功<br/>2:代付失败|
|merTransferId|商家转账单号|String|Y|代付使用的转账单号|
|merNo|商户代码|String|Y|平台分配唯一|
|tradeNo|平台订单号|String|Y|平台唯一|
|transferAmount|代付金额|String|Y|元为单位保留俩位小数|
|applyDate|订单时间|String|Y|订单时间|
|version|版本号|String|Y|默认1.0|
|respCode|回调状态|String|Y|默认SUCCESS|
|sign|签名|String|N|不参与签名|
|signType|签名方式|String|N|MD5 不参与签名|

**例如，返回数据post的form形式**

tradeResult=1&merTransferId=20201201113359&merNo=123456666&tradeNo=3000025&transferAmount=10000.00&sign=0f919e357c71c7013665e253cf1d4be7&signType=MD5&applyDate=2020-12-0111:33:59&version=1.0&respCode=SUCCESS


# 代付查询

**代付查询地址:**
**请求方式**
- POST

**Header：**
|参数名|必选|类型|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|Content-Type|是|string |application/x-www-form-urlencoded|

**代付在代付成功未收到后台通知可调用此接口进行代付支付状态查询，**
**一般发起时间在代付发起之后的2-3分钟之后进行查询，频率为5分钟一次请求**

**请求参数**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|sign_type|签名方式|String|Y|MD5不参与签名|
|sign|签名|String|Y|不参与签名|
|mch_id|商户代码|String|Y|平台分配唯一|
|mch_transferId|商家转账单号|String|Y|代付使用的转账单号|

**请求参数签名串(如果非必填参数，只要提交的也要参与签名):**
mch_id=123123666&mch_transferId=20190701170443&key=xxxxx

**代付查询同步响应返回 json 数据**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|respCode|响应状态|String|Y|SUCCESS：响应成功 FAIL:响应失败|
|errorMsg|响应失败原因|String|Y|响应成功时为 null|
|以下参数只有响应成功才有值|
|mchId|商户号|String|Y|
|merTransferId|商家转账单号|String|Y|
|transferAmount|转账金额|String|Y|
|tradeResult|业务结果|String|Y|0:申请成功<br/>1:转账成功<br/>2:转账失败<br/>3:转账拒绝<br/>4:处理中|
|applyDate|申请时间|String|Y|
|tradeNo|平台转账单号|String|Y|
|signType|签名方式|String|Y|MD5不参与签名|
|sign|签名|String|Y|不参与签名|

**例如，返回数据**

 
 ``` 
 {
  "mchId": "123123666",
  "mchTransferId": "20190701170443",
  "transferAmount": 50,
  "applyDate": "2019-07-01 17:04:43",
  "respCode": "SUCCESS",
  "tradeResult": 1,
  "tradeNo": "8800000",
  "signType": "MD5",
  "sign": "d95e221325baaaf16396f323f40b7627",
  "errorMsg": null
} 

 ```

# 余额查询
**查询余额请求地址:**
**请求方式**
- POST

**Header：**
|参数名|必选|类型|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|Content-Type|是|string |application/x-www-form-urlencoded|

**请求参数**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|sign_type|签名方式|String|Y|固定值MD5，不参与签名|
|sign|签名|String|Y|不参与签名|
|mch_id|商户代码|String|Y|平台分配唯一|

**代付请求同步响应返回 json 数据**
|参数值|参数名|类型|是否必填|说明|
| ------------ | ------------ | ------------ | ------------ | ------------ |
|respCode|响应状态|String|Y|SUCCESS：响应成功 FAIL:响应失败|
|errorMsg|响应失败原因|String|Y|响应成功时为 null|
|以下参数只有响应成功才有值|
|signType|签名方式|String|Y|固定值 MD5，不参与签名|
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





