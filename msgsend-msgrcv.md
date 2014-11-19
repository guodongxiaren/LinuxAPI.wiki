这是一对函数，用于消息队列的发送和接收
###描述
msgsnd函数用于将新的消息添加到消息队列的尾端。  
msgrcv函数用于从消息队列中读取msqid指定的消息
###函数原型
```c
#include <sys/types.h>
#include <sys/ipc.h>
#include <sys/msg.h>

int msgsnd(int msqid, const void *msgp, size_t msgsz, int msgflg);

ssize_t msgrcv(int msqid, void *msgp, size_t msgsz, long msgtyp,
                      int msgflg);
```
###参数
- [x] msgsnd
* msqid：消息队列标识符(由[msgget](msget)生成)
* msgp：指向用户自定义的缓冲区（[msgp](#msgp)）
* msgsz:
* msgflg:
- [x] msgrcv
* msqid：消息队列标识符
* msgp：指向用户自定义的缓冲区（[msgp](#msg)）
















####msgp
```c
struct msgbuf{
    long mtype;
    char mtext[1];
};
```