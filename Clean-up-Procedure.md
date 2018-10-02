This clean-up procedure should be used when a run terminates with problems. In this case several processes must be stopped manually and a few control directories must be cleaned up.

## Level1/Merger node clean-up

Logon **l1padme3** as **daq**
```
[daq@l1padme1 ~]$ cd DAQ
[daq@l1padme1 DAQ]$ tools/kill_lvl1.sh
kill 112873 112958 113045 113132 113217 113304 113389 113476 113563 113650 116332
[daq@l1padme1 DAQ]$ kill 112873 112958 113045 113132 113217 113304 113389 113476 113563 113650 116332
[daq@l1padme1 DAQ]$ tools/kill_nc.sh 
kill 120215 120300 120387 120472 120558 120645 120732 120819 120906 120993 121078 121163 121248 121333 121418 121503 121588 121675 121762 121849 121936 122023 122108 122193 122278 122365 122449 122537 122624 122711
[daq@l1padme1 DAQ]$ kill 120215 120300 120387 120472 120558 120645 120732 120819 120906 120993 121078 121163 121248 121333 121418 121503 121588 121675 121762 121849 121936 122023 122108 122193 122278 122365 122449 122537 122624 122711
```
Please note that, as a safety measure, the kill_lvl1 and kill_nc scripts only shows the command needed to kill all Level1 and network processes. It is up to the user to copy these commands and execute them, as shown in the example.

At this point issuing the `ps -fu daq` command should not show any PadmeLevel1, PadmeMerger or nc processes. If this is not the case, repeat the procedure and, if this fails, contact an expert.

## DAQ nodes clean-up

This procedure must be executed on nodes **l0padme4** and **l0padme5**. Here we show the example for **l0padme4**.

Logon **l0padme4** as **daq**
```
[daq@l0padme4 ~]$ cd DAQ
[daq@l0padme4 DAQ]$ tools/kill_daq.sh 
kill -9 24723 24812 24900 24989 25076 25162 25249 25342 25428 25516 25603 25689 25778 25864 25951 26038 26125 26212 26299 26386 26472 26560 26647 26735 26829 26917 27002 27091
[daq@l0padme4 DAQ]$ kill -9 24723 24812 24900 24989 25076 25162 25249 25342 25428 25516 25603 25689 25778 25864 25951 26038 26125 26212 26299 26386 26472 26560 26647 26735 26829 26917 27002 27091
[daq@l0padme4 DAQ]$ tools/kill_nc.sh 
kill 23567 23656 23658 23747 23833 23922 24011 24102 24192 24281 24370 24457 24548 24635
[daq@l0padme4 DAQ]$ kill 23567 23656 23658 23747 23833 23922 24011 24102 24192 24281 24370 24457 24548 24635
[daq@l0padme4 DAQ]$ cd local/run
[daq@l0padme4 run]$ rm *
```
=== Logon l0padme1 as test.

> cd DAQ
> ps -fu test
Find PadmeTrig.exe process (if any) and kill it.

> cd local/run
Remove all files in this directory.

After this you can issue the "new_run" command on RunControl client window to start a new run.