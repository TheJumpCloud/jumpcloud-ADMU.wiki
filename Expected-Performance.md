Timings are dependent on the following:

* Size and number of files present in a windows profile
* Speed of the target system and its hardware.

Approximations from a system with an i5-7260 2.2GHz processor, 512GB RAM and SSD storage are provided below

---------------------------
- ADMU EXE clicked --> Launching GUI 15s 
(depends on installed apps, number of accounts)

- NO USMT installed --> SCANSTATE Step 10s-1:00

- SCANSTATE Step --> LOADSTATE Step 1:00 
(depends on size of profile and number of files)

- LOADSTATE Step to INSTALL AGENT Step 1:00 
(depends on size of profile and number of files)

- LOADSTATE--> INSTALL AGENT NO C++  2:00

<<<<<<< HEAD
---------------------------
EXE clicked --> GUI 15s depends on installed apps, number of accounts
NO USMT installed GUI--> SCANSTATE 50s
SCANSTATE --> LOADSTATE 55s
load state to end 2:15 -55s 
LOADSTATE--> INSTALL AGENT NO C++  3:20 - 2:15-55s
=======
- Install agent --> Reboot 30s
-------------------------------

**Total Time Estimate: 5:00+**

-------------------------------

>>>>>>> e051642ea164edebec53b743326055df18e388f3
