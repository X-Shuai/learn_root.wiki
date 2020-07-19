# mybatis

[TOC]

## 简介
 orm ,字段映射为实体的属性,
 传统jdbc
 1. 导入驱动
 2. DriverManger注册驱动,
 3. 创建连接
 4. 创建statement
 5. CRUD
 6. 操作结果集
 7. 关闭连接

mybatis 
1. 导入 jdbc
2.  导入驱动,


架构 
配置  > mapper(接口实例化为bean,  JDK)

实现流程(责任链模式)
1. 配置类 
2. mapper注册中心
3. 执行器
4. stamentHandeler 
5. 字段映射
6. resultHandler

# 阶段初始化

- 读取配置 生成sqlsessionFactory
- 再从工厂中产生sqlsession .


```java
// 初始化配置阶段
InputStream inputStream = Resources.getResourceAsStream("mybatis-config.xml");
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
// 使用阶段
SqlSession sqlSession = sqlSessionFactory.openSession();
UserMapper mapper = sqlSession.getMapper(UserMapper.class);
List<User> users = mapper.listUsers();

//>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
不使用 XML 构建 SqlSessionFactory
DataSource dataSource = BlogDataSourceFactory.getBlogDataSource();
TransactionFactory transactionFactory = new JdbcTransactionFactory();
Environment environment = new Environment("development", transactionFactory, dataSource);
Configuration configuration = new Configuration(environment);
configuration.addMapper(BlogMapper.class);
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(configuration);
```
Configuration的MapperRegistry保存注册的mapper

解析mappr生成过程(代理生成mapper )
1. 读取配置文件
2. 解析包名 下的所有class  放到 mapperRegistry中(重复判断 )

```java
org.apache.ibatis.builder.xml.XMLConfigBuilder.parseConfiguration()中mapperElement(root.evalNode("mappers"));
调用 mapperElement(XNode parent)其中的mapperParser.parse();实现代码如下


  public void parse() {
    if (!configuration.isResourceLoaded(resource)) {
      configurationElement(parser.evalNode("/mapper"));// 解析映射文件Person.xml
      configuration.addLoadedResource(resource);
      bindMapperForNamespace();// 将mapper与namespace绑定起来; 将PersonMapper接口与MapperProxyFactory关联起来
    }
    parsePendingResultMaps();// 解析Configuration的incompleteResultMaps到Configuration的resultMaps
    parsePendingCacheRefs();// 解析Configuration的incompleteCacheRefs到Configuration的cacheRefMap
    parsePendingStatements();// 解析Configuration的incompleteStatements到Configuration的mappedStatements
  }
  
  解析的实现如下
  /**
 * context是映射文件：Person.xml的文档树,以mapper标签开始
 * 解析映射文件中的各个标签，并存放到MapperBuilderAssistant实例对应的属性中
 */
private void configurationElement(XNode context) {
    try {
      String namespace = context.getStringAttribute("namespace");            // 解析mapper标签的namespace属性
      if (namespace == null || namespace.equals("")) {
        throw new BuilderException("Mapper's namespace cannot be empty");
      }
      builderAssistant.setCurrentNamespace(namespace);    // namespace属性值解析到Configuration的mapperRegistry中
      cacheRefElement(context.evalNode("cache-ref"));    // 解析cache-ref标签到Configuration的cacheRefMap中
      cacheElement(context.evalNode("cache"));            // 解析cache标签到Configuration的caches中
      parameterMapElement(context.evalNodes("/mapper/parameterMap"));    // 解析parameterMap标签到Configuration的parameterMaps中
      resultMapElements(context.evalNodes("/mapper/resultMap"));        // 解析resultMap标签到Configuration的resultMaps中
      sqlElement(context.evalNodes("/mapper/sql"));                        // 解析sql标签到XMLMapperBuilder的sqlFragments中
      buildStatementFromContext(context.evalNodes("select|insert|update|delete"));    // 解析select|insert|update|delete标签到Configuration的mappedStatements中
    } catch (Exception e) {
      throw new BuilderException("Error parsing Mapper XML. The XML location is '" + resource + "'. Cause: " + e, e);
    }
}
此时SqlSessionFactory已经创建,但是代理度对象任然没有创建,期间准备了很多东西，包括读取配置文件和映射文件的内容，并将其放置到Configuration实例的对应属性中

再创建事务(Transaction),执行器(Executor)


//todo
Mapper代理对象的创建，利用的是JDK的动态代理，InvocationHandler是MapperProxy，后续Mapper代理对象方法的执行都会先经过MapperProxy的invoke方法；



```







