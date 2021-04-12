### Restart mysql replication

```
#on slave
mysql> STOP SLAVE;

#on master
mysql> RESET MASTER;
mysql> FLUSH TABLES WITH READ LOCK;

#perform a dump
sudo mysqldump -u root -p dbname > dbname.sql

mysql> UNLOCK TABLES;

#on slave
sudo mysql -u root -p dbname < dbname.sql

#on master
show master status;
#write the result


#on slave - use the results
mysql> RESET SLAVE;
mysql> CHANGE MASTER TO MASTER_LOG_FILE='mysql-bin.000001', MASTER_LOG_POS=1;
mysql> START SLAVE;

#now check for errors on slave
show slave status;





```