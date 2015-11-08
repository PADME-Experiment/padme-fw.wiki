PadmeDAQ is the program in charge of:
- reading data from a single CAEN V1742 ADC board
- applying the CAEN corrections (if required)
- applying the zero-suppression algorithm (if required)
- writing the data to an output file in DAQ Event Format

It is usually started by the Run Control but can be run in standalone mode with the command

    PadmeDAQ.exe -c <config file>

where \<config file\> contains a list of configuration parameters in the form "**parameter value**" or "**parameter channel value**".

The available parameters are:

Parameter | Default value | Description
--------- | ------------- | ------------
quit_file | run/quit | "Quit" tag file: when found PadmeDAQ will stop DAQ and exit
start_file | run/start | "Start" tag file: when found PadmeDAQ will start DAQ (SW controlled DAQ only)
initok_file | run/initok.b00 | "Init OK" tag file, created by PadmeDAQ when initialization is succesfully completed (used by RunControl)
initfail_file | run/initfail.b00 | "Init Fail" tag file, created by PadmeDAQ when initialization fails (used by RunControl)
lock_file | run/lock.b00 | Lock file created when PadmeDAQ starts. Used to avoid multiple copies of PadmeDAQ reading the same board
db_file | db/PadmeDAQ.db | SQLite3 database file (will be replaced by MySQL access info)
data_file | data/daq_b00 | Template used to create the DAQ Event format filenames with path (absolute or relative to current dir)). The actual filename will include the file opening time, e.g. data/daq_b00_2015_11_06_18_12_32
run_number | 0 | Run number. If =0 the run is considered dummy and will not be logged in the DB
run_type | TEST | Run type. Can be TEST, DAQ, or COSMIC
total_daq_time | 0 | Time to run the DAQ in seconds. If 0 the DAQ will run forever (use quit_file or CTRL-C to stop it)
board_id | 0 | Id of board to read. Used to select the correct CONET2 channel
startdaq_mode | 0 | Method used to start/stop the run. 0: SW controlled (use start_file/quit_file) - 1: S_IN controlled - 2: first trigger controlled (not implemented yet)
trigger_mode | 1 | Trigger mode. 0: external trigger (not precise) - 1: fast trigger (preferred) - 2: SW trigger (not implemented yet)
trigger_iolevel | NIM | Trigger IO level used. Can be NIM or TTL
group_enable_mask | 0xf | 4 bits mask to choose which channel groups will be read
