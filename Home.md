rPi networking setup:

1.1 Open up the Network and Sharing Center settings and navigate to Change Adapter Setting

1.2 Right click on the Wireless Adapter and hit Properties

1.3 Navigate to the Sharing Tab and select the Allow other network users to connect through this computer’s Internet connection checkbox

1.4 Now right click the Lan Adapter and hit Properties. Double click the IPV4 option and verify that some dynamic IP is populated (192.168.xxx.yyy)

1.5 Now Power ON the Raspberry Pi (ignore if already powered ON :P) and connect one end of the LAN Cable to the Raspberry Pi and the other end to the PC. You should be able to see status messages Identifying… and eventually Unidentified network

1.6 Open up cmd prompt and type in: "ping raspberrypi.mshome.net"

1.7 Open up TightVNC (or some alternative thereof) and set the Host Name as: raspberrypi.mshome.net:1

1.8 connect with the password "pipipi"


[https://anwaarullah.wordpress.com/2013/08/12/sharing-wifi-internet-connection-with-raspberry-pi-through-lanethernet-headless-mode/](https://anwaarullah.wordpress.com/2013/08/12/sharing-wifi-internet-connection-with-raspberry-pi-through-lanethernet-headless-mode/) (Method 1)

ping raspberrypi.mshome.net