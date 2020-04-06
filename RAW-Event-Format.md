The RAW Event format is the standard format used by PadmeLevel1 to write all all events coming from the PADME DAQ system. It is based on ROOT and it is implemented in the [PadmeRoot](https://github.com/PADME-Experiment/padme-fw/tree/develop/PadmeRoot) library using the following classes:

* [[TRawEvent]]
* [[TTriggerInfo]]
* [[TADCBoard]]
* [[TADCChannel]]
* [[TADCTrigger]]

A complete example on how to read and decode an event written in this format can be found in the [ReadTest.cpp](https://github.com/PADME-Experiment/padme-fw/blob/develop/Level1/ReadTest.cpp) code included in the Level1 directory of padme-fw.