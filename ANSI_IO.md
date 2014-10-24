##FILE文件指针
```c
typedef struct
{
    int _fd;      //文件代号
    int _cleft;   //文件缓冲区所剩余的字节数
    int _mode;    //文件操作模式
    char *nextc;  //下一个待处理字节的地址（文件内部指针）
    char *buff;   //文件缓冲区首地址
}FILE;
```
