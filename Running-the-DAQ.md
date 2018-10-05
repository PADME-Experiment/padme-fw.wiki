This procedure needs two terminals logged on l0padme1 as daq. After logging on, cd to directory DAQ.

**Terminal 1 (T1): RunControl server**

Start RunControl server with command

`./RunControl --server --interactive`

This will start the server leaving it connected to the current terminal so that the user can see all the log messages (useful for troubleshooting).

**Terminal 2 (T2): RunControl client**

Start RunControl client with command

`./RunControl --no-gui`

This will start the RunControl client in text mode. All commands will be given on this terminal. The `help` command can be used to know which commands are available at any point of the RunControl procedure.

## Verifying and changing the setup

Before starting a new run it is wise to verify which setup is currently loaded and change it if needed.

```
SEND (q or Q to Quit): get_setup
Sending get_setup
full201809
SEND (q or Q to Quit): get_setup_list
Sending get_setup_list
['full201809', 'sac201807', 'single201810', 'target201809', 'test201806', 'test201809', 'veto201809']
SEND (q or Q to Quit): change_setup target201809
Sending change_setup target201809
target201809
```
## Initializing a new run
```
SEND (q or Q to Quit): new_run
Sending new_run
Run number (next or dummy): dummy
Sending dummy
new_run - new run will have number 0
```
WARNING: for the time being, only **dummy** is supported.
```
Run type: TEST
Sending TEST
new_run - new run will have type TEST
```
Note: supported run types are TEST, DAQ, CALIBRATION, COSMICS, RANDOM. Uppercase is mandatory.
```
Shift crew: Emanuele
Sending Emanuele
Start of run comment: My first test run
Sending My first test run
```
Both "Shift crew" and "Start of run comment" accept free format text of (almost) indefinite length. Try to be as detailed as possible in describing the run conditions (beam status, HV status, ADC boards included, special conditions, etc...).

Now the run initialization procedure can start. Expect a delay of several seconds before the first message is shown.
```
level1 0 ready
merger ready
trigger ready
adc 0 zsup_ready
adc 0 init
adc 0 ready
New run initialization completed correctly
init_ready
```
Warning: the initialization procedure for the full experiment (29 ADC boards) takes up to 2 minutes, so wait patiently.

## Starting a new run after initialization
```
SEND (q or Q to Quit): start_run
Sending start_run
Run started correctly
run_started
```
## Stopping a run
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
## Exiting from the system
```
SEND (q or Q to Quit): shutdown
Sending shutdown
exiting
Server's gone. I'll take my leave as well...
Closing socket
```
## Notes
If initialization fails, there is a long timeout before the system will give back control to the user. This will be improved. In the meanwhile one can stop both the client and the server with CTRL-C and then apply the standard [[Clean-up Procedure]].