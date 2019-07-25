At the moment only the crate on the right side of ECal when seen from the back in BTF (IP=192.168.62.20) is remotely monitored.
This crate houses the Trigger Board AND the PVeto/HEPVeto HV and amplified readout from SiPMs.

**********************
Warning! Right now the script in daq@l0padme1 doesn't work. 

Please, log into dcs to make the operation.

**********************

To set DOWN the NIM crate without entering BTF you have to log in as **dcs@l0padme1** and issue the

1. cd **bin**
2. **./off_nim_right**

To reset UP the NIM crate without entering BTF you have to log in as **dcs@l0padme1** and issue the following
commands : 

1. cd **bin**
2. **./on_nim_right**

**********************
TO BETTER CONFIGURE
**********************

To set DOWN the NIM crate without entering BTF you have to log in as **daq@l0padme1** and issue the
command : **./DAQ/tools/off_nim_right**

To reset UP the NIM crate without entering BTF you have to log in as **daq@l0padme1** and issue the
command : **./DAQ/tools/on_nim_right**

*************************

If you want to reset the NIM crate on the left side of ECAL when seen from the back in BTF   **THIS IS NOT REMOTELY MONITORED**: you have to get access in BTF and reset manually the ON/OFF switch.

This crate houses the EVeto  HV and amplified readout from SiPMs.

In case you follow the reset procedure **YOU HAVE TO RESET THE VETOS MANUALLY** as described in the 
[[Setup Vetos]] shifter page.