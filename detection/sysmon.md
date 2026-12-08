This project used a predefined sysmon configuration as recommended by [Microsoft](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/how-to-enable-sysmon#provide-a-sysmon-configuration). The configuration we used was created by [Olaf Hartong](https://github.com/olafhartong/sysmon-modular) and is licensed under the MIT License (see license.md)

# Configuring Sysmon
First, verify that sysmon is installed with:
```PowerShell
Get-Service sysmon*
```

Then, reconfigure it with the provided configuration file:
```PowerShell
sysmon – c \PATH_TO_PROJECT\detection\sysmonconfig-with-filedelete.xml
```
Make sure to replace `PATH_TO_PROJECT` with the absolute path to the project.