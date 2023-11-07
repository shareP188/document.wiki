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
