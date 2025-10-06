

## TeknoParrot

TeknoParrot has built-in inputs for RPCS3, only use DemulShooter to get Outputs.  

Use the following set of commands to make it work :  

| Game        | Command| 
| -------------   |-------------       |
|Dark Escape 4D|`DemulShooterX64.exe -target=rpcs3 -rom=de4d -pname=rpcs3.exe` -noinput|  
|Deadstorm Pirates|`DemulShooterX64.exe -target=rpcs3 -rom=deadstorm -pname=rpcs3.exe` -noinput|  
|Razing Storm|`DemulShooterX64.exe -target=rpcs3 -rom=razstorm -pname=rpcs3.exe` -noinput|  
|Sailor Zombies|`DemulShooterX64.exe -target=rpcs3 -rom=deadstorm -pname=rpcs3.exe` -noinput|   



## RPCS3 Standalone
System 357 is emulated by a specific build of RPCS3 emulator.  
The latest compatible version is `rpcs3-gun.exe` 0.0.27-local_build Alpha.   
### Usage (for each game, as every game need it's own folder/emulator) :

1. Set up your game and RPCS3.  
**NO HELP WILL BE PROVIDED HERE ABOUT THAT POINT !**

2. Run the game once, and let the emulator create the PPU Cache for the game. Close the game when it's done.

3. Run `DemulShooter_GUI.exe`, select `System 357` page in the menu and click the desired button to patch the game.  
You'll need to point to the emulator main folder.

4. On the same `DemulShooter_GUI.exe` page, set the needed emulator's Buttons

6. Run the game by using `rpcs3-gun.exe`. It's better to wait for the game to have started completely before running DemulShooter 

5. Run DemulShooterX64 for for the wanted rom. For example :  
`DemulShooterX64.exe -target=rpcs3 -rom=de4d`  
No calibration is needed.



### Controls :

<table>
  <tr>
    <td colspan="4" align="center"><b>Model2 Controls</b>
  </tr>  
  <tr>
    <td align="center"><b>ROM</b></td>
    <td align="center"><b>LEFT CLIK</b></td>
    <td align="center"><b>MIDDLE CLICK</b></td>
    <td align="center"><b>RIGHT CLICK</b></td>
  </tr>  
  <tr>
    <td>de4d</td>
    <td align="center">Trigger Left</td>
    <td align="center">Trigger Right</td>
    <td align="center">/</td>
  </tr>  
  <tr>
    <td>deadstorm</td>
    <td align="center">Trigger Left</td>
    <td align="center">Trigger Right</td>
    <td align="center">/</td>
  </tr>
  <tr>
    <td>sailorz</td>
    <td align="center">Trigger Left</td>
    <td align="center">Trigger Right</td>
    <td align="center">/</td>
  </tr>  
</table>

### Misc. Notes :

* Patching the PPU Cache simply blocks the game from receivng original RPCS3 inputs data so that DemulShooter can inject it's own.  
To revert back to the original game, simply remove/recreate PPU cache

* Running DemulShooter **_before_** starting Dead Storm Pirate will cause it to hang on a black screen. Other games will work whether DemulShooter is started after or before

