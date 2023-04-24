# Night Hunter  
This game is a Unity-based arcade game, and the usual hooking procedures of DemulShooter have been replaced by a Unity pluggin to install so that the game can be accessed by DemulShooter :  

### Usage :

1. Unpack the game

2. Copy the content of DemulShooter's `\Unity\NightHunter\` directory to the main game folder, where the `qumo2_en.exe` file is located.

3. Go back to the game folder, run `InputPlugin_Config.exe` to set `Input Mode` to `DEMULSHOOTER` (You can also set various display options) and Save
  
5. Run the game

6. Run DemulShooter for this game :   
`DemulShooterX64.exe -target=unis -rom=nha`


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
    <td align="center"><b>Keyboard Button</b></td>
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
* Using higher resolution than 1920x1080 has been reported buggy with the aim stuck in a part of the screen (will be addressed later)
* Using smaller resolution then the native 1920x1080 may cause ennemies to not be visible sometimes, out of the screen boudaries.  
* Choosing `MOUSE` as `Input Mode` in `InputPlugin_Config.exe` will make simple mouse (and so, lightguns) work without DemulShooter. But both player will be controlled at the same time and outputs won't be enabled.
* Use <kbd>alt</kbd>+<kbd>f4</kbd> to quit the game