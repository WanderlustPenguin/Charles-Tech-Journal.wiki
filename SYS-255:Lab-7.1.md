## Linux domain join
* sudo yum install -y realmd sssd oddjob oddjob-mkhomedir samba-common samba-common-tools krb5-workstation
* realm join --user=adminaccount@NAME.LOCAL name.local
***
## Apache install
* /etc/ssh/sshd_config enter file and set permitrootlogin to no
* Sudo yum install httpd -y
* sudo systemctl restart sshd
* sudo rm /etc/httpd/conf.d/welcome.conf
* cd /var/www/html/
* sudo touch index.html
* sudo vi index.html insert desired page here

***
## firewall setup
* sudo firewall-cmd --permanent --add-service=http
* sudo firewall-cmd --permanent --add-service=https
* sudo firewall-cmd --permanent --reload
