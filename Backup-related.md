
**Backup LVM volume to remote server (usefull for KVM VMs)**
```
lvcreate -L10G -s -n /dev/vglvm/kvm001_img_snapshot /dev/vglvm/kvm001_img

# gzipped file
dd if=/dev/vglvm/kvm001_img_snapshot bs=4096 | ssh name@backup.myserver.com 'gzip -c > /home/backup/kvm001_img.gz'

#full image
dd if=/dev/vglvm/kvm001_img_snapshot bs=4096 | ssh -C name@backup.myserver.com 'dd of=/home/backup/kvm001_img bs=4096'

lvremove -f /dev/vglvm/kvm001_img_snapshot


```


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


