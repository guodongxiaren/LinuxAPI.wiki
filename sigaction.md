本节包括sigaction函数和结构体sigaction两个部分。  
函数sigaction
------------
###函数原型
```c
#include <signal.h>

int sigaction(int signum, const struct sigaction *act,
                 struct sigaction *oldact);
```

结构体sigaction
--------------
###结构体原型
```c
struct sigaction {
    void     (*sa_handler)(int);
    void     (*sa_sigaction)(int, siginfo_t *, void *);
    sigset_t   sa_mask;
    int        sa_flags;
    void     (*sa_restorer)(void);
};
```