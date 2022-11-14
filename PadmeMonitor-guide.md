# Shifter's guide to PadmeMonitor
The PadmeMonitor monitoring system is composed of several agents which must run on the l0padme3 under several accounts.

Below is the list of all required agents with the commands to check if they are correctly running and to restart it.

## node.js
**node.js** is the central server which receives the data from all the other agents and serves them as web pages

It is accessible at URL http://l0padme3:9090 from any node within the LNF LAN and VPN.

The service runs from the `monitor` account on `l0padme3`.

To check if the process is running:
```
[monitor@l0padme3 Trends]$ ps -fu monitor | grep node | grep -v grep
monitor    6390   6002  3 09:34 pts/0    00:12:41 node padmemonitor.js
```
To restart it:
```
cd /home/monitor/PadmeMonitor
nohup node padmemonitor.js >> padmemonitor.log 2>&1 </dev/zero &
```

