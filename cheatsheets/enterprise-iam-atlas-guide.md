# Enterprise IAM atlas guide: where Active Directory fits

*Cloud School · Windows Server Active Directory Operations using DevOps & AI · Section 1 companion*

## Why this guide

Before you build anything, you need a map. This guide gives you the one-page mental model used throughout the course: what identity does, where Active Directory sits, and which words mean what. Keep it open while you watch Section 1.

## Contents

1. Identity in one sentence
2. The three A's of identity
3. Where Active Directory fits
4. Logical vs physical design
5. The course lab on the map
6. Glossary
7. Further reading

## 1. Identity in one sentence

Identity and access management (IAM) decides **who** someone or something is, **what** they may do, and **records** what they did.

## 2. The three A's of identity

| A | Question it answers | Where you see it in Active Directory |
|---|---|---|
| Authentication | Who are you? | Sign-in to a domain controller, usually with Kerberos (NTLM as a fallback) |
| Authorization | What may you do? | Group membership in your access token, checked against permissions on files, shares, and apps |
| Accounting | What happened? | Security event logs on domain controllers and servers (when auditing is enabled) |

> **Two meanings of AAA at Cloud School.** In identity, AAA means authentication, authorization, and accounting. In our AI courses, AAA also means **AI Augmented Administration**. This guide uses the identity meaning.

## 3. Where Active Directory fits

| Layer | What lives there | Role of Active Directory |
|---|---|---|
| On-premises core | Domain controllers, file servers, line-of-business apps, workstations | Source of truth for users, groups, and computers; Kerberos sign-in; Group Policy |
| Hybrid edge | A synchronization link to a cloud identity service | Often stays the source of truth; covered in Part 2 |
| Cloud apps | Software-as-a-service and cloud infrastructure | Reached through the cloud identity that AD feeds |
| Multi-tenant view | Several customers, subsidiaries, or environments, each with its own boundary | Each tenant or forest is its own identity boundary |

The Cloud School Enterprise Atlas shows these layers on one page: [Cloud School Enterprise Atlas](https://atlas.cloudschool.ai).

## 4. Logical vs physical design

| Logical (who and what) | Meaning | Physical (where and how fast) | Meaning |
|---|---|---|---|
| Forest | The security boundary; one schema and configuration | Site | A set of well-connected networks |
| Domain | A boundary for administration and replication | Subnet | An IP range mapped to a site, so clients find a nearby DC |
| Tree | Domains that share a contiguous DNS name | Site link | The connection and schedule for replication between sites |
| Organizational unit (OU) | A container for delegation and Group Policy, **not** a security boundary | Domain controller | A server that holds a copy of the domain's directory |

Rule of thumb: the logical design follows your organization, the physical design follows your network. Keep them separate so a change in one does not break the other.

## 5. The course lab on the map

| Node | Address | Role | Site |
|---|---|---|---|
| DC01 | 10.10.10.11 | Windows Server 2025, Desktop Experience, forest root DC | Home lab (KVM) |
| DC02 | 10.10.10.12 | Windows Server 2025, Server Core, replica DC | Home lab (KVM) |
| DC03 | 10.10.10.13 | Windows Server vNext (Insider Preview), replica DC | Home lab (KVM) |
| DC04 | 10.20.1.10 | Windows Server 2025 in Azure (IaaS), replica DC over site-to-site VPN | Azure |
| Client01 | 10.10.10.50 | Ubuntu Desktop joined to the domain with realmd and SSSD | Home lab (KVM) |

Text description of the lab diagram: four domain controllers and one Linux client form a single domain. Three DCs and the client sit in the home lab site on the 10.10.10.0/24 network. DC04 sits in an Azure site on the 10.20.0.0/16 network. A site-to-site VPN joins the two sites.

## 6. Glossary

| Term | Plain meaning |
|---|---|
| AD DS | Active Directory Domain Services, the directory role on Windows Server |
| DC | Domain controller, a server running AD DS |
| Kerberos | The ticket-based protocol AD uses to authenticate sign-ins |
| GPO | Group Policy Object, a set of settings applied to users or computers |
| FSMO | Flexible Single Master Operation, five special roles held by specific DCs |
| SYSVOL | A shared folder on every DC holding policy files and scripts |
| Hybrid identity | One identity across on-premises AD and a cloud identity service |
| Tenant | A separate, isolated environment for one customer or organization |

## 7. Further reading

- [Active Directory Domain Services overview on Microsoft Learn](https://learn.microsoft.com/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [Kerberos authentication overview on Microsoft Learn](https://learn.microsoft.com/windows-server/security/kerberos/kerberos-authentication-overview)

*Independent training by Cloud School. Not affiliated with or endorsed by Microsoft.*
