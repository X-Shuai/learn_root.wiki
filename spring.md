# spring源码

[TOC]


# IOC

>控制反转（Inversion of Control，缩写为IoC），是面向对象编程中的一种设计原则，可以用来减低计算机代码之间的耦合度。其中最常见的方式叫做依赖注入（Dependency Injection，简称DI），还有一种方式叫“依赖查找”（Dependency Lookup）

依赖注入: 依赖(包含类) 注入 查找 拖拽

**思路:**
>spring实现IOC的思路是提供一些配置信息用来描述类之间的依赖关系,然后由容器去解析这些配置信息，继而维护好对象之间的依赖关系

1. 应用程序中提供类，提供依赖关系（属性或者构造方法）
2. 把需要交给容器管理的对象通过配置信息告诉容器（xml、annotation，javaconfig）
3. 把各个类之间的依赖关系通过配置信息告诉容器

>维护的过程称为自动注入，自动注入的方法有两种构造方法和setter
自动注入的值可以是对象，数组，map，list和常量比如字符串整形等

**编程风格**
1. xml (property 注入setter,constructor   )
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        https://www.springframework.org/schema/beans/spring-beans.xsd">

	<import resource="services.xml"/>
    <import resource="resources/messageSource.xml"/>
    <import resource="/resources/themeSource.xml"/>
    
        <bean id="xx" class="xxx">
            <property name="accountDao" ref="accountDao"/>
            <property name="itemDao" ref="itemDao"/>
    	</bean>

    <bean id="..." class="...">
        
    </bean>

    <!-- more bean definitions go here -->

</beans>

```
测试时:
```java
ClassPathXmlApplicationContext context = new ClassPathXmlApplicationContext("{xml位文件名}");

PetStoreService service = context.getBean("id名称", PetStoreService.class);
```
2. 注解(开启 扫描和注解       )

```xml

//todo
```
3. java config(@Compoment )

```java
@Configuration
@ComponentScan("{包名}")
@ImportResource("classpath: {xml文件名}")
public class SpringConfig{

}

//创建时
AnnotationConfigApplicatioContext con= new AnnotationConfigApplicatioContext(SpringConfig.class)
```
## 自动装配

- xml配置 :default-autowire="byType"( )byName (与set方法名称相关,)
- 单独的bean 指定装配 autowire
- @Component @Service @Controller (@Service @Controller .....未来可能有不同的方式)
- @Autowire (使用的bytype注入的方式,bytype没找到 使用byname 属性名称,否则报错)  
- @Resource (byName 属性名称,可以自己指定 )

优点:
- 减少配置,
缺点:

## 懒加载

## 作用域

默认是single(单例模式)   proptotype(多)
Singleton Beans with Prototype-bean Dependencies:意思是在Singleton 当中引用了一个Prototype的bean的时候引发的问题, 实现ApplicationContext接口 重写方法 侵入性太强  或者@lookup 在属性的get方法 调用的时候get方法调用
```java
    @Lookup("{name}")
    protected abstract Command createCommand();
```


