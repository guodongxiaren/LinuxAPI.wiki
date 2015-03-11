##函数原型
```c
#include <sys/select.h>

int select(int nfds, fd_set *readfds, fd_set *writefds,
                  fd_set *exceptfds, struct timeval *timeout);
```
##参数
###nfds
指定被监听的文件描述符的总数。它通常被设置为select监听的最大文件描述符加1（文件描述符从0计数）
###readfds、writefds、exceptfds
分别指向可读、可写和异常时间对应的文件描述符集合。
