**_Trigger counter_**
```
UInt_t GetTriggerCounter()
```
Trigger board internal event counter (8 bit, i.e. 0 to 255).

***

**_Trigger time_**
```
ULong64_t GetTriggerTime()
```
40 bit Trigger board clock counter (80MHz). Reset at start of run.

***

**_Trigger status pattern_**
```
UInt_t GetTriggerPattern()
```
32 bit Trigger board status bit pattern for this event.
* Bit 0-8:	Event Trigger mask (see [[TRawEvent]] for detailed documentation)
* Bit 9-15:	Reserved 
* Bit 16:	Trigger FIFO status (not relevant for DAQ)
* Bit 17:	Trigger AUTO bit (**WARNING** 0: auto-pass **ON**; 1: auto-pass **OFF**)
