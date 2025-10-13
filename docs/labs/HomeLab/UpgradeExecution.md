# Executing the Upgrade on Machine A

## Creating Enough Local Storage

    1. Verify user data is backed up on the server
Before deleting any files from Machine A, it is best practice to be completely certain the deletion won't cause the permanant loss of data.

Taking a look at the folders on the share, I can see that the data is safely backed up.
![Windows 10 Setup](../../images/WindowsUpgrade/SS13.png)

    2. Next, I can sign into Machine A as an administrator to perform the deletion
Since the data is backed up to the server, I can restore the data after the upgrade is completed. The deletion clears up enough space on Machine A for the Windows upgrade.
![Windows 10 Setup](../../images/WindowsUpgrade/SS14.png)
![Windows 10 Setup](../../images/WindowsUpgrade/SS15.png)

## Performing the Upgrade
    3. A this point, the machine is ready to be updated to Windows 11
With the newly allocated space on Machine A, it is now time to upgrade to Windows 11. At this point, we could choose from a variety of methods to perform the upgrade. 

For simplicity, I attach a Windows 11 ISO CD to my virtual machine, Machine A, then upgrade it to Windows 11. 
![Windows 10 Setup](../../images/WindowsUpgrade/SS16.png)

## Restoring User Data to Machine A
Once the upgrade is done, I can restore user data from the folder share by copying over the data. I do this by signing in as an administrator, then opening the user account within the local disk on one tab, and the user account from the network share on another tab. From there, I just drag and drop all the folders.
![Windows 10 Setup](../../images/WindowsUpgrade/SS17.png)

Signing in as jdoe, I can see the copied data transfered successfully to the local drive of the newly upgraded Machine A. From this point onward, all staff that have their data copied over to the local disk of Machine A can resume using Machine A as the upgrade is now complete.
![Windows 10 Setup](../../images/WindowsUpgrade/SS18.png)
