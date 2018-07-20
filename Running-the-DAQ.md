This procedure needs three terminals logged on l0padme1 as daq. After logging on, cd to directory DAQ.

**Terminal 1 (T1): RunControl server**

Start RunControl server with command

`./RunControl —server —interactive`

This will start the server leaving it connected to the current terminal

**Terminal 2 (T2): RunControl client**

Start RunControl client with command

`./RunControl —no-gui`

This will start the RunControl client in text mode

**Terminal 3 (T3): Trigger controller**

Start Trigger controller with command

`./PadmeTrig.exe -c btftrig.cfg >> PadmeTrig.Log &`

This will start the Trigger controller and disable all triggers

**Frist step: on T2 initialize and start the new run**
```
SEND (q or Q to Quit): new_run
Sending new_run
Run number (next or dummy): dummy
Sending dummy
new_run - new run will have number 0
Run type: TEST
Sending TEST
new_run - new run will have type TEST
Shift crew: Emanuele
Sending Emanuele
Start of run comment: My first test run
Sending My first test run
level1 0 ready
merger ready
trigger ready
adc 0 zsup_ready
adc 0 init
adc 0 ready
New run initialization completed correctly
init_ready
SEND (q or Q to Quit): start_run
Sending start_run
Run started correctly
run_started
```
**Second step: on T3 start the triggers**

`./start_trig.sh`

The run is now active.

**To stop the run**

On T3 `./stop_trig.sh`

On T2
```
SEND (q or Q to Quit): stop_run
Sending stop_run
End of run comment: My end of run
Sending My end of run
adc 0 daq_terminate_ok
adc 0 zsup_terminate_ok
trigger terminate_ok
merger terminate_ok
level1 0 terminate_ok
Run terminated correctly
terminate_ok
```
**To exit from the system**

On T2
```
SEND (q or Q to Quit): shutdown
Sending shutdown
exiting
Server's gone. I'll take my leave as well...
Closing socket
```
