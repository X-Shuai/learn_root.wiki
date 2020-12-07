# spring IOC


[toc]



## 第一章 spring 架构

![image-20201109203045926](..\img\spring\image-20201109203045926.png)



常见的模块说明:

- context:提供了spring 的核心功能，BeanFactory是spring核心容器的主要组件，

  它通过Ioc把程序的配置和依赖性与实际的代码分开，是整个spring的基础

- core:通过配置文件向spring提供上下文信息，它构建在BeanFactory之上，

  另外增加了国际化和资源访问等功能

- aop:提供了面向方面编程的功能

- orm:spring除了有自己的JDBC以外还提供了对其他ORM框架的支持，如

  Hibernate，都可以和spring进行良好的结合

- dao: 提供了一个简单有效的JDBC应用

- web:提供了简化的处理多部分请求以及把请求参数绑定到域的任务。

- mvc:提供了MVC2模式的实现，也可以和struts良好的集成在一起。

  这七大模块可以单独使用，不需要其他模块的支持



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

构造器:(会被强制调用)

- 依赖不可变,说的就是final关键字
- 依赖不为空（省去了我们对其检查）
- 完全初始化的状态,(如有父级会先初始化父类)        
- 避免了循环依赖                                                                                                                                                                                                       

setter:

setter的调用具有不确定性

字段注入:

可能会导致循环依赖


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
	
 : 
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
## 第四章 spring bean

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
spring 中bean的描述,记录bean的元信息,
Spring容器是怎样管理注册Bean ?
//todo
```

## 第五章 spring IOC依赖查找

1. 前世今生, java中的实现,
 - 在java中的JNDI(javax.naming.Context#lookup(java.naming.Name)): 单一类型
 - javaBean(java.beans.beancontext.BeanContext):单一类型查找,集合类型查找,层次性依赖查找

![image-20201113103244639](..\img\spring\beans.png)


2. 单一类型的依赖查找
 - bena名称查找
 - bean类型查找
	- (实时)
		- getBean(Class)
		- spring 4.1 覆盖默认参数 getBean(Class,Object)
 	- spring 5.1 延迟查找
 		- getBeanProvider(Class)
 		- getBeanProvider(Type)
 - 根据名称和类型查找
2. 集合类型的查找ListableBeanFactory
	- bean类型 bean名称
	- 注解类型
3. 层次类型查找
- 层次查找
	- bean名称 containsLocalBean
	- bean类型 BeanFactoryUtils# beanOfType(单一) BeanFactoryUtils#beansOfTypelncludingAncestors(集合)
	- 注解 BeanFactoryUtils#beanNamesFor TypelncludingAncestors
4. 延迟依赖查找
接口:org.springframework.beans.factory.ObjectFactory
- org.springframework.beans.factory.provider
	- spring 5对java 8特性扩展 函数式接口,(getIfAvailble(super) 和ifAvailable(Consumer))
	- stream的支持
5. 安全依赖查找
依赖查找安全性对比 

| 依赖查找类型 | 代表实现                           | 是否安全 |
| ------------ | ---------------------------------- | -------- |
| 单一类型查找 | BeanFactory#getBean                | 否       |
|              | ObjectFactory#getObject            | 否       |
|              | ObjectProvider#getIfAvailable      | 是       |
| 集合类型查找 | ListableBeanFactory#getBeansOfType | 是       |
|              | ObjectProvider#stream              | 是       |

 注意：层次性依赖查找的安全性取决于其扩展的单一或集合类型的 BeanFactory 接口  

DefaultListableBeanFactory(最终的实现)
```java

    public static void main(String[] args) {
        // 创建 BeanFactory 容器
        AnnotationConfigApplicationContext applicationContext = new AnnotationConfigApplicationContext();
        // 将当前类 TypeSafetyDependencyLookupDemo 作为配置类（Configuration Class）
        applicationContext.register(TypeSafetyDependencyLookupDemo.class);
        // 启动应用上下文
        applicationContext.refresh();

        // 演示 BeanFactory#getBean 方法的安全性
        displayBeanFactoryGetBean(applicationContext);
        // 演示 ObjectFactory#getObject 方法的安全性
        displayObjectFactoryGetObject(applicationContext);
        // 演示 ObjectProvider#getIfAvaiable 方法的安全性
        displayObjectProviderIfAvailable(applicationContext);

        // 演示 ListableBeanFactory#getBeansOfType 方法的安全性
        displayListableBeanFactoryGetBeansOfType(applicationContext);
        // 演示 ObjectProvider Stream 操作的安全性
        displayObjectProviderStreamOps(applicationContext);

        // 关闭应用上下文
        applicationContext.close();
    }

    private static void displayObjectProviderStreamOps(AnnotationConfigApplicationContext applicationContext) {
        ObjectProvider<User> userObjectProvider = applicationContext.getBeanProvider(User.class);
        printBeansException("displayObjectProviderStreamOps", () -> userObjectProvider.forEach(System.out::println));
    }

    private static void displayListableBeanFactoryGetBeansOfType(ListableBeanFactory beanFactory) {
        printBeansException("displayListableBeanFactoryGetBeansOfType", () -> beanFactory.getBeansOfType(User.class));
    }

    private static void displayObjectProviderIfAvailable(AnnotationConfigApplicationContext applicationContext) {
        ObjectProvider<User> userObjectProvider = applicationContext.getBeanProvider(User.class);
        printBeansException("displayObjectProviderIfAvailable", () -> userObjectProvider.getIfAvailable());
    }

    private static void displayObjectFactoryGetObject(AnnotationConfigApplicationContext applicationContext) {
        // ObjectProvider is ObjectFactory
        ObjectFactory<User> userObjectFactory = applicationContext.getBeanProvider(User.class);
        printBeansException("displayObjectFactoryGetObject", () -> userObjectFactory.getObject());
    }

    public static void displayBeanFactoryGetBean(BeanFactory beanFactory) {
        printBeansException("displayBeanFactoryGetBean", () -> beanFactory.getBean(User.class));
    }

    private static void printBeansException(String source, Runnable runnable) {
        System.err.println("==========================================");
        System.err.println("Source from :" + source);
        try {
            runnable.run();
        } catch (BeansException exception) {
            exception.printStackTrace();
        }
    }

