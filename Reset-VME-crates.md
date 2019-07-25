This procedure must be followed if one or more of the ADC boards are not initialized during the `new_run` procedure or if the `end_run` procedure fails with problems with the ADC boards.

Please note that board **28** must be restarted with the procedure described in **Restarting board 28** below.

## Restarting boards 0 to 27

**********************
**Warning!** 

Right now the script in daq@l0padme1 doesn't work. 

Please, log into dcs to make the operation.

**********************

The following instructions must be executed  while being logged on **l0padme1** as **dcs** (usual password).

1. **cd bin**
2. **./off_vme_right**  to switch OFF the VME crate on the right in BTF1 (seen from the back)  [trigger+pveto+hepveto]
3. **./off_vme_left**   to switch OFF the VME crate on the left in BTF1 (seen from the back) [eveto]
4. **./on_vme_right**   to switch ON  the VME crate on the right in BTF1 (seen from the back)  [trigger+pveto+hepveto]
5. **./on_vme_left**    to switch ON  the VME crate on the left in BTF1 (seen from the back) [eveto]

**********************
TO BETTER CONFIGURE 
**********************

The following instructions must be executed  while being logged on **l0padme1** as **daq** (usual password).

1. **cd DAQ/tools**
2. **./off_vme_right**  to switch OFF the VME crate on the right in BTF1 (seen from the back)  [trigger+pveto+hepveto]
3. **./off_vme_left**   to switch OFF the VME crate on the left in BTF1 (seen from the back) [eveto]
4. **./on_vme_right**   to switch ON  the VME crate on the right in BTF1 (seen from the back)  [trigger+pveto+hepveto]
5. **./on_vme_left**    to switch ON  the VME crate on the left in BTF1 (seen from the back) [eveto]

All boards from 0 to 27 should have now been restarted.

--> Please note that, if the vetos are running you have to set them up again 

## Restarting board 28

Board 28 is the ADC board collecting data from the diamond target. It is located in a small red VME crate vertically positioned beside the target/mimosa cross. Since July 2019 this crate is connected to a remotely controlled power supply so that it can be reset without accessing the experimental area.

To reset the board the shifter must be logged on **l0padme1** as **daq** (usual password). From the **DAQ** directory the procedure to reset the VME crate is:
```
[daq@l0padme1 DAQ]$ tools/board28 reset
Resetting Board 28 - Please wait...
Board 28 is now OFF
.........
Board 28 is back ON
```