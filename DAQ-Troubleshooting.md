This page describes a few possible troubleshooting procedures which can be used if the usual [[Clean-up Procedure]] does not work. New procedures will be added when defined.

### Checking the log files for a run

In the `runs` directory of the `DAQ` area one can find all configurations and log files produced during a run. E.g. `runs/run_0000000_20181218_202212/cfg` will contain the configuration files for run `run_0000000_20181218_202212` while `runs/run_0000000_20181218_202212/log` will contain the log files for the same run.

Log files are named as `<run>_<process>.log`, e.g. `run_0000000_20181219_080153_trigger.log` is the log file for the trigger process. Looking into these files is usually the first thing to do when there is a problem.

Relevant files:
```
<run>_trigger.log      Trigger
<run>_merger.log       Merger
<run>_lvl1_<n>.log     Level1 stream <n>. Usually n=00-04
<run>_b<n>_daq.log     ADC board <n> DAQ process. n=00-28
<run>_b<n>_zsup.log    ADC board <n> zero suppression process. n=00-28
```

### RunControl stuck when changing setup
In rare occasions (under investigation), the RunControl server gets stuck when executing the `change_setup` procedure. In this case the shifter must exit from the RunControl client with `CTRL-C`, identify the process associated to the RunControl server with the `ps` command, `kill -9` this process, and finally restart the RunControl server.

```
[daq@l0padme1 DAQ]$ ps -fu daq | grep RunControl
daq       14622      1  0 11:27 ?        00:00:00 /usr/bin/python ./RunControl --server
daq       15288  61101  0 12:30 pts/2    00:00:00 grep RunControl
[daq@l0padme1 DAQ]$ kill -9 14622
[daq@l0padme1 DAQ]$ ./RunControl --server
```

### Trigger initialization problem
If the run initialization procedure fails or times out before showing the `trigger ready` message, the problem is usually due to the trigger board getting stuck. In this case the shifter should follow the reset procedure described in the **No triggers** paragraph below.

### Board initialization problem
If one of the boards gets stuck, it will not respond to the initialization procedure. In this case the list of `adc NN ready` messages will be incomplete and the system will not give back control to the operator for a long time (several minutes). If this happens, the best strategy is to follow the procedure described in **Exiting from the system** below, execute the usual [[clean-up procedure|Clean-up Procedure]], then [[reset the VME crates|Reset VME Crates]] and finally restart the whole system starting with the RunControl server. This whole procedure should be tried a couple of times before giving up. If after this the initialization keeps failing, it is time to call an expert.

If several boards fail at the initialization stage (message `adc <n> fail` on the RunControl client) this could be a problem with the clock signal propagation. A clear indication for this is that all boards up to a given one succeed and all (most) the others fail, e.g. 0->4 ok and 5->28 fail.

To verify if this is the problem (and to fix it), first ask for access to the experimental area, then go to the VME crates and look at the PLLLCK light of each ADC board: if this light is ON, clock signal is correctly synchronized, if it is OFF or blinking then there is a problem with the clock signal.

