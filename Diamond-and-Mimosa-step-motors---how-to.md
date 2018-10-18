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
* operation AND cross-checks (only basic checks are available at the moment)   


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

CROSS-CHECKS and LOW-LEVEL FEEDBACK  ([[Fig. 3|http://www.le.infn.it/padme/forWEB/Motors_screenshot/figure3motors.png]])


BEFORE STARTING:
The motor control software provides a (coarse) feedback via a _status word._  

At the moment, a visual inspection of the movement and position of the active Target (not yet for Mimosa) is provided by a  webcam (accessible [[here|http://192.168.62.102/target.html]]) framing a gauge which moves with the active target across a fixed ruler. PLEASE, use it to monitor the target movement.   
No visual inspecton of the position of Mimosa is available yet.   

**To access the _status word:_** before operating the motors, select _Pre Operational mode_ from the _Configuration&NMT_ tab. Then, select _Object and Management_ and later _PDO Receveid._   
Double click on **status word** (it will appear on the right). Come back to _Configuration&NMT_ and select _Start node._



------------------------------

HOW TO MOVE THE DETECTORS   ([[Fig. 4 | http://www.le.infn.it/padme/forWEB/Motors_screenshot/figure4motors.png]])

From _Drives Mode_ select _Profile Position Mode_ and follows the following sequence of steps:  

1)POWER ON   
2)set MOVEMENT MODE RELATIVE    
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