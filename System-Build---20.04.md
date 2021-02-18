Detail on how the infrastructure has been constructed.
## Hardware
* AMD FX-8320 8 core 1543MHz
* 8GB RAM
* 1off Seagate 1TB
* 2off WD 1TB 7200
## Operating System
Ubuntu server 20.04

Take all the defaults sda for the system disk, sdb and sdc identified as part of existing RAID array. The install correctly created  `/etc/mdadm/mdadm.conf` with the details. 

### Storage
Create a mount point 

`$ sudo mkdir /kvmroot`

...and then add to /etc/fstab 

`/dev/md0 /kvmroot/ ext4 defaults 1 2`
...and then mount
`$ sudo mount -a`

### Firewall rules
Allow RDP & SSH from the LAN
```
sudo ufw enable
sudo ufw allow from 192.168.100.0/24 to any port 3389
sudo ufw allow from 127.0.0.1 to any port 3350
sudo ufw allow from 127.0.0.1 to any port 3389
sudo ufw allow from 192.168.100.0/24 to any port 22
```
Check it worked
```
$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22                         ALLOW IN    192.168.100.0/24
3389                       ALLOW IN    192.168.100.0/24
3350                       ALLOW IN    127.0.0.1
3389                       ALLOW IN    127.0.0.1

```

### RDP
Install Gnome desktop 
```
$ sudo apt update
$ sudo apt install ubuntu-desktop
```

Install Xrdp and confirm that it has started

```
$ sudo apt install xrdp
$ sudo systemctl status xrdp
● xrdp.service - xrdp daemon
     Loaded: loaded (/lib/systemd/system/xrdp.service; enabled; vendor preset: enabled)
     Active: active (running) since Thu 2021-02-18 11:49:38 UTC; 24s ago
       Docs: man:xrdp(8)
             man:xrdp.ini(5)
   Main PID: 39765 (xrdp)
      Tasks: 1 (limit: 37753)
     Memory: 1.8M
     CGroup: /system.slice/xrdp.service
             └─39765 /usr/sbin/xrdp

Feb 18 11:49:37 dido xrdp[39763]: (39763)(140302480660288)[INFO ] address [0.0.0.0] port [3389] mode 1
Feb 18 11:49:37 dido xrdp[39763]: (39763)(140302480660288)[INFO ] listening to port 3389 on 0.0.0.0
Feb 18 11:49:37 dido xrdp[39763]: (39763)(140302480660288)[INFO ] xrdp_listen_pp done
Feb 18 11:49:37 dido xrdp[39763]: (39763)(140302480660288)[DEBUG] Closed socket 7 (AF_INET6 :: port 3389)
Feb 18 11:49:37 dido systemd[1]: xrdp.service: Can't open PID file /run/xrdp/xrdp.pid (yet?) after start: Operation not permitted
Feb 18 11:49:38 dido systemd[1]: Started xrdp daemon.
Feb 18 11:49:39 dido xrdp[39765]: (39765)(140302480660288)[INFO ] starting xrdp with pid 39765
Feb 18 11:49:39 dido xrdp[39765]: (39765)(140302480660288)[INFO ] address [0.0.0.0] port [3389] mode 1
Feb 18 11:49:39 dido xrdp[39765]: (39765)(140302480660288)[INFO ] listening to port 3389 on 0.0.0.0
Feb 18 11:49:39 dido xrdp[39765]: (39765)(140302480660288)[INFO ] xrdp_listen_pp done
```
By default Xrdp uses the /etc/ssl/private/ssl-cert-snakeoil.key file that is readable only by members of the “ssl-cert” group. Run the following command to add the xrdp user to the group and restart the server:
```
$ sudo adduser xrdp ssl-cert
Adding user `xrdp' to group `ssl-cert' ...
Adding user xrdp to group ssl-cert
Done.
$ sudo systemctl restart xrdp
```


