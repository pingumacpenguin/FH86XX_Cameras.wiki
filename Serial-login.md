As well as telnet (which may be disabled on your camera) there is support for a serial login. 

```
app/sysinfo/uboot_env-baudrate=115200
app/sysinfo/uboot_env-ethaddr=10:20:30:40:50:60
app/sysinfo/uboot_env-bootargs_run=set bootargs console=${console} mem=${mem} mac=${ethaddr},${random_mac} mtdparts=${mtdparts} sd0_bits=${sd0_bits} sd1_bits=${sd1_bits} sdpwen=${sdpwen} pinctrl=${pinctrl} ms_rdonly=${ms_rdonly} quiet
**app/sysinfo/uboot_env:console=ttyS0,115200**
app/sysinfo/uboot_env-mtdparts=spi0.0:64k(bootstrap),64k(uboot-env),256k(uboot),2496k(kernel),512k(data),512k(res),4288k(app)
app/sysinfo/uboot_env-phymode=RMII
app/sysinfo/uboot_env-ethact=FH EMAC
--
etc/inittab-::sysinit:/etc/init.d/rcS
etc/inittab-::respawn:/sbin/inetd -f -e /etc/inetd.conf
**etc/inittab:ttyS0::askfirst:/usr/bin/login.sh**
etc/inittab-::restart:/sbin/init
grep: tmp/sd/sd.ok: Permission denied

```
If I get time to explore the board I may try finding the pads for that and connecting that up.
DMESG actually shows three serial ports at boot on my camera, so the others may be doing something else, or they may be unused.  