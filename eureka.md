# 注册中心

背景:在分布式服务中,将一个业务拆分成多个服务,拆分程序多个项目,在项目运行的过程中需要进行相互调用,但是每个服务的调用怎么给管理,维护,

eureka就是进行服务管理的部分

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
旧版本
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-eureka</artifactId>
</dependency>
```
## 注解
使用的注解客户端为 @EnableEurekaClient
服务端 @EnableEurekaServer
