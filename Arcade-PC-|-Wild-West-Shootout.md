This game is a Unity-based arcade game, and the usual hooking procedures of DemulShooter have been replaced by a Unity pluggin to install so that the game can be accessed by DemulShooter :

### Usage :

1. Unpack the game (do not use any modified dll, especially **_Assembly-CSharp.dll_**, as this can cause issues)

2. Run `DemulShooter_GUI`, select the `Unity Plugin Installation` page in the dropdown list and install the game plugin to the main game folder, where `CowBoy.exe` is located

3. Some buttons and settings can be changed by editing the `/BepInex/plugins/DCOP_BepInEx_DemulShooter_Plugin.ini` file
    
4. Run the game

5. Run DemulShooterfor this game : 
`DemulShooter.exe -target=arcadepc -rom=wws`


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
    <td align="center">Reload</td>
  </tr>  
</table>

### Misc. Notes:
* Once in TEST MENU, navigate with `Q`(or `A`, watch your Keyboard QWERTY/AZERTY mapping) and `D` keyboard keys, and save with `S`
* All TEST MENU settings can be used (Crosshair, autofire, etc..), except gun calibration (this will have no impact)
* There are known bugs (4/3 resolution on 16/9 fullscreen, DemulShooter must be run after the game, etc...) that will be adressed later


