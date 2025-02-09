## Wazuh setup
* download wazuh server- wget https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
* setup wazuh server- sudo bash ./wazuh-install.sh -i -o -a
* download tool for password editing- wget wazuh-passwords-tool.sh https://packages.wazuh.com/4.10/wazuh-passwords-tool.sh
* change password- sudo bash ./wazuh-passwords-tool.sh -u (username) -p (new password)
***
## agent installation
* discover proper script to use using dashboard, management, agents
* type script line into intended agent
* sudo systemctl daemon-reload
* sudo start wazuh-agent