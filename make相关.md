### 编译程序
**make一般用来编译程序**

**一、背景**

在构建大型程序时，会创建多个头文件的包含关系，被依赖的文件有变动，就需要编译依赖它的所有文件。

人为来做这些事，会存在很大工作量，且容易遗漏出错。

**make工具可以解决上述问题，其在必要时编译所有受改动影响的所有源文件**

**二、make & makefile**

make无法独自完成项目构建，需要makefile给出构建路径（如何构造）

**1. make命令的options和arguments**

-k: 在编译出错时，仍然继续编译，而不是在检测到第一个错误就停止。

-n: 让make输出将要执行的操作步骤，而不是真正执行这些操作

-f <filename> : <filename>指定make要用的file。不指定filename时，默认用的文件时makefile(高优先级)和Makefile(低优先级)

make filename : 编译filename.c文件

make内置了很多宏和规则

CFLAGS，make CFLAGS=-g filename 在构建时加上了debug信息

内置规则极大简化了makefile的文件内容。

待续 。。。。 9.2.6 内置规则



**2. makefile的语法**

**makefile文件由一组依赖关系和规则构成**

1）每个***依赖关系***由一个目标（即将要创建的文件）和一组该目标所依赖的源文件组成。如：
```
myapp: main.o 2.o 3.o
main.o: main.c a.h
2.o: 2.c a.h b.h
3.o: 3.c b.h c.h
```
**make根据依赖关系，来判断目标文件是否需要因为源文件的改动而重新编译**

测试：可以先构建一次myapp，然后修改2.o这一行为`2.o: a.h b.b`，然后在修改2.c，并构建。此时2.o就不会重新构建了。


2）***规则***描述的是如何通过这些依赖关系文件创建目标，如：(gcc打头的就是规则)
```
myapp: main.o 2.o 3.o			
	gcc -o myapp main.o 2.o 3.o
main.o: main.c a.h
	gcc -c main.c
2.o: 2.c a.h b.h
	gcc -c 2.c
3.o: 3.c b.h c.h
	gcc -c 3.c
```

功能性规则：

```
clean:  #清理项目
	rm -f *.o myapp

test:   #测试
	./myapp
```

通过make clean/test来执行。

trick：对于中间目标（main.o, 2.o, 3.o）, 可以省略其对应的规则，只保留最终目标（myapp）的规则，make仍然可以正确运行。

3）makefile的中的注释为#

宏的应用，可以在大型项目中增加项目构建的弹性（方便修改构建相关的环境信息），其一般应用于设置编译器的选项。

make的内置特殊宏

```
$? - 当前目标所依赖的文件列表中比当前目标文件还要新的文件
$@ - 当前目标的名字
$< - 当前依赖文件的名字
$* - 不包括后缀名的当前依赖文件的名字
```

makefile中的特殊字符：

```
- ：告诉make命令忽略所有的错误
@ ：告诉make在执行某条命令前不要将该命令显示在标准输出上。当想用echo命令给出说明信息时，比较实用
```

makefile宏的应用：

```
#which compiler
CC = gcc

#Where are include files kept
INCLUDE =

#Options for development
CFALGS = -g -Wall -ansi

myapp : main.o 2.o 3.o
      $(CC) -o myapp main.o 2.o 3.o
main.o: main.c a.h
      $(CC) -I$(INCLUDE) $(CFLAGS) -c main.c

...

install: myapp
     @if [ -d $(INSTALL) ]; \
         then \
         cp myapp $(INSTALL); \
         ...
         fi
```
由于make命令在执行规则时会调用新的shell, 每条规则使用一个新shell, 所以必须在上述install的规则后都加上`\`,使所由命令

在一行，作为一个整体传给shell执行。






### 其他功能














