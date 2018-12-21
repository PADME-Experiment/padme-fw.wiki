The PADME DAQ system runs on a set of servers installed on a rack located in the BTF Experimental Hall 1.

### l0padme4 and l0padme5
These are the front end nodes connected to the ADC boards via optical fibers. They run the DAQ and Zero Suppression processes.

### l1padme1 and l1padme2
These are the on-line data server nodes ecah containing 17 TiB of RAID6 disk space. They run the Merger and Level1 processes.

### l0padme1
This is the central DAQ system. It runs the RunControl, the Trigger and the DCS processes.

### l0padme3
This node runs the Monitor system and some on-line reconstruction processes.

### Network switches
On the upper area of the rack a stack of three switches handles the network connections for the DAQ servers and the 10Gbps uplink to the LNF IT services.

### Start-up procedure
The switch-on procedure for the DAQ system is the following:
1. Verify that the power lines are enabled and all the servers and switches are connected to two horizontal bars with the power plugs in stalled on the back of the rack.
2. Verify that the network switches are up. At startup they need a few minutes to fully initialize: wait for the network switches to stbilize before proceeding.
3. Turn on the DAQ servers in the following order: l0padme1 - l0padme4 - l0padme5 - l1padme1 - l1padme2 - l0padme3. Make sure each server has completed the boot before proceeding with the next (exceptions: l0padme4 and l0padme5 can be booted at the same time, l1padme1 and l1padme2 can be booted at the same time).

### Shut-down procedure
In case of programmed power cuts, it is important to switch off the rack hosting the DAQ system to avoid damages to the servers.

Servers must be turned off in the following order: l0padme3 - l1padme1 - l1padme2 -l0padme4 - l0padme5 - l0padme1
To turn off a server the user must first log in as `daq` and then run the `sudo shutdown now` command.