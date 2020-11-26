### List the Jobs for a client
```
list jobs client=myclient-fd
```


### Delete a Volume
In bconsole
```
#get the volume name (get the jobid: list jobs client=myclient-fd)
list volume jobid=33818
purge volume=Vol1240
delete volume=Vol1240
#in directory remove the physical file
rm Vol1240

```