# feign  ribbon Hystrix

Ribbon 作为负载均衡，在客户端实现

Hystrix作为熔断流量控制，在客户端实现，在方法上注解，当请求出错时可以调用注解中的方法返回

[TOC]

# ribbon

添加 Eureka 包时，会自动添加 Ribbon 依赖包。

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-ribbon</artifactId>
</dependency>
```

**配置**
```java
@Configuration
public class RestConfiguration {

	@Bean
	@LoadBalanced
	public RestTemplate getRestTemplate() {
		return new RestTemplate();
	}
}
```
## 策略规则
- RoundRobinRule：轮询，默认使用的规则；
-  RandomRule：随机；
- AvailabilityFilteringRule：先过滤由于多次访问故障而处于断路器跳闸状态以及并发连接数量超过阀值得服务，然后从剩余服务列表中按照轮询策略进行访问；
- WeightedResponseTimeRule：根据平均响应时间计算所有的权重，响应时间越快服务权重越有可能被选中；
- RetryRule：先按照 RoundRobinRule 策略获取服务，如果获取服务失败则在指定时间内进行重试，获取可用服务；
-  BestAvailableRule：先过滤由于多次访问故障而处于断路器跳闸状态的服务，然后选择并发量最小的服务；
- ZoneAvoidanceRule：判断 server 所在区域的性能和 server 的可用性来选择服务器。
## 调用

```java
@Configuration
public class RestConfiguration {

	@Bean
	@LoadBalanced
	public RestTemplate getRestTemplate() {
		return new RestTemplate();
	}
	
	@Bean
	public IRule testRule() {
	    return new RandomRule();
	}
}

//自定义 轮训规则


```

# Feign


```java
 <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-openfeign</artifactId>
        </dependency>
```
**接口:**
```java
@Component
@FeignClient("provider")//调用服务的名称
public interface ProviderFeign {
	//接口实现 调用服务的接口
    @GetMapping(value = "/port")
     String getPortInfo();
}
```
**Controller:**
```java
 @Autowired
    private ProviderFeign providerFeign;
    
  @RequestMapping("/getport")
    public String get() throws Exception {
        return providerFeign.getPortInfo();
    }

```

启动类:

```java
@SpringBootApplication
@EnableEurekaClient
@EnableFeignClients
public class ConfigClient7000 {
    public static void main(String[] args) {
        SpringApplication.run(ConfigClient7000.class,args);
    }
}
```
## Hystrix

由于每个单元都在不同的进程中运行，依赖通过远程调用的方式执行，这样就有可能因为网络原因或是依赖服务自身间题出现调用故障或延迟，而这些问题会直接导致调用方的对外服务也出现延迟，若此时调用方的请求不断增加，最后就会因等待出现故障的依赖方响应形成任务积压，最终导致自身服务的瘫痪。

1. 主动超时：Http请求主动设置一个超时时间，超时就直接返回，不会造成服务堆积
2. 限流：限制最大并发数
3. 熔断：当错误数超过阈值时快速失败，不调用后端服务，同时隔一定时间放几个请求去重试后端服务是否能正常调用，如果成功则关闭熔断状态，失败则继续快速失败，直接返回。（此处有个重试，重试就是弹性恢复的能力）
4. 隔离：把每个依赖或调用的服务都隔离开来，防止级联失败引起整体服务不可用
5. 降级：服务失败或异常后，返回指定的默认信息


**POM:**
```xml

<dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
</dependency>
```
**yaml:**
开启hystrix 
```yaml
feign:
  hystrix:
    enabled: true
    #超时时间
hystrix:
  command:
    default:
      execution:
        isolation:
          thread:
            timeoutInMilliseconds: 2000
```

@HystrixCommand(fallbackMethod = "ribbonHelloFallback")
fallbackMethod：指定服务降级处理方法；
ignoreExceptions：忽略某些异常，不发生服务降级；
commandKey：命令名称，用于区分不同的命令；
groupKey：分组名称，Hystrix会根据不同的分组来统计命令的告警及仪表盘信息；
threadPoolKey：线程池名称，用于划分线程池。
```java
@HystrixCommand(
            fallbackMethod = "paymentCircuitBreaker_fallback", commandProperties = {
            @HystrixProperty(name = "circuitBreaker.enabled", value = "true"),// 是否开启断路器
            @HystrixProperty(name = "circuitBreaker.requestVolumeThreshold", value = "10"),// 请求次数
            @HystrixProperty(name = "circuitBreaker.sleepWindowInMilliseconds", value = "10000"),// 时间窗口期/时间范文
            @HystrixProperty(name = "circuitBreaker.errorThresholdPercentage", value = "60")// 失败率达到多少后跳闸
    }
    )


```

接口的回调
接口实现:
```java
@Component
@FeignClient(value = "provider",fallback = ProviderFeignBack.class)
public interface ProviderFeign {
    @GetMapping(value = "/port")
     String getPortInfo();
}
/***
*接口上 @FeignClient声明的fallback方法
*/

@Component
public class ProviderFeignBack implements ProviderFeign {
    @Override
    public String getPortInfo() {
        return "超时了,端口8080";
    }
}
```

## HystrixDashboard

**pom**
```xml
<dependency>
<groupId>org.springframework.cloud</groupId>
<artifactId>spring-cloud-starter-netflix-hystrix-dashboard</artifactId>
</dependency>
```
注解
```java
@EnableHystrixDashboard

```

