# SAST Link

> v1.0.0

# 用户

## POST 注册

POST /user/register

> Body 请求参数

```yaml
password: xxxxx
```

### 请求参数

| 名称            | 位置   | 类型   | 必选 | 说明 |
| --------------- | ------ | ------ | ---- | ---- |
| REGISTER_TICKET | header | string | 否   | none |
| body            | body   | object | 否   | none |
| password        | body   | string | 否   | none |

> 返回示例

> 200 Response

```json
{
  "Success": true,
  "ErrCode": 0,
  "ErrMsg": "string",
  "Data": null
}
```

### 返回结果

| 状态码 | 状态码含义                                              | 说明 | 数据模型 |
| ------ | ------------------------------------------------------- | ---- | -------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功 | Inline   |

### 返回数据结构

状态码 **200**

| 名称    | 类型    | 必选 | 约束 | 中文名 | 说明 |
| ------- | ------- | ---- | ---- | ------ | ---- |
| Success | boolean | true | none |        | none |
| ErrCode | integer | true | none |        | none |
| ErrMsg  | string  | true | none |        | none |
| Data    | null    | true | none |        | none |

## POST 登录

POST /user/login

非第三方登录。
登录逻辑：首先用户先输入他的用户名，我们会先判断用户名是否存在再进行输入密码环节，如果用户名存在，返回一个 ticket 表示帐号存在并且会带有一个时长(这一步由验证账号有效性这个接口实现)，也就是说用户需要在 ticket 有效期间输入密码。

### 请求参数

| 名称         | 位置   | 类型   | 必选 | 说明           |
| ------------ | ------ | ------ | ---- | -------------- |
| password     | query  | string | 否   | 密码           |
| LOGIN_TICKET | header | string | 否   | 这是一个 token |

> 返回示例

> 200 Response

```json
{
  "Success": true,
  "ErrCode": 0,
  "ErrMsg": "string",
  "Data": {
    "token": "string"
  }
}
```

### 返回结果

| 状态码 | 状态码含义                                              | 说明 | 数据模型 |
| ------ | ------------------------------------------------------- | ---- | -------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功 | Inline   |

### 返回数据结构

状态码 **200**

| 名称    | 类型    | 必选 | 约束 | 中文名 | 说明 |
| ------- | ------- | ---- | ---- | ------ | ---- |
| Success | boolean | true | none |        | none |
| ErrCode | integer | true | none |        | none |
| ErrMsg  | string  | true | none |        | none |
| Data    | object  | true | none |        | none |
| token   | string  | true | none |        | none |

## GET 获取用户基本信息

GET /user/info

> 返回示例

> 200 Response

```json
{
  "Success": true,
  "ErrCode": 0,
  "ErrMsg": "string",
  "Data": {
    "email": "string"
  }
}
```

### 返回结果

| 状态码 | 状态码含义                                              | 说明 | 数据模型 |
| ------ | ------------------------------------------------------- | ---- | -------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功 | Inline   |

### 返回数据结构

状态码 **200**

| 名称    | 类型    | 必选 | 约束 | 中文名 | 说明 |
| ------- | ------- | ---- | ---- | ------ | ---- |
| Success | boolean | true | none |        | none |
| ErrCode | integer | true | none |        | none |
| ErrMsg  | string  | true | none |        | none |
| Data    | object  | true | none |        | none |

## POST 登出

POST /user/logout

### 请求参数

| 名称  | 位置   | 类型   | 必选 | 说明 |
| ----- | ------ | ------ | ---- | ---- |
| TOKEN | header | string | 是   | none |

> 返回示例

> 200 Response

```json
{
  "Success": true,
  "ErrCode": 0,
  "ErrMsg": "string",
  "Data": null
}
```

### 返回结果

| 状态码 | 状态码含义                                              | 说明 | 数据模型 |
| ------ | ------------------------------------------------------- | ---- | -------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功 | Inline   |

### 返回数据结构

状态码 **200**

| 名称    | 类型    | 必选 | 约束 | 中文名 | 说明 |
| ------- | ------- | ---- | ---- | ------ | ---- |
| Success | boolean | true | none |        | none |
| ErrCode | integer | true | none |        | none |
| ErrMsg  | string  | true | none |        | none |
| Data    | object  | true | none |        | none |

# 验证器

## GET 验证帐号有效性

GET /verify/account

这里的验证帐号有效性指的是验证是指帐号否已经注册过

### 请求参数

