# spring


[toc]



## 第一章 spring 架构

![image-20201109203045926](..\img\spring\image-20201109203045926.png)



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
```
依赖的来源: 
    自定义的bean 
    容器内建的bean 
    容器的内建的依赖 

配置元信息 
    Bean定义配置: xml,properties,java 注解,javaAPI(后期梳理) 
    IOC容器配置: xml,java注解,javaAPI 
    外部化属性配置:java注解 

BeanFactory与ApplicationContext那个才是IOC容器 
	ApplicationContext就是BeanFactory, 
	BeanFactory底层 
	ApplicationContext具有更多的特性, 
	
ApplicationContext提供了那些特性: 
    面向切面(AOP) 
    配置元信息(Configuration Metadata) 
    资源管理(Resources) 
    事件(Events) 
    国际化(i18n) 
    注解(Annotations) 
    Environment抽象(Environment Abstraction) 
```

 3. beanfactory与applicationConatext的不同

```java
//baenfacoty
  // 创建 BeanFactory 容器
        DefaultListableBeanFactory beanFactory = new DefaultListableBeanFactory();
        XmlBeanDefinitionReader reader = new XmlBeanDefinitionReader(beanFactory);
        // XML 配置文件 ClassPath 路径
        String location = "classpath:/META-INF/dependency-lookup-context.xml";
        // 加载配置
        int beanDefinitionsCount = reader.loadBeanDefinitions(location);
        System.out.println(beanDefinitionsCount);

//applicationContext
    // 创建 BeanFactory 容器
        AnnotationConfigApplicationContext applicationContext = new AnnotationConfigApplicationContext();
        // 将当前类 AnnotationApplicationContextAsIoCContainerDemo 作为配置类Configuration Class) 扫描配置类
	applicationContext.register(AnnotationApplicationContextAsIoCContainerDemo.class);
        // 启动应用上下文
        applicationContext.refresh();
        // 依赖查找集合对象
        lookupCollectionByType(applicationContext);
        // 关闭应用上下文
        applicationContext.close();
```
4. ioc的启动流程
```
//todo


ioc是什么?
DI是ioc的一种实现,包含依赖查找

beanFacotry与factoryBean?

BeanFacoty是IOC的底层实现,
factoryBean是创建bean的一种实现方式,帮助复杂初始化逻辑

spring IOC启动是做了哪些准备?
答: loC 配置元信息读取和解析、loC 容器生命周期、Spring 事件发布、国际化等，更多答案将在后续专题章节逐一讨论
```
## 第四章

1. 什么是 BeanDefinition？ 
 BeanDefinition 是 Spring Framework 中定义 Bean 的配置元信息接口，包含
- Bean 的类名 
- Bean 行为配置元素，如作用域、自动绑定的模式，生命周期回调等 
- 其他 Bean 引用，又可称作合作者（collaborators）或者依赖（dependencies） 
- 配置设置，比如 Bean 属性（Properties） 

2. BeanDefinition 元信息 

| 属性（Property）         | 说明                                          |
| ------------------------ | --------------------------------------------- |
| Class                    | Bean 全类名，必须是具体类，不能用抽象类或接口 |
| Name                     | Bean 的名称或者 ID                            |
| Scope                    | Bean 的作用域（如：singleton、prototype 等）  |
| Constructor arguments    | Bean 构造器参数（用于依赖注入）               |
| Properties               | Bean 属性设置     （用于依赖注入）            |
| Autowiring mode          | Bean 自动绑定模式（如：通过名称 byName）      |
| Lazy initialization mode | Bean 延迟初始化模式（延迟和非延迟,默认非延迟）           |
| Initialization method    | Bean 初始化回调方法名称           |
| Destruction method       | Bean 销毁回调方法名称            |

3. 构建beanDefinition
 - BeanDefinitionBuilder
 - abstractBeanDefinition及派生的类

```java
        //1. BeanDefinitionBuilder
        BeanDefinitionBuilder beanDefinitionBuilder = BeanDefinitionBuilder.genericBeanDefinition(User.class);
        //设置属性
        beanDefinitionBuilder
                .addPropertyValue("name","xs")
                .addPropertyValue("age",20);
//        beanDefinitionBuilder.addPropertyValue("name","xs");
//        beanDefinitionBuilder.addPropertyValue("age",20);
        //得到beanDefinition
        AbstractBeanDefinition beanDefinition = beanDefinitionBuilder.getBeanDefinition();

        //2.过 AbstractBeanDefinition 以及派生类
        GenericBeanDefinition genericBeanDefinition = new GenericBeanDefinition();
        //定义bean类型
        genericBeanDefinition.setBeanClass(User.class);
        //设置属性
        MutablePropertyValues propertyValues = new MutablePropertyValues();
        propertyValues.add("name","xs")
                .add("age",20);
        //批量设置属性
        genericBeanDefinition.setPropertyValues(propertyValues);
        
```

