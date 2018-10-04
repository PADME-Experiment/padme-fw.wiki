This procedure must be done if the DAQ boards are not initialized during a new run. Please remember that board n. 28 (target) must be **MANUALLY** restarted, that means you will need to enter the BTF area and switch off/on the board, which is placed close to the cross.

1) First of all, you must log to daq@l0padme1 (pw: work-1). 

2) Boards are associated to two IP addresses (192.168.62.3 and 192.168.62.4), so **the instructions must be followed twice, one for IP address**. Type "telnet 192.168.62.x 8100", where the x stands for 3 or 4, then type "CAEN" and "↵".

3) Type "c" to display the crate map. 

4) The "o" button both switch off and on the board, then type "o" and then "↵" once to turn them off, wait some seconds and turn them on again, always with the "o" and "↵" button.

5) Type "q" twice to exit, then "ctrl"+"]", and finally "quit" and "↵".

6) Repeat the step 2) to 5) with the other IP address, and then the boards from 0 to 27 will be restarted.