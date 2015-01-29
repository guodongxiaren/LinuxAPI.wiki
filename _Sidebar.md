<div align="center">
<a href="home">
<img src=http://upload.wikimedia.org/wikipedia/commons/thumb/b/b0/NewTux.svg/150px-NewTux.svg.png />
</a>
</div>
####[基本概念](基本概念)
- [x] 时间
* [gettimeofday](gettimeofday)
* [getitimer](getitimer)

####[内存管理](内存管理)<kbd>ANSI C</kbd>
####[系统管理](系统管理)
* [getpwuid](getpwuid)
* [getgrgid](getgrgid)

####[文件I/O](文件I O)
- [x] 基于文件描述符
* [open](open)
* [read](read)
* [write](write)
- [x] [基于数据流](ANSI_IO) <kbd>ANSI C</kbd>
* [fopen](fopen)
* [fclose](fclose)
* [fputc/fgetc](fputc-fgetc)
* [fputs/fgets](fputs-fgets)
* [feof/ferror](feof-ferror)
* [fseek/rewind](fseek-rewind)
* [ftell](ftell)

####[文件操作](文件操作)
* [chown](chown)
* [getcwd](getcwd)
* [rename](rename)
* [stat](stat)

####[进程控制](进程控制)
* [fork](fork)
* [exec系列函数](exec)
* [wait](wait)

###----------[进程通信](进程通信)----------
####管道
* [pipe](pipe)
* [mkfifo](mkfifo)

####[信号处理](信号处理)
* [kill](kill)
* [sigaction](sigaction)

####[XSI IPC](XSI-IPC)
- [x] [消息队列](消息队列)
  * [ftok](ftok)
  * [msgget](msgget)
  * [msgsnd/msgrcv](msgsnd msgrcv)
  * [msgctl](msgctl)
- [x] [信号量](信号量)
  * [semget](semget)
  * [semctl](semctl)
  * [semop](semop)
- [x] [共享内存](共享内存)
  * [shmget](shmget)
  * [shmctl](shmctl)
  * [shmat/shmdt](shmat-shmdt)

####[网络编程](网络编程)
* [字节序转换函数](字节序转换函数)
* [地址转换函数](地址转换函数)
* [主机](主机)
* [服务](服务)
* [套接字](套接字)
* [socket](socket)
* [socketpair](socketpair)
* [shutdown](shutdown)
* [bind](bind)
* [connect](connect)
* [listen](listen)
* [accept](accept)

####[多线程](线程)
* [pthread_create](pthread_create)
* [pthread_exit](pthread_exit)
* [pthread_join](pthread_join)