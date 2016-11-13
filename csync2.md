[[Fix Problems]]

```
force sync from a master
csync2 -xr

sync DBs
csync2 -cr /

check sync
csync2 -T

check errors
csync2 -TT
```


**example**
```
nossl * *;

group nevcdn
{
        host cdn102a;
        host cdn103a;

        key /etc/csync2/csync2.key;

        include /var/www;
        exclude *~ .*;
}
```
[[csync2_cron]]