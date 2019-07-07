
- [Export all logins](https://github.com/lvarela/mssql/blob/master/export_logins.sql)
- [sp_who3](https://github.com/lvarela/mssql/blob/master/sp_who3.sql)
- [Backup all DBs](https://github.com/lvarela/mssql/blob/master/backup_all_dbs.sql)
- [Kill sleeping](https://github.com/lvarela/mssql/blob/master/kill_sleeping.sql)
- [Get table sizes](https://github.com/lvarela/mssql/blob/master/get_table_sizes.sql)
- [[Reboot log shipping servers procedure]]

**Shrink log file**
`USE dbname`
`DBCC SHRINKFILE (dbname_log,1)`


**backup log with date/seconds**
```
DECLARE @file varchar(200)
SELECT @file='d:\dbname_' + REPLACE(convert(nvarchar(20),GetDate(),120),':','-') + '.trn'
BACKUP log dbname TO DISK = @file
```


**Single User**
```
ALTER DATABASE [dbname] SET SINGLE_USER WITH NO_WAIT
```

**sqlcmd restore**
```
[full cmd]
sqlcmd -E  -Q "RESTORE DATABASE [DBname] FROM DISK='C:\backup\dbbk\backup\DBname.bak' with replace, move 'DBname' to 'C:\Program Files (x86)\Microsoft SQL Server\MSSQL12.SQLEXPRESS\MSSQL\DATA\DBname.mdf', move 'DBname_log' to 'C:\Program Files (x86)\Microsoft SQL Server\MSSQL12.SQLEXPRESS\MSSQL\DATA\DBname_log.ldf'" 

[using a file]
sqlcmd -S localhost -i C:\scripts\restore.sql  -o C:\scripts\restore.log

```


**What is running in the logs?**
```
SELECT t.[text]
FROM sys.dm_exec_cached_plans AS p
CROSS APPLY sys.dm_exec_sql_text(p.plan_handle) AS t
WHERE t.[text] LIKE N'%something unique about your query%';
```



**Activate xp_cmdshell**
```
-- To allow advanced options to be changed.  
EXEC sp_configure 'show advanced options', 1;  
GO  
-- To update the currently configured value for advanced options.  
RECONFIGURE;  
GO  
-- To enable the feature.  
EXEC sp_configure 'xp_cmdshell', 1;  
GO  
-- To update the currently configured value for this feature.  
RECONFIGURE;  
GO  
```

**Kill All Connections**
```
USE master;
GO
ALTER DATABASE DBNAME
SET SINGLE_USER
WITH ROLLBACK IMMEDIATE;
ALTER DATABASE DBNAME
SET MULTI_USER;
GO 
```

**Backup/Restore from a share**
```
EXEC sp_configure 'show advanced options', 1
GO
RECONFIGURE
GO
EXEC sp_configure 'xp_cmdshell', 1
GO
RECONFIGURE
GO
EXEC xp_cmdshell 'NET USE K: \\sharename\backup pass /USER:username'
restore database [dbname] from disk = 'k:\dbname.bak'
```



**Get SP definition**
```
EXEC sp_helptext N'dbname.dbo.SPName';
```
```
SELECT *
FROM sys.Tables
GO
sp_columns [table]
sp_help [table]
exec sp_stored_procedures 'a%'
exec sp_stored_procedures @sp_name = 'a%'
```

**Create DB, Tables and Login**
```
create database dbname;
use dbname;
create table account( email varchar(64) primary key, pass varchar(32) not null);
create login dbname_usr with password='pass', default_database=dbname;
alter login dbname_usr enable;
grant control to dbname_usr;
ALTER AUTHORIZATION ON DATABASE::dbname TO dbname_usr;
```



