### Backup using rclone
```
rclone -v copy /var/lib/vz/dump/$1  oci-s3:kvm4/
```

### Proxmox 6 to 7 on OVH

```
#before installing

apt install ifupdown2

#Edit /etc/network/interfaces

auto lo
iface lo inet loopback

auto eth0
iface eth0 inet manual


iface vmbr0 inet static                                                                                                   
  address 192.168.1.194                                                                                                   
  hwaddress ac:1f:6b:6a:4b:16 # MAC address of the NIC, required since Proxmox 7.0                                        
  netmask 255.255.255.0                                                                                                   
  gateway 192.168.1.254                                                                                                   
  bridge_ports eth0                                                                                                       
  bridge_stp off                                                                                                          
  bridge_fd 1 

```