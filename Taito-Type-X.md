**Important Note :**  
You may encounter different version of these games, some as standalone, and some with Jconfig.  
All these different releases are working with DemulShooter.


## Block King Ball Shooter
This game is not a real lightgun game, but a tactile screen hardware and balls to send on it.  
There are no difference between different players (score, life, etc....) so you can play up to 4 players coop with DemulShooter.  

### Usage :

1. Unpack the game and run the Jconfig.exe

2. Set your Start, Service, and other buttons as needed in Jconfig. DemulShooter will handle the Trigger button so you can leave it empty. 

3. Go to JConfig “Settings” and make sure “Mouse Active” is unchecked.  
This does not prevent DemulShooter to work but if the mouse is active it will stay captured in the window and it may be disturbing later if some kind of wrapping/full-screen program is created.  
This is my preference but it’s optionnal...

4. Run DemulShooter for this game:  
`DemulShooter.exe -target=ttx -rom=bkbs`
    
7. Play the game, no need for calibration

### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Block King Ball Shooter</b>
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

<br/><br/> 

## Elevator Action Death Parade
This game is meant to run on a dual screen setup, with both of them set as 1280x720 portrait mode.

So for obvious reasons, DemulShooter will only support the windowed-single-display mode you can obtain by using the Jconfig utility in the package.

### Usage :

1. Unpack the game and run the JconfigEA.exe

2. Go to “Settings” and make sure “Mouse Active” is unchecked.  
This does not prevent DemulShooter to work but if the mouse is active it will stay captured in the window and it may be disturbing later if some kind of wrapping/full-screen program is created.  
This is my preference but it’s optionnal...

3. You can change the game’s language/audio by choosing the region

4. Back to JconfigEA main screen, check Direct3D9 Wrapper and DX Window Mode

5. Set the needed keys (Start, Coin, Exit, etc….) :  
    Both player’s TRIGGER, OFFSCREEN and GUN BUTTON are not needed  
    SELECT key is needed to close doors in game and skip cinematics

6. Run DemulShooter for this game:  
`DemulShooter.exe -target=ttx -rom=eadp`
    
7. Play the game, no need for calibration

### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Elevator Action: Death Parade Controls</b>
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
    <td align="center">Gun Button</td>
    <td align="center">Reload</td>
  </tr>  
</table>

### Misc. Notes:  
* Screen is black during cinematics: that’s normal ! On the arcade machine, elevator doors are closed and cinematics are playing in another monitor which is not shown here on the single-windowed-mode 
* You can map keyboard keys in Jconfig then use AHK to bind your devices/buttons afterward, or if it’s beeing recognized by Jconfig as a gamepad, you can directly bind your gamepad’s button.  
You can set  TRIGGER, OFFSCREEN and GUN BUTTON but they will no longer work with DemulShooter.   
* You can enable Fullscreen support (may be possible or not according to your screen specs) by doing the following :    
  - At Step 4, uncheck Dx Window Mode in Jconfig  
  - Use DgVoodoo with the following setting in "Appearance" : Full Screen / Stretched, keep aspect ratio  
  - You'll have to go to the game's TEST menu and run a gun calibration to set the aim correctly 
 
<br/><br/> 

## Gaia Attack 4

### Usage :
1. Unzip the game and make sure it’s working correctly (audio & video codecs)

2. Open the game `MINIGUN.INI` file make sure you have :  
`JVSENABLE 0`  
`GUNENABLE 0`  

3. If using JConfig version of the game, make sure this line is removed from the `MINIGUN.INI` file:  
`GUN_NUM_FAKE		0` 

4. Run DemulShooter for this game :  
`DemulShooter.exe -target=ttx -rom=gattack4`

5. Just run game.exe and play, no need for calibration.

### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Gaia Attack 4</b>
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
    <td align="center"><kbd>3</kbd></td>
    <td colspan="3" align="center">P3 START</td>
  </tr>
  <tr>
    <td align="center"><kbd>4</kbd></td>
    <td colspan="3" align="center">P4 START</td>
  </tr>
  <tr>
    <td align="center"><kbd>S</kbd></td>
    <td colspan="3" align="center">SERVICE / COIN</td>
  </tr> 
  <tr>
    <td align="center"><kbd>ESC</kbd></td>
    <td colspan="3" align="center">TEST</td>
  </tr>
</table>

<br/><br/> 

## Gundam : Spirit of Zeon

### Usage :

1. Install the game and make sure it's working correctly.  
If you want to play with the Dual Screen modified exe, you'll have to add the following custom resolution to your computer : 1280x480  

2. If you want to play like the arcade game (you're hiding when the gun is pointed out of the screen), jump to step 3.  
Overwise, if you want to use a pedal system to hide (like Time Crisis series), run the GUI window of DemulShooter and activate the pedal mode in the Gundam tab. You can choose a keyboard key for the pedal.  If you're using an arcade panel or a joystick, you can simulate later the selected pedal key with AutoHotkey

3. Run DemulShooter for this game, according to the version you're playing (Single Screen / Dual Screen):  
`DemulShooter.exe -target=ttx -rom=gsoz`  
    or  
`DemulShooter.exe -target=ttx -rom=gsoz2p`  

4. Play the game, no need for calibration

### Controls:
<table>
  <tr>
    <td colspan="7" align="center"><b>Gundam: S.O.Z Controls</b></td>
  </tr>
  <tr>
    <td></td>
    <td colspan="3" align="center"><b>ON SCREEN</b></td>
    <td colspan="3" align="center"><b>OUT OF SCREEN</b></td>
  </tr>
  <tr>
    <td><b>Mouse Button</td>
    <td align="center"><b>Left</b></td>
    <td align="center"><b>Middle</b></td>
    <td align="center"><b>Right</b></td>
    <td align="center"><b>Left</b></td>
    <td align="center"><b>Middle</b></td>
    <td align="center"><b>Right</b></td>
  </tr> 
  <tr>
    <td><b>Action</b></td>
    <td align="center">Trigger</td>
    <td align="center">Bazooka</td>
    <td align="center">/</td>
    <td align="center">Launch Mine</td>
    <td align="center">Take Mine</td>
    <td align="center">Launch Mine</td>
  </tr>  
</table>

<table>
  <tr>
    <td align="center"><b>Keyboard Button</b></td>
    <td colspan="3" align="center"><b>Action</b></td>
  </tr>  
  <tr>
    <td align="center"><kbd>F2</kbd></td>
    <td colspan="3" align="center">TEST</td>
  </tr>  
  <tr>
    <td align="center"><kbd>F7</kbd></td>
    <td colspan="3" align="center">SERVICE</td>
  </tr> 
  <tr>
    <td align="center"><kbd>5</kbd></td>
    <td colspan="3" align="center">COIN</td>
  </tr>
</table>

### Misc. Notes:

* If you run the original exe you'll see that I remapped mouse buttons controls. This is on purpose :  
right-click was originally used to switch to bazooka but on most configuration, right-click on Aimtrak is set to
off-screen trigger, making the change of weapon impossible...

<br/><br/>

## Haunted Museum

### Usage :

1. Open the game MUSEUM.INI file make sure you have :  
`JVSENABLE 0`  
`GUNENABLE 0`  

2. Run DemulShooter for this game:  
`DemulShooter.exe -target=ttx -rom=hmuseum`

3. Just run game.exe and play, no need for calibration.

### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Haunted Museum Controls</b>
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

<br/><br/>

## Haunted Museum 2
There are 2 different versions available of this game : 
- One was a Taito game (Haunted Museum 2) 
- The other one was a Global VR game (Fright Fear Land)  
  
Here's a link to a patching  utility for FFL/HauntedMuseum 2 : use it to open the `game.exe` file and know which version you have :  
[FFL+HM2_NoCrosshair_Patcher](https://github.com/argonlefou/FearLand_NoCrosshair_Patcher/releases)
  
This part of the Wiki is focusing with Taito Type X version (Haunted Museum. A few different binaries are available and supported :  
<table>
  <tr>
    <td colspan="4" align="center"><b>Haunted Museum 2 binaries</b>
  </tr>  
  <tr>
    <td align="center"><b>Game version</b></td>
    <td align="center"><b>Binary name</b></td>
    <td align="center"><b>MD5 Checksum</b></td>
    <td align="center"><b>No Crosshair patch compatible</b></td>
  </tr>  
  <tr>
    <td align="center">v1.01 JPN - Dump #1</td>
    <td align="center">game.exe</td>
    <td align="center">ede2a10fe37221d3994f31553b3a4ef5</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
  <tr>
    <td align="center">v1.01 JPN - Dump #2</td>
    <td align="center">game.exe</td>
    <td align="center">fb493eda4cbc8a0866fa733fb784f0e5</td>
    <td align="center">:x:</td>
  </tr>
  <tr>
    <td align="center">Jconfig 1.6, v1.00 BGR</td>
    <td align="center">game_v1.00_BGR.exe</td>
    <td align="center">9b5567bda69941923feb3f2e05619c68</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
  <tr>
    <td align="center">Jconfig 1.6, v1.01 JPN Dump #1</td>
    <td align="center">game_v1.01_JPN.exe</td>
    <td align="center">264d671b83282a09701b27f2249c5d0d</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
  <tr>
    <td align="center">Jconfig 1.6, v1.01 JPN Dump #2</td>
    <td align="center">game_v1.01_JPN_v2.exe</td>
    <td align="center">0e8f49eb448ff7c9bd448940a53ac16a</td>
    <td align="center">:x:</td>
  </tr>   
</table>  

**The game binary must be named to `game.exe` for DemulShooter to be able to hook it !**


### Usage :

1. Open the game HAUNTED2.INI file and make sure you have :  
`JVSENABLE 0`  
`GUNENABLE 0`  

2. Run DemulShooter for this game :  
`DemulShooter.exe -target=ttx -rom=hmuseum2`

3. If you want to make the game harder (funnier ?) you can run it like this instead :  
`DemulShooter.exe -target=ttx -rom=hmuseum2 -hardffl`  
With the -hardffl option, you'll play by default with the rifle pistol and pressing the change weapon button will make you use the machinegun

3. Run the game and play, no need for calibration.

### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Haunted Museum 2 Controls</b>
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
</table>

<br/><br/>

## Music Gun Gun! 2

### Usage :

1. Get the game, run the JConfigMG2.exe  
You can uncheck mouse support, and if you want you can set Start, Service, Enter etc...keys to keyboard or Aimtrak Joy buttons directly

2. Run DemulShooter for this game:  
`DemulShooter.exe -target=ttx -rom=mgungun2`

3. Just run `game.exe` and play, no need for calibration.  
If the game is asking for calibration on 1st start, just press ENTER button to skip

### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Music Gun Gun! 2 Controls</b>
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
    <td align="center">Out of screen shot</td>
  </tr>  
</table>

### Misc. Notes:

* Code and cheats : http://groovecoaster.wikia.com/wiki/Music_GunGun_2

<br/><br/>

## Silent Hill : The Arcade
There are 2 .exe available : `KSHA.exe` and `KSHA_no_cursor.exe`, but only `KSHA_no_cursor.exe` is compatible with DemulShooter.

### Usage :

1. Donwload and install (might be the hardest part !)

2. You'll find in the game folder a config.bat script to set game keys, but not for Player2. So use DemulShoter GUI to set both players controls (see [DemulShooter Configuration](https://github.com/argonlefou/DemulShooter/wiki/Configuration)).

3.  Run DemulShooter for this game:  
`DemulShooter.exe -target=ttx -rom=sha`

4. Run `KSHA_no_cursor.exe`

5. Just play the game WITHOUT doing any calibration, aim is completely off in **SERVICE** menu but will work as expected in game.

### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Silent Hill: The Arcade Controls</b>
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
* Aim is totally off in the **SERVICE** menu for gun calibration, don't use it !  
