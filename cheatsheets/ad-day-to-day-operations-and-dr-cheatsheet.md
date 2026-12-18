# AD day-to-day operations and recovery cheatsheet

*Cloud School · Windows Server Active Directory Operations using DevOps & AI · Section 6 companion*

## Why this cheatsheet

Most AD work is not building forests. It is creating accounts, finding out why someone is locked out, moving a role before maintenance, and being able to restore when something goes wrong. These are the commands for that daily work.

> **Safety tags.** `[DESTRUCTIVE]` marks steps that overwrite data. Test restores in the lab before you ever need them in production.

## 1. Users, groups, and OUs

```powershell
# New OU, protected from accidental deletion
New-ADOrganizationalUnit -Name 'Finance' -Path 'DC=cloudschool,DC=lab' -ProtectedFromAccidentalDeletion $true

# New user: read the initial password at run time
$pw = Read-Host -AsSecureString 'Initial password'
New-ADUser -Name 'Maria Papadopoulou' -SamAccountName 'mpapadopoulou' `
  -UserPrincipalName 'mpapadopoulou@cloudschool.lab' `
  -Path 'OU=Finance,DC=cloudschool,DC=lab' `
  -AccountPassword $pw -ChangePasswordAtLogon $true -Enabled $true

# Groups
New-ADGroup -Name 'Finance-Users' -GroupScope Global -GroupCategory Security -Path 'OU=Finance,DC=cloudschool,DC=lab'
Add-ADGroupMember -Identity 'Finance-Users' -Members 'mpapadopoulou'

# Leavers: disable first, move, delete later per policy
Disable-ADAccount -Identity 'mpapadopoulou'

# Bulk create from CSV (columns: Name,Sam,OU); test with -WhatIf first
Import-Csv .\new-users.csv | ForEach-Object {
  New-ADUser -Name $_.Name -SamAccountName $_.Sam -Path $_.OU -Enabled $false -WhatIf
}
```

Ansible equivalents (collection `microsoft.ad`): `microsoft.ad.ou`, `microsoft.ad.user`, `microsoft.ad.group`.

## 2. FSMO roles

| Task | Command |
|---|---|
| Show all five role holders | `netdom query fsmo` |
| Forest roles | `Get-ADForest \| Select SchemaMaster, DomainNamingMaster` |
| Domain roles | `Get-ADDomain \| Select PDCEmulator, RIDMaster, InfrastructureMaster` |
| Planned transfer (both DCs online) | `Move-ADDirectoryServerOperationMasterRole -Identity DC02 -OperationMasterRole PDCEmulator, RIDMaster` |
| Seize (old holder permanently gone) `[DESTRUCTIVE]` | Same cmdlet with `-Force`. The old holder must never return to the network as it was |

## 3. Lockouts and failed sign-ins

| Event ID | Meaning | Where |
|---|---|---|
| 4740 | A user account was locked out (includes the caller computer) | Security log on DCs, always including the PDC emulator |
| 4625 | An account failed to log on (includes failure reason and source) | Security log on the computer that handled the sign-in |
| 4767 | A user account was unlocked | Security log on DCs |
| 4771 | Kerberos pre-authentication failed | Security log on DCs |

```powershell
# Lockouts in the last 24 hours, from the PDC emulator
$pdc = (Get-ADDomain).PDCEmulator
Get-WinEvent -ComputerName $pdc -FilterHashtable @{LogName='Security'; Id=4740; StartTime=(Get-Date).AddDays(-1)} |
  Select-Object TimeCreated, @{n='User';e={$_.Properties[0].Value}}, @{n='CallerComputer';e={$_.Properties[1].Value}}

# Is the account locked? Unlock after the source is fixed
Get-ADUser mpapadopoulou -Properties LockedOut, BadLogonCount, LastBadPasswordAttempt
Unlock-ADAccount -Identity mpapadopoulou
Search-ADAccount -LockedOut
```

Fix the source (old saved password on a phone, mapped drive, scheduled task, or service), then unlock. Do not disable the lockout policy.

## 4. Backup and restore

```powershell
# Install Windows Server Backup
Install-WindowsFeature Windows-Server-Backup

# System state backup to a dedicated volume (E:)
wbadmin start systemstatebackup -backupTarget:E: -quiet

# List backups
wbadmin get versions
```

| Restore type | When | How (summary) |
|---|---|---|
| Non-authoritative `[DESTRUCTIVE]` | A DC is damaged; other DCs are healthy | Boot into Directory Services Restore Mode (DSRM), run `wbadmin start systemstaterecovery -version:<id>`, restart; the DC then catches up by replication |
| Authoritative `[DESTRUCTIVE]` | Objects were deleted and the deletion has replicated | After a non-authoritative restore and before restarting, mark the objects authoritative with `ntdsutil` ("authoritative restore") so they replicate out |
| Recycle Bin (preferred for deletions) | A user, group, or OU was deleted recently | `Get-ADObject -Filter 'isDeleted -eq $true' -IncludeDeletedObjects` then `Restore-ADObject` |

Enable the AD Recycle Bin once (it cannot be turned off afterwards): `Enable-ADOptionalFeature 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target 'cloudschool.lab'`.

## 5. Join an Ubuntu client (Client01)

```bash
sudo apt install -y realmd sssd sssd-tools adcli krb5-user packagekit
realm discover cloudschool.lab
sudo realm join --user=joinaccount cloudschool.lab   # prompts for the password
realm list
id mpapadopoulou@cloudschool.lab
```

Use a dedicated join account with only the right to join computers to one OU. In Ansible, read its password from Vault.

## 6. Management tools at a glance

| Tool | Best for |
|---|---|
| Windows Admin Center | Browser-based management, good for Server Core |
| RSAT consoles (ADUC, GPMC, DNS) | Familiar GUI on an admin workstation |
| PowerShell (ActiveDirectory, GroupPolicy modules) | Repeatable, scriptable work; everything in this course |
| Ansible (`microsoft.ad`) | Desired state across many servers, from Linux |

## Further reading

- [Event 4740 (Microsoft Learn)](https://learn.microsoft.com/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4740)
- [Transfer or seize FSMO roles (Microsoft Learn)](https://learn.microsoft.com/troubleshoot/windows-server/active-directory/transfer-or-seize-operation-master-roles-in-ad-ds)

*Placeholders match the course lab. Independent training by Cloud School, not affiliated with Microsoft.*
