**Input support for Teknoparrot is now deprecated, as they added their own internal RawInput handling for multiples devices.**

**DemulShooter can still be used to get game outputs without messing with Teknoparrot inputs by using the `-noinput` option :**  
`DemulShooter.exe -target=lindbergh -rom=hotd4 -noinput` 
<br>  
 
# 

## For Linux Loader:  
Download the loader from [Github](https://github.com/lindbergh-loader/linuxloader) and install your games.  
For controls, setup generic control keys (Service, Coin, Start, etc..) within the mulator config file, DemulShooter will handle the gun inputs (axis, buttons).  
`LinuxLoader.exe` is now the default target DemulShooter will look after to hook to.  
<br>
Add the `-noinput` option in DemulShooter command to keep the loader input system untouched, and only fetch outputs with DemulShooter. 

## For TeknoParrot:  
Same as above, except that the following option has to be added in DemulShooter command : `-pname=BudgieLoader.exe`

## Games
### 2 Spicy:
Using middle click by pointing the gun to the left half of the screen will activate the LEFT PEDAL  
Using middle click by pointing the gun to the r ighthalf of the screen will activate the RIGHT PEDAL  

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
    <td align="center">Left/Right Pedal</td>
    <td align="center">Reload</td>
  </tr> 
</table>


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
    <td>gsevo</td>
    <td align="center">/</td>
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
