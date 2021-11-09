### External Checks

**Check mssql database**

```
#!/bin/sh
echo HAPROXY_SERVER_ADDR=$3 > /home/user/sql.log
/usr/local/bin/tsql -H $3 -D DBName -U user -P pass -p 1433 -o q < /home/user/sqlcheck.sql | /usr/bin/grep -o "text"

exit $?

```
* FreeTDS needs to be installed
* Example is for FreeBSD
* "text" is some text that is returned by the query in sqlcheck.sql