* 下载MySQL压缩包，官网地址[https://dev.mysql.com/downloads/mysql/](https://dev.mysql.com/downloads/mysql/)
  ![qq 20170627095224](https://user-images.githubusercontent.com/7157346/27567479-8d5abac8-5b1e-11e7-9f66-b9bffbb09952.png)
  > 如果安装包的，安装流程过于复杂，但使用会相对简单，用Zip压缩包安装的话，安装只需要解压即可，但对手续使用操作要求更高。

* 解压文件
* 使用`管理员模式`打开`命令行`，并进入mysql安装目录的bin目录下，输入`mysqld --initialize-insecure`, 在此之后，安装目录就出出现data文件夹
  ![qq 20170627103524](https://user-images.githubusercontent.com/7157346/27568456-815ab538-5b24-11e7-93ca-66d2158593ff.png)

* 安装mysql到系统的服务中（这就是为什么需要用管理员权限打开命令行的原因）
  ```
  D:\ProgramFiles\mysql-5.7.18-winx64\bin>mysqld -install
  Service successfully installed.
  ```
* 启动mysql服务
  ```
  D:\ProgramFiles\mysql-5.7.18-winx64\bin>net start mysql
  The MySQL service is starting.
  The MySQL service was started successfully.
  ```

所有的步骤：
![qq 20170627103838](https://user-images.githubusercontent.com/7157346/27568540-022ce3f2-5b25-11e7-885d-8ad4978779ea.png)
  
之后，需要：
* 服务中移除mysql的，可以使用`mysqld -remove`
* 关闭mysql服务的，使用`net stop mysql` 
* 启动mysql服务的，使用`net start mysql`

不想敲命令的，你也可以通过任务管理器去开启，关闭等操作：
![qq 20170627103856](https://user-images.githubusercontent.com/7157346/27568541-0233dfb8-5b25-11e7-9686-a6e79ddab575.png)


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


参考：
* [after-install-mysql-doesn-start-windows10-source-install](https://stackoverflow.com/questions/34448628/after-install-mysql-doesn-start-windows10-source-install)
* [cant-open-and-lock-privilege-tables-table-mysql-user-doesnt-exist](https://stackoverflow.com/questions/34516664/cant-open-and-lock-privilege-tables-table-mysql-user-doesnt-exist)
