# Castlevania : The Arcade
 
This game is normally played with a whip-alike controller (more like a Wiimote).  

### Usage :

1. Unpack the game, and edit `setting.csv`:  
- Set `emulateIO` to `TRUE`
- Set `emulateSensor` to `TRUE`

2. Run DemulShooter for this game:  
`DemulShooter.exe -target=konami -rom=hcv`
    
3. Run the game  

### Controls :

<table>
  <tr>
    <td colspan="4" align="center"><b>Castlevania : The Arcade</b>
  </tr>  
 <tr>
    <td><b>Mouse Buttons</b></td>
    <td align="center"><b>Left</b></td>
    <td align="center"><b>Middle</b></td>
    <td align="center"><b>Right</b></td>
  </tr>  
<tr>
     <td><b>Action</b></td>
    <td align="center">Yellow Button</td>
    <td align="center">Red Button</td>
    <td align="center">/</td>
  </tr>  
</table>

<table>
  <tr>
    <td colspan="2" align="center"><b>Keyboard</b>
  </tr>  
  <tr>
    <td align="center">P1 START</td>
    <td align="center"><kbd>1</kbd>
  </tr>  
  <tr>
    <td align="center">P2 START</td>
    <td align="center"><kbd>2</kbd>
  </tr> 
  <tr>
    <td align="center">TEST</td>
    <td align="center"><kbd>9</kbd>
  </tr> 
  <tr>
    <td align="center">SERVICE</td>
    <td align="center"><kbd>0</kbd>
  </tr>   
  <td align="center">COIN</td>
    <td align="center"><kbd>5</kbd>
</table>

### Misc. Notes :

* You can set many options in the `setting.csv` file : resolution, fullscreen, region, level select, secret character, etc...  

* Other settings can be changed and saved from TEST menu (coin, language)
<br><br>
# Cooper's 9

There is no DemulShooter support for inputs for now, only outputs are supported.

### Usage :

1. Unpack/configure the game with TeknoParrot or JConfig. Both software are supported by DemulShooter

2. Run DemulShooter for this game:  
`DemulShooter.exe -target=konami -rom=coop9`
    
3. Run the game
<br><br>
# Gashaaaan Refills

There is no DemulShooter support for inputs, the game does not need it as there is no per-player device or shoot action (everyone is sharing the same balls to throw)

### Usage :

1. Unpack/configure the game with the launcher

2. Run `Gashaaaan_Launcher.exe` to start the game

2. Run DemulShooter for this game:  
`DemulShooter.exe -target=konami -rom=gashn2`
    
3. Run the game
<br><br>
# Lethal Enforcers 3
 
In the current state, the game needs a second screen to run succesfully (otherise, it will crash past the level select screen), even if only the Player1 side of screen will be visible.    
It's possible to simulate a virtual screen thanks to [https://www.amyuni.com/downloads/usbmmidd_v2.zip](usbmmidd) tool.  
Finally, it's still necessary to also use DgVoodoo and tweak it a little depending on your computer to be able to display the game correctly. 



### Usage :

1. Unpack the game, and run `game_patched.exe`:  

2. If you want to play like the arcade game (you're hiding when the gun is pointed out of the screen), jump to step 3.
Overwise, if you want to use a pedal system to hide (like Time Crisis series), run the GUI window of DemulShooter and activate the pedal mode in the `Lethal Enforcers 3` tab. You can choose a keyboard key for the pedal. If you're using an arcade panel or a joystick, you can simulate later the selected pedal key with AutoHotkey  

3. Run DemulShooter for this game:  
`DemulShooter.exe -target=konami -rom=le3`
    
4. Run the game  

### Controls :

<table>
  <tr>
    <td colspan="4" align="center"><b>Castlevania : The Arcade</b>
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
    <td align="center">Option</td>
    <td align="center">/</td>
  </tr>  
</table>

<table>
  <tr>
    <td colspan="2" align="center"><b>Keyboard</b>
  </tr>  
  <tr>
    <td align="center">P1 START</td>
    <td align="center"><kbd>1</kbd>
  </tr>  
  <tr>
    <td align="center">P2 START</td>
    <td align="center"><kbd>2</kbd>
  </tr> 
  <tr>
    <td align="center">TEST</td>
    <td align="center"><kbd>9</kbd>
  </tr>   
  <tr>
    <td align="center">SERVICE</td>
    <td align="center"><kbd>0</kbd>
  </tr>
  <td align="center">COIN</td>
    <td align="center"><kbd>5</kbd>
</table>

### Misc. Notes :
* You can set many options in the `setting.csv` file : resolution, fullscreen, region, level select, secret character, etc...  

* Other settings can be changed and saved from TEST menu (coin, language)
<br><br>
# Wartran Troopers

There is no DemulShooter support for inputs for now, only outputs are supported.

### Usage :

1. Unpack/configure the game with TeknoParrot

2. Run DemulShooter for this game:  
`DemulShooter.exe -target=konami -rom=wartran`
    
3. Run the game
