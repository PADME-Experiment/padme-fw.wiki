PadmeTrig is the program in charge of:
1. configuring the Roma3 Trigger Board
2. collecting data from the Roma3 Trigger Board
3. sending trigger data to the Merger process
4. (optional) writing trigger data to an output file

It is usually started by the Run Control but can be run in standalone mode with the command
```
PadmeTrig -c <config file>
```
where \<config file\> contains a list of configuration parameters in the form "parameter value".

Available parameters are:

 Parameter | Default value | Description
:---------:|:-------------:| ------------
start_file | run/start | "Start" tag file: when found, PadmeTrig will tell the Trigger board to start sending triggers
quit_file | run/quit | "Quit" tag file: when found PadmeTrig will tell the Trigger board to stop sending triggers and exit
initok_file | run/initok_trigger | "Init OK" tag file: PadmeTrig will create this file when the initializtion phase is successfully completed
initfail_file | run/initfail_trigger | "Init Fail" tag file: PadmeTrig will cretae this file if there are problems in the initialization phase
lock_file | run/lock_trigger | Lock file: PadmeTrig will create this file when it starts and write to it its process id
trigger_mask | 0x01  | 8bit pattern to enable(1)/disable(0) individual triggers. Bits 0-5 are assigned to external signals 1 to 6 (Lemo connectors on the board front panel), bit 6 pilots the uncorrelated (random) trigger, bit 7 pilots the correlated trigger which is sent at a fixed delay after BTF trigger. Current assignments are: t1=BTF, t2=Cosmics, t3=ECAL Calibration, t4=Dual-timer, t5,t6=Unassigned
busy_mask | 0x10 | 5bit pattern to enable/disable busy signals handling. Assignments are: b4=CPU busy, b2=TimePix busy
timepix_shutter_delay | 0x02 | Delay (in units of 12.5ns) between the arrival of the BTF trigger and the generation of the TimePix shutter signal. Do not set this parameter to 0 as it will set the delay to 25us!
timepix_shutter_width | 0x64 | Width (in units of 100ns) of the shutter signal. Default value corresponds to 10us.
trigger0_delay | 0x7E | Delay (in units of 12.5ns) between the arrival of the BTF trigger and the generation of the trigger signal sent to the ADC boards. Default value corresponds to 1.575us.
correlated_trigger_delay | 0x01F4 | Delay (in units of 1us) between the arrival of the BTF trigger and the generation of the correlated trigger sent to the ADC boards. Default value corresponds to 500us.
trig1_scale_global | 1 | 
trig2_scale_global | 1 | 
trig3_scale_global | 1 | 
trig4_scale_global | 1 | 
trig5_scale_global | 1 | 
trig6_scale_global | 1 | 
trig7_scale_global | 1 | 
trig0_scale_autopass | 0 | 
trig1_scale_autopass | 0 | 
trig2_scale_autopass | 0 | 
trig3_scale_autopass | 0 | 
trig4_scale_autopass | 0 | 
trig5_scale_autopass | 0 | 
trig6_scale_autopass | 1 | 
trig7_scale_autopass | 1 | 
output_mode | STREAM | 
output_stream | no default | 
data_dir | data/ | 
data_file | trig | 
total_daq_time | 0 | 
daq_loop_delay | 10000 | 
file_max_duration | 3600 | 
file_max_size | 1073741824 | 
file_max_events | 1000000 | 
debug_scale | 10 | 
