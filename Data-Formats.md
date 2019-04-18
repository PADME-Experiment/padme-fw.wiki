All PADME data formats are based on the ROOT framework and need the PadmeRoot library to be accessed.

***

## TRawEvent

### RunNumber
Run number (0 for dummy runs)
```
Int_t fRunNumber;
Int_t GetRunNumber()        { return fRunNumber; }
void  SetRunNumber(Int_t v) { fRunNumber = v;    }
```

### EventNumber
Progressive number of event within run. Assigned by Merger.
```
UInt_t fEventNumber;
UInt_t GetEventNumber()       { return fEventNumber; }
void SetEventNumber(UInt_t v) { fEventNumber = v;    }
```

### EventAbsTime
UTC time when event was merged. Assigned by Merger.
```
TTimeStamp fEventAbsTime;
TTimeStamp GetEventAbsTime()             { return fEventAbsTime; }
void       SetEventAbsTime(TTimeStamp t) { fEventAbsTime = t;    }
```

### EventRunTime
Number of 80MHz clock ticks since the first event of the run. Computed from Trigger board internal clock counter status when trigger signal was produced.

N.B. event 0 has EventRunTime=0 by definition
```
ULong64_t fEventRunTime;
ULong64_t GetEventRunTime()       { return fEventRunTime; }
void SetEventRunTime(ULong64_t t) { fEventRunTime = t;    }
```

### EventTrigMask
Event trigger mask. Only lower 8 bits are currently used. Obtained from Trigger board.
```
bit 0: BTF trigger
bit 1: cosmics trigger
bit 2: unused
bit 3: local trigger (from dual-timer module)
bit 4: unused
bit 5: reserved
bit 6: random trigger
bit 7: delayed trigger

UInt_t fEventTrigMask;
UInt_t GetEventTrigMask()               Return current value of trigger mask
void   SetEventTrigMask(UInt_t t)       Set trigger mask to given value
void   EventTrigMaskSetBit(UChar_t b)   Set bit <b> (b=0-7) of trigger mask to 1
void   EventTrigMaskUnsetBit(UChar_t b) Set bit <b> (b=0-7) of trigger mask to 0
Bool_t EventTrigMaskGetBit(UChar_t b)   Return status (1=true, 0=false) of bit <b> (b=0-7) of trigger mask
```

### EventStatus
```
UInt_t fEventStatus;                Return current value of event status mask
void SetEventStatus(UInt_t s)       Set event status mask to given value
void EventStatusSetBit(UChar_t b)   Set bit <b> (b=0-7) of event status mask to 1
void EventStatusUnsetBit(UChar_t b) Set bit <b> (b=0-7) of event status mask to 0
Bool_t EventStatusGetBit(UChar_t b) Return status (1=true, 0=false) of bit <b> (b=0-7) of event status mask
```

`UInt_t fMissingADCBoards;`

`TTriggerInfo* fTriggerInfo;`

`UChar_t fNADCBoards;`
`TClonesArray* fADCBoards;`
