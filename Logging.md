## Local Logging

ADMU will output local logs to the C:\windows\temp\JCADMU.log file. In this log you can see more details on actions, errors and information.

For in depth logging on the USMT tool utilized by the ADMU, you can view the related logs in the C:\windows\temp\JCADMU\store\ directory. If USMT succeeds and ADMU is not interrupted these logs will automatically be 
deleted on success.

- scan.log
- scan_progress.log
- load.log
- load_progress.log


## Log Levels
* Information - Tells what is going on
```
2019-07-23 09:01:38 INFO: Download of Windows ADK Setup file completed successfully
```
 * Warning - A non script terminating error
```
2019-07-23 09:03:52 WARNING: Removal Of Temp Files & Folders Failed
```

 * Error - A script terminating error
```
2019-07-23 08:56:38 ERROR: System is NOT joined to a domain.
```