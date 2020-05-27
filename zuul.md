# Zuul

API网关为微服务架构中的服务提供了统一的访问入口，客户端通过API网关访问相关服务。API网关的定义类似于设计模式中的门面模式，它相当于整个微服务架构中的门面，所有客户端的访问都通过它来进行路由及过滤。它实现了请求路由、负载均衡、校验过滤、服务容错、服务聚合等功能。

**pom**

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-zuul</artifactId>
</dependency>
```

注解
```java
@SpringBootApplication
@EnableDiscoveryClient
@EnableZuulProxy
public class ZuulApplication {

    public static void main(String[] args) {
        SpringApplication.run(ZuulApplication.class,args);
    }
}
```
**yaml**
```yaml

spring:
  main:
    allow-bean-definition-overriding: true
  application:
    name: zuul9000
zuul:
  routes:
    api-business-admin:
      # 以 /api/** 开头的请求都转发给 configclient 服务
      path: /api/**
      serviceId: configclient
eureka:
  instance:
    hostname: localhost
  client:
    serviceUrl:
      defaultZone: http://${eureka.instance.hostname}:8761/eureka/
server:
  port: 9000
```

//zuul的高级使用
//todo

# gateway

gateway和zuul的对比



