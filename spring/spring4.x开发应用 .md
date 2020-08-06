# Spring

# IOC

注入方式
1. 构造方法
2. 属性注入
3. setter方法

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








