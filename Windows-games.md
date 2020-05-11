## Art Is Dead
### Usage :
#### To play Solo mode without crosshair:    
1. Run DemulShooter as needed:  
`DemulShooter.exe -target=windows -rom=artdead`

2. Run the game and go to "Options" and set "Lightgun" to be used.

#### To play Solo mode with crosshair:  
1. Do not run DemulShooter and run the game with "Mouse" to be used (default parameter).

#### To play 2P game with two Aimtraks:  
1. Run DemulShooter as needed:  
`DemulShooter.exe -target=windows -rom=artdead`

2. Run the game, select 2P mode and set both player to "LightGun".  
LightGun separation is effective only "in-stage", both player can control the cursors in menu screens with or without DemulShooter enabled, but you'll need a plugged mouse-alike device to do so.

### Controls :

<table>
  <tr>
    <td colspan="4" align="center"><b>Art Is Dead Controls</b>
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

### Misc. Notes :

* You will **NEED** a keyboard as the game asks for player names before you can start a game.  
* You will **NEED** a mouse to navigate and choose mini-game to play.  
* Don't bother with LightGun Calibration "Options" menu, it won't work as the game is waiting for old ActLabs CRT guns.

<br/><br/>

## Heavy Fire Afghanistan
This game is working well with a mouse but is natively not working with Aimtraks.  
Players 2,3 and 4 can only be played via a Gamepad, but If any Gamepad is detected by the game, this player **HAS TO** play (meaning you can’t play solo if you have a Gamepad plugged).   
Unfortunately, Aimtrak is detected as Gamepad as well, so 2 Aimtraks plugged would mean 4 players.  
To solve this, use the DemulShooter’s GUI to install the `dinput8.dll` that will block the game from discovering additional Gamepads. (see [Configuration wiki page](./configuration))
This will also install the needed `xinput1_3.dll` in the game’s folder in order to be able to simulate a Gamepad for Player2.  

For all the reasons above, there are 2 commands available to run the game with DemulShooter : one for single player and another one for 2 players mode.  
As there are 2 releases of this game available so far (SKIDROW and Steam), this makes a total of 4 different commands in DemulShooter just for this game.  

Obviously, DemulShooter will not work for this game with any Xinput device (TouchMote, etc…..)

### Usage :

1. Unplug every Gamepad you might have on your computer (except Aimtraks)

2. Use DemulShoter GUI to set the game’s folder and install needed dlls (see [Configuration wiki page](./configuration))

3. By using the GUI you can also know the version of your release and the command line to use

4. Run DemulShooter **FIRST** ! This is very important as a file has to be modified for 1P/2P before the game starts  
   * For a single player mode :   
   `DemulShooter.exe -target=windows -rom=hfa`  
   `DemulShooter.exe -target=windows -rom=hfa_s`

   * For dual player mode :  
   `DemulShooter.exe -target=windows -rom=hfa2p`  
   `DemulShooter.exe -target=windows -rom=hfa2p_s`

5. Then run the game

6. At the profile selection screen, you can use Up/Down arrows from the Keyboard to select P2 profile

### Controls : 
They are very specific for this game, which was meant to be played with Mouse+Keyboard :

Trigger = Aimtrak Left Click  
Reload = Aimtrak Right Click  
P1 Grenade/Cannon = Keyboard Key [G]  
P2 Grenade/Cannon = Keyboard Key [Y]  
To use Left/Bottom/Right cover : Aim to the left/bottom/right side of the screen and press Aimtrak Middle Click  
You have to be aiming at the border BEFORE pressing the button. You can still shoot, rlease button to uncover.  
[A], [S], [D] QTE buttons are the same as Left/Bottom/Right cover but only P1 can do it  
[W] QTE button = Aim to the top side of the screen and press Aimtrak Middle Click (only P1)  
[SPACE] QTE button = Aim to center of the screen and press Aimtrak Middle Click (only P1)  

