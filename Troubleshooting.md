Hopefully, after reading through this page, you will have your problems resolved and get up and running.

## Don't Do's

* Do **NOT** use a pirated copy of Madden
* Do **NOT** try to run anything directly from the .zip file. Extract them somewhere
* Do **NOT** try to run any of this off of a flash drive
* Do **NOT** point Frosty Mod Manager to _madden19_trial.exe_. Use the other executable 

If you are following all of those instructions, see if you can find your problem below

***

## Frosty Mod Manager Errors

### `The requested operation requires increased privileges`

Check that you have Administrative Rights and Permissions over Frosty Mod Manager/Editor AND Madden

1. Right-click on _FrostyModManager.exe_
2. Select _Properties_
3. Go to _Compatibility_
4. Check _Run as Administrator_
5. Click _Apply_ then _Ok_

### `One or more symbolic links could not be created, please restart tool as Administrator.`

First, try uninstalling and reinstalling Frosty Mod Manager in a different location or drive (if possible)

If that doesn't work, make sure the drive that it is installed on is formatted in NFTS or UDF. Symlinks aren't supported by exFAT or FAT32 filesystems

Lastly, make sure that you have Admin rights and permissions over Frost Mod Manager AND Madden by doing the following
1. Right-click on _FrostyModManager.exe_
2. Select _Properties_
3. Go to _Compatibility_
4. Check _Run as Administrator_
5. Click _Apply_ then _Ok_

***

## In-Game Issues

### None of the team names are loaded. I just see NFL names.

You need to load the roster. To do this, download the latest one from EA Share:

1. Navigate to the Setting Cog
2. Select _Share & Manage Files_
3. Select _Download Community Files_
4. Search (Y) for user ID "dweeks83"
5. Select the _CFBM19_ Roster and download
6. Go back to _Share & Manage Files_
7. Select _Load and Delete Files_
8. Load the _CFBM19_ roster

The latest roster should be loaded. You may have to go to _Load and Delete Files_ every time you open Madden. The roster file is also included with the download for the mod, but that is not guarenteed to be the latest one.

### Trying to go into Settings crashes the game

This is caused by trying to use this mod with DX12 enabled. Launch Madden normally (without the mod) and turn the DirectX version to 11.0. Everything should work with the mod enabled after that

### The game acts like it is going to open and then closes immediately

Try disabling any antivirus software you may have.
