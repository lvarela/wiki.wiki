### Disk Operations
```
#get disk names
sysctl hw.disknames

#get raid info
doas bioctl softraid0

#rebuild raid 
#sd2 is the good drive
doas disklabel sd2 > layout  
#sd3 is the new drive
doas disklabel -R sd3 layout
rm layout
#sd5 is the raid and sd3a is the new drive partition
doas bioctl -R /dev/sd3a sd5
```


### X11 Fonts
```
#Install TTF font
Copy fonts to /usr/X11R6/lib/X11/fonts/TTF/
doas /usr/X11R6/bin/fc-cache -v
```

### Make Java programs work and look good 
```
#Execute this before your java app, for ex. in a shell script.
export _JAVA_OPTIONS='-Dawt.useSystemAAFontSettings=gasp -Dawt.useSystemAAFontSettings=on -Dswing.aatext=true -Dsun.java2d.xrender=true'
export _JAVA_AWT_WM_NONREPARENTING=1
```
 
### Run DataGrip (and other Jetbrains apps)
```
Just need to add this 2 lines before calling the jar on datagrip.sh
JAVA_LOCATION="/usr/local/jdk-11"
JDK="/usr/local/jdk-11"
```