```

6. 内建可查找的依赖

  AbstractApplicationContext 内建可查找的依赖 

| Bean 名称                   | Bean 实例                        | 使用场景                | 备注 |
| --------------------------- | :------------------------------- | ----------------------- | ---- |
| environment                 | Environment 对象                 | 外部化配置以及 Profiles |      |
| systemProperties            | java.util.Properties 对象        | Java 系统属性           |      |
| systemEnvironment           | java.util.Map 对象               | 操作系统环境变量        |      |
| messageSource               | MessageSource 对象               | 国际化文案              |      |
| lifecycleProcessor          | LifecycleProcessor 对象          | Lifecycle Bean 处理器   |      |
| applicationEventMulticaster | ApplicationEventMulticaster 对象 | Spring 事件广播器       |      |
| 注解驱动 Spring 应用上<br />下文内建可查找的依赖 |-----|----|--|
| org.springframework.context.<br />annotation.internal  ConfigurationAnnotationProcessor | ConfigurationClassPostProcessor<br />对象 | 处理 Spring 配置类        | mappeScae激活     |
| ****.internalAutowired<br />AnnotationProcessor | AutowiredAnnotationProcessor对象 | 处理 @Autowired 以及 @Value注解 |  |
| **.internalCommon<br />AnnotationBeanPostProcessor | CommonAnnotation<br />BeanPostProcessor对象 | 条件激活）处理 JSR -250 注解如 @PostConstruct 等 |  |
| internalEventListenerProcessor | EventListenerMethodProcessor对象 | 处理标注 @EventListener 的Spring 事件监听方法 |  |
| internalEventListenerFactory | DefaultEventListenerFactory对象 | @EventListener 事件监听方法适<br />配为 ApplicationListener |  |
| internalPersistenceAnnotationProcessor | PersistenceAnnotationBean<br />PostProcessor 对象 | 条件激活）处理JPA 注解场景 |  |

7. 依赖查找中的异常

   BeansException 子类型 

| 异常类型                        | 触发条件（举例）                                 | 场景举例                                         |
| ------------------------------- | ------------------------------------------------ | ------------------------------------------------ |
| NoSuchBeanDefinitionException   | 当查找 Bean 不存在于 IoC 容器时                  | BeanFactory#getBean<br />ObjectFactory#getObject |
| NoUniqueBeanDefinitionException | 类型依赖查找时，IoC 容器存在多<br />个 Bean 实例 | BeanFactory#getBean(Class)                       |
| BeanInstantiationException      | 当 Bean 所对应的类型非具体类时                   | BeanFactory#getBean                              |
| BeanCreationException           | 当 Bean 初始化过程中时                           | Bean 初始化方法执行异常                          |
| BeanDefinitionStoreException    | 当 BeanDefinition 配置元信息非法                 | XML 配置资源无法打开时                           |

​    

## 第六章 依赖注入

1. 依赖注入的模式和类型

模式:

- 手动模式
  - xml
  - java注解
  - API
- 自动模式 实现官方提供自动关联的方式 按照内建注入的规则
  - autowiring(自动绑定)

类型:

- setter <property name="" ref="" />
- 构造器<constructor-arg name="" ref=""/>
- 字段 @Awtowired User user;
- 方法 @Awtowired public void user(User user){...};
- 接口回调 (内建接口)class MyBean implements BeanFactoryAware { .. }

2. 自动绑定 Autowiring

   优点:

   - 自动装配可以大大地减少属性和构造器参数的指派。
   - 自动装配也可以在解析对象时更新配置

   缺点: 

   - 基础类型的注入无法实现
   - 准确性方便还是差那么点
   - Spring容器生成文档的工具可能会不能使用装配
   - 多个bean的时候,如果没有唯一的bean定义,会抛出异常.或者使用 Primary

   模式:

   | 模式        | 说明                                                         |
   | ----------- | ------------------------------------------------------------ |
   | no          | 默认值，未激活Autowiring,需要手动指定依赖注入对象。          |
   | byName      | 根据被注入属性的名称作为Bean名称进行依赖查找，并将对象设置到该属性。 |
   | byType      | 根据被注入属性的类型作为依赖类型进行查找，并将对象设置到该属性。 |
   | constructor | 特殊byType类型，用于构造器参数。                             |


3. setter注入
  - xml
  - 注解方式
  - API配置信息
```xml
setter 的autowiring和注入
<bean class="com.xs.injection.UserHolder" autowire="byType">
<!--        替换成 autowiring 模式-->
<!--        <property name="user" ref="superUser" />-->
    </bean>
    构造器注入
    <bean class="com.xs.injection.UserHolder" autowire="constructor">
    <!--        替换成 autowiring 模式-->
    <property name="user" ref="superUser" />
    </bean>
```
4. 构造器注入

手动模式:
- xml
- API
- 注解

自动模式:

4. 字段注入
手动方式:
- @Atuowired
- @Resources
- @Injection(可选)
5. 方法注入
 - @Atuowired
 - @Resources
 - @Injection(可选)
 - @Bean 

```java 
 	@Autowired
    private UserHolder userHolder;
    //    static // @Autowired 会忽略掉静态字段

    @Resource
    private UserHolder userHolder2;
    
    @Autowired
    public void init1(UserHolder userHolder) {
        this.userHolder = userHolder;
    }

    @Resource
    public void init2(UserHolder userHolder2) {
        this.userHolder2 = userHolder2;
    }

    @Bean
    public UserHolder userHolder(User user) {
        return new UserHolder(user);
    }
```
6. 接口的回调注入


7. 类型的选择

低依赖:构造器注入 (三个参数以内)
多依赖: setter
便利性:字段注入
声明类:方法注入

8.  基础类型注入
原生类型,boolen char
标量: Number,Boolean,Enum
常规类型: Object,String
Spring 类型: Resources 

9.  注入collection和Map

- 数组类型
- 集合类型
10. 限定注入

- @Qualifier注入(指定名称或id) 
	- @Bean限定注入
	- 分组限定注入
- @Qualifier注入
	- spring cloud @loadBalanced 

11. 延迟注入
 - ObjectFactory 
 	- 单一类型
 	- 集合类型
 - ObjectProvider (推荐)
 	- 单一类型
 	- 集合类型
12. 依赖处理的过程

- 入口 - DefaultListableBeanFactory#resolveDependency


```java
Object resolveDependency(DependencyDescriptor descriptor, @Nullable String requestingBeanName,
			@Nullable Set<String> autowiredBeanNames, @Nullable TypeConverter typeConverter) throws BeansException;


DependencyDescriptor:描述信息
// DependencyDescriptor ->
    // 必须（required=true）
    // 实时注入（eager=true)
    // 通过类型（User.class）
    // 字段名称（"user"）
    // 是否首要（primary = true)
