# Supported Operating Systems

The JumpCloud ADMU tool is a **Windows-only** application that supports the following operating systems:

## Client Operating Systems

- **Windows 11** - Fully supported
- **Windows 10** - Fully supported
- **Windows 8.1** - Fully supported
- **Windows 7** - Supported with additional requirements (see below)

## Server Operating Systems

- **Windows Server 2022** - Fully supported
- **Windows Server 2019** - Fully supported
- **Windows Server 2016** - Fully supported
- **Windows Server 2012 R2** - Fully supported

## .NET Framework Requirements

The [gui_jcadmu.exe](https://github.com/TheJumpCloud/jumpcloud-ADMU/wiki/admu-gui) executable requires **.NET Framework 4.5 or higher**.

### Default .NET Framework Versions by OS

- **Windows 7** - Ships with .NET Framework 3.5 by default
- **Windows 8.1** - Ships with .NET Framework 4.5 by default
- **Windows 10** - Ships with .NET Framework 4.7+ (4.8 on newer builds)
- **Windows 11** - Ships with .NET Framework 4.8 by default

### Windows 7 Additional Requirements

Windows 7 requires the following components to be installed before running ADMU:

#### .NET Framework 4.5 or Higher

Download and install from Microsoft:  
https://www.microsoft.com/en-us/download/details.aspx?id=30653

#### Windows Management Framework 5.1

Download and install from Microsoft:  
https://www.microsoft.com/en-us/download/details.aspx?id=54616

> **Note:** After installing these prerequisites, Windows 7 systems can run the ADMU tool with the same functionality as newer Windows versions.
