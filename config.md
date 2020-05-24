# 配置中心

由于分布式项目的配置文件比较多,开发环境,测试环境,线上环境,更加短信,邮件,支付,微信小程序,数据库.......

配置文件还特多长,加上在分布式项目当中,项目就相当复杂,在这种环境中,如果过需要进行发版,那么没个环境搜都要进行修改,维护,工作量就特别大了,

分布式项目中就出现了一个配置中心的服务,用于管理其他项目的服务  

- 一个独立的服务
- 集中管理配置文件
- 不同环境不同配置，动态化的配置更新，分环境部署比如dev/test/prod/beta/release
- 运行期间动态调整配置，不再需要在每个服务部署的机器上编写配置文件，服务会向配置中心统一拉取配置自己的信息
- 当配置发生变动时，服务不需要重启即可感知到配置的变化并应用新的配置
- 将配置信息以REST接口的形式暴露

## 配置

**pom**

```xml
 <dependency>
     <groupId>org.springframework.cloud</groupId>
     <artifactId>spring-cloud-starter-config</artifactId>
   </dependency>
```
**yml**
```yaml
server:
  port: 6001

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
spring:
  application:
    name: config
  cloud:
    config:
      server:
        git:
#          force-pull: true
          default-label: note
          uri: https://github.com/X-Shuai/learn_demo.git
          search-paths: config

```
**启动类**
```java
@SpringBootApplication
@EnableConfigServer //
@EnableDiscoveryClient //注册中心
//配置启动
public class ConfigCenterMain3344 {
    public static void main(String[] args) {
        SpringApplication.run(ConfigCenterMain3344.class, args);
    }
}
```
**读取规则:**
```
label :分支 
application:服务名称 
profile: 环境后缀 

{label}/{application}-{profile}.yml 
{application}/{profile}[/{label}]
{label}/{application}-{profile}.yml
```

## 客户端配置:
**pom**
```xml
  <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-config</artifactId>
    </dependency>
```
**bootstrap.yml**
spring boot会优先加载bootstrap.yml，不然上下文中无法读取到配置而报错。这里指向了config server的地址，

```yaml
spring:
  application:
    name: configclient
  cloud:
    config:
      label: note # 分支名称
      name: configclient #配置文件名称
      profile: dev # 读取的后缀，上述三个综合，为master分支上的config-dev.yml的配置文件被读取，
      uri: http://localhost:6001 #配置中心的地址

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka
```
读取: test-dev 分支

## 配置刷新

要在微服务运行期间动态刷新配置，可以通过调用/refresh实现，但这样只能针对单个服务，而且要手动操作；  如果通过消息中间件，可以将刷新事件广播到所有相关的微服务，从而做到自动刷新。

**pom**
```xml
<dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-actuator</artifactId>
     </dependency>
```
配置:
```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
```
## 整合spring Cloud Bus
**pom**
```xml

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-config-server</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bus-amqp</artifactId>
</dependency>
```
**yaml**
```yaml
server:
  port: 8889 #端口

spring:
 application:
    name: spring-cloud-config
  cloud:
    config:
      server:
        git:
          uri: #git地址
          search-paths:
              - spring-config
           username: X-shuai #用户名
           password:   #密码
          label: master #分支
  rabbitmq: #消息中间件配置
    host: 192.168.0.109
    port: 5672
    username: guest
    password: guest
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/ # 注册中心
management:
  endpoints:
    web:
      exposure:
        include: '*'
```
**客户端**
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bus-amqp</artifactId>
</dependency>

```
**客户端注解**
```
@SpringBootApplication
@EnableEurekaClient
@RefreshScope //进行动态刷新

```
**请求服务端**
```
curl -X POST http://localhost:6001/actuator/bus-refresh
```