```
- 依赖描述符 - DependencyDescriptor
- 自定绑定候选对象处理器 - AutowireCandidateResolver

DependencyDescriptor

//todo 65


13. AtuoWired注入的规则和原理

- 元信息解析

- 依赖查找

- 依赖注入 ,字段 方法

  //todo 66


13. JSR330@Inject 

spring 的注解,包含了@inject


14. spring如何实现@Resources @EJB等注解

- 注入注解 java.xml.ws.webServiceRef
- javax.ejb.ejb
- java.annotation.Resources 

生命周期的注解

- java.annotation.postConstruct
- java.annotation.PreDestory

15. 自定义注解注入注解

- 自定义注解
- bean 加上static可以提前注入


16. 面试

	1. 多少种注入方式
	- 构造注入
	- setter注入
	- 字段注入
	- 方法注入
	- 接口回调注入
	2. 构造器注入还是setter注入
	- 依赖注入推荐是使用构造器
	- setter注入用于可选依赖
	3. spring依赖的注入的来源
	//todo
	

## 第七章 

1. 依赖查找的来源
 - spring BeanDefinition  <bean  >
 -  @Bean 
 -  BeanDefinitionBuilder
 - 单利对象 API实现
 - 内建的beandefinition

![image-20201117224713834](..\img\spring\image-20201117224713834.png)

 - 内建的单利对象  

![image-20201117224654440](..\img\spring\image-20201117224654440.png)

2.  注入来源
 - spring BeanDefinition  <bean  >
 -  @Bean 
 -  BeanDefinitionBuilder
 - 单利对象 API实现
 - 非spring 容器管理对象

依赖注入会多一个非spring 管理的对象,默认的时候会注入四个对象,
```java

 // 注入在 postProcessProperties 方法执行，早于 setter注入，也早于 @PostConstruct
    @Autowired
    private BeanFactory beanFactory;
    @Autowired
    private ResourceLoader resourceLoader;
    @Autowired
    private ApplicationContext applicationContext;
    @Autowired
    private ApplicationEventPublisher applicationEventPublisher;

beanFactory == applicationContext   false
beanFactory == applicationContext.getBeanFactory()    true
resourceLoader == applicationContext     true
ApplicationEventPublisher == applicationContext     true
```

3.  哪里会管理对象,游离对象(非spring的对象)

![image-20201117224609658](..\img\spring\image-20201117224609658.png)

4.  spring BeanDefinition 注入的顺序实现

//todo
5.  单例对象与普通spring bean的差异

- 外部不同java 对象 不一定pojo
-  SingletonBeanReqistry#reaisterSingleton
-  没有spring 生命周期管理
-  无法延迟初始化bean

可以实现依赖查找和注入
6.  非spring 管理的对象的依赖来源 ResolvableDependency
- 注册 ConfigurableL istableBeanFactory#registerResolvableDependency
- 没有生命周期
- 无法延迟初始化
- 无法通过依赖查找
7.  外部化配置作为依赖来源
- @Value 

8.  面试部分
```
1. 注入和查找的来源是否相同
 不同:查找之力来源与 spring BeanDefinition 及单利对象,为依赖注入还包括 Resolve Dependency 和@value的所有外部化配置
2. 单利对象在ioc启动后注入
可以,

3. spring 注入的来源
Spring BeanDefinition
单例对象
Resolveable  Dependency
@Value的外部化配置 
```
## 第八章 作用域

1. spring bean的作用域

- singleton:默认spring bean作用域下,一个beanFactory有且仅有一个实例
- prototype:每次一来查找和一来注入生成新的bean对象
- request:在spring bean存储在servletRequest上下文中
- session :spring bean的HttpSession中
- application:将spring bean存储在servletContext中


2. singleton 的作用域

在 普通static 中单利对应的classloader

在spring 中,全局的共享的(BeanFactory中)

singleton和prototype可以共存


2. prototype

```java
默认为:SCOPE_SINGLETON
CongfigableBeanFactory.SCOPE_PROTOTYPE
结论一：
Singleton Bean 无论依赖查找还是依赖注入，均为同一个对象
Prototype Bean 无论依赖查找还是依赖注入，均为新生成的对象

结论二：
如果依赖注入集合类型的对象，Singleton Bean 和 Prototype Bean 均会存在一个
Prototype Bean 有别于其他地方的依赖注入 Prototype Bean

结论三：
无论是 Singleton 还是 Prototype Bean 均会执行初始化方法回调  (Prototype 脱离了spring 的管理,不能进行销毁,)
不过仅 Singleton Bean 会执行销毁方法回调

 @Bean
    // 默认 scope 就是 "singleton"
    public static User singletonUser() {
        return createUser();
    }

    @Bean
    @Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
    public static User prototypeUser() {
        return createUser();
    }

    private static User createUser() {
        User user = new User();
        user.setId(System.nanoTime());
        return user;
    }

    @Autowired
    @Qualifier("singletonUser")
    private User singletonUser;

    @Autowired
    @Qualifier("singletonUser")
    private User singletonUser1;

    @Autowired
    @Qualifier("prototypeUser")
    private User prototypeUser;

    @Autowired
    @Qualifier("prototypeUser")
    private User prototypeUser1;

    @Autowired
    @Qualifier("prototypeUser")
    private User prototypeUser2;

    @Autowired
    private Map<String, User> users;
    
     public static void main(String[] args) {

        // 创建 BeanFactory 容器
        AnnotationConfigApplicationContext applicationContext = new AnnotationConfigApplicationContext();
        // 注册 Configuration Class（配置类） -> Spring Bean
        applicationContext.register(BeanScopeDemo.class);
        // 启动 Spring 应用上下文
        applicationContext.refresh();
          scopedBeansByLookup(applicationContext);

        scopedBeansByInjection(applicationContext);

        // 显示地关闭 Spring 应用上下文
        applicationContext.close();
        
        }
        private static void scopedBeansByLookup(AnnotationConfigApplicationContext applicationContext) {

        for (int i = 0; i < 3; i++) {
            // singletonUser 是共享 Bean 对象
            User singletonUser = applicationContext.getBean("singletonUser", User.class);
            System.out.println("singletonUser = " + singletonUser);
            // prototypeUser 是每次依赖查找均生成了新的 Bean 对象
            User prototypeUser = applicationContext.getBean("prototypeUser", User.class);
            System.out.println("prototypeUser = " + prototypeUser);
        }
    }

    private static void scopedBeansByInjection(AnnotationConfigApplicationContext applicationContext) {
        BeanScopeDemo beanScopeDemo = applicationContext.getBean(BeanScopeDemo.class);

        System.out.println("beanScopeDemo.singletonUser = " + beanScopeDemo.singletonUser);
        System.out.println("beanScopeDemo.singletonUser1 = " + beanScopeDemo.singletonUser1);

        System.out.println("beanScopeDemo.prototypeUser = " + beanScopeDemo.prototypeUser);
        System.out.println("beanScopeDemo.prototypeUser1 = " + beanScopeDemo.prototypeUser1);
        System.out.println("beanScopeDemo.prototypeUser2 = " + beanScopeDemo.prototypeUser2);

        System.out.println("beanScopeDemo.users = " + beanScopeDemo.users);
    }

    

