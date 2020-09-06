# Spring

IOC,AOP,jdbc,orm,jmx.事务,webserver ,mvc,websocket,

# IOC

注入方式
1. 构造方法
2. 属性注入
3. setter方法

配置方式

- xml
- java中显示的配置
- 隐式的bean发现机制,和自动配置(atuowiring和component scanning)

**反射 **
geConstructor()//获得构造方法数组 
getDeclaredMethods();//方法数组
getDeclaredFeilds()//获得参数



**类装载器 classloader**
1. 装载:查找导入class文件
2. 链接:
  - 校验: 载入class文件的正确性
  - 准备:类的静态变量分配内存空间
  - 解析:符号引用为直接引用
3. 初始化:静态变量,代码块进行初始化工作

**资源访问**
spring设计了Resource接口提供底层的数据访问的能力

**容器:**

@lazy 懒加载支持扫描注解,以及autowire

## beanFactory 与ApplicationContext

Bean是一个接口,BeanFactory 管理不同java对象 也叫IOC容器 
ApplicationContext 为Spring容器 

### BeanFactory 介绍
子类 ListableBeanFactory :容器中bean的基本信息,
HierarchicalBeanFactory 父子级来拿IOC容器,子容器通过接口访问父级容器

//todo
......

**初始化BeanFactory**

1. 装载配置信息
2. getBean( beanName); 获得bean 单例状态下,第一次获取bean,BeanFactory会缓存到 基于HashMap的实现 


### ApplicationContext
ClassPathXmlApplicationContext (类路径)和FileSystemXmlPathApplicationContext(文件路径)

// todo ApplicationContext的类继承体系


> BeanFactory初始化时,为初始化bean,
> ApplicationContext初始化时:初始化上下文时就初始化完成所有的单例的bean

### webApplicationContext

//todo 

## bean的生命周期

![img](..\img\spring\1619194-62180c84e19c851d.png)

（1），当调用者通过getBean(beanName) 请求某一个Bean 时，如果容器注册了 org.springframework.beans.factory.config.InstantiationAwareBeanPostProcessor 接口，则在实例化Bean 之前，将调用 postProcessBeforeInstantiation（）方法
 （2），根据配置情况调用Bean构造函数 或工厂方法实例化Bean
 （3），如果容器注册了InstantiationAwareBeanPostProcessor 接口，那么在实例化Bean 之后，调用该接口 的postProcessAfterInstantiation（）方法，可在这里对已经实例化的Bean 进行一些操作
 （4），如果Bean配置了属性信息，那么容器在这一步着手将配置值设置到Bean 对应的属性中去，在设置每个属性值之前都会调用 InstantiationAwareBeanPostProcessor 接口的 postProcessPropertyValues 方法
 （5），调用Bean 的属性设置方法 设置属性值
 （6），如果Bean 实现了 BeanNameAware 接口 则将调用 setBeanName 接口方法，将配置文件中该Bean 的对应名称设置到Bean 中去
 （7），如果Bean 实现了 BeanFactoryAware 接口 则将调用 setBeanFactory 接口方法，将BeanFactory容器实例设置到Bean 中去
 （8），如果BeanFactory 装配了 org.springframework.beans.factory.config.BeanPostProcessor 后处理 ，则将调用postProcessBeforeInitialization(Object bean, String beanName) 方法 对Bean 进行加工操作，其中，入参Bean 是当前操作的Bean，而BeanName 是当前 Bean 的 配置名，返回对象加工后的Bean。
 （9），如果Bean实现了 InitializingBean 接口，则将调用接口的afterPropertiesSet 方法
 （10），如果在applicationContext 配置文件中通过init-method属性指定了初始化方法，则将执行这个方法
 （11），如果BeanFactory 装配了 org.springframework.beans.factory.config.BeanPostProcessor 后处理 ，则将调用postProcessAfterInitialization(Object bean, String beanName) 方法 这个方法在此时调用，容器再次获得了对Bean 的加工机会
 （12），如果在<Bean> 中指定了作用范围 scope = "prototype" 则将Bean返回给调用者 有调用者 管理 Bean 的生命周期，如果 scope = "singleton" ,则将Bean 放入 IOC容器的 缓存池中，由Spring 管理Bean 的生命周期
 （13），如果Bean 实现了 DisposableBean 接口则将调用接口的 destroy（）方法
 （14），如果<Bean> 的 destory-method 属性指定了Bean 的销毁方法，那么Spring 将执行 Bean 的这个方法，完成Bean的资源释放的工作



//todo  InstantiationAwareBeanPostProcessor   postProcessBeforeInitialization BeanPostProcessor 



## applicationContext中bean的生命周期

//todo



# IOC中装配Bean

spring 的配置

bean的配置信息, xml 注解 定义依赖关系,->spring 根据bean信息,建立注册表,根据注册表实例化bean对象,建立依赖关系,放置到缓存中

1. xml的配置方式



2. bean的注入,
 -  属性注入
 -  构造方法注入
 -  工厂方法注入




## 自动装配










