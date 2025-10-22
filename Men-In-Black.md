This game is a Unity-based arcade game, and the usual hooking procedures of DemulShooter have been replaced by a Unity pluggin to install so that the game can be accessed by DemulShooter :

### Usage :

1. Unpack the game (do not use any modified dll, especially **_Assembly-CSharp.dll_**, as this can cause issues)

2. Copy the content of DemulShooter's `\Unity\MenInBlack\` directory to the main game folder, where the `MIB.exe` file is located.

3. In the main game folder, run `MIB_ServiceMenu.exe` if you want to edit some of the game's settings

4. From the main game folder, edit `\BepInEx\plugins\MIB_BepInEx_DemulShooter_Plugin.ini` if you want to change the game buttons.
    
5. Run the game

6. Run DemulShooterfor this game : 
`DemulShooterX64.exe -target=arcadepc -rom=mib`


### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Wild West Shootout</b>
  </tr>  
  <tr>
    <td><b>Mouse Buttons</b></td>
    <td align="center"><b>Left</b></td>
    <td align="center"><b>Middle</b></td>
    <td align="center"><b>Right</b></td>
  </tr>  
<tr>
     <td><b>Action</b></td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">/</td>
  </tr>  
</table>

### Misc. Notes:
* Use `-nocrosshair` option in DemulShooterX64 command line to remove crosshairs
* Use `-nogun option` in DemulShooterX64 command line to remove guns from screen
* `MIB_BepInEx_DemulShooter_Plugin.ini` also has a setting to change game resolution: as for all unity games, it is not designed to run in any other resolution than the native one so display/aiming issue will surely happen. I'm only using it to debug, but decided to keep the option available in the file.

