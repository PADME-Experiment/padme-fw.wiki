# PADME CDR Setup
This section explains how to setup the PADME Central Data Recording (CDR) system.

## CDR Central Server
All CDR activities must run on a dedicated server with good connections to both PADME DAQ system and to the GRID. The current CDR central server is **padmeui** (192.84.128.222) and is located at the INFN LNF Tier2. This node has a 10Gbps connection to the central Tier2 switch which is in turn connected to the PADME DAQ system with a 10Gbps link, to the CNAF Tier1 site with a >10Gbps link and to the KLOE library (see below) with a 1Gbps link.

**padmeui** is configured as a GRID User Interface (UI) and is managed as part of the INFN LNF Tier2 service. All request to change the node configuration and/or to add or update the system software must be addressed to the [INFN LNF Tier2 management](mailto:elisabetta.vilucchi@lnf.infn.it).

## CDR Data Servers
PADME data can be stored into 4 different storage systems:

**1. DAQ data servers**

These are two data servers directly connected to the PADME DAQ system, each providing 19TB of RAID6 disk space. From the LNF network they are known as **l1padme3** with ip address 193.206.82.206 and **l1padme4** with ip address 193.206.82.205 (for completeness, when seen from the online network, l1padme3 corresponds to l1padme1 and l1padme4 to l1padme2).

All DAQ data are initially stored on these two nodes. These data are routinely deleted after the data are copied to the other (more permanent) storage systems in order to free space for the DAQ.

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
4. Logon padmeui and create the .globus directory in your home directory. Here you must copy your GRID-enabled certificate. If it is in P12 format, you must extract the certificate and key files with the following commands (here we assume that the P12 certificate file is called myCert.p12):
```
openssl pkcs12 -in myCert.p12 -clcerts -nokeys -out $HOME/.globus/usercert.pem
openssl pkcs12 -in myCert.p12 -nocerts -out $HOME/.globus/userkey.pem
```
5. Install the special ssh public and private keys for CDR in the .ssh directory (ask Emanuele for the files)
```
cp id_rsa_cdr $HOME/.ssh
cp id_rsa_cdr.pub $HOME/.ssh
```
These keys are needed to access the PADME DAQ data servers and the PADME account **pdm** on the KLOE tape library.

6. Get the latest version of the PADME software from the github repository and select the **develop** branch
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
```
8. The system is now ready. All CDR activities will take place from within the **cdr** directory.