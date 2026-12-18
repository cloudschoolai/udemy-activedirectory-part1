# AD protocols and PKI cheatsheet: LDAP, DNS, DHCP, NTP, certificates

*Cloud School · Windows Server Active Directory Operations using DevOps & AI · Section 4 companion*

## Why this cheatsheet

When Active Directory "breaks", the cause is very often DNS or time, not AD itself. Keep these checks close: they find most problems in minutes.

## 1. DNS: how clients find domain controllers

```powershell
# SRV records the DC locator uses
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.cloudschool.lab
Resolve-DnsName -Type SRV _kerberos._tcp.cloudschool.lab

# Which DC does this machine find, and in which site?
nltest /dsgetdc:cloudschool.lab

# Re-register a DC's DNS records (run on the DC)
nltest /dsregdns
```

## 2. DNS: configure as code

```powershell
# Allow only secure (authenticated) dynamic updates on the AD-integrated zone
Set-DnsServerPrimaryZone -Name 'cloudschool.lab' -DynamicUpdate Secure

# Forwarders for internet names (example: your upstream resolvers)
Set-DnsServerForwarder -IPAddress 1.1.1.1, 9.9.9.9

# Reverse lookup zone for the lab network, replicated to all DCs in the domain
Add-DnsServerPrimaryZone -NetworkId '10.10.10.0/24' -ReplicationScope Domain

# Check
Get-DnsServerZone
Get-DnsServerForwarder
```

## 3. DHCP: authorize and create a scope

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools

# A DHCP server must be authorized in AD before it hands out leases
Add-DhcpServerInDC -DnsName 'dc01.cloudschool.lab' -IPAddress 10.10.10.11

Add-DhcpServerv4Scope -Name 'Lab clients' -StartRange 10.10.10.100 -EndRange 10.10.10.200 -SubnetMask 255.255.255.0 -State Active
Set-DhcpServerv4OptionValue -ScopeId 10.10.10.0 -DnsServer 10.10.10.11, 10.10.10.12 -DnsDomain 'cloudschool.lab' -Router 10.10.10.1

# Check
Get-DhcpServerInDC
Get-DhcpServerv4Scope
```

## 4. Time: the Windows Time service (w32tm)

| Task | Command |
|---|---|
| Show status and source | `w32tm /query /status` |
| Show configured source | `w32tm /query /source` |
| Compare DCs' offsets | `w32tm /monitor` |
| Find the PDC emulator | `Get-ADDomain \| Select PDCEmulator` |
| Point the forest-root PDC emulator at external sources | `w32tm /config /manualpeerlist:"0.pool.ntp.org 1.pool.ntp.org" /syncfromflags:manual /reliable:yes /update` |
| Make other DCs and members follow the domain hierarchy | `w32tm /config /syncfromflags:domhier /update` |
| Resync now | `w32tm /resync` |

Kerberos allows a 5-minute clock difference by default. More than that and sign-ins fail.

In a virtual lab, make sure the hypervisor's time sync does not fight with the domain hierarchy on the PDC emulator.

## 5. LDAP quick checks

| Task | Tool |
|---|---|
| Bind and browse the directory | `ldp.exe`: Connection, Connect (port 389, or 636 with LDAPS), then Bind |
| Query users with PowerShell | `Get-ADUser -Filter * -SearchBase 'OU=Users,DC=cloudschool,DC=lab'` |
| Query with a raw LDAP filter | `Get-ADObject -LDAPFilter '(objectClass=computer)'` |

## 6. PKI basics for AD admins

| Concept | What it means |
|---|---|
| Root CA | The top of trust. In production, kept offline and used only to sign subordinate CAs |
| Subordinate (issuing) CA | Online CA that issues certificates to users, computers, and services |
| Enterprise CA | Integrated with AD: uses certificate templates and can auto-enroll domain members |
| Standalone CA | Not tied to AD templates; common for an offline root |
| Enrollment | A client requests a certificate; with an enterprise CA, Group Policy can automate it |

Check a machine's certificates: `Get-ChildItem Cert:\LocalMachine\My`. Request group policy refresh (and auto-enrollment): `gpupdate /force`. Full AD CS hardening is in Part 3.

## Further reading

- [Locating domain controllers in Windows and Windows Server (Microsoft Learn)](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/dc-locator)
- [Windows Time service tools and settings (Microsoft Learn)](https://learn.microsoft.com/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)

*Placeholders match the course lab. Replace domain names, addresses, and NTP servers with your own. Independent training by Cloud School, not affiliated with Microsoft.*
