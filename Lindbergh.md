This guide is written for TeknoParrot 1.81  
Other version will work too but executable names, option windows and procedure to run game may be different. See [here](http://www.emuline.org/topic/819-sega-ringedgeringwide-etc-wip-teknoparrot-05-publique/) for Loader and dumps.

### Usage :

1. Get TeknoParrot loader, run TeknoParrotUi.exe

2. Uncheck “Use Mouse for gun games” and let joysticks with nothing under Emulator Settings  
For each game you can set Keyboard keys for Start/Service/Test

3. Check "Offscreen reload Hack" for House of The Dead 4 in TeknoPArrot game's option

3. Run DemulShooter for this system, for example:  
`DemulShooter.exe -target=lindbergh -rom=hotd4`

4. Run the game **TEST MODE** via `TeknoParrotUi.exe`, or directly with a command line.  

5. Run the game via `TeknoParrotUi.exe`, or directly with a command line.

Enjoy !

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
    <td>hotd4</td>
    <td align="center">Trigger</td>
    <td align="center">Grenade</td>
    <td align="center">Reload</td>
  </tr>  
</table>

### Misc. Notes :
* Lindbergh emulation is only working with Windows 10 at this time

* Please run DemulShooter **BEFORE** running Teknoparrot for Lindbergh emulation. Running Demulshooter after may crash BudgieLoader for an unknown reason....

* Loader version should not be important as I'm hooking directly to the game's executable, not the loader.

* If you check "use mouse for gun games" in teknoparrot, START, SERVICE and TEST buttons will be forced to your mouse clicks and whatever controls you choosed in the game's menu will not be used