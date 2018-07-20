This procedure needs three terminals logged on l0padme1 as daq. After logging on, cd to directory DAQ.

### Terminal 1 (T1): RunControl server
Start RunControl server with command
`./RunControl —server —interactive`
This will start the server leaving it connected to the current terminal

### Terminal 2 (T2): RunControl client
Start RunControl client with command
`./RunControl —no-gui`
This will start the RunControl client in text mode

### Terminal 3 (T3): Trigger controller
Start Trigger controller with command
./PadmeTrig.exe -c btftrig.cfg >> PadmeTrig.Log &

Frist step: initialize new run on T1:
new_run
PRIMA COSA new_run
run number dummy 
Type TEST

SECONDA START prog trigger faccio partire i trigger runnando 
./PadmeTrig.exe -c btftrig.cfg >> PadmeTrig.Log &

TERZA COSA cosa 
start_run                   sono tutti pronti ma non fanno nulla
QUARTA COSA
start_trig.sh

PER CHIUDERE
stop_trig.sh      dentro la directory trigger.
stop_run           da dentro run_control consolle.

PER andare a casa fai dal RC
shutdown questo spegne pure il server

esiste un eseguibile PadmeTrig.exe
per far partire il trigger 
./PadmeTrig.exe -c standalone.cfg >> PadmeTrig.Log &
ora debbo setuppare il trigger board
start_trig.sh