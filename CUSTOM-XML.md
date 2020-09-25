The custom XML functionality allows an admin to craft an XML file to include or exclude specific files in the account migration process. To enable the custom XML functionality, check the "Use USMT Custom XML" checkbox when running the ADMU.

**BY DEFAULT: The JumpCloud ADMU will exclude the users appdata folder**

**BY DEFAULT: If the default custom.xml is used, the JumpCloud ADMU will migrate the users entire appdata folder**

To improve conversion times, it is advised to scope the custom.xml to target just the required applications data from a users profile. Application data in appdata or other directories can be scoped using the custom.xml at the time of an account migration.

**GUI Tool Example:**

If the 'Use USMT Custom.XML' check box is selected the ADMU will load the 'USMT custom.XML' tab.
The XML is then used in the USMT conversion

![admu_custom1](images/admu_custom1.png)
Once the 'Use USMT Custom XML' is checked it will switch to the following tab
![admu_custom2](images/admu_custom2.png)
On this tab the, an XML file can be modified to include or exclude application data in the migration process.

**The pre-populated xml will migrate ALL c:\users\brad\Appdata\Local\* and c:\users\brad\Appdata\Roaming\***

```xml
<migration urlid="http://www.microsoft.com/migration/1.0/migxmlext/AppDataMig">
	<component context="User" type="Application">
        <displayName>Local AppData</displayName>
        <paths>
            <path type="File">%CSIDL_LOCAL_APPDATA%</path>
        </paths>
        <role role="Settings">
            <rules>
                <include filter='MigXmlHelper.IgnoreIrrelevantLinks()'>
                    <objectSet>
                        <pattern type="File">%CSIDL_LOCAL_APPDATA%\* [*]</pattern>
				<pattern type="File">%CSIDL_LOCAL_APPDATA%\* [*]</pattern>
				<pattern type="File">%CSIDL_LOCAL_APPDATA%\* [*]</pattern>
                    </objectSet>
                </include>
                <merge script="MigXmlHelper.DestinationPriority()">
                    <objectSet>
                        <pattern type="File">%CSIDL_LOCAL_APPDATA%\* [*]</pattern>
				<pattern type="File">%CSIDL_LOCAL_APPDATA%\* [*]</pattern>
				<pattern type="File">%CSIDL_LOCAL_APPDATA%\* [*]</pattern>
                    </objectSet>
                </merge>
            </rules>
        </role>
    </component>
	<component context="User" type="Application">
        <displayName>Roaming AppData</displayName>
        <paths>
            <path type="File">%CSIDL_LOCAL_APPDATA%</path>
        </paths>
        <role role="Settings">
            <rules>
                <include filter='MigXmlHelper.IgnoreIrrelevantLinks()'>
                    <objectSet>
                        <pattern type="File">%CSIDL_APPDATA%\* [*]</pattern>
				<pattern type="File">%CSIDL_APPDATA%\* [*]</pattern>
				<pattern type="File">%CSIDL_APPDATA%\* [*]</pattern>
                    </objectSet>
                </include>
                <merge script="MigXmlHelper.DestinationPriority()">
                    <objectSet>
                        <pattern type="File">%CSIDL_APPDATA%\* [*]</pattern>
				<pattern type="File">%CSIDL_APPDATA%\* [*]</pattern>
				<pattern type="File">%CSIDL_APPDATA%\* [*]</pattern>
                    </objectSet>
                </merge>
            </rules>
        </role>
    </component>
	</migration>
```

**Include appdata\slack folder example:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<migration urlid="http://www.microsoft.com/migration/1.0/migxmlext/CustomFile">
<component type="Application" context="User">
        <displayName>Slack</displayName>
        <role role="Settings">
            <detects>
                <detect>
                    <condition>MigXmlHelper.DoesObjectExist("File","%CSIDL_LOCAL_APPDATA%\Slack\*")</condition>
                </detect>
            </detects>
            <rules>
                <include filter='MigXmlHelper.IgnoreIrrelevantLinks()'>
                    <objectSet>
                        <pattern type="File">%CSIDL_LOCAL_APPDATA%\Slack\* [*]</pattern>
                    </objectSet>
                </include>
           </rules>
        </role>
    </component>
</migration>
```

Specific applications like Slack in the example below can be excluded from a user's migration profile.
Note the pattern type in the XML file below. An example of an exclude for c:\users\brad\Appdata\slack\* should looks similar to the XML below:

![admu_custom3](images/admu_custom3.png)
If the XML is invalid, the form will prevent migration and display the error e.g. a missing closing brace.
![admu_custom4](images/admu_custom4.png)
Click ok, the remaining ADMU fields can be populated and the 'use USMT custom XML' checkbox is marked. At this stage the Migrate Profile button can be clicked to imitate the migration.
![admu_custom5](images/admu_custom5.png)
When specifying the custom XML in a migration, the ADMU will use custom.xml file set in the last step:

**Custom XML examples:**

Running ADMU with no custom.xml / Appdata = 194 files

![admu_custom6](images/admu_custom6.png)

Running ADMU with custom.xml to include ALL local and roaming appdata = 9926 files

![admu_custom7](images/admu_custom7.png)

Running ADMU with the custom.xml to include ALL local and roaming appdata BUT excluding the slack folder = 9367 files

![admu_custom8](images/admu_custom8.png)

Timings for 10k total files
Scanstate = 3mins
Loadstate = 3mins
+ extra steps 1min
Total = 7mins

The ADMU with custom XML migration time is roughly similar to the time it would take to manually copy the folder from 1 profile to another after the migration. System speed and hardware dictates the time required to migrate profiles. Systems with Solid State Drives should migrate significantly faster than spinning drives.

![admu_custom9](images/admu_custom9.png)

![admu_custom10](images/admu_custom10.png)

The desktop screenshot above contains application shortcuts to slack, teams, chrome - all of which were migrated with the custom XML step. Migrations of Git and Visual Studio have also been tested successfully.

The custom xml inclusion was the first step to allow changes to the migration. We are looking at better ways to provide admins a way to migrate custom application data to new migration accounts. The AppData and custom xml was initially excluded as it's can often be filled with many files and large directories that slow the migration down. If only specific application data is required, consider setting the custom XML to include just that app.
