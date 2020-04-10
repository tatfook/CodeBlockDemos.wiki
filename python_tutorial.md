# python 3 教程

python 存在两个大版本，2.x 和 3.x。

python 的 3.x 版本相对于早期版本，是一个较大的升级，
为了不带入过多的累赘，python 3.x 在设计的时候没有考虑向下兼容。
而且当前官方已经停止了对 python 2.x 的开发。

paracraft 中使用的 python 以 3.4 版本为基础。
其中 python 代码先被编译为 npl 代码，然后再执行，因为这种原因，在 paracraft 中的 python 功能和官方版本就存在些许出入，不过通用的编程原则还是不变的。


## 第一个 python 程序

打开 paracraft 的 python 代码方块，在编辑器写下

```python 
print("Hello, World!")
```

点击左上角运行，可以看到下方输出了 `Hello, World!`

![hello world](./assets/hello-world.jpg)
