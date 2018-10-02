This procedure needs two terminals logged on l0padme1 as daq. After logging on, cd to directory DAQ.

**Terminal 1 (T1): RunControl server**

Start RunControl server with command

`./RunControl --server --interactive`

This will start the server leaving it connected to the current terminal so that the user can see all the log messages (useful for troubleshooting).

**Terminal 2 (T2): RunControl client**

Start RunControl client with command

`./RunControl --no-gui`

This will start the RunControl client in text mode. All commands will be given on this terminal.

## To initialize a new run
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
```
Warning: the initialization procedure takes up to 2 minutes, so wait patiently.

## To start a new run after initialization
```
SEND (q or Q to Quit): start_run
Sending start_run
Run started correctly
run_started
```
## To stop a run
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
## To exit from the system
```
SEND (q or Q to Quit): shutdown
Sending shutdown
exiting
Server's gone. I'll take my leave as well...
Closing socket
```
## Notes
If initialization fails, there is a long timeout before the system will give back control to the user. This will be improved. In the meanwhile one can stop both the client and the server with CTRL-C and then apply the standard [[general cleanup procedure|DAQ Clean-up Procedure]].