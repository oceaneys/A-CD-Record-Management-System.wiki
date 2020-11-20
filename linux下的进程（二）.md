# 启动进程

有三种方式来启动进程，分别是`system()`、 `exec()`系列函数、`fork()`

`system`效率不高，不常用

`fork`和`exec`常常配合使用


### `system()`
```c
#include <stdlib.h>
#include <stdio.h>

int main()
{
  printf("Running ps with system\n");
  system("ps -ef");
  printf("Done.\n");
  exit(0);
}
```
`system`的执行方式是阻塞式的，**其需要等待所启动的程序运行结束后才返回**，才能执行`system`之后的代码(printf)。

`system` **必须用一个shell来启动需要的程序**，所以在启动需要的程序前需要先启动一个shell

因此，`system`的效率不高，不是进程启动的理想手段。


### `exec`系列函数

```c
#include <unistd.h>
#include <stdlib.h>
#include <stdio.h>

int main()
{
  printf("Running ps with system\n");
  execlp("ps","ps","-ef",0);
  printf("Done.\n");
  exit(0);
}

```

exec函数会替换当前进程映像，当前程序代码的exec函数之后的代码都不在执行。

即不会输出`Done`

除非发生错误，exec函数不会返回。

### `fork`函数

经典代码片段
```c
pid new_pid;

new_pid = fork();

switch(new_pid){
   case -1: break;  /*Error*/
   case 0 : break;  /*子进程上下文*/
   default: break;  /*父进程上下文*/
  
}
```

执行fork()，则复制出了一个子进程（可以ps看到），父子进程的代码完全一样。

父子进程在执行`switch`代码时，根据`fork()`的返回值来区分父子进程上下文。

在子进程中，我们可以执行exec函数，替换子进程的映像，进化成有其他功能的进程。


# 等待进程

```c
#include <sys/types.h>
#include <sys/wait.h>

pid_twait(int *stat_loc);   /*等待子进程结束*/
pid_t waitpid(pid_t pid, int *stat_loc, int options);  /*等待进程pid结束*/

```

# 僵尸进程

进程已经退出，但是其资源还没有释放。

常见场景是，子进程 比 父进程 先执行完，但是子进程的进程信息还可能被父进程用到，因此子进程的进程信息没有释放，导致子进程成为为僵尸进程（defunct/zombie）

当父进程运行完后，资源完全释放，僵尸进程就消失了。

以下程序会产生僵尸子进程

```c
#include <sys/types.h>
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>

int main()
{
    pid_t pid;
    char *message;
    int n;

    printf("fork program starting\n");
    pid = fork();
    switch(pid)
    {
    case -1:
        perror("fork failed");
        exit(1);
    case 0:
        message = "This is the child";
        n = 3;
        break;
    default:
        message = "This is the parent";
        n = 10;
        break;
    }

    for(; n > 0; n--) {
        puts(message);
        sleep(1);
    }
    exit(0);
}
```

# 进程终止

1. 退出函数
```c
#include <stdlib.h>
void exit(int status);   //退出前执行一些清理处理，然后返回内核
void _Exit(int status);  //立即进入内核

#include <unistd.h>
void _exit(int status);  //立即进入内核

```

2. `atexit`函数

```c
#include <stdlib.h>
int atexit(void (*func)(void));
```
func为注册的函数，在程序终止前执行，先注册后执行，重复注册重复执行。

3. 退出码

如果没有调用exit和return

程序退出码是main函数中最后一个函数的返回码

```c
#include <stdio.h>

int main()
{
   printf("hello, world\n");
}
```
以上程序的返回值是printf的返回值13（输出字符的个数）














