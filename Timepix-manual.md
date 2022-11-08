# **Timepix operational manual**

## 1. Install VNC server
Command:
apt-get install tigervnc-viewer

## 2. Run vnc
### 2.1. Run the command:
xtigervncviewer -SecurityTypes VncAuth,TLSVnc -passwd $HOME/.vnc/passwd
padmetpix.lnf.infn.it:1 Shared=1

here $HOME/.vnc/passwd is the file containing the encrypted password to the timepix main
computer; download the file in the email and change $HOME/.vnc/passwd to point to the location of the
downloaded file


### ---  or use remmina - machine:  padmetpix.lnf.infn.it:1 via VNC

### 2.2. log on the machine

     * userid is timepix
     * password is  widepix

## 3. Start  the manager process

### 3.1. open terminal

### 3.2. change directory

cd advacam/atpx3/bin/

### 3.3. start the process

./atpx3mgr.orig

  You should see something like :

![image](https://user-images.githubusercontent.com/10233641/194356722-ad556a8e-8c5f-44cd-a65d-3b4325bb97ca.png)

Leave this terminal open, and follow next instructions.

## 4. Start the application

### 4.1. open a new terminal

### 4.2. change directory

cd advacam/controlapp/

### 4.3. start the application

./main_data.py

## 5. Start data acquisition

### 5.1. Initialize system

Press the button _Init System_ and wait for response _Init system rc=0_ (visible at the bottom
left part of the app window)

you should see at the bottom of the window something like :

![image](https://user-images.githubusercontent.com/10233641/194357413-3b298c2c-d73b-48f3-99cd-3116d9375504.png)


### 5.2. Set Threshold

Press the button _Set_ (a good default value is 50) in the Threshold square of the application and wait for response
_Set Thl Ok_

![image](https://user-images.githubusercontent.com/10233641/194357951-115b80b8-d9b1-4942-8b5f-bf97d8f64bcb.png)

### 5.3. Check preview mode to see the data frames

Press the checkbox _Preview_

![image](https://user-images.githubusercontent.com/10233641/194358242-12d5b3aa-022a-4849-8dbc-16624051f130.png)

### 5.4. Start data acquisition

Don’t change the parameters for _Time_ and _Count_

Press _Start_ button. You should see the message _Start Meas rc=0_

![image](https://user-images.githubusercontent.com/10233641/194358482-05c6c9c8-c494-4fcf-80c9-77e8efff4982.png)

### 5.5. Data Acquisition is finished properly without errors.

You should see this message _Acquisition finished OK_.

![image](https://user-images.githubusercontent.com/10233641/194358703-202b3106-979a-43cb-b8b7-921e5925d19d.png)

### 5.6. Problems with the app or the process

If a problem occur during data acquisition or initialization see the next point (6. Restarting)

## 6. Restarting

### 6.1. Close the application and stop the process _atpx3mgr.orig_

![image](https://user-images.githubusercontent.com/10233641/194358994-0f9f9752-b2fc-49be-80ae-dd2507ddba7a.png)

### 6.2. Turn off the power supply

Run this script:

~/pwb_mon.pl -a pwb1 of5; ~/pwb_mon.pl -a pwb2 of5

![image](https://user-images.githubusercontent.com/10233641/194359257-8d8eb5af-eb4d-485c-bdf7-66652a2f0845.png)


### 6.3. Follow the steps from 3 to 5 (in that order)

## 7. If the main computer is rebooted

### 7.1. Check that NO processes from advacam are running

Run the command:

systemctl status advacam.service advacamx.service advacam_proc.service

![image](https://user-images.githubusercontent.com/10233641/194359517-b6298bf2-ac95-4fa4-90a1-19b9df4ae1a9.png)

### 7.2. If there is an active process

Run the command:

sudo systemctl stop advacam.service advacamx.service advacam_proc.service

password: widepix

![image](https://user-images.githubusercontent.com/10233641/194359821-c0f9358f-9ec4-47df-a191-1fc8688d1f57.png)




