1) Reco Online
 - login as  daq@l0padme3
 - go to Padme/PadmeReco
 - if you are saving data on **l1padme1**, restart reco online with ./RunReco.sh . If you are saving data on **l1padme2**, restart reco online with ./RunReco2.sh 
 - an alternative script, currently in use, automatically detects the mergernode and launches PadmeRecoOk with the appropriate path for the input and output files: **./RunReco_mergernode.sh**

2) RecoMonitor
 - login as monitor@l0padme3
 - go to monitor/RecoMonitor
 - if you are saving data on **l1padme1**, restart reco monitor with ./RunRecoMonitor.sh . If you are saving data on **l1padme2**, restart reco online with ./RunRecoMonitor2.sh

 Control that PadmeReco and RecoMonitor are taking the last run data file from the windows
 Be sure that the monitoring windows refresh the plots regularly and that they are consistent

3) If the shifter sees trend plots are zero-ed and are not restarting after a few :
 - login as monitor@l0padme3
 - go to DigiDaq/Trends
- if you are saving data on **l1padme1**, restart trend plots  with ./run.sh . 
- If you are saving data on **l1padme2**, restart trend plots  with ./run2.sh
