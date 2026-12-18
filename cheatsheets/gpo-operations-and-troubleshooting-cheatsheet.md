# GPO operations and troubleshooting cheatsheet

*Cloud School · Windows Server Active Directory Operations using DevOps & AI · Section 5 companion*

## Why this cheatsheet

Group Policy is powerful and quiet: when it fails, nobody gets an error message. This sheet gives you the order of processing, the commands to manage GPOs as code, and a short troubleshooting path.

## 1. Processing order: LSDOU

1. **L**ocal policy
2. **S**ite
3. **D**omain
4. **O**U (parent OU first, then child OU)

The last one applied wins a conflict. Exceptions:
- **Enforced** link: cannot be overridden by lower levels and ignores Block Inheritance.
- **Block Inheritance** on an OU: stops inherited, non-enforced links.
- **Security filtering** and **WMI filters** decide whether a linked GPO applies at all.
- **Loopback processing** (replace or merge) applies user settings based on the computer's location.

## 2. Create, link, filter (PowerShell, GroupPolicy module)

```powershell
New-GPO -Name 'SEC - Baseline workstations' -Comment 'Owner: AD team. Ticket: CHG-0000'
New-GPLink -Name 'SEC - Baseline workstations' -Target 'OU=Workstations,DC=cloudschool,DC=lab'

# Example registry-based setting
Set-GPRegistryValue -Name 'SEC - Baseline workstations' `
  -Key 'HKLM\Software\Policies\Microsoft\Windows\Personalization' `
  -ValueName 'NoLockScreen' -Type DWord -Value 1

# Security filtering: apply to one group, keep Read for computers
Set-GPPermission -Name 'SEC - Baseline workstations' -TargetName 'Finance-Users' -TargetType Group -PermissionLevel GpoApply
Set-GPPermission -Name 'SEC - Baseline workstations' -TargetName 'Authenticated Users' -TargetType Group -PermissionLevel GpoRead -Replace
```

After the 2016 security update (MS16-072), computers must be able to **read** every GPO they evaluate. When you remove "Authenticated Users" from Apply, keep Read for "Authenticated Users" or "Domain Computers".

## 3. Back up, restore, report (store reports in Git)

| Task | Command |
|---|---|
| Back up all GPOs | `Backup-GPO -All -Path D:\GPOBackups` |
| Restore one GPO | `Restore-GPO -Name 'SEC - Baseline workstations' -Path D:\GPOBackups` |
| Import settings into another GPO | `Import-GPO -BackupGpoName 'SEC - Baseline workstations' -TargetName 'SEC - Baseline v2' -Path D:\GPOBackups -CreateIfNeeded` |
| HTML or XML report for one GPO | `Get-GPOReport -Name 'SEC - Baseline workstations' -ReportType Xml -Path .\reports\baseline.xml` |
| Report on all GPOs | `Get-GPOReport -All -ReportType Html -Path .\reports\all-gpos.html` |
| List GPOs and last change | `Get-GPO -All \| Select DisplayName, ModificationTime` |

**Drift check idea:** export XML reports to a Git repository on a schedule; `git diff` shows exactly which setting changed and when.

## 4. Troubleshoot on the client

| Step | Command | What it tells you |
|---|---|---|
| 1 | `gpresult /r` | Applied and filtered GPOs for the current user and computer |
| 2 | `gpresult /h C:\Temp\gp.html` | Full report with "denied" reasons |
| 3 | `gpupdate /force` | Reapply now (some settings need sign-out or restart) |
| 4 | Event Viewer: Applications and Services Logs > Microsoft > Windows > GroupPolicy > Operational | Each processing step, timing, and errors |
| 5 | `rsop.msc` | Resultant Set of Policy in a console (legacy but still useful) |

Common causes: GPO linked to the wrong OU, user or computer in a different OU than you think, security filtering missing Read for computers, WMI filter false, SYSVOL not replicated yet (check `repadmin /replsummary`), slow link detection.

## 5. Naming and change rules (recommended)

- Prefix by purpose: `SEC -`, `APP -`, `USR -`, `CMP -`.
- One purpose per GPO. Put the owner and change ticket in the comment.
- Never edit the Default Domain Policy or Default Domain Controllers Policy for anything except their default purposes.
- Back up before every change; export a report after it.

## Further reading

- [Group Policy overview (Microsoft Learn)](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
- [Applying Group Policy troubleshooting guidance (Microsoft Learn)](https://learn.microsoft.com/troubleshoot/windows-server/group-policy/applying-group-policy-troubleshooting-guidance)

*Independent training by Cloud School, not affiliated with Microsoft.*
