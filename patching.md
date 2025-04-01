If your game needs patching, here are the steps to do so:
1. Decompile the project with [Godot RE Tools](https://github.com/GDRETools/gdsdecomp)
2. Go into project settings => input map => and remove any line that says joypad (some games use the default mappings so make sure to set them as visible with the "Show Built-in Actions" toggle. ![guide](https://github.com/user-attachments/assets/efacc6f8-0552-4b4a-8bae-ba7ed6fb129a)
3. Export the project and create an xdelta patch with [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) (to create a patch click on the blue arrow thing at the bottom)
4. Modify the launchscript to patch the files (place this after the cd to gamedir and change the file names): 
```# patch if it hasn't been patched yet
if [ -f "$GAMEDIR/gamedata/InsertYourGameName.pck" ]; then
  $controlfolder/xdelta3 -d -s "$GAMEDIR/gamedata/InsertYourGameName.pck" "patch.xdelta" "$GAMEDIR/gamedata/InsertYourGameNamePatched.pck"
  rm -f "$GAMEDIR/gamedata/InsertYourGameName.pck"
fi
```
