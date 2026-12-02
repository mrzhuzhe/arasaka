1. enable ISS 
`Install-WindowsFeature -name Web-Server -IncludeManagementTools`
2. download and install msedge
```
echo -e 'HTTP/1.1 200 OK\r\n https://msedge.sf.dl.delivery.mp.microsoft.com/filestreamingservice/files/96f71ebf-d93a-4a10-80af-5c5380af81f5/MicrosoftEdgeEnterpriseX64.msi' | nc -lp 8000

curl -o test.msi https://msedge.sf.dl.delivery.mp.microsoft.com/filestreamingservice/files/96f71ebf-d93a-4a10-80af-5c5380af81f5/MicrosoftEdgeEnterpriseX64.msi
```

3. todo windows compiler or maybe cross compiler

4. windows smb shared

5. sshd https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=gui&pivots=windows-server-2025
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'

6. Expand-Archive -Path "C:\Path\To\File.zip" -DestinationPath ./

7.  Check current execution policy
    Get-ExecutionPolicy -List
    Fix: set policy for current user (no admin required)
    Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

8. 
AD 
Install-WindowsFeature RSAT-AD-PowerShell
Import-Module ActiveDirectory

ADDC
https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-
Install-WindowsFeature -name AD-Domain-Services -IncludeManagementTools

Get-WindowsFeature -Name *AD*
Install-ADDSForest -DomainName testzz1.com

Notice: In default windows use computer name as domain, if you setup a forest , you also set up a domain , computer name login will be disabled immediately, you can only login by your domain name


9. setup windows proxy

// check
netsh winhttp show proxy

// set
netsh winhttp set proxy "10.0.2.2:7890"

// test 
Invoke-WebRequest https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.2/Git-2.56.1.2-64-bit.exe -UseBasicParsing

// unset
Todo

// set path need restart cmd and powershell
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\Program Files\7-Zip", "User")


[Environment]::SetEnvironmentVariable("Path", "C:\Users\sanszhu\radare2\bin", "User")


