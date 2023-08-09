# Tips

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