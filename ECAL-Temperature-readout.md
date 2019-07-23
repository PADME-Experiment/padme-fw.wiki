# Never run the ECAL temperature readout with DAQ going on !!!!! # 

***

Before the DAQ run starts **OR** after the DAQ run has ended you can log on **dcs@l0padme1** and do a single readout
of the ECAL temperature sensors :

1. **cd padme-dcs**
2. **./scan_ecal_temp.exe**

When the shifter in charge knows that there will be no beam for an extended (>10 minutes) period of time **AND**
the DAQ has been stopped accordingly you can do a serial reading (1 reading each 2 minutes) of the ECAL temperature sensors :
1. **cd padme-dcs**
2. **./scan_ecal_temp.sh**

Before the DAQ restart you **MUST** abort this procedure with ^C.

The monitor and DCS are aware of these measurements and update the relative monitor probe page and the timeplots accordingly.