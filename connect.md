客户端函数。属于进程到内核的传递套接字地址结构的函数。
##函数原型
```c
#include <sys/types.h>  /* POSIX.1-2001以及Linux都不需要包含此头文件 */
#include <sys/socket.h>

int connect(int sockfd, const struct sockaddr *addr,
                   socklen_t addrlen);
```
##参数
- sockfd必须是套接字描述符
- addr是要连接的远程套接字的地址，依据通信域的不同而不同（使用的时候需要进行类型转换）:

|通信域|addr|
|----|-----
|AF_UNIX|sockaddr_un
|AF_INET|sockaddr_in
|AF_INET6|sockaddr_in6
- addrlen为套接字地址结构的长度，属于**值参数**。POSIX建议socklen_t定义为uint32_t。  

##返回值
成功返回0，失败返回-1，并设置errno。可能的错误条件有：

|errno|描述
|-----|----
|EBADD|参数socket不是合法的套接字描数字
|EALREADY|已经有一悬挂的连接正在被处理
|ETIMEDOUT|建立连接的时间限已过而未能建立连接
|ECONNREFUSED|服务端拒绝此连接
|EINTR|建立连接的企图被捕获的信号所中断
