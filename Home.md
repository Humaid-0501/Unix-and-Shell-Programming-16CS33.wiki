# Welcome to the Unix-and-Shell-Programming-16CS33 wiki!
Name- Humaid Desai
USN- 2GI17CS043
Roll no-47

## Command
## **efibootmgr:**
 **Description -**
 efibootmgr is a userspace application used to modify the Intel Extensible Firmware Interface (EFI) Boot Manager. This application can create and destroy boot entries, change the boot order, change the next running boot option and more.To list current settings, just use 'efibootmgr'.
![](https://www.linuxbabe.com/wp-content/uploads/2016/09/efibootmgr.png)
This command allows you to view the default boot entry (BootCurrent), boot order and all boot entries. Each boot entry is identified by a boot number in hex. The asterisk (*) means the boot entry is active.

## Options:
### **-a**
Sets a boot entry active. A boot entry followed by asterisk indicates that it’s active. Otherwise it’s inactive. To set a boot entry active, run: **`sudo efibootmgr -b <bootnum> -a`**

### **-b**
-b option specify the boot number.-B option deletes that boot number. Let’s say you have installed multiple Linux distributions on a hard disk so you have multiple boot entries just like the above screenshot. And now you deleted a Linux distro but the boot entry is still there. To remove the respective boot entry, run: **`sudo efibootmgr -b <bootnum> -B`**

