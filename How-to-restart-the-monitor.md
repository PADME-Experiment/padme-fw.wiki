If the monitor crashes (i.e. you cannot see anymore the plots and any monitor page) you have
to log as **monitor@l0padme3** and go to the **PadmeMonitor** folder.

Check if the process still is running with  **ps -ef | grep -i node**
The problem is that on l0padme3 we have 2 versions of the monitor running in parallel on different ports :
1) the "production" version on port 9090 (running inside PadmeMonitor)
2) a development version on port 5050 (running from a different place)

If you see only 1 one of the 2  and the "standard" monitor does not show, it means that the "production"
version is down.

Check first that no file exist like nohup.out or padmemonitor.log and in case delete them.
Then delete the data.rec file.
Next restart the monitor process with **nohup node padmenonitor.js &**

Check if it has started well by  looking at the nohup.out file for a few and  Good monitoring
