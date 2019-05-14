As explained in [[PADME on the Grid|Padme Grid]], all PADME data are initially stored into the INFN-CNAF tape library where they can be accessed using the GFAL commands at the URI `srm://storm-fe-archive.cr.cnaf.infn.it:8444/srm/managerv2?SFN=/padmeTape`

To, e.g., get a list of all runs acquired in 2019 the command to use is:
```
gfal-ls -l srm://storm-fe-archive.cr.cnaf.infn.it:8444/srm/managerv2?SFN=/padmeTape/daq/2019/rawdata
```

Sizeable portions of the data are also copied to the PADME Tier1 site at INFN-LNF and can be accessed at the URI `srm://atlasse.lnf.infn.it:8446/srm/managerv2?SFN=/dpm/lnf.infn.it/home/vo.padme.org`

The local path to the files is identical at CNAF and at LNF, so to get a list of all runs acquired in 2019 which are currently available at LNF the command to use is:
```
gfal-ls -l srm://atlasse.lnf.infn.it:8446/srm/managerv2?SFN=/dpm/lnf.infn.it/home/vo.padme.org/daq/2019/rawdata
```

