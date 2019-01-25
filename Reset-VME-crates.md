**VERY IMPORTANT!** The VME crates reset turns off vetoes: if you perform a reset, please remember to turn on vetoes again (as explained [here](https://github.com/PADME-Experiment/padme-fw/wiki/Setup-vetos)).

This procedure must be followed if one or more of the ADC boards are not initialized during the `new_run` procedure or if the `end_run` procedure fails with problems with the ADC boards.

Please note that board **28** must be **MANUALLY** restarted with the procedure described in **Restarting board 28** below.

## Restarting boards 0 to 27

ADC boards 0 to 27 are mounted on two VME crates on the two sides of the electromagnetic calorimeter. Each board has its own IP address:
* **192.168.62.3** is the crate hosting boards 0 to 13 (right side of ECal when seen from the back)
* **192.168.62.4** is the crate hosting boards 14 to 27 (left side of ECal when seen from the back)

The following instructions must be executed **twice**, once per IP address, while being logged on **l0padme1** as **daq** (usual password).

1. Type "telnet 192.168.62.x 8100", where the x stands for 3 or 4, then type "CAEN" (uppercase!) and "↵".
2. Type "c" to display the crate map. 
3. Type "o" and then "↵" to turn the crate off. Wait till you see the VME currents and fan speeds go to 0.
4. Type "o" and then "↵" again to turn the crate back on. Wait till VME currents and fan speeds are back to normal.
5. Type "q" and "↵" to exit, then "q" and "↵" again, "ctrl"+"]" to get the `telnet` prompt, and finally type "quit" and "↵".

Repeat the steps 1 to 5 for both IP addresses: all boards from 0 to 27 have now been restarted.

## Restarting board 28

Board 28 is the ADC board collecting data from the diamond target. It is located in a small red VME crate vertically positioned beside the target/mimosa cross. Unfortunately, this crate is not accessible via the network and must be reset manually.

For this the shifter must request access to BTF Experimental Hall 1 specifying to the operators that the **magnets must be switched off**.

**Together with a BTF expert**, the shifter must then reach the instrumented area beside the diamond target, locate the red VME crate (photo will be added) and switch it off and on again using the green switch on the crate itself.