Welcome to the Banana PI R1 Image Buildlib wiki!

This ImageLib focus are here for HEADLESS Banana PI R1 only with featger Rich kernel .

LIB=/path/to/banana-pi-R1-Buildlib


1.) kernel .deb pkg build 

-  use $LIB/build_env.sh  to install depend software
- copy $LIB/etc/kernel* to /etc/
-  use $LIB/build_kernel.sh to create debian kernel pkg

2.) Backup /boot
 I Backup /boot 
- mkdir /boot.save
- cp -rp /boot/* /boot.save/

II : install kernel
- install fresh Build kernel

III : update boot.scr
- edit /boot/boot-next.cmd
- create & exec /boot/mkboot

Then reboot


.. if nothing had gone wrong , then your new kernel been aktive and old can be removed

If boot failed:
 - mount sd card on any linux to i.e /mnt
 - rename /mnt/boot to i.e /mnt/boot.bug
 - cp -rp /mnt/boot.save /mnt/boot 
 sync, umount sdcard
 
- boot again and analyze the error. 
- If you discover an BUG open an issue.

more to be witten ...
 
