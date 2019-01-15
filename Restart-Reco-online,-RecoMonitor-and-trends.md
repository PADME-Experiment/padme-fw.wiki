1) Reco Online
 - login as  daq@l0padme3
 - go to Padme/PadmeReco
 - the script currently in use which  automatically detects the mergernode and launches PadmeReco with the appropriate path for the input and output files: **./RunReco_mergernode_2019.sh**

2) RecoMonitor
 - login as monitor@l0padme3
 - go to monitor/RecoMonitor
 - restart reco monitor with **./RunRecoMonitor_2019.sh **

 Control that PadmeReco and RecoMonitor are taking the last run data file from the windows
 Be sure that the monitoring windows refresh the plots regularly and that they are consistent

3) If the shifter sees trend plots are zero-ed and are not restarting after a few :
 - login as monitor@l0padme3
 - go to DigiDaq/Trends
- if you are saving data on **l1padme1**, restart trend plots  with ./run.sh . 
- If you are saving data on **l1padme2**, restart trend plots  with ./run2.sh
