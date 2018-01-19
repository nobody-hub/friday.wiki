## Modules

### Task Management
管理Task的添加,删除和修改;
创建Task Instance并进行管理;
触发TaskExecution并进行监视和管理;


### Target Discover/Collector
将得到的网页内容和Task定义中的规则进行比较, 提取出感兴趣的内容

#### 使用消息队列进行异步处理
每个Processor同时作为Producer和Consumer.
Producer将提取的链接放入消息队列.
Consumer从消息队列中提取未处理的消息.
每个Processor会对得到的数据(HTML/JSON)进行分析, 并将兴趣点存储起来供后续分析.

Processor和消息队列组成环状结构.

### Data Anylyzer

#### 兴趣点统计
对兴趣点的数据进行统计和现实

#### 兴趣点聚合管理
将不同的兴趣点结果进行聚合后作为一个整体进行分析

#### 兴趣点关系管理
分析不同兴趣点之间的关系