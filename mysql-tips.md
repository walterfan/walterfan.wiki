# Tips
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
```

```