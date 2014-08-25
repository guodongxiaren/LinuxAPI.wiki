##函数原型
```c
#include <sys/types.h>
#include <grp.h>

struct group *getgrnam(const char *name);
struct group *getgrgid(gid_t gid);
int getgrnam_r(const char *name, struct group *grp,
         char *buf, size_t buflen, struct group **result);

int getgrgid_r(gid_t gid, struct group *grp,
         char *buf, size_t buflen, struct group **result);
```
>缩写含义
**getgrnam**--->get group name
**getgruid**--->get group uid

