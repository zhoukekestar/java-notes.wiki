* 下载MySQL压缩包，官网地址[https://dev.mysql.com/downloads/mysql/](https://dev.mysql.com/downloads/mysql/)
  ![qq 20170627095224](https://user-images.githubusercontent.com/7157346/27567479-8d5abac8-5b1e-11e7-9f66-b9bffbb09952.png)
  > 如果安装包的，安装流程过于复杂，但使用会相对简单，用Zip压缩包安装的话，安装只需要解压即可，但对手续使用操作要求更高。

* 在mysql安装目录下，新建`my.ini`文件
  ```
  [mysqld] 
  basedir=D:\ProgramFiles\mysql-5.7.18-winx64
  datadir=D:\ProgramFiles\mysql-5.7.18-winx64\data
  ```


在启动过程中，出现
```
D:\ProgramFiles\mysql-5.7.18-winx64\bin>net start mysql
The MySQL service is starting.
The MySQL service could not be started.

The service did not report an error.

More help is available by typing NET HELPMSG 3534.
```
你可以通过，`win + x` -> 计算机管理 -> Event Viewer -> Custom Views, 查看mysql启动时具体的错误情况。通过具体情况查询解决方法。
![qq 20170627102424](https://user-images.githubusercontent.com/7157346/27568192-fb49eda2-5b22-11e7-8ceb-044ce89398c8.png)