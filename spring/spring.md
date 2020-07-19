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
## 自动装配`

- xml配置 :default-autowire="byType"( )byName (与set方法名称相关,)
- 单独的bean 指定装配 autowire
- @Component @Service @Controller (@Service @Controller .....未来可能有不同的方式)
- @Autowire (使用的bytype注入的方式,bytype没找到 使用byname 属性名称,否则报错)  
- @Resource (byName 属性名称,可以自己指定 )

优点:
- 减少配置,
缺点:

## 懒加载

xml中 lazy

## 作用域

默认是single(单例模式)   proptotype(多)
Singleton Beans with Prototype-bean Dependencies:意思是在Singleton 当中引用了一个Prototype的bean的时候引发的问题, 实现ApplicationContext接口 重写方法 侵入性太强  或者@lookup 在属性的get方法 调用的时候get方法调用
```java
    @Lookup("{name}")
    protected abstract Command createCommand();
```
## 生命周期 的回调
1、 @PostConstruct   @PreDestroy//注解
2、afterPropertiesSet() as defined by the InitializingBean callback interface //实现接口
```java
public class AnotherExampleBean implements InitializingBean {
    @Override
    public void afterPropertiesSet() {
        // do some initialization work
    }
}
public class AnotherExampleBean implements DisposableBean {

    @Override
    public void destroy() {
        // do some destruction work (like releasing pooled connections)
    }
}

```
3、A custom configured init() method // 默认方法
```xml
<bean id="exampleInitBean" class="examples.ExampleBean" init-method="init"  destroy-method="cleanup"/>
```


> 使用spring-context-index 编译会快一点.提前创建索引

## @profile
环境
注解
```xml
<beans  profile="">
```
注解 类上或bean上单独加

```java
AnnotationConfigApplicationContext ctx= new AnnotationConfigApplicationContext();
ctx.getEvironment().setActiveProfile("");

```


> 循环依赖 single是可以加入的, Prototype 不能使用,报错的

# AOP

## 自定义注解 

**元注解**
//todo 

## AOP
aop:与OOP对比，面向切面，传统的OOP开发中的代码逻辑是自上而下的，而这些过程会产生一些横切性问题，这些横切性的问题和我们的主业务逻辑关系不大，这些横切性问题不会影响到主逻辑实现的，但是会散落到代码的各个部分，难以维护。AOP是处理一些横切性问题，AOP的编程思想就是把这些问题和主业务逻辑分开，达到与主业务逻辑解耦的目的。使代码的重用性和开发效率更高。
场景:
1. 日志记录
2. 权限验证
3. 效率检查
4. 事务管理
5. exception

**(切面)Aspect**: 一定要给spring去管理  抽象  aspectj->类 

**join Point 链接点**: 连接点  目标对象中的方法 ---------------->    记录我的理解：JoinPoint是要关注和增强的方法，也就是我们要作用的点）

