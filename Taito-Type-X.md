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

* For now there’s no fullscreen hack or anything like that. Just play it like a beta release.
* Screen is black during cinematics: that’s normal ! On the arcade machine, elevator doors are closed and cinematics are playing in another monitor which is not shown here on the single-windowed-mode
* You can map keyboard keys in Jconfig then use AHK to bind your devices/buttons afterward, or if it’s beeing recognized by Jconfig as a gamepad, you can directly bind your gamepad’s button.  
You can set  TRIGGER, OFFSCREEN and GUN BUTTON but they will no longer work with DemulShooter.

<br/><br/>

## Gaia Attack 4

### Usage :
1. Unzip the game and make sure it’s working correctly (audio & video codecs)

2. In the MINIGUN.INI make sure you have :  
`JVSENABLE 0`  
`GUNENABLE 0`  

3. Run DemulShooter for this game :  
`DemulShooter.exe -target=ttx -rom=gattack4`

2. Just run game.exe and play, no need for calibration.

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

<br/><br/>

## Haunted Museum 2
There are 2 available dumps of this game, one was a Taito game and the other (Fright Fear Land) was a Global VR game.  
You can find on the DemulShooter’s thread (http://forum.arcadecontrols.com/index.php/topic,149714.0.html) a link to a patching  utility for FFL/HauntedMuseum 2...use it to open the `game.exe` file and know which version you have.

### Usage :

1. Run DemulShooter for this game :  
`DemulShooter.exe -target=ttx -rom=hmuseum2`

2. If you want to make the game harder (funnier ?) you can run it like this instead :  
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

## Gundam : Spirit of Zeon
All information regarding the correct installation of the game will be found here : 
http://www.emuline.org/topic/818-gundam-zion-taito-typex-released/

### Usage :

1. Install the game and make sure it's working correctly.  
If you want to play with the Dual Screen modified exe, you need to use the Game Loader All RH launcher.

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
    <td colspan="3" align="center"><b>OUT OF SCREEN</b></td>
    <td colspan="3" align="center"><b>ON SCREEN</b></td>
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

### Misc. Notes:

* If you run the original exe you'll see that I remapped mouse buttons controls. This is on purpose :  
right-click was originally used to switch to bazooka but on most configuration, right-click on Aimtrak is set to
off-screen trigger, making the change of weapon impossible...
* I couldn't make the "axe hit" work (simultaneous buttons push in Arcade) with DemulShooter

<br/><br/>

## Haunted Museum

### Usage :

1. Run DemulShooter for this game:  
`DemulShooter.exe -target=ttx -rom=hmuseum`

2. Just run game.exe and play, no need for calibration.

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
There are 2 available dumps of this game, one was a Taito game and the other (Fright Fear Land) was a Global VR game.  
You can find on the DemulShooter’s thread (http://forum.arcadecontrols.com/index.php/topic,149714.0.html) a link to a patching  utility for FFL/HauntedMuseum 2...use it to open the `game.exe` file and know which version you have.

### Usage :

1. Run DemulShooter for this game :  
`DemulShooter.exe -target=ttx -rom=hmuseum2`

2. If you want to make the game harder (funnier ?) you can run it like this instead :  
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
Please use this link to download and install it : 
http://assemblergames.com/l/threads/pc-silent-hill-the-arcade-playable-on-windows-tutorial.50161/

There are 2 .exe available too : `KSHA.exe` and `KSHA_no_cursor.exe`, but only `KSHA_no_cursor.exe` is compatible with DemulShooter.

### Usage :

1. Donwload and install (might be the hardest part !)

2. You'll find in the game folder a config.bat script to set game keys, but not for Player2. So use DemulShoter GUI to set both players controls (see Section III).

3.  Run DemulShooter for this game:  
`DemulShooter.exe -target=ttx -rom=sha`

4. Then you'll have 2 ways to run the game : 
   * Run `KSHA_no_cursor.exe` and that's all
   * Use the loader `Game Loader All RH.exe` to run the game with enhanced graphics but in that case you will have to  
 uncheck "enable hotkeys" : it uses right click to pause the game so each time you'll reload manually it will stop the game.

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

* Left-click will send Trigger keys to the game, right-click will reload  
* Aim is totally off in the **SERVICE** menu for gun calibration, don't use it !  
* Some versions of `Game Loader All RH.exe` are not executing the good Silent Hill exe  
* `Game Loader All RH.exe` adds his  own crosshair cursor, to make it disappear and play as in Arcade, just create a totally transparent cursor and overwrite the `CrossHair.cur` file in the sv subdirectory