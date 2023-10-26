## Using PADME Software on the Grid

All data collected by the PADME eperiment are available from the INFN-CNAF tape library in Bologna (Italy). These data are freely available to all members of the PADME collaboration. In order to access them you need to have a Grid-enabled certificate and be registered on the PADME VO. The procedure for this is described in the [[PADME VO|Padme VO]] page.

To access the data you must be logged on any Grid-interfaced node (Grid UI nodes in at the INFN-LNF Tier2 are **atlasui, atlaswn170, atlaswn171, atlaswn180**, but any other Grid UI node will do, e.g. the lxplus nodes at CERN). If this is the first time you use the node for Grid access, you must install your certificate in the .globus directory, as described in the [[Certificate installation|Certificate installation]] page.

Once the certificate is in place, you can create a PADME-enabled proxy by issuing the command `voms-proxy-init --voms vo.padme.org` and giving the pass phrase you used when installing the certificate:

    [leonardi@atlasui grid-test]$ voms-proxy-init --voms vo.padme.org
    Enter GRID pass phrase for this identity:
    Contacting voms2.cnaf.infn.it:15020 [/C=IT/O=INFN/OU=Host/L=CNAF/CN=voms2.cnaf.infn.it] "vo.padme.org"...
    Remote VOMS server contacted succesfully.
    Created proxy in /tmp/x509up_u38116.
    Your proxy is valid until Thu Oct 26 03:02:10 CEST 2017

To access the PADME data on the INFN-CNAF tape library you can use the GFAL commands. Some examples are shown below:

    gfal-ls -l srm://storm-fe-archive.cr.cnaf.infn.it:8444/srm/managerv2?SFN=/padmeTape/testbeam/rawdata
    gfal-copy srm://storm-fe-archive.cr.cnaf.infn.it:8444/srm/managerv2?SFN=/padmeTape/testbeam/rawdata/2017/run_899.root file:///home/leonardi/grid-test/

A more detailed guide to PADME data access can be found at the [[How to access PADME data]] page.

Computing resources on the Grid will also be available to the PADME Collaboration. Initially their use will be limited to a centralized production of simulation events with PadmeMC.

A cvmfs area /cvmfs/padme.infn.it containing all the relevant software was created at INFN CNAF in Bologna and is distributed to all sites supporting the [[PADME VO|Padme VO]], vo.padme.org. Instructions on how to configure a site to use this area will be published here.

Currently the system is in the set-up phase. Initial tests are being done at the PADME Tier1 site hosted by INFN National Laboratories in Frascati. Detailed instructions on how to submit jobs on the Grid will be published here when the system is ready.

For any information or if you want to participate to the set-up effort, please contact Emanuele Leonardi at <emanuele.leonardi@roma1.infn.it>.