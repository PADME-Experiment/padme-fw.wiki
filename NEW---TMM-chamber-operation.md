by F. Ferrarotto 21/5/2025

The TMM Chamber has been connected to board 14 in the PADME HV crate. The channels are from 20 to 22 and the names are below. 

`
TMMCHAN2     │   0.00 V   2.000 uA    0.050 V  -0.0115 uA Off          │14.0020 
TMMCHAN1     │ 300.00 V  10.000 uA    0.254 V  -0.0055 uA Off          │14.0021 
TMMCHAN0     │ 300.00 V  10.000 uA    0.110 V  -0.0105 uA Off          │14.0022 
`


The most important parameters:

HV limit - 300 V Current limit - 100 uA Ramp up rate - 1V / second (at most)



Monitoring step - 20 second. To monitor: Voltage, Current , status should be sufficient

At some point we should also include this in the DCS database 
SETTING UP AND DOWN HV

1) log on the l0padme1 machine as dcs : ssh (-Y) dcs@l0padme1
   for password ask to : emanuele.leonardi@roma1.infn.it or fabio.ferrarotto@roma1.infn.it
2) go to the padme-dcs folder
     cd padme-dcs

 -  to set up ALL channels to the standard voltage
  ./onvolt_mmt_all.exe
   --> the standard voltage map is on padme-dcs/maps/mmtmap_2024.txt (ASCII editable file)
 - to set down ALL channels to 0
  ./offvolt_mmt_all.cc
 - to set  ALL channels to the standard values (BUT it does NOT put it ON !)
  ./setvolt_mmt_all.exe
   --> the standard voltage map is on padme-dcs/maps/mmtmap_2024.txt

 The HV monitoring will be started within the auxiliary programs by the DCS automatically and will give

1) the current values with timestamp in : padme-dcs/data/CAENHV_MMT
2) a history file (frequency each 2 secs) in : padme-dcs/history/CAENHV_MMT

 data  will be available also (at ~20 sec frequency) inside the Padme dcs monitoring at :
       http://l0padme3.lnf.infn.it:9090/dcs
  --> inside the menu go to CHAMBER/MMT/CHAMBER_MMT

-----------------------------------------------------

SETTING UP AND DOWN DRIFT

1) log on the l0padme1 machine as dcs : ssh (-Y) dcs@l0padme1
   for password ask to : emanuele.leonardi@roma1.infn.it or fabio.ferrarotto@roma1.infn.it
2) go to the padme-dcs folder -> cd padme-dcs

 -  to set up All channels to the standard voltage (3000 V as on the HV Crate) :
   ./onvolt_mmtdrift_all.exe
 - to set down ALL channels to 0 :
  ./offvolt_mmtdrift_all.cc
 - to set  ALl channels to a desired voltage (AND it does set it ON!)
  ./setvolt_mmtdrift.exe
    --> it will ask you which voltage you want to set it at (max 3000 V)

 The DRIFT Voltage monitoring will be started within the auxiliary programs by the DCS automatically and will give

1) the current values with timestamp in : padme-dcs/data/CHAMBDRIFT.txt
2) a history file (frequency each 2 secs) in : padme-dcs/history/CHAMBDRIFT.txt

 data  will be available also (at ~20 sec frequency) inside the Padme dcs monitoring at :
       http://l0padme3.lnf.infn.it:9090/dcs
  --> inside the menu go to CHAMBER/MMT/CHAMBER_MMT


---------------------------------------
FLOWMETER (-> see monitoring page)

A small script has  been prepared by Fabio (operating on a raspberry) to poll and set the Bronkhorst argon flowmeter (flow controller) based on the "propar" lib, https://bronkhorst-propar.readthedocs.io/en/latest/