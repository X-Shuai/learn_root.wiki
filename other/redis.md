# redis

应用: 排行榜 ,消息队列、分布式锁,

NOSQL: 键值对,文档型,列存储,图关系

C：Consistency（强一致性）
A：Availability（可用性）
P：Partion tolerance（分区容错性）

之间进行权衡，没有NoSQL系统能同时保证这一点。

C：强一致性  A：高可用性   P：分布式容错性


CA 传统Oracle数据库

AP大多数网站架构的选择

CP Redis、Mongodb



Redis 简介:

Redis支持数据的持久化，可以将内存中的数据保持在磁盘中，重启的时候可以再次加载进行使用  

```
String:二进制安全的，意思是redis的string可以包含任何数据,一个redis中字符串value最多可以是512M。
list:简单的字符串列表，
set:Redis的Set是string类型的无序集合。它是通过HashTable实现的。
zset:也是string类型元素的集合，且不允许重复的成员。 
不同的是每个元素都会关联一个double类型的分数,分数来为集合中的成员进行从小到大排序。zset的成员是唯一的，但分数（score）却可以重复。
hash:是一个string类型的field和value的映射表，hash特别适合用于存储对象。类似java里面的Map<String,Object>
```

```
Select命令切换数据库
Dbsize查看当前数据库的key的数量
Flushdb：清空当前库
Flushall：通杀全部库
```

字符串操作:

## 持久化

RDB:

RDB需要经常fork子进程来保存数据集到硬盘上，当数据集比较大的时候，fork的过程是非常耗时的，可能导致Redis在一些毫秒级不能响应客户端请求

AOF:

优势:

- 每秒同步：appendfsync always  同步持久化  每次发生数据变更会被立即记录到磁盘  性能较差但数据完整性比较好
- 每修改同步：appendfsync everysec  异步操作 ，每秒记录  如果一秒内宕机，有数据丢失。

劣势:

- 相同数据集的数据而言aof文件要远大于rdb文件，恢复速度慢于rdb
- 每秒同步策略效率较好



RDB和AOF可以共存，但是恢复的时候找的是AOF，如果AOF文件异常，可以通过check-aof进行AOF修复。

## 事务

可以一次执行多个命令，本质是一组命令的集合。一个事务中的所有命令都会序列化，按顺序地串行化执行而不会被其他命令插入，不许加塞。

特性:

- 不保证原子性：redis同一个事务中如果有一条命令执行失败，其后的命令仍然会被执行，没有回滚。
- 没有隔离级别的概念：在没提交前,其他事务不会看到
- 单独的隔离操作：事务中的所有命令都会被序列化、按顺序地执行。不会被其他客户端发送来的命令请求所打断。



## 发布订阅



## 主从复制



## 哨兵模式





## 缓存穿透

查询一个一定不存在的数据,缓存是不命中时被动写的,如果从存储层查不到数据则不写入缓存，导致这个不存在的数据每次请求都要到存储层去查询，失去了缓存的意义

1. 布隆过滤器，将所有可能存在的数据哈希到一个足够大的bitmap中，一个一定不存在的数据会被 这个bitmap拦截掉，从而避免了对底层存储系统的查询压力
2. 果一个查询返回的数据为空（不管是数 据不存在，还是系统故障），我们仍然把这个空结果进行缓存，但它的过期时间会很短，最长不超过五分钟。

## 缓存雪崩

在某个时间点,缓存中的key集体失效,导致大量的查询来到数据库,**设置随机失效时间,避开高峰期**

## 缓存击穿

设置了过期时间的key，如果这些key可能会在某些时间点被超高并发地访问恰好在这个时间点对这个Key有大量的并发请求过来，这些请求发现缓存过期一般都会从后端DB加载数据并回设到缓存

**加入互斥锁**

```java
Boolean locked = redisTemplate.opsForValue().setIfAbsent(MyConstants.ORDER_LOCK, uuid, 10, TimeUnit.SECONDS);
      if (!locked){
           throw new CustomException("当前下单人数较多,请重试");
      }
try{
}finally {//删除锁
            DefaultRedisScript defaultRedisScript = new DefaultRedisScript();
            defaultRedisScript.setScriptText("if redis.call('get',KEYS[1]) == ARGV[1] then redis.call('del',KEYS[1]) end");
            List<String> keys = new ArrayList<>();
            keys.add(MyConstants.ORDER_LOCK);
            redisTemplate.execute(defaultRedisScript, keys, uuid);
        }

```



## Redission









```shell
1.RDB模式
2.AOF
3.Redis 将所有数据放在内存中，内存的响应时长大约为 100 纳秒,定时的写入到文件中
4. 单线程,多路复用技术,切换处理多个io请求 
   网络请求模块使用了一个线程（所以不需考虑并发安全性）,其他部分呢?
5. 高并发:可以用redis的主从架构，
6. 高可用:哨兵模式
7. 一主多从: 原理?
	- 网络失败后?
	- 哨兵模式?
8. 主备数据丢失? 丢失过程?如何减少
9. 缓存穿透,雪崩,击穿



```











