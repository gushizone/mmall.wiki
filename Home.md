# 技术点

## 常用对象和设计思想

- **通用类**

  | 通用类                     | 说明                                       |
  | ----------------------- | ---------------------------------------- |
  | `Const`                 | 常量类，封装所有可见常量。（可以直接使用 `==` 进行比较）          |
  | `ResponseCode`          | 响应编码的枚举类。                                |
  | **`ServerResponse<T>`** | [ServerResponse<T>]() 高复用服务响应对象。         |
  | `TokenCache`            | [Guava Cache](https://github.com/google/guava/wiki/CachesExplained) 通用类。用于存放 `token` 。 |

- **常用工具类**

  | 常用工具类            | 说明                |
  | ---------------- | ----------------- |
  | `MD5Util`        | 带 `slat` 盐值的加密实现。 |
  | `PropertiesUtil` | web项目属性文件的读取。     |

# 开发利器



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

# 后台

## 用户接口

- 管理员登陆

  > 反正 **`纵向越权`** ，验证用户角色。

# 附录

### 横向越权 & 纵向越权

> 常见的安全漏洞。

- **横向越权** ：攻击者尝试访问与他拥有相同权限的用户资源。
- **纵向越权** ：低级别攻击者尝试访问高级别用户的资源。

### 表结构

- 用户表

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

  ​