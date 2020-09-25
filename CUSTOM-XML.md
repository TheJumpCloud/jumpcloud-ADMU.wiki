The custom XML functionality allows an admin to craft an xml file to target and exclude specific files in the account migration process to improve conversion times and include all required applications including those that install in appdata or other directories. 

GUI Tool:
If the 'Use USMT Custom.XML' check box is selected it will load the 'USMT custom.XML' tab. 
The XML is then used in the USMT conversion

You should see:
image.png
Once the 'Use USMT Custom XML' is checked it will switch to the following tab
image.png
From here you can modify the xml to achieve what you want on the system.

The prepopulated xml will migrate ALL c:\users\brad\Appdata\Local\* and c:\users\brad\Appdata\Roaming\*

an example of and exclude would be something like this:

image.png
If for example i mess up the XML and it is no longer valid the form will not let you use it in the migration and display the error e.g. a missing closing brace.
image.png
Once you click ok you can enter the ADMU required fields and 'migrate profile' button (you can see 'use USMT custom XML' is checked)
image.png
Now when the tool runs it will also use the custom.xml set in the last step,

Running it with no custom.xml / Appdata = 194 files
image.png
Running it with custom.xml to include ALL local and roaming appdata = 9926 files
image.png
Running it with the custom.xml to include ALL local and roaming appdata BUT excluding the slack folder = 9367 files
image.png

Timings for 10k total files 
Scanstate = 3mins
Loadstate = 3mins
+ extra steps 1min
Total = 7mins

This is similar times if you were to manually copy the folder from 1 profile to another after the migration. This of course is a function of the system speed for example a SSD could speed this up.
image.png

image.png
The new local profile now has correct links to slack, teams, chrome. I also tested with git and visual studio and was able to open a project without issue.


adding the custom xml was a first step to allow changes to the migration, we are looking at better ways to allow admins a better way to target common apps. We chose to exclude app data as this can often be filled with unnecessary large file counts that will slow the migration down. 

