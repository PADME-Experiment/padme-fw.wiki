This procedure needs two terminals logged on **l0padme1** as **daq**. After logging on, cd to directory DAQ.

**Terminal 1 (T1): RunControl server**

Start RunControl server with command

`./RunControl --server --interactive`

This will start the server leaving it connected to the current terminal so that the user can see all the log messages (useful for troubleshooting).

**Terminal 2 (T2): RunControl client**

Start RunControl client with command

`./RunControl --no-gui`

This will start the RunControl client in text mode. All commands will be given on this terminal. The `help` command can be used to know which commands are available at any point of the RunControl procedure.

## Verifying and changing the setup

Before starting a new run it is wise to verify which setup is currently loaded and change it if needed. For the time being, unless told otherwise by the Run Coordinator, the correct setup is **full201809**, i.e. all boards are acquired.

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
Use this procedure only if you want to `stop the main RunControl server`. This should be done only if the stop_run procedure fails and/or the system gets in a patological state. If you just want to stop the RunControl client (e.g. to move it to another terminal) then use the **Q** command.
```
SEND (q or Q to Quit): shutdown
Sending shutdown
exiting
Server's gone. I'll take my leave as well...
Closing socket
```
## Notes
If initialization fails, there is a long timeout before the system will give back control to the user. This will be improved. In the meanwhile one can stop both the client and the server with CTRL-C and then apply the standard [[Clean-up Procedure]].

## Log files
All active processes used in DAQ produce a log file which can be very useful to verify if the DAQ is running smoothly. All log files for a given run are stored in a single directory named after the run (e.g. `run_0000000_20181005_094240/log`). This directory is created inside the `DAQ/runs` subdirectory (i.e. `DAQ/runs/run_0000000_20181005_094240/log` for the previous example).

To check if the **trigger board is correctly receiving the trigger from the BTF**:
```
[daq@l0padme1 log]$ tail -f run_0000000_20181005_094240_trigger.log 
... Some setup messages ...
2018/10/05 09:44:54 - Starting trigger generation
- Opening output stream '/home/daq/DAQ/local/streams/run_0000000_20181005_094240/run_0000000_20181005_094240_trigger'
Current masks: trig 0x01 busy 0x00 dummy 0x00 0x00
- Trigger 0 0x3a418cf3f0c8fb  605388065019 0x1  233
- Trigger 100 0x53418d0bc69413  605787952147 0x1  333 4998.588867ms 5s
- Trigger 200 0x6c418d239c546c  606187836524 0x1  433 4998.554688ms 5s
... Trigger number keeps growing steadly ...
```
To check if the **event merger is receiving data from all boards with the correct synchronization**:
```
[daq@l0padme1 log]$ tail -f run_0000000_20181005_094240_merger.log 
... Some setup messages ...
Board 26 has id 7 and SN 203
Board 27 has id 8 and SN 187
Board 28 has id 9 and SN 188
- Written 100 events
- Written 200 events
... Number of written events keeps growing steadily ...
```
When the event merger is not synchronized with the event trigger, please check the setup: for example, if we are taking data at 50 Hz with the complete set of detectors, "full201809" is the setup to choose. Another setup at this rate could cause a de-synchronization.

Any problem in the DAQ will immediately show up in the **event merger log file**. In this case the run should be stopped and the clean-up procedure should be applied before starting a new run.

An example of problems linked to the **trigger board loosing packets** looks like this:
```
... all good up to now ...
- Written 7000 events
- Written 7100 events
*** Board  0 - Board time 357818173696 less than Trigger time 394468561288: skip event and try to recover
*** Board  0 - Board time 357838171793 less than Trigger time 394468561288: skip event and try to recover
*** Board  0 - Board time 357878168337 less than Trigger time 394468561288: skip event and try to recover
... problem messages keep repeating over and over ...
```