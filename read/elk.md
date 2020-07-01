# Elk

**背景:**
1. 开发人员,查看日志,排查问题,发现问题
2. 服务器,相关数量,日志类型.数量越来越大
3. 图表展示

组合: 
E: elasticsearch: 搜索,分析,存储数据的分布式数据库
L:logstash: 开源的数据处理管道,从多个数据来源采集数据,转换数据,存储到数据库中(数据处理)
k: kibana: 数据源可视化

beants: 轻量级的采集器平台,从边缘机logstash和elasticsearch 发送数据
filebeat:轻量级的日志采集器  
架构:
![elk](.\..\read\elk.png)

## elasticsearch

- node: 运行单个es实例服务器
- cluster: 一个或多个节点构成的集群
- Index: 索引是多个文档的集合( 类似数据库的 database )
- type: 一个index可以定义一种或多种类型,将 document逻辑分为组( 类似数据库的表 )
- docment:  index里的每一行记录成为document,若干文档构建一个index (类似数据库的行 )
- field: es存储的最小单位 (类是数据的列 )
- shards:  es将index 分为若干份,没一份就是一个分片
- replicas: index的一份或多份副本

安装:

