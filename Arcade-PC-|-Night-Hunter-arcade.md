This game is a Unity-based arcade game, and the usual hooking procedures of DemulShooter have been replaced by the use of some Unity plugin to mod the game.  
The plugin itself will add default Mouse+Keyboard control to the game, as long as DemulShooter is not running.

Once started, DemulShooter will take over Inputs (with multiplayer possibilities) and will offer Outputs support.

### Usage :

1. Unpack the game

2. Run `DemulShooter_GUI`, select the `Unity Plugin Installation` page in the dropdown list and install the game plugin to the main game folder, where the `qumo2_en.exe` file is located.

3. Some buttons and settings can be changed by editing the `/BepInex/plugins/NightHunter2_BepInEx_DemulShooter_Plugin.ini` file
  
4. Run the game

5. Run DemulShooter for this game :   
`DemulShooterX64.exe -target=arcadepc -rom=nha`


### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Night Hunter</b>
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
    <td align="center">Activate Special</td>
    <td align="center">Change Weapon</td>
  </tr>  
  <tr>
    <td align="center"><b>Default Keyboard Button</b></td>
    <td colspan="3" align="center"><b>Action</b></td>
  </tr>  
  <tr>
    <td align="center"><kbd>1</kbd></td>
    <td colspan="3" align="center">P1 Start / Skip Cut-Scenes</td>
  </tr>  
  <tr>
    <td align="center"><kbd>2</kbd></td>
    <td colspan="3" align="center">P2 Start / Skip Cut-Scenes</td>
  </tr> 
  <tr>
    <td align="center"><kbd>5</kbd></td>
    <td colspan="3" align="center">Credits</td>
  </tr> 
  <tr>
    <td align="center"><kbd>0</kbd></td>
    <td colspan="3" align="center">SERVICE Menu</td>
  </tr> 
  <tr>
    <td align="center"><kbd>&darr;</kbd></td>
    <td colspan="3" align="center">SERVICE Menu : navigate</td>
  </tr>
  <tr>
    <td align="center"><kbd>enter</kbd></td>
    <td colspan="3" align="center">SERVICE Menu : validate</td>
  </tr>
  <tr>
    <td align="center"><kbd>Space</kbd></td>
    <td colspan="3" align="center">Skip Cut-Scenes</td>
  </tr> 
  <tr>
    <td align="center"><kbd>&larr;</kbd></td>
    <td colspan="3" align="center">Steering Wheel Left</td>
  </tr>
  <tr>
    <td align="center"><kbd>&rarr;</kbd></td>
    <td colspan="3" align="center">Steering Wheel Right</td>
  </tr>
</table>

### Misc. Notes:
* Use `-nocrosshair` option in DemulShooterX64 command line to remove crosshairs
* Use `-nogun` option in DemulShooterX64 command line to remove guns from screen
* Set `FORCE_RESOLUTION=1` in plugin ini file to force a custom resolution (result may vary based on the game/screen/GPU)
* Using higher resolution than 1920x1080 has been reported buggy with the aim stuck in a part of the screen
* Using smaller resolution then the native 1920x1080 may cause ennemies to not be visible sometimes, out of the screen boudaries.  