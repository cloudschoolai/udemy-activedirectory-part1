# AD deployment and health cheatsheet

*Cloud School · Windows Server Active Directory Operations using DevOps & AI · Section 3 companion*

## Why this cheatsheet

Promoting a domain controller takes minutes. Proving the forest is healthy afterwards is what keeps you out of trouble later. This sheet lists the commands from Section 3 in the order you use them: prepare, promote, then verify.

> **Safety tags.** `[DESTRUCTIVE]`: forest creation and DC promotion change the server permanently; a rebuild is the clean way back. Run promotion with `-WhatIf` first where supported. Never put passwords in scripts: read them at run time.

## 1. Prepare the server

```powershell
# Static IP and DNS pointing at the first DC (example values from the lab)
New-NetIPAddress -InterfaceAlias 'Ethernet' -IPAddress 10.10.10.12 -PrefixLength 24 -DefaultGateway 10.10.10.1
Set-DnsClientServerAddress -InterfaceAlias 'Ethernet' -ServerAddresses 10.10.10.11

# Rename (requires a restart)
Rename-Computer -NewName 'DC02' -Restart

# Install the AD DS role and management tools
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

## 2. Create the forest on DC01 `[DESTRUCTIVE]`

```powershell
# Read the Directory Services Restore Mode (DSRM) password at run time; never store it in the file
$dsrm = Read-Host -AsSecureString 'DSRM password'

Install-ADDSForest `
  -DomainName 'cloudschool.lab' `
  -DomainNetbiosName 'CLOUDSCHOOL' `
  -InstallDns `
  -SafeModeAdministratorPassword $dsrm `
  -WhatIf      # remove -WhatIf only after reviewing the output
```

## 3. Add a replica DC (DC02, DC03, DC04) `[DESTRUCTIVE]`

```powershell
$cred = Get-Credential 'CLOUDSCHOOL\Administrator'
$dsrm = Read-Host -AsSecureString 'DSRM password'

Install-ADDSDomainController `
  -DomainName 'cloudschool.lab' `
  -Credential $cred `
  -InstallDns `
  -SafeModeAdministratorPassword $dsrm `
  -SiteName 'Default-First-Site-Name' `
  -WhatIf
```

The same steps as Ansible (collection `microsoft.ad`): `microsoft.ad.domain` creates the forest and `microsoft.ad.domain_controller` promotes replicas. Secrets come from Ansible Vault.

## 4. Verify health (read-only)

| Check | Command | Healthy result |
|---|---|---|
| All DC tests, quiet output | `dcdiag /q` | No output means no errors |
| One DC in detail | `dcdiag /s:DC02 /v` | Each test reports "passed" |
| DNS tests | `dcdiag /test:dns /v` | No failures for SRV registration or forwarders |
| Replication summary | `repadmin /replsummary` | 0 fails; largest delta within your expectation |
| Inbound partners for one DC | `repadmin /showrepl DC02` | "Last attempt ... was successful" for each partner |
| Replication queue | `repadmin /queue` | Queue empty or draining |
| List DCs | `Get-ADDomainController -Filter * \| Select Name, Site, IPv4Address, OperatingSystem` | All DCs listed in the right site |
| Find a DC through the locator | `nltest /dsgetdc:cloudschool.lab` | Returns a DC and its site |
| SYSVOL and NETLOGON shared | `net share` (on each DC) | Both shares present |
| FSMO role holders | `netdom query fsmo` | All five roles listed |

GUI equivalents: LDP (`ldp.exe`) to bind and browse over LDAP, and Sysinternals AD Explorer to inspect objects and take snapshots.

## 5. Where things live

| Item | Default location |
|---|---|
| Directory database | `C:\Windows\NTDS\ntds.dit` |
| SYSVOL | `C:\Windows\SYSVOL` |
| Promotion logs | `C:\Windows\debug\dcpromo.log` |

## 6. If something fails

1. Read the failing test's full text. Most new-DC issues are DNS (the DC points to the wrong DNS server) or replication timing.
2. Check DNS client settings: every DC should use a DC for DNS, never a public resolver directly.
3. Force a sync only after you understand the error: `repadmin /syncall /AdeP` (Enterprise, Pull, Disable cross-site wait).
4. Do not demote or seize roles as a first reaction. Diagnose first.

## Further reading

- [Install Active Directory Domain Services (Microsoft Learn)](https://learn.microsoft.com/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [repadmin reference (Microsoft Learn)](https://learn.microsoft.com/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc770963(v=ws.11))

*Placeholders: `cloudschool.lab`, `CLOUDSCHOOL`, and IP addresses match the course lab. Replace them with your own. Independent training by Cloud School, not affiliated with Microsoft.*
