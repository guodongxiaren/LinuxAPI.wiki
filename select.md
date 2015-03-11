##函数原型
```c
#include <sys/select.h>

int select(int nfds, fd_set *readfds, fd_set *writefds,
                  fd_set *exceptfds, struct timeval *timeout);
```
##参数
###nfds
指定被监听的文件描述符的总数。它通常被设置为select()监听的最大文件描述符加1（文件描述符从0计数）
###readfds、writefds、exceptfds
分别指向可读、可写和异常事件对应的文件描述符集合。这三个参数都是[fd_set](#fd_set)类型。
###timeout
设置select()超时时间。这是个**结果参数**，内核将修改它以告知应用程序select()等待了多久。
但当该调用失败的时候，它返回的值是不确定的。该结构体（timeval）提供微妙级的分辨率。
##返回值
- 成功时返回就绪（可读、可写和异常）文件描述符的总数。
- 如果在超时时间内没有任何文件描述符就绪，select()将返回0。
- 失败时返回-1，并设置errno。

如果在select()等待期间，程序接收到信号，则select()立即返回-1，并设置errno为**EINTR**。
