If you checked the option to use outputs from games (See the [Configuration wiki page](./Configuration) for details), DemulShooter will retrieve and send out the game outputs status in order to command various lamp, motors, recoils etc....  

To do so, DemulShooter will behave just like MAME and data can be used to control LEDs/Motors thanks to one of the following software (please contact me if some are missing from the list) :    
* [Mame Hooker](http://dragonking.arcadecontrols.com/static.php?page=aboutmamehooker)
* [QMameHook](https://github.com/SeongGino/QMamehook)
* [Hook of the Reaper](https://hotr.6bolt.com/)
* [OutputHooker](https://github.com/PolybiusExtreme/OutputHooker)
  
N.B: This wiki will not cover how to use and configure those programs.  
Tutorials are already available for [Mame Hooker](http://dragonking.arcadecontrols.com/static.php?page=mhtutorials) and [Hook of the Reaper](https://hotr.6bolt.com/pmwiki.php/Tutorial/Tutorial)
<br><br>
## Enabling Outputs  
Run DemulShooter_GUI.exe to be able to enable Outputs.  
You will be able (for supported games) to get 2 types of outputs :
* original/genuine outputs status, just as the game was designed to.  
* custom outputs status computed by DemulShooter.
<br><br>
## Custom Outputs
Some games were designed to send force feedback to a recoil mechanism, others to rumble motors in the gun, and some without any gun feedback at all.  
Recoil feedback is enabled/disabled with every bullet fired and can be used with a recoil mechanism.  
Rumble feedback stays enabled once the trigger is pressed and is made to be used with a continuous rumble motor.  
<br/>
That's why I decided to - when it's possible - to compute a custom `Recoil` output that should work the same with every game, whatever it was designed for. That way you will be able to :  
* Use custom recoil output on game with no genuine outputs.
* Use custom recoil output to transform continuous rumble output to sequential separated outputs for recoils.  
  
You'll also be able to get remaining ammo, life, etc...and, at last, a `Damaged` output when the player gets hit. 
<br><br> 
## Tweaking outputs  
You can tweak 2 specific custom outputs in DemulShooter_GUI.exe :  
* The duration of the `Custom Recoil` pulse, according to your gun feedback hardware and how strong you want your recoil, will be modified by changing 2 values :  
  * `ON` State pulse lenght : Higher values will result in stronger feedback, but the coil may heat quicker.   
  *   `OFF` State pulse lenght : Mainly use for machinegun-like weapons. Lower values will result in quicker feedbacks, but if the value is not high enough, the coil may not be able to get back completely to it's previous state when a new pulse will come, and will seem to be stuck activated. 
   
* The duration of the `Damaged` output (example : how long you want to light a lamp or rumble a motor when you get hit)
<br><br>
## Monitoring `Window Message Outputs`  
Just make sure Mame Hooker is running **BEFORE** DemulShooter, and display Mame Hooker debug window.  
Then run DemulShooter with the game and outputs will be displayed simply and directly in Mame Hooker window as soon as the game is hooked. 
<br/>
You'll see in Mame Hooker, for each available output for the running game, an ID and a Name.
All IDs below 1000 will be original/genuine outputs.  
All IDs higher than 1000 will be custom generated outputs.
<br><br>
## Monitoring `Network Outputs`  
You can use any network tool (such as [Putty](https://www.putty.org/)) to open a telnet connection to DemulShooter while it is running.  
Use the following settings :  
- Ip Address : The one of the computer running DemulShooter on your LAN (or `localhost` / `127.0.0.1` if you're on the same machine)
- TCP Port : 8000

Once connected, you should see in plain text the rom title, and outputs values as text messages.
<br><br>
[LGTCPTester](https://hotr.6bolt.com/pmwiki.php/Tutorial/LGTCPTester) can also be used to monitor those outputs
<br><br>
## Outputs compatibility  
:x: Not working  
:heavy_check_mark: Working  
:heavy_minus_sign: Does not exist (Genuine outputs), or Unused/Unnecessary(Custom outputs)  
<br> 

<table>
  <tr>
     <td colspan="6" align="center"><b>Arcade PC Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">drk</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>
  <tr>
    <td align="center">eai</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr> 
  <tr>
    <td align="center">hsfr</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>
  <tr>
    <td align="center">gbusters</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>
  <tr>
    <td align="center">marss</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr> 
  <tr>
    <td align="center">mechd</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>
  <tr>
    <td align="center">mecht</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>
  <tr>
    <td align="center">mib</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>
<tr>
    <td align="center">misimp</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>
 <tr>
    <td align="center">nha</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>
<tr>
    <td align="center">pvz</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>
<tr>
    <td align="center">racramp</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>
  <tr>
    <td align="center">rha</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>
<tr>
    <td align="center">rhood</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>
<tr>
<tr>
    <td align="center">skullos</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>
<tr>
<tr>
    <td align="center">tra</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>
  <tr>
    <td align="center">wws</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>   
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>Chihiro Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
<tr>
    <td align="center">hod3</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
<tr>
    <td align="center">gsquad</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
  <tr>
    <td align="center">vcop3</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
<tr>
    <td align="center">vcop3_old</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>Demul Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">braveff</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
  <tr>
    <td align="center">claychal</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:x:</td>
  </tr>  
  <tr>
    <td align="center">confmiss</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">deathcox</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">hotd2[o][p]</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">lupinsho</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">manicpnc</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
  <tr>
    <td align="center">mok</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">ninjaslt[a][j][u]</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">pokasuka</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
  <tr>
    <td align="center">rangrmsn</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
  </tr>  
  <tr>
    <td align="center">sprtshot</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
  </tr>  
  <tr>
    <td align="center">xtrmhunt</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:x:</td>
  </tr>  
  <tr>
    <td align="center">xtrmhunt2</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:x:</td>
  </tr>    
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>Flycast Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>  
  <tr>
    <td align="center">confmis</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">deathcox[o]</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">hotd2[o][p]</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">lupinsho</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>   
  <tr>
    <td align="center">mok</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">ninjaslt[a][j][u]</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>     
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>GameWax Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">akuma</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>Global VR Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">aliens</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
  <tr>
    <td align="center">fearland</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>KONAMI Arcade</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
<tr>
    <td align="center">coop9</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>
<tr>
    <td align="center">gashn2</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>
<tr>
    <td align="center">hcv</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>
<tr>
    <td align="center">le3</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>
  <tr>
    <td align="center">wartran</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>Lindbergh Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">2spicy</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
<tr>
    <td align="center">gsevo</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr> 
  <tr>
    <td align="center">hotd4</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">hotd4sp</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
  <tr>
    <td align="center">hotdex</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
  <tr>
    <td align="center">lgj</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
  <tr>
    <td align="center">lgjsp</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
  <tr>
    <td align="center">rambo</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
</table>  
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>Model2 Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">bel</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">gunblade</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
  <tr>
    <td align="center">hotd</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">rchase2</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
  <tr>
    <td align="center">vcop</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">vcop2</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>P&P Marketing Arcade</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">policetr2</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>Namco Es3 Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">tc5</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>Namco Es4 Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">pblankx</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>Raw Thrill Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">aa</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
  <tr>
    <td align="center">halo</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
  <tr>
    <td align="center">jp</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>
<tr>
    <td align="center">nerfa</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>   
  <tr>
    <td align="center">ttg</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">ts</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
  <tr>
    <td align="center">wd</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>RingEdge 2 Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">tsr</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>Ringwide Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">lgi</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
  <tr>
    <td align="center">lgi3d</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr> 
  <tr>
    <td align="center">mng</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr> 
  <tr>
    <td align="center">og</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
  </tr>  
  <tr>
    <td align="center">sdr</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
  <tr>
    <td align="center">sgg</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
<tr>
    <td align="center">tb</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
  </tr>   
  <tr>
    <td align="center">tha</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr> 
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>SEGA Nu Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">lma</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>SEGA ALLS Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">hodsd</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>System 357</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
  <tr>
    <td align="center">de4d</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
  </tr>  
  <tr>
    <td align="center">deadstorm</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
  </tr>
<tr>
    <td align="center">sailorz</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
  </tr> 
</table>  
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>TTX Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
<tr>
    <td align="center">bkbs</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
  <tr>
    <td align="center">eadp</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">gattack4</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
  <tr>
    <td align="center">gsoz</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">hmuseum</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
  </tr>  
  <tr>
    <td align="center">hmuseum2</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">mgungun2</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
  </tr>   
  <tr>
    <td align="center">sha</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
  </tr>     
</table>
<br>
<table>
  <tr>
     <td colspan="6" align="center"><b>Windows Games</b></td>
  </tr>
  <tr>
    <td></td>
    <td></td>        
    <td colspan="4" align="center"><b>Custom Outputs</b></td>
  </tr>
  <tr>   
    <td><b>-rom</b></td>
    <td><b>Genuine Outputs</b></td>    
    <td>Recoil</td>
    <td>Damage</td>
    <td>Life</td>
    <td>Ammo</td>
  </tr>
<tr>
    <td align="center">ads</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>
  <tr>
    <td align="center">artdead</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
    <td align="center">:x:</td>
  </tr>  
<tr>
    <td align="center">bbusters</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>
<tr>
    <td align="center">coltwws</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
<tr>
    <td align="center">dcop</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>
  <tr>
    <td align="center">friction</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">hfa</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">hfss</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">hod2pc</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">hod3pc</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>  
  <tr>
    <td align="center">hodo</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>   
<tr>
    <td align="center">hotdra</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr>
<tr>
    <td align="center">madbul</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
<tr>
    <td align="center">reload</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
<tr>
    <td align="center">opwolfr</td>
    <td align="center">:heavy_minus_sign:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
    <td align="center">:heavy_check_mark:</td>
  </tr> 
</table>