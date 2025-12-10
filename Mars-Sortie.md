This game is a Unity-based arcade game, and the usual hooking procedures of DemulShooter have been replaced by the use of some Unity plugin to mod the game.  
The plugin itself will add default Mouse+Keyboard control to the game, as long as DemulShooter is not running.

Once started, DemulShooter will take over Inputs (with multiplayer possibilities) and will offer Outputs support.

### Usage :

1. Unpack the game files

2. Run `DemulShooter_GUI`, select the `Unity Plugin Installation` page in the dropdown list and install the game plugin to the main game folder, where the `Shooter.exe` file is located. 

3. Some settings can be changed by editing the `/BepInex/plugins/MarsSortie_BepInEx_DemulShooter_Plugin.ini` file

4. Open `Config.xml` file and set max players with the `players="x"` option according to your needs. DemulShooter will only be able to handle up to 4 players.

5. You can also edit both COM port lines and set them to `enable=false` if you want to prevent the game from pinging your COM devices.

6. Run the game

7. Run DemulShooter for this game:  
`DemulShooterX64.exe -target=arcadepc -rom=marss`

  
### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Mars Sortie</b>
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
    <td align="center">Change Weapon</td>
  </tr>  
<tr>
    <td align="center"><b>Keyboard Button</b></td>
    <td colspan="3" align="center"><b>Action</b></td>
  </tr>  
  <tr>
    <td align="center"><kbd>SPACE</kbd></td>
    <td colspan="3" align="center">TEST Menu / VALIDATE</td>
  </tr>  
  <tr>
    <td align="center"><kbd>&uarr;</kbd> <kbd>&darr;</kbd> <kbd>&larr;</kbd> <kbd>&rarr;</kbd></td>
    <td colspan="3" align="center">TEST menu : navigation / change value</td>
  </tr> 
<tr>
    <td align="center"><kbd>5</kbd></td>
    <td colspan="3" align="center">P1 COIN</td>
  </tr> 
  <tr>
    <td align="center"><kbd>6</kbd></td>
    <td colspan="3" align="center">P2 COIN</td>
  </tr>
<tr>
    <td align="center"><kbd>7</kbd></td>
    <td colspan="3" align="center">P3 COIN</td>
  </tr> 
<tr>
    <td align="center"><kbd>8</kbd></td>
    <td colspan="3" align="center">P4 COIN</td>
  </tr>
<tr>
    <td align="center"><kbd>ESC</kbd></td>
    <td colspan="3" align="center">Exit Game</td>
  </tr>
 
</table>

### Misc. Notes:
* The plugin will force the language to `ENGLISH`
* You can remove crosshairs the TEST menu (Main Menu <kbd>&rarr;</kbd> Option 3 <kbd>&rarr;</kbd> Option 8)
* Game mode can be changed in the TEST menu, some are time limited, others are bullets limited (Main Menu <kbd>&rarr;</kbd> Option 3 <kbd>&rarr;</kbd> Option 4)
* Any webcam should be used to replace the game original camera system to take picture of players  
* Camera can be deactivated in the TEST menu (Main Menu <kbd>&rarr;</kbd> Option 1 <kbd>&rarr;</kbd> Option 1 <kbd>&rarr;</kbd> Option 5 <kbd>&rarr;</kbd> Small option to the right of the blue text at the bottom)
* Set `FORCE_RESOLUTION=1` in plugin ini file to force a custom resolution (result may vary based on the game/screen/GPU)