### Misc. Notes :
* Local coop mode is available (up to 4 players), but only 2 players will work with DemulShooter.  
* You can enlarge or shrink the valid border-screen-zone in which you have to aim to cover in the GUI  
This is the “Cover Mode Sensibility” : the more you put it to the right, the larger the zone will be

<br/><br/>

## Heavy Fire Shattered Spear
This game is working well with a mouse but is natively not working with Aimtraks.  
Players 2,3 and 4 can only be played via a Gamepad, but If any Gamepad is detected by the game, this player **HAS TO** play (meaning you can’t play solo if you have a Gamepad plugged).   
Unfortunately, Aimtrak is detected as Gamepad as well, so 2 Aimtraks plugged would mean 4 players.  
To solve this, use the DemulShooter’s GUI to install the `dinput8.dll` that will block the game from discovering additional Gamepads. (see [Configuration wiki page](./configuration))
This will also install the needed `xinput1_3.dll` in the game’s folder in order to be able to simulate a Gamepad for Player2.

For all the reasons above, there are 2 commands available to run the game with DemulShooter : one for single player and another one for 2 players mode.  
As there are 2 releases of this game available so far (SKIDROW and Steam), this makes a total of 4 different commands in DemulShooter just for this game.  

Obviously, DemulShooter will not work for this game with any Xinput device (TouchMote, etc…..)

### Usage :

1. Unplug every Gamepad you might have on your computer (except Aimtraks)

2. Use DemulShoter GUI to set the game’s folder and install needed dlls (see [Configuration wiki page](./configuration))

3. By using the GUI you can also know the version of your release and the command line to use

4. DemulShooter **FIRST** ! This is very important as a file has to be modified for 1P/2P before the game starts
   * For a single player mode :  
   `DemulShooter.exe -target=windows -rom=hfss`  
   `DemulShooter.exe -target=windows -rom=hfss_s`  

   * For dual player mode :  
   `DemulShooter.exe -target=windows -rom=hfss2p`  
   `DemulShooter.exe -target=windows -rom=hfss2p_s`  

5. Then run the game

6. At the profile selection screen, you can use Up/Down arrows from the Keyboard to select P2 profile

### Controls : 
They are very specific for this game, which was meant to be played with Mouse+Keyboard :

Trigger = Aimtrak Left Click  
Reload = Aimtrak Right Click  
P1 Grenade/Cannon = Keyboard Key [G]  
P2 Grenade/Cannon = Keyboard Key [Y]  
To use Left/Bottom/Right cover : Aim to the left/bottom/right side of the screen and press Aimtrak Middle Click  
You have to be aiming at the border BEFORE pressing the button. You can still shoot, rlease button to uncover.  
[A], [S], [D] QTE buttons are the same as Left/Bottom/Right cover but only P1 can do it  
[W] QTE button = Aim to the top side of the screen and press Aimtrak Middle Click (only P1)  
[SPACE] QTE button = Aim to center of the screen and press Aimtrak Middle Click (only P1)  

### Misc. Notes:

* Local coop mode is available (up to 4 players), but only 2 players will work with DemulShooter.  
* You can enlarge or shrink the valid border-screen-zone in which you have to aim to cover in the GUI  
This is the “Cover Mode Sensibility” : the more you put it to the right, the larger the zone will be

<br/><br/>

## Reload
This game is working well with a mouse but is natively not working with Aimtraks.  
Even if there is a multiplayer mode, it is a turn-per-turn based mode so only 1 lightgun/device is needed.  
DemulShooter support for this game is just to make it playable solo/multi with Aimtraks or Xinput devices  

### Usage :
1. Install the game and run it

2. Go to the settings menu and set the game’s resolution so that it fits to your full screen’s resolution.  
(Not needed if you play on Windowed mode)

3. Run DemulShooter for this game :  
`DemulShooter.exe -target=windows -rom=reload`

### Controls :

<table>
  <tr>
    <td colspan="4" align="center"><b>Reload Controls</b>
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
    <td align="center">Hold Breath</td>
    <td align="center">/</td>
  </tr>  
