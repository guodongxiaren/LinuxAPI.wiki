复制文件描述符号
##函数原型
```c
#include <unistd.h>

int dup(int oldfd);
int dup2(int oldfd, int newfd);

#define _GNU_SOURCE             /* See feature_test_macros(7) */
#include <fcntl.h>              /* Obtain O_* constant definitions */
#include <unistd.h>

int dup3(int oldfd, int newfd, int flags);
```
常用的是dup、dup2。

    一个进程当前有哪些打开的文件描述符可以通过/proc/进程ID/fd目录查看