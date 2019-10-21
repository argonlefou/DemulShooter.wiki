This guide is written for TeknoParrot 1.20  
Other version will work too but executable names, option windows and procedure to run game may be different.
### Usage :

1. Get TeknoParrot loader, run TeknoParrotUi.exe

2. You can uncheck “Use Mouse for gun games” and let joysticks with nothing under Emulator Settings  
For each game you can set Keyboard keys for Start/Service/Test (though not everything will work natively…) ~~or let them empty and use DemulShooter’s harcoded keys by adding `-parrotloader` option  ~~ (deprecated)

3. Run DemulShooter for this system, for example:  
`DemulShooter.exe -target=ringwide -rom=lgi`

4. Run the game **TEST MODE** via `TeknoParrotUi.exe`, or directly with a command line.  

5. For LGI, you will have to run calibration : make sure **MIN X** and **MIN Y** are set to **00h** and **MAX X** and **MAX Y** to **FFh**  
For SDR, just follow the calibration procedure and shoot a the target  
For SGG, just don’t use “windowed” mode (there is no **TEST** menu available)  
Save settings and exit when you’re done  
For THA, no cazlibration is needed (there is no **TEST** menu available)

6. Re-run DemulShooter

7. Run the game via `TeknoParrotUi.exe`, or directly with a command line.

Enjoy !

### Controls :
<table>
  <tr>
    <td colspan="4" align="center"><b>RingWide Controls</b>
  </tr>  
  <tr>
    <td align="center"><b>ROM</b></td>
    <td align="center"><b>LEFT CLIK</b></td>
    <td align="center"><b>MIDDLE CLICK</b></td>
    <td align="center"><b>RIGHT CLICK</b></td>
  </tr>     
  <tr>
    <td>lgi</td>
    <td align="center">Trigger</td>
    <td align="center">TriggerR</td>
    <td align="center">TriggerR</td>
  </tr>
 <tr>
    <td>lgi3d</td>
    <td align="center">Trigger</td>
    <td align="center">TriggerR</td>
    <td align="center">TriggerR</td>
  </tr>
  <tr>
    <td>og</td>
    <td align="center">Trigger</td>
    <td align="center">Change Weapon</td>
    <td align="center">Action & Reload</td>    
  </tr>  
  <tr>
    <td>sdr</td>
    <td align="center">Trigger</td>
    <td align="center">TriggerR</td>
    <td align="center">/</td>
  </tr>  
  <tr>
    <td>sgg</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr> 
  <tr>
    <td>tha</td>
    <td align="center">Trigger</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
  </tr> 
</table>

### Misc. Notes :

* Loader version should not be important as I'm hooking directly to the game's executable, not the loader.

* ~~Some keyboard keys you can set in `TeknoParrotUi.exe` won’t work (mainly P2 Start, and some others)  
While this issue remains, you can run DemulShooter like this :  
`DemulShooter.exe -target=ringwide -rom=lgi -parrotloader`  
This will block **ALL** inputs from ParrotLoader, and you will have access to these buttons on the keyboard (hardcoded on DemulShooter):~~ (deprecated)  

|Keyboard Key(s)|Action     |
|---------------|-----------| 
|1              | Start P1  |
|2              | Start P2  |
|8              | Service   |
|9              | Test      |

* Operation G.H.O.S.T is running without Teknoparrot. Just open the `gs2.ini` file and change the following lines to :  
`EnableJvs=0`  
`EnableAMLib=0`  
`EnableLedBoard=0`  
`EnableInputDevices=1`  
You can then run the game (`gs2.exe`) as a standalone or with GameLoaderAllRH to get it fullscreen.  
As the game is handled as a stadalone, `-parrotloader` option will have no effect on this one.
Operation G.H.O.S.T original keys control are :  

|Keyboard Key(s)|Action     |
|---------------|-----------| 
|CTRL+F1        | Coin      |
|ENTER          | Start P1  |
|NumPad [+]     | Start P2  |
|Y              | Service   |