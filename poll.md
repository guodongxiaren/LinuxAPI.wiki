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