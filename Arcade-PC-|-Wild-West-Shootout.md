This game is a Unity-based arcade game, and the usual hooking procedures of DemulShooter have been replaced by the use of some Unity plugin to mod the game.  
The plugin itself will add default Mouse+Keyboard control to the game, as long as DemulShooter is not running.

Once started, DemulShooter will take over Inputs (with multiplayer possibilities) and will offer Outputs support.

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
<tr>
    <td align="center"><b>Default Keyboard Button</b></td>
    <td colspan="3" align="center"><b>Action</b></td>
  </tr>   
<tr>
    <td align="center"><kbd>1</kbd></td>
    <td colspan="3" align="center">P1 START</td>
  </tr>
<tr>
    <td align="center"><kbd>2</kbd></td>
    <td colspan="3" align="center">P2 START</td>
  </tr> 
  <tr>
    <td align="center"><kbd>5</kbd></td>
    <td colspan="3" align="center">Credits P1</td>
  </tr>
<tr>
    <td align="center"><kbd>6</kbd></td>
    <td colspan="3" align="center">Credits P2</td>
  </tr> 
  <tr>
    <td align="center"><kbd>0</kbd></td>
    <td colspan="3" align="center">Settings Menu</td>
  </tr>   
  <tr>
    <td align="center"><kbd>enter</kbd></td>
    <td colspan="3" align="center">Menu : validate</td>
  </tr>    
</table>

### Misc. Notes:
* Once in TEST MENU, navigate with `MENU` key save with `VALIDATE` key
* All TEST MENU settings can be used (Crosshair, autofire, etc..), except gun calibration (this will have no impact)
* Set `FORCE_RESOLUTION=1` in plugin ini file to force a custom resolution (result may vary based on the game/screen/GPU)


