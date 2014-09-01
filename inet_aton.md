因特网程序使用**inet_aton**和**inet_ntoa**函数实现IP地址和点分十进制串之间的转换。
##函数原型
```c
#include <arpa/inet.h>

/*将一个点分十进制串cp转换位网络字节顺序的IP地址inp*/
int inet_aton(const char *cp,struct in_addr *inp);
/*将一个网络字节顺序的IP地址转换位它所对应的点分十进制串*/
char *inet_ntoa(struct in_addr in);
```
>缩写释义
arpa貌似是ARPANEAT（阿帕网）的缩写。    
n表示network（网络）    
a表示application（应用）

##结构体in_addr
```c
struct in_addr{
    unsigned int s_addr;
};
```
用结构体来保存标量的IP地址，据说是早起套接字接口实现的不幸产物。
##参数
注意，iner_aton的调用传递的是指向结构的指针，而对inet_ntoa的调用传递的是结构本身。
##返回值
* inet_aton 成功返回1，出错返回0。和一般函数的返回值相反
* inet_ntoa 返回点分十进制字符串的指针