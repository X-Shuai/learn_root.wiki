# 代码阅读

代码网址:https://gitee.com/owenwangwen/open-capacity-platform
基于Spring Netflix的分布式系统,

项目模块:

![image-20200603003550546](..\img\read\read.png)

inner-inergration:

包含许多模块,

模块均为底层封装,

META-INF注入

spring.factories
```factories
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
com.open.capacity.datasource.DataSourceAutoConfig
```

**spring.factories:**spring.factories文件是帮助spring-boot项目包以外的bean（即在pom文件中添加依赖中的bean）注册到spring-boot项目的spring容器的结论。由于@ComponentScan注解只能扫描spring-boot项目包内的bean并注册到spring容器中，因此需要@EnableAutoConfiguration注解来注册项目包外的bean。而spring.factories文件，则是用来记录项目包外需要注册的bean类名。

- [ ] spring boot加载



## 认证鉴权

Oauth2协议



## 模块详解

@SpringBootApplication是复合注解，包含@EnableAutoConfiguration,这个类中@import了核心处理类AutoConfigurationImportSelector，这个类的核心就是将classpath中搜索所有META-INF/spring.factories配置文件
,并且将其中org.springframework.boot.autoconfigure.EnableAutoConfiguration key对应的配置项加载到spring容器

## springboot中的类SPI扩展机制

在springboot的自动装配过程中，最终会加载META-INF/spring.factories文件，而加载的过程是由SpringFactoriesLoader加载的。从CLASSPATH下的每个Jar包中搜寻所有META-INF/spring.factories配置文件，然后将解析properties文件，找到指定名称的配置后返回。需要注意的是，其实这里不仅仅是会去ClassPath路径下查找，会扫描所有路径下的Jar包，只不过这个文件只会在Classpath下的jar包中。

1. ImportSelector 该接口的方法的返回值都会被纳入到spring容器管理中
2. SpringFactoriesLoader 该类可以从classpath中搜索所有META-INF/spring.factories配置文件，并读取配置


```java
@EnableAsync
@Async
```
```java
@Import用来导入一个或多个类（会被spring容器托管），或者配置类(配置类里面的bean都会被spring容器托管)
ImportSelector 该接口的方法的返回值都会被纳入到spring容器管理中

import可以采用importselecor的返回值加入到spring容器
import还可以自定义ImportBeanDefinitionRegistrar接口，通过BeanDefinitionRegistry纳入到spring容器
```


