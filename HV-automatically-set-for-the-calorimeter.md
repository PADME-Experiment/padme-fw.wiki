It's possibile tosate automatically the HV for each channel the calorimeter.

In **dcs@l0padme1**
in the folder padme-dcs look for the setvolt_ecal.cc program and setvolt_ecal.exe

By default the program is taking the values from CalorimeterMap15pC.txt file(hardcoded in the program).  
If you want to switch to CalorimeterMap20pC.txt in the same folder please change the file name in the code and recompile with make and launch it with ./setvolt_ecal.exe

