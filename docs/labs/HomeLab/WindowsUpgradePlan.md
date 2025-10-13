# Windows Upgrade Continuity System - Proposal

**Goal:** Zero-Downtime Windows 11 Upgrade for Shared Workstations & Addressing Low Storage Capacity

---

## Problem Statement

The City's IT division faces significant challenges when upgrading shared, domain-joined workstations from Windows 10 to Windows 11:

- **Limited local storage capacity** — Being that most workstations are shared between several staff members, there is typically insufficient storage capacity to perform an upgrade from Windows 10 to Windows 11.

- **Continuous operational demand** — These systems support critical departments, making it difficult to schedule downtime without disrupting essential services.

---

## Proposed Solution

This project demonstrates a **Windows Upgrade Continuity System** designed to solve both issues:  
1️⃣ Maintain workstation availability for staff during upgrades.  
2️⃣ Free sufficient disk space to perform Windows 11 upgrades safely.

---

### 🔹 Ensuring Continuous Availability for Staff

1. When Machine A is scheduled for a Windows 11 upgrade, Machine B is temporarily deployed to take its place with no disruption to user access.

2. User folders from Machine A are synced to a shared directory on the Domain Controller (or another domain server) before the upgrade begins.

3. When users sign in to Machine B, their folder redirection policies automatically point to the synced data on the server—allowing immediate access to their previous files and ensuring all new work is saved directly to the centralized share.

---

### 🔹 Addressing Low Storage Capacity

1. Since user data is safely stored on the domain server, local user profiles can be cleared from Machine A to free up space for the Windows 11 upgrade.

2. After the upgrade, user folders are restored from the server back to the local drive, maintaining data integrity and continuity throughout the process.

---

## Architecture Overview
To simulate this upgrade solution, I have elected to modify my homelab environment in a way that enables me to simulate the implementation of this project. I have outlined below the overall layout of the technologies to be used.

![Windows 10 Setup](../../images/WindowsUpgrade/SS19.png)

1. Domain Controller
    
    - AD DS + File Server: 
    - GPO: Enforces folder redirection from Machine B to the Domain Controller
    - Profile Backups: A backup of user data is stored in the folder "\\DC1\ProfileBackups"
    - Profile Redirects: The workspace users will work off of is hosted on the shared folder "\\DC1\Redirected"

2. Machine A – The workstation that is the original host of user data and is to be upgraded
3. Machine B – The spare workstation that users temporarily work with while Machine A is upgraded

