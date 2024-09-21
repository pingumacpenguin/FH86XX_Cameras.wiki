
Welcome to the FH86XX_Cameras wiki!

![Luke... I am your camera father](images/Camera.jpg)

What I have so far. On my test set up I have an internal test Wifi network with subnet 192.168.7.0/24 GW 192.168.7.251
Camera gets DHCP address 192.168.7.4

I added an entry to my laptop /etc/hosts

192.168.7.4 ipcam1 

I used the App from Google Apps store initially to set this up, but I suspect with a little work, we can completely eliminate the need
for the clunky Advert driven app, and control these things entirely locally. 

Some basics..

RTSP on the FH8616 is

rtsp://admin:admin123456@[IP]:8554/profile0 # for full res (720p) and profile1 for lowres. No luck for ONVIF or PTZ for now. 

..so on my test setup I use... 

vlc rtsp://admin:admin123456@ipcam1:8554/profile0

Up pops VLC

vlc rtsp://admin:admin123456@ipcam1:8554/profile1

this uses less bandwidth and gives a more stable output. 

So what do you do if you want to watch this stream on your phone, and you don't want to use the app that comes with your camera?

You could do worse than install RTSP Player by Damian Hoppe from the app store. 

(https://play.google.com/store/apps) 

https://play.google.com/store/apps/details?id=pl.huczeq.rtspplayer&hl=en-US

.. or search the apps for RTSP player, as there are a number of other options, including VLC for Android. 


![Here be penguins](images/Penguins.png)
[Penguins](images/Penguins.png)

 telnet IP_CAM_address

login: user

password: user123456 

RTSP creds:
User: admin
Pass: admin123456
Port: 8554 (can depend based on device, try a port scan on yours)
link: /profile0 (full 720p) or /profile1 (lowres) 

[We have root!!!](root-exploit)


`wlan0     Link encap:Ethernet  HWaddr 68:8F:C9:F0:F2:F5  `
          `inet addr:192.168.7.4  Bcast:192.168.7.255  Mask:255.255.255.0`
          `inet6 addr: fe80::6a8f:c9ff:fef0:f2f5/64 Scope:Link`
          `UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1`
          `RX packets:32823 errors:0 dropped:0 overruns:0 frame:0`
          `TX packets:128567 errors:0 dropped:0 overruns:0 carrier:0`
          `collisions:0 txqueuelen:1000 `
          `RX bytes:1406466 (1.3 MiB)  TX bytes:101194990 (96.5 MiB)`


Sensor :- 
The GC2375H from Galaxycore Microelectronics is a CMOS Image Sensor with Mega Pixels 2 MP, Frame Rate 30 Frames/sec. 


`[user@ /app]# cat ap_mode.cfg`
`interface=wlan1`
`ssid_type=dn_qn`
`ssid_prefix=HAP-`
`channel=8`
`auth=none`
`key=`
`ip=192.168.55.1`
`dhcpd_start=192.168.55.100`
`dhcpd_end=192.168.55.199`
`[user@ /app]# `

`[user@ /app]# ps`
  `PID USER       VSZ STAT COMMAND`
    `1 root      1384 S    init`
    `2 root         0 SW   [kthreadd]`
    `3 root         0 SW   [ksoftirqd/0]`
    `5 root         0 SW<  [kworker/0:0H]`
    `6 root         0 SW   [kworker/u2:0]`
    `7 root         0 SW   [rcu_preempt]`
    `8 root         0 SW   [rcu_sched]`
    `9 root         0 SW   [rcu_bh]`
   `10 root         0 SW<  [lru-add-drain]`
   `11 root         0 SW   [oom_reaper]`
   `12 root         0 SW<  [writeback]`
   `13 root         0 SW   [kcompactd0]`
   `14 root         0 SW<  [crypto]`
   `15 root         0 SW<  [bioset]`
   `16 root         0 SW<  [kblockd]`
   `18 root         0 SW<  [cfg80211]`
   `19 root         0 SW<  [rpciod]`
   `20 root         0 SW<  [xprtiod]`
   `21 root         0 SW   [kswapd0]`
   `22 root         0 SW<  [nfsiod]`
   `36 root         0 SW   [spi0]`
   `37 root         0 SW<  [bioset]`
   `38 root         0 SW<  [bioset]`
   `39 root         0 SW<  [bioset]`
   `40 root         0 SW<  [bioset]`
   `41 root         0 SW<  [bioset]`
   `42 root         0 SW<  [bioset]`
   `43 root         0 SW<  [bioset]`
   `44 root         0 SW   [spi1]`
   `45 root         0 SW   [kworker/u2:1]`
   `78 root         0 SW<  [kworker/0:1H]`
   `79 root         0 SW<  [fh_aes.0]`
   `93 root         0 SW<  [ipv6_addrconf]`
   `94 root         0 SW   [kworker/0:2]`
  `104 root       752 S <  /sbin/udevd -d`
  `231 root         0 SWN  [jffs2_gcd_mtd4]`
  `235 root         0 SWN  [jffs2_gcd_mtd5]`
  `392 root         0 DW   [xbus-rx]`
  `471 root         0 SW   [dhd_watchdog_th]`
  `472 root         0 SW   [dhd_dpc]`
  `473 root         0 SW   [dhd_rxf]`
  `518 root      1752 S    {main} /app/abin/dev_ctrl`
  `598 root      180m S    {main} ./apollo`
  `601 root         0 SW   [ksdioirqd/mmc1]`
  `602 root         0 SW   [wl_event_handle]`
  `615 root      1612 S    noodles`
  `616 root      1376 S    /sbin/inetd -f -e /etc/inetd.conf`
  `617 root      1384 S    init`
  `636 root      1936 S    /app/bin/wpa_supplicant -Dnl80211 -P/var/lock/wpa_su`
  `665 root         0 SW   [jpeg_kick]`
  `666 root         0 SW   [vpu_task]`
  `667 root         0 DW   [H264_CB]`
  `668 root         0 SW   [pae_proc]`
  `706 root      1388 S    udhcpc -p /var/lock/udhcpc_wlan0.pid -t 30 -T 3 -b -`
 `3037 root         0 SW   [kworker/0:0]`
 `3746 root      1380 S    /sbin/telnetd -w10`
 `3747 user      1384 S    -sh`
 `3939 root         0 SW   [kworker/0:1]`
 `3980 user      1376 R    ps`
`[user@ /app]# `


noodles?!


`[user@ /app/sysinfo]# cat uboot_env `
`bootcmd=run bootargs_run; kload; bootm a1000000`
`bootdelay=0`
`baudrate=115200`
`ethaddr=10:20:30:40:50:60`
`bootargs_run=set bootargs console=${console} mem=${mem} mac=${ethaddr},${random_mac} mtdparts=${mtdparts} sd0_bits=${sd0_bits} sd1_bits=${sd1_bits} sdpwen=${sdpwen} pinctrl=${pinctrl} ms_rdonly=${ms_rdonly} quiet`
`console=ttyS0,115200`
`mtdparts=spi0.0:64k(bootstrap),64k(uboot-env),256k(uboot),2496k(kernel),512k(data),512k(res),4288k(app)`
`phymode=RMII`
`ethact=FH EMAC`
`mem=45M`
`serial#=00112233445566778899`
`fileaddr=A1000000`
`ipaddr=192.168.1.203`
`serverip=192.168.1.9`
`stdin=serial`
`stdout=serial`
`stderr=serial`
`set_gpio=gpio quiet 1; gpio 0 1 2 3 4 5 6 7 20 50 51 out 0; gpio 19 out 0`
`sd0_bits=4`
`sd1_bits=4`
`sdpwen=0,25,0:1,41,1`
`ms_rdonly=0`
`ubootpwd=b817359827ef9919b7a0b7326e8c23b680196490f951c57c7f268f476fc16358`
`[user@ /app/sysinfo]#`




[/app]# ./myinfo.sh http_port
80
[/app]# ./myinfo.sh https_port
443
[/app]# ./myinfo.sh onvif_port
6688
[/app]# ./myinfo.sh rtsp_port
8554
[/app]# 