```


3. request的bean的作用域

//todo
4. session的作用域

//todo
5. application的作用域


6. 自定义bean的作用域
实现 :org.springframework.beans.factory.config.Scope
//todo
7. spring Cloud RefreshScope的实现
//todo
8.  面试题

```
1.Spring內建的Bean作用域有几种? 
 设计模式方面:singleton和prototype
 web的方式:request session application websocket的方式
 2. singleton bean 是否在一个应用中分是唯一的
 不是.singleton bean在ioc容器(BeanFactory)中是唯一的,一个应用中存在层级的BeanFactory
 静态字段中为static相对于classloader是唯一的
```

## 第九章:

1. bean 的元信息的配置

   1. 面向资源 (xml,properties ,)
   2. 注解
   3. api

   资源解析器,BeanDefinitionReader解析 xml BeanDefinitionParser ,注解AnnotationBeanDefinitionReader

   beanFactory中名称的实现 BeanNameGenerator,注解方式 AnnotationBeanNameGenerator

2. bean的注册

   1. 注册BeanDefinitionRegister 接口

3. BeanDefinition的合并

   1. 父子BeanDefinition合并
      1. 当前BeanDefinition 
      2. 层次级beanDefinition
//todo 
4. spring bean  Class加载
	Classloader
//todo
5. bean的实例化绕了


实例化三段:前阶段, InstantiationAwareBeanPostProcessor#postProcessBeforelnstantiation,实例化前的前置操作

6. 实例化阶段
	1. 传统的实例化,
	2. 依赖注入,构造器方式注入

//cgLib

7. 实例化之后的操作
	1. bean属性赋值的操作(判断是否赋值)

8. 属性赋值前的阶段
	属性赋值前回调.

9. Aware 接口回调.接口回调顺序
	子类的扩展接口,

10. bean的初始化前

bean的初始化前,完成实例化,赋值(赋值前,和赋值后),Bean Aware接口回调 , BeanPostProcessor,
11. bean初始化的阶段
 - @postConstruct 
 - InitializingBean 接口的afterPropertiesSet()
 - 自定义初始化

12. 初始化后阶段

//todo 
13. 初始化完成后


14. 销毁前阶段 和销毁阶段
    DestructionAwareBeanPostProcessortpostProcessBeforeDestruction

  //初始化和销毁的三种方式及相关顺序执行
16. Bean垃圾回收
	1. 关闭spring 容器
	2. 执行Gc
	3. spring Bean 覆盖finalized()回调,(确认一下是否被回调)
17. 相关面试题
```java

1. BeanPostProcessor的使用场景有哪些?
答: BeanPostProcessor提供Spring Bean初始化前和初始化后的生命周期回调，分别对应postProcessBeforelnitialization以及postProcessAfterlnitialization方法，允许对关心的Bean进行扩展,甚至是替换。
其中，ApplicationContext 相关的Aware回调也是基于BeanPostProcessor实现，即ApplicationC ContextAwareProcessor

2.  BeanFactoryPostProcessor 与 BeanPostProcessor 的区别 
答：BeanFactoryPostProcessor 是 Spring BeanFactory  （实际为ConfigurableListableBeanFactory） 的后置处理器，用于扩展BeanFactory，或通过 BeanFactory 进行依赖查找和依赖注入。 
而 BeanPostProcessor 则直接与BeanFactory 关联，属于 N 对 1 的关系。 
加分项：BeanFactoryPostProcessor 必须有 Spring ApplicationContext  
执行，BeanFactory 无法与其直接交互。 

3. BeanFactory 是怎样处理 Bean 生命周期？ 
BeanFactory 的默认实现为 DefaultListableBeanFactory，其中 Bean生命周期与方法映射如下： 
•   BeanDefinition 注册阶段 - registerBeanDefinition 
•   BeanDefinition 合并阶段 - getMergedBeanDefinition 
•   Bean 实例化前阶段 - resolveBeforeInstantiation 
•   Bean 实例化阶段 - createBeanInstance 
•   Bean 初始化后阶段 - populateBean 
•   Bean 属性赋值前阶段 - populateBean 
•   Bean 属性赋值阶段 - populateBean 
•   Bean Aware 接口回调阶段 - initializeBean 
•   Bean 初始化前阶段 - initializeBean 
•   Bean 初始化阶段 - initializeBean 
•   Bean 初始化后阶段 - initializeBean 
•   Bean 初始化完成阶段 - preInstantiateSingletons 
•   Bean 销毁前阶段 - destroyBean 
•   Bean 销毁阶段 - destroyBean 
```

## 第十章 spring配置元信息

1. spring 的配置元信息

-  bean 配置元信息 BeanDefinition,bean的元信息

-  bean的元信息 propertyValue 属性的元信息

-  容器的配置元信息

-  外部化配置 propertySource

-  profile (3.1) 环境配置信息

2. spring Bean 的配置元信息
Bean的配置信心Definition
- GenericBeanDefinition:通用型BeanDefinition
- RootBeanDefinition: 无Parent的BeanDefinition或者合并后的BeanDefinition
- AnnotatedBeanDefinition:注解标注的BeanDefinition

3.spring bean的属性元信息

Bean的属性元信息, PropertyValues
- 可修改的实现 MutablePropertyValues
- 元素成员 PropertyValues
- Bean属性上下问存储 AttributeAccessor
- Bean元信息 BeanMetadataElement

BeanDefinitionBuilder.genericBeanDefinition( xx.class)
4.    xml装载spring bean的元信息

| beans 元素属性              | 默认值         | 使用场景                                                     |
| --------------------------- | -------------- | ------------------------------------------------------------ |
| profile                     | null  （留空） | Spring Profiles 配置值                                       |
| default-lazy-init           | default        | 当 outter beans “default-lazy-init” 属性存在时，继承该值，否则为 “false” |
| default-merge               | default        | 当 outter beans “default-merge” 属性存在时，继承该值，否则为  “false” |
| default-autowire            | default        | 当 outter beans “default-autowire” 属性存在时，继承该值，否则为 “no” |
| default-autowire-candidates | null  （留空） | 默认 Spring Beans 名称 pattern                               |
| default-init-method         | null  （留空） | 默认 Spring Beans 自定义初始化方法                           |
| default-destroy-method      | null  （留空） | 默认 Spring Beans 自定义销毁方法                             |


xml的beans的相关信息

bean的头成对出现, 默认值的呈现

xml的配置元信息:应用上下文

| xml元素                          | 使用场景                                      |
| -------------------------------- | --------------------------------------------- |
| <context:annotation-config />    | 激活 Spring 注解驱动                          |
| <context:component-scan />       | Spring @Component 以及自定义注解扫描          |
| <context:load-time-weaver />     | 激活 Spring LoadTimeWeaver                    |
| <context:mbean-export />         | 暴露 Spring Beans 作为 JMX Beans              |
| <context:mbean-server />         | 将当前平台作为 MBeanServer                    |
| <context:property-placeholder /> | 加载外部化配置资源作为 Spring 属性配置        |
| <context:property-override />    | 利用外部化配置资源覆盖 Spring 属性值          |
| <beans:beans />                  | 单 XML 资源下的多个 Spring Beans 配置         |
| <beans:bean />                   | 单个 Spring Bean 定义（BeanDefinition）配置   |
| <beans:alias />                  | 为 Spring Bean 定义（BeanDefinition）映射别名 |
| <beans:import />                 | 加载外部 Spring XML 配置资源                  |

4.  properties装载spring bean的元信息

| properties属性                          | 使用场景                                      |
| -------------------------------- | --------------------------------------------- |
|  (class)     | Bean 类全称限定名                          |
| (abstract)      |  是否为抽象的 BeanDefinition          |
| (parent)     | 指定 parent BeanDefinition 名称                   |
|  (lazy-init)        |是否为延迟初始化             |
| (ref)        | 引用其他 Bean 的名称                    |
| (scope)        | 设置 Bean 的 scope 属性                     |
| ${n}         | n 表示第 n+1 个构造器参数                    |


```java
# User BeanDefinition 定义
user.(class) =[class名称]

