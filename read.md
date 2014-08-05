##函数原型
```c
#include <unistd.h>

ssize_t read(int fd, void *buf, size_t nbyte);
ssize_t pread(int fd, void *buf, size_t nbyte, off_t offset);
```
##参数
|参数|描述|
|:---:|----|
|fd|文件描述符|
|buf|读取的数据存放在buf指针指向的缓冲区|
|nbyte|读取的字节数|
##返回值
若果函数执行成功，返回读取的**字节数**，如果遇到EOF，则返回**0**。出错返回**-1**。
* 当我指定要读取100个字节的时候，在读完30个字节后，遇到了EOF，那么这时立即返回30，接下来继续执行read函数的时候返回0。