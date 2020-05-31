# netty

[TOC]

**简介:**
- jboss开源框架
- 异步,事件驱动,高性能的网络io
- tcp协议,高并发
**应用:**
- RPC,基础的通信组件
- 游戏行业
- hadoop
- 进行二次发封装

| Netty |
| ----- |
| NIO   |
| JDK   |
| TCP   |



**IO 模型:**
AIO:异步非阻塞  连接数目多且连接比较长（重操作）的架构，比如相册服务器，充分调用 OS 参与并发操作，
编程比较复杂，JDK7 开始支持。
BIO:阻塞式,连接数目比较小且固定
NIO:同步非阻塞式,多路复用,连接数目多且连接比较短（轻操作）的架构，比如聊天服务器

# BIO

在包,java.IO

```sh

阻塞式IO,需要多个线程,对服务器的要求比较高
1.服务器端启动一个 ServerSocket
2.客户端启动 Socket 对服务器进行通信，默认情况下服务器端需要对每个客户 建立一个线程与之通讯
3.客户端发出请求后, 先咨询服务器是否有线程响应，如果没有则会等待，或者被拒绝
4.如果有响应，客户端线程会等待请求结束后，在继续执行

```

![image-20200601001538108](.\img\netty\nio-1.png)



```java

  public static void main(String[] args) throws Exception {

//思路
//1. 创建一个线程池
//2. 如果有客户端连接，就创建一个线程，与之通讯(单独写一个方法)
        ExecutorService newCachedThreadPool;
        newCachedThreadPool = Executors.newCachedThreadPool();
//创建 ServerSocket
        ServerSocket serverSocket = new ServerSocket(6666);
        System.out.println("服务器启动了");
        while (true) {
            System.out.println(" 线 程 信 息 id =" + Thread.currentThread().getId() + " 名 字 =" +
                    Thread.currentThread().getName());
//监听，等待客户端连接
            System.out.println("等待连接....");
            final Socket socket = serverSocket.accept();
            System.out.println("连接到一个客户端");
//就创建一个线程，与之通讯(单独写一个方法)
            newCachedThreadPool.execute(new Runnable() {
                public void run() { //我们重写
//可以和客户端通讯
                    handler(socket);
                }

            });
        }
    }

    //编写一个 handler 方法，和客户端通讯
    public static void handler(Socket socket) {
        try {
            System.out.println(" 线 程 信 息 id =" + Thread.currentThread().getId() + " 名 字 =" +
                    Thread.currentThread().getName());
            byte[] bytes = new byte[1024];
//通过 socket 获取输入流
            InputStream inputStream = socket.getInputStream();
//循环的读取客户端发送的数据
            while (true) {
                System.out.println(" 线 程 信 息 id =" + Thread.currentThread().getId() + " 名 字 =" +
                        Thread.currentThread().getName());
                System.out.println("read....");
                int read = inputStream.read(bytes);
                if (read != -1) {

                    System.out.println(new String(bytes, 0, read
                    )); //输出客户端发送的数据
                } else {
                    break;
                }
            }
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            System.out.println("关闭和 client 的连接");
            try {
                socket.close();
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }

```



**存在的问题**

```sh
1每个请求都需要创建独立的线程，与对应的客户端进行数据 Read，业务处理，数据 Write 。
2) 当并发数较大时，需要创建大量线程来处理连接，系统资源占用较大。
3) 连接建立后，如果当前线程暂时没有数据可读，则线程就阻塞在 Read 操作上，造成线程资源浪费
```

# NIO

简介:

三个组件:
channel:通道
buffer:缓冲区
selector:选择器

NIO是非阻塞的, 




