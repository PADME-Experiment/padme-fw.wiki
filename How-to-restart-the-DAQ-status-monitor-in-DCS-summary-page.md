If the DAQ status info in the DCS summary page does not update anymore (see the timestamp)  it means that the script collecting these information has crashed.
Since these info are of primary importance for the shifters (specially if remote ...) these are shown in the dcs monitor page under the main page dcs/general/dcs_summary/summary

To get ALL the informations needed the script HAS to run from _daq@l0padme3_

You can restart it by going to Padme/PadmeReco   and doing the following :

               **  nohup ./control_merger.sh > /dev/null**

to avoid cluttering the terminal and/or a log file with a lot of info

The general summary page of the dcs in the monitoring has been updated to show every 30' the updated situation of the daq showing :
- timestamp
- merger node
- free disk space on l1padme1  (orange if occupied space > 60% - red if if occupied space > 80%)
- free disk space on l1padme2  (orange if occupied space > 60% - red if if occupied space > 80%)
- last daq file
- last reco file
- if the recorun online is running and its process id on l0padme3
- if the recomonitor is running and its process id on l0padme3
- the last taken trigger event
- the last taken merger event
 ==> of course these 2 last info will be invalid and show strange things at run start and run end

-------------------------------------------------------------------
The previously shown info on beam collimators-slits and trigger timimg are now available under the  dcs/beam/BTF_beam page
