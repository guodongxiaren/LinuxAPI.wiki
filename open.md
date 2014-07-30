##open函数
###头文件：
* sys/types.h
* sys/stat.h
* fcntl.h

>stat是status的缩写

###函数原型：
```c
int open(const char* pathname,int flags);
int open(const char* pathname,int flags,mode_t mode);
int creat(const char* pathname,mode_t mode);
```