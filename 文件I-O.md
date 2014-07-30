文件I/O
=======
文件I/O方式分为两种：
* 基于文件描述符的I/O操作（Linux系统API）
* 基于数据流的I/O操作（标准C）

##基于文件描述符的I/O
###open
头文件：
* sys/types.h
* sys/stat.h
* fcntl.h

>stat是status的缩写

函数原型：
```c
int open(const char* pathname,int flags);
int open(const char* pathname,int flags,mode_t mode);
int creat(const char* pathname,mode_t mode);
```

