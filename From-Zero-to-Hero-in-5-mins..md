I am assuming you are running Linux, if not, you are on probably out of luck. 


This procedure should give you full access to a brand new out of the box camera. 

(or one that you have booted with the reset button pressed for 20 seconds to set it to defaults). 

The whole process should only take a few minutes from removing the shrink wrap to pwning the camera

Remove camera from box and plug in usb lead. 

Plug in the USB lead to a suitable USB adapter or a spare USB port on your laptop.

Boot the camera

Wait for the second irritating load message. 

Find cameara network. It will have sone random SSID. 

Connect to this SSID (with your alternative wifi card if you have one, but failing that just disconnect from your main WiFi and join the camera SSID) 

Once you have an IP on the Camera WiFi.

route -n

This will show the router on the camera's subnet
In my case this is 192.168.55.2


use vuln.sh or quickroot.sh

./quickroot.sh check 192.168.55.1

telnet to the camera

vi /app/userdata/ifcfg.wlan0

Paste in your Actual WiFi credentials based on the example below ... 

DHCP=yes
WIFI_SSID=Wibble                         #{Your SSID Goes Here}
WIFI_SECURITY=WPA2-PSK                   # ...or whatever is appropriate for your particular WiFi
WIFI_PSK=Wobble                          #{Your WiFi Password goes here}  #


... Reboot the camera

reboot

Find the new camera's IP from your router's DHCP 
Set this as a reservation in the routers DHCP pool.

For example if your camera shows up on 192.168.7.8 then 

Use vuln.sh or quickroot.sh again, but this time on the new IP

./quickroot.sh check 192.168.7.8

telnet to the camera again. 

Permenantly set the root password to root (or whatever you chose in the previous step)

echo root:root | chpasswd; cp /etc/shadow /app/userdata/shadow; cd /app; /app/app_shadow.sh

You can now reboot the camera and you it should re-appear on the network with the new root password. 
NOTE: This password is just as insecure as the original, and is vulnerable to same the exploit we used to get access. 

The stream is on..

rtsp://admin:admin123456@[IP]:8554/profile0 # for full res (720p) and profile1 for lowres.

