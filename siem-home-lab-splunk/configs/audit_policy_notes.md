# Windows Audit Policy

The Windows Server's local audit policy must log both successful and
failed logons for Event ID 4625 (failure) and 4624 (success) to be
generated at all.

Check current policy:

```powershell
auditpol /get /subcategory:"Logon"
```

Expected / required result:

```
Category/Subcategory                      Setting
Logon/Logoff
  Logon                                   Success and Failure
```

If it is not already set, enable it with:

```powershell
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
```

## Firewall note

Confirm the inbound SMB rule is enabled, otherwise SMB authentication
traffic can be silently dropped even when a port scan shows 445/tcp as
open:

```powershell
Get-NetFirewallRule -DisplayGroup "File and Printer Sharing" |
    Select-Object DisplayName, Enabled, Direction, Action

Enable-NetFirewallRule -DisplayGroup "File and Printer Sharing"
```
