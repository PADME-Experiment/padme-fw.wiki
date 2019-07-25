**Warning!**

Right now the script in daq@l0padme1 doesn't work. 

Please, log into dcs to make the operation.

**********************

To set **ON** **all** ECAL channels to the currently used standard voltage setup (at the moment the 15 pC/Mev) log to **dcs@l0padme1** then :
 1. **cd padme-dcs**
 2. **./setvolt_ecal_all.exe**

To set **OFF** **all** ECAL channels log to daq@l0padme1.then :
 1. **cd padme-dcs**
 2. **./offvolt_ecal_all.exe**

To set a **single channel** to its standard voltage :
1. **cd padme-dcs**
 2. **./setvolt_ecal_single.exe**

**************************
TO CONFIGURE BETTER:
**************************

To set **ON** **all** ECAL channels to the currently used standard voltage setup (at the moment the 15 pC/Mev) log to daq@l0padme1.then :
 1. **cd DAQ/tools**
 2. **./setvolt_ecal_all.exe**

To set **OFF** **all** ECAL channels log to daq@l0padme1.then :
 1. **cd DAQ/tools**
 2. **./offvolt_ecal_all.exe**

To set a **single channel** to its standard voltage :
1. **cd DAQ/tools**
 2. **./setvolt_ecal_single.exe**