| 名称     | 位置  | 类型   | 必选 | 说明                                                       |
| -------- | ----- | ------ | ---- | ---------------------------------------------------------- |
| username | query | string | 否   | none                                                       |
| flag     | query | string | 否   | 这个用于判断是登录接口还是注册接口。0 代表注册，1 代表登录 |

> 返回示例

> 200 Response

```json
{
  "Success": true,
  "ErrCode": 0,
  "ErrMsg": "string",
  "Data": {
    "register-ticket": "string"
  }
}
```

### 返回结果

| 状态码 | 状态码含义                                              | 说明 | 数据模型 |
| ------ | ------------------------------------------------------- | ---- | -------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功 | Inline   |

### 返回数据结构

状态码 **200**

| 名称            | 类型    | 必选 | 约束 | 中文名 | 说明                                                           |
| --------------- | ------- | ---- | ---- | ------ | -------------------------------------------------------------- |
| Success         | boolean | true | none |        | none                                                           |
| ErrCode         | integer | true | none |        | none                                                           |
| ErrMsg          | string  | true | none |        | none                                                           |
| Data            | object  | true | none |        | none                                                           |
| register-ticket | string  | true | none |        | 如果是登录则返回 login-ticket 如果是注册则返回 register-ticket |

## GET 发送验证邮件

GET /sendEmail

### 请求参数

| 名称            | 位置   | 类型   | 必选 | 说明                  |
| --------------- | ------ | ------ | ---- | --------------------- |
| REGISTER_TICKET | header | string | 否   | 类似一个 TOKEN 的东西 |

> 返回示例

> 200 Response

```json
{
  "Success": true,
  "ErrCode": 0,
  "ErrMsg": "string",
  "Data": null
}
```

### 返回结果

| 状态码 | 状态码含义                                              | 说明 | 数据模型 |
| ------ | ------------------------------------------------------- | ---- | -------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功 | Inline   |

### 返回数据结构

状态码 **200**

| 名称    | 类型    | 必选 | 约束 | 中文名 | 说明 |
| ------- | ------- | ---- | ---- | ------ | ---- |
| Success | boolean | true | none |        | none |
| ErrCode | integer | true | none |        | none |
| ErrMsg  | string  | true | none |        | none |
| Data    | null    | true | none |        | none |

## POST 验证邮件验证码

POST /verify/captcha

> Body 请求参数

```yaml
captcha: S-TXSD4
```

### 请求参数

| 名称            | 位置   | 类型   | 必选 | 说明              |
| --------------- | ------ | ------ | ---- | ----------------- |
| REGISTER_TICKET | header | string | 否   | 类似 Token 的玩意 |
| body            | body   | object | 否   | none              |
| captcha         | body   | string | 否   | 验证码            |

> 返回示例

> 200 Response

```json
{
  "Success": true,
  "ErrCode": 0,
  "ErrMsg": "string",
  "Data": null
}
```

### 返回结果

| 状态码 | 状态码含义                                              | 说明 | 数据模型 |
| ------ | ------------------------------------------------------- | ---- | -------- |
| 200    | [OK](https://tools.ietf.org/html/rfc7231#section-6.3.1) | 成功 | Inline   |

### 返回数据结构

状态码 **200**

| 名称    | 类型    | 必选 | 约束 | 中文名 | 说明 |
| ------- | ------- | ---- | ---- | ------ | ---- |
| Success | boolean | true | none |        | none |
| ErrCode | integer | true | none |        | none |
| ErrMsg  | string  | true | none |        | none |
| Data    | null    | true | none |        | none |

# 数据模型

<h2 id="tocS_User">User</h2>

<a id="schemauser"></a>
<a id="schema_User"></a>
<a id="tocSuser"></a>
<a id="tocsuser"></a>

```json
{
  "id": 0,
  "nickName": "string",
  "password": "string",
  "QQ_id": "string",
  "Lark_id": "string",
  "Github_id": "string",
  "Wechat_id": "string",
  "E-mail": "string"
}
```

### 属性

| 名称      | 类型    | 必选  | 约束 | 中文名  | 说明 |
| --------- | ------- | ----- | ---- | ------- | ---- |
| id        | integer | true  | none | id      | none |
| nickName  | string  | true  | none | 昵称    | none |
| password  | string  | true  | none | 密码    | none |
| QQ_id     | string  | false | none |         | none |
| Lark_id   | string  | false | none | 飞书 id | none |
| Github_id | string  | false | none |         | none |
| Wechat_id | string  | false | none |         | none |
| E-mail    | string  | true  | none | 邮箱    | none |
