## Aliens : Extermination (dehasped release)
This release (`aliens dehasped.exe`) can be run directly without the need of a VM (even on x64 Windows version)

### Usage :

1. Copy the game to the C:\ root folder

2. Run DemulShooter like this:  
`DemulShooter.exe -target=globalvr -rom=aliens`

3. Run `aliens dehasped.exe` to start the game

4. The first time you play the game, you need to run a gun calibration for each player.
Enter the `TEST` menu, go to `SYSTEM TESTS MENU` > `GUN TEST & CALIBRATE` and follow the procedure (Make sure that `LEFT` and `UP` values are set to `0`, and `RIGHT` and `DOWN` to `65535`

### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Aliens: Extermination Controls</b>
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
    <td align="center">Grenade</td>
    <td align="center">FlameThrower</td>
  </tr>  
</table>

### Misc.Notes:  

* Default keyboard keys are :  
`[1]` START 1  
`[2]` START 2  
`[5]` TEST  
`[6]` SELECT  
`[9]` VOLUME UP (Move up in TEST menu)  
`[0]` VOLUME DOWN (Move down in TEST menu)   
`[LSHIFT]` COIN  
`[LCTRL]` COIN  

* If you're using a tool like ReShade to unstretch full screen and force a 4/3 display ratio, youmay want to do a new calibration with the following Min and Max values for X axis : [8623, 56911] (intead of [0, 65535]).  

* The exe name is important, it **HAS TO BE** `aliens dehasped.exe` for DemulShooter to be able to find the process and hook it.

<br/><br/>

## Far Cry : Paradise
There is no DemulShooter support for inputs, only outputs are supported and working with Teknoparrot.  

### Usage :

1. Unpack/configure the game TeknoParrot

2. Run DemulShooter for this game:  
`DemulShooter.exe -target=globalvr -rom=farcry`
    
7. Play the game


### Notes:  
  
Custom Recoil output sounds like "weird" as it's firing on a non-constant rythm :  
- Original Motor output is triggered that same way (it was controlling a rumble motor so I guess they had no need to synch solenoid)  
- Bullets triggered in game are also synched on this weird-non-constant rate so there is no way to do better... 

<br/><br/>

## Fright Fear Land
This is the same game than Taito Type X → Haunted Museum 2  
[See that game's wiki page](./Taito-Type-X#haunted-museum-2) for detailed informations.

DemulShooter commands for this game :  
`DemulShooter.exe -target=globalvr -rom=fearland`  
or  
`DemulShooter.exe -target=globalvr -rom=fearland -hardffl`  

### Controls:

<table>
  <tr>
    <td colspan="4" align="center"><b>Aliens: Extermination Controls</b>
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
