# Tips

## mysql master and slave syncup

MySQL的主从复制是一种数据库复制技术，它允许将主服务器（Master）的数据更改复制到一个或多个从服务器（Slave）。主从复制可以用于数据备份、负载均衡和数据仓库同步等多种场景。以下是实现MySQL主从复制的基本步骤：

1. **配置主服务器（Master）：**
   - 确保主服务器的`server-id`是唯一的。
   - 开启二进制日志（Binary Log），在`my.cnf`或`my.ini`配置文件中设置`log_bin`。
   - 重启MySQL服务以应用配置更改。

2. **创建复制用户：**
   - 在主服务器上创建一个具有复制权限的用户，这个用户将在从服务器上用来连接主服务器。

   ```sql
   CREATE USER 'replica'@'%' IDENTIFIED BY 'password';
   GRANT REPLICATION SLAVE ON *.* TO 'replica'@'%';
   FLUSH PRIVILEGES;
   ```

3. **锁定主服务器上的数据：**
   - 如果需要，可以在主服务器上执行`FLUSH TABLES WITH READ LOCK;`来锁定所有表，以确保在复制初始化时数据的一致性。

4. **获取主服务器的二进制日志文件名和位置：**
   - 在主服务器上执行`SHOW MASTER STATUS;`来获取当前的二进制日志文件名和位置。

5. **配置从服务器（Slave）：**
   - 确保从服务器的`server-id`与主服务器的不同。
   - 在从服务器的配置文件中添加以下行：
     ```
     replicate-do-db = your_database_name
     ```
     这行配置是可选的，用于指定只复制特定的数据库。

6. **在从服务器上启动复制：**
   - 在从服务器上执行`CHANGE MASTER TO`命令，指定主服务器的相关信息，包括二进制日志文件名和位置，以及复制用户的用户名和密码。

   ```sql
   CHANGE MASTER TO
     MASTER_HOST='master_ip',
     MASTER_USER='replica',
     MASTER_PASSWORD='password',
     MASTER_LOG_FILE='master_log_file_name',
     MASTER_LOG_POS=master_log_pos;
   ```

7. **启动从服务器复制进程：**
   - 在从服务器上执行`START SLAVE;`来启动复制进程。

8. **检查复制状态：**
   - 使用`SHOW SLAVE STATUS\G;`来检查复制的状态，确认复制是否正常工作。

9. **解锁主服务器上的数据：**
   - 如果之前锁定了主服务器的数据，现在可以执行`UNLOCK TABLES;`来解锁。

10. **监控和维护：**
    - 定期检查复制状态和性能，确保复制的连续性和数据的一致性。

请注意，这些步骤是一个基本的概述，实际部署时可能需要根据具体的网络环境、安全要求和业务需求进行调整。此外，MySQL 5.7及更高版本引入了组复制（Group Replication）和InnoDB Cluster等高级复制功能，它们提供了更多的复制选项和容错能力。


## start mysql in docker

```
docker run -d -p 3306:3306 
--restart=always 
--privileged=true 
-v /data/mysql:/var/lib/mysql 
-e MYSQL_ROOT_PASSWORD=123456 
-e MYSQL_ROOT_HOST=% 
-e MYSQL_DATABASE=report 
--name mysql mysql:5.7-arm-8
```

* or use docker compose

```

version: "3"
services:
    db:
      container_name: db
      image: mysql
      privileged: true
      restart: always
      ports:
       - "3306:3306"  
      environment:
         - MYSQL_ROOT_HOST=%
         - MYSQL_ROOT_PASSWORD=mysql
         - MYSQL_DATABASE=db

      volumes:
         - /home/${USER}/db/mysql/data:/var/lib/mysql
         - /home/${USER}/db/mysql/init:/docker-entrypoint-initdb.d/:ro
```

refer to https://stackoverflow.com/questions/29145370/how-can-i-initialize-a-mysql-database-with-schema-in-a-docker-container


## Cannot connect MySQL and got the following error

```
mysql.connector.errors.InterfaceError: 2003: Can't connect to MySQL server on 'localhost:3306' (111 Connection refused)
```

the port is not listen by mysqld because the config option of my.cnf

```
# Don't listen on a TCP/IP port at all. This can be a security enhancement,
# if all processes that need to connect to mysqld run on the same host.
# All interaction with mysqld must be made via Unix sockets or named pipes.
# Note that using this option without enabling named pipes on Windows
# (via the "enable-named-pipe" option) will render mysqld useless!
#
# commented in by xampp security
#skip-networking
skip-networking
```
refer to https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_skip_networking
## change root password

```
use mysql;
update user set password=password('P@ss1234') where user='root';
flush privileges;

```

## add user

```
create database dvwa;
create user dvwa@localhost identified by 'p@ssw0rd';
grant all on dvwa.* to dvwa@localhost;
flush privileges;
```

# Scripts
## How to connect MySQL in Python?
refer to https://github.com/walterfan/devops-script/blob/master/util/MySQLClient.py