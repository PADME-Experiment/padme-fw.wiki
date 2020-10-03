If the DAQ status info in the DCS summary page does not update anymore (see the timestamp) it means that the script collecting these information has crashed. Since these info are of primary importance for the shifters (specially if remote ...) these are updated every ~30 secs in the summary page and should always be updated.

To check if the DAQ status script is running, login to l0padme3 as daq and then execute the command:
```
[daq@l0padme3 ~]$ ps -fu daq | grep DAQStatusServer | grep -v grep
daq      164860      1  0 12:21 ?        00:00:01 /usr/bin/python -u ./DAQStatusServer
```
If no process is shown, this means that the server is not running and you should restart it. Always logged on l0padme3 as daq, execute the commands:
```
[daq@l0padme3 ~]$ cd RecoMonitor
[daq@l0padme3 RecoMonitor]$ ./DAQStatusServer
Starting DAQStatusServer in background
```
Then check again if the server is running and verify that the DAQ information in the DCS summary page is updated (can take up to 1 minute).

The general summary page of the dcs in the monitoring updates every ~30 secs showing :
- timestamp in the header (check if it's the updated local time !)
- current run
- merger node
- setup used
- run type
- free disk space on l1padme1  (orange if occupied space > 60% - red if  occupied space > 80%)
- free disk space on l1padme2  (orange if occupied space > 60% - red if  occupied space > 80%)
- free DAQ disk space     (orange if occupied space > 60% - red if  occupied space > 80%)
- last daq file
- last reco file
- if the recorun online is running and its process id on l0padme3
- if the recomonitor is running and its process id on l0padme3
- if the trend job is running and its process id on l0padme3
- the last taken trigger event
- the last taken merger event

  ==> of course these 2 last info will be invalid and show strange things at run start and run end
- the toal size in GB of the last run data files and the total number of files written by ALL streams

-------------------------------------------------------------------
The previously shown info on beam collimators-slits and trigger timimg are now available under the  dcs/beam/BTF_beam page
