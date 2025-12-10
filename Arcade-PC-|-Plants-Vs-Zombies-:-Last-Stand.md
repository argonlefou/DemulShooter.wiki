This game is a Unity-based arcade game, and the usual hooking procedures of DemulShooter have been replaced by the use of some Unity plugin to mod the game.  
The plugin itself will add default Mouse+Keyboard control to the game, as long as DemulShooter is not running.

Once started, DemulShooter will take over Inputs (with multiplayer possibilities) and will offer Outputs support.

### Usage :

1. Unpack and properly set the game (no help will be given here for that part) so that it can boot correctly

2. Run `DemulShooter_GUI`, select the `Unity Plugin Installation` page in the dropdown list and install the game plugin to the main game folder, where the `Pvz.exe` file is located. 

3. Some buttons can be changed by editing the `/BepInex/plugins/PvZ_BepInEx_DemulShooter_Plugin.ini` file

4. Run DemulShooter for this game:  
`DemulShooter.exe -target=arcadepc -rom=pvz`
    
5. Run `Shell.exe` from the `Shell` folder to start the game.

### Controls :

<table>
  <tr>
    <td colspan="4" align="center"><b>Plants VS Zombies</b>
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
    <td align="center">Trigger</td>
    <td align="center">/</td>
  </tr>  
</table>

<table>
  <tr>
    <td colspan="2" align="center"><b>Keyboard</b>
  </tr>  
  <tr>
    <td align="center">SERVICE</td>
    <td align="center"><kbd>Y</kbd>
  </tr>  
  <tr>
    <td align="center">TEST</td>
    <td align="center"><kbd>T</kbd>
  </tr> 
<tr>
    <td align="center">COIN</td>
    <td align="center"><kbd>5</kbd>
  </tr>  
</table>

### Misc. Notes :

* You can remove crosshairs by adding the `-nocrosshair` option in DemulShooter command line.
* `SERVICE` and `TEST` buttons are only used in TEST menu.
* `COIN` is a button handled by DemulShooter to add coin without needing to focus the `Shell.exe` window
