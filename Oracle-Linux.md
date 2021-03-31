
### Extra steps for installing Virtualmin on Oracle Linux 8

1. sudo yum -y install @perl

2. Install Webmin from the repo, ej:
```
sudo tee  /etc/yum.repos.d/webmin.repo<<EOF
[Webmin]
name=Webmin Distribution Neutral
baseurl=https://download.webmin.com/download/yum
enabled=1
EOF

sudo rpm --import http://www.webmin.com/jcameron-key.asc

sudo dnf install webmin
```

2. Install Virtualmin
```
# Need the codeready repo (CentOS/RHEL PowerTools repo), we need this for the perl modules, etc
sudo dnf config-manager --set-enabled ol8_codeready_builder 

sudo dnf install postfix dovecot


sudo wget http://software.virtualmin.com/gpl/scripts/install.sh

#Edit the virtualmin install.sh and comment this line:
run_ok "$install_config_manager --set-enabled codeready-builder-for-rhel-$os_major_version-x86_64-rpms" "Enabling Red Hat CodeReady package repository"

#Edit /etc/webmin/dovecot/config with this line:
dovecot_config=/etc/dovecot/dovecot.conf /etc/dovecot.conf

sudo sh install.sh


```