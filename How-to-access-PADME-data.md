As explained in [[PADME on the Grid|Padme Grid]], all PADME data are initially stored into the INFN-CNAF tape library where they can be accessed using the GFAL commands at the URI `srm://storm-fe-archive.cr.cnaf.infn.it:8444/srm/managerv2?SFN=/padmeTape`

To, e.g., get a list of all runs acquired in 2019 the command to use is:
```
gfal-ls -l srm://storm-fe-archive.cr.cnaf.infn.it:8444/srm/managerv2?SFN=/padmeTape/daq/2019/rawdata
```

Sizeable portions of the data are also replicated to the PADME Tier1 site at INFN-LNF and can be accessed at the URI `srm://atlasse.lnf.infn.it:8446/srm/managerv2?SFN=/dpm/lnf.infn.it/home/vo.padme.org`

The local path to the files is identical at CNAF and at LNF, so to get a list of all runs acquired in 2019 which are currently available at LNF the command to use is:
```
gfal-ls -l srm://atlasse.lnf.infn.it:8446/srm/managerv2?SFN=/dpm/lnf.infn.it/home/vo.padme.org/daq/2019/rawdata
```

Files can also be copied to a local disk area using the ggfal-copy command. The copy can start either from the central repository at CNAF or, if available, from the LNF Tier1. Note that at CNAF files are usually stored on tape and require some time to be replicated to a local disk area before the actual copy of the file can start.

The command to copy a single file to a local disk area (/tmp in the example) is:
```
gfal-copy srm://storm-fe-archive.cr.cnaf.infn.it:8444/srm/managerv2?SFN=/padmeTape/daq/2019/rawdata/run_0000000_20190201_161616/run_0000000_20190201_161616_lvl1_00_178.root file:///tmp/run_0000000_20190201_161616_lvl1_00_178.root
```

To transfer a full run, one can use the [`TransferRun.sh`](https://github.com/PADME-Experiment/padme-cdr/wiki/CDR-Tools#transferrun) script available from the [padme-cdr package](https://github.com/PADME-Experiment/padme-cdr).

If files are available at the LNF Tier1 site, they can also be directly accessed from PadmeReco and PadmeAnalysis using the xrootd protocol with URI `root://atlasse.lnf.infn.it:1094//vo.padme.org` and the usual local path.

As an example, the syntax to run PadmeReco on a single rawdata file is
```
./PadmeReco -i root://atlasse.lnf.infn.it:1094//vo.padme.org/daq/2018/rawdata/run_0000000_20181219_194140/run_0000000_20181219_194140_lvl1_00_000.root
```
