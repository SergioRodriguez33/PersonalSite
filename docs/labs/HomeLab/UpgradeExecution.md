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

    3. A this point, the machine is ready to be updated to Windows 11
With the newly allocated space on Machine A, it is now time to upgrade to Windows 11. At this point, we could choose from a variety of methods to perform the upgrade. 

For simplicity, I boot Machine A from a clean ISO image of Windows 11. Once that is done, I can restore user data from the folder share by copying over the data. 

