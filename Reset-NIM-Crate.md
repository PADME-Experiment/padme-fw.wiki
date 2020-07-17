This procedure must be followed if the vetos are not answering to commands or the trigger board gives
problems in the initialization.

There are 2 NIM crate on the right side of ECal when seen from the back in BTF (IP=192.168.62.20) and the other on the left side close to the wall (IP=192.168.62.21).
The first crate house the Trigger Board AND the PVeto/HEPVeto HV and amplified readout from SiPMs.
The second crate house the Eveto HV and electronics.

1. Type "telnet 192.168.62.20 8100"    or "telnet 192.168.62.21 8100"
2. then type "CAEN" (uppercase!) and "↵" (return).
3. Type "c" to display the crate map.
4. Type "o" and then "↵" to turn the crate off. Wait till you see the VME currents and fan speeds go to 0.
5. Type "o" and then "↵" again to turn the crate back on. Wait till VME currents and fan speeds are back to normal.
6. Type "q" and "↵" to exit, then "q" and "↵" again, "ctrl"+"]" to get the telnet prompt, 
7. and finally type "quit" and "↵".


In case you follow the reset procedure **YOU HAVE TO RESET THE VETOS MANUALLY** as described in the 
[[Setup Vetos]] shifter page.