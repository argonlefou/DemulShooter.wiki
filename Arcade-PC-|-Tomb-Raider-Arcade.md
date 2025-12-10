## Tomb Raider Arcade
This game is a Unity-based arcade game, and the usual hooking procedures of DemulShooter have been replaced by a Unity pluggin to install so that the game can be accessed by DemulShooter :  

### Usage :

1. Unpack the game

2. Copy the content of DemulShooter's `\Unity\TombRaider\` directory to the main game folder, where the `Game.exe` file is located.

3. Go back to the game folder, run `TombRaider_Operator.exe` to set display options (You may have to run the game once if the Registry Key is not found) and Arcade Operator Settings.
  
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