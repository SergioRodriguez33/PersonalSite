# 🧩 Windows Upgrade Continuity System - Proposal

**Goal:** Zero-Downtime Windows 11 Upgrade for Shared Workstations & Addressing Low Storage Capacity

---

## 🧠 Problem Statement

The City's IT division faces significant challenges when upgrading shared, domain-joined workstations from Windows 10 to Windows 11:

- **Limited local storage capacity** — Being that most workstations are shared between several staff members, there is typically insufficient storage capacity to perform an upgrade from Windows 10 to Windows 11.

- **Continuous operational demand** — These systems support critical departments, making it difficult to schedule downtime without disrupting essential services.

---

## ⚙️ Proposed Solution

This project demonstrates a **Windows Upgrade Continuity System** designed to solve both issues:  
1️⃣ Maintain workstation availability for staff during upgrades.  
2️⃣ Free sufficient disk space to perform Windows 11 upgrades safely.

---

### 🔹 Ensuring Continuous Availability for Staff

1. When a workstation (**Machine A**) requires an upgrade, a secondary, domain-joined device (**Machine B**) is deployed.  
   Machine B boots from an image of Machine A, preserving the same applications, mapped drives, and credentials.

2. **All user data** saved on Machine B from that point onward is redirected via Group Policy to a **folder on the Domain Controller**, ensuring that no work is stored locally.

3. Staff continue working on Machine B while Machine A is upgraded.  
   All changes are written directly to the file server.

4. After Machine A’s upgrade completes, a **hash verification** confirms that the restored user data on Machine A exactly matches the server copy.

5. Machine B is then wiped, returning it to a ready state for the next workstation in the upgrade cycle.

---

### 🔹 Addressing Low Storage Capacity

1. Before the upgrade, all user profiles on Machine A are backed up to the domain file server.  
2. Verified backups allow safe deletion of local profiles, instantly freeing **20–50 GB** of disk space.  
3. The Windows 11 upgrade is performed in-place on the newly available drive.  
4. User profiles are restored from the server and verified by hash comparison.  
5. The server retains compressed profile archives for **30 days** before deletion.

---

## Architecture Overview
To simulate this upgrade solution, I have elected to modify my homelab environment in a way that enables me to simulate the implementation of this project. I have outlined below the overall layout of the technologies to be used.

1. Domain Controller
    
    - AD DS + File Server: 
    - GPO: Enforces folder redirection from Machine B to the Domain Controller
    - Profile Backups: The profile backup is stored in the folder "\\DC1\ProfileBackup"

2. Machine A – Workstation (Win 10 → 11)
3. Machine B – Spare Workstation Continuity Device

