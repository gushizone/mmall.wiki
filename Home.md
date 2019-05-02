> 项目环境部署
>
> - [Windows](https://github.com/gushizone/mmall/wiki/%E7%8E%AF%E5%A2%83%E9%83%A8%E7%BD%B2_windows)
> - [Linux](https://github.com/gushizone/mmall/wiki/%E7%8E%AF%E5%A2%83%E9%83%A8%E7%BD%B2_Linux)

# 技术要点

## 常用对象和设计思想

- **通用类**

  | 通用类                  | 说明                                                         |
  | ----------------------- | ------------------------------------------------------------ |
  | `Const`                 | 常量类，封装所有可见常量。（可以直接使用 `==` 进行比较）     |
  | `ResponseCode`          | 响应编码的枚举类。                                           |
  | **`ServerResponse<T>`** | [ServerResponse<T>](<https://github.com/gushizone/mmall/blob/v1.0/src/main/java/org/mmall/common/ServerResponse.java>) 高复用服务响应对象。 |
  | `TokenCache`            | [Guava Cache](https://github.com/google/guava/wiki/CachesExplained) 通用类。用于存放 `token` 。 |

- **常用工具类**

  | 常用工具类            | 说明                                       |
  | ---------------- | ---------------------------------------- |
  | `MD5Util`        | 带 `slat` 盐值的加密实现。                        |
  | `PropertiesUtil` | web项目 `Properties` 属性文件的读取。              |
  | `DateTimeUtil`   | 利用 `joda-time` 进行日期格式化。                  |
  | `BigDecimalUtil` | 利用 `BigDecimal` 进行商业运行（解决 `Java浮点型` 运算精度丢失问题）。 |
  | `FTPUtil`        | 利用 `FTPClient` 进行上传（多服务器）。               |

# 开发利器（//TODO）



# 门户

## 用户接口

- **用户登陆 & 登出**

  > session记录用户 & session移除

- **用户名注册** 

  > 用户名 / 邮箱实时验证。

- **用户信息** 

  - 从session获取当前用户信息 

  - 从数据库获取当前用户详细信息。

  - 修改用户信息：防止 **`横向越权`** 。

    > 只可修改当前登陆用户。

- **重置密码** 

  - 已知密码重置：防止 **`横向越权`** 。

    > 验证旧密码并只可修改session当前记录的用户。

  - 忘记密码重置：防止 **`横向越权`** 。

    > 在检查密保问题成功后，会生成随机 `token` ，传会前台并放入 **`Guava Cache`** 中；
    >
    > 在重置密码时验证前台查参的 `token` 和 `Cache` 中的比较。

    > 这个 `token` 的作用和旧密码作用相同。

    - 获取密码问题
    - 检查密保问题答案
    - 重置密码

## 产品接口

> 新建vo： `ProductDetailVo` ， `ProductListVo` 。
>
> - **`guava`** ：工具类使用。
> - **`joda-time`** ：对时间类型进行格式化 。

- **获取产品详情**

  > 根据id获取，根据需求，只对在售状态的产品进行展示。

- **产品搜索**

  > 根据品类id或关键字搜索，返回列表。

  - 拼接模糊查询。
  - 空结果集分页处理。
  - **`pageHelper动态排序`** 。

## 购物车接口

> 新建vo：`CartProductVo` ， `CartVo` 。
>
> - **Java浮点型运算丢失精度** ：使用 `BigDecimal` 的 `String` 型构造器等。
> - 统一重载购物车数据：根据库存和需求进行限制处理。

- **查询购物车**

- **购物车添加商品** 

  > 购物车内是否存在该商品条目。

- **更新购物车**

- **从购物车内删除商品**

  > 支持批量删除，使用 `,` 分隔： `guava` 的 `Splitter` 。

- **勾选选中操作**

  > 复用实现：全选，全反选，单选，取消单选。

- **获取购物车内商品总数**

  > 使用 `mysql` 的 **`ifnull`** 避免 `null` 无法被 `dao` 的 `int` 接收。

## 收货地址接口

> 对于用户隐私信息，时刻注意 `横向越权问题` 。

- **增加收货地址**

  > **获取自增主键** ：`useGeneratedKeys="true" keyProperty="id"` 等。

- **删除收货地址**

- **修改收货地址**

- **查询单个收货地址**

- **查询所有收货地址**

## 订单接口-支付接口★

> [集成支付宝的扫码支付功能](https://github.com/gushizone/mmall/wiki/alipay)

- **订单支付（预下单）**

  > 整合支付宝扫码支付预下单功能。

- **支付宝回调（完成交易）**

  - [SDK验签](https://github.com/gushizone/mmall/blob/da2015d0b6de4857d55b6c6dc63f118093dfc773/src/main/java/org/mmall/controller/protal/OrderController.java#L72-L101)
  - `自行验证` 及 `过滤重复通知`
  - `修改订单状态` 及 `记录支付信息`

- **查询订单支付状态**

  > 轮询接口（数据库）

## 订单接口

- **创建订单** 

  - `mybatis批量插入`

  - `订单号生成`

    > 考虑因素：`销量隐藏` ，`分布式` 

- **取消订单**

- **订单预览**

- **获取订单详情**

- **获取订单列表**

# 后台

## 用户接口

- **管理员登陆**

  > 避免 **`纵向越权`** ，验证用户角色。

## 品类接口

- **获取品类子节点（平级）**

- **增加品类节点**

- **修改品类名字**

- **获取当前分类id及递归子节点id**

  > 基于java的 **递归算法** ，**去重** 。

## 产品接口

> 新建vo： `ProductDetailVo` ， `ProductListVo` 。
>
> - **`guava`** ：工具类使用。
> - **`joda-time`** ：对时间类型进行格式化 。

- **产品保存**

  > 根据参数有无id，决定add/update

- **产品上下架**

- **获取产品详情**

- **获取所有产品列表**

  - **`利用pageHelper分页`**

- **搜索产品**

  > 根据id或名字搜索。

- **文件上传（图片）**

  - **`流读取Properties配置`** 。
  - **`利用 FTPClient 和SpringMVC文件上传，支持多服务器`** 。

- **富文本图片上传**

  > 配合前端 **`simditor` 插件** ，上传图片富文本。

## 订单接口

- **获取订单列表**
- **获取订单详情**
- **搜素订单**
- **发货**

# 附录

## 横向越权 & 纵向越权

> 常见的安全漏洞。

- **横向越权** ：攻击者尝试访问与他拥有相同权限的用户资源。
- **纵向越权** ：低级别攻击者尝试访问高级别用户的资源。

## 表结构

> **后悔药-时间戳** ：`create_time` ， `update_time` 。

- **用户表** 

  > 密码使用MD5非对称加密。

  ````sql
  CREATE TABLE `mmall_user` (
    `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '用户表id',
    `username` varchar(50) NOT NULL COMMENT '用户名',
    `password` varchar(50) NOT NULL COMMENT '用户密码，MD5加密',
    `email` varchar(50) DEFAULT NULL,
    `phone` varchar(20) DEFAULT NULL,
    `question` varchar(100) DEFAULT NULL COMMENT '找回密码问题',
    `answer` varchar(100) DEFAULT NULL COMMENT '找回密码答案',
    `role` int(4) NOT NULL COMMENT '角色0-管理员,1-普通用户',
    `create_time` datetime NOT NULL COMMENT '创建时间',
    `update_time` datetime NOT NULL COMMENT '最后一次更新时间',
    PRIMARY KEY (`id`),
    UNIQUE KEY `user_name_unique` (`username`) USING BTREE
  ) ENGINE=InnoDB AUTO_INCREMENT=22 DEFAULT CHARSET=utf8;
  ````

- **品类表** 

  > 允许无限递归。

  ````sql
  CREATE TABLE `mmall_category` (
    `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '类别Id',
    `parent_id` int(11) DEFAULT NULL COMMENT '父类别id当id=0时说明是根节点,一级类别',
    `name` varchar(50) DEFAULT NULL COMMENT '类别名称',
    `status` tinyint(1) DEFAULT '1' COMMENT '类别状态1-正常,2-已废弃',
    `sort_order` int(4) DEFAULT NULL COMMENT '排序编号,同类展示顺序,数值相等则自然排序',
    `create_time` datetime DEFAULT NULL COMMENT '创建时间',
    `update_time` datetime DEFAULT NULL COMMENT '更新时间',
    PRIMARY KEY (`id`)
  ) ENGINE=InnoDB AUTO_INCREMENT=100032 DEFAULT CHARSET=utf8;
  ````

- **产品表** 

  ````sql
  CREATE TABLE `mmall_product` (
    `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '商品id',
    `category_id` int(11) NOT NULL COMMENT '分类id,对应mmall_category表的主键',
    `name` varchar(100) NOT NULL COMMENT '商品名称',
    `subtitle` varchar(200) DEFAULT NULL COMMENT '商品副标题',
    `main_image` varchar(500) DEFAULT NULL COMMENT '产品主图,url相对地址',
    `sub_images` text COMMENT '图片地址,json格式,扩展用',
    `detail` text COMMENT '商品详情',
    `price` decimal(20,2) NOT NULL COMMENT '价格,单位-元保留两位小数',
    `stock` int(11) NOT NULL COMMENT '库存数量',
    `status` int(6) DEFAULT '1' COMMENT '商品状态.1-在售 2-下架 3-删除',
    `create_time` datetime DEFAULT NULL COMMENT '创建时间',
    `update_time` datetime DEFAULT NULL COMMENT '更新时间',
    PRIMARY KEY (`id`)
  ) ENGINE=InnoDB AUTO_INCREMENT=31 DEFAULT CHARSET=utf8;
  ````

- **购物车表** 

  ````sql
  CREATE TABLE `mmall_cart` (
    `id` int(11) NOT NULL AUTO_INCREMENT,
    `user_id` int(11) NOT NULL,
    `product_id` int(11) DEFAULT NULL COMMENT '商品id',
    `quantity` int(11) DEFAULT NULL COMMENT '数量',
    `checked` int(11) DEFAULT NULL COMMENT '是否选择,1=已勾选,0=未勾选',
    `create_time` datetime DEFAULT NULL COMMENT '创建时间',
    `update_time` datetime DEFAULT NULL COMMENT '更新时间',
    PRIMARY KEY (`id`),
    KEY `user_id_index` (`user_id`) USING BTREE
  ) ENGINE=InnoDB AUTO_INCREMENT=129 DEFAULT CHARSET=utf8;
  ````

- **收货地址表** 

  ````sql
  CREATE TABLE `mmall_shipping` (
    `id` int(11) NOT NULL AUTO_INCREMENT,
    `user_id` int(11) DEFAULT NULL COMMENT '用户id',
    `receiver_name` varchar(20) DEFAULT NULL COMMENT '收货姓名',
    `receiver_phone` varchar(20) DEFAULT NULL COMMENT '收货固定电话',
    `receiver_mobile` varchar(20) DEFAULT NULL COMMENT '收货移动电话',
    `receiver_province` varchar(20) DEFAULT NULL COMMENT '省份',
    `receiver_city` varchar(20) DEFAULT NULL COMMENT '城市',
    `receiver_district` varchar(20) DEFAULT NULL COMMENT '区/县',
    `receiver_address` varchar(200) DEFAULT NULL COMMENT '详细地址',
    `receiver_zip` varchar(6) DEFAULT NULL COMMENT '邮编',
    `create_time` datetime DEFAULT NULL,
    `update_time` datetime DEFAULT NULL,
    PRIMARY KEY (`id`)
  ) ENGINE=InnoDB AUTO_INCREMENT=30 DEFAULT CHARSET=utf8;
  ````

- **订单表**

  ````sql
  CREATE TABLE `mmall_order` (
    `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '订单id',
    `order_no` bigint(20) DEFAULT NULL COMMENT '订单号',
    `user_id` int(11) DEFAULT NULL COMMENT '用户id',
    `shipping_id` int(11) DEFAULT NULL,
    `payment` decimal(20,2) DEFAULT NULL COMMENT '实际付款金额,单位是元,保留两位小数',
    `payment_type` int(4) DEFAULT NULL COMMENT '支付类型,1-在线支付',
    `postage` int(10) DEFAULT NULL COMMENT '运费,单位是元',
    `status` int(10) DEFAULT NULL COMMENT '订单状态:0-已取消-10-未付款，20-已付款，40-已发货，50-交易成功，60-交易关闭',
    `payment_time` datetime DEFAULT NULL COMMENT '支付时间',
    `send_time` datetime DEFAULT NULL COMMENT '发货时间',
    `end_time` datetime DEFAULT NULL COMMENT '交易完成时间',
    `close_time` datetime DEFAULT NULL COMMENT '交易关闭时间',
    `create_time` datetime DEFAULT NULL COMMENT '创建时间',
    `update_time` datetime DEFAULT NULL COMMENT '更新时间',
    PRIMARY KEY (`id`),
    UNIQUE KEY `order_no_index` (`order_no`) USING BTREE
  ) ENGINE=InnoDB AUTO_INCREMENT=118 DEFAULT CHARSET=utf8;
  ````

- **订单子表**

  ````sql
  CREATE TABLE `mmall_order_item` (
    `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '订单子表id',
    `user_id` int(11) DEFAULT NULL,
    `order_no` bigint(20) DEFAULT NULL,
    `product_id` int(11) DEFAULT NULL COMMENT '商品id',
    `product_name` varchar(100) DEFAULT NULL COMMENT '商品名称',
    `product_image` varchar(500) DEFAULT NULL COMMENT '商品图片地址',
    `current_unit_price` decimal(20,2) DEFAULT NULL COMMENT '生成订单时的商品单价，单位是元,保留两位小数',
    `quantity` int(10) DEFAULT NULL COMMENT '商品数量',
    `total_price` decimal(20,2) DEFAULT NULL COMMENT '商品总价,单位是元,保留两位小数',
    `create_time` datetime DEFAULT NULL,
    `update_time` datetime DEFAULT NULL,
    PRIMARY KEY (`id`),
    KEY `order_no_index` (`order_no`) USING BTREE,
    KEY `order_no_user_id_index` (`user_id`,`order_no`) USING BTREE
  ) ENGINE=InnoDB AUTO_INCREMENT=135 DEFAULT CHARSET=utf8;
  ````

- **支付信息表**

  ````sql
  CREATE TABLE `mmall_pay_info` (
    `id` int(11) NOT NULL AUTO_INCREMENT,
    `user_id` int(11) DEFAULT NULL COMMENT '用户id',
    `order_no` bigint(20) DEFAULT NULL COMMENT '订单号',
    `pay_platform` int(10) DEFAULT NULL COMMENT '支付平台:1-支付宝,2-微信',
    `platform_number` varchar(200) DEFAULT NULL COMMENT '支付宝支付流水号',
    `platform_status` varchar(20) DEFAULT NULL COMMENT '支付宝支付状态',
    `create_time` datetime DEFAULT NULL COMMENT '创建时间',
    `update_time` datetime DEFAULT NULL COMMENT '更新时间',
    PRIMARY KEY (`id`)
  ) ENGINE=InnoDB AUTO_INCREMENT=63 DEFAULT CHARSET=utf8;
  ````



