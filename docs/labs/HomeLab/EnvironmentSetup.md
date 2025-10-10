# Preparing Our Devices for the Upgrade

##  Machine A Setup - Staff Accounts

    1. First, I created 3 staff accounts on the Domain Controller

   ![Windows 10 Setup](../../images/WindowsUpgrade/SS2.png)

    2. I signed into each account on Machine A and created some files

- Machine A is the Windows machine that is to be upgraded from Windows 10 to Windows 11 
- These files serve to simulate an environment where important work done by staff is saved to the user's folder on Machine A

     
   ![Windows 10 Setup](../../images/WindowsUpgrade/SS1.png)
   ![Windows 10 Setup](../../images/WindowsUpgrade/SS3.png)


## Domain Controller Setup - Cloud Folder Setup

    1. I created a DC folder to store staff files during the upgrade.

   - The "Redirected" folder holds all the changes staff make to their folder (downloads, documents, etc.) on Machine B while Machine A is upgraded.
   - The "ProfileBackups" folder holds the exact copy of the staff's folders before they are deleted from Machine A to make room for the upgrade.
   - The "ArchiveBackups" folder will retain a compressed copy of the staff's folders for a certain period after the upgrade is complete and data is restored to Machine A, just in case it is needed later on.

   ![Windows 10 Setup](../../images/WindowsUpgrade/SS4.png)

    2. In the DC's Server Manager, I created an SMB file share
- The SMB file share makes the folder on the DC available to domain-joined computers
- This means that Machine A and Machine B can both see the folders on the DC so to make this solution possible
![Windows 10 Setup](../../images/WindowsUpgrade/SS5.png)


## The Shares - DC and Windows Client Perspective
    1. The Redirected folder on the Server
![Windows 10 Setup](../../images/WindowsUpgrade/SS6.png)

    2. The Redirected folder from a staff personnel's perspective
In this folder, staff have permissions to read files and edit/create new ones since this is where their workspace lives temporarily during the upgrade
![Windows 10 Setup](../../images/WindowsUpgrade/SS7.png)

    3. The Profile Backup folder from a staff personnel's perspective
Staff can only view this folder without making changes to it since it is merely a snapshot of their workspace before the upgrade
![Windows 10 Setup](../../images/WindowsUpgrade/SS8.png)
 

## Performing the Backup of Machine A

     1. The staff folders can be backed up to the ProfileBackup folder for redundancy

By signing into Machine A as an administrator, I can copy over each user folder to the ProfileBackup folder.
![Windows 10 Setup](../../images/WindowsUpgrade/SS9.png)

While still on Machine A, I can assign each of the user's their folders. This is an important step because I then enable a setting on the ProfileBackup folder where users can only see folders that they have access to. 

Here is Joseph Smith's perspective when he accesses the ProfileBackups folder:
![Windows 10 Setup](../../images/WindowsUpgrade/SS10.png)

Here is John Doe's perspective:
![Windows 10 Setup](../../images/WindowsUpgrade/SS11.png)

At this point, users can view a copy of their user folder, but aren't able to make any edits to it as this folder serves as a safe backup to restore from if anything goes wrong in the process from this point onward.


## Redirecting The Workspace of Machine B

    1. Setting up the Redirected folder
Setting up the Redirected folder follows the exact same process as before, the only difference being users have permission to edit their folders.

    2. I point Machine B's folders to the ones on the server
This policy forces these user's Desktop, Documents, Downloads, and other folders to point directly to the Redirected folder on the Domain Controller. 
![Windows 10 Setup](../../images/WindowsUpgrade/SS12.png)

With this in place, users are able to see all of their files and folders they created on Machine A, while they use Machine B, and save changes to them directly on the Domain Controller. This ensures they won't lose any changes when Machine B is eventually wiped after Machine A is updated and restored.


At this point, Machine A can be wiped of any local data in preparation and execution of the Windows 11 update.