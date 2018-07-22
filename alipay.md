#  集成支付宝的支付功能

> **利用官方Demo，快速集成支付宝`当面付-扫码支付`** 

-  **下载并调试 [当面付Demo](https://support.open.alipay.com/docs/doc.htm?spm=a219a.7386797.0.0.k0rwWc&treeId=193&articleId=105201&docType=1)** 

  - [修改属性文件](https://github.com/gushizone/mmall/wiki/alipay#zfbinfoproperties) 并运行。

    > 若请求成功并响应了二维码链接，即表示成功。

- **文件转移**

  > 将调试成功的Demo中的核心文件 复制到 项目中。
  >
  > 将 `com.alipay.demo.trade.Main` 和 `com.alipay.demo.trade.DemoHbRunner` ，转移至项目，运行 `Main` 验证转移成功。

  - 属性文件： `zfbinfo.properties` 
  - [SDK](https://github.com/gushizone/mmall/wiki/alipay#sdk%E6%B7%BB%E5%8A%A0)

- **[核心代码整合](https://github.com/gushizone/mmall/blob/da2015d0b6de4857d55b6c6dc63f118093dfc773/src/main/java/org/mmall/service/impl/OrderServiceImpl.java#L77-L199)**

  ```
  1. 组装 支付宝订单参数
  2. 组装 支付宝商品明细列表
  3. 设置 支付宝请求参数（注意回调地址修改）
  4. 初始化 支付宝当面付服务（AlipayTradeService）
  5. 发起 支付宝预下单请求
  6. 解析 支付宝交易响应对象（二维码）
  ```

## 相关资源

开发者需要使用 [蚂蚁沙箱环境](https://openhome.alipay.com/platform/appDaily.htm) 来进行模拟支付宝支付。

> **`蚂蚁沙箱环境`** ： 协助开发者进行 **接口功能开发** 及 **主要功能联调的辅助环境** ，沙箱环境模拟了开放平台部分产品的主要功能和主要逻辑（具体参考 [沙箱支持产品列表](https://docs.open.alipay.com/200/105311#s2) ）。

> **注意** ：
>
> - 沙箱环境会定时维护，在维护时间内部分功能不可用。
> - 截止目前，沙箱工具仅支持安卓版本，没有IOS版。
> - **该项目主要使用的是 `当面付` 的 `扫码支付` 功能**

| 对接支付宝的相关资源                               | 说明                                       |
| ---------------------------------------- | ---------------------------------------- |
| [沙箱环境](https://openhome.alipay.com/platform/appDaily.htm) | `沙箱配置` 和 `沙箱工具获取` 等。                     |
| [沙箱环境使用说明](https://docs.open.alipay.com/200/105311) | **`如何使用沙箱`** , `沙箱调试常见异常` , `沙箱支持产品列表` 。 |
| [当面付产品介绍](https://docs.open.alipay.com/194/105072#s1) | `条码支付` , **`扫码支付`** , `云监控` 等            |
| [扫码支付接入指引](https://docs.open.alipay.com/194/106078) | 扫码支付的接入流程。（开发时，部分功能了解即可）                 |
| **[当面付快速接入](https://docs.open.alipay.com/194/105170)** | `条码支付` , **`扫码支付`** , `退款` , `对账` , **`接口调用结果码`** 等。 |
| [当面付接入必读](https://docs.open.alipay.com/194/105322) | **`商户接入规范标准化`** , **`避免单边账`** 。          |
| [当面付进阶功能](https://docs.open.alipay.com/194/105190) | `优惠金额` , `指定收款支付宝账号` , `商品信息同步` 。        |
| **[当面付异步通知-仅用于扫码支付](https://docs.open.alipay.com/194/103296)** | **`支付宝回调字段说明`** , `服务器异步通知页面特性` , **`异步返回结果的验签`** 。 |
| [当面付SDK&Demo](https://support.open.alipay.com/docs/doc.htm?spm=a219a.7386797.0.0.k0rwWc&treeId=193&articleId=105201&docType=1) | **[开放平台服务端SDK](https://docs.open.alipay.com/54/103419)** , `当面付Demo` 。 |
| [生成RSA密钥](https://docs.open.alipay.com/291/105971) | `RSA密钥工具` , `使用说明` 等。                    |
| [线上创建应用说明](https://docs.open.alipay.com/200/105310) | `实际上线流程` 等。                              |

### 扫码支付主业务流程

![支付宝扫码支付主业务流程](https://raw.githubusercontent.com/gushizone/MyNotes/master/%E6%94%AF%E4%BB%98%E5%B9%B3%E5%8F%B0/alipay/%E6%94%AF%E4%BB%98%E5%AE%9D%E6%89%AB%E7%A0%81%E6%94%AF%E4%BB%98%E4%B8%BB%E4%B8%9A%E5%8A%A1%E6%B5%81%E7%A8%8B.png)

### 扫码支付接口调用流程

> 本项目没有使用 `alipay.trade.query` 主动轮询支付宝的获取交易状态。// TODO

![扫码支付接口调用流程](https://raw.githubusercontent.com/gushizone/MyNotes/master/%E6%94%AF%E4%BB%98%E5%B9%B3%E5%8F%B0/alipay/%E6%89%AB%E7%A0%81%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E6%B5%81%E7%A8%8B.jpg)

## `zfbinfo.properties`

> - 注意切换 `支付宝网关` 。
> - 填写 `pid` 和 `appid` 。
> - [生成RSA](https://docs.open.alipay.com/291/105971) `私钥` 和 `公钥` ，并将 `RSA公钥` 配置到沙箱应用从而获取 `支付宝公钥`  。
> - 填写 `private_key` , `public_key` , `alipay_public_key` ，并确保 `sign_type` 与之对应。 

````properties
# 支付宝整合信息

# 支付宝网关名、partnerId和appId（注意调试和上线时的网关切换，dev为沙箱调试网关）
# open_api_domain = https://openapi.alipay.com/gateway.do
open_api_domain = https://openapi.alipaydev.com/gateway.do
mcloud_api_domain = http://mcloudmonitor.com/gateway.do
# pid 即 商户UID
pid = 此处填写你的PID
appid = 此处填写你当面付的APPID

# RSA私钥、公钥和支付宝公钥（https://docs.open.alipay.com/291/105971）
private_key = 此处填写你的商户私钥且转PKCS8格式
public_key = 此处填写你的商户公钥

#SHA1withRsa对应支付宝公钥
#alipay_public_key = 将SHA1公钥配置到沙箱应用上，即可获得

#SHA256withRsa对应支付宝公钥（推荐）
alipay_public_key = 将SHA256公钥配置到沙箱应用上，即可获得

# 签名类型: RSA->SHA1withRsa,RSA2->SHA256withRsa
sign_type = RSA2
# 当面付最大查询次数和查询间隔（毫秒）
max_query_retry = 5
query_duration = 5000

# 当面付最大撤销次数和撤销间隔（毫秒）
max_cancel_retry = 3
cancel_duration = 2000

# 交易保障线程第一次调度延迟和调度间隔（秒）
heartbeat_delay = 5
heartbeat_duration = 900
````

## SDK添加

### Ⅰ 直接添加maven依赖。（//TODO）

>  未尝试。

### Ⅱ 从官方Demo中获取

- 将Demo中 `WEB-INF/lib` 下相关 jar，转移到项目的相同位置，并在本地IDE中加载。

  ````wiki
  alipay-sdk-java20161213173952.jar
  alipay-trade-sdk-20161215-source.jar
  alipay-trade-sdk-20161215.jar
  alipay-sdk-java20161213173952-source.jar
  ````

- **[配置maven](https://github.com/gushizone/mmall/blob/da2015d0b6de4857d55b6c6dc63f118093dfc773/pom.xml#L205-L240)，确保 `lib` 目录，在打包时被包含。** 

- 添加SDK所依赖的通用jar。（pom或lib）


## 异步通知

> 仅限 `当面付-扫码支付`

- **SDK验签** 

  > [文档](https://docs.open.alipay.com/194/103296#s4)， [示例](https://github.com/gushizone/mmall/blob/da2015d0b6de4857d55b6c6dc63f118093dfc773/src/main/java/org/mmall/controller/protal/OrderController.java#L72-L101)

- **自行验证** 及 **过滤重复通知**

- **修改订单状态** 及 **记录支付信息**


## 主动轮询（//TODO）

> 本项目没有使用 `alipay.trade.query` 主动轮询支付宝的获取交易状态。// TODO

# 附录

## NATAPP - 内网穿透

> 让外网可以直接访问本地Web应用，接受支付宝的回调。

[NATAPP快速入门](https://natapp.cn/article/natapp_newbie)

````wiki
# 运行
natapp -authtoken=隧道authtoken
````

> **免费隧道的域名是随机分配的，每次调试时，注意修改项目中的回调地址。** 

## Tomcat远程Debug（//TODO）