4. spring bean的命名
```
1.每个bean拥有一个或多个表示符,这些表示符在容器内是唯一,通常一个bean只会有一个名称,如果额外的使用别名(alias)
2.xml中id或name为bean的标示符,使用别名时使用","或";"今个
3.id和name没有限制必须有,但是空的时候bean会自动生成一个,建议使用驼峰命名


```

5. spring-bean的实例化

   常规方式:

   - 构造器
   - 静态工厂方法
   - bean工厂
   - factorybean
   特殊方式:
   - 通过 ServiceLoaderFactoryBean（配置元信息：XML、Java 注解和 Java API )
   - 通过 AutowireCapableBeanFactory#createBean(java.lang.Class, int, boolean)
   -  通过 BeanDefinitionRegistry#registerBeanDefinition(String,BeanDefinition)
xml
```xml
 <!-- 静态方法实例化 Bean -->
    <bean id="user-by-static-method" class="com.xs.domain.User"
          factory-method="createUser"/>

    <!-- 实例（Bean）方法实例化 Bean -->
    <bean id="userFactory" class="com.xs.factory.DefaultUserFactory"/>

    <bean id="user-by-instance-method" factory-bean="userFactory" factory-method="createUser"></bean>

<!--    factoryBean-->
    <bean id="user-by-factory-bean" class="com.xs.factory.UserFactoryBean"/>
```
```java
public interface UserFactory {
    default User createUser(){
        return User.createUser();
    }
}
public class DefaultUserFactory  implements UserFactory{

}

public class UserFactoryBean implements FactoryBean {
    @Override
    public Object getObject() throws Exception {
        return User.createUser();
    }

    @Override
    public Class<?> getObjectType() {
        return User.class;
    }
}
    public static void main(String[] args) {
        BeanFactory beanFactory = new ClassPathXmlApplicationContext("classpath:/META-INF/bean-instantiation-context.xml");
        //静态方法实例化
        User user1 = beanFactory.getBean("user-by-static-method",User.class);
        //实例（Bean）方法实例化
        User user2 = beanFactory.getBean("user-by-instance-method",User.class);
        //factoryBean
        User user3 = beanFactory.getBean("user-by-factory-bean",User.class);
        System.out.println(user1);
        System.out.println(user2);
        System.out.println(user3);

        System.out.println("user1等于user2"+(user1==user2));
    }
    
```
特殊方式比较难理解
//todo

6. 初始化

- 注解方式 @PostConstruct标注方法
- 实现 InitializingBean 接口的 afterPropertiesSet() 方法
- 自定义初始化方法
  - XML 配置：<bean init-method=”init” ... />
  - Java 注解：@Bean(initMethod=”init”)
  - Java API：AbstractBeanDefinition#setInitMethodName(String)
```java
public class DefaultUserFactory  implements UserFactory, InitializingBean{

//注解
    @PostConstruct
    public void init(){
        System.out.println("init方法执行......");
    }

    /**
     * @Bean(initMethod = "initUserFactory")
     */
    public void initUserFactory(){
        System.out.println("initUserFactory方法执行......");
    }
//实现接口 InitializingBean
    @Override
    public void afterPropertiesSet() throws Exception {
        System.out.println("afterPropertiesSet....初始化了");
    }
}

顺序 PostConstruct  > InitializingBean > 自定义的方法
```
7. 延迟加载
 - xml中<bean  lazy="true"/>
 - 注解 @Lazy(true)
bean 为延迟,spring容器返回对象有区别?
 非延迟spring上下文启动后被初始化,
 延迟的,依赖查找出发初始化
8. 销毁 参照初始化
- @PreDestroy 标注方法
-  实现 DisposableBean 接口的 destroy() 方法
-   自定义销毁方法
	- XML 配置：<bean destroy=”destroy” ... />
	- Java 注解：@Bean(destroy=”destroy”)
	- Java API：AbstractBeanDefinition#setDestroyMethodName(String)
顺序:PreDestroy>DisposableBean接口>自定义销毁方法
9. spring bean的了垃圾回收
spring bean也可以进行回收,前提是,关闭 上下文, 可能需要强制GC ,可能未被执行(模拟情况)
```
什么是Spring BeanDefinition ? 
//todo
Spring容器是怎样管理注册Bean ?
//todo
```




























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























































