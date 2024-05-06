Create c:\scripts folder

Place the Roles.csv in that folder

Run this command in powershell:

`Import-Csv C:\scripts\Roles.csv | foreach{Add-WindowsFeature $_.name}`

![image](https://github.com/Neilitlib/RemoteAppSvr/assets/156208958/de447d4a-d723-46bd-95f5-bca17e36c007)

* Activate if running "evaluation" edition:

DISM /Online /Set-Edition:ServerStandard /ProductKey:xxxxx-xxxxx-xxxxx-xxxxx-xxxxx /AcceptEula

