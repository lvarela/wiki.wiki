
**Copy SSH public key to server**
```
cat ~/.ssh/id_rsa.pub | ssh $1 -p $2 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```


**Find a file and delete all instances**
```
find . -name "jtds-1.2.5.jar" -exec rm -f {} \;
```