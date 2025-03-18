* find netplan file to edit: ls /etc/netplan/

* set nat destination rule: port forwarding
* set firewall name xxx rule with specific port for forwarding

***
## passwordless user
* sudo useradd -m -d /home/charlie -s /bin/bash charlie
* sudo mkdir /home/charlie/ssh
* sudo touch /home/charlie/.ssh/authorized_keys
* sudo chmod 700 /home/charlie/.ssh
* sudo chmod 600 /home/charlie/.ssh/authorized_keys
* sudo chown -R charlie:charlie /home/charlie/.ssh
***
## copy key to server for ssh from device
* ssh-keygen -t rsa -b 4096
* ssh-copy-id charlie@172.16.50.4
***
## install wazuh agent on jump
* ssh into jump
* copypaste download code onto device
* ???
* profit
***
### issues
* firewall adjustments;
* ensure port is accurate
* change firewalls to accommodate server
* change dashboard and agent to interact with new wazuh box location
