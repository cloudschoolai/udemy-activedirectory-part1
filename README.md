# Windows Server Active Directory Operations using DevOps & AI (Part 1)

**Student companion repository for the Cloud School course on Udemy.**

Active Directory still sits under almost every enterprise sign-in, file share, and policy. This repository gives you everything you need to follow the course: cheatsheets, runbooks, lab automation, and the AI skills used in the capstone. Every lab in the course is shown step by step on video, so you can learn from this repository with or without a lab of your own.

## Contents

1. [What you will find here](#what-you-will-find-here)
2. [Course map](#course-map)
3. [Quick start](#quick-start)
4. [The lab at a glance](#the-lab-at-a-glance)
5. [Safety rules for every script](#safety-rules-for-every-script)
6. [Getting help](#getting-help)
7. [License and legal](#license-and-legal)

## What you will find here

| Folder | What it holds | Used in |
|---|---|---|
| [cheatsheets/](cheatsheets/) | One-page references for each technical section | Sections 1, 3 to 6 |
| [runbooks/](runbooks/) | Step-by-step procedures, starting with the [lab setup runbook](runbooks/lab-setup.md) | Section 2 onward |
| [scripts/](scripts/) | Lab automation: Bash, Autounattend, cloud-init, Azure CLI, PowerShell, and Ansible | Sections 2 to 6 (published as each section is released) |
| [blueprints/](blueprints/) | Lab topology and design diagrams, each with a text description | Sections 1 and 2 (published as each section is released) |
| [skills/](skills/) | Portable AI skills in Markdown for AD operations | Sections 7 and 8 |

## Course map

| Section | Topic | Companion files |
|---|---|---|
| 1 | The modern enterprise atlas and identity foundations | [Enterprise IAM atlas guide](cheatsheets/enterprise-iam-atlas-guide.md) |
| 2 | DevOps foundations and the zero-touch hybrid lab (KVM and Azure) | [Lab setup runbook](runbooks/lab-setup.md), lab scripts |
| 3 | AD deployment, initial configuration, and health checks | [Deployment and health cheatsheet](cheatsheets/ad-deployment-and-health-cheatsheet.md) |
| 4 | Core protocols: LDAP, DNS, DHCP, NTP, and basic PKI | [Protocols and PKI cheatsheet](cheatsheets/ad-protocols-and-pki-cheatsheet.md) |
| 5 | Group Policy configuration and management | [GPO operations cheatsheet](cheatsheets/gpo-operations-and-troubleshooting-cheatsheet.md) |
| 6 | Day-to-day operations, monitoring, and backup/restore | [Operations and recovery cheatsheet](cheatsheets/ad-day-to-day-operations-and-dr-cheatsheet.md) |
| 7 | The A.E.G.I.S. framework: AI-augmented AD operations | [AI skills](skills/) |
| 8 | Capstone: build your Active Directory AI assistant | [AI skills](skills/), capstone code |

A.E.G.I.S. stands for **Augmented Ecosystem for General Intelligence & Synthesis**, Cloud School's framework for adding AI to IT operations with a human in control. "General" means it works across technology stacks. It does not claim artificial general intelligence.

## Quick start

```bash
git clone https://github.com/cloudschoolai/udemy-activedirectory-part1.git
cd udemy-activedirectory-part1
```

Then open the [lab setup runbook](runbooks/lab-setup.md) if you want to build the lab, or start with the [Enterprise IAM atlas guide](cheatsheets/enterprise-iam-atlas-guide.md) if you are following along on video.

## The lab at a glance

| Node | Address | Role |
|---|---|---|
| DC01 | 10.10.10.11 | Windows Server 2025, Desktop Experience, forest root domain controller |
| DC02 | 10.10.10.12 | Windows Server 2025, Server Core, replica domain controller |
| DC03 | 10.10.10.13 | Windows Server vNext (Insider Preview), replica domain controller |
| DC04 | 10.20.1.10 | Windows Server 2025 in Azure, replica domain controller over a site-to-site VPN |
| Client01 | 10.10.10.50 | Ubuntu Desktop joined to the domain with realmd and SSSD |

Text description: three domain controllers and the Ubuntu client run on a KVM host on the 10.10.10.0/24 network. The fourth domain controller runs in Azure on 10.20.0.0/16. A site-to-site VPN joins the two networks into one Active Directory domain.

The reference lab runs on KVM (Ubuntu). The same scripted approach works on Hyper-V or another hypervisor, but this repository only contains KVM procedures.

## Safety rules for every script

- **No secrets in files.** Scripts read passwords at run time, from environment variables, or from Ansible Vault. You will see placeholders such as `__LAB_ADMIN_PASSWORD__` in examples: never replace them with real values in a file you commit.
- **Tags you will see:** `[COST]` costs money while it runs (Azure), `[DESTRUCTIVE]` deletes or overwrites data, `[PREVIEW]` depends on a Windows Server Insider Preview build and may change.
- **Dry run first.** Commands that change Active Directory are shown with `-WhatIf` first.
- **Teardown included.** Every `[COST]` step has a teardown step. Run it when you finish.
- **Lab first.** Test everything in a lab before using it in production, and adapt names, addresses, and policies to your environment.

## Getting help

Ask questions in the course Q&A on Udemy. Include what you ran, the full error text, and what you expected. Remove passwords, tenant IDs, and personal data first.

Found a mistake in this repository? Open a GitHub issue with the file name and the line.

## License and legal

Code and documents in this repository are provided under the [MIT License](LICENSE) for learning and professional use, as is, without warranty.

This course is independent training by Cloud School. It is not sponsored, endorsed, or authorized by Microsoft Corporation. Windows Server, Active Directory, Microsoft Entra, and Azure are trademarks of the Microsoft group of companies.
