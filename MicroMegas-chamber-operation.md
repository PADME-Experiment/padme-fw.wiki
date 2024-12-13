Very preliminary notes on the MicroMegas Chamber operation
To be edited for the next RUN 

The system is using 2 SRS boards and a trigger board. 
The SRS boards have the following adresses: 

Board 1 (OS) 10.0.4.2 
Board 2 (NAPOLI) 10.0.3.2


Configuration: 

![Notes on the SRS system ](https://cernbox.cern.ch/s/hadNUGIfqFzJ29N)

The trigger should be in position NIM and EXT (to recieve external trigger signals). 
It is coming from the PADME set up with a LEMO connector. 
The clock should be set to internal ~ it gives fews of a tens of a Hz 

The SRS boards and the trigger boards have different power supplies - noted in the photo. 

The Clock and Trigger out are connected to the SRS in the following configuration: 

In the CGF v.6 panel are mounted in the LAN ports 2 cables. 
The first port is connected to the J2 port of the 10.0.3.2 SRS Board. 
The third port is connected to the J2 port of the 10.0.4.2 SRS Board. 


