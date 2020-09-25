The custom XML functionality allows an admin to craft an xml file to target and exclude specific files in the account migration process to improve conversion times and include all required applications including those that install in appdata or other directories. 

**BY DEFAULT: The JumpCloud ADMU will exclude the users appdata folder**

**BY DEFAULT: If the default custom.xml is used the JumpCloud ADMU will migrate the users entire appdata folder**

It is advised to scope the custom.xml to target and include or exclude what is required to balance speed and completeness of the users profile.

**GUI Tool Example:**

If the 'Use USMT Custom.XML' check box is selected it will load the 'USMT custom.XML' tab. 
The XML is then used in the USMT conversion

You should see:
![admu_custom1](images/admu_custom1.png)
Once the 'Use USMT Custom XML' is checked it will switch to the following tab
![admu_custom2](images/admu_custom2.png)
From here you can modify the xml to achieve what you want on the system.

**The prepopulated xml will migrate ALL c:\users\brad\Appdata\Local\* and c:\users\brad\Appdata\Roaming\***

an example of an added exclude for c:\users\brad\Appdata\slack\* would be something like this:

![admu_custom3](images/admu_custom3.png)
If for example I mess up the XML and it is no longer valid the form will not let you use it in the migration and display the error e.g. a missing closing brace.
![admu_custom4](images/admu_custom4.png)
Once you click ok you can enter the ADMU required fields and 'migrate profile' button (you can see 'use USMT custom XML' is checked)
![admu_custom5](images/admu_custom5.png)
Now when the tool runs it will also use the custom.xml set in the last step,

Running it with no custom.xml / Appdata = 194 files
![admu_custom6](images/admu_custom6.png)
Running it with custom.xml to include ALL local and roaming appdata = 9926 files
![admu_custom7](images/admu_custom7.png)
Running it with the custom.xml to include ALL local and roaming appdata BUT excluding the slack folder = 9367 files
![admu_custom8](images/admu_custom8.png)

Timings for 10k total files 
Scanstate = 3mins
Loadstate = 3mins
+ extra steps 1min
Total = 7mins

This is similar times if you were to manually copy the folder from 1 profile to another after the migration. This of course is a function of the system speed for example a SSD could speed this up.
![admu_custom9](images/admu_custom9.png)

![admu_custom10](images/admu_custom10.png)
The new local profile now has correct links to slack, teams, chrome. I also tested with git and visual studio and was able to open a project without issue.


adding the custom xml was a first step to allow changes to the migration, we are looking at better ways to allow admins a better way to target common apps. We chose to exclude app data as this can often be filled with unnecessary large file counts that will slow the migration down. 

