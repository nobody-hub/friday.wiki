## Task Definition Format
### 基本信息
```JSON
{
  "name": "任务名称",
  "description": "任务描述",
  "version":1.0,
  "userAgent": "FRIDAY",
  "entrance":{},
  "links":[],
  "targets":[]    
}
```
### 入口
描述如何开始任务
```JSON
{
  "entrance": { 
    "comments": "任务入口定义",
    "url":"入口URL"    
  }
}
```

### 链接
```JSON
{
  "links": [{
    "comments":"需要跟踪的链接",
    "selector": {},
    "filter":{},
    "request":{}
  }]
}
```
### 兴趣点
```JSON
{
  "targets": [{ 
    "comments": "目标定义",
    "selector":{},
    "request": {},
    "filter":{}
  }]
}
```

### 请求

```JSON
{
  "request" : {
    "method": "GET",
    "version": "HTTP/1.1",
    "header": {},
    "requestBody":""   
  }
}
``` 

### HTTP Header 设定

```JSON
{
  "header": {
    "comments": "HTTP Header设定",
    "cookie":"value=abc",
    "contentType": "text/html"
  }
}
```

### 选择器
```JSON
{
  "selector": {    
    "css": "css-selector",
    "json": "jsonpath"
  }
}
```

### 过滤器
```JSON
{
  "filter": {
    "allow": ["允许的URL Pattern"],
    "ignore": ["忽略的URL Pattern"]
  }
}
```

### 参数替换
#### Task Parameter
可以经由任务参数指定的参数
#### Default Variable
程序的默认变量.

|Name|Remark|
|:--:|:----:|
|${TASK_NAME}|任务名称|
|${TASK_DESCRIPTION}|任务描述|
|${TASK_VERSION}|任务文件格式版本|
|${TASK_USERAGENT}|任务文件格式版本|
