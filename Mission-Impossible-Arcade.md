This game is a Unity-based arcade game, and the usual hooking procedures of DemulShooter have been replaced by the use of some Unity plugin to mod the game.  
The plugin itself will add default Mouse+Keyboard control to the game, as long as DemulShooter is not running.

Once started, DemulShooter will take over Inputs (with multiplayer possibilities) and will offer Outputs support.

SEGA `Shell` program and backup files are not needed. 

### Usage :

1. Unpack the game files

2. Copy the content of DemulShooter's `\Unity\MissionImpossible\` directory to the main game folder, where the `MissionImpossible.exe` file is located. 

3. Run `DemulShooter_GUI.exe`, go to `Mission Impossible` page to change triggers settings for the game.

4. Run `MissionImpossible_ServiceMenu.exe` from the game folder to edit game settings.

5. Run `MissionImpossible.exe`

6. Run DemulShooter for this game:  
`DemulShooterX64.exe -target=arcadepc -rom=misimp`

  
### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Mission Impossible (Merged Triggers)</b>
  </tr>  
  <tr>
    <td><b>Mouse Buttons</b></td>
    <td align="center"><b>Left</b></td>
    <td align="center"><b>Middle</b></td>
    <td align="center"><b>Right</b></td>
  </tr>  
<tr>
     <td><b>Action</b></td>
    <td align="center">Trigger Left + Trigger Right</td>
    <td align="center">/</td>
    <td align="center">/</td>
  </tr> 
</table> 
<table>
<tr>
    <td colspan="4" align="center"><b>Mission Impossible (Separate Triggers)</b>
  </tr>  
  <tr>
    <td><b>Mouse Buttons</b></td>
    <td align="center"><b>Left</b></td>
    <td align="center"><b>Middle</b></td>
    <td align="center"><b>Right</b></td>
  </tr>  
<tr>
     <td><b>Action</b></td>
    <td align="center">Trigger Left</td>
    <td align="center">Trigger Right</td>
    <td align="center">/</td>
  </tr> 
</table>
<table>
<tr>
    <td align="center"><b>Keyboard Button</b></td>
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
    <td colspan="3" align="center">P1 COIN</td>
  </tr>  
<tr>
    <td align="center"><kbd>ESC</kbd></td>
    <td colspan="3" align="center">Exit Game</td>
  </tr>
 
</table>

### Misc. Notes:
* Use `-nocrosshair` option in DemulShooterX64 command line to remove crosshairs
* Game resolution can be changed by editing `/BepInEx/plugins/MissionImpossible_BepInEx_DemulShooter_Plugin.ini`, but game was not designed to scale elements to any resolution so bugs/aiming issue can happen depending on the wanted resolution...
