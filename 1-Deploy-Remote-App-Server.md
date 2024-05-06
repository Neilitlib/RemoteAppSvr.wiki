Create c:\scripts folder

Download the Roles.csv file:

https://github.com/Neilitlib/RemoteAppSvr/blob/main/Roles.csv

![image](https://github.com/Neilitlib/RemoteAppSvr/assets/156208958/0fe50ed6-1d01-49aa-a77a-4256c39ce7f6)

Place the Roles.csv in that scripts folder

Run this command in powershell:

`Import-Csv C:\scripts\Roles.csv | foreach{Add-WindowsFeature $_.name}`

Roles:
![image](https://github.com/Neilitlib/RemoteAppSvr/assets/156208958/de447d4a-d723-46bd-95f5-bca17e36c007)

Reboot

* Activate Windows if running "evaluation" edition:

`DISM /Online /Set-Edition:ServerStandard /ProductKey:xxxxx-xxxxx-xxxxx-xxxxx-xxxxx /AcceptEula`

Reboot

