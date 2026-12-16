1. bloodhoud
2. windows MDT https://learn.microsoft.com/en-us/intune/configmgr/mdt/utilities
3. how to calculate UserAccountControl flags https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/useraccountcontrol-manipulate-account-properties

66048 (which is NORMAL_ACCOUNT (512) + DONT_EXPIRE_PASSWORD (65536)) both enables the account and stops its password from expiring:
4. group type 2 Global Distribution Group
group type -2147483646 security, Universal group 0xffffffff80000002 Notice this is not 2147483648 0x8000000
https://learn.microsoft.com/en-us/windows/win32/adschema/a-grouptype

5. windows DCOM
8. why pfx is crackable