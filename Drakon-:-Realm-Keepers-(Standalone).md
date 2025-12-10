This game is a Unity-based arcade game, and the usual hooking procedures of DemulShooter have been replaced by the use of some Unity plugin to mod the game.  
The plugin itself will add default Mouse+Keyboard control to the game, as long as DemulShooter is not running.

Once started, DemulShooter will take over Inputs (with multiplayer possibilities) and will offer Outputs support.

### Usage :

1. Unpack the game files

2. Run `DemulShooter_GUI`, select the `Unity Plugin Installation` page in the dropdown list and install the game plugin to the main game folder, where the `Game.exe` file is located. 

3. Some settings can be changed by editing the `/BepInex/plugins/Drakon_BepInEx_DemulShooter_Plugin.ini` file

4. Run the game (The first time may take a few seconds for the plugin to decompile properly). 

**_Note: Online connection may be necessarry that first time for BepInEx to download the necessary libs_**

5. Run DemulShooter for this game:  
`DemulShooterX64.exe -target=arcadepc-rom=drk`

  
### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Drakon Controls</b>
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
<tr>
    <td align="center"><b>Keyboard Button</b></td>
    <td colspan="3" align="center"><b>Action</b></td>
  </tr>  
  <tr>
    <td align="center"><kbd>O</kbd></td>
    <td colspan="3" align="center">Operator Menu</td>
  </tr>  
<tr>
    <td align="center"><kbd>1</kbd></td>
    <td colspan="3" align="center">Coin</td>
  </tr> 
<tr>
<tr>
    <td align="center"><kbd>2</kbd></td>
    <td colspan="3" align="center">Coin</td>
  </tr> 
<tr>
    <td align="center"><kbd>ESC</kbd></td>
    <td colspan="3" align="center">Quit game</td>
  </tr> 
 
</table>

### Misc. Notes:
* You can remove crosshairs by adding the `-nocrosshair` option in DemulShooter command line  
* Set `FORCE_RESOLUTION=1` in plugin ini file to force a custom resolution (result may vary based on the game/screen/GPU)