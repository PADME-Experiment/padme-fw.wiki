To monitor the **NEW** setup of the Target HV ,LV and currents you can check it at http://l0padme3:9090/dcs the standard General/DCS_summary page (status continuously displayed each 180 secs).

Now ALL the target voltages are managed through the last 2 CAEN crate new boards (board 14:HV , board 15:LV).
There is **NO NEED** to connect directly to the CAEN HV supply !  

To set ON/OFF the target you have to log onto dcs@l0padme1 and type the following (self-explanatory) commands :
 
onvolt_target_hv     -->  sets ON at the standard HV set on the CAEN channel (slot 14/channel 4) for the target
>  The standard Current for 250 V operational voltage should be ~ 2.8/3.2 uA

offvolt_target_hv    -->  sets OFF the target HV

onvolt_target_lv     --> sets ON at the standard LV set on the CAEN channel (slot 15/channel 1) for the target
> The standard Current for 5 V operational voltage should be ~ 0.14/0.15 A

offvolt_target_lv    -->  sets OFF the target LV

You can read the actual target voltage situation in the summary page of the old DCS.
The data for the target voltages and currents are logged and displayed on the Padme DB via the new DCS.