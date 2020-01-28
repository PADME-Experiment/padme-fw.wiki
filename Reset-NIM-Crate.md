This procedure must be followed if the vetos are not answering to command or the trigger board gives
problems in the initialization.

At the moment only the NIM crate on the right side of ECal when seen from the back in BTF (IP=192.168.62.20) is remotely monitored.
This crate houses the Trigger Board AND the PVeto/HEPVeto HV and amplified readout from SiPMs.

Eveto HV and electronics instead is housed in the left NIM crate, which is NOT remotely accessible via network.

Type "telnet 192.168.62.20 8100"

then type "CAEN" (uppercase!) and "↵" (return).

Type "c" to display the crate map.

Type "o" and then "↵" to turn the crate off. Wait till you see the VME currents and fan speeds go to 0.

Type "o" and then "↵" again to turn the crate back on. Wait till VME currents and fan speeds are back to normal.

Type "q" and "↵" to exit, then "q" and "↵" again, "ctrl"+"]" to get the telnet prompt, 

and finally type "quit" and "↵".

If you want to reset the NIM crate on the left side of ECAL when seen from the back in BTF   **THIS IS NOT REMOTELY MONITORED**: you have to get access in BTF and reset manually the ON/OFF switch.

In case you follow the reset procedure **YOU HAVE TO RESET THE VETOS MANUALLY** as described in the 
[[Setup Vetos]] shifter page.