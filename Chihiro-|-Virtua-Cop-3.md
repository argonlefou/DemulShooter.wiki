For now only Virtua Cop 3 can be played on main branch of Cxbx-Reloaded (even with a few sound/graphics/hangs bugs)  
Aiming is correct in windowed or fullscreen mode

Last tested with Cxbx-Reloaded build `CI-e1ea10c (Sun, Sep 3, 2023 8:45 PM)`

### Usage :

1. Open Cxbx-Reloaded and go to `Settings` -> `Config Input` and add a controller (MS GamePad for example) for Player1 and Player2

2. Configure `START` button as well as `X` gamepad button (Change Weapon) for both controllers.

3. Run Demulshooter for this game :  
`DemulShooter.exe -target=chihiro -rom=vcop3_old`

4. Run Cxbx-Reloaded with the following command line (No need for calibration in game) :  
`cxbxr-ldr.exe /load [_path_to_vc3.xbe_]`
  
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
* You can configure Dpad Up, Dpad Down, and Back buttons for the emulator controller, these key will be used to navigate in TEST mode (vc3_t.xbe) but for now the emulator is not saving changed settings.  
* The game may crash on some computers at the end of the second level.


