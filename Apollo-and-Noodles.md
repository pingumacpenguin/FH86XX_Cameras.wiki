The camera runs two important custom applications, called bizarrely apollo and noodles.  

Apollo launches a bunch of stuff at startup, and then loops and logs activity on the camera. This task is important as it also launches the watchdog and a bunch of other housekeeping tasks. 

Generally it logs to /dev/null, however if you log in as root, kill apollo and launch it again, you will see its output on the console. 

Noodles on the other hand is the streaming server. 

Like apollo, it is possible to kill and relaunch this and watch what is going on. 
