# python 基础语法

## 编码

python 默认使用 utf-8 编码，可以包含所有 unicode 字符。
在 paracraft 中进行 python 编程时，不需要额外进行编码设置。

## 关键字

每个语言都有相应的关键字，用于支撑整个语言的行文结构。
按照规定我们不能把它们用作任何标识符名称。

目前 python 的关键字包括：

```
False, None, True, and, as, assert, break, class, continue, def, del,
elif, else, except, finally, for, from, global, if, import, in, is,
lambda, nonlocal, not, or, pass, raise, return, try, while, with, yield
```

## 标识符

除了限定的关键字，我们可以定义使用的就是标识符。

标识符也有相应的定义规则：
- 第一个字符必须是字母或下划线。
- 标识符剩下的部分由字母、数字和下划线组成
- 标识符对大小写敏感

## 注释

注释是为了代码添加更多信息，是用于给程序员阅读的，python 本身“看”不到注释的存在。

在 python 中可以使用单行注释和多行注释。

单选注释，需要在行首加 `#`

```python
# 这是一行注释
```


多行注释，需要在被注释的区域前后加 `'''` 或 `"""`

```python
'''
这是多行注释
'''

"""
这是多行注释
"""
```


## 行与缩进

python 最具特色的就是使用缩进来表示代码块，不需要使用大括号 `{}`。

缩进的空格数是可变的，但是同一个代码块的语句必须包含相同的缩进空格数。

比如下面都是 4 个空格的缩进，表示同一个代码块结构。

```python
if True:
    print ("True")
else:
    print ("False")
```

如果缩进不一致，就会导致运行错误。

```python
if True:
    print ("Answer")
    print ("True")
else:
    print ("Answer")
  print ("False")    # 缩进不一致，会导致运行错误
```

以上程序由于缩进不一致，执行后会出现类似以下错误。

![](./assets/indent-error.jpg)


## 空行

函数之间或类的方法之间用空行分隔，表示一段新的代码的开始。
类和函数入口之间也用一行空行分隔，以突出函数入口的开始。

空行与代码缩进不同，空行并不是 python 语法的一部分。
书写时不插入空行，python 解释器运行也不会出错。但是空行的作用在于分隔两段不同功能或含义的代码，便于日后代码的维护或重构。

## 多行语句

python 通常是一行写完一条语句，但如果语句很长，我们可以使用反斜杠 `\` 来实现多行语句。

```python
total = 'item_one' + \
        'item_two' + \
        'item_three'
```

在 [], {}, 或 () 中的多行语句，不需要使用反斜杠 `\`。

```python
total = ['item_one', 'item_two', 'item_three',
        'item_four', 'item_five']
```


## 同一行显示多条语句

python 可以在同一行中使用多条语句，语句之间使用分号 `;` 分割。

```python
a = 3; b = 4; print(a + b)
```

使用脚本执行以上代码，输出结果为：

```
7
```

## 多个语句构成代码组

缩进相同的一组语句构成一个代码块，我们称之代码组。

像 if、while、def 和 class 这样的复合语句，首行以关键字开始，以冒号 `:` 结束，该行之后的一行或多行代码构成代码组。

我们将首行及后面的代码组称为一个子句(clause)。

```python
if expression: 
   suite
elif expression: 
   suite 
else: 
   suite
```


## print 输出

print 用于输出程序中的值，方便我们理解程序的内容，默认输出是换行的。
 

```python
x="a"
y="b"

print( x )
print( y )
print()
print('---------')
```

以上实例执行结果为：

```
a
b

---------
```