# <property name="id" value="1"/>
user.id = 1

# <property name="name" value="xs-shuai"/>
user.name = xs-shuai

# <property name="city" value="HANGZHOU"/>
user.city = HANGZHOU

# <property name="workCities" value="BEIJING,HANGZHOU"/>
user.workCities = BEIJING,HANGZHOU

# <property name="lifeCities">
## <list>
## <value>BEIJING</value>
## <value>SHANGHAI</value>
##</list>
# </property>
user.lifeCities = BEIJING,SHANGHAI

# <property name="configFileLocation" value="classpath:/META-INF/user-config.properties"/>
user.configFileLocation = classpath:/META-INF/user-config.properties
```

4.  spring的注解装配spring Bean元信息



| spring 注解 | 场景说明 | 起始版本 |
| ----------- | -------- | -------- |
| @Repository | 数据仓储模式注解 |  2.0|
| @Component | 通用组件模式注解 | 2.5|
| @Service | 服务模式注解 | 2.5 |
| @Controller | Web 控制器模式注解 | 2.5 |
| @Configuration | 配置类模式注解 | 3.0 |
| @Bean | 替换 XML 元素 <bean> | 3.0 |
| @DependsOn | 替代 XML 属性 <bean depends-on="..."/>  |  3.0 |
| @Lazy | 替代 XML 属性 <bean lazy-init="truefalses" /> |  |
| @Primary | 替换 XML 元素 <bean primary="true false" /> | |
| @Role | 替换 XML 元素 <bean role="..." /> |  3.1 |
| @Lookup | 替代 XML 属性 <bean lookup-method="...">  | 4.1 |
| @Autowired |  Bean 依赖注入，支持多种依赖查找方式  | 2.5 |
| @Qualifier  | 细粒度的 @Autowired 依赖查找 |  2.5 |
| @Resource |  类似于 @Autowired |  2.5 |
| @Inject  | 类似于 @Autowired   | 2.5 |
| @Profile  | 配置化条件装配 |  3.1 |
| @Conditional  | 编程条件装配  | 4.0 |
| @PostConstruct  | 替换 XML 元素 <bean init-method="..." /> 或InitializingBean  | 2.5 |
| @PreDestroy  | 替换 XML 元素 <bean destroy-method="..." /> 或DisposableBean |  2.5 |

5.  xml的底层实现
XmlBeanDefinitionReader
```
1.解析资源,
2.BeanDefinitionDocumentReader 
- 解析java Dom
- BeanDefinition解析 BeanDefinitionParserDelegate
- BeanDefinition注册 BeanDefinitionRegistry
```

xml,properties的实现

6.  properties的配置源信息的底层实现
PropertiesBeanDefinitionReader
```
资源 
	- 字节流 Resources
	- 字符流 EncodedResources
底层:
	- 存储.java.util.properties
	- BeanDefinition 解析
	- BeanDefinition注册 BeanDefinitionRegister
```
7. 注解的底层实现
AnnotationBeanDefinitionReader
```
资源: java.lang.class
底层:
- 条件评估 CondictionEvaluator
- Bean范围解析 ScopeMetaDataResolver
- BeanDefinition解析 内部API
- BeanDefinition处理 AnnotationConfigUtils.processCommonDefinitionAnnotations
- BeanDefinition注册 BeanDefinitionRegister

```
8.  xml的装载ioc的容器配置源信息

| 命名空间 | 所属模块 | Schema 资源 URL |
| ----------- | -------- | -------- |
| beans   | spring-beans |  https://www.springframework.org/schema/beans/spring-beans.xsd |
| context |     spring-context |  https://www.springframework.org/schema/context/springcontext.xsd |
| aop    | spring-aop | https://www.springframework.org/schema/aop/spring-aop.xsd |
| tx      |  spring-tx |  https://www.springframework.org/schema/tx/spring-tx.xsd |
| util   |  spring-beans |  https://www.springframework.org/schema/util/spring-util.xsd |
| tool |     spring-beans | https://www.springframework.org/schema/tool/spring-tool.xsd |

tx:事务 
9.  注解的ioc的配置信息

| spring 注解 | 场景说明 | 起始版本 |
| ----------- | -------- | -------- |
| @ImportResource | 替换 XML 元素 <import> | 3.0|
| @Import 导入| Configuration Class | 3.0|
| @ComponentScan | 扫描指定 package 下标注 Spring 模式注解的类| 3.1|
| @PropertySource   |  配置属性抽象 PropertySource 注解 |   3.1 |
| @PropertySources|  @PropertySource 集合注解    | 4.0 |

主要是基于反射或者classloader来实现的

10.  外部化配置
11.  yaml格式

12. 面试题

```
1. 常见的xml Schema
2. spring 的配置源信息
- Bean 配置元信息：通过媒介（如 XML、Proeprties 等），解析 BeanDefinition
- IoC 容器配置元信息：通过媒介（如 XML、Proeprties 等），控制 IoC 容器行为，
比如注解驱动、AOP 等
- 外部化配置：通过资源抽象（如 Proeprties、YAML 等），控制 PropertySource
- Spring Profile：通过外部化配置，提供条件分支流程

