## Drakon : Realm Keepers (Standalone)

That game is Unity based and can be run as a standalone.

### Usage :

1. Unpack the game files

2. Copy the content of DemulShooter's `\Unity\Drakon\` directory to the main game folder, where the `Game.exe` file is located. 

3. You can edit the `Drakon_BepInEx_IL2CPP_DemulShooter_Plugin.ini` file located in the `BepInEx\plugins\` subdirectory to edit some game display settings (resolution + fullscreen mode)

5. Run the game (The first time may take a few seconds for the plugin to decompile properly). 

**_Note: Online connection may be necessarry that first time for BepInEx to download the necessary libs_**



6. Run DemulShooter for this game:  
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

<br><br>

# Elevator Action Invasion  

### Usage :

1. Unpack the game

2. The first time you are using the game, run `DemulShooter_GUI`, go to the `Elevator Action Invasion` page in the drop down list. Select the game's folder and patch the game to remove dongle check and prepare it for DemulShooter.    

3. Optionally, you can also set the game's buttons

4. Run the game

5. Run DemulShooter for this game :   
`DemulShooterX64.exe -target=arcadepc-rom=eai`


### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Elevator Action Invasion</b>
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
    <td align="center"><kbd>1</kbd></td>
    <td colspan="3" align="center">P1 Start</td>
  </tr>  
  <tr>
    <td align="center"><kbd>2</kbd></td>
    <td colspan="3" align="center">P2 Start</td>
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
    <td align="center"><kbd>9</kbd></td>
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
    <td align="center"><kbd>enter</kbd></td>
    <td colspan="3" align="center">Menu : validate</td>
  </tr>  
</table>

### Misc. Notes:
* The game is designed to run on a vertical screen. This has been tested and working fullscreen on a 1920p display vertically oriented.  
* On an horizontal display, you can change settings in `\AppData\Local\ESGame\Saved\Config\WindowsNoEditor\GameUserSettings.ini` to run it in windowed mode.  
Example for a 1920p resolution :

```
[/Script/Engine.GameUserSettings]  
ResolutionSizeX=607
ResolutionSizeY=1080
FullscreenMode=2  
```
* It may be also possible to play with ReShade and use it fullscreen on an horizontal screen 
<br>
<br>

## Rabbids hollywood Arcade
This game is a Unity-based arcade game, and the usual hooking procedures of DemulShooter have been replaced by a Unity pluggin to install so that the game can be accessed by DemulShooter :  

### Usage :

1. Unpack the game

2. Run DemulShooter_GUI and navigate to the `Rabbids Hollywood` tab page.

3. Select the folder in which the `Game.exe` is unpacked and install the DemulShooter Unity plugin.

4. Go back to the game folder, run `RabbidsHollywood_Operator.exe` to set display options.  (You may have to run the game once if the Registry Key is not found)
  
5. Run the game

6. Run DemulShooter for this game :   
`DemulShooterX64.exe -target=arcadepc -rom=rha`


### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Rabbids Hollywood</b>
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
</table>

### Misc. Notes:
* Use `-nocrosshair` option in DemulShooterX64 command line to remove crosshairs
* Credits Keys are `C`, `V`, `B`, `N` for P1...P4
* Start Keys are `Numpad1`, `Numpad3`, `Numpad7`, `Numpad9` for P1...P4
* Operator Menu can be accessed with the Key `O`, use `Numpad1`, `Numpad2`, `Numpad3` to navigate and save
* Quit with `ESC`

<br>
<br>

# Raccoon Rampage  

### Usage :

1. Unpack the game.

2. Run `DemulShooter_GUI.exe`, select `Raccoon Rampage` page and patch the game.

3. Run the game. 

4. Run DemulShooter for this game :   
`DemulShooterX64.exe -target=arcadepc -rom=racramp`


### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Raccoon Rampage</b>
  </tr>  
  <tr>
    <td><b>Mouse Buttons</b></td>
    <td align="center"><b>Left</b></td>
    <td align="center"><b>Middle</b></td>
    <td align="center"><b>Right</b></td>
  </tr>  
  <tr>
    <td><b>Action</b></td>
    <td align="center">Start / Skill / Select</td>
    <td align="center">/</td>
    <td align="center">/</td>
  </tr>  
  <tr>
    <td align="center"><b>Keyboard Button</b></td>
    <td colspan="3" align="center"><b>Action</b></td>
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
    <td align="center"><kbd>&uarr;</kbd></td>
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
    <td align="center"><kbd>enter</kbd></td>
    <td colspan="3" align="center">Menu : validate</td>
  </tr>  
</table>

### Misc. Notes:
* There is no Trigger button on that game, controllers are watergun shooting continuously.  
* The only button is used either as Start button or to trigger Skill Attack when gauge is full

<br><br>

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
