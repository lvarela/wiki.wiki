
### Extra steps for installing Virtualmin on Oracle Linux 8

```
# This is the same as CentOS/RHEL PowerTools repo, we need this for the perl modules
sudo dnf config-manager --set-enabled ol8_codeready_builder 

#Edit the virtualmin install.sh and comment this line:
run_ok "$install_config_manager --set-enabled codeready-builder-for-rhel-$os_major_version-x86_64-rpms" "Enabling Red Hat CodeReady package repository"

#Edit /etc/webmin/dovecot/config with this line:
dovecot_config=/etc/dovecot/dovecot.conf /etc/dovecot.conf




```