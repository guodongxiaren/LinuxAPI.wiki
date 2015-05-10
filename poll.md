##函数原型
```c
#include <poll.h>

int poll(struct pollfd *fds, nfds_t nfds, int timeout);
```
##参数
###fds
[pollfd](#pollfd)结构的数组
###nfds
nfds_t是`unsigned long`类型，据《UNP》所言，该类型过大了。
###timeout


----------
##pollfd
非`typedef`的结构体类型

|成员|类型|说明
|----|----|----
|fd|int|
|events|short|
|revents|short|
events和revents都是`bit masks`。events是输入，revents是输出（返回），其取值可以是如下宏的按位或的结果：

|输入事件bit位|作为events的输入？|作为revents的输出|说明
|---|:-------:|:------:|:------:
|POLLIN|√|√|有数据可读
|POLLRDNORM|√|√|等价于**POLLIN**
|POLLPRI|√|√|高优先级数据可读
|POLLRDHUP|√|√|对等套接字关闭
|**输出事件bit位**|**作为events的输入？**|**作为revents的输出**|**说明**
|POLLOUT|√|√|普通数据可写
|POLLWRNORM|√|√|等价于**POLLOUT**
|POLLWRBAND|√|√|优先级数据可写
|**错误事件bit位**|**作为events的输入？**|**作为revents的输出**|**说明**
|POLLERR||√|发生错误
|POLLHUP||√|发生挂起
|POLLNVAL||√|（invalid）文件描述符没有被打开

>- POLLRDBAND: