The Micromegas has been connected to board 14 in the PADME HV crate. The channels are from 0 to 11 and the names are below. The most important parameters:

HV limit - 550 V
Current limit - 100 uA
Ramp up rate - 1V / second  (at most)

* P1EXTBOT     │ 470.00 V 100.000 uA  469.960 V   0.0465 uA On           │14.0000
* P1EXTTOP     │ 470.00 V 100.000 uA  469.986 V   0.6240 uA On           │14.0001
* P1MEDBOT     │ 470.00 V 100.000 uA  469.972 V   0.0010 uA On           │14.0002
* P1MEDTOP     │ 470.00 V 100.000 uA  470.010 V   0.0075 uA On           │14.0003
* P1INBOT      │ 470.00 V 100.000 uA  469.988 V   0.0025 uA On           │14.0004
* P1INTOP      │ 470.00 V 100.000 uA  469.996 V   0.0055 uA On           │14.0005
* P2EXTR       │ 470.00 V 100.000 uA  470.014 V   0.0210 uA On           │14.0006
* P2EXTL       │ 470.00 V 100.000 uA  469.980 V   0.1005 uA On           │14.0007
* P2MEDR       │ 470.00 V 100.000 uA  470.010 V   0.0075 uA On           │14.0008
* P2MEDL       │ 470.00 V 100.000 uA  469.968 V   0.0355 uA On           │14.0009
* P2INNR       │ 470.00 V 100.000 uA  469.992 V   0.0035 uA On           │14.0010
* P2INNL       │ 470.00 V 100.000 uA  470.000 V   0.0065 uA On           │14.0011

Monitoring step - 2 second, to observe jumps in the HV and in the current, caused by possible sparks
To monitor: Voltage, Current
NETDATA should be sufficient

At some point we should  also include this in the DCS database and possibly for setting/reading the gas flow (but the HV is with a priority...)

--------------------------------------------------

SETTING UP AND DOWN HV

1) log on the l0padme1 machine as dcs : ssh (-Y) dcs@l0padme1
   for password ask to : emanuele.leonardi@roma1.infn.it or fabio.ferrarotto@roma1.infn.it
2) go to the padme-dcs folder
     cd padme-dcs

 -  to set up All channels to the standard voltage 
  ./onvolt_chamber_all.exe
 - to set down ALL chennela to 0
  ./offvolt_chamber_all.cc
 - to set  ALl channels to the standard values (BUT it does NOT put it ON !)
  ./setvolt_chamber_all.exe
 - to set a single channel to a whatever value
  ./setvolt_chamber_single.exe  
   -> it will ask you which channel (number from 0 to 12) and voltage to set 
   -->  *** USE with caution !!!! *** 

 The HV monitoring will be started within the auxiliary programs by the DCS automatically and will give
 
1) the current values with timestamp in : padme-dcs/data/CAENHV_CHAMBER
2) a history file (frequency each 2 secs) in : padme-dcs/history/CAENHV_CHAMBER

 data  will be available also (at ~20 sec frequency) inside the Padme dcs monitoring at :
       http://l0padme3.lnf.infn.it:9090/dcs
  --> inside the menu go to CHAMBER/Voltages/CHAMBER_DCS

-----------------------------------------------------

SETTING UP AND DOWN DRIFT

1) log on the l0padme1 machine as dcs : ssh (-Y) dcs@l0padme1
   for password ask to : emanuele.leonardi@roma1.infn.it or fabio.ferrarotto@roma1.infn.it
2) go to the padme-dcs folder ->  `cd padme-dcs`

 -  to set up All channels to the standard voltage (3000 V as on the HV Crate) :
  **`./onvolt_drift_all.exe`**
 - to set down ALL channels to 0 :
  **`./offvolt_drift_all.cc`**
 - to set  ALl channels to a desired voltage (AND it does set it ON!)
  ./setvolt_drift.exe
    --> it will ask you wich voltage you want to set it at (max 3000 V)

 The DRIFT Voltage monitoring will be started within the auxiliary programs by the DCS automatically and will give
 
1) the current values with timestamp in : padme-dcs/data/CHAMBDRIFT.txt
2) a history file (frequency each 2 secs) in : padme-dcs/history/CHAMBDRIFT.txt

 data  will be available also (at ~20 sec frequency) inside the Padme dcs monitoring at :
       http://l0padme3.lnf.infn.it:9090/dcs
  --> inside the menu go to CHAMBER/Voltages/CHAMBER_DCS


---------------------------------------
FLOWMETER

A small script is being prepared by Fabio (operating on a raspberry) to poll and set the Bronkhorst argon flowmeter (flow controller) based on the "propar" lib, https://bronkhorst-propar.readthedocs.io/en/latest/

