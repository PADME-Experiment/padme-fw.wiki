##DAQ Event Format##
The DAQ Event format is used by the PadmeDAQ program to write the events read from the V1742 ADC boards .

###Version 0###
Version 0 is the native uncorrected format with which data are read from the V1742 ADC board. It is fully documented in the board manual available from the [CAEN site](http://www.caen.it/csite/CaenProd.jsp?parent=11&idmod=661).

###Version 1###
Version 1 is the first version used to write data after the CAEN corrections. This version also support the application of the zero-suppression algorithm. Version 1 was used for a short period between the end of June 2015 and November 6, 2015, for testing purposes. No test-beam data was written with this format.

![DAQ Event Format v1](http://www.lnf.infn.it/~leonardi/padme/img/DAQEventStructureV1.png)

###Version 2###
Version 2 is a simple modification of Version 1 where the "Board Id" event field was expanded from the CAEN native 5 bits to 8 bits to allow the use of up to 256 DAQ boards.

![DAQ Event Format v2](http://www.lnf.infn.it/~leonardi/padme/img/DAQEventStructureV2.png)

###Format Legenda###
