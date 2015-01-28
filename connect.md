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
- addr是要连接的远程套接字的地址，依据通信域的不同而不同

|通信域|addr|
|----|-----
|AF_UNIX|sockaddr_un
|AF_INET|sockaddr_in
|AF_INET6|sockaddr_in6
- addrlen为套接字地址结构的长度，属于**值参数**。POSIX建议socklen_t定义为uint32_t。  

