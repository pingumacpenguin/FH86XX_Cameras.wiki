The camera runs two important custom applications, called bizarrely apollo and noodles.  

Apollo launches a bunch of stuff at startup, and then loops and logs activity on the camera. This task is important as it also launches the watchdog and a bunch of other housekeeping tasks. 

Generally it logs to /dev/null, however if you log in as root, kill apollo and launch it again, you will see its output on the console. 

Noodles on the other hand is the streaming server. 

Like apollo, it is possible to kill and relaunch this and watch what is going on. 


One more task (launched by apollo) which looks worth investigating is 

```
/app/abin/dev_ctrl
```

My suspicion is that this is what does the low heavy lifting in terms of panning and tilting the camera, switching in and out the LEDs,  and so forth. 


![Noodles](https://www.poundland.co.uk/media/catalog/product/1/6/1674217631marketplaceImage.jpg?quality=80&bg-color=255,255,255&fit=bounds&height=&width=&canvas=:)


Of course if you actually want to *eat* [Apollo Noodles](https://www.poundland.co.uk/apollo-noodles-bowl-chicken-flavour-85g), you need to get yourself down to Poundland 
