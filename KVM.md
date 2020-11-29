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

or use zstd
```
dd if=/dev/vg/kvm1_snapshot  | zstd -16vT4 | ssh user@server dd of=/home/user/kvm1.zst
```


3. Delete the snapshot
```
lvremove -f /dev/vg/kvm1_snapshot
```

Example Script
```
virsh suspend node1
lvcreate -L5GB -s -n /dev/vg/node1_s /dev/vg/node1
virsh resume node1
dd if=/dev/vg/node1_s  | zstd -16vT4 | ssh user@server dd of=/home/user/node1.zst
lvremove -f /dev/vg/node1_s
```








