## On CentOS 7

### Mail: Edit ~/etc/mail.rc (su into the OMDs instance user)

```
set smtp=smtp.myserver.net:587
set smtp-auth-user=myuser
set smtp-auth-password=mypass
set smtp-auth=login
set ssl-verify=ignore

```
### check_http (Check using hostname)
In config put $HOSTNAME$ on Virtual Host textbox.


### Confugure Client 

**Centos**
```
sudo yum install check-mk-agent xinetd
sudo vim /etc/xinetd.d/check-mk-agent
Edit the line "only_from" with tha IPs that are allowed to monitor
sudo systemctl enable xinetd
sudo systemctl start xinetd

Open 6556 TCP port on firewall
 
```