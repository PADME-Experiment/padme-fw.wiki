A complete Remote Shifter manual is in preparation.

As a pre-requisite, remote shifts require the shifter to access the INFN-LNF network via a VPN or by ssh through slcalc.

To get remote access to all machines and/or web pages of the PADME experiment, you need an account at the LNF Computing Center. If you do not have one, you can request it using the form at this link:

http://www.lnf.infn.it/Calcolo/cgi-bin/newaccountrequest.pl

Besides your personal data, you can fill the form with the following information:

* **LNF Office Building:** 09 – Daphne building
* **Room:** BTF-CR
* **Phone number:** 2417
* **Position:** Ospite (please check with Paola Gianotti your current position)
* **Expiration Time:** 12 months (please check with Paola Gianotti your current position)
* **Reason for account request (intended work):** Shifts at PADME experiment
* **Account platform type:** Unix
* **Who is your supervisor (specify none if not applicable):** none
* **Group:** padme [Paola.Gianotti@lnf.infn.it]
* **Do you have an account on LNF Computing Service Machines?** No
* **How do you want to be notified about this request?** By E-Mail to your Account Responsible

Please note that the procedure to obtain the account can take a few working days: make sure to send the form well in advance of your shift. When the account is active, Paola Gianotti, the Account Responsible for PADME, will receive an e-mail and will notify you.

### VPN set-up ### 
Once you have obtained your account, you need to connect to the INFN LNF network using a Virtual Private Network (VPN). Detailed instructions on how to install and configure the VPN client on your node can be found at this link:

http://www.lnf.infn.it/computing/networking/   →  Networking  →  Network LNF  →  VPN

If your account is active, you should be able to download the OpenVPN configuration for “lnfusers”: this will give you direct access to all nodes and services of the PADME experiment.

### Access through slcalc ###
An alternative way to access the PADME machines is by ssh-ing into your slcalc acount first. You can request your account at this link:

https://computing.lnf.infn.it/servizi/accesso-ssh/

Once you receive confirmation, you can log in by 
```
ssh -XY your_lnf_username@lxgw.lnf.infn.it
```
## Viewing the Online Monitor and ELog ##

### Through VPN ###
If you're connected by enabling the VPN, open a browser window and for the Online Monitor simply enter the following address:
http://l0padme3.lnf.infn.it:9090/main
For the ELog, enter the following address:
http://padmesrv2.lnf.infn.it:8080/

### Through slcalc ###
If you are connecting by ssh via slcalc, you need to set the tunneling for the monitor and the ELog when establishing the connection. When initally connecting, for the monitor do 
```
ssh -L 9090:l0padme3.lnf.infn.it:9090 your_lnf_username@lxgw.lnf.infn.it
```
For the ELog, in another terminal window do
```
ssh -L 8080:padmesrv2.lnf.infn.it:8080 your_lnf_username@lxgw.lnf.infn.it
```
Then in a browser window, for the monitor type http://localhost:9090 and for the ELog type http://localhost:8080/

## Running the DAQs ##
A recommended workflow for starting and stopping runs.

To start or stop a run, you might need 5 individual terminal windows open: one for the PADME DAQ; two for the MM Chamber and two for the TMM Chamber. If you're connecting via slcalc, make sure you have logged into slcalc in all of them, then proceed to ssh into the individual machines. If you're using VPN, you can directly ssh into the machines. There are two chamber servers which run in ```screen``` sessions and two browsers, which do not run in screen.

### Terminal window 1: PADME DAQ ###
In this window you can have the run control to start and stop the PADME DAQ, do cleanup procedure if needed or monitor the logs.

Detailed instructions on running the PADME DAQ are available [here](https://github.com/PADME-Experiment/padme-fw/wiki/Running-the-DAQ).

**Please remember to free the run control client when you're not using it.**

### Terminal window 2: MM Chamber server ###
Here you can start and kill, as well as monitor the MM Chamber server. The main tool to control the server is the browser, which will be in the next window; here you can just start the server and check for errors. It runs in a screen session on monitor@l0padme3. To open it, first log in:
```
ssh -XY monitor@l0padme3
```
Then type 
```
screen -r chamber
```
If someone else is already attached to the screen, instead do 
```
screen -d -r chamber
```
to detach them first.
In the screen session you should be logged in via ssh in daq@l0padme2 where the MM DAQ is. If someone has logged out, you need to log in again. 

**Starting the server:**
If you're starting a new run and the server was killed for some reason, you need to start it again. Detailed instructions are available [here](https://github.com/PADME-Experiment/padme-fw/wiki/NEW-%E2%80%90-MicroMegas-DAQ-instructions#step-2-run-daq), section "SERVER".

**Monitoring:**
If there's an ongoing run, you should see the server after executing the screen command. To verify that triggers are collected properly, the last line should have a dash rotating and a growing number representing the collected triggers.

**It's recommended to detach from the screen when you're not using it.** To do that, press Ctrl+A+D.

### Terminal window 3: MM Chamber Browser ###
Here you can open the browser which controls the MM Chamber server. It allows you to start and stop the runs.

Detailed instructions on what you should do are available [here](https://github.com/PADME-Experiment/padme-fw/wiki/NEW-%E2%80%90-MicroMegas-DAQ-instructions#step-2-run-daq).

You can safely close the browser when you're not using it. It might also crash, it is safe to kill it.

### Terminal window 4: TMM Chamber server ###
Same as for the MM Chamber server, the TMM server runs in a screen session on l0padme3:
```
ssh -XY monitor@l0padme3

screen -r tmm
```
Inside the screen session you should be logged in daq@192.168.60.10.

The actions are the same as for MM, you use this terminal if you need to restart the server or to monitor it. Detailed instructions available [here](https://github.com/PADME-Experiment/padme-fw/wiki/NEW---TMM-chamber-DAQ).

**Remember to detach from the screen when you're not using it!**

### Terminal window 5: TMM Chamber Browser ###
Same as for the MM, here you operate the browser that controls the TMM server. Instructions how to start and stop runs available [here](https://github.com/PADME-Experiment/padme-fw/wiki/NEW---TMM-chamber-DAQ). 

**Keep in mind the browser currently responds slowly. Be patient and don't immediately click the buttons when you load and open config and pedestal files.**

## Action steps ##
### Starting a run ###
1. Do new_run in the PADME DAQ (terminal window 1)
2. Start the MM chamber server (terminal window 2)
3. Launch the MM chamber browser (terminal window 3). It needs time to load properly. Load the configuration and pedestals, set zsup and "Write file". **Do not press start yet!**
4. Start the TMM chamber server (terminal window 4)
5. Launch the TMM chamber browser (terminal window 5). It needs time to load properly. Load the configuration and pedestals, set zsup and "Write file". **Do not press start yet!**
6. Check if new_run executed successfully.
7. Click **Start** in the MM browser (terminal window 3) and TMM browser (terminal window 5). The start button should turn in green. The two servers should have the number of triggers (0 at this moment) and the rotating dash on the last row.
8. Do start_run in the PADME DAQ (terminal window 1).
9. Check that the number of triggers in the two chamber servers is growing.
10. Free the RunControl and detach the from the screens.

### Stopping a run ###
1. Launch the RunControl client in PADME DAQ (terminal window 1). Send stop_run.
2. Open the two chamber browsers (terminal windows 3 and 5) if they are not open. If the run has been ongoing for a while, they might be stuck, if so, kill them and reopen. Press **Stop** then **Kill Server**.
3. Go to the two chamber servers (terminal windows 2 and 4) and check if they are killed. If not, kill them manually.
4. Free the RunControl and detach the from the screens.
