## Initial Investment

| Resource | Description |
|-----------|--------------|
| **Machine B** | Served as a temporary workstation while the original system, Machine A, underwent the upgrade. |
| **Server Storage** | Allocated space for three shared folders on the Domain Controller:<br>• `Redirected` – live working data during upgrade<br>• `ProfileBackups` – pre-upgrade snapshots of user profiles<br>
| **Setup Time** | Configuration of SMB shares, NTFS permissions, and GPOs for folder redirection & access control. |
| **Migration Effort** | One-time transfer of user profiles from Machine A to the server prior to upgrade. |

---

## Business Impact

| Outcome | Description |
|----------|--------------|
| **Zero Downtime for Staff** | Staff continue working on Machine B during the upgrade, ensuring **100% operational availability**. |
| **Storage Limitation Solved** | Folder redirection eliminates dependency on local disk capacity — making upgrades possible on low-space desktops. |
| **Reliable Data Protection** | User data is securely backed up, minimizing risk of loss during OS migration. |
| **Faster Project Delivery** | Removing the biggest blocker (insufficient disk space) accelerates rollout completion by providing a guaranteed way of addressing the issue of system uptime for users and the low storage capacity of some machines. |
| **Scalable Solution** | The structure can be replicated across additional workstations and sites with minimal setup. |

---

## Potential Improvements

| Enhancement | Impact |
|--------------|---------|
| **Automated Profile Backup (PowerShell)** | Schedule background scripts to automatically back up user data from Machine A to the server, minimizing manual intervention. |
| **Smart Archive Compression** | Convert `ProfileBackups` to compressed archives after verification, allowing them to serve as live redirect storage. This could **cut server storage usage by up to 50% with this workflow.** |
| **Upgrade Automation Workflow** | Integrate profile migration, redirection policy application, and spare machine provisioning into one repeatable PowerShell routine for future rollouts. |

---

## Conclusion
This project tackled a common challenge in system upgrades — maintaining continuous user availability while managing limited local storage capacity.

Although the specific tools and configurations demonstrated here may vary across environments, the underlying principle remains universal: securely offload user data to a centralized server to preserve data integrity, ensure accessibility, and enable seamless upgrades on low-capacity workstations.
By prioritizing both continuity and data protection, this approach lays the foundation for scalable, low-disruption upgrade workflows in any enterprise setting.
