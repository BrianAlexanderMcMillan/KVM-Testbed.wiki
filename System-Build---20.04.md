Detail on how the infrastructure has been constructed.
## Hardware
* AMD FX-8320 8 core 1543MHz
* 8GB RAM
* 1off Seagate 1TB
* 2off WD 1TB 7200
## Operating System
Ubuntu server 20.04

Take all the defaults sda for the system disk, sdb and sdc identified as part of existing RAID array. The install correctly created  `/etc/mdadm/mdadm.conf` with the details. 


Create a mount point 

`$ sudo mkdir /kvmroot`

...and then add to /etc/fstab and mount

`/dev/md0 /kvmroot/ ext4 defaults 1 2`

`$ sudo mount -a`

