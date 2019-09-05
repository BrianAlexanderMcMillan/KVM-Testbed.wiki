Detail on how the infrastructure has been constructed.
## Hardware
* AMD FX-8320 8 core 1543MHz
* 8GB RAM
* 1off Seagate 1TB
* 2off WD 1TB 7200
## Operating System
Ubuntu desktop 18.04
### Partitions
Manual partitions of seagate
* /boot 1GB
* /swap 32GB - anticipating RAM increase to 32GB
* / remainder
### Software
Standard install after setting up the partitions
### Addtional software
XRDP - real stinker as many of the dependencies are not included in 18.04 as expected.

```
sudo apt install net-tools
sudo apt install xrdp
sudo apt install xrsudo systemctl status xrdp
sudo systemctl status xrdp
sudo nano /etc/xrdp/xrdp.ini
```
add 'exec startxfce4' at the end of the file
```
sudo apt install xfce4 xfce4-goodies xorg dbus-x11 x11-xserver-utils
sudo apt install xfce4-terminal
sudo sed -i.bak '/fi/a #xrdp multiple users configuration \n xfce-session \n' /etc/xrdp/startwm.sh
sudo apt-get install xorgxrdp
sudo apt-get install xserver-xorg-core
sudo apt-get install xorg-video-abi-23
sudo apt-get install xorgxrdp
sudo apt-get install xserver-xorg-input-all
sudo /etc/init.d/xrdp restart
```
Install ssh server
`sudo apt install openssh-server`

Firewall rules
Allow RDP & SSH from the LAN
```
sudo ufw allow from 192.168.100.0/24 to any port 3389
sudo ufw allow from 127.0.0.1 to any port 3350
sudo ufw allow from 127.0.0.1 to any port 3389
sudo ufw allow from 192.168.100.0/24 to any port 22
```
Check it worked
```
sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
3389                       ALLOW IN    192.168.100.0/24          
22                         ALLOW IN    192.168.100.0/24          
3350                       ALLOW IN    127.0.0.1                 
3389                       ALLOW IN    127.0.0.1 
```
### Setup RAID storage for KVM 
Check for the storage
```
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINT
NAME     SIZE FSTYPE   TYPE MOUNTPOINT
fd0        4K          disk 
loop0      4M squashfs loop /snap/gnome-calculator/406
loop1   42.8M squashfs loop /snap/gtk-common-themes/1313
loop2   14.8M squashfs loop /snap/gnome-characters/296
loop3   88.5M squashfs loop /snap/core/7270
loop4    3.7M squashfs loop /snap/gnome-system-monitor/100
loop5  149.9M squashfs loop /snap/gnome-3-28-1804/67
loop6   1008K squashfs loop /snap/gnome-logs/61
loop7   54.4M squashfs loop /snap/core18/1066
loop8   54.4M squashfs loop /snap/core18/1098
loop9   88.7M squashfs loop /snap/core/7396
loop10  14.8M squashfs loop /snap/gnome-characters/317
loop11 149.9M squashfs loop /snap/gnome-3-28-1804/71
sda    931.5G          disk 
├─sda1   976M ext4     part /boot
├─sda2     1K          part 
├─sda5  29.8G swap     part [SWAP]
└─sda6 900.8G ext4     part /
sdb    931.5G          disk 
└─sdb1 931.5G ext4     part 
sdc    931.5G          disk 
└─sdc1 931.5G ext4     part 
sr0     1024M          rom  
```
Will use sdb & sdc which are the two WD HDDs

```
sudo apt-get install mdadm
sudo mdadm --create --verbose /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
cat /proc/mdstat
```
Get the array configuration and add it to `/etc/mdadm/mdadm.conf` to ensure it fires up at boot time.
```

sudo mdadm --detail --scan --verbose 
ARRAY /dev/md0 level=raid1 num-devices=2 metadata=1.2 name=dido:0 UUID=5f88849a:45aa603b:c0c9554b:81fa98c3
   devices=/dev/sdb,/dev/sdc

```
Add a filesystem
```
sudo mkfs.ext4 /dev/md0
mke2fs 1.44.1 (24-Mar-2018)
Creating filesystem with 244157616 4k blocks and 61046784 inodes
Filesystem UUID: 7a200661-599c-404c-9140-323a905fe8c0
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
	4096000, 7962624, 11239424, 20480000, 23887872, 71663616, 78675968, 
	102400000, 214990848

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (262144 blocks): done
Writing superblocks and filesystem accounting information: done     

```
Create a mount point 

`sudo mkdir /kvmroot`

...and then add to /etc/fstab and mount

`/dev/md0 /kvmroot/ ext4 defaults 1 2`

```

sudo mount -a
df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            3.6G     0  3.6G   0% /dev
tmpfs           747M  2.0M  745M   1% /run
/dev/sda6       886G  5.3G  836G   1% /
/dev/sda1       945M  113M  768M  13% /boot
/dev/md0        916G   77M  870G   1% /kvmroot

```