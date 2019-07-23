At the moment only the crate on the right side of ECal when seen from the back in BTF (IP=192.168.62.20) is remotely monitored.
This crate houses the Trigger Board AND the Veto HV and amplified readout from SiPMs.
In case you follow the reset procedure **YOU HAVE TO RESET THE VETOS MANUALLY** as described in the 
[[Setup Vetos]] shifter page.

To set DOWN the NIM crate without entering BTF you have to log in as **daq@l0padme1** and issue the
command : **./DAQ/tools/off_nim_right**

To reset UP the NIM crate without entering BTF you have to log in as **daq@l0padme1** and issue the
command : **./DAQ/tools/on_nim_right**