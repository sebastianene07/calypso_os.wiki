![OS Logo](https://i.ibb.co/VwQWXxK/calypso-OS.png)
 
Device types:
- block devices
- character devices
- network devices (to be added)

All the drivers are nodes in the VFS (virtual file system). The nodes are
part of a tree and are identified by a friendly name which describes the device type.

```
root:#/>ls /dev
root:#/>
/dev/sim_flash                 f 
/dev/rtc0                      f
/dev/ttyUSB0                   f
```


