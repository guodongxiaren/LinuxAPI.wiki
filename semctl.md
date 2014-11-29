控制信号量集合、信号量
##函数原型
```c
#include <sys/types.h>
#include <sys/ipc.h>
#include <sys/sem.h>

int semctl(int semid, int semnum, int cmd, ...);
```
##参数
可以有三个参数，也可以有四个参数（利用的可变参数个数的函数定义）。
* semid是信号量集合的标识符，一般由[semget](semget)函数返回。
* semnum为集合中信号量的编号。
  * 如果标识某个信号量，此值为信号量下标（0～n-1）
  * 如果标识整个信号量集合，则设置为0
* cmd为要执行的操作：
  * 共有的IPC四个操作
  * 