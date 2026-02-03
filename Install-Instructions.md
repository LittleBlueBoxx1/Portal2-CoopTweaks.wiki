## Install Method 1 (VPK File):
1. Download the "pak99_dir.vpk" from the Releases tab
2. Place the file inside of any main game directory (eg. portal2, portal2_dlc1, portal2_dlc2, portal2_dlc# [where # is any other modded dlc installation which is 3 and higher], or update)
3. Rename the file from pak99 to whatever the next lowest pak number is available (if you have a pak01, rename to pak02, or if you already have a pak02, rename to pak03, etc.)

## Install Method 2 (Raw Script Files):
1. Download the raw scripts using the green code button, and clicking "Download ZIP"
    * Alternatively, Use the Releases tab to download the source code from there by clicking on either "scripts.zip" or "Source Code (zip)"
2. Place "mapspawn.nut" and the "mapedits" folder into any main game directory's vscript folder
    * For example, if you wanted to place this in portal2_dlc2, you would need to navigate to portal2_dlc2/scripts/vscripts and then paste the folder and main script there
### Method 2 Continued (Optional Mod Compatibility):
3. If you already have a "mapspawn.nut" script inside of the directory you put it in, rename the mapspawn from this mod to anything of your choosing
4. Open the other "mapspawn.nut" script in any text editor of your choosing, and paste this line (Preferably within the first few lines): `IncludeScript("script path here")` where "script path here" is the path and name of the file including the .nut extension
    * For example, if you renamed the script to mapeditsScript.nut and then placed it into the mapedits folder, replace "script path here" with "mapedits/mapeditsScript.nut"

## Caveats:
### Method 1:
* Easiest to install, but may overwrite mapspawn files if a different mod uses or requires its own

### Method 2:
* Hardest to install, but allows for more compatibility with other script related mods