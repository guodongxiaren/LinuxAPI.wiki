##函数原型
```c
#include <netdb.h>
extern int h_errno;

struct hostent *gethostbyname(const char *name);

#include <sys/socket.h>       /* for AF_INET *//*貌似不加也可以*/
struct hostent *gethostbyaddr(const void *addr,
        socklen_t len, int type);
```




-------
##hostent
用于报错一台主机的完整地址信息
```c
struct hostent {
char  *h_name;            /* 主机的正式名字 */
char **h_aliases;         /* 主机的可选别名，它是一个以空结尾的字符串向量 */
int    h_addrtype;        /* 主机地址类型 */
int    h_length;          /* 每一个地址的长度，以字节为单位 */
char **h_addr_list;       /* 指向主机网络地址数组的指针 */
}
```
###部分字段解释
|字段名|描述|
|-----|-----|
|h_addrtype|它的值是AF_INET或AF_INET6，也可以是其他类型
|h_length|对于IPv4，其值为4，对于IPv6，其值为16
|h_addr_list|主机可能与多个网络连接，因而每一个网络有不同的地址，地址数组以空指针表示结束

-------