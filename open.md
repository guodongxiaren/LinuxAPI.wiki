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
可以是下面几个宏的逻辑或组合。

|常用宏|描述
|---|---
|*O_RDONLY*|只读
|*O_WRONLY*|只写
|*O_RDWR*|可读写
|*O_APPEND*|把数据写到文件末尾
|*O_CREAT*|创建文件，需要指定第餐个参数mode
|*O_EXCL*|与`O_CREAT`联用，如果文件已存在则返回错误
|*O_TRUNC*|将清空文件的内容

>`O_EXCL`的EXCL是Exclusive（排他的，专有的）的缩写
>>如果在打开已有文件的时候，没有使用`O_TRUNC`参数，而只是将fd的偏移置为文件头，
这样会有问题，即之前的内容没有没删除，而是逐个覆盖。如果第二次输入的内容少于文件本身的内容，
则会出现问题。

-----------

    一个进程当前有哪些打开的文件描述符可以通过/proc/进程ID/fd目录查看