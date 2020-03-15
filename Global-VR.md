## Aliens : Extermination (dongle protected release)
This game must be run in a WindowsXP Virtual Machine (I'll call it "VM" from now).  
A pre-pack VirtualBox image was released, and I modified it to add Aimtrak utility and DemulShooter in it.  
Please use this link to find it and for any support concerning installation of the game :
http://www.emuline.org/topic/778-aliens-extermination-working

The game itself  might work on a 32bits Windows7 too but I can’t confirm myself.  
What I can confirm though, is that the dongle emulation won’t work with 64bits Windows

### Usage :

1. Install the VM and set up the game.

2. To make Aimtraks work inside the VM, you have to activate USB bridging from host to the VM.  
    Boot the VM and run the Aimtrak utility to see if your Aimtraks are recognized under the VM

3. Within the VM, run DemulShooter GUI to set your devices

4. Run DemulShooter like this:  
`DemulShooter.exe -target=globalvr -rom=alienshasp`

5. Run `abhrelease.exe` to start the game

6. The first time you play the game, you need to run a gun calibration for each player.
Enter the `TEST` menu, go to `SYSTEM TESTS MENU` > `GUN TEST & CALIBRATE` and follow the procedure (Make sure that `LEFT` and `UP` values are set to `0`, and `RIGHT` and `DOWN` to `65535`

According to the VirtualBox image you got, you may have some pre-made scripts on the desktop to run the game directly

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
    <td align="center">Shoot</td>
    <td align="center">Grenade</td>
    <td align="center">FlameThrower</td>
  </tr>  
</table>

### Misc. Notes:
* Default keyboard keys are :  
`[1]` START 1  
`[2]` START 2  
`[5]` TEST  
`[6]` SELECT  
`[9]` VOLUME UP (Move up in TEST menu)  
`[0]` VOLUME DOWN (Move down in TEST menu)  

* All actions must be done in the VM, not with the DemulShooter on your hosting system
* Please use google for any help regarding VirtualBox configuration and USB bridging

<br/><br/>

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
    <td align="center">Shoot</td>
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

* The exe name is important, it **HAS TO BE** `aliens dehasped.exe` for DemulShooter to be able to find the process and hook it.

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
