# Virtualbox
***
* Install Virtualbox on a **NON-VM** workstation
* Install a OS ISO/OVF (not always needed, Virtualbox can create some VMs using built in features)
* We used https://ubuntu.com/download/desktop for our ubuntu device
* We used Virtualbox features to create the Windows device
***
# Ubuntu Firewall: Test3firewall
* ip 10.0.2.1
* Hostname- Test3-firewall
* Username FW-3
* Password-Minecraft
***
* Set adaper 1 to internal network (work)
* Set adapter 2 to bridge
***
```yaml
sudo ufw default deny incoming
sudo ufw default allow outgoing 
sudo ufw allow ssh 
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow from 10.0.2.0/24
sudo ufw enable
```
***
* sudo nano /etc/sysctl.conf
* uncomment net.ipv4.ip_forward=1
* save
* sudo sysctl -p
```yaml
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
sudo iptables -A FORWARD -i eth1 -o eth0 -s 10.0.2.0/24 -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o eth1 -m state --state ESTABLISHED,RELATED -j ACCEPT
sudo apt install iptables-persistent
sudo netfilter-persistent save
```
***
## Netplan
* sudo nano /etc/netplan/01-netcfg.yaml

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: no
      dhcp6: no
      addresses:
        - 10.0.2.1/24
    enp0s8:
      dhcp4: yes
```
* Sudo netplan apply
***
# WKS1
***
* Create as ubuntu desktop
* Ip- 10.0.2.100
* Username vboxuser
* Password-changeme
***
```yaml
sudo ip route add default via 10.0.2.1
```
* sudo nano /etc/resolv.conf
* add nameserver 8.8.8.8
``` yaml
sudo apt install iptables-persistent
sudo netfilter-persistent save
```
* after setting up domain, can shift to dhcp
***
# AD4
* Hostname - AD-4
* Ip 10.0.2.5
* Default gateway- 10.0.2.1
* DNS 10.0.2.1, 8.8.8.8
***
* Install DNS and AD DS on server manager
* Domainname -pain.local
* admin account - wu
* password - Minecraft
***
# DHCP
* ubuntu server
* ip - 10.0.2.7
* hostname - vboxuser
* password - changeme
* sudo apt install isc-dhcp-server -y
* sudo nano /etc/dhcp/dhcpd.conf
``` yaml
option domain-name "pain.local";
option domain-name-servers 10.0.5.10;
default-lease-time 3600;
max-lease-time 14400;
authoritative;

subnet 10.0.2.0 netmask 255.255.255.0 {
  range 10.0.2.20 10.0.2.30;
  option routers 10.0.2.1;
  option subnet-mask 255.255.255.0;
  option broadcast-address 10.0.2.255;
}
```
```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: no
      nameservers:
        search: [pain.local]
        addresses:
            - 10.0.5.10
      routes:
        - to: 0.0.0.0/0
        - via: 10.0.2.1

```