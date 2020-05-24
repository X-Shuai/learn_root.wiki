# 注册中心

[TOC]




背景:在分布式服务中,将一个业务拆分成多个服务,拆分程序多个项目,在项目运行的过程中需要进行相互调用,但是每个服务的调用怎么给管理,维护,

eureka就是进行服务管理的部分


结构
```mermaid
graph TD;
A[server consumer] -->|register| B[Eureka Server ]
C[server provider] --> |register/Renew/Cancel | B[Eureka Server ]
A -->|call| C
```


## 依赖

```xml
<!--服务端-->
  <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
    </dependency>
<!--客户端-->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
<!--旧版本-->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-eureka</artifactId>
</dependency>
```
## 注解

使用的注解客户端为 @EnableEurekaClient
服务端 @EnableEurekaServer

## 服务端配置

```yaml
server:
  port: 8761
eureka:
  instance:
    hostname: localhost #服务端的实例名称
  client:
    # 不向注册中心注册自己
    register-with-eureka: false
    #    表示自己就是注册中心.维护服务实例,不去检索服务
    fetch-registry: false
    service-url:
      #      设置Eureka Server交互的地址查询和注册服务都需要依赖这个地址
      defaultZone: http://${eureka.instance.hostname}:${server.port}
```
## 客户端配置

```yaml
eureka:
  client:
#    把自己注册到eurekaServer
    register-with-eureka: true
#    是否从eurekaService 抓取自己的注册信息,默认为true,单点无所谓,集群是设置为true,才能配合Robbie负载均衡
    fetch-registry: true
    service-url:
      defaultZone: http://localhost:7001/eureka
```

## 集群配置

```yaml
http://localhost:7002/eureka/,http://localhost:7001/eureka/
修改主机与域名映射
```

## 自我保护机制

1. 某一时刻微服务不可用,eureka不会立即清理,依旧会对该服务信息进行保护(AP)
2. 定时发送心跳包,在临时的没有接受到,不会立即删除
3. 宁可保留错误的信息,也不会盲目删除可能的健康服务实例

## 其他配置

```yaml
#服务端配置:
#org.springframework.cloud.netflix.eureka.server.EurekaServerConfigBean
eureka: 
	server: 
        enable-self-preservation: #是否开启自我保护能力
        renewal-percent-threshold: # 自我保护系数 弄人0.85
        eviction-interval-timer-in-ms: # 表示 Eureka Server 清理无效节点的频率，默认 60000 毫秒（60 秒）。

#org.springframework.cloud.netflix.eureka.EurekaInstanceConfigBean
eureka:
	instance: 
		instance-id: #表示实例在注册中心注册的唯一ID。
		prefer-ip-address: #true 实例以 IP 的形式注册  false实例以机器 HOSTNAME 形式注册
		lease-expiration-duration-in-seconds: #表示 Eureka Server 在接收到上一个心跳之后等待下一个心跳的秒数（默认 90 秒)
		#若不能在指定时间内收到心跳，则移除此实例，并禁止此实例的流量。
#此值设置太长，即使实例不存在，流量也能路由到该实例
#此值设置太小，由于网络故障，实例会被取消流量
		lease-renewal-interval-in-seconds: #表示 Eureka Client 向 Eureka Server 发送心跳的频率（默认 30 秒
#		如果在 lease-expiration-duration-in-seconds 指定的时间内未收到心跳，则移除该实例。

#org.springframework.cloud.netflix.eureka.EurekaClientConfigBean
eureka: 
	client:
		register-with-eureka: #表示此实例是否注册到 Eureka Server 以供其他实例发现。在某些情况下，如果你不想自己的实例被发现，而只想发现其他实例，配置为 false 即可。
		fetch-registry: #表示客户端是否从 Eureka Server 获取实例注册信息。
		serviceUrl:
			defaultZone: # 表示客户端需要注册的 Eureka Server 的地址。 集群配置
 spring:
 	application:
 	    name: #应用名称，在注册中心中显示的服务注册名称。
 	 cloud:
     	client:
     		ip-address: # 获取客户端的 IP 地址。


```




