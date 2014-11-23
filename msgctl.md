msgctl
----------
该函数用来对消息队列的基本属性进行控制、修改。
###函数原型
```
#include <sys/types.h>
#include <sys/ipc.h>
#include <sys/msg.h>

int msgctl(int msqid, int cmd, struct msqid_ds *buf);
```
###参数
* msqid为消息队列标识符。
* cmd为执行的控制命令：
  * `#define IPC_RMID 0`
  * `#define IPC_SET 1`
  * `#define IPC_STAT 2`
  * `#define IPC_INFO 3`
* buf