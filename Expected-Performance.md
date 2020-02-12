**Approximate timings:**

Timings are dependent on the following:

* Size and number of files present in a windows profile
* Speed of the target system and its hardware.

Approximations from a system with an i5-7260 2.2GHz processor, 512GB RAM and SSD storage are provided below

:5 start → scanstate (USMT on win10)
:40 start → scanstate (NO USMT on system)

2:40 start → loadstate (USMT installed on win10)

1:00 loadstate → install agent (win10 missing prerequisite c++)

**Total Time Estimate: Between 2:30 → 5:00**

---------------------------
EXE clicked --> GUI 15s depends on installed apps, number of accounts
NO USMT installed GUI--> SCANSTATE 50s
SCANSTATE --> LOADSTATE 55s
load state to end 2:15 -55s 
LOADSTATE--> INSTALL AGENT NO C++  3:20 - 2:15-55s



