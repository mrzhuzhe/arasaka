# query ticket cache

Get-KerberosTicket | Select-Object ServiceName, Endtime

Get-KerberosTicket | Select-Object -First 1 | Format-KerberosTicket
$sess = Get-NtLogonSession

// this line get ticket fail
$ticket = Invoke-NtToken -System { Get-KerberosTicket -LogonSession $sess }
