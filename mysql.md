[[mysql replication]]


### Enable remote connections for admin
```
use mysql;
update user set host = '%' where user = 'root';
flush privileges;
quit
```