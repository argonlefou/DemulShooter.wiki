This game is a Unity-based arcade game, and the usual hooking procedures of DemulShooter have been replaced by the use of some Unity plugin to mod the game.  
The plugin itself will add default Mouse+Keyboard control to the game, as long as DemulShooter is not running.

Once started, DemulShooter will take over Inputs (with multiplayer possibilities) and will offer Outputs support.


### Usage :

1. Unpack the game. Remove any pre-existing `BepInEx` folder if already present in the archive.

2. Run `DemulShooter_GUI`, select the `Unity Plugin Installation` page in the dropdown list and install the game plugin to the main game folder, where the `PirateWar.exe` file is located.

***

:warning: There are some 'dirty' dumps existing, where existing BepInEx files and folders can be hidden or marked with `System Files` attributes.   
:warning: Not removing them may cause a Plugin installation error Message Box to popup, as DemulShooter will not be able to overwrite those existing/hidden/system files.  


***

3. Some settings can be changed by editing the `/BepInex/plugins/SkullOfShadow_BepInEx_DemulShooter_Plugin.ini` file
  
5. Run the game

6. Run DemulShooter for this game :   
`DemulShooterX64.exe -target=arcadepc -rom=skullos`


### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Skull Of Shadow</b>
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
    <td align="center">Change Weapon</td>
    <td align="center">/</td>
  </tr>
<tr>
    <td align="center"><b>Default Keyboard Button</b></td>
    <td colspan="3" align="center"><b>Action</b></td>
  </tr>   
<tr>
    <td align="center"><kbd>1</kbd></td>
    <td colspan="3" align="center">P1 START / CHANGE WEAPON</td>
  </tr>
<tr>
    <td align="center"><kbd>2</kbd></td>
    <td colspan="3" align="center">P2 START / CHANGE WEAPON</td>
  </tr> 
<tr>
    <td align="center"><kbd>3</kbd></td>
    <td colspan="3" align="center">P3 START / CHANGE WEAPON</td>
  </tr> 
<tr>
    <td align="center"><kbd>4</kbd></td>
    <td colspan="3" align="center">P4 START / CHANGE WEAPON</td>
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
    <td align="center"><kbd>7</kbd></td>
    <td colspan="3" align="center">Credits P3</td>
  </tr> 
<tr>
    <td align="center"><kbd>8</kbd></td>
    <td colspan="3" align="center">Credits P4</td>
  </tr> 
  <tr>
    <td align="center"><kbd>0</kbd></td>
    <td colspan="3" align="center">Settings Menu</td>
  </tr> 
  <tr>
    <td align="center"><kbd>&uarr;</kbd></td>
    <td colspan="3" align="center">Menu : Up</td>
  </tr>
  <tr>
    <td align="center"><kbd>&darr;</kbd></td>
    <td colspan="3" align="center">Menu : Down</td>
  </tr>
  <tr>
    <td align="center"><kbd>&larr;</kbd></td>
    <td colspan="3" align="center">Decrease menu item value</td>
  </tr>  
  <tr>
    <td align="center"><kbd>&rarr;</kbd></td>
    <td colspan="3" align="center">Increase menu item value / Select Menu Item</td>
  </tr>    
</table>

### Misc. Notes:
* Use `-nocrosshair` option in DemulShooterX64 command line to remove crosshairs
* Set `FORCE_RESOLUTION=1` in plugin ini file to force a custom resolution (result may vary based on the game/screen/GPU)
* Max number of players can be changed in `\PirateWar_Data\StreamingAssets\Top\TopConfig.ini`