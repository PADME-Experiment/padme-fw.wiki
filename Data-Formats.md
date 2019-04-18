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
Number of 80MHz clock ticks since the first event of the run. Obtained from Trigger board internal clock.

N.B. event 0 has EventRunTime=0 by definition
```
ULong64_t fEventRunTime;
ULong64_t GetEventRunTime() { return fEventRunTime; }
void SetEventRunTime(ULong64_t t) { fEventRunTime = t; }
```

`UInt_t fEventTrigMask;`
`UInt_t fEventStatus;`
`UInt_t fMissingADCBoards;`

`TTriggerInfo* fTriggerInfo;`

`UChar_t fNADCBoards;`
`TClonesArray* fADCBoards;`