```
## 第十一章 资源管理

1. 动机

 spring的资源管理强大,扩展复杂,存储方式不统一

接口 :org.springframework.core.io.Resource

```java
public interface Resource extends InputStreamSource {    
    boolean exists();
    default boolean isReadable() { return this.exists();} 
    default boolean isOpen() { return false;} 
    default boolean isFile() {return false;}
    URL getURL() throws IOException;
    URI getURI() throws IOException;
    File getFile() throws IOException; 
  default ReadableByteChannel readableChannel() throws IOException {return Channels.newChannel(this.getInputStream()); }
  long contentLength() throws IOException; 
  long lastModified() throws IOException;
  Resource createRelative(String var1) throws IOException;  
  @Nullable    String getFilename(); 
  String getDescription();}

```

结构图![Resource](../img/spring/Resource.png)

## 第十二章  国际化
1. 国际化的使用场景
 - 普通的国际化文案
 - Bean Validation   校验国际化文案
 - web站点页面渲染
 - web mvc的错误消息提示
2. 国际化接口

- 接口  org.springframework.context.MessageSource
- 概念 :文案模板编码 code ,文件模板参数 args 区域 locale
3. 层次性
- 接口实现 java.util.ResourcesBundle
- properties 资源实现, java.util.PropertiesResourcesBundle
- 例举实现  java.util.ListResourcesBubdle
4. 文本格式化 

核心接口 java.text.messageFormat
5. MessageSource 开箱即用
ResourcesBunde 与MessageFormat 组合
可重载的Properties 与MessageFormat 组合实现

6.  spring boot中的MessageSource

- AbstractApplicationApplication也是 MessageSource的实现
- spring boot 的外部化配置简化了MessageBean 的构建 

7.  面试相关
```java

Spring 国际化接口有哪些？
• 核心接口 - MessageSource
• 层次性接口 - org.springframework.context.HierarchicalMessageSource 


Spring 有哪些 MessageSource 內建实现？
org.springframework.context.support.ResourceBundleMessageSource
• org.springframework.context.support.ReloadableResourceBundleMessageSource
• org.springframework.context.support.StaticMessageSource
• org.springframework.context.support.DelegatingMessageSource

如何实现配置自动更新 MessageSource？
主要技术
• Java NIO 2：java.nio.file.WatchService
• Java Concurrency : java.util.concurrent.ExecutorService
• Spring：org.springframework.context.support.AbstractMessageSource

```
## 第十三章 校验 

1. 使用场景 

- 常规校验(Validator)
- 数据绑定(DataBinder)
- 参数绑定 (WebDataBinder)
- MVC/webflux处理方法参数校验

2. validator

   上下文中只存在一个,

3. Errors错误文案

## 第十四章 数据绑定



1. 数据绑定
2. beanWrapper
3. beans与BeanWrapper的区别
4. 面试题
```
Spring 数据绑定 API 是什么 
- org.springframework.validation.DataBinder

BeanWrapper 与 JavaBeans 之间关系是？
- Spring 底层 JavaBeans 基础设施的中心化接口
```

## 第十五章 类型转换
1. 类型转换的实现


2. 

## 第十六章 泛型



## 第十七章 事件

1. java 中的事件监听编程模型

   设计模式 观察者模式

   - 可观察者对象 消息发送者 java.util.Observeable
   - 观察者 java.util.Observe

   标准化接口,

   - 事件对象java.util.EventObject
   - 事件监听器 java.util.EventListener 

2. 面向接口的事件监听
 //todo

3. 面向注解的监听器
    //todo

4. spring的标准事件
    //todo
    applicationEvent 

5. 基于接口的spring 时间监听器

基于 java.util.EventListener

- 扩展接口 org.springfr amework. context.ApplicationListener
- 设计特点:单一类型事件处理
- 处理方法: onApplicationEvent(ApplicationEvent)
- 事件类型: org.springfr amewor k. context. ApplicationEvent



6. 基于注解的spring事件监听

Spring 的注解 

7. 事件发布
8. spring的内建事件
9. 面试部分
```
Spring同步和异步事件处理的使用场景?
- Spring同步事件-绝大多数Spring使用场景，如ContextRefreshedEvent
- Spring异步事件-主要@EventListener与@Asyc配合,实现异步处理，不阻塞主线程，比如长时间的数据计算任务等。不要轻易调整SimpleApplicationEventMulticaster中关联的taskExecutor对象，除非使用者非常了解Spring事件机制，否则容易出现异常行为。
```
## 第十八章 注解

1. 注解的模式分类

//todo
2. 注解编程模型

- 元注解
- spring 注解
- spring 组合注解
- spring 注解属性别名和覆盖
3. 元注解 
4. spring 的模式注解
@component  与xml中的<context:component-scan /> 相似
派生 :  多层次的派生
5. 组合注解

多个注解的组合

6. 注解的别名

@Aliasforr

7. Enable 模块驱动
8. 条件注解
9. 面试

```
spring 的模式注解
@org.springframework.stereotype.Component
@org.springframework.stereotype.Repository
@org.springframework.stereotype.Service
@org.springframework.stereotype.Controller
@org.springframework.context.annotation.Configuration
```



## 第十九章 抽象

1. Environment接口的使用场景

- 属性的占位符
- 用于spring 的配置类型
- 用于存储spring 配置属性源
- 用于profile状态的维护

2. 占位符
3. 条件配置 Spring Profiles

在spring 中的 --spring.profiles.active 可以切换

4. spring 4中重构
5. 注入Environment
6. @Value 的实现

```java
org.springframework.beans.factory.annotation.AutowiredAnnotationBeanPostProcessor
```

7. String类型的转换
8. @Value 的应用
9. 配置属性源

10. 面试

    ```
    spring Environment的接口
    profileSourece的优先级
    ```

## 第二十章 spring 应用上下文的准备阶段



```java
public void refresh() throws BeansException, IllegalStateException {
		synchronized (this.startupShutdownMonitor) {
			//1. 准备阶段 校验环境 验证环境中的必要属性
			prepareRefresh();

			//2. 创建阶段 bean   
            //   刷新 bean -> 创建Bean工厂 ->加载bean 定义:读取reader -> 装载bean (解析xml,) -> 注册所有的Bean 定义 -> 解析bean 
			ConfigurableListableBeanFactory beanFactory = obtainFreshBeanFactory();

			//3. 准备阶段 配置Bean  配置注册单例的bean
			prepareBeanFactory(beanFactory);

			try {
				//4. BeanFactory后置阶段   由子类进行覆盖
				postProcessBeanFactory(beanFactory);

				// 5. 调用BeanFactoryPostProcessor或BeanDefinitionRegistry后置处理方法
               	//  注册LoadTimeWeaverAwareProcessor对象
				invokeBeanFactoryPostProcessors(beanFactory);

				// 6. BeanFatory 处理 
				registerBeanPostProcessors(beanFactory);

				// 7. 初始化内建Bean MessageSource  提前准备 或者委派父类 
				initMessageSource();

				// 8. 事件发布器 
				initApplicationEventMulticaster();

				// 9. 上下文的刷新阶段
				onRefresh();

				// 10. 事件监听器
				registerListeners();

				// 11. 初始化完成
				finishBeanFactoryInitialization(beanFactory);

				// Last step: publish corresponding event.
				finishRefresh();
			}

			catch (BeansException ex) {
				if (logger.isWarnEnabled()) {
					logger.warn("Exception encountered during context initialization - " +
							"cancelling refresh attempt: " + ex);
				}

				destroyBeans();

			
				cancelRefresh(ex);

			
				throw ex;
			}

			finally {
			
				resetCommonCaches();
			}
		}
	}
