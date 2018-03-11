## 文件格式定义

### 基本信息
```JSON
{
  "name": "任务名称",
  "taskType": "任务类型",
  "description": "任务描述",
  "version":"任务版本",
  "userAgent": "FRIDAY",
  "entranceUrls":[],
  "links":[],
  "selectors":[]
}
```

### 链接(Link)
```JSON
{
  "urlPatterns": "链接的URL Pattern",
  "selector": "选取目标链接",
  "request":{}
  
}
```
### 选择器(Selector)
```JSON
{ 
  "type": "选取目标的类型",
  "urlPattern": "目标URL Pattern",
  "selector":"选择器内容",
  "attr": ["选择内容的属性(仅HTML)"]

}
```

### 请求(Request)

```JSON
{
  "method": "HTTP请求方法",
  "header": {},
  "requestBody":""

}
```

### 参数替换
#### Task Parameter
可以经由任务参数指定的参数
#### Default Variable
程序的默认变量.

|Name|Remark|
|:---|:-----|
|${TASK_NAME}|任务名称|
|${TASK_DESCRIPTION}|任务描述|
|${TASK_VERSION}|任务文件格式版本|
|${TASK_USERAGENT}|默认用户请求代理|

## 参考
1. 一个用Python写的爬虫, 同样适用JSON文件格式来定义任务: https://github.com/princehaku/pyrailgun
