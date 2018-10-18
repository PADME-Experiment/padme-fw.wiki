Operating Voltage of the motor drivers:  28 to 48 V DC (to be checked on the LV supply during access to the BTF experimental area - Target area -).   

## Instructions to operate the step motors ##
The software to control the motors **NanoCan** is installed on a laptop running Windows (located in the BTF - Target area), connected to the drivers through two USB to CAN cables.

If you need to operate remotly, connect to the Windows laptop through Team Viewer  
ID:      113918058   
Pass:    padmemotors    

For a preliminary check of the communication between laptop and motors, open MiniMon (on the desktop) and check if there is the connection with the CAN.

------------------------------



Open **NanoCan** (on the Desktop).   
The sequence of steps to follows is:   
* initialization
* check of the configuration
* operation AND cross-check (only basic checks are available at the moment)   


------------------------------

INITIALIZATION ([[Fig. 1|http://www.le.infn.it/padme/forWEB/Motors_screenshot/figure1motors.png]])


From Configuration&NMT select Initialize CAN

Select USB CAN Adapter

IO device C3: TARGET  
IO device D4: MIMOSA   

The software will load the parameters from the driver

These are not fixed names.
If the system restarts, it may happen that the labels of the USB CAN adapter change. 
Please contact Federica (federica.oliva@le.infn.it) if this happen. A stable association will be sorted out as soon as possible. 

------------------------------

CHECK of the CONFIGURATION  ([[Fig. 2|http://www.le.infn.it/padme/forWEB/Motors_screenshot/figure2motors.png]])

To check that the motor model and series are correct, navigate through the following tabs: 
Node Configuration -> Motor and Drive Settings    
The values to be selected in the menu are:  

Motor series:  ST6018     
Motor model: ST6018K2008 


------------------------------

LOW-LEVEL FEEDBACK  ([[Fig. 3|http://www.le.infn.it/padme/forWEB/Motors_screenshot/figure3motors.png]])


BEFORE STARTING:
We have a feedback of the movement for both drivers through the software (at low level).
We have a visual check for the movement of the active Target (not yet for Mimosa): a small webcam (accessible [[here|http://192.168.62.102/target.html]]) allows checking the position of the target with respect to a ruler. 

I suggest to use this feedback just to check if the detector has been moved.

Before working, select Pre Operational mode from Configuration&NMT

Select from Object and Management, than PDO Receveid. 
Double click on status word (has to appear on the right)


Then return to Configuration&NMT and select Start node.



------------------------------

HOW TO MOVE THE DETECTORS?   ([[Fig. 4 | http://www.le.infn.it/padme/forWEB/Motors_screenshot/figure4motors.png]])

From _Drives Mode_ select _Profile Position Mode_



1)POWER ON   
2)MOVEMENT MODE RELATIVE    
3)INSERT THE VALUE OF THE MOVEMENT IN THE BOX TARGET (in um)     
4)START    
5)POWER OFF     




Choose a negative movement to go from the detectors towards the beam.
(i.e. -1000 steps of the target means -1 mm from the wall to the beam, for Mimosa means -1 mm from the door to the target)


Power On:  the status word changes from 0x2660 -> 0x237 

When the detector is moving,  after pushing Start  0x237 ->0x267
When the detector has been moved (the final position has been reached) 0x267->0x237

BE CAREFUL FOR THE MOMENT ALWAYS CHEK VISUALLY YOUR MOVEMENT!


------------------------------