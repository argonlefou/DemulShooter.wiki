Multiple versions of Demul are supported, for users stuck with windows XP and an older version of Demul for example.  
Latest version of Demul (07a) using DX11 is the best to use if you can !  
The latest supported build of the emulator is Demul0.7a 280418  (sometimes found as Demul 0.7a 180428)
You don't have to change anything about your controls in PadDemul pluggin settings (just be sure to set Player2 Start button, it's empty by default)

### Usage :

1. Run DemulShooter for a Demul emulator/game. Exemple:  
`DemulShooter.exe -target=demul07a -rom=confmiss`

2. Run corresponding Demul and start a game (or use command line to run Demul with the game directly)

3. The first time you run a game, go to **SERVICE/TEST** menu and perform guns calibration.
     
**!! Beware : closing Demul with ALT + F4 or killing the process will prevent it to save calibration data to NVRAM !!**

### Controls :

<table>
  <tr>
    <td colspan="4" align="center"><b>Demul Controls</b>
  </tr>  
  <tr>
    <td align="center"><b>ROM</b></td>
    <td align="center"><b>LEFT CLIK</b></td>
    <td align="center"><b>MIDDLE CLICK</b></td>
    <td align="center"><b>RIGHT CLICK</b></td>
  </tr>  
  <tr>
    <td>braveff</td>
    <td align="center">Trigger</td>
    <td align="center">Fog Stream Switch</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>claychal</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>
  <tr>
    <td>confmiss</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>deathcox</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>hotd2</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>hotd2o</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>hotd2p</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>lupinsho</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>manicpnc</td>
    <td align="center">Trigger</td>
    <td align="center">Charge Powershoot</td>
    <td align="center">/</td>
  </tr>  
  <tr>
    <td>mok</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>ninjaslt</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>ninjaslta</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>ninjasltj</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>ninjasltu</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>pokasuka</td>
    <td align="center">Trigger</td>
    <td align="center">Charge Powershoot</td>
    <td align="center">/</td>
  </tr>  
  <tr>
    <td>rangrmsn</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>sprtshot</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>xtrmhunt</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
  <tr>
    <td>xtrmhunt2</td>
    <td align="center">Trigger</td>
    <td align="center">/</td>
    <td align="center">Reload</td>
  </tr>  
</table>

### Misc. Notes :

* Atomiswave railshooter games are not supported by Demul untill 0.7a
* Atomiswave railshooter games calibration too basic,this will create an offset at the edges of the screen if the Demul's window is not on a 4:3 ratio. This will be automatically corrected by Demulshooter (work only with gpuDX11 and gpuDX11old plugins)
* When you update Demul to a new version, don’t forget to either run guns calibration again or to copy your older `nvram` folder

