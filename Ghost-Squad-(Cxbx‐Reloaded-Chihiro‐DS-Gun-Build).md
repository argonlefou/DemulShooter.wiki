A specific build of Cxbx-Reloaded has recently been published with support of the 3 lightgun games (House of the Dead 3, Ghost Squad, Virtua Cop 3)  
That build can run the games but has no input - other than a few hardcoded ones - or mouse support and need DemulShooter to play the games.  

Last tested with Cxbx-Reloaded build `Chihiro-DS 1.0 `

### Usage :

1. Run Demulshooter for this game :  
`DemulShooter.exe -target=chihiro -rom=gsquad`

2. Run Cxbx-Reloaded with the following command line (No need for calibration in game) :  
`cxbxr-ldr.exe /load [_path_to_vsg.xbe_]`
  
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
    <td>gsquad</td>
    <td align="center">Trigger</td>
    <td align="center">Change Weapon Mode</td>
    <td align="center">Reload</td>
  </tr>  
</table>

<table>
  <tr>
    <td colspan="2" align="center"><b>Keyboard</b>
  </tr>  
  <tr>
    <td align="center">P1 START</td>
    <td align="center"><kbd>1</kbd>
  </tr>  
  <tr>
    <td align="center">P2 START</td>
    <td align="center"><kbd>2</kbd>
  </tr>  
    <td align="center">COIN</td>
    <td align="center"><kbd>5</kbd>
  </tr>
  <tr>
    <td align="center">P1 ACTION</td>
    <td align="center"><kbd>O</kbd>
  </tr>  
  <tr>
    <td align="center">P2 ACTION</td>
    <td align="center"><kbd>P</kbd>
  </tr>
</table>

### Misc. Notes :
  
* **Do not open Cxbx.exe window alone, to load and run the rom from within : this won't work with DemulShooter !**  
* The game may crash on some computers at the end of the second level.
* `SERVICE MENU` can be accessed by pressing <kbd>F1</kbd> at the Chihiro boot screen. Use <kbd>F1</kbd> and <kbd>F2</kbd> to edit coin settings and game test mode settings.

