Command to ssh through tunnel: ssh -N -L 3390:172.16.200.11:3389 charlie@10.0.17.126 .\.ssh\charlie-wazuh
-N: Don't set up remote commands, only the port forwarding
-L: Establishes local port forwarding
