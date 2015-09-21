Note: The commands listed below must be run from within powershell.

`dir WSMan:\localhost\listener\*\Port` -> returns the port that the wsman service is exposed on

`Set-Item WSMan:\localhost\listener\*\Port PORT_NUMBER_HERE` -> change the port that the wsman service is exposed on