##函数原型
```c
#include <unistd.h>
#include <fcntl.h>

int fcntl(int fd, int cmd, ... /* arg */ );
```
##参数
参数可能有两个，也可能有三个，具体看第二个参数的取值。
- fd： 文件描述符
- cmd： 命令
- arg： 命令的参数

|常用cmd|arg|描述|
|---|---|---
|F_DUPFD||复制文件描述符
|F_GETFD||获取文件描述符标签
|F_SETFD||设置文件描述符标签
|F_GETFL||获取文件状态标签
|F_SETFL||设置文件状态标签
|F_GETFLK||获取文件锁
|F_SETFLK||设置文件锁
|F_SETLKW||类似**F_SETLK**，但等待完成
|F_GETOWN||获取收到SIGIO信号的进程或进程组ID
|F_SETOWN||设置接收SIGIO信号的进程或进程组ID
