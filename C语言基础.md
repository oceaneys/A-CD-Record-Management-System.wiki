### volatile关键字
`volatile int count;`

count在当前进程会被用到，在其他进程会被用到和修改，此种情况下，count应该做上述声明，保证count的修改可以反应到各个进程。

在没有volatile时，当前进程的count会被优化，导致当前进程在用count时，直接取用的寄存器里的count值。

而其他进程在修改count值时，修改的是内存中的值，致使运行结果和预期不符。

volatile告诉编译器不要将count优化到寄存器（或每次用时需要从内存存取），避免了count所在的当前进程，用寄存器的count值，而不是从内存读取。



### 常量指针 VS 指针常量
```
int const *p;  --   常量指针，指向的整形是常量
int * const p; ---  指针常量，指针是常量
```
const 代表常量，*代表指针。

*名称记忆：*

根据`const`和`*`的位置顺序来记忆，`const *`是常量指针，`* const`是指针常量。

*含义记忆：*

`const`和`*`的位置顺序不同，那么`const`修饰的东西就不同。

`const *p`, `const`修饰的是`*p`，`*p`就是指针所指向的值，所以指针所指的值是常量；

`* const p`，`const`修饰的是`p`, `p`是指针变量，所以指针是常量；

       
### 指针函数 VS 函数指针
```
int *fun(int x, int y)       指针函数，返回值是指针
int (* fun)(int x, int y)    函数指针，函数是指针
```

### void指针类型赋值和被赋值


### 变参应用
可变参数的应用，普遍的例子的是printf(const char *fmt, ...)

其内部实现大概是(from linux man page)
```c
#include <stdio.h>
#include <stdarg.h>

void
foo(char *fmt, ...)
{
    va_list ap;
    int d;
    char c, *s;

    va_start(ap, fmt);
    while (*fmt)
        switch (*fmt++) {
        case 's':              /* string */
            s = va_arg(ap, char *);
            printf("string %s\n", s);
            break;
        case 'd':              /* int */
            d = va_arg(ap, int);
            printf("int %d\n", d);
            break;
        case 'c':              /* char */
            /* need a cast here since va_arg only
               takes fully promoted types */
            c = (char) va_arg(ap, int);
            printf("char %c\n", c);
            break;
        }
    va_end(ap);
}
```

其中的核心是现实`va_star, va_arg, va_end`, 三个宏，三个宏都要用到`va_list ap`变量。

`va_start(ap, fmt)`-- 初始化ap变量

`va_arg(ap,tpye)` -- 从ap中获取下一个参数

`va_end(ap)` -- 每一次`va_start`的调用，都必须对应调用一次`va_end`,来释放`ap`变量。

`stdarg.h`还提供了`va_copy(va_list dst, va_list src)`,用于va_list之间的拷贝。

可变参数的另外的应用在与面向对象编程的的new()函数
```c
new(Set);
new(String, "abcd");
```





