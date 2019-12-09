# HTML教学
- 外部学习资源：https://www.w3school.com.cn/html/index.asp

## 什么是 HTML？
HTML 是用来描述网页的一种语言。
- HTML 指的是超文本标记语言 (Hyper Text Markup Language)
- HTML 不是一种编程语言，而是一种标记语言 (markup language)
- 标记语言是一套标记标签 (markup tag)
- HTML 使用标记标签来描述网页

## Paracraft中哪些地方可以用HTML
Paracraft中内置了一种与HTML非常类似的标记语言，叫做MCML。 MCML除了支持所有常用的HTML语法， 还支持内嵌NPL代码，数据绑定等高级功能。 
- 代码方块中：可以通过[window](Window)命令，显示一个MCML窗口
- 告示牌中：可以直接用MCML/HTML代码

> 你知道么？ Paracraft中所有的用户界面都是用MCML制作的。

## 例子1: 用告示牌显示代码方块中的变量
告示牌中，可以这样写
```html
<div style="margin-left:-45px;font-size:20px;color:red">
   动态<br/>
   globalVar1<br/>
   <pe:label value="<%=globalVar1%>" getter="value"/>
</div>
```

代码方块中可以这样定义`globalVar1`
```lua
for i=1,100000  do
    _G.globalVar1 = tostring(i)
    wait(0.5)
end
```

![image](https://user-images.githubusercontent.com/94537/70426695-689d6a80-1aae-11ea-94bf-b24540cef150.png)

