# The PADME CDR System
This section explains how the PADME Central Data Recording (CDR) system works and how to set it up on a new account.
- [[The CDR Central Server]]
- [[The CDR Data Servers]]
- [[CDR Setup]]
- [[Starting the CDR service]]
- [[Stopping the CDR service]]
- [[GRID Proxies]]
- [[CDR Tools]]
## CDR Central Server
All CDR activities must run on a dedicated server with good connections to both PADME DAQ system and to the GRID. The current CDR central server is **padmeui** (192.84.128.222) and is located at the INFN LNF Tier2. This node has a 10Gbps connection to the central Tier2 switch which is in turn connected to the PADME DAQ system with a 10Gbps link, to the CNAF Tier1 site with a >10Gbps link and to the KLOE library (see below) with a 1Gbps link.

**padmeui** is configured as a GRID User Interface (UI) and is managed as part of the INFN LNF Tier2 service. All request to change the node configuration and/or to add or update the system software must be addressed to the [INFN LNF Tier2 management](mailto:elisabetta.vilucchi@lnf.infn.it).

## CDR Data Servers
PADME data can be stored into 4 different storage systems:

**1. DAQ data servers**

These are two data servers directly connected to the PADME DAQ system, each providing 19TB of RAID6 disk space. From the LNF network they are known as **l1padme3** with ip address 193.206.82.206 and **l1padme4** with ip address 193.206.82.205 (for completeness, when seen from the online network, l1padme3 corresponds to l1padme1 and l1padme4 to l1padme2).

All DAQ data are initially stored on these two nodes in rawdata format. These data are routinely deleted after the data are copied to the other (more permanent) storage systems in order to free space for the DAQ.

**2. LNF Tier2 storage system**

This is a GRID-enabled disk-based storage system connected to the Tier2 at the INFN LNF. Here PADME has a dedicated 80TB disk area which can be used as a temporary buffer for event reconstruction, Monte Carlo production, and data transfer.

**3. CNAF tape library**

This is the primary GRID-enabled tape-based storage system for the PADME experiment. It is located at the INFN CNAF Tier1 system in Bologna. Here PADME has a dedicated 500TB tape volume where all data (rawdata, recodata, mcdata, ...) produced by the collaboration are copied for permanent storage.

**4. KLOE tape library**

This is the secondary **non-GRID-enabled** tape-based storage system for the PADME experiment. It is located at the KLOE experiment at the INFN LNF. Here PADME has a dedicated 350TB tape volume where all rawdata produced by the collaboration are copied as an emergency backup in case of faults at the CNAF tape library.

