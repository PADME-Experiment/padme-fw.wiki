The PADME DAQ system runs on a set of servers installed on a rack located in the BTF Experimental Hall 1.

### l0padme4 and l0padme5U
These are the front end nodes connected to the ADC boards via optical fibers. They run the DAQ and Zero Suppression processes.

### l1padme1 and l1padme2
These are the on-line data server nodes ecah containing 17 TiB of RAID6 disk space. They run the Merger and Level1 processes.

### l0padme1
This is the central DAQ system. It runs the RunControl, the Trigger and the DCS processes.

### l0padme3
This node runs the Monitor system and some on-line reconstruction processes.

### Network switches
On the upper area of the rack a stack of three switches handles the network connections for the DAQ servers and the 10Gbps uplink to the LNF IT services.