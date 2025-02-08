## How to edit system logs clock

* Ubuntu- sudo nano /etc/rsyslog.conf, then edit $ActionFileDefaultTemplate (commenting out defaults to high precision recording), https://betterstack.com/community/guides/logging/how-to-view-and-configure-linux-logs-on-ubuntu-20-04/

* Rocky Linux- already capable of milisecond high precision recording, PTP can be used to further enhance, https://events.static.linuxfound.org/sites/events/files/slides/lcjp14_ichikawa_0.pdf

* Windows- Windows struggles with accuracy, and might require third party software, PTP can be used with some difficulty, https://github.com/lvvmao/windows-PTPSync