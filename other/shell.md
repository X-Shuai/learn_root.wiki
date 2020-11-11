# shell

[toc]



## 简介 
shell 是linux  指令集合编写成的一段实现目的需求的代码,

常用于: 应用安装,定时任务,应用操作,备份恢复,CI/CD

## 变量
声明时,直接赋值
```sh
//赋值
[root@master ~]# DIR=/tmp
//打印
[root@master ~]# echo $DIR
//
[root@master ~]# echo "dir is ${DIR} "
//删除
[root@master ~]# unset DIR

```

## 参数
``` shell
$ 1  // 第一个参数
$ 2 //第二个参数

$#	//传递给脚本或函数的参数个数总和
$*	//传递给脚本或函数的所有参数，当被双引号 " " 包含时，所有的位置参数被看做一个字符串
$@	//传递给脚本或函数的所有参数，当被双引号 " " 包含时，每个位置参数被看做独立的字符串
$?	//上个命令的退出状态，或函数的返回值，0 为执行成功，非 0 则为执行失败
$$	//当前 Shell 进程 ID。对于 Shell 脚本，就是这些脚本所在的进程 ID。
```

## 数组
```
//定义
>ARG1=(1 2 3 "hello Shell")
//赋值
>ARG2[0]=1
//获取第四个 
>echo ${ARG1[3]}	
//获取所有
> echo ${ARG1[@]}
> echo ${ARG1[*]}
//获取某个元素的长度
> ${#ARG1[num]}
//从第1个元素往后2个元素进行切片
> echo ${ARG1[@]:0:2}				

```

## 运算符

```shell
// let
> let C=${A}+${B}
//可以利用 [] 来对数值进行运算
> C=$[$A+$B]
// (())
>  C=$(($A+$B))
```



```
比较符						描述		示例
-eq，equal				等于			[1 -eq 1] 为 true
-ne，not equal			不等于			[1 -ne 1] 为 false
-gt，greater than		大于			[2 -gt 1] 为 true
-lt，lesser than			小于			[2 -lt 1] 为 false
-ge，greater or equal	大于或等于	[2 -ge 1] 为 true
-le，lesser or equal		小于或等于	[2 -le 1] 为 false

//eg:
if [ $num1 -le $num2 ]
then
   echo "$num1 -le $num2: num1 小于或等于 num2"
else
   echo "$num1 -le $num2: num1 大于 num2"
fi

运算符						说明						举例
-a		与运算，两个表达式都为 true 才返回 true。	[1 -lt 2 -a 10 -gt 2] 返回 true。
-o	或运算，有一个表达式为 true 则返回 true。	[1 -lt 2 -o 2 -gt 10] 返回 true。
!	非运算，表达式为 true 则返回 false，否则返回 true。	[! false] 返回 true。


```

### 字符串
```
运算符	说明	举例
=	检测两个字符串是否相等，相等返回 true。	[$a = $b] 返回 false。
!=	检测两个字符串是否相等，不相等返回 true。	[$a != $b] 返回 true。
-z	检测字符串长度是否为 0，为 0 返回 true。	[-z $a] 返回 false。
-n	检测字符串长度是否为 0，不为 0 返回 true。	[-n “$a” ] 返回 true。
$	检测字符串是否为空，不为空返回 true。	[$a] 返回 true。



if [ -z $str1 ];then
   echo "-z $str1 : 字符串长度为 0"
else
   echo "-z $str1 : 字符串长度不为 0"
fi
if [ -n "$str1" ];then
   echo "-n $str1 : 字符串长度不为 0"
else
   echo "-n $str1 : 字符串长度为 0"
fi
if [ ${str1} ];then
   echo "str1 : 字符串不为空"
else
   echo "str1 : 字符串为空"
fi

```

## 文件操作

```shell

操作符				说明							举例
-d	file 检测文件是否是目录，如果是，则返回 true。	[-d $file] 返回 false。
-f	file 检测文件是否是普通文件（既不是目录，也不是设备文件），如果是，则返回 true。	[-f $file] 返回 true。
-c	file 检测文件是否是字符设备文件，如果是，则返回 true。	[-c $file] 返回 false。
-b	file 检测文件是否是块设备文件，如果是，则返回 true。	[-b $file] 返回 false。
-g	file 检测文件是否设置了 SGID 位，如果是，则返回 true。	[-g $file] 返回 false。
-u	file 检测文件是否设置了 SUID 位，如果是，则返回 true。	[-u $file] 返回 false。
-k	file 检测文件是否设置了粘着位 (Sticky Bit)，如果是，则返回 true。	[-k $file] 返回 false。
-p	file 检测文件是否是有名管道，如果是，则返回 true。	[-p $file] 返回 false。
-r	file 检测文件是否可读，如果是，则返回 true。	[-r $file] 返回 true。
-w	file 检测文件是否可写，如果是，则返回 true。	[-w $file] 返回 true。
-x	file 检测文件是否可执行，如果是，则返回 true。	[-x $file] 返回 true。
-s	file 检测文件是否为空（文件大小是否大于 0），不为空返回 true。	[-s $file] 返回 true。
-e	file 检测文件（包括目录）是否存在，如果是，则返回 true。	[-e $file] 返回 true。

```

## 打印
```
\n 换行
\t tab
\r RETURN
\\  转义
```

## 条件表达式
```
for (( ; ; ))

while 条件表达式:do
    command
done

//until 循环与 while 循环刚好相反，其也有一定的应用场景，其为条件表达式为 true 时停止，否则一直运行，语法：
until 条件表达式
do
    command
done

//case 语句
case 模式名	in
    模式 1)
        命令
        ;;
    模式 2)
        命令
        ;;
    *)
        不符合以上模式执行的命令
esac

```

## 函数
```
function fnname() { 
	statements
	return value
}

fname() {
	statements
	return n
}
```


特殊的参数
```
变量	含义
$#	传递给函数的参数个数总和
$*	传递给脚本或函数的所有参数，当被双引号 " " 包含时，所有的位置参数被看做一个字符串
$@	传递给脚本或函数的所有参数，当被双引号 " " 包含时，每个位置参数被看做独立的字符串
$?	$? 表示函数的退出状态，返回为 0 为执行成功，非 0 则为执行失败

```


