The 'invoke-admu-migration.ps1' script is used to invoke the admu script on the devices using the admu-discovery.csv for inputs.

The script will do the following:

- Validate single system entry in admu-discovery.csv (check for duplicates)
- Check network connectivity to systems
- Create PS job to each online system and call:
    - Create new user 
    - Build new profile
    - Force logout active users
    - Convert the profile
        - installs ADMU from psgallery
        - passes in params from admu-discovery.csv
    - Force reboot and bind jc user to system

