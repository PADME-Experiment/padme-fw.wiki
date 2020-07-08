For the PADME monitoring system to be constantly updated, three server scripts must be executed on node l0padme3.

**On-line event reconstruction**

This script automatically detects the files written by the on-going run and launches PadmeReco with the appropriate path for the input and output files.

 - login as daq@l0padme3
 - check if the event reconstruction script RecoMonitor.sh is running
```
[daq@l0padme3 ~]$ ps -fu daq | grep RecoMonitor | grep -v grep
daq      131317 172842  0 14:19 pts/3    00:00:00 /bin/bash ./RecoMonitor.sh
```
 - if it is not running, restart it:
```
cd RecoMonitor
./RecoMonitor.sh
```

**Monitor plot updater**

This script converts the output from the previous script into text files used by the PadmeMonitor system.

 - login as monitor@l0padme3
 - go to the monitor/RecoMonitor directory (`cd monitor/RecoMonitor`)
 - start the monitor plot updater with reco monitor with `./RunRecoMonitor_2020.sh`

 Control that PadmeReco and RecoMonitor are taking the last run data file from the windows
 Be sure that the monitoring windows refresh the plots regularly and that they are consistent

**Trend plot updater**

This script updates the time-based trend plots shown by the PadmeMonitor system

 - login as monitor@l0padme3
 - go to the DigiDaq/Trends directory (`cd DigiDaq/Trends`)
 - start the trend plots updater script with `./run_t_2020.sh`
