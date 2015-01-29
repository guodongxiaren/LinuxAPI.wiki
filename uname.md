##utsname
```c
struct utsname {
	char sysname[];    /* 操作系统名称 (如, "Linux") */
	char nodename[];   /* Name within "some implementation-defined
		             network" */
	char release[];    /* 操作系统发行版本 (如, "2.6.28") */
	char version[];    /* 操作系统版本 */
	char machine[];    /* 硬件标识符 */
	#ifdef _GNU_SOURCE
	char domainname[]; /* NIS 或 YP 域名 */
	#endif
};
```