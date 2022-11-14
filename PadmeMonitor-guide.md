# Shifter's guide to PadmeMonitor
The PadmeMonitor monitoring system is composed of several agents which must run on the `l0padme3` server.

Below is the list of all required agents with the commands to check if they are correctly running and to restart it.

## node.js
**node.js** is the central server which receives the data from all the other agents and serves them as web pages.

It is accessible at URL http://l0padme3:9090 from any node within the LNF LAN and VPN.

The service runs under the `monitor` account on `l0padme3`.

To check if the process is running:
```
> ps -fu monitor | grep node | grep -v grep
monitor    6390   6002  3 09:34 pts/0    00:12:41 node padmemonitor.js
```
To restart it:
```
> cd /home/monitor/PadmeMonitor
> nohup node padmemonitor.js >> padmemonitor.log 2>&1 </dev/zero &
```

## RecoMonitor
**RecoMonitor** uses the standard PadmeReco program to create several data quality histograms.

The service runs under the `daq` account (WARNING: NOT the `monitor` account!) on `l0padme3`.

To check if the process is running:
```
> ps -fu daq | grep RecoMonitor.sh| grep -v grep
daq        7897   7412  0 09:57 pts/1    00:00:03 /bin/bash ./RecoMonitor.sh
```
To restart it:
```
> cd /home/daq/RecoMonitor
> nohup ./RecoMonitor.sh >> RecoMonitor.log 2>&1 </dev/zero &
```