```



1. 启动的准备阶段   prePareRefresh

```java
protected void prepareRefresh() {
		// 1.记录启动时间
		this.startupDate = System.currentTimeMillis();
    //2. 状态表示符
		this.closed.set(false);
		this.active.set(true);
		if (logger.isDebugEnabled()) {
			if (logger.isTraceEnabled()) {
				logger.trace("Refreshing " + this);
			}
			else {
				logger.debug("Refreshing " + getDisplayName());
			}
		}
    //初始化 PropertySources
		initPropertySources();
    //校验environment中的属性
		getEnvironment().validateRequiredProperties();
		
		if (this.earlyApplicationListeners == null) {
			this.earlyApplicationListeners = new LinkedHashSet<>(this.applicationListeners);
		}
		else {
			//初始化时间监听器集合 
			this.applicationListeners.clear();
			this.applicationListeners.addAll(this.earlyApplicationListeners);
		}
	//初始化事件集合
		this.earlyApplicationEvents = new LinkedHashSet<>();
	}
```

2. BeanFactory创建阶段 obtainFreshBeanFactory()

   ```java
   refreshBeanFactory();
   getBeanFactory();
   ```

```java
protected final void refreshBeanFactory() throws BeansException {
    //1. 销毁或关闭BeanFactory 在存在的情况下
		if (hasBeanFactory()) {
			destroyBeans();
			closeBeanFactory();
		}
		try {
            //创建BeanFactory    这里值的关注一下 
            //设置是否允许BeanDefinition的重复定义 customizeBeanFactory(DefaultListableBea nFactory)
            //设置是否允许循环引用(依赖)
			DefaultListableBeanFactory beanFactory = createBeanFactory();
            
			beanFactory.setSerializationId(getId());
            
			customizeBeanFactory(beanFactory);
            //xml的加载方式和注解的加载方式不同
			loadBeanDefinitions(beanFactory);
            //关联到上下文中
			synchronized (this.beanFactoryMonitor) {
				this.beanFactory = beanFactory;
			}
		}
		catch (IOException ex) {
			throw new ApplicationContextException("I/O error parsing bean definition source for " + getDisplayName(), ex);
		}
	}
