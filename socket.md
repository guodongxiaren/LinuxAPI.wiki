##函数原型
```c
#include <sys/types.h>          /* See NOTES */
#include <sys/socket.h>

int socket(int domain, int type, int protocol);
```
##参数
|domain|描述
|:---:|----
|AF_UNIX|Unix域套接字。同**AF_LOCAL**
|AF_INET|使用IPv4协议的网络通信
|AF_INET6|使用IPv6协议的网络通信
Unix域套接字，用于同一主机上的两个进程间的通信，在同一主机上IPC的时候，它比使用TCP连接通信效率更高。POSIX将其重命名为**AF_LOCAL**以消除它对应Unix操作系统的依赖。实际是一样的。
>AF是Address Family（地址族）的缩写。另有PF（Protocol Family协议族）开头的值，并不常用。
>>POSIX规范指定socket函数的第一个参数使用PF_值，而套接字地址结构(比如sockddr_in）的地址结构使用AF_值。实际上AF_两者都在使用 


