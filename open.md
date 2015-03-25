基于文件描述符的文件打开方式
###函数原型
```c
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>

int open(const char* pathname,int flags);
int open(const char* pathname,int flags,mode_t mode);
int creat(const char* pathname,mode_t mode);
```
>stat是status的缩写

>fcntl是file control的缩写

##参数
###flags
flags字段使用POSIX的几个宏，此时必须包含头文件`<fcntl.h>`才行。