//返回 getBeanFactory();  
```

3. 准备阶段

   ```java
   protected void prepareBeanFactory(ConfigurableListableBeanFactory beanFactory) {
   		//1. 关联classloader ,外部化的 需要使用class 来关联,
   		beanFactory.setBeanClassLoader(getClassLoader());
       //2. 设置Bean表达式处理器
   		beanFactory.setBeanExpressionResolver(new                 StandardBeanExpressionResolver(beanFactory.getBeanClassLoader()));
       //添加 PropertyEditorRegistrar实现  
   		beanFactory.addPropertyEditorRegistrar(new ResourceEditorRegistrar(this, getEnvironment()));
   
   		// 添加Aware回调接口 BeanPostProcessor 实现 
   		beanFactory.addBeanPostProcessor(new ApplicationContextAwareProcessor(this));
       //忽略Aware 回调接口作为依赖注入接口
   		beanFactory.ignoreDependencyInterface(EnvironmentAware.class);
   		beanFactory.ignoreDependencyInterface(EmbeddedValueResolverAware.class);
   		beanFactory.ignoreDependencyInterface(ResourceLoaderAware.class);
   		beanFactory.ignoreDependencyInterface(ApplicationEventPublisherAware.class);
   		beanFactory.ignoreDependencyInterface(MessageSourceAware.class);
   		beanFactory.ignoreDependencyInterface(ApplicationContextAware.class);
   
   	//注册 BeanFactory  ResourceLoader ApplicationEventPublisher ApplicationContext
   		beanFactory.registerResolvableDependency(BeanFactory.class, beanFactory);
   		beanFactory.registerResolvableDependency(ResourceLoader.class, this);
   		beanFactory.registerResolvableDependency(ApplicationEventPublisher.class, this);
   		beanFactory.registerResolvableDependency(ApplicationContext.class, this);
   
   	// 注册 ApplicationListenerDetector  可以实现依赖查找
   		beanFactory.addBeanPostProcessor(new ApplicationListenerDetector(this));
   
   		// 注册 LoadTimeWeaverAwareProcessor  AOP相关
   		if (beanFactory.containsBean(LOAD_TIME_WEAVER_BEAN_NAME)) {
   			beanFactory.addBeanPostProcessor(new LoadTimeWeaverAwareProcessor(beanFactory));
   			beanFactory.setTempClassLoader(new ContextTypeMatchClassLoader(beanFactory.getBeanClassLoader()));
   		}
       // 注册 单例对象  Environment SystemProperties 和os 环境变量 
   		if (!beanFactory.containsLocalBean(ENVIRONMENT_BEAN_NAME)) {
   			beanFactory.registerSingleton(ENVIRONMENT_BEAN_NAME, getEnvironment());
   		}
   		if (!beanFactory.containsLocalBean(SYSTEM_PROPERTIES_BEAN_NAME)) {
   			beanFactory.registerSingleton(SYSTEM_PROPERTIES_BEAN_NAME, getEnvironment().getSystemProperties());
   		}
   		if (!beanFactory.containsLocalBean(SYSTEM_ENVIRONMENT_BEAN_NAME)) {
   			beanFactory.registerSingleton(SYSTEM_ENVIRONMENT_BEAN_NAME, getEnvironment().getSystemEnvironment());
   		}
   	}
   ```

   4. BeanFactory的后置处理

   ```java
   //4. BeanFactory后置阶段   由子类进行覆盖
   postProcessBeanFactory(beanFactory);
   // 5. 调用BeanFactoryPostProcessor或BeanDefinitionRegistry后置处理方法
   //  注册LoadTimeWeaverAwareProcessor对象 组合的方式 
   invokeBeanFactoryPostProcessors(beanFactory);
   
   --------------------------------------
       
       protected void invokeBeanFactoryPostProcessors(ConfigurableListableBeanFactory beanFactory) {
   // 代理的方式
       PostProcessorRegistrationDelegate.invokeBeanFactoryPostProcessors(beanFactory, getBeanFactoryPostProcessors());
   
   		// Detect a LoadTimeWeaver and prepare for weaving, if found in the meantime
   		// (e.g. through an @Bean method registered by ConfigurationClassPostProcessor)
   		if (beanFactory.getTempClassLoader() == null && beanFactory.containsBean(LOAD_TIME_WEAVER_BEAN_NAME)) {
   			beanFactory.addBeanPostProcessor(new LoadTimeWeaverAwareProcessor(beanFactory));
   			beanFactory.setTempClassLoader(new ContextTypeMatchClassLoader(beanFactory.getBeanClassLoader()));
   		}
   	}
        
   ```

   

   4. BeanFactory 注册BeanProcess阶段 

      ```java
      public static void registerBeanPostProcessors(
      			ConfigurableListableBeanFactory beanFactory, AbstractApplicationContext applicationContext) {
      //
      		String[] postProcessorNames = beanFactory.getBeanNamesForType(BeanPostProcessor.class, true, false);
      
      		// Register BeanPostProcessorChecker that logs an info message when
      		// a bean is created during BeanPostProcessor instantiation, i.e. when
      		// a bean is not eligible for getting processed by all BeanPostProcessors.
      		int beanProcessorTargetCount = beanFactory.getBeanPostProcessorCount() + 1 + postProcessorNames.length;
      		beanFactory.addBeanPostProcessor(new BeanPostProcessorChecker(beanFactory, beanProcessorTargetCount));
      
      		//优先的 
      		List<BeanPostProcessor> priorityOrderedPostProcessors = new ArrayList<>();
      		List<BeanPostProcessor> internalPostProcessors = new ArrayList<>();
          //标记了的为一个list
      		List<String> orderedPostProcessorNames = new ArrayList<>();
      		List<String> nonOrderedPostProcessorNames = new ArrayList<>();
      		for (String ppName : postProcessorNames) {
      			if (beanFactory.isTypeMatch(ppName, PriorityOrdered.class)) {
      				BeanPostProcessor pp = beanFactory.getBean(ppName, BeanPostProcessor.class);
      				priorityOrderedPostProcessors.add(pp);
      				if (pp instanceof MergedBeanDefinitionPostProcessor) {
      					internalPostProcessors.add(pp);
      				}
      			}
      			else if (beanFactory.isTypeMatch(ppName, Ordered.class)) {
                      //优先初始化
      				orderedPostProcessorNames.add(ppName);
      			}
      			else {
      				nonOrderedPostProcessorNames.add(ppName);
      			}
      		}
      
      		// First, register the BeanPostProcessors that implement PriorityOrdered.
      		sortPostProcessors(priorityOrderedPostProcessors, beanFactory);
      		registerBeanPostProcessors(beanFactory, priorityOrderedPostProcessors);
      
      		// Next, register the BeanPostProcessors that implement Ordered.
      		List<BeanPostProcessor> orderedPostProcessors = new ArrayList<>(orderedPostProcessorNames.size());
      		for (String ppName : orderedPostProcessorNames) {
      			BeanPostProcessor pp = beanFactory.getBean(ppName, BeanPostProcessor.class);
      			orderedPostProcessors.add(pp);
      			if (pp instanceof MergedBeanDefinitionPostProcessor) {
      				internalPostProcessors.add(pp);
      			}
      		}
      		sortPostProcessors(orderedPostProcessors, beanFactory);
      		registerBeanPostProcessors(beanFactory, orderedPostProcessors);
      
      		// Now, register all regular BeanPostProcessors.
      		List<BeanPostProcessor> nonOrderedPostProcessors = new ArrayList<>(nonOrderedPostProcessorNames.size());
      		for (String ppName : nonOrderedPostProcessorNames) {
      			BeanPostProcessor pp = beanFactory.getBean(ppName, BeanPostProcessor.class);
      			nonOrderedPostProcessors.add(pp);
      			if (pp instanceof MergedBeanDefinitionPostProcessor) {
      				internalPostProcessors.add(pp);
      			}
      		}
      		registerBeanPostProcessors(beanFactory, nonOrderedPostProcessors);
      
      		// Finally, re-register all internal BeanPostProcessors.
      		sortPostProcessors(internalPostProcessors, beanFactory);
      		registerBeanPostProcessors(beanFactory, internalPostProcessors);
      
      		// Re-register post-processor for detecting inner beans as ApplicationListeners,
      		// moving it to the end of the processor chain (for picking up proxies etc).
      		beanFactory.addBeanPostProcessor(new ApplicationListenerDetector(applicationContext));
      	}
      ```

      9. 上下文的刷新阶段 onRefresh

      ```
      子类的实现 
      ```

      

      个人补充

      1. Resource 接口 用于查找BeanDefinition
      2. 载入过程, 
      3. BeanDefinitionRegistry望ioc容器中注入,

      > 依赖注入一般发生在应用第一次通过getBean向容器索取Bean的时候。
      >
      > 如果定义了 lazyinit 在IoC容器初始化时就预先完成了

      application的实现 FileSystemXmlApplicationContext、ClassPathXmlApplicationContext以及XmlWebApplicationContext

      

      

      ![spring流程](../img/spring/spring流程.jpg)
      
      
      
      ## IOC todo



```java 
//todo
1.DefaultListableBeanFactory   相关的实现
2.Resolvable Dependency 是什么样的存在
3.ioc的依赖查找过程, 与注入的区别
4.层次级的BeanFactory
5.BeanDefinition合并
6.AbstractAutowireCapableBeanFactory 创建bean,流程?
7.实例化的流程,容器扫描到所有的bean对象,实例化成为一个集合,再依赖关系完成注入(纯属猜测,验证)
8.实例化各流程中监听实现方式,
9.相关注解
10.Aware回调
11. PriorityOrdered 
12.refresh() 启动过程,

```



# AOP

## 第一章 简介

> AOP的增强功能,Spring集成了AspectJ作为AOP的一个特定实现,同时还在JVM动态代理/CGLIB的基础上，实现了一个AOP框架，

基础（base）:可以视为待增强对象或者说目标对象；  

切面（aspect）:通常包含对于基础的增强应用；

配置（configuration) : 可以看成是一种编织，通过在AOP体系中提供这个配置环境，























































