## Checks and s/w install
Check that the hardware supports virtualisation - anything greater than zero is good news.
```
$ egrep -c '(vmx|svm)' /proc/cpuinfo
8

```
Install kvm checker and run
```
sudo apt install cpu-checker
sudo kvm-ok
INFO: /dev/kvm exists
KVM acceleration can be used
```
Install KVM and then check that it is running after the install
```
$ sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager
```
* qemu-kvm - software that provides hardware emulation for the KVM hypervisor.
* libvirt-daemon-system - configuration files to run the libvirt daemon as a system service.
* libvirt-clients - software for managing virtualization platforms.
* bridge-utils - a set of command-line tools for configuring ethernet bridges.
* virtinst - a set of command-line tools for creating virtual machines.
* virt-manager - an easy-to-use GUI interface and supporting command-line utilities for managing virtual machines through libvirt.

Once the packages are installed, the libvirt daemon will start automatically. You can verify it by typing:
```
$ service libvirtd status
● libvirtd.service - Virtualization daemon
   Loaded: loaded (/lib/systemd/system/libvirtd.service; enabled; vendor preset: enabled)
   Active: active (running) since Thu 2019-09-05 15:59:08 BST; 58s ago
     Docs: man:libvirtd(8)
           https://libvirt.org
 Main PID: 10207 (libvirtd)
    Tasks: 19 (limit: 32768)
   CGroup: /system.slice/libvirtd.service
           ├─10207 /usr/sbin/libvirtd
           ├─10672 /usr/sbin/dnsmasq --conf-file=/var/lib/libvirt/dnsmasq/default.conf --leasefile-ro --dhcp-script=/usr/lib
           └─10673 /usr/sbin/dnsmasq --conf-file=/var/lib/libvirt/dnsmasq/default.conf --leasefile-ro --dhcp-script=/usr/lib

Sep 05 15:59:08 dido systemd[1]: Started Virtualization daemon.
Sep 05 15:59:14 dido dnsmasq[10672]: started, version 2.79 cachesize 150
Sep 05 15:59:14 dido dnsmasq[10672]: compile time options: IPv6 GNU-getopt DBus i18n IDN DHCP DHCPv6 no-Lua TFTP conntrack i
Sep 05 15:59:14 dido dnsmasq-dhcp[10672]: DHCP, IP range 192.168.122.2 -- 192.168.122.254, lease time 1h
Sep 05 15:59:14 dido dnsmasq-dhcp[10672]: DHCP, sockets bound exclusively to interface virbr0
Sep 05 15:59:14 dido dnsmasq[10672]: reading /etc/resolv.conf
Sep 05 15:59:14 dido dnsmasq[10672]: using nameserver 127.0.0.53#53
Sep 05 15:59:14 dido dnsmasq[10672]: read /etc/hosts - 7 addresses
Sep 05 15:59:14 dido dnsmasq[10672]: read /var/lib/libvirt/dnsmasq/default.addnhosts - 0 addresses
Sep 05 15:59:14 dido dnsmasq-dhcp[10672]: read /var/lib/libvirt/dnsmasq/default.hostsfile

```
To be able to create and manage virtual machines, you’ll need to add your user to the “libvirt” and “kvm” groups. To do that, enter:
```
$ sudo usermod -aG libvirt $USER
$ sudo usermod -aG kvm $USER
```

Edit `/etc/netplan/01-netcfg.yaml` to add a bridge. In my case I've fixed the IP at the DHCP server.

```

network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      dhcp4: no

  bridges:
    br0:
      interfaces: [enp3s0]
      dhcp4: yes
```