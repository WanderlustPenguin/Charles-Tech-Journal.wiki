(walkthrough)
https://www.youtube.com/watch?v=chi8JYeoYWk

## FW01
* Set up fw01 to connect to both LAN and WAN in vsphere (actions)
![](C:\Users\CTW\Downloads\Lab 1 notes.zip\images)
* Upon bootup, type 1 to start process of activating interfaces then type 2 to begin setting the ip addresses for the interfaces
(WAN ip set as 10.0.17.118/24, with upstream gateway of 10.0.17.2) (LAN ip set as 10.0.5.2, no upstream gateway)


***

##WKS01

* Set WKS01 to the LAN 

Edit internet connection here, and to this

Then go to 10.0.5.2, login is admin, pfsense
continue hitting nextwebgui password is passphrase

After setting up pfsense return to FW01

Proving Connections
fw01

Wks01
