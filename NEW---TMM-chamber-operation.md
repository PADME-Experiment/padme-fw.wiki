### First log in on l0padme6 but using its ip number
- ssh daq@192.168.60.10


### Start the server:
- cdserver        %Alias to go to the right directory
- ./mmdaq3-server

### Open the Browser:
- cdbrowser     %Alias to go to the right directory
- ./browser --online 

## Physics Run

- Click on **Physics**  
- Check **Write File**  
- Click on **Daq Config File**  
- Navigate into:  
  `~/chamber/MMDAQ3-Source-ROOT6/Configuration/config_1FEC_FINAL`  
- Select: `DAQ_config.xml`  
- Click on **Open**  
- Wait until the bar becomes green  
- Click on **Pedestal File** (below the Daq Config File button)  
- Navigate into: `~/chamber/data_TMM/pedestal/`  
- Select the file that corresponds to the **Pedestal run** (if you didn't do a new pedestal run, check on elog to see what pedestal run was used previously)
- Wait until the bar becomes green 
- Set the **Zero Suppression Factor** to `0.5` and **press Enter** once the value is set to send the command 
  NB: you can check if the command is been taken if in the browser terminal there's a line saying:
  `CDaqClientIpc::send_commands() --> sent:'zsapv=0.5'` 

**To start the run:**
- Before doing Start execute new_run command on RunControl
- Click on **Start**  (if all is went at the best the button should be turn green)
- Go to the server terminal and check that after the `======== STARTING PHYSICS RUN ========` it waits the trigger from PADME showing `- 0, 0` or `\ 0, 
  0` or `/ 0, 0` (with the slash moving)

  NB: during the configuration for the starting of the run there should pop out some warnings (in orange), don't worry about that
- Once the run is started, and the trigger is going, click on **“TestBeam_setup_down”** and then on **Readout/Event1D** to check that there is something in all the plots  
- Go to the server terminal and check that there are **no error messages** that appear during the run  

**To stop the run:**
- Click on **Stop**  
- Click on **Kill Server**  
- Close the browser  


**Author**: Paolo Massarotti, Giada Mancini - for any question contact them at massarotti@na.infn.it, giada.mancini@lnf.infn.it



------------------

by F. Ferrarotto 21/5/2025

The TMM Chamber has been connected to board 14 in the PADME HV crate. The channels are from 20 to 22 and the names are below. 


TMMCHAN2     │   0.00 V   2.000 uA             │14.0020 

TMMCHAN1     │ 300.00 V  10.000 uA             │14.0021 

TMMCHAN0     │   0.00 V   2.000 uA             │14.0022 

The most important parameters:

HV limit : 300 V - Current limit : 100 uA - Ramp up rate : 1V / second (at most)

--> At the moment ONLY TMMCHAN1 has to be set up <-----

Monitoring step - 20 second. To monitor: Voltage, Current , status should be sufficient

At some point we should also include this in the DCS database 

-----------------------------------------------------

SETTING UP AND DOWN HV

1) log on the l0padme1 machine as dcs : ssh (-Y) dcs@l0padme1
   for password ask to : emanuele.leonardi@roma1.infn.it or fabio.ferrarotto@roma1.infn.it
2) go to the padme-dcs folder
     cd padme-dcs

 -  to set up ALL channels to the standard voltage
  ./onvolt_tmm_all.exe
   --> the standard voltage map is on padme-dcs/maps/tmmmap_2024.txt (ASCII editable file)
 - to set down ALL channels to 0
  ./offvolt_tmm_all.cc
 - to set  ALL channels to the standard values (BUT it does NOT put it ON !)
  ./setvolt_tmm_all.exe
   --> the standard voltage map is on padme-dcs/maps/tmmmap_2024.txt

 The HV monitoring will be started within the auxiliary programs by the DCS automatically and will give

1) the current values with timestamp in : padme-dcs/data/CAENHV_MMT
2) a history file (frequency each 2 secs) in : padme-dcs/history/CAENHV_MMT

 data  will be available also (at ~20 sec frequency) inside the Padme dcs monitoring at :
       http://l0padme3.lnf.infn.it:9090/dcs
  --> inside the menu go to CHAMBER/TMM/CHAMBER_TMM

-----------------------------------------------------

SETTING UP AND DOWN DRIFT   (Module 6, channel 38)

1) log on the l0padme1 machine as dcs : ssh (-Y) dcs@l0padme1
   for password ask to : emanuele.leonardi@roma1.infn.it or fabio.ferrarotto@roma1.infn.it
2) go to the padme-dcs folder -> cd padme-dcs

 -  to set up All channels to the standard voltage (300 V as on the HV Crate) :
   ./onvolt_tmmdrift_all.exe
 - to set down ALL channels to 0 :
  ./offvolt_tmmdrift_all.cc
 - to set  ALl channels to a desired voltage (AND it does set it ON!)
  ./setvolt_tmmdrift.exe
    --> it will ask you which voltage you want to set it at (max 3000 V)

 The DRIFT Voltage monitoring will be started within the auxiliary programs by the DCS automatically and will give

1) the current values with timestamp in : padme-dcs/data/MMTDRIFT.txt
2) a history file (frequency each 2 secs) in : padme-dcs/history/MMTDRIFT.txt

 data  will be available also (at ~20 sec frequency) inside the Padme dcs monitoring at :
       http://l0padme3.lnf.infn.it:9090/dcs
  --> inside the menu go to CHAMBER/TMM/CHAMBER_TMM

