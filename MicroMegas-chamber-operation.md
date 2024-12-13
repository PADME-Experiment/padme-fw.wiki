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




Before starting a physics run after a maintenance, you should do a pedestal run. 
(It is not needed to do a pedestal run before every physics run) 

You should connect to each of the two SRS boards individually and load the correct files. 

6 apv - time with 675 ns

To start the DAQ, you should be in the following directory: 

/to-be-filled/chamber/acq_DAQ/... 

The command to start the DAQ is: ./browser --online 

Set in the monitoring system the type of run you will perform. 
In this case it will be pedestal run. 


When starting a pedestal run - the messages should turn in green. 
If there is something in red, as usual, this means there is an error.

2000 pedestals should be collected
After that - stop the DAQ 
The important file will be run28.root 

Before starting a Physics run, the file with the pedestals should be loaded. 

Again, it should be loaded on the both boards. 

The command to start the DAQ is again: ./browser --online

Set in the monitoring system the type of run you will perform. 
In this case it will be physics run. 

When everything is done - start the run. If everything is green - it is ok! 
If there is something in red - there is an error. 



 


