### Migrate VM 

1. Create snapshot
```
virsh suspend vm_name
lvcreate -L5G -s -n /dev/vg/kvm1_snapshot /dev/vg/kvm1
virsh resume vmname
```

2. Export a gziped VM
```
dd if=/dev/vg/kvm1_snapshot bs=4096 | gzip -9 -c > /mnt/backup/kvm1.gz
```

or copy it directly to SSH
```
dd if=/dev/vg/kvm1_snapshot bs=4096 | ssh server 'dd of=/dev/vg/kvm1_remote' bs=4096
```

3. Delete the snapshot
```
lvremove -f /dev/vg/kvm1_snapshot
```



