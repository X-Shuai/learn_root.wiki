# Scala



## 简介

支持面向对象和面向函数,表达能力强,兼容java(运行在jvm中),庞大的java库,大数据应用程序



执行流程:

scala->scalac编译(java类库,class字节码,scala类库)->jvm->操作系统

解释器:

## 语法

**变量**

var  或 val  变量名: 变量类型= 初始值

```scala
val a:String="A"  //不能被修改
var b:String="b"  //可以被修改
var c=c  //类型推断

lazy var sql="select....." //惰性赋值, 当变量使用的时候才去加载到jvm
//字符串定义
var name:String="scale"  
name.length  //字符串的长度
//插值表达式
var name= s"${变量/表达式} 字符串" //添加s 减少拼接 

//三引号
"""
可以保存回车 换行等
""""
```

**数据类型**

都是大写开头

| 数据类型 | 描述                                                         |
| :------- | :----------------------------------------------------------- |
| Byte     | 8位有符号补码整数。数值区间为 -128 到 127                    |
| Short    | 16位有符号补码整数。数值区间为 -32768 到 32767               |
| Int      | 32位有符号补码整数。数值区间为 -2147483648 到 2147483647     |
| Long     | 64位有符号补码整数。数值区间为 -9223372036854775808 到 9223372036854775807 |
| Float    | 32 位, IEEE 754 标准的单精度浮点数                           |
| Double   | 64 位 IEEE 754 标准的双精度浮点数                            |
| Char     | 16位无符号Unicode字符, 区间值为 U+0000 到 U+FFFF             |
| String   | 字符序列                                                     |
| Boolean  | true或false                                                  |
| Unit     | 表示无值，和其他语言中void等同。用作不返回任何结果的方法的结果类型。Unit只有一个实例值，写成()。 |
| Null     | null 或空引用                                                |
| Nothing  | Nothing类型在Scala的类层级的最底端；它是任何其他类型的子类型。 |
| Any      | Any是所有其他类的超类                                        |
| AnyRef   | AnyRef类是Scala里所有引用类(reference class)的基类           |

运算符 

- ==  
-  eq  比较引用 a.eq(b)

**条件表达式**

```scala
if(表达式) 返回值1 else 返回值2  //等于三元运算符

{} 块表达式 值为最后一行数据

for (i<- 表达式/集合){
}
//打印1到10
val num=1.to(10)
for(i<-num){
    println(i)
}
//或者
for(i<- 1 to 10 ) println(i)

for (i<- 表达式/集合 if 表达式){ //满足表达式的才进入遍循环
}


varl nums= for (i<- 表达式/集合) yield 表达式  //for推导式


//break 和 continue 需要导入 scala.util.controll.Breaks

breakable 包含 for 使用break() 退出

```



**方法**

```scala
def 方法名(参数名:参数类型,参数名:参数类型):[return type]={
   
}
//ruturn 可以不写 
//递归不能省略返回值

def 方法名(参数名:参数类型 = 默认值,参数名:参数类型 = 默认值):[return type]={
   
}
//指定参数传值
def 方法名(参数名= 默认值):[return type]={
   
}
//不定参数
def 方法名(参数名:参数类型 *):[return type]={
   
}

//方法调用
对象名.方法名(参数)
//中缀法
对象名 方法名 (参数1,参数2)
//花括号
对象名.方法名{ 块表达式 最后一句} //只有一个值
//无括号
方法名 //没有参数
```



**函数**

```
val 函数变量名 =(参数:参数类型,参数:参数类型)=> 函数体

方法与函数
方法是隶属于类或者对象的，在运行时，它是加载到JVM的方法区中
可以将函数对象赋值给一个变量， 在运行时，它是加载到JVM的堆内存中
函数是一个对象， 继承自FunctionN,函数对象有apply, curried, toString, tupled这些方法。 方法则没有

方法转换为函数
有时候需要将方法转换为函数，作为变量传递，就需要将方法转换为函数
使用 _即可将方法转换为函数 
val a= 方法名 _ 


```

**数组**

```scala
定长数组:
var/ val 变量名= new Array[元素类型](数组长度)
直接使用元素
val/var 变量名= Array(元素1,元素2)

获取值: 变量名(index) 
变量名.length

变长数组:
导入 ArrayBuffer import scala.collection.mutable.ArrayBuffer

val/var a=ArrayBuffferp[]();
●使用+=添加元素
●使用--删除元素
●使用++=追加一个数组到变长数组
```

**数组遍历**

```
for(i <- arr)
for (i<- 0 to  arr.length-1) printn(arr(i))
for (i<- 0 until  arr.length) printn(arr(i)) //不会包含最后一个值

常用的算法
sum 求和
max 最大值
min 最小值
sort 排序
reverse 反转
```

**元组**

```
var/val 元组 =(元素1,元素2,....)
 箭头  //只有两个元素
 var/ val 元组 =元素1->元素2
 
 访问 _1 _2 _3的方式访问 从1开始
 元组._1 
 不可修改
 
```

**列表**

```
有顺序,可重复
不可变,
var /val 变量名= List(元素1,元素2)
var/val 变量名= Nil //创建一个不可变的空列表
var/val 变量名 = 元素1::元素2::Nil   // 使用:: 最后加一个Nil

可变列表 
可变列表就是列表的元素、长度都是可变的。
要使用可变列表，先要导入import scala.collection.mutable.ListBuffers
●可变集合都在mutable 包中
●不可变集合都在immutable 包中(默认导入)

var /val 变量名= ListBuffer[数据类型]()
val/var变量名- ListBuffer(元素1， 元素2，元素3...)

```



