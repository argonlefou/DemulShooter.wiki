For now only Virtua Cop 3 can be played on Cxbx-Reloaded (even with a few sound/graphics/hangs bugs)  
Aiming is correct in windowed or fullscreen mode

Last tested with Cxbx-Reloaded build c9fe07a (Nov  29 2021)

### Usage :

1. Open Cxbx-Reloaded and go to `Settings` -> `Config Input` and add a controller (MS GamePad for example) for Player1 and Player2

2. Configure START button as well as [X] gamepad button (Change Weapon) for both controllers.

3a. (Optionnal) Configure Dpad Up, Dpad Down, and Back buttons. These key will be used to navigate / select in TEST mode but for now the emulator is not saving changed settings

3b. (Optionnal) Load and start vc3_t.xbe file to change TEST mode settings as you wish. Knowing that for now the emulator is not saving changed settings

4. Run Demulshooter for this game :  
`DemulShooter.exe -target=chihiro -rom=vcop3`

6. Run Cxbx-Reloaded with the following command line (No need for calibration in game) :  
`Cxbx.exe /load [_path_to_vc3.xbe_]`
  
### Controls :

<table>
  <tr>
    <td colspan="4" align="center"><b>Cxbx-Reloaded Controls</b>
  </tr>  
  <tr>
    <td align="center"><b>ROM</b></td>
    <td align="center"><b>LEFT CLIK</b></td>
    <td align="center"><b>MIDDLE CLICK</b></td>
    <td align="center"><b>RIGHT CLICK</b></td>
  </tr>  
  <tr>
    <td>vcop3</td>
    <td align="center">Trigger</td>
    <td align="center">Bullet Time</td>
    <td align="center">Reload</td>
  </tr>  
</table>

### Misc. Notes :
  
* **Do not open Cxbx.exe window alone, to load and run the rom from within : this won't work with DemulShooter !**  
* The game may crash on some computers at the end of the second level.

