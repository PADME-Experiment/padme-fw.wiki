## Active TARGET Operation and Readback Position Target/Mimosa ##
____________
Login to target@l0padme3 (pw: YouShouldKnowYourself) and go to "/home/target/DCS/DiamondUser".

**How to run the USER Target GUI**

1) source init_dcs_user.sh  

2) root -l UserGUI_Target.C   

Be careful: from the Target PC in the CR, everyone should be able to use, it is always open.    

______________________

[[http://www.le.infn.it/padme/forWEB/USERDiamondGUI.png]]

The GUI is divided in two parts ):

a)  **USER CONTROL DIAMOND** on the left;    
 
b)  **USER FEEDBACK MOTORS** on the right.    
____________________________________

a)  **USER CONTROL DIAMOND**

A ReadBack of the Low Voltage and High Voltage of the Diamond is provided with a fast refresh.

In addiction there are two buttons:

"**SET LV at 5V and HV at -250 V**" that allows to TURN ON the Diamond;

"**Turn OFF HV and LV**" that allows to TURN OFF the Diamond.  

Please, Be Careful!

Once the Turn ON button is pressed, the button is disabled and a Turn OFF is necessary.

For any necessity, press the "Help" button.  

Even if there are some low levels safety control in the GUI, please don't hesitate to stop the GUI if there are any problems - such as written values are not the ones that we expected (REMEMBER: HV -250 V if ON, few um for the current; LV 5 V, limit current 0.25 A).

b)  **USER FEEDBACK MOTORS**

Two potentiometers allow to have a readback of the position of the Target and Mimosa.  
The GUI provides the readback of the voltage and current of the potentiometer.  
In addiction another box provides the related position of each detector.    

If the output of the LV is disabled, it's not possible to have a readback of the position for the motors, turn on the diamond before doing any operation (a new version of the GUI will be used).    

The potentiometers have to be fixed better and the written position on the GUI in principle could not be exactly the same of the real one of the ruler.


Safety suggestion: don't move the Diamond while is ON in this phase of the experiment.
The instructions of the motors software is available from: [[Diamond and Mimosa step motors - how to]]

Please contact Federica (federica.oliva@le.infn.it) for any problem.