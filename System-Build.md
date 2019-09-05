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