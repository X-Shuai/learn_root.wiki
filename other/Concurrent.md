# 



## juc

### volatile

可见性: 可理解为对主存中的数据操作,但是效率比锁的效率高,

1. volatile不具备互斥性, 
2. 不能保证变量的原子性

###  原子性

```java
i++  的实现
int tmp= i;
i= i+1;
i= temp;
```

atomic :原子变量,  

CAS(compare -and-swap)保证原子性,硬件对并发操作共享数据的支持, 

1. 读取值,
2. 写值的时候,比较是否是原来的值,如果与第一次写入的值一样那么就写入, 不同就什么都不操作,

### ConCurrentHashMap

锁分段机制, 分段锁定map

1.8后,ConCurrentHashMap底层也是通过Cas实现

多线程的实现: concurrentHashMap,ConcurrentSkipListMap,ConcurrentSkipListSet,CopyOnWriteArraryList和CopyOnWriteArraySet,

当多线程访问，ConcurrentHashMap 通常优于同步的HashMap,ConcurrentSkipListMap通常优于同步的TreeMap。当期望的读数和遍历远远.大于列表的更新数时，CopyOnWriteArrayList 优于同步的ArrayList。

CopyOnWriteArrayList :每次写入都会复制,但是添加操作的时候,就会复制多个,所以在插入少的时候,推荐,

### CountDownLatch 闭锁

在完成某些运算时,只有当其他线程都完成运算时,当前线程才会执行完成,

一个线程的时候减少1,

```java
CountDownLatch  latch =new  CountDownLatch(number);

latch.await();
latch.cutDown();
```



### Callable

创建执行线程的方式:

1. Thread
2. Runable (接口)
3. Callable
4. 线程池

Callable 需要FutureTash实现类的支持,接受参数

```java

FutureTask<T> fu = new FutureTask([Callable接口]) ;

new Thread(fu).start();
fu.get(); //获取运算后的结果  也可用于闭锁
```



### 同步锁 Lock

多线程安全问题的

显示的锁: Lock , 隐式的锁:synchronized

lock() 和unlock()   //释放说放置到final中



### 虚假唤醒 

生产者和消费者,等待换线机制 

wait() 和notifyAll() 

wait() //存在虚假唤醒 应该存在 循环中 



线程通信:

lock.newCondiction();//获得

Condiction 的await(),signal()和signalAll(); 线程的通信,

交替打印:

//todo 



### 读写锁

读写锁: 读写 写写 需要互斥

```java
ReadWriteLock readWriteLock= new ReentrantReadWriteLock();

readWriteLock.readLock().lock(); //上锁
readWriteLock.readLock().unlock(); //释放锁
```

非静态方法的锁是 this, 静态方法的锁为Class实例,

在一个对象中,某一个时刻内,只能有一个线程持有锁,无论几个方法



### 线程池

线程队列,队列中保存着所有所有等待状态的线程

**体系结构**

Excutor :线程的使用和调度的跟接口

创建:  

```
Executors 
单利的:
固定大小:

submit(<Callable 或 > );
```



线程调度 :

分支合并: fork/join  





























class的文件内容:

.java ->class  -> JVM中  (线程共享的部分 (方法区,堆内存) ,线程独占部分(虚拟机栈,本地方法栈,程序计数器 ))

1. 加载类文件,到方法区,创建对象到堆内存中
2. 创建线程,运行方法 



线程的状态:

new     Runable(可以调度,等待调度)  block(阻塞)   waiting(等待)   timeWaiting(定时等待)    Terminated(终止) 

![image-20201206150206045](..\img\current\image-20201206150206045.png)

线程中止:

stop:中止线程,并清除监控器锁信息,可能导致线程安全问题,JDK不建议使用

interrupt: wait sleep join 时会生效, NIO中的Channel,



缓存:指令重排



线程通信: 

- 文件共享:
- 网络共享:
- 变量共享:内存的共享 

ThreadLocal: 线程封闭, 独立的变量,

栈封闭:



线程池:

线程池管理器: 创建并管理线程池

工作线程:线程池中的线程,在没有任务时处于等待状态,可以循环的执行任务

任务接口: 每个任务实现的接口,以供线程调度日任务的执行,主要是规定了任务的入口

任务队列: 用于存放像没有处理的任务,一种缓冲机制



相关接口: 

![image-20201206203418054](..\img\current\image-20201206203418054.png)











