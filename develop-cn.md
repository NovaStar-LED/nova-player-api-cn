---
title: 默认模块
language_tabs:
  - shell: Shell
  - http: HTTP
  - javascript: JavaScript
  - ruby: Ruby
  - python: Python
  - php: PHP
  - java: Java
  - go: Go
toc_footers: []
includes: []
search: true
code_clipboard: true
highlight_theme: darkula
headingLevel: 2
generator: "@tarslib/widdershins v4.0.30"

---

# 默认模块

Base URLs:

* <a href="https://192.168.0.164:16674">测试环境: https://192.168.0.164:16674</a>

# Authentication

# ！！！不合并！！！/删除的，临时存放

<a id="opIdsetOTGMode"></a>

## POST 设置ADB开关状态

POST /v1/otg/state

设置当前的OTG USB状态，即ADB调试功能状态

> Body 请求参数

```json
{
  "value": 2
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|Authorization|header|string| 是 |认证参数|
|body|body|object| 否 |none|
|» value|body|number(double)| 是 |USB是否可用，1表示USB不可用，2表示USB可用，adb可调式|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

> 400 Response

```json
{
  "code": 2,
  "message": "invalid json"
}
```

> 500 Response

```json
{
  "code": 1,
  "message": "mode is invalid"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|none|Inline|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|

状态码 **400**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|true|none||错误描述|

状态码 **500**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|true|none||错误描述|

<a id="opIdgetOTGMode"></a>

## GET 获取ADB开关状态

GET /v1/otg/state

获取当前的OTG USB状态，即ADB调试功能状态

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|Authorization|header|string| 是 |认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "value": 1
  }
}
```

> 500 Response

```json
{
  "code": 1,
  "message": "mode is invalid"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» value|number(double)|true|none||USB是否可用，1表示USB不可用，2表示USB可用，adb可调式|

状态码 **500**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|true|none||错误描述|

<a id="opIdstartService"></a>

## PUT 开启终端服务

PUT /v1/service/start

开启终端服务，目前只对播放服务（nova.priv.terminal.player.PlayService）有效。播放服务的暂停只支持T,JT设备，其他设备会报错。

> Body 请求参数

```json
{
  "serviceName": "nova.priv.terminal.player.PlayService"
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|Authorization|header|string| 是 |认证参数|
|body|body|object| 否 |none|
|» serviceName|body|string| 是 |服务名|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

> 400 Response

```json
{
  "code": 2,
  "message": "invalid json"
}
```

> 500 Response

```json
{
  "code": 1,
  "message": "Error"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|none|Inline|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|

状态码 **400**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|true|none||错误描述|

状态码 **500**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|true|none||错误描述|

<a id="opIdstopService"></a>

## PUT 停止终端服务

PUT /v1/service/stop

停止终端服务，目前只对播放服务（nova.priv.terminal.player.PlayService）有效。播放服务的暂停只支持T,JT设备，其他设备会报错。

> Body 请求参数

```json
{
  "serviceName": "nova.priv.terminal.player.PlayService"
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|Authorization|header|string| 是 |认证参数|
|body|body|object| 否 |none|
|» serviceName|body|string| 是 |服务名|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

> 400 Response

```json
{
  "code": 2,
  "message": "invalid json"
}
```

> 500 Response

```json
{
  "code": 1,
  "message": "Error"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|none|Inline|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|

状态码 **400**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|true|none||错误描述|

状态码 **500**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|true|none||错误描述|

<a id="opIdgetServices"></a>

## GET 获取终端Android Service列表

GET /v1/service/list

获取终端服务的状态

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|Authorization|header|string| 是 |认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "serviceInfos": [
      {
        "state": 0,
        "serviceName": "nova.priv.terminal.player.PlayService"
      },
      {
        "state": 1,
        "serviceName": "nova.priv.terminal.screen.ScreenService"
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» serviceInfos|[object]|true|none||none|
|»»» state|integer|true|none||当前服务状态（0表示停止运行状态，1表示正在运行）|
|»»» serviceName|string|true|none||服务名|

<a id="opIdstartReverseServer"></a>

## PUT 连接公网SDK服务器

PUT /v1/server/start/reverse

启动与公网SDK服务器的连接

> Body 请求参数

```json
{
  "host": "192.168.1.1",
  "port": 80,
  "timeout": 10000,
  "isEncrypt": true
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|Authorization|header|string| 是 |认证参数|
|body|body|object| 否 |none|
|» host|body|string| 是 |服务器ip地址或域名|
|» port|body|integer| 是 |Tcp端口|
|» timeout|body|integer(int64)| 是 |建立连接超时时间，单位为毫秒，不传入时默认为10秒|
|» isEncrypt|body|boolean| 是 |是否使用SSL加密|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

> 400 Response

```json
{
  "code": 4,
  "message": "time out"
}
```

> 500 Response

```json
{
  "code": 1,
  "message": "connect failed"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|none|Inline|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|

状态码 **400**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|true|none||错误描述|

状态码 **500**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|true|none||错误描述|

## GET 获取本板电源定时控制任务

GET /v1/relay/native/power/time/task

获取本板电源的定时控制任务配置信息

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|Authorization|header|string| 是 |认证信息|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "enable": true,
    "relayPolicyTask": [
      {
        "cron": [
          "0 15 10 ? * *",
          "0 15 10 ? * *"
        ],
        "flag": "abc",
        "powerIndex": 0,
        "type": "本板电源",
        "status": 1,
        "startTime": "2018-06-06",
        "endTime": "2018-06-07",
        "enable": true
      },
      {
        "cron": [
          "0 15 10 ? * *",
          "0 15 10 ? * *"
        ],
        "flag": "abc",
        "powerIndex": 1,
        "status": 0,
        "type": "本板电源",
        "startTime": "2018-06-06",
        "endTime": "2018-06-07",
        "enable": true
      }
    ]
  },
  "message": "成功"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|false|none||错误码|
|» message|string|false|none||错误描述|
|» data|object|false|none||none|
|»» enable|boolean|true|none||是否启用|
|»» relayPolicyTask|[object]|true|none||none|
|»»» type|string|true|none||标签|
|»»» powerIndex|integer|true|none||继电器索引|
|»»» status|integer|true|none||具体电源状态, 1:开，0：关|
|»»» enable|boolean|true|none||使能状态|
|»»» flag|string|false|none||同一定时策略的标记|
|»»» cron|[string]|true|none||cron表达式|
|»»» startTime|string(date)|true|none||开始时间（yyyy-MM-dd）|
|»»» endTime|string(date)|true|none||结束时间（yyyy-MM-dd）|

#### 枚举值

|属性|值|
|---|---|
|status|0|
|status|1|

## POST 设置本板电源定时控制任务

POST /v1/relay/native/power/time/task

根据标签设置本板电源定时控制任务

> Body 请求参数

```json
[
  {
    "cron": [
      "0 15 10 ? * *",
      "0 15 10 ? * *"
    ],
    "powerIndex": 0,
    "flag": "abc",
    "type": "本板电源",
    "status": 1,
    "startTime": "2018-06-06",
    "endTime": "2018-06-07",
    "enable": true
  },
  {
    "cron": [
      "0 15 10 ? * *",
      "0 15 10 ? * *"
    ],
    "flag": "abc",
    "powerIndex": 1,
    "status": 0,
    "type": "本板电源",
    "startTime": "2018-06-06",
    "endTime": "2018-06-07",
    "enable": true
  }
]
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|Authorization|header|string| 是 |认证信息|
|body|body|array[object]| 否 |none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "string"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|false|none||错误描述|

#### 枚举值

|属性|值|
|---|---|
|code|0|
|code|1|
|code|3|
|code|36|

## GET 获取已安装app列表

GET /terminal/core/v1/version/install/packages

> Body 请求参数

```
string

```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|packageName|query|string| 否 |none|
|Authorization|header|string| 是 |none|
|body|body|string| 否 |none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "result": [
      null
    ]
  },
  "message": "string"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||none|
|» data|object|true|none||none|
|»» result|[any]|true|none||none|
|» message|string|true|none||none|

## PUT 设备升级可行性校验（不对外）

PUT /terminal/core/v1/device/upgrade/verify/feasibility

后台发布的升级包为一个Nuzip包,其中有package_description.json描述文件。获取此json文件，将数据下发给终端，终端判断是否满足升级条件，并返回结果。

> Body 请求参数

```json
"升级\r\n{\r\n  \"version\": \"TAURUSV010300CN1701\",\r\n  \"totalSize\": 279077363,\r\n  \"description\": \"TAURUSV010300CN1701\",\r\n  \"packetType\": \"SINGLE\",\r\n  \"excutionType\": \"UPDATE\",\r\n  \"createdDate\": \"2018-08-10T21:04:23Z+08:00\",\r\n  \"packages\": [\r\n    {\r\n      \"type\": \"OS\",\r\n      \"version\": \"TAURUSV010300CN1701\",\r\n      \"name\": \"TAURUSV010300CN1701.zip\",\r\n      \"identifier\": \"VEFVUlVTVjAxMDMwMENOMTcwMS56aXA=\",\r\n      \"size\": 279077363,\r\n      \"startupAfterInstalled\": true,\r\n      \"isUpgradeAppAfterOS\":true,\r\n      \"supportedProducts\": [\"T1\",\"T2\"],\r\n      \"supportedPlatforms\":[\"rk3368\",\"rk312x\"]\r\n    }\r\n  ]\r\n}\r\n\r\n降级\r\n{\r\n    \"commonSupportedProducts\": [\r\n        \"TCC160\"\r\n    ],\r\n    \"description\": \"TAURUSV010000CN0305\",\r\n    \"totalSize\": 462142647,\r\n    \"excutionType\": \"DEMOTE\",\r\n    \"version\": \"TAURUSV010000CN0305\",\r\n    \"createdDate\": \"2024-07-11T14:43:00Z+08:00\",\r\n    \"packetType\": \"SINGLE\",\r\n    \"packages\": [\r\n        {\r\n            \"isSupportDowngrade\": \"false\",\r\n            \"supportedPlatforms\": [\r\n                \"mercury\"\r\n            ],\r\n            \"name\": \"TAURUSV010000CN0305.zip\",\r\n            \"supportedProducts\": [\r\n                \"TCC160\"\r\n            ],\r\n            \"checkSum\": 41372,\r\n            \"isUpgradeAppAfterOS\": \"true\",\r\n            \"version\": \"TAURUSV010000CN0305\",\r\n            \"identifier\": \"VEFVUlVTVjAxMDAwMENOMDMwNS56aXA=\",\r\n            \"type\": \"OS\",\r\n            \"startupAfterInstalled\": true,\r\n            \"size\": 462142647\r\n        }\r\n    ]\r\n}"
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» version|body|string| 是 | nuzip的版本号|none|
|» commonSupportedProducts|body|string| 否 | 支持的产品类型|例如TCC160|
|» totalSize|body|integer| 是 | 升级包内部文件的总大小|none|
|» description|body|string| 是 | 升级包的描述信息|用户打包时记录用户想要的描叙信息|
|» packetType|body|string| 是 | 打包的类型|如果有多个子程序打包在一起，则此字段为BUNDLE, 如果是单个程序打包，则此字段为SINGLE|
|» excutionType|body|string| 是 | 表示终端执行的类型|UPDATE:升级|
|» createdDate|body|string| 是 | 创建日期|none|
|» packages|body|[object]| 是 | 包列表|none|
|»» type|body|string| 否 ||默认 "OS"|
|»» version|body|string| 否 | 子程序的版本号|none|
|»» name|body|string| 否 | 对应的升级包名称|none|
|»» identifier|body|string| 否 | 升级包名称的base64编码|增强了安全性，控制端可以根据此字段校验nuzip的合法性|
|»» size|body|integer| 否 | 升级包的大小|none|
|»» checkSum|body|string| 否 | 校验码|none|
|»» startupAfterInstalled|body|boolean| 否 | 安装完后是否立即重启|none|
|»» isUpgradeAppAfterOS|body|boolean| 否 | 升级系统后是否升级软件|none|
|»» supportedProducts|body|[string]| 否 | 支持的产品类型|none|
|»» supportedPlatforms|body|[string]| 否 | 支持的产品型号|none|

#### 详细说明

**» excutionType**: UPDATE:升级
DEMOTE：降级
REPLACE 表示替换，对于升级不删除原来用户生成的数据，对于替换会先卸载，在安装

> 返回示例

> 200 Response

```json
{
  "code": 0
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|错误码|0x00：成功<br />0x01：失败，可行性校验不通过|

# ！！！不合并！！！/删除的，临时存放/VPN管理

<a id="opIdgetVpnInfo"></a>

## GET 回读VPN连接状态

GET /v1/vpn/info

获取当前VPN连接状态信息。需要走紧急通道！！！

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证令牌|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "guid": "xxxx-xxx-xxx",
    "timestamp": "2016-12-14 T12:23:05 Z+8:00",
    "taskAction": "VPN_CONNECT",
    "source": {
      "type": 1,
      "platform": 1
    },
    "vpnInfo": {
      "name": "我的vpn连接",
      "address": "vpn.vnnox.com",
      "protocolType": 1,
      "username": "liming",
      "password": "123456",
      "sharedSecretKey": "XXXX-xxxx-ppppp",
      "redialNumber": 3,
      "redialInterval": 180,
      "sessionTimeout": 7200,
      "isReconnect": false
    },
    "connectInfo": {
      "connectStatus": 2,
      "failReasonCode": 0
    },
    "networkInfo": {
      "ipAddress": "10.0.0.2"
    }
  }
}
```

> 404 Response

```json
{
  "code": 19,
  "message": "no vpn connection"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|false|none||none|
|» message|string|false|none||none|
|» data|[VpnConnectionInfo](#schemavpnconnectioninfo)|false|none||none|
|»» guid|string|false|none||命令的唯一标识|
|»» timestamp|string|false|none||时间戳，格式为"2016-12-12 T12:32:45 Z+8:00"|
|»» taskAction|string|false|none||操作类型|
|»» source|[Source](#schemasource)|false|none||none|
|»»» type|integer|false|none||none|
|»»» platform|integer|false|none||none|
|»»» loginType|integer|false|none||none|
|»» vpnInfo|[VpnInfo](#schemavpninfo)|false|none||none|
|»»» name|string|true|none||vpn名称|
|»»» address|string|true|none||vpn地址|
|»»» protocolType|integer|true|none||vpn协议类型，取值范围为0~5,目前支持的类型为1。各类型分别为0：PPTP，1:L2TP/IPSec PSK，2：L2TP/IPSec RSA，3：IPSec Xauth PSK，4：IPSec Xauth RSA，5：IPSec Hybrid RSA|
|»»» username|string|true|none||用户名|
|»»» password|string|true|none||密码|
|»»» sharedSecretKey|string|true|none||共享秘钥|
|»»» sessionTimeout|integer|true|none||建立连接超时时长，单位为毫秒，取值范围大于0|
|»»» isReconnect|boolean|false|none||断开后是否重连，暂未支持此功能|
|»»» redialNumber|integer|false|none||断开后重试次数，暂未支持此功能|
|»»» redialInterval|integer|false|none||断开后重试间隔，暂未支持此功能|
|»» connectInfo|[ConnectInfo](#schemaconnectinfo)|false|none||none|
|»»» connectStatus|integer|true|none||连接接状态：1 链接中 2 链接成功 3 断开|
|»»» failReasonCode|integer|true|none||状态码,0：正常，4: 连接超时，1：其他错误|
|»» networkInfo|[NetworkInfo](#schemanetworkinfo)|false|none||none|
|»»» ipAddress|string|true|none||Vpn分配到的Ip地址|

#### 枚举值

|属性|值|
|---|---|
|taskAction|VPN_CONNECT|
|taskAction|VPN_CLOSE|

状态码 **404**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|false|none||none|
|» message|string|false|none||none|

<a id="opIdsetVpnInfo"></a>

## POST 连接与断开VPN

POST /v1/vpn/info

根据请求中的taskAction字段值连接或断开VPN连接。需要走紧急通道！！！

> Body 请求参数

```json
{
  "guid": "XXXXXXXXXX",
  "timestamp": "2016-12-14 T12:23:05 Z+8:00",
  "taskAction": "VPN_CONNECT",
  "source": {
    "type": 1,
    "platform": 1
  },
  "vpnInfo": {
    "name": "我的vpn连接",
    "address": "vpn.vnnox.com",
    "protocolType": 1,
    "username": "liming",
    "password": "123456",
    "sharedSecretKey": "XXXX-xxxx-ppppp",
    "redialNumber": 3,
    "redialInterval": 180,
    "sessionTimeout": 7200,
    "isReconnect": false
  }
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证令牌|
|body|body|[VpnConnectionInfo](#schemavpnconnectioninfo)| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "guid": "xxxx-xxx-xxx",
  "timestamp": "2016-12-14 T12:23:05 Z+8:00",
  "taskAction": "VPN_CLOSE",
  "source": {
    "type": 1,
    "platform": 1
  },
  "vpnInfo": {
    "name": "xx",
    "address": "vpn.com",
    "protocolType": 1,
    "username": "user",
    "password": "123",
    "sharedSecretKey": "xxx-xxx-xxx",
    "redialNumber": 3,
    "redialInterval": 180,
    "sessionTimeout": 7200,
    "isReconnect": false
  },
  "connectInfo": {
    "connectStatus": 2,
    "failReasonCode": 0
  },
  "networkInfo": {
    "ipAddress": "10.0.0.2"
  }
}
```

> 400 Response

```json
{
  "code": 3,
  "message": "参数异常"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|none|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|none|Inline|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|false|none||none|
|» message|string|false|none||none|
|» data|[VpnConnectionInfo](#schemavpnconnectioninfo)|false|none||none|
|»» guid|string|false|none||命令的唯一标识|
|»» timestamp|string|false|none||时间戳，格式为"2016-12-12 T12:32:45 Z+8:00"|
|»» taskAction|string|false|none||操作类型|
|»» source|[Source](#schemasource)|false|none||none|
|»»» type|integer|false|none||none|
|»»» platform|integer|false|none||none|
|»»» loginType|integer|false|none||none|
|»» vpnInfo|[VpnInfo](#schemavpninfo)|false|none||none|
|»»» name|string|true|none||vpn名称|
|»»» address|string|true|none||vpn地址|
|»»» protocolType|integer|true|none||vpn协议类型，取值范围为0~5,目前支持的类型为1。各类型分别为0：PPTP，1:L2TP/IPSec PSK，2：L2TP/IPSec RSA，3：IPSec Xauth PSK，4：IPSec Xauth RSA，5：IPSec Hybrid RSA|
|»»» username|string|true|none||用户名|
|»»» password|string|true|none||密码|
|»»» sharedSecretKey|string|true|none||共享秘钥|
|»»» sessionTimeout|integer|true|none||建立连接超时时长，单位为毫秒，取值范围大于0|
|»»» isReconnect|boolean|false|none||断开后是否重连，暂未支持此功能|
|»»» redialNumber|integer|false|none||断开后重试次数，暂未支持此功能|
|»»» redialInterval|integer|false|none||断开后重试间隔，暂未支持此功能|
|»» connectInfo|[ConnectInfo](#schemaconnectinfo)|false|none||none|
|»»» connectStatus|integer|true|none||连接接状态：1 链接中 2 链接成功 3 断开|
|»»» failReasonCode|integer|true|none||状态码,0：正常，4: 连接超时，1：其他错误|
|»» networkInfo|[NetworkInfo](#schemanetworkinfo)|false|none||none|
|»»» ipAddress|string|true|none||Vpn分配到的Ip地址|

#### 枚举值

|属性|值|
|---|---|
|taskAction|VPN_CONNECT|
|taskAction|VPN_CLOSE|

状态码 **400**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|false|none||none|
|» message|string|false|none||none|

状态码 **401**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|false|none||none|
|» message|string|false|none||none|

状态码 **500**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|false|none||none|
|» message|string|false|none||none|

# 用户相关

## POST 登录设备

POST /terminal/core/v1/user/login

登录设备

1、前置操作
（1）搜索设备
    通过搜索接口搜索到设备，获取到设备基本信息：IP地址、SN（产品序列号）、产品名称等
  
2、后置操作
    在后续的每次请求中，都需要在请求头Header中携带登录时下发的Token，请求头的名称为 Authorization，值为登录时下发的Token。
 
 
3、防止暴力登录
    连续失败3次后，则需间隔60秒后才能再次重试。
 
4、流程图

![企业微信截图_17238046535683.png](https://api.apifox.com/api/v1/projects/4935134/resources/460354/image-preview)

> Body 请求参数

```json
{
  "sn": "10016102136445658ABC",
  "username": "admin",
  "password": "88888888",
  "loginType": 2,
  "clientId": 1,
  "clientName": "屏精灵PC"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Content-Type|header|string| 否 ||none|
|body|body|object| 否 ||none|
|» sn|body|string| 是 | SN码|设备搜索中获取的SN码|
|» username|body|string| 是 | 用户名|登录使用的用户名|
|» password|body|string| 是 | 密码|登录使用的密码|
|» loginType|body|integer| 是 | 类型|固定值：2|
|» clientId|body|integer| 是 | 链接端唯一标识|相同clientId会共用同一个Token，不同clientId的token会不同。比如：1|
|» clientName|body|string| 是 | 链接端名称|链接端描述信息。比如：屏精灵PC|

#### 详细说明

**» clientId**: 相同clientId会共用同一个Token，不同clientId的token会不同。比如：1
注意：如果两个客户端的clientId相同会导致一端登录后另一端强制下线

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {
    "logined": true,
    "password": "tester",
    "sn": "10016102136445658ABC",
    "token": "1722678297190UWSo6okfy123",
    "username": "admin",
    "validation": true
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|状态码<br />OK = 0;  成功<br />ERROR = 1; 失败<br />ERR_INVALID_PARAM = 3; 参数错误<br />ERR_FORBIDDEN = 17: 登录过于频繁<br />ERR_NOT_EXISTED = 19; 服务端登录配置未找到<br />ERR_VERIFY_FAILED = 24; 账号密码 错误|
|» message|string|true|none|信息|none|
|» data|object|true|none|数据结构|none|
|»» logined|boolean|true|none|登录是否成功	|登录失败返回flase|
|»» sn|string|true|none|sn|none|
|»» token|string|false|none|token|none|
|»» username|string|true|none|用户名	|none|
|»» password|string|true|none|密码|none|
|»» validation|boolean|true|none|验证|none|

## DELETE 登出设备

DELETE /terminal/core/v1/user/logout

登出设备。

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|状态码<br />OK = 0; 成功<br />ERROR = 1; 失败|
|» message|string|true|none|信息|none|
|» data|object¦null|false|none||none|

## PUT 修改用户信息

PUT /terminal/core/v1/user/update

修改用户信息。

> Body 请求参数

```json
{
  "username": "admin",
  "password": "88888888",
  "newPassword": "66666666"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Content-Type|header|string| 否 ||none|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» username|body|string| 是 | 用户名|none|
|» password|body|string| 是 | 密码|none|
|» newPassword|body|string| 是 | 新密码|至少8位|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|状态码<br />OK = 0; 成功<br />ERROR = 1; 失败|
|» message|string|true|none|信息|none|
|» data|object¦null|false|none||none|

<a id="opIdgetAliasNameAndRegisterAddress"></a>

## GET 获取显示屏用户信息

GET /terminal/core/v1/screen/name/address

获取显示屏别名和注册地址信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "aliasName": "easy-pluto",
    "registerAddress": {
      "country": "中国",
      "province": "山西省",
      "city": "西安市",
      "county": "雁塔区",
      "address": "科技二路，西安软件园"
    }
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» aliasName|string|true|none||显示屏别名|
|»» registerAddress|object|true|none||none|
|»»» country|string|false|none||国家|
|»»» province|string|false|none||省份|
|»»» city|string|false|none||城市|
|»»» county|string|false|none||县，区|
|»»» address|string|false|none||详细地址|

<a id="opIdmodifyAliasNameAndRegisterAddress"></a>

## POST 修改显示屏用户信息

POST /terminal/core/v1/screen/name/address

修改显示屏别名和注册地址信息

> Body 请求参数

```json
{
  "aliasName": "easy-pluto",
  "registerAddress": {
    "address": "科技二路，西安软件园"
  }
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» aliasName|body|string| 是 ||显示屏别名|
|» registerAddress|body|object| 是 ||none|
|»» address|body|string| 是 ||详细地址|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ApiResponse](#schemaapiresponse)|

# 系统控制相关

## GET 获取终端信息

GET /terminal/core/v2/device/info

用于获取终端基础信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {
    "fpga": "1.0.0.1",
    "mainVersion": "1.0.1",
    "productName": "T3",
    "aliasName": "easy-PHOJ05447J0330015353",
    "registerAddress": "西安软件园",
    "mac": "30:5A:3A:04:62:C3",
    "sn": "BZSA17332J0A20001500",
    "pcbVersion": "",
    "androidVersion": "11"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|none|
|» message|string|true|none|详细描述|none|
|» data|object|true|none||none|
|»» fpga|string|true|none|FPGA版本|none|
|»» mainVersion|string|true|none|软件主版本|none|
|»» productName|string|true|none|产品型号|none|
|»» aliasName|string|true|none|屏体名称|none|
|»» registerAddress|string|true|none|注册地址|none|
|»» mac|string|true|none|MAC地址|none|
|»» sn|string|true|none|SN|none|
|»» pcbVersion|string|true|none|PCB版本|none|
|»» androidVersion|string|true|none|Android版本|none|
|»» osVersion|string|true|none|系统版本|none|

## GET 设备截图

GET /terminal/core/v1/device/screenshot

触发设备截屏，截屏后，返回图片的绝对路径

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|width|query|integer| 否 ||实际播放窗口宽度|
|height|query|integer| 否 ||实际播放窗口高度|
|type|query|string| 是 ||截图格式(PNG / JPG)|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {
    "path": "/sdcard/temp/pic.png"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|none|
|» message|string|true|none|描述信息|none|
|» data|object|true|none||none|
|»» path|string|true|none|图片保存路径|none|

## POST 设备立即重启

POST /terminal/core/v1/device/reboot

设备立即重启。

> Body 请求参数

```json
{
  "reason": "test reboot"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Content-Type|header|string| 否 ||none|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» reason|body|string| 否 | 重启原因|none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|状态码<br />OK = 0; 成功<br />ERROR = 1; 失败|
|» message|string|true|none|信息|none|
|» data|object¦null|false|none||none|

## GET 获取设备定时重启策略

GET /terminal/core/v1/device/reboot-policy

获取设备定时重启策略。

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Content-Type|header|string| 否 ||none|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "conditions": [
      {
        "cron": [
          "0 0 0 15 2 ? 2022"
        ],
        "enable": true
      },
      {
        "cron": [
          "1 1 0 3,15 * ? *"
        ],
        "enable": true
      }
    ]
  },
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|状态码<br />OK = 0; 成功<br />ERROR = 1; 失败|
|» message|string|true|none|信息|none|
|» data|object|true|none|数据结构|none|
|»» conditions|[object]|true|none|条件集合|按照条件执行的条件集合，我们支持多个条件触发。|
|»»» cron|[string]|true|none|crom表达式集合|每条条件使用cron表达式数组表示，当为数组时，cron表达式之间使用或的关系|
|»»» enable|boolean|true|none|使能|当前条件是否启用|

## POST 设置设备定时重启策略

POST /terminal/core/v1/device/reboot-policy

设置设备重启定时策略。
注意：定时任务多次下发只执行最后一次，如果需要修改定时任务请先获取当前的定时任务，修改后重新下发

> Body 请求参数

```json
{
  "conditions": [
    {
      "cron": [
        "0 0 0 15 2 ? 2022"
      ],
      "enable": true
    },
    {
      "cron": [
        "1 1 0 3,15 * ? *"
      ],
      "enable": true
    }
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Content-Type|header|string| 否 ||none|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» conditions|body|[object]| 是 | 条件集合|按照条件执行的条件集合，我们支持多个条件触发。|
|»» cron|body|[string]| 是 | cron表达式集合|每条条件使用cron表达式数组表示，当为数组时，cron表达式之间使用或的关系|
|»» enable|body|boolean| 是 | 使能|该条件是否启用|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|状态码<br />OK = 0; 成功<br />ERROR = 1; 失败|
|» message|string|true|none|信息|none|
|» data|object¦null|false|none||none|

## PUT 恢复出厂设置

PUT /terminal/core/v2/device/restore-factory

此接口的功能是将终端恢复到出厂设置。
:::tip
注意：该接口会直接使设备进入恢复出厂状态，不会返回请求结果
:::

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {}
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||none|
|» message|string|true|none||none|
|» data|object|false|none||none|

<a id="opIdverifyFeasibilityOfUpgrade"></a>

## PUT 升级可行性判断

PUT /terminal/core/v1/upgrade/verify/feasibility

验证传入升级信息是否满足终端升级条件，具体的信息可在升级包中的package_description.json描述文件中查找。

> Body 请求参数

```json
{
  "version": "TAURUSV010300CN1701",
  "totalSize": 279077363,
  "description": "TAURUSV010300CN1701",
  "packetType": "SINGLE",
  "excutionType": "UPDATE",
  "createdDate": "2018-08-10T21:04:23Z+08:00",
  "packages": [
    {
      "type": "OS",
      "version": "TAURUSV010300CN1701",
      "name": "TAURUSV010300CN1701.zip",
      "identifier": "VEFVUlVTVjAxMDMwMENOMTcwMS56aXA=",
      "size": 279077363,
      "startupAfterInstalled": true,
      "isUpgradeAppAfterOS": true,
      "supportedProducts": [
        "T1",
        "T2"
      ],
      "supportedPlatforms": [
        "rk3368",
        "rk312x"
      ]
    }
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» version|body|string| 是 ||版本号|
|» totalSize|body|integer| 是 ||总大小|
|» description|body|string| 是 ||描述信息|
|» packetType|body|string| 是 ||包类型|
|» excutionType|body|string| 否 ||执行类型: "UPDATE"表示升级, "DEMOTE"表示降级|
|» createdDate|body|string| 是 ||创建日期|
|» commonSupportedProducts|body|[string]| 否 ||通用支持的产品列表|
|» packages|body|[object]| 是 ||none|
|»» type|body|string| 否 ||包类型|
|»» version|body|string| 否 ||版本号|
|»» name|body|string| 否 ||包名称|
|»» identifier|body|string| 否 ||标识符|
|»» size|body|integer| 否 ||大小|
|»» startupAfterInstalled|body|boolean| 否 ||安装后启动|
|»» isUpgradeAppAfterOS|body|boolean| 否 ||OS升级后是否升级应用|
|»» supportedProducts|body|[string]| 否 ||支持的产品列表|
|»» supportedPlatforms|body|[string]| 否 ||支持的平台列表|
|»» isSupportDowngrade|body|string| 否 ||是否支持降级|
|»» checkSum|body|integer| 否 ||校验和|
|»» startupAfterBoot|body|boolean| 否 ||启动后启动|
|»» otaPkgType|body|string| 否 ||OTA包类型|
|»» forceFlag|body|string| 否 ||强制标志|
|»» srcVersion|body|string| 否 ||源版本|
|» subModel|body|string| 否 ||子模型|
|» ModelId|body|integer| 否 ||模型ID|

#### 枚举值

|属性|值|
|---|---|
|» excutionType|UPDATE|
|» excutionType|DEMOTE|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />1：可行性校验不通过<br />2：入参异常<br />3：参数无效<br />54：不支持的平台<br />52：不支持的产品<br />53：版本过低<br />20：空间不足|
|» message|string|true|none||响应消息|

## PUT 设备升级

PUT /terminal/emergency/v1/device/upgrade

此接口为发送卡升级。
调用该接口升级前，请将升级包上传到/sdcard/nova/viplex_terminal/cache/路径下

> Body 请求参数

```json
{
  "type": "UPDATE",
  "source": {
    "type": 0,
    "platform": 0
  },
  "tasks": [
    {
      "packageType": "NUZIP",
      "version": "TAURUSV010001CN0103",
      "executionType": "IMMEDIATELY",
      "updateType": "UPDATE",
      "checkFeasibility": true,
      "md5": "3e99ab846d7bb571c8b287bb60285ac3",
      "source": "/sdcard/nova/viplex_terminal/cache/UPDATE_OS_T10Plus_T20_TAURUSV010001CN0103.nuzip",
      "size": "487979277",
      "startupAfterInstalled": true,
      "startupAfterBoot": true,
      "isReturnImmediately": true
    }
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» type|body|string| 是 | 类型|UPDATE 升级|
|» source|body|object| 是 ||none|
|»» type|body|integer| 是 | 来源类型|默认为0|
|»» platform|body|integer| 是 | 来源平台|默认为0|
|» tasks|body|[object]| 是 ||none|
|»» packageType|body|string| 是 | 升级包类型|默认UPDATE|
|»» version|body|string| 是 | 版本号|none|
|»» executionType|body|string| 是 | 执行类型|IMMEDIATELY:立即|
|»» updateType|body|string| 否 | 升级类型|默认为UPDATE|
|»» checkFeasibility|body|boolean| 否 | 是否检查升级可行性|默认为true|
|»» md5|body|string| 是 ||表示要传输文件的md5码|
|»» source|body|string| 是 | 升级包存放路径|none|
|»» size|body|string| 否 ||表示要下载的文件的大小，单位为字节|
|»» startupAfterInstalled|body|boolean| 否 | 安装完是否立即启动|默认为true|
|»» startupAfterBoot|body|boolean| 否 | 开机是否启动|默认为true|
|»» isReturnImmediately|body|boolean| 否 | 是否在正式升级前，返回给上位机|默认为false|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {}
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|none|
|» message|string|true|none|详细描述|none|
|» data|object|false|none|数据|none|

## GET 检查本地升级状态

GET /terminal/emergency/v1/device/upgrade/status

此接口提供检查升级状态功能。

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {
    "status": 0,
    "stage": 2,
    "progress": 50
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|错误码|0为成功，非0为不成功|
|» message|string|true|none||none|
|» data|object|true|none||none|
|»» status|integer|true|none|状态码|0:业务正常。<br />1001：不支持的平台类型<br />1002：不支持的产品<br />1003：升级包版本信息错误，格式不对，或无法正确解析<br />1004：FPGA升级路径错误<br />1005：FPGA升级错误<br />1006：升级FPGA时，当前设备型号不支持<br />1007：升级版本较低<br />1008：升级包参数信息缺失<br />1009：升级包不存在<br />1010：解压缩时出错<br />1012：升级名称base64对比identifier值是否一致<br />1013：cache空间不足。<br />1015：升级包解压缩失败<br />1016：升级包中的payload.bin文件找不到<br />1017：校验payload.bin文件<br />1018：升级路径信息错误<br />1019：升级包下载失败-通用<br />1020：升级包下载失败-网络异常<br />1021:升级进行中。<br />1022:升级包校验不通过。其它情况直接显示错误码。<br />1023：没有符合的升级包<br />2001：升级失败<br />2004：系统文件拷贝出错<br />2005：设置启动分区失败<br />2006：不匹配的payload<br />2007：无法启动升级<br />2008：无法启动kernel<br />2009：payload获取失败<br />2010：payload哈希不匹配<br />2011：payload大小不匹配<br />2012：校验payload失败<br />2051：payload时间戳校验失败<br />2052：更新成功但未激活（A/B）分区<br />2060：剩余空间不足<br />2061：payload损坏|
|»» stage|integer|true|none|当前所处的阶段|当前所处的阶段 ：<br />0: init;<br />1: download; <br />2: upgrade; <br />3: reboot; <br />4: recovery ; //android 5.1 可查到的最后一个阶段<br />5：verity //验证升级包<br />注：Android5.1+RK3128平台的三款产品(T1-4G、T2-4G和TCC70)，不支持升级进度上报。可感知的最后一个stage为 recovery|
|»» progress|integer|true|none|当前进度|用[0,100]闭区的整数表示的进度百分比。举例：50就表示50%。|

## GET 获取标签定时任务

GET /terminal/core//v1/power/label/time/task

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "enable": true,
    "labelConfigs": [
      {
        "conditions": [
          {
            "action": null,
            "cron": null,
            "enable": null,
            "endTime": null,
            "flag": null,
            "startTime": null
          }
        ],
        "enable": true,
        "type": "string"
      }
    ]
  },
  "message": "string"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||none|
|» data|object|true|none||none|
|»» enable|boolean|true|none||none|
|»» labelConfigs|[object]|true|none||none|
|»»» conditions|[object]|false|none||none|
|»»»» action|integer|true|none||none|
|»»»» cron|[string]|true|none||none|
|»»»» enable|boolean|true|none||none|
|»»»» endTime|string|true|none||none|
|»»»» flag|string|true|none||none|
|»»»» startTime|string|true|none||none|
|»»» enable|boolean|false|none||none|
|»»» type|string|false|none||none|
|» message|string|true|none||none|

## POST 设置标签定时任务

POST /terminal/core//v1/power/label/time/task

> Body 请求参数

```json
{}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "enable": true,
    "labelConfigs": [
      {
        "conditions": [
          {
            "action": null,
            "cron": null,
            "enable": null,
            "endTime": null,
            "flag": null,
            "startTime": null
          }
        ],
        "enable": true,
        "type": "string"
      }
    ]
  },
  "message": "string"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||none|
|» data|object|true|none||none|
|»» enable|boolean|true|none||none|
|»» labelConfigs|[object]|true|none||none|
|»»» conditions|[object]|false|none||none|
|»»»» action|integer|true|none||none|
|»»»» cron|[string]|true|none||none|
|»»»» enable|boolean|true|none||none|
|»»»» endTime|string|true|none||none|
|»»»» flag|string|true|none||none|
|»»»» startTime|string|true|none||none|
|»»» enable|boolean|false|none||none|
|»»» type|string|false|none||none|
|» message|string|true|none||none|

## PUT 节目暂停

PUT /terminal/core/v1/play/pause

> Body 请求参数

```json
{
  "identifier": "1b3f496a9c6aeed4ad9d8c9dca6365ac"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "string"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||none|
|» message|string|true|none||none|

## GET 获取音量

GET /terminal/core/v1/device/volume

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "ratio": 75
  },
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||none|
|» data|object|true|none||none|
|»» ratio|integer|true|none|音量大小|0~100|

## POST 设置音量

POST /terminal/core/v1/device/volume

> Body 请求参数

```json
{
  "ratio": 70
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Content-Type|header|string| 否 ||none|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» ratio|body|number| 是 | 音量百分比|百世音量等级|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|返回码|none|
|» message|string|true|none|返回信息|none|

## GET 获取定时音量策略

GET /terminal/core/v1/device/volume/timing

获取定时音量策略

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证信息|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "成功",
  "data": {
    "type": "VOLUME",
    "source": {
      "type": 0,
      "platform": 1
    },
    "enable": true,
    "conditions": [
      {
        "cron": [
          "0 15 10 ? * *"
        ],
        "value": 50,
        "enable": true,
        "startTime": "2017-09-01 00:00:00",
        "endTime": "4016-06-06 24:00:00"
      },
      {
        "cron": [
          "0 15 10 ? * *"
        ],
        "value": 0,
        "enable": true
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|false|none||错误描述|
|» data|object|false|none||none|
|»» type|string|false|none||固定为"VOLUME"|
|»» enable|boolean|true|none||按条件执行的使能开关|
|»» source|object|false|none||none|
|»»» type|integer|true|none||平台类型，1：nova平台, 0：第三方平台|
|»»» platform|integer|true|none||具体来源，1：ViPlexHandy，2：ViPlexExpress，3：表示平板，4：VNNOX，5:iCare，6：LCT，7: Lora，8:生产测试工具，9:拼接子板，10：T卡自身，11:U盘，12:SNMP|
|»» conditions|[object]|true|none||none|
|»»» cron|[string]|true|none||重复次数，每条条件使用cron表达式数组表示，当为数组时，cron表达式之间使用或的关系|
|»»» value|number(float)|true|none||音量值，0--100|
|»»» enable|boolean|true|none||该条件执行的使能开关|
|»»» startTime|string|false|none||有效期起始时间 yyyy-MM-dd HH:mm:ss|
|»»» endTime|string|false|none||有效期结束时间 yyyy-MM-dd HH:mm:ss|

## POST 设置定时音量策略

POST /terminal/core/v1/device/volume/timing

设置定时音量策略

> Body 请求参数

```json
{
  "type": "VOLUME",
  "source": {
    "type": 0,
    "platform": 1
  },
  "enable": true,
  "conditions": [
    {
      "cron": [
        "0 15 10 ? * *"
      ],
      "value": 50,
      "enable": true,
      "startTime": "2017-09-01 00:00:00",
      "endTime": "4016-06-06 24:00:00"
    },
    {
      "cron": [
        "0 15 10 ? * *"
      ],
      "value": 0,
      "enable": true
    }
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证信息|
|body|body|object| 否 ||none|
|» type|body|string| 否 ||固定为"VOLUME"|
|» enable|body|boolean| 是 ||按条件执行的使能开关|
|» source|body|object| 否 ||none|
|»» type|body|integer| 是 ||平台类型，1：nova平台, 0：第三方平台|
|»» platform|body|integer| 是 ||具体来源，1：ViPlexHandy，2：ViPlexExpress，3：表示平板，4：VNNOX，5:iCare，6：LCT，7: Lora，8:生产测试工具，9:拼接子板，10：T卡自身，11:U盘，12:SNMP|
|» conditions|body|[object]| 是 ||none|
|»» cron|body|[string]| 是 ||重复次数，每条条件使用cron表达式数组表示，当为数组时，cron表达式之间使用或的关系|
|»» value|body|number(float)| 是 ||音量值，0--100|
|»» enable|body|boolean| 是 ||该条件执行的使能开关|
|»» startTime|body|string| 否 ||有效期起始时间 yyyy-MM-dd HH:mm:ss|
|»» endTime|body|string| 否 ||有效期结束时间 yyyy-MM-dd HH:mm:ss|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "string",
  "data": {
    "errorDiscription": "string"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|false|none||错误描述|
|» data|object|false|none||none|
|»» errorDiscription|string|false|none||错误信息描述|

#### 枚举值

|属性|值|
|---|---|
|code|0|
|code|1|
|code|3|
|code|37|

<a id="opIdgetAllApps"></a>

## GET 获取已安装的APP信息

GET /terminal/core/v1/app/all

获取已安装的所有APP信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "appInfos": [
      {
        "packageName": "nova.priv.terminal.syssetting",
        "versionName": "1.0.2.0501",
        "versionCode": 102,
        "label": "systemSetting",
        "appType": 0
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[AllAppsResponse](#schemaallappsresponse)|

<a id="opIdgetRunningApps"></a>

## GET 获取正在运行的APP版本信息

GET /terminal/core/v1/app/running

获取正在运行APP信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "appInfos": [
      {
        "packageName": "nova.priv.terminal.syssetting",
        "versionName": "1.0.2.0501",
        "versionCode": 102,
        "label": "systemSetting",
        "appType": 0
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» appInfos|[object]|true|none||正在运行的APP列表|
|»»» packageName|string|true|none||包名|
|»»» versionName|string|true|none||版本名称|
|»»» versionCode|integer|true|none||版本号|
|»»» label|string|true|none||APP名称|
|»»» appType|integer|true|none||app类型 0:为系统应用 1:为默认应用； 2 为普通应用|

## PUT 安装App

PUT /terminal/emergency/v1/app/install

> Body 请求参数

```json
{
  "path": "/sdcard/v1.apk",
  "startupAfterBoot": false
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Content-Type|header|string| 否 ||none|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» path|body|string| 是 | apk路径|apk文件所在路径|
|» startupAfterBoot|body|boolean| 是 | 开机自启动|该应用开机是否开机自启动|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|0表示成功，非0表示错误码|
|» message|string|true|none|返回结果说明|在结果出错时，代表错误描述|

<a id="opIdstopApp"></a>

## PUT 停止运行APP

PUT /terminal/core/v1/app/stop

停止运行指定的APP

> Body 请求参数

```json
{
  "packageName": "nova.priv.terminal.screenService"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|[StopAppRequest](#schemastopapprequest)| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[BaseResponse](#schemabaseresponse)|

<a id="opIduninstallApp"></a>

## PUT 卸载APP

PUT /terminal/core/v1/app/uninstall

卸载指定的APP

> Body 请求参数

```json
{
  "packageName": "nova.priv.terminal.screenService"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|[UninstallAppRequest](#schemauninstallapprequest)| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[BaseResponse](#schemabaseresponse)|

<a id="opIdgetInstallPackages"></a>

## PUT 获取已安装的软件版本信息

PUT /terminal/core/v1/app/version

获取终端已安装软件的版本信息

> Body 请求参数

```json
{
  "packageName": [
    "nova.priv.terminal.screen",
    "nova.priv.terminal.hw",
    "nova.priv.terminal.player",
    "nova.priv.terminal.trace"
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|[RequestPackageBean](#schemarequestpackagebean)| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "result": [
      {
        "packageName": "nova.priv.terminal.screen",
        "versionCode": 30700,
        "versionName": "3.7.3.S101"
      },
      {
        "packageName": "nova.priv.terminal.hw",
        "versionCode": 0,
        "versionName": ""
      },
      {
        "packageName": "nova.priv.terminal.player",
        "versionCode": 0,
        "versionName": ""
      },
      {
        "packageName": "nova.priv.terminal.trace",
        "versionCode": 0,
        "versionName": ""
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[SoftwareVersionResponse](#schemasoftwareversionresponse)|

<a id="opIdgetPlayLogFileList"></a>

## GET 获取播放日志路径

GET /terminal/core/v1/play/log/path

获取终端播放日志目录路径以及当前目录下所有的日志名称集合

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": "{\"logList\":[\"2025-09-01.json\"],\"url\":\"/sdcard/nova/viplex_terminal/play_log\"}",
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|string|true|none||数据JsonString，其中<br />url ： 播放日志目录路径<br />logList：播放日志文件名集合|

<a id="opIdgetSensorConnectConfig"></a>

## GET 获取终端已配置的传感器信息

GET /terminal/core/v1/sensor/config

获取终端已配置的传感器信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "isUpgradeSensorProgram": false,
    "sensorInfos": [
      {
        "baudRate": 9600,
        "connected": false,
        "functionId": 6,
        "previewUnit": 60,
        "previewValue": "--",
        "sensorId": 21,
        "vendor": 2,
        "vendorAliasName": "Nenghui"
      },
      {
        "baudRate": 9600,
        "connected": false,
        "functionId": 5,
        "previewUnit": 50,
        "previewValue": "--",
        "sensorId": 21,
        "vendor": 2,
        "vendorAliasName": "Nenghui"
      }
    ],
    "source": {
      "platform": 2,
      "type": 1
    }
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />1：传感器配置为空<br />54：unsupported|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» isUpgradeSensorProgram|boolean|true|none||true,上位机支持传感器预览数据回读，false不支持（默认是false，先不用考虑这个字段）|
|»» sensorInfos|[[SensorInfo](#schemasensorinfo)]|true|none||传感器信息|
|»»» baudRate|integer|true|none||波特率|
|»»» connected|boolean|true|none||传感器是否连接|
|»»» functionId|integer|true|none||功能ID，详情见functionID|
|»»» previewUnit|integer|false|none||检测时传入的数值单位,见传感器的单位|
|»»» previewValue|string|true|none||检测到的传感器的值，默认无效值：-1000.0。只有当isUpgradeSensorProgram = true && connected = true的时候，此字段才有实际值。下发时，可默认传"--"|
|»»» sensorId|integer|true|none||传感器ID, 传感器发送数据中的首个字节的值|
|»»» vendor|integer|true|none||厂商ID,见传感器厂商ID|
|»»» vendorAliasName|string|true|none||厂商别名字，NovaStar,Nenghui,JXCT,ROLODS,GangDi|

<a id="opIdsetSensorConnectConfig"></a>

## POST 设置终端已连接的传感器信息

POST /terminal/core/v1/sensor/config

设置终端已配置的传感器信息

> Body 请求参数

```json
{
  "isUpgradeSensorProgram": false,
  "sensorInfos": [
    {
      "functionId": 2,
      "vendor": 5,
      "sensorId": 1,
      "baudRate": 9600,
      "vendorAliasName": "ROLODS",
      "previewValue": "--",
      "previewUnit": "20",
      "connected": false
    }
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» isUpgradeSensorProgram|body|boolean| 是 ||true,上位机支持传感器预览数据回读，false不支持|
|» sensorInfos|body|[object]| 是 ||传感器信息|
|»» baudRate|body|integer| 是 ||波特率|
|»» connected|body|boolean| 是 ||传感器是否连接|
|»» functionId|body|integer| 是 ||功能ID，详情见functionID|
|»» previewUnit|body|integer| 否 ||检测时传入的数值单位,见传感器的单位|
|»» previewValue|body|string| 是 ||检测到的传感器的值，默认无效值：-1000.0。只有当isUpgradeSensorProgram = true && connected = true的时候，此字段才有实际值。下发时，可默认传"--"|
|»» sensorId|body|integer| 是 ||传感器ID, 传感器发送数据中的首个字节的值|
|»» vendor|body|integer| 是 ||厂商ID,见传感器厂商ID|
|»» vendorAliasName|body|string| 是 ||厂商别名字，NovaStar,Nenghui,JXCT,ROLODS,GangDi|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />1：sensorInfos 为空<br />54：unsupported|
|» message|string|true|none||响应消息|

<a id="opIdgetProductDeviceInfo"></a>

## GET 获取设备信息

GET /terminal/core/v1/support/function/product/device/info

获取终端产品设备信息，包括产品信息、配置信息和网口配置

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "productInfo": {
      "productName": "T3",
      "modelId": 10043
    },
    "configInfo": {
      "videoSwitch": false,
      "displayDevice": "LED",
      "portConfig": [
        {
          "portNO": 1,
          "isMainPort": true,
          "belongMainPort": 0
        },
        {
          "portNO": 2,
          "isMainPort": true,
          "belongMainPort": 0
        }
      ]
    }
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ProductDeviceResponse](#schemaproductdeviceresponse)|

<a id="opIdgetSupportFunctionConfig"></a>

## GET 获取设备能力集

GET /terminal/core/v1/support/function/config

获取终端支持的功能配置信息，包括版本号和各项功能支持情况

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": "{\"version\":\"5.0.0.123.123\",\"config_info\":{\"PlayManager\":{\"LocalUpdate\":false,\"SuperWideScreen\":true,\"supportPause\":true,\"SimpleUDiskProgram\":false,\"ProgramListManager\":true,\"ColorfulTextStroke\":false,\"PlayerVersion\":true,\"MediaHdmi\":true,\"ProgramImport\":true,\"CheckPlayer\":true,\"IsSupport\":true,\"VirtualClock\":true,\"GetProgramCount\":true,\"PresetPicture\":false,\"ParagrapSetting\":true,\"BackupsAndPresetProgram\":false},\"Configuration\":{\"ConfigReportPolicy\":true,\"RequestCommandSync\":true,\"GetSupportedVersion\":true},\"SCREENSHOT_V2\":true,\"ImageQuality\":{\"isSupportHDR\":false,\"isSupportAIPQ\":true,\"isSupportPeakBrightness\":true},\"ReceiveCard\":{\"IsSupport\":true,\"Mapping\":true,\"BackupToOss\":true,\"TakePictureMapping\":true,\"BackupEx\":true,\"CloudModules\":true,\"Lock\":true,\"Voltage\":true,\"RdVoltage\":true,\"IsSupportCloudUpdate\":true,\"Modules\":true,\"Config\":true,\"ScrFile\":true,\"LinkScreen\":true,\"IsSupportProduct\":true,\"Update\":true,\"Temperature\":true},\"SensorBoard\":{\"IsSupportSensorConfigUpdate\":true,\"IsSupportConfig485Occupied\":true,\"IsSupportProduct\":true,\"SensorInfo\":true,\"IsSupport\":true},\"VideoSource\":{\"VideoPolicy\":true,\"Input\":{\"IsSupport\":true,\"HdmiFirst\":false,\"Hdmi\":true},\"Output\":{\"HdmiToLvds\":false,\"IsSupport\":true},\"IsSupport\":true,\"V2\":true,\"VideoScale\":{\"FullScreen\":true,\"Custom\":true,\"ScaleScope\":true},\"SourceList\":true,\"Hdmi\":true,\"TimedSwitch\":true},\"DISPLAYCONTROL\":true,\"PLAYLOG\":true,\"Network\":{\"Wired\":true,\"IsSupportNetWorkCheck\":true,\"Mobile\":false,\"AP\":true,\"IsSupportModuleVersionUpdate\":false,\"WorkStateFor4G\":false,\"ApWall\":true,\"WiredNetworkConnectionWifi\":true,\"NetStateFor4G\":false,\"isSupportChannelList\":true,\"IsSupportSwitchWifiFailedBackToAp\":false,\"APPower\":false,\"IsSupportSimModeSwitch\":false,\"Wifi\":true,\"WiFiApSwitch\":false,\"Log4G\":false,\"AirPlane\":false,\"IsSupportModuleUpdate\":false,\"IsSupportMultiDns\":true,\"APSupport5G\":true,\"IsSupportGetModuleInfo\":false,\"ApAutoChannel\":true,\"GetConnectionStatus\":true,\"IsSupport\":true,\"IsSupportApChannelSet\":true,\"Apn\":false,\"HiddenSSID\":true,\"Restart4GModule\":false,\"IsSupportApNameSet\":true},\"VNNOX\":true,\"SystemInfoMsg\":true,\"Storage\":{\"ExInfo\":true},\"ZipRunningLog\":{\"IsSupportZipRunningLogInfo\":true,\"sysLogUpload\":true,\"sysLog\":true},\"INDICATORLIGHT\":true,\"Resolution\":{\"CustomVideoSourceModeSwitching\":false,\"IsSupport\":true,\"RecommendCustomResolution\":false,\"CustomResolution\":true,\"Resolution_Non_List\":false,\"AutoScreenMatchingResolution\":false,\"RecommendCustomResolutionReboot\":false},\"Monitoring\":{\"LedPortLinkV2\":true,\"SwitchOfAutoReport\":true,\"IsSupport\":true,\"CPU\":true,\"PlayProcess\":true,\"Memory\":true,\"FanInfo\":true,\"LedOpticalPortLink\":true,\"LedPortRedundance\":true,\"Fan\":true,\"AmbientBrightness\":true,\"LedPortLink\":true,\"ClearMedia\":true},\"Traffic\":{\"Protocol_Debugging\":false,\"Monitoring_Control\":false},\"Bluetooth\":{\"IsSupport\":true,\"Switch\":true},\"LOADER\":true,\"NonSupportTrafficDisplay\":true,\"PowerManager\":{\"RelayPowerConfig\":true,\"FunctionSensorConfig\":true,\"BootAnimation\":false,\"PowerCustomConfig\":true,\"FunctionPower\":true,\"FunctionPowerManager\":true,\"FunctionDelayTime\":true,\"IsSupportProduct\":true,\"IsSupport\":true,\"MeePowerControl\":true,\"SolidPower\":true,\"FunctionPowerConfig\":false,\"FunctionIndexControl\":true,\"PowerSettings\":true,\"LabelEnable\":true,\"RelayPower\":true},\"Brightness\":{\"Validity\":true,\"V2\":true,\"CompleteCron\":true,\"ScreenProtection\":true,\"FloatValue\":true,\"SupportPeriod\":true},\"ScreenConfig\":{\"PortInfoConfiguration\":true,\"IsSupportProduct\":true,\"autoSplice\":false,\"Redundancy\":true,\"LongScreen\":true,\"Config\":true,\"ScreenJoint\":false,\"IsSupport\":true,\"isScreenComplex\":true},\"CustomResolution\":true,\"TimeControl\":{\"Manual\":true,\"DayLightOffset\":true,\"Gps\":false,\"Lora\":false,\"IsSupport\":true,\"UnifiedTimeZoneV1\":true,\"NTP\":true},\"POWER\":true,\"RadioFrequencyManage\":{\"IsSupportLoraInfo\":false,\"IsSupport\":false,\"IsSupportProduct\":false},\"NEWPROTOCOL\":true,\"Upgrade\":{\"IsSupportCustomUpdate\":false,\"IsSupportCheckValid\":true,\"IsReportWs\":true},\"Rotation\":{\"IsSupport\":false,\"IsSupportProduct\":false},\"REBOOT\":true,\"Scene\":{\"IsSupport\":true},\"ProductTest\":{\"FanEnable\":false,\"TimeControl\":true},\"Calibrate\":{\"IsSupport\":true},\"COLORTEMPERATURE\":true,\"UPDATE_PROGRAM\":true,\"RELAYPOWER\":true,\"LIGHT\":true,\"TU_PRODUCT\":true,\"DataChannel\":{\"IsSupport\":true},\"DeviceInfo\":{\"Specifications\":true},\"GPSLOCATION\":false,\"UpgradeForOta\":true,\"SourceOutMode\":{\"IsSupportChangeSourceOutMode\":true},\"SmartModule\":{\"IsSupport\":true},\"Location\":{\"IsSupport\":true},\"Detect\":{\"IsSupport\":true},\"CscParameters\":{\"ColorTemperature\":true},\"ReverseServer\":{\"IsSupport\":true},\"RESET_INFO\":true,\"SYNC_PLAY\":true,\"ProtocolTest\":{\"ThreeGeneration\":true},\"CARE\":true,\"UPDATEOS\":true,\"HardwareDisplayV2\":true,\"TIMEZONE\":true,\"DevService\":{\"MonitorWeb\":true,\"SSH_SYS\":true,\"SSH\":true},\"ONE_KEY_SELF_CHECK\":true,\"SPOTS\":true,\"PlayServiceEnable\":{\"IsSupport\":false},\"RELAYPOWERCONFIG\":true,\"Account\":{\"FtpPassword\":true},\"WIFI\":true,\"FIXEDPOINT\":false,\"VIDEO_SOURCE_SWITCH\":true,\"SCREENPOWER\":true,\"Download\":{\"ResumableDownload\":true},\"UPDATE\":true,\"DisplayPort\":{\"IsSupport\":true},\"HardwareDisplayAccelerateV2\":true,\"SelfCheckConfig\":{\"Progress\":true},\"SCREENSHOT\":true,\"WirelessScreen\":true,\"TERMINALINFO\":true,\"RESET\":true,\"DisplayEcho\":{\"IsSupport\":true},\"DEMOTEOS\":false,\"Demote\":{\"IsSupport\":true,\"IsReportWs\":true},\"AssistiveTouch\":true,\"NEXUSFONT\":true,\"UpgProgressForOffline\":true,\"HttpServer\":true,\"SelfCheck\":true,\"SystemErrorUpdate\":true,\"MonitoringCard\":{\"IsSupport\":true},\"VOICE\":true}}"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0表示成功|
|» message|string|true|none||响应消息|
|» data|string|true|none||JSON字符串格式的功能配置信息<br /><br />|参数名|类型|版本号|可选性|说明|<br />|:-|:-:|:--:|:--:|:-|<br />| version |String  |1.3.3|必选| 终端版本号 |<br />| config_info | object |1.3.0|必选| 支持的功能信息 |<br />| REBOOT | boolean |1.3.0|必选| 是否支持重启 |<br />| LOADER | boolean |4.6.0|必选| 是否支持进入loader模式 |<br />| SCREENPOWER | boolean |1.3.0|必选| 是否支持开关屏 |<br />| SYNC_PLAY | boolean |1.3.0|必选| 是否支持同步播放 |<br />| SPOTS | boolean |1.8.0|必选| 是否支持插播 |<br />| VIDEO_SOURCE_SWITCH | boolean |1.3.0|必选| 是否支持视频源切换 |<br />| UPDATE | boolean |1.3.0|必选| 是否支持升级功能 |<br />| SCREENSHOT | boolean |1.3.0|必选| 是否支持截屏功能 |<br />| SCREENSHOT_V2 | boolean |2.1.1|必选| 是否支持截屏优化功能 |<br />| UPDATE_PROGRAM | boolean |2.1.1|必选| 是否支持使用新协议更新节目 |<br />| TIMEZONE | boolean |1.3.0|必选| 是否支持设置/获取时区功能 |<br />| POWER | boolean |1.3.0|必选| 是否支持控制电源功能 |<br />| VOICE | boolean |1.3.0|必选| 是否支持控制音量功能 |<br />| LIGHT | boolean |1.3.0|必选| 是否支持控制亮度功能 |<br />| UPDATEOS | boolean |1.3.0|必选| 是否支持系统升级 |<br />| WIFI | boolean |1.3.1|必选| 是否支持wifi station |<br />|CARE|boolean|1.6.0 |必选|是否支持Care|<br />|VNNOX|boolean|1.6.0 |必选|是否支持vnnox|<br />|PLAYLOG|boolean|1.6.0 |必选|是否支持播放日志|<br />|COLORTEMPERATURE|boolean|1.6.0 |必选|是否支持色温|<br />|INDICATORLIGHT|boolean|1.6.0 |必选|是否支持指示灯|<br />|NEXUSFONT|boolean|1.6.0 |必选|是否支持字体管理|<br />|NEWPROTOCOL|boolean|1.7.0|必选|是否支持新协议|<br />|RELAYPOWER|boolean|1.7.0|必选|是否支持本板电源|<br />|RELAYPOWERCONFIG|boolean|1.7.0|必选|是否支持本板电源配置|<br />|RESET|boolean|1.6.0|必选|是否支持恢复出厂设置|<br />|RESET_INFO|boolean|4.7.3|必选|是否支持U盘重置信息|<br />|TERMINALINFO|boolean|1.6.0|必选|是否支持终端信息|<br />|ONE_KEY_SELF_CHECK|boolean|2.4.0|必选|是否支持一键自检|<br />|GPSLOCATION|boolean|3.4.0|必选|是否支持精准GPS|<br />|FIXEDPOINT|boolean|1.9.3(定制) 4.7.0通用|必选|是否支持定点投放|<br />| CustomResolution | boolean |1.3.1|必选| 是否支持自定义分辨率 |<br />| Account | object |3.6.0|必选| 支持的账号功能 |<br />| FtpPassword| boolean |3.6.0|必选|是否支持设置ftp密码|<br />| Brightness- | object |1.3.1|必选| 亮度模块支持的功能 |<br />| Validity| boolean |1.3.1|必选| 是否支持有效期 |<br />| CompleteCron | boolean |1.3.1|必选| 是否支持完整Cron表达式 |<br />| FloatValue | boolean |1.3.1|必选| 是否支持Float类型亮度值 |<br />| SupportPeriod | boolean |3.5.0|必选| 是否支持设置环境亮度采集周期 |<br />| Network-|object|1.3.3|必选|网络模块支持的功能|<br />| IsSupport|boolean|1.3.3|必选|是否支持网络功能|<br />| Wifi|boolean|1.3.3|必选|是否支持WiFi(此字段为1.3.3版本判断wifi支持的字段，上边WIFI字段废弃不用，但继续保留为了兼容)|<br />| HiddenSSID|boolean|3.7.0|必选|是否支持连接隐藏SSID的wifi|<br />| Wired|boolean|1.6.0|必选|是否支持有线网络|<br />| AP|boolean|1.6.0|必选|是否支持AP网络|<br />| ApWall|boolean|3.7.0|必选|是否支持ap隔离|<br />| APPower|boolean|3.8.2|必选|是否支持ap功率设置|<br />| IsSupportApChannelSet|boolean|2.1.1|必选|是否支持AP信道设置|<br />| CompatTUAutoChannel|boolean|平台4.8.0|必选|是否支持AP兼容TU自动信道|<br />| IsSupportApNameSet|boolean|TU 1.5|必选|是否支持设置ap名称|<br />|Mobile|boolean|1.6.0|必选|是否支持移动网络|<br />|IsSupportMultiDns|boolean|1.6.0|必选|是否支持多个DNS地址|<br />|WiFiApSwitch|boolean|1.7.0|必选|是否支持wifi-ap/station切换|<br />|WiredNetworkConnectionWifi|boolean|3.7.2|必选|是否支持连接有线网络时连接wifi|<br />|StaticWiFi|boolean|3.7.2|必选|是否支持静态wifi设置|<br />|GetConnectionStatus|boolean|3.6.0|必选|是否支持网络连接状态获取|<br />|Apn|boolean|1.8.0|必选|是否支持APN|<br />|AirPlane|boolean|1.8.0|必选|是否支持飞行模式|<br />|NetStateFor4G|boolean|1.8.0|必选|是否支持4G网络状态检测|<br />|Restart4GModule|boolean|1.8.00|必选|是否支持断上电4G模块|<br />|WorkStateFor4G|boolean|1.8.0|必选|是否支持4G模块工作状态检测|<br />|Log4G|boolean|1.8.0|必选|是否支持4G日志获取|<br />|IsSupportSimModeSwitch|boolean|1.9.2|必选|是否支持切换SIM模式|<br />|IsSupportGetModuleInfo|boolean|1.9.2|必选|是否支持获取模块信息|<br />|IsSupportModuleVersionUpdate|boolean|1.9.2|必选|是否支持模块升级|<br />|IsSupportSwitchWifiFailedBackToAp|boolean|3.7.0|必选|是否支持从ap 切 station 切失败可以切回ap|<br />|IsSupportModuleUpdate|boolean|3.3.0|必选|是否支持4G模块升级|<br />|isSupportChannelList|boolean|4.8.0|必选|是否支持获取信道列表|<br />|VideoSource|object|1.3.3|必选|视频源模块支持的功能(VIDEO_SOURCE_SWITCH字段不能满足express，故加此字段)|<br />|-IsSupport|boolean|1.3.3|必选|是否支持视频源模块|<br />|-Hdmi|boolean|1.3.3|必选|是否支持Hdmi视频源|<br />|Input|object|1.6.0|必选|输入源|<br />|IsSupport|boolean|1.6.0|必选|是否支持输入源|<br />|Hdmi|boolean|1.6.0|必选|是否支持hdmi输入源|<br />|HdmiFirst|boolean|NS2K 4.4.4|必选|是否支持HDMI优先|<br />|HdmiScale|boolean|NS2K 4.4.4|必选|是否支持HDMI缩放|<br />|Output|object|1.6.0|必选|输出源|<br />|IsSupport|boolean|1.6.0|必选|是否支持输出源|<br />|HdmiToLvds|boolean|1.6.0|必选|是否支持hdmi与lvds输出源|<br />|VideoScale|object|1.6.0|必选|视频源缩放|<br />|-ScaleScope|object|1.6.0|必选|是否支持返回缩放范围、最大带载|<br />|multiSource|object|1.6.0|必选|多路源相关支持功能|<br />|-IsSupport|boolean|1.6.0|必选|是否多路源|<br />|-multiSource|boolean|1.6.0|必选|是否支持多路源|<br />|RadioFrequencyManage-|object|1.3.3|必选|射频管理模块支持的功能|<br />|-IsSupport|boolean|1.3.3|必选|是否支持射频管理|<br />|-IsSupportLoraInfo|boolean|1.3.3|必选|是否支持Lora信息检测功能|<br />|-IsSupportProduct|boolean|1.5.0|必选|产品是否支持，主要指硬件是否支持该功能|<br />|-IsSupportRetry|boolean|4.5.2.0201.CTM13.1.1|必选|产品是否支持，主要指lora重试相关参数|<br />|Upgrade|object|1.3.4|必选|升级模块|<br />|IsSupportCheckValid|boolean|1.3.4|必选|是否支持升级可行性检查|<br />|IsReportWs|boolean|TU1.6.0|必选|增加升级信息通过网关上报能力|<br />|IsSupport|boolean|4.6.0|必选|是否支持降级烧写|<br />|SourceOutMode|object|1.3.4|必选|输出源模式|<br />|IsSupportChangeSourceOutMode|boolean|1.3.4|必选|是否支持输出源HDMI/DVI切换|<br />|ZipRunningLog|object|1.3.4|必选|运行时文件路径获取|<br />|IsSupportZipRunningLogInfo|boolean|1.3.4|必选|是否支持获取运行日志|<br />|sysLog|boolean|3.6.2|必选|是否支持系统日志|<br />|sysLogUpload|boolean|4.6.0|必选|是否支持系统日志到vnnox|<br />|ReceiveCard|object|1.6.0 |必选|接收卡相关功能|<br />|-IsSupport|boolean|1.6.0 |必选|是否支持多功能卡|<br />|-Config|boolean|1.6.0|必选|是否支持多功能卡配置|<br />|-Temperature|boolean|1.6.0|必选|是否支持多功能卡温度|<br />|-Modules|boolean|3.5.0|必选|是否支持模组|<br />|-Voltage|boolean|3.5.0|必选|是否支持电压|<br />|-Lock|boolean|3.6.0|必选|是否支持锁定|<br />|-Update|boolean|3.7.4、3.9.0(3566)|必选|是否支持接收卡升级|<br />|-CloudModules|boolean|TU1.4.0|必选|是否支持云灯板|<br />|-IsSupportCloudUpdate|boolean| 4.7.4.1701.CTM11.1.1|必选|支持云端升级接收卡固件和恢复配置文件|<br />|ScreenConfig|object|1.6.0|必选|配屏相关功能|<br />|IsSupport|boolean|1.6.0|必选|是否支持配屏相关功能|<br />|Config|boolean|1.6.0|必选|是否支持配置（拓扑）|<br />|ScreenJoint|boolean|1.6.0|必选|是否支持多屏拼接|<br />|SoftJoint|boolean|NS2K 1.0.0|必选|是否支持软拼接|<br />|isScreenComplex|boolean|3.5.0|必选|是否是复杂屏|<br />|Redundancy|boolean|1.6.0|必选|是否支持设置网口冗余|<br />|LongScreen|boolean|1.6.0|必选|是否支持配超长屏|<br />|IsSupportProduct|boolean|1.6.0|必选|产品是否支持，主要指硬件是否支持该功能|<br />|autoSplice|boolean|3.6.2|必选|是否支持自动拼接(区别ScreenJoint字段，此字段特指通过HDMI串口通讯的自动拼接)|<br />|Monitoring|object|1.6.0|必选|监控相关功能|<br />|-IsSupport|boolean|1.6.0|必选|是否支持监控相关功能|<br />|-ClearMedia|boolean|1.6.0|必选|是否支持清除媒体|<br />|-Memory|boolean|1.6.0|必选|是否支持内存监控|<br />|-CPU|boolean|1.6.0|必选|是否支持CPU监控|<br />|-AmbientBrightness|boolean|1.6.0|必选|是否支持环境亮度监控|<br />|-SwitchOfAutoReport|boolean|3.7.0|必选|是否支持监控数据上报的开关|<br />|-Fan|boolean|5.0.0|必选|是否支持主控风扇|<br />|TimeControl|object|1.6.0|必选|对时相关功能|<br />|IsSupport|boolean|1.6.0|必选|是否支持对时功能|<br />|Manual|boolean|1.6.0|必选|是否支持手动对时|<br />|NTP|boolean|1.6.0|必选|是否支持NTP对时|<br />|Lora|boolean|1.6.0|必选|是否支持lora对时|<br />|Gps|boolean|3.2.0|必选|是否支持GPS对时|<br />|UnifiedTimeZoneV1|boolean|1.6.1|可选|是否统一时区|<br />|DayLightOffset|boolean|2.0.0|必选|是否支持夏令时偏移量|<br />|GroupTiming|boolean|NS2K 1.0.0|必选|是否支持组网对时|<br />|Resolution|object|1.6.0|必选|分辨率相关功能|<br />|IsSupport|boolean|1.6.0|必选|是否支持切换分辨率|<br />|RecommendCustomResolution|boolean|3.8.2|必选|是否支持推荐分辨率设置|<br />|CustomResolution|boolean|1.6.0|必选|是否支持自定义分辨率，上边CustomResolution字段废弃不用，但继续保留为了兼容|<br />|CustomVideoSourceModeSwitching|boolean|4.1.0|必选|是否支持分辨率模式切换|<br />|SensorBoard|object|1.5.0|必选|传感器子板相关功能|<br />|IsSupport|boolean|1.5.0|必选|是否支持传感器子板|<br />|IsSupportJC6|boolean|3.5.0（定制）|必选|是否支持JC6，当JC6为true时，通用传感器失效|<br />|SensorInfo|boolean|1.5.0|必选|是否支持获取及设置传感器的信息(保留)|<br />|IsSupportSensorConfigUpdate|boolean|3.6.0|必选|是否支持传感器配置文件更新能力集|<br />|IsSupportConfig485Occupied|boolean|4.6.0|必选|是否支持设置配置485端口占用与否的能力集|<br />|IsSupportProduct|boolean|1.6.0|必选|产品是否支持，主要指硬件是否支持该功能|<br />|Rotation|object|1.6.0|必选|旋转功能|<br />|IsSupport|boolean|1.6.0|必选|是否支持旋转|<br />|IsSupportProduct|boolean|1.6.0|必选|产品是否支持，主要指硬件是否支持该功能|<br />|PlayManager|object|1.8.0|必选|播放管理功能，主要指获取播放状态，切换节目，控制播放节目|<br />|IsSupport|boolean|1.8.0|必选|是否支持播放管理|<br />|supportPause|boolean|4.8.0|必选|是否支持暂停播放|<br />|ProgramListManager|boolean|1.8.0|必选|是否支持节目列表管理|<br />|LocalUpdate|boolean|3.10.0|必选|是否支持局部更新|<br />|CheckPlayer|boolean|3.12.0|必选|是否支持超规格检测|<br />|CheckPlayer|boolean|3.12.0|必选|是否支持超规格检测|<br />|PresetPicture|boolean|1.6.0|必选|是否支持预制图片|<br />|ProgramImport|boolean|1.6.0|必选|是否支持节目导入|<br />|PlayerVersion|boolean|1.6.0|必选|是否支持播放平台版本获取|<br />|ParagrapSetting|boolean|4.0.0|必选|是否支持段落设置|<br />|SimpleUDiskProgram|boolean|NS2K 4.4.4|必选|是否支持简易U盘播放|<br />|PlayType|boolean|NS2K 4.4.4|必选|是否支持屏幕播放类型|<br />|WebPageNoInternetDefaultPicture|boolean|4.6.0|必选|是否支持设置网页媒体在无网时的默认图片|<br />|SuperWideScreen|boolean|4.6.0|必选|是否支持超长屏|<br />|ColorfulTextStroke|boolean|平台1.6.0|必选|是否支持炫彩字套色|<br />|Program|object|4.1.0(魔方屏定制)|必选|节目媒体支持能力|<br />|CubeHolographic|boolean|4.1.0(魔方屏定制)|必选|是否支持3D全息媒体|<br />|InfraredDetector|object|1.9.1(定制)|必选|开关量外部设备调节功能， 红外感应设备（高低电平）|<br />|IsSupport|boolean|1.9.1(定制)|必选|是否支持外部设备调节|<br />|IsSupportProduct|boolean|1.9.1(定制)|必选|产品是否支持，主要指硬件是否支持该功能|<br />|IsSupportProduct|boolean|1.9.1(定制)|必选|产品是否支持，主要指硬件是否支持该功能|<br />|PowerManager|object|2.1.1|必选|电源控制|<br />|IsSupport|boolean|2.1.1|必选|是否支持电源控制|<br />|IsSupportProduct|boolean|2.1.1|必选|产品是否支持，主要指硬件是否支持该功能|<br />|RelayPowerConfig|boolean|2.1.1|必选|是否支持本板电源配置标签|<br />|RelayPower|boolean|2.1.1|必选|是否支持本板电源|<br />|SolidPower|boolean|2.1.1|必选|是否支持固态继电器|<br />|FunctionPower|boolean|3.5.0|必选|是否支持多功能卡继电器|<br />|FunctionPowerConfig|boolean|4.1.0|必选|是否支持多功能卡继电器的配置(express之前只有会读，没有配置)|<br />|PowerCustomConfig|boolean|2.1.1|必选|是否支持本板和固态继电器自定义标签配置|<br />|ReverseServer|object|3.4.0|必选|远程SDK|<br />|IsSupport|boolean|3.4.0|必选|是否支持远程SDK连接与命令|<br />|SmartModule|object|3.5.0|必选|智能模组|<br />|IsSupport|boolean|3.5.0|必选|是否支持智能模组|<br />|MonitoringCard|object|3.5.0|必选|监控卡|<br />|IsSupport|boolean|3.5.0|必选|是否支持监控卡|<br />|Detect|object|3.5.0|必选|点检|<br />|IsSupport|boolean|3.5.0|必选|是否支持点检|<br />|Location|object|3.5.0|必选|发送卡位置信息|<br />|IsSupport|boolean|3.5.0|必选|是否支持位置获取|<br />|DisplayPort|object|3.5.0|必选|发送卡屏体网口|<br />|IsSupport|boolean|3.5.0|必选|是否支持发送卡屏体网口获取|<br />|Configuration|object|3.7.0|必选|终端配置项|<br />|ConfigReportPolicy|boolean|3.7.0|必选|是否支持配置终端上报策略|<br />|GetSupportedVersion|boolean|3.7.0|必选|是否支持获取终端支持的协议版本|<br />|SystemErrorUpdate|boolean|3.12.0|必选|是否支持系统错误上报|<br />|DataChannel|object|3.7.7|必选|数据通道能力结构体|<br />|IsSupport|boolean|3.7.7|必选|是否支持数据通道|<br />|ProductTest|object|4.2.0|必选|生产测试工具能力结构体|<br />|-TimeControl|boolean|4.2.0|必选|是否支持对时|<br />|InfraredDetector|object|4.1.3.0101.CTM6.1.1|必选|红外感应能力结构体|<br />|-IsSupport|boolean|4.1.3.0101.CTM6.1.1|必选|红外感应能力|<br />|-IsSupportProduct|boolean|4.1.3.0101.CTM6.1.1|必选|红外感应产品|<br />|-IsSupportInfraredSensingProgram|boolean||必选|支持红外感应切换节目|<br />|ProtocolTest|object|4.4.0|必选|协议调试|<br />|-ThreeGeneration|boolean|4.4.0|必选|三代协议|<br />|DevService|object|4.4.0|必选|开发者服务|<br />|-SSH|boolean|4.4.0|必选|ssh服务|<br />|-MonitorWeb|boolean|4.4.0|必选|MonitorWeb服务|<br />|DeviceState|object|NS2K 4.4.4|必选|设备状态|<br />|-SystemPower|boolean|NS2K 4.4.4|必选|开关机|<br />|DeviceDisplay|object|NS2K 4.4.4|必选|设备显示|<br />|-Mapping|boolean|NS2K 4.4.4|必选|显示Mapiing|<br />|-BootPage|boolean|NS2K 4.4.4|必选|显示BootPage|<br />|OuterAppPlay|object|TU定制|必选|播放三方APP指定页面内容|<br />|-IsSupport|boolean|TU定制|必选|是否支持|<br />|-DouYin|boolean|TU定制|必选|是否支持抖音|<br />|Download|object|V4.6.0|必选|下载|<br />|-IsSupport|boolean|V4.6.0|必选|是否支持|<br />|-ResumableDownload|boolean|V4.6.0|必选|是否支持断点续传下载|<br />|HardwareDisplay|boolean|TU|必选|是否支持硬件打屏|<br />|Calibrate|object|TU|必选|校正|<br />|-IsSupport|boolean|TU|必选|是否支持校正|<br />|HardwareDisplayV2|boolean|TU|必选|是否支持硬件打屏V2|<br />|HardwareDisplayAccelerateV2|boolean|TU|必选|是否支持提速的硬件打屏V2|<br />|HttpServer|boolean|TU1.4.0|必选|是否支持HTTP服务|<br />|UpgradeForOta|boolean|TU1.5.0|必选|是否支持OTA升级|<br />|DeviceInfo|Object|V4.7.0|必选|是否支持设备规格信息|<br />|-Specifications|boolean|V4.7.0|必选|是否支持设备总内存信息获取|<br />|-DisplaySenderFpgaVer|boolean|TU1.6.1|必选| 是否支持显示发送卡FPGA版本 |<br />|MediaHdmi|boolean|V5.0.0|可选|是否支持hdmi媒体|<br />|RecommendCustomResolutionReboot|boolean|V4.7.1|可选|支持自定义推荐分辨率后重启设备|<br />|UpgProgressForOffline|boolean|V4.7.3|可选|支持离线升级查询进度|<br />|FanEnable|boolean|V4.7.3|必选|支持开关风扇|<br />|Genlock| boolean| TU4KPro 1.5.4.0101 |必选||Genlock模块|<br />|-IsSupport|boolean|TU4KPro 1.5.4.0101|必选|是否支持Genlock|<br />|CscParameters|object|平台1.6.0|必选|CSC参数相关功能|<br />|-IsSupport|boolean|平台1.6.0|必选|是否支持CSC参数相关功能|<br />|-Saturation|boolean|平台1.6.0|必选|是否CSC参数饱和度设置和获取|<br />|-Contrast|boolean|平台1.6.0|必选|是否CSC参数对比度设置和获取|<br />|-Hue|boolean|平台1.6.0|必选|是否CSC参数色调设置和获取|<br />|-ColorTemperature|boolean|平台1.6.0|必选|是否CSC参数色温设置和获取|<br />|-Sharpness|boolean|平台1.6.0|必选|是否CSC参数的锐度设置和获取|<br />|DisplayEcho|object|平台 1.6.0.B5|可选|设备回显|<br />|-IsSupport|boolean|平台1.6.0.B5|必选|是否支持设备回显相关功能|<br />|Configuration.RequestCommandSync|object|平台 1.6.0与4.8.0|可选|云端requestId上报一致能力|<br />|-IsSupport|boolean|平台 1.6.0与4.8.0|必选|是否支持支持云端requestId上报一致能力|<br />|LinkScreen|object|平台 1.6.0与4.8.0|可选|支持接收卡连屏文件云端下发能力RECEIVE_CARD_LINK_SCREEN|<br />|-IsSupport|boolean|平台 1.6.0与4.8.0|必选|是否支持接收卡连屏文件云端下发能力|<br />|PlayProcess|object|平台 1.6.0与4.8.0|可选|支持care监控播放进程状态的能力集|<br />|-IsSupport|boolean|平台 1.6.0与4.8.0|必选|支持care监控播放进程状态的能力集 MONITORING_PLAY_PROCESS|<br />|FanInfo|object|平台 1.6.0与4.8.0|可选|支持风扇监控数据获取功能|<br />|-IsSupport|boolean|平台 1.6.0与4.8.0|必选|支持风扇监控数据获取功能 MONITORING_FAN_INFO|<br />| SelfCheckConfig  |object|平台 1.6.0与4.8.0|可选|1、支持自检进度上传云端；2、支持自检报告上传进度给云端|<br />|-IsSupport|boolean|平台 1.6.0与4.8.0|必选|1、支持自检进度上传云端；2、支持自检报告上传进度给云端 SELF_CHECK_PROGRESS|<br />| LedPortLinkV2  |object|平台 1.6.0与4.8.0|可选| 是否支持云端获取LED的网口/光口相关状态信息 |<br />|-IsSupport|boolean|平台 1.6.0与4.8.0|必选| 是否支持云端获取LED的网口/光口相关状态信息 |<br />|Demote|object|TU1.6.1|必选| 降级 |<br />|-IsReportWs|boolean|TU1.6.1|必选| 降级信息是否支持ws推动 |<br />|-IsSupport|boolean|TU1.6.1|必选| 是否支持降级 ||

## POST 设置时间

POST /terminal/core/v1/device/time

> Body 请求参数

```json
{
  "timeZone": "Asia/Shanghai",
  "utcTimeMillis": 1644889612742
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» timeZone|body|string| 是 | 时区|none|
|» utcTimeMillis|body|integer| 是 | 时间戳|毫秒值|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "timeZone": "Australia/Perth",
    "utcTimeMillis": 1723808875562
  },
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|返回结果状态|0：成功；1：失败；3：下发的时区为空，且时间戳也未空的情况；16：下发结构体为空字串|
|» data|object|true|none|返回结构体|none|
|»» timeZone|string|true|none|时区|none|
|»» utcTimeMillis|integer|true|none|时间戳|毫秒值|
|» message|string|true|none|返回结果信息|none|

## GET 获取时间

GET /terminal/core/v1/device/time

> Body 请求参数

```json
{}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "timeZone": "Asia/Shanghai",
    "utcTimeMillis": 1644889612842
  },
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|返回结果状态|0：成功；1：失败|
|» data|object|true|none|返回结构体|none|
|»» timeZone|string|true|none|时区|none|
|»» utcTimeMillis|integer|true|none|时间戳|毫秒值|
|» message|string|true|none|返回结果信息|none|

<a id="opIdgetNtpTimeConfig"></a>

## GET 获取在线NTP校时配置

GET /terminal/core/v1/time/ntp/config

获取终端NTP校时配置信息，包括是否启用、服务器地址和同步状态等

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "enable": true,
    "server": "ntp1.aliyun.com",
    "syncStatus": {
      "lastMessageTime": 0,
      "status": 2
    }
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» enable|boolean|true|none||ntp 是否使能|
|»» server|string|true|none||ntp 服务器地址|
|»» ntpLocal|boolean|false|none||是否是本地盒子的Ntp服务|
|»» ntpDeviceSN|integer|false|none||本地盒子的Ntp服务盒子SN号|
|»» syncStatus|object|false|none||ntp对时状态结构体|
|»»» status|integer|true|none||ntp对时状态 status 2：异常状态 1：正常状态|
|»»» lastMessageTime|integer|true|none||最后一次数据同步时间|

<a id="opIdsetNtpTimeConfig"></a>

## POST 设置在线NTP校时配置

POST /terminal/core/v1/time/ntp/config

设置终端NTP校时配置信息，包括是否启用和服务器地址等

> Body 请求参数

```json
{
  "enable": false,
  "server": "ntp1.aliyun.com"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|[NtpConfigBean](#schemantpconfigbean)| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />1：设置失败<br />3：入参异常|
|» message|string|true|none||响应消息|

<a id="opIdgetDayLight"></a>

## GET 获取是否夏令时

GET /terminal/core/v1/time/day/light

获取夏令时状态信息，包括时间补偿值和是否开启夏令时

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|timeZone|query|string| 否 ||时区，例如"Asia/Shanghai"|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "timeOffsetValue": 3600,
    "isUseDayLightTime": true
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />16：入参异常|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» timeOffsetValue|integer|true|none||时间补偿值，以秒为单位，带符号数。例如：+3600；一般大于0则值存在夏令时|
|»» isUseDayLightTime|boolean|true|none||这个值来源于timeOffsetValue，当timeOffsetValue > 0则为true，表征是否开启夏令时|

<a id="opIdclearAllMedia"></a>

## POST 清除所有媒体

POST /terminal/core/v1/media/clear/all

清除终端所有媒体，包括正在播放的媒体

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />1：清理失败|
|» message|string|true|none||响应消息|

<a id="opIdgetWifiList"></a>

## GET 获取WIFI列表

GET /terminal/core/v1/wifi/station/list

获取终端周围的WiFi列表信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "result": [
      {
        "ssid": "AirStation",
        "bssid": "00:24:a5:bc:f4:56",
        "level": 4,
        "security": "PSK:WPA2",
        "state": 5
      },
      {
        "ssid": "ESAY_PLUTO",
        "bssid": "c8:3a:35:47:ee:08",
        "level": 3,
        "security": "WPA",
        "state": 0
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» result|[object]|true|none||none|
|»»» ssid|string|true|none||wifi名称|
|»»» bssid|string|false|none||wifi的bssid|
|»»» level|integer|true|none||wifi信号等级|
|»»» security|string|true|none||加密方式：PSK:WPA，PSK:WPA2，PSK:WPA_WPA2，EAP，WEP，NONE|
|»»» state|integer|true|none||wifi的连接状态<br /><br />ST_IDLE	                        ：     0      ：闲置状态，即尚未连接过<br />ST_CONFIGURED	        ：	1	：已经配置过，即已经保存了密码<br />ST_CONNECTING	        ：	2	：正在连接<br />ST_CONNECTED	        ：	5	：已连接<br />ST_PASSWORD_ERROR	：	6	：密码错误<br />ST_DISCONNECTED	：	8	：已断开连接|
|»»» frequency|integer|false|none||频率|

#### 枚举值

|属性|值|
|---|---|
|state|0|
|state|1|
|state|2|
|state|3|
|state|4|
|state|5|
|state|6|
|state|7|
|state|8|
|state|9|

<a id="opIdconnect"></a>

## POST 连接WI-FI

POST /terminal/core/v1/wifi/station/connect

连接指定的WiFi网络，触发连接后可通过wifi列表（/v1/wifi/station/list）来获取最新状态

> Body 请求参数

```json
{
  "ssid": "AirStation",
  "password": "12345678",
  "hiddenSSID": true,
  "security": "PSK:WPA2"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» ssid|body|string| 是 ||wifi名称|
|» password|body|string| 否 ||wifi密码，如果不传，则认为为空密码|
|» hiddenSSID|body|boolean| 是 ||是否是隐藏wifi，true-隐藏wifi，false-非隐藏wifi|
|» security|body|string| 否 ||一般隐藏wifi的时候，需要用到这个字段。密码加密方式: NONE, WPA-PSK/WPA2-PSK|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|

<a id="opIddisconnect"></a>

## POST 断开W-IFI连接

POST /terminal/core/v1/wifi/station/disconnect

断开指定WiFi网络的连接

> Body 请求参数

```json
{
  "ssid": "AirStation"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» ssid|body|string| 是 ||wifi名称|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|

<a id="opIdforgetPassword"></a>

## POST 忘记WI-FI密码

POST /terminal/core/v1/wifi/station/forget/password

忘记指定WiFi网络的密码

> Body 请求参数

```json
{
  "ssid": "wifi"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» ssid|body|string| 是 ||wifi名称|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|

<a id="opIdgetWifiStationState"></a>

## GET 获取WI-FI-STA开启状态

GET /terminal/core/v1/wifi/station/state

获取终端WIFI-STA开关的当前状态

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "state": 1
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» state|integer|true|none||1-开启，0-关闭|

#### 枚举值

|属性|值|
|---|---|
|state|0|
|state|1|

<a id="opIdsetWifiStationState"></a>

## POST 设置WI-FI-STA开启状态

POST /terminal/core/v1/wifi/station/state

设置终端WIFI-STA开关的状态

> Body 请求参数

```json
{
  "state": 0
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» state|body|integer| 是 ||1-开，0-关|

#### 枚举值

|属性|值|
|---|---|
|» state|0|
|» state|1|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|

<a id="opIdisApEnable"></a>

## GET 获取AP开关状态

GET /terminal/core/v1/wifi/ap/switch

获取终端设备WIFI-AP的开关状态

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "enable": true
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» enable|boolean|true|none||true表示开启，false表示关闭|

<a id="opIdsetApEnable"></a>

## POST 设置AP开关状态

POST /terminal/core/v1/wifi/ap/switch

设置终端设备WIFI-AP的开关状态

> Body 请求参数

```json
{
  "enable": true
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» enable|body|boolean| 是 ||true表示开启，false表示关闭|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|

<a id="opIdgetEtherNetInfo"></a>

## GET 获取有线网络信息

GET /terminal/core/v1/net/ethernet/info

获取当前有线网络连接状态，以及当前有线网络的配置信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "ethernets": [
      {
        "dhcp": true,
        "dns": [
          "172.16.0.202",
          "172.16.0.201"
        ],
        "gateWay": "192.168.1.1",
        "ip": "192.168.1.100",
        "mask": "255.255.255.0",
        "name": "eth0",
        "scopeId": -1
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» ethernets|[object]|true|none||none|
|»»» scopeId|integer|false|none||暂时没有用到，可不传。如果不知道，或者使用默认的，则填写-1|
|»»» name|string|false|none||暂时没有用到，可不传。name值，如 eth0,等等，可以指定的。|
|»»» dhcp|boolean|true|none||true的时候，表示使用动态地址分配，后面的字段无效|
|»»» ip|string|false|none||ip地址|
|»»» mask|string|false|none||子网掩码|
|»»» gateWay|string|false|none||网关|
|»»» dns|[string]|false|none||DNS|

<a id="opIdsetEtherNetInfo"></a>

## POST 设置有线网络信息

POST /terminal/core/v1/net/ethernet/info

设置当前有线网络连接状态，以及当前有线网络的配置信息

> Body 请求参数

```json
{
  "ethernets": [
    {
      "dhcp": false,
      "dns": [
        "172.16.0.201",
        "172.16.0.202"
      ],
      "gateWay": "192.168.0.1",
      "ip": "192.168.0.101",
      "mask": "255.255.255.0",
      "name": "eth0",
      "scopeId": -1
    }
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» ethernets|body|[object]| 是 ||none|
|»» scopeId|body|integer| 否 ||暂时没有用到，可不传。如果不知道，或者使用默认的，则填写-1|
|»» name|body|string| 否 ||暂时没有用到，可不传。name值，如 eth0,等等，可以指定的。|
|»» dhcp|body|boolean| 是 ||true的时候，表示使用动态地址分配，后面的字段无效|
|»» ip|body|string| 否 ||ip地址（静态必选）|
|»» mask|body|string| 否 ||子网掩码（静态必选）|
|»» gateWay|body|string| 否 ||网关（静态必选）|
|»» dns|body|[string]| 否 ||DNS（静态不可为空）|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|

## GET 获取屏老板绑定信息

GET /terminal/core/terminal/core/v1/care/bind

获取云监控（icare/vnnoxcare）绑定信息。

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证信息|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "state": true,
    "serverNodes": [
      {
        "label": "测试",
        "node": "t.novaicare.com"
      },
      {
        "label": "美国节点",
        "node": "care-us.novaicare.com"
      },
      {
        "label": "中国节点",
        "node": "care.novaicare.com"
      }
    ],
    "url": "t.novaicare.com",
    "username": "XXX",
    "isOnline": true
  },
  "message": "成功"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|false|none||错误码|
|» message|string|false|none||错误描述|
|» data|object|false|none||none|
|»» state|boolean|true|none||开启状态，true为开启，false为关闭，该字段已废弃，默认一直都是true|
|»» serverNodes|[object]|false|none||none|
|»»» label|string|true|none||服务器名称|
|»»» node|string|true|none||服务器地址|
|»» url|string|false|none||当前连接的服务器地址|
|»» username|string|false|none||绑定的用户名|
|»» isOnline|boolean|true|none||是否在线，true为在线，false为不在线|

## POST 设置屏老板绑定信息

POST /terminal/core/v1/care/bind

云监控（icare/vnnoxcare）绑定接口。

> Body 请求参数

```json
{
  "url": "care.novaicare.com",
  "username": "XXX",
  "source": {
    "type": 1,
    "platform": 1
  }
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证信息|
|body|body|object| 否 ||none|
|» url|body|string| 是 ||当前连接的服务器地址|
|» username|body|string| 是 ||绑定的用户名|
|» source|body|object| 否 ||none|
|»» type|body|integer| 是 ||平台类型|
|»» platform|body|integer| 是 ||具体来源|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "string"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|false|none||错误描述|

<a id="opIdgetStorageInfo"></a>

## GET 获取硬盘存储信息

GET /terminal/core/v1/monitor/storage

获取终端的存储信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "diskAvailableSize": 3.67,
    "diskTotalSize": 3.96,
    "storageInfos": [
      {
        "diskAvailableSize": 3938967552,
        "diskCriticalSize": 524288000,
        "diskReserveSize": 0,
        "diskTotalSize": 4248846336,
        "diskTotalSizeFormat": 64,
        "path": "/sdcard",
        "name": "Sdcard",
        "type": "LOCAL",
        "isExtend": false
      },
      {
        "diskAvailableSize": 7123402752,
        "diskCriticalSize": 524288000,
        "diskReserveSize": 314572800,
        "diskTotalSize": 64156041216,
        "diskTotalSizeFormat": 64,
        "path": "/storage/123E-4E5E",
        "name": "U盘1",
        "type": "EXTERNAL",
        "isExtend": true
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» diskTotalSize|number(float)|true|none||外部存储空间总大小，单位G : 包含扩容U盘|
|»» diskAvailableSize|number(float)|true|none||可用空间大小，单位G : 包含扩容U盘|
|»» storageInfos|[object]|true|none||none|
|»»» diskAvailableSize|integer(int64)|true|none||磁盘可用空间大小，单位Byte|
|»»» diskCriticalSize|integer(int64)|true|none||磁盘空间不足预警阀值，当剩余存储空间小于该值，部分功能可能无法正常使用，单位Byte|
|»»» diskReserveSize|integer(int64)|true|none||磁盘内部预留空间，单位Byte|
|»»» diskTotalSize|integer(int64)|true|none||磁盘存储空间总大小，单位Byte|
|»»» diskTotalSizeFormat|integer|true|none||磁盘存储空间总大小，单位GB ,用于上位机显示|
|»»» path|string|true|none||磁盘路径|
|»»» name|string|true|none||磁盘名称|
|»»» type|string|true|none||磁盘类型，1、"LOCAL"：内部存储（SD卡） 2、"EXTERNAL"：外部存储（U盘等）|
|»»» isExtend|boolean|true|none||是否是扩容u盘|

<a id="opIdgetCpuUsage"></a>

## GET 获取CPU使用率

GET /terminal/core/v1/monitor/cpu/usage

获取终端的CPU使用率信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "value": 18
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» value|number(float)|true|none||CPU使用率%|

<a id="opIdgetCpuTemperature"></a>

## GET 获取CPU温度

GET /terminal/core/v1/monitor/cpu/temperature

获取终端的CPU温度信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "value": 28
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» value|number(float)|true|none||CPU温度，单位为摄氏度|

<a id="opIdgetMemoryInfo"></a>

## GET 获取内存信息

GET /terminal/core/v1/monitor/available/memory

获取终端的内存信息，包括可用内存、总内存等

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "availableMemory": 8589934592,
    "value": 36,
    "totalMemory": 8589934592,
    "realTotalMemory": 8249643008,
    "totalMemoryFormat": 32
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» availableMemory|number(float)|true|none||可用内存，单位 byte|
|»» totalMemory|number(double)|true|none||经过换算的内存，单位 byte|
|»» realTotalMemory|number(double)|true|none||没有经过换算的最初总内存，单位 byte|
|»» value|number(float)|false|none||兼容上位机，之前字段（废弃））|
|»» totalMemoryFormat|integer|true|none||经过处理的总内存大小，单位 GB。如 16,32,64 等，用于上位机展示|

<a id="opIdsetPowerMode"></a>

## POST 设置终端电源模式

POST /terminal/core/v1/power/info/mode

设置终端电源控制模式，包括手动模式和定时模式

> Body 请求参数

```json
{
  "mode": 1
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» mode|body|integer| 是 ||电源的模式。1：定时，0：手动|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|

<a id="opIdgetPowerMode"></a>

## GET 获取终端电源模式

GET /terminal/core/v1/power/info/mode

获取终端电源控制模式，包括手动模式和定时模式

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "mode": 1
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» mode|integer|true|none||电源的模式。1：定时，0：手动|

<a id="opIdgetRunningLog"></a>

## GET 获取终端日志路径

GET /terminal/core/v1/log/running/zip

终端收到接口请求，先对现有运行日志进行压缩处理，然后返回对应压缩后的日志路径。可通过下载接口进行日志下载

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|path|query|string| 是 ||日志压缩产物存储的文件夹路径|
|async|query|boolean| 是 ||是否异步压缩|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "generalUrl": "/sdcard/nova/viplex_terminal/running_log",
    "zipUrl": "/sdcard/nova/viplex_terminal/log_zip/running_log_MYKA01303N0010000006.zip"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» generalUrl|string|true|none||运行日志目录路径|
|»» zipUrl|string|true|none||压缩后的运行日志路径，其格式为running_log_Sn.zip；终端在1.3.4版本-1.9.1版本，日志压缩路径保存在/sdcard/nova/viplex_terminal目录下，1.9.2版本及以后保存在/sdcard/nova/viplex_terminal/log_zip目录下|

# 显示屏控制相关

## GET 获取显示屏亮度

GET /terminal/core/v1/brightness

获取LED显示屏亮度值和亮度百分比

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {
    "ratio": 99.1,
    "brightness": 250
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||none|
|» message|string|true|none||none|
|» data|object|true|none||none|
|»» ratio|number|true|none||none|
|»» brightness|number|true|none||none|

## POST 设置显示屏亮度

POST /terminal/core/v1/brightness

设置显示屏亮度

> Body 请求参数

```json
{
  "ratio": 20,
  "brightness": 51,
  "solidity": true
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Content-Type|header|string| 否 ||none|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» ratio|body|number| 否 | 亮度百分比|显示屏亮度的百分比（0.0到100.0）；传brightness时，可省略百分比，保留1位小数|
|» brightness|body|number| 否 | 亮度值|显示屏亮度值（0~255），优先使用亮度值，没有亮度值时使用百分比|
|» solidity|body|boolean| 否 | 固化|固化是把亮度值保存到接收卡中，断电重启后可以保持亮度值，但是固化时间较长，建议不要频繁固化，每次固化时间间隔5s以上|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {}
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|none|
|» message|string|true|none|详细信息|none|
|» data|object|false|none||none|

## POST 设置定时亮度策略

POST /terminal/core/v1/brightness/timing-policy

用于定时亮度设置
注意：定时任务多次下发只执行最后一次，如果需要修改定时任务请先获取当前的定时任务，修改后重新下发

> Body 请求参数

```json
{
  "conditions": [
    {
      "cron": [
        "0 * * * * ? *"
      ],
      "brightness": 0,
      "enable": true
    },
    {
      "cron": [
        "30 * * * * ? *"
      ],
      "brightness": 255,
      "enable": true
    }
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» conditions|body|[object]| 是 ||策略集合|
|»» cron|body|[string]| 是 | cron表达式|每条条件使用cron表达式数组表示，当为数组时，cron表达式之间使用或的关系|
|»» brightness|body|number| 是 | 亮度值|显示屏亮度值（0~255）|
|»» enable|body|boolean| 否 | 使能|默认为true|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "tip msg",
  "data": {}
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||none|
|» message|string|true|none||none|
|» data|object|false|none||none|

## GET 获取定时亮度策略

GET /terminal/core/v1/brightness/timing-policy

用于获取定时亮度策略

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {
    "type": "BRIGHTNESS",
    "conditions": [
      {
        "brightness": 20,
        "cron": [
          "0 * * * * ? *"
        ],
        "enable": true
      },
      {
        "brightness": 150,
        "cron": [
          "30 * * * * ? *"
        ],
        "enable": true
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|none|
|» message|string|true|none|详细信息|none|
|» data|object|true|none||none|
|»» conditions|[object]|true|none||none|
|»»» brightness|integer|true|none|显示屏亮度值|none|
|»»» cron|[string]|true|none|cron表达式|none|
|»»» enable|boolean|true|none|是否生效|none|

## GET 获取显示屏屏幕状态

GET /terminal/core/v1/screen/power/status

获取显示屏屏幕开关状态

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "state": "OPEN"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||none|
|» data|object|true|none||none|
|»» state|string|true|none|显示屏屏幕状态|”OPEN”:亮屏，”CLOSE”:息屏|
|» message|string|true|none||none|

## POST 设置显示屏屏幕状态

POST /terminal/core/v1/screen/power/status

设置显示屏屏幕开关状态

> Body 请求参数

```json
{
  "state": "OPEN"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Content-Type|header|string| 否 ||none|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» state|body|string| 是 | 显示屏屏幕状态|”OPEN”:亮屏，”CLOSE”:息屏|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|返回码|none|
|» message|string|true|none|返回信息|none|

<a id="opIdgetEnvironmentBrightness"></a>

## GET 获取环境亮度

GET /terminal/core/v1/sensor/environment/brightness

获取终端当前的环境亮度值，单位为LUX。 注意：需要提前安装和配置号光探头，否则会读不到数据

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "value": 1200
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />1：回读失败|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» value|integer|true|none||环境亮度的值 单位LUX|

## GET 获取屏幕定时开关策略

GET /terminal/core/v1/screen/power-policy

获取开关屏定时策略

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "conditions": [
      {
        "action": "OPEN",
        "cron": [
          "0 0 0 ? * * *"
        ],
        "enable": false,
        "orderId": 0
      },
      {
        "action": "OPEN",
        "cron": [
          "9 21 12 ? * 2,3,4,6,7 *"
        ],
        "enable": false,
        "orderId": 0
      },
      {
        "action": "CLOSE",
        "cron": [
          "0 0 18 ? * 2,3,4 *"
        ],
        "enable": false,
        "orderId": 0
      },
      {
        "action": "CLOSE",
        "cron": [
          "0 0 15 ? * * *"
        ],
        "enable": false,
        "orderId": 0
      }
    ]
  },
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|none|
|» data|object|true|none|数据结构|none|
|»» conditions|[object]|false|none|策略集合|none|
|»»» action|string|true|none|任务行为|”OPEN”:亮屏，”CLOSE” :息屏|
|»»» cron|[string]|true|none|时间|cron表达式，代表具体任务执行时间点|
|»»» enable|boolean|true|none|任务开启状态|当前任务是否需要执行，true：开启执行 false:关闭执行|
|» message|string|true|none|公共参数|数据信息说明|

## POST 设置屏幕定时开关策略

POST /terminal/core/v1/screen/power-policy

设置开关屏定时策略

> Body 请求参数

```json
{
  "conditions": [
    {
      "action": "CLOSE",
      "cron": [
        "21 0 0 ? * * *"
      ],
      "enable": true
    }
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Content-Type|header|string| 否 ||none|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» conditions|body|[object]| 是 | 策略集合|none|
|»» cron|body|[string]| 是 | 时间|cron表达式，代表具体任务执行时间点|
|»» action|body|string| 是 | 任务行为|”OPEN”:亮屏，”CLOSE” :息屏|
|»» enable|body|boolean| 是 | 任务开启状态|当前任务是否需要执行，true：开启执行 false:关闭执行|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||0：成功|
|» message|string|true|none|公共参数|返回信息说明|

<a id="opIdgetVideoSourceList"></a>

## GET 获取视频源列表信息

GET /terminal/core/v1/video/source/list

获取当前设备支持的视频源列表，以及当前使用的源信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "currentSource": 1,
    "videoSourceList": [
      {
        "sourceNum": 1,
        "linkStatus": true,
        "name": "Android",
        "width": 3840,
        "height": 2160,
        "rate": 59.79,
        "sourceDepth": 0,
        "parentId": -1,
        "supportResolutions": [
          {
            "width": 1920,
            "height": 1080,
            "fps": [
              120,
              60,
              50,
              30,
              25,
              24
            ]
          }
        ],
        "colorSpace": 0,
        "hdmiInfo": {
          "type": "HDMI1.3",
          "load": 13000000,
          "load50FPS": 0,
          "pixelUpperLimit": 165,
          "minWidth": 800,
          "maxWidth": 3840,
          "minHeight": 600,
          "maxHeight": 2560,
          "algorithmType": "cvt_rb"
        },
        "supportCustomResolution": false,
        "sourceFPS": [
          10,
          50
        ],
        "isInternalSource": true
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0表示成功，非0表示失败|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» currentSource|number|true|none||TU40当前源：1：android，2.Hdmi1,3.Hdmi2，4：HDMI3；TU20当前源：1: Android源 2: HDMI2 3: HDMI1；TB当前源：1：Android源；2：HDMI源|
|»» videoSourceList|[[VideoSource](#schemavideosource)]|true|none||none|
|»»» sourceNum|integer|true|none||视频源对应编号：1: Android源 2: HDMI1 3: HDMI2，4：HDMI3，5：SDI；TU20视频源对应编号：1: Android源 2: HDMI2 3: HDMI1|
|»»» linkStatus|boolean|true|none||连接状态，true连接，false断开|
|»»» name|string|true|none||名字|
|»»» width|integer|true|none||视频源宽度|
|»»» height|integer|true|none||视频源高度|
|»»» rate|number|true|none||帧率|
|»»» sourceDepth|integer|true|none||位深 0x00:8bit,0x01:10bit,0x02:12bit,0x03:16bit|
|»»» parentId|integer|true|none||依赖的源id，默认为-1，id|
|»»» supportResolutions|[[Resolution](#schemaresolution)]|true|none||none|
|»»»» width|integer|true|none||宽|
|»»»» height|integer|true|none||高|
|»»»» fps|[integer]|true|none||帧率|
|»»» colorSpace|integer|true|none||色彩空间，取值范围0x00:RGB444；0x01:YUV422；0x02:YUV444；0x03:YUV420；0x04:BYPASS，-1：不支持|
|»»» hdmiInfo|[HDMIInfo](#schemahdmiinfo)|true|none||none|
|»»»» type|string|true|none||HDMI 版本 1.3/2.0|
|»»»» load|integer|true|none||负载|
|»»»» load50FPS|integer|true|none||50FPS的负载|
|»»»» pixelUpperLimit|integer|true|none||时钟像素上限单位MHZ|
|»»»» minWidth|integer|true|none||最小宽|
|»»»» maxWidth|integer|true|none||最大宽|
|»»»» minHeight|integer|true|none||最小高|
|»»»» maxHeight|integer|true|none||最大高|
|»»»» algorithmType|string|true|none||像素上限算法 cvt-rb|
|»»» supportCustomResolution|boolean|true|none||是否支持自定义分辨率|
|»»» sourceFPS|[number]|true|none||支持自定义的帧频|
|»»» isInternalSource|boolean|true|none||是否是内部源|

<a id="opIdsetVideoSource"></a>

## POST 切换视频源

POST /terminal/core/v1/video/source

切换不同的视频源

> Body 请求参数

```json
{
  "value": 1
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» value|body|integer| 是 ||源ID默认值: 1: Android源 2: HDMI1 3: HDMI2 4: HDMI3|

#### 详细说明

**» value**: 源ID默认值: 1: Android源 2: HDMI1 3: HDMI2 4: HDMI3
注意：
Tu15， tu20，SMP上  HDMI1是3 HDMI2是2 
TB Android源是0 ， HDMI源为1

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[BaseResponse](#schemabaseresponse)|

<a id="opIdsetHDMIResolution"></a>

## POST 设置外源分辨率

POST /terminal/core/v1/video/source/hdmi/resolution

设置外源分辨率（EDID控制）

> Body 请求参数

```json
{
  "width": 1920,
  "height": 1080,
  "fieldRate": 50,
  "sourceIndex": 2
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» width|body|integer| 是 ||显示屏宽度|
|» height|body|integer| 是 ||显示屏高度|
|» fieldRate|body|integer| 是 ||场频，即刷新频率|
|» sourceIndex|body|integer| 否 ||源ID默认值: 1: Android源 2: HDMI1 3: HDMI2 4: HDMI3|

#### 详细说明

**» sourceIndex**: 源ID默认值: 1: Android源 2: HDMI1 3: HDMI2 4: HDMI3
注意：
Tu15， tu20，SMP上  HDMI1是3 HDMI2是2 
TB Android源是0 ， HDMI源为1

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />非0：失败|
|» message|string|true|none||响应消息|

<a id="opIdgetHDMIResolution"></a>

## GET 获取外源分辨率

GET /terminal/core/v1/video/source/hdmi/resolution

获取外源分辨率（EDID控制）

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|value|query|integer| 否 ||源ID默认值: 1: Android源 2: HDMI1 3: HDMI2 4: HDMI3|
|Authorization|header|string| 是 ||认证参数|

#### 详细说明

**value**: 源ID默认值: 1: Android源 2: HDMI1 3: HDMI2 4: HDMI3
注意：
Tu15， tu20，SMP上  HDMI1是3 HDMI2是2 
TB Android源是0 ， HDMI源为1
   

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "width": 1920,
    "height": 1080,
    "fieldRate": 50
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ResolutionResponse](#schemaresolutionresponse)|

<a id="opIdgetSupportResolution"></a>

## GET 获取内源预设分辨率列表

GET /terminal/core/v1/video/source/inside/support/resolution/list

获取终端内源支持的分辨率列表

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "result": [
      {
        "value": "2048x256p-60"
      },
      {
        "value": "4096x512p-60"
      },
      {
        "value": "1920x1080p-60"
      },
      {
        "value": "720x480p-60"
      },
      {
        "value": "1280x720p-60"
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» result|[object]|true|none||none|
|»»» value|string|true|none||分辨率描述，规则为 宽x高-帧率。<br /> 比如：1280x720p-60|

<a id="opIdcalculateRecommendedResolution"></a>

## POST 设置内源自定义分辨率

POST /terminal/core/v1/video/source/calculate/recommend/resolution

会按照输入的分辨率计算并设置最接近的分辨率

> Body 请求参数

```json
{
  "rate": 60,
  "width": 1920,
  "height": 1080,
  "immediatelySetUp": true
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» rate|body|integer| 否 ||刷新率|
|» width|body|integer| 是 ||分辨率的宽|
|» height|body|integer| 是 ||分辨率的高|
|» immediatelySetUp|body|boolean| 是 ||是否立即生效。true：立即设置该分辨率；false：不需要设置，但可以获取到推荐分辨率|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "rate": 60,
    "width": 1920,
    "height": 1080
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />2：参数为空<br />3：输入分辨率参数非法<br />38：设备型号不支持此分辨率<br />66：超过分辨率限制|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» rate|integer|false|none||刷新率|
|»» width|integer|true|none||推荐分辨率的宽|
|»» height|integer|true|none||推荐分辨率的高|

<a id="opIdsetInsideResolution"></a>

## POST 设置内源预设分辨率

POST /terminal/core/v1/video/source/inside/current/resolution

设置终端内源分辨率，设置的分辨率必需是/v1/video/source/inside/support/resolution/list接口中包含的。否则需要使用自定义分辨率接口/v1/video/source/inside/custom/resolution

> Body 请求参数

```json
{
  "resolutionValue": "1280x720p-60"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» resolutionValue|body|string| 是 ||分辨率描述，规则为 宽x高-帧率。|

#### 详细说明

**» resolutionValue**: 分辨率描述，规则为 宽x高-帧率。
比如：1280x720p-60

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|

<a id="opIdgetInsideCurrentResolution"></a>

## GET 获取内源分辨率

GET /terminal/core/v1/video/source/inside/current/resolution

获取终端内源分辨率

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "value": "1280x720p-60"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» value|string|true|none||分辨率|

<a id="opIdgetRotation"></a>

## GET 获取屏幕旋转

GET /terminal/core/v1/rotation

获取屏幕旋转角度，用于了解当前屏幕的旋转状态

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "rotationValue": 1
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[RotationResponse](#schemarotationresponse)|

<a id="opIdsetRotation"></a>

## POST 设置屏幕旋转

POST /terminal/core/v1/rotation

设置屏幕旋转角度，旋转后节目也会达到旋转的效果

> Body 请求参数

```json
{
  "rotationValue": 1
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» rotationValue|body|integer| 是 ||旋转的角度值仅仅支持：0：0，1：90，2：180，3：270|

#### 枚举值

|属性|值|
|---|---|
|» rotationValue|0|
|» rotationValue|1|
|» rotationValue|2|
|» rotationValue|3|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />1：设置失败<br />3：入参异常|
|» message|string|true|none||响应消息|

<a id="opIdgetDisplayInfo"></a>

## GET 获取窗口大小

GET /terminal/core/v1/rotation/display/info

获取屏幕尺寸信息，包括窗口宽度、高度和旋转角度

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "width": 400,
    "height": 400,
    "rotation": 0
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» width|integer|true|none||窗口宽度|
|»» height|integer|true|none||窗口高度|
|»» rotation|integer|true|none||旋转的角度值仅仅支持：0，90，180，270|

#### 枚举值

|属性|值|
|---|---|
|rotation|0|
|rotation|90|
|rotation|180|
|rotation|270|

<a id="opIdgetModeV2"></a>

## GET 获取亮度模式

GET /terminal/core/v2/brightness/mode

获取终端LED显示屏亮度模式

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "mode": 1
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» mode|integer|true|none||亮度模式 有 手动(0) 和 定时（1）自动(2)|

#### 枚举值

|属性|值|
|---|---|
|mode|0|
|mode|1|
|mode|2|

<a id="opIdsetModeV2"></a>

## POST 设置亮度模式

POST /terminal/core/v2/brightness/mode

设置终端LED显示屏亮度模式

> Body 请求参数

```json
{
  "mode": 1
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» mode|body|integer| 是 ||亮度模式 有 手动(0) 和 定时（1）自动(2)|

#### 枚举值

|属性|值|
|---|---|
|» mode|0|
|» mode|1|
|» mode|2|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />1：设置失败<br />3：入参异常|
|» message|string|true|none||响应消息|

<a id="opIdsetColorTemperature"></a>

## POST 设置色温

POST /terminal/core/v1/screen/display/colortemperature

设置终端CSC的色温参数

> Body 请求参数

```json
{
  "value": 3800
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» value|body|integer| 是 ||设置色温 如4000,色温设置值的范围[2000-10000]|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />1：设置失败|
|» message|string|true|none||响应消息|

<a id="opIdgetColorTemperature"></a>

## GET 获取色温

GET /terminal/core/v1/screen/display/colortemperature

获取终端当前的色温值

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "value": 4000
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» value|integer|true|none||获取色温，如4000|

<a id="opIdgetScreenPowerMode"></a>

## GET 获取屏幕状态模式

GET /terminal/core/v1/screen/power/mode

获取当前LED的屏幕电源模式

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "type": "SCREENPOWER",
    "mode": "MANUALLY"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» type|string|true|none||固定值："SCREENPOWER"|
|»» mode|string|true|none||MANUALLY 表示手动设置， AUTO：表示自动|

#### 枚举值

|属性|值|
|---|---|
|mode|MANUALLY|
|mode|AUTO|

<a id="opIdsetScreenPowerMode"></a>

## POST 设置屏幕状态模式

POST /terminal/core/v1/screen/power/mode

设置当前LED的屏幕电源模式，支持手动模式和自动模式

> Body 请求参数

```json
{
  "type": "SCREENPOWER",
  "mode": "MANUALLY"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» type|body|string| 否 ||固定值："SCREENPOWER"|
|» mode|body|string| 是 ||MANUALLY 表示手动设置， AUTO：表示自动|

#### 枚举值

|属性|值|
|---|---|
|» mode|MANUALLY|
|» mode|AUTO|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />1：设置失败<br />3：入参异常|
|» message|string|true|none||响应消息|

<a id="opIdisSyncPlay"></a>

## GET 获取同步播放配置

GET /terminal/core/v1/play/sync

获取终端当前同步播放开关状态

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "enable": true
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0x00表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» enable|boolean|true|none||同步播放是否开启|

<a id="opIdsetSyncPlay"></a>

## POST 设置同步播放开关

POST /terminal/core/v1/play/sync

设置终端同步播放开关状态

> Body 请求参数

```json
{
  "enable": true
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|object| 否 ||none|
|» enable|body|boolean| 是 ||是否同步播放 true为同步播放， false不同步播放|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />1：设置失败<br />3：入参异常|
|» message|string|true|none||响应消息|

# 显示屏控制相关/接收卡相关

## GET 获取接收卡的连接信息

GET /terminal/core/v1/receivecard/link-info

该接口用于获取接收卡的数量及接收卡的连接信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {
    "receiveCardRegionInfo": [
      {
        "senderIndex": 0,
        "portIndex": 0,
        "connectIndex": 0,
        "X": 0,
        "Y": 0,
        "XInPort": 0,
        "YInPort": 0,
        "width": 400,
        "height": 400,
        "rowIndexInScreen": 0,
        "colIndexInScreen": 0
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|none|
|» message|string|true|none|详细描述|none|
|» data|object|true|none||none|
|»» receiveCardRegionInfo|[object]|true|none|所有接收卡的位置和大小信息|none|
|»»» senderIndex|integer|false|none|所属发送卡序号|若为-1，表示留空|
|»»» portIndex|integer|false|none|网口序号|所属输出口序号|
|»»» connectIndex|integer|false|none|接收卡序号|位于所在输出口的第几个接收卡|
|»»» X|integer|false|none|所在显卡的X位置|(在其所在显卡的X坐标)|
|»»» Y|integer|false|none|所在显卡的Y位置|(在其所在显卡的Y坐标)|
|»»» XInPort|integer|false|none|带载区域的X位置|（在其所在Port带载区域的X坐标)|
|»»» YInPort|integer|false|none|带载区域的Y位置|(在其所在Port带载区域的Y坐标)|
|»»» width|integer|false|none|宽度|带载像素宽度|
|»»» height|integer|false|none|高度|带载像素高度|
|»»» rowIndexInScreen|integer|false|none|行|位于屏体第几行|
|»»» colIndexInScreen|integer|false|none|列|位于屏体第几列|

## POST 获取接收卡的监控信息

POST /terminal/core/v1/receivecard/monitor-info

该接口主要是获取接收卡的监控信息，根据接收卡的索引位置获取接收的监控数据

更新说明
版本：4.7.6.0101.CTM6.1.1
更新内容：增加status 标记接收卡是否正常工作，优化参数为255 和 65535 查询异常问题

> Body 请求参数

```json
{
  "receiveCardList": [
    {
      "portIndex": 255,
      "connectedIndex": 65535
    }
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» receiveCardList|body|[object]| 是 ||none|
|»» portIndex|body|integer| 是 | 网口序号|所属输出口序号（protIndex = 255 connectedIndex = 65535 查询所有监控卡信息 ）|
|»» connectedIndex|body|integer| 是 | 接收卡序号|位于所在输出口的第几个接收卡|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {
    "items": [
      {
        "status": true,
        "position": "020003000500",
        "sn": "2YHA12706N1A10049941",
        "temperature": "37.0",
        "voltage": "4.9"
      },
      {
        "status": false,
        "position": "020003000501",
        "sn": "2YHA12706N1A10049941",
        "temperature": "37.0",
        "voltage": "4.9"
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|none|
|» message|string|true|none|详细描述|none|
|» data|object|true|none||none|
|»» items|[object]|true|none|监控信息|none|
|»»» status|integer|true|none|工作状态|1 正常工作，0 异常工作|
|»»» position|string|true|none|位置信息|代号 : 0200 发送卡 03XX 网口位置 05XX 接收卡级联位置|
|»»» sn|string|true|none|当前接收卡所属发送卡设备序列号|none|
|»»» temperature|string|true|none|温度|单位：℃|
|»»» voltage|string|true|none|电压|单位：V|

## POST 获取接收卡基本信息

POST /terminal/core/v1/receivecard/base-info

该接口用于获取发送卡设备所连接收卡的基本信息

更新说明
版本：4.7.6.0101.CTM6.1.1
更新内容：增加status 标记接收卡是否正常工作，优化参数为255 和 65535 查询异常问题

> Body 请求参数

```json
{
  "receiveCardList": [
    {
      "connectedIndex": 65535,
      "portIndex": 255
    }
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» receiveCardList|body|[object]| 是 | 所要获取的接收卡的位置信息|none|
|»» portIndex|body|integer| 是 | 网口序号|所属输出口序号，从0开始。255为全部执行（要求connectedIndex为65535时生效）|
|»» connectedIndex|body|integer| 是 | 接收卡序号|位于所在输出口的第几个接收卡，从0开始，65535为全部执行（要求portIndex为255时生效）|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {
    "items": [
      {
        "fpgaVersion": "FPGA：4.6.4.119",
        "mcuVersion": "MCU：4.6.4.119",
        "modelType": "A8s",
        "position": "020003000500",
        "sn": "2YHA12706N1A10049941"
      },
      {
        "fpgaVersion": "FPGA：4.6.4.119",
        "mcuVersion": "MCU：4.6.4.119",
        "modelType": "A8s",
        "position": "020003000501",
        "sn": "2YHA12706N1A10049941"
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|none|
|» message|string|true|none|详细描述|none|
|» data|object|true|none||none|
|»» items|[object]|true|none|接收卡基本信息|none|
|»»» fpgaVersion|string|true|none|FPGA版本|none|
|»»» mcuVersion|string|true|none|MCU版本|none|
|»»» modelType|string|true|none|接收卡型号|none|
|»»» position|string|true|none|位置信息|none|
|»»» sn|string|true|none|接收所属发送卡设备序列号|none|
|»»» status|integer|true|none|接收卡工作状态|1 正常工作 0  异常工作|

## POST 接收卡点屏（下发.rcfgx文件）

POST /terminal/core/v1/receivecard/config

该接口用于接收卡配置，实现点屏。
调用接口前请将所用的接收卡配置文件(.rcfgx文件)上传到/sdcard/nova/viplex_terminal/receive_card/recover/recover_local/路径下

> Body 请求参数

```json
{
  "resolveType": 1,
  "rcParamBackUpList": [
    {
      "filePath": "/sdcard/nova/viplex_terminal/receive_card/recover/recover_local/128_64_316.rcfgx",
      "portIndex": 0,
      "connectedIndex": 0,
      "md5": "219d676ecd8abd4e665e6a9fd36a1be7"
    }
  ],
  "solidityRequired": true
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» resolveType|body|integer| 是 ||1：不使用规则文件（默认）|
|» rcParamBackUpList|body|[object]| 是 ||接收卡参数文件列表|
|»» filePath|body|string| 是 | 接收卡参数文件路径|none|
|»» portIndex|body|integer| 是 | 网口序号|所属输出口序号，从0开始，如果全部执行，则为255|
|»» connectedIndex|body|integer| 是 | 接收卡序号|位于所在输出口的第几个接收卡，从0开始，如果全部执行，则为65535|
|»» md5|body|string| 是 | 接收卡参数文件md5值|none|
|» solidityRequired|body|boolean| 否 | 是否需要固化|默认是true|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|返回码|0x00：成功，<br />0x01：正在进行T卡升级、接收卡升级，<br />0x02：文件地址为空/下发参数中集合为空，<br />0x03：resolveType类型不支持，<br />0x11：当前正在执行点屏/恢复操作，<br />0x13：文件不存在，<br />0x18：文件校验不通过，<br />0x24：当前设备类型不支持此接口/存在不支持的接收卡取消当前操作|
|» message|string|true|none|返回信息|none|

## POST 接收卡配屏（下发.scr文件）

POST /terminal/core/v1/receivecard/screen/config

该接口用于接收卡配屏操作，实现连屏功能。
调用该接口前请将所用的接收卡连屏文件（.scr文件）上传到/sdcard/nova/viplex_terminal/receive_card/路径下

> Body 请求参数

```json
{
  "fileName": "/sdcard/nova/viplex_terminal/receive_card/123.scr"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» fileName|body|string| 是 | 连屏文件路径|none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|错误码|0x00：成功|
|» message|string|true|none|详细描述|none|

## PUT 接收卡升级

PUT /terminal/core/v1/receivecard/upgrade

该接口用于接收卡升级
调用前请将所用的接收卡升级包上传到/sdcard/nova/viplex_terminal/receive_card/路径下

更新说明
版本：4.7.6.0101.CTM6.1.1
更新内容：增加 syncGetUpdateResult 标记同步与异步触发

> Body 请求参数

```json
{
  "syncGetUpdateResult": false,
  "updateList": [
    {
      "filePath": "/sdcard/nova/viplex_terminal/receive_card/DATA_MRV316_V4.6.3.0.zip",
      "portIndex": 0,
      "connectedIndex": 0
    }
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» updateList|body|[object]| 是 | 升级列表|none|
|»» filePath|body|string| 是 | 升级文件路径|none|
|»» portIndex|body|integer| 是 | 网口序号|所属输出口序号，从0开始，如果全部执行，则为255|
|»» connectedIndex|body|integer| 是 | 接收卡序号|位于所在输出口的第几个接收卡，从0开始，如果全部执行，则为65535|
|» syncGetUpdateResult|body|boolean| 是 ||是否是异步升级，http接口必须采用异步升级，设置值为false，获取进度及状态使用获取接收卡升级进度接口|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|错误码|0x00：收到命令，<br />0x01：通用错误，<br />0x02：入参为空，<br />0x05：IO错误，<br />0x13：升级文件不存在，<br />0x19：文件格式错误，<br />0x24：当前设备类型不支持此接口/存在不支持的接收卡取消当前操作，<br />0x39：中断错误|
|» message|string|true|none|详细描述|none|

## GET 获取接收卡升级进度

GET /terminal/core/v1/receivecard/upgrade/status

此接口为获取接收卡升级进度。

更新说明
版本：4.7.6.0101.CTM6.1.1
更新内容：增加 status 标记升级状态，errorCode 错误码，errorMsg ，错误信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {
    "totalLists": 2,
    "listIndex": 0,
    "portIndex": 0,
    "connectedIndex": 255,
    "totalFiles": 4,
    "fileIndex": 2,
    "fileLabel": "FPGA",
    "fileProcess": 55
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|none|
|» message|string|true|none|详细描述|none|
|» data|object|true|none||none|
|»» totalLists|integer|true|none|升级List总数|none|
|»» listIndex|integer|true|none|当前升级位置|从0开始|
|»» portIndex|integer|true|none|网口序号|所属输出口序号，从0开始，全部则为255|
|»» connectedIndex|integer|true|none|接收卡序号|位于所在输出口的第几个接收卡，从0开始，全部则为65535|
|»» totalFiles|integer|true|none|当前升级文件总数|当前升级文件总数|
|»» fileIndex|integer|true|none|当前升级文件位置|从0开始|
|»» fileLabel|string|true|none|当前升级文件类型|升级文件类型一般有MCU、FPGA、FONT、Table四个<br />准备状态时为START<br />注：如有其他类型情况，则参照接收卡升级文件夹config.xml里的类型参数FileLabel|
|»» fileProcess|integer|true|none|当前升级文件升级百分比|none|
|»» status|integer|true|none|升级状态|1：初始化 ，2 进行中 ，3 升级成功，4升级失败|
|»» errorCode|integer|true|none|错误码|1：通用错误，2：入参为空，5：IO错误，19：升级文件不存在，25：文件格式错误，36：当前设备类型不支持此接口/存在不支持的接收卡取消当前操作，57：中断错误|
|»» errorMsg|string|true|none|错误详情|升级状态为4 （升级失败），失败的详细错误信息|

## POST 箱体点检开始

POST /terminal/core/v1/receivecard/detectpoint/start

该接口用于在lct中保存配置后，触发开始箱体点检业务，配套有点检结果查询接口

更新说明
版本：4.7.6.0101.CTM6.1.1
更新内容：支持此接口

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "detectPointFlag": "string",
    "errorDiscription": "string"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||返回结果 0 成功 1 失败|
|» data|object|true|none||none|
|»» detectPointFlag|string|false|none||此次点检结果查询标识|
|»» errorDiscription|string|false|none||失败详情|

## GET 获取箱体点检结果

GET /terminal/core/v1/receivecard/detectpoint/result

该接口用于在点检开始后，查询点检结果

更新说明
版本：4.7.6.0101.CTM6.1.1
更新内容：支持此接口

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|detectPointFlag|query|string| 否 ||点检执行的标识，来源于开始点检成功后返回的标记|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "detectPointResult": {
      "Id": "string",
      "IsSupportVirtualRed": true,
      "Result": true,
      "SpotInspectionBoxList": [
        {
          "BoxTotalPoint": 0,
          "Position": "string",
          "SpotInspectionUnitList": [
            {
              "AllErrorPointNumner": 0,
              "BluePointErrorNumber": 0,
              "GreenPointErrorNumber": 0,
              "RedPointErrorNumber": 0,
              "UnitTotalPoint": 0,
              "VirtualRedPointErrorNumber": 0
            }
          ]
        }
      ],
      "Timestamp": "string",
      "TotalPoint": 0,
      "UnitCount": 0
    },
    "errorDiscription": "string"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||返回点检结果，0 成功，1 失败 2 进行中|
|» data|object|true|none||none|
|»» detectPointResult|object|false|none||none|
|»»» Id|string|false|none||MAC+SN|
|»»» IsSupportVirtualRed|boolean|false|none||是否支持虚拟红线|
|»»» Result|boolean|false|none||点检结果 true：成功 false：失败|
|»»» SpotInspectionBoxList|[object]|false|none||有坏灯点的箱体列表|
|»»»» BoxTotalPoint|integer|false|none||箱体总灯点数|
|»»»» Position|string|false|none||箱体位置信息|
|»»»» SpotInspectionUnitList|[object]|false|none||结果集合|
|»»»»» AllErrorPointNumner|integer|false|none||灯板总的坏灯点数|
|»»»»» BluePointErrorNumber|integer|false|none||蓝灯的坏灯点数|
|»»»»» GreenPointErrorNumber|integer|false|none||绿灯的坏灯点数|
|»»»»» RedPointErrorNumber|integer|false|none||红灯的坏灯点数|
|»»»»» UnitTotalPoint|integer|false|none||灯板总的灯点数|
|»»»»» VirtualRedPointErrorNumber|integer|false|none||虚拟红灯的坏灯点数|
|»»» Timestamp|string|false|none||点检完成时间戳|
|»»» TotalPoint|integer|false|none||屏体总灯点数|
|»»» UnitCount|integer|false|none||屏体总灯板单元数|
|»» errorDiscription|string|false|none||错误信息详情|

<a id="opIdgetReceiverCardRelatedInfo"></a>

## GET 获取接收卡的温度或电压

GET /terminal/core/v1/monitor/receiverCard/related/info

获取接收卡的温度或电压信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|value|query|integer| 否 ||0-温度，1-电压；默认温度|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "type": 0,
    "temps": [
      {
        "bx": 0,
        "by": 0,
        "value": 20
      },
      {
        "bx": 128,
        "by": 0,
        "value": 25
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码，0表示成功|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» type|integer|true|none||0: 温度，1：电压|
|»» temps|[object]|false|none||none|
|»»» bx|integer|true|none||X坐标|
|»»» by|integer|true|none||y坐标|
|»»» value|number(float)|true|none||温度值|
|»» voltages|[object]|false|none||none|
|»»» bx|integer|true|none||X坐标|
|»»» by|integer|true|none||y坐标|
|»»» value|number(float)|true|none||电压值|

# 显示屏控制相关/发送卡相关

## GET 获取发送卡基本信息

GET /terminal/core/v1/sendercard/base-info

此接口可以获取到当前主控设备的基础信息。

> Body 请求参数

```json
{}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "",
  "data": {
    "status": true,
    "signalSource": "DVI",
    "networkPortsNum": "4",
    "version": "4.3.0.1001",
    "sn": "2YHA23504W4A10034783-00",
    "mac": "54B56C0F055E",
    "timeZone": "GMT+04:00 Asia/Dubai",
    "reportTime": "2024-05-20 23:05:07"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|none|
|» message|string|true|none|详细描述|none|
|» data|object|true|none||none|
|»» status|boolean|true|none|主控工作状态|true - 正常；false - 异常|
|»» signalSource|string|true|none|信号源|DVI<br />HDMI<br />HDMI1<br />HDMI2<br />HDMI3等...|
|»» networkPortsNum|string|true|none|网口数|none|
|»» version|string|true|none|软件版本|none|
|»» sn|string|true|none|设备序列号|none|
|»» mac|string|true|none|mac地址|none|
|»» timeZone|string|true|none|时区|none|
|»» reportTime|string|true|none|监控数据上报时间|none|

<a id="opIdgetSenderCardMonitorData"></a>

## GET 获取发送卡的监控信息

GET /terminal/core/v1/monitor/senderCard/info

获取终端的监控数据

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "sendCardMonitorInfo": [
      {
        "isDVIConnected": true,
        "DVIRate": 60,
        "redundancePortInfo": [
          {
            "isRedundant": false,
            "deviceMapList": [
              {
                "deviceIndex": 0,
                "deviceType": 1
              },
              {
                "deviceIndex": 0,
                "deviceType": 2
              },
              {
                "deviceIndex": 0,
                "deviceType": 3
              }
            ],
            "deviceWorkState": 1
          },
          {
            "isRedundant": true,
            "deviceMapList": [
              {
                "deviceIndex": 0,
                "deviceType": 1
              },
              {
                "deviceIndex": 0,
                "deviceType": 2
              },
              {
                "deviceIndex": 1,
                "deviceType": 3
              }
            ],
            "deviceWorkState": 0
          }
        ],
        "sourcesInAndOut": "DVI",
        "withScreen": true,
        "portStateBeanList": [
          {
            "isWorking": false,
            "portIndex": 0,
            "portProperty": 0
          },
          {
            "isWorking": false,
            "portIndex": 1,
            "portProperty": 0
          }
        ],
        "deviceMapList": [
          {
            "deviceIndex": 0,
            "deviceType": 1
          },
          {
            "deviceIndex": 0,
            "deviceType": 2
          }
        ],
        "deviceWorkState": 0
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />非0：失败|
|» message|string|true|none||响应消息|
|» data|object|true|none||none|
|»» sendCardMonitorInfo|[object]|true|none||none|
|»»» deviceWorkState|integer|true|none||工作状态，正常OK=0，异常Error=1，未知Unknown=2|
|»»» deviceMapList|[object]|true|none||none|
|»»»» deviceIndex|integer|true|none||设备所在位置编号，设备串联上的第几个|
|»»»» deviceType|integer|true|none||设备类型|
|»»» isDVIConnected|boolean|true|none||DVI源是否连接|
|»»» DVIRate|integer|true|none||DVI刷新率，仅在DVI连接时才有效|
|»»» sourcesInAndOut|string|true|none||内外源状态，DVI，HDMI|
|»»» withScreen|boolean|true|none||配屏状态，是否配屏|
|»»» redundancePortInfo|[object]|true|none||none|
|»»»» deviceWorkState|integer|true|none||工作状态，正常OK=0，异常Error=1，未知Unknown=2|
|»»»» deviceMapList|[object]|true|none||none|
|»»»»» deviceIndex|integer|true|none||设备所在位置编号，设备串联上的第几个|
|»»»»» deviceType|integer|true|none||设备类型;  1: 显示屏，2：发送卡，3：网口|
|»»»» isRedundant|boolean|true|none||是否是冗余网口|
|»»» portStateBeanList|[object]|true|none||none|
|»»»» portIndex|integer|true|none||网口序号|
|»»»» portProperty|integer|true|none||网口属性，0：主口，1：冗余口|
|»»»» isWorking|boolean|true|none||是否工作|

# 通用能力

## PUT 上传文件

PUT /terminal/tools/v2/file/upload

该接口会将文件上传到指定目录下

> Body 请求参数

```yaml
file://C:\Users\Nova005995\Desktop\A15离线背板图_1.png

```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|fileName|query|string| 否 ||文件名|
|targetDir|query|string| 否 ||文件存储路径|
|Authorization|header|string| 是 ||none|
|body|body|string(binary)| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "upload success",
  "data": {
    "path": "/sdcard/update/baidu.png"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||none|
|» message|string|true|none||none|
|» data|object|true|none||none|
|»» path|string|true|none||none|

## GET 下载文件

GET /terminal/tools/v1/file/download

用于下载指定路径的文件

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|filePath|query|string| 否 ||文件路径|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```
{}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

<a id="opIdgetSupportFonts"></a>

## GET 获取终端支持的字体

GET /terminal/core/v1/font/support

获取终端支持的字体，包括系统字体和自定义字体

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "supportFonts": [
      {
        "name": "simsun",
        "src": "system"
      },
      {
        "name": "simkai",
        "src": "custom"
      }
    ]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[SupportFontsResponse](#schemasupportfontsresponse)|

<a id="opIddelateFonts"></a>

## PUT 删除字体

PUT /terminal/core/v1/font/delete

删除终端自定义字体，对系统字体无效

> Body 请求参数

```json
{
  "fonts": [
    {
      "name": "Arail",
      "style": [
        "Normal",
        "Bold",
        "Italic",
        "BoldItalic"
      ],
      "file": [
        "arail.ttf",
        "arailb.ttf",
        "araili.ttf",
        "araibil.ttf"
      ]
    }
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证参数|
|body|body|[DeleteFontRequest](#schemadeletefontrequest)| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />2：json异常<br />19：字体文件不存在|
|» message|string|true|none||响应消息|

<a id="opIdupdateFonts"></a>

## PUT 更新字体

PUT /terminal/core/v1/font/update

下发或者更新自定义字体. 在调用该接口前请先把字体文件上传到设备的/sdcard/nova/viplex_terminal/font目录下, 否则回报“font file is not existed” 这个异常。

> Body 请求参数

```json
{
  "fonts": [
    {
      "name": "Arail",
      "style": [
        "Normal",
        "Bold",
        "Italic",
        "BoldItalic"
      ],
      "file": [
        "arail.ttf",
        "arailb.ttf",
        "araili.ttf",
        "araibil.ttf"
      ]
    }
  ]
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 否 ||认证参数|
|body|body|object| 否 ||none|
|» fonts|body|[[FontToUpdate](#schemafonttoupdate)]| 是 ||要添加的字体列表|
|»» name|body|string| 是 ||字体名称|
|»» style|body|[string]| 是 ||字体属性|
|»» file|body|[string]| 是 ||字体文件, 字体文件与字体属性一一对应|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "success"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||响应码<br />0：成功；<br />2：json异常<br />19：字体文件不存在|
|» message|string|true|none||响应消息|

# 串口控制

## GET 获取485串口状态

GET /terminal/emergency/v1/serial/switch-485

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Content-Type|header|string| 否 ||none|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "value": 1
  },
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» data|object|true|none|返回数据结构|none|
|»» value|integer|true|none|485串口状态|2.启用485串口，可自行实现读取485数据，解析指令执行业务；1.禁用485串口,默认为1|
|» code|integer|true|none|返回结果状态|0：成功；1：失败|
|» message|string|true|none|请求结果信息|none|

## POST 启用485串口功能

POST /terminal/emergency/v1/serial/switch-485

> Body 请求参数

```json
{
  "value": 1
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» value|body|string| 是 | 485串口状态|2.启用485串口，可自行实现读取485数据，解析指令执行业务；1.禁用485串口,默认为1|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|返回结果状态|0：成功；1：失败|
|» message|string|true|none|返回结果信息|none|

# 本板继电器

## GET 获取本板电源信息

GET /terminal/core/v1/relay/status

获取本板继电器信息：标签、状态。

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "status": 1,
    "type": "本板继电器"
  },
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|状态码<br />OK = 0; 成功<br />ERROR = 1; 失败|
|» message|string|true|none|信息|none|
|» data|object¦null|false|none|数据结构|继电器信息，若无本板继电器则为null|
|»» status|integer|true|none|状态|1:开，0：关|
|»» type|string|true|none|标签|none|

## POST 设置本板电源信息

POST /terminal/core/v1/relay/status

设置本板继电器信息：状态、标签。

> Body 请求参数

```json
{
  "status": 0,
  "type": "风扇继电器"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Content-Type|header|string| 否 ||none|
|Authorization|header|string| 是 ||none|
|body|body|object| 否 ||none|
|» status|body|integer| 是 | 状态|1:开，0：关|
|» type|body|string| 是 | 标签|none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none|状态码|状态码<br />OK = 0; 成功<br />ERROR = 1; 失败|
|» message|string|true|none|信息|none|
|» data|object¦null|false|none||none|

# 多功能卡相关

## POST 设置手动多功能卡电源控制任务

POST /terminal/core/v1/multiFunction/power/status

通过索引来设置多功能卡继电器状态

> Body 请求参数

```json
[
  {
    "portIndex": 0,
    "connectIndex": 0,
    "conditions": [
      {
        "powerIndex": 0,
        "status": 0
      },
      {
        "powerIndex": 1,
        "status": 0
      },
      {
        "powerIndex": 2,
        "status": 0
      },
      {
        "powerIndex": 3,
        "status": 0
      },
      {
        "powerIndex": 4,
        "status": 0
      },
      {
        "powerIndex": 5,
        "status": 0
      },
      {
        "powerIndex": 6,
        "status": 0
      },
      {
        "powerIndex": 7,
        "status": 0
      }
    ]
  }
]
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证信息|
|body|body|[MultiFunctionRelayManual](#schemamultifunctionrelaymanual)| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "string"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ResponseResult](#schemaresponseresult)|

## GET 获取多功能卡电源状态

GET /terminal/core/v1/multiFunction/power/status

获取多功能卡当前电源状态，与设置多功能卡电源状态接口对应

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证信息|

> 返回示例

> 200 Response

```json
{
  "current_status_info": [
    {
      "connectIndex": 0,
      "portIndex": 0,
      "updatePowerIndexStates": [
        {
          "action": 0,
          "powerIndex": 0,
          "state": 0,
          "status": 0,
          "type": "屏体电源"
        },
        {
          "action": 1,
          "powerIndex": 1,
          "state": 1,
          "status": 1,
          "type": "标签2"
        },
        {
          "action": 1,
          "powerIndex": 2,
          "state": 1,
          "status": 1,
          "type": "标签3"
        },
        {
          "action": 1,
          "powerIndex": 3,
          "state": 1,
          "status": 1,
          "type": "标签4"
        },
        {
          "action": 1,
          "powerIndex": 4,
          "state": 1,
          "status": 1,
          "type": "标签5"
        },
        {
          "action": 1,
          "powerIndex": 5,
          "state": 1,
          "status": 1,
          "type": "标签6"
        },
        {
          "action": 1,
          "powerIndex": 6,
          "state": 1,
          "status": 1,
          "type": "标签7"
        },
        {
          "action": 1,
          "powerIndex": 7,
          "state": 1,
          "status": 1,
          "type": "标签8"
        }
      ]
    }
  ],
  "source": {
    "type": 1,
    "platform": 1
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» current_status_info|[object]|false|none||none|
|»» portIndex|integer|true|none||网口索引|
|»» connectIndex|integer|true|none||设备（多功能卡）索引|
|»» updatePowerIndexStates|[object]|true|none||none|
|»»» powerIndex|integer|true|none||继电器索引|
|»»» type|string|true|none||标签|
|»»» status|integer|true|none||具体电源状态, 0:开，1：关|
|»»» state|integer|false|none||废弃同status|
|»»» action|integer|true|none||与status相同|
|» source|[Source](#schemasource)|false|none||none|
|»» type|integer|false|none||none|
|»» platform|integer|false|none||none|
|»» loginType|integer|false|none||none|

## POST 设置定时多功能卡电源控制任务

POST /terminal/core/v1/multiFunction/power/time/task

设置多功能卡的定时电源任务配置信息

> Body 请求参数

```json
[
  {
    "enable": true,
    "portIndex": 0,
    "connectIndex": 1,
    "conditions": [
      {
        "cron": [
          "0 15 10 ? * *",
          "0 0 12 * * ?"
        ],
        "action": 1,
        "type": "屏体电源",
        "startTime": "2018-06-06",
        "endTime": "2018-06-07",
        "enable": true,
        "powerIndex": 0,
        "flag": "abc"
      },
      {
        "cron": [
          "0 15 10 ? * *",
          "0 0 12 * * ?"
        ],
        "action": 0,
        "type": "风扇电源",
        "startTime": "2018-06-06",
        "endTime": "2018-06-07",
        "powerIndex": 0,
        "enable": true
      }
    ]
  }
]
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证信息|
|body|body|[MultiFunctionRelayResponsePolicy](#schemamultifunctionrelayresponsepolicy)| 否 ||none|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "message": "string"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ResponseResult](#schemaresponseresult)|

## GET 获取定时多功能卡电源控制任务

GET /terminal/core/v1/multiFunction/power/time/task

获取多功能卡的定时电源任务配置信息

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|Authorization|header|string| 是 ||认证信息|

> 返回示例

> 200 Response

```json
{
  "code": 0,
  "data": {
    "data": [
      {
        "conditions": [
          {
            "action": 1,
            "flag": "abc",
            "powerIndex": 0,
            "status": 1,
            "type": "屏体电源",
            "cron": [
              "0 15 10 ? * *",
              "0 0 12 * * ?"
            ],
            "enable": true,
            "endTime": "2018-06-07",
            "startTime": "2018-06-06",
            "orderId": -1
          },
          {
            "action": 0,
            "powerIndex": 0,
            "status": 0,
            "type": "风扇电源",
            "cron": [
              "0 15 10 ? * *",
              "0 0 12 * * ?"
            ],
            "enable": true,
            "endTime": "2018-06-07",
            "startTime": "2018-06-06",
            "orderId": -1
          }
        ],
        "connectIndex": 0,
        "enable": true,
        "portIndex": 0
      }
    ],
    "source": {
      "loginType": 0,
      "platform": 0,
      "type": 0
    },
    "type": "FUNCTIONPOWER",
    "orderId": -1
  },
  "message": ""
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|integer|true|none||错误码|
|» message|string|true|none||错误描述|
|» data|object|true|none||数据|
|»» data|[object]|true|none||定时任务数据描述|
|»»» portIndex|integer|false|none||网口索引|
|»»» connectIndex|integer|false|none||网口下连接的index|
|»»» enable|boolean|true|none||使能状态|
|»»» conditions|[[PowerCondition](#schemapowercondition)]|true|none||none|
|»»»» type|string|true|none||标签|
|»»»» powerIndex|integer|true|none||继电器索引|
|»»»» status|integer|true|none||具体电源状态, 1:开，0：关|
|»»»» enable|boolean|true|none||使能状态|
|»»»» flag|string|false|none||同一定时策略的标记|
|»»»» cron|[string]|true|none||cron表达式|
|»»»» startTime|string(date)|true|none||开始时间（yyyy-MM-dd）|
|»»»» endTime|string(date)|true|none||结束时间（yyyy-MM-dd）|
|»» source|object|false|none||none|
|»»» type|integer|false|none||none|
|»»» platform|integer|false|none||none|
|»»» loginType|integer|false|none||none|
|»» type|string|false|none||none|
|»» orderId|integer|false|none||none|

#### 枚举值

|属性|值|
|---|---|
|status|0|
|status|1|

# 数据模型

<h2 id="tocS_VpnConnectionInfo">VpnConnectionInfo</h2>

<a id="schemavpnconnectioninfo"></a>
<a id="schema_VpnConnectionInfo"></a>
<a id="tocSvpnconnectioninfo"></a>
<a id="tocsvpnconnectioninfo"></a>

```json
{
  "guid": "string",
  "timestamp": "2016-12-14 T12:23:05 Z+8:00",
  "taskAction": "VPN_CONNECT",
  "source": {
    "type": 0,
    "platform": 0,
    "loginType": 0
  },
  "vpnInfo": {
    "name": "string",
    "address": "string",
    "protocolType": 1,
    "username": "string",
    "password": "string",
    "sharedSecretKey": "string",
    "sessionTimeout": 0,
    "isReconnect": true,
    "redialNumber": 0,
    "redialInterval": 0
  },
  "connectInfo": {
    "connectStatus": 2,
    "failReasonCode": 0
  },
  "networkInfo": {
    "ipAddress": "string"
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|guid|string|false|none||命令的唯一标识|
|timestamp|string|false|none||时间戳，格式为"2016-12-12 T12:32:45 Z+8:00"|
|taskAction|string|false|none||操作类型|
|source|[Source](#schemasource)|false|none||none|
|vpnInfo|[VpnInfo](#schemavpninfo)|false|none||none|
|connectInfo|[ConnectInfo](#schemaconnectinfo)|false|none||none|
|networkInfo|[NetworkInfo](#schemanetworkinfo)|false|none||none|

#### 枚举值

|属性|值|
|---|---|
|taskAction|VPN_CONNECT|
|taskAction|VPN_CLOSE|

<h2 id="tocS_AppInfo">AppInfo</h2>

<a id="schemaappinfo"></a>
<a id="schema_AppInfo"></a>
<a id="tocSappinfo"></a>
<a id="tocsappinfo"></a>

```json
{
  "packageName": "nova.priv.terminal.syssetting",
  "versionName": "1.0.2.0501",
  "versionCode": 102,
  "label": "systemSetting",
  "appType": 0
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|packageName|string|true|none||包名|
|versionName|string|true|none||版本名称|
|versionCode|integer|true|none||版本号|
|label|string|true|none||APP名称|
|appType|integer|true|none||app类型 0:为系统应用 1:为默认应用； 2 为普通应用|

<h2 id="tocS_RunningAppsResponse">RunningAppsResponse</h2>

<a id="schemarunningappsresponse"></a>
<a id="schema_RunningAppsResponse"></a>
<a id="tocSrunningappsresponse"></a>
<a id="tocsrunningappsresponse"></a>

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "appInfos": [
      {
        "packageName": "nova.priv.terminal.syssetting",
        "versionName": "1.0.2.0501",
        "versionCode": 102,
        "label": "systemSetting",
        "appType": 0
      }
    ]
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0x00表示成功|
|message|string|true|none||响应消息|
|data|object|true|none||none|
|» appInfos|[[AppInfo](#schemaappinfo)]|true|none||正在运行的APP列表|

<h2 id="tocS_StopAppRequest">StopAppRequest</h2>

<a id="schemastopapprequest"></a>
<a id="schema_StopAppRequest"></a>
<a id="tocSstopapprequest"></a>
<a id="tocsstopapprequest"></a>

```json
{
  "packageName": "nova.priv.terminal.screenService"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|packageName|string|true|none||包名|

<h2 id="tocS_UninstallAppRequest">UninstallAppRequest</h2>

<a id="schemauninstallapprequest"></a>
<a id="schema_UninstallAppRequest"></a>
<a id="tocSuninstallapprequest"></a>
<a id="tocsuninstallapprequest"></a>

```json
{
  "packageName": "nova.priv.terminal.screenService"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|packageName|string|true|none||包名|

<h2 id="tocS_AllAppsResponse">AllAppsResponse</h2>

<a id="schemaallappsresponse"></a>
<a id="schema_AllAppsResponse"></a>
<a id="tocSallappsresponse"></a>
<a id="tocsallappsresponse"></a>

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "appInfos": [
      {
        "packageName": "nova.priv.terminal.syssetting",
        "versionName": "1.0.2.0501",
        "versionCode": 102,
        "label": "systemSetting",
        "appType": 0
      }
    ]
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0x00表示成功|
|message|string|true|none||响应消息|
|data|object|true|none||none|
|» appInfos|[[AppInfo](#schemaappinfo)]|true|none||所有已安装的APP列表|

<h2 id="tocS_PlayLogResponse">PlayLogResponse</h2>

<a id="schemaplaylogresponse"></a>
<a id="schema_PlayLogResponse"></a>
<a id="tocSplaylogresponse"></a>
<a id="tocsplaylogresponse"></a>

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "url": "/sdcard/nova/viplex_terminal/play_log",
    "logList": [
      "2022-02-16.json",
      "2022-02-15.json",
      "2022-02-17.json"
    ]
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0x00表示成功|
|message|string|true|none||响应消息|
|data|object|true|none||none|
|» url|string|true|none||播放日志目录路径|
|» logList|[string]|true|none||播放日志文件名集合|

<h2 id="tocS_SupportFontsResponse">SupportFontsResponse</h2>

<a id="schemasupportfontsresponse"></a>
<a id="schema_SupportFontsResponse"></a>
<a id="tocSsupportfontsresponse"></a>
<a id="tocssupportfontsresponse"></a>

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "supportFonts": [
      {
        "name": "simsun",
        "src": "system"
      }
    ]
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0x00表示成功|
|message|string|true|none||响应消息|
|data|object|true|none||none|
|» supportFonts|[[FontInfo](#schemafontinfo)]|true|none||终端支持的字体|

<h2 id="tocS_DeleteFontRequest">DeleteFontRequest</h2>

<a id="schemadeletefontrequest"></a>
<a id="schema_DeleteFontRequest"></a>
<a id="tocSdeletefontrequest"></a>
<a id="tocsdeletefontrequest"></a>

```json
{
  "fonts": [
    {
      "name": "Arail",
      "style": [
        "Normal",
        "Bold",
        "Italic",
        "BoldItalic"
      ],
      "file": [
        "arail.ttf",
        "arailb.ttf",
        "araili.ttf",
        "araibil.ttf"
      ]
    }
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|fonts|[[FontToDelete](#schemafonttodelete)]|true|none||要删除的字体列表|

<h2 id="tocS_UpdateFontRequest">UpdateFontRequest</h2>

<a id="schemaupdatefontrequest"></a>
<a id="schema_UpdateFontRequest"></a>
<a id="tocSupdatefontrequest"></a>
<a id="tocsupdatefontrequest"></a>

```json
{
  "fonts": [
    {
      "name": "Arail",
      "style": [
        "Normal",
        "Bold",
        "Italic",
        "BoldItalic"
      ],
      "file": [
        "arail.ttf",
        "arailb.ttf",
        "araili.ttf",
        "araibil.ttf"
      ]
    }
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|fonts|[[FontToUpdate](#schemafonttoupdate)]|true|none||要添加的字体列表|

<h2 id="tocS_SensorConfigResponse">SensorConfigResponse</h2>

<a id="schemasensorconfigresponse"></a>
<a id="schema_SensorConfigResponse"></a>
<a id="tocSsensorconfigresponse"></a>
<a id="tocssensorconfigresponse"></a>

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "isUpgradeSensorProgram": false,
    "sensorInfos": [
      {
        "baudRate": 9600,
        "connected": false,
        "functionId": 6,
        "previewUnit": 60,
        "previewValue": "--",
        "sensorId": 21,
        "vendor": 2,
        "vendorAliasName": "Nenghui"
      }
    ],
    "source": {
      "platform": 2,
      "type": 1
    }
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0x00表示成功|
|message|string|true|none||响应消息|
|data|object|true|none||none|
|» isUpgradeSensorProgram|boolean|true|none||true,上位机支持传感器预览数据回读，false不支持（默认是false，先不用考虑这个字段）|
|» sensorInfos|[[SensorInfo](#schemasensorinfo)]|true|none||传感器信息|
|» source|[SourceInfo](#schemasourceinfo)|false|none||none|

<h2 id="tocS_SetSensorConfigRequest">SetSensorConfigRequest</h2>

<a id="schemasetsensorconfigrequest"></a>
<a id="schema_SetSensorConfigRequest"></a>
<a id="tocSsetsensorconfigrequest"></a>
<a id="tocssetsensorconfigrequest"></a>

```json
{
  "isUpgradeSensorProgram": false,
  "sensorInfos": [
    {
      "baudRate": 9600,
      "connected": false,
      "functionId": 6,
      "previewUnit": 60,
      "previewValue": "--",
      "sensorId": 21,
      "vendor": 2,
      "vendorAliasName": "Nenghui"
    }
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|isUpgradeSensorProgram|boolean|true|none||true,上位机支持传感器预览数据回读，false不支持|
|sensorInfos|[[SensorInfo](#schemasensorinfo)]|true|none||传感器信息|

<h2 id="tocS_VideoSourceListResponse">VideoSourceListResponse</h2>

<a id="schemavideosourcelistresponse"></a>
<a id="schema_VideoSourceListResponse"></a>
<a id="tocSvideosourcelistresponse"></a>
<a id="tocsvideosourcelistresponse"></a>

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "currentSource": 1,
    "videoSourceList": [
      {
        "sourceNum": 1,
        "linkStatus": true,
        "name": "Android",
        "width": 3840,
        "height": 2160,
        "rate": 59.79,
        "sourceDepth": 0,
        "parentId": -1,
        "supportResolutions": [
          {
            "width": null,
            "height": null,
            "fps": null
          }
        ],
        "colorSpace": 0,
        "hdmiInfo": {
          "type": "HDMI1.3",
          "load": 13000000,
          "load50FPS": 0,
          "pixelUpperLimit": 165,
          "minWidth": 800,
          "maxWidth": 3840,
          "minHeight": 600,
          "maxHeight": 2560,
          "algorithmType": "cvt_rb"
        },
        "supportCustomResolution": false,
        "sourceFPS": [
          10,
          50
        ],
        "isInternalSource": true
      }
    ]
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0x00表示成功|
|message|string|true|none||响应消息|
|data|object|true|none||none|
|» currentSource|number|true|none||TU40当前源：1：android，2.Hdmi1,3.Hdmi2，4：HDMI3；TU20当前源：1: Android源 2: HDMI2 3: HDMI1；TB当前源：1：Android源；2：HDMI源|
|» videoSourceList|[[VideoSource](#schemavideosource)]|true|none||none|

<h2 id="tocS_SetVideoSourceRequest">SetVideoSourceRequest</h2>

<a id="schemasetvideosourcerequest"></a>
<a id="schema_SetVideoSourceRequest"></a>
<a id="tocSsetvideosourcerequest"></a>
<a id="tocssetvideosourcerequest"></a>

```json
{
  "value": 1
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|value|integer|true|none||当前源: 1: Android源 2: HDMI1 3: HDMI2 4: HDMI3|

<h2 id="tocS_GetHDMIResolutionRequest">GetHDMIResolutionRequest</h2>

<a id="schemagethdmiresolutionrequest"></a>
<a id="schema_GetHDMIResolutionRequest"></a>
<a id="tocSgethdmiresolutionrequest"></a>
<a id="tocsgethdmiresolutionrequest"></a>

```json
{
  "value": 2
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|value|integer|false|none||HDMI通道号: 1: Android源 2: HDMI1 3: HDMI2|

<h2 id="tocS_SetHDMIResolutionRequest">SetHDMIResolutionRequest</h2>

<a id="schemasethdmiresolutionrequest"></a>
<a id="schema_SetHDMIResolutionRequest"></a>
<a id="tocSsethdmiresolutionrequest"></a>
<a id="tocssethdmiresolutionrequest"></a>

```json
{
  "width": 1920,
  "height": 1080,
  "fieldRate": 50,
  "sourceIndex": 2
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|width|integer|true|none||显示屏宽度|
|height|integer|true|none||显示屏高度|
|fieldRate|integer|true|none||场频，即刷新频率|
|sourceIndex|integer|false|none||HDMI通道号: 1: Android源 2: HDMI1 3: HDMI2|

<h2 id="tocS_ScreenUserInfoResponse">ScreenUserInfoResponse</h2>

<a id="schemascreenuserinforesponse"></a>
<a id="schema_ScreenUserInfoResponse"></a>
<a id="tocSscreenuserinforesponse"></a>
<a id="tocsscreenuserinforesponse"></a>

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "aliasName": "easy-pluto",
    "registerAddress": {
      "country": "中国",
      "province": "山西省",
      "city": "西安市",
      "county": "雁塔区",
      "address": "科技二路，西安软件园"
    }
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0表示成功|
|message|string|true|none||响应消息|
|data|[ScreenUserInfo](#schemascreenuserinfo)|true|none||none|

<h2 id="tocS_ApiResponse">ApiResponse</h2>

<a id="schemaapiresponse"></a>
<a id="schema_ApiResponse"></a>
<a id="tocSapiresponse"></a>
<a id="tocsapiresponse"></a>

```json
{
  "code": 0,
  "message": "success"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0x00表示成功|
|message|string|true|none||响应消息|

<h2 id="tocS_SoftwareVersionResponse">SoftwareVersionResponse</h2>

<a id="schemasoftwareversionresponse"></a>
<a id="schema_SoftwareVersionResponse"></a>
<a id="tocSsoftwareversionresponse"></a>
<a id="tocssoftwareversionresponse"></a>

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "result": [
      {
        "packageName": "nova.priv.terminal.screen",
        "versionCode": 30700,
        "versionName": "3.7.3.S101"
      }
    ]
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0x00表示成功|
|message|string|true|none||响应消息|
|data|[SoftwareBean](#schemasoftwarebean)|true|none||none|

<h2 id="tocS_ProductDeviceResponse">ProductDeviceResponse</h2>

<a id="schemaproductdeviceresponse"></a>
<a id="schema_ProductDeviceResponse"></a>
<a id="tocSproductdeviceresponse"></a>
<a id="tocsproductdeviceresponse"></a>

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "productInfo": {
      "productName": "T3",
      "modelId": 10043
    },
    "configInfo": {
      "videoSwitch": false,
      "displayDevice": "LED",
      "portConfig": [
        {
          "portNO": 1,
          "isMainPort": true,
          "belongMainPort": 0
        }
      ]
    }
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0表示成功|
|message|string|true|none||响应消息|
|data|[ProductDeviceInfo](#schemaproductdeviceinfo)|true|none||none|

<h2 id="tocS_SupportFunctionResponse">SupportFunctionResponse</h2>

<a id="schemasupportfunctionresponse"></a>
<a id="schema_SupportFunctionResponse"></a>
<a id="tocSsupportfunctionresponse"></a>
<a id="tocssupportfunctionresponse"></a>

```json
{
  "code": 0,
  "message": "success",
  "data": "{\"version\":\"5.0.0.123.123\",\"config_info\":{\"REBOOT\":true,\"LOADER\":true,\"SCREENPOWER\":true}}"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0表示成功|
|message|string|true|none||响应消息|
|data|string|true|none||JSON字符串格式的功能配置信息|

<h2 id="tocS_NtpConfigResponse">NtpConfigResponse</h2>

<a id="schemantpconfigresponse"></a>
<a id="schema_NtpConfigResponse"></a>
<a id="tocSntpconfigresponse"></a>
<a id="tocsntpconfigresponse"></a>

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "enable": false,
    "server": "ntp1.aliyun.com",
    "ntpLocal": false,
    "ntpDeviceSN": 0
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0x00表示成功|
|message|string|true|none||响应消息|
|data|[NtpConfigBean](#schemantpconfigbean)|true|none||none|

<h2 id="tocS_RotationResponse">RotationResponse</h2>

<a id="schemarotationresponse"></a>
<a id="schema_RotationResponse"></a>
<a id="tocSrotationresponse"></a>
<a id="tocsrotationresponse"></a>

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "rotationValue": 1
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0x00表示成功|
|message|string|true|none||响应消息|
|data|[RotationBean](#schemarotationbean)|true|none||none|

<h2 id="tocS_DisplayMode">DisplayMode</h2>

<a id="schemadisplaymode"></a>
<a id="schema_DisplayMode"></a>
<a id="tocSdisplaymode"></a>
<a id="tocsdisplaymode"></a>

```json
{
  "DISPLAY_INTERFACE_TV": 1,
  "DISPLAY_INTERFACE_YPbPr": 2,
  "DISPLAY_INTERFACE_VGA": 3,
  "DISPLAY_INTERFACE_HDMI": 4,
  "DISPLAY_INTERFACE_LCD": 5
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|DISPLAY_INTERFACE_TV|integer|false|none||TV(内源)|
|DISPLAY_INTERFACE_YPbPr|integer|false|none||YPbPr|
|DISPLAY_INTERFACE_VGA|integer|false|none||VGA|
|DISPLAY_INTERFACE_HDMI|integer|false|none||HDMI|
|DISPLAY_INTERFACE_LCD|integer|false|none||LCD|

<h2 id="tocS_WifiState">WifiState</h2>

<a id="schemawifistate"></a>
<a id="schema_WifiState"></a>
<a id="tocSwifistate"></a>
<a id="tocswifistate"></a>

```json
{
  "ST_IDLE": 0,
  "ST_CONFIGURED": 1,
  "ST_CONNECTING": 2,
  "ST_AUTHORING": 3,
  "ST_OBTAINING_IPADDR": 4,
  "ST_CONNECTED": 5,
  "ST_PASSWORD_ERROR": 6,
  "ST_OTHER_FAILED": 7,
  "ST_DISCONNECTED": 8,
  "ST_DISCONNECTING": 9
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|ST_IDLE|integer|false|none||闲置状态，即尚未连接过|
|ST_CONFIGURED|integer|false|none||已经配置过，即已经保存了密码|
|ST_CONNECTING|integer|false|none||正在连接|
|ST_AUTHORING|integer|false|none||正在授权（3.7.0后已废弃该状态）|
|ST_OBTAINING_IPADDR|integer|false|none||正在获取IP地址（3.7.0后已废弃该状态）|
|ST_CONNECTED|integer|false|none||已连接|
|ST_PASSWORD_ERROR|integer|false|none||密码错误|
|ST_OTHER_FAILED|integer|false|none||其他错误（3.7.0后已废弃该状态）|
|ST_DISCONNECTED|integer|false|none||已断开连接|
|ST_DISCONNECTING|integer|false|none||正在断开连接（3.7.0后已废弃该状态）|

<h2 id="tocS_MultiFunctionRelayManual">MultiFunctionRelayManual</h2>

<a id="schemamultifunctionrelaymanual"></a>
<a id="schema_MultiFunctionRelayManual"></a>
<a id="tocSmultifunctionrelaymanual"></a>
<a id="tocsmultifunctionrelaymanual"></a>

```json
{
  "portIndex": 0,
  "connectIndex": 0,
  "conditions": [
    {
      "powerIndex": 0,
      "type": "string",
      "status": 0,
      "state": 0,
      "action": 0
    }
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|portIndex|integer|true|none||网口索引|
|connectIndex|integer|true|none||多功能卡索引|
|conditions|[[RelayInfoBean](#schemarelayinfobean)]|true|none||none|

<h2 id="tocS_GetFunctionRelayStatusResponse">GetFunctionRelayStatusResponse</h2>

<a id="schemagetfunctionrelaystatusresponse"></a>
<a id="schema_GetFunctionRelayStatusResponse"></a>
<a id="tocSgetfunctionrelaystatusresponse"></a>
<a id="tocsgetfunctionrelaystatusresponse"></a>

```json
{
  "current_status_info": [
    {
      "portIndex": 0,
      "connectIndex": 0,
      "updatePowerIndexStates": [
        {
          "powerIndex": 0,
          "type": "string",
          "status": 0,
          "state": 0,
          "action": 0
        }
      ]
    }
  ],
  "source": {
    "type": 0,
    "platform": 0,
    "loginType": 0
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|current_status_info|[[PowerState](#schemapowerstate)]|false|none||none|
|source|[Source](#schemasource)|false|none||none|

<h2 id="tocS_MultiFunctionRelayResponsePolicy">MultiFunctionRelayResponsePolicy</h2>

<a id="schemamultifunctionrelayresponsepolicy"></a>
<a id="schema_MultiFunctionRelayResponsePolicy"></a>
<a id="tocSmultifunctionrelayresponsepolicy"></a>
<a id="tocsmultifunctionrelayresponsepolicy"></a>

```json
{
  "portIndex": 0,
  "connectIndex": 0,
  "enable": true,
  "conditions": [
    {
      "type": "string",
      "powerIndex": 0,
      "status": 0,
      "enable": true,
      "flag": "string",
      "cron": [
        "string"
      ],
      "startTime": "2019-08-24",
      "endTime": "2019-08-24"
    }
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|portIndex|integer|false|none||网口索引|
|connectIndex|integer|false|none||网口下连接的index|
|enable|boolean|true|none||使能状态|
|conditions|[[PowerCondition](#schemapowercondition)]|true|none||none|

<h2 id="tocS_GetPowerPolicyResponse">GetPowerPolicyResponse</h2>

<a id="schemagetpowerpolicyresponse"></a>
<a id="schema_GetPowerPolicyResponse"></a>
<a id="tocSgetpowerpolicyresponse"></a>
<a id="tocsgetpowerpolicyresponse"></a>

```json
{
  "code": 0,
  "message": "",
  "data": {
    "data": [
      {
        "portIndex": 0,
        "connectIndex": 0,
        "enable": true,
        "conditions": [
          {
            "type": null,
            "powerIndex": null,
            "status": null,
            "enable": null,
            "flag": null,
            "cron": null,
            "startTime": null,
            "endTime": null
          }
        ]
      }
    ],
    "source": {
      "type": 0,
      "platform": 0,
      "loginType": 0
    },
    "type": "FUNCTIONPOWER",
    "orderId": -1
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||错误码|
|message|string|true|none||错误描述|
|data|[FunctionRelayControl](#schemafunctionrelaycontrol)|true|none||none|

<h2 id="tocS_GetNativeRelayPolicyResponse">GetNativeRelayPolicyResponse</h2>

<a id="schemagetnativerelaypolicyresponse"></a>
<a id="schema_GetNativeRelayPolicyResponse"></a>
<a id="tocSgetnativerelaypolicyresponse"></a>
<a id="tocsgetnativerelaypolicyresponse"></a>

```json
{
  "code": 0,
  "message": "成功",
  "data": {
    "enable": true,
    "relayPolicyTask": [
      {
        "type": "string",
        "powerIndex": 0,
        "status": 0,
        "enable": true,
        "flag": "string",
        "cron": [
          "string"
        ],
        "startTime": "2019-08-24",
        "endTime": "2019-08-24"
      }
    ]
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|false|none||错误码|
|message|string|false|none||错误描述|
|data|[LocalRelayPolicy](#schemalocalrelaypolicy)|false|none||none|

<h2 id="tocS_GetCareConfigResponse">GetCareConfigResponse</h2>

<a id="schemagetcareconfigresponse"></a>
<a id="schema_GetCareConfigResponse"></a>
<a id="tocSgetcareconfigresponse"></a>
<a id="tocsgetcareconfigresponse"></a>

```json
{
  "code": 0,
  "message": "成功",
  "data": {
    "state": true,
    "serverNodes": [
      {
        "label": "string",
        "node": "string"
      }
    ],
    "url": "string",
    "username": "string",
    "isOnline": true
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|false|none||错误码|
|message|string|false|none||错误描述|
|data|[CareConfig](#schemacareconfig)|false|none||none|

<h2 id="tocS_Source">Source</h2>

<a id="schemasource"></a>
<a id="schema_Source"></a>
<a id="tocSsource"></a>
<a id="tocssource"></a>

```json
{
  "type": 0,
  "platform": 0,
  "loginType": 0
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|type|integer|false|none||none|
|platform|integer|false|none||none|
|loginType|integer|false|none||none|

<h2 id="tocS_AppPackageInfo">AppPackageInfo</h2>

<a id="schemaapppackageinfo"></a>
<a id="schema_AppPackageInfo"></a>
<a id="tocSapppackageinfo"></a>
<a id="tocsapppackageinfo"></a>

```json
{
  "packageName": "string",
  "versionName": "string",
  "versionCode": 0,
  "label": "string",
  "appType": 0
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|packageName|string|true|none||包名|
|versionName|string|true|none||版本名称|
|versionCode|integer|true|none||版本代码|
|label|string|true|none||APP名称|
|appType|integer|true|none||app类型 0:为系统应用 1:为默认应用； 2 为普通应用|

#### 枚举值

|属性|值|
|---|---|
|appType|0|
|appType|1|
|appType|2|

<h2 id="tocS_BaseResponse">BaseResponse</h2>

<a id="schemabaseresponse"></a>
<a id="schema_BaseResponse"></a>
<a id="tocSbaseresponse"></a>
<a id="tocsbaseresponse"></a>

```json
{
  "code": 0,
  "message": "success"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0x00表示成功|
|message|string|true|none||响应消息|

<h2 id="tocS_FontInfo">FontInfo</h2>

<a id="schemafontinfo"></a>
<a id="schema_FontInfo"></a>
<a id="tocSfontinfo"></a>
<a id="tocsfontinfo"></a>

```json
{
  "name": "simsun",
  "src": "system"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|name|string|true|none||字体名称|
|src|string|true|none||字体来源，目前包括system、custom,以后也可支持来自某用户|

<h2 id="tocS_FontToDelete">FontToDelete</h2>

<a id="schemafonttodelete"></a>
<a id="schema_FontToDelete"></a>
<a id="tocSfonttodelete"></a>
<a id="tocsfonttodelete"></a>

```json
{
  "name": "Arail",
  "style": [
    "Normal",
    "Bold",
    "Italic",
    "BoldItalic"
  ],
  "file": [
    "arail.ttf",
    "arailb.ttf",
    "araili.ttf",
    "araibil.ttf"
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|name|string|true|none||字体名称|
|style|[string]|false|none||字体属性|
|file|[string]|false|none||字体文件, 字体文件与字体属性一一对应|

<h2 id="tocS_FontToUpdate">FontToUpdate</h2>

<a id="schemafonttoupdate"></a>
<a id="schema_FontToUpdate"></a>
<a id="tocSfonttoupdate"></a>
<a id="tocsfonttoupdate"></a>

```json
{
  "name": "Arail",
  "style": [
    "Normal",
    "Bold",
    "Italic",
    "BoldItalic"
  ],
  "file": [
    "arail.ttf",
    "arailb.ttf",
    "araili.ttf",
    "araibil.ttf"
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|name|string|true|none||字体名称|
|style|[string]|true|none||字体属性|
|file|[string]|true|none||字体文件, 字体文件与字体属性一一对应|

<h2 id="tocS_SensorInfo">SensorInfo</h2>

<a id="schemasensorinfo"></a>
<a id="schema_SensorInfo"></a>
<a id="tocSsensorinfo"></a>
<a id="tocssensorinfo"></a>

```json
{
  "baudRate": 9600,
  "connected": false,
  "functionId": 6,
  "previewUnit": 60,
  "previewValue": "--",
  "sensorId": 21,
  "vendor": 2,
  "vendorAliasName": "Nenghui"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|baudRate|integer|true|none||波特率|
|connected|boolean|true|none||传感器是否连接|
|functionId|integer|true|none||功能ID，详情见functionID|
|previewUnit|integer|false|none||检测时传入的数值单位,见传感器的单位|
|previewValue|string|true|none||检测到的传感器的值，默认无效值：-1000.0。只有当isUpgradeSensorProgram = true && connected = true的时候，此字段才有实际值。下发时，可默认传"--"|
|sensorId|integer|true|none||传感器ID, 传感器发送数据中的首个字节的值|
|vendor|integer|true|none||厂商ID,见传感器厂商ID|
|vendorAliasName|string|true|none||厂商别名字，NovaStar,Nenghui,JXCT,ROLODS,GangDi|

<h2 id="tocS_VideoSource">VideoSource</h2>

<a id="schemavideosource"></a>
<a id="schema_VideoSource"></a>
<a id="tocSvideosource"></a>
<a id="tocsvideosource"></a>

```json
{
  "sourceNum": 1,
  "linkStatus": true,
  "name": "Android",
  "width": 3840,
  "height": 2160,
  "rate": 59.79,
  "sourceDepth": 0,
  "parentId": -1,
  "supportResolutions": [
    {
      "width": 1920,
      "height": 1080,
      "fps": [
        120,
        60,
        50,
        30,
        25,
        24
      ]
    }
  ],
  "colorSpace": 0,
  "hdmiInfo": {
    "type": "HDMI1.3",
    "load": 13000000,
    "load50FPS": 0,
    "pixelUpperLimit": 165,
    "minWidth": 800,
    "maxWidth": 3840,
    "minHeight": 600,
    "maxHeight": 2560,
    "algorithmType": "cvt_rb"
  },
  "supportCustomResolution": false,
  "sourceFPS": [
    10,
    50
  ],
  "isInternalSource": true
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|sourceNum|integer|true|none||视频源对应编号：1: Android源 2: HDMI1 3: HDMI2，4：HDMI3，5：SDI；TU20视频源对应编号：1: Android源 2: HDMI2 3: HDMI1|
|linkStatus|boolean|true|none||连接状态，true连接，false断开|
|name|string|true|none||名字|
|width|integer|true|none||视频源宽度|
|height|integer|true|none||视频源高度|
|rate|number|true|none||帧率|
|sourceDepth|integer|true|none||位深 0x00:8bit,0x01:10bit,0x02:12bit,0x03:16bit|
|parentId|integer|true|none||依赖的源id，默认为-1，id|
|supportResolutions|[[Resolution](#schemaresolution)]|true|none||none|
|colorSpace|integer|true|none||色彩空间，取值范围0x00:RGB444；0x01:YUV422；0x02:YUV444；0x03:YUV420；0x04:BYPASS，-1：不支持|
|hdmiInfo|[HDMIInfo](#schemahdmiinfo)|true|none||none|
|supportCustomResolution|boolean|true|none||是否支持自定义分辨率|
|sourceFPS|[number]|true|none||支持自定义的帧频|
|isInternalSource|boolean|true|none||是否是内部源|

<h2 id="tocS_ResolutionResponse">ResolutionResponse</h2>

<a id="schemaresolutionresponse"></a>
<a id="schema_ResolutionResponse"></a>
<a id="tocSresolutionresponse"></a>
<a id="tocsresolutionresponse"></a>

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "width": 1920,
    "height": 1080,
    "fieldRate": 50
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||响应码，0x00表示成功|
|message|string|true|none||响应消息|
|data|object|true|none||none|
|» width|integer|true|none||显示屏宽度|
|» height|integer|true|none||显示屏高度|
|» fieldRate|integer|true|none||场频，即刷新频率|

<h2 id="tocS_ScreenUserInfo">ScreenUserInfo</h2>

<a id="schemascreenuserinfo"></a>
<a id="schema_ScreenUserInfo"></a>
<a id="tocSscreenuserinfo"></a>
<a id="tocsscreenuserinfo"></a>

```json
{
  "aliasName": "easy-pluto",
  "registerAddress": {
    "country": "中国",
    "province": "山西省",
    "city": "西安市",
    "county": "雁塔区",
    "address": "科技二路，西安软件园"
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|aliasName|string|true|none||显示屏别名|
|registerAddress|[RegisterAddressInfo](#schemaregisteraddressinfo)|true|none||none|

<h2 id="tocS_RequestPackageBean">RequestPackageBean</h2>

<a id="schemarequestpackagebean"></a>
<a id="schema_RequestPackageBean"></a>
<a id="tocSrequestpackagebean"></a>
<a id="tocsrequestpackagebean"></a>

```json
{
  "packageName": [
    "nova.priv.terminal.screen",
    "nova.priv.terminal.hw",
    "nova.priv.terminal.player",
    "nova.priv.terminal.trace"
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|packageName|[string]|true|none||软件包名称，T卡软件名称固定不变|

<h2 id="tocS_ProductDeviceInfo">ProductDeviceInfo</h2>

<a id="schemaproductdeviceinfo"></a>
<a id="schema_ProductDeviceInfo"></a>
<a id="tocSproductdeviceinfo"></a>
<a id="tocsproductdeviceinfo"></a>

```json
{
  "productInfo": {
    "productName": "T3",
    "modelId": 10043
  },
  "configInfo": {
    "videoSwitch": false,
    "displayDevice": "LED",
    "portConfig": [
      {
        "portNO": 1,
        "isMainPort": true,
        "belongMainPort": 0
      }
    ]
  }
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|productInfo|[ProductInfo](#schemaproductinfo)|true|none||none|
|configInfo|[ConfigInfo](#schemaconfiginfo)|true|none||none|

<h2 id="tocS_NtpConfigBean">NtpConfigBean</h2>

<a id="schemantpconfigbean"></a>
<a id="schema_NtpConfigBean"></a>
<a id="tocSntpconfigbean"></a>
<a id="tocsntpconfigbean"></a>

```json
{
  "enable": false,
  "server": "ntp1.aliyun.com",
  "ntpLocal": false,
  "ntpDeviceSN": 0
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|enable|boolean|true|none||ntp 是否使能|
|server|string|true|none||ntp 服务器地址|
|ntpLocal|boolean|false|none||是否是本地盒子的Ntp服务|
|ntpDeviceSN|integer|false|none||本地盒子的Ntp服务盒子SN号|

<h2 id="tocS_RotationBean">RotationBean</h2>

<a id="schemarotationbean"></a>
<a id="schema_RotationBean"></a>
<a id="tocSrotationbean"></a>
<a id="tocsrotationbean"></a>

```json
{
  "rotationValue": 1
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|rotationValue|integer|true|none||旋转的角度值仅仅支持：0：0，1：90，2：180，3：270|

#### 枚举值

|属性|值|
|---|---|
|rotationValue|0|
|rotationValue|1|
|rotationValue|2|
|rotationValue|3|

<h2 id="tocS_RelayInfoBean">RelayInfoBean</h2>

<a id="schemarelayinfobean"></a>
<a id="schema_RelayInfoBean"></a>
<a id="tocSrelayinfobean"></a>
<a id="tocsrelayinfobean"></a>

```json
{
  "powerIndex": 0,
  "type": "string",
  "status": 0,
  "state": 0,
  "action": 0
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|powerIndex|integer|true|none||继电器索引|
|type|string|true|none||标签|
|status|integer|true|none||具体电源状态, 0:开，1：关|
|state|integer|false|none||目前看同status，但代码中已经没有这个字段的定义了|
|action|integer|true|none||与status相同|

<h2 id="tocS_PowerState">PowerState</h2>

<a id="schemapowerstate"></a>
<a id="schema_PowerState"></a>
<a id="tocSpowerstate"></a>
<a id="tocspowerstate"></a>

```json
{
  "portIndex": 0,
  "connectIndex": 0,
  "updatePowerIndexStates": [
    {
      "powerIndex": 0,
      "type": "string",
      "status": 0,
      "state": 0,
      "action": 0
    }
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|portIndex|integer|true|none||网口索引|
|connectIndex|integer|true|none||设备（多功能卡）索引|
|updatePowerIndexStates|[[RelayInfoBean](#schemarelayinfobean)]|true|none||none|

<h2 id="tocS_PowerCondition">PowerCondition</h2>

<a id="schemapowercondition"></a>
<a id="schema_PowerCondition"></a>
<a id="tocSpowercondition"></a>
<a id="tocspowercondition"></a>

```json
{
  "type": "string",
  "powerIndex": 0,
  "status": 0,
  "enable": true,
  "flag": "string",
  "cron": [
    "string"
  ],
  "startTime": "2019-08-24",
  "endTime": "2019-08-24"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|type|string|true|none||标签|
|powerIndex|integer|true|none||继电器索引|
|status|integer|true|none||具体电源状态, 1:开，0：关|
|enable|boolean|true|none||使能状态|
|flag|string|false|none||同一定时策略的标记|
|cron|[string]|true|none||cron表达式|
|startTime|string(date)|true|none||开始时间（yyyy-MM-dd）|
|endTime|string(date)|true|none||结束时间（yyyy-MM-dd）|

#### 枚举值

|属性|值|
|---|---|
|status|0|
|status|1|

<h2 id="tocS_FunctionRelayControl">FunctionRelayControl</h2>

<a id="schemafunctionrelaycontrol"></a>
<a id="schema_FunctionRelayControl"></a>
<a id="tocSfunctionrelaycontrol"></a>
<a id="tocsfunctionrelaycontrol"></a>

```json
{
  "data": [
    {
      "portIndex": 0,
      "connectIndex": 0,
      "enable": true,
      "conditions": [
        {
          "type": "string",
          "powerIndex": 0,
          "status": 0,
          "enable": true,
          "flag": "string",
          "cron": [
            "string"
          ],
          "startTime": "2019-08-24",
          "endTime": "2019-08-24"
        }
      ]
    }
  ],
  "source": {
    "type": 0,
    "platform": 0,
    "loginType": 0
  },
  "type": "FUNCTIONPOWER",
  "orderId": -1
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|data|[[MultiFunctionRelayResponsePolicy](#schemamultifunctionrelayresponsepolicy)]|true|none||none|
|source|[Source](#schemasource)|false|none||none|
|type|string|false|none||none|
|orderId|integer|false|none||none|

<h2 id="tocS_LocalRelayPolicy">LocalRelayPolicy</h2>

<a id="schemalocalrelaypolicy"></a>
<a id="schema_LocalRelayPolicy"></a>
<a id="tocSlocalrelaypolicy"></a>
<a id="tocslocalrelaypolicy"></a>

```json
{
  "enable": true,
  "relayPolicyTask": [
    {
      "type": "string",
      "powerIndex": 0,
      "status": 0,
      "enable": true,
      "flag": "string",
      "cron": [
        "string"
      ],
      "startTime": "2019-08-24",
      "endTime": "2019-08-24"
    }
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|enable|boolean|true|none||是否启用|
|relayPolicyTask|[[PowerCondition](#schemapowercondition)]|true|none||none|

<h2 id="tocS_LanguageBean">LanguageBean</h2>

<a id="schemalanguagebean"></a>
<a id="schema_LanguageBean"></a>
<a id="tocSlanguagebean"></a>
<a id="tocslanguagebean"></a>

```json
{
  "language": "zh-cn"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|language|string|false|none||语言，中文"zh-cn", 英文"en"|

<h2 id="tocS_VpnInfo">VpnInfo</h2>

<a id="schemavpninfo"></a>
<a id="schema_VpnInfo"></a>
<a id="tocSvpninfo"></a>
<a id="tocsvpninfo"></a>

```json
{
  "name": "string",
  "address": "string",
  "protocolType": 1,
  "username": "string",
  "password": "string",
  "sharedSecretKey": "string",
  "sessionTimeout": 0,
  "isReconnect": true,
  "redialNumber": 0,
  "redialInterval": 0
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|name|string|true|none||vpn名称|
|address|string|true|none||vpn地址|
|protocolType|integer|true|none||vpn协议类型，取值范围为0~5,目前支持的类型为1。各类型分别为0：PPTP，1:L2TP/IPSec PSK，2：L2TP/IPSec RSA，3：IPSec Xauth PSK，4：IPSec Xauth RSA，5：IPSec Hybrid RSA|
|username|string|true|none||用户名|
|password|string|true|none||密码|
|sharedSecretKey|string|true|none||共享秘钥|
|sessionTimeout|integer|true|none||建立连接超时时长，单位为毫秒，取值范围大于0|
|isReconnect|boolean|false|none||断开后是否重连，暂未支持此功能|
|redialNumber|integer|false|none||断开后重试次数，暂未支持此功能|
|redialInterval|integer|false|none||断开后重试间隔，暂未支持此功能|

<h2 id="tocS_SourceInfo">SourceInfo</h2>

<a id="schemasourceinfo"></a>
<a id="schema_SourceInfo"></a>
<a id="tocSsourceinfo"></a>
<a id="tocssourceinfo"></a>

```json
{
  "platform": 2,
  "type": 1
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|platform|integer|false|none||平台|
|type|integer|false|none||类型|

<h2 id="tocS_Resolution">Resolution</h2>

<a id="schemaresolution"></a>
<a id="schema_Resolution"></a>
<a id="tocSresolution"></a>
<a id="tocsresolution"></a>

```json
{
  "width": 1920,
  "height": 1080,
  "fps": [
    120,
    60,
    50,
    30,
    25,
    24
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|width|integer|true|none||宽|
|height|integer|true|none||高|
|fps|[integer]|true|none||帧率|

<h2 id="tocS_RegisterAddressInfo">RegisterAddressInfo</h2>

<a id="schemaregisteraddressinfo"></a>
<a id="schema_RegisterAddressInfo"></a>
<a id="tocSregisteraddressinfo"></a>
<a id="tocsregisteraddressinfo"></a>

```json
{
  "country": "中国",
  "province": "山西省",
  "city": "西安市",
  "county": "雁塔区",
  "address": "科技二路，西安软件园"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|country|string|true|none||国家|
|province|string|true|none||省份|
|city|string|true|none||城市|
|county|string|true|none||县，区|
|address|string|true|none||详细地址|

<h2 id="tocS_SoftwareBean">SoftwareBean</h2>

<a id="schemasoftwarebean"></a>
<a id="schema_SoftwareBean"></a>
<a id="tocSsoftwarebean"></a>
<a id="tocssoftwarebean"></a>

```json
{
  "result": [
    {
      "packageName": "nova.priv.terminal.screen",
      "versionCode": 30700,
      "versionName": "3.7.3.S101"
    }
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|result|[[SoftwareResult](#schemasoftwareresult)]|true|none||软件版本信息数组|

<h2 id="tocS_ProductDeviceBean">ProductDeviceBean</h2>

<a id="schemaproductdevicebean"></a>
<a id="schema_ProductDeviceBean"></a>
<a id="tocSproductdevicebean"></a>
<a id="tocsproductdevicebean"></a>

```json
{
  "productName": "T3",
  "modelId": 1
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|productName|string|true|none||产品名称|
|modelId|integer|true|none||模型ID|

<h2 id="tocS_ProductInfo">ProductInfo</h2>

<a id="schemaproductinfo"></a>
<a id="schema_ProductInfo"></a>
<a id="tocSproductinfo"></a>
<a id="tocsproductinfo"></a>

```json
{
  "productName": "T3",
  "modelId": 10043
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|productName|string|true|none||产品名称 例如T3,T6|
|modelId|integer|true|none||产品编号|

<h2 id="tocS_SyncMessageStatus">SyncMessageStatus</h2>

<a id="schemasyncmessagestatus"></a>
<a id="schema_SyncMessageStatus"></a>
<a id="tocSsyncmessagestatus"></a>
<a id="tocssyncmessagestatus"></a>

```json
{
  "status": 1,
  "lastMessageTime": 0
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|status|integer|true|none||ntp对时状态 status 2：异常状态 1：正常状态|
|lastMessageTime|integer(int64)|true|none||最后一次数据同步时间|

<h2 id="tocS_ResponseResult">ResponseResult</h2>

<a id="schemaresponseresult"></a>
<a id="schema_ResponseResult"></a>
<a id="tocSresponseresult"></a>
<a id="tocsresponseresult"></a>

```json
{
  "code": 0,
  "message": "string"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||错误码|
|message|string|false|none||错误描述|

#### 枚举值

|属性|值|
|---|---|
|code|0|
|code|1|
|code|3|
|code|36|

<h2 id="tocS_CareConfig">CareConfig</h2>

<a id="schemacareconfig"></a>
<a id="schema_CareConfig"></a>
<a id="tocScareconfig"></a>
<a id="tocscareconfig"></a>

```json
{
  "state": true,
  "serverNodes": [
    {
      "label": "string",
      "node": "string"
    }
  ],
  "url": "string",
  "username": "string",
  "isOnline": true
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|state|boolean|true|none||开启状态，true为开启，false为关闭，该字段已废弃，默认一直都是true|
|serverNodes|[[CareServerUrl](#schemacareserverurl)]|true|none||none|
|url|string|true|none||当前连接的服务器地址|
|username|string|true|none||绑定的用户名|
|isOnline|boolean|true|none||是否在线，true为在线，false为不在线|

<h2 id="tocS_ConnectInfo">ConnectInfo</h2>

<a id="schemaconnectinfo"></a>
<a id="schema_ConnectInfo"></a>
<a id="tocSconnectinfo"></a>
<a id="tocsconnectinfo"></a>

```json
{
  "connectStatus": 2,
  "failReasonCode": 0
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|connectStatus|integer|true|none||连接接状态：1 链接中 2 链接成功 3 断开|
|failReasonCode|integer|true|none||状态码,0：正常，4: 连接超时，1：其他错误|

<h2 id="tocS_ErrorResponse">ErrorResponse</h2>

<a id="schemaerrorresponse"></a>
<a id="schema_ErrorResponse"></a>
<a id="tocSerrorresponse"></a>
<a id="tocserrorresponse"></a>

```json
{
  "code": 0,
  "message": "string"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||错误码|
|message|string|true|none||错误描述|

<h2 id="tocS_HdmiInfo">HdmiInfo</h2>

<a id="schemahdmiinfo"></a>
<a id="schema_HdmiInfo"></a>
<a id="tocShdmiinfo"></a>
<a id="tocshdmiinfo"></a>

```json
{
  "load": 1920,
  "load50FPS": 1080,
  "pixelUpperLimit": 1080,
  "minWidth": 1080,
  "maxWidth": 1080,
  "minHeight": 1080,
  "maxHeight": 1080,
  "algorithmType": "",
  "type": ""
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|load|number|true|none||负载|
|load50FPS|number|true|none||50FPS的负载|
|pixelUpperLimit|number|true|none||时钟像素上限单位MHZ|
|minWidth|number|true|none||最小宽|
|maxWidth|number|true|none||最大宽|
|minHeight|number|true|none||最小高|
|maxHeight|number|true|none||最大高|
|algorithmType|string|true|none||像素上限算法 cvt-rb|
|type|string|true|none||HDMI 版本 1.3/2.0|

<h2 id="tocS_HDMIInfo">HDMIInfo</h2>

<a id="schemahdmiinfo"></a>
<a id="schema_HDMIInfo"></a>
<a id="tocShdmiinfo"></a>
<a id="tocshdmiinfo"></a>

```json
{
  "type": "HDMI1.3",
  "load": 13000000,
  "load50FPS": 0,
  "pixelUpperLimit": 165,
  "minWidth": 800,
  "maxWidth": 3840,
  "minHeight": 600,
  "maxHeight": 2560,
  "algorithmType": "cvt_rb"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|type|string|true|none||HDMI 版本 1.3/2.0|
|load|integer|true|none||负载|
|load50FPS|integer|true|none||50FPS的负载|
|pixelUpperLimit|integer|true|none||时钟像素上限单位MHZ|
|minWidth|integer|true|none||最小宽|
|maxWidth|integer|true|none||最大宽|
|minHeight|integer|true|none||最小高|
|maxHeight|integer|true|none||最大高|
|algorithmType|string|true|none||像素上限算法 cvt-rb|

<h2 id="tocS_SoftwareResult">SoftwareResult</h2>

<a id="schemasoftwareresult"></a>
<a id="schema_SoftwareResult"></a>
<a id="tocSsoftwareresult"></a>
<a id="tocssoftwareresult"></a>

```json
{
  "packageName": "nova.priv.terminal.screen",
  "versionCode": 30700,
  "versionName": "3.7.3.S101"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|packageName|string|true|none||软件包名|
|versionCode|integer|true|none||版本code|
|versionName|string|true|none||软件版本号|

<h2 id="tocS_DeviceConfigBean">DeviceConfigBean</h2>

<a id="schemadeviceconfigbean"></a>
<a id="schema_DeviceConfigBean"></a>
<a id="tocSdeviceconfigbean"></a>
<a id="tocsdeviceconfigbean"></a>

```json
{
  "videoSwitch": true,
  "displayDevice": "LVDS",
  "portConfig": [
    {
      "portIndex": 0,
      "portName": "PortA"
    }
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|videoSwitch|boolean|true|none||是否支持视频切换|
|displayDevice|string|true|none||显示设备类型|
|portConfig|[[PortConfigInfo](#schemaportconfiginfo)]|true|none||端口配置信息|

<h2 id="tocS_ConfigInfo">ConfigInfo</h2>

<a id="schemaconfiginfo"></a>
<a id="schema_ConfigInfo"></a>
<a id="tocSconfiginfo"></a>
<a id="tocsconfiginfo"></a>

```json
{
  "videoSwitch": false,
  "displayDevice": "LED",
  "portConfig": [
    {
      "portNO": 1,
      "isMainPort": true,
      "belongMainPort": 0
    }
  ]
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|videoSwitch|boolean|true|none||是否支持视频切换， true表示支持，false表示不支持|
|displayDevice|string|true|none||显示设备，有两种LED、LCD|
|portConfig|[[PortConfig](#schemaportconfig)]|true|none||网口配置|

<h2 id="tocS_CareServerUrl">CareServerUrl</h2>

<a id="schemacareserverurl"></a>
<a id="schema_CareServerUrl"></a>
<a id="tocScareserverurl"></a>
<a id="tocscareserverurl"></a>

```json
{
  "label": "string",
  "node": "string"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|label|string|true|none||服务器名称|
|node|string|true|none||服务器地址|

<h2 id="tocS_NetworkInfo">NetworkInfo</h2>

<a id="schemanetworkinfo"></a>
<a id="schema_NetworkInfo"></a>
<a id="tocSnetworkinfo"></a>
<a id="tocsnetworkinfo"></a>

```json
{
  "ipAddress": "string"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|ipAddress|string|true|none||Vpn分配到的Ip地址|

<h2 id="tocS_PortConfigInfo">PortConfigInfo</h2>

<a id="schemaportconfiginfo"></a>
<a id="schema_PortConfigInfo"></a>
<a id="tocSportconfiginfo"></a>
<a id="tocsportconfiginfo"></a>

```json
{
  "portIndex": 0,
  "portName": "PortA"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|portIndex|integer|true|none||端口索引|
|portName|string|true|none||端口名称|

<h2 id="tocS_PortConfig">PortConfig</h2>

<a id="schemaportconfig"></a>
<a id="schema_PortConfig"></a>
<a id="tocSportconfig"></a>
<a id="tocsportconfig"></a>

```json
{
  "portNO": 1,
  "isMainPort": true,
  "belongMainPort": 0
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|portNO|integer|true|none||网口编号 例如 1,2,3,4|
|isMainPort|boolean|true|none||是否为主网口|
|belongMainPort|integer|true|none||冗余网口映射的主网口，如果该网口是主网口，该字段为0；其他数字代表冗余网口映射的主网口号|

<h2 id="tocS_RunningDeviceBean">RunningDeviceBean</h2>

<a id="schemarunningdevicebean"></a>
<a id="schema_RunningDeviceBean"></a>
<a id="tocSrunningdevicebean"></a>
<a id="tocsrunningdevicebean"></a>

```json
{
  "uptime": 3600000
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|uptime|integer(int64)|true|none||设备运行时间（毫秒）|

<h2 id="tocS_ResponseSuccess">ResponseSuccess</h2>

<a id="schemaresponsesuccess"></a>
<a id="schema_ResponseSuccess"></a>
<a id="tocSresponsesuccess"></a>
<a id="tocsresponsesuccess"></a>

```json
{
  "code": 0,
  "message": "成功"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|false|none||none|
|message|string|false|none||none|

<h2 id="tocS_ResponseInvalidJson">ResponseInvalidJson</h2>

<a id="schemaresponseinvalidjson"></a>
<a id="schema_ResponseInvalidJson"></a>
<a id="tocSresponseinvalidjson"></a>
<a id="tocsresponseinvalidjson"></a>

```json
{
  "code": 16,
  "message": "json exception"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|false|none||none|
|message|string|false|none||none|

<h2 id="tocS_ResponseUnsupported">ResponseUnsupported</h2>

<a id="schemaresponseunsupported"></a>
<a id="schema_ResponseUnsupported"></a>
<a id="tocSresponseunsupported"></a>
<a id="tocsresponseunsupported"></a>

```json
{
  "code": 36,
  "message": "unsupported"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|false|none||none|
|message|string|false|none||none|

<h2 id="tocS_ResponseInvalidParams">ResponseInvalidParams</h2>

<a id="schemaresponseinvalidparams"></a>
<a id="schema_ResponseInvalidParams"></a>
<a id="tocSresponseinvalidparams"></a>
<a id="tocsresponseinvalidparams"></a>

```json
{
  "code": 3,
  "message": "参数异常"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|false|none||none|
|message|string|false|none||none|

<h2 id="tocS_ResponseHardwareError">ResponseHardwareError</h2>

<a id="schemaresponsehardwareerror"></a>
<a id="schema_ResponseHardwareError"></a>
<a id="tocSresponsehardwareerror"></a>
<a id="tocsresponsehardwareerror"></a>

```json
{
  "code": 37,
  "message": "visit hardware error"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|false|none||none|
|message|string|false|none||none|

<h2 id="tocS_ResponseAccountNotExist">ResponseAccountNotExist</h2>

<a id="schemaresponseaccountnotexist"></a>
<a id="schema_ResponseAccountNotExist"></a>
<a id="tocSresponseaccountnotexist"></a>
<a id="tocsresponseaccountnotexist"></a>

```json
{
  "code": 33,
  "message": "account not exist"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|false|none||none|
|message|string|false|none||none|

<h2 id="tocS_ResponseLoraVolumeSyncError">ResponseLoraVolumeSyncError</h2>

<a id="schemaresponseloravolumesyncerror"></a>
<a id="schema_ResponseLoraVolumeSyncError"></a>
<a id="tocSresponseloravolumesyncerror"></a>
<a id="tocsresponseloravolumesyncerror"></a>

```json
{
  "code": 37,
  "message": "Lora从设备开启音量同步后不允许设置音量"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|false|none||none|
|message|string|false|none||none|

<h2 id="tocS_ResponseError">ResponseError</h2>

<a id="schemaresponseerror"></a>
<a id="schema_ResponseError"></a>
<a id="tocSresponseerror"></a>
<a id="tocsresponseerror"></a>

```json
{
  "code": 1,
  "message": "其他通用错误"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|false|none||none|
|message|string|false|none||none|

<h2 id="tocS_ResponseScreenNotConfig">ResponseScreenNotConfig</h2>

<a id="schemaresponsescreennotconfig"></a>
<a id="schema_ResponseScreenNotConfig"></a>
<a id="tocSresponsescreennotconfig"></a>
<a id="tocsresponsescreennotconfig"></a>

```json
{
  "code": 34,
  "message": "screen not config"
}

```

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|false|none||none|
|message|string|false|none||none|

