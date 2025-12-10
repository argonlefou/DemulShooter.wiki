This game is a Unity-based arcade game, and the usual hooking procedures of DemulShooter have been replaced by the use of some Unity plugin to mod the game.  
The plugin itself will add default Mouse+Keyboard control to the game, as long as DemulShooter is not running.

Once started, DemulShooter will take over Inputs (with multiplayer possibilities) and will offer Outputs support.


### Usage :

1. Unpack the game

2. Run `DemulShooter_GUI`, select the `Unity Plugin Installation` page in the dropdown list and install the game plugin to the main game folder, where the `Game.exe` file is located.

3. Some settings can be changed by editing the `/BepInex/plugins/TombRaider_BepInEx_DemulShooter_Plugin.ini` file
  
5. Run the game

6. Run DemulShooter for this game :   
`DemulShooterX64.exe -target=arcadepc-rom=tra`


### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Tomb Raider</b>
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
* Use `-nocrosshair` option in DemulShooterX64 command line to remove crosshairs
* Credits Keys are `C`, `V`, `B`, `N` for P1...P4
* Start Keys are `Numpad1`, `Numpad3`, `Numpad7`, `Numpad9` for P1...P4
* Quit with `ESC`