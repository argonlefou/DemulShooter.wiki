**Input support for Teknoparrot is now deprecated, as they added their own internal RawInput handling for multiples devices.**

**DemulShooter can still be used to get game outputs without messing with Teknoparrot inputs by using the `-noinput` option :**  
`DemulShooter.exe -target=lindbergh -rom=hotd4 -noinput` 
<br>  
 
# 


DemulShooter's input hack can still be used with older version of TeknoParrot, and maybe latest version also. But there is no plan to update it to follow newest releases if inputs are not working anymore

### Usage :

1. Get TeknoParrot loader, run TeknoParrotUi.exe and add games to library

2. For each game, go to **GAME SETTINGS** and uncheck `General - UseMouseForGun`  

3. For HOTD4 you also will have to check `General - OffScreenReloadHack`

4. For each game, go to **CONTROLLER SETUP** and can set Keyboard keys for Start/Service/Test/Coin or other extra buttons as you want

5. Run DemulShooter for this system, for example:  
`DemulShooter.exe -target=lindbergh -rom=hotd4`

6. Run the game via `TeknoParrotUi.exe`, or directly with a command line  

### Controls :
<table>
  <tr>
    <td colspan="4" align="center"><b>Lindbergh Controls</b>
  </tr>  
  <tr>
    <td align="center"><b>ROM</b></td>
    <td align="center"><b>LEFT CLIK</b></td>
    <td align="center"><b>MIDDLE CLICK</b></td>
    <td align="center"><b>RIGHT CLICK</b></td>
  </tr>  
  <tr>
    <td>2spicy</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">/</td>
  </tr>  
  <tr>
    <td>hotd4</td>
    <td align="center">Trigger</td>
    <td align="center">Grenade</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>jpark</td>
    <td align="center">/</td>
    <td align="center">/</td>
    <td align="center">/</td>
  </tr>
  <tr>
    <td>lgj</td>
    <td align="center">Trigger</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
  </tr> 
  <tr>
    <td>lgjsp</td>
    <td align="center">Trigger</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
  </tr>  
  <tr>
    <td>rambo</td>
    <td align="center">Trigger</td>
    <td align="center">Rage</td>
    <td align="center">Reload</td>
  </tr>  
</table>

### Misc. Notes :
* If you check "use mouse for gun games" in teknoparrot, START, SERVICE and TEST buttons will be forced to your mouse clicks and whatever controls you choosed in the game's menu will not be used

* Autofire will not work for 2Spicy bevause of Demulshooter, and you won't be able to shoot if you choose to play with the character handling the automatic gun (all others are OK)
<br><br>
# Jurassic Park
 
No input support for this game, only outputs are available.    

### Usage :

1. Run DemulShooter for this game:  
`DemulShooter.exe -target=lindbergh -rom=jpark`
    
3. Run the game  



### Misc. Notes :
* To get Lamps outputs, make sure to enable them in the game TEST menu : set `System Adjustments` -> `Cabinet lights` to `ON`  
* Gun 3D models can be removed from screen by setting `Game Adjustments` -> `Enable Weapons Model` to `OFF` int the game TEST menu.
* To remove reticle and laser sight, use the `-nocrosshair` option in DemulShooter command line.
<br><br>