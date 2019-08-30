__**All hosts need the same librsync version**__

[[Fix Problems]]

**Important**
If updating many files (only upload in batches of 500-1000 at a time):
1. Disable all cron entries for csync2 -x
2. Copy all files to source
3. run csync2 -xv 
4. Check with csync2 -T
5. Enable cron jobs

```
force sync from a master (small number of files):
csync2 -xr
For big directories or big files:
csync2 -Bxr 


sync DBs
csync2 -cr /

check sync
csync2 -T

check errors
csync2 -TT


#other aproach

# compare state, and mark dirty,
# using the side you want to use as sync source
only on source# 
csync2 -TIUX /

# sanity check
on source# csync2 -M
on source# csync2 -udv

# actually sync it
on source# csync2 -uv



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