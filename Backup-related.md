**Duplicity**

```
#Install Amazon Cloud Drive backend (Centos 7)
git clone https://github.com/breunigs/duplicity-amazondrive
cd duplicity-amazondrive/
sudo cp amazondrivebackend.py /usr/lib64/python2.7/site-packages/duplicity/backends/
```

```
#List files
duplicity list-current-files amazondrive:///backup

#Backup
duplicity --no-compression --no-encryption /home/user/dir  amazondrive:///backup/user

```


