object 是 c# 语言里所有类的顶层父类，这意味着其能存储任何类型的信息。

object 的赋值和正常赋值一样：

```c#
object a;
a = 3;
```

但 object 的取值需要提前决定取出值的数据类型

```c#
object a;
a = 3
myNumber = a as int;
```

如果 object 无法转换为对应数据类型，编译器会报错