# Issues:
## The main issue I had was getting web01-zachary to accept snmpwalk commands from nmon02-zachary.
## The solution was quite simple in the end; A case of wrong spelling, where I misread the "1" in the config as an "l" which caused the config to be 
## invalid.
## Other than this, attempts to use the Invoke-Command command within PowerShell to initiate a remote connection to ad01-zachary failed.
## Reflecting back on it now, I remember you have to initiate a session before invoking a command - something I had only learned this past June.
## The workaround was to access the PowerShell prompt directly on the machine and initiate the Set-NetFirewallRule command.

### Deliverable 1
![nm_deliverable1_moote](https://user-images.githubusercontent.com/55714414/93285689-7ef5f680-f7a3-11ea-93df-7aaf25769c7f.PNG)

### Deliverable 2
![nm_deliverable2_moote](https://user-images.githubusercontent.com/55714414/93285690-7f8e8d00-f7a3-11ea-9066-b2e57ddccef6.PNG)

### Deliverable 3
![nm_deliverable3_moote](https://user-images.githubusercontent.com/55714414/93285691-7f8e8d00-f7a3-11ea-8034-71b2c6174bc5.PNG)

### Deliverable 4
![nm_deliverable4_moote](https://user-images.githubusercontent.com/55714414/93285688-7ef5f680-f7a3-11ea-9117-1df64ec5e14a.PNG)