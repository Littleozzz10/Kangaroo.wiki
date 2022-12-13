# Getting Started with Kangaroo
This guide will guide you through setting up and using Kangaroo for the first time. If your question isn't answered here, please check the [FAQ](https://github.com/Littleozzz10/Kangaroo/wiki/FAQ).

## Initial Setup
Kangaroo doesn't require any installation; the compiled executable is included in the release.

### MCC Workshop Directory
When you launch Kangaroo for the first time, any installed Workshop content may or may not be displayed. If mods are displayed, your workshop directory should already be correct. If not, this can be fixed by going to "File > Open Workshop Directory". From there, select the folder when MCC Workshop content is saved (For reference, MCC's game ID is 976730, and its corresponding Workshop folder will be named that too)

### Steam Path
In order to "install" a mod through Kangaroo (See the Deletion/Installation section), Kangaroo must have the direct filepath to the Steam executable "steam.exe". If you have Steam installed in a folder other than the default directory or it's not installed on your C: drive, go to "File > Edit Directories" and browse to the correct executable location for Steam. Click 'Save Paths' to save the new directory.

![steam dir](https://user-images.githubusercontent.com/41541673/207468483-84542ee3-5e33-451c-9f3d-a28bcd4d22f8.png)

### Mod Tools Path
This is *not* required to run Kangaroo, only if you plan on using the supplemental mod tool launcher. To correctly setup this path, follow the same instructions as above for the Steam path, but link to the containing folder where the mod tools are installed. Note that the path should be the path to the *containing* folder, not to the direct folder of the mod tools (Example: "D:\SteamLibrary\steamapps\common" instead of "D:\SteamLibrary\steamapps\common\HCEEK"

## Deleting and Reinstalling Mods

### Deleting mods
Deleting mods is very straightforward. Just select a mod, then click "Delete Mod". Note that this *cannot* be undone, if the mod has been delisted or updated from the Steam Workshop, obtaining this version will be impossible. Back Up the mod first if you are concerned about this.
**Note: Deleting a mod only deletes the .map and .bk2 files inside that mod's folder. This is so that Kangaroo can still see the mod.**

### Reinstalling mods
Once deleted, mods will remain visible in Kangaroo to be reinstalled at a later date. When reinstalling, Kangaroo will open the Steam console and copy a command to your clipboard. This command will begin reinstalling the mod from the Workshop.