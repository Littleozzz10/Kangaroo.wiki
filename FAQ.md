# Kangaroo FAQ

## How do I reinstall mods with Kangaroo?
Once Kangaroo has deleted a mod, you can use Kangaroo to assist in the reinstallation process. When clicking 'Install Mod', you will be redirected to the Steam client, where you will see the Steam console. A command to reinstall the mod will be automatically copied to your clipboard. Pasting that command will begin installing the mod from the Workshop.

## Why does Kangaroo say there are no mods?
This can happen for two reasons. The most common is that no mods are installed that match the selected filters. Click 'View > Clear Filters' or press F8 to clear all filters. This also happens if Kangaroo is not directed to the correct Workshop directory. Go to 'File > Open Workshop Directory' and select the folder containing MCC Workshop content.

## I deleted a mod using Kangaroo, but it's still being shown. Did it not actually delete the mod?
Sort of. When you delete a mod through Kangaroo, it only actually deletes .map and .bk2 files, which are usually what take up the mass majority of the space in a mod. This means that the mod will still be displayed in Kangaroo after deletion, allowing you to reinstall the mod later.

## Do I need to unsubscribe from a mod in the Steam Workshop to reinstall it from Kangaroo?
No, that is not necessary. You can reinstall the mod with Kangaroo while still subscribed to it.

## I told Kangaroo to install a mod that was previously deleted, but it did nothing. What happened?
Likely, Kangaroo doesn't have the correct directory to Steam's executable. This is required to install a mod through Kangaroo. To fix this, go to 'File > Edit Directories' and make sure the filepath for the Steam executable (steam.exe) is correct.

## When installing a mod, the Steam console opened, but nothing else happened. What went wrong?
Nothing went wrong, actually. Most likely for security reasons, outside applications are not able to access the Steam console or pass a command through to it. The command for installing the mod from the Steam workshop was copied to your clipboard, you just have to paste it into the Steam console and hit Enter.

## After being directed to the Steam console to reinstall a mod, the mod didn't reinstall. How can I get my mod installed again?
First, make sure that you pasted the command that was copied to your clipboard into the Steam console. If that command didn't work, or for whatever reason the command was not copied, you will have to unsubscribe and resubscribe to the mod manually in the Steam Workshop. If this occurs, please report the issue on the Issues page.

## Can I install mods from Kangaroo without the Steam client?
No, you cannot. The only way to install mods for the first time is by subscribing to them in the Steam client or on the Steam website. Once installed, they can be deleted through Kangaroo and Kangaroo can assist in reinstalling them.

## When opening the mod tool launcher, a blank screen appears. What happened?
Kangaroo's mod tools directory may be incorrect. Go to 'File > Edit Directories' and make sure that the correct path has been provided.

## Do I need all of MCC's mod tools installed to use the mod tool launcher?
No, you do not. Kangaroo's mod tool launcher will function regardless of which or how many mod tools are installed. In addition, Kangaroo itself does not need mod tools installed for the main manager part of the application to work.

## I don't want the 'Console' tab to be constantly displayed in Steam. What can I do?
The tab does not stay permanently, it will go away once the Steam client has restarted.

## I clicked on a mod with Spartan Ops maps in it, but they aren't being shown in Kangaroo.
Spartan Ops isn't currently supported in Kangaroo. Support will be added in a future update. Note that this will not affect Kangaroo's ability to delete Spartan Ops maps if they are part of a mod.

## Mods containing background videos for MCC's menus go away when any gameplay modes are filtered.
Full support for menu video mods has not been implemented into Kangaroo yet. Currently, the only mode filter to display them is 'All Modes'. In addition, when deleting a mod like this, any video files in MCC replaced will not be removed.

## A mod I selected doesn't show any map files. How do I fix this?
Assuming the mod is still installed (i.e. you haven't deleted it using Kangaroo), the mod may not have any maps in it; it could just be a menu video mod or a nameplate mod. If the mod adds Halo 4 Spartan Ops maps, those will also not be shown, as support for them hasn't been added yet.

## Running Tool from the mod tools launcher just opens a Command Prompt window. What's going on?
Right now, Kangaroo cannot run Tool with the parameters already added to the command. To workaround this, Kangaroo opens a Command Prompt to the mod tools' directory and copies the created Tool command to the clipboard. Pasting into CMD should paste the proper Tool command.