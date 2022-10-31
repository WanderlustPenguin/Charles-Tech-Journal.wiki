* pings that travel over a country can be identified by the two letters preceding .geant at the relevant stops using tracert
* ping- tries to form a connection with an IP address
* tracert- shows the steps a ping travel takes
* hostname- gives device IP address
* getmac- gives device MAC address
* netstat- gives information on network connection
* ipconfig /all- gives device connection information such as IP, subnet mask, physical address, etc.

## getmac error message meanings
* Hardware Not Present - This indicates that the network adapter is disabled, such as from Windows Device Manager.
* Media Disconnected - This indicates that the adapter is not connected to the network (e.g., unplugged from the network).
* The RPC Server is Unavailable - This typically indicates that the remote device you are using getmac on is not a Windows computer. Using getmac on a remote computer will only work if the remote computer is running a Windows operating system. Thus, using getmac on devices such as printers, network routers, network switches, and Android tablets will not work.
* Logon Failure: Unknown User Name or Bad Password - This indicates that either the user name and/or password you provided is incorrect. To use getmac on a remote computer, you will need to provide a login credential that is on the remote computer.