**pointcut切点**: 表示连接点的集合  ------------------->  表(我的理解：PointCut是JoinPoint的谓语，这是一个动作，主要是告诉通知连接点在哪里，切点表达式决定 JoinPoint 的数量）
**Weaving** :把代理逻辑加入到目标对象上的过程叫做织入
**target** 目标对象 原始对象
**aop Proxy** 代理对象  包含了原始对象的代码和增加后的代码的那个对象

**advice**: 通知    (位置 + logic)

###  AOP 代理
标准的动态代理
AspectJ: 切面编程的框架,spring AOP借用AspectJ的语法,但是基础还是Spring
使用
@EnableAspectJAutoProxy

@Pointcut("execution(* com.xs.aop1.dao.*.*(..))")//定位到方法
@Pointcut("within(com.xs.aop1.dao.*)") //定位到类
@Pointcut("args(java.lang.String)")//参数类型
@Pointcut("@annotation(com.xs.aop1.annotation.Xs)") //的方法注解
@Pointcut("this(com.xs.aop1.dao.Dao)") // 当前代理对象
@Pointcut("target(com.xs.aop1.dao.Dao)")//目标对象
//todo 代理模式

> jdk 动态代理只能接口,已经继承Proxy


@AspectJ support
```java
@Component
@Aspect
public class XsAspectJ {

    /**
     * 切点
     * (修饰符? 返回类型,  方法全路径 (参数)
     *
     */
    @Pointcut("execution(* com.xs.aop1.dao.*.*(..))")
     public void pointcutExecution(){

     }

    /***
     * 只能定位到类
     */
    @Pointcut("within(com.xs.aop1.dao.*)")
    public void pointcutWithin(){

    }
    /***
     * 定义参数类型
     */
    @Pointcut("args(java.lang.String)")
    public void pointcutArgs(){

    }
    /***
     * 注解的方法
     */
    @Pointcut("@annotation(com.xs.aop1.annotation.Xs)")
    public void pointcutAnnotation(){

    }
    /***
     * 注解的方法
     */
    @Pointcut("this(com.xs.aop1.dao.Dao)")
    public void pointcutThis(){

    }
    /***
     * 
     */
    @Pointcut("target(com.xs.aop1.dao.Dao)")
    public void pointcutTarget(){

    }
    /**
     * 通知 在之前通知
     */
     @Before("pointcutTarget()")
     public void before(){
         System.out.println("before");
     }

}
```
//todo this target 区别?


### 通知
前置 @Befor
后置 @After
环绕通知 @Around  ProceedingJoinPoint( 当前的连接点,处理为代理对象  proceed方法执行 )

>Proceedingjoinpoint 和JoinPoint的区别:
Proceedingjoinpoint 继承了JoinPoint,proceed()这个是aop代理链执行的方法。并扩充实现了proceed()方法，用于继续执行连接点。JoinPoint仅能获取相关参数，无法执行连接点。
JoinPoint的方法
1.java.lang.Object[] getArgs()：获取连接点方法运行时的入参列表； 
2.Signature getSignature() ：获取连接点的方法签名对象； 
3.java.lang.Object getTarget() ：获取连接点所在的目标对象； 
4.java.lang.Object getThis() ：获取代理对象本身；
proceed()有重载,有个带参数的方法,可以修改目标方法的的参数

//  todo @DeclareParents 

切面是单例的

Introductions
perthis //todo

**xml**
```xml
<aop:config>
	

</aop:config>


```




# 动态代理

增强一个对象的功能

代理对象(增强后的对象)与目标对象(被加强的对象)只是相对的,


## 静态代理

### 继承
代理对象继承目标对象,重写加强的方法,

### 聚合
目标对象和代理对象实现同一个接口,代理对象包含目标对象, 


> 产生类爆炸(继承多 聚合稍微少一点)  增强的过程容易创建类
> 装饰者模式 构造方法传入


## 动态代理 

不需要手动创建类文件,通过反射生成类文件,第三方编译,生成class文件,使用URLclassLoader(生成的;类文件不在项目中),加载到jvm,然后实例化

proxy
.java ->.class->object

//todo 手写

缺点:
- 生成文件
- 编译文件
- 需要urlClassloader

>判断对象是否相同,判断类加载是否想通过




## JDK代理

// todo 手写模拟


```java

    public static void main(String[] args) {
        Dao proxyInstance = (Dao) Proxy.newProxyInstance(Test.class.getClassLoader(), new Class[]{Dao.class}, new MyInvocationHandler(new IndexDao()));
        proxyInstance.query();
        proxyInstance.query("ssss");

    }
```
接口
```java
public interface Dao {


    void query();
    void query(String s);

}

```
实现忽略

handler
```java
public class MyInvocationHandler  implements InvocationHandler {

    Object target;

    public MyInvocationHandler(Object target) {
        this.target = target;
    }

    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        //todo 处理的业务
        return method.invoke(target,args);
    }
}

```

>通过接口反射得到字节码
>把字节码转为class(底层是native方法  openJDK c++ )

asm 操作字节码的源框架,cglib基于asm

# spring源码部分

1. 模拟spring 注解方式

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<beans>
    <bean id="indexDao" class="com.xs.spring.dao.IndexDaoImpl"></bean>

    <bean id="indexService" class="com.xs.spring.service.IndexServiceImpl">
        <property name="indexDao" ref="indexDao"></property>
    </bean>
</beans>
```
dao
```java
public interface IndexDao {

    void query();

    /***
     *
     * @param s
     */
    void query(String s);

}
public class IndexDaoImpl  implements IndexDao {


    public void query() {
        System.out.println("query>>>>>>>>>>>>>");
    }

    public void query(String s) {
        System.out.println("query String>>>>>>>>>>>>>");
    }
}

```
service
```java
public interface IndexService {
    String query();
}

public class IndexServiceImpl  implements IndexService{

    IndexDao indexDao;
    public String query() {
        System.out.println("service...................");
         indexDao.query();
         return "";
    }

    public void setIndexDao(IndexDao indexDao) {
        this.indexDao = indexDao;
    }
}
```
beanFactory
```java
public class BeanFactory {


    Map<String,Object> map= new HashMap<String,Object>();
    public BeanFactory(String xml) {
        parseXml(xml);
        System.out.println(map);
    }

   public void parseXml(String xml)  {

       File file = new File(this.getClass().getResource("/").getPath()+"//"+xml);
       SAXReader reader = new SAXReader();

       try {

           boolean flag = false;
           Document document = reader.read(file);
           Element rootElement = document.getRootElement();
           List elementsChild = rootElement.elements();

           Attribute attribute = rootElement.attribute("default-autowire");
           if (attribute !=null){
               flag = true;
           }

           Iterator<Element> iterator = elementsChild.iterator();
           for (;iterator.hasNext();) {

               /**
                * 实例化
                */
               Element elementFirst = iterator.next();
               Attribute attributeId = elementFirst.attribute("id");
               String beanName = attributeId.getValue();

               Attribute attributeClass = elementFirst.attribute("class");
               String className = attributeClass.getValue();
               Class<?> clazz = Class.forName(className);

               /**
                * 维护依赖关系
                * 判断是否含有property  是否注入
                */

               Object object =null;

               Iterator<Element> iteratorSecond = elementFirst.elementIterator();
               for (;iteratorSecond.hasNext();) {

                   Element second = iteratorSecond.next();
                   if(second.getName().equals("property")){
                       //得到name
                       //直接new
                      object = clazz.newInstance();
                       Attribute ref = second.attribute("ref");
                       String refValue = ref.getValue();
                       Object injectObject = map.get(refValue);

                       Attribute name = second.attribute("name");
                       String nameValue = name.getValue();
                       Field field = clazz.getDeclaredField(nameValue);
                       field.setAccessible(true);
                       field.set(object,injectObject);
                   }else {
                       //特殊的构造方法

                       Attribute ref = second.attribute("ref");
                       String refValue = ref.getValue();
                       Object injectObject = map.get(refValue);

                       Class<?> injectObjectClass = injectObject.getClass();
                       //获得的是接口
                       Constructor<?> constructor = clazz.getConstructor(injectObjectClass.getInterfaces()[0]);
                       object = constructor.newInstance(injectObject);

                   }

               }
               //自动装配  如果property装配了,自动装配就不会装配了
               if (object == null) {
                   if (flag) {
                       if (attribute.getValue().equals("byType")) {
                           //判断是否有依赖
                           Field[] fields = clazz.getDeclaredFields();
                           for (Field field : fields) {
                               //属性的类型,  IndexDao
                               Class<?> injectClassType = field.getType();
                               //遍历map中的对象类型  判断类型相同,那么就注入进来
                               int count = 0;
                               Object injectionObject = null;
                               for (String s : map.keySet()) {
                                   Class<?> temp = map.get(s).getClass().getInterfaces()[0];
                                   if (temp.getName().equals(injectClassType.getName())) {
                                       injectionObject = map.get(s);
                                       count++;
                                   }

                               }
                               if (count > 1) {
                                   throw new RuntimeException("只需要一个对象,但是找到了两个");
                               } else {
                                   object = clazz.newInstance();
                                   field.setAccessible(true);
                                   field.set(object, injectionObject);
                               }
                           }
                       }
                   }
               }
               if (object == null){
                   object = clazz.newInstance();
               }
               map.put(beanName,object);
           }


       } catch (DocumentException e) {
           e.printStackTrace();
       } catch (ClassNotFoundException e) {
           e.printStackTrace();
       } catch (IllegalAccessException e) {
           e.printStackTrace();
       } catch (InstantiationException e) {
           e.printStackTrace();
       }
       catch (NoSuchFieldException e) {
           e.printStackTrace();
       } catch (NoSuchMethodException e) {
           e.printStackTrace();
       } catch (InvocationTargetException e) {
           e.printStackTrace();
       }
   }

   public  Object getBean(String bean){
        return map.get(bean);
   }
}


```
```java
public class Test {
    public static void main(String[] args) {
        BeanFactory beanFactory= new BeanFactory("spring.xml");
        IndexService service =(IndexService)beanFactory.getBean("indexService");
        service.query();
    }
}

```




**spring 中factoryBean 和 BeanFactory**
BeanFactory:BeanFactory是一个接口，它是Spring中工厂的顶层规范
factoryBean: Bean 它是一个能生产或修饰对象生成的工厂Bean (经典sessionFactoryBean,处理复杂的配置 ) 受spring管理的对象,
>getObject('name')返回工厂中的实例  
getObject('&name')返回工厂本身的实例 本身也是一个bean.也是收spring管理的对象


## 注解方式
初始化环境:把spring管理的对象进行实例化 

classpathXmlApplicationContext(xml 定义并扫描)
AnnotationConfigApplicationContext(包含声明和注册) 使用register也可以注入进去,然后refresh

```java

@Retention(RetentionPolicy.RUNTIME)
public @interface Xs {
    String value()default "xs-shuai.com";
}

```
业务部分
```java
public interface IndexService {

    /***
     * 测试接口
     * @return
     */
    String query();
}
@Xs
public class IndexServiceImpl  implements IndexService{

    public String query() {
        System.out.println("query");
        return "query";
    }
}
```
AnnotationConfigApplicationContext 
```java
public class AnnotationConfigApplicationContext {

    /****
     * 读取target后的class ,class.forName() 引入进来
     * @param basePackage
     */
    public void scan(String basePackage){
        String rootPath = this.getClass().getResource("/").getPath();
        String basePackagePath = basePackage.replaceAll("\\.","\\\\");
        File file = new File(rootPath + "\\" + basePackagePath);
        String[] names = file.list();
        for (String name : names) {
            name = name.replaceAll(".class", "");
            try {
                Class<?> aClass = Class.forName(basePackage + "." + name);
                //判断是否包含注解
                if (aClass.isAnnotationPresent(Xs.class)){
                    Xs xs = aClass.getAnnotation(Xs.class);
                    System.out.println(xs.value());
                    System.out.println(aClass.newInstance());
                }
            } catch (ClassNotFoundException e) {
                e.printStackTrace();
            } catch (IllegalAccessException e) {
                e.printStackTrace();
            } catch (InstantiationException e) {
                e.printStackTrace();
            }
        }


    }
}
```
Test
```java
public class Test {
    public static void main(String[] args) {
        AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext();
        context.scan("com.xs.spring.service");
    }
}

```
## 源码部分





```java

AnnotationConfigApplicationContext //把Spring 所有的前提环境准备 
	1.constructor this 定义读取器(AnnotatedBeanDefinitionReader),扫描器(ClassPathBeanDefinitionScanner)
	2.register(配置类); 注册配置 也可注册单个bean 一个注解类
	3.refresh 初始化
BeanDefinition  描述了spring 中的bean的一个接口 
getDescription() //todo

BeanDefinitionHolder =>  map结构


六个类 

后置处理器




```

![image0](img\spring\A.jpg)
调用过程

```
//实例化一个工厂 DefaultListableBeanFactory
org.springframework.context.support.GenericApplicationContext->GenericApplicationContext()
	1.实例化一个AnnotatedBeanDefinitionReader
	2.ClassPathBeanDefinitionScanner 扫描器,扫描类,转为 BeanDefinitionHolder
AnnotatedBeanDefinitionReader()
委托与
org.springframework.context.annotation.AnnotationConfigUtils#registerAnnotationConfigProcessors(BeanDefinitionRegistry)		
		1.添加AnnotationAwareOrderComparator类对象,主要用于排序
		2. ContextAnnotationAutowireCandidateResolveer
		3. 往BeanDefinitionMa注册一个ConfigurationClassProcessor 
		4. RequiredAnnotationBeanPostProcessor
org.springframework.context.annotation.AnnotationConfigUtils#registerAnnotationConfigProcessors(BeanDefinitionRegistry,Object) 
		往BeanDefinitionHolder中注入


 

	// 向BeanFactory中注册5个基础的BeanDefinition
		// 1.ConfigurationClassPostProcessor
		// 2.AutowiredAnnotationBeanPostProcessor
		// 3.CommonAnnotationBeanPostProcessor
		// 4.EventListenerMethodProcessor
		// 5.DefaultEventListenerFactory
```


















