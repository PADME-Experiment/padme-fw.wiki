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

### Board initialization problem
If several boards fail at the initialization stage (message `adc <n> fail` on the RunControl client) this could be a problem with the clock signal propagation. A clear indication for this is that all boards up to a given one succeed and all (most) the others fail, e.g. 0->4 ok and 5->28 fail.

To verify if this is the problem (and to fix it), first ask for access to the experimental area, then go to the VME crates and look at the PLLLCK light of each ADC board: if this light is ON, clock signal is correctly synchronized, if it is OFF or blinking then there is a problem with the clock signal.

![PLLLCK light](http://www.lnf.infn.it/~leonardi/padme/img/plllck_light.png)

You should start this check from the VME crate on the right (close to the entrance door) looking at the left-most board (this is board 0) and then proceeding to the right. Then move to the VME crate to the left (close to the wall) and start again from the left-most board. Finally go the the target area and check the ADC board in the small red crate (board 28). You should find that the PLLLCK light is ON up to a given board and it is OFF or blinking for all the others: if this is the case, the problem is with the clock cable between the last ON board and the first OFF board.

![Clock cable](http://www.lnf.infn.it/~leonardi/padme/img/clock_cable.png)

Reconnect the cable as shown in the picture above and verify that now the PLLLCK light of all boards is ON. Repeat the procedure if there are further interruptions along the chain.

When all PLLLCK lights are ON (including that of board 28 in the target area!), you are done: close the experimental area, go back to the control room, execute the [[Clean-up Procedure]] (init failures usually leave the DAQ in an unhealthy status), ask the DAFNE shifters for beam, and restart the DAQ checking that now all boards complete initialization correctly.