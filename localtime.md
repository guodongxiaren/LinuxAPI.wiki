##函数原型
```c
#include <time.h>

struct tm *localtime(const time_t *timep);
```
##描述
将参数中timep代表的秒数转换为结构体tm类型。出现错误时返回NULL。    
注意，此时参数timep中的必须是经过time()初始化过的变量。
所以通常的用法是：
```c
struct tm* t;
time_t currentTime;

time(&currentTime);
t = localtime(&currentTime);
```
**注意返回的tm的年份是从1900开始计数的，月份是从0开始计数的**