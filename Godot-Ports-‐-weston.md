### **How to port Godot games to Portmaster with Westonpack runner**

1. Download the Test.zip from https://github.com/Doronimmo/GodotPorts/raw/refs/heads/main/weston/Test.zip<br/>
2. Rename the Test.sh to the Actual Gamename.sh<br/>
3. Rename those to match your Game directory and PCK name ( Make sure your GAMEDIR doesnt have any Spaces or Uppercase letters)<br/>
 *       GAMEDIR="/$directory/ports/InsertYourGameName"
 *       pck_filename="InsertYourGameName.pck"
 *       gptk_filename="InsertYourGameName.gptk"

4. Set "godot_runtime" in line 20 of the Test.sh to your godot version (If the Godot version is = 4.2.2 => godot_4.2.2) and set "godot_executable" in line 21 to the needed godot executable name (If the Godot version is = 4.2.2 => godot422.$DEVICE_ARCH)

**Note:** Make sure you have the "version" you need installed on your device. To check that open PortMaster -> Settings -> Runtime Manager<br/>

godot executable names:
* godot422.$DEVICE_ARCH
* godot43.$DEVICE_ARCH
* godot44.$DEVICE_ARCH
* godot441.$DEVICE_ARCH

5. Now test if the Game starts on your Device, if it does then edit and rename the .gptk<br/>
You can find great information about how to do that here https://portmaster.games/gptokeyb-documentation.html<br/>

**Note:** ~~Most of the godot 4.x ports will have funnny controls and you will have to patch them out, see [patching](https://github.com/Doronimmo/GodotPorts/wiki/patching)~~ this was fixed in the 0.2.7 westonpack update, but patching is the same for any change you'd want to make to the game.
