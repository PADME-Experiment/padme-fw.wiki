The DAQ status info is shown in the "PADME DAQ Status" window on the DCS/GENERAL/DCS_Summary/Summary monitor page.

These info are of primary importance for the shifters (specially if remote...) and are updated every ~30 secs.

If the "PADME DAQ Status" info in the DCS summary page stops being updated (you can look at the UTC timestamp) it means that the script collecting these information has crashed and must be restarted.

To check if the DAQ status script is running, login to l0padme3 as daq and then execute the command:
```
[daq@l0padme3 ~]$ ps -fu daq | grep DAQStatusServer | grep -v grep
daq      164860      1  0 12:21 ?        00:00:01 /usr/bin/python -u ./DAQStatusServer
```
If no process is shown, this means that the server is not running and you should restart it.

Always logged on l0padme3 as daq, execute the commands:
```
[daq@l0padme3 ~]$ cd RecoMonitor
[daq@l0padme3 RecoMonitor]$ ./DAQStatusServer
Starting DAQStatusServer in background
```
Then check again if the server is running and verify that the DAQ information in the DCS summary page is updated (can take up to 1 minute before this happens).

The general summary page of the dcs in the monitoring updates every ~30 secs showing :
- UTC timestamp in the header (check if it is up to date!)
- current run
- merger node
- setup used
- run type
- disk space on l1padme1  (orange if occupied space > 60% - red if  occupied space > 80%)
- disk space on l1padme2  (orange if occupied space > 60% - red if  occupied space > 80%)
- disk space on DAQ disk  (orange if occupied space > 60% - red if  occupied space > 80%)
- last rawdata file written
- last reco file written
- if the recorun online is running and its process id on l0padme3
- if the recomonitor is running and its process id on l0padme3
- if the trend job is running and its process id on l0padme3
- last trigger event (or trigger summary when run is over)
- last merger event (or merger summary when run is over)
- last level1 event for each level1 stream
- the total size of data written during the run in GB and the total number of files written by ALL streams

-------------------------------------------------------------------

The previously shown info on beam collimators-slits and trigger timing are now available under the dcs/beam/BTF_beam page
