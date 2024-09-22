The camera runs two custom applications,called bizarrely apollo, which launches a bunch of stuff at startup, and then loops and logs activity on the camera. 

Generally it logs to /dev/null, however if you log in as root, kill apollo and launch it again, you will see its output on the console. 

Noodles on the other hand is the streaming server. Like apollo, it is possible to kill and relaunch this and watch what is going on. 
