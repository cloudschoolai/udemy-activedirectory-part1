# Lab setup runbook: the DevOps control node

*Course: Windows Server Active Directory Operations using DevOps & AI (Part 1) · Section 2*

## Why this runbook

The whole lab is built from one Ubuntu machine, the **control node**. It runs the KVM hypervisor and the tools that build and configure everything else. If this machine is set up correctly, every later lab works the same way for you as it does on video.

You do **not** need to build the lab to follow the course. If you are following along on video, read this runbook to understand the tools, then continue with the lectures.

## Contents

1. Requirements
2. Install KVM and libvirt
3. Install Ansible and the Windows collections
4. Install PowerShell 7
5. Install the Azure CLI `[COST]` steps come later
6. Store secrets safely
7. Check everything
8. Management tools on Windows Server (for later sections)
9. Troubleshooting

## 1. Requirements

| Item | Requirement |
|---|---|
| Host operating system | Ubuntu 26.04 LTS (the reference build). Ubuntu 24.04 LTS should work with the same commands, but is not tested in the course |
| CPU | 64-bit with hardware virtualization (Intel VT-x or AMD-V) enabled in firmware |
| Memory, CPU cores, disk | Final figures will be published here after they are measured on the reference lab. Plan for a machine well above a typical laptop, because four Windows VMs and one Ubuntu VM run at once |
| Azure (optional) | An Azure subscription for DC04 and the VPN gateway. These resources cost money while they exist |
| Accounts | A free GitHub account (optional), to clone and track your own changes |

## 2. Install KVM and libvirt

```bash
sudo apt update
sudo apt install -y qemu-system-x86 qemu-utils libvirt-daemon-system libvirt-clients virtinst bridge-utils cpu-checker ovmf swtpm

# Allow your user to manage VMs without sudo (sign out and back in afterwards)
sudo usermod -aG libvirt,kvm "$USER"
```

Why `ovmf` and `swtpm`: Windows Server 2025 VMs in this lab use UEFI firmware and a virtual TPM.

Check:

```bash
kvm-ok                          # expect: "KVM acceleration can be used"
virsh --connect qemu:///system list --all
virsh --connect qemu:///system net-list --all   # the "default" network should exist
```

## 3. Install Ansible and the Windows collections

Install Ansible from Ubuntu's own repositories, or with `pipx` if you want a newer version:

```bash
# Option A: Ubuntu packages
sudo apt install -y ansible

# Option B: newest ansible-core in an isolated environment
sudo apt install -y pipx
pipx install --include-deps ansible
pipx ensurepath
```

Install the collections used in the course:

```bash
ansible-galaxy collection install microsoft.ad ansible.windows community.windows
ansible --version
ansible-galaxy collection list | grep -E 'microsoft.ad|ansible.windows'
```

Ansible talks to Windows over WinRM (or SSH). The Section 2 bootstrap script enables this inside each Windows VM.

## 4. Install PowerShell 7

PowerShell 7 lets you write and test the course scripts on Linux and manage Windows remotely.

```bash
# Option A: Microsoft's package repository (if it already supports your Ubuntu version)
source /etc/os-release
wget -q "https://packages.microsoft.com/config/ubuntu/${VERSION_ID}/packages-microsoft-prod.deb"
sudo dpkg -i packages-microsoft-prod.deb && rm packages-microsoft-prod.deb
sudo apt update && sudo apt install -y powershell

# Option B: if Option A reports that your Ubuntu version is not found
sudo snap install powershell --classic
```

Check: `pwsh -Version`.

On Windows Server, install PowerShell 7 with `winget install --id Microsoft.PowerShell --source winget`, or download the current MSI from the [PowerShell releases page on GitHub](https://github.com/PowerShell/PowerShell/releases). Windows PowerShell 5.1 is already built in and is enough for the AD cmdlets.

## 5. Install the Azure CLI

The course builds the Azure part of the lab (VNet, VPN gateway, DC04) with the Azure CLI. Installing the CLI is free. Creating the resources is tagged `[COST]` in Lecture 2.8, with teardown steps.

```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
az version
az login            # opens a browser or shows a device code
az account show     # confirm the subscription you expect
```

Never paste the output of `az account show` into Q&A or AI tools without removing the subscription and tenant IDs.

## 6. Store secrets safely

The lab needs an administrator password and a Directory Services Restore Mode (DSRM) password. Keep both out of every file.

```bash
# For one build session only (not saved in your shell history: note the leading space)
 export LAB_ADMIN_PASSWORD='replace-at-runtime'

# For Ansible: an encrypted vault file
ansible-vault create group_vars/all/vault.yml
#   vault_lab_admin_password: ...
#   vault_dsrm_password: ...
```

Add `*.vault.yml` patterns and any `.env` files to `.gitignore` before your first commit. The course scripts use placeholders such as `__LAB_ADMIN_PASSWORD__` and replace them at build time.

## 7. Check everything

| Check | Command | Expected |
|---|---|---|
| Virtualization | `kvm-ok` | KVM acceleration can be used |
| libvirt | `virsh --connect qemu:///system list --all` | Runs without errors |
| Ansible | `ansible --version` | Shows a version number |
| Collections | `ansible-galaxy collection list` | microsoft.ad and ansible.windows listed |
| PowerShell | `pwsh -Version` | PowerShell 7.x |
| Azure CLI | `az version` | Shows a version number |

## 8. Management tools on Windows Server (for later sections)

You will use these inside the lab's Windows VMs from Section 3 onward.

```powershell
# Desktop Experience: AD and Group Policy consoles and PowerShell modules
Install-WindowsFeature RSAT-AD-Tools, GPMC -IncludeAllSubFeature

# Server Core: PowerShell module only (manage the GUI tools remotely)
Install-WindowsFeature RSAT-AD-PowerShell

# Check
Get-Module -ListAvailable ActiveDirectory, GroupPolicy
```

Domain controllers get these tools automatically when you install the AD DS role with `-IncludeManagementTools`. The ActiveDirectory module ships with Windows (RSAT). It is not installed from the PowerShell Gallery.

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `kvm-ok` says KVM cannot be used | Virtualization off in firmware | Enable Intel VT-x or AMD-V in the BIOS or UEFI settings |
| `virsh` permission denied | Group change not applied yet | Sign out and back in, or run `newgrp libvirt` |
| `packages-microsoft-prod.deb` returns 404 | Your Ubuntu version is not in Microsoft's repository yet | Use the snap option in step 4 |
| `az login` cannot open a browser | Headless machine | Use `az login --use-device-code` |

---

Next: Lecture 2.6 builds the Windows nodes. See the [repository README](../README.md) for the course map.
