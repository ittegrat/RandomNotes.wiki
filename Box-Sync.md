[Can An Admin Change the Default Folder Location for Box Sync?](https://community.box.com/t5/Box-Sync/Can-An-Admin-Change-the-Default-Folder-Location-for-Box-Sync/ta-p/84)

Windows:

To set the location of the Box Sync folder in Sync 4.0, you must set the registery key in the HKEY_LOCAL_MACHINE (HKLM) software settings before logging in to Sync 4.0 for the first time. If Sync 4.0 has already created the Box Sync folder in the default location, you must uninstall and reinstall Sync 4.0.

    If you have already installed Box Sync 4.0 on Windows and logged in for the first time, you'll need to uninstall Sync 4.0 before proceeding (see How do I install or uninstall Box Sync 4.0?). If you have not logged in to Sync 4.0, proceed to step 4. 
    Delete the following folders:
        C:\Users\<username>\AppData\Local\Box\Box Sync\
        C:\Users\<username>\Box Sync\
    Install Sync 4.0 (see How do I install or uninstall Box Sync 4.0?).

Once you have installed Sync 4.0 and before logging into Sync 4.0, set the folder location in the registry key:

    Open Registry Edit by going to the Start menu and searching for regedit.
    In the left pane, navigate to HKEY_LOCAL_MACHINE > SOFTWARE > BOX > BoxSync
    In the right menu, right-click and select New > String Value. Name this new value SyncRootFolder.
    Right-click the newly created SyncRootFolder value, select Modify, and set the Value data to the required path. End the path with the name of the new Sync 4.0 folder. For example: C:\Users\[username]\Desktop\Box Sync. 

Note: This path is case sensitive. It may contain Windows environment variables