## CDR Setup
These are the steps required for a user to run the PADME CDR on **padmeui**:
1. Obtain a personal account from the [INFN LNF computing services](http://www.lnf.infn.it/computing/): this is needed for any computing-related activities at LNF and is mandatory to take shifts and access the PADME DAQ system.
2. Apply for a personal account on **padmeui** by sending an e-mail to the Tier2 manager [Elisabetta Vilucchi](mailto:elisabetta.vilucchi@lnf.infn.it). In your e-mail you must specify who you are and why you need the account on the node.
3. Make sure you have a GRID-enabled personal certificate and that this certificate is registered to the PADME VO, as described in [[The PADME VO|Padme VO]].
4. Logon padmeui, create the `.globus` directory in your home directory, and copy there your GRID-enabled certificate. If it is in P12 format, you must extract the certificate and key files with the following commands (assuming that the P12 certificate file is called `myCert.p12`):
```
openssl pkcs12 -in myCert.p12 -clcerts -nokeys -out $HOME/.globus/usercert.pem
openssl pkcs12 -in myCert.p12 -nocerts -out $HOME/.globus/userkey.pem
```
5. Install the special ssh public and private keys for CDR in the .ssh directory (ask Emanuele for the files)
```
cp id_rsa_cdr $HOME/.ssh
cp id_rsa_cdr.pub $HOME/.ssh
```
These keys are needed to access the **daq** account on the PADME DAQ data servers and the PADME account **pdm** on the KLOE tape library.

6. Get the latest version of the PADME software framework from the github repository and select the **develop** branch
```
git clone https://github.com/PADME-Experiment/padme-fw $HOME/padme-fw
cd $HOME/padme-fw
git checkout develop
```
7. Create a **cdr** directory where all CDR-related activities will take place and add a few needed subdirs and links:
```
mkdir $HOME/cdr
cd $HOME/cdr
mkdir run log
ln -s $HOME/padme-fw/PadmeCDR/code/PadmeCDR.py PadmeCDR
ln -s $HOME/padme-fw/PadmeCDR/tools/VerifyRunsToRemove.py VerifyRunsToRemove
```
8. The system is now ready. All CDR activities will take place from within the **cdr** directory.

## Starting the CDR service
The current data distribution schema requires 4 instances of PadmeCDR to run simultaneously:

1. Copy of new files from the l1padme3 DAQ data server to the LNF Tier2 disk system

2. Copy of new files from the l1padme4 DAQ data server to the LNF Tier2 disk system

3. Copy of new files from the LNF Tier2 disk system to the CNAF tape library

4. Copy of new files from the LNF Tier2 disk system to the KLOE tape library

To start the four instances you must run the following commands:
```
cd $HOME/cdr
./PadmeCDR -S DAQ -D LNF -s l1padme3
./PadmeCDR -S DAQ -D LNF -s l1padme4
./PadmeCDR -S LNF -D CNAF
./PadmeCDR -S LNF -D KLOE
```
The complete syntax of PadmeCDR is
```
PadmeCDR [-S src_site -D dst_site] [-L site] [-s data_srv] [-i] [-h]
  -S src_site     Source site ['DAQ', 'LNF', 'CNAF']
  -D dst_site     Destination site ['LNF', 'CNAF', 'KLOE']
  -L site         Get list of files at given site ['ALL', 'DAQ', 'LNF', 'CNAF', 'KLOE']
                  ALL will compare content of all sites (SLOW!)
  -s data_srv     Data server from which data are copied ['l1padme3', 'l1padme4']
                  N.B. -s is only used when -S/-L is DAQ
  -i              Run the PadmeCDR server in interactive mode
  -h              Show this help message and exit
```
Each instance of PadmeCDR will append a full log of its activities to the `log/PadmeCDRServer_<SRC>_<DST>.log` file. The log files of the four instances are therefore:
```
log/PadmeCDRServer_DAQ_l1padme3_LNF.log
log/PadmeCDRServer_DAQ_l1padme4_LNF.log
log/PadmeCDRServer_LNF_CNAF.log
log/PadmeCDRServer_LNF_KLOE.log
```
Note that these log files are updated even when the `-i` option is selected.

## GRID Proxies
When each of the four instances is started, it will ask for the password of the GRID-enabled certificate stored in `$HOME/.globus` (see above). This is needed to create a long term local proxy which is then stored in `run/long_proxy` and is used by PadmeCDR to renew the short term grid-enabled proxies needed to access the LNF storage system and the CNAF tape library. This long term proxy lasts 20 days and must be explicitly renewed before it expires.

The command `voms-proxy-info --file run/long_proxy --timeleft` returns the number of seconds before the long term proxy expires, while the full information about the long term proxy can be obtained with:
```
[leonardi@padmeui cdr]$ voms-proxy-info --file run/long_proxy
subject   : /DC=org/DC=terena/DC=tcs/C=IT/O=Istituto Nazionale di Fisica Nucleare/CN=Emanuele Leonardi leonardi@infn.it/CN=1182573855
issuer    : /DC=org/DC=terena/DC=tcs/C=IT/O=Istituto Nazionale di Fisica Nucleare/CN=Emanuele Leonardi leonardi@infn.it
identity  : /DC=org/DC=terena/DC=tcs/C=IT/O=Istituto Nazionale di Fisica Nucleare/CN=Emanuele Leonardi leonardi@infn.it
type      : RFC3820 compliant impersonation proxy
strength  : 1024
path      : /home/leonardi/cdr/run/long_proxy
timeleft  : 406:44:55
key usage : Digital Signature, Key Encipherment, Data Encipherment
```
The command to renew the long term proxy for an additional 20 days is
```
[leonardi@padmeui cdr]$ voms-proxy-init --valid 480:00 --out run/long_proxy 
Enter GRID pass phrase for this identity:
Created proxy in run/long_proxy.
Your proxy is valid until Sun Dec 16 17:36:19 CET 2018
```
Note that the long term proxy can be renewed without restarting the PadmeCDR instances: the new proxy will be automatically used when needed.

## Stopping the CDR
To ensure that the file copy processes are handled as "atomic" activities, thus minimizing the probability of getting only part of a file copied to its destination, a "soft stop" mechanism is in place. To ask each instance of PadmeCDR to stop as soon as it is in a safe condition, the user can create (touch) the `run/stop_cdr_<SRC>_<DST>` files. E.g. `touch run/stop_cdr_LNF_CNAF` will tell the instance which copies file from LNF to CNAF to stop. Each PadmeCDR instance checks for the existence of its corresponding stop_cdr file every time it is in a "safe" state: if the file is found, PadmeCDR will delete it and gracefully exit. Note that, depending on the current copy state and on the bandwidth of the network connections, several seconds or even minutes can pass before PadmeCDR reacts to the stop_cdr file.

Of course the good old `kill` of the PadmeCDR instances still works, but this should only be used as the last resort when the "soft stop" mechanism is not working or a gfal command gets stuck. If a PadmeCDR process is `kill`ed, the CDR manager should verify from the log file if the last file was completely copied and remove any partially copied file from the destination system.

## CDR Tools
### VerifyRunsToRemove
VerifyRunsToRemove compares the current content of the DAQ data servers (l1padme3 and l1padme4) with the files already stored on the CNAF Tape Library and reports a list of run directories which can be safely removed from the data servers.

The tool syntax is:
```
[leonardi@padmeui cdr]$ ./VerifyRunsToRemove -h
VerifyRunsToRemove [-s server] [-c] [-Y year] [-h]
  -s server  Select a single DAQ data server to check. Defalut: check both servers
  -c         Enable checksum verification of files (safer but VERY SLOW)
  -Y year    Look for data from given year (default: current year)
  -v         Run in verbose mode (repeat to increase verbose output)
  -h         Show this help message and exit
```
If no arguments are given, the script will get a full list of the rawdata files on the data servers and print a line for each run directory specifying if that directory can be deleted. E.g.
```
[leonardi@padmeui cdr]$ ./VerifyRunsToRemove
l1padme3 - run_0000000_20181126_133741 - can be removed
l1padme3 - run_0000000_20181126_161842 - can be removed
l1padme3 - run_0000000_20181127_060739 - can be removed
l1padme3 - run_0000000_20181127_112351 - can be removed
l1padme3 - run_0000000_20181128_002515 - can be removed
l1padme3 - run_0000000_20181128_010424 - can be removed
l1padme3 - run_0000000_20181128_020950 - *** DO NOT REMOVE ***
l1padme3 - run_0000000_20181128_095733 - *** DO NOT REMOVE ***
l1padme4 - run_0000000_20181120_024022 - can be removed
l1padme4 - run_0000000_20181120_145341 - can be removed
l1padme4 - run_0000000_20181121_030917 - can be removed
l1padme4 - run_0000000_20181121_101253 - can be removed
l1padme4 - run_0000000_20181121_112534 - can be removed
...etc...etc...
```
Please note that, to improve performance, files are just checked for existance in the CNAF Tape Library. The `-c` option enables the much safer but much much slower adler32 checksum verification of the compared files. If you feel paranoid and there is plenty of time before the data servers fill up, you can enable this feature. However note that an adler32 checksum verification is active during each step of the PadmeCDR file copying process, so in principle this check is redundant.