# spring


[toc]




##第一章 spring 架构

![image-20201109203045926](E:\typeNote\learning_demo_wiki\learn_demo.wiki\spring\image-20201109203045926.png)



常见的模块说明:

//todo

spring的编程模型:

- 面向对象: 观察者模式,组合模式等...

- 面向切面:jdk动态代理

- 面向元编程: 模式注解

- 函数驱动:

- 模块驱动:

## 第二章 IOC
1. IOC的主要实现策略:
 1. 依赖查找
 2. 依赖注入

2. 容器的职责:
- 通用职责
- 依赖处理(注入,查找)
- 生命周期(容器,托管资源:java beans或托管的资源)
- 配置(容器,外部化配置,托管资源:java beans或托管的资源)

3. IOC的主要实现:
	JavaSE:
		Java beans(Introspector.getBeanInfo() 获得java bean的相关信息)
		Java serviceLoader SPI
		JNDI
	Java EE
		EJB
		Servlet
	传统Ioc容器的实现
	Java beans 作为IOC的容器
	特性:
		依赖查找
		生命周围的管理
		配置源信息
		事件
		自定义
		资源管理
		持久化
	
4. 依赖查找与依赖注入

![类 型  依 赖 查 找  依 赖 注 入  依 赖 处 理  主 动 获 取  被 动 提 供  实 现 便 利 性  相 对 繁 琐  相 对 便 利  代 码 侵 入 性  侵 入 业 务 逻 辑  低 侵 入 性  API 依 赖 性  依 赖 容 器 API  不 依 赖 容 器 API  可 读 性  良 好 ](..\img\spring\clip_image001.png)

构造器注入 setter注入

//todo


```
依赖查找和依赖注入的区别?
答:依赖查找是主动或手动的依赖查找方式，通常需要依赖容器或标准API实现。
	而依赖注入则是手动或自动依赖绑定的方式，无需依赖特定的容器和API
```

## 第三章:ioc总览
1.依赖查找
```java
ClassPathXmlApplicationContext("[path]");//地址
	//类型获取
	User bean = beanFactory.getBean(User.class);
	//名称获取
	User bean = (User) beanFactory.getBean("user");
	//延迟查找
	ObjectFactory<User> objectFactory = (ObjectFactory<User>) beanFactory.getBean("beanFactory");
    User user = objectFactory.getObject();
    //查找到的所有的 User 集合对象 子类继承时 注意主要的获取时 primary="true"
     if (beanFactory instanceof ListableBeanFactory) {
            ListableBeanFactory listableBeanFactory = (ListableBeanFactory) beanFactory;
            Map<String, User> users = listableBeanFactory.getBeansOfType(User.class);
            System.out.println("查找到的所有的 User 集合对象：" + users);
        }
    //注解的方式
    if (beanFactory instanceof ListableBeanFactory) {
            ListableBeanFactory listableBeanFactory = (ListableBeanFactory) beanFactory;
            Map<String, Object> beans = listableBeanFactory.getBeansWithAnnotation(Super.class);
            System.out.println("查找到的所有注解的 集合对象：" + beans);
        }

```
查找使用到的配置
```xml
 <bean id="user" class="com.xs.domain.User">
            <property name="name" value="xs-shuai"/>
            <property name="age" value="23"/>
        </bean>
<!--    primary="true" -->
<!--    primary="true" -->
    <bean id="superUser" class="com.xs.domain.SuperUser" parent="user" primary="true">
        <property name="address" value="成都"/>
    </bean>
    <bean id="beanFactory" class="org.springframework.beans.factory.config.ObjectFactoryCreatingFactoryBean">
        <property name="targetBeanName" value="user"/>
    </bean>
```

2.依赖注入与依赖查找的来源不同











beans: 

- bean的定义,
- bean的解析
- bean的创建
- BeanFactory

context:

- 提供bean的运行时环境,保存bean的对象
- 扩展BeanFactory
- ApplicationContext 

aop:

- jdk动态代理
- cglib
- 运行时织入,只支持方法级别编织,方法执行切入点

spring-aspectj + spring-instrument : Full AspectJ

- 编译器织入
- 类加载期织入
- 运行期织入

spring 工厂方法(弊端)+反射(java.lang.reflect)























































