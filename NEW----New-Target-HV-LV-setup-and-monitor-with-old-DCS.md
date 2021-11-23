To monitor the **NEW** setup of the Target HV ,LV and currents you can check it at http://l0padme3:9090/dcs the standard General/DCS_summary page (status continuously displayed each 180 secs).

Now ALL the target voltages are managed through the last 2 CAEN crate new boards (board 14:HV , board 15:LV).
There is **NO NEED** to connect directly to the CAEN HV supply !  

To set ON/OFF the target you have to log onto dcs@l0padme1 and type the following (self-explanatory) commands :
 
onvolt_target_hv     -->  sets ON at the standard HV set on the CAEN crate for the target 

offvolt_target_hv    -->  sets OFF the target HV

onvolt_target_lv     --> sets ON at the standard LV set on the CAEN crate for the target

offvolt_target_lv    -->  sets OFF the target LV