</table>

<br/><br/>

## House of The Dead II
### Usage :

1. Install the game, and run the config application (`Config.exe`) and set both players controls to Keyboard. Keys seem to be hardcoded :  
P1 Start = ENTER  
P1 Trigger = R.SHIFT  
P1 Reload = R.CTRL  
P2 Start = TAB  
P2 Trigger = L.SHIFT  
P2 Reload = L.CTRL

2. Run the game

3. Run DemulShooter for this game:  
`DemulShooter.exe -target=windows -rom=hod2pc`

### Controls :

<table>
  <tr>
    <td colspan="4" align="center"><b>House Of The Dead II Controls</b>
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
    <td align="center">Reload</td>
    <td align="center">Reload</td>
  </tr>  
</table>

### Misc. Notes :
* DemulShooter adds one hardcoded key to insert Coins : Keyboard Key [5]

<br/><br/>

## House of The Dead III
Controls for Aimtrak are :  
* Left click     =     Shoot
* Right click     =     Reload
* Middle click     =     Left / Right (for when the game is asking you to choose a path)

### Usage :
1. Install the game

2. Launch the config window (`hod3launch.exe`) and set both players controls to keyboard.  
Keys can be changed as needed, as I read chosen values directly into Windows Registry to send needed key codes.
To avoid any trouble, it's better to choose keys that may not be inverted between AZERTY/QWERTY layouts  
In case the registry cannot be read, DemulShooter will use a default configuration so if you're in trouble please set HOD3 keys to (for an AZERTY keyboard) :  
P1 Trigger = X  
P1 Reload = Z  
P1 Right = D  
P1 Left = G    
P2 Trigger = N  
P2 Reload = B  
P2 Right = L  
P2 Left = J    

3. Run the game

4. Run DemulShooter for this game:  
`DemulShooter.exe -target=windows -rom=hod3pc`

### Controls :

<table>
  <tr>
    <td colspan="4" align="center"><b>House Of The Dead II Controls</b>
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
    <td align="center">Path Select*</td>
    <td align="center">Reload</td>
  </tr>  
</table>
_* Used to send "left" or "right" keyboard keys to choose  path in levels.  _
  _Alternate between "left" and "right" at each button press. Can be replaced by keyboard or any other input._

### Misc. Notes:

* To run directly the game and  bypass the launcher screen, you have to set a register value before running the main `hod3pc.exe`. It can be done with an Autohotkey script for example : 

`----- AHK script -----`  
`RegWrite, REG_DWORD, HKEY_LOCAL_MACHINE, SOFTWARE\Wow6432Node\SEGA\hod3\Settings, Played, 1`   
`Run, C:\Program Files (x86)\SEGA\THE HOUSE OF THE DEAD3_EU\exe\hod3pc.exe`   
`----------------------`  

* I made a No-Crosshair patch, it is available here : http://forum.arcadecontrols.com/index.php?topic=149714.0  
Just overwrite the `SPR.AFS` original file which is located on the "fs" folder inside game install folder (for me it's `C:\Program Files (x86)\SEGA\THE HOUSE OF THE DEAD3_EU\fs\SPR.AFS`)

* By default, the game automatically reload your gun when you shoot your last bullet.  
To make it behave like a real arcade game, use the `-noautoreload` option : once your clip is empty, you'll have to use the reload button.

* By default, guns are displayed and moving during gameplay.  
To hide them like it is in the arcade game, use the `-noguns` option in the command line

* DemulShooter adds one hardcoded key to insert Coins : Keyboard Key [5]  
Please make sure you don’t choose this key for anything else in the game’s keyboard configuration..

<br/><br/>

## House of The Dead : Overkill
This game can be played in Typing of the dead : Overkill  
Use demulshooter only to be able to add Credits with the keyboard key [5]  
To be able tu play with credit, you first have to finish the campaign and unlock Director's Cut mode