![PLLLCK light](http://www.lnf.infn.it/~leonardi/padme/img/plllck_light.png)

You should start this check from the VME crate on the right (close to the entrance door) looking at the left-most board (this is board 0) and then proceeding to the right. Then move to the VME crate to the left (close to the wall) and start again from the left-most board. Finally go the the target area and check the ADC board in the small red crate (board 28). You should find that the PLLLCK light is ON up to a given board and it is OFF or blinking for all the others: if this is the case, the problem is with the clock cable between the last ON board and the first OFF board.

![Clock cable](http://www.lnf.infn.it/~leonardi/padme/img/clock_cable.png)

Reconnect the cable as shown in the picture above and verify that now the PLLLCK light of all boards is ON. Repeat the procedure if there are further interruptions along the chain.

When all PLLLCK lights are ON (including that of board 28 in the target area!), you are done: close the experimental area, go back to the control room, execute the [[Clean-up Procedure]] (init failures usually leave the DAQ in an unhealthy status), ask the DAFNE shifters for beam, and restart the DAQ checking that now all boards complete initialization correctly.

### No triggers

It is possible that the trigger log file stops showing incoming triggers:
```
[daq@l0padme1 runs]$ tail -f run_0000000_20181219_153625/log/run_0000000_20181219_153625_trigger.log 
- Trigger 11400 0x24901108df3a820   71101032480 0x1  292 2040.125122ms 2s
- Trigger 11500 0x2ad011097ae1ea5   71264247461 0x1  692 2040.187256ms 3s
- Trigger 11600 0x2110110a16870e5   71427453157 0x1   68 2040.071167ms 2s
- Trigger 11700 0x2750110ab22e449   71590667337 0x1  468 2040.177246ms 2s
[no more triggers appear]
```
The first thing to do is to check with the DAFNE shifter if the beam is ON and the triggers are correctly being sent. If the problem is with the beam, just stop the DAQ, do the [[Clean-up Procedure]], and wait for the beam to be back to normal before restarting the DAQ.

If the beam is in stable conditions and the triggers are being sent, then the problem might be that the Trigger board got stuck. To restart it you must
* stop the DAQ
* reset the NIM crate following the procedure described in the [[Reset NIM crates]] page
* execute the [[Clean up Procedure]]
* restart the DAQ

If this does not work, then you may try to reset the crate manually following this procedure:
* stop the DAQ
* ask DAPHNE operators for access
* go to the experimental area
* locate the NIM crate in the rack on the right (close to the entrance door)
* turn the crate OFF with the switch on the bottom right of the front panel
* wait a few seconds
* turn the crate ON with the same switch
* close the experimental area
* ask DAPHNE operators for beam
* execute the [[Clean up Procedure]]
* restart the DAQ

**PLEASE NOTE** that after resetting the NIM crate, either via network or manually, you MUST re-enable the Veto controller boards following the procedure described in the [[Setup Vetos]] page.

### RunControl crashes during initialization

When using RunControl from a remote location, there is a small possibility that the network link has a glitch while messages are being sent from the server to the client. The effect of this is that the RunControl server crashes without completing the initialization.

If this happens the shifter should:

* verify that the RunControl server is not running on the l0padme1 node
* execute the [[Clean up Procedure]]
* restart the DAQ
* execute the **new_run** procedure again

### Trigger distribution issues

In some occasions one of the two Trigger Distribution Boards (TDB) can have problems and stop sending triggers either to all the connected boards or to a few of them. This mostly happened to the left (wall) side TDB, connected to boards 14 to 28 (controlling left half of ECal, EVeto, SAC, and Target).

This syndrome appears with errors messages on the Merger log file like those shown below, followed by the crash of the DAQ system due to desynchronization.
```
*** Board 28 - Internal time mismatch 0000000000000000000000001b81abae 0000000000000000000000001b81aba9 - Skipping event    16920
*** Board 28 - Board time 1336082315102 greater than Trigger time 1335972668538: setting board as MISSING in this event
ADCBoard::NextEvent - WARNING - Current event was not used by previous trigger: see if it is usable now
*** Board 24 - Internal time mismatch 0000000000000000000000001c91d88e 0000000000000000000000001c91d88c - Skipping event    16922
*** Board 16 - Board time 1336125603917 greater than Trigger time 1336125603900: setting board as MISSING in this event
*** Board 24 - Board time 1336151521118 greater than Trigger time 1336125603900: setting board as MISSING in this event
ADCBoard::NextEvent - WARNING - Current event was not used by previous trigger: see if it is usable now
ADCBoard::NextEvent - WARNING - Current event was not used by previous trigger: see if it is usable now
*** Board 16 - Board time 1336125603917 less than Trigger time 1336151521112: skip event and try to recover
*** Board 14 - Internal time mismatch 0000000000000000000000001d34591c 0000000000000000000000001d34591e - Skipping event    16925
*** Board 14 - Board time 1336295852817 greater than Trigger time 1336215915262: setting board as MISSING in this event
*** Board 22 - Board time 1336215915281 greater than Trigger time 1336215915262: setting board as MISSING in this event
ADCBoard::NextEvent - WARNING - Current event was not used by previous trigger: see if it is usable now
ADCBoard::NextEvent - WARNING - Current event was not used by previous trigger: see if it is usable now
```
To verify the correct functioning of the TDBs, the most expedite solution is to stop the run, execute the clean up procedure and check the Trigger Distribution system in standalone mode, i.e. without a full DAQ run.

**Please ask the Run Coordinator before using this procedure**

Procedure to start trigger generation in standalone mode:

* On one terminal login as daq@l0padme1
* `cd DAQ/trigger`
* `./PadmeTrig.exe -c standalone_dualtimer.cfg`
* Wait for the Trigger Server initialization to complete: `- Trigger board initialized: waiting for start_file 'start_trig'`
* On a second terminal login as daq@l0padme1
* `cd DAQ/trigger`
* `./start_trig.sh`

At this point on the first terminal you should start seeing a steady flow of trigger generation messages:
```
- Start file 'start_trig' found: starting Triggers
- Sending start_run command to trigger board
trig_set_register cmd = 0x010000000001
2020/02/19 07:39:00 - Starting trigger generation
- Enabling requested triggers.
trig_set_register cmd = 0x010201f41401
Current trigger mask: 0x01
- Trigger         0 0x023c011b7da9c5ca  118072395210 0x01   60 0 1
- Trigger        10 0x0246011b7f4d35e9  118099883497 0x01   70 0 1     343.604ms     331.287ms
- Trigger        20 0x0250011b8262bd63  118151626083 0x01   80 0 1     646.782ms     662.571ms
- Trigger        30 0x025a011b84e43d6f  118193667439 0x01   90 0 1     525.517ms     522.986ms
- Trigger        40 0x0264011b874d1619  118234093081 0x01  100 0 1     505.321ms     505.506ms
...
```
The trigger generation can be stopped at any time by issuing the `./stop_trig.sh` command on the second terminal.

While the standalone triggers generation is active, ask for access to BTF and use the oscilloscope there to verify if both TDBs are distributing the triggers. For this you can use a LEMO cable to connect the oscilloscope to any of the 32+32 channels of the two TDBs (2 channels of the left TDB and 4 channels of the right TDB are free) and check that a NIM-level (0V/-0.8V) trigger signal is being generated. If you suspect that only a few channels are not generated, feel free to disconnect any of the connected LEMO cables, check the channel with the oscilloscope, and put the LEMO cable back (make sure that the LEMO connector is well inserted!).

If you see that a TDB has problems, i.e. the board is not sending triggers to one or more channels, you can try the following:
* Switch the NIM crate hosting the board off
* Try and push the TDB back in its slot: sometimes the electric contacts can be a bit shaky, especially in the left crate.
* Switch the NIM crate back on
* Check if the triggers are back

If you are certain that the problem is with the TDB, you can replace it with a spare one:
* Switch the NIM crate off
* Remove all LEMO cables from the faulty board (keep them together in a single bunch)
* Replace the faulty board with the spare
* Reconnect all LEMO cables to the new board. N.B. the order with which the cables are connected to the board is not relevant.
* Switch the NIM crate back on
* Check if the triggers are back

If triggers are still missing, this could be a problem either with the connection cables or with the Trigger Server Board: please wait for an expert to intervene.