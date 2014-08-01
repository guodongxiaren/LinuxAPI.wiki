###函数原型
```c
#include <sys/types.h>
#include <sys/wait.h>

pid_t wait(int *status);
```
###返回值
|-1 |错误|
|---|---|
|其他|被终止的子进程的id|
####错误类型
错误时，系统记录的错误代码**errno**，有两种：

|ECHILD|没有子进程|
|---|---|
|**EINTER**|收到中断信号**signal**，立即返回|