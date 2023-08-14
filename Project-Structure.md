## 项目结构

目前文件结构如下（以后可能会有变化）：

```
 .
├──  api
│   └──  v1
│       └──  user.go
├──  config
│   ├──  config.go
│   ├──  config_test.go
│   ├──  dev-example.toml
│   ├──  dev-xun.toml
│   └──  proc.toml
├──  log
│   └──  logger.go
├──  main.go
├──  middleware
│   └──  jwt.go
├──  model
│   ├──  admin.go
│   ├──  auth.go
│   ├──  model.go
│   ├──  model_test.go
│   ├──  result
│   │   ├──  common.go
│   │   └──  response.go
│   ├──  template.go
│   ├──  user.go
│   └──  user_test.go
├──  README.md
├──  router
│   ├──  router.go
│   └──  router_test.go
├──  service
│   ├──  admin.go
│   └──  user.go
└──  util
    ├──  common.go
    ├──  common_test.go
    ├──  jwt.go
    └──  jwt_test.go
```

- `api` 就是所有的接口的入口
- `router` 路由设计，定义路由 `path` 对应的功能
- `log` 日志处理
- `middleware` 中间件
- `model` 一堆实体类和返回结果处理
- `service` service 层
- `util` 包含多种工具

### util 包

`common` 目前包含邮件方面的代码。

## SQL

user:

```
-- public."user" definition

-- Drop table

-- DROP TABLE public."user";

CREATE TABLE public."user" (
	id serial4 NOT NULL,
	created_at timestamp NOT NULL DEFAULT now(),
	email varchar(255) NOT NULL,
	uid varchar(255) NOT NULL,
	qq_id varchar(255) NULL,
	lark_id varchar(255) NULL,
	github_id varchar(255) NULL,
	wechat_id varchar(255) NULL,
	is_deleted varchar(255) NOT NULL,
	"password" varchar NOT NULL,
	CONSTRAINT user_pkey PRIMARY KEY (id)
);
```

admin（暂定）:

```
-- public."admin" definition

-- Drop table

-- DROP TABLE public."admin";

CREATE TABLE public."admin" (
	id serial4 NOT NULL,
	created_at timestamp NOT NULL DEFAULT now(),
	user_id varchar(255) NOT NULL,
	CONSTRAINT admin_pkey PRIMARY KEY (id)
);
```
