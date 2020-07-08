For the PADME monitoring system to be constantly updated, three server scripts must be executed on node l0padme3.

**On-line event reconstruction**

This script automatically detects the files written by the on-going run and launches PadmeReco with the appropriate path for the input and output files.

 - login as daq@l0padme3
 - check if the script is running
```
ps -fu daq | grep RecoMonitor
```
 - go the the RecoMonitor directory (`cd RecoMonitor`)
 - start the event reconstruction script with `./RecoMonitor.sh`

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
