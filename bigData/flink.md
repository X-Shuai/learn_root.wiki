# Flink

----



[toc]



## Flink

一个框架和分布式处理引擎,对无界和有界数据,进行状态计算

- 真实的反映我们的生活方式

- 传统的护具架构基于有限的数据集

- 目标
	-  低延迟
	-  高吞吐
	-  准确性和容错性
	
	
	
	应用:
	
	- 电商和市场营销
	- IOT
	- 电信
	- 银行和金融
	
	**演变**
	
	lambda架构:两套系统同时保证低延迟个结果准确性, storm  -> spark Streaming(分批次) ->Flink

**特点: **

事件驱动(Event-Driven):

流的世界观:一切都是流组成的,离线数据是有界的流,实时数据是没有界限的流

支持事件时间(event-time) 和处理时间(processing-time)语义

- 精确一次(exactly-once) 的状态一致性保证
- 低延迟，每秒处理数百万个事件，毫秒级延迟
- 与众多常用存储系统的连接
- 高可用，动态扩展,实现7*24小时全天候运行

分层API:顶层的简明,方便,底层的表达丰富,使用灵活,

- High-Level Analytisc API 
- Stream Batch Data Processing
- Stateful Event Driven Applications 



