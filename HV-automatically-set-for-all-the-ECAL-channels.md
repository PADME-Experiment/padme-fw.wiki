It's possibile to set automatically the HV for all the ECAL channels.

In **dcs@l0padme1**
in the folder padme-dcs look for the **setvolt_ecal_all.cc** program and **setvolt_ecal_all.exe**.

By default the program is taking the values from:   
**CalorimeterMap15pC.txt** file (hardcoded in the program).  

If you want to switch to:  
**CalorimeterMap20pC.txt** in the same folder please change the file name in the code and recompile with 
**make setvolt_ecal_all** and launch it with **./setvolt_ecal_all.exe**

