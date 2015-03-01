设置互斥锁属性对象（**pthread_mutexattr_t**）的属性
##函数原型
```c
#include <pthread.h>

int pthread_mutexattr_settype(pthread_mutexattr_t *attr, int kind);
```
##参数
- attr是要设置属性的互斥锁属性对象
- kind是互斥锁的种类（即属性）

##返回值
成功返回0，失败返回**非0**的错误代码

##属性种类
###递归锁（PTHREAD_MUTEX_RECURSIVE）
递归锁维护一个锁的数量。同一线程可以多次加锁，每加锁一次，锁的数量加1。解锁一次，锁的数量减一，直到锁的数量为0，该锁被释放。  
当线程解锁其他线程的递归锁的时候，解锁会失败。
###错误检查锁（PTHREAD_MUTEX_ERRORCHECK）
锁的每一个操作都会进行错误检查，因此错误检查锁较慢，但是容易调试，便于发现一个应用程序在哪里违反了锁的规则。