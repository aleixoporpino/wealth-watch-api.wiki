Install MySQL 8 and create the schema running:
```mysql
CREATE SCHEMA IF NOT EXISTS wealth_watch;
```

Create a file in your $HOME named `.spring-boot-devtools.properties` with the following:

```
mysql.username = your_root_username
mysql.password = your_root_password
```