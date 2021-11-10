### External Checks

**Check mssql database**

```
#!/bin/sh
echo HAPROXY_SERVER_ADDR=$3 > /home/user/sql.log
/usr/local/bin/tsql -H $3 -D DBName -U haproxy -P pass -p 1433 -o q < /home/user/sqlcheck.sql | /usr/bin/grep -o "text"

exit $?

# FreeTDS needs to be installed
# Example is for FreeBSD
# "text" is some text that is returned by the query in sqlcheck.sql

```

** haproxy.conf **
```
global
  external-check

#on backend
option external-check
external-check command /checks-dir/sqlcheck.sh

```




**On SQL Sever add a read-only user for checks**
```
CREATE LOGIN haproxy WITH PASSWORD='pass', DEFAULT_DATABASE=DBName, CHECK_EXPIRATION=OFF, CHECK_POLICY=OFF
CREATE USER haproxy FOR LOGIN haproxy
ALTER USER haproxy WITH DEFAULT_SCHEMA=db_datareader
EXEC sp_addrolemember N'db_datareader', N'haproxy'
```