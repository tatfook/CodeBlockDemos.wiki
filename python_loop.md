# python 循环语句

本章节将为大家介绍 python 循环语句的使用。

python 中的循环语句有 `for` 和 `while`。

循环语句的控制结构图如下所示：

![loop structure](./assets/loop-structure.png)

## while 循环

python 中 while 语句的一般形式：

```python
while 判断条件(condition)：
    执行语句(statements)
```

执行流程图如下：

![while loop](./assets/while-loop.jpg)

比如如下一个简单的示例，

```python
a = 1
while a < 10:
    print(a)
    a += 2
```

可以看到相应的演示，

![while loop](./assets/while-loop.gif)

在使用循环时需要注意冒号和缩进。

以下实例使用 while 来计算 1 到 100 的总和：

```python
n = 100
 
sum = 0
counter = 1
while counter <= n:
    sum = sum + counter
    counter += 1
 
print("1 到 %d 之和为: %d" % (n, sum))
```

执行结果如下：

```
1 到 100 之和为: 5050
```

### 无限循环

我们可以通过设置条件表达式永远不为 false 来实现无限循环，实例如下：

```python
var = 1
while var == 1 :  # 表达式永远为 true
   num = int(input("输入一个数字  :"))
   print ("你输入的数字是: ", num)
 
print ("Good bye!")
```

执行以上脚本，输出结果如下：

```
输入一个数字  :5
你输入的数字是:  5
输入一个数字  :
```

你可以使用 CTRL+C 来退出当前的无限循环。

无限循环在服务器上客户端的实时请求非常有用。

### 简单语句组

类似if语句的语法，如果你的while循环体中只有一条语句，你可以将该语句与while写在同一行中， 如下所示：

```python
flag = 1
 
while (flag): print ('欢迎访问菜鸟教程!')
 
print ("Good bye!")
```

以上的无限循环你可以使用 CTRL+C 来中断循环。

执行以上脚本，输出结果如下：

```
欢迎访问菜鸟教程!
欢迎访问菜鸟教程!
欢迎访问菜鸟教程!
欢迎访问菜鸟教程!
欢迎访问菜鸟教程!
```

## for 语句

python for 循环可以遍历任何序列的项目，如一个列表或者一个字符串。

for循环的一般格式如下：

```python
for <variable> in <sequence>:
    <statements>
else:
    <statements>
```

流程图：

![for loop](./assets/for-loop.jpg)


```python
languages = ["C", "C++", "Perl", " python "] 
for x in languages:
    print (x)
```


```
C
C++
Perl
 python 
```

以下 for 实例中使用了 break 语句，break 语句用于跳出当前循环体：

```python
sites = ["Baidu", "Google","Runoob","Taobao"]
for site in sites:
    if site == "Runoob":
        print("菜鸟教程!")
        break
    print("循环数据 " + site)
else:
    print("没有循环数据!")
print("完成循环!")
```

执行脚本后，在循环到 "Runoob"时会跳出循环体：

```
循环数据 Baidu
循环数据 Google
菜鸟教程!
完成循环!
```

### range 函数

如果你需要遍历数字序列，可以使用内置 range 函数。它会生成数列，例如:

```python
for i in range(5):
    print(i)
```

```
0
1
2
3
4
```

你也可以使用range指定区间的值：

```python
for i in range(5,9) :
    print(i)
```
 
    
```
5
6
7
8
```


也可以使range以指定数字开始并指定不同的增量(甚至可以是负数，有时这也叫做'步长'):

```python
for i in range(0, 10, 3) :
    print(i)
```
 
    
```
0
3
6
9
```


负数：

```python
for i in range(-10, -100, -30) :
    print(i)
```
 
    
```
-10
-40
-70
```


您可以结合 range 和 len 函数以遍历一个序列的索引,如下所示:

```python
a = ['Google', 'Baidu', 'Runoob', 'Taobao', 'QQ']
for i in range(len(a)):
    print(i, a[i])
```


```
0 Google
1 Baidu
2 Runoob
3 Taobao
4 QQ
```


还可以使用 range 函数来创建一个列表：

```python
list(range(5))  # [0, 1, 2, 3, 4]
```

### break 和 continue 语句及循环中的 else 子句

break 执行流程图：

![break](./assets/break.jpg)

continue 执行流程图：


![continue](./assets/continue.jpg)

代码执行过程：

![break continue](./assets/break-continue.webp)


break 语句可以跳出 for 和 while 的循环体。如果你从 for 或 while 循环中终止，任何对应的循环 else 块将不执行。

continue 语句被用来告诉  python  跳过当前循环块中的剩余语句，然后继续进行下一轮循环。


while 中使用 break：

```python
n = 5
while n > 0:
    n -= 1
    if n == 2:
        break
    print(n)
print('循环结束。')
```

输出结果为：

```
4
3
循环结束。
```

while 中使用 continue：

```python
n = 5
while n > 0:
    n -= 1
    if n == 2:
        continue
    print(n)
print('循环结束。')
```

输出结果为：

```
4
3
1
0
循环结束。
```

## 更多实例


```python
for letter in 'Runoob':     # 第一个实例
   if letter == 'b':
      break
   print ('当前字母为 :', letter)
  
var = 10                    # 第二个实例
while var > 0:              
   print ('当期变量值为 :', var)
   var = var -1
   if var == 5:
      break
 
print ("Good bye!")
```

执行以上脚本输出结果为：

```
当前字母为 : R
当前字母为 : u
当前字母为 : n
当前字母为 : o
当前字母为 : o
当期变量值为 : 10
当期变量值为 : 9
当期变量值为 : 8
当期变量值为 : 7
当期变量值为 : 6
Good bye!
```

以下实例循环字符串 Runoob，碰到字母 o 跳过输出：

```python
for letter in 'Runoob':     # 第一个实例
   if letter == 'o':        # 字母为 o 时跳过输出
      continue
   print ('当前字母 :', letter)
 
var = 10                    # 第二个实例
while var > 0:              
   var = var -1
   if var == 5:             # 变量为 5 时跳过输出
      continue
   print ('当前变量值 :', var)
print ("Good bye!")
```

执行以上脚本输出结果为：

```
当前字母 : R
当前字母 : u
当前字母 : n
当前字母 : b
当前变量值 : 9
当前变量值 : 8
当前变量值 : 7
当前变量值 : 6
当前变量值 : 4
当前变量值 : 3
当前变量值 : 2
当前变量值 : 1
当前变量值 : 0
Good bye!
```

## pass 语句

python pass 是空语句，是为了保持程序结构的完整性。

pass 不做任何事情，一般用做占位语句，如下实例

```python
while True:
    pass  # 等待键盘中断 (Ctrl+C)
```

最小的类:

```python
class MyEmptyClass:
    pass
```

以下实例在字母为 o 时 执行 pass 语句块:

```python
for letter in 'Runoob': 
   if letter == 'o':
      pass
      print ('执行 pass 块')
   print ('当前字母 :', letter)
 
print ("Good bye!")
```

执行以上脚本输出结果为：

```
当前字母 : R
当前字母 : u
当前字母 : n
执行 pass 块
当前字母 : o
执行 pass 块
当前字母 : o
当前字母 : b
Good bye!
```
